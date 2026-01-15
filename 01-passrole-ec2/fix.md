# Fix — PassRole Escalation

## Root Cause
Overly broad iam:PassRole permission.

## Remediation Options

### Option 1 — Restrict Role
Allow PassRole only for a specific role:
```

"Resource": "arn:aws:iam::<ACCOUNT_ID>:role/AdminEC2Role"

```

### Option 2 — Restrict Service
```

"Condition": {
"StringEquals": {
"iam:PassedToService": "ec2.amazonaws.com"
}
}

```

### Option 3 — Remove PassRole
If not required, remove iam:PassRole entirely.

## Validation
Re-run the attack.
Expected result: AccessDenied
