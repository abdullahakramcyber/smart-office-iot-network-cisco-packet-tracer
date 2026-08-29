# Smart Office IoT Network - Cisco Packet Tracer

A Smart Office IoT Network designed and simulated using Cisco Packet
Tracer. The project demonstrates enterprise networking concepts including
VLANs, trunking, Inter-VLAN routing, OSPF, DHCP, DNS, network services,
ACL-based security, and IoT device integration.

## 📌 Overview

The Smart Office IoT Network is a network simulation project that
represents a structured office environment with multiple departments,
network devices, servers, and IoT devices.

The network is designed using VLAN-based segmentation to separate
different departments and control communication between network segments.

Inter-VLAN routing is implemented to allow controlled communication
between VLANs, while OSPF provides dynamic routing between routers.

The project also includes network services such as DHCP, DNS, Web, and
Email services. Access Control Lists (ACLs) are used to demonstrate
basic network traffic control and security.

IoT devices are integrated into the network to demonstrate how smart
devices can communicate within a modern office network.

## 🎯 Objectives

The main objectives of this project are:

- Design and simulate a Smart Office network
- Implement VLAN-based network segmentation
- Configure trunk connections between switches
- Implement Inter-VLAN routing
- Configure OSPF for dynamic routing
- Configure DHCP for automatic IP address assignment
- Configure DNS services
- Configure Web services
- Configure Email services
- Implement ACL-based traffic control
- Integrate IoT devices into the network
- Test communication between different network segments
- Understand practical enterprise networking concepts

## 🏢 Smart Office Network

The simulated network represents a modern office environment containing
multiple departments and network resources.

The network can include:

- Administrative users
- Staff users
- Management users
- Servers
- IoT devices
- Network infrastructure
- Wireless devices

VLANs are used to logically separate these different groups.

## ✨ Key Features

### 1. VLAN Segmentation

VLANs are used to divide the network into separate logical networks.

VLAN segmentation provides:

- Better network organization
- Reduced broadcast domains
- Improved security
- Department-level separation
- Better traffic management

Each department can operate within its own VLAN while communication
between VLANs can be controlled through Layer 3 routing.

---

### 2. 802.1Q Trunking

Trunk links are used to carry traffic from multiple VLANs between
network devices.

802.1Q trunking allows multiple VLANs to share a single physical
connection while keeping their traffic logically separated.

---

### 3. Inter-VLAN Routing

Inter-VLAN routing is implemented to allow communication between
different VLANs when required.

The routing process allows devices in different departments to
communicate while maintaining VLAN-based network segmentation.

General communication flow:

```text
VLAN 10
   │
   │
   ▼
Layer 3 Routing
   │
   ▼
VLAN 20
