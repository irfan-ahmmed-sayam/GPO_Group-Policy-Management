# Create Desktop Shortcuts Using Group Policy Preferences (GPO)

## 📌 Overview

In this practical lab, I configured a Group Policy Object (GPO) to automatically create a website shortcut on the desktop of a domain user.

The objective was to centrally manage desktop shortcuts through Group Policy Preferences instead of manually creating shortcuts on individual computers.

For this implementation, I created a shortcut named **YouTube** and configured its target as the YouTube website URL. After applying the policy, the shortcut appeared automatically on Server 2's desktop.

Users can now access the YouTube website directly by clicking the shortcut.

## 🎯 Objectives

- Understand how Group Policy Preferences manage desktop shortcuts.
- Create a new Group Policy Object (GPO).
- Configure a desktop shortcut through Group Policy Preferences.
- Set a website URL as the shortcut target.
- Automatically deploy the shortcut to a domain user's desktop.
- Verify the shortcut creation on Server 2.

## ⚙️ Practical Implementation

### 1. Create a New Group Policy Object

First, I accessed Group Policy Management from Server Manager and created a new Group Policy Object.

**GPO Name:** `Shortcut`

### 2. Configure Desktop Shortcut Settings

After creating the GPO, I edited its settings and navigated to the following path:

`User Configuration → Preferences → Windows Settings → Shortcuts`

From the Shortcuts section, I created a new shortcut and configured the following properties:

| Setting | Configuration |
|---|---|
| Action | Create |
| Name | YouTube |
| Target Type | URL |
| Location | Desktop |
| Target URL | https://www.youtube.com/ |

### 3. Apply the Group Policy

After completing the shortcut configuration:

1. Clicked **Apply** to save the settings.
2. Clicked **OK** to confirm the configuration.
3. Closed the Group Policy Editor.

The GPO was configured to deploy the shortcut to the applicable domain user.

### 4. Verify the Configuration on Server 2

After completing the configuration, I accessed Server 2 and checked the desktop.

The **YouTube shortcut** appeared automatically on the desktop.

I clicked the shortcut and successfully accessed the YouTube website through the default web browser.

This confirmed that the Group Policy Preferences shortcut configuration was working as expected.

## ✅ Benefits of This Configuration

- **Centralized Shortcut Management:** Administrators can create and manage shortcuts from a central Group Policy location.
- **Time Saving:** No need to manually create the same shortcuts on individual computers.
- **Consistent Desktop Environment:** Users can receive the same predefined shortcuts across managed computers.
- **Easy Website Access:** Users can access frequently used websites directly from their desktops.
- **Simplified Administration:** Shortcuts can be deployed and managed through Group Policy Preferences.

## 🏢 Real-World Applications

This configuration is useful in different organizational environments:

- **Corporate Offices:** Deploy shortcuts to company portals, internal applications, and frequently used websites.
- **Educational Institutions:** Provide students and teachers with quick access to learning platforms.
- **Banks and Financial Institutions:** Create shortcuts to authorized internal web applications and business portals.
- **Government Organizations:** Provide centralized access to official websites and organizational resources.

## 📸 Lab Documentation

Screenshots of the GPO creation, shortcut configuration, and final verification on Server 2 are included in this repository.

## 🎥 Video Demonstration

YouTube Video: **[Paste Your YouTube Video Link Here]**

## 🛠️ Technologies Used

- Windows Server
- Active Directory Domain Services (AD DS)
- Group Policy Management (GPMC)
- Group Policy Preferences (GPP)
- Windows Settings
- Desktop Shortcuts

## 📝 Learning Outcome

Through this practical implementation, I learned how to create and deploy desktop shortcuts using Group Policy Preferences.

I also gained practical experience in centrally managing user desktop environments and automatically providing users with quick access to frequently used websites.

This documentation is part of my ongoing **Windows Server Administration Practical Learning Journey**.

---

**Note:** This repository documents my hands-on lab practice, configuration steps, and verification process for future reference.