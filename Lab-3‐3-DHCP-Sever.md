# DHCP in Packet Tracer

## Creating DHCP Pools

To configure DHCP in Packet Tracer, I first added a Generic Server and renamed it **DHCP-01**. I gave the server a static IP address so that other devices would always know where to reach the DHCP service.

To configure DHCP, I went to:

**DHCP-01 → Services → DHCP → Service On**

I then created a separate DHCP pool for each VLAN. Each pool needs the correct default gateway, starting IP address, subnet mask, and maximum number of users.

For example, my FacStaff pool used:

- Default Gateway: `10.34.1.1`
- Start IP Address: `10.34.1.20`
- Subnet Mask: `255.255.255.0`
- DNS Server: `0.0.0.0`
- TFTP Server: `0.0.0.0`

After entering the information, I clicked **Add** to create the pool.

## Working With serverPool

Packet Tracer automatically creates a DHCP pool called `serverPool`. This is the default pool and cannot be deleted.

In this lab, I used `serverPool` for the **Management VLAN (VLAN 1)**. I changed its settings to match my Management network.

My configuration included:

- Default Gateway: `10.9.16.1`
- Start IP Address: `10.9.16.100`
- Subnet Mask: `255.255.255.0`
- Maximum Users: `100`

The DHCP server itself used the static IP address `10.9.16.2`.

## Testing the DHCP Server

To test DHCP, I connected a workstation directly to the East Core Switch on VLAN 1. I configured the switch port as an access port:

    enable
    configure terminal
    interface fa0/4
    switchport mode access
    switchport access vlan 1
    no shutdown
    end

On the workstation, I went to:

**Desktop → IP Configuration → DHCP**

The workstation automatically received an IP address from `serverPool`, which confirmed that the DHCP server was working.

## Configuring DHCP Relay

DHCP requests are broadcasts, and broadcasts normally cannot cross a router. Since the DHCP server was on VLAN 1, devices on VLANs 100, 110, 130, and 140 needed DHCP Relay to reach it.

On the East Core Switch, I configured `ip helper-address` on each VLAN interface. The helper address points to the DHCP server at `10.9.16.2`.

    enable
    configure terminal

    interface vlan 100
    ip helper-address 10.9.16.2
    exit

    interface vlan 110
    ip helper-address 10.9.16.2
    exit

    interface vlan 130
    ip helper-address 10.9.16.2
    exit

    interface vlan 140
    ip helper-address 10.9.16.2
    exit

    end
    write memory

I did not need an `ip helper-address` on VLAN 1 because the DHCP server was directly connected to that VLAN.

## Configuring Clients to Use DHCP

After DHCP Relay was configured, I changed the PCs and laptops from static addressing to DHCP.

On each device I went to:

**Desktop → IP Configuration → DHCP**

The devices then automatically received their:

- IP address
- Subnet mask
- Default gateway

The address they received depended on which VLAN they were connected to.

## Verifying DHCP

I verified DHCP by checking that devices received addresses from the correct DHCP pools. I then used `ping` to make sure devices could communicate with their gateways and devices on other VLANs.

For example:

    ipconfig
    ping 10.9.16.1
    ping 10.34.1.3

Successful pings confirmed that the DHCP server, DHCP Relay, VLAN configuration, and inter-VLAN routing were working correctly.