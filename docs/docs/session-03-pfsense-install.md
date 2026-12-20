# Session 3: Building and Installing the pfSense Firewall

**Date:** December 20, 2026
**Goal:** Build a VM for pfSense with two network interfaces (WAN and LAN), install pfSense CE, and verify it can reach the internet.

**Result:** pfSense CE 2.9.2 running with WAN on VMware NAT (DHCP 192.168.137.128/24) and LAN on the isolated lab network (172.16.10.1/24, DHCP server for .100–.199). Internet verified, snapshot taken.

---

## Part 1: Build the VM

### Storage location
Created `D:\VMs` next to `D:\ISOs`. Each VM gets its own subfolder (`D:\VMs\pfSense`).

**Why:** VM disks are large (20–60 GB each). Keeping them off C: stops the Windows drive from filling up, and one folder per VM makes backup, moving, and deletion simple.

### New Virtual Machine wizard (Custom)

| Setting | Choice | Why |
|---|---|---|
| Configuration type | **Custom (advanced)** | Typical gives only one network adapter. A firewall sits *between* two networks, so it needs two |
| Hardware compatibility | Workstation 25H2 or later (default) | Limits (128 GB RAM, 10 NICs) are far above what pfSense needs |
| OS installation | **Install the OS later** | Both network adapters must be connected to the right networks *before* the installer runs; VMware's Easy Install also doesn't suit pfSense |
| Guest OS | Other → **FreeBSD 15 64-bit** | pfSense is built on FreeBSD. This tells VMware which virtual hardware the OS has drivers for |
| Name / location | **pfSense**, `D:\VMs\pfSense` | Name says what the VM *does*; location keeps it off C: |
| CPU | **1 processor × 2 cores** | Room for routing all lab traffic and future packages like Suricata. Right-sized for a shared host |
| Memory | **2048 MB** | VMware's 256 MB is a generic FreeBSD guess, not a firewall number. 2048 = 2 GB (memory counts in powers of 2) |
| Network (adapter 1) | **NAT (VMnet8)** | Becomes the WAN: internet through the host without joining the home network |
| I/O controller / disk type | **LSI Logic / SCSI** | Widely supported, so FreeBSD has the driver built in |
| Disk | **New, 20 GB, thin-provisioned, single file** | Thin provisioning: the file grows only as used. Single file because NTFS has no 4 GB limit |

![Hardware compatibility](../screenshots/s03-01-hardware-compatibility.png)
![Install OS later](../screenshots/s03-02-guest-os-installation.png)
![Guest OS](../screenshots/s03-03-select-guest-os.png)
![Name and location](../screenshots/s03-04-name-vm-default.png)
![Processors](../screenshots/s03-05-processor-config-default.png)
![Memory](../screenshots/s03-06-memory-default.png)
![Network type](../screenshots/s03-07-network-type-nat.png)
![I/O controller](../screenshots/s03-08-io-controller.png)
![Disk type](../screenshots/s03-09-disk-type.png)
![New disk](../screenshots/s03-10-select-disk.png)
![Disk capacity](../screenshots/s03-11-disk-capacity-default.png)
![Disk file](../screenshots/s03-12-disk-file.png)

**Avoided "Use a physical disk":** it gives the VM direct control of a real drive, and the installer would wipe it.

### Review before Finish
Checked the summary against the plan before committing (change management habit).

![Summary](../screenshots/s03-13-ready-to-create-summary.png)

### Customize Hardware

![Hardware before changes](../screenshots/s03-14-customize-hardware-default.png)

1. **Removed Sound Card and USB Controller.** Hardening / attack-surface reduction: every device brings driver code that could have bugs, and a firewall needs neither. Same principle as CIS Benchmarks: disable what you don't use.

   ![After removal](../screenshots/s03-15-hardware-after-removal.png)

