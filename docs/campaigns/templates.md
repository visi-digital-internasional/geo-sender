# Email Templates and Variables

The template contains a subject and body.

## Supported variables

- `{{name}}`
- `{{email}}`
- `{{company}}`
- `{{from_name}}`

Variables are replaced separately for each recipient.

## Example subject

```text
Hello {{name}}, information for {{company}}
```

## Example body

```text
Hello {{name}},

We would like to share information with {{company}}.

Please reply to this email if this is relevant to your current needs.

Best regards,
{{from_name}}
```

## Missing values

When an optional CSV value is empty, review the preview to make sure the final sentence still reads naturally.

## Content recommendations

- State why the recipient is receiving the email.
- Use a clear and accurate subject.
- Avoid deceptive claims.
- Provide a practical way to stop future messages.
- Keep the message relevant to the recipient.
