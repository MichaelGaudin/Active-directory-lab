# Enterprise Active Directory Home Lab

## Overview

This project demonstrates the deployment and administration of a Windows Server Active Directory environment designed to simulate common enterprise Identity & Access Management (IAM) and Help Desk responsibilities.

The lab focuses on user lifecycle management, Group Policy administration, authentication, access control, password management, and troubleshooting within a Windows domain environment.

---

## Business Scenario

A growing organization requires centralized identity management for employees across multiple departments.

As the IT Administrator, responsibilities include:

- Deploying Active Directory Domain Services
- Creating Organizational Units
- Managing users and groups
- Applying Group Policy
- Managing shared folder permissions
- Enforcing password policies
- Troubleshooting authentication issues

---

## Objectives

✔ Install Windows Server

✔ Configure Active Directory Domain Services

✔ Promote the server to a Domain Controller

✔ Create Organizational Units

✔ Create Users and Security Groups

✔ Join a Windows 11 client to the domain

✔ Configure Group Policy

✔ Configure Shared Folder Permissions

✔ Test Authentication

✔ Simulate Help Desk Tickets

---

## Lab Environment

| Component | Technology |
|-----------|------------|
| Hypervisor | VirtualBox |
| Server | Windows Server 2022 |
| Client | Windows 11 |
| Identity | Active Directory Domain Services |
| Policy | Group Policy |
| File Sharing | NTFS Permissions |
| Authentication | Windows Authentication |

---

## Architecture
Windows Server 2022 (Domain Controller)
│
├── Active Directory
├── Organizational Units
├── Group Policy
├── Security Groups
└── Shared Folder

↓

Windows 11 Client

↓

Domain Authentication

↓

File Access

---

## Project Walkthrough

### 1. Install Windows Server

Screenshot

Description

---

### 2. Configure Active Directory

Screenshot

Description

---

### 3. Create Organizational Units

Screenshot

Description

---

### 4. Create Users

Screenshot

Description

---

### 5. Create Security Groups

Screenshot

Description

---

### 6. Configure Group Policy

Screenshot

Description

---

### 7. Configure Password Policy

Screenshot

Description

---

### 8. Configure Shared Folder Permissions

Screenshot

Description

---

### 9. Join Windows 11 Client

Screenshot

Description

---

### 10. Test Authentication

Screenshot

Description

---

### 11. Help Desk Ticket Simulation

Screenshot

Description

---

## Skills Demonstrated

- Active Directory Administration
- Identity & Access Management
- Windows Server Administration
- Organizational Units
- Group Policy
- RBAC
- Password Management
- User Provisioning
- Authentication
- Windows Administration
- Help Desk Troubleshooting
- Documentation

---

## Business Impact

This project demonstrates how centralized identity management improves security, simplifies user administration, enforces consistent password policies, and supports efficient access management within enterprise environments.

The implementation mirrors many of the day-to-day responsibilities performed by Help Desk Analysts, System Administrators, and Identity & Access Management professionals.

---

## Lessons Learned

This project strengthened my understanding of enterprise identity management, Group Policy administration, authentication workflows, and Windows Server management. It also reinforced the importance of documenting administrative procedures and following structured troubleshooting processes.

---

## Future Improvements

- Microsoft Entra ID Integration
- Hybrid Identity
- PowerShell Automation
- Conditional Access
- Azure AD Connect
