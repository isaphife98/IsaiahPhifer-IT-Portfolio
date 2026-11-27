# Lab 11 – Active Directory IAM Administration & PowerShell Automation

**Environment:** Windows Server 2022 · Active Directory Domain Services · DNS · PowerShell · NTFS · Identity and Access Management

**Domain:** `apex.local`  
**Domain Controller:** `APEX-DC01`  
**Network:** `IAM-LAB`  
**Server IP:** `192.168.10.10`

## Overview

This lab demonstrates an Active Directory identity lifecycle workflow using Windows Server 2022 and PowerShell.

The project covers domain controller configuration, organizational unit design, security group management, user provisioning, NTFS permissions, access review reporting, employee offboarding, and final account verification.

---

## 01 – Domain and OU Configuration

Installed and configured Active Directory Domain Services, promoted the server to a domain controller, and verified the domain and supporting services.

**Screenshot Evidence**

- [Domain Network Verification](./01-Domain_and_OU_Configuration/01_Domain_Network_Verification.webp)
- [AD DS Installation Progress](./01-Domain_and_OU_Configuration/02_AD_DS_Installation_Progress.webp)
- [Active Directory Domain Configuration](./01-Domain_and_OU_Configuration/03_Active_Directory_Domain_Configuration.webp)
- [Domain Controller and DNS Verification](./01-Domain_and_OU_Configuration/04_Domain_Controller_and_DNS_Verification.webp)

## 02 – Security Groups and User Provisioning

Created department organizational units and security groups. Provisioned sample employee accounts and assigned users to their appropriate department groups.

**Screenshot Evidence**

- [Active Directory OU and Group Console](./02-Security_Groups_and_User_Provisioning/01_Active_Directory_OU_and_Group_Console.webp)
- [Department Security Groups](./02-Security_Groups_and_User_Provisioning/02_Department_Security_Groups.webp)
- [James Carter User Creation](./02-Security_Groups_and_User_Provisioning/03_User_Creation_James_Carter.webp)
- [Michael Brooks User Creation](./02-Security_Groups_and_User_Provisioning/04_User_Creation_Michael_Brooks.webp)
- [Sarah Mitchell User Creation](./02-Security_Groups_and_User_Provisioning/05_User_Creation_Sarah_Mitchell.webp)
- [David Wilson User Creation](./02-Security_Groups_and_User_Provisioning/06_User_Creation_David_Wilson.webp)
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

## 03 – PowerShell IAM Administration

Used PowerShell to query and manage Active Directory users, groups, organizational units, account attributes, and group memberships.

**Screenshot Evidence**

- [PowerShell Group and User Query](./03-PowerShell_IAM_Administration/01_PowerShell_Group_and_User_Query.webp)
- [User and Group Inventory](./03-PowerShell_IAM_Administration/02_User_and_Group_Inventory.webp)
- [Group Membership Inventory](./03-PowerShell_IAM_Administration/03_Group_Membership_Inventory.webp)
- [Domain and Organizational Unit Query](./03-PowerShell_IAM_Administration/04_Domain_And_Organizational_Unit_Query.webp)
- [PowerShell User Provisioning](./03-PowerShell_IAM_Administration/05_PowerShell_User_Provisioning.webp)
- [New User and Attribute Configuration](./03-PowerShell_IAM_Administration/06_New_User_and_Attribute_Configuration.webp)
- [Organizational Unit and Group Query](./03-PowerShell_IAM_Administration/07_Organizational_Unit_and_Group_Query.webp)
- [User Attribute and Group Verification](./03-PowerShell_IAM_Administration/08_User_Attribute_and_Group_Verification.webp)
- [User Department and Group Properties](./03-PowerShell_IAM_Administration/09_User_Department_and_Group_Properties.webp)
- [User Distinguished Name Query](./03-PowerShell_IAM_Administration/10_User_Distinguished_Name_Query.webp)
- [User and Group Administration Commands](./03-PowerShell_IAM_Administration/11_User_and_Group_Administration_Commands.webp)

## 04 – NTFS Department Access

Created department-specific folders and configured NTFS permissions using Active Directory security groups. Used Effective Access to examine representative user permissions.

**Screenshot Evidence**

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

## 05 – IAM Access Review and Reporting

