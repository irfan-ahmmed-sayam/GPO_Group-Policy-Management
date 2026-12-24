# Group Policy Object (GPO) – Block Control Panel

## Overview

In this lab, I practiced creating and configuring a Group Policy Object (GPO) to restrict user access to Control Panel and PC Settings across the domain.

I configured the **Prohibit access to Control Panel and PC Settings** policy and verified how it works after applying the Group Policy.

I also tested different methods of applying Group Policy updates, including `gpupdate /force`, restarting the server, and signing out and signing back in.

## Resources

- **YouTube Video:** [](#)

---

## Lab: Group Policy Object (GPO) – Block Control Panel

### Step 1: Create a New GPO

1. Open **Server Manager** on Server 1 (Domain Controller).
2. Go to **Tools → Group Policy Management**.
3. Navigate to **Forest → ABC.com → Domains → ABC.com**.
4. Right-click **ABC.com** and select **Create a GPO in this domain, and Link it here**.
5. Enter the GPO name: `Block Control Panel`.
6. Click **OK**.

### Step 2: Configure GPO Settings

1. Right-click **Block Control Panel** and select **Edit**.
2. Navigate to:

   `User Configuration → Policies → Administrative Templates → Control Panel`

3. Open **Prohibit access to Control Panel and PC Settings**.
4. Select **Enabled → Apply → OK**.

### Step 3: Verify Before Applying the GPO

1. On Server 1, try to open Control Panel.
2. Verify that Control Panel is still accessible before refreshing the Group Policy.

### Step 4: Apply GPO – Method 1 (GPUpdate /force)

1. Open PowerShell on Server 1.
2. Run the following command:

   ```powershell
   gpupdate /force
   ```

3. Try to open Control Panel again.
4. Verify that access is now restricted.

### Step 5: Apply GPO – Method 2 (Restart)

1. Restart Server 1.
2. After restarting, try to open Control Panel.
3. Verify that the restriction message appears.

### Step 6: Apply GPO – Method 3 (Sign Out & Sign In)

1. Sign out from Client 1.
2. Sign in again.
3. Try to open Control Panel.
4. Verify that the same restriction message appears.

---

## What I Practiced

- Creating and linking a Group Policy Object (GPO).
- Configuring GPO settings to block access to Control Panel and PC Settings.
- Understanding the **Prohibit access to Control Panel and PC Settings** policy.
- Applying Group Policy updates using `gpupdate /force`.
- Applying Group Policy changes through restarting and signing out/signing in.
- Verifying the GPO policy after application.

## Learning Outcome

Successfully configured and tested a Group Policy Object to restrict access to Control Panel and PC Settings.

This practical lab helped me understand how Group Policy can be used to manage and enforce user-level restrictions in a Windows Server domain environment.

## Tags

`Windows Server` `Group Policy` `GPO` `Active Directory` `Control Panel` `PC Settings` `Group Policy Management` `System Administration` `IT Infrastructure` `Windows Server Administration`
