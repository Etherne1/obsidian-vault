# ENCOR Labs — Modern Topics Supplement (Platform-Verified)

**Purpose:** hand-written EVE-NG labs for topics that GNS3vault doesn't cover — VXLAN, SD-Access concepts, ERSPAN, model-driven telemetry, NETCONF/RESTCONF, Ansible, and EEM. Everything else in the ENCOR lab plan is handled by GNS3vault.

**When to use this file:** Pass 2 only. Referenced directly from `ENCOR-Study-Plan-TwoPass.md`.

**GNS3vault repo (for everything else):** https://github.com/networklessons/labs/tree/main/gns3vault-archive/

---

## Images & Platform Reality Check

Your current working image set (`vIOS-L2`, `vIOS-L3`, `CSR1000v 17.3.04a`) stays as the baseline — no need to rebuild your EVE-NG lab kit. Just follow these guardrails so you don't waste evenings debugging virtual image quirks:

| Image | Used in | Notes / Gotchas |
|---|---|---|
| `CSR1000v 17.3.04a` | A2 (LISP), NA3, AU1, AU2, AU3 | **Give it at least 4 GB RAM** for NETCONF/RESTCONF/MDT (at 2–3 GB `confd`/`nginx` crash). Eval throughput is capped at 1 Mbps without Smart Licensing — ignore `platform hardware throughput` errors, 1 Mbps is plenty for labs. |
| `vIOS-L3` | AU2 (mixed inventory), all GNS3vault L3 | Rock-solid for OSPF, BGP, NAT, GRE/IPsec, AAA, CoPP. |
| `vIOS-L2` | NA2 (CLI syntax only) | Data-plane SPAN/RSPAN mirroring is often broken in EVE-NG. Use real work switches for live SPAN/L2 packet verification. |
| Linux VM or Docker | AU1 (`ncclient`/`curl`), AU2 (Ansible), NA3 (`gnmic`) | Standard Ubuntu/Alpine node. |
| *(Optional swap)* `Arista vEOS` or `NX-OSv 9000` | V3 (VXLAN only) | **Only** if you decide to lab VXLAN hands-on later. Don't waste time trying to force VXLAN on `CSR1000v`. |

**Conventions:**
- Loopback0 = router-id, always `X.X.X.X/32` where X = router number (R1 → 1.1.1.1)
- Management on `Gi0/0` to EVE-NG `Cloud0` — leave as DHCP, don't reconfigure inside labs
- Lab links use `Gi0/1`, `Gi0/2`, etc. On CSR1000v: `Gi1`, `Gi2`, `Gi3`
- Default credentials: `admin / Cisco123!`, `enable secret Cisco123!`

---

## Lab V3 — VXLAN Flood-and-Learn

> **⚠️ PLATFORM WARNING (DO NOT RUN ON CSR1000v):**
> The original config in this lab used `vlan 10`, `switchport mode access`, and `host-reachability protocol flood-learn` — that is **NX-OS / Catalyst 9000** syntax and **will not work on CSR1000v**. VXLAN on CSR1000v requires `bridge-domain` / `BDI` hacks and is notoriously buggy on IOS-XE 17.x.
>
> **What to do instead:**
> - **For Express / Interview prep:** Skip the lab (theory only, as in your Express Plan v4).
> - **If you want a real VXLAN lab later:** Add a single lightweight image — **Arista vEOS** (~2 GB RAM, boots fast, clean VXLAN/EVPN) or **NX-OSv 9000** (~6–8 GB RAM).

**Goal (concept / NX-OS reference):** understand how a VXLAN VTEP maps a local VLAN to a 24-bit VNI and learns remote MACs over an L3 underlay.

**Topology:**
```
VTEP1 (NVE1) ---- Eth1/1 --- 10.0.12.0/30 --- Eth1/1 ---- VTEP2 (NVE2)
  Lo0: 1.1.1.1                                              Lo0: 2.2.2.2
  VNI 10010, VLAN 10                                        VNI 10010, VLAN 10
```

**Verification commands (NX-OS / Catalyst 9k reference):**
```
show nve peers
show nve vni
show mac address-table
```

