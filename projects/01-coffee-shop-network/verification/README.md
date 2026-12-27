# ✅ Verification Checklist & Results

Commands and expected results for checking [`packet-tracer/CoffeeShop.pkt`](../packet-tracer/CoffeeShop.pkt). Add actual CLI outputs and screenshots here as I verify them.

## 🧪 Device / Infrastructure Checks

| Command | Device | What it confirms | Result |
| --- | --- | --- | --- |
| `show running-config` | CoffeeShop-SW | VLANs, port descriptions, trunk allowed VLANs, SVI 99, SSH | `[to verify]` |
| `show running-config` | CoffeeShop-RTR | Subinterfaces, DHCP pools (`dns-server 8.8.8.8`), `GUEST_RESTRICTIONS`, SSH | `[to verify]` |
| `show vlan brief` | CoffeeShop-SW | VLANs 10, 20, 30, 99 and port membership | `[to verify]` |
| `show interfaces trunk` | CoffeeShop-SW | `Gig0/1` trunk with allowed `10,20,30,99` | `[to verify]` |
| `show ip interface brief` | CoffeeShop-RTR | Four subinterfaces `up/up`; `Gig0/0` unassigned | `[to verify]` |
| `show ip dhcp binding` | CoffeeShop-RTR | Leases from `MANAGEMENT_OFFICE`, `POS`, `GUEST_WIFI` | `[to verify]` |
| `show access-lists` | CoffeeShop-RTR | DHCP permit before the three deny statements | `[to verify]` |
| `show ip ssh` | CoffeeShop-RTR & CoffeeShop-SW | SSH v2 enabled (RSA keys present) | `[to verify]` |
| `show running-config \| section line vty` | CoffeeShop-RTR & CoffeeShop-SW | `login local` + `transport input ssh` | `[to verify]` |
| `copy running-config startup-config` | Both devices | Configuration saved | `[to verify]` |

## 📡 Connectivity Tests

| # | Source | Destination | Expected | Observed |
| --- | --- | --- | --- | --- |
| 1 | Manager PC (DHCP) | `192.168.10.1` | ✅ Success | `[to verify]` |
| 2 | Manager PC (DHCP) | Office Printer `192.168.10.10` | ✅ Success | `[to verify]` |
| 3 | Manager PC (DHCP) | POS subnet `192.168.20.0/24` (inter-VLAN) | ✅ Success | `[to verify]` |
| 4 | POS Terminal (DHCP) | `192.168.20.1` | ✅ Success | `[to verify]` |
| 5 | POS Terminal (DHCP) | Receipt Printer `192.168.20.10` | ✅ Success | `[to verify]` |
| 6 | Guest 1 (DHCP) | DHCP / `192.168.30.1` | ✅ Success | `[to verify]` |
| 7 | Guest 2 (DHCP) | DHCP / `192.168.30.1` | ✅ Success | `[to verify]` |
| 8 | Guest 1 / Guest 2 | Management office `192.168.10.0/24` | ❌ Blocked by ACL | `[to verify]` |
| 9 | Guest 1 / Guest 2 | POS `192.168.20.0/24` | ❌ Blocked by ACL | `[to verify]` |
| 10 | Guest 1 / Guest 2 | Switch SVI `192.168.99.2` (`192.168.99.0/24`) | ❌ Blocked by ACL | `[to verify]` |
| 11 | Manager PC (`ssh -l admin 192.168.10.1`) | CoffeeShop-RTR | ✅ SSH v2 login | `[to verify]` |
| 12 | CoffeeShop-RTR (`ssh -l admin 192.168.99.2`) | CoffeeShop-SW | ✅ SSH v2 login | `[to verify]` |

## 🔎 Evidence in the Saved `.pkt`

- Guest laptops hold DHCP leases `192.168.30.22` (Guest 1) and `192.168.30.21` (Guest 2) with gateway `192.168.30.1` and mask `255.255.255.0` — DHCP over Wi-Fi is working.
- Both guest laptops also still store older `169.254.x.x` APIPA addresses from an earlier DHCP failure; they are leftover entries, not active leases.
- `GUEST_RESTRICTIONS` permits DHCP (`permit udp any eq bootpc any eq bootps`) **before** the three deny statements, then permits guest traffic `any`.
- All three DHCP pools hand out `dns-server 8.8.8.8`; both static printers also use `8.8.8.8` and point to their VLAN gateway (`.1`).
- Both router and switch have SSH v2 with `login local` and `transport input ssh`; Telnet is disabled.

## 🐛 Troubleshooting Notes

- **IOS command rejected with `% Invalid input`:** check the prompt. `ip dhcp pool`, `ip domain-name`, `username`, `crypto key generate rsa`, and `line vty` require global configuration mode (`(config)#`), entered with `configure terminal`. Inside a DHCP pool the prompt is `(dhcp-config)#`; inside `line vty` it is `(config-line)#`.
- **RSA key generation on the 2911 in Packet Tracer:** use `crypto key generate rsa` without the `modulus` keyword, after configuring hostname and `ip domain-name`, then accept the default key size at the prompt.
- **New DNS server not visible on a PC:** DHCP clients keep the previous lease until renewed. Run `ipconfig /renew` in the PC command prompt (or re-select DHCP in *IP Configuration*).
- **Guest laptop shows `169.254.x.x`:** the ACL is blocking DHCP. Move the DHCP permit statement **above** the deny statements, then renew the DHCP lease.
- **Router subinterfaces are down:** check the `Gig0/1` trunk between router and switch first, including `switchport trunk allowed vlan 10,20,30,99`.
- **Static printer cannot reach other VLANs:** confirm its default gateway is the VLAN gateway (`.1`), not its own IP address.

---

⬅️ Back to [Project README](../README.md).
