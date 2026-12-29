- December 29, 2026
Two Ubuntu server virtual machines have been set up in VMware on my windows machine; vft-client01 and vft-server01. For early simplicity, one user was created on both with simple "server" and "client" username. 
In order to get the two machines talking, I created a LAN segment called "vft-lab", and put both of the machines on it. Inside the machines I created static IPv4 addresses for both. 
Commands: 
- *sudo ip link set ens33 up*
- *sudo ip addr add 10.77.10.**x**/24 dev ens33*

I have used the private IP address block defined by ARIN under RFC 1918. The usable host range in 10.77.10.1-10.77.10.254, thus giving me 254 usable hosts. 
The network address is 10.77.10.0, and the broadcast address is 10.77.10.255. 
For now, I aimed to get the two machines up, running, and talking to each other. I plan on changing the schema to 192.168.x.x/24 in the future![[Pasted image 20261229113750.png]]

The IP address was set to be persistent using netplan. 
Commands: 
- *sudo nano /etc/netplan/00-installer-config.yaml*
- dhcp4 was changed to false
- Static addresses were added 
- *sudo netplan try*
- *sudo netplan apply*
![[Pasted image 20261229114448.png]]

**Testing HTTP requests and listening**: 
On the server machine I ran the commands: 
- *test_dir="$(mktemp -d)"*
- *printf 'VFT lab server is reachable\n' > "$test_dir/index.html"*
- *python3 -m http.server 8000 --bind 10.77.10.10 --directory "$test_dir"* 
Then on the client-site, I tested if the client machine is able to reach the server using:
- *"curl --connect-timeout 3 http://10.77.10.10:8000"*
![[Pasted image 20261229115334.png]]
**Current state:** The employee client and application server share one subnet. The client can reach the test web service directly. There is no inter-zone firewall enforcing which services the employee network may reach.

Next steps will be to put the devices on separate networks, as we would in a real enterprise, and create another machine acting as a firewall. This will ensure that the network is no longer flat (segmented), and we begin to establish communication rules between the machines. 

Right before installing and creating a new virtual machine for the firewall, I created two new virtual networks, on VMnet2 and VMnet3. VMnet2 (named EmployeeZone)being placed on 10.77.10.0 network and VMnet3 (named ServerZone) on 10.77.20.10. 
This aims to split the networks for more secure segmentation, and reduce the risk of horizontal traversal. 
Mac Addresses: 
- VMnet8 (NAT) - 00:0C:29:0E:9D:49 em0
- EmployeeZone - 00:0C:29:0E:9D:53 em1
- ServerZone - 00:0C:29:0E:9D:5D em2

**Firewall and Router**
I began the creation of a new Virtual Machine after downloading the DVD/ISO file of OPNsense from "https://docs.opnsense.org/manual/virtuals.html"
The default root password was changed to increase security against bruteforcing. 
![[Pasted image 20261229125825.png]]
Current IP addresses set in the Firewall. LAN em1 being the EmployeeZone and OPT1 em2 being the ServerZone