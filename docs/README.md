# SOC Homelab

A virtualized security operations lab built on a single Windows 11 PC to practice network segmentation, Active Directory administration, log collection, and threat detection.

**Author:** Jennifer Luis, B.S. Cybersecurity (Miami Dade College), WiCyS member

---

## Goals

- Build an isolated lab network behind a virtual firewall
- Stand up an Active Directory domain with a domain-joined Windows client
- Collect and analyze logs with a SIEM (Wazuh)
- Simulate attacks from Kali Linux and detect them in the SIEM
- Document every step as a portfolio of hands-on work

## Host Hardware

| Component | Spec |
|---|---|
| CPU | Intel Core i9-11900K (8 cores / 16 threads), VT-x enabled |
| RAM | 64 GB DDR4-3200 |
| Storage | 3.6 TB (approx. 2.2 TB free) |
| OS | Windows 11 Home |
| Hypervisor | VMware Workstation Pro 26H2 (free), running on Windows Hypervisor Platform |

Windows 11 Home does not include Hyper-V, so VMware Workstation Pro was chosen as the hypervisor.

## Network Design

| Network | Adapter | Range | Gateway | Purpose |
|---|---|---|---|---|
| Home network | Wi-Fi | Separate private range | Home router | Host PC only. No lab VMs |
| VMware NAT | VMnet8 | Assigned by VMware | VMware NAT | pfSense WAN (internet for the lab) |
| Lab LAN (isolated) | VMnet2 | 172.16.10.0/24 | 172.16.10.1 (pfSense) | All lab VMs |

**Design decisions**
- The lab uses 172.16.10.0/24, a range chosen so it cannot overlap with the home network.
- Home network details are intentionally left out of this public repo.
- pfSense is the only path between the lab and the internet, so attack traffic never touches home devices.
- NAT mode is used for the pfSense WAN instead of bridged mode, because bridging over Wi-Fi is unreliable.

## Planned Virtual Machines

| VM | RAM | Role |
|---|---|---|
| pfSense | 2 GB | Firewall / router for the lab LAN |
| Windows Server 2025 (evaluation) | 4 GB | Active Directory domain controller, DNS |
| Windows 11 Enterprise (evaluation) | 4 GB | Domain-joined workstation |
| Ubuntu Server 24.04 LTS + Wazuh | 8 GB | SIEM / log collection |
| Kali Linux | 4 GB | Attacker machine |

Total: about 22 GB of RAM, leaving plenty for the host.

## Build Log

| Session | Topic | Status |
|---|---|---|
| 1 | Planning: hardware review, network design ([notes](docs/session-01-planning.md)) | Done |
| 2 | Install VMware, build isolated lab network, download and verify ISOs ([notes](docs/session-02-vmware-network-isos.md)) | Done |
| 3 | Build and install pfSense CE 2.9.2, verify internet, troubleshoot DNS ([notes](docs/session-03-pfsense-install.md)) | Done (web setup wizard next) |
| 4 | Windows Server and Active Directory | Planned |
| 5 | Windows 11 client joined to the domain | Planned |
| 6 | Wazuh SIEM and agents | Planned |
| 7 | Attack simulation from Kali and detection in Wazuh | Planned |

Detailed notes for each session are in [`docs/`](docs/).

## Skills Demonstrated

- Virtualization (VMware Workstation Pro)
- Network design, subnetting, and segmentation
- Firewall configuration (pfSense)
- Windows Server and Active Directory administration
- SIEM deployment and log analysis (Wazuh)
- Attack simulation and detection engineering
- Technical documentation

## Repository Structure

```
homelab/
├── README.md          This overview
├── docs/              One write-up per session
├── diagrams/          Network diagrams
└── screenshots/       Redacted screenshots referenced in docs
```
