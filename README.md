# Windows Group Policy Management (GPO)

A practical learning and documentation project focused on **Windows Group Policy Management (GPO)** in an Active Directory Domain Environment.

This repository contains step-by-step GPO configuration guides, screenshots, practical demonstrations, and before-and-after results to understand how Group Policies are created, configured, applied, and managed in a Windows Server environment.

---

## Project Overview

The primary objective of this project is to gain practical knowledge of **Group Policy Management in Windows Server**.

Each GPO topic is documented separately with detailed configuration steps, annotated screenshots, and practical output demonstrations.

This project focuses on understanding how Group Policies can be used to centrally manage users, computers, security settings, and system configurations across an Active Directory domain.

### Key Features

- Step-by-step GPO configuration documentation.
- Practical Group Policy implementation.
- Annotated screenshots for each configuration step.
- Before-and-after environment comparison.
- GPO application and verification.
- Individual documentation folders for each GPO.
- YouTube video tutorials for practical demonstrations.

---

## Lab Environment

All practical configurations are performed in an Active Directory Domain Environment.

**Domain Name:** `abc.com`

### Network Topology

![GPO Network Topology](Topology.png)

### Device Configuration

| Device | Role | IP Address | DNS |
|---|---|---|---|
| Server 1 | Domain Controller (AD DS + DNS) | 192.168.10.1/24 | 192.168.10.1 |
| Server 2 | Member Server | 192.168.10.2/24 | 192.168.10.1 |
| Client 1 | Domain Joined PC | 192.168.10.101/24 | 192.168.10.1 |
| Client 2 | Domain Joined PC | To Be Confirmed | 192.168.10.1 |

**Domain:** `abc.com`  
**Network:** `192.168.10.0/24`  
**Domain Controller:** Server 1  
**Active Directory Services:** AD DS and DNS

### Environment Description

- Server 1 acts as the Domain Controller and DNS Server.
- Server 2 is configured as a Member Server.
- Client 1 and Client 2 are joined to the `abc.com` domain.
- Group Policies are created and managed through Group Policy Management.
- Domain-linked policies can be applied to the appropriate domain users and computers according to their scope and filtering .

---

## Supported Windows Server Versions

This project focuses on Windows Group Policy Management across the following Windows Server environments:

- Windows Server 2016
- Windows Server 2019
- Windows Server 2022
- Windows Server 2025

**Note:** The availability and behavior of individual Group Policy settings may depend on the operating system version, administrative templates (ADMX), and policy support.

---

## GPO Documentation & Practical Configuration

Each Group Policy topic has its own dedicated folder containing configuration instructions, screenshots, and practical results.

### Documentation Structure

Every GPO documentation follows a consistent structure:

**1. Overview**
- GPO description.
- Purpose of the policy.
- Expected outcome.

**2. Before GPO Application**
- Initial system environment.
- Default system behavior.
- Screenshots before applying the policy.

**3. GPO Configuration**
- Creating a Group Policy Object.
- Configuring the required policy settings.
- Linking the GPO to the appropriate domain, OU, or container.
- Applying the policy.

**4. After GPO Application**
- Screenshots after applying the policy.
- Actual system behavior.
- Comparison with the initial environment.

**5. Verification**
- Checking policy application.
- Verifying the expected output.
- Troubleshooting if necessary.

---

## Repository Structure


*Additional GPO folders will be added as the project progresses.*

---

## YouTube Video Tutorials

Practical video demonstrations of Group Policy configuration are available on YouTube.

The playlist covers various GPO topics, including creating Group Policy Objects, configuring policy settings, applying policies, and verifying their results.

**YouTube Playlist:** 
[https://youtube.com/playlist?list=PLCZRWJ-BazAw&si=EwxfTt_8CzpuikNC]

---

## Learning Objectives

Through this project, I aim to develop practical skills in:

- Understanding Group Policy Management.
- Creating and managing Group Policy Objects.
- Configuring Computer and User Configuration policies.
- Applying GPOs to domains and Organizational Units.
- Understanding GPO inheritance and precedence.
- Managing security-related Group Policies.
- Troubleshooting Group Policy issues.
- Verifying policies using Group Policy tools.

---

## Documentation & Learning Resources

All configuration guides, annotated screenshots, and practical demonstrations are maintained in this repository.

Each topic is documented individually to make the learning process easier to follow and reproduce in a similar lab environment.

---

**Project Status:** Ongoing Learning & Documentation

**Environment:** Windows Server | Active Directory | Group Policy Management ( GPO )
