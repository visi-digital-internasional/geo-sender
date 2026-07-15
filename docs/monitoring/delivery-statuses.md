# Delivery Statuses

## Queued

The message is waiting to be processed.

## Sending

Geo Sender is currently attempting to submit the message to the SMTP server.

## Delivered

The SMTP server accepted the message, commonly with a `250` response.

This status means the sending server accepted the message. It does not guarantee that the recipient opened it or that it was placed in the inbox.

## Rejected

The SMTP server refused the message.

Common causes include:

- Mailbox not found
- Authentication or relay policy
- Recipient-domain rejection
- Sending limit reached
- Message or attachment rejected
- Temporary server problem

## Review the detail

The server response in the detail column is the best starting point for troubleshooting.
