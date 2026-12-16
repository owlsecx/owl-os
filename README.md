# 🦉 Owl OS

<p align="center">
  <img src="assets/owl-os-logo.png" alt="Owl OS logo" width="160"/>
</p>

<p align="center"><strong>Owl OS</strong> — free Debian-based cybersecurity OS with 275+ original offensive, defensive &amp; intelligence tools</p>

<p align="center">
  <img src="https://img.shields.io/badge/Price-Free-green?style=flat-square"/>
  <img src="https://img.shields.io/badge/Tools-275%2B-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Website-owlsec.org-7b5ea7?style=flat-square"/>
  <img src="https://img.shields.io/badge/Base-Debian-a80000?style=flat-square"/>
</p>

---

## Why Owl OS

- **275+ native tools** — recon, web, network, AD, cloud, forensics, hardening, wireless, crypto, OSINT and more
- **Debian-based** — familiar apt workflow, stable base, easy to extend
- **Offensive + defensive + intelligence** — one toolkit for red, blue and intel work
- **Install anywhere** — use the ISO, or add the Owl apt repo on Debian/Ubuntu

---

## Download

- **ISO:** [https://owlsec.org/downloads/owl.iso](https://owlsec.org/downloads/owl.iso)
- **Size:** `owl.iso` — 9,900,664,832 bytes (9.22 GiB / 9.90 GB)
- **Download page:** [https://owlsec.org/download](https://owlsec.org/download)
- **SHA256:** `e90433ce59f1326fec191424ccd19fa182ff139d83ace6475e4b2454f3d7c7de`

```bash
# Verify the ISO (should print: owl.iso: OK)
echo "e90433ce59f1326fec191424ccd19fa182ff139d83ace6475e4b2454f3d7c7de  owl.iso" | sha256sum -c -
```

---

## Verify your download

Every Owl OS release is signed with the **Owl OS Repository key** — the same key
that signs the apt repository, so importing it once covers both.

| | |
|---|---|
| File | `owl.iso` (Owl OS 1.0 "Athena") |
| Size | 9,900,664,832 bytes (9.22 GiB) |
| SHA256 | `e90433ce59f1326fec191424ccd19fa182ff139d83ace6475e4b2454f3d7c7de` |
| Signing key | `00F5645ACE5D0436` |
| Fingerprint | `22A8 E563 B2E6 4BF8 E121 A2FF 00F5 645A CE5D 0436` |

### Full verification

```bash
# 1. Get the checksums, the signature and the key
wget https://owlsec.org/downloads/SHA256SUMS
wget https://owlsec.org/downloads/SHA256SUMS.asc
wget https://owlsec.org/downloads/owl-os-signing-key.asc

# 2. Import the key, then compare the fingerprint with the one above
gpg --import owl-os-signing-key.asc
gpg --fingerprint 00F5645ACE5D0436

# 3. Verify the checksum file really came from us
gpg --verify SHA256SUMS.asc SHA256SUMS

# 4. Verify the ISO matches the checksum
sha256sum -c SHA256SUMS
```

Step 3 should print:

```
gpg: Good signature from "Owl OS Repository (Owl OS apt signing key) <support@owlsec.org>"
gpg: WARNING: This key is not certified with a trusted signature!
```

**That warning is normal and expected.** It only means you have not personally
signed our key — the same message appears for Debian, Kali and every other
project. What matters is the line above it: `Good signature`, and that the
fingerprint in step 2 matches the one published here.

Step 4 should print `owl.iso: OK`.

A `SHA512SUMS` file and its signature are published alongside, if you prefer
SHA-512.

### Why the signature matters

A checksum alone only proves the file downloaded without corruption. If this
website were ever compromised, an attacker could replace both the ISO **and**
its published checksum, and the check would still pass.

The signature cannot be forged without our private key. **If step 3 fails, do
not use the image** — report it to team@owlsec.org.


## System requirements

| | Minimum | Recommended |
|---|---|---|
| CPU | 64-bit x86 (amd64), 2 cores | 4 cores |
| RAM | 4 GB | 8 GB — Ghidra, Burp and Metasploit are memory-hungry |
| Disk | 30 GB | 50 GB |
| Firmware | UEFI or legacy BIOS | UEFI |
| Graphics | Any; Cinnamon falls back to software rendering | — |

The installed system occupies about 18 GB. The rest of the 30 GB minimum is
swap, logs, updates and working space. A live USB needs only the 9.22 GiB image
plus any persistence you choose.

---

## Install

### 1. Download and verify

Download the ISO, then follow **Verify your download** above. Do not skip it.

### 2. Write the image to a USB drive

The image is hybrid — write it raw, do not copy it as a file.

**Linux** — replace `/dev/sdX` with your USB device, and check it twice with
`lsblk`, because this erases the whole drive:

```bash
lsblk                      # identify the USB device
sudo dd if=owl.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

**Windows** — use [Rufus](https://rufus.ie) in *DD Image* mode, or
[balenaEtcher](https://etcher.balena.io).

**macOS**:

```bash
diskutil list                              # identify the disk
diskutil unmountDisk /dev/diskN
sudo dd if=owl.iso of=/dev/rdiskN bs=4m
```

**Ventoy** also works: copy `owl.iso` onto a Ventoy drive and pick it at boot.

### 3. Boot it

Enter the boot menu at power-on — usually `F12`, `F10`, `F2`, `Esc` or `Del`,
depending on the vendor — and select the USB device.

If the USB does not appear, disable **Secure Boot** in firmware settings. Owl
OS is not signed for Secure Boot.

### 4. Log in to the live session

| | |
|---|---|
| Username | `owl` |
| Password | `owl` |

Change the password immediately after installing. The live credentials are
public and are meant only for the live session.

### 5. Install to disk

Launch the graphical installer from the desktop and follow it: language,
keyboard, timezone, disk, user account. It can take the whole disk or sit
alongside an existing system.

> **Back up first.** Installing can erase the target disk. If you only want to
> try Owl OS, stay in the live session or use a virtual machine.

### Try it in a virtual machine

Recommended before installing on real hardware. In VirtualBox, VMware or
GNOME Boxes: attach `owl.iso`, give the VM at least **4 GB RAM** and a
**30 GB disk**, and enable EFI. Guest additions are not preinstalled.

---

## Install tools on any Debian/Ubuntu

```bash
curl -fsSL https://owlsec.org/repo/owl-os-archive-keyring.gpg | sudo tee /usr/share/keyrings/owl-os-archive-keyring.gpg >/dev/null
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/owl-os-archive-keyring.gpg] https://owlsec.org/repo/ owl-os main" | sudo tee /etc/apt/sources.list.d/owl-os.list
sudo apt update && sudo apt install owl-system
```

---

## Tools

### Recon/Scanning (4)

| Tool | Description |
| --- | --- |
| [OApkscan](https://github.com/owlsecx/OApkscan) | APK / IPA Static Analysis Engine v2.0 covering Permissions , Secrets , Malware , Obfuscation , Certs , Entropy. |
| [OAttack](https://github.com/owlsecx/OAttack) | Pentest Toolkit for authorized security testing and analysis. |
| [OBinScope](https://github.com/owlsecx/OBinScope) | Static Executable Triage Analyzer for authorized security testing and analysis. |
| [OGet](https://github.com/owlsecx/OGet) | Secure Multi-File Downloader for authorized security testing and analysis. |

### Web (29)

| Tool | Description |
| --- | --- |
| [OApiScan](https://github.com/owlsecx/OApiScan) | REST / GraphQL API Security Auditor for authorized security testing and analysis. |
| [OBalancer](https://github.com/owlsecx/OBalancer) | Load Balancing & Infrastructure Detector: Detect DNS LB, HTTP LB, CDN, WAF, TLS, GeoIP. |
| [OBlast](https://github.com/owlsecx/OBlast) | Detect and confirm OS command injection via GET/POST/Header vectors. Echo-marker output extraction, time-based. |
| [OBreak](https://github.com/owlsecx/OBreak) | Authorised HTTP login-form credential testing. GET/POST/JSON , Failure & success detection , Response-length. |
| [OBurrow](https://github.com/owlsecx/OBurrow) | LFI Hunter for authorized security testing and analysis. |
| [OCockpitX](https://github.com/owlsecx/OCockpitX) | Cockpit Web Console Configuration Auditor for authorized security testing and analysis. |
| [OCookieX](https://github.com/owlsecx/OCookieX) | Cookie Security Analyzer & Session Auditor for authorized security testing and analysis. |
| [ODirHunt](https://github.com/owlsecx/ODirHunt) | Multi-threaded web crawler — endpoint discovery, sitemap/robots parsing, header & tech fingerprinting, form. |
| [ODive](https://github.com/owlsecx/ODive) | Deep LFI/RFI/traversal detection. Built-in paths, expanded PHP wrappers, log poisoning, RFI module, confidence. |
| [OFuzzX](https://github.com/owlsecx/OFuzzX) | HTTP Parameter & Path Fuzzer for authorized security testing and analysis. |
| [OGuacX](https://github.com/owlsecx/OGuacX) | Apache Guacamole Gateway Configuration Auditor for authorized security testing and analysis. |
| [OHaproxyX](https://github.com/owlsecx/OHaproxyX) | HAProxy Load-Balancer Configuration Auditor for authorized security testing and analysis. |
| [OHeaders](https://github.com/owlsecx/OHeaders) | Security Headers Auditor for authorized security testing and analysis. |
| [OHttpdX](https://github.com/owlsecx/OHttpdX) | Web-Server Configuration Auditor for authorized security testing and analysis. |
| [OJwtX](https://github.com/owlsecx/OJwtX) | JWT / JWS / JWE Security Auditor for authorized security testing and analysis. |
| [OLiteSpeedX](https://github.com/owlsecx/OLiteSpeedX) | OpenLiteSpeed / LiteSpeed Configuration Auditor for authorized security testing and analysis. |
| [OMatrixX](https://github.com/owlsecx/OMatrixX) | Matrix Synapse Configuration Auditor for authorized security testing and analysis. |
| [ONextcloudX](https://github.com/owlsecx/ONextcloudX) | Nextcloud / ownCloud Configuration Hardening Auditor for authorized security testing and analysis. |
| [OPassForce](https://github.com/owlsecx/OPassForce) | Auth-flow audit, rate-limit / WAF detection, CSRF analysis, cookie inspection, response heuristics. |
| [OPhpIni](https://github.com/owlsecx/OPhpIni) | PHP Runtime Configuration Hardening Auditor for authorized security testing and analysis. |
| [OSerial](https://github.com/owlsecx/OSerial) | Insecure Deserialization Auditor for authorized security testing and analysis. |
| [OSpiderX](https://github.com/owlsecx/OSpiderX) | BFS web crawling, JS rendering, link extraction, sitemap generation, login support, URL probing. |
| [OSQL](https://github.com/owlsecx/OSQL) | Professional SQL Injection Scanner for authorized security testing and analysis. |
| [OSquidX](https://github.com/owlsecx/OSquidX) | Squid Proxy Configuration Hardening Auditor for authorized security testing and analysis. |
| [OTomcatX](https://github.com/owlsecx/OTomcatX) | Apache Tomcat Configuration Auditor for authorized security testing and analysis. |
| [OTraefikX](https://github.com/owlsecx/OTraefikX) | Modern Reverse-Proxy Configuration Auditor for authorized security testing and analysis. |
| [OWeb](https://github.com/owlsecx/OWeb) | OWeb — Web Recon & Security Analysis Suite for authorized security testing. |
| [OWebShell](https://github.com/owlsecx/OWebShell) | Web Shell & Backdoor Detector for authorized security testing and analysis. |
| [OWpConfX](https://github.com/owlsecx/OWpConfX) | WordPress Installation Configuration Auditor for authorized security testing and analysis. |

### Network (49)

| Tool | Description |
| --- | --- |
| [OAnonFtp](https://github.com/owlsecx/OAnonFtp) | Read-only auditor that checks FTP servers for anonymous account access. |
| [OARPX](https://github.com/owlsecx/OARPX) | ARP Spoof / MiTM + DNS Spoof Suite: ARP poisoning, DNS spoofing, recon, live monitor. |
| [OBandwidth](https://github.com/owlsecx/OBandwidth) | OBandwidth is a bandwidth and throughput monitor that tracks per-interface traffic from /proc/net/dev, runs… |
| [OBannerGrab](https://github.com/owlsecx/OBannerGrab) | Multi-threaded banner grabbing with active service probing, SSL/TLS fingerprinting, CVE hints, port-range parsing. |
| [OBGP](https://github.com/owlsecx/OBGP) | OBGP is a BGP route and RPKI analyzer that audits exported BGP tables for hijacks, bogons, MOAS conflicts, AS-path… |
| [OBindX](https://github.com/owlsecx/OBindX) | Offline DNS Server Configuration Auditor for authorized security testing and analysis. |
| [OBruteSSH](https://github.com/owlsecx/OBruteSSH) | Professional multi-mode SSH security audit framework with adaptive threading, smart rate-limiting, CIDR/range. |
| [OCANBus](https://github.com/owlsecx/OCANBus) | OCANBus is a defensive CAN bus analysis lab that decodes vehicle CAN captures with DBC files, profiles bus traffic,… |
| [OChisel](https://github.com/owlsecx/OChisel) | Craft, inspect, decode, replay and capture raw TCP / UDP / ICMP / ARP / IPv6 packets. Accurate checksum. |
| [OConns](https://github.com/owlsecx/OConns) | OConns is a socket and connection inspector that lists TCP/UDP sockets with their owning processes, monitors… |
| [OCraftX](https://github.com/owlsecx/OCraftX) | Build, inspect, decode, and send raw network frames ARP / ICMP / TCP / UDP / Custom — with live capture, hex. |
| [ODhcpX](https://github.com/owlsecx/ODhcpX) | Offline DHCP / IPv6-RA Server Config Auditor for authorized security testing and analysis. |
| [ODNSHunt](https://github.com/owlsecx/ODNSHunt) | ODNSHunt — Fast DNS Subdomain Enumerator for authorized security testing. |
| [ODNSHuntX](https://github.com/owlsecx/ODNSHuntX) | Multi-threaded subdomain enumeration, DNSSEC validation, wildcard detection, DNS record analysis, zone transfer. |
| [ODovecotX](https://github.com/owlsecx/ODovecotX) | Dovecot IMAP / POP3 Configuration Auditor for authorized security testing and analysis. |
| [OEcho](https://github.com/owlsecx/OEcho) | Multi-threaded ICMP ping sweep across IP ranges or CIDRs. Detects live hosts, measures latency, resolves hostnames. |
| [OFlow](https://github.com/owlsecx/OFlow) | Network Flow / Connection Session Analyzer for authorized security testing and analysis. |
| [OFtpdX](https://github.com/owlsecx/OFtpdX) | FTP Server Configuration Hardening Auditor for authorized security testing and analysis. |
| [OICS](https://github.com/owlsecx/OICS) | ICS / SCADA / OT Offline Security Auditor for authorized security testing and analysis. |
| [OKeepaliveX](https://github.com/owlsecx/OKeepaliveX) | keepalived (VRRP / LVS) Configuration Auditor for authorized security testing and analysis. |
| [OMailSec](https://github.com/owlsecx/OMailSec) | Email-Domain Authentication Auditor for authorized security testing and analysis. |
| [OMqttX](https://github.com/owlsecx/OMqttX) | IoT Message-Broker Configuration Auditor for authorized security testing and analysis. |
| [ONetwatch](https://github.com/owlsecx/ONetwatch) | Network MITM, ARP and packet sentinel for live LAN monitoring on Owl OS. |
| [ONfsAudit](https://github.com/owlsecx/ONfsAudit) | Offline NFS Export Configuration Auditor for authorized security testing and analysis. |
| [ONode](https://github.com/owlsecx/ONode) | DNS , Local/Public IP , Port Scan , Whois , Ping , Traceroute , SSL/TLS , GeoIP , HTTP Headers , CIDR calc . |
| [OPdnsX](https://github.com/owlsecx/OPdnsX) | PowerDNS Configuration Hardening Auditor for authorized security testing and analysis. |
| [OPoison](https://github.com/owlsecx/OPoison) | ARP spoof and MITM detection engine for monitoring, scanning, alerting and forensics. |
| [OPortX](https://github.com/owlsecx/OPortX) | Port Scanner for authorized security testing and analysis. |
| [OProxy](https://github.com/owlsecx/OProxy) | Proxy intelligence framework for checking anonymity, GeoIP, speed and bulk proxy validation. |
| [Orbit](https://github.com/owlsecx/Orbit) | Strategic Network Reconnaissance for authorized security testing and analysis. |
| [ORelay](https://github.com/owlsecx/ORelay) | Bidirectional TCP bridge, port forwarding, traffic inspection, multi-client relay, packet capture, protocol analysis. |
| [ORouteX](https://github.com/owlsecx/ORouteX) | ORouteX — Routing Protocol Attack Suite for authorized security testing. |
| [OSmtpX](https://github.com/owlsecx/OSmtpX) | Offline SMTP / MTA Config Auditor for authorized security testing and analysis. |
| [OSniffer](https://github.com/owlsecx/OSniffer) | Defensive network monitor for DNS/HTTP/TLS/SSH and scan detection with GeoIP reports. |
| [OSnmp](https://github.com/owlsecx/OSnmp) | Ultra-fast parallel SNMP scanning, community brute-force, OID walk, system enumeration. |
| [OSnmpdX](https://github.com/owlsecx/OSnmpdX) | Net-SNMP Agent Configuration Auditor for authorized security testing and analysis. |
| [OSpecter](https://github.com/owlsecx/OSpecter) | Multi-mode port scanning, service fingerprinting, OS detection, CVE hints, scripted probes, network sweep. |
| [OStamp](https://github.com/owlsecx/OStamp) | Service detection , Banner grab , TLS intel , OS fingerprint. |
| [OSurge](https://github.com/owlsecx/OSurge) | ICMP / TCP / UDP crafting, traceroute, latency measurement, firewall rule validation. |
| [OSweep](https://github.com/owlsecx/OSweep) | Network Host Discovery & Live Sweep for authorized security testing and analysis. |
| [OTelProbe](https://github.com/owlsecx/OTelProbe) | Telnet security audit suite for credential checks, banner grab and CVE probing. |
| [OTftpX](https://github.com/owlsecx/OTftpX) | TFTP & PXE Network-Boot Server Config Auditor for authorized security testing and analysis. |
| [OTraceX](https://github.com/owlsecx/OTraceX) | Advanced TCP Path Tracer: TCP session-based traceroute through firewalls. |
| [OTrack](https://github.com/owlsecx/OTrack) | Advanced network reconnaissance and diagnostics for systems you own or are authorized to test. |
| [OUnboundX](https://github.com/owlsecx/OUnboundX) | Unbound DNS Resolver Hardening Auditor for authorized security testing and analysis. |
| [OVector](https://github.com/owlsecx/OVector) | Host discovery, DNS recon, NDP analysis, traffic analysis, exploit testing, address utilities. |
| [OVendors](https://github.com/owlsecx/OVendors) | ARP Analysis & MAC Fingerprinting: ARP scan, vendor lookup, conflict detection. |
| [OVoipX](https://github.com/owlsecx/OVoipX) | VoIP / RTC Server Configuration Auditor for authorized security testing and analysis. |
| [OZone](https://github.com/owlsecx/OZone) | DNS records, zone transfer, subdomain brute force, wildcard detection, takeover check, DNSSEC, reverse DNS, open. |

### Active Directory (13)

| Tool | Description |
| --- | --- |
| [OAD](https://github.com/owlsecx/OAD) | Active Directory Offline Auditor for authorized security testing and analysis. |
| [OAuthX](https://github.com/owlsecx/OAuthX) | OAuth 2.0 / OpenID Connect Config Auditor for authorized security testing and analysis. |
| [OBloodMap](https://github.com/owlsecx/OBloodMap) | OBloodMap is a defensive Active Directory attack-path mapper that analyzes BloodHound exports offline to rank the… |
| [OIpaX](https://github.com/owlsecx/OIpaX) | FreeIPA / Red Hat IdM Server Configuration Auditor for authorized security testing and analysis. |
| [OKeycloakX](https://github.com/owlsecx/OKeycloakX) | Offline Keycloak Realm Export & Server Config Auditor for authorized security testing and analysis. |
| [OLdapX](https://github.com/owlsecx/OLdapX) | Offline LDAP / Directory Config Auditor for authorized security testing and analysis. |
| [OPamAudit](https://github.com/owlsecx/OPamAudit) | Offline Linux PAM Auditor for authorized security testing and analysis. |
| [ORadiusX](https://github.com/owlsecx/ORadiusX) | Offline AAA / RADIUS Server Configuration Auditor covering FreeRADIUS 2.x / 3.x │ radiusd │ raddb trees; Clients │. |
| [OSaml](https://github.com/owlsecx/OSaml) | SAML / SSO / OIDC Configuration Auditor for authorized security testing and analysis. |
| [OSmbScan](https://github.com/owlsecx/OSmbScan) | SMB / NetBIOS Exposure Scanner for authorized security testing and analysis. |
| [OSssdX](https://github.com/owlsecx/OSssdX) | Offline SSSD / NSS / realmd Client Auditor for authorized security testing and analysis. |
| [OSudoAudit](https://github.com/owlsecx/OSudoAudit) | Offline Sudoers Policy Auditor for authorized security testing and analysis. |
| [Overlord](https://github.com/owlsecx/Overlord) | Advanced SMB Enumeration Framework: SMB enum , risk scoring , MITRE , SIEM output. |

### Cloud/Containers (27)

| Tool | Description |
| --- | --- |
| [OAnsibleX](https://github.com/owlsecx/OAnsibleX) | Ansible Security Linter (Offline) for authorized security testing and analysis. |
| [OArgoX](https://github.com/owlsecx/OArgoX) | GitOps Controller Security Auditor for authorized security testing and analysis. |
| [OCephX](https://github.com/owlsecx/OCephX) | Ceph Storage Cluster Configuration Auditor for authorized security testing and analysis. |
| [OCiPipe](https://github.com/owlsecx/OCiPipe) | Offline CI/CD Pipeline Security Linter for authorized security testing and analysis. |
| [OCloudCfg](https://github.com/owlsecx/OCloudCfg) | Cloud IaC & Config Security Auditor for authorized security testing and analysis. |
| [OConsulX](https://github.com/owlsecx/OConsulX) | Service-Discovery / Distributed KV Config Auditor for authorized security testing and analysis. |
| [OContainer](https://github.com/owlsecx/OContainer) | Docker / OCI Container Security Auditor for authorized security testing and analysis. |
| [OContainerEsc](https://github.com/owlsecx/OContainerEsc) | OContainerEsc is a defensive container escape auditor that checks Docker/Podman inspect output, Kubernetes pod… |
| [ODockerFile](https://github.com/owlsecx/ODockerFile) | Dockerfile & Compose Security Linter for authorized security testing and analysis. |
| [OEtcdX](https://github.com/owlsecx/OEtcdX) | etcd Key-Value Store Configuration Auditor for authorized security testing and analysis. |
| [OGiteaX](https://github.com/owlsecx/OGiteaX) | Gitea / Forgejo Configuration Auditor for authorized security testing and analysis. |
| [OGitlabX](https://github.com/owlsecx/OGitlabX) | GitLab Self-Managed / Omnibus Config Auditor for authorized security testing and analysis. |
| [OGitSec](https://github.com/owlsecx/OGitSec) | Git Repository Secret & History Auditor for authorized security testing and analysis. |
| [OGitSrv](https://github.com/owlsecx/OGitSrv) | Self-Hosted Git Server Auditor for authorized security testing and analysis. |
| [OGlusterX](https://github.com/owlsecx/OGlusterX) | GlusterFS Configuration Hardening Auditor for authorized security testing and analysis. |
| [OHarborX](https://github.com/owlsecx/OHarborX) | Harbor Container Registry Server Config Auditor for authorized security testing and analysis. |
| [OJenkinsX](https://github.com/owlsecx/OJenkinsX) | Offline Jenkins Controller Auditor for authorized security testing and analysis. |
| [OJupyterX](https://github.com/owlsecx/OJupyterX) | Jupyter Notebook / Lab / Hub Config Auditor for authorized security testing and analysis. |
| [OK8sRbac](https://github.com/owlsecx/OK8sRbac) | Offline Kubernetes RBAC & Privilege-Path Analyzer for authorized security testing and analysis. |
| [OLibvirtX](https://github.com/owlsecx/OLibvirtX) | KVM / QEMU / libvirt Hypervisor Auditor for authorized security testing and analysis. |
| [OMinioX](https://github.com/owlsecx/OMinioX) | Self-Hosted S3 Storage Security Auditor for authorized security testing and analysis. |
| [ONexusX](https://github.com/owlsecx/ONexusX) | Sonatype Nexus Repository Manager Config Auditor for authorized security testing and analysis. |
| [ONomadX](https://github.com/owlsecx/ONomadX) | HashiCorp Nomad Security Auditor for authorized security testing and analysis. |
| [OPuppetX](https://github.com/owlsecx/OPuppetX) | Puppet Configuration-Hardening Auditor for authorized security testing and analysis. |
| [ORegTrust](https://github.com/owlsecx/ORegTrust) | Container Image Trust & Registry Auditor for authorized security testing and analysis. |
| [OSaltX](https://github.com/owlsecx/OSaltX) | SaltStack Configuration-Hardening Auditor for authorized security testing and analysis. |
| [OStackX](https://github.com/owlsecx/OStackX) | OpenStack Service Configuration Security Auditor for authorized security testing and analysis. |

### Forensics (37)

| Tool | Description |
| --- | --- |
| [OAmcache](https://github.com/owlsecx/OAmcache) | OAmcache is a Windows Amcache forensics tool with a native registry hive parser that extracts execution evidence,… |
| [OBeacon](https://github.com/owlsecx/OBeacon) | OBeacon is a C2 beacon hunter that finds hosts calling home on a timer by scoring connection regularity in proxy,… |
| [OBinwalk](https://github.com/owlsecx/OBinwalk) | Magic signatures , entropy , PE/ELF/Mach-O parser strings , IOC extraction , polyglot detection YARA-like rules . |
| [OBiopsy](https://github.com/owlsecx/OBiopsy) | Advanced Digital Forensics & Intelligence Suite. |
| [OByteForge](https://github.com/owlsecx/OByteForge) | OByteForge is a binary analysis workbench for hex viewing, searching, string and IOC extraction, entropy analysis,… |
| [OC2](https://github.com/owlsecx/OC2) | OC2 is a defensive C2 framework detector that scans files, scripts and configs for Cobalt Strike, Sliver, Mythic,… |
| [OCarve](https://github.com/owlsecx/OCarve) | File Carving Suite covering Binary , Disk Images , Memory Dumps , Network Captures; JPEG , PNG , PDF , ZIP , EXE . |
| [OCarveX](https://github.com/owlsecx/OCarveX) | File carving from binary streams — extract embedded files by magic signature, reconstruct fragmented data, generate. |
| [OCloud](https://github.com/owlsecx/OCloud) | Cloud Evidence Collector for authorized security testing and analysis. |
| [OCtopus](https://github.com/owlsecx/OCtopus) | Tactical Traffic Dissector & Credential Hunter covering Version : 1.0. |
| [ODeep](https://github.com/owlsecx/ODeep) | Digital forensics suite for carving, entropy, steganography, memory and timeline analysis. |
| [ODisk](https://github.com/owlsecx/ODisk) | ODisk — Advanced Low-Level Disk Forensic Suite for authorized security testing. |
| [OHex](https://github.com/owlsecx/OHex) | Professional Hex Editor & Binary Forensics Toolkit covering Version : 1.1.0. |
| [OIdsCfg](https://github.com/owlsecx/OIdsCfg) | IDS / NSM / HIDS Configuration Auditor for authorized security testing and analysis. |
| [OInbox](https://github.com/owlsecx/OInbox) | Parse raw email headers , SPF/DKIM/DMARC , Hop path , Spoofing detection , Risk scoring , GeoIP lookup , Lookalike. |
| [OLint](https://github.com/owlsecx/OLint) | Scan source code files for dangerous patterns, security vulnerabilities, and bad practices. |
| [OLogX](https://github.com/owlsecx/OLogX) | Security Log Analyzer / SIEM-lite for authorized security testing and analysis. |
| [OMem](https://github.com/owlsecx/OMem) | Professional live-memory forensics for Debian-based systems. RAM dump , process maps , string mining (ASCII +. |
| [ONetX](https://github.com/owlsecx/ONetX) | Network forensic and traffic analysis toolkit with Geo-IP, process mapping and live connections. |
| [OPcap](https://github.com/owlsecx/OPcap) | Offline PCAP Forensic Analyzer for authorized security testing and analysis. |
| [OPhish](https://github.com/owlsecx/OPhish) | Phishing & Smishing Detection Engine v1.0 covering owlsec.org , part of the O-toolkit; Debian Linux Edition —. |
| [OPhishGuard](https://github.com/owlsecx/OPhishGuard) | Phishing Email Analyzer for authorized security testing and analysis. |
| [OProc](https://github.com/owlsecx/OProc) | Process Behavioral & Memory Forensic Analyzer for authorized security testing and analysis. |
| [ORadar](https://github.com/owlsecx/ORadar) | Visualize RDP brute-force sources on an interactive map. |
| [ORaptor](https://github.com/owlsecx/ORaptor) | Identify , Partition , Carve , Hash , Strings , Report RAW / E01-header / VMDK / VDI / QCOW2 image analysis MBR/GPT. |
| [OReg](https://github.com/owlsecx/OReg) | Audit cron, systemd, init.d, rc.local, SSH, shell profiles, kernel modules, SUID/SGID, at jobs, XDG autostart. |
| [ORegHunt](https://github.com/owlsecx/ORegHunt) | Offline Windows Registry Hive Hunter for authorized security testing and analysis. |
| [ORisk](https://github.com/owlsecx/ORisk) | USB Guardian that scans, monitors, whitelists and quarantines USB devices for forensics. |
| [ORule](https://github.com/owlsecx/ORule) | Firewall Rule Change Auditor: Forensics-grade firewall monitoring & diffing. |
| [OScorer](https://github.com/owlsecx/OScorer) | PowerShell Obfuscation Scorer: Risk scoring for PowerShell obfuscation techniques. |
| [OSight](https://github.com/owlsecx/OSight) | Query live endpoint data using SQL. Collect process, port, user, file, network, and system intelligence for purple. |
| [OTele](https://github.com/owlsecx/OTele) | Authorized motion monitor for physical-security lab camera and motion detection. |
| [OUSBTrace](https://github.com/owlsecx/OUSBTrace) | Parse Windows registry hives for complete USB history USBSTOR , MountedDevices , Enum\USB , SetupAPI Anomaly. |
| [OVerifyX](https://github.com/owlsecx/OVerifyX) | Cryptographic hash calculation & verification, multi-algorithm, batch mode, deep file analysis, tamper detection. |
| [OVolatile](https://github.com/owlsecx/OVolatile) | Advanced memory forensics suite built on Volatility 3 with 55+ plugins and TUI. |
| [OWarning](https://github.com/owlsecx/OWarning) | Credential Dumping Early Warning: File + Process + ptrace/TracerPid correlation. |
| [OYaraX](https://github.com/owlsecx/OYaraX) | Signature & IOC Malware Scanner for authorized security testing and analysis. |

### Hardening/Defensive (56)

| Tool | Description |
| --- | --- |
| [OAMSIChk](https://github.com/owlsecx/OAMSIChk) | OAMSIChk is a defensive AMSI/ETW evasion detector that scans PowerShell scripts and files for AMSI bypasses, ETW… |
| [OAnon](https://github.com/owlsecx/OAnon) | Privacy and anonymity control center for Tor routing, leak checks and identity management. |
| [OAppArmor](https://github.com/owlsecx/OAppArmor) | Offline AppArmor Profile Auditor for authorized security testing and analysis. |
| [OAppArmorGen](https://github.com/owlsecx/OAppArmorGen) | OAppArmorGen is an AppArmor profile studio that generates profiles from templates or ELF binaries, lints existing… |
| [OAttackIQ](https://github.com/owlsecx/OAttackIQ) | Breach and Attack Simulation (BAS) Tool covering A lightweight tool to safely test security controls and improve. |
| [OAttckNav](https://github.com/owlsecx/OAttckNav) | OAttckNav is an offline MITRE ATT&CK navigator for searching 706 techniques and 174 threat groups, building… |
| [OAuditd](https://github.com/owlsecx/OAuditd) | Offline auditd Rules & Config Auditor for authorized security testing and analysis. |
| [OBackup](https://github.com/owlsecx/OBackup) | Offline Backup Configuration & Exposure Auditor for authorized security testing and analysis. |
| [Oblivion](https://github.com/owlsecx/Oblivion) | Real-time ransomware shield using filesystem monitoring, entropy, burst analysis and quarantine. |
| [OBootX](https://github.com/owlsecx/OBootX) | Linux Boot-Chain Security Auditor for authorized security testing and analysis. |
| [OCapAudit](https://github.com/owlsecx/OCapAudit) | Linux File Capabilities & SetUID Auditor for authorized security testing and analysis. |
| [OCaps](https://github.com/owlsecx/OCaps) | OCaps is a Linux capabilities auditor that decodes capability masks, audits processes and file capabilities, finds… |
| [OCassandraX](https://github.com/owlsecx/OCassandraX) | Offline NoSQL Wide-Column / Document Store for authorized security testing and analysis. |
| [OChain](https://github.com/owlsecx/OChain) | Propagation path discovery, MITRE ATT&CK coverage, credential exposure, lateral movement indicators, network. |
| [OCronAudit](https://github.com/owlsecx/OCronAudit) | Scheduled-Task & Persistence Auditor for authorized security testing and analysis. |
| [OCupsX](https://github.com/owlsecx/OCupsX) | CUPS Printing-Service Configuration Auditor for authorized security testing and analysis. |
| [OCymulate](https://github.com/owlsecx/OCymulate) | Breach & Attack Simulation (BAS): Safe adversary simulation for detection testing. |
| [OElasticX](https://github.com/owlsecx/OElasticX) | Offline Elasticsearch / OpenSearch Config Auditor for authorized security testing and analysis. |
| [OEvade](https://github.com/owlsecx/OEvade) | Simulate evasion TECHNIQUE INDICATORS to validate EDR/XDR behavioural rules and blue-team detection. Distinct from. |
| [OFim](https://github.com/owlsecx/OFim) | Host File Integrity Monitor for authorized security testing and analysis. |
| [OFirewall](https://github.com/owlsecx/OFirewall) | Offline Firewall Ruleset Auditor for authorized security testing and analysis. |
| [OFlatSnap](https://github.com/owlsecx/OFlatSnap) | Flatpak & Snap Sandbox Permission Auditor for authorized security testing and analysis. |
| [OGrafanaX](https://github.com/owlsecx/OGrafanaX) | Observability-Stack Configuration Auditor for authorized security testing and analysis. |
| [OGraylogX](https://github.com/owlsecx/OGraylogX) | Graylog Server Configuration Hardening Auditor for authorized security testing and analysis. |
| [OHardn](https://github.com/owlsecx/OHardn) | Linux Host Hardening Auditor for authorized security testing and analysis. |
| [OIcingaX](https://github.com/owlsecx/OIcingaX) | Monitoring Configuration Hardening Auditor for authorized security testing and analysis. |
| [OKafkaX](https://github.com/owlsecx/OKafkaX) | Apache Kafka / ZooKeeper Configuration Auditor for authorized security testing and analysis. |
| [OLuksX](https://github.com/owlsecx/OLuksX) | Linux Disk-Encryption Configuration Auditor for authorized security testing and analysis. |
| [OMemcacheX](https://github.com/owlsecx/OMemcacheX) | Memcached & Varnish Cache Hardening Auditor for authorized security testing and analysis. |
| [OMongoX](https://github.com/owlsecx/OMongoX) | Offline MongoDB Configuration Auditor for authorized security testing and analysis. |
| [OMySqlX](https://github.com/owlsecx/OMySqlX) | MySQL / MariaDB Configuration Auditor for authorized security testing and analysis. |
| [OPgX](https://github.com/owlsecx/OPgX) | Offline PostgreSQL Configuration Auditor for authorized security testing and analysis. |
| [OPrivEsc](https://github.com/owlsecx/OPrivEsc) | Local Privilege Escalation Enumerator for authorized security testing and analysis. |
| [OPromX](https://github.com/owlsecx/OPromX) | Prometheus Monitoring-Stack Configuration Auditor for authorized security testing and analysis. |
| [ORabbitX](https://github.com/owlsecx/ORabbitX) | Offline RabbitMQ Configuration Auditor for authorized security testing and analysis. |
| [ORedisX](https://github.com/owlsecx/ORedisX) | Redis / Valkey / KeyDB Configuration Auditor for authorized security testing and analysis. |
| [OSbom](https://github.com/owlsecx/OSbom) | Software Bill of Materials & Advisories for authorized security testing and analysis. |
| [OSeccomp](https://github.com/owlsecx/OSeccomp) | Offline seccomp-bpf Profile Auditor for authorized security testing and analysis. |
| [OSeLinux](https://github.com/owlsecx/OSeLinux) | Offline SELinux Configuration & Policy for authorized security testing and analysis. |
| [OSharp](https://github.com/owlsecx/OSharp) | Purple Team Simulator: Safe adversary technique simulation (Linux). |
| [OShield](https://github.com/owlsecx/OShield) | Login behavior anomaly engine (UEBA) using temporal, geo, velocity and device signals. |
| [OSshAudit](https://github.com/owlsecx/OSshAudit) | SSH Configuration & Exposure Auditor for authorized security testing and analysis. |
| [OSupply](https://github.com/owlsecx/OSupply) | Software Supply-Chain Risk Auditor for authorized security testing and analysis. |
| [OSysctl](https://github.com/owlsecx/OSysctl) | Kernel sysctl Hardening Auditor for authorized security testing and analysis. |
| [OSyslogX](https://github.com/owlsecx/OSyslogX) | System Log Daemon Configuration Hardening Auditor for authorized security testing and analysis. |
| [OSystemdX](https://github.com/owlsecx/OSystemdX) | systemd Service Sandboxing & Exposure Scorer for authorized security testing and analysis. |
| [OThreat](https://github.com/owlsecx/OThreat) | Malicious URL Intelligence Engine: URL reputation via VirusTotal + URLScan.io. |
| [OTorX](https://github.com/owlsecx/OTorX) | Tor privacy suite for circuit control, browser routing, identity and DNS leak testing. |
| [OTrap](https://github.com/owlsecx/OTrap) | Emulate SSH , HTTP , FTP , Telnet , SMTP , MySQL Redis , RDP , DNS to detect, score, and store attacker activity. |
| [OUsbGuard](https://github.com/owlsecx/OUsbGuard) | USBGuard Policy & USB Authorization Auditor for authorized security testing and analysis. |
| [OVarnishX](https://github.com/owlsecx/OVarnishX) | Varnish Cache Configuration Hardening Auditor for authorized security testing and analysis. |
| [OVigilant](https://github.com/owlsecx/OVigilant) | Advanced system monitoring and security audit tool for Debian Linux hosts. |
| [OVpnAudit](https://github.com/owlsecx/OVpnAudit) | VPN Configuration Auditor for authorized security testing and analysis. |
| [OWardenX](https://github.com/owlsecx/OWardenX) | Vaultwarden Deployment Hardening Auditor for authorized security testing and analysis. |
| [OXrdpX](https://github.com/owlsecx/OXrdpX) | Remote-Desktop Server Configuration Auditor for authorized security testing and analysis. |
| [OZabbixX](https://github.com/owlsecx/OZabbixX) | Monitoring-Agent Configuration Auditor for authorized security testing and analysis. |

### Wireless/BLE (8)

| Tool | Description |
| --- | --- |
| [OArmor](https://github.com/owlsecx/OArmor) | Craft and transmit ARP Request / Reply / Gratuitous / Probe frames. Network ARP sweep, OUI vendor lookup, hex. |
| [OBeaconFlood](https://github.com/owlsecx/OBeaconFlood) | OBeaconFlood is a defensive Wi-Fi lab tool that detects rogue beacon and SSID-flood attacks (mdk3/mdk4-style) in… |
| [OBLE](https://github.com/owlsecx/OBLE) | Bluetooth / BLE Security Auditor for authorized security testing and analysis. |
| [OBLEScan](https://github.com/owlsecx/OBLEScan) | OBLEScan is a defensive Bluetooth Low Energy enumerator that parses BLE captures to identify advertising devices,… |
| [OBTClassic](https://github.com/owlsecx/OBTClassic) | OBTClassic is a defensive Bluetooth Classic (BR/EDR) recon analyzer that decodes device-discovery CSVs, classifying… |
| [OChanHop](https://github.com/owlsecx/OChanHop) | OChanHop is an offline Wi-Fi channel planner that analyzes site-survey CSVs, scores interference across 2.4/5/6 GHz… |
| [OMac](https://github.com/owlsecx/OMac) | Professional MAC Address Management Suite covering Version : 1.0.0. |
| [OWifiAudit](https://github.com/owlsecx/OWifiAudit) | Wi-Fi Security Auditor for authorized security testing and analysis. |

### Crypto (30)

| Tool | Description |
| --- | --- |
| [OAlchemy](https://github.com/owlsecx/OAlchemy) | Data Processor for authorized security testing and analysis. |
| [OAnalyze](https://github.com/owlsecx/OAnalyze) | Professional cryptanalysis toolkit for frequency analysis and classical cipher attacks. |
| [OASN1](https://github.com/owlsecx/OASN1) | OASN1 is an ASN.1/DER/X.509 lab that decodes and lints DER structures and inspects certificates, keys, CSRs and… |
| [OCertMonitor](https://github.com/owlsecx/OCertMonitor) | Certificate Transparency Monitor: Monitor CT logs for suspicious SSL/TLS certificates. |
| [OCertX](https://github.com/owlsecx/OCertX) | X.509 certificate inspector for TLS chains, expiry, fingerprints, OCSP and CSR analysis. |
| [OChecksum](https://github.com/owlsecx/OChecksum) | OChecksum is a file integrity lab that hashes files with 20 algorithms, creates and verifies sha256sum/SFV/JSON… |
| [OCipher](https://github.com/owlsecx/OCipher) | Classical Cipher Tool for authorized security testing and analysis. |
| [OClassic](https://github.com/owlsecx/OClassic) | OClassic — Professional Classical Cipher Suite for authorized security testing. |
| [OConvertX](https://github.com/owlsecx/OConvertX) | Advanced Data Encoder / Decoder Suite: Multi-format encoding, decoding, analysis & crypto. |
| [OCrack](https://github.com/owlsecx/OCrack) | Professional hash and password cracker with dictionary, brute, mask and rule attacks. |
| [OCrypt](https://github.com/owlsecx/OCrypt) | Modern encryption utility with PBKDF2-SHA256 key stretching and secure local key storage. |
| [OCryptScan](https://github.com/owlsecx/OCryptScan) | Weak-Cryptography Source Auditor for authorized security testing and analysis. |
| [OCryptSim](https://github.com/owlsecx/OCryptSim) | Safe, non-destructive ransomware chain emulation for EDR / XDR / SIEM detection testing and incident response drills. |
| [ODecipher](https://github.com/owlsecx/ODecipher) | Text Sleuth & Cryptanalysis Suite: Text analysis, pattern detection, cryptanalysis. |
| [ODiff](https://github.com/owlsecx/ODiff) | Compare hashes, keys, certs, binary files, encoded data. Highlight differences at byte / bit / char level.. |
| [OEncode](https://github.com/owlsecx/OEncode) | Multi-layer encode/decode pipelines for CTF & forensics Auto-detect , Recursive unwrap , XOR/Caesar brute. |
| [OEntropy](https://github.com/owlsecx/OEntropy) | Measure randomness quality of files, text, byte streams, and cryptographic keys. |
| [OForge](https://github.com/owlsecx/OForge) | Generate targeted wordlists from mask patterns. Custom charsets, rule engine, stats preview, multi-mask batch. |
| [OGpgX](https://github.com/owlsecx/OGpgX) | Offline GnuPG / OpenPGP Keyring Auditor for authorized security testing and analysis. |
| [OHashId](https://github.com/owlsecx/OHashId) | Hash Identifier & Cracker for authorized security testing and analysis. |
| [OJA3](https://github.com/owlsecx/OJA3) | OJA3 is a TLS fingerprinting lab that computes JA3, JA3S, JA4 and JA4S fingerprints from PCAPs, raw hellos or live… |
| [OKey](https://github.com/owlsecx/OKey) | Derive cryptographic keys from passwords using PBKDF2, scrypt, bcrypt*, Argon2*. Password strength meter, salt. |
| [OLicense](https://github.com/owlsecx/OLicense) | OLicense is a license and SPDX scanner that identifies licenses in source trees, validates SPDX expressions, checks… |
| [OPad](https://github.com/owlsecx/OPad) | Generate cryptographically secure OTP keys, encrypt and decrypt text/files using Vernam XOR cipher, key entropy. |
| [OPass](https://github.com/owlsecx/OPass) | Cryptographically secure password generation with strength scoring, passphrases, history & export. |
| [OPolicy](https://github.com/owlsecx/OPolicy) | Password Policy Auditor & Advisor for authorized security testing and analysis. |
| [OSignal](https://github.com/owlsecx/OSignal) | RSA & ECDSA digital signatures, key management, certificate inspection, and signature audit. |
| [OStrength](https://github.com/owlsecx/OStrength) | Professional Password Strength Analyzer. |
| [OTLSScan](https://github.com/owlsecx/OTLSScan) | TLS/SSL Configuration Auditor for authorized security testing and analysis. |
| [OVault](https://github.com/owlsecx/OVault) | Encrypted local password vault with full credential management and advanced security. |

### OSINT (11)

| Tool | Description |
| --- | --- |
| [OAlias](https://github.com/owlsecx/OAlias) | Generate highly realistic fake identities for authorised penetration testing, security awareness training, red team. |
| [ODigest](https://github.com/owlsecx/ODigest) | Deep text analysis , frequency , entropy , language detection , pattern extraction , readability , NLP scoring . |
| [ODigger](https://github.com/owlsecx/ODigger) | Username reconnaissance across 100+ platforms. Social / Tech / Gaming / Dev / Forum / Creative. Live tracking. |
| [OEmailHarvest](https://github.com/owlsecx/OEmailHarvest) | Gather emails and subdomains via OSINT: crt.sh, HackerTarget, AlienVault OTX, BufferOver, ThreatCrowd, RapidDNS. |
| [OIndex](https://github.com/owlsecx/OIndex) | Build, organise and run Google dork queries. 100+ built-in templates across 14 categories. Interactive dork. |
| [OPassport](https://github.com/owlsecx/OPassport) | Advanced IP/Domain geolocation with multi-API fallback, WHOIS lookup, threat intelligence, DNS records, port scan. |
| [OSubStorm](https://github.com/owlsecx/OSubStorm) | OSubStorm — Subdomain & DNS Intelligence Harvester for authorized security testing. |
| [OTaker](https://github.com/owlsecx/OTaker) | Subdomain Asset Visualizer: Screenshots , HTML Report , ASN , Wayback , CVE. |
| [Ouser](https://github.com/owlsecx/Ouser) | OSINT Username Scanner: Multi-platform username presence detection. |
| [OWayback](https://github.com/owlsecx/OWayback) | Wayback Machine archive scanner for historical URL and subdomain recon. |
| [OWordlist](https://github.com/owlsecx/OWordlist) | Advanced OSINT-based wordlist generator for Debian Linux. |

### CTF (4)

| Tool | Description |
| --- | --- |
| [OBaseConv](https://github.com/owlsecx/OBaseConv) | OBaseConv is a base converter and encoding lab that converts numbers between bases 2–62, encodes and decodes 24… |
| [OCSVLab](https://github.com/owlsecx/OCSVLab) | OCSVLab is a CSV/TSV data lab for previewing, filtering, sorting, deduplicating, profiling and converting tabular… |
| [OCTF](https://github.com/owlsecx/OCTF) | CTF Swiss Knife Tool for authorized security testing and analysis. |
| [OSteg](https://github.com/owlsecx/OSteg) | Professional Steganography Suite for authorized security testing and analysis. |

### Utilities (6)

| Tool | Description |
| --- | --- |
| [OChronyX](https://github.com/owlsecx/OChronyX) | Time-Synchronization Config Auditor for authorized security testing and analysis. |
| [OMail](https://github.com/owlsecx/OMail) | Professional-grade authorised phishing simulation & security awareness testing platform. |
| [ONotes](https://github.com/owlsecx/ONotes) | Encrypted Operator Notebook for authorized security testing and analysis. |
| [OParse](https://github.com/owlsecx/OParse) | Format , Validate , Convert , Diff , Schema , Query JSON ↔ XML ↔ YAML ↔ TOML ↔ CSV JMESPath query , JSONSchema. |
| [OReport](https://github.com/owlsecx/OReport) | Pentest Report & Findings Generator for authorized security testing and analysis. |
| [OSupport](https://github.com/owlsecx/OSupport) | Incident and system reporting tool for collecting diagnostics and support packages. |

---

## 🔓 Open Source — my progress

I am opening the source code of my OwlSec tools one by one. Each one I open gets
its complete source published in its own repository under the **GNU GPL-3.0**,
split into a clean multi-file project, with a prebuilt binary in its GitHub
release. I wrote these tools myself and I want anyone to be able to read them,
build them and audit them.

**200 OwlSec tools** have their source published today: **191 under the GNU GPL-3.0**
(**60 written in Go** and **131 written in Python**), opened one by one, and
**9 Python (Scapy-based) tools** published earlier as single-file source under the
**GNU GPL-2.0**.

> 📅 **On 1 January 2027, every OwlSec tool will be open source.**
> Until then I keep opening them in batches, and this list grows with each one.

— Khaled.s.Haddad

### Go (60)

Written in Go with **no third-party dependencies** — only the Go standard library.

| Tool | Description |
|---|---|
| [OAmcache](https://github.com/owlsecx/OAmcache) | OAmcache: Amcache forensics and registry hive parser |
| [OAMSIChk](https://github.com/owlsecx/OAMSIChk) | OAMSIChk: offline AMSI/ETW defense-evasion detector (blue team) |
| [OAppArmorGen](https://github.com/owlsecx/OAppArmorGen) | OAppArmorGen: AppArmor profile generator and linter |
| [OASN1](https://github.com/owlsecx/OASN1) | OASN1: ASN.1 / DER / BER / X.509 decoder lab |
| [OBaseConv](https://github.com/owlsecx/OBaseConv) | OBaseConv: base converter and encoding lab (bases, codecs, recipes) |
| [OBeacon](https://github.com/owlsecx/OBeacon) | OBeacon: C2 beacon hunter — connection interval analysis |
| [OBeaconFlood](https://github.com/owlsecx/OBeaconFlood) | OBeaconFlood: rogue beacon / SSID frame lab (offline pcap) |
| [OBGP](https://github.com/owlsecx/OBGP) | OBGP: offline BGP route and RPKI/ROA analyzer |
| [OBLEScan](https://github.com/owlsecx/OBLEScan) | OBLEScan: Bluetooth LE scanner / enumerator (offline captures) |
| [OBloodMap](https://github.com/owlsecx/OBloodMap) | OBloodMap: Active Directory attack-path mapper (offline BloodHound) |
| [OBTClassic](https://github.com/owlsecx/OBTClassic) | OBTClassic: Bluetooth Classic (BR/EDR) recon (offline captures) |
| [OByteForge](https://github.com/owlsecx/OByteForge) | OByteForge: hex inspector, editor and binary workbench |
| [OC2](https://github.com/owlsecx/OC2) | OC2: command-and-control framework detector (offline) |
| [OCANBus](https://github.com/owlsecx/OCANBus) | OCANBus: CAN bus capture and analysis lab |
| [OCaps](https://github.com/owlsecx/OCaps) | OCaps: Linux capabilities auditor |
| [OCronGen](https://github.com/owlsecx/OCronGen) | OCronGen is a crontab studio that builds, explains and validates cron expressions, previews next runs, lints… |
| [OCVSS](https://github.com/owlsecx/OCVSS) | OCVSS: CVSS 3.1/4.0 Calculator |
| [ODeauth](https://github.com/owlsecx/ODeauth) | ODeauth: 802.11 Deauth/Disassoc Analyzer |
| [ODedupe](https://github.com/owlsecx/ODedupe) | ODedupe: Duplicate File Hunter |
| [ODisasm](https://github.com/owlsecx/ODisasm) | ODisasm: Multi-Arch Disassembler |
| [ODNSSEC](https://github.com/owlsecx/ODNSSEC) | ODNSSEC: DNSSEC Chain Validator |
| [ODNSTunnel](https://github.com/owlsecx/ODNSTunnel) | ODNSTunnel: DNS Tunnel Detector |
| [ODropper](https://github.com/owlsecx/ODropper) | ODropper: Stager/dropper analyzer — stages, decode, sandbox-evasion markers |
| [OEAPOL](https://github.com/owlsecx/OEAPOL) | OEAPOL: EAPOL/802.1X Analyzer |
| [OEnvScan](https://github.com/owlsecx/OEnvScan) | OEnvScan: .env / environment secret + misconfig scanner — tokens, git exposure, perms, drift |
| [OEPSS](https://github.com/owlsecx/OEPSS) | OEPSS: EPSS exploit prioritizer — FIRST EPSS, CISA KEV, CVSS, SLA buckets, exposure, history |
| [OExfilSim](https://github.com/owlsecx/OExfilSim) | OExfilSim: Exfiltration channel detector + offline simulator - pcap, Zeek, flows, DNS/ICMP/cloud/chunking |
| [OExifX](https://github.com/owlsecx/OExifX) | OExifX: Metadata reader and scrubber (EXIF, GPS, XMP, PDF, Office) |
| [OFIDO](https://github.com/owlsecx/OFIDO) | OFIDO: FIDO2/WebAuthn inspector and verifier (signatures, attestation, MDS) |
| [OFileDiff](https://github.com/owlsecx/OFileDiff) | OFileDiff: Text, binary and directory diff with unified patch + apply |
| [OGeoIP](https://github.com/owlsecx/OGeoIP) | OGeoIP: Offline IP geolocation (MaxMind MMDB engine) — scope, rDNS, ASN/BGP |
| [OGPSSpoofChk](https://github.com/owlsecx/OGPSSpoofChk) | OGPSSpoofChk: GPS/GNSS spoofing detector - offline NMEA/pcap analysis (teleport, C/N0, timing) |
| [OHandshake](https://github.com/owlsecx/OHandshake) | OHandshake: WPA/WPA2 handshake analyzer - 4-way/PMKID detect, hashcat -m 22000 export (offline) |
| [OHashHunt](https://github.com/owlsecx/OHashHunt) | OHashHunt: Hash identifier + fast wordlist cracker (MD4/5, SHA-1/224/256/384/512, NTLM, salted) |
| [OHive](https://github.com/owlsecx/OHive) | OHive: Windows registry hive parser (regf) - key tree, value decode, ATTandCK persistence (offline) |
| [OHoneyToken](https://github.com/owlsecx/OHoneyToken) | OHoneyToken: Honeytoken/canary forge - decoy credentials, deployable files + manifest, trigger correlation |
| [OICMPTunnel](https://github.com/owlsecx/OICMPTunnel) | OICMPTunnel: ICMP/ICMPv6 covert-channel and tunnel detector (offline; pcap/log) |
| [OIKEScan](https://github.com/owlsecx/OIKEScan) | OIKEScan: IKE/IPsec VPN scanner and analyzer (aggressive mode, weak transforms, PSK risk) |
| [OImageScan](https://github.com/owlsecx/OImageScan) | OImageScan: Container image/layer inspector (reads image tar/manifest) |
| [OImplant](https://github.com/owlsecx/OImplant) | OImplant: Implant config builder/analyzer - sleep, kill-date, channels, IOCs |
| [OJSONForge](https://github.com/owlsecx/OJSONForge) | OJSONForge: JSON Query, Transform, Validate and Pretty |
| [OKarma](https://github.com/owlsecx/OKarma) | OKarma: Evil-Twin/KARMA Analyzer |
| [OKDF](https://github.com/owlsecx/OKDF) | OKDF: Key-derivation playground (pbkdf2/HKDF; scrypt/argon2id/bcrypt notes) |
| [OKerberang](https://github.com/owlsecx/OKerberang) | OKerberang: Kerberos AS-REP/Kerberoast analyzer (offline; hashcat 18200/13100/19700) |
| [OLatency](https://github.com/owlsecx/OLatency) | OLatency: Latency + Jitter Monitor |
| [OLateral](https://github.com/owlsecx/OLateral) | OLateral: Lateral-movement mapper - SMB/WMI/WinRM/SSH/PtH reachability and checklist |
| [OLDAPEnum](https://github.com/owlsecx/OLDAPEnum) | OLDAPEnum: LDAP/AD Enumerator |
| [OSyscall](https://github.com/owlsecx/OSyscall) | OSyscall: Syscall reference + /proc syscall activity summary |
| [OTarpit](https://github.com/owlsecx/OTarpit) | OTarpit: TCP Tarpit / Sticky Honeypot |
| [OTimeline](https://github.com/owlsecx/OTimeline) | OTimeline: Filesystem Super-Timeline |
| [OTokenX](https://github.com/owlsecx/OTokenX) | OTokenX: Windows Token/Privilege Analyzer |
| [OTOTP](https://github.com/owlsecx/OTOTP) | OTOTP: TOTP/HOTP 2FA code generator and validator |
| [OTreeMap](https://github.com/owlsecx/OTreeMap) | OTreeMap: Disk Usage Treemap Analyzer |
| [OUACBypass](https://github.com/owlsecx/OUACBypass) | OUACBypass: UAC Bypass Technique Catalog |
| [OConns](https://github.com/owlsecx/OConns) | Socket and connection inspector: TCP/UDP sockets with owning processes, live monitor and exposure audit. |
| [OContainerEsc](https://github.com/owlsecx/OContainerEsc) | Defensive container escape auditor for Docker/Podman inspect output, Kubernetes pod specs and the current container. |
| [OCSVLab](https://github.com/owlsecx/OCSVLab) | CSV / TSV data lab: schema, filter, sort, dedupe, statistics, group-by, data-quality reports and conversion. |
| [OChanHop](https://github.com/owlsecx/OChanHop) | Offline Wi-Fi channel planner and survey analyzer with interference scoring and regulatory / DFS compliance checks. |
| [OChecksum](https://github.com/owlsecx/OChecksum) | Bulk hashing and file-integrity lab: many algorithms, checksum manifests, compare, duplicates, HMAC and hash identification. |
| [OLicense](https://github.com/owlsecx/OLicense) | License and SPDX scanner: identify licenses, validate expressions, scan trees, check compatibility and write NOTICES. |

### Python (131)

Each one is split into a proper Python package with a `pyproject.toml`.

| Tool | Description |
|---|---|
| [OAD](https://github.com/owlsecx/OAD) | Offline Active Directory auditor for BloodHound, LDIF and CSV exports |
| [OAlchemy](https://github.com/owlsecx/OAlchemy) | Identify unknown data, then hash, encode, convert and analyze it |
| [OAlias](https://github.com/owlsecx/OAlias) | Reproducible fake-identity generator for authorised testing and QA data |
| [OAnalyze](https://github.com/owlsecx/OAnalyze) | Advanced cryptanalysis suite (classical ciphers, hashes, entropy) |
| [OAnon](https://github.com/owlsecx/OAnon) | Privacy and anonymity control center — private Tor, bridges, hardened browser, system-wide kill switch and leak test |
| [OAnsibleX](https://github.com/owlsecx/OAnsibleX) | Offline Ansible playbook / role / inventory security linter |
| [OApiScan](https://github.com/owlsecx/OApiScan) | REST / GraphQL API security auditor (OpenAPI, OWASP API Top 10) |
| [OApkscan](https://github.com/owlsecx/OApkscan) | APK / IPA / AAB static analysis engine — permissions, secrets, malware, C2 |
| [OAppArmor](https://github.com/owlsecx/OAppArmor) | AppArmor profile and policy security auditor |
| [OArgoX](https://github.com/owlsecx/OArgoX) | Offline, read-only security auditor for Argo CD and Flux CD GitOps manifests |
| [OArmor](https://github.com/owlsecx/OArmor) | ARP packet crafter and network prober |
| [OARPX](https://github.com/owlsecx/OARPX) | ARP spoof / MITM and DNS spoof suite with recon and live LAN monitor |
| [OAttack](https://github.com/owlsecx/OAttack) | All-in-one recon, vuln scan, password audit and web fingerprinting toolkit |
| [OAuditd](https://github.com/owlsecx/OAuditd) | Linux auditd configuration auditor — CIS / STIG coverage and rule grading |
| [OAuthX](https://github.com/owlsecx/OAuthX) | OAuth 2.0 / OIDC provider and client security auditor |
| [OBindX](https://github.com/owlsecx/OBindX) | DNS server configuration auditor — BIND, PowerDNS, Unbound, Knot |
| [OBinwalk](https://github.com/owlsecx/OBinwalk) | Firmware and binary analysis — signatures, entropy, carving, IOC |
| [OBiopsy](https://github.com/owlsecx/OBiopsy) | File forensics and triage — identity, entropy, strings, PE / ELF, artifacts |
| [OBlast](https://github.com/owlsecx/OBlast) | Injection fuzzer — GET / POST / header vectors, blind detection, WAF bypass |
| [OBLE](https://github.com/owlsecx/OBLE) | Bluetooth Low Energy scanner and risk grader (GATT, OUI, vuln classes) |
| [Oblivion](https://github.com/owlsecx/Oblivion) | Real-time endpoint behaviour detection, quarantine and integrity baseline |
| [OBootX](https://github.com/owlsecx/OBootX) | Linux boot chain auditor — GRUB2, systemd-boot, Secure Boot, initramfs |
| [OBreak](https://github.com/owlsecx/OBreak) | HTTP login brute-forcer with success / failure detection and CSRF refresh |
| [OBurrow](https://github.com/owlsecx/OBurrow) | Interactive Local File Inclusion (LFI) hunter |
| [OCapAudit](https://github.com/owlsecx/OCapAudit) | Linux capabilities auditor — getcap, setuid / setgid, ambient caps |
| [OCarve](https://github.com/owlsecx/OCarve) | File carver for disk images, memory dumps and captures by signature |
| [OCassandraX](https://github.com/owlsecx/OCassandraX) | NoSQL security auditor — Cassandra, ScyllaDB, CouchDB, Memcached |
| [OCephX](https://github.com/owlsecx/OCephX) | Ceph cluster security auditor — cephx, msgr2, keyrings, RGW, CephFS |
| [OCertMonitor](https://github.com/owlsecx/OCertMonitor) | Certificate Transparency monitor — typosquatting and homograph detection |
| [OCertX](https://github.com/owlsecx/OCertX) | X.509 certificate inspector — live TLS, chain, expiry, OCSP and SPKI pins |
| [OChain](https://github.com/owlsecx/OChain) | Safe propagation-path and host BAS engine with MITRE ATT&CK mapping |
| [OCipher](https://github.com/owlsecx/OCipher) | Classical cipher toolkit — Caesar, Vigenère, Playfair, XOR and auto-detect |
| [OCrack](https://github.com/owlsecx/OCrack) | Hash and password cracker — dictionary, mask, hybrid, Markov and rules |
| [ODecipher](https://github.com/owlsecx/ODecipher) | Text sleuth and cryptanalysis workbench — 38 operations |
| [OGiteaX](https://github.com/owlsecx/OGiteaX) | Gitea / Forgejo configuration security auditor — 105 rules |
| [OSpecter](https://github.com/owlsecx/OSpecter) | Tactical port scanner with fingerprinting, OS detection and TLS audit |
| [OSQL](https://github.com/owlsecx/OSQL) | SQL injection scanner for authorised testing |
| [OVolatile](https://github.com/owlsecx/OVolatile) | Interactive Volatility 3 front-end for memory forensics |
| [OCiPipe](https://github.com/owlsecx/OCiPipe) | Offline CI/CD pipeline security linter for GitHub Actions, GitLab CI, Bitbucket, Azure Pipelines and Drone, with SARIF output. |
| [OClassic](https://github.com/owlsecx/OClassic) | Classical cipher suite: Caesar, Vigenère, Atbash, rail fence, XOR and more, with an interactive menu and CLI. |
| [OCloud](https://github.com/owlsecx/OCloud) | Cloud evidence collector for Google Takeout, iCloud, WhatsApp and photo exports. |
| [OCloudCfg](https://github.com/owlsecx/OCloudCfg) | Cloud IaC and config security auditor for Terraform, Kubernetes, CloudFormation and more, with SARIF output. |
| [OCockpitX](https://github.com/owlsecx/OCockpitX) | Cockpit web console configuration auditor: TLS, auth, PAM, origins and exposure checks with SARIF output. |
| [OConsulX](https://github.com/owlsecx/OConsulX) | Consul, etcd and Nomad configuration auditor for ACLs, TLS, encryption and exposure. |
| [OContainer](https://github.com/owlsecx/OContainer) | Docker / OCI container security auditor: daemon, Dockerfile, Compose, images, containers and secrets, CIS-mapped. |
| [OCookieX](https://github.com/owlsecx/OCookieX) | Cookie security analyzer and session auditor: flags, scope, SameSite, JWT inspection and fixes. |
| [OCryptScan](https://github.com/owlsecx/OCryptScan) | Weak-cryptography source auditor: broken hashes, ciphers, modes, keys and TLS settings, graded with CI gates. |
| [OCTF](https://github.com/owlsecx/OCTF) | CTF Swiss knife: encodings, hash ID, ROT and XOR brute force, magic bytes, JWT, Morse and classical cryptanalysis. |
| [OCupsX](https://github.com/owlsecx/OCupsX) | CUPS printing-service configuration auditor: cupsd, cups-files, printers and cups-browsed, CWE/ATT&CK mapped, SARIF. |
| [OCymulate](https://github.com/owlsecx/OCymulate) | Safe breach and attack simulation: HTTP/DNS C2 beacons, recon and obfuscation with MITRE ATT&CK coverage export. |
| [ODeep](https://github.com/owlsecx/ODeep) | Digital forensics suite: carving, entropy, strings, steganography, overlay/polyglot, EXIF, archives and timeline. |
| [ODhcpX](https://github.com/owlsecx/ODhcpX) | Offline DHCP and IPv6-RA server config auditor for ISC dhcpd, Kea, dnsmasq and radvd, with hardened templates and SARIF. |
| [ODigest](https://github.com/owlsecx/ODigest) | Deep text intelligence: entropy, readability, IOC extraction, language guess, YARA-like rules, zero-width stego and Base64 hunting. |
| [ODigger](https://github.com/owlsecx/ODigger) | Username OSINT hunter across 100+ platforms with confidence scoring, batch and variation scans, proxy support and reports. |
| [ODisk](https://github.com/owlsecx/ODisk) | Read-only forensic disk suite: MBR/GPT, hashing, hex, entropy, strings, signature carving, cloning and filesystem identity. |
| [ODNSHunt](https://github.com/owlsecx/ODNSHunt) | Fast DNS subdomain enumerator with wildcard filtering, CT logs, zone transfer checks and takeover detection. |
| [ODNSHuntX](https://github.com/owlsecx/ODNSHuntX) | DNSSEC chain audit, CAA checks and advanced subdomain discovery. |
| [ODirHunt](https://github.com/owlsecx/ODirHunt) | Web inventory crawler: endpoints, JS hunting, secrets, parameter mining, WAF detection and an SSRF guard. |
| [ODive](https://github.com/owlsecx/ODive) | LFI / RFI / path traversal scanner with encodings, PHP wrappers, log poisoning and confidence scoring. |
| [OEcho](https://github.com/owlsecx/OEcho) | ICMP host discovery and ping sweep with TCP fallback, latency percentiles, traceroute and an offline self-test. |
| [OElasticX](https://github.com/owlsecx/OElasticX) | Offline Elasticsearch / OpenSearch configuration auditor with CIS, CWE and ATT&CK references and SARIF output. |
| [OEncode](https://github.com/owlsecx/OEncode) | CTF encode / decode chain engine: auto-detect, recursive unwrap, Base58, Gzip+Base64 and XOR/Caesar brute force. |
| [OGet](https://github.com/owlsecx/OGet) | Secure multi-file downloader with dry-run by default, resume, proxy, rate limiting, integrity reports and optional encryption. |
| [OChronyX](https://github.com/owlsecx/OChronyX) | Offline chrony / NTP time-sync configuration auditor for chronyd, ntpd, systemd-timesyncd and OpenNTPD, with SARIF output. |
| [OGitSec](https://github.com/owlsecx/OGitSec) | Git repository secret and history auditor: working tree and full commit history, entropy and rule-based detection. |
| [OGitlabX](https://github.com/owlsecx/OGitlabX) | Offline GitLab self-managed / Omnibus configuration auditor: sign-up, 2FA, TLS, tokens, CI runners and registry exposure. |
| [OICS](https://github.com/owlsecx/OICS) | ICS / SCADA / OT offline security auditor with protocol intelligence, packet decoding and inventory audit. |
| [OIpaX](https://github.com/owlsecx/OIpaX) | Offline FreeIPA / Red Hat IdM server configuration auditor: HBAC, sudo, 389-ds, Dogtag CA and secret permissions. |
| [OJenkinsX](https://github.com/owlsecx/OJenkinsX) | Offline Jenkins controller hardening auditor: credentials, users, jobs, script approvals, plugin CVEs and JCasC. |
| [OLdapX](https://github.com/owlsecx/OLdapX) | Offline LDAP / directory-service configuration auditor for OpenLDAP, 389-ds, FreeIPA and ApacheDS. |
| [OLibvirtX](https://github.com/owlsecx/OLibvirtX) | Offline KVM / QEMU / libvirt hypervisor configuration auditor covering domain XML, sVirt, pools and secrets. |
| [OLint](https://github.com/owlsecx/OLint) | Static code security analyzer: dangerous-pattern catalogue, secret and entropy detection and CWE mapping across many languages. |
| [OBinScope](https://github.com/owlsecx/OBinScope) | Static executable triage analyzer for ELF, PE and Mach-O: structure, entropy, strings and IOCs, hardening and packer flags. |
| [OChisel](https://github.com/owlsecx/OChisel) | Network packet crafter and decoder for TCP, UDP, ICMP and ARP: craft, decode, sniff, SYN scan, PCAP replay and checksum lab. |
| [OLogX](https://github.com/owlsecx/OLogX) | Security log analyzer / SIEM-lite: SSH, sudo and web parsers, brute-force and spray detection, IOCs, timeline and baseline diff. |
| [OLuksX](https://github.com/owlsecx/OLuksX) | Linux disk-encryption configuration auditor: LUKS1/LUKS2 headers, crypttab / fstab, clevis, TPM2 and FIDO2, ciphers and keyslots. |
| [OZone](https://github.com/owlsecx/OZone) | DNS enumeration and zone inspector: records, AXFR, subdomain brute force, wildcard and takeover checks, DNSSEC, SPF / DMARC and ASN. |
| [OAnonFtp](https://github.com/owlsecx/OAnonFtp) | Read-only auditor that checks FTP servers for anonymous account access |
| [OCarveX](https://github.com/owlsecx/OCarveX) | File carving from binary streams: extract embedded files by magic signature and reconstruct fragmented data |
| [ODiff](https://github.com/owlsecx/ODiff) | Compare hashes, keys, certs and binary files with byte-level diffs |
| [ODockerFile](https://github.com/owlsecx/ODockerFile) | Dockerfile and Compose security linter with CIS-style rules and SARIF |
| [ODovecotX](https://github.com/owlsecx/ODovecotX) | Dovecot IMAP/POP3 configuration auditor: auth, passdb/userdb, SQL/LDAP, TLS, listeners, Sieve, SARIF |
| [OEmailHarvest](https://github.com/owlsecx/OEmailHarvest) | Email and subdomain OSINT harvester with passive sources, DNS enrichment, MX/SPF/DMARC audit and exports |
| [OEtcdX](https://github.com/owlsecx/OEtcdX) | etcd key-value store configuration auditor for TLS, auth, encryption and exposure with SARIF |
| [OEvade](https://github.com/owlsecx/OEvade) | EDR evasion technique detection tester for purple-team validation of behavioural rules |
| [OFim](https://github.com/owlsecx/OFim) | Host file integrity monitor with HMAC-signed baselines, change rules and reports |
| [OFlatSnap](https://github.com/owlsecx/OFlatSnap) | Flatpak and Snap sandbox permission auditor with severity scoring and SARIF |
| [OFlow](https://github.com/owlsecx/OFlow) | Network flow and connection session analyzer from /proc, ss or netstat dumps |
| [OForge](https://github.com/owlsecx/OForge) | Mask wordlist generator and password-policy checker with Hashcat-style masks |
| [OFtpdX](https://github.com/owlsecx/OFtpdX) | FTP server configuration hardening auditor for vsftpd, ProFTPD and Pure-FTPd with SARIF |
| [OFuzzX](https://github.com/owlsecx/OFuzzX) | HTTP parameter and path fuzzer with mutations, scoring and interesting-hit filtering |
| [OGitSrv](https://github.com/owlsecx/OGitSrv) | Self-hosted Git server auditor for Gitea, GitLab, Gitolite and more |
| [OHarborX](https://github.com/owlsecx/OHarborX) | Harbor container registry configuration auditor for TLS, secrets and exposure |
| [OHardn](https://github.com/owlsecx/OHardn) | Linux host hardening auditor for sysctl, users, sudo, filesystem and services |
| [OHashId](https://github.com/owlsecx/OHashId) | Hash identifier and offline cracker with wordlists and rules |
| [OHeaders](https://github.com/owlsecx/OHeaders) | HTTP security headers auditor with CSP analysis and remediation |
| [OHex](https://github.com/owlsecx/OHex) | Hex editor and binary forensics toolkit with carving and entropy |
| [OHttpdX](https://github.com/owlsecx/OHttpdX) | Web server configuration auditor for Apache, Nginx and Caddy |
| [OIcingaX](https://github.com/owlsecx/OIcingaX) | Monitoring configuration hardening auditor for Icinga, Nagios and NRPE |
| [OIdsCfg](https://github.com/owlsecx/OIdsCfg) | IDS/NSM/HIDS configuration auditor for Suricata, Snort, Zeek and Wazuh |
| [OInbox](https://github.com/owlsecx/OInbox) | Phishing email header analyzer for SPF/DKIM/DMARC, hop path and spoofing risk |
| [OIndex](https://github.com/owlsecx/OIndex) | Google dork query builder with 100+ templates across 14 categories |
| [OJupyterX](https://github.com/owlsecx/OJupyterX) | Jupyter Notebook/Lab/Hub configuration auditor for exposure and secrets |
| [OJwtX](https://github.com/owlsecx/OJwtX) | JWT/JWS/JWE security auditor with decode, verify and weakness checks |
| [OKafkaX](https://github.com/owlsecx/OKafkaX) | Apache Kafka and ZooKeeper configuration auditor for TLS, ACLs and exposure |
| [OKey](https://github.com/owlsecx/OKey) | Key derivation and password hashing with PBKDF2, scrypt, bcrypt and Argon2 |
| [OMem](https://github.com/owlsecx/OMem) | Live memory forensics for Linux: dumps, process maps, strings and IOC scans |
| [OMongoX](https://github.com/owlsecx/OMongoX) | Offline MongoDB configuration auditor for auth, TLS and exposure |
| [OMqttX](https://github.com/owlsecx/OMqttX) | IoT MQTT broker configuration auditor for Mosquitto, EMQX, HiveMQ and more |
| [OMySqlX](https://github.com/owlsecx/OMySqlX) | MySQL / MariaDB configuration auditor |
| [ONextcloudX](https://github.com/owlsecx/ONextcloudX) | Nextcloud / ownCloud configuration hardening auditor for exposure, secrets and weak settings |
| [ONexusX](https://github.com/owlsecx/ONexusX) | Sonatype Nexus Repository Manager configuration auditor |
| [ONfsAudit](https://github.com/owlsecx/ONfsAudit) | Offline NFS export configuration auditor |
| [ONode](https://github.com/owlsecx/ONode) | Network diagnostic suite: DNS, IP, port scan, Whois, ping, traceroute, SSL/TLS, GeoIP, HTTP headers and CIDR |
| [ONomadX](https://github.com/owlsecx/ONomadX) | HashiCorp Nomad security auditor for TLS, ACLs and secrets |
| [ONotes](https://github.com/owlsecx/ONotes) | Encrypted operator notebook for security work |
| [OPad](https://github.com/owlsecx/OPad) | One-time pad / Vernam XOR cipher: secure OTP keys, encrypt and decrypt text and files, key entropy |
| [OPamAudit](https://github.com/owlsecx/OPamAudit) | Offline Linux PAM configuration auditor |
| [OParse](https://github.com/owlsecx/OParse) | Format, validate, convert, diff, query (JMESPath) and schema-check JSON, XML, YAML, TOML and CSV |
| [OPass](https://github.com/owlsecx/OPass) | Cryptographically secure password generation with strength scoring, passphrases, history and export |
| [OPcap](https://github.com/owlsecx/OPcap) | Offline PCAP forensic analyzer |
| [OPdnsX](https://github.com/owlsecx/OPdnsX) | PowerDNS configuration hardening auditor |
| [OPgX](https://github.com/owlsecx/OPgX) | Offline PostgreSQL configuration auditor |
| [OPromX](https://github.com/owlsecx/OPromX) | Prometheus monitoring-stack configuration auditor |
| [OProxy](https://github.com/owlsecx/OProxy) | Proxy intelligence framework: anonymity checks, GeoIP, speed and bulk proxy validation |
| [OPuppetX](https://github.com/owlsecx/OPuppetX) | Puppet configuration-hardening auditor |
| [ORadiusX](https://github.com/owlsecx/ORadiusX) | Offline AAA / RADIUS server configuration auditor for FreeRADIUS 2.x / 3.x |
| [ORaptor](https://github.com/owlsecx/ORaptor) | Disk image forensics: identify, partition, carve, hash, strings and report on RAW / E01 / VMDK / VDI / QCOW2 images |
| [ORedisX](https://github.com/owlsecx/ORedisX) | Redis / Valkey / KeyDB configuration auditor |
| [OReg](https://github.com/owlsecx/OReg) | Linux persistence forensics: cron, systemd, init.d, rc.local, SSH, shell profiles, kernel modules, SUID/SGID, at jobs and XDG autostart |
| [ORisk](https://github.com/owlsecx/ORisk) | USB Guardian that scans, monitors, whitelists and quarantines USB devices for forensics |

### Python, Scapy-based (9) — GPL-2.0

Published earlier as single-file source. They will get the same multi-file layout later.

| Tool | Description |
|---|---|
| [OCtopus](https://github.com/owlsecx/OCtopus) | Traffic dissector and credential hunter |
| [ONetwatch](https://github.com/owlsecx/ONetwatch) | Network MITM, ARP and packet sentinel for live LAN monitoring |
| [OPoison](https://github.com/owlsecx/OPoison) | ARP spoof and MITM detection engine |
| [Orbit](https://github.com/owlsecx/Orbit) | Strategic network reconnaissance |
| [ORouteX](https://github.com/owlsecx/ORouteX) | Routing protocol attack suite |
| [OSniffer](https://github.com/owlsecx/OSniffer) | Defensive network monitor for DNS/HTTP/TLS/SSH with scan detection |
| [OSurge](https://github.com/owlsecx/OSurge) | ICMP / TCP / UDP crafting, traceroute and firewall rule validation |
| [OTraceX](https://github.com/owlsecx/OTraceX) | TCP session-based traceroute through firewalls |
| [OVector](https://github.com/owlsecx/OVector) | Host discovery, DNS recon, NDP and traffic analysis |

---

## Legal / Responsible use

> ⚠️ **AUTHORISED USE ONLY** — Owl OS and every tool in this repository are for authorised security testing, research and defensive operations on systems you own or have explicit written permission to assess. Unauthorised access, surveillance or misuse is illegal.

---

## Contact

- Website: [https://owlsec.org](https://owlsec.org)
- Email: info@owlsec.org
- Security reports: team@owlsec.org
- X: [@owlsecx](https://x.com/owlsecx)
- WhatsApp: [Owl OS channel](https://whatsapp.com/channel/0029VbCOxBDKwqSNPAJTrF44)

---

## Company

Owl OS is developed and published by **Owlsec LLC**, a limited liability company
formed in the State of New Mexico, United States.

| | |
|---|---|
| Legal entity | Owlsec LLC |
| Type | Domestic Limited Liability Company |
| Jurisdiction | New Mexico, USA |
| NM Entity ID | `0008142172` |
| Formed | 5 November 2026 |
| Status | Active |

You can verify this independently in the New Mexico Secretary of State's public
business registry: <https://www.sos.nm.gov> → Business Services → Business Search.
Search for `Owlsec` or for the entity ID above.

---

## ©️ License

Owl OS is free of charge for personal, educational and commercial use, including
professional penetration-testing work.

### What Owl OS is

Owl OS is a **distribution**: a curated collection of software assembled onto one
installable image. It is built on Debian GNU/Linux 12 ("bookworm"), and every
Debian package it ships is redistributed **unmodified**, at the exact version
published by the Debian project. Owlsec LLC has not patched or rebuilt a single
GPL- or LGPL-licensed package.

The Owl desktop appearance is configuration only — theme selection,
dconf/gsettings values, wallpapers, boot splash artwork and icon sets. No GPL
source code has been altered.

### Licensing of the parts

| Component | Licence |
|---|---|
| Debian base, Cinnamon desktop, and all bundled third-party software | Their own original licences (GPL, LGPL, MIT, BSD, Apache and others), **unchanged**. Licence texts ship inside the ISO at `/usr/share/doc/<package>/copyright`. |
| 191 OwlSec tools (60 Go, 131 Python) | **GPL-3.0** — full source published |
| 9 OwlSec tools (Python, Scapy-based) | **GPL-2.0** — full source published |
| Remaining OwlSec tools | **Being opened in batches** — distributed as pre-built executables for now; all of them will be open source on 1 January 2027 |
| Owl branding, artwork, documentation, and the compilation as a whole | © 2026 Owlsec LLC |

Each tool states its own licence in its own repository at
[github.com/owlsecx](https://github.com/owlsecx) and
[gitlab.com/owlsecx](https://gitlab.com/owlsecx).

### What you may do

Install Owl OS on as many machines as you like. Share the official, unmodified
ISO free of charge with its checksums intact. Use it commercially, including in
paid engagements.

### What you may not do

Sell Owl OS. Rebrand or modify the ISO and redistribute that copy as Owl OS.
Reverse-engineer Owlsec's components whose source is not yet published.

These restrictions apply to Owlsec's own work and to the compilation. They do not
limit any right you already hold under the licence of any individual third-party
package included in Owl OS.

### Source code for GPL and LGPL components

Every GPL- and LGPL-licensed package in Owl OS is an unmodified Debian package,
so its corresponding source code is publicly available at any time:

```bash
apt-get source <package>=<version>
```

Historical versions are kept in the Debian snapshot archive at
<https://snapshot.debian.org/>. If you would rather receive the source from us
directly, write to info@owlsec.org stating the release version and the package
name and version, and we will supply it.

### Transparency for the pre-built tools

Every OwlSec tool distributed as a pre-built binary publishes two files in its own repository:

- **`SBOM.cdx.json`** — a CycloneDX Software Bill of Materials listing the
  binary's SHA-256, the bundled CPython version, and **every** bundled library
  with its exact version and licence. Feed it to Grype, Trivy or
  Dependency-Track and audit our dependencies for known CVEs yourself.
- **`THIRD-PARTY-NOTICES.md`** — the full licence text of every third-party
  component, extracted from the shipped binary.

You can therefore verify exactly what is inside a pre-built tool even before its source is published.

Use only on systems you own or have explicit written permission to test.
Full terms: [EULA.md](EULA.md).
