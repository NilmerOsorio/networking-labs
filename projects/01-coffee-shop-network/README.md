# ☕ Project 01: Mike's Coffee Shop Network

| Field | Value |
| --- | --- |
| Type | Self-directed project |
| Date | 2026-12-26 (documented) |
| Status | Packet Tracer build complete — verification outputs to be added |
| Topics combined | VLANs, trunking, router-on-a-stick, switch hardening, SSH, DHCP, ACLs, wireless |
| Tool | Cisco Packet Tracer 9 |

## 🎯 Scenario & Objective

Mike is opening a small neighborhood coffee shop next week and has no network yet. I designed and built one from scratch to meet three business needs:

1. **A secure office network** for payroll, invoices, schedules, and reports (Manager PC and Office Printer).
2. **A reliable, isolated point-of-sale (POS) network** for processing payments (POS Terminal and Receipt Printer).
3. **Free guest Wi-Fi** for customers — with internet access but **no access to internal business networks**.

The goal was not just to make devices ping each other, but to design a network that matches the business: **segmented, documented, remotely manageable, and secure**.

## 🗂️ Project Files

- [Packet Tracer project](packet-tracer/CoffeeShop.pkt) — `CoffeeShop.pkt`
- [Requirements & traffic matrix](design/requirements.md)
- [Topology diagram](design/topology.md)
- [Addressing & port plan](design/addressing.md)
- Device configs: [CoffeeShop-RTR.cfg](configs/CoffeeShop-RTR.cfg), [CoffeeShop-SW.cfg](configs/CoffeeShop-SW.cfg)
- `screenshots/` — topology and verification screenshots (to add)
- [Verification checklist & results](verification/README.md)

## 🧭 Design Overview

**ISP** (Cloud-PT) connects to **CoffeeShop-RTR** (Cisco 2911) on `Gig0/0`, and the router connects to **CoffeeShop-SW** (3560-24PS) on `Gig0/1` as an 802.1Q **trunk** carrying all four VLANs. Although the 3560 is a multilayer switch, `ip routing` is **not** enabled — it works as a Layer 2 access switch with a management SVI, and inter-VLAN routing happens on the router's subinterfaces (**router-on-a-stick**). The router also provides **DHCP** for every PC/laptop and enforces an **ACL** to keep guests out of business networks.

```mermaid
flowchart LR
    ISP["☁️ ISP · Cloud-PT"] ---|"Ethernet6 ↔ Gig0/0"| RTR["CoffeeShop-RTR · 2911<br/>router-on-a-stick · DHCP · ACL"]
    RTR ---|"Gig0/1 ↔ Gig0/1 · trunk"| SW["CoffeeShop-SW · 3560-24PS<br/>VLANs · SVI 192.168.99.2 · SSH · PoE"]
    SW ---|"Fa0/1"| MPC["Manager PC (DHCP)"]
    SW ---|"Fa0/2"| OPR["Office Printer<br/>192.168.10.10"]
    SW ---|"Fa0/6"| POS["POS Terminal (DHCP)"]
    SW ---|"Fa0/7"| RPR["Receipt Printer<br/>192.168.20.10"]
    SW ---|"Fa0/11 · PoE"| AP["Guest Wi-Fi · AccessPoint-PT<br/>SSID: CoffeeShop-Guest"]
    AP -.->|Wi-Fi| G1["Guest 1 (DHCP)"]
    AP -.->|Wi-Fi| G2["Guest 2 (DHCP)"]
    SW -.->|"SVI Vlan99"| MGMT["Network Management<br/>192.168.99.0/24"]
```

### Four VLANs, two different "management" networks

| VLAN | Purpose | Subnet / gateway | Members / ports |
| --- | --- | --- | --- |
| `10` | Management **office** (employees) | `192.168.10.0/24` · `.1` | Manager PC (DHCP) `Fa0/1`, Office Printer `192.168.10.10` `Fa0/2`, spare `Fa0/3–Fa0/5` |
| `20` | Point of Sale | `192.168.20.0/24` · `.1` | POS Terminal (DHCP) `Fa0/6`, Receipt Printer `192.168.20.10` `Fa0/7`, spare `Fa0/8–Fa0/10` |
| `30` | Guest Wi-Fi | `192.168.30.0/24` · `.1` | AccessPoint-PT on `Fa0/11` (PoE) + Guest 1 & Guest 2 (DHCP over Wi-Fi) |
| `99` | Network **management** | `192.168.99.0/24` · `.1` | Switch `interface Vlan99` `192.168.99.2` only |

