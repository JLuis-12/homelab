# Session 1: Planning

**Date:** December 19, 2026
**Goal:** Check whether my PC can host a security lab, choose a hypervisor, and design the lab network before installing anything.

## 1. Hardware review

| Component | Spec | Why it matters |
|---|---|---|
| CPU | Intel Core i9-11900K (8 cores / 16 threads) | Enough cores to run 5+ VMs at once |
| RAM | 64 GB | The biggest limit for a lab. Five VMs need about 22 GB, leaving plenty for the host |
| Storage | 3.6 TB, about 2.2 TB free | VMs and ISOs take hundreds of GB |
| OS | Windows 11 Home | Decides which hypervisor I can use |

**Virtualization check:** Task Manager → Performance → CPU showed **Virtualization: Enabled**. VMs need the CPU's hardware virtualization (Intel VT-x) turned on in the BIOS. Without it, the hypervisor won't run VMs at all.

## 2. Choosing a hypervisor

A **hypervisor** is the software that creates and runs virtual machines.

- **Hyper-V** is built into Windows, but only Pro, Enterprise, and Education editions. My PC runs **Windows 11 Home**, so it was not an option.
- **VMware Workstation Pro** has been free for personal use since 2024 and runs on Windows 11 Home. **Chosen.**

## 3. Network design

Before building anything, I checked my host's network with `ipconfig` so the lab range would not overlap with my home network. (Host network details are left out of this public repo on purpose.)

| Network | Adapter | Range | Purpose |
|---|---|---|---|
| Home network | Wi-Fi | Separate private range | Host PC only. No lab VMs |
| VMware NAT | VMnet8 | Assigned by VMware | pfSense WAN: the lab's way to the internet |
| Lab LAN (isolated) | VMnet2 | 172.16.10.0/24 | All lab VMs, behind pfSense at 172.16.10.1 |

**Why these choices**
- **172.16.10.0/24** is a private (RFC 1918) range that does not overlap with my home network. Overlapping ranges break routing because traffic can't tell which network an address belongs to.
- **pfSense is the only path out of the lab.** Attack traffic from Kali stays inside the lab and never reaches real devices at home.
- **NAT instead of bridged mode** for pfSense's WAN. Bridged mode would put the VM directly on my home network, and bridging over Wi-Fi is unreliable.

## 4. Planned virtual machines

| VM | RAM | Role |
|---|---|---|
| pfSense | 2 GB | Firewall / router and DHCP server for the lab |
| Windows Server 2025 (eval) | 4 GB | Active Directory domain controller, DNS |
| Windows 11 Enterprise (eval) | 4 GB | Domain-joined employee workstation |
| Ubuntu Server 24.04 + Wazuh | 8 GB | SIEM / log collection |
| Kali Linux | 4 GB | Attacker machine |

## 5. OPSEC decisions for this repo

Because this repo is public, I left out anything that describes my real environment: email address, home IP range, public IP, VPN details, device IDs, and Windows build number. Screenshots are cropped or excluded when they show any of these.

## Lessons learned

- Check the host's limits (RAM, CPU virtualization, Windows edition) before picking tools. The Windows edition alone ruled out Hyper-V.
- Design the network on paper first. Picking a non-overlapping range up front avoids hard-to-debug routing problems later.
