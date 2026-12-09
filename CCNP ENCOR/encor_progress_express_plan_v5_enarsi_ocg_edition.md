# ENCOR Progress — EXPRESS Plan v5 (ENARSI OCG Edition, no INE)

Companion: `ENCOR-350-401-EXPRESS-Plan-v5.md`.
Changes vs v4: aligned all OCG chapters to **ENARSI 300-410 OCG** (Ch.6–15, 18–22); updated Block 5 reading to open sources. All 13 checked items carried over.

**How to use:** every video/lab is its own checkbox. Check it the moment you finish THAT item. Progress is automatic — checked items / total items.

---

## Block 1 — Architecture & Design

- [x] CBT 01 Hierarchical Network Model
- [x] CBT 02 Enterprise Network Design
- [x] CBT 03 High-Availability Techniques
- [x] CBT 05 On-Prem vs Cloud
- [x] OCG Ch.1 summary
- [x] Lab: build 3-tier baseline topology from scratch, no starter config
- [x] Lab: NSF/SSO failover demo OR VSS/StackWise config review
- [x] Notes: bullets written
- [ ] Oral drill: Architecture
Confidence: 4/5

---

## Block 1.5 — L2 & FHRP Sanity Check (no labs)

- [ ] Practice Questions: Block 3A (L2) + 3C.7–3C.9 (FHRP) closed-book
- [ ] Review gaps: `ENCOR-Interview-Supplement.md` Block 3 + notes
- [ ] Notes: bullets written (STP/TCN, guards, LACP, HSRP vs VRRP)
- [ ] Oral drill: L2 & FHRP
Confidence: __ /5

---

## Block 2 — OSPF

- [x] CBT 29 OSPF Foundation Concepts
- [x] CBT 30 Basic OSPF IPv4 Config
- [x] CBT 31 OSPF Summarization/Filtering
- [x] CBT 32 OSPF NSSA
- [x] CBT 33 OSPFv3/IPv6
- [ ] ENARSI OCG Ch.6 OSPF (full read)
- [ ] ENARSI OCG Ch.7 Advanced OSPF (full read)
- [ ] ENARSI OCG Ch.8 Troubleshooting OSPFv2 (full read)
- [ ] ENARSI OCG Ch.9–10 OSPFv3 (light pass / optional)
- [ ] Lab: ospf-single-area
- [ ] Lab: ospf-dr-bdr-election
- [ ] Lab: ospf-summarization
- [ ] Lab: ospf-stub-area
- [ ] Lab: ospf-totally-stubby-area
- [ ] Lab: ospf-nssa
- [ ] Lab: troubleshooting drill (break neighbor states, fix blind)
- [ ] Notes: bullets written (incl. known weak spots list from the plan)
- [ ] Oral drill: OSPF (in progress: LSA 1-5, stub/NSSA, E1/E2, troubleshooting covered once; next: new router added, routes vanished)
Confidence: __ /5

---

## Block 3 — BGP

- [ ] CBT 34 BGP Foundation Concepts
- [ ] CBT 35 Basic BGP IPv4 Config
- [ ] CBT 36 Basic BGP IPv6 Config
- [ ] ENARSI OCG Ch.11 BGP (full read)
- [ ] ENARSI OCG Ch.12 Advanced BGP (full read)
- [ ] ENARSI OCG Ch.13 BGP Path Selection (full read)
- [ ] ENARSI OCG Ch.14 Troubleshooting BGP (full read)
- [ ] ENARSI OCG Ch.15 Route Maps & Conditional Forwarding (full read)
- [ ] Lab: bgp-basic-configuration
- [ ] Lab: bgp-ibgp-configuration
- [ ] Lab: bgp-attribute-weight
- [ ] Lab: bgp-attribute-local-preference
- [ ] Lab: bgp-attribute-as-path
- [ ] Lab: bgp-attribute-med
- [ ] Lab: bgp-communities
- [ ] Lab: bgp-route-reflector
- [ ] Lab: troubleshooting drill (break peering, diagnose blind)
- [ ] Notes: bullets written (incl. Originator_ID/Cluster_List, next-hop-self, filtering, BFD)
- [ ] Oral drill: BGP
Confidence: __ /5

---

## Block 4 — Security, Tunnels & NAT

- [ ] CBT 51 Device Access Control
- [ ] CBT 52 ACLs
- [ ] CBT 53 CoPP
- [ ] CBT 54 ZBFW (concept only — skip IOS lab, lean on real NGFW experience)
- [ ] ENARSI OCG Ch.18 VRF, MPLS, and MPLS L3VPN (focus on VRF-Lite + concepts)
- [ ] ENARSI OCG Ch.19–20 DMVPN & Securing DMVPN (focus on GRE & IPsec)
- [ ] ENARSI OCG Ch.21 Troubleshooting ACLs and Prefix Lists (full read)
- [ ] ENARSI OCG Ch.22 Infrastructure Security (full read)
- [ ] Lab: aaa-authentication
- [ ] Lab: standard-access-list + extended-access-list + named-access-list
- [ ] Lab: control-place-policing
- [ ] Lab: gre-over-ipsec + MTU/MSS check (replaces ZBFW lab)
- [ ] Lab: nat-pat-overload + Order of Operations check
- [ ] Lab: vrf-lite (CLI Drill 41)
- [ ] Notes: bullets written (AAA, CoPP, IPsec/MTU/MSS, NAT order, NGFW talking points)
- [ ] Oral drill: Security, Tunnels & NAT
Confidence: __ /5

---

## Block 5 — VXLAN brief

- [ ] CBT 20 Describe VXLAN
- [ ] Reading: Linkmeup / Cisco Live VXLAN & EVPN overview + Supplement Block 5
- [ ] Notes: bullets written (incl. EVPN Type 2/3/5 + Anycast Gateway; no lab)
- [ ] Oral drill: VXLAN
Confidence: __ /5

---

## Interview Sim & Market Recon

- [ ] [Milestone after Block 3] 2–3 recon interviews (non-priority companies) to calibrate gaps
- [ ] Recorded 2-3 min answer: Architecture/Design open-ended question
- [ ] Recorded 2-3 min answer: OSPF open-ended question
- [ ] Recorded 2-3 min answer: BGP open-ended question
- [ ] Recorded 2-3 min answer: Security / Tunnels / NGFW open-ended question
- [ ] Recorded 2-3 min answer: VXLAN open-ended question
- [ ] Listened back to all 5, noted weak spots

---

## Dashboard

| Metric | Total items | Checked |
|---|---|---|
| Block 1 | 9 | 8 |
| Block 1.5 | 4 | 0 |
| Block 2 | 18 | 5 |
| Block 3 | 19 | 0 |
| Block 4 | 16 | 0 |
| Block 5 | 4 | 0 |
| Interview Sim & Recon | 7 | 0 |
| **Total** | **77** | **13** |