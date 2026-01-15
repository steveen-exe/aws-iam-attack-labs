# Attack — PassRole Privilege Escalation

## Attacker Identity
IAM user: temp-user (no admin permissions)

## Steps
1. Login as temp-user
2. Navigate to EC2 → Launch Instance
3. Select IAM role: AdminEC2Role
4. Launch instance

## Result
The EC2 instance now has AdministratorAccess through the attached role.

## Why This Works
AWS validates:
- Can the user launch EC2? ✅
- Can the user pass a role? ✅

AWS does NOT evaluate the privilege level of the passed role.
