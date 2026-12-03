# Table of contents

- [Table of contents](#table-of-contents)
- [BGP Characteristics](#bgp-characteristics)
- [iBGP Full Mesh](#ibgp-full-mesh)
  - [What it is and its problem](#what-it-is-and-its-problem)
  - [BGP Confederation](#bgp-confederation)
  - [BGP Route Reflectors](#bgp-route-reflectors)
- [Neighbor Formation and States](#neighbor-formation-and-states)
  - [Neighbor Formation](#neighbor-formation)
  - [Messages After The Neighbor Formation](#messages-after-the-neighbor-formation)
  - [Verification Commands](#verification-commands)
- [How BGP Prevent Loop](#how-bgp-prevent-loop)
  - [AS-PATH Attribute (eBGP)](#as-path-attribute-ebgp)
  - [Split-Horizon Rule (iBGP)](#split-horizon-rule-ibgp)
- [BGP Basic Config](#bgp-basic-config)
- [Path Selection (WE LOVE ORANGES AS ORANGES MEAN PURE REFRESHMENT)](#path-selection-we-love-oranges-as-oranges-mean-pure-refreshment)
  - [8 Path Attributes](#8-path-attributes)
  - [Weight](#weight)
  - [Local Preference](#local-preference)
  - [Originate](#originate)
  - [AS Path Length](#as-path-length)
  - [Origin Type](#origin-type)
  - [Multi-exit Discriminator (MED)](#multi-exit-discriminator-med)
  - [Paths](#paths)
  - [Router ID](#router-id)
- [BGP Synchronization](#bgp-synchronization)
- [Route Summarization \& eBGP Multi-hop](#route-summarization--ebgp-multi-hop)
  - [Route Summarization](#route-summarization)
  - [BGP Multi-hop](#bgp-multi-hop)
- [BGP Next Hop Self](#bgp-next-hop-self)
  - [What it is](#what-it-is)
  - [The Problem It Solves](#the-problem-it-solves)
  - [Important Detail on `next-hop-self` with Route Reflectors](#important-detail-on-next-hop-self-with-route-reflectors)
- [Outbound Route Map](#outbound-route-map)
- [iBGP vs eBGP](#ibgp-vs-ebgp)
- [Why we need iBGP](#why-we-need-ibgp)
- [Why we prioritize BGP over Static Routes for a Multihomed Network](#why-we-prioritize-bgp-over-static-routes-for-a-multihomed-network)
  - [How to use static routes for a multihomed network](#how-to-use-static-routes-for-a-multihomed-network)
  - [Limitations of Static Routes and Solutions with BGP](#limitations-of-static-routes-and-solutions-with-bgp)
- [Lab](#lab)
- [Notes](#notes)
- [Todos](#todos)


# BGP Characteristics

- Path Vector Protocol

  - BGP is called a path vector protocol because it advertises **the explicit sequence of Autonomous Systems** (known as the `AS_PATH` attribute) that a route has traveled through, rather than just a simple hop count or a distance metric

    - The AS_PATH attribute is formed step-by-step as a BGP route travels across ASes via eBGP, or remains unchanged during iBGP propagation

    - When a router originates a prefix, the AS_PATH starts as empty within that local AS

    - Whenever a BGP router exports/advertises the route to an eBGP neighbor in a different AS, it takes its own local AS number and prepends it to the front (left side) of the existing AS_PATH

    - As a result, the most recently traversed AS is always on the far left, and the AS that originally created the route is on the far right

    - When a router advertises the route to an `iBGP` neighbor within the same AS, the AS_PATH does not change. `iBGP` peers do not prepend the local AS number because they belong to the same administrative domain

  - Instead of just saying “this destination is 3 hops away” (like distance-vector protocols), BGP passes along the exact list of AS numbers (e.g., AS 100 -> AS 200 -> AS 300) the update has crossed

- Routers form **neighborships**

    - Routers don't send `hello` packet to a multicast address like OSPF and EIGRP

    - The Neighbor IP is explicitly configured - **no dyanmic neighbor discover**

- A **TCP Port 179** Session is established between neighbors

- **NLRI** (Network Layer Reachability Information): route advertisement

    - It is the block of data that represents **a set of reachable IP prefixes** (or network destinations) **advertised between BGP peers**

    - `NLRI` entry typically consists of a prefix (the network address, such as `192.168.1.0` or `10.0.0.0`) and a length (the CIDR network mask, such as `/24` or `/8`). For example, `192.168.1.0/24 = NLRI`

    - How it is sent: `NLRIs` are carried inside BGP `UPDATE` messages. When a BGP router wants to tell its neighbors about a new network it can reach—or withdraw a network that went down—it includes the corresponding NLRI in an `Update` message

    - Path Attributes: An NLRI doesn't travel alone; it is bundled with a set of path attributes (such as `AS_PATH`, `NEXT_HOP`, and `LOCAL_PREF`) that describe how to get to that network and policies for choosing the best rout

- **Path Attributes**: BGP advertises a collection of Path Attributes used for Path Selection


# iBGP Full Mesh

## What it is and its problem

![iBGP Full Mesh Topology](./images/ibgp_full_mesh.png)

- An iBGP full mesh is a network design in which every internal BGP (iBGP) router within the same AS establishes a direct BGP peering session with every other iBGP router

- It has a Scaling Problem: `n(n-1)/2` -> 50 routers require 1,225 sessions

- Solutions: **BGP Route Reflectors** and **BGP Confederations**

## BGP Confederation

![BGP Confederation](./images/bgp_confederation.png)

- Sub-AS Division: The large AS is broken down into smaller sub-ASes, typically assigned private AS numbers (ranging from 64,512 to 65,535)

- Routers inside the same sub-AS use standard **iBGP rules**

- **Connections between different sub-ASes** inside the confederation use confederation **eBGP** sessions. These sessions behave much like eBGP — retaining next-hop behavior and avoiding the iBGP full-mesh constraint — while preserving special attributes like the confederation sequence

## BGP Route Reflectors

![BGP RR](./images/bgp_route_reflector.png)

- A BGP Route Reflector (RR) is a designated router in an Internal BGP (iBGP) network that redistributes (reflects) routing updates between iBGP peers


# Neighbor Formation and States

## Neighbor Formation

- Idle State: right after the config for a new neighbor

  - Initializing the `ConnectRetry` timer

- Connect State (3-way Handshake)

  - What happens: BGP initiates a TCP connection and waits for the 3-way handshake (SYN, SYN-ACK, ACK) to complete

  - Next step: If TCP succeeds, it transitions to `OpenSent`. If the `ConnectRetry` timer expires before success, it moves to `Active`

- Active State

  - What happens: The initial TCP connection attempt failed, so BGP actively listens for an incoming connection from the peer while periodically retrying its own outbound TCP connection attempt

  - Common issues: Being stuck in Active usually points to TCP problems—such as a firewall blocking port 179, a mismatch in IP addresses, or an MTU/routing mismatch

- Open Sent State: R1 to R2

  - What happens: The TCP connection is established, and BGP has sent an `OPEN` message to the peer. It now waits for an `OPEN` message back

  - Checks performed: BGP versions, AS numbers, router IDs, and security parameters must match or be valid

- Open Confirm State: R2 to R1

  - What happens: BGP has received and validated the peer’s `OPEN` message and sent a `KEEPALIVE`. It now waits for a `KEEPALIVE` message in return

- Established State

  - What happens: The peer adjacency is complete. BGP routers exchange UPDATE messages to share and advertise routing information
  
  - This is the only operational state for normal routing

## Messages After The Neighbor Formation

- Open Message: includes BGP Version Number, Local AS Number, Hold Time, BGP Router ID, Optional Parameters

- Update Message: contain withdrawn routes, path attributes and NLRI

- Notification Message: contains an error code, an error subcode and information about the error

- Default Timers: Keepalive - 60 seconds, Holdtime 180 seconds

## Verification Commands

```bash
R2(config)# router bgp 64495
R2(config-router)# neighbor 198.51.100.1 remote-as 64500
R2(config-router)# network 203.0.113.0 mask 255.255.255.0
R2(config-router)# end
-----------------------------------------------------------------------------------------
R2# show ip bgp summary
-----------------------------------------------------------------------------------------
BGP router identifier 192.168.1.2, local AS number 64495
BGP table version is 4, main routing table version 4
2 network entries using 288 bytes of memory
2 path entries using 160 bytes of memory
2 BGP path attribute entries using 288 bytes of memory
BGP scan interval 60 secs, BGP holddown interval is 180 secs
Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/State/PfxRcd
198.51.100.1    4  64500     142     145        4    0    0 02:15:30      1
192.168.2.1     4  64495       0       0        1    0    0    00:00:15  Active
10.10.10.2       4    65002   12500    12600    25      0    0     5d12h      150
10.10.10.3       4    65003   0        0         0      0    0     00:05:12   Idle
10.10.10.4       4    65004   0        0         0      0    0     00:02:30   Connect
10.10.10.6       4    65006   10       5         0      0    0     00:00:30   OpenSent
10.10.10.7       4    65007   15       10        0      0    0     00:00:45   OpenConfirm
10.10.10.8       4    65008   8500     8600      25     0    0     3d08h      200
10.10.10.9       4    65009   4500     4600      25     0    0     1d04h      75
```

- `V`: BGP version (always 4 for modern BGP)

- `Up/State/PfxRcd`: This is the most crucial column

  - Time (e.g., `02:15:30`) / Number (e.g., `1`): If the session is up and healthy, it shows how long the session has been **Established (uptime)** followed by the **number of prefixes** received from that neighbor

  - Active: The router is actively trying to initiate **a TCP connection to the peer** (TCP handshake failed or listener isn't up yet)


# How BGP Prevent Loop

## AS-PATH Attribute (eBGP)

- BGP is a path-vector protocol. Every time a route announcement passes from one AS to another, the receiving AS prepends its own AS number to the `AS_PATH` list

- When a BGP router receives an update, it inspects the `AS_PATH`

- If **it finds its own AS number listed inside the path**, it recognizes a loop and immediately discards the route

## Split-Horizon Rule (iBGP)

- Because iBGP peers do not modify the `AS_PATH` attribute when advertising routes within the same AS, BGP uses a split-horizon rule

- Routes learned from one iBGP peer are never advertised to another iBGP peer

  - Imagine three routers — **R1, R2, and R3** —all inside AS 65001, with **iBGP sessions** between **R1 ↔ R2** and **R2 ↔ R3**, but no direct iBGP session between R1 and R3

  - R1 learns `203.0.113.0/24` over `eBGP` from an external ISP. Because it came from `eBGP` (not iBGP), split horizon does not block R1 from advertising it to R2

  - R2 receives `203.0.113.0/24` over `iBGP` from R1

  - R2 does NOT advertise `203.0.113.0/24` to R3, because R2 learned that route from an `iBGP` neighbor (R1) and R3 is also an `iBGP` neighbor


# BGP Basic Config

![BGP Topology](./images/bgp_basic_config.png)

```bash
R2(config)# router bgp 64495
R2(config-router)# neighbor 198.51.100.1 remote-as 64500
R2(config-router)# network 203.0.113.0 mask 255.255.255.0
R2(config-router)# end
R2(config)# do show ip bgp
R2(config)# do show ip route
```

- These commands configure `eBGP`

- Why it's `eBGP`:

  - Different AS: The local router is configured in AS 64495, while the peer neighbor is in a completely different AS

  - `iBGP` Rule: For `iBGP`, both routers must belong to the same AS


# Path Selection (WE LOVE ORANGES AS ORANGES MEAN PURE REFRESHMENT)

```bash
Router# show ip bgp
BGP table version is 14, local router ID is 192.0.2.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter,
              x best-external, a additional-path, c RIB compressed,
              t secondary path, L long-lived stale
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>  10.10.0.0/16     198.51.100.2             0             0 65002 65010 i
 * i                  192.0.2.2                0    100      0 65002 65010 i
 *>i 172.16.4.0/24    192.0.2.3                0    150      0 65003 ?
 *   172.16.4.0/24    198.51.100.6                           0 65004 65003 i
 r>  192.168.10.0/24  198.51.100.2             0             0 65005 i
```

- `*` (valid): The router can reach the Next Hop address, so the route is usable. If `*` is missing, the next hop is unreachable

- `>` (best): The winning path selected by the BGP best-path algorithm for that prefix. Only `>` paths are candidates to be installed in the routing table

- `i` (internal, status code): Learned via `iBGP` from another router inside the same AS. No `i` in this column means it came from eBGP

- `r` (RIB-failure): The BGP path was chosen as best, but the router could not install it into the main IP routing table (for example, a route with a lower administrative distance already exists)

- Origin codes (`i`, `e`, `?`): Appear at the end of the Path column — `i` means originated via an IGP, `e` means EGP (legacy), and `?` means redistributed from another routing protocol or static route

## 8 Path Attributes

- Weight

- Local preference

- Originate

- AS Path Length

- Origin Type

- Multi-exit Discriminator (MED)

- Paths

- Router ID

## Weight

- Cisco Proprietery

- A higher `Weight` is preffered

- Commonly used to influence **outbound** routing decisions

## Local Preference

- Carried throughout a single AS

- A higher `Local Preference` is preferred

- Commonly used to influence **outbound** routing decisions

## Originate

- Paths, which are sourced locally, are preferred

- A **locally originated path** refers to a route that was introduced into BGP directly by your own router or AS, rather than being learned from a remote peer via eBGP or iBGP

- How a Route Becomes **Locally Originated**

  - The `network` Command: You explicitly tell BGP to advertise a prefix using the network statement

  - Redistribution: You inject routes from an IGP like OSPF or EIGRP, or static routes, directly into BGP using the `redistribute` command

  - BGP Aggregation: You summarize multiple specific routes into a single summary prefix using the aggregate-address command

## AS Path Length

- The number of ASes in the AS_PATH path attribute

  - What the **AS_PATH path attribute** looks like in a BGP Table: `*> 10.0.0.0/24    192.168.1.1              0    0 65001 65002 65003 i`

  - `65001 65002 65003` is the `AS_PATH`

- Lower AS path lengths are preferred

- Commonly used to influence **inbound** routing decisions

## Origin Type

- Indicates how the route was injected into BGP: `i` (network command), `e` (EGP), `?` (redistributed)

- `i` is preferred to `e`, and `e` is preferred to `?`

## Multi-exit Discriminator (MED)

- A parameter **set and advertised by routers in one AS** to influence the BGP path selection decisions of **routers in another AS**

- It is the `Metric` column

- A lower MED is preferred

## Paths

- Prefer eBGP path over iBGP path

## Router ID

- Most popular and most used if we don't manipulate everything

- The route received from the router with the lowest router ID is preferred


# BGP Synchronization

- BGP synchronization is **a legacy routing rule** stating that a BGP router must not advertise a prefix learned from an iBGP neighbor to an eBGP neighbor unless that same prefix is also present in the local IGP routing table (such as OSPF or EIGRP)

- Purpose and Context

  - Preventing Black Holes: It was designed for transit Autonomous Systems (AS) where not all internal routers run BGP. If a router learns a route via iBGP but intermediate routers inside the AS do not know the path via the IGP, packets crossing the AS could be dropped ("black-holed")

  - IGP Validation: The rule forces the AS to ensure internal reachability before external announcement

- Default State: Disabled by default (no synchronization) in modern Cisco IOS (since version 12.2(8)T) and other major network operating systems


# Route Summarization & eBGP Multi-hop

## Route Summarization

- What it does: Combines multiple specific IP prefixes into a single, broader summary prefix (e.g., aggregating `192.168.1.0/24`, `192.168.2.0/24`, and `192.168.3.0/24` into `192.168.0.0/22`)

- How it is configured: Typically applied using the `aggregate-address` command under BGP router configuration mode

## BGP Multi-hop

- What it does: Allows External BGP (eBGP) neighbors to establish a peering adjacency even when they are not physically or directly connected on the same subnet

- Why it is needed: By default, eBGP sets the TTL of BGP packets to 1, meaning the peer must be exactly one hop away

- The `ebgp-multihop 2` command increases the allowed TTL value so packets can survive traversing multiple intermediate routers

  - `2` is the number of hops away

- You must ensure underlying reachability (IGP like OSPF or static routes) exists between the peer IP addresses—frequently loopback interfaces


# BGP Next Hop Self

## What it is

- The `next-hop-self` command forces an iBGP router to rewrite the `NEXT_HOP` attribute of an advertised route to **its own local IP address** (typically its loopback) instead of keeping the original eBGP neighbor's IP address

## The Problem It Solves

- Default eBGP Behavior: When a router forwards a route learned via eBGP, it sets the `NEXT_HOP` to its own interface IP

- Default iBGP Behavior: When an iBGP router advertises that route to another iBGP peer within the same AS, it preserves the original `NEXT_HOP` unchanged

- The Issue: The receiving iBGP router may not have a route in its internal IGP (like OSPF or EIGRP) to reach that external `NEXT_HOP` IP. If the next hop is unreachable, the BGP route is considered invalid and dropped

- By applying next-hop-self to the iBGP neighbor configuration, the advertising router says: "Use me as the next hop to reach this destination"

  ```bash
  router bgp 65001
    neighbor 192.168.1.2 remote-as 65001
    neighbor 192.168.1.2 next-hop-self
  ```

## Important Detail on `next-hop-self` with Route Reflectors

- By default on Cisco IOS, a Route Reflector does not change the Next Hop when reflecting an iBGP route — even if `next-hop-self` is configured on the RR

- We need to use IGP like `OSPF` as the solution


# Outbound Route Map

- It is a network routing policy applied to outgoing routing updates (most commonly in BGP) to filter which routes are advertised and modify their attributes before sending them to a neighbor

- In iBGP, an outbound route map is a policy **applied to BGP routes before a router advertises them** to an iBGP neighbor within the same AS

  - **Setting Next-Hop**: using `set ip next-hop` (for example, in transit or route-reflector scenarios) so internal neighbors reach prefixes through a specified next-hop address

  - Filtering outbound advertisements: Preventing certain prefixes from being advertised to specific internal peers

  - Adjusting BGP attributes: Modifying attributes such as communities or metrics (like MED) when permitted by the platform and route type


# iBGP vs eBGP

| Feature | eBGP | iBGP |
| --- | --- | --- |
| AS | Defaults to 20 | Defaults to 200 |
| TTL | Defaults to TTL = 1 | Defaults to TTL = 255 |
| Loop Prevention | Uses the AS-Path attribute | Uses the BGP Split Horizon rule |
| Topology Requirements | Does not require a full-mesh topology | Requires a full-mesh topology, **Route Reflectors**, or **Confederations** |
| Next-hope Behavior | Changes the `NEXT-HOP` attribute to its own interface IP address when forwarding routes | Keeps the original `NEXT-HOP` unchanged by default (often requiring `next-hop-self`) |
| Route Propagation | Can advertise routes learned from eBGP to both eBGP and iBGP peers | Cannot automatically re-advertise routes learned from one iBGP peer to other iBGP peers |


# Why we need iBGP

- To transport external routing information across an AS without losing critical BGP path attributes or overwhelming internal routing protocols

- Preserving BGP Path Attributes

  - IGPs like OSPF or EIGRP only understand link costs and will drop vital BGP metadata—such as AS_PATH, LOCAL_PREF, and COMMUNITY tags
  
  - iBGP passes these attributes intact across the transit backbone so administrators can control how traffic enters and leaves the AS

- Handling the Full Internet Routing Table

  - IGPs are built to map internal router infrastructure and will crash or run out of memory if forced to hold millions of external Internet routes learned via eBGP
  
  - iBGP isolates these massive routing tables


# Why we prioritize BGP over Static Routes for a Multihomed Network

## How to use static routes for a multihomed network

- Primary/Backup Configuration (Floating Static Routes)

  - Point traffic out of ISP1's gateway with **AD = 1** `ip route 0.0.0.0 0.0.0.0 <ISP1-Next-Hop-IP> 1`

  - Point traffic out of ISP2's gateway with **AD = 10** `ip route 0.0.0.0 0.0.0.0 <ISP2-Next-Hop-IP> 10`

- Load-balencing traffic across 2 ISPs

  - Relying on Equal-Cost Multi-Path (ECMP): you configure two default routes (`0.0.0.0/0`) pointing to the respective gateway/next-hop IP addresses of ISP1 and ISP2 with the same metric and administrative distance

  - Policy-Based Routing (PBR)

## Limitations of Static Routes and Solutions with BGP

- The "Link Up, Internet Down" Problem

  - With static routes, your edge router only evaluates the state of the local interface (e.g., whether the Ethernet link to the ISP's CPE is physically up)
  
  - If an upstream transit provider or the ISP's core network suffers an outage five hops away, your local interface remains up/up
  
  - Your router will continue blindly blackholing traffic down that path until manual intervention occurs or an IP SLA tracking probe times out

- Zero Inbound Traffic Control

  - Static routes only dictate outbound traffic
  
  - They offer zero capability to influence how the internet routes traffic back into your network


# Lab

![BGP Lab](./images/bgp_lab.png)

```bash
R3(config)# router bgp 65001
R3(config-router)# bgp router-id 3.3.3.3
R3(config-router)# neighbor 10.1.1.2 remote-as 65001
*Jun 29 17:33:06.515: %BGP-5-ADJCHANGE: neighbor 10.1.1.2 Up
R3(config-router)# neighbor 198.51.100.2 remote-as 65002
*Jun 29 17:33:42.276: % BGP-5-ADJCHANGE: neighbor 198.51.100.2 Up
R3(config-router)# neighbor 198.51.100.6 remote-as 65004
*Jun 29 17:34:04.877: %BGP-5-ADJCHANGE: neighbor 198.51.100.6 Up
R3(config-router)# network 10.1.1.0 mask 255.255.255.0
```

![BGP Lab - R3 Routing Table](./images/bgp_lab_r3_routing_table.png)

![BGP Lab - R3 Neighbors](./images/bgp_lab_r3_neighbors.png)

![BGP Lab - R2 Routing Table](./images/bgp_lab_r2_routing_table.png)

- R2 has a route to `5.5.5.5` in its BGP routing table but it cannot ping `5.5.5.5`

- The reason is because R2 doesn't know how to reach the next hop `198.51.100.2`

- R2 doesn't have a route to `198.51.100.2` in its IGP routing table

  ![BGP Lab - R2 IGP Routing Table](./images/bgp_lab_r2_igp_table.png)

- Solution: **BGP Next Hop Self**

  ```bash
  R3(config)# router bgp 65001
  R3(config-router)# neighbor 10.1.1.2 next-hop-self
  R3(config-router)# end
  # reset bgp, the next hop on "R2 BGP Routing Table" should be 10.1.1.1 now
  R3# clear ip bgp *
  ```

![BGP Lab - R1 Routing Table](./images/bgp_lab_r1_routing_table.png)

  - Problem: R1 doesn't have many routes

  - Reason: iBGP routers do not re-advertise routes learned from one iBGP peer to another iBGP peer

  - Solution: Configure R2 as Route Reflector

    ```bash
    R2(config)# router bgp 65001
    R2(config-router)# neighbor 172.16.1.1 route-reflector-client
    R2(config-router)# neighbor 10.1.1.1 route-reflector-client
    ```


# Notes

- iBGP routers do not re-advertise routes learned from one iBGP peer to another iBGP peer

- Reset BGP: `R1# clear ip bgp *`

- How do ISPs advertise a default route through eBGP

  ```bash
  # 203.0.113.2 is our public IP
  router bgp 65002
  neighbor 203.0.113.2 remote-as 65001
  neighbor 203.0.113.2 default-originate
  ```

- BGP's `network` statement does not work based on subnet containment

  - It requires an exact match between **the Network Prefix and Mask** in the BGP statement and **a route in the IP Routing Table**

  - Example: the command `network 198.51.100.0 mask 255.255.255.0` doesn't work if we have `198.51.100.0/30` in the IP Routing Table


# Todos

- Why iBGP?

- BGP Peer Group