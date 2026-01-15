# Attack — AssumeRole Abuse

## Steps
1. Low-privileged user calls STS AssumeRole
2. Receives temporary credentials
3. Uses elevated permissions silently

## Why Dangerous
- Temporary credentials
- MFA bypass
- Harder to trace than access keys
