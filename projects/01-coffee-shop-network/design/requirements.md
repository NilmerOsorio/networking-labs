# 📋 Requirements & Traffic Matrix — Mike's Coffee Shop

## 🏪 Business Context

Mike is opening a small neighborhood café next week. Customers come for coffee, to work, or to relax. There is currently **no network**. The business needs:

| Area | Devices | Business need |
| --- | --- | --- |
| Manager's office | Manager PC, Office Printer | Payroll, invoices, schedules, reports — confidential business resources |
| Checkout counter | POS Terminal, Receipt Printer | Process every sale and payment; most critical system in the shop |
| Customer seating | Guest 1, Guest 2, wireless AP | Free Wi-Fi for customers |
| Network cabinet | CoffeeShop-RTR, CoffeeShop-SW, ISP | Central connectivity for every cable in the building |

## 🎯 Design Requirements

1. **Segmentation:** separate broadcast domains for management office (VLAN 10), POS (VLAN 20), guest Wi-Fi (VLAN 30), and network infrastructure management (VLAN 99).
2. **Isolation:** guests must reach the internet (once configured) but **never** the manager's office, POS, or switch management subnets.
3. **Inter-VLAN routing:** the manager's office and POS can communicate through the router where needed.
4. **Addressing:** all PCs and laptops receive IPv4 settings via **DHCP** using `/24` subnets (`192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`, gateways `.1`, DNS `8.8.8.8`). The only fixed endpoint addresses are the Office Printer (`192.168.10.10`) and Receipt Printer (`192.168.20.10`), both using their VLAN gateway (`.1`) and DNS `8.8.8.8`. The first 20 addresses (`.1`–`.20`) of each user subnet are reserved for static infrastructure.
5. **Manageability:** meaningful hostnames and port descriptions, remote management of the router and switch over SSH (local user `admin`, Telnet disabled) with console authentication.
6. **Physical documentation:** fixed, recorded switch port assignments to simplify troubleshooting.
7. **Future-ready:** spare ports pre-assigned to the correct VLANs; WAN interface described (`TO_ISP`) but left without an IP until the ISP activates service.

## 🚦 Traffic / Access Matrix

Enforced by ACL `GUEST_RESTRICTIONS` inbound on `Gig0/1.30` (see [addressing.md](addressing.md)).

| Source | Destination | Decision | Reason |
| --- | --- | --- | --- |
| Management office (`192.168.10.0/24`) | Own gateway `192.168.10.1`, Office Printer `192.168.10.10` | ✅ Allow | Local office work |
| Management office | POS network (`192.168.20.0/24`) | ✅ Allow | Inter-VLAN routing for business operations |
| POS (`192.168.20.0/24`) | Own gateway `192.168.20.1`, Receipt Printer `192.168.20.10` | ✅ Allow | Sales and receipt printing |
| Guest Wi-Fi (`192.168.30.0/24`) | DHCP (`udp bootpc → bootps`) | ✅ Allow | Permitted first in ACL so clients get an IP |
| Guest Wi-Fi | Own gateway `192.168.30.1` / guest subnet | ✅ Allow | Guest connectivity |
| Guest Wi-Fi | Internet | ✅ Allow *(once NAT/default route configured)* | Customers expect internet access |
| Guest Wi-Fi | Management office (`192.168.10.0/24`) | ❌ Deny | Confidential payroll/business data |
| Guest Wi-Fi | POS (`192.168.20.0/24`) | ❌ Deny | Payment system protection |
| Guest Wi-Fi | Network management (`192.168.99.0/24`, switch SVI `192.168.99.2`) | ❌ Deny | Infrastructure protection |

## 🔌 Documented Switch Port Plan (CoffeeShop-SW, 3560-24PS)

Recording exact port assignments makes troubleshooting much faster — if a device goes offline, there is no need to guess where it is plugged in.

| Switch port | Device | VLAN | Notes |
| --- | --- | --- | --- |
| `Gig0/1` | CoffeeShop-RTR `Gig0/1` | — | Trunk, dot1Q, allowed `10,20,30,99` |
| `Fa0/1` | Manager PC (`Fa0`) | 10 | DHCP client |
| `Fa0/2` | Office Printer (`Fa0`) | 10 | Static `192.168.10.10/24` |
| `Fa0/3–Fa0/5` | *(spare)* | 10 | Pre-assigned for future office growth |
| `Fa0/6` | POS Terminal (`Fa0`) | 20 | DHCP client |
| `Fa0/7` | Receipt Printer (`Fa0`) | 20 | Static `192.168.20.10/24` |
| `Fa0/8–Fa0/10` | *(spare)* | 20 | Pre-assigned for future POS growth |
| `Fa0/11` | Guest Wi-Fi (AccessPoint-PT `Port 0`) | 30 | Access port with PoE |

---

⬅️ Back to [Project README](../README.md).
