# 🗺️ Topology — Mike's Coffee Shop

## Devices & Physical Connections

| Device | Model | Role |
| --- | --- | --- |
| `ISP` | Cloud-PT | Represents the ISP / internet connection |
| `CoffeeShop-RTR` | Cisco 2911 | Router-on-a-stick, DHCP server, ACL enforcement |
| `CoffeeShop-SW` (`Multilayer Switch0`) | Cisco 3560-24PS | Layer 2 access switch (PoE), VLANs, trunk, management SVI 99, SSH |
| `Guest Wi-Fi` | AccessPoint-PT | Wireless AP for customers, SSID `CoffeeShop-Guest` |
| `Manager PC` / `POS Terminal` | PC-PT | DHCP clients in VLANs 10 / 20 |
| `Office Printer` / `Receipt Printer` | Printer-PT | Static-address printers in VLANs 10 / 20 |
| `Guest 1` / `Guest 2` | Laptop-PT | Wireless DHCP clients in VLAN 30 |

| From | Interface | To | Interface | Role |
| --- | --- | --- | --- | --- |
| `ISP` | `Ethernet6` | `CoffeeShop-RTR` | `Gig0/0` | WAN / ISP link (`TO_ISP`, no IP yet) |
| `CoffeeShop-RTR` | `Gig0/1` | `CoffeeShop-SW` | `Gig0/1` | 802.1Q trunk carrying VLANs 10, 20, 30, 99 |
| `CoffeeShop-SW` | `Fa0/1` | `Manager PC` | `Fa0` | Management office (VLAN 10, DHCP) |
| `CoffeeShop-SW` | `Fa0/2` | `Office Printer` | `Fa0` | Static `192.168.10.10/24` |
| `CoffeeShop-SW` | `Fa0/6` | `POS Terminal` | `Fa0` | POS (VLAN 20, DHCP) |
| `CoffeeShop-SW` | `Fa0/7` | `Receipt Printer` | `Fa0` | Static `192.168.20.10/24` |
| `CoffeeShop-SW` | `Fa0/11` | `Guest Wi-Fi` | `Port 0` | Guest Wi-Fi (VLAN 30, PoE) |

## Logical Diagram

```mermaid
flowchart TB
    ISP["☁️ ISP · Cloud-PT"]

    subgraph CAB["Network Cabinet"]
        RTR["CoffeeShop-RTR · 2911<br/>router-on-a-stick · DHCP · ACL"]
        SW["CoffeeShop-SW · 3560-24PS<br/>VLANs · trunk · SVI 192.168.99.2 · SSH · PoE"]
    end

    subgraph OFF["Manager's Office · VLAN 10"]
        MPC["Manager PC (DHCP)"]
        OPR["Office Printer · 192.168.10.10"]
    end

    subgraph CHK["Checkout Counter · VLAN 20"]
        POS["POS Terminal (PC, DHCP)"]
        RPR["Receipt Printer · 192.168.20.10"]
    end

    subgraph SEAT["Customer Seating · VLAN 30"]
        AP["Guest Wi-Fi · AccessPoint-PT (PoE)"]
        G1["Guest 1 (Wi-Fi, DHCP)"]
        G2["Guest 2 (Wi-Fi, DHCP)"]
    end

    ISP ---|"Ethernet6 ↔ Gig0/0 · WAN (no IP yet)"| RTR
    RTR ---|"Gig0/1 ↔ Gig0/1 · Trunk 10,20,30,99"| SW
    SW ---|"Fa0/1"| MPC
    SW ---|"Fa0/2"| OPR
    SW ---|"Fa0/6"| POS
    SW ---|"Fa0/7"| RPR
    SW ---|"Fa0/11 · PoE"| AP
    AP -.->|"SSID: CoffeeShop-Guest"| G1
    AP -.->|"SSID: CoffeeShop-Guest"| G2
```

## Subnets & Gateways

All subnets use `/24` (`255.255.255.0`). Router subinterfaces on `Gig0/1` provide the default gateway for each VLAN.

| VLAN | Subnet | Default gateway | Notes |
| --- | --- | --- | --- |
| 10 | `192.168.10.0/24` | `192.168.10.1` (`Gig0/1.10`) | Management office |
| 20 | `192.168.20.0/24` | `192.168.20.1` (`Gig0/1.20`) | Point of Sale |
| 30 | `192.168.30.0/24` | `192.168.30.1` (`Gig0/1.30`) | Guest Wi-Fi, `GUEST_RESTRICTIONS` inbound |
| 99 | `192.168.99.0/24` | `192.168.99.1` (`Gig0/1.99`) | Switch SVI `192.168.99.2` |

## Physical Layout Notes

- Every cable in the building terminates in a small network cabinet containing the router, switch, and ISP connection.
- Office and counter cables run to wall jacks and through walls/ceilings back to the rack; the POS cable typically runs under the checkout counter.
- The **3560-24PS supports PoE**, so the AP on `Fa0/11` receives both power and network connectivity over one Ethernet cable.
- Guest laptops connect wirelessly; no Ethernet cable is needed for them.

## Layer 2 / Layer 3 Boundaries

| Link | Type | Purpose |
| --- | --- | --- |
| `ISP Ethernet6` ↔ `CoffeeShop-RTR Gig0/0` | WAN | Future internet connection (description only for now) |
| `CoffeeShop-RTR Gig0/1` ↔ `CoffeeShop-SW Gig0/1` | 802.1Q trunk | Carries VLANs 10, 20, 30, 99 on one cable |
| `CoffeeShop-SW Fa0/x` ↔ end devices / AP | Access ports | `spanning-tree portfast` on end-device ports only |
| Router subinterfaces ↔ VLANs | Router-on-a-stick | Default gateway for each VLAN; DHCP and ACL enforcement point |
| Switch `interface Vlan99` | Management SVI | Remote SSH management; `ip routing` is **not** enabled on the switch |

---

⬅️ Back to [Project README](../README.md).
