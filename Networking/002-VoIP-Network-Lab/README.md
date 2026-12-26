## Project Overview
Designed, configured, and tested a Voice over Internet Protocol (VoIP) network using Cisco Packet Tracer.

**Status:** Completed — December 2026

## Tools and Technologies
- Cisco Packet Tracer 9.2.0
- Cisco 2811 Router
- Cisco 2960 Switch
- Two Cisco 7960 IP Phones
- Cisco Unified Communications Manager Express (CME)
- Dynamic Host Configuration Protocol (DHCP)
- Skinny Client Control Protocol (SCCP)
- Trivial File Transfer Protocol (TFTP)

## Network Configuration

| Setting | Value |
|---|---|
| Network | 192.168.50.0/24 |
| Default Gateway | 192.168.50.1 |
| DHCP Option 150 | 192.168.50.1 |
| Phone IP Addresses | 192.168.50.2, 192.168.50.3 |
| Telephone Extensions | 1001, 1002 |
| SCCP Port | TCP 2000 |
| Voice VLAN | 1 |

## Skills Demonstrated
- IP telephone deployment
- DHCP server configuration
- DHCP Option 150
- Voice VLAN configuration
- Cisco call controller configuration
- Telephone extension assignment
- Network troubleshooting
- Call establishment verification

## Troubleshooting
Initially, neither IP phone appeared in the router's DHCP binding table. Configured the switch's phone-facing ports for voice connectivity and verified successful automatic IP address assignment on the router.

## Results
- Both phones obtained IP addresses.
- Both telephone extensions were assigned.
- Successful simulated call established from extension 1001 to extension 1002.
- Both phone displays confirmed a connected call.

## Visual Documentation

### Initial Network Topology
![Network Topology](screenshots/1.png)

### DHCP Address Verification
![DHCP Verification](screenshots/2.png)

### Call Controller Configuration
![CME Configuration](screenshots/3.png)

### Successful VoIP Call
![Connected Call](screenshots/4.png)

## Project File
[Download Packet Tracer Lab](002-VoIP-Network-Lab.pkt)

## Author
James Crum II

U.S. Army Veteran | CompTIA Tech+ Certified | IT and Networking Student