2. **Added Network Adapter 2 → Custom: VMnet2.** This is the LAN, the isolated lab side. "Custom" is required to pick a specific VMnet; choosing "Host-only" would have put the LAN on VMnet1, which *is* connected to the host.

   ![Adapter 2 on VMnet2](../screenshots/s03-16-network-adapter-2-vmnet2.png)

   The device list kept showing "NAT" for adapter 2 until refreshed. Re-checked to confirm it reads **Custom (VMnet2)**:

   ![Verified](../screenshots/s03-17-adapter-2-summary-verified.png)

3. **Attached the pfSense ISO** to the virtual CD/DVD with *Connect at power on*.

   ![ISO attached](../screenshots/s03-18-cdrom-iso-attached.png)

![VM created](../screenshots/s03-19-pfsense-vm-created.png)

### Recording MAC addresses before first boot
The installer identifies network cards only by name and MAC address, so I recorded each adapter's MAC first to map WAN and LAN with evidence instead of guessing. The MAC fields were blank (VMware assigns them at first power-on), so I used **Generate**.

![MAC blank](../screenshots/s03-20-adapter-advanced-mac-blank.png)

| Role | Adapter | Network | MAC |
|---|---|---|---|
| WAN | Network Adapter | VMnet8 (NAT) | `00:50:56:3F:CB:A1` |
| LAN | Network Adapter 2 | VMnet2 | `00:50:56:34:5D:DD` |

![WAN MAC](../screenshots/s03-21-wan-mac-generated.png)
![LAN MAC](../screenshots/s03-22-lan-mac-generated.png)

**OUI:** the first half of a MAC (`00:50:56`) identifies the manufacturer, VMware here. Analysts use OUIs to identify unknown devices; malware checks them to detect sandboxes (sandbox evasion).

---

## Part 2: Install pfSense

The Netgate Installer is a text interface: arrow keys/Tab to move, Enter to select, Ctrl+Alt releases the mouse to Windows.

![Copyright notice](../screenshots/s03-23-netgate-installer-copyright.png)
![Welcome](../screenshots/s03-24-installer-welcome.png)

### Interface assignment
Matched interfaces by MAC: **em0 = `00:50:56:3f:cb:a1` = WAN**, **em1 = `00:50:56:34:5d:dd` = LAN**. Both showed *(active)*: virtual cables connected. `em` is FreeBSD's driver name for Intel network cards, which VMware emulates.

![WAN selection](../screenshots/s03-25-wan-interface-assignment.png)

**WAN:** DHCP client (VMware's NAT network hands out 192.168.137.x, like an ISP), no VLAN tagging.

![WAN mode](../screenshots/s03-26-wan-network-mode.png)

**LAN:** changed the generic defaults to the lab plan.

| Setting | Default | Set to | Why |
|---|---|---|---|
| Mode | STATIC | STATIC | A gateway's address must never change |
| IP address | 192.168.1.1/24 | **172.16.10.1/24** | pfSense is the lab's gateway; .1 by convention |
| DHCP server | enabled | enabled | pfSense is the lab's only DHCP server (VMware's is off on VMnet2) |
| DHCP range | .100–.199 on 192.168.1.x | **172.16.10.100–172.16.10.199** | Leaves .2–.99 for servers with fixed IPs, avoiding IP conflicts |

![LAN defaults](../screenshots/s03-27-lan-network-mode-default.png)
![LAN configured](../screenshots/s03-28-lan-network-mode-set.png)
![Interface confirmation](../screenshots/s03-29-interface-assignment-confirm.png)

The installer reported **"Detected: VMware Virtual Machine"**, the same kind of check malware uses for sandbox evasion.

### Edition, disk, and version
- **Install CE** (Community Edition, free). Reaching this screen proved the WAN worked: the installer contacted Netgate's servers online.

  ![Install CE](../screenshots/s03-30-subscription-validation-install-ce.png)

- **ZFS + GPT.** ZFS checksums every block (integrity, the "I" in the CIA triad), survives sudden power loss, and supports rollback. GPT is the modern partition table that replaced MBR.

  ![ZFS and GPT](../screenshots/s03-31-installation-options-zfs-gpt.png)

- **Stripe** (only option with one disk, no redundancy). Real firewalls often use mirrors (RAID 1) for availability. In the lab, snapshots cover recovery. **RAID is not a backup.**

  ![Stripe](../screenshots/s03-32-zfs-vdev-stripe.png)

