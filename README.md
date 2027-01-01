# 🦉 Owl OS

<p align="center">
  <img src="assets/owl-os-logo.png" alt="Owl OS logo" width="160"/>
</p>

<p align="center"><strong>Owl OS</strong> — a Debian-based cybersecurity OS available free of charge</p>

<p align="center">
  <img src="https://img.shields.io/badge/Price-Free-green?style=flat-square" alt="Free of charge"/>
  <img src="https://img.shields.io/badge/ISO%20tools-275%2B-blue?style=flat-square" alt="275+ original tools in Owl OS 1.0"/>
  <img src="https://img.shields.io/badge/OwlSec%20catalog-313-blue?style=flat-square" alt="313 open-source OwlSec tools"/>
  <img src="https://img.shields.io/badge/Website-owlsec.org-7b5ea7?style=flat-square" alt="owlsec.org"/>
  <img src="https://img.shields.io/badge/Base-Debian-a80000?style=flat-square" alt="Based on Debian"/>
</p>

---

## Why Owl OS

- **[OwlSec catalog](#tools):** 313 published open-source tools (302 GPL-3.0, 11 GPL-2.0; 63 Go, 250 Python); 275+ native tools ship in the Owl OS 1.0 ISO. The ISO also includes 100+ industry-standard tools.
- **Debian-based** — familiar apt workflow, stable base, easy to extend
- **Offensive + defensive + intelligence** — one toolkit for red, blue and intel work
- **Installation** — use the ISO or try the APT repository on a dedicated Debian or Ubuntu test machine. Keep it off production systems.

---

## Download

- **ISO:** [https://owlsec.org/downloads/owl.iso](https://owlsec.org/downloads/owl.iso)
- **Size:** `owl.iso` — 9,771,806,720 bytes (9.10 GiB / 9.77 GB)
- **Download page:** [https://owlsec.org/download](https://owlsec.org/download)
- **SHA256:** `c9c060920fedbcaa2151db4a383912bb3efe3d0a2d6446c2b58e34c615a531df`

```bash
# Verify the ISO (should print: owl.iso: OK)
echo "c9c060920fedbcaa2151db4a383912bb3efe3d0a2d6446c2b58e34c615a531df  owl.iso" | sha256sum -c -
```

---

## Verify your download

Every Owl OS release is signed with the **Owl OS Repository key** — the same key
that signs the apt repository, so importing it once covers both.

| | |
|---|---|
| File | `owl.iso` (Owl OS 1.0 "Athena") |
| Size | 9,771,806,720 bytes (9.10 GiB) |
| SHA256 | `c9c060920fedbcaa2151db4a383912bb3efe3d0a2d6446c2b58e34c615a531df` |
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
swap, logs, updates and working space. A live USB needs only the 9.10 GiB image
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

Owl OS boots with Secure Boot enabled via the Microsoft-signed shim and Debian-signed GRUB/kernel.
If the USB does not appear, check your firmware boot order or UEFI/Secure Boot settings.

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

## Install tools on a Debian or Ubuntu test machine

> **Do not add this repository to a production system.** It is built for Owl OS
> and for test machines. See [TRUST.md](TRUST.md), section 8.

```bash
curl -fsSL https://owlsec.org/repo/owl-os-archive-keyring.gpg | sudo tee /usr/share/keyrings/owl-os-archive-keyring.gpg >/dev/null
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/owl-os-archive-keyring.gpg] https://owlsec.org/repo/ owl-os main" | sudo tee /etc/apt/sources.list.d/owl-os.list
sudo apt update && sudo apt install owl-system
```

---

## Tools
The following categories list all 313 published open-source tools (302 GPL-3.0, 11 GPL-2.0; 63 Go, 250 Python); 275+ native tools ship in the Owl OS 1.0 ISO.

### Recon/Scanning (5)

| Tool | Description |
| --- | --- |
| [OApkscan](https://github.com/owlsecx/OApkscan) | APK / IPA / AAB static analysis engine: permissions, secrets, malware indicators, obfuscation and certificates. |
| [OAttack](https://github.com/owlsecx/OAttack) | Offensive pentest toolkit: recon, web vulnerability checks, password audit, web fingerprinting and SSL/TLS inspection. |
| [OBinScope](https://github.com/owlsecx/OBinScope) | Static executable triage analyzer for ELF, PE and Mach-O: structure, entropy, strings and IOCs, hardening and packer flags. |
| [OGet](https://github.com/owlsecx/OGet) | Secure multi-file downloader with dry-run by default, resume, proxy, rate limiting, integrity reports and optional encryption. |
| [OIKEScan](https://github.com/owlsecx/OIKEScan) | IKE/IPsec VPN scanner and analyzer — proposals, Aggressive Mode, weak transforms. |

### Web (29)

| Tool | Description |
| --- | --- |
| [OApiScan](https://github.com/owlsecx/OApiScan) | OApiScan: REST/GraphQL API security auditor (OpenAPI, OWASP API Top 10). |
| [OBalancer](https://github.com/owlsecx/OBalancer) | Load Balancing & Infrastructure Detector: Detect DNS LB, HTTP LB, CDN, WAF, TLS, GeoIP. |
| [OBlast](https://github.com/owlsecx/OBlast) | Detects and confirms OS command injection through GET, POST and header vectors, with echo-marker output extraction and time-based blind detection. |
| [OBreak](https://github.com/owlsecx/OBreak) | HTTP login-form credential tester with GET/POST/JSON support and success/failure detection. |
| [OBurrow](https://github.com/owlsecx/OBurrow) | Interactive Local File Inclusion (LFI) hunter: path traversal, evasion encodings and PHP wrappers, threaded scanning with diff mode, and TXT/JSON/HTML reports. |
| [OCockpitX](https://github.com/owlsecx/OCockpitX) | Cockpit web console configuration auditor: TLS, auth, PAM, origins and exposure checks with SARIF output. |
| [OCookieX](https://github.com/owlsecx/OCookieX) | Cookie security analyzer and session auditor: flags, scope, SameSite, JWT inspection and fixes. |
| [ODirHunt](https://github.com/owlsecx/ODirHunt) | Multi-threaded web crawler: endpoint discovery, sitemap/robots parsing, header and technology fingerprinting, and form detection. |
| [ODive](https://github.com/owlsecx/ODive) | Deep LFI, RFI and path-traversal detection with built-in paths, PHP wrappers, log poisoning and confidence scoring. |
| [OFuzzX](https://github.com/owlsecx/OFuzzX) | HTTP parameter and path fuzzer with mutations, scoring and interesting-hit filtering. |
| [OGuacX](https://github.com/owlsecx/OGuacX) | Offline Apache Guacamole gateway configuration auditor: properties, user mappings, guacd and reverse proxy. |
| [OHaproxyX](https://github.com/owlsecx/OHaproxyX) | Offline HAProxy load-balancer configuration auditor: stats page, runtime socket, TLS and backend verification. |
| [OHeaders](https://github.com/owlsecx/OHeaders) | HTTP security headers auditor with CSP analysis and remediation. |
| [OHttpdX](https://github.com/owlsecx/OHttpdX) | Web server configuration auditor for Apache, Nginx and Caddy. |
| [OJwtX](https://github.com/owlsecx/OJwtX) | JWT/JWS/JWE security auditor with decode, verify and weakness checks. |
| [OLiteSpeedX](https://github.com/owlsecx/OLiteSpeedX) | Offline OpenLiteSpeed / LiteSpeed configuration auditor: listeners, TLS, WebAdmin, PHP/LSAPI and suEXEC. |
| [OMatrixX](https://github.com/owlsecx/OMatrixX) | Offline Matrix Synapse homeserver configuration auditor, including workers, reverse proxies and coturn. |
| [ONextcloudX](https://github.com/owlsecx/ONextcloudX) | Nextcloud / ownCloud configuration hardening auditor for exposure, secrets and weak settings. |
| [OPassForce](https://github.com/owlsecx/OPassForce) | Auth-flow audit, rate-limit / WAF detection, CSRF analysis, cookie inspection, response heuristics. |
| [OPhpIni](https://github.com/owlsecx/OPhpIni) | Offline PHP runtime configuration auditor for php.ini, conf.d, PHP-FPM pools, .user.ini and .htaccess. |
| [OSerial](https://github.com/owlsecx/OSerial) | Offline insecure-deserialization auditor for serialized blobs and source trees across Java, Python, PHP and .NET. |
| [OSpiderX](https://github.com/owlsecx/OSpiderX) | BFS web crawling, JS rendering, link extraction, sitemap generation, login support, URL probing. |
| [OSQL](https://github.com/owlsecx/OSQL) | SQL injection scanner for authorized testing: GET/POST, headers, error-based, boolean-blind and time-based. |
| [OSquidX](https://github.com/owlsecx/OSquidX) | Offline Squid proxy configuration hardening auditor for forward and reverse deployments. |
| [OTomcatX](https://github.com/owlsecx/OTomcatX) | Offline Apache Tomcat configuration auditor: shutdown port, AJP/Ghostcat, connectors, realms and manager apps. |
| [OTraefikX](https://github.com/owlsecx/OTraefikX) | Offline Traefik v2/v3 configuration auditor for static, dynamic and Docker-label configs. |
| [OWeb](https://github.com/owlsecx/OWeb) | Web reconnaissance and security analysis suite: headers, SSL/TLS, technologies, cookies, ports and DNS with a scored posture report. |
| [OWebShell](https://github.com/owlsecx/OWebShell) | Web shell and backdoor detector for PHP/ASP/JSP trees with signatures, heuristics and baselines. |
| [OWpConfX](https://github.com/owlsecx/OWpConfX) | Offline WordPress configuration auditor for wp-config.php, .htaccess and server rules. |

### Network (55)

| Tool | Description |
| --- | --- |
| [OAnonFtp](https://github.com/owlsecx/OAnonFtp) | Read-only auditor that checks FTP servers for anonymous account access. |
| [OARPX](https://github.com/owlsecx/OARPX) | ARP Spoof / MiTM + DNS Spoof Suite: ARP poisoning, DNS spoofing, recon, live monitor. |
| [OBandwidth](https://github.com/owlsecx/OBandwidth) | Bandwidth and throughput monitor: tracks per-interface traffic from /proc/net/dev with live graphs, grades link health and ranks top talkers. |
| [OBannerGrab](https://github.com/owlsecx/OBannerGrab) | Multi-threaded banner grabbing with active service probing, SSL/TLS fingerprinting, CVE hints, port-range parsing. |
| [OBGP](https://github.com/owlsecx/OBGP) | Offline BGP route and RPKI analyzer: flags hijacks, bogon prefixes, MOAS conflicts and suspicious AS paths in exported BGP tables. |
| [OBindX](https://github.com/owlsecx/OBindX) | Offline DNS server configuration auditor for BIND 9, PowerDNS, Unbound and Knot Resolver. |
| [OBruteSSH](https://github.com/owlsecx/OBruteSSH) | Professional multi-mode SSH security audit framework with adaptive threading, smart rate-limiting, CIDR/range. |
| [OCANBus](https://github.com/owlsecx/OCANBus) | Defensive CAN bus analysis lab: decodes vehicle CAN captures with DBC files, profiles bus traffic and parses UDS/OBD-II diagnostics. |
| [OChisel](https://github.com/owlsecx/OChisel) | Craft, inspect, decode, replay and capture raw TCP / UDP / ICMP / ARP / IPv6 packets. Accurate checksum. |
| [OConns](https://github.com/owlsecx/OConns) | Socket and connection inspector: TCP/UDP sockets with owning processes, live monitor and exposure audit. |
| [OCraftX](https://github.com/owlsecx/OCraftX) | Build, inspect, decode, and send raw network frames ARP / ICMP / TCP / UDP / Custom — with live capture, hex. |
| [ODhcpX](https://github.com/owlsecx/ODhcpX) | Offline DHCP and IPv6-RA server config auditor for ISC dhcpd, Kea, dnsmasq and radvd, with hardened templates and SARIF. |
| [ODNSHunt](https://github.com/owlsecx/ODNSHunt) | ODNSHunt — Fast DNS Subdomain Enumerator for authorized security testing. |
| [ODNSHuntX](https://github.com/owlsecx/ODNSHuntX) | Multi-threaded subdomain enumeration, DNSSEC validation, wildcard detection, DNS record analysis, zone transfer. |
| [ODNSSEC](https://github.com/owlsecx/ODNSSEC) | Offline DNSSEC chain validator — trust anchors, RRSIG/DNSKEY/DS verification, chain view and graded reports. |
| [ODNSTunnel](https://github.com/owlsecx/ODNSTunnel) | Offline DNS tunnel detector — query features, entropy/length signals, ATT&CK mapping and graded reports. |
| [ODovecotX](https://github.com/owlsecx/ODovecotX) | Dovecot IMAP/POP3 configuration auditor: auth, passdb/userdb, SQL/LDAP, TLS, listeners, Sieve, SARIF. |
| [OEcho](https://github.com/owlsecx/OEcho) | Multi-threaded ICMP ping sweep across IP ranges or CIDRs. Detects live hosts, measures latency, resolves hostnames. |
| [OExfilSim](https://github.com/owlsecx/OExfilSim) | Offline exfiltration channel detector and simulator — pcap/Zeek flows, DNS/ICMP/cloud/chunking signals and graded reports. |
| [OFlow](https://github.com/owlsecx/OFlow) | Network flow and connection session analyzer from /proc, ss or netstat dumps. |
| [OFtpdX](https://github.com/owlsecx/OFtpdX) | FTP server configuration hardening auditor for vsftpd, ProFTPD and Pure-FTPd with SARIF. |
| [OGeoIP](https://github.com/owlsecx/OGeoIP) | Offline GeoIP/MMDB lookup — ASN, scope and graded reports without network. |
| [OICMPTunnel](https://github.com/owlsecx/OICMPTunnel) | Offline ICMP/ICMPv6 covert-channel detector (entropy, echo asymmetry, beacon timing). |
| [OICS](https://github.com/owlsecx/OICS) | ICS / SCADA / OT offline security auditor with protocol intelligence, packet decoding and inventory audit. |
| [OKeepaliveX](https://github.com/owlsecx/OKeepaliveX) | Offline keepalived (VRRP / LVS) configuration auditor: VRRP auth, unicast peers, scripts and LVS settings. |
| [OLatency](https://github.com/owlsecx/OLatency) | TCP, HTTP and DNS latency and jitter monitor with percentiles, target ranking and SLA gating. |
| [OMailSec](https://github.com/owlsecx/OMailSec) | Email-domain authentication auditor for SPF, DKIM, DMARC, MTA-STS, TLS-RPT, DANE and BIMI. |
| [OMqttX](https://github.com/owlsecx/OMqttX) | IoT MQTT broker configuration auditor for Mosquitto, EMQX, HiveMQ and more. |
| [ONetwatch](https://github.com/owlsecx/ONetwatch) | Network MITM, ARP and packet sentinel for live LAN monitoring on Owl OS. |
| [ONfsAudit](https://github.com/owlsecx/ONfsAudit) | Offline NFS export configuration auditor. |
| [ONode](https://github.com/owlsecx/ONode) | Network diagnostic suite: DNS, IP, port scan, Whois, ping, traceroute, SSL/TLS, GeoIP, HTTP headers and CIDR. |
| [OPdnsX](https://github.com/owlsecx/OPdnsX) | PowerDNS configuration hardening auditor. |
| [OPoison](https://github.com/owlsecx/OPoison) | ARP spoof and MITM detection engine for monitoring, scanning, alerting and forensics. |
| [OPortX](https://github.com/owlsecx/OPortX) | Threaded TCP port scanner with host discovery, banner grabbing and TXT/JSON/CSV export. |
| [OProxy](https://github.com/owlsecx/OProxy) | Proxy intelligence framework for checking anonymity, GeoIP, speed and bulk proxy validation. |
| [Orbit](https://github.com/owlsecx/Orbit) | TUI network reconnaissance toolkit: IPv4 ARP scan, IPv6 NDP discovery, vendor lookup and port scan. |
| [ORelay](https://github.com/owlsecx/ORelay) | Bidirectional TCP bridge, port forwarding, traffic inspection, multi-client relay, packet capture, protocol analysis. |
| [ORouteX](https://github.com/owlsecx/ORouteX) | Routing-protocol security testing suite: CDP, HSRP, IGRP, OSPF and RIP modules plus ARP spoofing and scanning, dry-run by default. |
| [OSmtpX](https://github.com/owlsecx/OSmtpX) | Offline SMTP / MTA configuration auditor for Postfix, Exim, OpenSMTPD and Sendmail. |
| [OSniffer](https://github.com/owlsecx/OSniffer) | Defensive network monitor for DNS/HTTP/TLS/SSH and scan detection with GeoIP reports. |
| [OSnmp](https://github.com/owlsecx/OSnmp) | Ultra-fast parallel SNMP scanning, community brute-force, OID walk, system enumeration. |
| [OSnmpdX](https://github.com/owlsecx/OSnmpdX) | Offline Net-SNMP agent configuration auditor: communities, SNMPv3 users, VACM views and extend scripts. |
| [OSpecter](https://github.com/owlsecx/OSpecter) | Multi-mode port scanning, service fingerprinting, OS detection, CVE hints, scripted probes, network sweep. |
| [OStamp](https://github.com/owlsecx/OStamp) | Service fingerprinting suite: port scanning, banner grabbing, TLS intelligence and OS fingerprinting. |
| [OSurge](https://github.com/owlsecx/OSurge) | ICMP / TCP / UDP crafting, traceroute, latency measurement, firewall rule validation. |
| [OSweep](https://github.com/owlsecx/OSweep) | Network host discovery and inventory toolkit that tracks which hosts are alive and what changed between sweeps. |
| [OTelProbe](https://github.com/owlsecx/OTelProbe) | Telnet security audit suite for credential checks, banner grab and CVE probing. |
| [OTftpX](https://github.com/owlsecx/OTftpX) | Offline TFTP and PXE network-boot server configuration auditor. |
| [OTraceX](https://github.com/owlsecx/OTraceX) | Advanced TCP Path Tracer: TCP session-based traceroute through firewalls. |
| [OTrack](https://github.com/owlsecx/OTrack) | Advanced network reconnaissance and diagnostics for systems you own or are authorized to test. |
| [OUnboundX](https://github.com/owlsecx/OUnboundX) | Offline Unbound DNS resolver hardening auditor: access control, DNSSEC, cache hardening and remote control. |
| [OVector](https://github.com/owlsecx/OVector) | Host discovery, DNS recon, NDP analysis, traffic analysis, exploit testing, address utilities. |
| [OVendors](https://github.com/owlsecx/OVendors) | ARP Analysis & MAC Fingerprinting: ARP scan, vendor lookup, conflict detection. |
| [OVoipX](https://github.com/owlsecx/OVoipX) | Offline VoIP server configuration auditor for Asterisk and FreeSWITCH. |
| [OZone](https://github.com/owlsecx/OZone) | DNS records, zone transfer, subdomain brute force, wildcard detection, takeover check, DNSSEC, reverse DNS, open. |

### Active Directory (16)

| Tool | Description |
| --- | --- |
| [OAD](https://github.com/owlsecx/OAD) | Offline Active Directory auditor for BloodHound, LDIF and CSV exports. |
| [OAuthX](https://github.com/owlsecx/OAuthX) | Offline OAuth 2.0 / OpenID Connect configuration auditor for server metadata, clients, redirect URIs and token flows. |
| [OBloodMap](https://github.com/owlsecx/OBloodMap) | Offline Active Directory attack-path mapper: finds the shortest paths to Domain Admin in BloodHound exports and the choke points that break the most paths. |
| [OIpaX](https://github.com/owlsecx/OIpaX) | Offline FreeIPA / Red Hat IdM server configuration auditor: HBAC, sudo, 389-ds, Dogtag CA and secret permissions. |
| [OKerberang](https://github.com/owlsecx/OKerberang) | Offline Kerberoast and AS-REP roast analyser: classifies krb5tgs/krb5asrep material by encryption type and maps the matching hashcat modes. |
| [OKeycloakX](https://github.com/owlsecx/OKeycloakX) | Offline Keycloak auditor for realm exports and server configuration. |
| [OLateral](https://github.com/owlsecx/OLateral) | Lateral-movement mapper: finds SMB, WMI, WinRM, SSH and Pass-the-Hash markers in logs and exports the reachability graph with ATT&CK mapping. |
| [OLDAPEnum](https://github.com/owlsecx/OLDAPEnum) | Offline LDAP/Active Directory enumerator: decodes userAccountControl and finds kerberoastable, AS-REP-roastable and privileged accounts. |
| [OLdapX](https://github.com/owlsecx/OLdapX) | Offline LDAP / directory-service configuration auditor for OpenLDAP, 389-ds, FreeIPA and ApacheDS. |
| [OPamAudit](https://github.com/owlsecx/OPamAudit) | Offline Linux PAM configuration auditor. |
| [ORadiusX](https://github.com/owlsecx/ORadiusX) | Offline AAA / RADIUS Server Configuration Auditor covering FreeRADIUS 2.x / 3.x │ radiusd │ raddb trees; Clients │. |
| [OSaml](https://github.com/owlsecx/OSaml) | Offline SAML, SSO and OIDC configuration auditor for metadata, assertions and client documents. |
| [OSmbScan](https://github.com/owlsecx/OSmbScan) | SMB / NetBIOS exposure scanner: discovers file-sharing hosts and reports their security posture. |
| [OSssdX](https://github.com/owlsecx/OSssdX) | Offline auditor for the Linux identity-client stack: SSSD, NSS, Kerberos and realmd. |
| [OSudoAudit](https://github.com/owlsecx/OSudoAudit) | Offline sudoers policy auditor with 60+ checks for aliases, Runas specs, tags and includes. |
| [Overlord](https://github.com/owlsecx/Overlord) | SMB enumeration framework with risk scoring, MITRE mapping and SIEM output. |

### Cloud/Containers (28)

| Tool | Description |
| --- | --- |
| [OAnsibleX](https://github.com/owlsecx/OAnsibleX) | OAnsibleX: offline Ansible playbook/role/inventory security linter. |
| [OArgoX](https://github.com/owlsecx/OArgoX) | Offline security auditor for Argo CD and Flux CD GitOps manifests: secrets, unpinned revisions, RBAC and source trust. |
| [OCephX](https://github.com/owlsecx/OCephX) | Offline Ceph storage-cluster configuration auditor: cephx auth, msgr2 encryption, keyrings and RGW exposure. |
| [OCiPipe](https://github.com/owlsecx/OCiPipe) | Offline CI/CD pipeline security linter for GitHub Actions, GitLab CI, Bitbucket, Azure Pipelines and Drone, with SARIF output. |
| [OCloudCfg](https://github.com/owlsecx/OCloudCfg) | Cloud IaC and config security auditor for Terraform, Kubernetes, CloudFormation and more, with SARIF output. |
| [OConsulX](https://github.com/owlsecx/OConsulX) | Consul, etcd and Nomad configuration auditor for ACLs, TLS, encryption and exposure. |
| [OContainer](https://github.com/owlsecx/OContainer) | Docker / OCI container security auditor: daemon, Dockerfile, Compose, images, containers and secrets, CIS-mapped. |
| [OContainerEsc](https://github.com/owlsecx/OContainerEsc) | Defensive container escape auditor for Docker/Podman inspect output, Kubernetes pod specs and the current container. |
| [ODockerFile](https://github.com/owlsecx/ODockerFile) | Dockerfile and Compose security linter with CIS-style rules and SARIF. |
| [OEtcdX](https://github.com/owlsecx/OEtcdX) | etcd key-value store configuration auditor for TLS, auth, encryption and exposure with SARIF. |
| [OGiteaX](https://github.com/owlsecx/OGiteaX) | Gitea / Forgejo configuration security auditor — app.ini, GITEA__/FORGEJO__ env, systemd & docker-compose, act_runner, built-in SSH and fronting NGINX; 105 rules with CWE/ATT&CK and TXT/MD/JSON/CSV/SARIF reports. |
| [OGitlabX](https://github.com/owlsecx/OGitlabX) | Offline GitLab self-managed / Omnibus configuration auditor: sign-up, 2FA, TLS, tokens, CI runners and registry exposure. |
| [OGitSec](https://github.com/owlsecx/OGitSec) | Git repository secret and history auditor: working tree and full commit history, entropy and rule-based detection. |
| [OGitSrv](https://github.com/owlsecx/OGitSrv) | Self-hosted Git server auditor for Gitea, GitLab, Gitolite and more. |
| [OGlusterX](https://github.com/owlsecx/OGlusterX) | Offline GlusterFS configuration hardening auditor for volumes, glusterd and geo-replication. |
| [OHarborX](https://github.com/owlsecx/OHarborX) | Harbor container registry configuration auditor for TLS, secrets and exposure. |
| [OImageScan](https://github.com/owlsecx/OImageScan) | Offline container image / layer inspector for docker save and OCI tars. |
| [OJenkinsX](https://github.com/owlsecx/OJenkinsX) | Offline Jenkins controller hardening auditor: credentials, users, jobs, script approvals, plugin CVEs and JCasC. |
| [OJupyterX](https://github.com/owlsecx/OJupyterX) | Jupyter Notebook/Lab/Hub configuration auditor for exposure and secrets. |
| [OK8sRbac](https://github.com/owlsecx/OK8sRbac) | Offline Kubernetes RBAC analyzer that flags risky roles and traces privilege-escalation paths. |
| [OLibvirtX](https://github.com/owlsecx/OLibvirtX) | Offline KVM / QEMU / libvirt hypervisor configuration auditor covering domain XML, sVirt, pools and secrets. |
| [OMinioX](https://github.com/owlsecx/OMinioX) | Offline MinIO / Ceph RGW configuration and S3 bucket-policy auditor. |
| [ONexusX](https://github.com/owlsecx/ONexusX) | Sonatype Nexus Repository Manager configuration auditor. |
| [ONomadX](https://github.com/owlsecx/ONomadX) | HashiCorp Nomad security auditor for TLS, ACLs and secrets. |
| [OPuppetX](https://github.com/owlsecx/OPuppetX) | Puppet configuration-hardening auditor. |
| [ORegTrust](https://github.com/owlsecx/ORegTrust) | Offline container image trust auditor for Podman, Buildah, Skopeo, CRI-O, containerd and Docker. |
| [OSaltX](https://github.com/owlsecx/OSaltX) | Offline SaltStack configuration hardening auditor for master, minion, salt-api, pillar and state files. |
| [OStackX](https://github.com/owlsecx/OStackX) | Offline OpenStack configuration security auditor for Keystone, Nova, Neutron, Glance, Cinder and Horizon. |

### Forensics (44)

| Tool | Description |
| --- | --- |
| [OAmcache](https://github.com/owlsecx/OAmcache) | Offline Windows Amcache and registry-hive forensics: execution timelines, IOC matching, and app and driver lists. |
| [OBeacon](https://github.com/owlsecx/OBeacon) | C2 beacon hunter: finds hosts calling home on a timer by scoring connection regularity in logs or live sockets. |
| [OBinwalk](https://github.com/owlsecx/OBinwalk) | Binary forensic analyzer: magic signatures, entropy, PE/ELF/Mach-O parsing, IOC extraction and polyglot detection. |
| [OBiopsy](https://github.com/owlsecx/OBiopsy) | Advanced Digital Forensics & Intelligence Suite. |
| [OByteForge](https://github.com/owlsecx/OByteForge) | Byte-level binary workbench: hex viewer, file-type identification, entropy statistics, string and IOC extraction, binary diff, patching and carving. |
| [OC2](https://github.com/owlsecx/OC2) | Defensive C2 framework detector: scans files, scripts and configs for Cobalt Strike, Sliver, Mythic and other C2 indicators and decodes obfuscated blobs. |
| [OCarve](https://github.com/owlsecx/OCarve) | Signature-based file carving suite for disk images, memory dumps, network captures and raw binaries. |
| [OCarveX](https://github.com/owlsecx/OCarveX) | File carving from binary streams — extract embedded files by magic signature, reconstruct fragmented data, generate. |
| [OCloud](https://github.com/owlsecx/OCloud) | Cloud evidence collector for Google Takeout, iCloud, WhatsApp and photo exports. |
| [OCtopus](https://github.com/owlsecx/OCtopus) | Tactical Traffic Dissector & Credential Hunter covering Version : 1.0. |
| [ODeep](https://github.com/owlsecx/ODeep) | Digital forensics suite for carving, entropy, steganography, memory and timeline analysis. |
| [ODisasm](https://github.com/owlsecx/ODisasm) | Offline multi-arch disassembler — x86/x64/ARM/AArch64 decode, semantics, syscalls, ATT&CK mapping and graded reports. |
| [ODisk](https://github.com/owlsecx/ODisk) | ODisk — Advanced Low-Level Disk Forensic Suite for authorized security testing. |
| [ODropper](https://github.com/owlsecx/ODropper) | Offline stager/dropper static analyzer — decode layers, technique catalog, IOCs, Sigma drafts, ATT&CK mapping and graded reports. |
| [OExifX](https://github.com/owlsecx/OExifX) | Offline EXIF/metadata toolkit — read, scrub, compare and write JPEG/PNG/WebP/PDF/Office metadata with policy and graded reports. |
| [OHex](https://github.com/owlsecx/OHex) | Professional Hex Editor & Binary Forensics Toolkit covering Version : 1.1.0. |
| [OHive](https://github.com/owlsecx/OHive) | Offline Windows registry hive parser with persistence hunting and ATT&CK tags. |
| [OIdsCfg](https://github.com/owlsecx/OIdsCfg) | IDS/NSM/HIDS configuration auditor for Suricata, Snort, Zeek and Wazuh. |
| [OImplant](https://github.com/owlsecx/OImplant) | Offline implant config builder/analyzer with IOC extraction, detectability score, Sigma and YARA. |
| [OInbox](https://github.com/owlsecx/OInbox) | Phishing email header analyzer for SPF/DKIM/DMARC, hop path and spoofing risk. |
| [OLint](https://github.com/owlsecx/OLint) | Scan source code files for dangerous patterns, security vulnerabilities, and bad practices. |
| [OLogX](https://github.com/owlsecx/OLogX) | Security log analyzer / SIEM-lite: SSH, sudo and web parsers, brute-force and spray detection, IOCs, timeline and baseline diff. |
| [OMem](https://github.com/owlsecx/OMem) | Live memory forensics for Linux: dumps, process maps, strings and IOC scans. |
| [ONetX](https://github.com/owlsecx/ONetX) | Network forensic and traffic analysis toolkit with Geo-IP, process mapping and live connections. |
| [OPcap](https://github.com/owlsecx/OPcap) | Offline PCAP forensic analyzer. |
| [OPhish](https://github.com/owlsecx/OPhish) | Phishing and smishing detection engine for URLs, SMS, .eml emails and QR-code images. |
| [OPhishGuard](https://github.com/owlsecx/OPhishGuard) | Offline phishing email analyzer: Received chain, SPF/DKIM/DMARC, URLs and attachments. |
| [OProc](https://github.com/owlsecx/OProc) | Linux process behavioral and memory forensics analyzer: process trees, sockets, open files and memory strings. |
| [ORadar](https://github.com/owlsecx/ORadar) | Visualize RDP brute-force sources on an interactive map. |
| [ORaptor](https://github.com/owlsecx/ORaptor) | Disk image forensics: identify, partition, carve, hash, strings and report on RAW / E01 / VMDK / VDI / QCOW2 images. |
| [OReg](https://github.com/owlsecx/OReg) | Audit cron, systemd, init.d, rc.local, SSH, shell profiles, kernel modules, SUID/SGID, at jobs, XDG autostart. |
| [ORegHunt](https://github.com/owlsecx/ORegHunt) | Offline Windows registry hive parser and auditor with MITRE-mapped forensic findings. |
| [ORisk](https://github.com/owlsecx/ORisk) | USB Guardian that scans, monitors, whitelists and quarantines USB devices for forensics. |
| [ORule](https://github.com/owlsecx/ORule) | Firewall Rule Change Auditor: Forensics-grade firewall monitoring & diffing. |
| [OScorer](https://github.com/owlsecx/OScorer) | PowerShell Obfuscation Scorer: Risk scoring for PowerShell obfuscation techniques. |
| [OSight](https://github.com/owlsecx/OSight) | Query live endpoint data using SQL. Collect process, port, user, file, network, and system intelligence for purple. |
| [OSyscall](https://github.com/owlsecx/OSyscall) | Linux x86-64 syscall reference with a live /proc view of what processes are blocked in. |
| [OTele](https://github.com/owlsecx/OTele) | Authorized motion monitor for physical-security lab camera and motion detection. |
| [OTimeline](https://github.com/owlsecx/OTimeline) | Filesystem super-timeline builder: records MACB times to bodyfile format and flags timestomping and inconsistent timestamps. |
| [OUSBTrace](https://github.com/owlsecx/OUSBTrace) | Windows USB forensics from offline registry hives: USBSTOR, MountedDevices, Enum\USB, timeline and anomalies. |
| [OVerifyX](https://github.com/owlsecx/OVerifyX) | Cryptographic hash calculation & verification, multi-algorithm, batch mode, deep file analysis, tamper detection. |
| [OVolatile](https://github.com/owlsecx/OVolatile) | Advanced memory forensics suite built on Volatility 3 with 55+ plugins and TUI. |
| [OWarning](https://github.com/owlsecx/OWarning) | Credential Dumping Early Warning: File + Process + ptrace/TracerPid correlation. |
| [OYaraX](https://github.com/owlsecx/OYaraX) | YARA-style malware scanner with built-in rules, IOC hash/string matching and entropy checks. |

### Hardening/Defensive (63)

| Tool | Description |
| --- | --- |
| [OAMSIChk](https://github.com/owlsecx/OAMSIChk) | Defensive, offline AMSI/ETW evasion detector for scripts, with obfuscation scoring and Sigma rule output. |
| [OAnon](https://github.com/owlsecx/OAnon) | Privacy and anonymity control center for Tor routing, leak checks and identity management. |
| [OAppArmor](https://github.com/owlsecx/OAppArmor) | Offline, read-only AppArmor profile auditor with per-profile grades and TXT/MD/JSON/CSV/SARIF reports. |
| [OAppArmorGen](https://github.com/owlsecx/OAppArmorGen) | AppArmor profile generator and linter: builds profiles from seven templates or a binary's ELF needs and grades existing profiles for risky rules. |
| [OAttackIQ](https://github.com/owlsecx/OAttackIQ) | Breach and Attack Simulation (BAS) Tool covering A lightweight tool to safely test security controls and improve. |
| [OAttckNav](https://github.com/owlsecx/OAttckNav) | Offline MITRE ATT&CK navigator: search 706 techniques and 174 threat groups, build Navigator layers and grade detection coverage against a group's TTPs. |
| [OAuditd](https://github.com/owlsecx/OAuditd) | Offline Linux auditd rules and configuration auditor for hosts and mounted images. |
| [OBackup](https://github.com/owlsecx/OBackup) | Offline auditor for backup configuration and exposed backup artifacts across restic, borg, bacula, rclone and more. |
| [Oblivion](https://github.com/owlsecx/Oblivion) | Real-time ransomware shield using filesystem monitoring, entropy, burst analysis and quarantine. |
| [OBootX](https://github.com/owlsecx/OBootX) | Offline Linux boot-chain security auditor: GRUB2/systemd-boot, kernel command line, Secure Boot and initramfs. |
| [OCapAudit](https://github.com/owlsecx/OCapAudit) | Linux file capabilities and SetUID/SetGID auditor that maps the local privilege-escalation surface. |
| [OCaps](https://github.com/owlsecx/OCaps) | Linux capabilities auditor: decodes capability masks, audits process and file capabilities and finds risky setcap and SUID binaries. |
| [OCassandraX](https://github.com/owlsecx/OCassandraX) | Offline configuration auditor for Cassandra, ScyllaDB, CouchDB and Memcached. |
| [OChain](https://github.com/owlsecx/OChain) | Propagation path discovery, MITRE ATT&CK coverage, credential exposure, lateral movement indicators, network. |
| [OCronAudit](https://github.com/owlsecx/OCronAudit) | Linux scheduled-task and persistence auditor for cron, systemd timers, at jobs and other startup points, live or offline. |
| [OCupsX](https://github.com/owlsecx/OCupsX) | CUPS printing-service configuration auditor: cupsd, cups-files, printers and cups-browsed, CWE/ATT&CK mapped, SARIF. |
| [OCVSS](https://github.com/owlsecx/OCVSS) | Offline CVSS 3.1/4.0 calculator with MacroVector, explain, sensitivity and batch export. |
| [OCymulate](https://github.com/owlsecx/OCymulate) | Breach & Attack Simulation (BAS): Safe adversary simulation for detection testing. |
| [OElasticX](https://github.com/owlsecx/OElasticX) | Offline Elasticsearch / OpenSearch configuration auditor with CIS, CWE and ATT&CK references and SARIF output. |
| [OEnvScan](https://github.com/owlsecx/OEnvScan) | Offline .env and environment secret scanner — tokens, git exposure, permissions, drift and graded reports. |
| [OEPSS](https://github.com/owlsecx/OEPSS) | Offline EPSS exploit prioritizer — FIRST EPSS, CISA KEV, CVSS, SLA buckets, exposure history and graded reports. |
| [OEvade](https://github.com/owlsecx/OEvade) | Simulate evasion TECHNIQUE INDICATORS to validate EDR/XDR behavioural rules and blue-team detection. Distinct from. |
| [OFim](https://github.com/owlsecx/OFim) | Host file integrity monitor with HMAC-signed baselines, change rules and reports. |
| [OFirewall](https://github.com/owlsecx/OFirewall) | Offline firewall ruleset auditor for iptables, nftables and ufw, with shadowed-rule and exposure analysis. |
| [OFlatSnap](https://github.com/owlsecx/OFlatSnap) | Flatpak and Snap sandbox permission auditor with severity scoring and SARIF. |
| [OGrafanaX](https://github.com/owlsecx/OGrafanaX) | Offline configuration auditor for Grafana, Prometheus, Alertmanager and Loki. |
| [OGraylogX](https://github.com/owlsecx/OGraylogX) | Offline Graylog server configuration hardening auditor: secrets, TLS, inputs and pipelines. |
| [OHardn](https://github.com/owlsecx/OHardn) | Linux host hardening auditor for sysctl, users, sudo, filesystem and services. |
| [OHoneyToken](https://github.com/owlsecx/OHoneyToken) | Offline honeytoken / canary forge with deployable files, manifest and trigger correlation. |
| [OIcingaX](https://github.com/owlsecx/OIcingaX) | Monitoring configuration hardening auditor for Icinga, Nagios and NRPE. |
| [OKafkaX](https://github.com/owlsecx/OKafkaX) | Apache Kafka and ZooKeeper configuration auditor for TLS, ACLs and exposure. |
| [OLuksX](https://github.com/owlsecx/OLuksX) | Linux disk-encryption configuration auditor: LUKS1/LUKS2 headers, crypttab / fstab, clevis, TPM2 and FIDO2, ciphers and keyslots. |
| [OMemcacheX](https://github.com/owlsecx/OMemcacheX) | Offline Memcached and Varnish Cache hardening auditor: SASL, TLS, UDP amplification, admin CLI and VCL ACLs. |
| [OMongoX](https://github.com/owlsecx/OMongoX) | Offline MongoDB configuration auditor for auth, TLS and exposure. |
| [OMySqlX](https://github.com/owlsecx/OMySqlX) | MySQL / MariaDB configuration auditor. |
| [OPgX](https://github.com/owlsecx/OPgX) | Offline PostgreSQL configuration auditor. |
| [OPrivEsc](https://github.com/owlsecx/OPrivEsc) | Linux local privilege-escalation enumerator: SUID/SGID, sudo rights, writable paths, cron, timers and mounts. |
| [OPromX](https://github.com/owlsecx/OPromX) | Prometheus monitoring-stack configuration auditor. |
| [ORabbitX](https://github.com/owlsecx/ORabbitX) | Offline RabbitMQ configuration auditor for rabbitmq.conf, advanced.config, plugins and definitions exports. |
| [ORedisX](https://github.com/owlsecx/ORedisX) | Redis / Valkey / KeyDB configuration auditor. |
| [OSbom](https://github.com/owlsecx/OSbom) | SBOM generator (CycloneDX / SPDX) with offline vulnerability matching across many lockfile ecosystems. |
| [OSeccomp](https://github.com/owlsecx/OSeccomp) | Offline seccomp-bpf profile auditor for Docker/OCI, systemd, Firejail, LXC and syscall lists. |
| [OSeLinux](https://github.com/owlsecx/OSeLinux) | Offline SELinux configuration and policy posture auditor. |
| [OSharp](https://github.com/owlsecx/OSharp) | Purple Team Simulator: Safe adversary technique simulation (Linux). |
| [OShield](https://github.com/owlsecx/OShield) | Login behavior anomaly engine (UEBA) using temporal, geo, velocity and device signals. |
| [OSshAudit](https://github.com/owlsecx/OSshAudit) | Read-only SSH configuration and exposure auditor: sshd_config hardening, host keys and authorized_keys. |
| [OSupply](https://github.com/owlsecx/OSupply) | Offline software supply-chain risk auditor for npm and Python: dependency confusion, typosquatting and risky scripts. |
| [OSysctl](https://github.com/owlsecx/OSysctl) | Offline Linux kernel sysctl hardening auditor comparing live and persistent values. |
| [OSyslogX](https://github.com/owlsecx/OSyslogX) | Offline auditor for rsyslog, syslog-ng, systemd-journald and logrotate configurations. |
| [OSystemdX](https://github.com/owlsecx/OSystemdX) | Offline systemd service sandboxing and exposure scorer with drop-in aware unit analysis. |
| [OTarpit](https://github.com/owlsecx/OTarpit) | TCP tarpit designer: validates stall policies, simulates scanner engagement, analyses tarpit logs and generates deployment units, dry-run by default. |
| [OThreat](https://github.com/owlsecx/OThreat) | Malicious URL Intelligence Engine: URL reputation via VirusTotal + URLScan.io. |
| [OTokenX](https://github.com/owlsecx/OTokenX) | Offline Windows token and privilege analyser: maps dangerous privileges, integrity and impersonation levels from token dumps or whoami /priv output. |
| [OTorX](https://github.com/owlsecx/OTorX) | Tor privacy suite for circuit control, browser routing, identity and DNS leak testing. |
| [OTrap](https://github.com/owlsecx/OTrap) | Honeypot toolkit that emulates SSH, HTTP, FTP, Telnet, SMTP, MySQL, Redis, RDP and DNS to log attacker activity. |
| [OUACBypass](https://github.com/owlsecx/OUACBypass) | Offline UAC bypass technique catalog and configuration auditor — technique lookup, registry/policy export scanning, A+ to F grading with MITRE ATT&CK (T1548.002), and txt/md/json/csv/sarif reports. |
| [OUsbGuard](https://github.com/owlsecx/OUsbGuard) | Offline USBGuard policy and USB device-authorization auditor. |
| [OVarnishX](https://github.com/owlsecx/OVarnishX) | Offline Varnish Cache configuration auditor for VCL files and service arguments. |
| [OVigilant](https://github.com/owlsecx/OVigilant) | Advanced system monitoring and security audit tool for Debian Linux hosts. |
| [OVpnAudit](https://github.com/owlsecx/OVpnAudit) | Offline OpenVPN and WireGuard server configuration auditor: ciphers, TLS, keys and file permissions. |
| [OWardenX](https://github.com/owlsecx/OWardenX) | Offline Vaultwarden deployment hardening auditor for env files, Docker Compose, config and reverse proxy. |
| [OXrdpX](https://github.com/owlsecx/OXrdpX) | Offline xrdp / RDP server configuration auditor: encryption, authentication and session settings. |
| [OZabbixX](https://github.com/owlsecx/OZabbixX) | Offline Zabbix server, proxy and agent configuration auditor. |

### Wireless/BLE (13)

| Tool | Description |
| --- | --- |
| [OArmor](https://github.com/owlsecx/OArmor) | Craft and transmit ARP Request / Reply / Gratuitous / Probe frames. Network ARP sweep, OUI vendor lookup, hex. |
| [OBeaconFlood](https://github.com/owlsecx/OBeaconFlood) | Defensive Wi-Fi lab tool: detects beacon flooding and evil-twin SSID impersonation in 802.11 captures. |
| [OBLE](https://github.com/owlsecx/OBLE) | Read-only Bluetooth / BLE security auditor and risk grader for Linux hosts and nearby devices. |
| [OBLEScan](https://github.com/owlsecx/OBLEScan) | Defensive Bluetooth LE enumerator: parses BLE captures to list advertising devices and decode AD structures, company IDs and service UUIDs. |
| [OBTClassic](https://github.com/owlsecx/OBTClassic) | Defensive Bluetooth Classic (BR/EDR) recon analyzer: decodes discovery captures, Class-of-Device and EIR data and flags HID keystroke-injection risks. |
| [OChanHop](https://github.com/owlsecx/OChanHop) | Offline Wi-Fi channel planner and survey analyzer with interference scoring and regulatory / DFS compliance checks. |
| [ODeauth](https://github.com/owlsecx/ODeauth) | Offline 802.11 deauth/disassoc analyzer — radiotap, PMF posture, attack waves, sequence spoofing and graded reports. |
| [OEAPOL](https://github.com/owlsecx/OEAPOL) | Offline EAPOL/802.1X analyzer — 4-way handshakes, PMKID, EAP methods, weak-auth signals and graded reports. |
| [OGPSSpoofChk](https://github.com/owlsecx/OGPSSpoofChk) | Offline GPS spoofing checker — NMEA/802.11 capture signals, geo consistency and graded reports. |
| [OHandshake](https://github.com/owlsecx/OHandshake) | Offline WPA/WPA2 handshake analyzer with PMKID detection and hashcat -m 22000 export. |
| [OKarma](https://github.com/owlsecx/OKarma) | Offline evil-twin / KARMA analyzer with probe-leak (PNL) and client exposure scoring. |
| [OMac](https://github.com/owlsecx/OMac) | Professional MAC Address Management Suite covering Version : 1.0.0. |
| [OWifiAudit](https://github.com/owlsecx/OWifiAudit) | Wi-Fi security auditor that surveys nearby networks and grades encryption and configuration. |

### Crypto (34)

| Tool | Description |
| --- | --- |
| [OAlchemy](https://github.com/owlsecx/OAlchemy) | Identify unknown data, then hash, encode, convert and analyze it. |
| [OAnalyze](https://github.com/owlsecx/OAnalyze) | Professional cryptanalysis toolkit for frequency analysis and classical cipher attacks. |
| [OASN1](https://github.com/owlsecx/OASN1) | ASN.1/DER/BER/X.509 lab: decodes and lints DER structures, names OIDs and inspects certificates, keys and CSRs. |
| [OCertMonitor](https://github.com/owlsecx/OCertMonitor) | Certificate Transparency Monitor: Monitor CT logs for suspicious SSL/TLS certificates. |
| [OCertX](https://github.com/owlsecx/OCertX) | X.509 certificate inspector for TLS chains, expiry, fingerprints, OCSP and CSR analysis. |
| [OChecksum](https://github.com/owlsecx/OChecksum) | Bulk hashing and file-integrity lab: many algorithms, checksum manifests, compare, duplicates, HMAC and hash identification. |
| [OCipher](https://github.com/owlsecx/OCipher) | Classical cipher toolkit: Caesar, Vigenère, Playfair, Affine, Rail Fence, Bacon, XOR, brute force and auto-detect. |
| [OClassic](https://github.com/owlsecx/OClassic) | OClassic — Professional Classical Cipher Suite for authorized security testing. |
| [OConvertX](https://github.com/owlsecx/OConvertX) | Advanced Data Encoder / Decoder Suite: Multi-format encoding, decoding, analysis & crypto. |
| [OCrack](https://github.com/owlsecx/OCrack) | Professional hash and password cracker with dictionary, brute, mask and rule attacks. |
| [OCrypt](https://github.com/owlsecx/OCrypt) | Modern encryption utility with PBKDF2-SHA256 key stretching and secure local key storage. |
| [OCryptScan](https://github.com/owlsecx/OCryptScan) | Weak-cryptography source auditor: broken hashes, ciphers, modes, keys and TLS settings, graded with CI gates. |
| [OCryptSim](https://github.com/owlsecx/OCryptSim) | Safe, non-destructive ransomware chain emulation for EDR / XDR / SIEM detection testing and incident response drills. |
| [ODecipher](https://github.com/owlsecx/ODecipher) | Text Sleuth & Cryptanalysis Suite: Text analysis, pattern detection, cryptanalysis. |
| [ODiff](https://github.com/owlsecx/ODiff) | Compare hashes, keys, certs and binary files with byte-level diffs. |
| [OEncode](https://github.com/owlsecx/OEncode) | CTF encode / decode chain engine: auto-detect, recursive unwrap, Base58, Gzip+Base64 and XOR/Caesar brute force. |
| [OEntropy](https://github.com/owlsecx/OEntropy) | Measure randomness quality of files, text, byte streams, and cryptographic keys. |
| [OFIDO](https://github.com/owlsecx/OFIDO) | Offline FIDO2/WebAuthn attestation analyzer — packed/TPM/Apple/Android attestations, MDS checks and graded reports. |
| [OForge](https://github.com/owlsecx/OForge) | Generate targeted wordlists from mask patterns. Custom charsets, rule engine, stats preview, multi-mask batch. |
| [OGpgX](https://github.com/owlsecx/OGpgX) | Offline GnuPG / OpenPGP keyring and configuration auditor: weak algorithms, expiry and agent settings. |
| [OHashHunt](https://github.com/owlsecx/OHashHunt) | Offline hash identifier and wordlist cracker (MD4/MD5/SHA/NTLM, salted). |
| [OHashId](https://github.com/owlsecx/OHashId) | Hash identifier and offline cracker with wordlists and rules. |
| [OJA3](https://github.com/owlsecx/OJA3) | TLS fingerprinting lab: computes JA3, JA3S, JA4 and JA4S fingerprints from PCAPs, raw hellos or live servers and checks them against blocklists. |
| [OKDF](https://github.com/owlsecx/OKDF) | PBKDF2 and HKDF key-derivation playground: derive keys, verify pbkdf2_sha256 strings and benchmark safe iteration counts. |
| [OKey](https://github.com/owlsecx/OKey) | Derive cryptographic keys from passwords using PBKDF2, scrypt, bcrypt*, Argon2*. Password strength meter, salt. |
| [OLicense](https://github.com/owlsecx/OLicense) | License and SPDX scanner: identify licenses, validate expressions, scan trees, check compatibility and write NOTICES. |
| [OPad](https://github.com/owlsecx/OPad) | Generate cryptographically secure OTP keys, encrypt and decrypt text/files using Vernam XOR cipher, key entropy. |
| [OPass](https://github.com/owlsecx/OPass) | Cryptographically secure password generation with strength scoring, passphrases, history & export. |
| [OPolicy](https://github.com/owlsecx/OPolicy) | Password policy auditor and advisor for JSON, PAM, Windows GPO, AWS IAM and Keycloak policies. |
| [OSignal](https://github.com/owlsecx/OSignal) | RSA & ECDSA digital signatures, key management, certificate inspection, and signature audit. |
| [OStrength](https://github.com/owlsecx/OStrength) | Password strength analyzer: entropy and pattern scoring, leetspeak normalisation, common-password checks and crack-time estimates. |
| [OTLSScan](https://github.com/owlsecx/OTLSScan) | TLS/SSL configuration and certificate auditor: protocols, ciphers and X.509 chain analysis. |
| [OTOTP](https://github.com/owlsecx/OTOTP) | Offline TOTP and HOTP generator and validator: mint secrets, decode otpauth:// URIs and check codes. |
| [OVault](https://github.com/owlsecx/OVault) | Encrypted local password vault with full credential management and advanced security. |

### OSINT (11)

| Tool | Description |
| --- | --- |
| [OAlias](https://github.com/owlsecx/OAlias) | Generate highly realistic fake identities for authorised penetration testing, security awareness training, red team. |
| [ODigest](https://github.com/owlsecx/ODigest) | Deep text intelligence: entropy, readability, IOC extraction, language guess, YARA-like rules, zero-width stego and Base64 hunting. |
| [ODigger](https://github.com/owlsecx/ODigger) | Username reconnaissance across 100+ platforms. Social / Tech / Gaming / Dev / Forum / Creative. Live tracking. |
| [OEmailHarvest](https://github.com/owlsecx/OEmailHarvest) | Gather emails and subdomains via OSINT: crt.sh, HackerTarget, AlienVault OTX, BufferOver, ThreatCrowd, RapidDNS. |
| [OIndex](https://github.com/owlsecx/OIndex) | Build, organise and run Google dork queries. 100+ built-in templates across 14 categories. Interactive dork. |
| [OPassport](https://github.com/owlsecx/OPassport) | Advanced IP/Domain geolocation with multi-API fallback, WHOIS lookup, threat intelligence, DNS records, port scan. |
| [OSubStorm](https://github.com/owlsecx/OSubStorm) | Passive subdomain and DNS intelligence harvester: aggregates 11 OSINT sources such as crt.sh, AlienVault OTX and URLScan, resolves hosts and flags potential takeovers. |
| [OTaker](https://github.com/owlsecx/OTaker) | Subdomain asset visualizer: screenshots, HTML report, ASN, Wayback history and CVE hints. |
| [Ouser](https://github.com/owlsecx/Ouser) | OSINT Username Scanner: Multi-platform username presence detection. |
| [OWayback](https://github.com/owlsecx/OWayback) | Wayback Machine archive scanner for historical URL and subdomain recon. |
| [OWordlist](https://github.com/owlsecx/OWordlist) | Advanced OSINT-based wordlist generator for Debian Linux. |

### CTF (4)

| Tool | Description |
| --- | --- |
| [OBaseConv](https://github.com/owlsecx/OBaseConv) | Base converter and encoding lab: converts numbers between bases 2–62, encodes and decodes many codecs and auto-detects unknown encodings. |
| [OCSVLab](https://github.com/owlsecx/OCSVLab) | CSV / TSV data lab: schema, filter, sort, dedupe, statistics, group-by, data-quality reports and conversion. |
| [OCTF](https://github.com/owlsecx/OCTF) | CTF Swiss knife: encodings, hash ID, ROT and XOR brute force, magic bytes, JWT, Morse and classical cryptanalysis. |
| [OSteg](https://github.com/owlsecx/OSteg) | Steganography suite for hiding and recovering data in images, audio, documents and text. |

### Utilities (11)

| Tool | Description |
| --- | --- |
| [OChronyX](https://github.com/owlsecx/OChronyX) | Offline chrony / NTP time-sync configuration auditor for chronyd, ntpd, systemd-timesyncd and OpenNTPD, with SARIF output. |
| [OCronGen](https://github.com/owlsecx/OCronGen) | Cron builder, validator and explainer — parses 5/6-field and Quartz cron, shows next/previous runs in any timezone, audits crontabs for risky commands, grades schedules, and converts to systemd, Kubernetes, Actions, Jenkins and AWS. |
| [ODedupe](https://github.com/owlsecx/ODedupe) | Offline duplicate file hunter — content hashing, fuzzy groups, reclaim plans, hardlink/symlink/move and graded reports. |
| [OFileDiff](https://github.com/owlsecx/OFileDiff) | Offline file and directory diff — patience/semantic diffs, patches, binary compare and graded reports. |
| [OJSONForge](https://github.com/owlsecx/OJSONForge) | Offline JSON query, transform, validate, diff, flatten and schema tool. |
| [OMail](https://github.com/owlsecx/OMail) | Professional-grade authorised phishing simulation & security awareness testing platform. |
| [ONotes](https://github.com/owlsecx/ONotes) | Encrypted operator notebook for security work. |
| [OParse](https://github.com/owlsecx/OParse) | Format, validate, convert, diff, query (JMESPath) and schema-check JSON, XML, YAML, TOML and CSV. |
| [OReport](https://github.com/owlsecx/OReport) | Penetration-test report and findings generator with CWE tagging, CVSS 3.1 scoring and multi-format export. |
| [OSupport](https://github.com/owlsecx/OSupport) | Incident and system reporting tool for collecting diagnostics and support packages. |
| [OTreeMap](https://github.com/owlsecx/OTreeMap) | Read-only disk usage treemap analyzer — ASCII treemap, largest items, extension, age and permission breakdowns, prune suggestions, JSON snapshots with growth comparison, and txt/md/json/csv/sarif reports. |

---

## 🔓 Open Source — my progress

Each tool has its own public repository and licence. Of the 313 tools, 310
are multi-file projects and three are single Python files. Most tools also
have a prebuilt binary on their GitHub release page.

| Language | GPL-3.0 | GPL-2.0 | Total |
| --- | ---: | ---: | ---: |
| Go | 63 | 0 | 63 |
| Python | 239 | 11 | 250 |
| **Total** | **302** | **11** | **313** |

The 11 GPL-2.0 tools use Scapy. These licences cover the individual tools.
The [Owl OS EULA](EULA.md) covers the distribution as a whole.

### Go (63)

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
| [OCronGen](https://github.com/owlsecx/OCronGen) | Cron builder, validator and explainer with next-run previews, crontab auditing and conversion to systemd, Kubernetes and more. |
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
| [OAttckNav](https://github.com/owlsecx/OAttckNav) | Offline MITRE ATT&CK navigator: search 706 techniques and 174 threat groups, build Navigator layers and grade detection coverage against a group's TTPs. |
| [OBandwidth](https://github.com/owlsecx/OBandwidth) | Bandwidth and throughput monitor: tracks per-interface traffic from /proc/net/dev with live graphs, grades link health and ranks top talkers. |
| [OJA3](https://github.com/owlsecx/OJA3) | TLS fingerprinting lab: computes JA3, JA3S, JA4 and JA4S fingerprints from PCAPs, raw hellos or live servers and checks them against blocklists. |

### Python (239)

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
| [ODigest](https://github.com/owlsecx/ODigest) | Deep text intelligence: entropy, readability, IOC extraction, language guess, YARA-like rules, zero-width stego and Base64 hunting |
| [ODigger](https://github.com/owlsecx/ODigger) | Username OSINT hunter across 100+ platforms with confidence scoring, batch and variation scans, proxy support and reports. |
| [ODisk](https://github.com/owlsecx/ODisk) | Read-only forensic disk suite: MBR/GPT, hashing, hex, entropy, strings, signature carving, cloning and filesystem identity. |
| [ODNSHunt](https://github.com/owlsecx/ODNSHunt) | Fast DNS subdomain enumerator with wildcard filtering, CT logs, zone transfer checks and takeover detection. |
| [ODNSHuntX](https://github.com/owlsecx/ODNSHuntX) | DNSSEC chain audit, CAA checks and advanced subdomain discovery. |
| [ODirHunt](https://github.com/owlsecx/ODirHunt) | Web inventory crawler: endpoints, JS hunting, secrets, parameter mining, WAF detection and an SSRF guard. |
| [ODive](https://github.com/owlsecx/ODive) | LFI / RFI / path traversal scanner with encodings, PHP wrappers, log poisoning and confidence scoring. |
| [OEcho](https://github.com/owlsecx/OEcho) | ICMP host discovery and ping sweep with TCP fallback, latency percentiles, traceroute and an offline self-test. |
| [OElasticX](https://github.com/owlsecx/OElasticX) | Offline Elasticsearch / OpenSearch configuration auditor with CIS, CWE and ATT&CK references and SARIF output. |
| [OEncode](https://github.com/owlsecx/OEncode) | CTF encode / decode chain engine: auto-detect, recursive unwrap, Base58, Gzip+Base64 and XOR/Caesar brute force |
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
| [OAttackIQ](https://github.com/owlsecx/OAttackIQ) | Breach and Attack Simulation (BAS) Tool covering A lightweight tool to safely test security controls and improve. |
| [OBackup](https://github.com/owlsecx/OBackup) | Offline auditor for backup configuration and exposed backup artifacts across restic, borg, bacula, rclone and more. |
| [OBalancer](https://github.com/owlsecx/OBalancer) | Load Balancing & Infrastructure Detector: Detect DNS LB, HTTP LB, CDN, WAF, TLS, GeoIP. |
| [OBannerGrab](https://github.com/owlsecx/OBannerGrab) | Multi-threaded banner grabbing with active service probing, SSL/TLS fingerprinting, CVE hints, port-range parsing. |
| [OBruteSSH](https://github.com/owlsecx/OBruteSSH) | Professional multi-mode SSH security audit framework with adaptive threading, smart rate-limiting, CIDR/range. |
| [OConvertX](https://github.com/owlsecx/OConvertX) | Advanced Data Encoder / Decoder Suite: Multi-format encoding, decoding, analysis & crypto. |
| [OCraftX](https://github.com/owlsecx/OCraftX) | Build, inspect, decode, and send raw network frames ARP / ICMP / TCP / UDP / Custom — with live capture, hex. |
| [OCronAudit](https://github.com/owlsecx/OCronAudit) | Linux scheduled-task and persistence auditor for cron, systemd timers, at jobs and other startup points, live or offline. |
| [OCrypt](https://github.com/owlsecx/OCrypt) | Modern encryption utility with PBKDF2-SHA256 key stretching and secure local key storage. |
| [OCryptSim](https://github.com/owlsecx/OCryptSim) | Safe, non-destructive ransomware chain emulation for EDR / XDR / SIEM detection testing and incident response drills. |
| [OEntropy](https://github.com/owlsecx/OEntropy) | Measure randomness quality of files, text, byte streams, and cryptographic keys. |
| [OFirewall](https://github.com/owlsecx/OFirewall) | Offline firewall ruleset auditor for iptables, nftables and ufw, with shadowed-rule and exposure analysis. |
| [OGlusterX](https://github.com/owlsecx/OGlusterX) | Offline GlusterFS configuration hardening auditor for volumes, glusterd and geo-replication. |
| [OGpgX](https://github.com/owlsecx/OGpgX) | Offline GnuPG / OpenPGP keyring and configuration auditor: weak algorithms, expiry and agent settings. |
| [OGrafanaX](https://github.com/owlsecx/OGrafanaX) | Offline configuration auditor for Grafana, Prometheus, Alertmanager and Loki. |
| [OGraylogX](https://github.com/owlsecx/OGraylogX) | Offline Graylog server configuration hardening auditor: secrets, TLS, inputs and pipelines. |
| [OGuacX](https://github.com/owlsecx/OGuacX) | Offline Apache Guacamole gateway configuration auditor: properties, user mappings, guacd and reverse proxy. |
| [OHaproxyX](https://github.com/owlsecx/OHaproxyX) | Offline HAProxy load-balancer configuration auditor: stats page, runtime socket, TLS and backend verification. |
| [OK8sRbac](https://github.com/owlsecx/OK8sRbac) | Offline Kubernetes RBAC analyzer that flags risky roles and traces privilege-escalation paths. |
| [OKeepaliveX](https://github.com/owlsecx/OKeepaliveX) | Offline keepalived (VRRP / LVS) configuration auditor: VRRP auth, unicast peers, scripts and LVS settings. |
| [OKeycloakX](https://github.com/owlsecx/OKeycloakX) | Offline Keycloak auditor for realm exports and server configuration. |
| [OLiteSpeedX](https://github.com/owlsecx/OLiteSpeedX) | Offline OpenLiteSpeed / LiteSpeed configuration auditor: listeners, TLS, WebAdmin, PHP/LSAPI and suEXEC. |
| [OMac](https://github.com/owlsecx/OMac) | Professional MAC Address Management Suite covering Version : 1.0.0. |
| [OMail](https://github.com/owlsecx/OMail) | Professional-grade authorised phishing simulation & security awareness testing platform. |
| [OMailSec](https://github.com/owlsecx/OMailSec) | Email-domain authentication auditor for SPF, DKIM, DMARC, MTA-STS, TLS-RPT, DANE and BIMI. |
| [OMatrixX](https://github.com/owlsecx/OMatrixX) | Offline Matrix Synapse homeserver configuration auditor, including workers, reverse proxies and coturn. |
| [OMemcacheX](https://github.com/owlsecx/OMemcacheX) | Offline Memcached and Varnish Cache hardening auditor: SASL, TLS, UDP amplification, admin CLI and VCL ACLs. |
| [OMinioX](https://github.com/owlsecx/OMinioX) | Offline MinIO / Ceph RGW configuration and S3 bucket-policy auditor. |
| [ONetX](https://github.com/owlsecx/ONetX) | Network forensic and traffic analysis toolkit with Geo-IP, process mapping and live connections. |
| [OPassForce](https://github.com/owlsecx/OPassForce) | Auth-flow audit, rate-limit / WAF detection, CSRF analysis, cookie inspection, response heuristics. |
| [OPassport](https://github.com/owlsecx/OPassport) | Advanced IP/Domain geolocation with multi-API fallback, WHOIS lookup, threat intelligence, DNS records, port scan. |
| [OPhish](https://github.com/owlsecx/OPhish) | Phishing and smishing detection engine for URLs, SMS, .eml emails and QR-code images. |
| [OPhishGuard](https://github.com/owlsecx/OPhishGuard) | Offline phishing email analyzer: Received chain, SPF/DKIM/DMARC, URLs and attachments. |
| [OPhpIni](https://github.com/owlsecx/OPhpIni) | Offline PHP runtime configuration auditor for php.ini, conf.d, PHP-FPM pools, .user.ini and .htaccess. |
| [OPolicy](https://github.com/owlsecx/OPolicy) | Password policy auditor and advisor for JSON, PAM, Windows GPO, AWS IAM and Keycloak policies. |
| [OPortX](https://github.com/owlsecx/OPortX) | Threaded TCP port scanner with host discovery, banner grabbing and TXT/JSON/CSV export. |
| [OPrivEsc](https://github.com/owlsecx/OPrivEsc) | Linux local privilege-escalation enumerator: SUID/SGID, sudo rights, writable paths, cron, timers and mounts. |
| [OProc](https://github.com/owlsecx/OProc) | Linux process behavioral and memory forensics analyzer: process trees, sockets, open files and memory strings. |
| [ORabbitX](https://github.com/owlsecx/ORabbitX) | Offline RabbitMQ configuration auditor for rabbitmq.conf, advanced.config, plugins and definitions exports. |
| [ORadar](https://github.com/owlsecx/ORadar) | Visualize RDP brute-force sources on an interactive map. |
| [ORegHunt](https://github.com/owlsecx/ORegHunt) | Offline Windows registry hive parser and auditor with MITRE-mapped forensic findings. |
| [ORegTrust](https://github.com/owlsecx/ORegTrust) | Offline container image trust auditor for Podman, Buildah, Skopeo, CRI-O, containerd and Docker. |
| [ORelay](https://github.com/owlsecx/ORelay) | Bidirectional TCP bridge, port forwarding, traffic inspection, multi-client relay, packet capture, protocol analysis. |
| [OReport](https://github.com/owlsecx/OReport) | Penetration-test report and findings generator with CWE tagging, CVSS 3.1 scoring and multi-format export. |
| [ORule](https://github.com/owlsecx/ORule) | Firewall Rule Change Auditor: Forensics-grade firewall monitoring & diffing. |
| [OSaltX](https://github.com/owlsecx/OSaltX) | Offline SaltStack configuration hardening auditor for master, minion, salt-api, pillar and state files. |
| [OSaml](https://github.com/owlsecx/OSaml) | Offline SAML, SSO and OIDC configuration auditor for metadata, assertions and client documents. |
| [OSbom](https://github.com/owlsecx/OSbom) | SBOM generator (CycloneDX / SPDX) with offline vulnerability matching across many lockfile ecosystems. |
| [OScorer](https://github.com/owlsecx/OScorer) | PowerShell Obfuscation Scorer: Risk scoring for PowerShell obfuscation techniques. |
| [OSeccomp](https://github.com/owlsecx/OSeccomp) | Offline seccomp-bpf profile auditor for Docker/OCI, systemd, Firejail, LXC and syscall lists. |
| [OSeLinux](https://github.com/owlsecx/OSeLinux) | Offline SELinux configuration and policy posture auditor. |
| [OSerial](https://github.com/owlsecx/OSerial) | Offline insecure-deserialization auditor for serialized blobs and source trees across Java, Python, PHP and .NET. |
| [OSharp](https://github.com/owlsecx/OSharp) | Purple Team Simulator: Safe adversary technique simulation (Linux). |
| [OShield](https://github.com/owlsecx/OShield) | Login behavior anomaly engine (UEBA) using temporal, geo, velocity and device signals. |
| [OSight](https://github.com/owlsecx/OSight) | Query live endpoint data using SQL. Collect process, port, user, file, network, and system intelligence for purple. |
| [OSignal](https://github.com/owlsecx/OSignal) | RSA & ECDSA digital signatures, key management, certificate inspection, and signature audit. |
| [OSmbScan](https://github.com/owlsecx/OSmbScan) | SMB / NetBIOS exposure scanner: discovers file-sharing hosts and reports their security posture. |
| [OSmtpX](https://github.com/owlsecx/OSmtpX) | Offline SMTP / MTA configuration auditor for Postfix, Exim, OpenSMTPD and Sendmail. |
| [OSnmp](https://github.com/owlsecx/OSnmp) | Ultra-fast parallel SNMP scanning, community brute-force, OID walk, system enumeration. |
| [OSnmpdX](https://github.com/owlsecx/OSnmpdX) | Offline Net-SNMP agent configuration auditor: communities, SNMPv3 users, VACM views and extend scripts. |
| [OSpiderX](https://github.com/owlsecx/OSpiderX) | BFS web crawling, JS rendering, link extraction, sitemap generation, login support, URL probing. |
| [OSquidX](https://github.com/owlsecx/OSquidX) | Offline Squid proxy configuration hardening auditor for forward and reverse deployments. |
| [OSshAudit](https://github.com/owlsecx/OSshAudit) | Read-only SSH configuration and exposure auditor: sshd_config hardening, host keys and authorized_keys. |
| [OSssdX](https://github.com/owlsecx/OSssdX) | Offline auditor for the Linux identity-client stack: SSSD, NSS, Kerberos and realmd. |
| [OStackX](https://github.com/owlsecx/OStackX) | Offline OpenStack configuration security auditor for Keystone, Nova, Neutron, Glance, Cinder and Horizon. |
| [OStamp](https://github.com/owlsecx/OStamp) | Service fingerprinting suite: port scanning, banner grabbing, TLS intelligence and OS fingerprinting. |
| [OSteg](https://github.com/owlsecx/OSteg) | Steganography suite for hiding and recovering data in images, audio, documents and text. |
| [OStrength](https://github.com/owlsecx/OStrength) | Password strength analyzer: entropy and pattern scoring, leetspeak normalisation, common-password checks and crack-time estimates. |
| [OSubStorm](https://github.com/owlsecx/OSubStorm) | Passive subdomain and DNS intelligence harvester: aggregates 11 OSINT sources such as crt.sh, AlienVault OTX and URLScan, resolves hosts and flags potential takeovers. |
| [OSudoAudit](https://github.com/owlsecx/OSudoAudit) | Offline sudoers policy auditor with 60+ checks for aliases, Runas specs, tags and includes. |
| [OSupply](https://github.com/owlsecx/OSupply) | Offline software supply-chain risk auditor for npm and Python: dependency confusion, typosquatting and risky scripts. |
| [OSupport](https://github.com/owlsecx/OSupport) | Incident and system reporting tool for collecting diagnostics and support packages. |
| [OSweep](https://github.com/owlsecx/OSweep) | Network host discovery and inventory toolkit that tracks which hosts are alive and what changed between sweeps. |
| [OSysctl](https://github.com/owlsecx/OSysctl) | Offline Linux kernel sysctl hardening auditor comparing live and persistent values. |
| [OSyslogX](https://github.com/owlsecx/OSyslogX) | Offline auditor for rsyslog, syslog-ng, systemd-journald and logrotate configurations. |
| [OSystemdX](https://github.com/owlsecx/OSystemdX) | Offline systemd service sandboxing and exposure scorer with drop-in aware unit analysis. |
| [OTaker](https://github.com/owlsecx/OTaker) | Subdomain asset visualizer: screenshots, HTML report, ASN, Wayback history and CVE hints. |
| [OTele](https://github.com/owlsecx/OTele) | Authorized motion monitor for physical-security lab camera and motion detection. |
| [OTelProbe](https://github.com/owlsecx/OTelProbe) | Telnet security audit suite for credential checks, banner grab and CVE probing. |
| [OTftpX](https://github.com/owlsecx/OTftpX) | Offline TFTP and PXE network-boot server configuration auditor. |
| [OThreat](https://github.com/owlsecx/OThreat) | Malicious URL Intelligence Engine: URL reputation via VirusTotal + URLScan.io. |
| [OTLSScan](https://github.com/owlsecx/OTLSScan) | TLS/SSL configuration and certificate auditor: protocols, ciphers and X.509 chain analysis. |
| [OTomcatX](https://github.com/owlsecx/OTomcatX) | Offline Apache Tomcat configuration auditor: shutdown port, AJP/Ghostcat, connectors, realms and manager apps. |
| [OTorX](https://github.com/owlsecx/OTorX) | Tor privacy suite for circuit control, browser routing, identity and DNS leak testing. |
| [OTrack](https://github.com/owlsecx/OTrack) | Advanced network reconnaissance and diagnostics for systems you own or are authorized to test. |
| [OTraefikX](https://github.com/owlsecx/OTraefikX) | Offline Traefik v2/v3 configuration auditor for static, dynamic and Docker-label configs. |
| [OTrap](https://github.com/owlsecx/OTrap) | Honeypot toolkit that emulates SSH, HTTP, FTP, Telnet, SMTP, MySQL, Redis, RDP and DNS to log attacker activity. |
| [OUnboundX](https://github.com/owlsecx/OUnboundX) | Offline Unbound DNS resolver hardening auditor: access control, DNSSEC, cache hardening and remote control. |
| [OUsbGuard](https://github.com/owlsecx/OUsbGuard) | Offline USBGuard policy and USB device-authorization auditor. |
| [OUSBTrace](https://github.com/owlsecx/OUSBTrace) | Windows USB forensics from offline registry hives: USBSTOR, MountedDevices, Enum\USB, timeline and anomalies. |
| [Ouser](https://github.com/owlsecx/Ouser) | OSINT Username Scanner: Multi-platform username presence detection. |
| [OVarnishX](https://github.com/owlsecx/OVarnishX) | Offline Varnish Cache configuration auditor for VCL files and service arguments. |
| [OVault](https://github.com/owlsecx/OVault) | Encrypted local password vault with full credential management and advanced security. |
| [OVendors](https://github.com/owlsecx/OVendors) | ARP Analysis & MAC Fingerprinting: ARP scan, vendor lookup, conflict detection. |
| [OVerifyX](https://github.com/owlsecx/OVerifyX) | Cryptographic hash calculation & verification, multi-algorithm, batch mode, deep file analysis, tamper detection. |
| [Overlord](https://github.com/owlsecx/Overlord) | SMB enumeration framework with risk scoring, MITRE mapping and SIEM output. |
| [OVigilant](https://github.com/owlsecx/OVigilant) | Advanced system monitoring and security audit tool for Debian Linux hosts. |
| [OVoipX](https://github.com/owlsecx/OVoipX) | Offline VoIP server configuration auditor for Asterisk and FreeSWITCH. |
| [OVpnAudit](https://github.com/owlsecx/OVpnAudit) | Offline OpenVPN and WireGuard server configuration auditor: ciphers, TLS, keys and file permissions. |
| [OWardenX](https://github.com/owlsecx/OWardenX) | Offline Vaultwarden deployment hardening auditor for env files, Docker Compose, config and reverse proxy. |
| [OWarning](https://github.com/owlsecx/OWarning) | Credential Dumping Early Warning: File + Process + ptrace/TracerPid correlation. |
| [OWayback](https://github.com/owlsecx/OWayback) | Wayback Machine archive scanner for historical URL and subdomain recon. |
| [OWeb](https://github.com/owlsecx/OWeb) | Web reconnaissance and security analysis suite: headers, SSL/TLS, technologies, cookies, ports and DNS with a scored posture report. |
| [OWebShell](https://github.com/owlsecx/OWebShell) | Web shell and backdoor detector for PHP/ASP/JSP trees with signatures, heuristics and baselines. |
| [OWifiAudit](https://github.com/owlsecx/OWifiAudit) | Wi-Fi security auditor that surveys nearby networks and grades encryption and configuration. |
| [OWordlist](https://github.com/owlsecx/OWordlist) | Advanced OSINT-based wordlist generator for Debian Linux. |
| [OWpConfX](https://github.com/owlsecx/OWpConfX) | Offline WordPress configuration auditor for wp-config.php, .htaccess and server rules. |
| [OXrdpX](https://github.com/owlsecx/OXrdpX) | Offline xrdp / RDP server configuration auditor: encryption, authentication and session settings. |
| [OYaraX](https://github.com/owlsecx/OYaraX) | YARA-style malware scanner with built-in rules, IOC hash/string matching and entropy checks. |
| [OZabbixX](https://github.com/owlsecx/OZabbixX) | Offline Zabbix server, proxy and agent configuration auditor. |

### Python, Scapy-based (11) — GPL-2.0

Most are split into a Python package; ONetwatch, OTraceX and OVector are published as single-file source.

| Tool | Description |
|---|---|
| [OARPX](https://github.com/owlsecx/OARPX) | ARP Spoof / MiTM + DNS Spoof Suite: ARP poisoning, DNS spoofing, recon, live monitor. |
| [OCtopus](https://github.com/owlsecx/OCtopus) | Traffic dissector and credential hunter |
| [ONetwatch](https://github.com/owlsecx/ONetwatch) | Network MITM, ARP and packet sentinel for live LAN monitoring |
| [OPoison](https://github.com/owlsecx/OPoison) | ARP spoof and MITM detection engine |
| [Orbit](https://github.com/owlsecx/Orbit) | Strategic network reconnaissance |
| [ORouteX](https://github.com/owlsecx/ORouteX) | Routing protocol attack suite |
| [OSniffer](https://github.com/owlsecx/OSniffer) | Defensive network monitor for DNS/HTTP/TLS/SSH with scan detection |
| [OSpecter](https://github.com/owlsecx/OSpecter) | Multi-mode port scanning, service fingerprinting, OS detection, CVE hints, scripted probes, network sweep. |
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
- Security reports: email team@owlsec.org privately. See the [security policy](SECURITY.md).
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
published by the Debian project. Owlsec LLC has not patched or rebuilt these
Debian packages, with one exception: `cinnamon-core` (5.6.0+owl2) is rebuilt by
Owlsec. It adds a cleanup step for an old Owl OS program and recommends `owl-start`.

The Owl desktop appearance is configuration only — theme selection,
dconf/gsettings values, wallpapers, boot splash artwork and icon sets. No GPL
source code has been altered.

### Licensing of the parts

| Component | Licence |
|---|---|
| Debian base, Cinnamon desktop, and bundled third-party software | Each component retains its own licence. See the [package manifest](PACKAGE-MANIFEST.txt) for package versions and software installed under `/opt`. |
| 302 OwlSec tools (63 Go, 239 Python) | **GPL-3.0** — full source published |
| 11 OwlSec tools (Python, Scapy-based) | **GPL-2.0** — full source published |
| Owl branding, artwork, documentation, and the compilation as a whole | © 2026 Owlsec LLC |

Each tool states its own licence in its own repository at
[github.com/owlsecx](https://github.com/owlsecx) and
[gitlab.com/owlsecx](https://gitlab.com/owlsecx).

### What you may do

Install Owl OS on as many machines as you like. Share the official, unmodified
ISO free of charge with its checksums intact. Use it commercially, including in
paid engagements.

### What you may not do

Under [EULA section 5](EULA.md#5-what-you-may-not-do), restrictions include
selling Owl OS, redistributing a modified ISO, distributing a derivative or
rebranded operating system, and reverse engineering Owl OS itself subject
to applicable law. See the EULA for the full terms and exceptions.

These restrictions do not limit rights granted by the licences of individual
OwlSec tools or third-party components (EULA sections 6 and 7).

### Source code for GPL and LGPL components

For Debian packages, look up the exact version in the
[package manifest](PACKAGE-MANIFEST.txt). With the matching Debian source
repositories enabled, use the following command.

```bash
apt-get source <package>=<version>
```

For historical Debian versions, see <https://snapshot.debian.org/>.
For Metasploit Framework and VSCodium, refer to the upstream projects
listed in the manifest. Debian package licences are normally under
`/usr/share/doc/<package>/copyright`. Software under `/opt` may ship
licence files alongside the application, such as `/opt/ghidra/LICENSE`.

See the [written offer](GPL-WRITTEN-OFFER.txt) for its scope and terms.
For source requests, email info@owlsec.org with the Owl OS release,
package name and version. For OwlSec tools, use the repositories below.

### Transparency for the OwlSec tools

Every OwlSec tool now has its complete source code published in its own
repository at [github.com/owlsecx](https://github.com/owlsecx) and
[gitlab.com/owlsecx](https://gitlab.com/owlsecx). You can therefore read
exactly what is inside each tool, see every library it uses, and build it
yourself.

Use only on systems you own or have explicit written permission to test.
Full terms: [EULA.md](EULA.md).