**What to understand without typing:**
1. Underlay provides IP reachability between VTEP Loopbacks (`1.1.1.1` ↔ `2.2.2.2`).
2. `member vni 10010` binds VLAN 10 to VNI 10010; BUM traffic is replicated via static ingress-replication (or multicast) in Flood-and-Learn, or replaced by BGP EVPN Type-2/Type-3 routes in production.

---

## Lab A2 — SD-Access Underlay/Overlay Concept (IS-IS + LISP)

> **✅ WORKS ON CSR1000v (Steps 1 & 2) | ⚠️ STEP 3 IS CONCEPT-ONLY:**
> Pure **IS-IS underlay + LISP control/data plane** works cleanly on `CSR1000v 17.3.04a`.
> However, `interface nve1` with `host-reachability protocol lisp` (SD-Access VXLAN+LISP fabric data plane) is a Catalyst 9000 hardware feature and **will not work on CSR1000v**. Run Steps 1–2 live, and treat Step 3 as read-only.
> *(Fixed bug from earlier draft: CSR1's `locator-set` now correctly points to its own RLOC `1.1.1.1`, not CSR2's `2.2.2.2`.)*

**Pass 2 block:** Block 8 (Overlays)

**Goal:** build an IS-IS underlay and a working LISP control plane (xTR ↔ Map-Server/Map-Resolver) on 3 CSR1000v routers.

**Topology:** 3 CSR1000v
```
CSR1 (xTR) --- Gi1 (10.0.12.0/30) --- CSR2 (MS/MR) --- Gi2 (10.0.23.0/30) --- CSR3 (xTR)
  Lo0: 1.1.1.1                          Lo0: 2.2.2.2                           Lo0: 3.3.3.3
  Lo10 (EID): 10.1.1.1/24                                                      Lo10 (EID): 10.3.3.1/24
```

**Step 1 — IS-IS underlay (all three CSRs):**
```
router isis UNDERLAY
 net 49.0001.0000.0000.000X.00    ! X = 1, 2, or 3
 is-type level-2-only
 metric-style wide
!
interface Loopback0
 ip router isis UNDERLAY
!
interface GigabitEthernet1       ! Gi1 on CSR1/CSR2; Gi2 on CSR2/CSR3
 ip router isis UNDERLAY
 isis network point-to-point
```

Verify: `show isis neighbors` and `ping 3.3.3.3 source Loopback0` from CSR1.

**Step 2 — LISP control plane (CSR1 and CSR3 as xTR, CSR2 as Map-Server/Map-Resolver):**

**CSR2 (Map-Server + Map-Resolver):**
```
router lisp
 site SITE_A
  eid-prefix 10.1.1.0/24
  authentication-key Cisco123!
  exit
 site SITE_C
  eid-prefix 10.3.3.0/24
  authentication-key Cisco123!
  exit
 ipv4 map-server
 ipv4 map-resolver
```

**CSR1 (xTR for 10.1.1.0/24):**
```
interface Loopback10
 ip address 10.1.1.1 255.255.255.0
!
router lisp
 locator-set LOC1
  1.1.1.1 priority 1 weight 100    ! MUST be CSR1's own RLOC (Loopback0)
  exit
 eid-table default instance-id 0
  database-mapping 10.1.1.0/24 locator-set LOC1
  exit
 ipv4 itr map-resolver 2.2.2.2
 ipv4 etr map-server 2.2.2.2 key Cisco123!
 ipv4 etr
 ipv4 itr
```

**CSR3 (xTR for 10.3.3.0/24):** mirror CSR1, using `Loopback10 = 10.3.3.1/24`, `locator-set LOC3` with `3.3.3.3`, and `database-mapping 10.3.3.0/24 locator-set LOC3`.

**Verification (works live on CSR1000v):**
```
show lisp site           ! on CSR2 — both sites registered with their RLOCs
show ip lisp database    ! on CSR1/CSR3
ping 10.3.3.1 source 10.1.1.1
show ip lisp map-cache   ! on CSR1 — dynamic EID->RLOC entry populated after ping
```

**Step 3 — VXLAN data plane (CONCEPT ONLY — do not type on CSR1000v):**
In a real Catalyst 9000 SD-Access fabric, instead of native LISP IP-over-UDP encapsulation, the switch binds LISP to `interface nve1` (`host-reachability protocol lisp`) so frames are encapsulated in VXLAN-GPO carrying the SGT (Scalable Group Tag) and VN (VRF) ID.

