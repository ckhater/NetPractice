# NetPractice
NetPractice is part of the 42 curriculum. In this project, the exercises focus on solving networking problems to make a network run.

## Introduction
This README focuses only on subnetting and IP addressing, covering essential concepts and practical examples. It assumes prior knowledge of fundamental networking principles, including binary notation, IPv4, IPv6, LAN, and networking models like OSI and TCP/IP .

For more inquiries i could suggest these books :
- [Internet Protocol (IP) Addressing by Mahdi Saleh](https://www.studocu.com/ro/document/universitatea-politehnica-din-timisoara/comunicatii-de-date/ip-book-internet-protocol/77064771)

- [IP address management principles and practice by Timothy Rooney](https://www.miralishahidi.ir/resources/9780470585870_IP_Address_Management_Principles_and_Practice.pdf)

## Table of Contents
* [Switch](#switch)
* [Router](#router)
* [IP Addressing and Subnetting](#ip-addressing-and-subnetting)
* [Routing table](#routing-table)
* [Subnetting](#subnetting)

## Switch
A switch is a device that connects multiple hosts in a LAN segment using MAC addresses.
![image](pic/pngegg.png)
## Router
A router is a device that forwards data between networks using IP addresses.

![image](pic/router.png)

🚨There is a big difference between a **router** and a **home router** because a home router usually combines multiple functions into one device, such as a switch, firewall, and Wi-Fi access point.

## IP Addressing and Subnetting
🟢**IP addressing** and **subnetting** are combined in this part because of their strong interconnection and to avoid redundancy.
* **IP addressing** : is the method used to assign unique IP addresses to devices on a network so they can communicate with each other.
* **Subnetting** : is a technique used to divide a larger IP network into smaller, more manageable sub-networks (subnets), improving efficiency, security, and traffic management.

## Routing table 

Every router  has a routing table that acts as a map to determine where to send data and choose the best path.

In this project, we are only interested in two concepts related to the routing table:
* **Destination network** :
* **Next hop** :

![image](pic/tabroute.png)

🔴Routing tables are not just relevant to routers they are also used by regular machines. You can check a machine’s routing table using commands like ```ip route show``` or ```netstat -rn```.

