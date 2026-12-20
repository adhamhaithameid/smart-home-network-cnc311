# CNC311 - Smart Home Network Simulation (Report)

**Course:** CNC311 Computer Networks - Egypt-Japan University of Science and Technology
**Tool:** Cisco Packet Tracer 9.0 - file `SmartHome.pkt`

## Team
| Name | ID |
|---|---|
| Adham Haitham | 320230021 |
| Yousef Maged Samy | 320240081 |
| Shymaa Mohamed Ahmed | 320240067 |

## 1. Overview
A home network with a router-on-a-stick gateway, one switch, three VLANs, two WPA2 access points,
an IoT registration server, and five IoT devices. Phone and tablet control devices through the server.

![Topology](../screenshots/01-topology.jpg)

| Layer | Implementation |
|---|---|
| Application | IoT server (registration web app, device control, condition rules), web browser, SNMP MIB browser |
| Transport | TCP (HTTP to the IoT server), UDP (SNMP, port 162 permitted), ICMP for tests |
| Network | Static IPv4, inter-VLAN routing on HomeGW, extended ACLs |
| Link | 802.1Q VLANs and trunk, WPA2-PSK Wi-Fi |
| Physical | Straight-through copper to the switch, 2.4 GHz wireless clients |

## 2. Topology and devices
| Device | Model | Role |
|---|---|---|
| HomeGW | Cisco 2911 | Home gateway, inter-VLAN routing, ACLs, SNMP |
| HomeSW | Cisco 2960-24TT | VLANs, trunk, port security |
| IoT-Server | Server-PT | IoT registration and control server (HTTP) |
| Admin-PC | PC-PT | Admin workstation |
| HomeAP / IoT-AP | AccessPoint-PT | Wi-Fi for VLAN 1 / VLAN 2 |
| Owner-Phone, User-Tablet | Smartphone-PT, Tablet-PT | Control devices |
| Smart-Light, Thermostat, Motion-Sensor, Door-Sensor | IoT (Light, Thermostat, Motion Detector, Door) | Wi-Fi IoT |
| Camera | IoT (Webcam) | Wired, VLAN 3 |

## 3. IP addressing
See [`configs/ip-plan.md`](../configs/ip-plan.md). Summary: VLAN 1 192.168.10.0/24 (general),
VLAN 2 192.168.2.0/24 (IoT), VLAN 3 192.168.1.0/24 (cameras). All static.

## 4. VLAN configuration and inter-VLAN routing
- Switch: VLAN 1 General, VLAN 2 IoT, VLAN 3 Cameras. G0/1 is a trunk (native VLAN 1, allowed 1,2,3).
- Router: sub-interfaces g0/0.1 (native), g0/0.2, g0/0.3 with `encapsulation dot1Q`.
- Unused switch ports F0/17-24 are shut down. Camera port F0/13-16 has port security (max 1 MAC).
- Configs: [`router-HomeGW.txt`](../configs/router-HomeGW.txt), [`switch-HomeSW.txt`](../configs/switch-HomeSW.txt).

![VLANs](../screenshots/02-switch-vlans.jpg)
![Router interfaces](../screenshots/03-router-interfaces-and-acl-fix.jpg)

## 5. IoT setup and control
- IoT service enabled on IoT-Server. Devices use "Remote Server" mode (192.168.10.10) with account `admin`.
- All five devices registered and show green on the server page.
- The light was switched On and Off from the Admin PC web page.

![Registered devices](../screenshots/08-iot-server-devices-registered.jpg)
![Light control](../screenshots/09-iot-light-control-panel.jpg)
![Light toggled](../screenshots/10-iot-light-toggle-a.jpg)
![Light toggled](../screenshots/11-iot-light-toggle-b.jpg)

## 6. Security
### 6.1 ACLs (on HomeGW, applied inbound per sub-interface)
| ACL | Policy |
|---|---|
| ACL_VLAN1_IN | Server, Admin PC and Owner phone may reach IoT (VLAN 2); server and Admin PC may reach cameras (VLAN 3). Other VLAN 1 hosts are denied to VLANs 2 and 3. Everything else permitted. |
| ACL_VLAN2_IN | IoT devices may talk only to the server (all IP), plus ICMP replies and traffic inside VLAN 2. Everything else denied. |
| ACL_VLAN3_IN | Cameras may talk only to the server, plus ICMP replies. Everything else denied. |

Design note: ACLs are stateless, so return traffic must be permitted explicitly (`established`, `echo-reply`).
A first version of the VLAN 2 and 3 ACLs only allowed HTTP/HTTPS to the server. Pings from the Admin PC timed out
and devices could not register. The hit counters showed the "www" rule unused and the deny rule growing
([screenshot](../screenshots/04-router-acl-hit-counters.jpg)). Allowing all IP from IoT/camera subnets to the server
fixed registration, and reply rules fixed ping.

### 6.2 WPA2
Both access points use WPA2-PSK with AES. Clients need the pass phrase to associate.

![HomeAP](../screenshots/05-homeap-wpa2.jpg)
![IoT-AP](../screenshots/06-iotap-wpa2.jpg)

### 6.3 Device authentication
The IoT server asks for a username and password. A wrong password is rejected.
![Wrong password](../screenshots/13-test-wrong-password-rejected.jpg)

### 6.4 Router and switch hardening
Enable secret, local login on console and VTY (SSH only), `service password-encryption`, banner, shut unused ports.

## 7. Monitoring and alerts
- **SNMP:** HomeGW and HomeSW have SNMP communities (read-only `smarthome-ro`, read-write `smarthome-rw` on the router).
  The Admin PC MIB Browser read `sysName` from the router (value `HomeGW`).
  Packet Tracer's server has no SNMP manager, so the PC MIB Browser acts as the monitoring station.
  `snmp-server host` and trap commands are not accepted by this Packet Tracer IOS, so traps are not configured.
