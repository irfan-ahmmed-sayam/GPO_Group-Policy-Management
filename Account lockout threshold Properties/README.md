# Account Lockout Threshold | Group Policy Management

## Overview

In this practical lab, I configured an **Account Lockout Threshold** policy using Group Policy Management in a Windows Server Active Directory environment.

By default, users can continue attempting to log in even after entering an incorrect password multiple times. This can create a security risk because unauthorized users may repeatedly attempt to guess account passwords.

To improve account security, I configured an Account Lockout Policy through the Default Domain Policy. With this configuration, a user account is automatically locked after three consecutive failed login attempts.

## Objectives

- Understand the purpose of the Account Lockout Threshold policy.
- Configure account lockout settings through Group Policy Management.
- Restrict repeated failed login attempts.
- Improve domain user account security.
- Understand how account lockout policies help protect against brute-force attacks.

## Configuration Details

I configured the following settings through the Default Domain Policy:

| Policy Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 3 Invalid Attempts |
| Account Lockout Duration | 30 Minutes |
| Reset Account Lockout Counter After | 30 Minutes |

## Configuration Steps

### 1. Open Group Policy Management

- Open Server Manager.
- Navigate to Tools.
- Select Group Policy Management.
- Expand the domain.

### 2. Edit Default Domain Policy

- Locate Default Domain Policy.
- Right-click on it.
- Select Edit to open the Group Policy Management Editor.

### 3. Navigate to Account Lockout Policy

Navigate to the following path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

### 4. Configure Account Lockout Settings

Configure the following three policy settings:

**Account Lockout Threshold**

Set the value to 3 invalid login attempts. This means that after three consecutive incorrect password attempts, the user's account will automatically be locked.

**Account Lockout Duration**

Set the value to 30 minutes. Once an account is locked, the user must wait 30 minutes before the account is automatically unlocked.

**Reset Account Lockout Counter After**

Set the value to 30 minutes. This determines how long the system waits before resetting the failed login attempt counter.

### 5. Apply Group Policy

After configuring the policy, update Group Policy to apply the changes.

Run the following command:

`gpupdate /force`

## Testing and Verification

After applying the policy, I tested the configuration by attempting to log in with an incorrect password multiple times.

**Expected Result:**

- The first incorrect password attempt is recorded.
- The second incorrect password attempt is recorded.
- After the third incorrect password attempt, the account is automatically locked.
- The user receives an account lockout notification when attempting to log in again.

The displayed Windows notification is:

`The referenced account is currently locked out and may not be logged on to.`

This confirms that the Account Lockout Threshold policy is working as expected.

## Benefits of Account Lockout Policy

Configuring this policy provides several security benefits:

- **Protection Against Brute-Force Attacks:** Helps prevent attackers from repeatedly guessing user passwords.
- **Prevents Unauthorized Login Attempts:** Automatically locks accounts after the configured number of failed attempts.
- **Improved Data Protection:** Adds another layer of security to company network resources and sensitive information.
- **Better Security Monitoring:** Administrators can investigate repeated failed login attempts through security logs and account lockout events.
- **Stronger Account Security:** Reduces the risk of unauthorized access to domain user accounts.

## Real-Life Applications

Account Lockout Policies are commonly used in organizations where user account security is important.

Some practical examples include:

- **Banking Systems:** Protecting employee and customer accounts against repeated unauthorized login attempts.
- **Corporate Networks:** Securing Active Directory domain user accounts.
- **Government Organizations:** Adding an additional layer of protection to internal systems.
- **Educational Institutions:** Protecting student and staff accounts in centralized network environments.
- **VPN and Remote Access:** Helping secure remote login systems.
- **Email and HR Systems:** Protecting sensitive organizational accounts and internal resources.

## Conclusion

Through this practical lab, I configured and tested the Account Lockout Threshold policy using Group Policy Management.

By setting the threshold to three failed login attempts, the account lockout duration to 30 minutes, and the counter reset interval to 30 minutes, I implemented an additional security layer for domain user accounts.

This configuration demonstrates how Group Policy can be used to enforce centralized security policies and improve account protection in a Windows Server Active Directory environment.

## YouTube Video

[Paste Your YouTube Video Link Here]