# Security Policy

## Reporting a vulnerability

Please do not include credentials, calendar data, or exploit details in public issues.

If private vulnerability reporting is enabled, use the repository's Security tab to report the issue privately. Otherwise, open an issue asking for a private contact channel without disclosing sensitive details.

## Security considerations

calctl accesses calendars through the local Evolution Data Server session. Calendar contents and event identifiers may be sensitive. Review command output before sharing it, and use --dry-run before making important changes.
