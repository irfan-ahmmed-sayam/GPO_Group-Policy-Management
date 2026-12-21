# Prevent Access to Registry Editing Tools | Group Policy Management

## Overview

In this practical lab, I configured a Group Policy named **Prevent Access to Registry Editing Tools** to restrict users from accessing Windows Registry Editor (regedit) on client computers.

Before applying this policy, users could open Registry Editor and modify, create, or delete different Windows Registry entries. Such changes could affect system configurations, software functionality, and overall system stability.

To prevent unauthorized registry modifications, I configured this policy through Group Policy Management.

## Configuration Steps

### 1. Create a New Group Policy

- Open Group Policy Management from Server Manager.
- Navigate to the appropriate domain.
- Create a new Group Policy Object (GPO).
- Name the GPO **Prevent Access to Registry Editing Tools**.
- Right-click the newly created GPO and select Edit.

### 2. Navigate to the Policy Settings

Navigate to the following path:

`User Configuration → Policies → Administrative Templates → System`

### 3. Configure Registry Editing Restrictions

- Locate **Prevent access to registry editing tools**.
- Open the policy properties.
- Select **Enabled**.
- Apply the changes and click OK.

### 4. Apply Group Policy

Update Group Policy on the client computer using the following command:

`gpupdate /force`

## Before and After Configuration

### Before Applying the Policy

- Users could open Registry Editor using `regedit`.
- They could create, modify, and delete registry entries.
- Unauthorized or accidental registry modifications could affect system configurations.

### After Applying the Policy

- Users can no longer access Registry Editor.
- Windows displays a restriction message when users attempt to launch registry editing tools.
- Unauthorized registry modifications through Registry Editor are restricted.

**Expected Windows Notification:**

`Registry editing has been disabled by your administrator.`

## Benefits

- **Improved System Security:** Helps protect important Windows Registry settings.
- **System Stability:** Prevents accidental modifications to critical registry entries.
- **Unauthorized Change Prevention:** Restricts users from modifying registry configurations through Registry Editor.
- **Centralized Management:** Allows administrators to enforce registry access restrictions across domain computers.
- **Better Troubleshooting:** Reduces configuration-related problems caused by unauthorized registry changes.

## Real-Life Applications

This policy is useful in different organizational environments:

- **School and College Labs:** Preventing students from modifying Windows Registry settings.
- **Corporate Offices:** Restricting employees from changing important system configurations.
- **Banks and Financial Institutions:** Protecting sensitive workstation configurations.
- **Government Organizations:** Preventing unauthorized system modifications.
- **Public Computers and Cyber Cafes:** Maintaining a controlled and stable computer environment.

## Conclusion

Through this practical lab, I configured the **Prevent Access to Registry Editing Tools** policy using Group Policy Management.

After enabling the policy, I verified that users could no longer access Registry Editor on the client computer.

This demonstrates how Group Policy can help administrators restrict registry editing access, prevent unauthorized configuration changes, and maintain a more controlled Windows Server Active Directory environment.

## YouTube Video

[Paste Your YouTube Video Link Here]