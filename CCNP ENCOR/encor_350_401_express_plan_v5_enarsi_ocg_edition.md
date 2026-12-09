# ENCOR 350-401 — EXPRESS Plan (v5 — Interview & ENARSI OCG Edition)

**⚠️ EXPRESS/compressed version — accelerated job-readiness only.**
**Full version:** `ENCOR-Study-Plan-TwoPass.md` (24–26 weeks, both passes, all domains).
**Tracker:** `ENCOR-Progress-EXPRESS-v5.md` (single-file, module-level checkboxes + confidence scores).

**Book alignment (new in v5):** This plan is aligned to **CCNP Enterprise Advanced Routing ENARSI 300-410 OCG** (which goes deeper on OSPF/BGP/Troubleshooting/Security than ENCOR OCG — ideal for technical interviews). For topics not covered in ENARSI OCG (L2/FHRP, NAT/MTU, VXLAN), use CBT Nuggets, `ENCOR-Practice-Questions.md`, `ENCOR-Interview-Supplement.md`, and open articles.

**Excluded entirely:** SD-WAN, SD-Access, Wireless, Multicast, QoS, Network Assurance, Automation (lean on real Oxidized/scripting experience if asked).
**Full depth:** Architecture/Design, OSPF, BGP, Security + Tunnels/NAT/VRF.
**Sanity check / brief only:** L2 & FHRP, VXLAN.
**Video spine:** CBT Nuggets only (concepts). **INE is dropped entirely.** Depth comes from ENARSI OCG full reads, GNS3vault labs, `ENCOR-CLI-Drills.md`, `ENCOR-Practice-Questions.md`, and oral drills.

**Lab platform note (applies throughout):** EVE-NG with vIOS-L2, vIOS-L3, CSR1000v — single-RP virtual images. Tasks requiring dual-supervisor hardware (live NSF/SSO switchover, true VSS/StackWise stacking, MACsec) are read-only/concept-only.

---

## Block 1 — Architecture & Design (~5h theory + 3h hands-on)

**CBT (primary — watch first):**
- `01-Explain The Hierarchical Network Model`
- `02-Explain Enterprise Network Design`
- `03-Describe High-Availability Techniques`
- `05-Differentiate Between On-Premises and Cloud Deployments`

**Reading:** Done (ENARSI OCG does not cover campus architecture; CBT + notes are sufficient).

**Hands-on (no GNS3vault lab exists for this topic — build these yourself):**
1. **3-tier campus baseline** — build from scratch, no starter config (2h). Access/distribution/core tiers, redundant links.
2. **NSF/SSO + VSS/StackWise — read, don't type (1h).** Type `redundancy` → `application` and `redundancy` → `maintenance-mode` on CSR1000v/vIOS-L3, read `?` help; treat `mode sso` / `nsf enable` / `switch virtual domain` as concept-only.

**Bullets to write:** Three layers of the campus model. NSF/SSO vs StackWise vs VSS — failure scenario each solves. On-prem vs cloud trade-offs (control, latency, cost, elasticity).

**Oral drill (~1h):** dialogue format — 2–3 min per bullet without notes.

---

## Block 1.5 — L2 & FHRP Sanity Check (~2–3h, no labs)

*Why added:* Even if you are strong in L2 from work, interviewers use STP/MSTP, LACP, and FHRP as quick filter questions. ENARSI OCG does not cover L2/FHRP — use your existing question bank and supplement.

**Self-test first (closed-book):**
- `ENCOR-Practice-Questions.md` → **Block 3A** (L2: STP, VLANs, EtherChannel) + **Block 3C** questions `3C.7`–`3C.9` (FHRP).
- `ENCOR-Interview-Supplement.md` → **Block 3** (L2 & FHRP open-ended cases).

**Reference (gaps only):** `ENCOR-Jeff-Kish-Notes.md` (Weeks 2, 3, 6) or Cisco Live / Linkmeup articles on missed topics.

**Bullets to write:**
- RSTP vs MSTP (3 region-matching params: name, revision, VLAN-to-instance map) + what a TCN does to MAC tables.
- BPDU Guard vs Root Guard vs Loop Guard (placement, trigger, state).
- LACP hashing / load-balancing basics & MLAG/vPC split-brain concept.
- HSRP vs VRRP (default preemption, timers, virtual MAC, object tracking).

**Oral drill (~30–45m):** rapid-fire Q&A on the 4 bullets above.

---

## Block 2 — OSPF (~8h theory + 4h lab)

