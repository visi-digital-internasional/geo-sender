<div align="center">

<img src="docs/images/logo.png" alt="Geo Sender Logo" width="560">

# Geo Sender

### Permission-based bulk email marketing for Windows, powered by your own SMTP server

[![Latest Release](https://img.shields.io/github/v/release/visi-digital-internasional/geo-sender?display_name=tag&label=Latest%20Release)](https://github.com/visi-digital-internasional/geo-sender/releases/latest)
[![Windows](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows)](https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe)
[![Documentation](https://img.shields.io/badge/Documentation-GitBook-3884FF?logo=gitbook)](https://visi-digital-internasional.gitbook.io/geo-sender-documentation)
[![VirusTotal](https://img.shields.io/badge/Security-VirusTotal%20Report-394EFF?logo=virustotal)](https://www.virustotal.com/gui/url/6b1d96a054dfb18b5ac312adb01c94ad78393616b2737c636b951fc1dc21b55e?nocache=1)

[Download Latest Installer](https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe)
&nbsp;•&nbsp;
[Read the Documentation](https://visi-digital-internasional.gitbook.io/geo-sender-documentation)
&nbsp;•&nbsp;
[View Releases](https://github.com/visi-digital-internasional/geo-sender/releases)
&nbsp;•&nbsp;
[Open VirusTotal Report](https://www.virustotal.com/gui/url/6b1d96a054dfb18b5ac312adb01c94ad78393616b2737c636b951fc1dc21b55e?nocache=1)

</div>

---

## Overview

**Geo Sender** is a Windows desktop application for sending permission-based bulk email campaigns through an SMTP server that you control.

It provides a focused workflow for:

- configuring and testing an SMTP account;
- importing recipient data from CSV;
- validating contact formatting;
- personalizing messages with variables;
- attaching files;
- previewing and test-sending a campaign;
- confirming recipient opt-in before sending;
- monitoring delivery results;
- exporting campaign logs;
- activating a signed, device-bound license;
- receiving update notifications from the official GitHub release channel.

Geo Sender is developed and distributed by **Visi Digital Internasional**.

> [!IMPORTANT]
> Geo Sender is intended for recipients who have consented to receive email from you, or where another valid lawful basis applies. The sender remains responsible for recipient consent, privacy compliance, unsubscribe handling, message content, SMTP-provider policies, and sender reputation.

---

## Current Release

| Item | Value |
|---|---|
| Current documented version | `6.7.16.1` |
| Platform | Windows 10 / Windows 11, 64-bit |
| Installer filename | `GeoSenderSetup.exe` |
| Update channel | GitHub Releases |
| Update manifest | `version.json` |
| Documentation language | English |
| License model | Signed, device-bound license |

### Version format

Geo Sender uses the following version format:

```text
Y.M.D.R
```

Example:

```text
6.7.16.1
```

Meaning:

- `6` — the final digit of the year 2026;
- `7` — July;
- `16` — the 16th day of the month;
- `1` — the first revision released on that date.

---

## Download

### Latest installer

[**Download GeoSenderSetup.exe**](https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe)

The installer filename remains stable so the application can always use the same update URL.

### Release history

[View all Geo Sender releases](https://github.com/visi-digital-internasional/geo-sender/releases)

### SHA-256 verification

Each release may include:

```text
GeoSenderSetup.exe.sha256.txt
```

To calculate the installer hash on Windows:

```powershell
Get-FileHash .\GeoSenderSetup.exe -Algorithm SHA256
```

Compare the result with the SHA-256 value published in the corresponding GitHub release.

### VirusTotal report

Open the published report:

[**View Geo Sender on VirusTotal**](https://www.virustotal.com/gui/url/6b1d96a054dfb18b5ac312adb01c94ad78393616b2737c636b951fc1dc21b55e?nocache=1)

> [!NOTE]
> This link opens an external VirusTotal URL report. Always verify that you downloaded the installer from the official `visi-digital-internasional/geo-sender` GitHub release before installing it.

---

## Documentation

The complete English user guide is available on GitBook:

[**Geo Sender Documentation**](https://visi-digital-internasional.gitbook.io/geo-sender-documentation)

The documentation includes:

- system requirements;
- installation and first launch;
- license activation;
- SMTP setup;
- CSV contact format;
- recipient import;
- attachments;
- email templates and variables;
- consent and opt-in confirmation;
- campaign start workflow;
- delivery statuses;
- result exports;
- application security;
- automatic updates;
- troubleshooting;
- responsible sending guidance.

The Markdown source for the documentation is stored in:

```text
docs/
```

---

## Application Preview

### SMTP configuration

Configure the sending server, authentication, sender identity, delay, and maximum batch size.

![Geo Sender SMTP Server](docs/images/smtp-server.jpg)

### Recipient import and email template

Import a CSV file, review valid contacts, attach a file, write a subject and body, and insert recipient variables.

![Geo Sender Recipients](docs/images/recipients.jpg)

### Delivery monitoring

Track queued, delivered, rejected, and currently processing messages.

![Geo Sender Delivery Log](docs/images/delivery-log.jpg)

---

## Main Features

### SMTP server configuration

- SMTP host
- Port selection
- SSL configuration
- Username or email
- Password or app password
- Sender display name
- Connection testing
- Saved sending configuration

### Sending controls

- Delay between messages
- Maximum batch size
- Campaign preview
- Test send
- Start, pause, and stop controls
- Progress tracking

### Recipient management

- CSV import
- Required `email` column
- Optional `name` and `company` columns
- Contact-format validation
- Invalid-address skipping
- Valid-contact counter
- Duplicate-cleanup support through prepared source data

### Email personalization

Supported variables:

```text
{{name}}
{{email}}
{{company}}
{{from_name}}
```

Example subject:

```text
Hello {{name}}, information for {{company}}
```

Example body:

```text
Hello {{name}},

We would like to share information with {{company}}.

Please reply to this email if this is relevant to your current needs.

Best regards,
{{from_name}}
```

### Attachments

- Add an attachment before sending
- Remove or replace the selected file
- Suitable for PDF company profiles, proposals, catalogues, and other permitted material
- Subject to the attachment-size limits of the configured SMTP provider

### Recipient consent confirmation

Before a campaign can start, the user must confirm that the imported contacts have opted in or are otherwise eligible to receive the message.

This control helps reduce accidental sending to contacts who did not request or reasonably expect the campaign.

### Delivery log

- Campaign progress
- Queue count
- Delivered count
- Rejected count
- Success rate
- Search by email or company
- Filter by delivery state
- SMTP response details
- CSV export
- Excel export

### License Center

- Device License ID
- Copy License ID
- Activate License via customer service
- Apply a signed license key
- Display current license status
- Reset control when available
- Manual update check

### License activation via customer service

The activation workflow can include:

- License ID
- Computer name
- CPU
- Installed RAM
- SSD or storage information
- Geo Sender version

Geo Sender can route activation requests to an available authorized customer-service contact.

### Application security

- Ed25519 signed-license verification
- Embedded public-key verification
- Device-bound license data
- Security Anchor status
- Clock Rollback Guard
- Release integrity workflow
- Private signing keys excluded from the public installer and repository

### Automatic updates

Geo Sender checks the official update manifest:

```text
https://raw.githubusercontent.com/visi-digital-internasional/geo-sender/main/version.json
```

The latest installer is always available from:

```text
https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe
```

When a newer version is detected, Geo Sender can notify the user and provide a download action.

---

## Quick Start

### 1. Install Geo Sender

Download and run:

```text
GeoSenderSetup.exe
```

### 2. Activate the license

1. Open **License**.
2. Copy the displayed License ID, or click **Activate License via CS**.
3. Send the prepared WhatsApp message.
4. Receive the signed license key.
5. Paste the key into **Signed License Key**.
6. Click **Apply License Key**.

### 3. Configure SMTP

1. Open **SMTP Server**.
2. Enter the SMTP host and port.
3. Configure SSL according to the provider.
4. Enter the SMTP username and password or app password.
5. Enter the sender name.
6. Click **Test Connection**.
7. Save the configuration.

### 4. Prepare the contact file

Use the following CSV structure:

```csv
email,name,company
info@example.com,Alex,Example Company
sales@example.org,Jordan,Example Distribution
```

The `email` column is required.

### 5. Create the campaign

1. Import the CSV.
2. Review valid and invalid contacts.
3. Add an optional attachment.
4. Write the subject and body.
5. Insert personalization variables.
6. Preview the message.
7. Send a test message.
8. Confirm recipient opt-in.
9. Start the campaign.

### 6. Monitor results

Open **Delivery Log** to review progress, delivery status, rejection responses, and export options.

---

## CSV Contact Format

Minimum format:

```csv
email
info@example.com
sales@example.org
```

Recommended format:

```csv
email,name,company
info@example.com,Alex,Example Company
sales@example.org,Jordan,Example Distribution
```

Quoted values are supported in properly formatted CSV files:

```csv
email,name,company
info@example.com,"Alex Tan","Example Company, Ltd."
```

### Data preparation checklist

Before importing:

- remove duplicates;
- remove unsubscribed and suppressed recipients;
- remove contacts without a valid sending basis;
- verify the email syntax;
- retain the header row;
- save the file as CSV;
- ensure optional variables produce natural sentences when empty.

---

## SMTP and Deliverability Notes

Geo Sender sends through the SMTP server that you configure. Inbox placement is influenced by factors outside the application, including:

- domain reputation;
- mailbox reputation;
- SPF;
- DKIM;
- DMARC;
- SMTP-provider limits;
- recipient engagement;
- complaint rate;
- bounce rate;
- message content;
- contact-list quality.

A **Delivered** or `250 OK` response normally means the SMTP server accepted the message. It does not guarantee inbox placement, opening, or reading.

Recommended practices:

- use a recognizable sender name;
- use an authorized sender address;
- configure domain authentication;
- start with small batches;
- respect provider limits;
- remove invalid addresses;
- process unsubscribe requests promptly;
- avoid misleading subjects and claims.

---

## Responsible Use

Geo Sender must not be used for unsolicited, deceptive, abusive, or unlawful messaging.

The user is responsible for:

- establishing a valid basis for contacting recipients;
- documenting consent where required;
- honoring opt-out and unsubscribe requests;
- maintaining a suppression list;
- protecting contact data;
- complying with applicable privacy and electronic-communications laws;
- following SMTP-provider and hosting-provider policies;
- avoiding impersonation, fraud, phishing, and malware distribution.

> [!WARNING]
> Do not use purchased, scraped, leaked, or otherwise unauthorized contact lists where recipients have no reasonable expectation of receiving your message.

---

## Troubleshooting

### SMTP connection fails

Check:

- SMTP hostname;
- port;
- SSL requirement;
- username;
- password or app password;
- firewall rules;
- provider-side SMTP permission.

### Authentication fails

Some providers require:

- an app-specific password;
- two-factor authentication;
- explicit SMTP enablement;
- an authenticated sender matching the mailbox.

### Recipient is marked invalid

Correct the address in the source CSV and import it again.

### Messages are rejected

Stop the campaign and review the SMTP detail. Common causes include:

- mailbox not found;
- relay denied;
- authentication failure;
- domain policy;
- rate limit;
- attachment rejection;
- content filtering;
- temporary server failure.

### License key is rejected

Confirm that:

- the complete key was copied;
- the key was issued for the current License ID;
- the license has not expired;
- the system date and time are correct;
- the application is an official release.

### Update check fails

Confirm that the computer can access:

```text
raw.githubusercontent.com
github.com
```

You can also download the installer manually from the official latest-release URL.

For more help, read the [full troubleshooting guide](https://visi-digital-internasional.gitbook.io/geo-sender-documentation/help/troubleshooting).

---

## Repository Purpose

This repository is used for the public Geo Sender distribution channel, including:

```text
GeoSenderSetup.exe
GeoSenderSetup.exe.sha256.txt
version.json
docs/
.gitbook.yaml
README.md
```

The proprietary application source code, private license-signing keys, internal owner tools, and confidential build credentials are not distributed through this repository.

---

## Public Release Files

| File | Purpose |
|---|---|
| `GeoSenderSetup.exe` | Stable latest Windows installer |
| `GeoSenderSetup.exe.sha256.txt` | Installer integrity hash |
| `version.json` | Automatic-update manifest |
| `README.md` | Repository overview |
| `.gitbook.yaml` | GitBook content configuration |
| `docs/` | English documentation source |

---

## Update Manifest

A typical manifest contains release information such as:

```json
{
  "version": "6.7.16.1",
  "download_url": "https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe",
  "mandatory": false,
  "release_notes": "Geo Sender update and maintenance release."
}
```

The release process uploads the installer first and publishes the manifest last. This reduces the risk of users seeing an update notification before the installer asset is available.

---

## Security Notes

- Download only from the official organization repository.
- Verify the release hash when required.
- Review the linked VirusTotal report as an additional external signal.
- Keep Windows and endpoint protection updated.
- Never publish SMTP credentials.
- Never distribute the private Ed25519 signing key.
- Never bundle owner-only license-generation files into the customer installer.
- Do not disable security controls to run an unofficial build.

---

## Support

### License activation

Use the built-in flow:

```text
License → Activate License via CS
```

The application prepares the device information required for activation and routes the request to an authorized customer-service contact.

### Documentation

[https://visi-digital-internasional.gitbook.io/geo-sender-documentation](https://visi-digital-internasional.gitbook.io/geo-sender-documentation)

When reporting a technical issue, include:

- Geo Sender version;
- Windows version;
- screenshot of the error;
- exact SMTP response when relevant;
- steps to reproduce the issue.

Never include your SMTP password or private signing credentials.

---

## Official Links

| Resource | Link |
|---|---|
| Latest installer | [Download GeoSenderSetup.exe](https://github.com/visi-digital-internasional/geo-sender/releases/latest/download/GeoSenderSetup.exe) |
| Releases | [GitHub Releases](https://github.com/visi-digital-internasional/geo-sender/releases) |
| GitBook documentation | [Geo Sender Documentation](https://visi-digital-internasional.gitbook.io/geo-sender-documentation) |
| VirusTotal report | [Open VirusTotal](https://www.virustotal.com/gui/url/6b1d96a054dfb18b5ac312adb01c94ad78393616b2737c636b951fc1dc21b55e?nocache=1) |
| Update manifest | [version.json](https://raw.githubusercontent.com/visi-digital-internasional/geo-sender/main/version.json) |
| Organization | [Visi Digital Internasional](https://github.com/visi-digital-internasional) |

---

## Copyright

Copyright © 2026 **Visi Digital Internasional**. All rights reserved.

Geo Sender is proprietary commercial software. Access to the public installer and documentation does not grant permission to redistribute, reverse engineer, resell, sublicense, modify, or create unauthorized derivative versions of the application.

