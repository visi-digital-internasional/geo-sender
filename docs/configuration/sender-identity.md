# Sender Identity

The sender identity influences recipient trust and deliverability.

## Sender name

Use a recognizable organization or team name, for example:

`Visi News Marketing`

Avoid misleading names or names that impersonate another organization.

## Sender address

Use an address authorized by the SMTP account and domain. Some SMTP servers reject or rewrite messages when the visible sender differs from the authenticated account.

## Domain authentication

For a domain you control, configure the authentication records required by your provider, commonly including SPF, DKIM, and DMARC.

Geo Sender sends through your SMTP server; DNS authentication and mailbox reputation are managed outside the application.