**CBT (primary — watch first):**
- `29-OSPF Foundation Concepts`
- `30-Basic OSPF IPv4 Configuration`
- `31-OSPF Summarization and Filtering`
- `32-Configure and Verify an OSPF NSSA`
- `33-Configure and Verify OSPFv3 with IPv6`

**ENARSI OCG (primary depth source):**
- **Ch. 6** *OSPF* (full read)
- **Ch. 7** *Advanced OSPF* (full read)
- **Ch. 8** *Troubleshooting OSPFv2* (full read — high interview value)
- **Ch. 9–10** *OSPFv3 & Troubleshooting OSPFv3* (light pass / skim unless IPv6 is required)

**GNS3vault labs** (`gns3vault-archive/OSPF/`):
1. `ospf-single-area` — baseline adjacency
2. `ospf-dr-bdr-election` — priority manipulation
3. `ospf-summarization` — ABR summarization
4. `ospf-stub-area` + `ospf-totally-stubby-area` — LSA differences
5. `ospf-nssa` — Type 7 → Type 5 conversion

**Troubleshooting drill:** reuse the topology from labs 1–5 — intentionally break neighbor states (MTU mismatch, area mismatch, network type mismatch), fix from symptoms only (`show ip ospf neighbor` / `show ip ospf interface`), no starter config.

**Practice check:** `ENCOR-Practice-Questions.md` → Block 3B (`3B.1`–`3B.10`, `3B.14`–`3B.15`) + `ENCOR-Interview-Supplement.md` → Block 4 (`4.1`–`4.2`).

**Bullets to write:** LSA types 1–5 and 7 — what each contains, who generates it. Stub vs totally-stubby vs NSSA — what each blocks. ABR vs ASBR summarization difference.

**Known weak spots (from oral drill session 1) — close these first:** router-ID selection order (manual → highest loopback → highest physical; higher wins) and `clear ip ospf process`; default reference bandwidth and cost formula (`auto-cost reference-bandwidth`, same value on all routers); DBD vs LSAck roles; E1 vs E2 (route type compared before metric; E1 preferred); Age vs Seq# in `show ip ospf database`; DR/BDR non-preemption and `ip ospf priority 0` on DMVPN spokes.

**Oral drill (~1h):** dialogue format — include scenario: *"new router added, routes vanished"*.

---

## Block 3 — BGP (~10h theory + 6h lab)

**CBT (primary — watch first):**
- `34-BGP Foundation Concepts`
- `35-Basic BGP IPv4 Configuration`
- `36-Basic BGP IPv6 Configuration`

**ENARSI OCG (primary depth source):**
- **Ch. 11** *BGP* (full read)
- **Ch. 12** *Advanced BGP* (full read)
- **Ch. 13** *BGP Path Selection* (full read)
- **Ch. 14** *Troubleshooting BGP* (full read — high interview value)
- **Ch. 15** *Route Maps and Conditional Forwarding* (full read — covers route-maps, PBR, filtering)
- *(Optional bonus before interviews: Ch. 16–17 Route Redistribution — skim loop prevention concepts)*

**GNS3vault labs** (`gns3vault-archive/BGP/`):
1. `bgp-basic-configuration` — eBGP session, network advertisement
2. `bgp-ibgp-configuration` — iBGP full mesh, `next-hop-self`
3. `bgp-attribute-weight` — weight, local scope
4. `bgp-attribute-local-preference` — LP, AS-wide scope
5. `bgp-attribute-as-path` — AS-path prepending
6. `bgp-attribute-med` — MED
7. `bgp-communities` — standard communities, route-map matching
8. `bgp-route-reflector` — RR/client config

**Troubleshooting drill:** reuse the topology from labs 1–8 — break peering (AS mismatch, missing network, route-map denying, missing `next-hop-self`), diagnose from `show ip bgp` / `show ip bgp neighbors` only.

**Practice check:** `ENCOR-Practice-Questions.md` → Block 3C (`3C.1`–`3C.6`) + `ENCOR-Interview-Supplement.md` → Block 4 (`4.3`–`4.6`).

**Bullets to write:**
- BGP best-path algorithm — full logic (Weight → LP → Local → AS-Path → Origin → MED → eBGP>iBGP → IGP metric to next-hop).
- Weight vs LP vs MED vs AS-path — scope and inbound/outbound traffic engineering.
- iBGP split-horizon, `next-hop-self`, and Route Reflector loop prevention (`Originator_ID`, `Cluster_List`).
- Filtering basics (`prefix-list`, `route-map`, Soft Reconfiguration vs Route Refresh) + **BFD** role for fast failover over OSPF/BGP.

**Oral drill (~1h):** dialogue format — 2–3 min per bullet without notes.

