# Advent of Cyber 2026 – Day 20: Port Scanning and Network Reconnaissance

## Introduction

Day 20 focused on network reconnaissance and port scanning using Nmap (Network Mapper), one of the most widely used tools in network security and penetration testing.

Through the Wareville power-grid scenario, I explored how security professionals identify open ports, discover running services, detect software versions, retrieve service banners, investigate UDP services and understand port knocking.

The exercise demonstrated how seemingly ordinary network services can reveal valuable information about a target system, including software details, exposed services and potentially restricted communication channels.

The main objective was to investigate the Wareville power-grid server and discover how Techo maintained access to the grid infrastructure.

## 1. Understanding Port Scanning

A port is a logical communication endpoint that allows applications and services to exchange information over a network.

Port scanning is the process of examining a target system to determine which ports are open, closed or filtered.

A useful analogy is an apartment building:

- Each apartment door represents a port.
- The occupants represent services running on the system.
- Knocking on a door represents sending a network probe.
- A response indicates something about the state of that port.

Port scanning helps security professionals understand which services are accessible and identify possible security weaknesses.

### Understanding TCP and UDP

Two important transport-layer protocols encountered in this exercise were TCP and UDP.

**TCP (Transmission Control Protocol)**

TCP is connection-oriented. It establishes a connection between communicating systems before exchanging application data.

It provides reliable and ordered delivery of data.

**UDP (User Datagram Protocol)**

UDP is connectionless. It sends datagrams without establishing a TCP-style connection.

It has lower communication overhead, but determining whether a UDP port is open can be more difficult because a service may not respond to every probe.

This difference is important when interpreting Nmap results.

## 2. Introduction to Nmap

Nmap, short for Network Mapper, is a network discovery and security auditing tool.

It helps security professionals:

- Discover active hosts.
- Identify open ports.
- Determine which services are running.
- Detect service versions.
- Identify potential security weaknesses.
- Investigate network exposure.

Nmap is useful during reconnaissance because it provides information about the network services available on a target.

## 3. Step 1: Performing a Default TCP Scan

The first task was to perform a basic scan against the Wareville power-grid server.

Command:

```bash
nmap 10.129.151.88
```

By default, Nmap scans the 1,000 most commonly used TCP ports.

