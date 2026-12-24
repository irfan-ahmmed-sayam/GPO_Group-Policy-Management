# WMI Filtering in Group Policy (GPO) – RAM-Based Policy Application

## 📌 Project Overview

In this lab, I practiced **WMI Filtering in Group Policy (GPO)** to control Group Policy application based on system hardware specifications.

WMI Filtering allows Group Policy settings to be applied only to computers that meet specific hardware or operating system conditions.

In this practical session, I created a RAM-based WMI Filter to apply a Group Policy only to systems with **2 GB RAM or less**.

Systems with more than 2 GB RAM would not receive the configured Group Policy.

---

## 🖥️ Lab Environment

| Device | Configuration |
|---|---|
| Server 1 | Domain Controller (DC) |
| Server 2 | 4 GB RAM |
| Client 1 | 2 GB RAM |
| Domain Name | ABC.com |

---

## ⚙️ Practical Configuration

### Topic 1: Create a WMI Filter

1. Open Server Manager on Server 1.
2. Navigate to **Tools → Group Policy Management**.
3. Expand the domain and open **WMI Filters**.
4. Right-click **WMI Filters** and select **New**.
5. Set the name: `WMI Filter using RAM`.
6. Click **Add** to create a new WMI Query.
7. Enter the following RAM-based WMI Query.
8. Click **OK** and save the filter.

**WMI Query:**

```sql
SELECT * FROM Win32_ComputerSystem
WHERE TotalPhysicalMemory <= 2147483648
```

This query matches systems with approximately 2 GB RAM or less.

### Topic 2: Apply WMI Filter to GPO

1. Open **Group Policy Management**.
2. Select the target GPO.
3. Navigate to the **Scope** tab.
4. Find the **WMI Filtering** section.
5. Select `WMI Filter using RAM`.
6. Click **Yes** to confirm.

### Topic 3: Update Group Policy

Run the following command on Server 2:

```powershell
gpupdate /force
```

Run the same command on Client 1:

```powershell
gpupdate /force
```

### Topic 4: Verify WMI Filtering

Check the Group Policy results on both systems.

**Server 2 (4 GB RAM):**

- WMI Filter: Not Matched
- GPO: Not Applied
- Control Panel: Accessible

**Client 1 (2 GB RAM):**

- WMI Filter: Matched
- GPO: Applied
- Control Panel: Blocked

---

## 🎯 Learning Outcome

Through this practical lab, I learned:

- How to create and configure WMI Filters.
- How to write RAM-based WMI Queries.
- How to associate WMI Filters with Group Policy Objects.
- How to control GPO application based on hardware specifications.
- How to verify WMI Filter results on different systems.
- How hardware-based conditions affect Group Policy application.

**Final Result:** Successfully configured and tested a RAM-based WMI Filter to control Group Policy application based on system memory.

---

## 📚 Tags

`Windows Server` `Group Policy` `GPO` `WMI Filtering` `WMI Query` `Active Directory` `RAM-Based Filtering` `System Administration` `IT Infrastructure`