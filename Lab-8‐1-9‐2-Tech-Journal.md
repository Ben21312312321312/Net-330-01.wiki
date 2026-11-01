<html><body>
<!--StartFragment--><html><head></head><body><h1><span>NET-330 Tech Journal – OSPF and BGP</span></h1><h2><span>Lab 8-1: Configuring OSPF</span></h2><h3><span>What Is OSPF?</span></h3><p><span>OSPF (Open Shortest Path First) is a dynamic routing protocol used to exchange routes between routers within the same network or autonomous system. It automatically learns routes and selects the best path based on cost.</span></p><h3><span>Steps to Configure OSPF</span></h3><p><strong><span>1. Configure Router Interfaces</span></strong></p><p><span>Before enabling OSPF, make sure the router interfaces have IP addresses and are enabled.</span></p><pre><code><span>enable
configure terminal
interface GigabitEthernet0/0
ip address 172.16.10.1 255.255.255.252
no shutdown
exit</span></code></pre><p><strong><span>2. Enable OSPF</span></strong></p><pre><code><span>router ospf 1</span></code></pre><p><span>The number </span><code><span>1</span></code><span> is the OSPF process ID. It identifies the local OSPF process and does not need to match between routers.</span></p><p><strong><span>3. Advertise Connected Networks</span></strong></p><pre><code><span>network 172.16.10.0 0.0.0.3 area 0
network 172.16.0.0 0.0.0.3 area 0</span></code></pre><ul><li><p><code><span>network</span></code><span> selects interfaces that participate in OSPF.</span></p></li><li><p><code><span>0.0.0.3</span></code><span> is the wildcard mask for a </span><code><span>/30</span></code><span> network.</span></p></li><li><p><code><span>area 0</span></code><span> identifies the OSPF backbone area.</span></p></li></ul><p><strong><span>4. Advertise a Default Route (If Needed)</span></strong></p><p><span>First, configure a default static route:</span></p><pre><code><span>ip route 0.0.0.0 0.0.0.0 192.168.2.1</span></code></pre><p><span>Then advertise it through OSPF:</span></p><pre><code><span>router ospf 1
default-information originate</span></code></pre><p><span>This allows other OSPF routers to learn the default route.</span></p><h3><span>OSPF Verification Commands</span></h3>
Command | Purpose
-- | --
show ip ospf neighbor | Checks OSPF neighbor relationships
show ip route | Displays learned routes
show ip protocols | Shows routing protocol settings
show ip interface brief | Checks interface IPs and status
show ip ospf interface | Displays OSPF interface information
ping [IP] | Tests connectivity

<h3><span>Key Takeaways</span></h3><p><span>OSPF is useful for automatically sharing routes between internal routers, while BGP connects different autonomous systems. Both protocols require working interfaces and proper routing configurations.</span></p><p><span>The most useful troubleshooting commands are </span><code><span>show ip route</span></code><span>, </span><code><span>show ip ospf neighbor</span></code><span>, </span><code><span>show ip bgp summary</span></code><span>, and </span><code><span>ping</span></code><span>.</span></p><p><span>In our labs, we used OSPF for the Burlington and Montreal internal networks and BGP to connect our company to the Vermont ISP, Pacific ISP, Partner Company, and Customer Company.</span></p></body></html><!--EndFragment-->
</body>
</html>