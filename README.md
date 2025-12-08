# Multi-area OSPF project

In this project I design a multi-area OSPF topology and then implement it in Cisco Packet Tracer. The topology will consist of three areas:
* Area 0: Backbone; contains HQ and Internet edge
* Area 1: Data Center area
* Area 2: Branch area (multi-acess-segment)
* Area 3: small remote branch (contains ASBR that redistributes external route)

## Topology

### Area 0

This will contain our Internet Edge router, from where we will inject our default route into the network. 

### Area 1

Here we will have a simple, regular area, with a few subnets to showcase route summarization.

### Area 2

Here we will have 3-4 routers in a multi-access segment, and will manually configure the election process of the DR and BDR.

### Area 3

Will contain two routers, with one being an ASBR that redistributes an external (static) route into the network.

## What I will implement 

* configure multi-area OSPF with 4 areas
* route summarization on ABRs
* ABR configuration
* external route redistribution on an ASBR
* test connectivity

## Screenshots

### Topology initial sketch

![Local Image](./images/topology_design.png)

### Packet tracer final design

![Local Image](./images/packet_tracer_final.png)


## Configuration (samples)

### R1 (Internet Edge Router in Area 0)

```
ip route 0.0.0.0 0.0.0.0 201.3.102.1 

router ospf 1
 log-adjacency-changes
 passive-interface Loopback0
 network 10.0.0.0 0.0.255.255 area 0
 default-information originate
```

### R2 (ABR using manual summarization)

```
router ospf 1
 log-adjacency-changes
 area 0 range 10.0.0.0 255.255.0.0
 area 3 range 10.3.0.0 255.255.0.0
 passive-interface Loopback0
 network 10.0.0.0 0.0.255.255 area 0
 network 10.3.0.0 0.0.255.255 area 3
```

### R10 (ASBR redistributing connected route)

```
router ospf 1
 log-adjacency-changes
 redistribute connected subnets 
 passive-interface Loopback0
 network 10.3.0.0 0.0.255.255 area 3
```

## Verification (samples)

### Ping commands to test connectivity (from R7 + R9)

![Local Image](./images/pings_from_R7.png)

![Local Image](./images/pings_from_R9.png)

### R1 routing table

```
Gateway of last resort is 201.3.102.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 7 subnets, 3 masks
C       10.0.0.0/24 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
O IA    10.1.0.0/24 [110/2] via 10.0.0.4, 00:42:45, GigabitEthernet0/1
O IA    10.2.0.0/24 [110/2] via 10.0.0.3, 00:42:04, GigabitEthernet0/1
O IA    10.3.0.0/16 [110/3] via 10.0.0.2, 00:09:26, GigabitEthernet0/1
C       10.255.0.1/32 is directly connected, Loopback0
O E2    10.255.3.10/32 [110/20] via 10.0.0.2, 00:18:19, GigabitEthernet0/1
O E2 192.168.0.0/24 [110/20] via 10.0.0.2, 00:18:19, GigabitEthernet0/1
     201.3.102.0/24 is variably subnetted, 2 subnets, 2 masks
C       201.3.102.0/30 is directly connected, GigabitEthernet0/0
L       201.3.102.2/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 201.3.102.1
```

### R5 routing table

```
Gateway of last resort is 10.1.0.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 7 subnets, 3 masks
O IA    10.0.0.0/24 [110/2] via 10.1.0.1, 00:41:33, GigabitEthernet0/0
C       10.1.0.0/24 is directly connected, GigabitEthernet0/0
L       10.1.0.2/32 is directly connected, GigabitEthernet0/0
O IA    10.2.0.0/24 [110/3] via 10.1.0.1, 00:41:33, GigabitEthernet0/0
O IA    10.3.0.0/16 [110/4] via 10.1.0.1, 00:10:00, GigabitEthernet0/0
C       10.255.1.5/32 is directly connected, Loopback0
O E2    10.255.3.10/32 [110/20] via 10.1.0.1, 00:18:58, GigabitEthernet0/0
O E2 192.168.0.0/24 [110/20] via 10.1.0.1, 00:18:58, GigabitEthernet0/0
O*E2 0.0.0.0/0 [110/1] via 10.1.0.1, 00:41:33, GigabitEthernet0/0
```