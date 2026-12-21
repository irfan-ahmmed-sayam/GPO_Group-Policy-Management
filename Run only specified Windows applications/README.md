# Allow Only Specified Applications | Group Policy Management

## Overview

In this practical lab, I configured a Group Policy to create a controlled Windows environment where users can run only the applications approved by the administrator.

Before applying the policy, users could run almost any application, including downloaded software and unauthorized `.exe` files. After applying the policy, only the applications included in the allowed list could run. Other applications were blocked.

This configuration helps administrators control application usage and maintain a more secure and restricted environment.

## Configuration Steps

1. Open **Group Policy Management** on the Domain Controller.
2. Create a new Group Policy Object (GPO).
3. Edit the newly created GPO.
4. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Software Restriction Policies`

5. If Software Restriction Policies are not already configured, create new Software Restriction Policies.
6. Configure the **Security Level** as **Disallowed**.
7. Add the required applications to the allowed list by creating appropriate **Unrestricted** rules.
8. Apply the GPO to the required domain, OU, or computers.

## Apply Group Policy

After completing the configuration:

- Run `gpupdate /force` on the target computer.
- Restart the computer if required.
- Test the policy by running both approved and unauthorized applications.

## Testing and Verification

### Before Applying the Policy

- Users could run different `.exe` applications.
- Chrome, CMD, PowerShell, Settings, and Control Panel were accessible, subject to their existing permissions.
- Downloaded or unauthorized applications could run.
- The system had no application restrictions from this policy.

### After Applying the Policy

- Only applications with an approved rule could run.
- Unauthorized `.exe` applications were blocked.
- Users could not run new or unapproved software.
- Windows displayed a restriction message when a blocked application was launched.

## Benefits

### 1. Improved Security
- Helps prevent unknown or unauthorized software from running.
- Reduces the risk of malware and unwanted applications.
- Provides better control over application execution.

### 2. Centralized System Control
- Administrators decide which applications users can run.
- Helps prevent unauthorized software usage.
- Maintains a consistent system environment.

### 3. Lab and Office Management
- Students and employees can use only the applications required for their work.
- Reduces unnecessary application usage.
- Helps maintain controlled computer environments.

### 4. Increased Productivity
- Restricts access to unnecessary applications, games, and other distractions.
- Encourages users to focus on their assigned tasks.

## Real-Life Applications

- **School and College Computer Labs:** Allow only examination software and required learning applications.
- **Corporate Offices:** Restrict employees to approved business applications.
- **Public Computer Labs:** Prevent users from running unauthorized software.
- **Call Centers:** Maintain a controlled environment with only work-related applications.

## Conclusion

By configuring Software Restriction Policies through Group Policy Management, I created a controlled application environment where only administrator-approved applications can run.

This approach helps improve security, reduce unauthorized software usage, and maintain centralized application control across domain-joined computers.

## YouTube Video

[Paste Your YouTube Video Link Here]