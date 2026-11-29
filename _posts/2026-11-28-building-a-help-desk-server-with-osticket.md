---
layout: post
title: "Building a Help Desk Server: Ubuntu Server and osTicket"
---

In my [last post]({{ site.baseurl }}{% post_url 2026-11-26-department-file-shares-and-ntfs-permissions %}), I set up department file shares. Up to now I'd been fixing problems without any record of them. Real help desks run on tickets, so I built a ticketing system: a second VM, **HELPDESK01**, running Ubuntu Server and **osTicket**, a free open-source help desk.

It was also my first Linux server, which turned out to be half the learning.

## The plan

| Setting | Value |
|---|---|
| OS | Ubuntu Server 24.04 LTS |
| Resources | 2 GB RAM, 2 CPUs, 25 GB disk |
| IP address | 192.168.122.20 (static) |
| DNS | DC01 first (192.168.122.10), so it can find the domain |
| Software | Apache, MariaDB, PHP (a LAMP stack) and osTicket v1.18.4 |

Running it on its own VM keeps the domain controller clean, and managing it over SSH from my Linux desktop meant copy and paste actually worked.

## Installing Ubuntu Server

The installer was mostly straightforward, with a few surprises.

### Problem: virt-manager couldn't identify the OS

**Symptom:** "You must select an OS" when creating the VM.

**Cause:** The ISO was newer than virt-manager's list of known systems.

**Fix:** Unticked automatic detection and chose the closest Ubuntu version. The choice only sets sensible default hardware.

### Problem: half the disk was missing

**Symptom:** The storage summary showed `/` at 11.5 GB on a 25 GB disk, with the rest listed as free space.

**Cause:** Ubuntu's default **LVM** layout only gives the main volume about half the disk.

**Fix:** Edited `ubuntu-lv` to the maximum size before installing. Afterwards, the same thing can be done with:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

LVM (Logical Volume Manager) is standard on Linux servers because storage can be grown later without reinstalling.

### Problem: the static IP wouldn't save

**Symptom:** In the installer's network screen, the gateway and DNS servers kept disappearing.

**Fix:** I installed with DHCP instead, then set the static IP afterwards in a config file, which is how many admins do it anyway.

## Setting a static IP with netplan

Ubuntu Server stores network settings in YAML files under `/etc/netplan/`:

```yaml
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      addresses: [192.168.122.20/24]
      routes:
        - to: default
          via: 192.168.122.1
      nameservers:
        addresses: [192.168.122.10, 192.168.122.1]
        search: [helenlab.local]
```

YAML depends on spaces, not tabs, so indentation mistakes break it. Two more things I learned:

- **cloud-init can overwrite this file at boot**, so I disabled its network handling with `network: {config: disabled}` in `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.
- **Running `sudo netplan apply` over SSH freezes the session**, because the server has just moved to a new address. That's expected: reconnect to the new IP.

Then I checked it all:

```bash
ip -4 a
ip -4 route
ping -4 -c 3 ubuntu.com
ping -4 -c 3 dc01.helenlab.local
```

The last ping proved HELPDESK01 could find the domain controller through my domain's DNS.

## Installing osTicket

### The stack

```bash
sudo apt install -y apache2 mariadb-server unzip php php-mysql php-imap php-gd php-intl php-mbstring php-xml php-apcu php-zip php-curl
```

osTicket 1.17 and newer support PHP 8.2 to 8.4, and Ubuntu 24.04 ships PHP 8.3, so no extra repositories were needed. Older guides that add a PHP 8.2 repository are out of date.

### The database

I created a database and a dedicated user that can only reach that one database, which follows least privilege:

```sql
CREATE DATABASE osticket;
CREATE USER 'osticket'@'localhost' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON osticket.* TO 'osticket'@'localhost';
FLUSH PRIVILEGES;
```

### Problem: I left the example password in

**Symptom:** I pasted the SQL without replacing the placeholder password.

**Fix:** Changed it with `ALTER USER 'osticket'@'localhost' IDENTIFIED BY '...';`. If the installer had already run, the new password would also need to go into osTicket's config file.

**Lesson:** Changing a password and updating everywhere it's used is called **credential rotation**, and forgetting the second half is a classic way to break an app.

### Problem: "Not Found" at the installer

**Symptom:** Opening `/osticket/setup` returned an Apache "Not Found" page.

**Investigation:** The Apache footer showed the web server itself was fine, so the problem was the files. `ls /var/www/html` showed no osticket folder, and `/tmp` was empty.

**Cause:** Ubuntu empties `/tmp` on every reboot, and I had rebooted between downloading and moving the files.

**Fix:** Downloaded the latest release again, this time pulling the link straight from GitHub's API:

```bash
wget $(curl -s https://api.github.com/repos/osTicket/osTicket/releases/latest | grep browser_download_url | grep '\.zip' | cut -d '"' -f 4)
```

### Locking it down

The installer needs to write to its config file, so it starts writable, then gets locked:

```bash
sudo chmod 0644 /var/www/html/osticket/include/ost-config.php
sudo rm -rf /var/www/html/osticket/setup
```

Deleting the `setup` folder matters. Without that, anyone who found the page could reinstall over the help desk.

## Setting it up for Northfield Supply

osTicket has two panels: the **Admin Panel** for setting up the system and the **Agent Panel** for working tickets. I configured:

| Item | Setting |
|---|---|
| SLA plan | Standard, 8 hours, so tickets can go overdue |
| Departments | Help Desk, plus a **Private** HR department for confidential requests |
| Help topics | Password reset, Account locked, Folder access, New hire, Offboarding, Hardware |
| Agents | Me, plus a second technician |
| Users | A few Northfield employees to submit tickets |

An **SLA (Service Level Agreement)** is a promise about how fast tickets get handled. Real help desks usually set different targets by priority, for both first response and resolution, and work tickets in order of which is closest to breaching.

## What I learned

- **Linux servers are configured in files**, and reading `ip -4 a` and `ip -4 route` is the first step in any network problem.
- **The error page tells you where to look.** An Apache "Not Found" meant the server worked and the files were missing.
- **Clean up after installers.** File permissions and leftover setup pages are real security issues.
- **Shut down before taking a snapshot**, especially on servers running databases, so nothing is caught mid-write.

## What's next

Working real tickets through the full life cycle: open, triage, assign, fix, note, reply and close, including escalating a request to HR for approval. After that, a Windows 11 client so users can sign in and actually open those shared folders.
