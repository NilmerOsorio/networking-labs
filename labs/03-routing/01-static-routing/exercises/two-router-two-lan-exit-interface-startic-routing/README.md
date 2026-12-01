# Static Routing Using Exit Interfaces 🌐

A practical Cisco Packet Tracer project demonstrating how to connect two separate office networks using IPv4 static routes configured with local exit interfaces.

The project combines subnetting, IP address assignment, router configuration, routing table analysis and end-to-end connectivity testing. All device IP addresses were calculated and assigned from the supplied network prefixes.

## 🎯 Objectives

- Calculate subnet masks, usable host ranges and broadcast addresses.
- Configure IPv4 addresses and default gateways.
- Identify directly connected and remote networks.
- Implement static routing using exit interfaces rather than next-hop IP addresses.
- Verify communication between hosts on different networks.
- Understand the importance of return routes when troubleshooting connectivity.

## Network topology

```mermaid
flowchart LR
    PCA[PC-A] --- SW1[SW1]
    SW1 ---|G0/0| R1((R1))
    R1 ---|"S0/0/0 — S0/0/0<br/>10.0.0.4/30"| R2((R2))
    R2 ---|G0/0| SW2[SW2]
    SW2 --- PCB[PC-B]

    subgraph A["Office A — 192.168.10.64/26"]
        PCA
        SW1
    end
    subgraph B["Office B — 192.168.20.128/27"]
        SW2
        PCB
    end
```

The two offices are connected through a point-to-point serial WAN link. Each office has a router, a Layer 2 switch and a PC. The routers forward traffic between the two LANs.

### Equipment and software

| Device | Model | Quantity |
| --- | --- | ---: |
| Router | Cisco 1941 | 2 |
| Switch | Cisco 2960 | 2 |
| End device | PC-PT | 2 |
| Serial interface module | HWIC-2T, if required | 2 |

**Simulation environment:** Cisco Packet Tracer (Cisco IOS CLI).

### Physical connections

| Source | Interface | Destination | Interface | Cable |
| --- | --- | --- | --- | --- |
| PC-A | FastEthernet0 | SW1 | Fa0/1 | Copper straight-through |
| SW1 | Gi0/1 | R1 | G0/0 | Copper straight-through |
| R1 | S0/0/0 (DCE) | R2 | S0/0/0 (DTE) | Serial DCE |
| R2 | G0/0 | SW2 | Gi0/1 | Copper straight-through |
| SW2 | Fa0/1 | PC-B | FastEthernet0 | Copper straight-through |

## Subnetting and addressing

### Subnet calculations

| Information | Office A LAN | Office B LAN | WAN link |
| --- | --- | --- | --- |
| Network address | 192.168.10.64 | 192.168.20.128 | 10.0.0.4 |
| Prefix length | /26 | /27 | /30 |
| Subnet mask | 255.255.255.192 | 255.255.255.224 | 255.255.255.252 |
| First usable IP | 192.168.10.65 | 192.168.20.129 | 10.0.0.5 |
| Last usable IP | 192.168.10.126 | 192.168.20.158 | 10.0.0.6 |
| Broadcast address | 192.168.10.127 | 192.168.20.159 | 10.0.0.7 |
| Usable hosts | 62 | 30 | 2 |

The usable host count is calculated using `2^(32 − prefix length) − 2` for these conventional IPv4 subnets. The `/30` WAN subnet provides exactly two usable addresses for the point-to-point link.

### IP addressing table

| Device | Interface | IP address | Subnet mask | Default gateway |
| --- | --- | --- | --- | --- |
| R1 | GigabitEthernet0/0 | 192.168.10.65 | 255.255.255.192 | — |
| R1 | Serial0/0/0 | 10.0.0.5 | 255.255.255.252 | — |
| R2 | Serial0/0/0 | 10.0.0.6 | 255.255.255.252 | — |
| R2 | GigabitEthernet0/0 | 192.168.20.129 | 255.255.255.224 | — |
| PC-A | FastEthernet0 | 192.168.10.66 | 255.255.255.192 | 192.168.10.65 |
| PC-B | FastEthernet0 | 192.168.20.130 | 255.255.255.224 | 192.168.20.129 |

