# 🖥️ Lab 11 – Active Directory IAM Administration & PowerShell Automation

**Windows Server 2022 • Active Directory • IAM • PowerShell • User Provisioning • Security Groups • Access Reviews**

This lab demonstrates managing the identity and access lifecycle within an Active Directory environment using both graphical administration tools and PowerShell automation.

The lab covers user provisioning, department-based access management, security group administration, access review reporting, and employee account deprovisioning.

---

## 📁 **01-Domain_and_OU_Configuration**

**Screenshots:** [View Domain and OU Configuration](./01-Domain_and_OU_Configuration/)
### **Actions Performed:**

- Configured Windows Server 2022 virtual machine (`APEX-DC01`)
- Installed Active Directory Domain Services (AD DS)
- Promoted server to a Domain Controller for `apex.local`
- Configured internal lab network using VirtualBox
- Configured server network settings:
  - **IPv4 Address:** 192.168.10.10
  - **Subnet Mask:** 255.255.255.0
- Verified domain configuration using PowerShell
- Confirmed DNS and NTDS services were running

Created organizational units:

- `_Groups`
- `_Users`
- `_Workstations`
- `_Servers`

Created department OUs under `_Users`:

- Finance
- Human Resources
- Information Technology
- Operations

---

## 📁 **02-Security_Groups_and_User_Provisioning**

**Screenshots:** [View Security Groups and User Provisioning](./02-Security_Groups_and_User_Provisioning/)

### **Actions Performed:**

- Created department-based Active Directory security groups:
  - **GG_Finance**
  - **GG_HR**
  - **GG_IT**
  - **GG_Operations**
- Created and organized employee accounts:
  - James Carter
  - Michael Brooks
  - Sarah Mitchell
  - David Wilson
  - Olivia Bennett
- Assigned users to their respective department security groups
- Used PowerShell Active Directory cmdlets to create and manage accounts
- Configured user properties, including:
  - First and last name
  - SamAccountName
  - User Principal Name
  - Department
  - Organizational Unit

---

## 📁 **03-PowerShell_IAM_Administration**

**Screenshots:** [View PowerShell IAM Administration](./03-PowerShell_IAM_Administration/)

### **Actions Performed:**

- Imported the Active Directory PowerShell module
- Retrieved domain and Domain Controller information
- Queried users and security group memberships
- Created a new user account using `New-ADUser`
- Assigned department attributes using `Set-ADUser`
- Added and removed users from security groups
- Moved user accounts between organizational units using `Move-ADObject`
- Verified account attributes and group memberships

PowerShell cmdlets utilized:

- `Get-ADUser`
- `New-ADUser`
- `Set-ADUser`
- `Get-ADGroup`
- `Add-ADGroupMember`
- `Remove-ADGroupMember`
- `Move-ADObject`
- `Disable-ADAccount`

---

## 📁 **04-NTFS_Department_Access**

**Screenshots:** [View NTFS Department Access](./04-NTFS_Department_Access/)

### **Actions Performed:**

Created department folders under `C:\CompanyData`:

- Finance
- HR
- IT
- Operations

Configured NTFS permissions using Active Directory security groups:

| **Folder** | **Security Group** | **Permission** |
|---|---|---|
| Finance | GG_Finance | Modify |
| HR | GG_HR | Modify |
| IT | GG_IT | Modify |
| Operations | GG_Operations | Modify |

Additional configuration:

- Reviewed and configured NTFS permission inheritance
- Removed unnecessary permission entries
- Assigned department-based access through security groups
- Used Advanced Security Settings to inspect permissions
- Used Effective Access to evaluate user-level permissions

---

## 📁 **05-IAM_Access_Review_and_Reporting**

**Screenshots:** [View IAM Access Review and Reporting](./05-IAM_Access_Review_and_Reporting/)

### **Actions Performed:**

- Retrieved Active Directory user information using PowerShell
- Audited account status and department attributes
- Retrieved security group membership information
- Created an IAM access review report
- Exported user and access information to CSV format
- Verified the exported report was successfully generated

**Report generated:** `IAM_Access_Review.csv`

Report included:

- Employee name
- SamAccountName
- Department
- Account enabled status
- Security group membership

---

## 📁 **06-Account_Deprovisioning**

**Screenshots:** [View Account Deprovisioning](./06-Account_Deprovisioning/)

### **Actions Performed:**

Simulated employee offboarding for **David Wilson**.

- Created a dedicated `_Disabled Users` organizational unit
- Retrieved and verified the employee's Active Directory account
- Disabled the user account using `Disable-ADAccount`
- Removed the user from `GG_Operations`
- Moved the account into `_Disabled Users`
- Verified the account was disabled
- Confirmed the account no longer had security group memberships

Final verification confirmed:

- **Account:** David Wilson
- **Enabled:** False
- **Department:** Operations
- **Organizational Unit:** `_Disabled Users`
- **Group Membership:** Empty

---

## 📁 **07-Final_IAM_Audit**

**Screenshots:** [View Final IAM Audit](./07-Final_IAM_Audit/)
### **Actions Performed:**

- Performed a final Active Directory user audit
- Queried all users remaining in the active `_Users` OU
- Verified account status and department attributes
- Confirmed remaining employee accounts were enabled
- Confirmed the deprovisioned account was no longer in the active Users OU

Final audit confirmed four active employee accounts:

- James Carter
- Michael Brooks
- Sarah Mitchell
- Olivia Bennett

---

## 🎯 **Final Result**

This lab demonstrates an enterprise-style Active Directory identity and access management workflow.

Skills demonstrated:

- Active Directory domain administration
- Organizational Unit management
- User provisioning and deprovisioning
- Security group administration
- PowerShell automation
- Department-based access management
- NTFS permission configuration
- IAM access reviews and CSV reporting
- Employee offboarding procedures
- Account status and access verification

This project demonstrates practical IAM and Windows administration skills applicable to:

- IAM Analyst
- Active Directory Administrator
- Junior Systems Administrator
- Microsoft Entra ID Administrator
- IT Support / Infrastructure Engineer
