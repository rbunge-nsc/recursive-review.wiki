<html>
<body>
<!--StartFragment--><p style="margin: 12px; box-sizing: border-box; display: block; margin-block: 1em; margin-inline: 0px; color: rgb(45, 59, 69); overflow-wrap: break-word; font-family: LatoWeb, &quot;Lato Extended&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">When you create a<span> </span><a title="Virtual Private Cloud (VPC)" href="https://canvas.seattlecolleges.edu/courses/35940/pages/virtual-private-cloud-vpc" data-api-endpoint="https://canvas.seattlecolleges.edu/api/v1/courses/35940/pages/virtual-private-cloud-vpc" data-api-returntype="Page" style="color: rgb(0, 83, 149); text-decoration: underline;">Virtual Private Cloud (VPC</a>) in AWS, you will assign a block of addressing to this VPC called a "CIDR block". "CIDR" is short for Classless Inter-Domain Routing. To understand Classless Inter-Domain Routing, it helps to compare it to the previous system, which was "classful". </p><p style="margin: 12px; box-sizing: border-box; display: block; margin-block: 1em; margin-inline: 0px; color: rgb(45, 59, 69); overflow-wrap: break-word; font-family: LatoWeb, &quot;Lato Extended&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">In the early days of IPv4 addressing, publicly routable IP address belonged to one of three classes:</p>
Class | Address Range
-- | --
A | 0.0.0.0 - 127.0.0.255
B | 128.0.0.0 - 191.0.0.255
C | 192.0.0.0 - 223.0.0.255

<p style="margin: 12px; box-sizing: border-box; display: block; margin-block: 1em; margin-inline: 0px; color: rgb(45, 59, 69); overflow-wrap: break-word; font-family: LatoWeb, &quot;Lato Extended&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">To sum up, AWS uses CIDR addresses because this system has been in majority use for almost 30 now. The AWS use of CIDR blocks is to be expected. However, the historical perspective above does give some insight into how CIDR came to be needed in the first place. Also, the chart just above gives a handy guide to sizing your AWS VPCs and subnets to match the number of virtual machines and other IP-based resources you really intend to operate. </p><!--EndFragment-->
</body>
</html>When you create a [Virtual Private Cloud (VPC](https://canvas.seattlecolleges.edu/courses/35940/pages/virtual-private-cloud-vpc)) in AWS, you will assign a block of addressing to this VPC called a "CIDR block". "CIDR" is short for Classless Inter-Domain Routing. To understand Classless Inter-Domain Routing, it helps to compare it to the previous system, which was "classful". 

In the early days of IPv4 addressing, publicly routable IP address belonged to one of three classes:

Class	Address Range
A	0.0.0.0 - 127.0.0.255
B	128.0.0.0 - 191.0.0.255
C	192.0.0.0 - 223.0.0.255
The Internet was far smaller during the period of classful addressing (1981-1993) so the routers connecting the Internet had fewer addresses to choose from. Also, networking equipment - like all computing equipment - was far slower in that era, so anything that could speed processing time was an advantage. With classful IP addressing, it was possible to determine address class by just examining the first few leading bits of each address. (To see this better, convert the decimal numbers to binary with a programming calculator). 

Class	Address Range	Leading Bits
A	0.0.0.0 - 127.0.0.255	0
B	128.0.0.0 - 191.0.0.255	10
C	192.0.0.0 - 223-0.0.255	110
As the Internet grew in popularity, classful IP addressing posed some problems. For one thing, the number of available host addresses in a classful network is inflexible. Class C networks are too small for many purposes. Class A and B networks may be too large. Also, because many networks needed to aggregate unrelated address spaces to get enough addresses for their hosts, routing tables become overly complicated. With Class A, B, and C networks, subnets were fixed at 8 bits, 16 bits, and 24 bits of network addressing space respectively. This meant the Class A, B, and host address spaces on these networks were set at 24 bits, 16 bit, and 8 bits respectively as well. See the chart below for details on the available host addresses under the classful system.

Class	Address Range	Network Bits	Host Bits	Available Host Addresses per Network
A	0.0.0.0 - 127.0.0.255	8	24	16,777,214
B	128.0.0.0 - 191.0.0.255	16	16	65,534
C	192.0.0.0 - 223-0.0.255	24	8	254
To simplify routing tables and to provide more granular choices for host address ranges, classful routing was supplanted by CIDR. CIDR allows any number of network bits from 0 to 32, specified by a "/" in front of the number. The number of host bits is 32 minus the network bits, or 32 - the "/" number. The chart below illustrates what these CIDR numbers do for network sizes, in the size ranges specifically relevant to AWS VPCs.

CIDR Number	Network Bits	Host Bits	Available Host Addresses per Network
/16	16	16	65,534
/17	17	15	32,766
/18	18	14	16,382
/19	19	13	8,190
/20	20	12	4,094
/21	21	11	2,046
/22	22	10	1,022
/23	23	9	510
/24	24	8	254
/25	25	7	126
/26	26	6	62
/27	27	5	30
/28	28	4	14
To sum up, AWS uses CIDR addresses because this system has been in majority use for almost 30 now. The AWS use of CIDR blocks is to be expected. However, the historical perspective above does give some insight into how CIDR came to be needed in the first place. Also, the chart just above gives a handy guide to sizing your AWS VPCs and subnets to match the number of virtual machines and other IP-based resources you really intend to operate.