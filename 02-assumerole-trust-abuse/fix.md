# Fix — AssumeRole Abuse

## Remediation
- Restrict trusted principals
- Avoid wildcard trust
- Use ExternalId for cross-account roles

## Validation
Attempt AssumeRole again → should fail
