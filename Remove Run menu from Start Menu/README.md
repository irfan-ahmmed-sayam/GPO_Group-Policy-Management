# Remove Run Menu from Start Menu | Group Policy Management

## Overview

In this practical lab, I created and configured a Group Policy named **Remove Run Menu from Start Menu** to restrict users from accessing the Run command on Windows computers.

By default, users can open the Run dialog by pressing `Win + R` or accessing it from the Start Menu. Through this dialog, users can directly launch different applications and system tools such as CMD, Registry Editor, and other administrative utilities.

To restrict this access, I configured a Group Policy through Group Policy Management.

## Configuration Steps

### 1. Create a New Group Policy

- Open Server Manager.
- Navigate to Tools and select Group Policy Management.
- Locate the appropriate domain or organizational unit.
- Create a new Group Policy Object (GPO).
- Name the GPO **Remove Run Menu from Start Menu**.
- Right-click the newly created GPO and select Edit.

### 2. Navigate to the Policy Settings

Navigate to the following path:

`User Configuration → Policies → Administrative Templates → Start Menu and Taskbar`

### 3. Configure the Policy

- Locate **Remove Run Menu from Start Menu**.
- Open the policy properties.
- Select **Enabled**.
- Click Apply and OK to save the configuration.

### 4. Apply Group Policy

Update Group Policy on Server 2 using the following command:

`gpupdate /force`

## Before and After Configuration

### Before Applying the Policy

- Users could access the Run dialog from the Start Menu.
- The `Win + R` keyboard shortcut opened the Run dialog.
- Users could launch applications and system utilities directly through Run.

### After Applying the Policy

- The Run option is removed from the Start Menu.
- The `Win + R` keyboard shortcut no longer opens the Run dialog.
- The Run interface is restricted through the Windows user environment.

## Testing and Verification

After applying the Group Policy to Server 2, I tested the Start Menu.

**Expected Result:**

- Click the Windows Start button.
- Verify that the Run option is no longer available.
- Press `Win + R` to verify that the Run dialog cannot be accessed.

This confirms that the configured Group Policy is working as expected.

## Benefits

- **Improved System Security:** Restricts easy access to certain system utilities.
- **Restricted Administrative Tools:** Helps limit access to tools such as CMD and Registry Editor through the Run interface.
- **Reduced Unauthorized Execution:** Makes it less convenient for users to launch unauthorized applications and scripts.
- **Centralized User Management:** Allows administrators to control Run command availability across domain users.
- **Standardized Environment:** Helps maintain a controlled and consistent Windows environment.

## Real-Life Applications

This policy can be useful in different organizational environments:

- **Corporate Offices:** Restricting unnecessary access to system utilities.
- **School and College Labs:** Preventing students from accessing the Run interface.
- **Banking Environments:** Limiting access to system management utilities on employee computers.
- **Government Organizations:** Maintaining controlled user environments.
- **Public Access Computers:** Restricting unnecessary application access on shared systems.

## Conclusion

Through this practical lab, I configured the **Remove Run Menu from Start Menu** policy using Group Policy Management.

After enabling the policy and updating Group Policy on Server 2, I verified that the Run option was removed from the Start Menu and the `Win + R` shortcut was restricted.

This demonstrates how Group Policy can help administrators manage user access to Windows features and maintain a more controlled Active Directory environment.

## YouTube Video

[Paste Your YouTube Video Link Here]