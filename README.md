# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info
<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/c7d177f5-646e-4bd4-a967-82476d627e11" />

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/2eb3517e-bfe2-48c4-a4d7-27a9b1bcb888" />

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/e4344534-2a7e-4247-a9d5-8f190e5ab72d" />

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/28be4051-e2e5-4767-b473-b77e4e488831" />


## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
