# Trust & Verification — Owl OS

Owl OS ships original OwlSec security tools, and the source code of every one
of them is now published. The burden of proof is on us, not on you. This
document is how we carry that burden: what is open, what is inside every tool,
and how you can verify all of it yourself.

Last updated: 2026-12-22

---

## 1. Who publishes Owl OS

| | |
|---|---|
| Publisher | Owlsec LLC, New Mexico, United States |
| Website | <https://owlsec.org> |
| Code & inventories | <https://github.com/owlsecx> |
| Contact | info@owlsec.org |
| Security reports | team@owlsec.org |
| Signing key | `22A8 E563 B2E6 4BF8 E121 A2FF 00F5 645A CE5D 0436` |

---

## 2. What is open

**Distribution and third-party components**

- The operating system base is Debian GNU/Linux 12 ("bookworm").
- The Cinnamon desktop and all other Debian packages are redistributed
  **unmodified**, at the exact version published by Debian. We have **not**
  rebuilt or patched those Debian packages.
  - One exception: `cinnamon-core` (5.6.0+owl2) is rebuilt by Owlsec. It adds
  a cleanup step for an old Owl OS program and recommends `owl-start`.
- Branding is configuration only: theme names, dconf/gsettings values,
  wallpapers, boot splash artwork, icon sets. No GPL source code is altered.
- Third-party software retains its own licences. Debian package notices
  are normally in `/usr/share/doc/<package>/copyright`. Software installed
  under `/opt` may include a licence alongside the application, for example
  `/opt/ghidra/LICENSE`.
- The [Owl OS EULA](EULA.md) covers the distribution as a whole. Sections
  6 and 7 preserve the rights granted by each component's licence.

**Published under the GNU GPL, with full source**

- All 313 OwlSec tools have published source: 302 under **GPL-3.0** and 11
  (Python, Scapy-based) under **GPL-2.0**. Their complete source is published at
  <https://github.com/owlsecx> and mirrored at <https://gitlab.com/owlsecx>.
  Each repository states its own licence.

You can also verify what each tool contains and what it does by other means.
Sections 3 to 6 are that.

---

## 3. Verify the release you downloaded

Every release ships `SHA256SUMS` and a detached signature `SHA256SUMS.asc`.

```bash
# 1. Import the Owl OS signing key
curl -fsSL https://owlsec.org/downloads/owl-os-signing-key.asc | gpg --import

# 2. Confirm the fingerprint matches the one published above
gpg --fingerprint 00F5645ACE5D0436

# 3. Verify the signature on the checksum file
gpg --verify SHA256SUMS.asc SHA256SUMS

# 4. Verify the ISO itself
sha256sum -c SHA256SUMS
```

If step 3 or 4 fails, **do not use the image.** Report it to
team@owlsec.org.

The APT repository at `https://owlsec.org/repo/` is signed with the same key
and configured with `signed-by=`, so unsigned or tampered packages are
rejected by APT itself.

---

## 4. Know exactly what is inside every tool

Every OwlSec tool now has its complete source code published in its own
repository at <https://github.com/owlsecx> and mirrored at
<https://gitlab.com/owlsecx>. You can read exactly what each tool contains and
what it does, and see every library it uses, directly from the source.

Current state of the toolkit:

- 257 tools bundle **no third-party packages at all** — only the Python or Go
  standard library.
- 56 tools bundle third-party libraries, which can be seen in their
  published source.

---

## 5. What the tools do on the network

- The OwlSec tools contain **no telemetry, no analytics, no licence check-in,
  and no automatic update calls.** They do not phone home.
- Any network traffic a tool generates is traffic **you asked it to generate**
  against **the target you specified**.

Do not take our word for it — pre-built binaries can be observed:

```bash
# Watch every network connection a tool makes
sudo strace -f -e trace=network ./OToolName <args>

# Or capture everything it sends
sudo tcpdump -i any -w tool.pcap &
./OToolName <args>

# Or deny it the network entirely and confirm it still behaves
firejail --net=none ./OToolName --help
```

Behavioural verification works on any pre-built binary. We encourage it.

---

## 6. GPL and licence compliance

- See the [written offer](GPL-WRITTEN-OFFER.txt) for the scope and terms
  of the three-year source offer for third-party software.
- The [package manifest](PACKAGE-MANIFEST.txt) lists package versions,
  identifies packages from Rapid7 and VSCodium, and describes software
  installed separately under `/opt`.
- For Debian packages, use `apt-get source <pkg>=<version>` with matching
  source repositories enabled or consult <https://snapshot.debian.org/>.
- For OwlSec tools, see the [tool catalog](README.md#tools). Each tool has
  its own source repository and GNU GPL licence.

If you believe we have a compliance problem, write to info@owlsec.org with the
package and version. We will fix it or publish the source.

---

## 7. Reporting a vulnerability

Report privately to **team@owlsec.org**. See [SECURITY.md](SECURITY.md).
Please include affected tool and version, steps
to reproduce, and impact.

- We acknowledge within **72 hours**.
- We aim to ship a fix or a mitigation within **30 days**.
- We credit reporters only with their explicit consent.
- Please do not disclose publicly until a fix is available.

---

## 8. Warnings — read these before deploying anything

> **Do not add the Owl OS APT repository to a production system.** It is built
> for Owl OS live and installed desktops. Mixing it into other Debian systems
> can pull unexpected package versions. This warning applies to any
> third-party APT repository, ours included.

> **Try Owl OS in a virtual machine first.** Verify the signature, boot it
> live, and satisfy yourself before installing it on hardware or trusting it
> with engagement data.

> **Owl OS contains offensive security tools.** Using them against systems you
> do not own or lack written authorisation to test is illegal in most
> jurisdictions. You are responsible for your use.

> **Hidden Mode is a convenience, not an anonymity guarantee.** It routes
> traffic through Tor and adds privacy utilities. It cannot protect you against
> a determined adversary, misconfiguration, or your own mistakes.

---

## 9. How Owl OS differs from Kali or BlackArch

Honestly: the base system does not. It is Debian 12 with a Cinnamon desktop
and the same well-known tools Kali also packages.

The difference is the original OwlSec tools (**313 in total, 275+ of them in
the Owl OS 1.0 ISO**) — auditors, hardening
checkers and intelligence utilities written for this distribution, organised
into categories, with consistent CLI conventions and machine-readable output
(JSON, CSV, SARIF) suitable for pipelines.

If the OwlSec tools are not useful to you, Kali or BlackArch will serve you
better, and we would rather say so than oversell. Read the source, read the
tool list, and judge for yourself.
