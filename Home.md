<!-- markdownlint-disable MD041 MD060 MD001 MD024 MD033 -->

![redStack Banner](assets/redStack-banner.png)

<p align="center"><strong>Attending DEF CON 34?</strong> <a href="https://github.com/BaddKharma/redStack-defcon34">Click here</a> to see presentation times and the prerequisites needed for the workshop.</p>

<p align="center">
  <img src="https://img.shields.io/badge/DEF%20CON%2034-black?logo=github" alt="DEF CON 34">
  <a href="https://adversaryvillage.org/adversary-events/DEFCON-34/"><img src="https://img.shields.io/badge/Adversary%20Village-purple" alt="Adversary Village"></a>
  <a href="https://redteamvillage.io/"><img src="https://img.shields.io/badge/Red%20Team%20Village-red" alt="Red Team Village"></a>
  <a href="https://www.noobvillage.org/"><img src="https://img.shields.io/badge/Noob%20Village-green" alt="Noob Village"></a>
  <a href="https://github.com/BaddKharma/redStack-defcon34"><img src="https://img.shields.io/badge/Session%20Docs%20%26%20Prereqs-1f6feb?logo=github" alt="Session Docs &amp; Prereqs"></a>
</p>

# redStack Wiki

> A red-team operator stack on AWS, deployed in minutes: three C2 frameworks (Mythic, Sliver, Adaptix), Kali and Windows operator hosts, an Apache redirector, and a Guacamole portal. Run it two ways: **Direct Access** against your own self-hosted cyber range, or **Tunneled Access** over OpenVPN into a hosted training platform, Hack Smarter Labs, Hack The Box, OffSec Proving Grounds/Labs, VulnLab, or any platform that provides an `.ovpn`.

