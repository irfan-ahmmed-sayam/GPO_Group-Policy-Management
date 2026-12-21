# Interactive Logon | Display User Information and Hide Last Username

## Overview

In this practical lab, I configured Interactive Logon security policies through Group Policy Management in a Windows Server Active Directory environment.

The main objective was to hide user identity information from the Windows login screen and lock screen. This helps prevent unauthorized users from easily identifying previously logged-in users or viewing account information.

## Configuration Steps

### 1. Create a New Group Policy

- Open Group Policy Management from Server Manager.
- Navigate to the `ABC.com` domain.
- Right-click the domain and select Create a GPO.
- Set the policy name to **Interactive Logon - Display User Information and Hide Last Username**.
- Right-click the newly created GPO and select Edit.

### 2. Navigate to Security Options

Navigate to the following path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`

### 3. Configure Interactive Logon Policies

Configure the following two security policies:

**Policy 1: Interactive Logon: Display User Information When the Session Is Locked**

- Open the policy properties.
- Configure it to hide user information on the lock screen.
- Apply the changes.

**Policy 2: Interactive Logon: Don't Display Last Signed-In**

- Open the policy properties.
- Select Enabled.
- Apply the changes.

These settings prevent Windows from displaying the last signed-in user's identity on the sign-in screen and hide configured user information when the session is locked.

### 4. Apply Group Policy

Update Group Policy on the client or domain computer:

`gpupdate /force`

If required, sign out or restart the computer to verify the changes.

## Testing and Verification

After applying the Group Policy, I tested the login screen.

**Expected Result:**

- Windows no longer displays the last signed-in username.
- User identity information is hidden on the lock screen according to the configured policy.
- Users must enter their account credentials manually to sign in.
- The login screen no longer automatically displays the previous user's identity.

This confirms that the Interactive Logon policies are working as expected.

## Benefits

- **Improved Security:** Makes it harder for unauthorized users to identify valid usernames.
- **Reduced Username Enumeration:** Helps reduce exposure of account identity information.
- **Better Privacy:** Prevents previous users' information from being displayed on shared computers.
- **Domain Security:** Adds another layer of protection to corporate login environments.
- **Reduced Attack Surface:** Makes username discovery slightly more difficult for potential attackers.

## Real-Life Applications

This policy is useful in different environments, including:

- **Corporate Offices:** Protecting user identities on shared domain computers.
- **School and College Labs:** Maintaining privacy on computers used by multiple students.
- **Public Access Systems:** Securing computers in libraries and reception areas.
- **Banking Environments:** Adding privacy and security to administrative workstations.
- **High-Security Organizations:** Reducing unnecessary exposure of user account information.

## Conclusion

Through this practical lab, I configured Interactive Logon security policies using Group Policy Management.

By hiding the last signed-in username and restricting user information displayed on the lock screen, I improved login privacy and added an additional security layer to the Windows Server Active Directory environment.

## YouTube Video

[Paste Your YouTube Video Link Here]