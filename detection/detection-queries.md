# Detection Logic (Pseudo)

IF event = PassRole AND service = EC2
THEN alert: Possible privilege escalation

IF CreateAccessKey by non-admin
THEN alert: Persistence attempt
