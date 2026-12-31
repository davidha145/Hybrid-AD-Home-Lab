# Hybrid AD Home Lab

Syncing my AD domain to Entra ID and enrolling my machine to Intune, setting up a Compliance policy, a Conditional Access, and SSO for Salesforce



---

## Table of contents

1. [Architecture](#1-architecture)
2. [Active Directory and Group Policy](#2-active-directory-and-group-policy)
3. [Entra Cloud Sync](#3-Entra-Cloud-Sync)
4. [Microsoft Entra hybrid join](#4-microsoft-entra-hybrid-join)
5. [Intune enrollment and compliance](#5-intune-enrollment-and-compliance)
6. [Device Configuration](#6-Device-Configuration)
7. [Conditional Access](#7-conditional-access)
8. [Single sign-on to Salesforce using SAML](#8-Single-sign-on-to-Salesforce-using-SAML)

---

## 1. Architecture

<img width="664" height="584" alt="Untitled Diagram" src="https://github.com/user-attachments/assets/89494708-36e6-413b-98ac-4e0c22039178" />

---

## 2. Active Directory and Group Policy

`DHA01` is the name of the machine and `dha.lab.internal` is the name of the forest. With DNS, DHCP, and Routing and Remote Access providing NAT for the Windows 11 VM.
<img width="1577" height="1063" alt="Screenshot 2026-12-19 153441" src="https://github.com/user-attachments/assets/df000a16-fb3a-4acb-8519-8816d8494c10" />


**OU structure**

```
dha.lab.internal
└── My Company
    ├── Administrators   (David Ha (Admin))
    ├── Computers        (DESKTOP-7PEIJ2M)
    └── User             (standard users: David Ha, John Doe)
```

**Logon banner GPO**

The first GPO I have is the interactive logon message.
<img width="1354" height="1013" alt="Screenshot 2026-12-16 144325" src="https://github.com/user-attachments/assets/4917dc43-f699-4ea4-9bad-82fc7296ed0c" />
<img width="1710" height="1425" alt="Screenshot 2026-12-16 144550" src="https://github.com/user-attachments/assets/15d82882-f3c5-420a-bb08-e4ae0e7818a2" />

**MDM**

This GPO is linked to the Computers OU to enroll the devices into Intune. Used for [Step 5](#5-intune-enrollment-and-compliance).
<img width="1710" height="1213" alt="Screenshot 2026-12-16 170758" src="https://github.com/user-attachments/assets/d335b9d4-eacc-49de-898e-15fb34d19a66" />

**Drive Mapping**

Basic drive mapping to a network share I created on my Unraid server.
<img width="1532" height="1048" alt="Screenshot 2026-12-17 145937" src="https://github.com/user-attachments/assets/239c6635-e362-4ddd-9506-5d64ab6f25c4" />
<img width="1505" height="859" alt="Screenshot 2026-12-17 145959" src="https://github.com/user-attachments/assets/339178a4-a7ca-4d3d-ae30-3d497a6c44ff" />

---

## 3. Entra Cloud Sync

Created a dedicated cloud-only admin account and assigned the Hybrid Identity Administrator role. This account is used in place of my personal Microsoft account. 
<img width="1716" height="702" alt="Screenshot 2026-12-16 150310" src="https://github.com/user-attachments/assets/b2376111-8f39-42cc-852b-a861ce744177" />


**AD Domains and Trusts**

Since my domain isn't routable for Entra ID to verify, I created and added a UPN suffix in Active Directory Domains and Trusts.
<img width="673" height="765" alt="1797457874896_image" src="https://github.com/user-attachments/assets/9a09016d-cd7d-4c7a-9bd8-7fe5f605622d" />
<img width="1655" height="959" alt="1797456448896_image" src="https://github.com/user-attachments/assets/943e771a-bd75-41b4-b7ef-069e7e95e10e" />

**Provisioning agent**

The Cloud Sync agent running on `DHA01` and shows as active in Entra.
<img width="1655" height="959" alt="1797456448896_image" src="https://github.com/user-attachments/assets/ed7c9863-64b8-46e1-8faf-915aa88ebf4e" />
<img width="576" height="403" alt="Screenshot 2026-12-16 160330" src="https://github.com/user-attachments/assets/b88492fb-772e-4dc7-86e7-78d862f15a7e" />


**Cloud Sync configuration**

AD to Microsoft Entra ID configuration reporting Healthy.
<img width="1695" height="866" alt="Screenshot 2026-12-16 160245" src="https://github.com/user-attachments/assets/c4f8769e-b05e-4f92-afea-50d70c74e92f" />


Sync is scoped to the selected OUs.
<img width="1702" height="823" alt="Screenshot 2026-12-16 160346" src="https://github.com/user-attachments/assets/652b6c66-8049-459f-8549-42679bbd1e5e" />


**Synced users**

Users from the scoped OUs appear in Entra ID (duplicate David Ha and David Ha (Admin) are coming from Azure and the others were grabbed from my AD's Administrators and Users OU).
<img width="1705" height="789" alt="Screenshot 2026-12-16 160405" src="https://github.com/user-attachments/assets/8f4b757e-8bb9-46a3-ab75-d0722c843405" />

---

## 4. Microsoft Entra hybrid join

Hybrid joining the Windows 11 client, letting the domain-joined Windows 11 client also be registered in Entra ID. Script is based off this [Microsoft Doc](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/device-sync).
<img width="1586" height="1167" alt="Screenshot 2026-12-16 160153" src="https://github.com/user-attachments/assets/36355016-54f5-41f8-8931-23d849f4cbad" />


**Device sync**

Device sync enabled on the Cloud Sync configuration. Device is now showing in Entra ID.
<img width="1302" height="998" alt="Screenshot 2026-12-16 161509" src="https://github.com/user-attachments/assets/7de486c9-b695-455d-8c71-a1774253e9c7" />
<img width="1696" height="432" alt="Screenshot 2026-12-16 161450" src="https://github.com/user-attachments/assets/ba5c49bc-a4b7-4d66-b928-a95b0b48157c" />


---

## 5. Intune enrollment and compliance

**Automatic enrollment**

GPO creation for device enrollment.
<img width="1710" height="1213" alt="Screenshot 2026-12-16 170758" src="https://github.com/user-attachments/assets/44040868-9ede-48e7-b30a-0524a93dfbbf" />


The client now shows up on Intune. (I had an issue where the device was not appearing in Intune. Running `dsregcmd /status` had `MDMUrl` blank. I had to buy a free trial license for Microsoft 365 Business Premium and assign it to the user, in this case John Doe. After assignment and waiting about 15 minutes, rebooting the VM it now appears.)
<img width="1708" height="527" alt="Screenshot 2026-12-17 135654" src="https://github.com/user-attachments/assets/b6712b18-4d88-428c-ad99-88dab82c5970" />


**Compliance policy**

The "Windows compliancy" policy I created was to check for Firewall, Microsoft Defender, and Real-time protection. Noncompliant devices are marked noncompliant and the policy is set to assign to all users.
<img width="1706" height="1313" alt="Screenshot 2026-12-17 152152" src="https://github.com/user-attachments/assets/47ca2db8-7578-47df-adbe-0492132ac9d1" />


The client reports "Compliant" for the policy I created and the stock Intune Default Device Compliance Policy.
<img width="1702" height="903" alt="Screenshot 2026-12-17 152120" src="https://github.com/user-attachments/assets/8395fbb1-a9f3-4478-8716-bae71a9a30b3" />


---

## 6. Device Configuration

**Control Panel restriction**

Prohibits the access to Control Panel and PC settings. Wanted to try a Configuration instead of a GPO. Forced a sync and a restriction message pops-up when I tried to open the Control Panel.
<img width="1698" height="709" alt="Screenshot 2026-12-17 150304" src="https://github.com/user-attachments/assets/58360684-1a3d-4400-adcb-46517df2bd39" />
<img width="1715" height="974" alt="Screenshot 2026-12-17 150317" src="https://github.com/user-attachments/assets/11a2dfb0-bec6-44b1-808a-390bc12abafd" />

I was unable to get a policy to change the desktop wallpaper to an image I uploaded to blob storage. I kept getting an error and upon research it seems that because the machine is on Windows 11 Pro and not Enterprise. The Enterprise version unlocks extra policy features compared to Pro.

---

## 7. Conditional Access

Created a Conditional Access policy that requires a compliant device (Entra joined) to be able to reach Office 365.
<img width="1692" height="646" alt="Screenshot 2026-12-19 161526" src="https://github.com/user-attachments/assets/3547d229-64b4-4319-b661-ccb8d285b1f7" />


The result should be that a hybrid-joined, compliant device should be granted access when opening and logging in to [Office.com](www.office.com) and blocked if the device is not hybrid joined. In the 2nd picture I attempted to log in on my personal PC and was blocked because the device is noncompliant. Sign-in event show the report of the sign-in failure.
<img width="1711" height="969" alt="Screenshot 2026-12-17 155735" src="https://github.com/user-attachments/assets/ead778af-41b1-4ca7-a383-84a8860e8db6" />
<img width="1712" height="1422" alt="1797544496810_image" src="https://github.com/user-attachments/assets/17e81b6d-6ed7-407a-a995-71a84308a28a" />
<img width="1461" height="438" alt="Screenshot 2026-12-17 160239" src="https://github.com/user-attachments/assets/29860b3a-0315-4b29-b672-2252c8930883" />


Also enforced MFA.
<img width="1709" height="1235" alt="Screenshot 2026-12-31 164543" src="https://github.com/user-attachments/assets/57abd662-c852-4a98-afc1-f98021147bcc" />

---

## 8. Single sign-on to Salesforce using SAML

To practice SSO for a third-party SaaS app, I chose Salesforce to connect to Entra ID. I created a Salesforce developer account.

Salesforce was added to my enterprise application and John Doe is assigned to the app.
<img width="1713" height="548" alt="Screenshot 2026-12-19 150505" src="https://github.com/user-attachments/assets/71000cdc-9ce8-4210-8b3c-9313f0cf2c80" />

SAML was enabled in Single Sign-On Settings and named the configuration "Entra ID SSO".
<img width="1711" height="661" alt="Screenshot 2026-12-19 150220" src="https://github.com/user-attachments/assets/ab922707-e304-4ed2-b65a-d6e529366f29" />


**Result**

Navigating to the unique URL, the Salesforce login page now shows a box with "Log in with Entra ID SSO". Successfully logged in.
<img width="1706" height="965" alt="Screenshot 2026-12-17 163303" src="https://github.com/user-attachments/assets/6ac7b6da-5557-4220-8566-bf838daa933b" />
<img width="1663" height="931" alt="Screenshot 2026-12-17 163452" src="https://github.com/user-attachments/assets/d88cd71c-9d18-42a3-8886-80f2be003423" />

Done!
