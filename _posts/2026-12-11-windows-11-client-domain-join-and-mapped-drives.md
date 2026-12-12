---
layout: post
title: "Joining a Windows 11 Client to the Domain and Mapping Drives with Group Policy"
---

In my [last post]({{ site.baseurl }}{% post_url 2026-12-06-setting-up-tiered-slas-in-osticket %}), I set up tiered SLAs for my help desk. Until now, every test happened on the domain controller itself, because standard users can't sign in there. This time I built the missing piece: a **Windows 11 client**, CLIENT01, joined to `helenlab.local`, so Northfield Supply's employees can actually sign in, open their shared folders, and get their department's drive automatically.

It took longer than expected, and almost every delay turned out to be a useful lesson.

## The plan

| Setting | Value |
|---|---|
| Name | CLIENT01 |
| OS | Windows 11 Enterprise Evaluation |
| Resources | 4 GB RAM, 2 CPUs, 64 GB VirtIO disk |
| Firmware | UEFI with Secure Boot, plus an emulated TPM 2.0 |
| DNS | DC01 (192.168.122.10) |
| Location in AD | Lab Computers OU |

The edition matters: Windows 11 **Home can't join a domain**, so I used the Enterprise evaluation.

## Building the VM

Windows 11 has stricter requirements than Windows Server, so the VM needed **Secure Boot firmware** and a **TPM 2.0**.

### Problem: "only a single TPM non-proxy device is supported"

**Symptom:** virt-manager refused to start the install.

**Cause:** virt-manager had automatically added a TPM when it detected Windows 11, and I had added a second one by hand. A VM can only have one.

**Fix:** Removed the extra TPM and kept the emulated TPM 2.0.

As with DC01, the installer couldn't see the disk until I loaded the **VirtIO storage driver** from the virtio-win CD, this time from `viostor\w11\amd64`.

During setup, Windows went straight to creating a **local account**, because there was no network driver yet. That account matters: it's the way back in if the domain join ever fails. Real companies keep a managed local admin account on every PC for the same reason.

## Pointing DNS at the domain controller

