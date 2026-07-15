# Application Security

Geo Sender includes several security checks.

## Signed license verification

Licenses are verified using an Ed25519 public key embedded in the application.

## Security Anchor

Release builds can include a signed integrity anchor associated with the distributed executable.

In debug mode, the application may bypass the release anchor because the executable changes during development.

## Clock Rollback Guard

The application records trusted time state and checks for significant backwards movement of the Windows clock.

This helps protect time-limited licenses from simple clock rollback.

## User responsibilities

- Download installers only from the official release repository.
- Keep Windows and antivirus software current.
- Do not disable security controls to use an unofficial build.
- Do not share SMTP or license credentials.
