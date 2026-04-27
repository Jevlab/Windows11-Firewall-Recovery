# Windows 11 Firewall Recovery
Fixed a corrupted Windows Defender Firewall Service caused by a corrupted Windows 11 Update. Due to failing services, regular troubleshooting commands such as SFC and DISM did not fix the issue, and a full clean installation via bootable USB was the only solution

# Windows 11 Firewall & Microsoft Store Recovery

**Category:** Windows OS / Networking / System Recovery  
**Outcome:** Resolved via full clean OS reinstall using a bootable USB  
**Status:** Complete

## Summary
Diagnosed and resolved a critical Windows 11 system failure caused by a corrupted 
update that broke the Windows Defender Firewall service and all dependent services. 
This cascaded into a complete Microsoft Store failure. Standard repair tools were 
exhausted before escalating to Microsoft Support and performing a full clean OS 
reinstall via bootable USB.

## Tools Used
PowerShell, SFC, DISM, services.msc, winver, Windows ISO, Media Creation Tool,
Bootable USB, Google Drive, Microsoft IT Support

## Documentation
Full troubleshooting timeline, root cause analysis, and key learnings:  
[View Full Documentation](docs/troubleshooting-timeline.md)
