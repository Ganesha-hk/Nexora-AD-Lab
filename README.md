# Nexora Systems — Active Directory Security Assessment & Red Team Lab

Author: **Ganesha HK** — Offensive Security Analyst

A multi-stage internal Active Directory security assessment and red-team lab built on an isolated VirtualBox network (`nexora.local`, `192.168.56.0/24`). The project covers lab infrastructure setup, vulnerability design, three escalating attack paths, penetration test reporting, and CTF-style walkthroughs.

> [!WARNING]
> **Simulated lab for educational and authorized security testing only.** Nexora is a fictional environment built and attacked solely to practice Active Directory skills. Do not use any technique from this repository against systems you do not own or have explicit permission to test.

## ⚠️ Disclaimer — Authorized & Simulated Lab Use Only

- **Simulated home lab only:** “Nexora Systems” (`nexora.local`) is a fictional organization created by the author inside an isolated VirtualBox network (`192.168.56.0/24`). It is **not** a real company, client engagement, or production network — all paths, compromises, and credentials belong solely to this self-built practice lab.
- **Strictly authorized purposes only:** This material is published exclusively for **education, skill development, and authorized security testing**. You may only apply these techniques in environments you own or where you have **explicit prior permission** to test.
- **No unauthorized testing:** Running these techniques against third-party systems, corporate networks, or live organizations without written authorization is illegal and strictly prohibited. Any misuse is entirely the user's responsibility.
- **Isolated reproduction:** If you rebuild this lab, run it only on an isolated host-only/private virtual network with no bridge to production or public networks.
- **Provided as-is:** Reports and walkthroughs document a point-in-time simulated exercise and are provided without warranty of completeness or fitness for any particular purpose.

### Credential handling

- The master credential export (`nexora-credentials.csv`) is **intentionally excluded** from this repository and ignored via `.gitignore`. Credentials and flags mentioned inside the PDFs belong only to simulated user accounts inside this isolated lab.

## Repository structure

```text
setup/
  lab-setup-guide.pdf            # Full lab build guide (infrastructure, VMs, network, AD baseline)
evidence/
  snapshot-evidence.pdf          # VirtualBox snapshot & clean-baseline revert evidence (Path A -> Path B)
paths/
  path-a/
    setup-guide.pdf              # Vulnerability design: Credential Exposure & Privilege Chaining
    pentest-report.pdf           # Internal AD penetration test report (21–22 Sep 2026)
    ctf-walkthrough.pdf          # Step-by-step CTF walkthrough (9 flags, Domain Admin -> NTDS.dit)
  path-b/
    setup-guide.pdf              # Vulnerability design: Kerberos Delegation & Service Misconfiguration
    pentest-report.pdf           # Segmented perimeter pentest report, assume-breach (1–2 Oct 2026)
    ctf-walkthrough.pdf          # Segmented AD CTF walkthrough (9 flags)
  path-c/
    setup-guide.pdf              # Vulnerability design: ACL Abuse & Privilege Escalation
    pentest-report.pdf           # Advanced AD & host exploitation report (3–5 Oct 2026)
    ctf-walkthrough.pdf          # Expert segmented AD CTF walkthrough
```

## Attack paths overview

| Path | Focus | Scenario difficulty | Assessment dates |
|------|-------|---------------------|------------------|
| **Path A** | Credential exposure and privilege chaining | Intermediate / Hard | 21–22 Sep 2026 |
| **Path B** | Kerberos delegation and service misconfiguration (segmented perimeter) | Advanced / Expert | 1–2 Oct 2026 |
| **Path C** | ACL abuse and privilege escalation (complex attack chain) | Expert | 3–5 Oct 2026 |

## Reading order

1. Start with `setup/lab-setup-guide.pdf` to understand the infrastructure, domains, VMs, and network segmentation.
2. Work through **Path A -> Path B -> Path C** in order.
3. `evidence/snapshot-evidence.pdf` documents the VirtualBox snapshot lifecycle and clean-baseline revert performed after Path A before Path B vulnerability injection (stored once because the same evidence applies to the lab baseline transition).
