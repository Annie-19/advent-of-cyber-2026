# Day 15 – Network Traffic Analysis with Wireshark

Today, I explored network traffic analysis using **Wireshark** as part of TryHackMe's Advent of Cyber 2026.

The challenge involved investigating a simulated blackout in Wareville by analysing packet capture files and tracing the activities of the GET Bandits.

### What I learned

- **Packets:** Understanding how data is broken into smaller units and transmitted across networks.
- **IP Addresses:** Identifying source and destination devices during network communication.
- **Protocols:** Understanding HTTP, TCP and DNS and their roles in network communication.
- **Packet Captures (PCAP):** Learning how captured network traffic can help reconstruct events during an investigation.
- **Display Filters:** Using the `http` filter to isolate relevant web traffic.
- **Follow HTTP Stream:** Reconstructing HTTP conversations to inspect requests and server responses.
- **HTTP Headers:** Examining the User-Agent header to identify the software making requests.
- **Credential Analysis:** Inspecting HTTP Authorization headers and understanding how Wireshark decodes Base64 credentials.

### Tools and techniques
- Wireshark
- HTTP display filters
- Follow HTTP Stream
- HTTP request and response inspection
- Authorization header analysis

### Key takeaway

Network traffic contains valuable evidence. By filtering packets, following HTTP streams and examining request headers, analysts can identify suspicious activity and reconstruct how an attack unfolded.

**Day 15 completed!** Continuing to build my practical skills in network analysis and cybersecurity investigation.

#AdventOfCyber2026 #TryHackMe #Wireshark #NetworkSecurity #Cybersecurity #SOCAnalyst
