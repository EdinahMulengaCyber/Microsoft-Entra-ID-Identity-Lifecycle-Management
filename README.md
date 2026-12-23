# Microsoft Entra ID Identity Lifecycle Management

## Overview

I built this lab to understand how organizations manage employee access from the day someone joins until they leave. I used a fictional employee, Maya Patel, to practice the joiner, mover and leaver process in my personal Microsoft Entra ID environment.

## Tools

Microsoft Entra ID, Azure Portal, Microsoft Authenticator, Microsoft Graph PowerShell, security groups, enterprise applications, sign in logs and audit logs.

## Employee onboarding

I created Maya's account, configured her profile and added her to the HR security group. This gave me practical experience with identity provisioning and departmental access management.

## Department transfer

I simulated a transfer from HR to Finance. I updated her profile, removed her HR group membership and added her to the Finance security group. This exercise showed me why access should be reviewed whenever an employee changes responsibilities.

## Authentication and monitoring

I registered authentication methods using Microsoft Authenticator and reviewed sign in activity and authentication details in Entra ID. I learned how these records help administrators understand authentication activity. I reviewed the authentication details of a successful sign in using an OATH verification code, as well as an earlier event requiring MFA. These records helped me distinguish registration from actual authentication.

## PowerShell

I set up Microsoft Graph PowerShell and worked with scripting for identity administration. This helped me understand how repetitive identity tasks can be supported through the command line. I prepared an access verification and CSV reporting script as a next step. I have not verified the full script execution yet.

## Employee offboarding

When Maya left the fictional organization, I disabled her account, revoked her sign in sessions, removed her security group memberships and removed her enterprise application assignment. I retained the disabled account and reviewed audit logs to confirm successful administrative changes.

The administrative actions were verified in the portal. A separate blocked sign in test was not documented.

## Evidence

I included selected screenshots below. The [complete evidence walkthrough](screenshots/README.md) contains 25 screenshots, organized by onboarding, department transfer, authentication and monitoring, PowerShell setup, and offboarding. Images are cropped or redacted to protect personal information and directory identifiers.

### Previous group membership removed

![Previous group membership removed](screenshots/03_HR_removal.png)

### Account before offboarding

![Account before offboarding](screenshots/09_Enabled_account.png)

### Account disabled

![Account disabled](screenshots/10_Disabled_account.png)

### Successful session revocation notification

![Successful session revocation notification](screenshots/11_Session_revocation.png)

### No remaining group memberships

![No remaining group memberships](screenshots/12_Group_removal.png)

### No remaining application assignments

![No remaining application assignments](screenshots/13_Application_removal.png)

### Successful administrative audit events

![Successful administrative audit events](screenshots/14_Audit_verification.png)

## What I learned

The biggest lesson for me was that IAM is not just about creating accounts and granting access. It is also about making sure permissions remain appropriate as people change roles and removing access when they leave. I gained practical experience with least privilege, identity provisioning, access removal and administrative auditing.

This was a personal learning project using fictional employee information, not a production environment.
