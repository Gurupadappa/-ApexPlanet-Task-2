# Nslookup – DNS Reconnaissance

## 1. What is Nslookup?
Nslookup (Name Server Lookup) is a command-line tool used to query DNS servers and retrieve information about domain names and IP addresses.

## 2. Why is Nslookup Used?
- Find IP addresses associated with domains.
- Identify DNS servers.
- Retrieve DNS records.
- Identify mail servers.
- Collect information during reconnaissance.
- Troubleshoot DNS resolution problems.

## 3. Installation

Nslookup is available through the `dnsutils` package on Kali Linux.

```bash
sudo apt update
sudo apt install dnsutils -y
```

Verify installation:

```bash
nslookup -version
```

## 4. Basic Commands and Their Description

| No. | Command | Description |
|---|---|---|
| 1 | `nslookup example.com` | Finds the IP address of a domain. |
| 2 | `nslookup google.com` | Performs a DNS lookup for Google. |
| 3 | `nslookup -type=A example.com` | Finds IPv4 address records. |
| 4 | `nslookup -type=AAAA example.com` | Finds IPv6 address records. |
| 5 | `nslookup -type=MX example.com` | Finds mail server records. |
| 6 | `nslookup -type=NS example.com` | Finds name server records. |
| 7 | `nslookup -type=TXT example.com` | Retrieves text-based DNS records. |
| 8 | `nslookup -type=SOA example.com` | Retrieves Start of Authority records. |
| 9 | `nslookup -type=CNAME www.example.com` | Checks canonical name records. |
| 10 | `nslookup 8.8.8.8` | Performs a reverse DNS lookup. |
| 11 | `nslookup example.com 8.8.8.8` | Queries Google's public DNS server. |
| 12 | `nslookup example.com 1.1.1.1` | Queries Cloudflare's public DNS server. |
| 13 | `nslookup -debug example.com` | Displays detailed DNS query information. |
| 14 | `nslookup -timeout=5 example.com` | Sets the query timeout to five seconds. |
| 15 | `nslookup -retry=2 example.com` | Sets the number of DNS query retries. |

## 5. Information That Can Be Collected
- Domain IP addresses (IPv4 and IPv6).
- DNS server addresses.
- Mail server details.
- Name server information.
- CNAME records.
- TXT records.
- SOA records.
- Reverse DNS information.
- DNS response and query status.

## 6. Analysis and Findings

Analyze the collected DNS information:

1. Identify the IP addresses associated with the domain.
2. Examine the name servers responsible for DNS resolution.
3. Identify mail servers using MX records.
4. Check TXT records for email security configurations.
5. Examine CNAME records for domain aliases.
6. Compare responses from different DNS servers.

**