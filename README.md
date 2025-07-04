# NetPractice
NetPractice is part of the 42 curriculum. In this project, the exercises focus on solving networking problems to make a network run.

## Introduction
This README focuses only on subnetting and IP addressing, covering essential concepts and practical examples. It assumes prior knowledge of fundamental networking principles, including binary notation, IPv4, IPv6, LAN, and networking models like OSI and TCP/IP .

For more inquiries i could suggest these books :
- [Internet Protocol (IP) Addressing by Mahdi Saleh](https://www.studocu.com/ro/document/universitatea-politehnica-din-timisoara/comunicatii-de-date/ip-book-internet-protocol/77064771)

- [IP address management principles and practice by Timothy Rooney](https://www.miralishahidi.ir/resources/9780470585870_IP_Address_Management_Principles_and_Practice.pdf)

## Table of Contents
* [IP Addressing and Subnetting](#ip-addressing-and-subnetting)
* [Switch](#switch)
* [Router](#router)
* [Routing table](#routing-table)

<!-- *****************************Part1*******************************************-->
## IP Addressing and Subnetting
🟢An IP address consists of two key parts: the **Network ID** which identifies the network, and the **Host ID** which identifies the device within that network.
 These components form the basis connecting IP addressing and subnetting.Because of this connection, **IP addressing** and **subnetting** work together closely to optimize network structure and prevent waste of IP addresses.
* **Subnetting** : is a technique used to divide a larger IP network into smaller sub-networks (subnets), allowing for efficient use of IP address space, easier network management and improved control over traffic flow within different segments of the network.
* **IP addressing** : is the method used to assign unique IP addresses to devices on a network so they can communicate with each other also this method has two types **Classful Addressing** wich and **classless Addressing** also known as **CIDR**(Classless Inter-Domain Routing).




<!-- *****************************Part2*******************************************-->
## Switch
A switch is a device that connects multiple hosts in a LAN segment using MAC addresses.
![image](pic/pngegg.png)

<!-- *****************************Part3*******************************************-->
## Router
A router is a device that forwards data between networks using IP addresses.

![image](pic/router.png)

🚨There is a big difference between a **router** and a **home router** because a home router usually combines multiple functions into one device, such as a switch, firewall, and Wi-Fi access point.

<!-- *****************************Part4*******************************************-->
## Routing table 

Every router  has a routing table that acts as a map to determine where to send data and choose the best path.

In this project, we are only interested in two concepts related to the routing table:
* **Destination network** :
* **Next hop** :

![image](pic/tabroute.png)

🔴Routing tables are not just relevant to routers they are also used by regular machines. You can check a machine’s routing table using commands like ```ip route show``` or ```netstat -rn```.

