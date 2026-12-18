<div align="center">

# Legacy Engineering Portfolio
### Infrastructure · Cybersecurity · Lessons Learned

![edition: portfolio index](https://img.shields.io/badge/edition-portfolio%20index-22d3ee?style=flat-square)
![status: historical records](https://img.shields.io/badge/status-historical%20records-64748b?style=flat-square)

[License](LICENSE) · [Portfolio](https://scott-renny.github.io/)

</div>

[Why Preserve Legacy Projects?](#why-preserve-legacy-projects) · [👋 New to My Portfolio?](#-new-to-my-portfolio) · [Legacy Engineering Projects](#legacy-engineering-projects) · [Technical Skills Demonstrated](#technical-skills-demonstrated) · [Technologies Represented](#technologies-represented) · [Engineering Lessons Learned](#engineering-lessons-learned)

---

Welcome to my **Legacy Engineering Portfolio**.

This repository serves as a central index for projects that represent earlier stages of my journey in cybersecurity, infrastructure engineering, Linux administration, automation, networking, and software development.

Rather than deleting or rewriting these projects, I have chosen to preserve them in their original repositories. Together, they document how my technical skills, engineering decisions, troubleshooting methods, and project scope evolved over time.

These projects may not represent my current engineering standards or active development practices, but they remain valuable records of practical learning, problem-solving, implementation challenges, and continuous improvement.

> **Looking for my current engineering work?**
>
> Current engineering is organized under [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs). NET-WATCH is preserved as historical evidence; its successor is [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo). The original COC program is retained as historical evidence. Project Hermes and Project Daedalus were retired December 18, 2026; LT-01 and AUTO-01 own their successor capabilities.

---

## Why Preserve Legacy Projects?

Many technical portfolios showcase only polished or recently completed work. I believe the progression behind that work is equally important.

These repositories demonstrate:

- Progressive improvement in engineering practices
- Practical problem-solving in a production-like homelab
- Increasing architectural and operational complexity
- Hands-on experimentation with security and infrastructure tools
- Continuous learning through implementation and troubleshooting
- The transition from individual homelab exercises toward larger, enterprise-inspired engineering projects

---

## 👋 New to My Portfolio?

For the strongest overview of my earlier work, I recommend exploring these repositories in the following order:

1. HomeSOC
2. Home Lab Network Security
3. Pi-hole DNS Infrastructure
4. Backup Infrastructure Lab

Each project remains in its original repository with its own documentation, configuration files, implementation notes, and supporting material.

---

## Legacy Engineering Projects

| Project | Primary Focus | Disposition | Repository |
|---|---|---|---|
| 🏠 **HomeSOC** | SOC homelab, SIEM deployment, detection engineering, dashboards, and security monitoring | Historical | https://github.com/scott-renny/homesoc |
| 🌐 **Home Lab Network Security** | Ubuntu-based network security architecture using Suricata, WireGuard, Wazuh, hardening, and monitoring | Historical | https://github.com/scott-renny/home-lab-network-security |
| 🛡️ **Pi-hole DNS Infrastructure** | DNS filtering, network-wide policy enforcement, and infrastructure services | Historical | https://github.com/scott-renny/pihole-dns-infrastructure |
| 💾 **Backup Infrastructure Lab** | Backup strategy testing, recovery validation, and infrastructure resilience | Historical | https://github.com/scott-renny/backup-lab |
| **NET-WATCH** | Device discovery, household DNS policy and security telemetry | Superseded by DARKSTAR-NOSTROMO | https://github.com/scott-renny/netwatch |
| **Project Hermes** | Windows provisioning and maintenance framework | Retired; successor LT-01 | https://github.com/scott-renny/project-hermes |
| **Project Daedalus** | Historical n8n automation project | Retired by decision; physical shutdown unverified | https://github.com/scott-renny/project-daedalus |
| **Cyber Operations Center Engineering Program** | Integrated cybersecurity and infrastructure engineering, operational validation and governance | Retired; superseded by DARKSTAR-LABS | https://github.com/scott-renny/cyber-operations-center-engineering-program |

**Disposition guide:** Historical — preserved for learning and portfolio evidence; Retired — no further active engineering under the original program; Superseded — replaced by an identified successor. Individual legacy projects will be reassessed as their audits are completed. These labels do not imply service shutdown or GitHub archival.

---

## Technical Skills Demonstrated

| Skill Area | Demonstrated In |
|---|---|
| Linux Administration | Multiple Projects |
| Network Monitoring | Home Lab Network Security, HomeSOC |
| SIEM & Log Analysis | HomeSOC |
| Detection Engineering | HomeSOC |
| DNS Policy Enforcement | Pi-hole DNS Infrastructure |
| Suricata IDS | Home Lab Network Security |
| WireGuard VPN | Home Lab Network Security |
| Infrastructure Automation | Multiple Projects |
| Backup & Recovery | Backup Infrastructure Lab |
| Technical Documentation | All Projects |

---

## Technologies Represented

Ubuntu Server • Pi-hole • Wazuh • Suricata • WireGuard • Nginx • systemd • UFW • Windows Event Logs • SIEM • DNS Filtering • Network Monitoring • Backup & Recovery

---

## Engineering Lessons Learned

Building these projects over the past several months fundamentally changed how I approach infrastructure engineering and cybersecurity.

Each project solved a different problem, but together they taught me lessons that now shape how I design, document, and maintain systems.

### Documentation Matters

Early on, I focused on making systems work. As the projects became more complex, I learned that clear documentation, repeatable deployment steps, and architecture diagrams are just as important as the implementation itself.

### Design for Growth

Several projects grew well beyond their original scope. That experience reinforced the value of modular design, separating responsibilities, and planning for future expansion from the beginning.

### Automation Improves Reliability

Automating repetitive tasks reduces manual effort, minimizes configuration drift, and makes systems easier to maintain and reproduce.

### Layered Security Provides Better Visibility

Working with tools such as Pi-hole, Wazuh, Suricata, WireGuard, and custom monitoring solutions showed me that effective security comes from combining complementary layers rather than relying on any single product.

### Troubleshooting Builds Experience

Some of the most valuable learning came from resolving configuration problems, integration issues, networking challenges, and unexpected behavior. Every issue solved improved both my technical knowledge and my troubleshooting process.

### Build Solutions to Real Problems

Many of these projects began by solving practical needs within my own environment. Building solutions with a clear purpose resulted in more practical systems and a deeper understanding of the underlying technologies.

### Continuous Improvement

These repositories are preserved as milestones in my engineering journey. Rather than rewriting them to match my current standards, I have chosen to keep them as a record of how my skills, problem-solving approach, and engineering practices developed over time.

They provide the foundation for the larger, more advanced cybersecurity and infrastructure projects I am building today.

---

## 🚀 Current Focus

My current work is organized around DARKSTAR SYSTEMS (infrastructure), DARKSTAR-LABS (hands-on engineering and research), and DARKSTAR-GRC (governance). I prioritize simple, maintainable designs, evidence-based validation and free and open-source infrastructure software.

| Project | Current direction |
|---|---|
| [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) | Authoritative lab definitions, procedures, validation and sanitized evidence |
| [DARKSTAR-LT-01](https://github.com/scott-renny/darkstar-lt-01) | Windows endpoint engineering and Hermes successor ownership |
| [HOST-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) | Planned consolidated shared homelab services and centralized SOC/security |
| [AUTO-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) | Planned dedicated orchestration; Kestra Core OSS selected, deployment pending |
| [DARKSTAR-MAIN-01](https://github.com/scott-renny/darkstar-main-01) | Linux workstation; commissioning ongoing |
| [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds) | Live cloud engineering and local Floci learning lab |
| [DARKSTAR-MEDIA](https://github.com/scott-renny/darkstar-media) | Household media infrastructure and custom viewing application development |
| [DARKSTAR-ARES](https://github.com/scott-renny/darkstar-ares) | Planned independent enterprise mini PC Proxmox hosts, multi-OS VMs and future AUTO-01 automation; deployment deferred |
| [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) | Network application modernization and redeployment planned |
| [Project Atlas](https://github.com/scott-renny/project-atlas) | Legacy operational host pending successor acceptance |
| [Governance methodology](https://scott-renny.github.io/governance/) | Public overview of private DARKSTAR-GRC work |
| [Cyber Operations Center](https://github.com/scott-renny/cyber-operations-center-engineering-program) | Retired predecessor; historical evidence |

[Portfolio](https://scott-renny.github.io/) · [Engineering dashboard](https://scott-renny.github.io/dashboard/) · [Journal](https://scott-renny.github.io/journal/)

---

## Repository Status

This repository functions as an index for my legacy engineering projects. Historical project identities and engineering outcomes are preserved. Documentation may receive accuracy and publication-safety corrections; historical evidence is not proof of current deployment or control effectiveness.

---

## License

This index is licensed under the [MIT License](LICENSE). Each linked project is governed by its own license.

---

## Engineering Philosophy

I believe a strong technical portfolio should demonstrate curiosity, practical implementation, documentation, troubleshooting, reflection, and continuous improvement—not just polished final products.

---

## Connect

- **GitHub:** https://github.com/scott-renny
- **LinkedIn:** https://www.linkedin.com/in/scottrenny

---

## Author

**Scott Renny**

Security+ Certified • Cybersecurity and Infrastructure Engineering
