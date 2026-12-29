# Nmap – Port and Service Scanning

## 1. What is Nmap?

Nmap (Network Mapper) is an open-source network scanning tool used to discover hosts, identify open ports, detect running services, and determine operating system information.

## 2. Why is Nmap Used?

- Discover active network hosts.
- Identify open and closed ports.
- Detect running services.
- Identify service versions.
- Perform TCP and UDP scanning.
- Estimate operating systems.
- Generate network scan reports.

## 3. Installation

```bash
sudo apt update
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

## 4. Basic Commands and Their Description

Replace the target IP with your Metasploitable2 IP address.

| No. | Command | Description |
|---|---|---|
| 1 | `nmap 192.168.56.102` | Performs a basic scan of common TCP ports. |
| 2 | `nmap -sn 192.168.56.0/24` | Discovers active hosts in a subnet. |
| 3 | `nmap -sS 192.168.56.102` | Performs a TCP SYN scan. |
| 4 | `nmap -sT 192.168.56.102` | Performs a TCP connect scan. |
| 5 | `nmap -sU 192.168.56.102` | Performs a UDP scan. |
| 6 | `nmap -sV 192.168.56.102` | Detects running service versions. |
| 7 | `nmap -O 192.168.56.102` | Attempts to identify the operating system. |
| 8 | `nmap -A 192.168.56.102` | Enables OS detection, version detection, script scanning and traceroute. |
| 9 | `nmap -p 22,80,443 192.168.56.102` | Scans specific ports. |
| 10 | `nmap -p- 192.168.56.102` | Scans all TCP ports. |
| 11 | `nmap -F 192.168.56.102` | Performs a fast scan of common ports. |
| 12 | `nmap -sV --version-light 192.168.56.102` | Performs lighter service version detection. |
| 13 | `nmap -sC 192.168.56.102` | Runs Nmap's default scripts. |
| 14 | `nmap -oN scan.txt 192.168.56.102` | Saves results in normal text format. |
| 15 | `nmap -oX scan.xml 192.168.56.102` | Saves results in XML format. |

**Note:** SYN and UDP scans generally require elevated privileges. Use `sudo` when required. UDP scanning can take longer than TCP scanning.

## 5. Information That Can Be Collected

- Active hosts.
- Open, closed and filtered ports.
- TCP and UDP services.
- Service names and versions.
- Operating system estimates.
- Network service configurations.
- Host availability.
- Basic network topology information.
- Scan results in text and XML formats.

## 6. Analysis and Findings

After scanning Metasploitable2:

1. Identify active hosts.
2. List open TCP and UDP ports.
3. Identify services running on each port.
4. Examine detected service versions.
5. Identify potentially outdated services.
6. Review filtered ports and firewall behavior.
7. Save scan results for documentation.

**Findings:**
- Open ports indicate accessible network services.
- Outdated services may contain known vulnerabilities.
- Unnecessary services increase the attack surface.
- Nmap results help identify systems that require further vulnerability assessment.

## 7. Security Recommendations

- Close unnecessary open ports.
- Disable unused services.
- Keep services and operating systems updated.
- Restrict network access using firewalls.
- Use secure service configurations.
- Perform regular network scans.
- Investigate unexpected exposed services.

## 8. Conclusion

Nmap is an essential network reconnaissance and scanning tool. It helps identify active hosts, open ports, running services, and operating system information, supporting network security assessments.