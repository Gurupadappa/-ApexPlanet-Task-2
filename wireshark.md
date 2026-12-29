# Wireshark – Network Packet Analysis

## 1. What is Wireshark?

Wireshark is an open-source network protocol analyzer used to capture and inspect network packets. It helps understand communication between devices and identify suspicious network activity.

## 2. Why is Wireshark Used?

- Capture network traffic.
- Analyze HTTP, FTP and DNS packets.
- Identify communication between hosts.
- Examine TCP connections.
- Troubleshoot network problems.
- Detect suspicious network activities.
- Understand unencrypted network communication.

## 3. Installation

```bash
sudo apt update
sudo apt install wireshark -y
```

Launch Wireshark:

```bash
wireshark
```

List available network interfaces:

```bash
ip a
```

Verify installation:

```bash
wireshark --version
```

## 4. Basic Commands and Filters

Wireshark uses display filters to identify specific packets.

| No. | Filter / Command | Description |
|---|---|---|
| 1 | `wireshark` | Opens the Wireshark graphical interface. |
| 2 | `wireshark -i eth0` | Starts capturing on eth0. |
| 3 | `tshark -D` | Lists available capture interfaces. |
| 4 | `tshark -i eth0` | Captures packets on eth0. |
| 5 | `tshark -i eth0 -w capture.pcap` | Saves captured packets to a PCAP file. |
| 6 | `tshark -r capture.pcap` | Reads a saved capture file. |
| 7 | `http` | Displays HTTP packets. |
| 8 | `ftp` | Displays FTP packets. |
| 9 | `dns` | Displays DNS packets. |
| 10 | `tcp` | Displays TCP packets. |
| 11 | `udp` | Displays UDP packets. |
| 12 | `ip.addr == 192.168.56.102` | Displays packets involving a specific IP. |
| 13 | `tcp.flags.syn == 1` | Displays TCP packets with the SYN flag set. |
| 14 | `tcp.port == 21` | Displays FTP-related TCP port traffic. |
| 15 | `http.request.method == "POST"` | Displays HTTP POST requests. |

**Note:** Commands 7–15 are Wireshark display filters, not terminal commands. Enter them in the display filter bar.

## 5. Information That Can Be Collected

- Source and destination IP addresses.
- Source and destination ports.
- Communication protocols.
- DNS queries and responses.
- HTTP requests and responses.
- FTP communication details.
- TCP connection information.
- Packet timestamps.
- Packet sizes.
- Unencrypted application data.
- Suspicious traffic patterns.

## 6. Analysis and Findings

1. Capture traffic using the correct network interface.
2. Apply HTTP, FTP and DNS display filters.
3. Examine source and destination addresses.
4. Inspect TCP SYN packets and connection behavior.
5. Identify unencrypted communication.
6. Examine unusual traffic patterns.

**Findings:**
- HTTP and FTP may transmit information without encryption.
- Unencrypted FTP traffic can expose usernames and passwords.
- DNS traffic reveals domain lookup activity.
- Unusual TCP traffic may indicate scanning or connection flooding.

**Practical Note:** Capture FTP authentication traffic only in your isolated lab using test credentials. Modern encrypted protocols may not expose readable application data.

## 7. Security Recommendations

- Prefer HTTPS over HTTP.
- Use SFTP or FTPS instead of unencrypted FTP.
- Avoid transmitting passwords in plaintext.
- Monitor unusual network traffic.
- Use secure DNS configurations.
- Protect captured PCAP files because they may contain sensitive information.

## 8. Conclusion

Wireshark is an important network analysis tool used to capture and inspect packets. It helps security professionals understand network communication, identify unencrypted traffic, and investigate suspicious activities.