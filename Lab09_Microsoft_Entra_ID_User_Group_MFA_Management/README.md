# 🖥️ Lab 09 – Microsoft Entra ID (Azure AD) Helpdesk Lab: Users, Groups, MFA & Sign-In Troubleshooting
Microsoft Entra ID • User Management • Security Groups • MFA • Password Reset • Sign-in Logs

This lab simulates common Tier 1 Helpdesk identity tasks using Microsoft Entra ID: creating users, managing access with security groups, enforcing MFA re-registration, and troubleshooting sign-in issues using sign-in logs.

> Note: This was completed in a personal test tenant. Tenant/domain naming may differ from enterprise environments, but the identity workflows and troubleshooting steps are the same.

---

## 📁 screenshots
All primary screenshots stored in: `screenshots/`

---

## 📁 01-User_Provisioning
Actions Performed:
- Verified users section and existing accounts in the tenant
- Created internal users for HR, Sales, and IT Support

✅ Screenshot Proof:
[![Step 01](https://img.shields.io/badge/Step%2001-Users%20Overview-blue)](screenshots/Step01_Users_Overview.png)
[![Step 03](https://img.shields.io/badge/Step%2003-Create%20Jordan%20HR-blue)](screenshots/Step03_Create_Jordan_HR_User.png)
[![Step 11](https://img.shields.io/badge/Step%2011-Create%20Sales%20User-blue)](screenshots/Step11_Create_Sales_User.png)
[![Step 08](https://img.shields.io/badge/Step%2008-Create%20IT%20Support%20User-blue)](screenshots/Step08_Create_IT_Support_User.png)
[![Step 06](https://img.shields.io/badge/Step%2006-All%20Users%20Created-blue)](screenshots/Step06_All_Users_Created.png)

---

## 📁 02-Group_Based_Access_Control
Actions Performed:
- Created security groups:
  - `HR-Access`
  - `IT-Support`
- Added the correct users to each group to simulate role-based access
- Verified membership from the user view

✅ Screenshot Proof:
[![Step 02A](https://img.shields.io/badge/Step%2002-Group%20Form-blue)](screenshots/Step02_HR_Access_Group_Form.png)
[![Step 02B](https://img.shields.io/badge/Step%2002-Create%20HR--Access-blue)](screenshots/Step02_Create_HR_Access_Group.png)
[![Step 09](https://img.shields.io/badge/Step%2009-Create%20IT--Support%20Group-blue)](screenshots/Step09_Create_IT_Support_Group.png)
[![Step 04](https://img.shields.io/badge/Step%2004-Add%20Jordan%20to%20HR--Access-blue)](screenshots/Step04_Add_JordanHR_To_HR_Access_Group.png)
[![Step 10](https://img.shields.io/badge/Step%2010-Add%20IT%20Support%20to%20IT--Support-blue)](screenshots/Step10_Add_ITSupport_To_IT_Group.png)
[![Step 04V](https://img.shields.io/badge/Step%2004-Verify%20Jordan%20Group%20Membership-blue)](screenshots/Step04_JordanHR_Group_Membership_Verified.png)

---

## 📁 03-MFA_Enforcement_And_Reset
Actions Performed:
- Reviewed user authentication methods
- Forced MFA re-registration for Jordan HR (common Helpdesk fix)
- Reset Jordan HR password (common Tier 1 ticket)

✅ Screenshot Proof:
[![Step 05A](https://img.shields.io/badge/Step%2005-Authentication%20Methods-blue)](screenshots/Step05_JordanHR_Authentication_Methods.png)
[![Step 05B](https://img.shields.io/badge/Step%2005-Require%20MFA%20Re--Register-blue)](screenshots/Step05_Require_MFA_ReRegistration_JordanHR.png)
[![Step 07](https://img.shields.io/badge/Step%2007-Password%20Reset-blue)](screenshots/Step07_Reset_JordanHR_Password.png)

---

## 📁 04-SignIn_Troubleshooting_Logs
Actions Performed:
- Triggered and confirmed failed sign-in attempts for Jordan HR (MFA-related)
- Reviewed sign-in logs to validate failures and support troubleshooting

✅ Screenshot Proof:
[![Step 12](https://img.shields.io/badge/Step%2012-Sign--In%20Logs%20Overview-blue)](screenshots/Step12_SignIn_Logs_Overview.png)
[![Step 06](https://img.shields.io/badge/Step%2006-Jordan%20Sign--In%20Failure-blue)](screenshots/Step06_JordanHR_SignIn_Failure_Log.png)

---

## 🎯 Final Result
This lab demonstrates Helpdesk-ready Microsoft Entra ID workflows:

- Internal user provisioning (HR, Sales, IT Support)
- Security group creation and group-based access assignments
- MFA re-registration enforcement and password reset workflows
- Sign-in failure investigation using Entra ID sign-in logs

---

## 🧠 Resume-Ready Skills Demonstrated
- Microsoft Entra ID (Azure AD) administration
- User lifecycle management (create/reset/manage)
- Security groups & role-based access concepts
- MFA troubleshooting and remediation
- Sign-in log analysis for authentication issues

---

## 📁 extras
Extra screenshots (tenant setup / enrollment prompts / misc) stored in: `extras/`  
These are not required for the main lab story, but kept for completeness.
