# Hide C Drive for Specific Users Using Group Policy (GPO)

## 📌 Overview

In this practical lab, I configured a **Group Policy Object (GPO)** to hide the **C Drive** for specific domain users in a Windows Server Active Directory environment.

Instead of applying the policy to all domain users, I created a dedicated **Sales Organizational Unit (OU)** and linked the Group Policy Object to that OU.

As a result, all users belonging to the Sales OU are affected by this policy. When a Sales user logs in to a domain-joined client computer, the C Drive is hidden from File Explorer.

For testing, I created a domain user named **User1** inside the Sales OU and logged in to Client1 using that account. After applying the Group Policy, I verified that the C Drive was successfully hidden.

This documentation includes the configuration steps, lab environment, and verification process with highlighted screenshots.

---

## 🎯 Objectives

- Create a dedicated Sales Organizational Unit (OU).
- Create a domain user inside the Sales OU.
- Create and configure a new Group Policy Object (GPO).
- Hide the C Drive using Group Policy.
- Link the GPO specifically to the Sales OU.
- Apply the policy to Sales OU users.
- Verify the result from a domain-joined client computer.

---

## 🖥️ Lab Environment

| Device / Component | Description |
|---|---|
| Server1 | Domain Controller (DC) |
| Client1 | Domain-joined Windows Client |
| Sales OU | Organizational Unit containing Sales users |
| User1 | Test domain user created inside Sales OU |
| Active Directory | Centralized user and domain management |
| Group Policy Management | Used to create and configure the GPO |

---

## 🛠️ Tools & Resources

- Windows Server
- Windows Client
- Active Directory Domain Services (AD DS)
- Group Policy Management Console (GPMC)
- Group Policy Object (GPO)
- File Explorer

---

## ⚙️ Practical Implementation

### Topic 1: Create Sales Organizational Unit (OU)

First, I accessed Active Directory Users and Computers on Server1 (Domain Controller).

1. Opened Active Directory Users and Computers.
2. Selected the domain.
3. Created a new Organizational Unit named **Sales**.
4. Prepared the Sales OU to manage the users targeted by this policy.

### Topic 2: Create a Domain User

After creating the Sales OU, I created a domain user for testing.

1. Opened the Sales OU.
2. Created a new user named **User1**.
3. Configured the required user account information.
4. Verified that User1 was successfully created inside the Sales OU.

### Topic 3: Create and Configure Group Policy Object

Next, I configured a new Group Policy Object to hide the C Drive.

1. Opened Group Policy Management on Server1.
2. Navigated to the Sales OU.
3. Created a new GPO.
4. Linked the GPO to the Sales OU.
5. Edited the newly created Group Policy Object.

**Group Policy Configuration Path:**

```text
User Configuration
    └── Policies
        └── Administrative Templates
            └── Windows Components
                └── File Explorer
                    └── Hide these specified drives in My Computer
```

6. Enabled the policy named **Hide these specified drives in My Computer**.
7. Selected the option to restrict the C Drive only.
8. Applied the configuration and saved the policy.

### Topic 4: Apply Group Policy to Sales OU Users

Since the GPO was linked directly to the Sales OU, the policy targets users within that OU.

1. Verified that the GPO was linked to the Sales OU.
2. Confirmed that User1 was located inside the Sales OU.
3. Prepared Client1 for policy verification.

### Topic 5: Test Group Policy on Client1

Finally, I tested the configured Group Policy using the Sales OU user account.

1. Logged in to Client1 using the domain account **User1**.
2. Opened File Explorer.
3. Navigated to This PC.
4. Checked the available drives.
5. Verified that the C Drive was hidden after the Group Policy was applied.

---

## 🔍 Verification & Results

### Before Applying Group Policy

- The C Drive was visible in File Explorer.
- Users could see the Local Disk (C:) under This PC.
- No drive-hiding restriction was applied to the test user.

### After Applying Group Policy

- The C Drive was successfully hidden from File Explorer.
- User1, belonging to the Sales OU, could no longer see the C Drive under This PC.
- The Group Policy was successfully applied and verified on Client1.

**Result:** The C Drive hiding policy was successfully configured for users in the Sales OU without applying the same policy to all domain users.

**Note:** This policy hides the selected drive from File Explorer. It does not provide complete access control or prevent access through every possible method.

---

## 📚 Key Learning Outcomes

Through this practical lab, I gained experience with:

- Creating and managing Organizational Units in Active Directory.
- Creating domain user accounts.
- Creating and linking Group Policy Objects.
- Applying user-based Group Policy to a specific OU.
- Configuring drive visibility restrictions.
- Testing and verifying Group Policy settings on a domain-joined client.
- Understanding how OU-based Group Policy targeting works.

---

## 📸 Screenshots & Documentation

This repository contains practical screenshots with highlighted areas to show the configuration and verification process.

The screenshots cover:

- Sales OU creation.
- User1 account creation.
- Group Policy Object creation.
- GPO configuration settings.
- GPO linking to the Sales OU.
- Client1 login using User1.
- Before and after C Drive visibility verification.

---

## 🎥 YouTube Video

Watch the complete practical demonstration:

**YouTube Video:** [Add Your YouTube Video Link Here]


---

## 📝 Conclusion

In this lab, I successfully configured a Group Policy Object to hide the C Drive for users belonging to a specific Organizational Unit named Sales.

By linking the GPO directly to the Sales OU, I demonstrated how Group Policy can be targeted to a specific group of users instead of affecting the entire domain.

I also verified the configuration by logging in to Client1 with User1 and confirming that the C Drive was hidden from File Explorer.

This practical exercise helped me understand OU-based Group Policy management and user-specific policy implementation in a Windows Server Active Directory environment.

---

**Topics:** Windows Server | Group Policy | GPO | Active Directory | Organizational Unit | File Explorer | Drive Restriction | System Administration