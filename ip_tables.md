# iptables – Firewall Configuration

## 1. What is iptables?

iptables is a Linux command-line firewall utility used to control incoming, outgoing, and forwarded network traffic using predefined rules.

It helps administrators allow or block packets based on IP addresses, ports, and protocols.

## 2. Why is iptables Used?

- Control network traffic.
- Allow or block specific ports.
- Restrict unauthorized connections.
- Filter incoming and outgoing packets.
- Protect network services.
- Reduce unauthorized network access.
- Implement basic firewall policies.

## 3. Installation

On Kali Linux, iptables is generally available by default.

```bash
sudo apt update
sudo apt install iptables -y
```

Verify installation:

```bash
sudo iptables --version
```

## 4. Basic Commands and Their Description

| No. | Command | Description |
|---|---|---|
| 1 | `sudo iptables -L` | Lists existing firewall rules. |
| 2 | `sudo iptables -L -n -v` | Displays rules with numeric addresses and packet counters. |
| 3 | `sudo iptables -S` | Displays firewall rules in command format. |
| 4 | `sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT` | Allows incoming TCP traffic on port 80. |
| 5 | `sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT` | Allows incoming SSH traffic. |
| 6 | `sudo iptables -A INPUT -p tcp --dport 23 -j DROP` | Blocks incoming Telnet traffic. |
| 7 | `sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT` | Allows incoming HTTPS traffic. |
| 8 | `sudo iptables -A INPUT -s 192.168.56.102 -j ACCEPT` | Allows traffic from a specified source IP. |
| 9 | `sudo iptables -A INPUT -s 192.168.56.102 -j DROP` | Blocks traffic from a specified source IP. |
| 10 | `sudo iptables -A INPUT -p icmp -j DROP` | Blocks incoming ICMP traffic. |
| 11 | `sudo iptables -D INPUT -p tcp --dport 23 -j DROP` | Deletes a matching Telnet blocking rule. |
| 12 | `sudo iptables -F` | Deletes all rules from the filter tables. |
| 13 | `sudo iptables -P INPUT DROP` | Sets the default incoming traffic policy to DROP. |
| 14 | `sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` | Allows established and related connections. |
| 15 | `sudo iptables-save` | Displays the current firewall rules in save format. |

**Important:** Apply allow rules for established connections, loopback traffic, and necessary management access before setting a DROP policy. A careless rule can disconnect your SSH session.

## 5. Information That Can Be Collected

- Existing firewall rules.
- Allowed network connections.
- Blocked network connections.
- Source and destination IP addresses.
- TCP and UDP port restrictions.
- Default firewall policies.
- Packet and byte counters.
- Network traffic filtering behavior.

## 6. Analysis and Findings

1. Examine existing firewall rules.
2. Identify allowed and blocked ports.
3. Apply a test rule to block a selected port.
4. Verify the rule using `iptables -L -n -v`.
5. Test the port from another lab machine using Nmap.
6. Compare the scan results before and after applying the rule.

**Findings:**
- Firewall rules control which traffic can reach a system.
- DROP rules silently discard matching packets.
- ACCEPT rules permit matching traffic.
- Proper firewall configuration reduces unnecessary network exposure.

## 7. Security Recommendations

- Follow a default-deny firewall policy where appropriate.
- Allow only required ports and services.
- Restrict SSH access to trusted systems.
- Remove unnecessary firewall rules.
- Review firewall configurations regularly.
- Save firewall rules persistently.
- Monitor firewall logs and packet counters.
- Test firewall rules before deploying them.

## 8. Conclusion

iptables is a useful Linux firewall management tool that controls incoming, outgoing, and forwarded network traffic. It helps protect systems by allowing authorized connections and blocking unwanted network access.