- **Alerts:** two rules on the IoT server (Conditions page): `Motion-Alert` (Motion-Sensor On -> Smart-Light On)
  and `Door-Alert` (Door-Sensor Open -> Smart-Light On).

![SNMP](../screenshots/19-snmp-mib-browser-router.jpg)
![Alert rules](../screenshots/12-iot-alert-rules.jpg)

## 8. Test results
| # | Test | Type | Expected | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Admin PC -> IoT-Server ping | Connectivity | Reply | **PASS** 4/4, avg 7 ms | [07](../screenshots/07-test-adminpc-to-server-ping.jpg) |
| 2 | Admin PC -> Smart-Light ping (before ACL fix) | Connectivity | Reply | **FAIL** 4/4 lost (stateless ACL blocked replies) - fixed | [18](../screenshots/18-test-adminpc-to-camera-and-sensors.jpg) |
| 3 | Admin PC -> Smart-Light ping (after fix) | Connectivity | Reply | **PASS** 4/4, avg 20 ms | [18](../screenshots/18-test-adminpc-to-camera-and-sensors.jpg) |
| 4 | Admin PC -> Camera ping | Connectivity | Reply | **PASS** 4/4, <1 ms | [18](../screenshots/18-test-adminpc-to-camera-and-sensors.jpg) |
| 5 | All 5 IoT devices register on server | Connectivity | Green | **PASS** | [08](../screenshots/08-iot-server-devices-registered.jpg) |
| 6 | Tablet (Wi-Fi) -> server ping | Connectivity / WPA2 | Reply | **PASS** 4/4, avg 38 ms | [15](../screenshots/15-test-tablet-to-server-ping.jpg) |
| 7 | Tablet (unauthorized) -> Smart-Light ping | Security (ACL) | Blocked | **PASS** 4/4 "Destination host unreachable" | [16](../screenshots/16-test-tablet-to-iot-blocked-by-acl.jpg) |
| 8 | Owner phone (authorized) -> Smart-Light ping | Security / performance | Reply | **PASS** 4/4, avg 53 ms | [17](../screenshots/17-test-owner-phone-to-light-ping.jpg) |
| 9 | Wrong IoT server password | Security | Rejected | **PASS** | [13](../screenshots/13-test-wrong-password-rejected.jpg) |
| 10 | `user` account sees no devices | Access control | No devices | **PASS** | [14](../screenshots/14-rbac-user-sees-no-devices.jpg) |
| 11 | Switch light On/Off from server page | Functionality | State changes | **PASS** | [10](../screenshots/10-iot-light-toggle-a.jpg), [11](../screenshots/11-iot-light-toggle-b.jpg) |
| 12 | SNMP Get sysName on router | Monitoring | `HomeGW` | **PASS** | [19](../screenshots/19-snmp-mib-browser-router.jpg) |
| 13 | Motion-Alert rule fires (Alt+click motion sensor) | Functionality | Light turns On | **PASS** - light Off before, On after | [24](../screenshots/24-light-status-before-motion.jpg), [27](../screenshots/27-light-on-after-motion-alert.jpg) |
| 14 | Door-Alert rule fires in isolation | Functionality | Light turns On | **NOT VERIFIED** - rule saved; the motion rule keeps the light On, so it could not be isolated | [12](../screenshots/12-iot-alert-rules.jpg) |
| 15 | Thermostat control from server page | Functionality | Heating | **PASS** - page shows Heating, device shows HEAT | [22](../screenshots/22-thermostat-heating-test.jpg) |
| 16 | Reload of the saved file | Persistence | 5 devices green | **PASS** | [20](../screenshots/20-reload-all-five-devices-green.jpg) |

### Performance analysis
Ping round-trip averages: Admin PC (wired) to server 7 ms, Admin PC to light (routed, Wi-Fi last hop) 20 ms,
tablet (Wi-Fi) to server 38 ms, phone (Wi-Fi) to light (Wi-Fi to Wi-Fi via router) 53 ms.
Wired paths are fastest. Each Wi-Fi hop and each routed hop adds delay. Only single streams were measured.
A multi-device load test (several simultaneous flows) was **not** run.

## 8b. Videos
- [`videos/verification-walkthrough.mp4`](../videos/verification-walkthrough.mp4): what to run and what you should see.
- [`videos/explainer.mp4`](../videos/explainer.mp4): explainer of the design, rules and results.
- How to verify: [HOW_TO_VERIFY.md](HOW_TO_VERIFY.md). Role of every part: [ROLES.md](ROLES.md).

## 9. Bonus
- **Multi-user roles:** the IoT server has three accounts, `admin`, `owner`, `user`. Each account has its own device list
  (only `admin` has devices registered). Network side, ACLs give the Owner phone IoT access while the User tablet has none.
  Roles are separated by account and ACL only; there is no per-role permission matrix inside Packet Tracer. See [ROLES.md](ROLES.md) for the role of every part.
- **Improvements (proposed):** replace stateless ACLs with Zone-Based Firewall, 802.1X/RADIUS for Wi-Fi,
  DHCP snooping and dynamic ARP inspection, SSH-only management with AAA, syslog server, per-device ACL entries
  instead of subnet-wide IoT-to-server access, a real SNMP/NMS with traps, camera VLAN isolation from IoT Wi-Fi.

## 10. Known limitations
- Passwords and Wi-Fi keys in this repo are lab values for the simulation only.
- The Packet Tracer file also contains an exported helper script module (`shbuild`) used to place devices; it has no role at runtime.
