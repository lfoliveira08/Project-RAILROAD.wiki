# 🚂 Project RAILROAD

**Cyber-Physical Threat Modeling of IT/OT Lateral Movement in a Railroad Systems Testbed**

Project RAILROAD is a low-cost, research-grade cyber-physical training platform. It shows how an attacker on an IT network can move laterally into safety-critical OT systems such as railroad signaling and switching, and which defenses stop them. It was built as an ENGR 4380 Senior Design project at the University of the Incarnate Word (UIW), Department of Engineering, Computing, and Cybersecurity, May 2026.

> ⚠️ **Educational and research project.** Attack techniques are documented at a conceptual level only. All testing was done on a private, isolated lab network. No runnable exploit code is published. See the [security policy](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/SECURITY.md).

---

## At a glance

| | |
|---|---|
| **Master controller** | Raspberry Pi 4B running OpenPLC (Modbus TCP, port 502) |
| **Industrial PLC** | Allen-Bradley MicroLogix 1100 Series B |
| **Field devices** | ESP32 Modbus TCP slaves: two switch tracks, radar, track power (plus a crossing-gate node) |
| **Testbeds** | #1 custom LEGO "Bricks in a Loop" · #2 Bachmann EZ-Track HO scale |
| **Architecture** | Purdue Model, Levels 0 to 4 |
| **Scenarios** | 10 adversarial scenarios, all mapped to real CVEs |
| **Result** | 9.5 / 10 scenarios achieved, detection latency under 50 ms |
| **Cost** | $1,355.07 (60 to 75% below generic ICS kits, over 99% below full-scale rail testbeds) |

---

## The core finding

**Modbus TCP has no authentication.** Any device on the network can read and write every slave and the master PLC using only standard Kali Linux tooling. Physical consequences were confirmed on the testbed: unauthorized track-switch movement, sensor disablement, and a complete denial of service on one controller.

---

## How the system is built

```
Level 3-4  Enterprise / IT Zone   business systems, adversary entry point
Level 2    Supervisory Zone       engineering workstation, HMI, web dashboard
Level 1    Control Zone           OpenPLC (Raspberry Pi 4B) + MicroLogix 1100
Level 0    Field Zone             ESP32 slaves: track switches, power relay, radar
                 ▲
     lateral-movement attack path
```

Each ESP32 is an independent Modbus TCP server. The OpenPLC master polls them and runs the IEC 61131-3 ladder logic. The design favors fail-safe defaults, non-blocking firmware, and a clear split between master logic and slave I/O.

---

## The 10 adversarial scenarios (concepts only)

1. Network reconnaissance
2. Modbus register read
3. Modbus coil write
4. Modbus flooding (denial of service)
5. PLC logic manipulation (partial)
6. Slave state spoofing
7. Signal aspect manipulation ("Ghost Train")
8. Emergency-stop override
9. Coordinated multi-vector attack
10. Web-interface attack for initial foothold

Scenarios were mapped to CVEs including CVE-2022-1161, CVE-2023-3595 and CVE-2025-1727, and scored with an IEEE-style criteria framework (attack vector, complexity, impact, observable indicators). The estimated CVSS for the core weakness is 9.8 (Critical).

---

## Recommended defenses

| Priority | Defense | Protects against |
|---|---|---|
| Critical | Network segmentation (slaves on an isolated VLAN) | All network-based attacks |
| Critical | Firewall ACL: only the master may reach port 502 | Unauthorized coil writes |
| High | HMAC authentication on Modbus frames | Man-in-the-middle, replay |
| High | Master-side write validation | Unauthorized commands |
| Medium | IDS monitoring (alert on writes from a non-master source) | Attack detection |
| Medium | Fail-safe defaults on communication timeout | Denial of service |
| Low | Audit logging with source and timestamp | Forensics |
| Low | Physical port security on the managed switch | Physical access |

Defense in depth also means hardwired, non-programmable emergency stops, so no network attack can disable the primary safety system.

---

## Project timeline

| Phase | Period (2026) | Focus |
|---|---|---|
| 1. Planning & Design | Jan 12 to Feb 2 | Proposal, literature review, requirements, procurement |
| 2. Build & Integration | Feb 2 to Mar 2 | Track assembly, power distribution, PLC, ladder logic |
| 3. Network & Software | Mar 2 to Mar 16 | Network and VLAN setup, Modbus integration, dashboard |
| 4. Design Review | Mar 16 to Mar 23 | Preliminary Design Review (Mar 20) |
| 5. Cyber Testing | Mar 30 to Apr 13 | Attack development, execution, data collection |
| 6. Analysis & Closeout | Apr 13 to May 8 | Analysis, final paper, Showtime Demo (May 11) |

All six phases are tracked as [milestones](https://github.com/lfoliveira08/Project-RAILROAD/milestones?state=closed) with linked [issues](https://github.com/lfoliveira08/Project-RAILROAD/issues?q=is%3Aissue).

---

## Where to find things

| Looking for | Go to |
|---|---|
| Overview and architecture | [README](https://github.com/lfoliveira08/Project-RAILROAD#readme) |
| Full IEEE final report (attack-script appendix redacted) | [Final report](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/Documents/Project_RAILROAD_Final_Report_PUBLIC.docx) |
| 44-slide capstone presentation | [Slides (PDF)](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/Documents/UIW_RAILROAD_Slides.pdf) |
| Attack scenario analysis with CVEs and MITRE ATT&CK for ICS (commands redacted) | [Attack playbook](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/Documents/RAILROAD_Attack_Playbook_PUBLIC.docx) |
| Plan, bill of materials, VLAN design | [Implementation plan](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/Documents/RAILROAD_Implementation_Plan.docx) |
| DIN-rail power wiring and safety | [Power guide](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/Documents/RAILROAD_DIN_Rail_Power_Guide.docx) |
| ESP32 slave firmware (placeholders for credentials and addresses) | [firmware/](https://github.com/lfoliveira08/Project-RAILROAD/tree/main/firmware) |
| OpenPLC ladder-logic project | [plc/](https://github.com/lfoliveira08/Project-RAILROAD/tree/main/plc) |
| Photos of the testbeds | [images/](https://github.com/lfoliveira08/Project-RAILROAD/tree/main/images) |

---

## Team and acknowledgments

**Team:** Daniel Critchlow Jr., Joseph A. Montez Jr. **Contributing students:** Luis F. De Oliveira, Oscar S. Hawit Sabillon, Nathan Ortiz.

**Faculty:** Dr. Okan Caglayan (Faculty Lead), Dr. Gonzalo De la Torre Parra, Dr. Marta Del Rio, Prof. Ammari, Prof. Idar.

**Partners:** CNF Technologies (Nathan Vasquez) and the Cyber Physical Ops Lab (CyPhy Ops).

The work aligns with CISA ICS-CERT advisories, NIST SP 800-82 Rev. 3, and IEC 62443.

## Future work

- Machine-learning anomaly detection for unauthorized Modbus commands
- Wireless attack vectors against the ESP32 slaves (Wi-Fi and BLE)
- A standardized ICS training curriculum built on the 10 scenarios
- Full industrial-grade demonstration with the MicroLogix 1100 and RSLogix 500

Released under the [MIT License](https://github.com/lfoliveira08/Project-RAILROAD/blob/main/LICENSE) for educational and research use.
