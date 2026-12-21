# Interactive Logon: Do Not Require CTRL+ALT+DEL | Group Policy Management

## Overview

In this practical lab, I configured the **Interactive Logon: Do Not Require CTRL+ALT+DEL** security policy in a Windows Server environment.

By default, Windows requires users to press `Ctrl + Alt + Del` before entering their login credentials. This policy allows users to access the login screen directly without pressing this key combination.

For this demonstration, I enabled the policy through Group Policy Management on the server.

## Configuration Steps

### 1. Open Group Policy Management

- Open Server Manager.
- Navigate to Tools.
- Select Group Policy Management.
- Locate the appropriate domain or Group Policy Object (GPO).
- Right-click the GPO and select Edit.

### 2. Navigate to Security Options

Navigate to the following path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`

### 3. Configure the Policy

- Locate **Interactive Logon: Do Not Require CTRL+ALT+DEL**.
- Open the policy properties.
- Select **Enabled**.
- Click Apply and OK to save the configuration.

### 4. Apply Group Policy

Update Group Policy using the following command:

`gpupdate /force`

Sign out or restart the server if necessary to verify the changes.

## Testing and Verification

After applying the policy, I tested the server login process.

**Expected Result:**

- Windows no longer requires `Ctrl + Alt + Del` before login.
- Users can directly enter their Username and Password.
- The login process becomes simpler and more convenient.

This confirms that the configured Interactive Logon policy is working as expected.

## Benefits

- **Simplified Login Process:** Users can log in without pressing an additional key combination.
- **Improved User Experience:** Makes login easier, especially for non-technical users.
- **Reduced User Training:** Users do not need to remember an additional login step.
- **Convenient Access:** Simplifies login procedures for shared and public-access systems.

## Real-Life Applications

This policy can be useful in different environments:

- **Kiosk and Reception Systems:** Simplifying login procedures for reception and information terminals.
- **Training and Computer Labs:** Making the login process easier for new users.
- **Public Access Computers:** Improving accessibility in libraries, schools, and universities.
- **Customer Service Terminals:** Providing a simpler login experience for shared workstations.

## Conclusion

Through this practical lab, I configured the **Interactive Logon: Do Not Require CTRL+ALT+DEL** policy using Group Policy Management.

After enabling the policy, I verified that users could access the server login screen without pressing `Ctrl + Alt + Del`.

This demonstrates how Interactive Logon security policies can be used to customize and simplify the Windows Server login experience.

## YouTube Video

[Paste Your YouTube Video Link Here]