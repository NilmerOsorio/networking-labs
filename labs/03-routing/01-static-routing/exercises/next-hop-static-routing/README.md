# Next-Hop Static Routing Lab

## 📖 Lab Overview

This lab demonstrates how to connect three company offices using next-hop static routing in Cisco Packet Tracer. Each office has a local area network (LAN), and the three routers communicate through two point-to-point serial wide area network (WAN) links.

Static routes are configured manually using the IP address of the immediate neighbouring router. This allows packets to reach remote networks, including destinations that are more than one router away, without relying on a dynamic routing protocol.

The completed network provides bidirectional connectivity between all three offices and allows every PC to reach all configured router interfaces.

## Lab Objectives

- Calculate IPv4 subnet masks, usable address ranges and broadcast addresses.
- Configure router interfaces, PC addresses and default gateways.
- Identify directly connected and remote networks.
- Configure static routes using next-hop IP addresses.
- Establish connectivity across multiple routers, including remote WAN networks.
- Verify routing table entries, interface status and end-to-end connectivity using Cisco IOS commands and PC connectivity tests.

## 🖧 Network Topology

The network uses a linear three-router topology, with one office LAN connected to each router. R2 acts as the central router between R1 and R3.

```mermaid
flowchart TB
    PCA["PC-A<br/>192.168.30.130/26"] --- SW1["SW1 — Cisco 2960"]
    SW1 ---|G0/0| R1["R1 — Cisco 1941<br/>LAN gateway: 192.168.30.129"]
    R1 ---|"WAN 1: 10.10.10.8/30"| R2["R2 — Cisco 1941<br/>LAN gateway: 172.16.40.65"]
    R2 ---|"WAN 2: 10.10.10.20/30"| R3["R3 — Cisco 1941<br/>LAN gateway: 192.168.50.161"]
    R2 ---|G0/0| SW2["SW2 — Cisco 2960"]
    SW2 --- PCB["PC-B<br/>172.16.40.66/27"]
    R3 ---|G0/0| SW3["SW3 — Cisco 2960"]
    SW3 --- PCC["PC-C<br/>192.168.50.162/28"]
```

### Equipment and software

| Quantity | Device or component | Purpose |
| ---: | --- | --- |
| 3 | Cisco 1941 routers | IPv4 routing between networks |
| 3 | Cisco 2960 switches | Ethernet connectivity within each office |
| 3 | PC-PT end devices | Connectivity testing |
| 3 | HWIC-2T serial modules | Router-to-router serial connections |
| 6 | Copper straight-through cables | PC-to-switch and switch-to-router connections |
| 2 | Serial DCE/DTE connections | Point-to-point WAN links |

**Environment:** Cisco Packet Tracer and Cisco IOS.

### Physical connections

| Device and interface | Device and interface | Connection type |
| --- | --- | --- |
| PC-A FastEthernet0 | SW1 FastEthernet0/1 | Copper straight-through |
| SW1 GigabitEthernet0/1 | R1 GigabitEthernet0/0 | Copper straight-through |
| R1 Serial0/0/0 | R2 Serial0/0/0 | Serial (R1 DCE) |
| PC-B FastEthernet0 | SW2 FastEthernet0/1 | Copper straight-through |
| SW2 GigabitEthernet0/1 | R2 GigabitEthernet0/0 | Copper straight-through |
| R2 Serial0/0/1 | R3 Serial0/0/0 | Serial (R2 DCE) |
| R3 GigabitEthernet0/0 | SW3 GigabitEthernet0/1 | Copper straight-through |
| SW3 FastEthernet0/1 | PC-C FastEthernet0 | Copper straight-through |

## IP Addressing Plan

### Network addressing and subnetting

The lab uses five non-overlapping private IPv4 networks with four different prefix lengths. The `/30` WAN subnets provide two usable addresses each, one for each router interface on the serial link.

| Network | Network address | Prefix | Subnet mask | First usable IP | Last usable IP | Broadcast address | Usable hosts |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| LAN A | 192.168.30.128 | /26 | 255.255.255.192 | 192.168.30.129 | 192.168.30.190 | 192.168.30.191 | 62 |
| LAN B | 172.16.40.64 | /27 | 255.255.255.224 | 172.16.40.65 | 172.16.40.94 | 172.16.40.95 | 30 |
| LAN C | 192.168.50.160 | /28 | 255.255.255.240 | 192.168.50.161 | 192.168.50.174 | 192.168.50.175 | 14 |
| WAN 1 | 10.10.10.8 | /30 | 255.255.255.252 | 10.10.10.9 | 10.10.10.10 | 10.10.10.11 | 2 |
| WAN 2 | 10.10.10.20 | /30 | 255.255.255.252 | 10.10.10.21 | 10.10.10.22 | 10.10.10.23 | 2 |

### Router interface addressing

