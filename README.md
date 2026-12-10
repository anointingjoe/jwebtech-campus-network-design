# Jwebtech 4-Storey Enterprise Campus Network Design

A multi-tier Cisco enterprise campus network engineered and simulated in **Cisco Packet Tracer**, supporting **110+ wired, wireless, and VoIP clients** across a 4-storey building with high availability, dynamic routing, dual-ISP redundancy, enterprise servers (`jwebtech.com`), and layered LAN/WAN security.

---

## Architecture & Key Technologies
* **Hierarchical Campus Topology**: Collapsed-Core / Distribution-Access architecture featuring static EtherChannel trunks (`Po1`–`Po4`) and Router-on-a-Stick (ROAS).
* **Inter-VLAN Routing & First-Hop Redundancy**: Dual Cisco ISR `4331` Distribution Routers (`R1-DIST` and `R2-DIST`) running **HSRP** for active/standby gateway load balancing across all four floors.
* **Dynamic Routing & Dual-ISP Failover**: **OSPFv2 (Area 0)** across internal transit links, paired with **Floating Static Routes** on the WAN Edge Router (`R-EDGE`) for automatic primary-to-backup failover between `ISP-1` and `ISP-2`.
* **WAN Security & NAT**: **PAT (NAT Overload)** translating internal RFC1918 subnets to public WAN IPs, protected by an inbound perimeter firewall ACL (`WAN_INBOUND_FILTER`) blocking spoofed and unsolicited external traffic.
* **Switch & Access Layer Hardening**: Sticky **Port Security**, **PortFast**, **BPDU Guard**, dedicated **Native VLAN 99**, `nonegotiate` 802.1Q trunks, and encrypted **SSHv2** device administration.
* **Enterprise Services (`jwebtech.com`)**:
  * **Wireless LAN**: `WLC-PT` controller (`10.10.50.14`) with DHCP Option 43 discovery and floor-wide `LAP-PT` access points (`Campus-WiFi`, WPA2-AES).
  * **VoIP Telephony**: Cisco CallManager Express (`2811` Voice Gateway at `10.10.60.5`) on dedicated **Voice VLAN 60** with DHCP Option 150, serving floor extensions (`1001`, `2001`, `3001`, `4001`).
  * **Application & Infrastructure Servers**: Public DNS Server (`8.8.8.8`), Campus Email Server (`https://jwebtech.com`), and Intranet Web Portal (`https://jwebtech.com`).

---

## IP Addressing & VLAN Allocation Plan

| VLAN ID | Name | Subnet (CIDR) | Virtual Gateway (HSRP) | Active Router | Assigned Role / Floor |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `CSU` | `192.168.10.0/24` | `192.168.10.1` | `R1-DIST` | Floor 1 Users (`FL1-SW`) |
| **VLAN 20** | `MARKETING` | `192.168.20.0/24` | `192.168.20.1` | `R1-DIST` | Floor 2 Users (`FL2-SW`) |
| **VLAN 30** | `IT_OPERATIONS` | `192.168.30.0/24` | `192.168.30.1` | `R2-DIST` | Floor 3 Users (`FL3-SW`) |
| **VLAN 40** | `ADMIN` | `192.168.40.0/24` | `192.168.40.1` | `R2-DIST` | Floor 4 Users (`FL4-SW`) & Wi-Fi Clients |
| **VLAN 50** | `MGMT_WLC_AP` | `10.10.50.0/24` | `10.10.50.1` | `R2-DIST` | Switch SVIs, `WLC-1`, `MAIL-SERVER`, `WEB-SERVER` |
| **VLAN 60** | `VOICE` | `10.10.60.0/24` | `10.10.60.1` | `R1-DIST` | Floor IP Phones & `VOICE-GW` (`2811`) |
| **VLAN 99** | `NATIVE` | `10.99.99.0/24` | — | — | Native 802.1Q Trunks & Unused Blackhole Ports |

---

## Enterprise Servers & VoIP Directory

* **DNS Server**: `8.8.8.8` (Resolves `https://jwebtech.com`, `jwebtech.com`, and `https://jwebtech.com`)
* **Campus Web Portal**: `http://jwebtech.com` (`10.10.50.21`)
* **Campus Email Server**: `https://jwebtech.com` (`10.10.50.20` — Domain: `jwebtech.com`)
* **Wireless LAN Controller (`WLC-1`)**: `10.10.50.14` (SSID: `Campus-WiFi`)
* **VoIP Extensions**:
  * Floor 1 (`CSU`): `1001`
  * Floor 2 (`MARKETING`): `2001`
  * Floor 3 (`IT_OPERATIONS`): `3001`
  * Floor 4 (`ADMIN`): `4001`

---

## How to Run the Simulation
1. Download the `.pkt` topology file from this repository.
2. Open it in **Cisco Packet Tracer (v8.2 or newer)**.
3. Click **Fast Forward Time (`Alt+D`)** twice to allow OSPF adjacencies, HSRP active/standby election, WLC AP registration, and IP phone extensions to converge.
4. Test end-to-end connectivity across floors, browse to `http://jwebtech.com`, send emails via `@jwebtech.com`, or place inter-floor calls between extensions `1001`–`4001`.
