# Hi, I'm Evan Mamahit — AI Data Center Commissioning & Reliability Engineer

Everything I learn about AI infrastructure becomes a page here.

I commission the physical layer behind AI compute: NVIDIA GB200/GB300 NVL72 clusters, InfiniBand fabrics, and the power and liquid-cooling systems that keep 100+ kW racks alive at a 17 MW AI facility. I work to approved MOPs and hand over documentation that survives the handover.

Most engineers learn data centers from diagrams. I learned them from fiber scopes, CDU sight glasses, busway terminals, and 3 AM break-fix calls.

## What I actually do

- **GPU cluster bring-up** — full lifecycle for GB200/GB300 NVL72 (40+ racks): power sequencing, POST validation, firmware verification, InfiniBand Quantum-2 fabric testing before handover
- **Liquid cooling chain** — CDU, manifolds, quick disconnects: reading cooling telemetry like an engineer, not an alarm-follower
- **Fabric validation** — InfiniBand Quantum-2, UFM, MPO/MTP trunk arrays; EXFO FIP-500 fiber inspection and link budget testing
- **Monitoring** — Grafana, Zabbix, PRTG, BMS; I build telemetry and alert logic that catch faults before SLA breach
- **Root cause analysis** — live critical infrastructure, end to end: correlate telemetry, isolate the layer, drive vendor engineering until the fix lands
- **AI engineering** — built and shipped an AI-powered customer service assistant (Dabiko) off the floor

## Field record

| Site | Scale | Role |
|------|-------|------|
| CGK3A, Jakarta | 17 MW AI compute, 40+ GPU racks | Commissioning & reliability (current) |
| Multi-campus Indonesia | >75 MW critical capacity | DCIM mapping & fabric telemetry |
| Regional expansion pipeline | 100 MW (planned) | Infrastructure liaison with ZanKore |
| Timika, Papua | Carrier-grade gateway, 10 racks | Ops engineer — zero downtime |

## Open learning in public

**[DC Academy](https://evanmamahit77-stack.github.io/dc-academy-public/)** — my self-authored 7-module data center engineering curriculum: fiber optics, interconnection, data hall operations, BGP, EVPN/VXLAN, GPU fabric (GB200 NVL72), and field validation. Field notes, written from real incidents:

- **[Lab 01 — Link Flap](https://evanmamahit77-stack.github.io/dc-academy-public/labs/lab-01-link-flap.html)** — why multi-port flaps point at the shared medium, not the hardware
- **[Lab 02 — CDU Fault Isolation](https://evanmamahit77-stack.github.io/dc-academy-public/labs/lab-02-cdu-fault.html)** — gradual flow drop on a GB200 rack; trends beat thresholds
- **[Lab 03 — BGP Advertisement](https://evanmamahit77-stack.github.io/dc-academy-public/labs/lab-03-bgp-advertisement.html)** — every cable green, one rack gone from the fabric map
- **[NVL72 Rack Explorer](https://evanmamahit77-stack.github.io/dc-academy-public/diagram/nvl72-explorer.html)** — interactive tool: click a tray, see what it does and how it fails

**[evanrcd.web.id](https://evanrcd.web.id)** — my landing page: field notes, tools, and the two sides of the same brain (infrastructure keeps AI running; AI does useful work).

## Currently

- 📍 Jakarta, Indonesia (UTC+7) — open to commissioning, field service, and remote infrastructure roles. Open to relocation with visa sponsorship.
- 🔭 Writing the next DC Academy labs and building the portfolio out
- 🎯 Next: commissioning and field service engineering abroad (available April 2027)

## Contact

**evanmamahit77@gmail.com** · [LinkedIn](https://linkedin.com/in/evanmamahit) · [GitHub: evanrcd-landing](https://github.com/evanmamahit77-stack/evanrcd-landing)

---

*Comfortable with async work, distributed teams, and MOPs that actually get followed.*