> The **management office VLAN** (where employees work) and the **network management VLAN** (used to manage the switch) are two completely different things and stay separate. In a production network the AP's management interface would normally live in VLAN 99 while client traffic is mapped to a guest VLAN per SSID; here the AP and guest clients are both in VLAN 30 to keep the lab focused on core concepts.

## 📋 Addressing Summary

All subnets use `/24` (`255.255.255.0`). **All PCs and laptops obtain their IPv4 configuration automatically via DHCP** from `CoffeeShop-RTR`. Only the two printers have fixed, manually assigned addresses:

| Device | IPv4 address | Assignment |
| --- | --- | --- |
| Office Printer | `192.168.10.10/24` | Static (fixed), gateway `192.168.10.1`, DNS `8.8.8.8` |
| Receipt Printer | `192.168.20.10/24` | Static (fixed), gateway `192.168.20.1`, DNS `8.8.8.8` |
| Manager PC | DHCP pool `MANAGEMENT_OFFICE` | `192.168.10.21–254`, gateway `192.168.10.1` |
| POS Terminal | DHCP pool `POS` | `192.168.20.21–254`, gateway `192.168.20.1` |
| Guest 1 / Guest 2 | DHCP pool `GUEST_WIFI` | `192.168.30.21–254`, gateway `192.168.30.1` |
| Switch `interface Vlan99` | `192.168.99.2/24` | Static (fixed), default gateway `192.168.99.1` |
| Router `Gig0/0` (to ISP `Ethernet6`) | *Unassigned* | Description `TO_ISP` — internet/NAT/default route deferred |

The router excludes `.1`–`.20` from DHCP in each of the three user subnets (`ip dhcp excluded-address`) so gateways, printers, and other infrastructure hold predictable static addresses. VLAN 99 has no DHCP pool — the switch SVI is static.

## ⚙️ Configuration Summary

Full device configs are saved in [`configs/`](configs/CoffeeShop-RTR.cfg) — see also [CoffeeShop-SW.cfg](configs/CoffeeShop-SW.cfg).

### Switch (`CoffeeShop-SW`, 3560-24PS) — security & management
- Hostname `CoffeeShop-SW`, `no ip domain-lookup`, `enable secret`, `service password-encryption`, MOTD banner (`Unauthorised access is prohibited.`), console password with `logging synchronous` and `login`.
- SSH remote management: `ip ssh version 2`, `ip domain-name NilmerOsorio.local`, local user `admin` with privilege 15, VTY lines `login local` + `transport input ssh` (Telnet disabled).
- `interface Vlan99` (`SWITCH_MANAGEMENT`) with `192.168.99.2/24` and `ip default-gateway 192.168.99.1`.

### Switch — VLANs & ports
- `Fa0/1–Fa0/5`: `MANAGEMENT_OFFICE_DEVICES`, access VLAN 10 + `spanning-tree portfast`.
- `Fa0/6–Fa0/10`: `POS_DEVICES`, access VLAN 20 + `spanning-tree portfast`.
- `Fa0/11`: `GUEST_WIRELESS_ACCESS_POINT`, access VLAN 30 + `spanning-tree portfast`; the 3560-24PS provides PoE to the AP.
- `Gig0/1` (`TO_COFFEESHOP_RTR`): `switchport mode trunk`, `switchport trunk encapsulation dot1q`, `switchport trunk allowed vlan 10,20,30,99`.

### Router (`CoffeeShop-RTR`, 2911) — base config, SSH & router-on-a-stick
- Hostname `CoffeeShop-RTR`, `no ip domain-lookup`, `enable secret`, `service password-encryption`, MOTD banner, console password with `logging synchronous` and `login`.
- SSH remote management matching the switch: `ip domain-name NilmerOsorio.local`, local user `admin` with privilege 15, `crypto key generate rsa`, `ip ssh version 2`, and VTY lines `login local`, `transport input ssh`, `exec-timeout 5 0`, `logging synchronous` (Telnet disabled).
- `Gig0/0` (`TO_ISP`): no IP address yet. `Gig0/1` (`TO_COFFEESHOP_SW`): no IP on the physical interface, with four dot1Q subinterfaces:

| Subinterface | Description | Encapsulation | IP address |
| --- | --- | --- | --- |
| `Gig0/1.10` | `MANAGEMENT_OFFICE_GATEWAY` | `dot1Q 10` | `192.168.10.1/24` |
| `Gig0/1.20` | `POS_GATEWAY` | `dot1Q 20` | `192.168.20.1/24` |
| `Gig0/1.30` | `GUEST_WIFI_GATEWAY` | `dot1Q 30` | `192.168.30.1/24` |
| `Gig0/1.99` | `NETWORK_MANAGEMENT_GATEWAY` | `dot1Q 99` | `192.168.99.1/24` |