> **🚀 MILESTONE AFTER BLOCK 3:** Start going to 2–3 "recon" interviews (non-priority companies) right after finishing OSPF + BGP. Real interviews will expose your exact gaps faster than any book.

---

## Block 4 — Security, Tunnels & NAT (~8h theory + 6h lab)

**CBT (primary — watch first):**
- `51-Configure and Verify Device Access Control`
- `52-Configure and Verify Access Control Lists`
- `53-Configure and Verify Control Plane Policing (CoPP)`
- `54-Zone-Based Firewall (ZBFW)` *(watch for concepts only — skip the IOS ZBFW lab; leverage real NGFW deployment experience)*

**ENARSI OCG (primary depth source):**
- **Ch. 18** *VRF, MPLS, and MPLS Layer 3 VPNs* (focus on VRF-Lite + conceptual MPLS L3VPN)
- **Ch. 19–20** *DMVPN Tunnels & Securing DMVPN Tunnels* (focus on GRE & IPsec sections; light pass on DMVPN specifics)
- **Ch. 21** *Troubleshooting ACLs and Prefix Lists* (full read)
- **Ch. 22** *Infrastructure Security* (full read — AAA, CoPP, uRPF, device hardening)
- *(For NAT Order of Operations & MTU/MSS/PMTUD: use `ENCOR-Interview-Supplement.md` Blocks 1–2 + `ENCOR-CLI-Drills.md` Drills 28–29, 37–39)*

**GNS3vault labs + CLI Drills:**
1. `aaa-authentication` (`Security/`) — RADIUS, TACACS+, local fallback
2. `standard-access-list` → `extended-access-list` → `named-access-list` (`Security/`) — core three
3. `control-place-policing` (`Security/`) — MQC policy for control-plane
4. **`gre-over-ipsec` (`Tunneling/`) + MTU/MSS check** *(replaces ZBFW lab)* — verify IKE/IPsec SAs, test `ping ... df-bit size 1400..1500`, configure `ip tcp adjust-mss`
5. **`nat-pat-overload` (`Network Services/`)** — verify inside/outside NAT and Order of Operations
6. **`vrf-lite` (`MPLS/` or CLI Drill 41)** — isolate two routing tables on one router + basic route leaking concept

**Bullets to write:**
- AAA — authentication/authorization/accounting, TACACS+ vs RADIUS (transport, encryption, use cases).
- CoPP placement — what it protects and how MQC classifies control-plane traffic.
- IPsec (IKEv1/v2 phases, ESP vs AH, NAT-T UDP/4500, DPD) + **MTU/MSS/PMTUD** (why ping works while HTTPS/SSH hangs over a tunnel).
- NAT Order of Operations (inside→outside: route then NAT; outside→inside: un-NAT then route).
- **NGFW talking points:** how you design zones, stateful inspection, NAT, and IPsec/VPN policies on a real NGFW in production.

**Oral drill (~1h):** dialogue format — include scenario: *"IPsec tunnel is up, ping works, HTTPS/SSH hangs — troubleshoot"*.

---

## Block 5 — VXLAN brief (~2h theory, no lab)

**CBT (primary — watch first):**
- `20-Describe VXLAN`

**Reading (not in ENARSI OCG):** Linkmeup (АДСМ: VXLAN/EVPN) or Cisco Live `BRKDCN` PDF + `ENCOR-Interview-Supplement.md` Block 5.

**Bullets to write:**
- What VXLAN solves (4096 VLAN limit, L2 over L3, no STP).
- Underlay vs Overlay, VTEP, 24-bit VNI, UDP/4789 encapsulation.
- Why Flood-and-Learn doesn't scale and why **BGP EVPN** is used (Type 2 MAC/IP, Type 3 IMET, Type 5 IP Prefix + Anycast Gateway concept).

**Oral drill (~1h):** dialogue format.

---

## Self-check before calling this "done"

- [ ] Explain 3-tier model + NSF/SSO/StackWise/VSS without notes.
- [ ] Explain RSTP/MSTP, STP guards, LACP, and HSRP vs VRRP cleanly.
- [ ] Explain OSPF LSA types 1/2/3/5/7, area types, and common adjacency failures from memory.
- [ ] Explain full BGP best-path order, `next-hop-self`, RR loop prevention, filtering, and BFD.
- [ ] Explain AAA (TACACS+ vs RADIUS), CoPP, IPsec/MTU/MSS troubleshooting, and NAT order of operations.
- [ ] Explain what VXLAN solves and why it needs BGP EVPN (Type 2/3/5) in 2–3 minutes.
- [ ] Completed all labs above with no starter configs on second attempt.