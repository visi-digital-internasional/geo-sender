# CSV Contact Format

Geo Sender expects a CSV file with the following columns:

```csv
email,name,company
info@example.com,Alex,Example Company
sales@example.org,Jordan,Example Distribution
```

## Required column

- `email`

## Optional personalization columns

- `name`
- `company`

## Rules

- Use one recipient per row.
- Keep the header row.
- Save the file as CSV.
- Remove duplicate contacts before sending.
- Do not include contacts without valid permission.
- Avoid extra commas unless the field is correctly quoted.

## Quoted fields

```csv
email,name,company
info@example.com,"Alex Tan","Example Company, Ltd."
```

## Invalid contacts

Malformed addresses are marked invalid and skipped. Syntax validation does not prove that a mailbox exists or that the recipient has consented.
