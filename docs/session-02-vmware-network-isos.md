# Session 2: VMware, Isolated Lab Network, and ISOs

**Date:** December 19–20, 2026
**Goal:** Install the hypervisor, build the isolated lab network, and download and verify every installer the lab needs.

---

## Part 1: Install VMware Workstation Pro

### Download
Downloaded **VMware Workstation Pro 26H2** (build 25993741) from Broadcom's official support portal. Broadcom requires a free account and a trade compliance form before downloading.

![Broadcom download page](../screenshots/s02-01-broadcom-download-page.png)

**Why the official portal:** third-party download sites can bundle malware with popular software. Getting installers straight from the vendor is the first line of defense.

### Install: Windows Hypervisor Platform
During setup, the installer detected that Windows security features (Hyper-V / Credential Guard) were on, so VMware runs its VMs on the **Windows Hypervisor Platform** instead of its own engine.

![Compatible setup](../screenshots/s02-02-installer-whp-compatible-setup.png)

**Decision:** I kept the host's security features (Memory Integrity / Credential Guard) **enabled**. Turning them off would bring back VMware's native mode and a small speed gain, but it would weaken my real PC's defenses. The only thing lost is **nested virtualization** (running a hypervisor inside a VM), which this lab doesn't need.

![VMware home screen](../screenshots/s02-03-vmware-home-screen.png)

### Verify
After installing, `ipconfig` showed two new virtual adapters that VMware creates by default:

![VMnet1 and VMnet8](../screenshots/s02-04-ipconfig-vmnet-adapters.png)

| Adapter | Type | Range | Use in this lab |
|---|---|---|---|
| VMnet1 | Host-only | 192.168.146.0/24 | Not used |
| VMnet8 | NAT | 192.168.137.0/24 | pfSense WAN (internet for the lab) |

Neither overlaps with my home network or the planned lab range.

---

## Part 2: Build the isolated lab network (VMnet2)

Each **VMnet** is a virtual network switch inside the PC. VMs "plugged into" the same VMnet can talk to each other, like devices on a physical switch. The **Virtual Network Editor** manages them.

### Step 1: Open the editor and unlock it
Edit → Virtual Network Editor. All settings are grayed out until you click **Change Settings** and approve the admin (UAC) prompt.

![Editor, locked](../screenshots/s02-05-virtual-network-editor-default.png)

**Why admin is needed:** changing a VMnet adds or changes network adapters in Windows itself. This is **least privilege** in action: programs run as a normal user and only get admin rights when a task needs them and the user approves.

After unlocking, **VMnet0 (Bridged)** appears. Bridged mode puts a VM directly on the real home network. Not used here, because it would put lab and attack VMs next to real home devices.

![Editor, unlocked](../screenshots/s02-06-virtual-network-editor-unlocked.png)

### Step 2: Add VMnet2
Add Network → VMnet2. VMware creates it with defaults: host-only, host adapter connected, DHCP on, a random 192.168.x range.

![VMnet2 defaults](../screenshots/s02-07-vmnet2-added-defaults.png)

**Why a new switch instead of reusing VMnet1:** a dedicated, deliberately configured network for the lab. This is **network segmentation**: keeping networks separate so a compromise in one can't easily spread to another.

**Host-only** stays selected: VMs on this switch can reach each other, but there is no path to the internet or the home network. pfSense will be the one controlled way out.

### Step 3: Disconnect the host from the lab
Unchecked **Connect a host virtual adapter to this network**. VMware now lists VMnet2 as **Custom** with no host connection.

![Host adapter off](../screenshots/s02-08-vmnet2-host-adapter-off.png)

**Why:** with the host adapter on, my real PC would sit on the lab network, and Kali could see and attack it. Keeping the host off the lab is like keeping a malware-analysis network separate from employees' work machines. **Trade-off:** pfSense's web interface will be managed from a VM inside the lab, not from the host's browser.

### Step 4: Turn off VMware's DHCP
Unchecked **Use local DHCP service**.

![DHCP off](../screenshots/s02-09-vmnet2-dhcp-off.png)

**Why:** DHCP automatically hands out IP addresses. A network should have **exactly one** DHCP server, or clients get conflicting settings. pfSense will be the DHCP server, the way a router, firewall, or Windows server would be on a real company network.

### Step 5: Set the subnet
Subnet IP **172.16.10.0**, mask **255.255.255.0**.

![Final VMnet2 settings](../screenshots/s02-10-vmnet2-final-settings.png)

**Why:**
- The subnet mask 255.255.255.0 (**/24**) fixes the first three numbers, giving 172.16.10.1–172.16.10.254: **254 usable addresses**.
- 172.16.0.0/12 is one of the three **RFC 1918 private ranges** (with 10.0.0.0/8 and 192.168.0.0/16), which are not routable on the internet.
- 172.16.10.x avoids overlap with the home network and VMware's other networks.

### Step 6: Apply and verify
Clicked **Apply**, then re-ran `ipconfig`. **No VMnet2 adapter appears on the host**, which confirms the host PC is not on the lab network.

![Verification: no VMnet2 on host](../screenshots/s02-11-ipconfig-verify-no-vmnet2.png)

**Habit:** after every change, verify it did what was intended.

---

## Part 3: Download and verify the ISOs

An **ISO** is a complete installation disc in one file. VMware mounts it as a virtual DVD. All ISOs are stored in one folder so they're easy to reuse.

