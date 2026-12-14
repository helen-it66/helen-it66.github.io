---
layout: post
title: "Troubleshooting a Dell OptiPlex That Wouldn't Boot After a Hard Shutdown"
date: 2026-12-10
categories: [it-support, troubleshooting, hardware]
tags: [dell, optiplex, windows, ram, post, recovery, chkdsk, sfc, safe-mode]
---

A Dell small form factor desktop froze during normal use and had to be shut down by holding the power button. After that, it wouldn't start properly. This post walks through how I diagnosed it, layer by layer, from power to hardware to Windows, and what each test ruled in or out.

## The setup

- **Machine:** Dell small form factor desktop, regulatory model D15S. That code covers several 2020-era OptiPlex, Vostro and Precision SFF models.
- **OS:** Windows 11
- **Monitor:** ViewSonic, connected by VGA

## Symptom 1: Powers on, spins up, shuts off

Pressing the power button turned on the light, the fans spun up, and then the machine shut itself off again. Nothing reached the screen.

When a PC powers on and then shuts itself off, it's usually failing POST (Power-On Self-Test) before Windows ever loads. So I started with hardware.

### Steps taken

1. **Flea power drain.** Unplugged the PC and held the power button for 30 seconds to clear residual charge.
2. **Removed peripherals.** Left only the keyboard, mouse, monitor and power connected.
3. **Power supply self-test.** These Dell models have a light on the back of the power supply that turns on when the PSU is healthy. It lit up, so **the power supply was ruled out.**
4. **CMOS reset.** Removed the coin-cell battery from the motherboard for 5 minutes to reset the BIOS.
5. **Reseated the RAM.** The memory slots sit under the drive cage on this model, so the cage had to come out first.

None of that fixed it on its own.

## Reading the power button code

Newer OptiPlex systems don't have a separate diagnostic LED panel. Instead, the **power button light blinks a two-part code**: a number of amber blinks, a pause, then a number of white blinks.

This one was blinking **2 amber, 3 white**. Dell's OptiPlex diagnostic reference lists that as **no memory detected**.

That pointed straight at the RAM, even though I'd already reseated it once. The fix was to **reseat it again, firmly**, pushing straight down until both clips snapped shut on their own. The first time, the stick probably wasn't fully seated. After that, the blink code cleared and the power light stayed steady, which means the system was passing POST.

**Lesson:** a reseat only counts if the clips lock on their own. A stick that looks seated but isn't produces exactly the same symptom as a dead one.

## Symptom 2: Dell logo, then a black screen

With the hardware passing POST, the PC now showed the Dell logo, then a black screen. At first there was a mouse cursor on the black screen; later, not even that.

A black screen with a cursor usually means Windows has loaded but the desktop shell (`explorer.exe`) hasn't started. Pressing **Ctrl + Alt + Delete** and **Win + Ctrl + Shift + B** (the graphics driver reset shortcut) did nothing.

### Getting into Windows Recovery

Since normal boot wasn't working, I forced the Windows Recovery Environment by **interrupting boot three times at the Dell logo**. On the fourth start, Windows showed **Preparing Automatic Repair** and then the Advanced options menu.

### A failed System Restore

An earlier System Restore attempt had already failed with:

> System Restore failed to extract the original copy of the directory from the restore point.
> Source: %ProgramFiles%\WindowsApps — Destination: AppxStaging (0x800701b1)

This error often happens when Store app files are locked. In this case, it was more likely a side effect of the unstable memory at the time. Restore reported that nothing had been changed, so I moved on.

### Checking the disk

From Recovery's Command Prompt, I checked that the Windows drive really was C: (Recovery often assigns different letters), then ran:

```
chkdsk C: /f /r
```

Result: **"Windows has scanned the file system and found no problems,"** with **0 KB in bad sectors**. The drive was healthy.

(The "Unable to obtain a handle to the event log" line at the end is normal in Recovery and can be ignored.)

### Checking system files

