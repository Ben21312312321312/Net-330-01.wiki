# Tech Journal Assignment 3 – NAT Configuration

## Lab 5-1: Static NAT

### Overview
Static NAT maps one private IP address to one public IP address. This allows devices outside the local network to access an internal server without using its private IP address.

### Setting NAT Interfaces

First, identify which router interface connects to the private network and which connects to the public network.

```cisco
enable
configure terminal
interface fastethernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

- **ip nat inside:** Identifies the private network interface.
- **ip nat outside:** Identifies the public-facing interface.

### Configuring Static NAT

Example: Translate private IP `10.0.0.2` to public IP `50.0.0.1`.

```cisco
ip nat inside source static 10.0.0.2 50.0.0.1
```

This creates a permanent mapping between the two addresses.

### Verification and Troubleshooting

```cisco
show ip nat translations
show ip nat statistics
show ip interface brief
show ip route
```

To test Static NAT, ping the public IP from an outside PC or open the server's webpage using its public address.

If it fails, check the inside/outside interfaces, routing, server gateway, and IP addresses.

---

## Lab 5-2: NAT PAT (Port Address Translation)

### Overview
PAT allows multiple private devices to share a single public IP address. It uses different port numbers to keep track of each connection. This is useful when a network has many devices but only a limited number of public IP addresses.

### Step 1: Configure NAT Interfaces

```cisco
enable
configure terminal
interface fastethernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

### Step 2: Create a Public IP Pool

```cisco
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

This creates a pool named `test` containing one public IP address.

### Step 3: Create an Access List

```cisco
access-list 1 permit 192.168.0.0 0.0.0.255
```

This allows devices on the `192.168.0.0/24` network to use PAT.

For multiple networks, add additional permit statements:

```cisco
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
```

### Step 4: Enable PAT Overload

```cisco
ip nat inside source list 1 pool test overload
```

The `overload` keyword allows multiple private devices to share the same public IP address.

### Step 5: Verify PAT

```cisco
show ip nat translations
show ip nat statistics
```

The NAT translation table displays the private IP, public IP, destination IP, and port or ICMP identifiers used for each connection.

### Using Simulation Mode in Packet Tracer

1. Switch from **Realtime** to **Simulation** mode.
2. Open **Edit Filters** and select the protocols you want to monitor, such as ICMP, TCP, or HTTP.
3. Generate traffic by pinging a server or opening a webpage.
4. Click **Capture/Forward** to follow packets through the network.
5. Click a packet to examine its source and destination IP addresses before and after NAT.

Simulation Mode helps visualize how packets travel through routers and how NAT changes their addressing information.

### Troubleshooting Tips

- Verify that the inside and outside NAT interfaces are correctly assigned.
- Check that the access list includes the correct private networks.
- Confirm that the public IP pool is configured correctly.
- Make sure `overload` is included when configuring PAT.
- Check routing and default gateways.
- Generate traffic before checking the NAT translation table because dynamic entries can expire.

---

## Key Takeaways

**Static NAT:** One private IP maps to one public IP. Best for servers that need to be accessible from outside the network.

**PAT:** Multiple private IPs share one public IP using different port numbers. Best for allowing many internal devices to access external networks.

**Most useful command:**

```cisco
show ip nat translations
```

This command helps verify that NAT is translating addresses correctly.