### pfSense (firewall)
- Downloaded the **Netgate Installer v1.2** (AMD64 ISO for virtual machines) from the official Netgate store ($0).
- **Avoided the 26.10 Beta** listed on the download page and in the store. Beta software isn't production-ready, and the lab should follow production practice: stable releases only.
- "v1.2 (Legacy)" was the only non-beta installer option, so it was the correct choice. The current stable pfSense CE release is 2.9.2.

![pfSense download page](../screenshots/s02-12-pfsense-download-page.png)
![Netgate store](../screenshots/s02-13-netgate-installer-store.png)
![Version options](../screenshots/s02-14-netgate-installer-version-options.png)
![ISO folder](../screenshots/s02-15-isos-folder-pfsense.png)

### Windows Server 2025 (domain controller)
Evaluation ISO from the Microsoft Evaluation Center (English US, ISO). Free for 180 days; must be activated online within 10 days of installing.

**Why:** it will run **Active Directory**, which manages users, computers, and permissions across a company. Whoever controls AD controls the network, so it is a top attacker target and central to SOC work.

### Windows 11 Enterprise (employee workstation)
Evaluation ISO from the Microsoft Evaluation Center (English US, 64-bit).

**Why Enterprise:** Windows **Home can't join an Active Directory domain**; Pro, Enterprise, and Education can. Workstations are where attacks usually start (for example, a phishing attachment), so they're a key log source.

### Ubuntu Server 24.04.3 LTS (Wazuh SIEM)
From releases.ubuntu.com/24.04, the `live-server-amd64` ISO.

**Why 24.04 and not the newer 26.04:** Wazuh's central components are officially supported on Ubuntu up to 24.04. Some guides show Wazuh on 26.04, but "it worked for someone" isn't the same as vendor-supported. **Checking the vendor's compatibility matrix before choosing an OS version** avoids an unsupported setup.

**Why Server (no desktop):** a SIEM runs in the background and is managed through its web dashboard. A desktop would only waste RAM.

### Kali Linux 2026.3 (attacker)
Regular **Installer** image (amd64) from kali.org/get-kali.

**Why Kali:** it ships with hundreds of security tools (Nmap, Metasploit, Hydra) for simulating real attacks against the lab, which can then be detected in Wazuh.

### Integrity checks

Every ISO was hashed with PowerShell's `Get-FileHash` (SHA-256).

| ISO | SHA-256 | Verified against |
|---|---|---|
| VMware Workstation Pro 26H2 installer | Published: `4ea3df5b039b0532ad1697c9deca5bb654ab1bde667f521f5ba9b86d62cd66fe` | Check against Broadcom's SHA2 still to be run |
| Netgate Installer v1.2 (pfSense) | `F55DC289EEDA16C9698DB092C93B3F26A36FDACAADC4FAB67876530BD3AEAE96` | Recorded as fingerprint (no checksum published for the unpacked .iso) |
| Windows Server 2025 eval | `7B052573BA7894C9924E3E87BA732CCD354D18CB75A883EFA9B900EA125BFD51` | Recorded as fingerprint (Microsoft doesn't publish one on the eval page) |
| Windows 11 Enterprise eval | `BC3F24086EBADC94489066B5AD78089E2CF5C3491E90E790BB81A2B199C10E38` | Recorded as fingerprint |
| Ubuntu Server 24.04.3 | `c3514bf0056180d09376462a7a1b4f213c1d6e8ea67fae5c25099c6fd3d8274b` | **MATCH** with Canonical's SHA256SUMS |
| Kali Linux 2026.3 installer | `db9cbed33edb45727d16911813c2434fcd1419585007884153be22a03b30ec2f` | **MATCH** with kali.org's published sum |

![pfSense hash](../screenshots/s02-16-pfsense-iso-sha256.png)
![Windows Server hash](../screenshots/s02-17-winserver-iso-sha256.png)
![Windows 11 hash](../screenshots/s02-18-win11-iso-sha256.png)
![Kali verified](../screenshots/s02-21-kali-verify-match.png)

**Why hashes matter**
- A **matching hash against the vendor's published value** proves the file is intact: not corrupted and not tampered with.
- Where no official hash exists, the recorded hash is a **fingerprint**: it confirms the same file is used if the VM is rebuilt later. SOC analysts use file hashes the same way, for example looking them up on VirusTotal.
- A hash proves **integrity**. A digital signature (such as Ubuntu's `SHA256SUMS.gpg`) proves **origin/authenticity**.
- Kali is an especially common target for fake downloads, so verifying it against kali.org mattered.

---

## Troubleshooting log

**Problem:** the first Ubuntu verification failed with `Cannot find path 'D:\ISOs\SHA256SUMS' because it does not exist`.

![Verification error](../screenshots/s02-19-ubuntu-verify-error.png)

**Cause:** the browser saved the checksum file as `SHA256SUMS.txt`, adding an extension.

**Fix:** used a wildcard (`SHA256SUMS*`) to find the file under either name, then re-ran the comparison. The hashes matched.

![Verification match](../screenshots/s02-20-ubuntu-verify-match.png)

**Takeaway:** read the error message. `PathNotFound` said exactly what was wrong. Also, keep file extensions visible in Windows: hidden extensions are how files like `invoice.pdf.exe` pass for harmless documents.

---

## Lessons learned

- Keep host security features on, even when a tool runs slightly slower with them.
- Isolate the lab from the host and the home network by design, then verify the isolation.
- Use stable releases, not betas, and choose OS versions the vendor actually supports.
- Verify downloads against official checksums whenever the vendor publishes them.
- Run PowerShell as a normal user unless a task needs admin rights.
