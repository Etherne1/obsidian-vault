# CCNP Enterprise Self-Study System

A complete self-study system for the **Cisco CCNP ENCOR 350-401** exam, an **EXPRESS interview-readiness track**, and a **Post-ENCOR** advanced track covering deep routing, MPLS, DMVPN, security hardening, telemetry, and automation.

Built for working network engineers who want to actually understand the material — not just pass an exam. If you want a video-binge-and-hope approach, this is the wrong system.

## Who this is for

* Network engineers with CCNA-level background (VLANs, basic OSPF, ACLs, subnetting — comfortable)
* People who prefer CLI to GUI
* People with irregular study schedules — some days 2 hours, some days nothing
* People who want the knowledge to be useful at work and in technical interviews, not just on an exam

**Prerequisites:** CCNA-level fluency, Linux CLI + SSH comfort, English at B1+ for reading documentation.

## Choose your track

This repository supports **two tracks**:

1. **EXPRESS Track v5 (recommended for fast interview / job-readiness):**
   Compressed, single-pass plan focused on high-impact enterprise topics (Architecture/Design, L2/FHRP sanity check, OSPF, BGP, Security, Tunnels/NAT/VRF, VXLAN). **No INE** — depth comes from **ENARSI 300-410 OCG** full reads, GNS3vault labs, blind troubleshooting drills, and 2–3 minute oral drills.

2. **FULL Two-Pass Track (24–26 weeks):**
   Covers the entire ENCOR 350-401 blueprint end-to-end across two passes (Pass 1: mental map; Pass 2: labs, slow OCG re-reads, Anki).

## What's in the system

### EXPRESS track (interview & job-readiness)

| File | What it is |
| ----- | ----- |
| `ENCOR-350-401-EXPRESS-Plan-v5.md` | **Start here for Express.** Compressed plan aligned to ENARSI 300-410 OCG: CBT Nuggets (overview) + ENARSI OCG full reads (depth) + GNS3vault labs + blind troubleshooting + oral drills. |
| `ENCOR-Progress-EXPRESS-v5.md` | Single-file checkbox tracker with automatic progress dashboard and confidence scores. |
| `ENCOR-Interview-Supplement.md` | Open-ended interview & troubleshooting scenarios (MTU/MSS/PMTUD, NAT order of operations, NGFW asymmetry, STP/LACP traps, OSPF/BGP edge cases, VXLAN/EVPN). |
| `Bullets.md` | Personal recall notes written from memory per block. |

### FULL ENCOR track (complete blueprint)

| File | What it is |
| ----- | ----- |
| `ENCOR-Study-Plan-TwoPass.md` | **Start here for Full track.** 24–26 week two-pass plan covering all 6 ENCOR domains. |
| `ENCOR-Progress-FULL.md` | Single-file checkbox tracker for both passes. |
| `ENCOR-Labs-EVE-NG-Modern-Supplement.md` | Platform-verified EVE-NG labs for modern topics GNS3vault doesn't cover (LISP, NetFlow/MDT, NETCONF/RESTCONF, Ansible, EEM) with image compatibility notes. |
| `ENCOR-External-Labs-Map.md` | Full GNS3vault archive map — which labs to USE, SKIP, or save for POST-ENCOR, by topic. |
| `ENCOR-CLI-Drills.md` | 60 short single-topic CLI exercises for muscle memory. |
| `ENCOR-Practice-Questions.md` | ~200 original scenario-style Q&A prompts across all 6 domains. |
| `ENCOR-Jeff-Kish-Notes.md` | Seeded notes and Anki Q&A prompts aligned with CBT Nuggets + OCG. |

### Post-ENCOR track (start only after ENCOR is done)

| File | What it is |
| ----- | ----- |
| `Post-ENCOR-Study-Plan.md` | 16-week two-pass plan: EIGRP deep, OSPF deep, IS-IS, BGP, MPLS L3VPN, DMVPN, security hardening, telemetry, automation. |
| `Post-ENCOR-Labs-EVE-NG.md` | Lab book: GNS3vault + hand-written labs for DMVPN, IS-IS, OSPFv3 AFs, IPv6 FHS, gNMI, automation, capstone. |
| `Post-ENCOR-CLI-Drills.md` | ~60 drills covering advanced routing, security, and automation. |
| `Post-ENCOR-Practice-Questions.md` | Per-week Q&A prompts → Anki. |
| `Post-ENCOR-Progress-Tracker.md` | Weekly tracker. |

