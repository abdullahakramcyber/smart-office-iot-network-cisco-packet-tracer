# 🏢 Smart Office IoT Network

A Smart Office network designed and simulated using **Cisco Packet Tracer**.
This project demonstrates practical networking concepts including VLANs,
inter-VLAN routing, DHCP, DNS, OSPF, ACLs, and IoT integration.

## 📌 Project Overview

The Smart Office IoT Network simulates a modern office network where
different departments, servers, users, and smart IoT devices are connected
through a structured and segmented network.

The network is designed to provide:

- Logical network segmentation using VLANs
- Communication between different VLANs
- Dynamic routing using OSPF
- Automatic IP configuration using DHCP
- DNS-based name resolution
- Network service availability
- Access control using ACLs
- Integration of IoT devices into the office network

The project was developed as a practical networking project to understand
how enterprise and IoT networks can be designed, configured, and
troubleshot.

## 🎯 Objectives

- Design a structured Smart Office network
- Configure VLANs for network segmentation
- Configure trunk links between switches
- Implement inter-VLAN communication
- Configure OSPF dynamic routing
- Configure DHCP services
- Configure DNS services
- Implement basic network access control
- Connect and configure IoT devices
- Test connectivity between network devices
- Practice Cisco networking and troubleshooting

## 🏗️ Network Architecture

The network consists of routers, switches, end devices, servers, and
IoT devices.

```text
                         ┌──────────────┐
                         │    Router    │
                         └──────┬───────┘
                                │
                         ┌──────▼───────┐
                         │ Core Switch  │
                         └──────┬───────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
        ┌─────▼─────┐     ┌─────▼─────┐     ┌────▼─────┐
        │  Switch 1 │     │  Switch 2 │     │ Servers  │
        └─────┬─────┘     └─────┬─────┘     └──────────┘
              │                 │
        ┌─────┼─────┐     ┌─────┼─────┐
        │     │     │     │     │     │
       VLAN  VLAN  VLAN  VLAN  VLAN  IoT

The diagram represents the general architecture. The actual topology
is available in the Cisco Packet Tracer file.

🌐 Networking Concepts
VLANs

VLANs are used to logically separate different departments and network
segments.

Benefits include:

Reduced broadcast domains
Better organization
Improved security
Easier network management
Trunking

802.1Q trunking is used to carry traffic from multiple VLANs between
network devices.

Inter-VLAN Routing

Inter-VLAN routing allows authorized communication between different
VLANs through Layer 3 routing.

OSPF

Open Shortest Path First (OSPF) is used for dynamic routing between
routers.

It allows routers to dynamically exchange routing information and
select suitable paths through the network.

DHCP

DHCP automatically provides network configuration to client devices,
including:

IP address
Subnet mask
Default gateway
DNS server
DNS

DNS provides hostname-to-IP address resolution for configured network
services.

ACL

Access Control Lists are used to control and filter network traffic
between selected network segments.

IoT

IoT devices are integrated into the network to demonstrate smart-office
connectivity and communication.

Examples may include:

Smart lights
Sensors
Smart doors
Security devices
Other connected office devices
🛠️ Technologies & Tools
Cisco Packet Tracer
Cisco Routers
Cisco Switches
IPv4
VLAN
802.1Q Trunking
Inter-VLAN Routing
OSPF
DHCP
DNS
ACL
IoT Networking
📊 Network Services

The simulated network can provide services such as:

Service	Purpose
DHCP	Automatic IP configuration
DNS	Name resolution
HTTP	Web service
Email	Internal email communication
OSPF	Dynamic routing
ACL	Traffic control
🧪 Testing & Verification

The network was tested using connectivity and Cisco Packet Tracer
verification tools.

Connectivity
ping <destination-ip>
VLAN Verification
show vlan brief
Trunk Verification
show interfaces trunk
Routing Table
show ip route
OSPF Verification
show ip ospf neighbor

The following areas should be verified:

Device-to-gateway connectivity
Inter-VLAN connectivity
Router-to-router connectivity
DHCP address assignment
DNS resolution
Server accessibility
ACL behavior
IoT device connectivity
