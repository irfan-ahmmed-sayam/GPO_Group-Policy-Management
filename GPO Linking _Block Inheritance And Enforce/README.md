# GPO Linking, Block Inheritance & Enforcement

## Overview

In this practical lab, I worked with **Group Policy Management** in a Windows Server domain environment.

I created and linked multiple Group Policy Objects (GPOs) at the domain and Organizational Unit (OU) levels. I also explored how **Block Inheritance** and **Enforced** settings affect Group Policy processing.

The main objective was to understand how GPO linking, inheritance, and enforcement control the application of Group Policy settings across different organizational units within a domain.

The lab uses the `ABC.com` domain with one Domain Controller and two domain-joined clients.

## Lab Environment

| Device | Role |
|---|---|
| Server 1 | Domain Controller and Group Policy Management |
| Client 1 | Domain client logged in as `IT User 1` |
| Client 2 | Domain client logged in as `HR User 1` |
| Domain | `ABC.com` |

## GPOs Created

The following three Group Policy Objects were created:

1. `Block Control Panel`
2. `CMD Block`
3. `Remove Task Manager`

The domain already contained its default policies:

- `Default Domain Policy`
- `Default Domain Controllers Policy`

## Practical Configuration

### Topic 1: Create the GPOs

1. On Server 1, open **Server Manager → Tools → Group Policy Management**.
2. Expand `Forest → Domains → ABC.com`.
3. Open **Group Policy Objects**.
4. Create the following three GPOs:

   - `Block Control Panel`
   - `CMD Block`
   - `Remove Task Manager`

### Topic 2: Link CMD Block to the HR OU

1. In Group Policy Management, right-click the **HR** OU.
2. Select **Link an Existing GPO**.
3. Choose `CMD Block` and click **OK**.
4. On Client 2, sign in as `HR User 1`.
5. Run:

   ```cmd
   gpupdate /force
   ```

6. Try to open Command Prompt.
7. Verify that Windows displays the administrator restriction message.

**Result:** The CMD Block policy is linked to the HR OU and applies to the HR user in this lab.

### Topic 3: Link Block Control Panel to the Domain

1. In Group Policy Management, right-click the `ABC.com` domain.
2. Select **Link an Existing GPO**.
3. Choose `Block Control Panel` and click **OK**.
4. On Client 1, run:

   ```cmd
   gpupdate /force
   ```

5. Try to open Control Panel and verify that access is restricted.
6. Repeat the verification on Client 2.

**Result:** The Block Control Panel GPO is linked at the domain level, so it applies to users in both the IT and HR OUs in this lab.

### Topic 4: Link Remove Task Manager to the Domain

1. Return to Group Policy Management on Server 1.
2. Right-click the `ABC.com` domain.
3. Select **Link an Existing GPO**.
4. Choose `Remove Task Manager` and click **OK**.

### Topic 5: Configure Block Inheritance on the IT OU

1. In Group Policy Management, right-click the **IT** OU.
2. Select **Block Inheritance**.

**What this does:**

Block Inheritance prevents ordinary GPO links inherited from parent containers, including the domain, from applying to the IT OU.

However, it does not block GPOs marked as **Enforced**.

### Topic 6: Configure Enforced GPOs

1. Under the `ABC.com` domain, locate the linked `Default Domain Policy`.
2. Right-click it and enable **Enforced**.
3. Locate the linked `Remove Task Manager` GPO.
4. Right-click it and enable **Enforced**.

**What this does:**

Enforced GPO links continue to apply to child OUs even when Block Inheritance is enabled on those OUs.

### Topic 7: Update and Verify Group Policy

Update Group Policy and review the applied policies on both clients.

**Client 1 – IT User 1**

Run the following commands:

```cmd
gpupdate /force
gpresult /r
```

Check the **Applied Group Policy Objects** section.

Expected lab result:

- `Default Domain Policy` – Enforced.
- `Remove Task Manager` – Enforced.
- `Block Control Panel` – Not applied because Block Inheritance is enabled on the IT OU and this GPO is not enforced.

**Client 2 – HR User 1**

Run the following commands:

```cmd
gpupdate /force
gpresult /r
```

Check the **Applied Group Policy Objects** section.

Expected lab result:

- `Block Control Panel` – Linked at the domain level.
- `Remove Task Manager` – Linked at the domain level and enforced.
- `CMD Block` – Linked directly to the HR OU.

## Key Learning Points

- Creating and linking Group Policy Objects.
- Applying a GPO to a specific OU.
- Applying a GPO at the domain level.
- Understanding Group Policy inheritance.
- Configuring Block Inheritance.
- Configuring Enforced GPO links.
- Understanding how Enforced policies override Block Inheritance.
- Updating and verifying Group Policy with `gpupdate /force` and `gpresult /r`.

## Screenshots and Practical Documentation

Screenshots showing the configuration process and verification results are included with this documentation.

These screenshots demonstrate:

- GPO creation and linking.
- CMD Block linked to the HR OU.
- Block Control Panel linked to the domain.
- Remove Task Manager linked to the domain.
- Block Inheritance configuration on the IT OU.
- Enforced configuration for domain-level GPOs.
- Group Policy verification on both clients.

## YouTube Video

**Watch the complete practical demonstration:**

[Add Your YouTube Video Link](#)

## Repository

This documentation is part of my Windows Server Group Policy (GPO) practical documentation.

Explore the complete repository:


---

**Learning by Doing | Documenting Every Practical Step**