`sfc /scannow` doesn't work on its own from Recovery, because it has to be pointed at the offline Windows install:

```
sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows
```

My first attempt printed the help text instead of scanning, because I'd typed `/offwinddir` with an extra "d". After fixing the typo, the result was **"Windows Resource Protection did not find any integrity violations."**

So the drive was fine and the system files were fine.

## Safe Mode works, normal boot doesn't

From Advanced options, **Startup Settings → Restart → 4** booted into Safe Mode, and the desktop loaded normally.

This is an important clue. Safe Mode loads only a minimal set of drivers and skips startup apps. If Safe Mode works and normal boot doesn't, the cause is almost always something that loads only in a normal startup:

- the display/graphics driver
- a recent Windows update
- a third-party startup program or service

In Safe Mode I:

1. Backed up important files.
2. Uninstalled the display adapter driver in Device Manager.
3. Disabled non-Microsoft startup apps.
4. Uninstalled recent updates.

Normal boot was **still black**.

## Where it stands

| Layer | Test | Result |
|---|---|---|
| Power supply | PSU self-test light | ✅ Pass |
| Memory | Power button code 2-3 | ✅ Fixed by reseating |
| POST | Steady power light, Dell logo | ✅ Pass |
| Drive | `chkdsk /f /r` | ✅ No errors, 0 bad sectors |
| System files | Offline `sfc /scannow` | ✅ No violations |
| Safe Mode | Boots to desktop | ✅ Works |
| Normal boot | Dell logo → black screen | ❌ Failing (later fixed, see Resolution) |

### A lead worth testing: the VGA cable

While finding the service tag on the back of the case, I noticed the monitor was connected by **VGA**. Safe Mode uses Microsoft's basic display driver, while a normal boot loads the full Intel graphics driver, and that driver can send the picture to a different output (DisplayPort or HDMI), leaving a VGA-only monitor black. The next test is to connect the monitor to the DisplayPort or HDMI port on the back panel, using an adapter if needed.

If that doesn't fix it, the case is ready for Dell support with a complete record of what has already been ruled out.

## Resolution

The fix turned out to be simpler than any of the repairs. We **unplugged every peripheral** (everything except power) and booted the PC. It started normally and reached the desktop. We then plugged everything back in, and it kept working.

Unplugging peripherals had been on the checklist early on, but only while the RAM was still causing POST failures, so its effect couldn't be seen then. Once the memory was fixed, the remaining black screen came from something at the device level that a full disconnect cleared. The most likely candidates are:

- **A USB device or hub hanging during startup.** Windows waits for a device that never finishes initializing, and the desktop never appears.
- **A stuck display handshake.** Unplugging and reconnecting the monitor makes the graphics driver detect it again, which matters on a VGA connection after a driver reinstall.
- **Leftover state from the hard shutdown**, cleared by the full disconnect and power cycle.

Because everything works again with all devices reconnected, there's no single bad device to point to. If the black screen comes back, the next step is to boot with nothing attached, then reconnect one device at a time until it fails.

## Takeaways

- **Work from the bottom up:** power → POST → drive → OS files → drivers. Each passed test narrows the search.
- **Learn your vendor's blink codes.** On modern Dells, the power button light is the diagnostic panel. The 2-amber, 3-white code saved a lot of guessing.
- **"Reseated" isn't a yes/no.** Seat RAM until the clips lock on their own.
- **Offline repair commands need offline paths.** In Recovery, find the real Windows drive letter and use `/offbootdir` and `/offwindir` with sfc.
- **If Safe Mode works, the hardware is probably fine.** Look at drivers, updates and startup items.
- **Repeat simple steps after fixing a deeper fault.** Unplugging peripherals didn't help while the RAM was bad, but it was the final fix once the memory was sorted. One problem can hide the next.
- **Check the boring stuff too.** The cable and port matter, especially when a driver change is involved.
- **Document as you go.** A clear timeline turns a support ticket from "it doesn't work" into a short, useful handoff.
