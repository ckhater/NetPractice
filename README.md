# NetPractice

**NetPractice** is part of the 42 / 1337 curriculum. The goal of the project is to solve networking problems by configuring the **routing tables** of routers so that every machine in a given network topology can reach every other machine.

>  This README is a study companion. It does **not** contain the subject, nor any project-specific solution. The 42 projects are meant to be solved by you. Use this to understand the concepts and to validate your own work.

---

## Table of Contents

* [About NetPractice](#about-netpractice)
* [Prerequisites & Key Concepts](#prerequisites--key-concepts)
* [IP Addressing & Subnetting](#ip-addressing--subnetting)
  * [IPv4 Address Structure](#ipv4-address-structure)
  * [Subnet Mask & CIDR](#subnet-mask--cidr)
  * [Network, Broadcast & Usable Hosts](#network-broadcast--usable-hosts)
  * [Step-by-Step Subnetting Example](#step-by-step-subnetting-example)
* [Network Devices](#network-devices)
  * [Switch](#switch)
  * [Router](#router)
  * [Router vs. Home Router](#router-vs-home-router)
* [Routing Tables](#routing-tables)
  * [Routing Table Fields](#routing-table-fields)
  * [Directly Connected vs. Static Routes](#directly-connected-vs-static-routes)
  * [Longest Prefix Match](#longest-prefix-match)
  * [Default Route](#default-route)
* [Common Mistakes](#common-mistakes)
* [References](#references)
* [License / 42 Note](#license--42-note)

---

## About NetPractice

NetPractice provides a graphical representation of a small internetwork:

* **Routers** (`R1`, `R2`, …) interconnect different networks.
* **Machines / hosts** (PCs) sit on LANs behind routers.
* Each link between two devices uses an IPv4 address and a subnet mask.
* Every router has one or more interfaces, each with an IP address on a directly connected network.

Your job: **fill in each router's routing table** so that a packet sent from any host can be forwarded, hop by hop, until it reaches its destination host.

A solution is correct when **every host can ping every other host** in the topology.

---

## Prerequisites & Key Concepts

Before diving in, you should be comfortable with:

* Binary notation and binary ↔ decimal conversion
* IPv4 (and ideally IPv6) addressing
* LAN / WAN / internetwork terminology
* The OSI model and the TCP/IP model
* MAC addresses (Layer 2) vs. IP addresses (Layer 3)

Suggested reading:

* [Internet Protocol (IP) Addressing by Mahdi Saleh](https://www.studocu.com/ro/document/universitatea-politehnica-din-timisoara/comunicatii-de-date/ip-book-internet-protocol/77064771)
* [IP Address Management Principles and Practice by Timothy Rooney](https://www.miralishahidi.ir/resources/9780470585870_IP_Address_Management_Principles_and_Practice.pdf)

---

## IP Addressing & Subnetting

### IPv4 Address Structure

An IPv4 address is 32 bits, usually written as four decimal octets (e.g. `192.168.1.10`). It has two logical parts:

| Part | Role |
|------|------|
| **Network ID** | Identifies the network (common to all devices on that network) |
| **Host ID** | Identifies a specific device within that network |

The boundary between the two parts is defined by the **subnet mask** (or CIDR prefix length).

### Subnet Mask & CIDR

* **Subnet mask**: e.g. `255.255.255.0` — the `1` bits mark the network portion, the `0` bits mark the host portion.
* **CIDR** (Classless Inter-Domain Routing): written as `/n`, e.g. `/24` means the first 24 bits are the network portion.

| CIDR | Mask | Host bits | Usable hosts |
|------|------|-----------|--------------|
| /30 | 255.255.255.252 | 2 | 2 (point-to-point links) |
| /29 | 255.255.255.248 | 3 | 6 |
| /28 | 255.255.255.240 | 4 | 14 |
| /27 | 255.255.255.224 | 5 | 30 |
| /26 | 255.255.255.192 | 6 | 62 |
| /25 | 255.255.255.128 | 7 | 126 |
| /24 | 255.255.255.0 | 8 | 254 |

Usable hosts = `2^(host bits) − 2` (subtract network address and broadcast address).

### Network, Broadcast & Usable Hosts

Given an IP address and mask:

1. **Network address** = IP AND mask (host bits set to `0`)
2. **Broadcast address** = network address OR (NOT mask) (host bits set to `1`)
3. **Usable range** = network address + 1 … broadcast address − 1

### Step-by-Step Subnetting Example

Network: `192.168.1.0/24`

* Mask: `255.255.255.0` → 8 host bits → 254 usable hosts
* Network address: `192.168.1.0`
* Broadcast: `192.168.1.255`
* Usable: `192.168.1.1` – `192.168.1.254`

If you need smaller subnets (e.g. for point-to-point router links), borrow host bits:

* `192.168.1.0/30` → 4 addresses, 2 usable → perfect for a link between two routers
  * Network: `192.168.1.0`, Broadcast: `192.168.1.3`, Usable: `.1`, `.2`

> 💡 **Tip for NetPractice:** router-to-router links almost always use `/30` because only two IPs are needed (one per router interface).

### Overlapping Subnets (Subnet Collision)

Two subnets **overlap** when their IP ranges intersect — for example, `192.168.1.0/24` and `192.168.1.128/25` cover some of the same addresses. Even if they are meant to be different networks, overlapping ranges create ambiguity:

* A router cannot tell which subnet a destination belongs to.
* Longest-prefix match may pick the wrong route, or two routes may match equally.
* Hosts on one subnet may be unreachable, or traffic may be silently dropped.

**Rule:** every subnet in the topology must have a unique, non-overlapping address range. Before configuring routing tables, list every network and confirm none of their ranges intersect.

| Subnet A | Subnet B | Problem |
|----------|----------|---------|
| 192.168.1.0/24 | 192.168.1.128/25 | Overlap: `192.168.1.128`–`192.168.1.255` belongs to both |

Fix: use non-overlapping blocks, e.g. `192.168.1.0/25` and `192.168.1.128/25`, or entirely different address blocks.

---

## Network Devices

### Switch

A switch connects multiple hosts within a single LAN segment. It forwards frames based on **MAC addresses** (Layer 2). All devices connected to the same switch (without VLANs) are in the same broadcast domain and usually the same IP subnet.

![Switch](pic/pngegg.png)

### Router

A router forwards packets between different networks using **IP addresses** (Layer 3). Each router interface belongs to a different network/subnet.

![Router](pic/router.png)

### Router vs. Home Router

🚨 There is a big difference between a **router** (the networking device) and a **home router**. A home router usually combines several functions into one box: a switch, a firewall, NAT, DHCP server, and Wi-Fi access point. In NetPractice, a "router" is a pure Layer 3 forwarding device.

---

## Routing Tables

Every router has a **routing table** that acts as a map to decide where to send a packet and which path to choose.

![Routing table example](pic/tabroute.png)

In NetPractice, we focus on two key concepts:

* **Destination network** – the target network (or host) the entry matches
* **Next hop** – the IP address of the next router toward the destination (or the directly connected interface)

In practice each entry also includes a **subnet mask / prefix length** and an **outgoing interface**.

### Routing Table Fields

| Field | Meaning |
|-------|---------|
| Destination | Network or host address to match |
| Mask / Prefix | Size of the network portion |
| Next hop / Gateway | IP of the next router, or "directly connected" |
| Interface | Which router interface to send the packet out |

### Directly Connected vs. Static Routes

* **Directly connected route**: the destination network is attached to one of the router's own interfaces. The router knows it automatically (or you add it as "connected").
* **Static route**: a manually configured route for a network that is *not* directly connected, pointing to a next-hop router.

### Longest Prefix Match

When multiple routing table entries match a destination IP, the router chooses the **most specific** one — the entry with the longest prefix (largest mask). This is the "longest prefix match" rule.

### Default Route

The **default route** (`0.0.0.0/0`) matches every destination. It is used as a fallback when no more specific entry matches. It is often the path toward an upstream router or the Internet.



> 🔴 Routing tables are not just for routers — regular machines use them too. Run `ip route show` on your own computer to see your local routing table.

---

## Common Mistakes

| Mistake | Why it fails | Fix |
|---------|--------------|-----|
| Wrong next hop | Next hop isn't on a directly connected network | Use the neighbor router's interface IP on the shared link |
| Missing return route | Host A can reach B, but B can't reply to A | Add routes on **both** directions / all routers in the path |
| Mask mismatch on a link | Two router interfaces on the same link aren't in the same subnet | Use the same mask (usually `/30`) on both ends |
| Default gateway wrong on host | Host sends packets to the wrong router | Set gateway to the router interface IP on the host's LAN |
| Longest prefix ignored | A less specific route wins over a more specific one | Order/check prefix lengths; more specific wins |
| Using network/broadcast as host IP | Invalid host address | Pick an address inside the usable range only |
| Overlapping subnets | Two networks claim the same IP range | Routing becomes ambiguous; packets go to the wrong router or are dropped. Use non-overlapping address blocks and audit all subnets before configuring routes. |

---

## References

* [Internet Protocol (IP) Addressing by Mahdi Saleh](https://www.studocu.com/ro/document/universitatea-politehnica-din-timisoara/comunicatii-de-date/ip-book-internet-protocol/77064771)
* [IP Address Management Principles and Practice by Timothy Rooney](https://www.miralishahidi.ir/resources/9780470585870_IP_Address_Management_Principles_and_Practice.pdf)
* CIDR / Subnetting guides (RFC 4632, RFC 1817)
* `man ip`, `man route`, `man ping`, `man traceroute`
