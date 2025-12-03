Most IP addresses are public. This means each address is globally unique and discoverable by all devices and networks connected to the Internet. Public IP addresses allow for the global transmission of data from one point to another, and as thus these public IP addresses and their associated network protocols are the most defining features of the Internet.  But not all IP addresses are public. Specific ranges of IP addresses are reserved for private use only.  Private addresses allow networks to use Internet protocols while remaining isolated from the global Internet.

Private IP addresses are defined by Request for Comment (RFC) 1918. ( [https://datatracker.ietf.org/doc/html/rfc1918 Links to an external site.](https://datatracker.ietf.org/doc/html/rfc1918)[Links to an external site.](https://datatracker.ietf.org/doc/html/rfc1918)) The RFC mechanism is used by the Internet Engineering Task Force (IETF) to define network protocols. RFC 1918 is one of the more famous of these definitions.  It spells out very clearly how exactly 3 IP addresses ranges are reserved for private use. These are:
| RFC 1918 Address Ranges |
| :---: |
|10.0.0.0/8|
|172.16.0.0/12|
|192.168.0.0/16|

In more common sense terms, 10.0.0.0/8 means any address starting with "10" is private. Likewise, 172.16.0.0/12 means any address starting with "172.16" through "172.31" is private.  Finally, 192.168.0.0/16 defines all addresses starting with "192.168" as private. These numbers are likely familiar. If you have ever checked the IP addresses on any devices you use at work or on your home network, chances are all the devices belong to one of these 3 address ranges. 

Think of private IP address as similar to apartment numbers. There can be many apartment buildings in the same city - not to mention all over the world - that can have an "Apartment 101". Once you get to the correct building, the specific address Apartment 101 is informative. But sending a message long distance to a recipient at the address of only Apartment 101 will not work well. apartment numbers are a sort of private address. They work well in their own building, but not so much out in public. 

The computer being used to type this article currently has an IP address of 192.168.1.9. Chances are, thousands of other computers on the Internet have that exact same address. So why does is even work? Well, for one thing, on my local network, only this one computer has the exact address of 192.168.1.9. Other devices on my local network have similar addresses, but not that exact one. For example,

192.168.1.1          
192.168.1.3          
192.168.1.4          
192.168.1.6          
192.168.1.7          
192.168.1.8          
192.168.1.10          
192.168.1.13    

are all other devices on my local network.   Some of these are WiFi access points. Others are printers, computers, tablets, or smart TVs. They all belong to same shared private address space - 192.168.1.0/24 - but within that private space they all have unique addresses distinguishing one device from another. 

Another critical factor allowing for private IP addresses is the network protocol called Network Address Translation (NAT). NAT lets network packets swap private addresses for public addresses at the edge of a local network.  For example, to post this article to the web, the IP packets I send to the web site will swap their original source address - 192.168.1.9 - for a globally unique address like 96.120.100.181. When the web site send responses back to my computer, it sends it to the destination of 96.120.100.181. That devices translates the global public address back to my local address of 192.168.1.9.  "96.120.100.181" gets you to my local network. "192.168.1.9" gets you to my machine specifically.  (Please note: these addresses change fairly frequently, so if you think you now have a hacking target, do your worst!)

So why use NAT and IP private addresses? Two reasons, mostly. The first reason - still a very good one - is that networks can support far more devices with private IP addressing. Companies can have thousands of devices with addresses like 10.x.x.x all sharing a limited number of public addresses. Public IP addresses are in short supply and it costs money to obtain one. Private IP addresses are free. The cost benefits of private IP addresses are obvious. Secondly - and getting more important all the time - private IP addresses provide a layer of network security. At any given moment, the IP addresses on any privately addressed local network are essentially anonymous behind their network's edge router. Scanning attacks against all possible IP addresses will not get very far against private IP addresses. So cost savings plus improved security make private IP addressing a compelling design choice.  With respect to AWS network services, private IP addressing is core to the implementation of [Virtual Private Clouds (VPC)](https://canvas.seattlecolleges.edu/courses/35940/pages/virtual-private-cloud-vpc). When you set up a VPC, you get to specify a private IP address range for all your services. If you need these services to reach the global Internet, that can happen through NAT.  In this network design, AWS is just imitating common IP addressing conventions found on physical networks all over the world.