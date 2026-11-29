# SPAN and RSPAN

## What it is

- Cisco Catalyst Switches have a feature called SPAN (Switch Port Analyzer)

    - SPAN: the destination interface on the same switch as the source interface

    - RSPAN: the destination is a remote interface on another switch

- It lets you copy all traffic from a source port or VLAN to a destination interface

    - The source can be an interface or a VLAN
    
    - The destination is an interface

- We cannot use the same destination/source interface for multipls sessions

## SPAN Config

![SPAN Config](./images/span_config.png)

```bash
Switch(config)#monitor session 1 source interface fa0/1
Switch(config)#monitor session 1 destination interface fa0/2

# it will copy traffic that is transmitted and received (both) to the destination port
Switch#show monitor session 1
Session 1
---------
Type                   : Local Session
Source Ports           :
    Both               : Fa0/1
Destination Ports      : Fa0/2
    Encapsulation      : Native
          Ingress      : Disabled

# only want to capture the traffic going in one direction: specify rx or tx
Switch(config)#monitor session 1 source interface fa0/1 ?
  ,     Specify another range of interfaces
  -     Specify a range of interfaces
  both  Monitor received and transmitted traffic
  rx    Monitor received traffic only
  tx    Monitor transmitted traffic only

# if interface F0/1 were a trunk, add a filter to select the VLANs you want to forward
Switch(config)#monitor session 1 filter vlan 1 - 100

# using VLAN as the source
Switch(config)#monitor session 2 source vlan 1
Switch(config)#monitor session 2 destination interface fa0/3
```

## RSPAN Config

![RSPAN Config](./images/RSPAN_Config.png)

```bash
# create the VLAN and tell the switches that it’s an RSPAN VLAN
SW1(config)#vlan 100
SW1(config-vlan)#remote-span
SW2(config)#vlan 100
SW2(config-vlan)#remote-span

# configure the link between the two switches as a trunk
SW1(config)#interface fastEthernet 0/24
SW1(config-if)#switchport trunk encapsulation dot1q
SW1(config-if)#switchport mode trunk
SW2(config)#interface fastEthernet 0/24
SW2(config-if)#switchport trunk encapsulation dot1q
SW2(config-if)#switchport mode trunk

# configure RSPAN: forward traffic from F0/1 on SW1 to F0/1 on SW2
SW1(config)#monitor session 1 source interface fastEthernet 0/1
SW1(config)#monitor session 1 destination remote vlan 100
SW2(config)#monitor session 1 source remote vlan 100
SW2(config)#monitor session 1 destination interface fastEthernet 0/1

# verification: SW1
SW1#show monitor session 1
Session 1
---------
Type                   : Remote Source Session
Source Ports           :
    Both               : Fa0/1
Dest RSPAN VLAN        : 100
# verification: SW2
SW2#show monitor session 1
Session 1
---------
Type                   : Remote Destination Session
Source RSPAN VLAN      : 100
Destination Ports      : Fa0/1
    Encapsulation      : Native
          Ingress      : Disabled
```


# ERSPAN

## Why we need it

- SPAN is limited to one switch, RSPAN is able to send traffic between switches but this traffic can’t be routed

- ERSPAN solves the issue using GRE to route SPAN traffic from a source to a destination

## What we need to specify for the source and destination

- For the source session, we have to specify:

    - Unique session ID

    - List of source interfaces or source VLANs that you want to monitor

    - What traffic we want to capture: `tx`, `rx` or `both`

    - Destination IP address for the GRE tunnel

    - Origin IP address which is used as the source for the GRE tunnel

    - Unique ERSPAN flow ID

    - Optional: you can specify attributes like the ToS (Type of Service), TTL, etc

- For the destination session, we have to specify:

    - Unique session ID, doesn’t have to match with the source session

    - Destination interface(s) where you want to forward the traffic to

    - Source IP address, which is the same as the destination IP address of the corresponding source session

    - Unique ERSPAN flow ID, has to match with the source session

## Configuration

![ERSPAN Config](./images/erspan_topology.png)

```bash
# r1 config
R1(config)#monitor session 1 type erspan-source 
R1(config-mon-erspan-src)#source interface GigabitEthernet 2 rx
R1(config-mon-erspan-src)#no shutdown
R1(config-mon-erspan-src)#destination
R1(config-mon-erspan-src-dst)#erspan-id 100
R1(config-mon-erspan-src-dst)#ip address 172.16.2.200 # the destination IP
R1(config-mon-erspan-src-dst)#origin ip address 172.16.12.1 # the source IP

# r2 config
R2(config)#monitor session 1 type erspan-destination
R2(config-mon-erspan-dst)#no shutdown
R2(config-mon-erspan-dst)#destination interface GigabitEthernet 2
R2(config-mon-erspan-dst)#source
R2(config-mon-erspan-dst-src)#erspan-id 100 # same ERSPAN ID with source
R2(config-mon-erspan-dst-src)#ip address 172.16.2.200

# verification r1
R1#show monitor session 1
Session 1
---------
Type                   : ERSPAN Source Session
Status                 : Admin Enabled
Source Ports           : 
    RX Only            : Gi2
Destination IP Address : 172.16.2.200
Destination ERSPAN ID  : 100
Origin IP Address      : 172.16.12.1

# verification r2
R2#show monitor session 1
Session 1
---------
Type                   : ERSPAN Destination Session
Status                 : Admin Enabled
Destination Ports      : Gi2
Source IP Address      : 172.16.2.200
Source ERSPAN ID       : 100

# send a ping from H1 to R1
H1#ping 172.16.1.254
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.16.1.254, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 4/6/16 ms
# capture
Frame 1: 164 bytes on wire (1312 bits), 164 bytes captured (1312 bits) on interface 0
Ethernet II, Src: fa:16:3e:19:4e:4f (fa:16:3e:19:4e:4f), Dst: Vmware_8e:6d:0d (00:50:56:8e:6d:0d)
Internet Protocol Version 4, Src: 172.16.12.1, Dst: 172.16.2.200
Generic Routing Encapsulation (ERSPAN)
    Flags and Version: 0x1000
        0... .... .... .... = Checksum Bit: No
        .0.. .... .... .... = Routing Bit: No
        ..0. .... .... .... = Key Bit: No
        ...1 .... .... .... = Sequence Number Bit: Yes
        .... 0... .... .... = Strict Source Route Bit: No
        .... .000 .... .... = Recursion control: 0
        .... .... 0000 0... = Flags (Reserved): 0
        .... .... .... .000 = Version: GRE (0)
    Protocol Type: ERSPAN (0x88be)
    Sequence Number: 2
Encapsulated Remote Switch Packet ANalysis
    0001 .... .... .... = Version: Type II (1)
    .... 0000 0000 0001 = Vlan: 1
    000. .... .... .... = Priority: 0
    ...0 .... .... .... = Unknown2: 0
    .... 0... .... .... = Direction: Incoming (0)
    .... .0.. .... .... = Truncated: Not truncated (0)
    .... ..00 0110 0100 = SpanID: 100
    Unknown7: 00000000
Ethernet II, Src: fa:16:3e:ac:62:4f (fa:16:3e:ac:62:4f), Dst: fa:16:3e:e2:1f:31 (fa:16:3e:e2:1f:31)
Internet Protocol Version 4, Src: 172.16.1.1, Dst: 172.16.1.254
Internet Control Message Protocol