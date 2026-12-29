# Ping Sweep & Banner Grabbing – Active Reconnaissance

## 1. What is Ping Sweep and Banner Grabbing?

**Ping Sweep:** A technique used to identify active devices on a network by sending ICMP echo requests to multiple IP addresses.

**Banner Grabbing:** A technique used to collect information about running services, such as application names and versions, from their response banners.

## 2. Why Are They Used?

- Discover active hosts in a network.
- Identify reachable devices.
- Find running network services.
- Identify service versions.
- Collect information for further security assessment.
- Understand the network attack surface.

## 3. Installation

Install the required tools on Kali Linux:

```bash
sudo apt update
sudo apt install nmap fping netcat-openbsd curl -y
```

Verify installation:

```bash
nmap --version
fping --version
nc -h
```

## 4. Basic Commands and Their Description

Use only your authorized lab network. Replace the example subnet with your actual lab subnet.

| No. | Command | Description |
|---|---|---|
| 1 | `ping -c 4 192.168.56.102` | Sends four ping requests to a target. |
| 2 | `fping -a -g 192.168.56.0/24 2>/dev/null` | Identifies hosts responding to ping in a subnet. |
| 3 | `nmap -sn 192.168.56.0/24` | Performs host discovery without port scanning. |
| 4 | `nmap -sn -PE 192.168.56.0/24` | Uses ICMP echo requests for host discovery. |
| 5 | `nmap -sn -PS22,80,443 192.168.56.0/24` | Uses TCP SYN probes for host discovery. |
| 6 | `nmap -sn -PR 192.168.56.0/24` | Uses ARP discovery on a local Ethernet network. |
| 7 | `nc -nv 192.168.56.102 22` | Connects to SSH to inspect its banner. |
| 8 | `nc -nv 192.168.56.102 21` | Connects to FTP to inspect its banner. |
| 9 | `nc -nv 192.168.56.102 25` | Connects to SMTP to inspect its banner. |
| 10 | `nmap -sV 192.168.56.102` | Identifies service versions. |
| 11 | `nmap -sV -p 21,22,80 192.168.56.102` | Checks selected services and versions. |
| 12 | `curl -I http://192.168.56.102` | Retrieves HTTP response headers. |
| 13 | `curl -v http://192.168.56.102` | Displays detailed HTTP connection information. |
| 14 | `nc -nv 192.168.56.102 80` | Connects to HTTP port for manual inspection. |
| 15 | `nmap -sV -p- 192.168.56.102` | Checks all TCP ports and identifies services. |

## 5. Information That Can Be Collected

- Active IP addresses.
- Reachable network devices.
- MAC addresses on local networks.
- Open and accessible ports.
- Running network services.
- Service banners.
- Application and service versions.
- HTTP response headers.
- Basic network availability information.

## 6. Analysis and Findings

1. Identify active devices in the lab subnet.
2. Compare reachable and unreachable hosts.
3. Identify open ports and running services.
4. Examine service banners for version information.
5. Identify outdated or unnecessary services.

**Findings:**
- Ping sweep helps identify active network devices.
- Banner grabbing reveals useful service information.
- Exposed services may increase the attack surface.
- Some systems block ping requests, so no response does not always mean a host is offline.

## 7. Security Recommendations

- Disable unnecessary network services.
- Restrict access to unused ports.
- Update outdated applications.
- Configure firewalls to restrict unauthorized connections.
- Monitor unexpected devices on the network.
- Avoid exposing service version information unnecessarily.

## 8. Conclusion

Ping Sweep and Banner Grabbing are important active reconnaissance techniques. They help identify active hosts, accessible services, and service information during network security assessments.