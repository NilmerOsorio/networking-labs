# 🛣️ Routing

This topic groups my Cisco Packet Tracer activities about moving packets between networks, from manually entered routes to dynamically learned ones.

## 📚 Structure

- `static/` — static routing: `labs/` (guided basics) and `exercises/` (next-hop, exit-interface, and multi-LAN topologies).
- `dynamic/` — routing protocols, each with its own folder:
  - `rip/` — RIP / RIPv2 basics and practice.
  - `ospf/` — single-area OSPF.
  - `eigrp/` — EIGRP in a redundant enterprise topology.

## 📂 Activity Index

### Static Routing

| Type | Activity | Documentation |
| --- | --- | --- |
| Lab | Static Routing Basics | [labs/01-static-routing-basics/README.md](static/labs/01-static-routing-basics/README.md) |
| Exercise | Two-Router, Two-LAN Exit-Interface Static Routing | [static/exercises/01-two-router-two-lan-exit-interface-static/README.md](static/exercises/01-two-router-two-lan-exit-interface-static/README.md) |
| Exercise | Next-Hop Static Routing | [static/exercises/02-next-hop-static-routing/README.md](static/exercises/02-next-hop-static-routing/README.md) |
| Exercise | Three-Router, Six-LAN Static Routing | [static/exercises/03-three-router-six-lan-static-routing/README.md](static/exercises/03-three-router-six-lan-static-routing/README.md) |

### Dynamic Routing

| Protocol | Type | Activity | Documentation |
| --- | --- | --- | --- |
| RIP | Lab | RIP Routing Basics | [dynamic/rip/labs/01-rip-routing-basics/README.md](dynamic/rip/labs/01-rip-routing-basics/README.md) |
| RIPv2 | Exercise | Four-Router Ring with RIPv2 | [dynamic/rip/exercises/01-ripv2-four-router-ring/README.md](dynamic/rip/exercises/01-ripv2-four-router-ring/README.md) |
| RIPv2 | Exercise | Three-Router, Six-LAN RIPv2 | [dynamic/rip/exercises/02-three-router-six-lan-ripv2/README.md](dynamic/rip/exercises/02-three-router-six-lan-ripv2/README.md) |
| OSPF | Exercise | Single-Area OSPF | [dynamic/ospf/exercises/01-ospf-single-area/README.md](dynamic/ospf/exercises/01-ospf-single-area/README.md) |
| EIGRP | Exercise | Redundant Enterprise Network | [dynamic/eigrp/exercises/01-eigrp-redundant-enterprise/README.md](dynamic/eigrp/exercises/01-eigrp-redundant-enterprise/README.md) |

## 🧭 Learning Path

1. Understand IP addressing, subnet masks, and default gateways.
2. Configure directly connected interfaces and verify with `show ip interface brief`.
3. Add static routes (`ip route`) and confirm with `show ip route` (`C`, `L`, `S` codes).
4. Compare manual routes with dynamic protocols: RIP (hop count), OSPF (link state / cost), EIGRP (composite metric / DUAL).
5. Verify with `show ip protocols`, `show ip route`, `ping`, and `tracert`/`traceroute`.

---

⬅️ Back to the [repository README](../../README.md).
