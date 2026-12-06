# VendorHub Network Design

## Overview

VendorHub Network Design is a simulated enterprise network built using Cisco Packet Tracer. The project demonstrates how network segmentation, VLANs, inter-VLAN routing and access control can be used to organize and secure the network infrastructure of a business management system.

## Network Architecture

The network consists of four separate VLANs:

| VLAN | Name | Network |
|---|---|---|
| 10 | Vendors | 192.168.10.0/24 |
| 20 | Admin | 192.168.20.0/24 |
| 30 | Database | 192.168.30.0/24 |
| 40 | Application | 192.168.40.0/24 |

## Technologies and Equipment

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- VLAN configuration
- 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN routing
- Access Control Lists (ACLs)
- IPv4 addressing and subnetting

## Network Features

- Separate vendor, administrator, application and database segments.
- Inter-VLAN communication through router-on-a-stick.
- Controlled access to the database network.
- Static IP addressing.
- Network connectivity testing using ICMP (ping).

## Traffic Flow

Vendors and administrators communicate with the application server. The application server handles database requests rather than allowing users to access the database directly.

## Network Topology

![VendorHub Network Topology](screenshots/network-topology.png)

## Testing

The network was tested using ICMP ping to verify connectivity between devices and across VLANs.

## Project Files

- `VendorHub_Network_Topology.pkt` – Cisco Packet Tracer simulation.
- `screenshots/` – Network topology and connectivity test screenshots.

## Learning Outcomes

This project provided practical experience in network segmentation, VLAN configuration, trunking, inter-VLAN routing, IP addressing, network troubleshooting and basic network security.

## Author

Morgan Etuna

Computer Science Student | Networking and Cloud Computing Enthusiast