---

## Lab NA2 — SPAN / RSPAN / ERSPAN

> **⚠️ PLATFORM WARNING (DATA-PLANE MIRRORING BUGS IN EVE-NG):**
> `vIOS-L2` accepts SPAN/RSPAN CLI commands, but **often fails to forward mirrored packets** to the destination port in EVE-NG. The same frequently happens with ERSPAN on `CSR1000v`.
>
> **What to do instead:**
> - **Local SPAN:** practice on your **physical switches at work** (100% reliable).
> - **RSPAN / ERSPAN in EVE-NG:** treat as **CLI-syntax & `show monitor session` verification only** — don't waste time troubleshooting why Wireshark sees 0 packets.

**Pass 2 block:** Block 10 (Network Assurance)

**Part 1 — Local SPAN (run on physical switch):**
```
monitor session 1 source interface Gi0/3 both
monitor session 1 destination interface Gi0/4
```
Verify: `show monitor session 1`.

**Part 2 — RSPAN (syntax check on vIOS-L2):**
```
! On ACC1
vlan 999
 remote-span
monitor session 1 source interface Gi0/3 both
monitor session 1 destination remote vlan 999

! On ACC2
vlan 999
 remote-span
monitor session 2 source remote vlan 999
monitor session 2 destination interface Gi0/4
```

**Part 3 — ERSPAN (syntax check on CSR1000v):**
```
monitor session 1 type erspan-source
 source interface GigabitEthernet2 both
 no shutdown
 destination
  erspan-id 100
  ip address 192.0.2.200
  origin ip address 1.1.1.1
```

---

## Lab NA3 — Flexible NetFlow + Model-Driven Telemetry

> **✅ WORKS ON CSR1000v 17.3.04a** *(requires ≥4 GB RAM on CSR1000v)*.
> *(Fixed bug from earlier draft: CSR1000v is configured for **dial-out**, so the Linux collector must use `gnmic listen`, not `gnmic subscribe`.)*

**Pass 2 block:** Block 10 (Network Assurance)

**Platform:** CSR1000v 17.3.04a (4 GB RAM) + Linux VM (`nfdump` for NetFlow, `gnmic` for MDT).

**Part 1 — Flexible NetFlow:**
```
flow record FNF-REC
 match ipv4 source address
 match ipv4 destination address
 match transport source-port
 match transport destination-port
 match ipv4 protocol
 collect counter bytes
 collect counter packets
 collect timestamp absolute first
 collect timestamp absolute last
!
flow exporter FNF-EXP
 destination 192.0.2.100
 transport udp 9996
 source Loopback0
 export-protocol netflow-v9
!
flow monitor FNF-MON
 record FNF-REC
 exporter FNF-EXP
 cache timeout active 60
!
interface GigabitEthernet2
 ip flow monitor FNF-MON input
 ip flow monitor FNF-MON output
```

Verify:
```
show flow monitor FNF-MON cache
show flow exporter FNF-EXP statistics
```

**Part 2 — Model-Driven Telemetry (gRPC dial-out):**
```
netconf-yang
!
telemetry ietf subscription 101
 encoding encode-kvgpb
 filter xpath /interfaces-ios-xe-oper:interfaces/interface/statistics
 stream yang-push
 update-policy periodic 1000
 receiver ip address 192.0.2.100 57500 protocol grpc-tcp
```

Verify on CSR1000v:
```
show telemetry ietf subscription all
show telemetry ietf subscription 101 receiver   ! should transition to Connected
```

On Linux collector (`192.0.2.100`) — **dial-out listener:**
```bash
gnmic listen --address :57500 --insecure
```

---

## Lab AU1 — NETCONF + RESTCONF on CSR1000v

> **✅ WORKS ON CSR1000v 17.3.04a** *(requires ≥4 GB RAM; give `netconf-yang` 30–60 seconds to spin up `confd` after enabling)*.

**Pass 2 block:** Block 12 (Automation)

**Enable on CSR1000v:**
```
netconf-yang
netconf-yang feature candidate-datastore
restconf
ip http secure-server
username api privilege 15 secret Cisco123!
```

**Verify services are running:**
```
show platform software yang-management process   ! all processes should be Running
show netconf-yang sessions detail
show restconf
```

