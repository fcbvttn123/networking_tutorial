# Table of contents

- [Table of contents](#table-of-contents)
- [Introduction to QoS](#introduction-to-qos)
  - [Four Characteristics of Network](#four-characteristics-of-network)
  - [Traffic Types](#traffic-types)
  - [QoS Tools](#qos-tools)


# Introduction to QoS

## Four Characteristics of Network

- Bandwidth

- Delay: it is the time it takes for a packet to get from the source to a destination (**one-way delay**)

    - The time it takes for a packet to get from the source to a destination and back is **two-way delay**

- Jitter: it is the variation of one-way delay in a stream of packets

    - For example, let’s say an IP phone sends a steady stream of voice packets
    
    - Because of congestion in the network, some packets are delayed
    
    - The delay between packet 1 and 2 is 20 ms, the delay between packet 2 and 3 is 40 ms, the delay between packet 3 and 4 is 5 ms, etc
    
    - The receiver of these voice packets must deal with jitter, making sure the packets have a steady delay or you will experience poor voice quality

- Loss: it is the amount of lost data, usually shown as a **percentage of lost packets sent**

## Traffic Types

- Batch Application: non-interactive application

    - When you click on the download link, it might take a short while before the download starts
    
    - Once the packets come in, it doesn’t really matter much what the delay is or the variation of delay (jitter) between the packets
    
    - You are not interacting with the download, just waiting for it to complete

- Interactive Application: using telnet or SSH to access your router or switch

- Voice and Video Application

## QoS Tools

- Classification and Marking

    - Classification means **identifying packets**

        - Classification can be done in a number of ways
        
        - One common way to do it is to use an `access-list` and match on certain values in the IP packet like the source and/or destination addresses or port numbers
        
        - For example, an `access-list` that matches on TCP destination port 80 is a quick way to classify all HTTP traffic

    - Once the traffic is classified, it’s best practice to **mark the packet**

    - Marking means we **change one or more of the header fields** in a packet or frame

        - An IP Packet has the **ToS** (Type of Service) byte

        - Ethernet Frames has a **priority field** added by 802.1Q

- Queuing – Congestion Management

    - Every network device uses queuing
    
    - When a router receives an IP packet, it will check its routing table, decides which interface to use to send the packet and then tries to send the packet
    
    - When the interface is busy, the packet will be placed in a queue waiting for the interface to be free

    - Most network devices **offer multiple output queues**. The router will **use classification to decide** which packets go into which queue

    - How the queues are served, depends on the **scheduler** that is used: **Round Robin Scheduling** and **Low Latency Queuing**

- Shaping and Policing: used to limit the bit rate
    
    - **Policers** do so by **discarding** traffic 

        - Policing is often used by ISPs who must limit the bitrate of their customers

        - Example: a customer and ISP router connected using **Gigabit Ethernet interfaces**

        - But the customer only paid for a **200 Mbit connection**

        - In this case, the ISP will **drop the traffic** that exceeds 200 Mbit. But **200 Mbit is now a hard limit** which **might not be fair** to the customer

        - Because of this, policing is often implemented so **you are allowed to "burst" your traffic** for a short while **after inactivity**

        - Example: after a longer time of inactivity, we are allowed to exceed our rate of 200 Mbit for a short while before the policer kicks in
    
    - **Shapers** do so by **holding packets** in a queue (adding delay)

        - For policing, it drops the customer traffics

        - To prevent this from happening, we can **implement shaping on the customer side**. The shaper will **queue messages, delaying them** to a certain rate

        - With shaping, **everything is queued and delayed** so we don’t exceed the 200 Mbit bitrate
        
        - This **prevents our traffic from getting dropped** at the ISP

- Congestion Avoidance

    - To understand congestion avoidance, we need to understand **TCP and its window size**

    - Using a **congestion avoidance tool** like **WRED** to prevent **tail drop**

    - These tools will monitor the output queue and once it’s at a certain level, it will drop TCP segments, hoping that by reducing the window size, TCP connections will slow down so that we can reduce congestion and prevent tail drop