# Centralized DHCP Server Implementation with DHCP Relay

## Project Overview

This project demonstrates a centralized DHCP server implementation across four different department networks using Cisco routers in a PNETLab network simulation environment.

A centralized DHCP service is configured on Router R2. DHCP Relay (IP Helper Address) is implemented on remote department routers to forward DHCP requests to the central server.

Static routing is configured to provide routes to the remote department networks.

## Objectives

- Build a multi-router network topology.
- Configure IPv4 addressing on router interfaces.
- Implement a centralized DHCP server.
- Create separate DHCP pools for four departments.
- Configure DHCP Relay using `ip helper-address`.
- Configure static routes.
- Verify automatic IP allocation on Windows clients.

## Network Topology

The simulated network consists of:

- 5 Routers (R1, R2, R3, R4, R5)
- 4 Windows client machines
- 4 Department networks
- 1 Centralized DHCP server configured on R2

### Department Networks

| Department | Router | Client |
|---|---|---|
| Sales | R1 | Win-1 |
| HR | R3 | Win-2 |
| Management | R4 | Win-3 |
| Production | R5 | Win-4 |

### IP Addressing Table

| Department | Network | Subnet Mask | Default Gateway |
|---|---|---|---|
| Sales | 1.0.0.0 | 255.0.0.0 | 1.0.0.1 |
| HR | 29.0.0.0 | 255.0.0.0 | 29.0.0.1 |
| Management | 129.23.0.0 | 255.255.0.0 | 129.23.0.1 |
| Production | 212.25.0.0 | 255.255.0.0 | 212.25.0.1 |

### Router-to-Router Addressing

| Connection | Router IP Addresses |
|---|---|
| R1 - R2 | 172.50.0.1 / 172.50.0.2 |
| R2 - R3 | 12.0.0.1 / 12.0.0.2 |
| R2 - R4 | 222.215.0.1 / 222.215.0.2 |
| R2 - R5 | 62.0.0.1 / 62.0.0.2 |

## Technologies and Concepts

- Cisco Router Configuration
- IPv4 Addressing
- DHCP (Dynamic Host Configuration Protocol)
- DHCP Relay Agent
- IP Helper Address
- Static Routing
- DNS Configuration
- Windows IP Configuration
- PNETLab

## Configuration Summary

### 1. Centralized DHCP Server

Router R2 is configured with four DHCP pools:

- SALES
- HR
- MGMT
- PRODUCTION

Each pool provides the appropriate network address, default gateway and DNS server (8.8.8.8).

### 2. DHCP Relay Configuration

Configured IP Helper Addresses on the department routers:

| Router | DHCP Relay Destination |
|---|---|
| R1 | 172.50.0.2 |
| R3 | 12.0.0.1 |
| R4 | 222.215.0.1 |
| R5 | 62.0.0.1 |

### 3. Static Routing

Configured static routes on R2 to reach the four department networks through their respective next-hop routers.

## Implementation Steps

1. Created the network topology in PNETLab.
2. Connected five routers and four Windows clients.
3. Configured IPv4 addresses on router interfaces.
4. Configured DHCP pools on the central router R2.
5. Excluded reserved IP addresses from DHCP allocation.
6. Configured DHCP Relay using IP Helper Addresses.
7. Configured static routes on R2.
8. Enabled DHCP on the Windows client machines.
9. Verified client IP configurations using `ipconfig /all`.

## Verification Results

The following DHCP assignments were observed:

| Client | Assigned IP | Default Gateway |
|---|---|---|
| Win-1 (Sales) | 1.0.0.6 | 1.0.0.1 |
| Win-2 (HR) | 29.0.0.7 | 29.0.0.1 |
| Win-3 (Management) | 129.23.0.7 | 129.23.0.1 |
| Win-4 (Production) | 212.25.0.6 | 212.25.0.1 |

All four client screenshots show DHCP enabled and dynamically assigned network configuration.

## Screenshots

### Network Topology
![Network Topology](topology/network-topology.png)

### Router Configurations

Configuration evidence is available in the `screenshots/` directory.

### Client DHCP Verification

Windows `ipconfig /all` screenshots demonstrate automatic IP allocation for all four department clients.

## Learning Outcomes

- Understanding centralized DHCP architecture.
- Configuring DHCP pools on Cisco routers.
- Understanding DHCP Relay Agent operation.
- Implementing IP Helper Addresses.
- Configuring static routing.
- Understanding IPv4 network addressing.
- Verifying DHCP allocation on Windows clients.
- Practising multi-router network troubleshooting.

## Project Classification

**Type:** CCNA Hands-on Network Simulation Lab  
**Platform:** PNETLab

This project was completed as a practical networking exercise and is not a production network deployment.

## Future Improvements

- Perform end-to-end ping tests between department networks.
- Verify DHCP lease allocation and renewal.
- Add VLAN segmentation using managed switches.
- Implement OSPF dynamic routing as an alternative to static routes.
- Document complete connectivity and troubleshooting results.

---

**Author:** Your Name  
**Project:** Centralized DHCP Relay Network  
**Focus:** CCNA | Networking | IT Support | Network Administration
