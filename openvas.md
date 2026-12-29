# OpenVAS – Vulnerability Scanning

## 1. What is OpenVAS?

OpenVAS (Open Vulnerability Assessment Scanner) is a vulnerability scanning solution provided as part of Greenbone Vulnerability Management (GVM).

It scans systems to identify known security weaknesses, outdated software, and potentially vulnerable services.

## 2. Why is OpenVAS Used?

- Identify known system vulnerabilities.
- Detect outdated software and services.
- Assess network security.
- Identify potential misconfigurations.
- Classify vulnerabilities by severity.
- Generate vulnerability assessment reports.

## 3. Installation

Install GVM on Kali Linux:

```bash
sudo apt update
sudo apt install gvm -y
```

Set up GVM and download initial feeds:

```bash
sudo gvm-setup
```

Start GVM services:

```bash
sudo gvm-start
```

Check the installation:

```bash
sudo gvm-check-setup
```

Check GVM status:

```bash
sudo gvm-stop
sudo gvm-start
```

**Note:** Initial setup and feed synchronization can take considerable time. Follow the setup instructions displayed in the terminal, including any generated administrator credentials.

## 4. Basic Commands and Their Description

| No. | Command | Description |
|---|---|---|
| 1 | `sudo apt update` | Updates package information. |
| 2 | `sudo apt install gvm -y` | Installs Greenbone Vulnerability Management. |
| 3 | `gvm-setup` | Initializes GVM and downloads required feeds. |
| 4 | `gvm-check-setup` | Checks whether GVM is configured correctly. |
| 5 | `gvm-start` | Starts GVM services. |
| 6 | `gvm-stop` | Stops GVM services. |
| 7 | `sudo systemctl status gvmd` | Checks the manager service status. |
| 8 | `sudo systemctl status ospd-openvas` | Checks the OpenVAS scanner service. |
| 9 | `sudo systemctl status gsad` | Checks the web interface service. |
| 10 | `sudo ss -lntp` | Displays listening network ports. |

**Performing a vulnerability scan through the web interface:**

1. Start GVM using `sudo gvm-start`.
2. Open the local Greenbone web interface at the address and port displayed during startup.
3. Log in using the administrator credentials.
4. Navigate to **Configuration → Targets**.
5. Create a target using your Metasploitable2 IP address.
6. Navigate to **Scans → Tasks**.
7. Create a new scan task.
8. Select the target and an appropriate scan configuration.
9. Start the scan.
10. Open the completed report and review the findings.

## 5. Information That Can Be Collected

- Detected vulnerabilities.
- Vulnerability severity levels.
- CVE identifiers.
- Affected ports and services.
- Vulnerability descriptions.
- Potential security impacts.
- Available remediation recommendations.
- CVSS scores, where provided.
- Host and network information.

## 6. Analysis and Findings

OpenVAS classifies findings according to their severity.

| Severity | Meaning |
|---|---|
| Critical | Extremely serious security risk. |
| High | Significant security risk. |
| Medium | Moderate security risk. |
| Low | Lower-level security risk. |
| Log | Informational observation. |

**Analysis:**

1. Identify critical and high-severity findings first.
2. Examine affected services and ports.
3. Check associated CVE identifiers.
4. Review vulnerability descriptions.
5. Understand the possible security impact.
6. Follow recommended remediation steps.
7. Perform another scan after applying fixes.

**Findings:** Record the actual vulnerabilities, severity levels, affected services, and recommendations from your Metasploitable2 scan report.

## 7. Security Recommendations

- Apply available security patches.
- Update vulnerable applications and services.
- Disable unnecessary services.
- Close unused network ports.
- Follow the scanner's remediation recommendations.
- Prioritize critical and high-risk findings.
- Perform regular vulnerability assessments.
- Verify fixes through rescan testing.

## 8. Conclusion

OpenVAS is an important vulnerability assessment tool used to identify known security weaknesses in systems and networks. It helps organizations understand security risks, prioritize remediation, and improve their overall security posture.