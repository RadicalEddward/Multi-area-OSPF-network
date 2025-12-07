# Multi-area OSPF project

In this project I design a multi-area OSPF topology and then implement it in Cisco Packet Tracer. The topology will consist of three areas:
* Area 0: Backbone; contains HQ and Internet edge
* Area 1: Data Center area
* Area 2: Branch area (multi-acess-segment)
* Area 3: small remote branch (stub area)

## Topology

### Area 0

This will contain our Internet Edge router, from where we will inject our default route into the network. 

### Area 1

Here we will have a simple, regular area, with a few subnets to showcase route summarization.

### Area 2

Here we will have 3-4 routers in a multi-access segment, and will manually configure the election process of the DR and BDR.

### Area 3

Will contain just one router, and be configured as a totally stub area.

## What I will implement 

* route redistribution
* route summarization on ABRs
* ABR roles
* Multi-area design
* stub area configuration
