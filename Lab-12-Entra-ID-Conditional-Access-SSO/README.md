# Lab 12 – Microsoft Entra ID Conditional Access & SAML SSO

**Environment:** Microsoft Entra ID · Enterprise Applications · SAML 2.0 · Conditional Access · MFA · Sign-in Logs

## Overview

This lab demonstrates group-based application access, SAML federation, and safe evaluation of a Conditional Access MFA policy using a test identity in a lab tenant.

## 01 – User and Group Configuration

Created a test identity, Jordan Miller, and organized Finance access through the SG-Finance-Users security group.

**Individual screenshot evidence**

- [User Creation](./01-User_and_Group_Configuration/01_User_Creation.webp)
- [User License Configuration](./01-User_and_Group_Configuration/02_User_License_Configuration.webp)
- [Finance Security Group](./01-User_and_Group_Configuration/03_Finance_Security_Group.webp)
- [Finance Group Membership](./01-User_and_Group_Configuration/04_Finance_Group_Membership.webp)

[Browse all files in User and Group Configuration](./01-User_and_Group_Configuration/)

## 02 – Enterprise Application Assignment

Added Microsoft Entra SAML Toolkit from the application gallery and configured group-based application access.

**Individual screenshot evidence**

- [Enterprise Application Gallery](./02-Enterprise_Application_Assignment/01_Enterprise_Application_Gallery.webp)
- [Application Group Assignment](./02-Enterprise_Application_Assignment/02_Application_Group_Assignment.webp)
- [Enterprise Application Properties](./02-Enterprise_Application_Assignment/03_Enterprise_Application_Properties.webp)

[Browse all files in Enterprise Application Assignment](./02-Enterprise_Application_Assignment/)

## 03 – SAML SSO Configuration

Configured SAML identity provider endpoints, uploaded the raw signing certificate, and updated the reply and sign-on URLs using the generated connection.

**Individual screenshot evidence**

- [Entra SAML Certificate and Configuration](./03-SAML_SSO_Configuration/01_Entra_SAML_Certificate_and_Configuration.webp)
- [Toolkit Identity Provider Configuration](./03-SAML_SSO_Configuration/02_Toolkit_Identity_Provider_Configuration.webp)
- [Generated SAML Connection](./03-SAML_SSO_Configuration/03_Generated_SAML_Connection.webp)
- [Final Basic SAML Configuration](./03-SAML_SSO_Configuration/04_Final_Basic_SAML_Configuration.webp)

[Browse all files in SAML SSO Configuration](./03-SAML_SSO_Configuration/)

## 04 – Conditional Access Policy

Created CA-Finance-Require-MFA in report-only mode, targeting selected identities and all resources. Security defaults were flagged by the portal; enforcement was not enabled.

**Individual screenshot evidence**

- [MFA Policy Configuration](./04-Conditional_Access_Policy/01_MFA_Policy_Configuration.webp)
- [Report Only Policy Created](./04-Conditional_Access_Policy/02_Report_Only_Policy_Created.webp)

[Browse all files in Conditional Access Policy](./04-Conditional_Access_Policy/)

## 05 – What If Policy Testing

Simulated Windows browser access to the SAML Toolkit. The positive test returned the MFA policy; the negative test excluded it because of users and groups.

**Individual screenshot evidence**

- [Positive Test Conditions](./05-What_If_Policy_Testing/01_Positive_Test_Conditions.webp)
- [Positive Policy Evaluation](./05-What_If_Policy_Testing/02_Positive_Policy_Evaluation.webp)
- [Negative Test No Applicable Policies](./05-What_If_Policy_Testing/03_Negative_Test_No_Applicable_Policies.webp)
- [Negative Test Exclusion Reason](./05-What_If_Policy_Testing/04_Negative_Test_Exclusion_Reason.webp)

[Browse all files in What If Policy Testing](./05-What_If_Policy_Testing/)

## 06 – SSO Authentication Testing

Verified application visibility in My Apps and tested the service-provider-initiated SAML login. Jordan reached the application without entering another password during that flow.

**Individual screenshot evidence**

- [Jordan My Apps Dashboard](./06-SSO_Authentication_Testing/01_Jordan_My_Apps_Dashboard.webp)
- [SP Initiated SAML Login](./06-SSO_Authentication_Testing/02_SP_Initiated_SAML_Login.webp)
- [Authenticated SAML Toolkit Session](./06-SSO_Authentication_Testing/03_Authenticated_SAML_Toolkit_Session.webp)

[Browse all files in SSO Authentication Testing](./06-SSO_Authentication_Testing/)

## 07 – Sign In Logs and Final Validation

Reviewed successful application sign-ins and confirmed the MFA grant control appeared in the report-only evaluation. The result text is truncated in the screenshot; actual MFA enforcement was not tested.

**Individual screenshot evidence**

- [Successful Enterprise App Sign In](./07-Sign_In_Logs_and_Final_Validation/01_Successful_Enterprise_App_Sign_In.webp)
- [Conditional Access Report Only Validation](./07-Sign_In_Logs_and_Final_Validation/02_Conditional_Access_Report_Only_Validation.webp)

[Browse all files in Sign In Logs and Final Validation](./07-Sign_In_Logs_and_Final_Validation/)

## Key outcomes

- Configured a SAML enterprise application and group-based access.
- Established SAML federation using identity provider endpoints and a signing certificate.
- Created and simulated a report-only MFA policy with positive and negative test cases.
- Verified successful SAML application sign-ins and report-only policy evaluation.

## Troubleshooting and limitations

- Resolved the initial certificate download obstacle and completed the SAML connection.
- Corrected the application reply and sign-on URLs using the generated connection-specific endpoints.
- Initial sign-in logs did not show the policy evaluation; subsequent logs showed the MFA grant control in report-only mode.
- MFA enforcement was not enabled or validated. Report-only testing does not prove an MFA challenge was completed.

## Repository structure

- [01 – User and Group Configuration](./01-User_and_Group_Configuration/)
- [02 – Enterprise Application Assignment](./02-Enterprise_Application_Assignment/)
- [03 – SAML SSO Configuration](./03-SAML_SSO_Configuration/)
- [04 – Conditional Access Policy](./04-Conditional_Access_Policy/)
- [05 – What If Policy Testing](./05-What_If_Policy_Testing/)
- [06 – SSO Authentication Testing](./06-SSO_Authentication_Testing/)
- [07 – Sign In Logs and Final Validation](./07-Sign_In_Logs_and_Final_Validation/)
