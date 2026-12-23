# Lab evidence

This walkthrough includes 25 screenshots from my personal Microsoft Entra ID identity lifecycle lab. I cropped or covered personal details, tenant identifiers and network information before sharing. Maya Patel is a fictional employee.

The PowerShell screenshot shows the draft, not a verified completed automation run.

## Joiner: Employee onboarding

### Account creation review

![Account creation review](01_User_creation_review.png)

### New employee in the directory

![New employee in the directory](02_Account_created.png)

### HR security group configuration

![HR security group configuration](04_HR_group_configuration.png)

### HR membership verified

![HR membership verified](05_HR_group_membership.png)

### Successful group creation and assignment events

![Successful group creation and assignment events](06_HR_audit_events.png)

### Group name in audit log details

![Group name in audit log details](07_HR_audit_modified_properties.png)

## Mover: HR to Finance

### Department and job title updated

![Department and job title updated](08_Department_transfer_profile.png)

### Previous HR access removed

![Previous HR access removed](03_HR_removal.png)

### Finance security group configuration

![Finance security group configuration](15_Finance_group_configuration.png)

### Finance group membership

![Finance group membership](16_Finance_group_membership.png)

### Only Finance group remains

![Only Finance group remains](17_Finance_access_verified.png)

## Authentication and monitoring

### No authentication methods before registration

![No authentication methods before registration](18_Authentication_before_registration.png)

### OATH method registered

![OATH method registered](19_Authentication_method_registered.png)

### Success, failure and interrupted sign ins

![Success, failure and interrupted sign ins](20_Sign_in_activity.png)

### Authentication details showing MFA required

![Authentication details showing MFA required](21_MFA_required_event.png)

### Successful sign in

![Successful sign in](22_Successful_sign_in.png)

### Authentication details showing successful OATH verification

![Authentication details showing successful OATH verification](23_MFA_success_event.png)

## PowerShell setup and draft

### Microsoft Graph modules installed

![Microsoft Graph modules installed](24_Graph_modules_installed.png)

### Draft script for group membership verification and CSV reporting; execution not verified

![Draft script for group membership verification and CSV reporting; execution not verified](25_PowerShell_access_report_draft.png)

## Leaver: Employee offboarding

### Account enabled before offboarding

![Account enabled before offboarding](09_Enabled_account.png)

### Account disabled

![Account disabled](10_Disabled_account.png)

### Sign in sessions revoked

![Sign in sessions revoked](11_Session_revocation.png)

### No remaining group memberships

![No remaining group memberships](12_Group_removal.png)

### Enterprise application assignment removed

![Enterprise application assignment removed](13_Application_removal.png)

### Administrative audit events show success

![Administrative audit events show success](14_Audit_verification.png)