The results identified four open ports:

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 80/tcp | Open | HTTP |
| 3000/tcp | Open | PPP (Nmap's initial guess) |
| 8080/tcp | Open | HTTP-proxy (Nmap's initial guess) |

### Understanding the results

The output showed that the target was reachable and had several accessible network services.

However, the service names displayed by Nmap were initial guesses based on conventional port assignments.

For example, port 3000 was initially identified as PPP, but subsequent investigation revealed that it was running Techo-Relay.

This demonstrates why service identification should not rely entirely on default port numbers.

## 4. Scanning All TCP Ports

A default scan does not examine every possible TCP port.

To perform a full TCP port scan, the following command was used:

```bash
nmap -p- 10.129.151.88
```

The `-p-` option instructs Nmap to scan all 65,535 TCP ports.

The full scan revealed an additional port:

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 80/tcp | Open | HTTP |
| 1225/tcp | Filtered | Slinkysearch (initial guess) |
| 3000/tcp | Open | PPP (initial guess) |
| 8080/tcp | Open | HTTP-proxy (initial guess) |

### Understanding filtered ports

Port 1225 appeared as filtered.

A filtered port means Nmap cannot establish whether the port is open or closed because network filtering prevents a conclusive response.

In this exercise, port 1225 was the hidden control channel protected by a firewall rule.

This was an important discovery because it showed that a port could be present in the target's network configuration without being directly accessible.

## 5. Step 2: Investigating the Web Dashboard on Port 80

The next step involved examining the web service running on port 80.

Command:

```bash
curl http://10.129.151.88
```

Alternatively, the dashboard could be opened in a web browser.

The HTTP service displayed the Power Grid Operations Dashboard.

An important part of the investigation was examining the page source rather than relying only on the visible interface.

The page source contained the following message:

"grid relay still broadcasting on UDP 40311, kill it later"

This message provided an important reconnaissance clue.

It indicated that another service was broadcasting over UDP port 40311.

### Why reviewing page source matters

Web applications may expose information through their HTML source code that is not immediately visible on the rendered page.

Security professionals should understand how to inspect application responses and source code when conducting authorised assessments.

This exercise demonstrated how information gathered from one service can guide the investigation of another.

## 6. Step 3: Service and Version Detection

After identifying the accessible TCP ports, the next task was to determine what software was running on port 8080.

Command:

```bash
nmap -sV -p 8080 10.129.151.88
```

### Understanding the options

- `-sV`: Enables service and version detection.
- `-p 8080`: Limits the scan to port 8080.

The result identified:

```text
8080/tcp open http GridManager 1.6.1
```

The service was identified as GridManager version 1.6.1.

### Why version detection matters

Identifying a software version helps security professionals investigate whether the installed software has known vulnerabilities.

Outdated software may contain security weaknesses that have already been documented publicly.

A tester can use the identified product and version to investigate relevant vulnerability advisories and CVEs.

However, identifying an outdated version does not automatically prove that the system is exploitable. Further authorised validation would be required.

This is why service and version detection are important parts of reconnaissance.

## 7. Step 4: Banner Grabbing with Netcat

The next task involved investigating the service running on port 3000.

Instead of relying on Nmap's initial service identification, Netcat was used to connect directly to the port.

Command:

```bash
nc 10.129.151.88 3000
```

The service returned a banner identifying itself as:

```text
Techo-Relay v3.1
```

The banner described the service as a crew-only communications daemon and indicated that credentials had been dumped from the communications relay.

### Understanding banner grabbing

Banner grabbing is a technique used to collect information directly from a network service.

When a connection is established, some services automatically return identifying information.

This information may include:

- Application or service name.
- Software version.
- Server information.
- System details.
- Configuration information.
- Potentially sensitive information accidentally exposed by the service.

### Why banner grabbing matters

Service banners can help security professionals identify technologies and versions that may require further investigation.

However, exposing too much information through banners can also assist attackers during reconnaissance.

Organisations should minimise unnecessary information disclosure.

## 8. Step 5: UDP Scanning

The web dashboard revealed that a Grid Relay Beacon was broadcasting over UDP port 40311.

The next task was to investigate that service.

Command:

```bash
sudo nmap -sU -sV -sC -p 40311 10.129.151.88
```

### Understanding the options

- `sudo`: Runs Nmap with elevated privileges.
- `-sU`: Performs a UDP scan.
- `-sV`: Enables service and version detection.
- `-sC`: Runs Nmap's default script set.
- `-p 40311`: Scans the specified UDP port.

The result identified:

```text
40311/udp open unknown
```

The service response included:

```text
GRID RELAY BEACON
Wareville Power-Grid Relay Frequency 40311
```

The response also contained a port-knock sequence.

### Why UDP scanning is different

UDP does not use the TCP three-way handshake.

Because UDP services may not respond to probes, Nmap sometimes cannot confidently determine whether a port is open or filtered.

This can make UDP scanning slower and its results less definitive.

The exercise demonstrated how a service can still reveal useful information through its responses.

## 9. Step 6: Understanding Port Knocking

Port knocking is a firewall technique that uses a specific sequence of connection attempts to trigger a firewall rule.

A firewall daemon monitors incoming connection attempts and looks for a predefined sequence.

When the correct sequence is received, the firewall may temporarily allow access to a previously restricted port.

### The Wareville port-knocking sequence

The Grid Relay Beacon revealed the following sequence:

```text
24 → 12 → 2026
```

The exercise required the ports to be contacted in exactly that order.

The commands were:

```bash
nmap -Pn -n -p 24 10.129.151.88 && nmap -Pn -n -p 12 10.129.151.88 && nmap -Pn -n -p 2026 10.129.151.88
```

### Understanding the options

- `-Pn`: Skips host discovery and treats the target as online.
- `-n`: Disables DNS resolution.
- `-p`: Specifies the port to probe.
- `&&`: Executes the next command only if the previous command succeeds.

The order was important because the knock daemon expected the specified sequence.

### Why port knocking is used

Port knocking can provide an additional layer of access control by keeping services hidden until a recognised sequence is received.

However, it should not replace strong authentication, firewall policies or other security controls.

## 10. Step 7: Accessing the Hidden Control Channel

After completing the port-knocking sequence, the next task was to verify whether port 1225 had become accessible.

Command:

```bash
nmap -p 1225 10.129.151.88
```

The expected result was:

```text
1225/tcp open
```

Netcat was then used to connect to the newly accessible service:

```bash
nc 10.129.151.88 1225
```

The service returned a banner indicating:

```text
TECHO'S RELAY UNLOCKED - ACCESS OK
```

This confirmed that the hidden control channel had become accessible after the correct port-knocking sequence.

The exercise demonstrated how reconnaissance, service identification, banner grabbing and port knocking can work together to reveal a previously restricted service.

## 11. Consolidated Command Reference

| Command | Purpose |
|---|---|
| `nmap TARGET` | Default TCP port scan |
| `nmap -p- TARGET` | Full TCP port scan |
| `nmap -sV -p PORT TARGET` | Service and version detection |
| `curl http://TARGET` | Retrieve a web server response |
| `nc TARGET PORT` | Connect to a TCP service |
| `sudo nmap -sU -p PORT TARGET` | UDP port scan |
| `sudo nmap -sU -sV -sC -p PORT TARGET` | UDP scan with service detection and default scripts |
| `nmap -Pn -n -p PORT TARGET` | Port probe without host discovery or DNS resolution |

These commands should only be used against systems you own or have explicit permission to assess.

## 12. Security Lessons and Defensive Considerations

The exercise highlighted several security considerations.

### Exposed network services

Every accessible service potentially increases the attack surface.

Organisations should regularly review which services are exposed and disable unnecessary ones.

### Outdated software

Running outdated software can introduce avoidable security risks.

Administrators should maintain an inventory of installed software and apply security updates.

### Information disclosure

Service banners and web page source code can reveal details about internal infrastructure.

Sensitive information should never be exposed unnecessarily.

### Firewall configuration

Firewalls should restrict access to sensitive services and allow only the network traffic required for legitimate operations.

### Authentication and access control

Hidden services should still enforce strong authentication and authorisation.

Port knocking alone should not be considered sufficient protection for sensitive infrastructure.

## 13. Key Takeaways

- Nmap is an essential tool for network discovery and port scanning.
- Default scans examine the 1,000 most commonly used TCP ports.
- The `-p-` option scans all TCP ports.
- Service detection helps identify applications running behind open ports.
- Version detection helps identify potentially outdated software.
- Netcat can be used for banner grabbing and direct service interaction.
- TCP and UDP have different communication mechanisms.
- UDP scanning can produce less definitive results.
- Port knocking uses an ordered sequence of connection attempts to trigger firewall access rules.
- Reconnaissance findings should guide further investigation.

## Conclusion

Day 20 strengthened my understanding of network reconnaissance and the importance of identifying exposed services before attempting further security assessments.

I gained practical experience with Nmap for TCP and UDP scanning, service and version detection, and Netcat for banner grabbing.

The most interesting part of the exercise was discovering how information from the web dashboard revealed the UDP beacon, which subsequently exposed the port-knocking sequence needed to reach the hidden control channel.

It demonstrated how individual reconnaissance findings can connect to form a larger picture of a target's network infrastructure.

**Day 20 completed – Advent of Cyber 2026.**
