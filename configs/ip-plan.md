# IP addressing and VLAN plan

| VLAN | Name | Subnet | Gateway (HomeGW sub-if) | Devices |
|---|---|---|---|---|
| 1 (native) | General | 192.168.10.0/24 | 192.168.10.1 (g0/0.1) | IoT-Server .10, Admin-PC .11, HomeSW mgmt .2, Owner-Phone .20, User-Tablet .21 |
| 2 | IoT | 192.168.2.0/24 | 192.168.2.1 (g0/0.2) | Smart-Light .10, Thermostat .11, Motion-Sensor .12, Door-Sensor .13 |
| 3 | Cameras | 192.168.1.0/24 | 192.168.1.1 (g0/0.3) | Camera .10 |

All addresses are static, mask /24.

| Switch port | Device | VLAN |
|---|---|---|
| G0/1 | Trunk to HomeGW g0/0 | 1,2,3 |
| F0/1 | IoT-Server | 1 |
| F0/2 | Admin-PC | 1 |
| F0/3 | HomeAP | 1 |
| F0/5 | IoT-AP | 2 |
| F0/13 | Camera (wired) | 3 |

## Wi-Fi (WPA2-PSK, AES)
- HomeAP (VLAN 1): SSID `SmartHome`, passphrase `SmartHome2026` - Owner-Phone, User-Tablet
- IoT-AP (VLAN 2): SSID `SmartHome-IoT`, passphrase `IoTHome2026` - light, thermostat, motion sensor, door sensor

## Accounts (lab values)
| Where | User | Password | Role |
|---|---|---|---|
| Router console | admin | Admin#2026 | admin (enable secret SmartHome#2026) |
| IoT server web | admin | Admin#2026 | Admin - owns the 5 registered devices, creates rules |
| IoT server web | owner | Owner#2026 | Owner - own account (no devices registered) |
| IoT server web | user | User#2026 | User - own account (sees no devices) |
| SNMP | smarthome-ro / smarthome-rw | - | read-only / read-write community |
