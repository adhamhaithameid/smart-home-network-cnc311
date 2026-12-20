# How to verify (about 10 minutes)

Open `SmartHome.pkt` in Packet Tracer 9. Wait about 30 seconds for Wi-Fi and IoT to settle.
Open a device with a double click. Walkthrough video: `videos/verification-walkthrough.mp4`.

| # | Check | How | Expected |
|---|---|---|---|
| 1 | VLANs, trunk | HomeSW > CLI: `show vlan brief`, `show interfaces trunk` | VLAN 1 General, 2 IoT, 3 Cameras. Gig0/1 trunking, VLANs 1-3 |
| 2 | Gateways | HomeGW > CLI, login `admin` / `Admin#2026`: `show ip interface brief` | g0/0.1 192.168.10.1, g0/0.2 192.168.2.1, g0/0.3 192.168.1.1 up |
| 3 | ACLs | HomeGW CLI: `show access-lists ACL_VLAN2_IN` | IoT policy, match counters grow |
| 4 | Connectivity | Admin-PC > Desktop > Command Prompt: `ping 192.168.10.10`, `ping 192.168.2.10`, `ping 192.168.1.10` | Replies (first ping to a new host can time out once) |
| 5 | ACL block | User-Tablet > Desktop > Command Prompt: `ping 192.168.2.10` | Destination host unreachable (from 192.168.10.1) |
| 6 | Authorized phone | Owner-Phone > Command Prompt: `ping 192.168.2.10` | Replies |
| 7 | Device registration | Admin-PC > Web Browser: `192.168.10.10`, login `admin` / `Admin#2026` | 5 green devices |
| 8 | Wrong password | Same page, wrong password | "Wrong username or password" |
| 9 | Light control | Expand Smart-Light, click Off / Dim / On | Status changes |
| 10 | Thermostat | Expand Thermostat, click Heating | Page shows Heating, device shows HEAT |
| 11 | Motion alert | Realtime mode, Alt+click the Motion-Sensor icon | Smart-Light status becomes On (rule Motion-Alert, see Conditions page) |
| 12 | SNMP | Admin-PC > Desktop > MIB Browser: address `192.168.10.1`, Advanced: read community `smarthome-ro`, OID `.1.3.6.1.2.1.1.5.0`, GO | `HomeGW` |
| 13 | WPA2 | HomeAP / IoT-AP > Config > Port 1 | WPA2-PSK, AES |

Notes: while the motion sensor stays On, the rule keeps the light On. The MIB Browser Advanced dialog keeps old
values, so clear a field before retyping. Door-Alert and thermostat Auto mode were not verified.
