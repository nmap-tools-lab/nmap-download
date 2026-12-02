# Nmap Download — Independent Network Mapper Reference for Windows

[![Nmap Tools Lab](https://img.shields.io/badge/NMAP%20TOOLS%20LAB-independent%20resource-0d8c96?style=flat-square)](#trademarks-and-affiliation)
[![Platform](https://img.shields.io/badge/PLATFORM-Windows-0078D4?style=flat-square&logo=windows&logoColor=white)](https://nmap.org/download.html)
[![Version](https://img.shields.io/badge/VERSION-7.993-2563EB?style=flat-square)](https://github.com/nmap-tools-lab/nmap-download/releases/tag/v7.993)
[![Authorized use only](https://img.shields.io/badge/use-authorized%20networks%20only-218b55?style=flat-square)](#responsible-use)

This repository is a clear, **independent Nmap download reference** for **Nmap Network Mapper** on Windows. It documents version **7.993**, a ZIP package that contains the original Windows installer (`nmap-7.993-setup.exe`), and a published SHA-256 checksum. Nmap is an open-source utility for network discovery, host inventory, service and version detection, port scanning, and authorized security auditing.

**Preferred source:** download Nmap from the official project, starting at [nmap.org/download.html](https://nmap.org/download.html). Review the vendor license before use. This repository is maintained by Nmap Tools Lab as an independent reference. It is **not affiliated with or endorsed by the Nmap Project or Insecure.Com**.

> This repository is an independent reference and is not affiliated with or endorsed by the Nmap Project. The release asset is described here as the original vendor package uploaded without modification; review the vendor license before use. The checksum published in this repository applies to **this project's ZIP file**. Prefer the official installer and the official hashes and signatures published by the Nmap Project.

## Table of contents

- [What is Nmap?](#what-is-nmap)
- [Tools and components](#tools-and-components)
- [Use cases for sysadmins and security teams](#use-cases-for-sysadmins-and-security-teams)
- [Download](#download)
- [Integrity verification](#integrity-verification)
- [Installation](#installation)
- [Responsible use](#responsible-use)
- [Trademarks and affiliation](#trademarks-and-affiliation)
- [Source and licensing](#source-and-licensing)
- [FAQ](#faq)
- [Useful resources](#useful-resources)

## What is Nmap?

Nmap Network Mapper is an open-source utility for network discovery, host inventory, service and version detection, and authorized security auditing. It is used by system administrators, network engineers, and security teams to understand systems they are permitted to test.

The current stable release documented in this repository, and listed as the latest stable Windows self-installer on the [official Nmap download page](https://nmap.org/download.html), is **Nmap 7.993**.

## Tools and components

This project's GitHub Release (`v7.993`) packages a single vendor installer inside a ZIP:

| Item | Detail |
| --- | --- |
| Package | `nmap-7.993-original.zip` |
| Included file | `nmap-7.993-setup.exe` |
| Release | [Nmap 7.993 — Official Source Reference](https://github.com/nmap-tools-lab/nmap-download/releases/tag/v7.993) |

The official Windows installer from the Nmap Project can install Nmap and, unless declined during setup, related components such as **Ncat**, **Nping**, **Ndiff**, **Zenmap**, and **Npcap**. See the [official Windows installation guide](https://nmap.org/book/inst-windows.html) for current options and requirements.

| Component | Official documentation |
| --- | --- |
| **Nmap** (Network Mapper) | [Nmap Reference Guide](https://nmap.org/book/man.html) |
| **Windows installer** | [Installing Nmap on Windows](https://nmap.org/book/inst-windows.html) |
| **Nmap Project downloads** | [Official Nmap download page](https://nmap.org/download.html) |

## Use cases for sysadmins and security teams

Nmap is widely used by system administrators, network engineers, MSPs, and security teams on corporate networks — including Windows domain environments — when they are authorized to test those networks. Typical, legitimate uses include:

- **Host inventory.** Discover which hosts are up on an approved management or lab subnet.
- **Service and port mapping.** Identify listening services and versions before a change window, a firewall review, or an asset audit.
- **Troubleshooting.** Confirm whether a host is reachable and which ports are open when a service is failing.
- **Authorized security auditing.** Support scheduled, written-permission assessments of systems the team is allowed to test.
- **Documentation.** Produce a baseline of expected services for comparison after a GPO, image, or network change.

Only scan networks, hosts, and services where you have explicit authorization. Unauthorized scanning can violate organizational policy and the law, and it may be treated as an attack by monitoring and security tools.

## Download

**Start with the official vendor package:**

- [Official Nmap download page](https://nmap.org/download.html)
- [Official Windows self-installer: nmap-7.993-setup.exe](https://nmap.org/dist/nmap-7.993-setup.exe)
- [Official file hashes for nmap-7.993-setup.exe](https://nmap.org/dist/sigs/nmap-7.993-setup.exe.digest.txt)
- [Official detached PGP signature](https://nmap.org/dist/sigs/nmap-7.993-setup.exe.asc)

This repository also hosts a ZIP copy of the Windows installer in a GitHub Release:

- [Latest GitHub Release](https://github.com/nmap-tools-lab/nmap-download/releases)
- [nmap-7.993-original.zip](https://github.com/nmap-tools-lab/nmap-download/releases/latest/download/nmap-7.993-original.zip)

If you use the copy hosted here, verify the ZIP checksum below, extract `nmap-7.993-setup.exe`, and compare that installer with the official hashes and signature from nmap.org.

## Integrity verification

**SHA-256 (this repository's ZIP, `nmap-7.993-original.zip`):** `fa3ed8342795775f059dc0a8b0138d90b7da88ade915bfd6f467eadc12626098`

**Archive size:** `37,908,905 bytes`

```powershell
Get-FileHash .\nmap-7.993-original.zip -Algorithm SHA256
```

The calculated value must match the SHA-256 value above. That hash is the one published in this repository's README and in the [v7.993 release notes](https://github.com/nmap-tools-lab/nmap-download/releases/tag/v7.993). It identifies the ZIP file hosted here, not the bare official `nmap-7.993-setup.exe`.

The Nmap Project publishes separate official hashes for the Windows installer. From [nmap-7.993-setup.exe.digest.txt](https://nmap.org/dist/sigs/nmap-7.993-setup.exe.digest.txt):

**SHA-256 (official `nmap-7.993-setup.exe`):** `22E5928D1738A1B94FFD3643014F52CB87D467DBEC4CFF9E5F721FE0B3782F1B`

After you extract the installer, hash the `.exe` and compare it with the official digest (and, when possible, verify the [official PGP signature](https://nmap.org/dist/sigs/nmap-7.993-setup.exe.asc)). Do not treat the ZIP hash as the official installer hash.

## Installation

1. Prefer downloading `nmap-7.993-setup.exe` from the [official Nmap download page](https://nmap.org/download.html). If you use this repository's ZIP, verify the ZIP SHA-256, then extract `nmap-7.993-setup.exe`.
2. Verify the extracted installer against the [official digest file](https://nmap.org/dist/sigs/nmap-7.993-setup.exe.digest.txt).
3. Review the vendor license, including the [Nmap Public Source License](https://nmap.org/npsl/), before installation.
4. Run the installer and follow the official [Windows installation guide](https://nmap.org/book/inst-windows.html).
5. Use Nmap only on networks and hosts you are authorized to test.

## Responsible use

Only scan networks, hosts, and services where you have explicit authorization. Do not use scanning tools to bypass access controls, disrupt services, or access systems without permission.

## Trademarks and affiliation

- This repository is an independent reference and is **not affiliated with or endorsed by the Nmap Project or Insecure.Com**.
- **Nmap**, **Network Mapper**, **Ncat**, **Nping**, **Ndiff**, **Zenmap**, **Npcap**, and other product names are trademarks or product names of their respective owners.
- This project does not claim to be an official Nmap Project website or an official distribution.

## Source and licensing

- Official project site: [https://nmap.org/](https://nmap.org/)
- Official downloads: [https://nmap.org/download.html](https://nmap.org/download.html)
- License information: [Nmap Public Source License (NPSL)](https://nmap.org/npsl/)
- Nmap names, trademarks, and licensing remain with their respective owners. Review the license and use the software only on systems where you have permission.
- This repository does not currently include a `LICENSE` file for its own documentation files, and it does not grant any license beyond what the Nmap Project already provides.

## FAQ

**Is this the official Nmap download site?**  
No. The official downloads are on [nmap.org/download.html](https://nmap.org/download.html). This is an independent Nmap Tools Lab reference.

**What version is documented here?**  
Nmap **7.993**, which is also the latest stable Windows self-installer listed on the official download page at the time this README was prepared.

**Why don't the two SHA-256 values match?**  
They hash different files. `fa3ed834…` is the hash of `nmap-7.993-original.zip` as published in this repository. `22E5928D…` is the official Nmap Project hash of `nmap-7.993-setup.exe`. Compare each file with the matching hash.

**Can I scan my company's network with Nmap?**  
Only with explicit authorization and in line with your organization's policies. Unauthorized port scanning is often treated as hostile activity.

**Where is the project landing page?**  
[https://nmap-tools-lab.github.io/nmap-site/](https://nmap-tools-lab.github.io/nmap-site/)

<a id="useful-resources"></a>
## Useful resources

- [Official Nmap website](https://nmap.org/)
- [Official Nmap download page](https://nmap.org/download.html)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Installing Nmap on Windows](https://nmap.org/book/inst-windows.html)
- [Nmap Public Source License](https://nmap.org/npsl/)
- [Listvero](https://listvero.com) — independent reviews of open-source sysadmin and network tools
- [Nmap Tools Lab landing page](https://nmap-tools-lab.github.io/nmap-site/)
- [Nmap Tools Lab release history](https://github.com/nmap-tools-lab/nmap-download/releases)
- [Nmap Tools Lab repository](https://github.com/nmap-tools-lab/nmap-download)
- [Nmap Tools Lab profile](https://github.com/nmap-tools-lab)