- **Disk da0** (20 GB VMware virtual SCSI) was the only disk visible, which shows that the VM can't see the host's real drives. Confirmed the destructive wipe only after checking the target.

  ![Disk selection](../screenshots/s03-33-disk-selection-da0.png)
  ![Confirm](../screenshots/s03-34-confirm-destroy-da0.png)

- **pfSense CE 2.9.2 (current)**, matching the stable release on pfsense.org. Older versions lack security fixes.

  ![Version](../screenshots/s03-35-ce-version-select.png)

### Install completed
The log ended with *"pfSense Post Installation setup .. done."* The GPU driver messages above it are informational package notes, not errors. **Reading logs means telling routine lines from the ones that matter.**

![Install done](../screenshots/s03-36-installation-details-done.png)

---

## Part 3: First boot and verification

### Troubleshooting: locked CD-ROM
Disconnecting the ISO before reboot triggered *"The guest operating system has locked the CD-ROM door."* The installer was still running from the ISO. I chose **No** rather than force-ejecting a device in use, rebooted from inside pfSense, and it booted from its own disk.

![CD-ROM lock](../screenshots/s03-37-cdrom-locked-warning.png)

### Console
![pfSense console](../screenshots/s03-38-pfsense-console-first-boot.png)

- **WAN (em0):** DHCP, 192.168.137.128/24 from VMware NAT
- **LAN (em1):** 172.16.10.1/24
- Hostname `pfSense.home.arpa` (`home.arpa` is reserved for home networks, RFC 8375)

### Troubleshooting: ping failure

**Symptom:** console *Ping host* to `netgate.com` failed with `ping: UDP connect: Invalid argument`.

![Ping error](../screenshots/s03-39-ping-netgate-error.png)

**Clue:** not "unknown host," so DNS likely resolved the name. **Hypothesis:** the name resolved to an IPv6 address the lab can't use.

**Test 1, isolate connectivity:** pinged `8.8.8.8` (IPv4, no DNS). **3/3 replies, 0% loss.** Internet path works.

![Ping 8.8.8.8](../screenshots/s03-40-ping-8888-success.png)

**Test 2, inspect DNS and force IPv4:**

```
drill netgate.com AAAA   ->  ::ffff:199.60.103.4, ::ffff:199.60.103.104
ping -4 -c 3 netgate.com ->  199.60.103.4, 3/3 received, 0% loss
```

![DNS and forced IPv4](../screenshots/s03-41-drill-aaaa-ping4.png)

**Root cause:** the AAAA (IPv6) answers were **IPv4-mapped IPv6 addresses** (`::ffff:x.x.x.x`), a format meant only inside software, not for network traffic. Plain `ping` chose the IPv6 answer, and FreeBSD refused to send to a mapped address. Forcing IPv4 works.

**Conclusion:** DNS works, IPv4 internet works, and the lab is configured correctly. The hypothesis pointed in the right direction; the exact cause came from the evidence.

**Also noticed:** DNS answers came from `::1`, pfSense's own resolver. Timestamps are in **UTC**; the time zone will be set in the setup wizard, because consistent timestamps are essential for correlating logs in a SIEM.

### Snapshot
Took snapshot **"pfSense 2.9.2 clean install"**: a rollback point before any configuration changes.

![Snapshot](../screenshots/s03-42-snapshot-manager.png)

---

## Still to do
- Run the web setup wizard. It has to be opened from a VM on VMnet2, since the host is deliberately not on the lab network.
- Change the default admin password (default credentials are one of the most common real-world entry points).
- Set the time zone.

## Lessons learned
- Build the hardware first, then install. Network adapters must be on the right networks before the installer runs.
- Record identifiers (MACs) before you need them, and match by evidence, not assumption.
- Verify every change from a second angle (device list refresh, ipconfig, console output).
- Don't force-remove a device that's in use.
- Troubleshoot by isolating one variable at a time: connectivity vs. DNS vs. IPv4/IPv6.
- Snapshot after reaching a known-good state.
