# Tech Journal Assignment 2

This Tech Journal covers useful commands, concepts, and troubleshooting notes from Labs 3-3, 4-1, and 5-1. The goal is to have a quick reference that I can use during future networking labs.

---

# Lab 3-3 – DHCP Server in Packet Tracer

## Creating DHCP Pools

In Packet Tracer, DHCP pools can be created by going to:

**Server → Services → DHCP**

For each pool, configure:

- Pool Name
- Default Gateway
- DNS Server
- Starting IP Address
- Subnet Mask
- Maximum Number of Users

Make sure the **DHCP Service is turned ON**.

## Working with ServerPool

Packet Tracer may include a default pool called `serverPool`. A DHCP pool determines what IP addresses and network information will be automatically assigned to clients.

Example settings:

```text
Pool Name: Clinic
Default Gateway: 10.20.0.1
DNS Server: 10.20.6.11
Start IP Address: 10.20.0.10
Subnet Mask: 255.255.254.0
```

## IP Helper Address

When the DHCP server is on a different subnet from the client, the router needs to forward DHCP requests.

Example:

```bash
enable
configure terminal
interface vlan 10
ip helper-address 10.20.6.10
exit
```

The `ip helper-address` command points the VLAN toward the DHCP server.

## Useful DHCP Troubleshooting

Check the client's configuration:

```text
ipconfig /all
```

Check router interfaces:

```bash
show ip interface brief
```

Test connectivity:

```text
ping <IP-address>
```

If DHCP does not work, check:

- DHCP service is ON
- Correct DHCP pool
- Correct subnet mask
- Correct default gateway
- `ip helper-address`
- VLAN configuration

---

# Lab 4-1 – Cisco Multilayer Switch

## Console Access to Cisco MLS

The CLI can be used to configure a Cisco multilayer switch.

Enter privileged EXEC mode:

```bash
enable
```

Enter configuration mode:

```bash
configure terminal
```

Useful commands for checking the switch:

```bash
show running-config
show ip interface brief
show vlan brief
show interfaces status
```

## Clear Configuration from Cisco Catalyst

Before rebuilding a switch configuration, the existing configuration may need to be cleared.

Useful commands include:

```bash
erase startup-config
```

or:

```bash
write erase
```

After clearing the configuration, reload the switch:

```bash
reload
```

When asked whether to save the current configuration, make sure you do not save the configuration you are trying to remove.

---

# Lab 5-1 – Network in Packet Tracer

## Overview

In this lab, I built a small enterprise network for a healthcare facility. The network included a 3650 multilayer switch, core switches, edge switches, VLANs, DHCP, and DNS.

The VLANs included:

- VLAN 10 – Clinic
- VLAN 20 – Visitor
- VLAN 30 – Office
- VLAN 40 – Counseling
- VLAN 1 – Servers/default network

## Creating VLANs

Example:

```bash
enable
configure terminal

vlan 10
name Clinic
exit

vlan 20
name Visitor
exit

vlan 30
name Office
exit

vlan 40
name Counseling
exit
```

Verify the VLANs:

```bash
show vlan brief
```

## Configuring Access Ports

Access ports connect end devices to a specific VLAN.

Example:

```bash
interface fa0/3
switchport mode access
switchport access vlan 10
```

Multiple interfaces can be configured at once:

```bash
interface range fa0/3 - 8
switchport mode access
switchport access vlan 10
```

## Configuring Trunk Ports

Trunk ports allow VLAN traffic to travel between switches.

Example:

```bash
interface fa0/1
switchport mode trunk
```

Verify trunks with:

```bash
show interfaces trunk
```

## Inter-VLAN Routing

The 3650 multilayer switch was used to route traffic between VLANs.

Enable routing:

```bash
ip routing
```

Example VLAN interface:

```bash
interface vlan 10
ip address 10.20.0.1 255.255.254.0
no shutdown
exit
```

Check the interfaces with:

```bash
show ip interface brief
```

## DHCP Relay

Because the DHCP server was on VLAN 1, the other VLANs needed DHCP relay.

Example:

```bash
interface vlan 10
ip helper-address 10.20.6.10
```

This was repeated for the other client VLANs.

## DNS

The DNS server was configured in Packet Tracer under:

**Server → Services → DNS**

DNS service must be turned **ON**.

A records were created for the DNS and DHCP servers. Clients could then use DNS names instead of only IP addresses.

DNS can be tested from a PC with:

```text
nslookup <hostname>
```

## Useful Troubleshooting Commands

```bash
show vlan brief
show interfaces trunk
show interfaces switchport
show ip interface brief
show running-config
ping <IP-address>
```

On a PC:

```text
ipconfig /all
```

## Issue I Ran Into

One issue I encountered was that my Clinic PC received a valid DHCP address but could not ping its gateway or the servers. I checked the VLAN interface, trunk ports, and switchport configuration.

Commands that helped were:

```bash
show interfaces trunk
show interfaces switchport
show ip interface brief
```

The configurations were correct, but I eventually found that the PC was physically connected to the wrong switch port. After connecting the PC to the correct VLAN 10 access port, communication worked.

## Key Takeaways

These labs helped me understand how DHCP, VLANs, multilayer switching, trunking, DNS, and inter-VLAN routing work together. I also learned that checking both the configuration and the physical connections is important when troubleshooting a network.