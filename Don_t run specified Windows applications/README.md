# Don't Run Specific Windows Applications | Group Policy Management

## Overview

In this practical lab, I created and configured a Group Policy named **Don't Run Specific Windows Applications** to restrict users from running specific applications on client computers.

For this demonstration, I blocked the Notepad application while keeping other applications accessible.

## Configuration Steps

### 1. Create a New Group Policy

- Open Group Policy Management.
- Right-click on the appropriate Group Policy location.
- Create a new GPO named **Don't Run Specific Windows Applications**.
- Right-click the newly created GPO and select Edit.

### 2. Configure the Policy

Navigate to the following path:

`User Configuration → Policies → Administrative Templates → System`

- Locate **Don't run specified Windows applications**.
- Open the policy settings.
- Select **Enabled**.
- Click on **Show** to specify the applications to block.
- Add the following application:

`notepad.exe`

- Click Apply and OK to save the configuration.

### 3. Apply Group Policy

Update Group Policy on the client computer:

`gpupdate /force`

## Testing and Verification

After applying the policy, I tested the configuration on a client computer.

**Expected Result:**

- Other applications remain accessible.
- Users can no longer launch Notepad.
- Attempting to open Notepad displays a restriction message indicating that the application has been blocked by system policy.

This confirms that the configured Group Policy is working as expected.

## Benefits

- **Improved Security:** Restricts access to selected applications that users do not need.
- **Centralized Administrative Control:** Administrators can manage application access through Group Policy.
- **Better Productivity:** Helps users focus on approved applications and work-related tasks.
- **Standardized Environment:** Maintains consistent application usage policies across domain computers.

## Real-Life Applications

This policy can be useful in different organizational environments, such as:

- **School Computer Labs:** Restricting unnecessary applications on student computers.
- **Corporate Offices:** Allowing employees to use only approved applications.
- **Government Offices:** Controlling application access to maintain security.
- **Call Centers:** Restricting applications that are not required for daily operations.
- **Training Centers:** Maintaining a controlled software environment for trainees.

For example, an organization can restrict applications such as Notepad or other unnecessary tools to ensure that users only access approved software.

## Conclusion

Through this practical lab, I configured a Group Policy to restrict users from running specific Windows applications.

By adding `notepad.exe` to the restricted application list, I successfully blocked Notepad while allowing other applications to run normally.

This demonstrates how Group Policy Management provides centralized control over application usage in a Windows Server Active Directory environment.

## YouTube Video

[https://youtu.be/Nzm-XfvTqno]