# Disable Display Control Panel | Group Policy Management

## Overview

In this practical lab, I created and configured a Group Policy to restrict users from accessing Display Settings on client computers.

The main objective was to prevent users from changing display-related settings through the Windows Display Control Panel.

## Configuration Steps

### 1. Create a New Group Policy

- Open Group Policy Management.
- Create a new Group Policy Object (GPO).
- Set the policy name to **Disable the Display Control Panel**.
- Edit the newly created GPO.

### 2. Configure the Policy

Navigate to the following path:

`User Configuration → Policies → Administrative Templates → Control Panel → Display`

- Locate **Disable the Display Control Panel**.
- Open the policy settings.
- Select **Enabled**.
- Apply the changes and save the configuration.

### 3. Apply Group Policy

Update Group Policy on the client computer using the following command:

`gpupdate /force`

## Testing and Verification

After applying the Group Policy, I tested the configuration on a client computer.

- Right-click on the desktop.
- Select Display Settings.
- Try to access the Display Settings interface.

**Expected Result:**

Windows displays the following message:

`Some settings are managed by your system administrator.`

This indicates that users can no longer access the restricted Display Control Panel settings.

## Benefits

- Prevents users from modifying restricted display settings.
- Maintains consistent display configurations across client computers.
- Helps administrators control user-level system configurations.
- Reduces unwanted configuration changes.
- Improves centralized desktop management.

## Conclusion

Through this practical lab, I created and configured a Group Policy to disable access to the Display Control Panel.

After applying the policy, I verified that the client computer displayed the administrator restriction message when attempting to access Display Settings.

This demonstrates how Group Policy Management can be used to centrally control user access to Windows configuration settings.

## YouTube Video

[Paste Your YouTube Video Link Here]