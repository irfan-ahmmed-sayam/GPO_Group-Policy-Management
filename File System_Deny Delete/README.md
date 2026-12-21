# File System Deny Delete | Group Policy Management

## Overview

In this practical lab, I created and configured a Group Policy named **File System Deny Delete** to restrict users from deleting files and folders on a client computer.

The main objective was to prevent unauthorized users from deleting important files or folders while applying centralized access control through Group Policy Management.

## Configuration Steps

### 1. Create a New Group Policy

- Open Group Policy Management from Server Manager.
- Create a new Group Policy Object (GPO).
- Name the GPO **File System Deny Delete**.
- Right-click the newly created GPO and select Edit.

### 2. Navigate to File System Policy

Navigate to the following path:

`Computer Configuration → Policies → Windows Settings → Security Settings → File System`

- Right-click File System.
- Select Add File.
- Browse and select the target folder or drive that you want to protect.
- Click Advanced to configure security permissions.

### 3. Configure Advanced Permissions

- Click Add to create a new permission entry.
- Select the required user or group using Change.
- For this demonstration, I selected **IT User**.
- Configure the Deny permissions for:
  - Delete Subfolders and Files
  - Delete

- Apply the changes and confirm the configuration.

### 4. Apply Group Policy

After completing the configuration, restart the client computer to apply the changes.

## Testing and Verification

After restarting the client computer and logging in, I tested the folder deletion restriction.

**Expected Result:**

- The selected user can access the protected folder.
- The user cannot delete the protected folder or its contents where the configured permissions apply.
- When attempting a restricted deletion, Windows displays a permission-related notification or requests administrator credentials.

This confirms that the configured file system security policy is working as expected.

## Benefits

- **Data Protection:** Prevents unauthorized deletion of important files and folders.
- **Improved Security:** Reduces the risk of accidental or unauthorized data loss.
- **Centralized Management:** Allows administrators to manage file system permissions through Group Policy.
- **Controlled Access:** Provides different levels of access based on user or group permissions.

## Real-Life Applications

This policy can be useful in:

- **Corporate Offices:** Protecting important business documents.
- **School and College Networks:** Preventing students from deleting important shared files.
- **Government Organizations:** Protecting sensitive organizational data.
- **IT Departments:** Restricting unauthorized deletion of administrative files.
- **File Servers:** Maintaining better control over shared folders and organizational resources.

## Conclusion

Through this practical lab, I configured a File System security policy using Group Policy Management.

By applying Deny permissions for Delete and Delete Subfolders and Files to the selected IT User account, I restricted deletion operations on the targeted folder or drive.

This demonstrates how Group Policy can help administrators manage file system permissions and protect important data across domain computers.

## YouTube Video

[Paste Your YouTube Video Link Here]