The switches operate at Layer 2 and do not require management IP addresses for this exercise.

## Routing configuration ⚙️

### Identifying the remote networks

Once their interfaces are configured and operational, the routers automatically install directly connected routes. Static routes are required only for the remote LANs in this topology.

| Network | R1 | R2 |
| --- | --- | --- |
| 192.168.10.64/26 | Directly connected | Remote |
| 192.168.20.128/27 | Remote | Directly connected |
| 10.0.0.4/30 | Directly connected | Directly connected |

### Static route syntax

```text
ip route <destination-network> <subnet-mask> <exit-interface>
```

The destination address identifies the remote network, the subnet mask identifies its size, and the exit interface specifies where the router must forward packets.

### R1 — Route to Office B

```text
R1(config)# ip route 192.168.20.128 255.255.255.224 Serial0/0/0
```

### R2 — Route to Office A

```text
R2(config)# ip route 192.168.10.64 255.255.255.192 Serial0/0/0
```

These routes use the local serial interface rather than a neighbouring router's IP address. This approach is appropriate for the point-to-point serial link used in this project. On multi-access Ethernet networks, a next-hop address or a fully specified static route is generally preferable to an exit-interface-only route.

## Reproducing the lab

To reproduce the configuration, build the topology and assign the addresses in the IP addressing table. Enable each router interface using `no shutdown`. Configure serial clocking on the DCE end of the WAN link if required, set the PCs' default gateways, and apply the two static routes above.

For example, `clock rate 64000` can be used on a DCE serial interface in Packet Tracer. This is an illustrative setting, not a recorded clock rate from the completed simulation.

Save the router configurations with `copy running-config startup-config` if persistence is required.

## Verification and results ✅

### Router verification

The following commands are used in privileged EXEC mode:

```text
show ip interface brief
show ip route
```

The expected network routes are summarised below (local `/32` routes are omitted from this summary).

| Router | Code | Destination | Exit interface |
| --- | --- | --- | --- |
| R1 | C | 192.168.10.64/26 | GigabitEthernet0/0 |
| R1 | C | 10.0.0.4/30 | Serial0/0/0 |
| R1 | S | 192.168.20.128/27 | Serial0/0/0 |
| R2 | C | 192.168.20.128/27 | GigabitEthernet0/0 |
| R2 | C | 10.0.0.4/30 | Serial0/0/0 |
| R2 | S | 192.168.10.64/26 | Serial0/0/0 |

| Routing table code | Meaning |
| --- | --- |
| `C` | Directly connected network |
| `L` | Local router interface address, represented by a /32 host route on IOS versions that display local routes |
| `S` | Manually configured static route |

### Connectivity tests

Before static routing, local and serial connectivity should work, but communication between the remote LANs should fail. After configuring both static routes, end-to-end communication should succeed.

| Test | Expected before static routing | After configuration |
| --- | --- | --- |
| PC-A → R1 local gateway | Success | Expected success |
| PC-B → R2 local gateway | Success | Expected success |
| R1 → R2 across the serial link | Success | Expected success |
| PC-A → PC-B | Failure | Success (verified) |
| PC-B → PC-A | Failure | Success (verified) |

From PC-A:

```text
ping 192.168.20.130
```

From PC-B:

```text
ping 192.168.10.66
```

### Completed verification checklist

- [x] All configured router interfaces were up/up.
- [x] Both routers had two directly connected networks.
- [x] Both routers had a static route towards the remote LAN.
- [x] PC-A successfully pinged PC-B.
- [x] PC-B successfully pinged PC-A.

These results were confirmed during the practical exercise. The tables above summarise the expected routing entries and the reported verification results; they are not verbatim captures of IOS output.

## Key takeaways

- Static routes must refer to the correct destination network and subnet mask.
- Routers automatically learn operational, directly connected networks, including WAN links.
- An exit interface is a local port, not an IP address.
- Correct routing must exist in both directions for successful end-to-end communication.
- Routing tables and interface status should be checked alongside ping results.