Created a PowerShell-based access review report to inventory user accounts, departments, enabled status, and security group membership. Exported the results to CSV.

**Screenshot Evidence**

- [PowerShell Access Review Query](./05-IAM_Access_Review_and_Reporting/01_PowerShell_Access_Review_Query.webp)
- [Access Review User Inventory](./05-IAM_Access_Review_and_Reporting/02_Access_Review_User_Inventory_Output.png)
- [Access Review Report Export Command](./05-IAM_Access_Review_and_Reporting/03_Access_Review_Report_Export_Command.webp)
- [Department and Group Attribute Review](./05-IAM_Access_Review_and_Reporting/04_Department_and_Group_Attribute_Review.webp)
- [User Department Summary](./05-IAM_Access_Review_and_Reporting/05_User_Department_Summary.webp)
- [CSV Access Review Report Generation](./05-IAM_Access_Review_and_Reporting/06_CSV_Access_Review_Report_Generation.webp)
- [CSV Export and File Verification](./05-IAM_Access_Review_and_Reporting/07_CSV_Export_and_File_Verification.webp)
- [CSV Report Opened for Inspection](./05-IAM_Access_Review_and_Reporting/08_CSV_Report_Opened_for_Inspection.webp)

## 06 – Account Deprovisioning

Simulated an employee offboarding process for David Wilson. Disabled the account, removed department group membership, and moved the account into a dedicated Disabled Users OU.

**Screenshot Evidence**

- [Create Disabled Users OU](./06-Account_Deprovisioning/01_Create_Disabled_Users_OU.webp)
- [David Wilson Pre-Offboarding State](./06-Account_Deprovisioning/02_David_Wilson_Pre_Offboarding_State.webp)
- [Disable David Wilson Account](./06-Account_Deprovisioning/03_Disable_David_Wilson_Account.webp)
- [Remove Group Membership and Move Account](./06-Account_Deprovisioning/04_Remove_Group_Membership_and_Move_Account.webp)
- [Verify Offboarding Status and OU](./06-Account_Deprovisioning/05_Verify_Offboarding_Status_and_OU.webp)
- [Offboarding Procedure Notes](./06-Account_Deprovisioning/06_Offboarding_Procedure_Notes.webp)

## 07 – Final IAM Audit

Performed a final Active Directory audit to verify the disabled account's status and confirm the remaining active user accounts.

**Screenshot Evidence**

- [Final Account Audit Query](./07-Final_IAM_Audit/01_Final_Account_Audit_Query.webp)
- [Final Audit Command Confirmation](./07-Final_IAM_Audit/02_Final_Audit_Command_Confirmation.webp)
- [David Wilson Disabled and Moved](./07-Final_IAM_Audit/03_David_Wilson_Disabled_and_Moved.webp)
- [Offboarded Account Attribute Verification](./07-Final_IAM_Audit/04_Offboarded_Account_Attribute_Verification.webp)
- [Active Users Final Audit](./07-Final_IAM_Audit/05_Active_Users_Final_Audit.webp)

---

## Key Skills Demonstrated

- Active Directory Domain Services installation and configuration
- Domain controller and DNS verification
- Organizational unit and security group administration
- User account provisioning and attribute management
- PowerShell-based identity administration
- NTFS permissions and Effective Access review
- IAM access inventory and CSV reporting
- Employee account deprovisioning
- Account status and group membership auditing

## Repository Structure

- [01 – Domain and OU Configuration](./01-Domain_and_OU_Configuration/)
- [02 – Security Groups and User Provisioning](./02-Security_Groups_and_User_Provisioning/)
- [03 – PowerShell IAM Administration](./03-PowerShell_IAM_Administration/)
- [04 – NTFS Department Access](./04-NTFS_Department_Access/)
- [05 – IAM Access Review and Reporting](./05-IAM_Access_Review_and_Reporting/)
- [06 – Account Deprovisioning](./06-Account_Deprovisioning/)
- [07 – Final IAM Audit](./07-Final_IAM_Audit/)
- [00 – Review Unsorted](./00-Review_Unsorted/)

## Notes

This project was completed in a VirtualBox Windows Server 2022 lab environment using sample employee accounts.

The CSV access-review report was generated inside the virtual machine. The actual CSV file is not included in this screenshot collection and can be added separately to the reporting folder.