**NETCONF from Linux (`ncclient`):**
```bash
ssh -p 830 -s api@198.51.100.1 netconf
```

```python
from ncclient import manager

with manager.connect(
    host="198.51.100.1", port=830,
    username="api", password="Cisco123!",
    hostkey_verify=False,
    device_params={"name": "iosxe"}
) as m:
    print(m.get_config(source="running").data_xml[:2000])
```

**RESTCONF from Linux (`curl`):**
```bash
# Get hostname
curl -k -u api:'Cisco123!' \
  -H 'Accept: application/yang-data+json' \
  https://198.51.100.1/restconf/data/Cisco-IOS-XE-native:native/hostname

# Push a loopback (PUT)
curl -k -u api:'Cisco123!' -X PUT \
  -H 'Content-Type: application/yang-data+json' \
  -d '{"ietf-interfaces:interface":{"name":"Loopback99","type":"iana-if-type:softwareLoopback","ietf-ip:ipv4":{"address":[{"ip":"99.99.99.99","prefix-length":32}]}}}' \
  https://198.51.100.1/restconf/data/ietf-interfaces:interfaces/interface=Loopback99
```

---

## Lab AU2 — Ansible push: OSPF + VLAN config

> **✅ WORKS ON CSR1000v & vIOS-L3** — runs cleanly as written.

**Pass 2 block:** Block 12 (Automation)

**Inventory** (`hosts.ini`):
```ini
[csr]
csr1 ansible_host=198.51.100.1

[vios]
r1 ansible_host=198.51.100.2

[csr:vars]
ansible_user=api
ansible_password=Cisco123!
ansible_network_os=cisco.ios.ios
ansible_connection=network_cli

[vios:vars]
ansible_user=admin
ansible_password=Cisco123!
ansible_network_os=cisco.ios.ios
ansible_connection=network_cli
```

**Playbook 1 — push a loopback and OSPF** (`push_ospf.yml`):
```yaml
- hosts: csr
  gather_facts: no
  tasks:
    - name: Ensure Loopback100
      cisco.ios.ios_l3_interfaces:
        config:
          - name: Loopback100
            ipv4:
              - address: 100.100.100.100/32
        state: merged

    - name: Ensure OSPF process
      cisco.ios.ios_ospfv2:
        config:
          processes:
            - process_id: 1
              router_id: 100.100.100.100
              areas:
                - area_id: '0'
        state: merged
```

Run twice (`ansible-playbook -i hosts.ini push_ospf.yml`) and verify `changed=0` on the second run.

---

## Lab AU3 — EEM applet — interface-state syslog reaction

> **✅ WORKS ON CSR1000v & vIOS-L3** — runs cleanly as written.

**Pass 2 block:** Block 12 (Automation)

```
event manager applet IF-DOWN-ALERT
 event syslog pattern "Interface GigabitEthernet0/1, changed state to down"
 action 1.0 syslog priority warnings msg "EEM: Gi0/1 down — auto-action firing"
 action 1.1 cli command "enable"
 action 1.2 cli command "show ip int brief"
 action 1.3 cli command "show log | tail 10"
```

**Verification:**
```
event manager run IF-DOWN-ALERT
show event manager history events
show logging | include EEM
```

---

## Lab cross-reference & status

| Pass 2 block | Lab | Platform Status |
|---|---|---|
| Block 8 — Overlays | V3 (VXLAN) | ⚠️ Skip on CSR1000v (use Arista vEOS / NX-OSv 9k if labbing) |
| Block 8 — Overlays | A2 (IS-IS + LISP) | ✅ Steps 1–2 work on CSR1000v (bug fixed); Step 3 concept-only |
| Block 10 — Assurance | NA2 (SPAN/RSPAN/ERSPAN) | ⚠️ Local SPAN on physical switch; RSPAN/ERSPAN syntax-only |
| Block 10 — Assurance | NA3 (NetFlow + MDT) | ✅ Works on CSR1000v (4 GB RAM; `gnmic listen` fixed) |
| Block 12 — Automation | AU1 (NETCONF/RESTCONF) | ✅ Works on CSR1000v (4 GB RAM) |
| Block 12 — Automation | AU2 (Ansible) | ✅ Works on CSR1000v + vIOS-L3 |
| Block 12 — Automation | AU3 (EEM) | ✅ Works on CSR1000v + vIOS-L3 |