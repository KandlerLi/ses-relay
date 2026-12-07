# SES relay for jkandler.de

Terraform for an AWS SES sending identity for `jkandler.de`, originally
built to relay monitoring alert emails from [`home-infra`](https://github.com/KandlerLi/home-infra)'s
`monitoring` role (Prometheus/Grafana/Alertmanager) to
`julian.kandler@outlook.com`. The same domain identity and IAM
credential are now also reused by Authelia (password-reset mail) and by
the Stalwart mail server ([`k3s-apps`](https://github.com/KandlerLi/k3s-apps)' `modules/stalwart`) as its
outbound smart host, configured directly in Stalwart's own admin UI --
see "Stalwart's outbound relay" below.

## Why this exists

Alertmanager's built-in email support only speaks plain SMTP username/
password auth. Personal Outlook.com accounts no longer support that at
all -- Microsoft retired app-password/basic-auth SMTP for consumer
accounts, leaving only OAuth2, which Alertmanager (like almost every
self-hosted alerting tool) can't do. SES issues real SMTP username/
password credentials that work with any standard SMTP client, costs
pennies at this volume, and can email *to* the existing Outlook address
even though it can no longer relay *through* Outlook's own SMTP.

## What this manages

- `aws_ses_domain_identity` + `aws_route53_record` (TXT) + `aws_ses_domain_identity_verification`:
  verifies `jkandler.de` as a sending domain, so mail goes out as
  `alerts@jkandler.de`.
- `aws_ses_domain_dkim` + three `aws_route53_record` (CNAME) entries:
  DKIM signing, for deliverability.
- `aws_ses_email_identity` for `julian.kandler@outlook.com` (the
  recipient). Staying in SES's sandbox was sufficient while this
  account only ever sent to that one personal recipient -- see
  "Stalwart's outbound relay" below for why that's no longer true.
- An IAM user scoped only to `ses:SendRawEmail`/`ses:SendEmail` from this
  one verified domain identity, with an access key Terraform generates
  for it. The policy authorizes sending as *any* address on the
  `jkandler.de` domain identity (`alerts@`, `julian@`, `info@`, ...),
  not just the one address Alertmanager happens to send as -- there is
  deliberately no per-mailbox IAM scoping. The policy also lists the
  verified recipient identity: SES authorizes a send against every
  identity involved, and a policy scoped to the domain alone was denied
  live with "not authorized ... on resource identity/<recipient>".
- `MX`, `SPF` and `DMARC` records for the Stalwart mail server, see
  "Mail DNS for Stalwart" below.

## Mail DNS for Stalwart

Inbound and authentication DNS for Stalwart lives here, beside the SES
records, because the SPF policy has to include SES.

- **MX** points at the apex `jkandler.de`, not `mail.jkandler.de`:
  `mail.` is a CNAME ([`dyndns`](https://github.com/KandlerLi/dyndns)'s
  subdomains) and an MX must not point at a CNAME. The apex A record is
  the one `dyndns` keeps current with the home IP.
- **SPF** allows SES (outbound relay) and `a:mail.jkandler.de` (anything
  the homeserver sends directly), and hard-fails (`-all`) everything else.
- **DMARC** quarantines mail failing SPF and DKIM alignment
  (`p=quarantine`) and requests no aggregate reports (no `rua`): the
  end-to-end tests passed SPF, DKIM and DMARC, and the daily reports
  only cluttered the mailbox. Raise it to `p=reject` next.

## Security scan exceptions

The IAM user sits in a single-member group so the send policy isn't
attached to a user directly (trivy AWS-0143). AWS-0123 (MFA not
enforced) is suppressed on that group: the identity has no console
password or login profile, only the access key that doubles as its
SMTP username, so there is no session an MFA condition could attach to.

## Stalwart's outbound relay

Stalwart ([`k3s-apps`](https://github.com/KandlerLi/k3s-apps)' `modules/stalwart`) relays all outbound mail
through this same SES SMTP endpoint and credential, rather than
delivering directly from the k3s VM's own IP -- a fresh IP with zero
sending history would get flagged as spam almost everywhere. This is
configured directly in Stalwart's admin UI (`Settings -> SMTP ->
Outbound -> Relay Hosts`, plus a routing rule and disabling DANE/MTA-STS
enforcement for the relay under `Settings -> SMTP -> Outbound`), not in
this repo or in [`k3s-apps`](https://github.com/KandlerLi/k3s-apps) -- Stalwart stores this kind of runtime
setting in its own database, the same as the CORS and IP-allow-list
settings already documented in its own runbook. As with those, a
setting change here needs a Stalwart Pod restart to take effect.

**Why SES's sandbox mattered, and its current state.** In sandbox mode
SES only delivers to identities verified in this same account (why
`aws_ses_email_identity.recipient` exists at all) -- fine for
Alertmanager/Authelia, which only ever send to `julian.kandler@
outlook.com`, but Stalwart needs to send to arbitrary external
addresses. **Production access was granted 2026-09-21** (AWS Support
case 178988954600742): out of the sandbox in eu-central-1, 50,000
messages/day, 14 messages/second. Granting it changed nothing this
repo manages (still `ses:SendRawEmail`/`ses:SendEmail` from a single
verified domain) and it can't be requested through Terraform or the
CLI -- it's an AWS Support case with human review, requested once from
the SES console (*Account dashboard -> Request production access*).
The account is expected to keep a bounce/complaint handling process;
watch those rates in the SES console. Sends to recipients that are no
SES identity are confirmed: from Stalwart on 2026-10-11, from Authelia
on 2026-12-07 (HI-112).

`aws_ses_email_identity.recipient` is now unnecessary for delivery but
harmless; it stays in place rather than being removed in the same
change as this doc update.

## One thing Terraform can't finish: the SNS-style manual step

`aws_ses_email_identity` triggers a one-click confirmation email AWS
sends to `alert_email`. No mail is delivered to that address until it's
clicked -- same requirement as the SNS subscription in
`homeserver-health-check`, just SES's version of it.

## Deriving the SMTP password

The SES SMTP *password* is not a value AWS stores anywhere -- it's a
deterministic transform of the IAM secret access key (documented by AWS,
the same algorithm the SES console's own "Create SMTP credentials"
wizard runs). Deliberately not computed inside Terraform: doing that
would put the actual, usable SMTP password in Terraform state, on top of
the raw IAM secret key that's already there. Instead:

```bash
python3 scripts/derive_smtp_password.py "$(terraform output -raw smtp_secret_access_key)" eu-central-1
```

Store the result as `monitoring_ses_smtp_password` in the AWS Secrets
Manager secret `home-infra/monitoring`, alongside
`monitoring_ses_smtp_username` (this repo's `smtp_username` output -- the
IAM access key ID itself, used as-is, no derivation needed). A
`terraform apply` in [`k3s-apps`](https://github.com/KandlerLi/k3s-apps)
then rolls Alertmanager and Authelia onto the new credentials. Stalwart's
relay credential is set separately in its admin UI. The full rotation
procedure, including a real SMTP login and send to verify it:
[`secrets-manager`'s `home-infra/monitoring` runbook](https://github.com/KandlerLi/secrets-manager/blob/main/runbooks/home-infra/monitoring.md).

## Rotating the access key

`aws_iam_access_key` has no in-place rotation, only destroy and
recreate, so rotation is `terraform apply -replace=aws_iam_access_key.smtp`.
`create_before_destroy` makes that mint the new key before deleting the
old one (IAM allows two keys per user), so IAM never has a moment
without a valid key. Same pattern as `dyndns`' ACME DNS-01 key. The
consumers still need the new credentials afterwards, see "Deriving the
SMTP password" below, and Stalwart's relay credential in its admin UI.

## Prerequisites

- Terraform 1.10 or newer
- The `jkandler-terraform-state` S3 backend bucket
- AWS credentials with permission to manage SES identities, IAM, and the
  `jkandler.de` Route53 hosted zone when bootstrapping or recovering
  outside GitHub Actions

## Deploy

```bash
export TF_VAR_alert_email="you@example.com"
export TF_VAR_route53_zone_id="Z07879811I86VC8PAL8HX"
terraform init
terraform plan
terraform apply
```

## Runner

GitHub-hosted (`ubuntu-latest`), through `gha-common`'s reusable workflows
since its v2.0.0: nothing here needs the home network.

## Local validation

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```
