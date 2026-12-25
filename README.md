# Project 001 — OSPF Routing Lab

## Project Overview
Designed, configured, and troubleshot a multi-router network using Cisco Packet Tracer and OSPF dynamic routing.

## Project Status
Completed — December 2026

## Tools and Technologies
- Cisco Packet Tracer 9.2.0
- Cisco IOS CLI
- Cisco 2911 Routers
- Cisco 2960 Switches
- OSPFv2
- IPv4

## Network Architecture
- 3 routers
- 3 switches
- 3 workstations
- 3 LAN subnets
- 2 point-to-point subnets
- Single-area OSPF (Area 0)

## IP Addressing

| Network | CIDR | Purpose |
|---|---|---|
| 192.168.10.0 | /24 | LAN 1 |
| 192.168.20.0 | /24 | LAN 2 |
| 192.168.30.0 | /24 | LAN 3 |
| 10.0.12.0 | /30 | R1–R2 |
| 10.0.23.0 | /30 | R2–R3 |

## Skills Demonstrated
- IPv4 addressing and subnetting
- Cisco IOS configuration
- Dynamic routing
- OSPF neighbor adjacencies
- Passive-interface configuration
- Routing table analysis
- Network troubleshooting
- Ping and traceroute verification

## Troubleshooting

### Issue 1: OSPF Failed to Start
Identified that Router3's interfaces had not been configured and enabled. Corrected the interface configuration and established OSPF connectivity.

### Issue 2: Incorrect Interface Assignment
Identified a mismatch between Router3's physical cabling and logical IP configuration. Reassigned the LAN IP address and passive-interface setting to the correct interface.

## Results
- Successful OSPF neighbor adjacencies
- Dynamic route learning
- Successful inter-network communication
- Verified end-to-end connectivity
- Completed traceroute across all three routers

## Author
James Crum II
U.S. Army Veteran | CompTIA Tech+ Certified
IT and Networking Student

Part of the 691 IT & Networking Lab portfolio.
