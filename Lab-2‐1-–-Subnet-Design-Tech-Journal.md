In this lab, I worked with Cisco switches and learned how to navigate the different CLI modes, create VLANs, configure access and trunk ports, and configure multiple interfaces at the same time. Cisco devices have several command modes, and I could tell which mode I was in based on the prompt. Switch> represents User EXEC mode, Switch# represents Privileged EXEC mode, Switch(config)# represents Global Configuration mode, and Switch(config-if)# represents Interface Configuration mode. Some of the main commands I used to navigate were:

enable
configure terminal
exit
end

I also learned how to create and name VLANs. The VLAN number identifies the actual VLAN, while the name makes it easier to understand its purpose. For example, VLAN 100 was used for FacStaff and VLAN 110 was used for Students.

configure terminal
vlan 100
name FacStaff
exit

vlan 110
name Student
exit

I could check that the VLANs were created and see which ports were assigned to them by using:

show vlan brief

Another important part of the lab was configuring access ports. Access ports connect end-user devices to a specific VLAN. Instead of configuring every port individually, I used the interface range command to configure several ports at once. For example, ports 4–12 were assigned to VLAN 100, while ports 13–20 were assigned to VLAN 110.

interface range fa0/4-12
switchport mode access
switchport access vlan 100
exit

interface range fa0/13-20
switchport mode access
switchport access vlan 110
exit

I also configured trunk ports between the switches. A trunk allows traffic from multiple VLANs to travel over one connection between switches. The trunk ports were configured to use 802.1Q and allow VLANs 100, 110, 130, and 140.

interface fa0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit

After configuring the trunks, I used the following command to verify that they were working:

show interfaces trunk

Overall, this lab helped me understand how VLANs are created and assigned to switch ports, how access and trunk ports work differently, and how the interface range command can make configuring multiple ports much faster. I also became more comfortable navigating Cisco CLI modes and using verification commands to check my configuration.