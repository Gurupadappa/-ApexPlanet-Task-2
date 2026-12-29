# hping3 – Network Traffic Analysis

## 1. What is hping3?

hping3 is a command-line network packet generator and analyzer. It allows users to create customized TCP, UDP and ICMP packets for network testing and security analysis.

## 2. Why is hping3 Used?

- Generate customized network packets.
- Test network connectivity.
- Analyze TCP responses.
- Examine firewall behavior.
- Understand TCP flags.
- Study SYN flood traffic in controlled environments.
- Troubleshoot network communication.

## 3. Installation

```bash
sudo apt update
sudo apt install hping3 -y
```

Verify installation:

```bash
hping3 --version
```

## 4. Basic Commands and Their Description

Use only your isolated lab target and low-rate traffic for testing.

| No. | Command | Description |
|---|---|---|
| 1 | `hping3 -h` | Displays available options. |
| 2 | `hping3 -c 4 192.168.56.102` | Sends four TCP packets. |
| 3 | `hping3 -S -p 80 -c 4 192.168.56.102` | Sends four TCP SYN packets to port 80. |
| 4 | `hping3 -A -p 80 -c 4 192.168.56.102` | Sends TCP ACK packets to port 80. |
| 5 | `hping3 -F -p 80 -c 4 192.168.56.102` | Sends TCP FIN packets. |
| 6 | `hping3 -R -p 80 -c 4 192.168.56.102` | Sends TCP RST packets. |
| 7 | `hping3 -P -p 80 -c 4 192.168.56.102` | Sends TCP PSH packets. |
| 8 | `hping3 -U -p 80 -c 4 192.168.56.102` | Sends TCP URG packets. |
| 9 | `hping3 -2 -p 53 -c 4 192.168.56.102` | Sends UDP packets to port 53. |
| 10 | `hping3 -1 -c 4 192.168.56.102` | Sends ICMP packets. |
| 11 | `hping3 -S -p 22 -c 5 192.168.56.102` | Tests TCP SYN responses on SSH port. |
| 12 | `hping3 -S -p 443 -c 5 192.168.56.102` | Tests TCP SYN responses on HTTPS port. |
| 13 | `hping3 -S -p 80 -c 5 -i u500000 192.168.56.102` | Sends five SYN packets with a 500 ms interval. |
| 14 | `hping3 -S -p 80 -c 10 -i u100000 192.168.56.102` | Sends ten SYN packets with a 100 ms interval. |
| 15 | `hping3 -S -p 80 -c 5 -V 192.168.56.102` | Displays verbose packet information. |

## 5. Information That Can Be Collected

- TCP response flags.
- Destination port responses.
- Network reachability.
- Packet transmission details.
- Response time.
- Packet loss.
- Firewall filtering behavior.
- TCP connection behavior.
- Differences between open and filtered ports.

## 6. Analysis and Findings

1. Examine responses to TCP SYN packets.
2. Identify SYN-ACK, RST and other responses.
3. Compare responses across different ports.
4. Observe how firewalls handle test packets.
5. Capture the generated traffic using Wireshark.
6. Examine repeated SYN requests and their responses.

**Findings:**
- SYN-ACK generally indicates an open TCP port.
- RST generally indicates a closed TCP port.
- No response may indicate filtering or packet loss.
- Repeated SYN traffic helps demonstrate the behavior of SYN flood attacks.

**SYN Flood Concept:**

```text
Attacker                 Target
   |                       |
   |------ SYN ----------->|
   |<----- SYN-ACK --------|
   |                       |
   |  No final ACK          |
   |                       |
   |  Half-open connection |
```

A SYN flood attempts to exhaust server resources by creating many incomplete TCP connections.

## 7. Security Recommendations

- Configure SYN flood protection.
- Use firewall filtering.
- Enable appropriate connection rate limits.
- Monitor unusual SYN traffic.
- Keep network devices updated.
- Use intrusion detection and prevention systems.
- Monitor half-open TCP connections.

## 8. Conclusion

hping3 is a useful network testing tool for generating customized packets and examining network responses. It helps security professionals understand TCP behavior, firewall responses, and SYN flood attacks.

**Disclaimer:** Do not generate flood traffic against public systems or networks. Perform controlled traffic experiments only in your isolated lab.