This wiki is the operator handbook. The [main repository's README](https://github.com/BaddKharma/redStack/blob/main/README.md) is a thin landing page; everything you need to deploy and run the lab lives here.

> [!IMPORTANT]
> **Who this is for:** redStack assumes entry-level working knowledge of penetration testing and offensive security. You should be comfortable with basic networking, Linux administration, and the concept of C2 frameworks before deploying this lab. If you are new to offensive security, build that foundation first. redStack will still be here.

---

<details>
<summary><h2>🚀 Just Want to Deploy?</h2></summary>

Follow these in order:

| Step | Page                                                          | What you'll do                                                          |
| ---- | ------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1    | **[[Prerequisites\|02.-Prerequisites]]**                                         | AWS account, IAM, CLI, SSH key, Kali Marketplace subscription           |
| 2    | **[[Deploying Terraform\|04.-Deploying-Terraform]]**                                   | Configure terraform variables, `terraform apply`, point DNS             |
| 3    | **[[Verify\|05.-Verify]]**                                                | Access Guacamole, Windows, confirm internal connectivity                |
| 4    | **[[First Run\|06.-First-Run]]**                                          | Staged walkthrough: redirector, build scripts, first beacon per C2      |
| 5    | **[[Mythic\|10.-Mythic]]** · **[[Sliver\|11.-Sliver]]** · **[[Adaptix\|12.-Adaptix]]** | Deep-dive reference for each C2 framework                           |

Initial deploy (`terraform apply`) completes in ~5-10 minutes. Linux C2 hosts and Guacamole are reachable shortly after. Windows RDP and Mythic need another ~10 minutes to finish initializing.

</details>

> [!TIP]
> Returning operator? Skip to **[[Quick Start|01.-Quick-Start]]** for the abbreviated path.

---

<details>
<summary><h2>🗺️ Lab at a Glance</h2></summary>

```text
                         [ Operator ]
                              |
                          HTTPS/SSH
                              |
+-----------------------------+-------------------------------+
|             TeamServer VPC (10.50.0.0/16)                   |
|   guacamole               Elastic IP: <Public IP>           |
|       |                                                     |
|       +-- RDP / SSH -->  windows   kali     (workstations)  |
|       +-- Web/SSH/RDP ->  mythic   sliver   adaptix  (C2)    |
|                          ( no public IPs )                  |
+-----------------------------+-------------------------------+
                              |
          VPC Peering: 10.50.0.0/16 <-> 10.60.0.0/16
                              |
+-----------------------------+-------------------------------+
|             Redirector VPC (10.60.0.0/16)                   |
|   redirector             Elastic IP: <Public IP>            |
|   Apache :80/:443  (X-Request-ID + URI validation)          |
+-----------------------------+-------------------------------+
                              |
                       Public Internet
                              |        
                    [ Targets / Implants ]
```

The lab uses two peered VPCs. The Teamserver VPC holds Mythic / Sliver / Adaptix / Guacamole / Windows / Kali. The Redirector VPC holds the public-facing redirector. Only the Guacamole portal and the redirector hold public IPs. Everything else is reachable only through Guacamole.

See **[[Deployment Architecture|03.-Deployment-Architecture]]** for the full diagram, traffic flow, and the choice between Direct Access (Let's Encrypt + domain) and Tunneled Access (cyber range via OpenVPN). See **[[Lab Inventory|07.-Lab-Inventory]]** for the host-by-host table.

</details>

---

<details>
<summary><h2>📡 The Three C2 Frameworks</h2></summary>

| Framework | Style                                       | Web UI                          | First-beacon walkthrough |
| --------- | ------------------------------------------- | ------------------------------- | ------------------------ |
| Mythic    | Modular, multi-operator, web-driven         | Yes (port 7443 from Windows op) | **[[Mythic\|10.-Mythic]]**        |
| Sliver    | CLI console, BishopFox                      | No (CLI only)                   | **[[Sliver\|11.-Sliver]]**        |
| Adaptix   | GUI client (Windows), extensible BeaconHTTP agents | Qt client on the Windows workstation | **[[Adaptix\|12.-Adaptix]]**     |

All three sit behind the redirector with header validation and URI-prefix routing. See **[[Redirector|09.-Redirector]]** for the security model.

</details>

---

<details>
<summary><h2>🛠️ Workstations</h2></summary>

- **[[Windows|13.-Windows]]:** Windows Server 2022 staging workstation. Pre-installed with Chromium, VS Code, MobaXterm (SSH bookmarks for every lab Linux host), 7-Zip, and Git. Central operator hub for browsing the Mythic UI, shuttling payloads between hosts, and running Windows-side tooling. Access via Guacamole RDP.
- **[[Kali|14.-Kali]]:** Headless or GUI Kali Linux with a curated 22-package AD enumeration + attack lineup behind a single command (`sudo install-kali-tools`). The page also documents a Proxychains-via-C2-beacon workflow for Direct Access enumeration.

</details>

---

<details>
<summary><h2>🌐 OpenVPN Tunnel Environments</h2></summary>

If you're working through a cyber range (Hack Smarter Labs, the featured partner platform, plus HackTheBox, OffSec Portal, VulnLab, and others),
the redirector can act as your OpenVPN gateway and route traffic from the entire internal lab to the
target network. Jump straight to **[[Supported Platforms|03.-Deployment-Architecture#supported-platforms]]** or
read the full **[[OpenVPN Tunnel Environments|15.-OpenVPN-Tunnel-Environments]]** page.

</details>

---

<details>
<summary><h2>🆘 When Something Breaks</h2></summary>

**[[Troubleshooting|17.-Troubleshooting]]**: connectivity checks, component health, and fixes for the failure modes that come up (Mythic SSL cert, Sliver missing, Adaptix build failed, beacon not calling back, Marketplace `OptInRequired`, VPC limits, etc.).

</details>

---

<details>
<summary><h2>💰 Cost Management</h2></summary>

The current instance mix runs at roughly **$0.27/hr**. The recommended pattern is to stop instances at the end of each session and run `terraform destroy` before any break of three or more days. At ~10 hrs/week of active study, costs land around **$15-20/mo**. Left running 24/7, costs reach roughly **$218/mo**. Set a CloudWatch billing alarm before your first deploy. See **[[Cost Management|16.-Cost-Management]]** for the full breakdown.

</details>

---

← **Previous:** [redStack on GitHub](https://github.com/BaddKharma/redStack) | **Next:** [[Quick Start|01.-Quick-Start]] →

---

<div align="center">

*"Security is a process, not a product."*

<sub>Bruce Schneier, *Secrets and Lies* (2000)</sub>

</div>
