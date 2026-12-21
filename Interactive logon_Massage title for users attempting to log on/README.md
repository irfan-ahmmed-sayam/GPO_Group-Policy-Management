# Interactive Logon Message for Users | Group Policy Management

## Overview

In this practical lab, I created and configured an **Interactive Logon Message for Users** policy using Group Policy Management in a Windows Server Active Directory environment.

The main objective was to display a security warning message before users log in to the server. This message informs users that the system is restricted to authorized personnel and that their activities may be monitored.

## Configuration Steps

### 1. Create a New Group Policy

- Open Server Manager on Server 1.
- Navigate to Tools and open Group Policy Management.
- Create a new Group Policy Object (GPO).
- Name the GPO **Interactive Logon Message for User**.
- Right-click the newly created GPO and select Edit.

### 2. Navigate to Security Options

Navigate to the following path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`

### 3. Configure Interactive Logon Message Title

- Locate **Interactive Logon: Message Title for Users Attempting to Log On**.
- Open the policy properties.
- Enable the policy.
- Enter the following warning title:

`Only for authorized user`

- Click Apply and OK.

### 4. Configure Interactive Logon Message Text

- Locate **Interactive Logon: Message Text for Users Attempting to Log On**.
- Open the policy properties.
- Enable the policy.
- Enter the following security warning message:

`This system is for authorized users only. All activity may be monitored.`

- Click Apply and OK.

### 5. Apply Group Policy

After completing the configuration, update Group Policy:

`gpupdate /force`

Then restart Server 2 to verify that the policy has been applied.

## Testing and Verification

After restarting Server 2, I verified the login screen.

**Expected Result:**

- A security warning title appears before login.
- The configured warning message is displayed.
- Users must acknowledge the message by clicking OK.
- After acknowledging the warning, users can enter their login credentials.

This confirms that the Interactive Logon Message policy is working as expected.

## Benefits

- **Improved Security Awareness:** Users are informed about system access restrictions before logging in.
- **Policy Compliance:** Helps communicate organizational security policies.
- **Legal Warning:** Notifies users that system activities may be monitored.
- **Internal Security:** Reinforces awareness of authorized access requirements.
- **Insider Threat Awareness:** Reminds users that unauthorized activities may be subject to monitoring.

## Real-Life Applications

This policy is commonly useful in environments where sensitive information and access control are important.

- **Banking Systems:** Displaying security warnings before employees access banking systems.
- **Corporate Offices:** Informing employees about authorized system usage.
- **Government Organizations:** Displaying official access restrictions and monitoring notices.
- **Administrative Systems:** Reinforcing security policies before accessing sensitive resources.
- **IT Infrastructure:** Communicating organizational security and monitoring requirements.

## Conclusion

Through this practical lab, I configured an Interactive Logon Message using Group Policy Management.

By setting a custom warning title and security message, I successfully displayed an authorization and monitoring notice on Server 2 before user login.

This demonstrates how Group Policy can be used to communicate security policies and reinforce access awareness in a Windows Server Active Directory environment.

## YouTube Video

[Paste Your YouTube Video Link Here]