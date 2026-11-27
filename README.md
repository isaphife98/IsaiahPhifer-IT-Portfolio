# Lab 11 – Active Directory IAM Administration & PowerShell Automation

**Environment:** Windows Server 2022 · Active Directory Domain Services · DNS · PowerShell · NTFS · IAM  
**Domain:** `apex.local` · **Domain controller:** `APEX-DC01` · **Lab network:** `IAM-LAB` · **Server IP:** `192.168.10.10`

## Overview

This lab demonstrates an Active Directory identity lifecycle workflow: domain setup, organizational unit and security-group design, user provisioning, PowerShell administration, department file access, access-review reporting, offboarding, and a final account audit.

## 01 – Domain and OU Configuration

Installed AD DS, promoted the Windows Server 2022 host to a domain controller, and verified the domain and supporting services.

**Individual screenshot evidence**

- [Domain Network Verification](./01-Domain_and_OU_Configuration/01_Domain_Network_Verification.webp)
- [AD DS Installation Progress](./01-Domain_and_OU_Configuration/02_AD_DS_Installation_Progress.webp)
- [Active Directory Domain Configuration](./01-Domain_and_OU_Configuration/03_Active_Directory_Domain_Configuration.webp)
- [Domain Controller and DNS Verification](./01-Domain_and_OU_Configuration/04_Domain_Controller_and_DNS_Verification.webp)

[Browse all files in Domain and OU Configuration](./01-Domain_and_OU_Configuration/)

## 02 – Security Groups and User Provisioning

Created department OUs and security groups, provisioned sample user accounts, and assigned users to department groups.

**Individual screenshot evidence**

- [Active Directory OU and Group Console](./02-Security_Groups_and_User_Provisioning/01_Active_Directory_OU_and_Group_Console.webp)
- [Department Security Groups](./02-Security_Groups_and_User_Provisioning/02_Department_Security_Groups.webp)
- [User Creation James Carter](./02-Security_Groups_and_User_Provisioning/03_User_Creation_James_Carter.webp)
- [User Creation Michael Brooks](./02-Security_Groups_and_User_Provisioning/04_User_Creation_Michael_Brooks.webp)
- [User Creation Sarah Mitchell](./02-Security_Groups_and_User_Provisioning/05_User_Creation_Sarah_Mitchell.webp)
- [User Creation David Wilson](./02-Security_Groups_and_User_Provisioning/06_User_Creation_David_Wilson.webp)
- [James Carter Group Membership](./02-Security_Groups_and_User_Provisioning/07_James_Carter_Group_Membership.webp)
- [Michael Brooks Group Membership](./02-Security_Groups_and_User_Provisioning/08_Michael_Brooks_Group_Membership.webp)
- [Sarah Mitchell Group Membership](./02-Security_Groups_and_User_Provisioning/09_Sarah_Mitchell_Group_Membership.webp)
- [David Wilson Group Membership](./02-Security_Groups_and_User_Provisioning/10_David_Wilson_Group_Membership.webp)
- [Active Directory Organizational Units](./02-Security_Groups_and_User_Provisioning/11_Active_Directory_Organizational_Units.webp)
- [Department OU Structure](./02-Security_Groups_and_User_Provisioning/12_Department_OU_Structure.webp)
- [Users and Department OUs](./02-Security_Groups_and_User_Provisioning/13_Users_and_Department_OUs.webp)
- [User Account in Department OU](./02-Security_Groups_and_User_Provisioning/14_User_Account_in_Department_OU.webp)
- [ADUC Provisioning View](./02-Security_Groups_and_User_Provisioning/15_ADUC_Provisioning_View.webp)
- [ADUC Group and User View](./02-Security_Groups_and_User_Provisioning/16_ADUC_Group_and_User_View.webp)

[Browse all files in Security Groups and User Provisioning](./02-Security_Groups_and_User_Provisioning/)

## 03 – PowerShell IAM Administration

Used PowerShell to query and manage Active Directory users, groups, OUs, and account attributes.

**Individual screenshot evidence**

- [PowerShell Group and User Query](./03-PowerShell_IAM_Administration/01_PowerShell_Group_and_User_Query.webp)
- [User and Group Inventory](./03-PowerShell_IAM_Administration/02_User_and_Group_Inventory.webp)
- [Group Membership Inventory](./03-PowerShell_IAM_Administration/03_Group_Membership_Inventory.webp)
- [Domain And Organizational Unit Query](./03-PowerShell_IAM_Administration/04_Domain_And_Organizational_Unit_Query.webp)
- [PowerShell User Provisioning](./03-PowerShell_IAM_Administration/05_PowerShell_User_Provisioning.webp)
- [New User and Attribute Configuration](./03-PowerShell_IAM_Administration/06_New_User_and_Attribute_Configuration.webp)
- [Organizational Unit and Group Query](./03-PowerShell_IAM_Administration/07_Organizational_Unit_and_Group_Query.webp)
- [User Attribute and Group Verification](./03-PowerShell_IAM_Administration/08_User_Attribute_and_Group_Verification.webp)
- [User Department and Group Properties](./03-PowerShell_IAM_Administration/09_User_Department_and_Group_Properties.webp)
- [User Distinguished Name Query](./03-PowerShell_IAM_Administration/10_User_Distinguished_Name_Query.webp)
- [User and Group Administration Commands](./03-PowerShell_IAM_Administration/11_User_and_Group_Administration_Commands.webp)

[Browse all files in PowerShell IAM Administration](./03-PowerShell_IAM_Administration/)

## 04 – NTFS Department Access