The lab network's DHCP hands out its own DNS server, which knows nothing about `helenlab.local`. So before joining, I pointed the client at DC01:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.122.10
ping dc01.helenlab.local
Resolve-DnsName helenlab.local
```

Clients find domain controllers through DNS, so **DNS pointing at the wrong server is the most common reason a domain join fails**. Checking it first saved me from that one.

## Joining the domain

```powershell
Rename-Computer -NewName CLIENT01 -Restart
Add-Computer -DomainName helenlab.local -Credential HELENLAB\helen.admin -OUPath "OU=Lab Computers,DC=helenlab,DC=local" -Restart
```

`-OUPath` puts the computer straight into my Lab Computers OU instead of the default Computers container, so computer policies can be linked to it later. The join failed a few times first, each for a different reason.

### Problem: two commands ran as one

**Symptom:** "A parameter cannot be found that matches parameter name 'NewName'."

**Cause:** When pasting, two commands landed on the same line, so PowerShell read the rename as extra options for the DNS check.

**Fix:** Ran each command on its own line.

### Problem: "The user name or password is incorrect"

**Cause:** I had left the placeholder username in the command instead of my real admin account.

**Fix:** Looked up the account on DC01:

```powershell
Get-ADGroupMember "Domain Admins" | Select Name, SamAccountName
```

The useful part: this error proved the client **had reached the domain controller**. DNS and the network were fine, and only the credentials were wrong.

### Problem: "The user's password must be changed before signing in"

**Cause:** My admin account had been created with **User must change password at next logon**. A desktop sign-in can show a "change your password" screen, but a domain join or script can't, so it simply fails.

**Fix:** On DC01:

```powershell
Set-ADAccountPassword helen.admin -Reset -NewPassword (Read-Host "New password" -AsSecureString)
Set-ADUser helen.admin -ChangePasswordAtLogon $false
```

After that, the join worked, CLIENT01 appeared in the Lab Computers OU, and I could sign in as `HELENLAB\jsmith` and `HELENLAB\pshah`.

## Testing the shares as real users

With real sign-ins, I could finally test my department shares from the user's side:

- **Jane Smith (HR)** saw Company and HR at `\\DC01` and could create files in HR.
- **Priya Shah (Sales)** saw only Company and Sales. HR was hidden by access-based enumeration, and typing `\\DC01\HR` directly gave Access denied.

## Mapping drives with Group Policy

Typing `\\DC01\Sales` isn't realistic for employees, so I created a GPO linked to the Lab Users OU that maps drives at sign-in, using **Group Policy Preferences**:

| Drive | Share | Who gets it |
|---|---|---|
| M: | `\\DC01\Company` | Everyone |
| S: | `\\DC01\Sales` | Sales-Staff |
| H: | `\\DC01\HR` | HR-Staff |
| F: | `\\DC01\Finance` | Finance-Staff |
| I: | `\\DC01\IT` | IT-Staff |
| N: | `\\DC01\Management` | Managers |

Each department drive uses **item-level targeting**, so it only maps for members of that group. The same groups control the NTFS permissions, so one group membership decides both whether someone can open a folder and whether its drive appears.

## The tricky one: Priya's missing S: drive

Everyone got M:, but Priya never got S:. This took the longest to solve, so I worked through it one layer at a time.

**Symptom:** Priya signed in and saw Company (M:), but no Sales (S:) drive.

**1. Was the policy reaching her?** `gpresult /r` showed the drive mapping GPO under **Applied Group Policy Objects**. Yes, so the GPO itself was fine. M: proved that too.

**2. Was she in the right group?** Her account sat in the Sales OU, but being in an OU and being in a group are different things. `whoami /groups` first showed she was missing from Sales-Staff, a leftover from an earlier duplicate OU problem. I added the Sales users to the group and had her sign out and back in. Now the group appeared in her sign-in token, but S: still didn't.

**3. Could she reach the share?** Typing `\\DC01\Sales` opened it fine. On DC01, `Get-SmbShare Sales` and `icacls C:\Shares\Sales` confirmed the share and Sales-Staff's Modify permission. So permissions weren't the problem.

**4. Was the drive mapped but hidden?** `net use` showed only M: connected. S: had never been mapped at all.

**5. Was it a timing issue?** New drive maps sometimes need two sign-ins, because Windows signs in with cached policy and applies changes in the background. Two sign-ins changed nothing.

**Cause:** In the S: drive's targeting, I had **typed** the group name `Sales-Staff` instead of picking it with the **...** button and **Check Names**.

That matters because Windows doesn't really identify groups by name. It uses a unique **SID** (Security Identifier), the long `S-1-5-21-...` numbers shown by `whoami /groups`. Check Names looks the group up in Active Directory and stores its SID in the targeting rule. A typed name can be saved without one, so the rule can't match the groups in the user's sign-in token, and it fails silently.

**Fix:** Re-selected the group with **... → Check Names → OK**, then signed Priya out and back in. **Sales (S:)** appeared.

**Lesson:** Windows matches security principals by SID, not by name. Always resolve names with Check Names, even when the typed name looks correct.

## What I learned

- **Check DNS before a domain join.** Clients find the domain through DNS, so it's the first thing to verify.
- **Error messages tell you how far you got.** "Password incorrect" meant the network and DNS already worked.
- **Accounts flagged to change their password can't be used by scripts or domain joins.**
- **An OU and a group are not the same thing.** Moving someone to the right OU doesn't give them the right access.
- **Troubleshoot one layer at a time:** policy applied, group membership, share and permissions, mapping, then the setting itself. Each check ruled something out.
- **Windows trusts SIDs, not names.** A setting can look right and still fail if the name was never resolved.

## What's next

With real users signing in, I can now work realistic tickets in osTicket from the client side, like "my H: drive is missing" or "I can't open the Finance folder."
