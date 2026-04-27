# Windows 11 — Firewall & Microsoft Store Failure
**Date:** 2025  
**System:** Windows 11 (24H2 -> upgraded to 25H2)  
**Resolution:** Full clean OS reinstall via bootable USB  

---

## Incident Summary
While attempting to reinstall the Minecraft launcher, the Microsoft Store was 
discovered to be non functional. Further investigation revealed the root cause 
was a corrupted Windows update that had broken the Windows Defender Firewall 
service and its dependencies, causing the Store to be unable to authenticate 
or load. All standard repair attempts failed. The issue was ultimately resolved 
by performing a full clean OS reinstall via bootable USB.

---

## Environment
- OS: Windows 11 (initially 24H2, upgraded to 25H2 during troubleshooting)
- Device: Personal desktop
- Network: Home network

---

## Initial Symptoms
- Microsoft Store opened but was completely blank - unable to log in
- After multiple reboots, Store stopped opening entirely
- Trigger: Attempted to reinstall Minecraft launcher via Microsoft Store

---

## Troubleshooting Timeline

### Phase 1 — Basic Attempts
- Performed multiple PC reboots and resets hoping to resolve the issue
- Result: Problem worsened - Store went from blank to not opening at all
- Ran built-in Windows Troubleshooter
  - Detected and claimed to fix an unrelated issue
  - Core problem remained after re-running -> confirmed it was a separate issue
- Concluded built-in tools were insufficient

### Phase 2 — PowerShell Research & Repair Commands
Researched via YouTube and Google, which pointed toward PowerShell repair tools.
All commands run with PowerShell as Administrator.

**System File & Image Repair:**
- `sfc /scannow` - scanned and attempted repair of corrupted system files
- `DISM /Online /Cleanup-Image /CheckHealth` - checked if image was flagged corrupt
- `DISM /Online /Cleanup-Image /ScanHealth` - deeper image scan
- `DISM /Online /Cleanup-Image /RestoreHealth` - attempted image repair

**Network Stack Reset:**
- `netsh winsock reset` - reset Windows network socket stack
- `netsh int ip reset` - reset IP configuration
- `ipconfig /flushdns` - cleared DNS resolver cache

**Firewall Service Commands:**
- `sc query mpssvc` - checked status of Windows Firewall service
- `sc qc MpsSvc` - queried full configuration of firewall service including dependencies
- `net start mpssvc` - attempted to manually start the Firewall service

**Microsoft Store Re-registration:**
- `wsreset.exe` - reset and cleared Microsoft Store cache
- `Get-AppXPackage -AllUsers | Foreach {Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml"}` — re-registered all built-in Windows apps

**Result:** No commands resolved the issue. Repair tools ran without errors but 
the root problem persisted.

### Phase 3 — Services Investigation (services.msc)
- Accessed Windows Services panel via Win+R -> `services.msc`
- Began researching how Windows services were interconnected
- Discovered the Microsoft Store depends on the Firewall service being active
- Identified the five direct dependencies of Windows Defender Firewall (MpsSvc):

| Service | Role |
|---|---|
| Base Filtering Engine (BFE) | Most critical dependency. Handles packet filtering and firewall rule enforcement |
| Remote Procedure Call (RPC) | Core Windows communication service required by many system components |
| DCOM Server Process Launcher | Required by RPC/DCOM infrastructure |
| RPC Endpoint Mapper | Maps RPC services to correct network endpoints |
| Windows Defender Firewall Authorization Driver (mpsdrv) | Kernel driver that works with MpsSvc for packet authorization and filtering |

- **Key finding:** Firewall service was the only one in a broken state, but because 
its dependencies were compromised, it could not function - which cascaded into 
Store failure
- Attempted to access Firewall settings directly - panel was completely inaccessible
- All manual reset attempts on firewall-related settings failed

### Phase 4 — Microsoft Support Escalation (Contact 1)
- Exhausted all self-troubleshooting options
- Contacted Microsoft IT Support
- First agent recommended a Windows in-place upgrade using an ISO file
  - This reinstalls Windows on top of itself without wiping personal files
  - Checked Windows version using winver (Win+R -> `winver`) - confirmed on 24H2
  - Performed in-place upgrade to 25H2 independently following agent guidance
- **Result:** In-place ISO upgrade did not resolve the issue

### Phase 5 — Microsoft Support Escalation (Contact 2)
- Returned to Microsoft Support after continued personal research
- Had already formed the hypothesis that a full clean reinstall was necessary
- Second agent confirmed: underlying system corruption that repair tools 
and in-place upgrades could not reach
- Recommended full OS reinstall via bootable USB using Microsoft ISO
- Microsoft Support sent official step-by-step instructions via email
- *Email documentation retained as proof of recommended resolution path*

### Phase 6 — Data Backup
Before proceeding with full wipe, secured all important data:
- Copied all needed files onto spare USB drives manually
- Verified backup integrity by plugging USB into a separate device and 
confirming files were accessible
- Uploaded second copy to Google Drive as redundant backup
- Only proceeded with reinstall after both backups were confirmed

### Phase 7 — Clean Install via Bootable USB
- Created bootable USB using Microsoft ISO file
- Booted system from USB and performed full clean installation of Windows 11
- Drive completely wiped - all corruption, broken services, and potential 
malware eliminated
- Post-install: Windows Defender Firewall fully functional, all dependent 
services running correctly, Microsoft Store loading and working normally

---

## Root Cause
A corrupted Windows update broke the Windows Defender Firewall service (MpsSvc) 
and its core dependencies. Because the Microsoft Store requires an active firewall 
and authenticated network services to function, it became completely non-operational. 
The corruption was deep enough that SFC, DISM, and an in-place upgrade could not 
reach it. Only a full clean installation resolved the issue.

---

## Resolution
Full clean OS reinstall via bootable USB using a Microsoft ISO file.

**Why bootable USB clean install vs Reset this PC:**
- Reset this PC retains some system files and can miss deep corruption
- Bootable USB writes a completely fresh image - nothing carried over
- More effective against malware and deep system corruption
- More reliable and complete than any repair-based approach
- A fundamental real world IT skill worth knowing

---

## Tools & Methods Used
- Windows Troubleshooter (built-in)
- PowerShell (Administrator)
- SFC, DISM, netsh, ipconfig, wsreset, sc query, sc qc, net start, Get-AppXPackage
- services.msc (Win+R)
- winver (Win+R)
- Windows ISO file
- Bootable USB drive
- USB drives (data backup)
- Google Drive (cloud backup)
- Microsoft Support (two contacts, email documentation retained)

---

## Key Learnings
- Windows services are deeply interdependent - one failure cascades into many
- The Microsoft Store relies on firewall and network services being active to authenticate
- How to read and use the Services panel (services.msc) for diagnosis
- The difference between SFC and DISM and when each is appropriate
- How to query service dependencies using sc qc
- When to escalate - recognizing the limits of self-troubleshooting
- How to work with vendor support effectively and document the interaction
- In-place upgrade vs Reset this PC vs clean USB install - why they produce different results
- Proper backup strategy: local USB + cloud backup + verification on a second device