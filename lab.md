---
layout: page
title: The Lab
permalink: /lab.html
---

Northfield Supply is a fictional company I'm building from scratch in my home lab, the way a small business's IT would be set up. The posts are listed in build order, so each one picks up where the last left off.

## The setup

| Machine | Role | OS |
|---|---|---|
| DC01 | Domain controller, DNS, file server | Windows Server 2025 |
| CLIENT01 | Employee workstation | Windows 11 Enterprise |
| osTicket server | Help desk | Ubuntu Server |

All the VMs run under KVM / virt-manager on Linux, on the `192.168.122.0/24` network. The domain is `helenlab.local`.

![helenlab.local lab network diagram](/images/helenlab-network.png)

## Build log

1. [Building a Windows Server 2025 Domain Controller on Linux]({% post_url 2026-11-16-building-a-domain-controller %})
2. [Building a Company in Active Directory: OUs, Users and Groups with PowerShell]({% post_url 2026-11-20-building-users-and-groups-in-active-directory %})
3. [Automating a Help Desk Ticket: Password Reset and Unlock Tools in PowerShell and Perl]({% post_url 2026-11-25-help-desk-automation-powershell-and-perl %})
4. [Locking Down Department File Shares with AD Groups and NTFS Permissions]({% post_url 2026-11-26-department-file-shares-and-ntfs-permissions %})
5. [Building a Help Desk Server: Ubuntu Server and osTicket]({% post_url 2026-11-28-building-a-help-desk-server-with-osticket %})
6. [Setting Up Tiered SLAs in osTicket (and What They're Really For)]({% post_url 2026-12-06-setting-up-tiered-slas-in-osticket %})
7. [Joining a Windows 11 Client to the Domain and Mapping Drives with Group Policy]({% post_url 2026-12-11-windows-11-client-domain-join-and-mapped-drives %})

## Troubleshooting write-ups

- [Troubleshooting a Dell OptiPlex That Wouldn't Boot After a Hard Shutdown]({% post_url 2026-12-10-dell-optiplex-black-screen-troubleshooting %})
