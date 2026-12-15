# 🖥️ Lab 10 – Microsoft Intune Endpoint Management & Enrollment Troubleshooting

Microsoft Intune • Microsoft Entra ID • Device Enrollment • MDM Troubleshooting

## Overview
This lab demonstrates enrolling a Windows device into Microsoft Entra ID, validating visibility in Microsoft Intune, and troubleshooting Intune MDM enrollment limitations caused by licensing constraints.

---

## 📁 Screenshots
[View all screenshots](./screenshots/)

---

## Steps Completed

### Step 01 – Intune Admin Center Access
- Logged into Microsoft Intune Admin Center
- Reviewed Devices overview dashboard

📸 [View Intune Admin Center Overview](./screenshots/Step01_Intune_Admin_Center_Overview.png)

### Step 02 – Windows Device Enrollment
- Connected device via **Access work or school**
- Signed in with Entra ID user

📸 [View Windows Device Enrollment](./screenshots/Step02_Device_Enrollment_WorkAccess.png)

### Step 03 – Device Visibility Verification
- Confirmed device appeared under user devices
- Verified Entra registration

📸 [View Device Visibility Verification](./screenshots/Step03_Device_Visible_In_Intune.png)

### Step 04 – Auto-Enrollment Troubleshooting
- Attempted Intune automatic enrollment
- Identified missing Intune service principal
- Determined licensing dependency

📸 [View Auto-Enrollment Error](./screenshots/Step04_Intune_AutoEnrollment_ServicePrincipal_Error.png)

### Step 05 – Windows Devices View Validation
- Validated Windows devices view behavior
- Confirmed expected error in unlicensed tenant

📸 [View Windows Devices Error](./screenshots/Step05_Intune_Windows_Devices_View_Error.png)

---

## 🎯 Final Result
- Windows device successfully registered with Entra ID
- Intune enrollment limitations identified and documented
- Realistic enterprise troubleshooting scenario completed
