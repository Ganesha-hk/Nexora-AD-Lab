# Nexora Systems — Active Directory Security Assessment & Red Team Lab

Author: **Ganesha HK** — Offensive Security Analyst

A multi-stage internal Active Directory security assessment and red-team lab built on an isolated VirtualBox network (`nexora.local`, `192.168.56.0/24`). The project covers lab infrastructure setup, vulnerability design, three escalating attack paths, penetration test reporting, and CTF-style walkthroughs.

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

## Credential handling & disclaimer

- The master credential export (`nexora-credentials.csv`) is **intentionally excluded** from this repository and ignored via `.gitignore`. Individual writeups and reports show only the credentials/flags needed to explain each step.
- All content is for **educational and authorized security testing** on a self-contained lab network. Do not use the techniques against systems without explicit authorization.
