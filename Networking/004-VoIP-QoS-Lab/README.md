# Project 004 — Interoffice VoIP & Quality of Service

## Project Overview

Designed, configured, and troubleshot a two-site
enterprise voice and data network with centralized
telephone services and Quality of Service (QoS)
policies using Cisco Packet Tracer.

## Equipment

- Two Cisco 2811 Routers
- Two Cisco 2960-24TT Switches
- Two Cisco 7960 IP Phones
- Two PCs

## Network Addressing

| Location | VLAN | Purpose | Network |
|---|---|---|---|
| Headquarters | 10 | Data | 192.168.10.0/24 |
| Headquarters | 20 | Voice | 192.168.20.0/24 |
| Branch | 30 | Data | 192.168.30.0/24 |
| Branch | 40 | Voice | 192.168.40.0/24 |
| Interoffice WAN | N/A | Transit | 10.0.0.0/30 |

## Technical Skills Demonstrated

- Static routing
- Voice and data VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-stick
- Centralized IP telephony
- Dynamic Host Configuration Protocol (DHCP)
- Quality of Service (QoS)
- Differentiated Services Code Point (DSCP)
- Low Latency Queuing (LLQ)
- Modular Quality of Service Command-Line Interface (MQC)
- Traffic classification and policy verification

## Results

- Successful interoffice call between extensions 1001 and 1002
- Successful remote phone registration
- Zero packet loss during final PC-to-PC connectivity testing
- QoS output policies configured on both routers
- EF-marked test packets successfully classified in both directions
- 30% priority bandwidth allocation configured

## Testing Limitations

DSCP classification was verified using deliberately
marked test packets. Actual voice quality and priority
queuing performance under congestion were not measured.

## Status

Completed — December 2026