Created department folders, configured group-based NTFS permissions, and reviewed representative Effective Access results.

**Individual screenshot evidence**

- [Company Department Folders](./04-NTFS_Department_Access/01_Company_Department_Folders.webp)
- [Finance Folder NTFS Permissions](./04-NTFS_Department_Access/02_Finance_Folder_NTFS_Permissions.webp)
- [HR Folder NTFS Permissions](./04-NTFS_Department_Access/03_HR_Folder_NTFS_Permissions.webp)
- [IT Folder NTFS Permissions](./04-NTFS_Department_Access/04_IT_Folder_NTFS_Permissions.webp)
- [Operations Folder NTFS Permissions](./04-NTFS_Department_Access/05_Operations_Folder_NTFS_Permissions.webp)
- [Finance Effective Access Check](./04-NTFS_Department_Access/06_Finance_Effective_Access_Check.webp)
- [Finance Effective Access User View](./04-NTFS_Department_Access/07_Finance_Effective_Access_User_View.webp)
- [Finance Effective Access Permissions](./04-NTFS_Department_Access/08_Finance_Effective_Access_Permissions.webp)
- [Finance Effective Access Review](./04-NTFS_Department_Access/09_Finance_Effective_Access_Review.webp)
- [NTFS Access Denial Check](./04-NTFS_Department_Access/10_NTFS_Access_Denial_Check.webp)
- [Finance Effective Access Evidence](./04-NTFS_Department_Access/11_Finance_Effective_Access_Evidence.webp)
- [NTFS Effective Access Review](./04-NTFS_Department_Access/12_NTFS_Effective_Access_Review.webp)

[Browse all files in NTFS Department Access](./04-NTFS_Department_Access/)

## 05 – IAM Access Review and Reporting

Generated a PowerShell-based CSV inventory containing user names, account names, departments, enabled status, and group membership.

**Individual screenshot evidence**

- [PowerShell Access Review Query](./05-IAM_Access_Review_and_Reporting/01_PowerShell_Access_Review_Query.webp)
- [Access Review User Inventory Output](./05-IAM_Access_Review_and_Reporting/02_Access_Review_User_Inventory_Output.png)
- [Access Review Report Export Command](./05-IAM_Access_Review_and_Reporting/03_Access_Review_Report_Export_Command.webp)
- [Department and Group Attribute Review](./05-IAM_Access_Review_and_Reporting/04_Department_and_Group_Attribute_Review.webp)
- [User Department Summary](./05-IAM_Access_Review_and_Reporting/05_User_Department_Summary.webp)
- [CSV Access Review Report Generation](./05-IAM_Access_Review_and_Reporting/06_CSV_Access_Review_Report_Generation.webp)
- [CSV Export and File Verification](./05-IAM_Access_Review_and_Reporting/07_CSV_Export_and_File_Verification.webp)
- [CSV Report Opened for Inspection](./05-IAM_Access_Review_and_Reporting/08_CSV_Report_Opened_for_Inspection.webp)

[Browse all files in IAM Access Review and Reporting](./05-IAM_Access_Review_and_Reporting/)

## 06 – Account Deprovisioning

Simulated employee offboarding by disabling David Wilson, removing group membership, and moving the account to the Disabled Users OU.

**Individual screenshot evidence**

- [Create Disabled Users OU](./06-Account_Deprovisioning/01_Create_Disabled_Users_OU.webp)
- [David Wilson Pre Offboarding State](./06-Account_Deprovisioning/02_David_Wilson_Pre_Offboarding_State.webp)
- [Disable David Wilson Account](./06-Account_Deprovisioning/03_Disable_David_Wilson_Account.webp)
- [Remove Group Membership and Move Account](./06-Account_Deprovisioning/04_Remove_Group_Membership_and_Move_Account.webp)
- [Verify Offboarding Status and OU](./06-Account_Deprovisioning/05_Verify_Offboarding_Status_and_OU.webp)
- [Offboarding Procedure Notes](./06-Account_Deprovisioning/06_Offboarding_Procedure_Notes.webp)

[Browse all files in Account Deprovisioning](./06-Account_Deprovisioning/)

## 07 – Final IAM Audit

Verified the disabled account and checked the remaining enabled users in the active Users OU.

**Individual screenshot evidence**

- [Final Account Audit Query](./07-Final_IAM_Audit/01_Final_Account_Audit_Query.webp)
- [Final Audit Command Confirmation](./07-Final_IAM_Audit/02_Final_Audit_Command_Confirmation.webp)
- [David Wilson Disabled and Moved](./07-Final_IAM_Audit/03_David_Wilson_Disabled_and_Moved.webp)
- [Offboarded Account Attribute Verification](./07-Final_IAM_Audit/04_Offboarded_Account_Attribute_Verification.webp)
- [Active Users Final Audit](./07-Final_IAM_Audit/05_Active_Users_Final_Audit.webp)

[Browse all files in Final IAM Audit](./07-Final_IAM_Audit/)

## Key skills demonstrated

- Active Directory Domain Services installation and configuration
- Organizational unit and security group administration
- User provisioning and account attribute management
- PowerShell-based identity administration
- NTFS permissions and Effective Access review
- IAM access inventory and CSV reporting
- Employee account deprovisioning
- Account status and group membership auditing

## Additional notes

The lab uses sample employee accounts in a VirtualBox Windows Server 2022 environment. The CSV access-review report was generated inside the virtual machine; the actual CSV file is not included in this screenshot package and can be added separately to the reporting folder.

Screenshots that could not be confidently assigned to a section are retained in [00 – Review Unsorted](./00-Review_Unsorted/).
