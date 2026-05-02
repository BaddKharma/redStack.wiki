<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🎯 Deployment Modes

[[Home]] > Deployment Modes

> redStack runs in one of two modes. Pick before filling out `terraform.tfvars`. The choice changes only a handful of variables and a couple of post-deploy steps. Both modes use the same network architecture, the same C2 stack, and the same Guacamole portal. Only the front door changes.

| At a glance |  |
|--|--|
| **Decision point** | Do your targets have public internet access (use **open**) or are they reachable only over OpenVPN (use **closed**)? |
| **Switch later** | Possible but requires `terraform destroy` + re-apply. Cloud-init configures WireGuard at first boot. |

---

## • The Two Modes

| | **🌐 Open Environment** (default) | **🔐 Closed Environment** (HTB / VL / PG) |
| --- | --- | --- |
| **Use when** | General study, payload testing, AV evasion practice over the public internet | Pro Labs reachable only over OpenVPN (HackTheBox, VulnLab, Proving Grounds) |
| **DNS** | You own a public domain and create A records to the redirector | None. Redirector is reached by its public Elastic IP |
| **TLS** | Let's Encrypt cert via Certbot (manual one-time step) | Self-signed cert with the public IP as Subject Alternative Name (auto-generated at deploy) |
| **Scanner blocking** | `redirect.rules` enabled (blocks AV vendors, TOR exits, scanner UAs) | Disabled (not needed in isolated lab networks) |
| **VPN tunnel** | None | OpenVPN client on redirector + WireGuard tunnel from team server VPC → redirector |
| **Key tfvars** | `redirector_domain = "yourdomain.tld"` | `redirector_domain = ""`, `enable_external_vpn = true`, `enable_redirector_htaccess_filtering = false` |
| **Wiki path through deploy** | [[Prerequisites|02-Prerequisites]] → [[Deploy|03-Deploy]] → [[Verify|04-Verify]] → [[Redirector|09-Redirector]] (Certbot) → [[Mythic|10-Mythic]] / [[Sliver|11-Sliver]] / [[Havoc|12-Havoc]] | [[Prerequisites|02-Prerequisites]] → [[Deploy|03-Deploy]] (skip DNS) → [[Verify|04-Verify]] → [[External Targets|16-External-Targets]] (OpenVPN setup) → C2 setup pages |

---

## • Open Environment (Default)

The internet-facing public deployment. C2 callbacks come from real targets across the internet via DNS.

**tfvars:**

```hcl
redirector_domain                    = "c2.yourdomain.tld"
enable_external_vpn                  = false  # default
enable_redirector_htaccess_filtering = true   # default
```

**What you get:**

- Public domain → trusted Let's Encrypt cert → callbacks look like normal HTTPS to your domain
- Apache `redirect.rules` filters known scanners, AV vendor IPs, and TOR exit nodes (returns 403)
- Decoy CloudEdge CDN page served when `X-Request-ID` header is missing or wrong
- All three C2 backends accessible only through the redirector via VPC peering

**Post-deploy steps unique to this mode:**

- Step 6 in [[Deploy|03-Deploy]], point your domain at the redirector EIP
- Step 1 in [[Redirector|09-Redirector]], `sudo certbot --apache -d yourdomain.tld`

---

## • Closed Environment (HTB / VulnLab / Proving Grounds)

Targets are inside an OpenVPN-only network. The redirector becomes your VPN gateway and the entire internal lab can reach the target subnets.

**tfvars:**

```hcl
redirector_domain                    = ""     # blank: redirector uses its public IP
enable_external_vpn                  = true   # OpenVPN client + WireGuard tunnel
enable_redirector_htaccess_filtering = false  # scanner blocking off (irrelevant in isolated labs)
```

**What you get:**

- OpenVPN client (`ext-vpn` systemd service) on the redirector
- WireGuard tunnel from `guacamole` (in team server VPC) to `redirector` (in redirector VPC), enabling internal lab → external target routing
- Self-signed TLS cert with the redirector's public IP as the SAN (callbacks use HTTPS to the IP, no DNS)
- Routing in the team server VPC for the configured ExtVPN CIDRs (default `10.10.0.0/16`, `10.13.0.0/16`, `10.129.0.0/16`)

**Post-deploy steps unique to this mode:**

- Drop your `.ovpn` file in `~/vpn/` on the redirector
- `sudo systemctl start ext-vpn`
- Generate C2 agents using the redirector's `tun0` IP (dynamic per VPN session)

Full walkthrough: **[[External Targets|16-External-Targets]]**.

> [!NOTE]
> **VPN tunnel is launched manually per session.** WireGuard between the redirector and Guacamole is automatic at boot. The OpenVPN tunnel to the external platform is not, you start `ext-vpn` when you're ready and stop it when you're done.

---

## • Can I Switch Modes Later?

Sort of, but it's not seamless:

- **Open → Closed:** edit tfvars, `terraform destroy`, then `terraform apply`. WireGuard configuration runs at first-boot cloud-init, so the running guacamole/redirector won't get the WG setup retroactively.
- **Closed → Open:** edit tfvars, `terraform destroy`, then `terraform apply`. WG/OpenVPN bits aren't installed by the open-mode setup so the change requires a fresh deploy.

In both directions, expect a full destroy/redeploy. Cheap (~30-45 min) but not in-place.

---

## • Mixed Mode? (Advanced)

You can run open mode but enable the OpenVPN tunnel only when needed by setting:

```hcl
redirector_domain                    = "c2.yourdomain.tld"  # open mode
enable_external_vpn                  = true                 # add VPN routing too
enable_redirector_htaccess_filtering = true                 # keep scanner blocking
```

This installs the OpenVPN client and WireGuard tunnel infrastructure on top of an open-mode deployment. You then start `ext-vpn` only when working against an HTB/VL target. Public-internet callbacks still work; ExtVPN callbacks via the OpenVPN tunnel also work.

The downside: scanner blocking is enabled (`enable_redirector_htaccess_filtering = true`), which can occasionally cause friction with HTB/VL target IPs that share ranges with known scanners. If you hit that, set the htaccess flag to `false` for the duration of the ExtVPN engagement.

---

## • See Also

- **[[Deploy|03-Deploy]]**, `terraform apply` walkthrough (mode-specific tfvar examples)
- **[[Redirector|09-Redirector]]**, Certbot step (open mode)
- **[[External Targets|16-External-Targets]]**, OpenVPN routing setup (closed mode)
- **[[Cost Management|17-Cost-Management]]**, billing implications differ slightly: closed mode skips Let's Encrypt cert churn, open mode regenerates certs on each redeploy