| Router | Interface | Network | IP address | Subnet mask |
| --- | --- | --- | --- | --- |
| R1 | GigabitEthernet0/0 | LAN A | 192.168.30.129 | 255.255.255.192 |
| R1 | Serial0/0/0 | WAN 1 | 10.10.10.10 | 255.255.255.252 |
| R2 | Serial0/0/0 | WAN 1 | 10.10.10.9 | 255.255.255.252 |
| R2 | GigabitEthernet0/0 | LAN B | 172.16.40.65 | 255.255.255.224 |
| R2 | Serial0/0/1 | WAN 2 | 10.10.10.21 | 255.255.255.252 |
| R3 | Serial0/0/0 | WAN 2 | 10.10.10.22 | 255.255.255.252 |
| R3 | GigabitEthernet0/0 | LAN C | 192.168.50.161 | 255.255.255.240 |

### PC addressing and default gateways

| PC | Interface | IP address | Subnet mask | Default gateway |
| --- | --- | --- | --- | --- |
| PC-A | FastEthernet0 | 192.168.30.130 | 255.255.255.192 | 192.168.30.129 |
| PC-B | FastEthernet0 | 172.16.40.66 | 255.255.255.224 | 172.16.40.65 |
| PC-C | FastEthernet0 | 192.168.50.162 | 255.255.255.240 | 192.168.50.161 |

Each PC uses its local router's LAN interface as its default gateway. This is the router to which the PC sends packets destined for other networks.

## ⚙️ Network Configuration

The following Cisco IOS command sequences reproduce the confirmed interface addressing and operational settings used in the lab. They describe the relevant interface configuration rather than a complete `show running-config` export.

The serial DCE interfaces provide clocking at 64,000 bits per second using `clock rate 64000`. All seven configured router interfaces are enabled with `no shutdown`.

### R1 — Interface configuration

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.30.129 255.255.255.192
 no shutdown
 exit
interface Serial0/0/0
 ip address 10.10.10.10 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
```

### R2 — Interface configuration

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 172.16.40.65 255.255.255.224
 no shutdown
 exit
interface Serial0/0/0
 ip address 10.10.10.9 255.255.255.252
 no shutdown
 exit
interface Serial0/0/1
 ip address 10.10.10.21 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
```

### R3 — Interface configuration

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.50.161 255.255.255.240
 no shutdown
 exit
interface Serial0/0/0
 ip address 10.10.10.22 255.255.255.252
 no shutdown
 exit
