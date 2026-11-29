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