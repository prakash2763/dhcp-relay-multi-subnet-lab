# DHCP Relay Configuration Across Multiple Subnets

## Project Overview

This project demonstrates DHCP Relay configuration in a multi-subnet network using Cisco networking devices in a lab environment.

The objective is to enable DHCP clients in different network segments to obtain IP configuration from a centralized DHCP server.

## Network Topology

The lab consists of:

- HR Department – 2 client PCs
- Sales Department – 2 client PCs
- Two routers (R1 and R2)
- Separate LAN subnets
- Inter-router connectivity
- DHCP Relay configuration

## Technologies & Concepts

- Cisco IOS CLI
- DHCP and DHCP Relay
- `ip helper-address`
- IPv4 addressing and subnetting
- Static routing / routing table verification
- Client IP configuration
- Network troubleshooting

## Implementation

1. Designed a multi-subnet network topology.
2. Configured router interfaces and IP addressing.
3. Configured DHCP services on the designated router.
4. Configured DHCP Relay on the remote router.
5. Verified connectivity and DHCP address assignment from client PCs.

## Verification

- Checked router interface configuration.
- Verified routing table entries.
- Checked DHCP client IP address, subnet mask, and default gateway.
- Confirmed DHCP address assignment across the remote subnet.

## Learning Outcome

This lab helped me understand how DHCP Relay forwards DHCP client requests between different IP subnets when the DHCP server is located on another network.

## Project Type

Hands-on Networking Lab | Portfolio Project
