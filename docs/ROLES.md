# Role of every part (what it is and what rule it follows)

## Devices
| Device | Role |
|---|---|
| HomeGW (Cisco 2911) | Gateway. One sub-interface per VLAN (g0/0.1/.2/.3) routes between VLANs. Applies the three ACLs. Answers SNMP. Console login with local user. |
| HomeSW (Cisco 2960) | Creates VLANs 1/2/3. G0/1 is the trunk to the router. F0/1-4 VLAN 1, F0/5-12 VLAN 2, F0/13-16 VLAN 3 (port security), F0/17-24 shut. |
| IoT-Server | IoT registration server (HTTP). Holds accounts, device list, control page, alert rules (Conditions). 192.168.10.10. |
| Admin-PC | Admin workstation: web control, ping tests, SNMP MIB Browser. 192.168.10.11. |
| HomeAP | WPA2 Wi-Fi for VLAN 1. SSID SmartHome. |
| IoT-AP | WPA2 Wi-Fi for VLAN 2. SSID SmartHome-IoT. |
| Owner-Phone | Authorized control device (192.168.10.20). ACL lets it reach IoT. |
| User-Tablet | Unauthorized control device (192.168.10.21). ACL blocks it from IoT. |
| Smart-Light, Thermostat, Motion-Sensor, Door-Sensor | Wi-Fi smart devices on VLAN 2 (.10 .11 .12 .13). |
| Camera | Wired smart device on VLAN 3 (192.168.1.10). |

## Rules
| Rule | What it does |
|---|---|
| ACL_VLAN1_IN | Only server, Admin PC and Owner phone may reach IoT (VLAN 2). Only server and Admin PC may reach cameras (VLAN 3). Other VLAN 1 hosts are denied to VLANs 2 and 3. All else permitted. |
| ACL_VLAN2_IN | IoT devices may talk only to the server (all IP), send ICMP replies, and talk inside VLAN 2. All else denied. |
| ACL_VLAN3_IN | Camera may talk only to the server and send ICMP replies. All else denied. |
| WPA2-PSK (AES) | A Wi-Fi client needs the pass phrase to join either access point. |
| IoT server login | Needs user name and password. Wrong password is rejected. |
| Motion-Alert | If Motion-Sensor On is true, set Smart-Light Status to On. |
| Door-Alert | If Door-Sensor Open is true, set Smart-Light Status to On. |
| SNMP communities | smarthome-ro read-only (router, switch), smarthome-rw read-write (router). |
| Port security | Camera ports allow 1 MAC, violation mode restrict. |
| Management | Enable secret, local login, SSH-only VTY, password encryption, login banner. |

## Accounts (lab values)
| Where | User | Password | Role |
|---|---|---|---|
| Router console | admin | Admin#2026 | admin (enable secret SmartHome#2026) |
| IoT server | admin | Admin#2026 | Admin: owns the 5 devices, manages rules |
| IoT server | owner | Owner#2026 | Owner account (no devices) |
| IoT server | user | User#2026 | User account (sees no devices) |
