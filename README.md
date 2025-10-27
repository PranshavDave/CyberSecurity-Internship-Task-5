🧠 Task 5 – Wireshark Network Capture and Analysis

🎯 Objective
Capture live network packets and identify basic protocols and traffic types.


⚙️ Steps Performed

Opened Wireshark and selected the active Wi-Fi interface.
Started live capture and browsed multiple websites to generate network activity.
Captured for 3–4 minutes while monitoring traffic.
Applied protocol filters such as dns, tcp, tls, quic, icmpv6, and igmpv3.
Stopped the capture and exported results as wireshark-Scan.pcap (trimmed to the first 3000 packets for upload).

🌐 Protocols Observed
Protocol	Description	Observation
DNS	Resolves domain names to IP addresses.	Queries sent to DNS servers.
TCP	Provides reliable, ordered data transmission.	Multiple TCP handshakes captured.
TLS	Encrypts HTTPS traffic for secure communication.	Secure sessions with web servers.
QUIC	UDP-based, encrypted protocol for faster web browsing.	Used by Chrome/Edge for HTTPS.
ICMPv6	Diagnostic and control protocol for IPv6.	Echo and neighbor-discovery packets.
IGMPv3	Manages multicast group memberships (IPv4).	Periodic multicast reports captured.

🧾 Summary
Wireshark successfully captured and analyzed real-time network activity.
The identified DNS, TCP, TLS, QUIC, ICMPv6, and IGMPv3 packets show how multiple protocols operate together across different OSI layers to enable secure and efficient communication.
The trimmed capture demonstrates modern encrypted traffic patterns typical of web browsing.

📦 File Notes
The original capture exceeded GitHub’s upload size limits.
Only the first 3000 packets were exported to create a smaller file, network_capture.pcap, which still contains all observed protocols and representative traffic data.
