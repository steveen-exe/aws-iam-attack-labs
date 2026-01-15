# Setup — AssumeRole Trust Abuse

## Misconfiguration
IAM role trusts overly broad principals.

## Vulnerable Trust Policy
"Principal": { "AWS": "*" }

## Result
Any AWS principal can assume the role.
