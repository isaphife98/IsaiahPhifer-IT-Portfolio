# Lab 11 – Active Directory IAM Administration & PowerShell Automation

**Environment:** Windows Server 2022 · Active Directory Domain Services · DNS · PowerShell · NTFS · IAM

**Domain:** `apex.local` · **Domain controller:** `APEX-DC01` · **Lab network:** `IAM-LAB`

## Overview

This lab demonstrates a small Active Directory identity lifecycle workflow: domain setup, organizational unit and security-group design, user provisioning, PowerShell administration, department file access, access-review reporting, offboarding, and a final account audit.

## Evidence and Walkthrough

### 01 – Domain and OU Configuration

Installed the AD DS role, promoted the Windows Server 2022 host to a domain controller, and verified the `apex.local` domain and DNS/NTDS services.

![Domain and OU Configuration Screenshot 1](./01-Domain_and_OU_Configuration/01_Screenshot_01.webp)

![Domain and OU Configuration Screenshot 2](./01-Domain_and_OU_Configuration/01_Screenshot_02.webp)

![Domain and OU Configuration Screenshot 3](./01-Domain_and_OU_Configuration/01_Screenshot_03.webp)

![Domain and OU Configuration Screenshot 4](./01-Domain_and_OU_Configuration/01_Screenshot_04.webp)

### 02 – Security Groups and User Provisioning

Created department OUs and security groups, provisioned sample user accounts, and assigned users to their department groups.

**[View all Security Groups and User Provisioning screenshots](./02-Security_Groups_and_User_Provisioning/)**

![Department Security Groups](./02-Security_Groups_and_User_Provisioning/02_Department_Security_Groups.webp)

![Sarah Mitchell Group Membership](./02-Security_Groups_and_User_Provisioning/09_Sarah_Mitchell_Group_Membership.webp)

### 03 – PowerShell IAM Administration

Used PowerShell to query users, groups, organizational units, and account attributes, and to create or update identity objects.

**[View all PowerShell IAM Administration screenshots](./03-PowerShell_IAM_Administration/)**

![User and Group Inventory](./03-PowerShell_IAM_Administration/02_User_and_Group_Inventory.webp)

![User and Group Administration Commands](./03-PowerShell_IAM_Administration/11_User_and_Group_Administration_Commands.webp)

### 04 – NTFS Department Access

Created department data folders, configured group-based NTFS permissions, and used Effective Access to review representative access outcomes.

**[View all NTFS Department Access screenshots](./04-NTFS_Department_Access/)**

![Finance Folder NTFS Permissions](./04-NTFS_Department_Access/02_Finance_Folder_NTFS_Permissions.webp)

![Finance Effective Access Permissions](./04-NTFS_Department_Access/08_Finance_Effective_Access_Permissions.webp)

### 05 – IAM Access Review and Reporting

Generated a PowerShell-based CSV inventory containing user names, account names, department, enabled status, and group membership.

**[View all IAM Access Review and Reporting screenshots](./05-IAM_Access_Review_and_Reporting/)**

![CSV Access Review Report Generation](./05-IAM_Access_Review_and_Reporting/06_CSV_Access_Review_Report_Generation.webp)

![CSV Report Opened for Inspection](./05-IAM_Access_Review_and_Reporting/08_CSV_Report_Opened_for_Inspection.webp)

*Note: The CSV report was created inside the Windows Server VM and must be added separately if you want the actual report available in this repository.*

### 06 – Account Deprovisioning

Simulated an employee offboarding workflow for David Wilson: disabled the account, removed department group membership, and moved the account to the Disabled Users OU.

**[View all Account Deprovisioning screenshots](./06-Account_Deprovisioning/)**

![Disable David Wilson Account](./06-Account_Deprovisioning/03_Disable_David_Wilson_Account.webp)

![Verify Offboarding Status and OU](./06-Account_Deprovisioning/05_Verify_Offboarding_Status_and_OU.webp)

### 07 – Final IAM Audit

Queried the disabled account and verified the remaining enabled users in the active Users OU.

**[View all Final IAM Audit screenshots](./07-Final_IAM_Audit/)**

![Offboarded Account Attribute Verification](./07-Final_IAM_Audit/04_Offboarded_Account_Attribute_Verification.webp)

![Active Users Final Audit](./07-Final_IAM_Audit/05_Active_Users_Final_Audit.webp)

## Key Outcomes

- Built and verified the `apex.local` Active Directory domain on `APEX-DC01`.
- Organized identities into department OUs and assigned department security groups.
- Used PowerShell to inspect and manage user, group, and OU objects.
- Applied department-group NTFS permissions and reviewed Effective Access for representative users.
- Generated an IAM access-review CSV with account and group information.
- Simulated offboarding by disabling David Wilson, removing group membership, and moving the account to a dedicated disabled-users OU.
- Verified the final state of the disabled account and remaining active users.

## Repository Structure

- [01 – Domain and OU Configuration](./01-Domain_and_OU_Configuration/)
- [02 – Security Groups and User Provisioning](./02-Security_Groups_and_User_Provisioning/)
- [03 – PowerShell IAM Administration](./03-PowerShell_IAM_Administration/)
- [04 – NTFS Department Access](./04-NTFS_Department_Access/)
- [05 – IAM Access Review and Reporting](./05-IAM_Access_Review_and_Reporting/)
- [06 – Account Deprovisioning](./06-Account_Deprovisioning/)
- [07 – Final IAM Audit](./07-Final_IAM_Audit/)
- [00 – Review Unsorted](./00-Review_Unsorted/) – retained items that could not be confidently categorized.

## Notes

The screenshots document the steps and outputs captured during this lab. The access-review CSV is not included in this screenshot package. Export or copy it from the VM and add it to section 05 if you want the actual CSV file in the repository.

Review the unsorted folder before public release and redact any sensitive information.
