# Configure User Rights Assignment Using Group Policy (GPO)

## Overview

In this practical lab, I configured **User Rights Assignment** through Group Policy (GPO) in a Windows Server Active Directory environment.

By default, a normal domain user cannot log on directly to a Domain Controller (DC). In this lab, I created an IT User account and tested its initial login access.

Initially, the IT User was unable to log in to the Domain Controller. After that, I logged in using the Administrator account and modified the required User Rights Assignment settings through Group Policy.

Finally, I verified that the IT User could successfully log in to the Domain Controller.

## Lab Objectives

- Create a new IT User account.
- Verify the default login restriction on the Domain Controller.
- Configure User Rights Assignment through Group Policy.
- Modify the required user permissions.
- Allow the IT User to log in to the Domain Controller.
- Verify the configuration.

## Configuration Summary

| Component | Description |
|---|---|
| Server | Windows Server |
| Directory Service | Active Directory (AD DS) |
| Policy Management | Group Policy Management (GPMC) |
| Target System | Domain Controller (DC) |
| User Account | IT User |
| Configuration | User Rights Assignment |

## Before and After Configuration

**Before:**
- IT User could not log in to the Domain Controller.

**After:**
- Configured User Rights Assignment through Group Policy.
- IT User successfully logged in to the Domain Controller.

## Practical Demonstration

The complete practical demonstration is available in the YouTube video below.

**YouTube Video:** [Paste Your YouTube Video Link Here]

---

*This documentation is part of my Windows Server Administration Practical Learning Journey.*