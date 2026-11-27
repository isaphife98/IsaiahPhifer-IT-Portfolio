# Lab 11 – Active Directory IAM Administration & PowerShell Automation

**Environment:** Windows Server 2022 · Active Directory Domain Services · DNS · PowerShell · NTFS · IAM

**Domain:** `apex.local` · **Domain controller:** `APEX-DC01` · **Lab network:** `IAM-LAB`

## Overview

This lab demonstrates a small Active Directory identity lifecycle workflow: domain setup, organizational unit and security-group design, user provisioning, PowerShell administration, department file access, access-review reporting, offboarding, and a final account audit.

## Evidence and walkthrough

### Domain and OU Configuration

Installed the AD DS role, promoted the Windows Server 2022 host to a domain controller, and verified the apex.local domain and DNS/NTDS services.

**[Open all screenshots for this section](./01-Domain_and_OU_Configuration/)**

![Domain and OU Configuration – evidence 1](./01-Domain_and_OU_Configuration/01_Domain_Network_Verification.webp)

![Domain and OU Configuration – evidence 2](./01-Domain_and_OU_Configuration/04_Domain_Controller_and_DNS_Verification.webp)

### Security Groups and User Provisioning

Created department OUs and security groups, provisioned sample user accounts, and assigned users to their department groups.

**[Open all screenshots for this section](./02-Security_Groups_and_User_Provisioning/)**

![Security Groups and User Provisioning – evidence 1](./02-Security_Groups_and_User_Provisioning/02_Department_Security_Groups.webp)

![Security Groups and User Provisioning – evidence 2](./02-Security_Groups_and_User_Provisioning/09_Sarah_Mitchell_Group_Membership.webp)

### PowerShell IAM Administration

Used PowerShell to query users, groups, organizational units, and account attributes, and to create or update identity objects.

**[Open all screenshots for this section](./03-PowerShell_IAM_Administration/)**

![PowerShell IAM Administration – evidence 1](./03-PowerShell_IAM_Administration/02_User_and_Group_Inventory.webp)

![PowerShell IAM Administration – evidence 2](./03-PowerShell_IAM_Administration/11_User_and_Group_Administration_Commands.webp)

### NTFS Department Access

Created department data folders, configured group-based NTFS permissions, and used Effective Access to review representative access outcomes.

**[Open all screenshots for this section](./04-NTFS_Department_Access/)**

![NTFS Department Access – evidence 1](./04-NTFS_Department_Access/02_Finance_Folder_NTFS_Permissions.webp)

![NTFS Department Access – evidence 2](./04-NTFS_Department_Access/08_Finance_Effective_Access_Permissions.webp)

### IAM Access Review and Reporting

Generated a PowerShell-based CSV inventory containing user names, account names, department, enabled status, and group membership. The CSV itself must be added separately from the lab VM if you want it available in the repository.

**[Open all screenshots for this section](./05-IAM_Access_Review_and_Reporting/)**

![IAM Access Review and Reporting – evidence 1](./05-IAM_Access_Review_and_Reporting/06_CSV_Access_Review_Report_Generation.webp)

![IAM Access Review and Reporting – evidence 2](./05-IAM_Access_Review_and_Reporting/08_CSV_Report_Opened_for_Inspection.webp)

### Account Deprovisioning

Simulated an employee offboarding workflow for David Wilson: disabled the account, removed department group membership, and moved the account to the Disabled Users OU.

**[Open all screenshots for this section](./06-Account_Deprovisioning/)**

![Account Deprovisioning – evidence 1](./06-Account_Deprovisioning/03_Disable_David_Wilson_Account.webp)

![Account Deprovisioning – evidence 2](./06-Account_Deprovisioning/05_Verify_Offboarding_Status_and_OU.webp)

### Final IAM Audit

Queried the disabled account and verified the remaining enabled users in the active Users OU.

**[Open all screenshots for this section](./07-Final_IAM_Audit/)**

![Final IAM Audit – evidence 1](./07-Final_IAM_Audit/04_Offboarded_Account_Attribute_Verification.webp)

![Final IAM Audit – evidence 2](./07-Final_IAM_Audit/05_Active_Users_Final_Audit.webp)

## Key outcomes

- Built and verified the `apex.local` Active Directory domain on `APEX-DC01`.
- Organized identities into department OUs and assigned department security groups.
- Used PowerShell to inspect and manage user, group, and OU objects.
- Applied department-group NTFS permissions and reviewed Effective Access for representative users.
- Generated an IAM access-review CSV with account and group information.
- Simulated offboarding by disabling David Wilson, removing group membership, and moving the account to a dedicated disabled-users OU.
- Verified the final state of the disabled account and remaining active users.

## Repository structure

- [01 – Domain and OU Configuration](./01-Domain_and_OU_Configuration/)
- [02 – Security Groups and User Provisioning](./02-Security_Groups_and_User_Provisioning/)
- [03 – PowerShell IAM Administration](./03-PowerShell_IAM_Administration/)
- [04 – NTFS Department Access](./04-NTFS_Department_Access/)
- [05 – IAM Access Review and Reporting](./05-IAM_Access_Review_and_Reporting/)
- [06 – Account Deprovisioning](./06-Account_Deprovisioning/)
- [07 – Final IAM Audit](./07-Final_IAM_Audit/)
- [00 – Review Unsorted](./00-Review_Unsorted/) – retained items that could not be confidently categorized from the available image evidence.

## Notes

The screenshots document the steps and outputs captured during this lab. The access-review CSV was created inside the Windows Server VM and is **not included** in this screenshot package; export or copy it from the VM and add it to section 05 if you want the actual CSV file in the repository. Review the unsorted folder before public release and redact any sensitive information.