**Do not open Post-ENCOR files until ENCOR is complete.** Mixing the two dilutes focus.

## How the tracks work

### EXPRESS Track — Compressed Single Pass

* Watch CBT Nuggets modules for the big picture
* Read the corresponding **ENARSI 300-410 OCG chapters in full** for protocol depth (replaces INE)
* Run GNS3vault labs + **blind troubleshooting drills** (break peering/adjacencies, diagnose from `show` output only)
* Write bullet notes from memory (`Bullets.md`)
* Run an **Oral Drill** (explain each topic in 2–3 minutes without notes, using `ENCOR-Interview-Supplement.md`)

### FULL Track — Two Passes

> **Pass 1: see everything once and build a mental map. Pass 2: harden it with labs, notes, and Anki.**

* **Pass 1 (The Map):** Watch videos, skim OCG chapter summaries, write 3–5 bullets from memory. No labs, no Anki.
* **Pass 2 (The Hardening):** GNS3vault + EVE-NG labs, slow OCG re-reads, full notes with a "Things I got wrong" subsection, daily Anki (15–20 min).

## Study resources

| Resource | Role |
| ----- | ----- |
| **ENARSI 300-410 OCG** | Primary depth source in Express track v5 (OSPF, BGP, Troubleshooting, VRF/Tunnels, Infrastructure Security). |
| **ENCOR 350-401 OCG (2nd ed.)** | Reference for Full Two-Pass track. |
| **CBT Nuggets ENCOR (Jeff Kish)** | Video overview — concepts and big picture. |
| **INE legacy CCIE** | Optional secondary depth in Full track only (**dropped in Express track**). |
| **GNS3vault Archive** | Pre-validated labs with starter/final configs and walkthroughs. |

## Lab infrastructure

### EVE-NG

All virtual labs run in EVE-NG (Community edition is free).

**Minimum hardware:** 16 GB RAM. 8 GB is survivable if you shut down labs between sessions.

**Core Cisco images:**

* `vIOS-L3` — primary workhorse for OSPF, BGP, NAT, GRE/IPsec, AAA, CoPP
* `CSR1000v 17.3.04a` — used for IKEv2/VTI, LISP, Flexible NetFlow, MDT, NETCONF/RESTCONF, Ansible, EEM (**allocate ≥4 GB RAM** for YANG/MDT processes)
* `vIOS-L2` — basic L2 syntax only (note: SPAN mirroring, DAI/IPSG, and 802.1X have virtual data-plane quirks in EVE-NG; use physical switches where possible)

**Optional / Post-ENCOR images:**

* `Arista vEOS` or `NX-OSv 9000` *(optional — only if you want hands-on VXLAN/EVPN labs; do not force VXLAN on CSR1000v)*
* `MikroTik CHR`, `FRR on Alpine/Debian Docker`, `Juniper vMX` *(Post-ENCOR cross-checks)*

### GNS3vault (main lab source)

**Repo:** https://github.com/networklessons/labs/tree/main/gns3vault-archive/

**Workflow:**

1. Read `<lab-name>.md` (scenario and task list).
2. Build the topology in EVE-NG matching the `.png` diagram.
3. Apply `startup-configs/RN.txt` (rename `Serial0/0` / `FastEthernet0/0` → `GigabitEthernet0/1` or `Gi1`).
4. Attempt every task before opening `final-configs/`.

## Daily rhythm

| Day type | What to do |
| ----- | ----- |
| **Good day (2h)** | 90 min reading/video or lab session + 30 min bullets from memory. |
| **Short day (45–60 min)** | One OCG section or 1–2 CLI drills + 3 bullets. |
| **Zero day** | Fine. Don't catch up by doubling the next day — just resume where you left off. |

**The one rule:** always write bullets from memory after studying. Closing the book/video and recalling what you learned beats passive re-reading every time.

## Quick start

**For Express (interview prep):**

1. Open `ENCOR-350-401-EXPRESS-Plan-v5.md` and `ENCOR-Progress-EXPRESS-v5.md`.
2. Verify `vIOS-L3` and `CSR1000v` boot in EVE-NG.
3. Start at Block 1 (or your next unchecked item) and check off items as you complete them.

**For Full Two-Pass:**

1. Read `ENCOR-Study-Plan-TwoPass.md` end to end (~30 min).
2. Set up EVE-NG and Anki (`ENCOR` deck).
3. Start Pass 1, Week 1 in `ENCOR-Progress-FULL.md`.