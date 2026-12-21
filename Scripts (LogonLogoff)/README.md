# Configure Logon Message Using Group Policy (GPO)

## 📌 Overview

In this practical lab, I configured a **Logon Message using Group Policy (GPO)** in a Windows Server Active Directory environment.

The purpose of this configuration is to display a custom informational message whenever a domain user logs in to a client computer. This helps users understand that the system policies have been successfully applied and that they are working in a managed environment.

I created a VBScript file containing the required message and deployed it through a domain-based Group Policy Object (GPO). After applying the policy, the message was successfully displayed when the client computer restarted and the user logged in again.

## 🎯 Objectives

- Understand how Logon Scripts work in Group Policy.
- Create a custom VBScript file for displaying a logon message.
- Configure a domain-based Group Policy Object.
- Assign the VBScript to the User Logon Scripts policy.
- Apply the policy to a domain client.
- Verify that the custom message appears during user login.

## ⚙️ Practical Implementation

### 1. Create the VBScript File

First, I created a VBScript file using a text editor and added the following script:

```vbscript
WScript.Echo "All required settings have been successfully applied. You may continue your work normally."
```

I saved the file with the following name:

`Message.vbs`

This script displays a custom message when executed.

### 2. Create a Group Policy Object (GPO)

From Server Manager, I opened the Group Policy Management Console and created a new Group Policy Object.

**GPO Name:** `Script Logon Logoff`

### 3. Configure the Logon Script

After creating the GPO, I edited its settings by navigating to:

`User Configuration → Policies → Windows Settings → Scripts (Logon/Logoff) → Logon`

Then I performed the following steps:

1. Opened the Logon Properties.
2. Clicked the **Add** button.
3. Selected **Browse** to locate the previously created VBScript file.
4. Added `Message.vbs` to the Logon Scripts list.
5. Clicked **OK** to confirm the configuration.
6. Applied the changes and closed the Group Policy Editor.

### 4. Apply and Verify the Group Policy

After completing the configuration, I restarted Client 1 and logged in again using the domain user account.

The configured logon message appeared successfully on the client computer:

> All required settings have been successfully applied. You may continue your work normally.

This confirmed that the logon script was successfully configured and executed through Group Policy.

## ✅ Benefits of This Configuration

- **Policy Awareness:** Users receive immediate information that the required system settings have been applied.
- **Consistent Communication:** The same message can be displayed to all users covered by the GPO.
- **Centralized Management:** Administrators can manage the logon message from a central Group Policy location.
- **Security Awareness:** Organizations can display important system usage notices and security-related information.
- **Managed Environment:** Users are informed that they are working within an administratively managed IT environment.

## 🏢 Real-World Applications

This type of configuration is commonly useful in:

- **Corporate Offices:** Displaying company IT policies and system usage notices.
- **Banks and Financial Institutions:** Showing security warnings and authorized-use notices.
- **Government Organizations:** Displaying official system access and usage notifications.
- **Schools and Colleges:** Informing students and staff about computer lab usage policies.

Organizations can use logon messages to communicate important information and maintain consistent messaging across domain-joined computers.

## 📸 Lab Documentation

Screenshots of the configuration process and verification results are included in this repository to document the practical implementation.

## 🎥 Video Demonstration

YouTube Video: **[Paste Your YouTube Video Link Here]**

## 🛠️ Technologies Used

- Windows Server
- Active Directory Domain Services (AD DS)
- Group Policy Management (GPMC)
- Group Policy Object (GPO)
- VBScript
- Windows Client

## 📝 Learning Outcome

Through this practical implementation, I gained experience in creating and deploying a custom logon script using Group Policy.

I also learned how to centrally configure user logon behavior and verify the successful execution of a script on a domain-joined client computer.

This documentation is part of my ongoing **Windows Server Administration Practical Learning Journey**.

---

**Note:** This repository documents my hands-on lab practice, configuration steps, and verification process for future reference.