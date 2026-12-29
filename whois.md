# WHOIS – Domain Reconnaissance

## 1. What is WHOIS?

WHOIS is a query and response protocol used to retrieve publicly available information about registered domain names and IP addresses.

It provides details about domain registration, registrar information, registration dates, name servers, domain status, and other registration-related information.

WHOIS is commonly used during the reconnaissance phase of penetration testing to collect information about a target domain.

## 2. Why is WHOIS Used?

WHOIS is used by cybersecurity professionals for:

- Collecting domain registration information.
- Identifying the domain registrar.
- Finding domain creation and expiration dates.
- Identifying authoritative name servers.
- Checking domain registration status.
- Gathering publicly available registrant information.
- Identifying potentially suspicious or recently registered domains.
- Supporting passive reconnaissance during security assessments.

## 3. Installation

WHOIS can be installed on Kali Linux using the following commands.

**Update package repositories:**

```bash
sudo apt update
```

**Install WHOIS:**

```bash
sudo apt install whois -y
```

**Verify installation:**

```bash
whois --version
```

## 4. Basic Commands and Their Description

Replace `example.com` with a domain you own or are authorized to investigate.

| Sl. No. | Command | Description |
|---|---|---|
| 1 | `whois example.com` | Retrieves complete available WHOIS information about a domain. |
| 2 | `whois -H example.com` | Displays WHOIS output without legal disclaimers and notices. |
| 3 | `whois -h whois.iana.org example.com` | Queries a specified WHOIS server. |
| 4 | `whois -h whois.verisign-grs.com example.com` | Queries the Verisign WHOIS server for applicable domains. |
| 5 | `whois -h whois.iana.org com` | Retrieves information about the `.com` top-level domain. |
| 6 | `whois -I example.com` | Queries the WHOIS server using an IDN-aware approach where supported. |
| 7 | `whois -v example.com` | Enables verbose output where supported. |
| 8 | `whois -p 43 example.com` | Specifies port 43 for the WHOIS connection. |
| 9 | `whois -r example.com` | Performs a minimal lookup by disabling recursive lookups. |
| 10 | `whois -R example.com` | Disables referral following. |
| 11 | `whois -a example.com` | Searches all available databases supported by the WHOIS client. |
| 12 | `whois -i admin example.com` | Searches using an administrative contact attribute where supported by the server. |
| 13 | `whois -i tech example.com` | Searches using a technical contact attribute where supported. |
| 14 | `whois -i person "John Smith"` | Searches for a person record where supported by the registry. |
| 15 | `whois 8.8.8.8` | Retrieves publicly available registration information for an IP address. |

**Note:** WHOIS server options and query attributes vary across implementations and registries. Some commands may return limited results, reject the query, or be unsupported. RDAP may be used as an alternative where WHOIS information is unavailable.

## 5. Information That Can Be Collected

A WHOIS lookup may provide the following information:

| Information | Description |
|---|---|
| Domain Name | Registered domain name. |
| Registrar | Organization managing the domain registration. |
| Registrant | Domain owner information, if publicly available. |
| Creation Date | Date when the domain was registered. |
| Expiration Date | Date when the domain registration expires. |
| Updated Date | Date of the last registration update. |
| Name Servers | Servers responsible for DNS information. |
| Domain Status | Current registration status of the domain. |
| Administrative Contact | Administrative contact information, if available. |
| Technical Contact | Technical contact information, if available. |
| Registrant Organization | Organization associated with the domain, if disclosed. |
| Registrar WHOIS Server | WHOIS server provided by the registrar. |
| DNSSEC Status | Indicates whether DNSSEC is enabled, when reported. |
| Registry Information | Details provided by the domain registry. |

## 6. Analysis and Findings

After performing a WHOIS lookup, the collected information can be analyzed to understand the domain's registration details and infrastructure.

**Analysis:**

1. Identify the domain registrar and registration authority.
2. Check the domain creation date to understand its registration history.
3. Examine the expiration date to identify potential domain expiry risks.
4. Identify the name servers associated with the domain.
5. Review domain status codes to understand its registration state.
6. Check whether registrant information is publicly exposed or protected.
7. Examine DNSSEC information, if available.

**Findings:**

- WHOIS helps collect domain registration information without directly scanning the target server.
- Name server information provides useful details for further DNS reconnaissance.
- Recently registered domains may require additional investigation.
- Hidden registrant information does not necessarily indicate malicious activity.
- WHOIS results may be incomplete because of privacy protection and registry restrictions.

**Practical Observation:** Record the actual results obtained from your WHOIS commands. Do not assume that every domain exposes all registration details.

## 7. Security Recommendations

- Enable domain privacy protection to prevent unnecessary exposure of personal information.
- Use strong authentication for domain registrar accounts.
- Enable multi-factor authentication wherever available.
- Monitor domain registration and expiration dates.
- Regularly review domain registration details.
- Protect administrative and technical contact information.
- Enable DNSSEC to help protect against DNS response manipulation.
- Monitor suspicious domain registrations that imitate organizational domains.
- Maintain proper access controls for domain management.
- Keep registrar account recovery information updated.

## 8. Conclusion

WHOIS is an important passive reconnaissance tool used in cybersecurity assessments.

It helps security professionals collect publicly available domain registration details, identify registrars, examine name servers, and understand domain ownership information.

The information collected through WHOIS can support further reconnaissance activities and help organizations identify potential information exposure risks.