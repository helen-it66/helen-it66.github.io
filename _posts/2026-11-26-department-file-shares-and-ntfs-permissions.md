---
layout: post
title: "Locking Down Department File Shares with AD Groups and NTFS Permissions"
---

In my [last post]({{ site.baseurl }}{% post_url 2026-11-25-help-desk-automation-powershell-and-perl %}), I automated password resets and account unlocks. This time I gave Northfield Supply somewhere to keep its files: a shared folder for each department, locked down so each team can only open its own.

"I can't open the HR folder" is one of the most common help desk tickets, so understanding how these permissions work is worth the effort.

## The plan

| Share | Who can read and edit |
|---|---|
| Company | All-Staff |
| Sales | Sales-Staff |
| HR | HR-Staff |
| Finance | Finance-Staff |
| Management | Managers |
| IT | IT-Staff |

Domain Admins and SYSTEM get Full Control on everything. Access is given to the **security groups** I created earlier, never to individual people, so when someone joins or changes teams, only their group membership changes.

## Two layers of permissions

Windows checks two separate sets of permissions on a shared folder, and **the more restrictive one wins**:

| Layer | When it applies |
|---|---|
| Share permissions | When someone connects over the network, like `\\DC01\HR` |
| NTFS permissions | Whenever anyone opens the folder, locally or over the network |

The common practice, and what I followed, is to leave share permissions open (Authenticated Users: Full Control) and do all the real control with NTFS. That way there's only one place to look when something goes wrong.

## Building it with PowerShell

I used a **hashtable** to pair each share with its group, then looped through it:

```powershell
$shares = @{
  "Company"    = "All-Staff"
  "Sales"      = "Sales-Staff"
  "HR"         = "HR-Staff"
  "Finance"    = "Finance-Staff"
  "Management" = "Managers"
  "IT"         = "IT-Staff"
}

foreach ($name in $shares.Keys) {
  $path  = "C:\Shares\$name"
  $group = $shares[$name]

  New-Item -ItemType Directory -Path $path -Force | Out-Null

  New-SmbShare -Name $name -Path $path `
    -FullAccess "NT AUTHORITY\Authenticated Users" `
    -FolderEnumerationMode AccessBased

  icacls $path /inheritance:r /grant:r `
    "HELENLAB\Domain Admins:(OI)(CI)F" `
    "SYSTEM:(OI)(CI)F" `
    "HELENLAB\${group}:(OI)(CI)M"
}
```

The parts that took me longest to understand:

| Piece | What it does |
|---|---|
| `-FolderEnumerationMode AccessBased` | Hides folders a user can't open, so Sales never even sees HR |
| `/inheritance:r` | Removes permissions copied from `C:\`, including the default "Users can read" |
| `/grant:r` | Replaces the permissions with exactly the ones listed |
| `F` and `M` | Full Control, and Modify (read, write, delete, but not change permissions) |
| `(OI)(CI)` | Object Inherit and Container Inherit: applies to every file and subfolder inside |
| `${group}` | Braces are needed because a colon comes right after the variable name |

Without `/inheritance:r`, every domain user would still be able to read the HR folder through permissions inherited from the drive. That one flag is the difference between a locked folder and one that only looks locked.

## Testing it without a client PC

Standard users can't sign in to a domain controller, so I couldn't just log in as Priya and try. Instead I used **Effective Access**: Properties, Security, Advanced, Effective Access, then choose a user.

- **pshah** (Sales) on the HR folder: every permission denied by the NTFS file permissions.
![Effective access for Priya Shah on the HR share](/images/pshah_access.png)

- **jsmith** (HR Manager) on the HR folder: read, write and delete allowed.
![Effective access for Jane Smith on the HR share](/images/jsmith_access.png)
Jane has **Delete** but not **Delete subfolders and files**. That's expected: the second one is only part of Full Control. She can still delete HR files, because Modify gives her Delete on every item inside the folder.

I also checked the permissions from PowerShell:

```powershell
Get-SmbShare | Where Path -like "C:\Shares\*"
icacls C:\Shares\HR
```

## The tickets this creates

These are the folder tickets I'll practise once my Windows 11 client is set up:

- **"Kevin can't open the HR folder."** Check his groups with `Get-ADPrincipalGroupMembership ktran`.
- **"I was added to the group but still can't get in."** Group changes only apply at the next sign-in, so sign out and back in.
- **"Laura needs the Management folder."** Add her to Managers, with approval.

## What I learned

- **Permissions belong on groups, not people.** It keeps access consistent and makes changes simple.
- **Share and NTFS permissions stack**, and the stricter one wins. Keeping one layer open avoids confusing double problems.
- **Inherited permissions are easy to miss.** A folder can look locked down while still letting everyone read it.
- **Effective Access answers "can this person get in?"** without guessing.

## What's next

Next, a help desk server: an Ubuntu VM running osTicket, so these problems arrive as real tickets.
