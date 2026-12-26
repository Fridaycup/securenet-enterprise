# SecureNet Enterprise
### Corporate Network Infrastructure & Security Lab

A corporate network infrastructure project developed using Cisco Packet Tracer, focused on network segmentation, inter-VLAN routing, infrastructure services and network security.

## Overview

SecureNet Enterprise simulates a corporate network environment designed to organize communication between departments, centralize infrastructure services and implement network access control.

The project integrates switching, routing, firewall policies and network services into a segmented enterprise architecture.

## Project Objectives

- Implement logical network segmentation using VLANs.
- Enable inter-VLAN routing.
- Centralize DHCP and DNS services.
- Implement access control using ACLs.
- Integrate a Cisco ASA 5505 firewall.
- Configure NAT/PAT for external connectivity.
- Validate network communication and security policies.

## Network Segmentation

| VLAN | Department | Network |
|---|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | Finance | 192.168.30.0/24 |
| 40 | Guests | 192.168.40.0/24 |
| 50 | Servers | 192.168.50.0/24 |

## Technologies & Components

- Cisco Packet Tracer
- Cisco Catalyst 3560 Multilayer Switch
- Cisco Access Switches
- Cisco ASA 5505 Firewall
- VLANs and 802.1Q Trunking
- Inter-VLAN Routing
- DHCP and DHCP Relay
- DNS and HTTP
- Access Control Lists (ACLs)
- NAT/PAT

## Security Architecture

The infrastructure uses logical segmentation and access control policies to restrict communication between network segments.

The guest network is isolated from internal departmental networks, while permitted services remain accessible according to the configured policies.

## Validation

The project includes practical tests covering:

- Inter-VLAN connectivity.
- Guest network isolation.
- DHCP address assignment.
- DNS and HTTP services.
- NAT/PAT translations.
- External network connectivity.

## Project Environment

This is a simulated laboratory environment developed in Cisco Packet Tracer for educational and technical development purposes.


## Author

**Computer Networks Student | Cybersecurity & Network Infrastructure Enthusiast**

Currently developing technical knowledge in Computer Networks, with a strong interest in cybersecurity, network infrastructure, routing, switching and network security.

Focused on applying academic knowledge through practical projects, laboratory simulations and technical documentation.

This project represents part of my learning journey in network engineering and cybersecurity.