### Router — DHCP
Three pools (`MANAGEMENT_OFFICE`, `POS`, `GUEST_WIFI`) with `network`, `default-router`, and `dns-server 8.8.8.8`. `ip dhcp excluded-address` reserves `.1`–`.20` in each subnet. For a business this size, router-provided DHCP is sufficient; a larger network would use dedicated DHCP servers with **DHCP relay** on the router.

### Router — ACL (`GUEST_RESTRICTIONS`)
Applied **inbound** on `Gig0/1.30` (guest Wi-Fi gateway):

```text
permit udp any eq bootpc any eq bootps
deny   ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny   ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
deny   ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
permit ip 192.168.30.0 0.0.0.255 any
```

**Order matters:** `permit udp any eq bootpc any eq bootps` (DHCP) must come **before** the deny statements. Without it, wireless clients fail to get an address and fall back to `169.254.x.x` APIPA — leftover APIPA entries are still visible in both guest laptops' saved settings from before the fix.

### End devices
- Printers hold static addresses `192.168.10.10` (Office Printer) and `192.168.20.10` (Receipt Printer), both with `/24` mask, VLAN gateway (`.1`), and DNS `8.8.8.8`.
- `Guest Wi-Fi` (AccessPoint-PT) broadcasts SSID `CoffeeShop-Guest` (WPA2/AES configured; no passphrase is set in the file).
- `Guest 1` and `Guest 2` (Laptop-PT) connect over `Wireless0` with DHCP from `192.168.30.1`.

## ✅ Verification

Full checklist, commands, and results table: [`verification/README.md`](verification/README.md).

| Test | Expected result |
| --- | --- |
| Manager PC → `192.168.10.1` / Office Printer `192.168.10.10` | Success |
| Manager PC → POS subnet `192.168.20.0/24` (inter-VLAN) | Success |
| POS Terminal → `192.168.20.1` / Receipt Printer `192.168.20.10` | Success |
| Guest 1 & Guest 2 → DHCP / `192.168.30.1` | Success (leases `.21` and `.22` saved in the `.pkt`) |
| Guest 1 & Guest 2 → `192.168.10.0/24`, `192.168.20.0/24`, `192.168.99.0/24` | Blocked by `GUEST_RESTRICTIONS` |
| Manager PC → `ssh -l admin 192.168.10.1` | Success (SSH v2, local user) |
| CoffeeShop-RTR → `ssh -l admin 192.168.99.2` | Success (switch SSH v2) |

## 💡 What I Learned

- Start from **business requirements**, not commands: who needs to talk to whom, and who must never be able to.
- Documenting switch ports with `description` (`MANAGEMENT_OFFICE_DEVICES`, `POS_DEVICES`, `GUEST_WIRELESS_ACCESS_POINT`) makes troubleshooting months later much faster.
- A trunk plus router-on-a-stick lets one physical link carry several VLANs, with `switchport trunk allowed vlan` limiting unnecessary traffic.
- Order matters in ACLs — the DHCP permit before the deny rules is what makes guest Wi-Fi work.
- Checking `show running-config` on both devices catches typos and small mistakes before testing.
- IOS commands are mode-sensitive: interface and global configuration commands require `configure terminal` first (`#` vs `(config)#` vs `(dhcp-config)#` vs `(config-line)#`).
- RSA key generation on the 2911 in Packet Tracer uses `crypto key generate rsa` (no `modulus` keyword), and requires a hostname plus `ip domain-name` before it works.
- DHCP clients keep their old lease details until they renew (`ipconfig /renew`), so DNS changes in a pool do not appear on already-leased PCs immediately.
- Static printers need the VLAN gateway (`.1`) as their default gateway — pointing a printer at its own IP breaks off-subnet communication.

## 🔜 What I'd Improve Next

- **Set a WPA2 passphrase** on `CoffeeShop-Guest` (currently blank).
- Configure **internet access** on `Gig0/0`: IP addressing, NAT/PAT, and a default route.
- Restrict VTY access by source subnet with an `access-class` ACL (least privilege for device management).
- Move the AP management into VLAN 99, add port security on access ports, and add logging/monitoring.

---

⬅️ Back to [Self-Directed Projects](../README.md) · [Repository README](../../README.md).
