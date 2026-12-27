# 🏗️ Self-Directed Projects

This area is for **projects I designed or built on my own terms**, combining multiple networking topics into a complete scenario.

- `topics/` = the building blocks I practise (one concept at a time: VLANs, static routing, RIP, OSPF, EIGRP).
- `projects/` = applying several building blocks together to solve a realistic business need.

A project here typically includes:
- A scenario and requirements (what the "client" actually needs).
- A design: topology, VLAN/addressing plan, and a traffic/access matrix.
- A Cisco Packet Tracer implementation (`packet-tracer/topology.pkt`).
- Device configuration exports (`configs/`) and screenshots (`screenshots/`).
- Verification against **both allowed and blocked** traffic (`verification/`).
- Reflection on decisions, troubleshooting, and what I'd improve next.

## 📂 Project Index

| # | Project | Topics combined | Documentation | Status |
| --- | --- | --- | --- | --- |
| 01 | [Mike's Coffee Shop Network](01-coffee-shop-network/README.md) | VLANs, trunking, router-on-a-stick, switch hardening, SSH, DHCP, ACLs, wireless | [README](01-coffee-shop-network/README.md) | Build complete — verification outputs to be added |

## 🧩 Adding a New Project

Copy [`docs/templates/project-readme.md`](../docs/templates/project-readme.md) into `projects/0N-<project-name>/README.md`, use the same naming conventions as the rest of the repository (`topology.pkt`, `topology.png`, kebab-case), and add it to the index above, the [root README](../README.md), and [docs/progress.md](../docs/progress.md).

---

⬅️ Back to the [repository README](../README.md).
