# Setup — PassRole via EC2

## Goal
Create a misconfiguration where a low-privileged user can pass a
high-privileged role to an AWS service.

## Components
- IAM User: temp-user
- IAM Role: AdminEC2Role
- Service: EC2

## Role Configuration
- Trusted entity: ec2.amazonaws.com
- Attached policy: AdministratorAccess

## User Permissions
temp-user has:
- iam:PassRole
- ec2:RunInstances

This configuration is intentionally insecure.
