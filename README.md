University Campus Network (Cisco Packet Tracer)

A segmented university campus network built and tested in Cisco Packet Tracer. It uses departmental VLANs, router-on-a-stick inter-VLAN routing, centralized DHCP and DNS, an internal web server, ACL-based traffic filtering and NAT/PAT to a simulated ISP.

The network has seven VLANs (Admin, IT, Students, Faculty, Servers, Guest and Management), each with its own /24 subnet. Students cannot reach the Admin or IT networks, and Guests can use DNS only. Clients reach a simulated Internet address through NAT overload on the campus router.

Files

docs/University_Campus_Network_Technical_Documentation.pdf - full technical documentation
project/University_Network.pkt - Packet Tracer project file
configs/R1.txt - router R1 configuration
configs/ISP.txt - simulated ISP router configuration
configs/SW1.txt - switch SW1 configuration
configs/SW2.txt - switch SW2 configuration
images/topology.png - network topology screenshot

How to open

Install Cisco Packet Tracer and open project/University_Network.pkt.

Author

Anaslj-21
