# REM-001 – Persistent VirtualBox Network Configuration

## 1. Overview

| Property | Value |
|---|---|
| Remediation ID | REM-001 |
| Related Finding | SEC-FIND-001 |
| Affected System | Ubuntu Host |
| Technology | Oracle VirtualBox 7.2.22 |
| Objective | Persistent Host-Only network configuration |
| Status | Completed and Verified |

## 2. Remediation Objective

The objective of this remediation is to ensure that the VirtualBox Host-Only interface retains its intended IPv4 configuration after host reboots and virtual machine startup.

The remediation must preserve required network connectivity without compromising the existing network segmentation.

## 3. Initial Configuration

| Component | Initial Configuration |
|---|---|
| VirtualBox Interface | vboxnet0 |
| Intended IPv4 Address | 192.168.100.1/24 |
| Incorrect IPv4 Address | 192.168.56.1/24 |
| DHCP Server | Disabled |

A manual Bash script was previously used to restore the intended interface address.

However, this workaround did not ensure persistent configuration.

## 4. Remediation Procedure

### 4.1 Configure Allowed Network Ranges

Configuration file:

`/etc/vbox/networks.conf`

Content:

```text
# Allowed VirtualBox host-only IPv4 network ranges
* 192.168.56.0/21 192.168.100.0/24
```

This configuration permits the intended Host-Only IPv4 subnet while retaining the standard VirtualBox IPv4 address range.

### 4.2 Configure the Host-Only Interface

```bash
VBoxManage hostonlyif ipconfig vboxnet0 \
  --ip 192.168.100.1 \
  --netmask 255.255.255.0
```

### 4.3 Verify Runtime Configuration

```bash
ip -4 -br addr show vboxnet0
ip route show dev vboxnet0
VBoxManage list hostonlyifs
```

Observed interface configuration:

```text
vboxnet0    UP    192.168.100.1/24
```

Observed route:

```text
192.168.100.0/24 proto kernel scope link src 192.168.100.1
```

### 4.4 Verify Persistent Configuration

```bash
VBoxManage getextradata global "HostOnly/vboxnet0/IPAddress"
VBoxManage getextradata global "HostOnly/vboxnet0/IPNetMask"
```

Observed values:

```text
192.168.100.1
255.255.255.0
```

The corresponding values were also identified in the VirtualBox global configuration file.

### 4.5 Verify DHCP Configuration

```bash
VBoxManage list dhcpservers
```

Observed result:

```text
Enabled: No
```

The Host-Only network continues to use the intended static IPv4 addressing scheme.

## 5. Persistence Verification

The Ubuntu host was restarted, and the interface configuration was inspected before and after virtual machine startup.

| Verification Point | Observed Configuration | Status |
|---|---|---|
| After host reboot | 192.168.100.1/24 | PASS |
| Persistent VirtualBox settings | 192.168.100.1 | PASS |
| After VM startup | 192.168.100.1/24 | PASS |
| Host-Only route | 192.168.100.0/24 | PASS |

The intended configuration was retained during the final persistence verification.

## 6. Regression Testing

| Test ID | Execution System | Command | Result | Status |
|---|---|---|---|---|
| RET-001 | Ubuntu | ping -c 4 192.168.100.10 | 0% packet loss | PASS |
| RET-002 | Kali | ping -c 4 192.168.100.1 | 0% packet loss | PASS |
| RET-003 | Kali | ping -c 4 192.168.56.20 | 0% packet loss | PASS |
| RET-004 | Metasploitable | ping -c 4 192.168.100.1 | Network unreachable | PASS |
| RET-005 | Ubuntu | nc -nzv -w 3 192.168.100.10 22 | Connection successful | PASS |
| RET-006 | Ubuntu | ip -4 -br addr show vboxnet0 | Correct persistent address | PASS |

**Overall Result: 6/6 tests passed.**

## 7. Before and After Comparison

| Parameter | Before Remediation | After Remediation |
|---|---|---|
| Host-Only IPv4 Address | 192.168.56.1/24 | 192.168.100.1/24 |
| Subnet Overlap | Present | Not present |
| Configuration Persistence | Failed | Verified |
| Ubuntu–Kali Connectivity | Unavailable | Restored |
| Kali–Metasploitable Connectivity | Available | Available |
| Tested Target Isolation | Effective | Effective |

## 8. Maintenance Recommendations

- Verify interface settings after VirtualBox updates.
- Repeat connectivity and isolation tests after network configuration changes.
- Maintain consistent runtime and persistent settings.
- Retain the previous manual configuration script only as a documented recovery workaround.
- Preserve sanitized verification evidence.

## 9. Limitations

The exact original cause of the configuration drift was not conclusively established.

The verification demonstrates successful remediation within the tested environment and observed reboot cycle.

Long-term configuration stability should be monitored.

The SSH connectivity test confirms TCP reachability but does not independently verify authentication or file transfer functionality.

## 10. Conclusion

The network configuration remediation was successfully implemented and verified.

The intended Host-Only configuration was retained after reboot and virtual machine startup.

All defined regression tests passed.

The related finding, [SEC-FIND-001](../findings/SEC-FIND-001.md), can be closed.

**Remediation Status: COMPLETED AND VERIFIED.**
