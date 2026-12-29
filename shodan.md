# Shodan – Internet Device Reconnaissance

## 1. What is Shodan?
Shodan is an internet search engine that identifies internet-connected devices and services. It collects information about exposed systems, servers, routers, and other network devices.

Website: https://www.shodan.io

## 2. Why is Shodan Used?
- Discover internet-connected devices.
- Identify exposed network services.
- Find publicly accessible servers.
- Identify running service versions.
- Examine exposed ports.
- Support external attack surface assessment.

## 3. Installation

Install Shodan CLI on Kali Linux:

```bash
sudo apt update
sudo apt install python3-pip pipx -y
pipx install shodan
```

Initialize Shodan using your API key from your Shodan account:

```bash
shodan init YOUR_API_KEY
```

Verify installation:

```bash
shodan version
```

## 4. Basic Commands and Their Description

| No. | Command | Description |
|---|---|---|
| 1 | `shodan info` | Displays account and API information. |
| 2 | `shodan myip` | Finds your public IP address. |
| 3 | `shodan host 8.8.8.8` | Displays information about an IP address. |
| 4 | `shodan search apache` | Searches for systems exposing Apache services. |
| 5 | `shodan search nginx` | Searches for systems exposing Nginx services. |
| 6 | `shodan search port:22` | Finds indexed systems exposing SSH on port 22. |
| 7 | `shodan search port:80` | Searches for systems exposing HTTP on port 80. |
| 8 | `shodan search port:443` | Searches for systems exposing HTTPS on port 443. |
| 9 | `shodan search hostname:example.com` | Searches for records associated with a hostname. |
| 10 | `shodan search country:IN` | Searches indexed devices located in India. |
| 11 | `shodan count apache` | Counts matching Apache search results. |
| 12 | `shodan stats --facets port apache` | Displays statistics grouped by port. |
| 13 | `shodan domain example.com` | Retrieves available information about a domain. |
| 14 | `shodan download results.json.gz "port:80"` | Downloads matching search results. |
| 15 | `shodan parse --fields ip_str,port results.json.gz` | Extracts IP addresses and ports from downloaded results. |

## 5. Information That Can Be Collected
- Public IP addresses.
- Open internet-facing ports.
- Running services.
- Service version information.
- Hostnames and domains.
- Operating system information when detected.
- Geographic location estimates.
- SSL/TLS certificate information.
- Organization and ISP information.
- Available banners and service metadata.

## 6. Analysis and Findings

Analyze the collected information:

1. Identify exposed internet-facing services.
2. Examine open ports and associated services.
3. Check for outdated service versions.
4. Identify publicly accessible devices.
5. Review available SSL/TLS certificate information.
6. Identify unnecessary internet-facing services.

**Findings:**
- Shodan provides visibility into publicly exposed devices.
- Unnecessary open ports can increase attack surface.
- Outdated services may require security updates.
- Shodan results are indexed observations and may not represent the device's current state.

## 7. Security Recommendations
- Close unnecessary exposed ports.
- Disable unused internet-facing services.
- Update outdated software and firmware.
- Use firewalls to restrict access.
- Avoid exposing administrative interfaces publicly.
- Monitor internet-facing assets regularly.
- Use strong authentication and MFA.
- Review exposed services and their security configurations.

## 8. Conclusion

Shodan is a powerful passive reconnaissance tool used to identify internet-connected devices and exposed services. It helps security professionals understand an organization's external attack surface and identify