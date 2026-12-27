# 🧮 Addressing & Port Plan — Mike's Coffee Shop

Source of truth: [`packet-tracer/CoffeeShop.pkt`](../packet-tracer/CoffeeShop.pkt) and the exported configs in [`configs/`](../configs/CoffeeShop-RTR.cfg).

## Addressing Principle

- **All PCs and laptops use DHCP** from `CoffeeShop-RTR`: Manager PC, POS Terminal, Guest 1, and Guest 2.
- **Only two end devices have a fixed, manually assigned IP address:**
  - Office Printer: `192.168.10.10/24`
  - Receipt Printer: `192.168.20.10/24`
- **All subnets use `/24` (`255.255.255.0`).**
- The **first 20 addresses (`.1`–`.20`) of each user subnet** are excluded from DHCP (`ip dhcp excluded-address`) so gateways, printers, and other infrastructure can hold predictable static addresses.
- DHCP pools are named `MANAGEMENT_OFFICE`, `POS`, and `GUEST_WIFI`; VLAN 99 has no DHCP pool (static switch SVI).

## VLANs, Subnets & Gateways

| VLAN | Purpose | Subnet | Gateway (`Gig0/1.<vlan>`) | DHCP pool | Members |
| --- | --- | --- | --- | --- | --- |
| `10` | Management office | `192.168.10.0/24` | `192.168.10.1` | `MANAGEMENT_OFFICE` | Manager PC (DHCP), Office Printer `192.168.10.10`, `Fa0/1–Fa0/5` |
| `20` | Point of Sale | `192.168.20.0/24` | `192.168.20.1` | `POS` | POS Terminal (DHCP), Receipt Printer `192.168.20.10`, `Fa0/6–Fa0/10` |
| `30` | Guest Wi-Fi | `192.168.30.0/24` | `192.168.30.1` | `GUEST_WIFI` | AccessPoint-PT on `Fa0/11`, Guest 1 & Guest 2 (DHCP over Wi-Fi) |
| `99` | Network management | `192.168.99.0/24` | `192.168.99.1` | — | Switch `interface Vlan99` `192.168.99.2` |

## Device Addressing

| Device | Model | IPv4 address | Mask | Default gateway | Method |
| --- | --- | --- | --- | --- | --- |
| ISP | Cloud-PT | — | — | — | Connected via `Ethernet6` |
| CoffeeShop-RTR `Gig0/0` | 2911 | *Unassigned* (`TO_ISP`) | — | — | Future: IP + NAT + default route |
| CoffeeShop-RTR `Gig0/1` | 2911 | *Unassigned* (trunk) | — | — | Physical interface; subinterfaces below |
| `Gig0/1.10` | 2911 | `192.168.10.1` | `/24` | — | Static |
| `Gig0/1.20` | 2911 | `192.168.20.1` | `/24` | — | Static |
| `Gig0/1.30` | 2911 | `192.168.30.1` | `/24` | — | Static |
| `Gig0/1.99` | 2911 | `192.168.99.1` | `/24` | — | Static |
| CoffeeShop-SW `Vlan99` | 3560-24PS | `192.168.99.2` | `/24` | `192.168.99.1` | Static (`ip default-gateway`) |
| Manager PC | PC-PT | DHCP (`192.168.10.21+`) | `/24` | `192.168.10.1` | Automatic (`DHCP_SERVER_IP=192.168.10.1`) |
| Office Printer | Printer-PT | `192.168.10.10` | `/24` | `192.168.10.1` | **Static (fixed)**, DNS `8.8.8.8` |
| POS Terminal | PC-PT | DHCP (`192.168.20.21+`) | `/24` | `192.168.20.1` | Automatic (`DHCP_SERVER_IP=192.168.20.1`) |
| Receipt Printer | Printer-PT | `192.168.20.10` | `/24` | `192.168.20.1` | **Static (fixed)**, DNS `8.8.8.8` |
| Guest Wi-Fi | AccessPoint-PT | No management IP configured | — | — | Layer 2 bridge on VLAN 30 |
| Guest 1 | Laptop-PT | DHCP (`192.168.30.22` saved) | `/24` | `192.168.30.1` | Automatic over `Wireless0` |
| Guest 2 | Laptop-PT | DHCP (`192.168.30.21` saved) | `/24` | `192.168.30.1` | Automatic over `Wireless0` |

## DHCP Pools (CoffeeShop-RTR)

| Pool | Network | Default router | DNS server | Excluded addresses |
| --- | --- | --- | --- | --- |
| `MANAGEMENT_OFFICE` | `192.168.10.0 255.255.255.0` | `192.168.10.1` | `8.8.8.8` | `192.168.10.1 – 192.168.10.20` |
| `POS` | `192.168.20.0 255.255.255.0` | `192.168.20.1` | `8.8.8.8` | `192.168.20.1 – 192.168.20.20` |
| `GUEST_WIFI` | `192.168.30.0 255.255.255.0` | `192.168.30.1` | `8.8.8.8` | `192.168.30.1 – 192.168.30.20` |

## Switch Port Map — CoffeeShop-SW (3560-24PS)

| Port | Description | Device | VLAN | Port mode |
| --- | --- | --- | --- | --- |
| `Gig0/1` | `TO_COFFEESHOP_RTR` | CoffeeShop-RTR `Gig0/1` | — | Trunk, dot1Q, allowed `10,20,30,99` |
| `Fa0/1` | `MANAGEMENT_OFFICE_DEVICES` | Manager PC (`Fa0`) | 10 | Access + portfast |
| `Fa0/2` | `MANAGEMENT_OFFICE_DEVICES` | Office Printer (`Fa0`) | 10 | Access + portfast |
| `Fa0/3–Fa0/5` | `MANAGEMENT_OFFICE_DEVICES` | *(spare)* | 10 | Access + portfast |
| `Fa0/6` | `POS_DEVICES` | POS Terminal (`Fa0`) | 20 | Access + portfast |
| `Fa0/7` | `POS_DEVICES` | Receipt Printer (`Fa0`) | 20 | Access + portfast |
| `Fa0/8–Fa0/10` | `POS_DEVICES` | *(spare)* | 20 | Access + portfast |
| `Fa0/11` | `GUEST_WIRELESS_ACCESS_POINT` | Guest Wi-Fi (AP, `Port 0`) | 30 | Access + portfast + PoE |

## Wireless & Management Settings

| Setting | Value |
| --- | --- |
| SSID | `CoffeeShop-Guest` (broadcast enabled) |
| Security | WPA2 / AES (`AUTHEN_TYPE=4`, `ENCRYPT_TYPE=4`); **no passphrase set** |
| Channel | 6 |
| Domain name (both devices) | `NilmerOsorio.local` |
| SSH user (both devices) | `admin` (privilege 15, secret configured) |
| Remote management — switch | `ip ssh version 2`, VTY lines `login local`, `transport input ssh` |
| Remote management — router | `crypto key generate rsa`, `ip ssh version 2`, VTY lines `login local`, `transport input ssh`, `exec-timeout 5 0`, `logging synchronous` |
| Console | Password authentication + `logging synchronous` on both devices |
| Password protection | `enable secret`, `service password-encryption`, MOTD banner on both devices |

---

⬅️ Back to [Project README](../README.md).
