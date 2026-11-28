# SEC-FIND-001 – Host-Only Network Configuration Drift

## 1. Finding Overview

| Property | Value |
|---|---|
| Finding ID | SEC-FIND-001 |
| Category | Network Configuration Management |
| Affected Component | Ubuntu Host – vboxnet0 |
| Severity | Low |
| Remediation ID | REM-001 |
| Status | Resolved and Verified |

## 2. Description

During network isolation verification, the VirtualBox Host-Only interface `vboxnet0` was observed using an incorrect IPv4 address.

The interface reverted from the intended address `192.168.100.1/24` to `192.168.56.1/24`.

This resulted in overlapping IPv4 address ranges between the Host-Only network and the internal penetration testing network.

## 3. Expected and Observed Configuration

| Parameter | Expected | Initially Observed |
|---|---|---|
| Host-Only IPv4 Address | 192.168.100.1/24 | 192.168.56.1/24 |
| Host-Only Subnet | 192.168.100.0/24 | 192.168.56.0/24 |
| Internal Network | 192.168.56.0/24 | 192.168.56.0/24 |
| Subnet Overlap | No | Yes |
| Ubuntu–Kali Connectivity | Available | Unavailable |

## 4. Security and Operational Impact

The configuration drift introduced the following risks:

- Inconsistent network routing.
- Loss of Host-Only connectivity.
- Reduced reproducibility of security testing.
- Deviation from the documented network architecture.
- Unreliable network verification results.

No actual breach of network isolation was demonstrated.

The finding was assigned a qualitative severity of Low because its demonstrated impact primarily affected network availability and configuration consistency.

## 5. Root Cause Analysis

The investigation included:

- Inspection of Linux network interfaces and routing tables.
- Review of NetworkManager configuration.
- Analysis of system logs using journalctl.
- Live monitoring of network address changes.
- Inspection of persistent VirtualBox settings.
- Verification of VirtualBox DHCP configuration.

NetworkManager was found not to actively manage the affected interface.

The VirtualBox DHCP server was disabled.

System logs demonstrated a temporal relationship between the address change and the activation of the VirtualBox network interface.

The original configuration drift was potentially related to inconsistencies between runtime and persistent network settings.

The exact original root cause could not be conclusively established.

## 6. Remediation

The following corrective measures were implemented:

- Explicitly permitted the intended Host-Only subnet in `/etc/vbox/networks.conf`.
- Configured the Host-Only interface using VBoxManage.
- Verified persistent VirtualBox Extra Data settings.
- Verified consistency between persistent settings and Linux runtime configuration.

The detailed remediation procedure is documented in [Network Configuration Hardening](../remediation/network-configuration-hardening.md).

## 7. Remediation History

| Attempt | Result | Description |
|---|---|---|
| Attempt 01 | Unsuccessful | The interface reverted to its previous IPv4 address during subsequent verification. |
| Attempt 02 | Successful | Persistent configuration was verified and retained after host reboot and VM startup. |

## 8. Final Verification Results

| Test ID | Verification | Observed Result | Status |
|---|---|---|---|
| RET-001 | Ubuntu-to-Kali connectivity | 0% packet loss | PASS |
| RET-002 | Kali-to-Ubuntu connectivity | 0% packet loss | PASS |
| RET-003 | Kali-to-Metasploitable connectivity | 0% packet loss | PASS |
| RET-004 | Metasploitable-to-Ubuntu isolation | Network unreachable | PASS |
| RET-005 | Ubuntu-to-Kali SSH connectivity | TCP connection successful | PASS |
| RET-006 | Configuration persistence | Intended IPv4 address retained | PASS |

All defined regression tests satisfied their acceptance criteria.

## 9. Residual Risk

Future VirtualBox updates or configuration changes could potentially reintroduce network configuration inconsistencies.

Periodic configuration verification is recommended.

The successful regression tests demonstrate the effectiveness of the remediation within the defined test scope but do not constitute a comprehensive network security assessment.

## 10. Conclusion

The intended Host-Only network configuration was restored and successfully verified.

Required communication paths remain operational, and the tested direct network isolation of Metasploitable remains effective.

**Final Status: RESOLVED AND VERIFIED.**