end
```

### End-device configuration

The three PCs were configured using **Desktop → IP Configuration** in Packet Tracer, with the IPv4 addresses, subnet masks and default gateways specified in the PC addressing table.

## Static Routing Configuration

### Directly connected and remote networks

A router automatically learns its directly connected networks when the corresponding interfaces are correctly configured and operational. In this lab, static routes are used to reach the remaining remote networks.

| Router | Directly connected networks | Remote networks | Static routes |
| --- | --- | --- | ---: |
| R1 | LAN A, WAN 1 | LAN B, LAN C, WAN 2 | 3 |
| R2 | LAN B, WAN 1, WAN 2 | LAN A, LAN C | 2 |
| R3 | LAN C, WAN 2 | LAN A, LAN B, WAN 1 | 3 |
| **Total** | | | **8** |

### Next-hop routing syntax

```cisco
ip route <destination-network> <subnet-mask> <next-hop-ip>
```

The destination network and subnet mask identify the remote network, whilst the next-hop IP address identifies the immediate neighbouring router to which the packet should be forwarded. Each router along the path makes its own forwarding decision.

The lab includes specific routes to remote WAN subnets as well as remote LANs. The WAN routes enable communication with remote serial interfaces themselves; they are not required merely to forward packets through those links towards a remote LAN.

### R1 — Static routes

R1 forwards traffic towards LAN B, LAN C and WAN 2 through R2's WAN 1 interface (`10.10.10.9`).

```cisco
configure terminal
ip route 172.16.40.64 255.255.255.224 10.10.10.9
ip route 192.168.50.160 255.255.255.240 10.10.10.9
ip route 10.10.10.20 255.255.255.252 10.10.10.9
end
```

### R2 — Static routes

R2 forwards traffic towards LAN A through R1 (`10.10.10.10`) and towards LAN C through R3 (`10.10.10.22`).

```cisco
configure terminal
ip route 192.168.30.128 255.255.255.192 10.10.10.10
ip route 192.168.50.160 255.255.255.240 10.10.10.22
end
```

### R3 — Static routes

R3 forwards traffic towards LAN A, LAN B and WAN 1 through R2's WAN 2 interface (`10.10.10.21`).

```cisco
configure terminal
ip route 192.168.30.128 255.255.255.192 10.10.10.21
ip route 172.16.40.64 255.255.255.224 10.10.10.21
ip route 10.10.10.8 255.255.255.252 10.10.10.21
end
```

### Saving the configuration

The configurations were saved on all three routers using the following privileged EXEC command:

```cisco
copy running-config startup-config
```

## ✅ Verification and Results

The results below are based on the completed Packet Tracer implementation. Interface status, route counts and ping results were confirmed during practical testing. The traceroute output is the actual recorded PC-A command output.

### Interface and routing table verification

The following Cisco IOS commands were used to check interface status and installed routes:

```cisco
show ip interface brief
show ip route
show ip route static
```

All seven configured router interfaces were confirmed to be `up/up`. All eight static routes were installed successfully.

| Routing table code | Meaning | R1 | R2 | R3 |
| --- | --- | ---: | ---: | ---: |
| `C` | Directly connected network | 2 | 3 | 2 |
| `L` | Local interface address (/32) | 2 | 3 | 2 |
| `S` | Static route | 3 | 2 | 3 |
| **Total** | **Installed route entries** | **7** | **8** | **7** |

Each router has a route towards all five network prefixes. These counts are the confirmed routing table results, not a simulated CLI transcript.

### LAN-to-LAN connectivity

The following six directional PC-to-PC ping tests were performed successfully from the PCs' **Desktop → Command Prompt**.

| Source | Destination | Command | Result |
| --- | --- | --- | --- |
| PC-A | PC-B | `ping 172.16.40.66` | Success |
| PC-A | PC-C | `ping 192.168.50.162` | Success |
| PC-B | PC-A | `ping 192.168.30.130` | Success |
| PC-B | PC-C | `ping 192.168.50.162` | Success |
| PC-C | PC-A | `ping 192.168.30.130` | Success |
| PC-C | PC-B | `ping 172.16.40.66` | Success |

**Result: 6 out of 6 tests successful.** All three offices can communicate in both directions.

### Router interface reachability

Each PC also successfully pinged all seven configured router interfaces, including the remote WAN interfaces.

| Destination interface | Destination IP | From PC-A | From PC-B | From PC-C |
| --- | --- | --- | --- | --- |
| R1 GigabitEthernet0/0 | 192.168.30.129 | Success | Success | Success |
| R1 Serial0/0/0 | 10.10.10.10 | Success | Success | Success |
| R2 Serial0/0/0 | 10.10.10.9 | Success | Success | Success |
| R2 GigabitEthernet0/0 | 172.16.40.65 | Success | Success | Success |
| R2 Serial0/0/1 | 10.10.10.21 | Success | Success | Success |
| R3 Serial0/0/0 | 10.10.10.22 | Success | Success | Success |
| R3 GigabitEthernet0/0 | 192.168.50.161 | Success | Success | Success |

**Result: 21 out of 21 tests successful.** Combined with the LAN-to-LAN tests, all 27 final connectivity tests succeeded.

### Multi-hop path verification

A traceroute was performed from PC-A to PC-C to verify the path through the three routers. Unlike a ping, which tests reachability, traceroute identifies the responding Layer 3 hops along the path.

Actual Packet Tracer output:

```text
C:\>tracert 192.168.50.162

Tracing route to 192.168.50.162 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      192.168.30.129
  2   3 ms      1 ms      4 ms      10.10.10.9
  3   3 ms      3 ms      1 ms      10.10.10.22
  4   1 ms      1 ms      5 ms      192.168.50.162

Trace complete.

C:\>
```

| Hop | Device | Responding IP address |
| ---: | --- | --- |
| 1 | R1 | 192.168.30.129 |
| 2 | R2 | 10.10.10.9 |
| 3 | R3 | 10.10.10.22 |
| 4 | PC-C | 192.168.50.162 |

The recorded path matches the network topology: PC-A → R1 → R2 → R3 → PC-C. The Layer 2 switches do not appear as IP hops because they do not decrement the IPv4 Time to Live (TTL) field.

### Final results summary

| Verification | Result |
| --- | --- |
| Operational router interfaces | 7/7 up/up |
| Installed static routes | 8/8 |
| Routing table counts | Matched on all three routers |
| LAN-to-LAN ping tests | 6/6 successful |
| PC-to-router-interface ping tests | 21/21 successful |
| Total final ping tests | 27/27 successful |
| PC-A to PC-C traceroute | Completed via R1, R2 and R3 |
| Router configurations | Saved on all three routers |

## Conclusion

This lab successfully demonstrates next-hop static routing across a three-router network. By configuring eight specific static routes, the routers can reach all five networks without default routes or dynamic routing protocols.

The practical results confirm successful bidirectional communication between all three offices, reachability of every configured router interface from each PC, and the expected multi-hop path between the two outer offices.

The key lesson is that each router needs an appropriate route towards the packet's destination and a resolvable next hop. Successful end-to-end communication also requires a valid return path. Together, the addressing plan, routing configuration and verification results demonstrate a functional static routing implementation.
