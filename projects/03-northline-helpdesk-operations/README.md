
# Northline Help Desk Operations — Case Studies

**Project type:** IT Support / Service Desk Operations  
**Environment:** Northline Corp browser-based Help Desk simulation ([SysDesks](https://sysdesks.com/app/tickets))
**Date documented:** 6 December 2026

## Project Overview

This project documents practical Tier 1 Help Desk activities completed in the Northline Corp browser-based simulation.

The case studies cover identity administration, file management, printer troubleshooting and network investigation. Each entry records the reported issue, investigation, corrective action, verification and outcome.

All users, devices and tickets belong to the fictional simulation environment. These exercises are not presented as professional workplace experience.

## Case Study Summary

| Ticket | Issue | Area | Status |
|---|---|---|---|
| INC9261741 | New hire account required in HR OU | Active Directory | Completed |
| INC8506367 | File missing from Desktop | File management | Completed |
| INC8554691 | Printer paper jam | Hardware support | Jam error cleared |
| INC6157073 | Cannot reach the internet | Networking | Investigation in progress |

---

## Case Study 1: New Hire Account Provisioning

**Ticket:** INC9261741  
**Requester:** Priya Nair, HR Generalist  
**New employee:** Morgan Ellis  
**Job title:** HR Coordinator

### Issue

A new employee account needed to be created in the Human Resources organisational unit instead of the default Active Directory location.

### Actions performed

1. Reviewed the onboarding details.
2. Created Morgan Ellis's account directly in the Human Resources OU.
3. Checked that the account was enabled.
4. Verified the job title and OU placement.

### Verification

Confirmed that the account was active, the job title was HR Coordinator and the account was located in the Human Resources OU.

### Outcome

Account provisioning was completed successfully and the ticket was resolved in the simulator.

### Skills demonstrated

- Active Directory user provisioning
- Organisational Unit management
- Account attribute verification
- Onboarding support
- Ticket documentation

---

## Case Study 2: Missing Desktop File

**Ticket:** INC8506367  
**Requester:** Devon Park, Warehouse Supervisor  
**Device:** NL-TAB-0221  
**File:** `Q4 Handover Notes.txt`

### Issue

The user reported that a file had disappeared from the Desktop after organising files in File Explorer.

### Investigation

1. Checked the Desktop folder.
2. Searched This PC but found no result.
3. Checked the Recycle Bin, which was empty.
4. Located the missing file in Documents.

### Root Cause

The file had been moved into Documents rather than deleted.

### Corrective Action

Moved the file from Documents back to the Desktop using the file-management controls in the simulation.

### Verification

Confirmed that the file was present on the Desktop and that Documents no longer contained the original.

### Outcome

The file was restored to its expected location and the ticket was completed in the simulator.

### Skills demonstrated

- File Explorer navigation
- Searching for missing files
- Distinguishing moved files from deleted files
- File restoration
- Verification of file location

---

## Case Study 3: Printer Paper Jam

**Ticket:** INC8554691  
**Device:** Northline PrintStation C33  
**Location:** Second floor

### Issue

The printer displayed a red paper-jam indicator and instructed the user to check the rear door.

### Investigation

1. Opened the printer's front-panel interface.
2. Navigated to Paper Path.
3. Selected the rear door.
4. Confirmed that the printer indicated a jam at the rear access door.

### Corrective Action

1. Opened the rear access door using the printer control panel.
2. Selected the option to remove the jammed sheet.
3. Closed the rear access door securely.

### Verification

Confirmed that the red paper-jam indicator and original error message disappeared.

### Outcome

The paper jam was cleared and the printer no longer displayed the jam error.

**Verification limitation:** A test print was not performed, so successful printing was not independently confirmed. The final ticket closure status was also not confirmed in the notes.

### Skills demonstrated

- Printer front-panel navigation
- Paper-path troubleshooting
- Identifying a jam location
- Following guided hardware troubleshooting procedures
- Verifying error resolution

---

## Case Study 4: Network Connectivity Investigation

**Ticket:** INC6157073  
**User:** Jordan Reyes, Sales  
**Device:** NL-LPT-0447  
**Priority:** P3

### Issue

The user reported that the laptop could not access the internet.

### Observed Symptoms

- Network displayed as unidentified.
- No internet access.
- IPv4 address: `169.254.23.11`
- Browser error: `DNS_PROBE_FINISHED_NXDOMAIN`

### Initial Analysis

The `169.254.x.x` address is an APIPA/link-local address.

Windows may assign itself an APIPA address when it cannot obtain a usable IPv4 configuration from a DHCP server.

This makes DHCP and network connectivity important areas to investigate.

The DNS browser error was also recorded as an observed symptom. It was not treated as proof of a single root cause.

### Investigation Status

The initial investigation was started, and the relationship between IP addressing, DHCP and DNS was reviewed.

A confirmed corrective action, successful connectivity test and ticket resolution were not recorded.

**Status: Investigation in progress.**

### Skills practised

- Recognising APIPA addresses
- Understanding DHCP address assignment
- Identifying DNS resolution symptoms
- Analysing network symptoms
- Separating observed evidence from an unverified root cause

---

## Skills Demonstrated Across the Project

- Tier 1 Help Desk incident handling
- Active Directory account administration
- Organisational Unit management
- Windows File Explorer troubleshooting
- Printer hardware troubleshooting
- Basic networking and IP addressing
- DHCP and DNS fundamentals
- Verification of corrective actions
- Technical documentation and ticket updates

## Environment and Disclaimer

This project was completed in the Northline Corp browser-based Help Desk simulation.

The company, employees, devices and tickets are fictional. The work demonstrates practical learning and troubleshooting ability in a simulated IT support environment. It is not claimed as professional workplace experience.
