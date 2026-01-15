# AWS IAM Attack Labs

This repository documents real-world AWS IAM privilege escalation scenarios.
Each lab demonstrates:

- insecure setup
- attacker exploitation steps
- security impact
- detection via CloudTrail
- proper remediation

The goal is to show how cloud breaches actually happen due to IAM
misconfigurations — and how to stop them.

## Covered Escalation Paths
1. PassRole privilege escalation via EC2
2. AssumeRole trust policy abuse
3. Over-privileged IAM policies
4. Access key persistence
5. (Optional) Policy version rollback

## Cloud Provider
- AWS (IAM, STS, EC2, CloudTrail)

⚠️ All identifiers are sanitized. No real credentials are included.
# aws-iam-attack-labs
