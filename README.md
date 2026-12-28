# 🌐 Networking Lab

Welcome to my **Networking Lab**! 🚀

This repository is where I explore computer networking, build network simulations, and document what I learn through hands-on activities using **Cisco Packet Tracer**.

I want to understand how devices communicate and how networks support the applications we use and build. Beyond configuring devices or following instructions, I want to understand **why each configuration is needed, how it affects communication, and how to identify problems when something doesn't work.**

My goal is to **connect networking theory with practical experience** and strengthen my technical skills through each activity.

## 🎯 What You'll Find Here

- 🔀 **Switching & VLANs:** Activities focused on network segmentation, access ports, and trunk links.
- 🧮 **IP Addressing & Subnetting:** Exercises to understand network addressing and organize devices into subnets.
- 🛣️ **Routing & Connectivity:** Practice configuring communication between different networks (static, RIP, OSPF, and EIGRP).
- 🧪 **Network Simulations:** Cisco Packet Tracer projects for exploring network behavior.
- 🏗️ **Self-Directed Projects:** Complete, multi-topic network designs built around realistic scenarios (starting with Mike's Coffee Shop).
- 🔍 **Verification & Troubleshooting:** Commands, connectivity tests, and evidence used to evaluate configurations.
- 📝 **Learning Notes:** Configuration decisions, challenges, and lessons learned.

*The topics will grow as I explore more networking concepts.*

## 🧰 Tools & Technologies

The tools and concepts I use or plan to explore include:

- **Network Simulation:** Cisco Packet Tracer.
- **Device Configuration:** Cisco IOS commands for switches and routers.
- **Networking Fundamentals:** IPv4 addressing, subnetting, Ethernet, VLANs, trunking, and routing.
- **Documentation & Version Control:** Markdown, Git, and GitHub.

Each activity includes the files and documentation relevant to its requirements.

## 📂 How This Repository Is Organized

The repository is organized as a **learning journey by topic**, rather than as a flat collection of class assignments:

```text
topics/       # Activities grouped by networking topic (the building blocks)
  ├─ labs/    # Guided / class activities
  └─ exercises/  # Additional practice
projects/     # Self-directed, multi-topic projects applying those building blocks
docs/         # Notes, templates, and progress tracking
```

Every activity folder follows the same simple layout:

- `README.md` — objectives, topology, addressing, configuration, verification, and takeaways.
- `topology.pkt` (or `.pka`) — the Cisco Packet Tracer file.
- `requirements/` — original activity brief, when available.
- `screenshots/` — topology diagrams and verification evidence.
- `configs/` — device configuration exports (when added).

To explore an activity, read its documentation and open its `.pkt` or `.pka` file in **Cisco Packet Tracer**.

## 📚 Activities Index

### 01 — Network Fundamentals

| Type | Activity | Documentation | Packet Tracer |
| --- | --- | --- | --- |
| Lab | Create a Simple Network | [README](topics/01-network-fundamentals/labs/01-create-a-simple-network/README.md) | [topology.pka](topics/01-network-fundamentals/labs/01-create-a-simple-network/topology.pka) |
| Lab | Configure a Wireless Router and Client | [README](topics/01-network-fundamentals/labs/02-configure-a-wireless-router-and-client/README.md) | [topology.pka](topics/01-network-fundamentals/labs/02-configure-a-wireless-router-and-client/topology.pka) |

### 02 — Switching & VLANs

| Type | Activity | Documentation | Packet Tracer |
| --- | --- | --- | --- |
| Lab | VLAN Configuration & Router-on-a-Stick | [README](topics/02-switching-vlans/labs/01-vlan-router-on-a-stick/README.md) | [topology.pkt](topics/02-switching-vlans/labs/01-vlan-router-on-a-stick/topology.pkt) |

### 03 — Routing

See the [routing topic overview](topics/03-routing/README.md) for the full breakdown by protocol.

| Type | Activity | Documentation | Packet Tracer |
| --- | --- | --- | --- |
| Lab | Static Routing Basics | [README](topics/03-routing/static/labs/01-static-routing-basics/README.md) | [topology.pkt](topics/03-routing/static/labs/01-static-routing-basics/topology.pkt) |
| Exercise | Two-Router, Two-LAN Exit-Interface Static Routing | [README](topics/03-routing/static/exercises/01-two-router-two-lan-exit-interface-static/README.md) | [topology.pkt](topics/03-routing/static/exercises/01-two-router-two-lan-exit-interface-static/topology.pkt) |
| Exercise | Next-Hop Static Routing | [README](topics/03-routing/static/exercises/02-next-hop-static-routing/README.md) | [topology.pkt](topics/03-routing/static/exercises/02-next-hop-static-routing/topology.pkt) |
| Exercise | Three-Router, Six-LAN Static Routing | [README](topics/03-routing/static/exercises/03-three-router-six-lan-static-routing/README.md) | [topology.pkt](topics/03-routing/static/exercises/03-three-router-six-lan-static-routing/topology.pkt) |
| Lab | RIP Routing Basics | [README](topics/03-routing/dynamic/rip/labs/01-rip-routing-basics/README.md) | [topology.pkt](topics/03-routing/dynamic/rip/labs/01-rip-routing-basics/topology.pkt) |
| Exercise | RIPv2 Four-Router Ring | [README](topics/03-routing/dynamic/rip/exercises/01-ripv2-four-router-ring/README.md) | [topology.pkt](topics/03-routing/dynamic/rip/exercises/01-ripv2-four-router-ring/topology.pkt) |
| Exercise | Three-Router, Six-LAN RIPv2 | [README](topics/03-routing/dynamic/rip/exercises/02-three-router-six-lan-ripv2/README.md) | [topology.pkt](topics/03-routing/dynamic/rip/exercises/02-three-router-six-lan-ripv2/topology.pkt) |
| Exercise | Single-Area OSPF | [README](topics/03-routing/dynamic/ospf/exercises/01-ospf-single-area/README.md) | [topology.pkt](topics/03-routing/dynamic/ospf/exercises/01-ospf-single-area/topology.pkt) |
| Exercise | EIGRP Redundant Enterprise Network | [README](topics/03-routing/dynamic/eigrp/exercises/01-eigrp-redundant-enterprise/README.md) | [topology.pkt](topics/03-routing/dynamic/eigrp/exercises/01-eigrp-redundant-enterprise/topology.pkt) |

## 🏗️ Self-Directed Projects

Multi-topic network designs built around a realistic scenario. See the [projects overview](projects/README.md) for what belongs here.

| # | Project | Documentation |
| --- | --- | --- |
| 01 | Mike's Coffee Shop Network (VLANs, router-on-a-stick, SSH, DHCP, ACLs, guest Wi-Fi) | [README](projects/01-coffee-shop-network/README.md) |

## 📝 Learning Approach

I want to understand the reasoning behind a working network and develop the skills to troubleshoot it independently.

For each activity, I aim to:

1. 💡 Understand the requirements and expected network behavior.
2. 🗺️ Review the topology and plan the addressing and connections.
3. ⚙️ Configure the necessary devices and network features.
4. 🔎 Verify settings using relevant device commands.
5. 🧪 Test connectivity and investigate unexpected results.
6. 📝 Document the process, evidence, and lessons learned.

A successful connectivity test is one part of the process. Explaining **why communication works—or why it should be restricted—is part of the learning too.**

## 📈 Progress & Notes

- [Progress tracker](docs/progress.md) — what's done, what's in progress, and what's next.
- [Concept notes](docs/notes/README.md) — reusable cheat sheets and explanations.
- [Activity README template](docs/templates/activity-readme.md) — structure for new entries.
- [Project README template](docs/templates/project-readme.md) — structure for new self-directed projects.

## 🌱 The Bigger Picture

Understanding networks helps me see how information travels, how devices find each other, and how configuration decisions affect communication.

This repository represents my journey toward building a stronger foundation in **networking, logical thinking, and problem-solving**.

I'm here to practice, make mistakes, troubleshoot, and improve—one lab at a time.

---

⭐ **Thanks for stopping by!** Feel free to explore the activities and follow my progress as I learn more about computer networking.
