<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🚀 Deploy

[[Home]] > Deploy

> Walk through `terraform apply` end-to-end: configure tfvars, init, plan, apply, capture deployment info, and (open mode only) point DNS to the redirector. Assumes [[Prerequisites|02-Prerequisites]] is complete.

| At a glance |  |
|--|--|
| **Time** | ~10-15 min apply + ~5-10 min cloud-init |
| **Cost** | Compute starts billing as soon as instances launch (~$0.21/hr) |
| **Output** | `terraform output deployment_info` prints all IPs, passwords, and connection info |

> [!CAUTION]
> **EC2 instances bill 24/7 once running.** Forgetting a deployed lab is the #1 cause of unexpected AWS bills. The recommended pattern is `terraform destroy` after each session. See [[Cost Management|17-Cost-Management]] for the full breakdown.

---

## • Step 1: Configure tfvars

```bash
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars   # Linux/Mac
notepad terraform.tfvars  # Windows
```

### - Required values (no defaults)

```hcl
localPub_ip          = "YOUR_IP/32"           # Replace with your IP + /32
ssh_key_name         = "rs-rsa-key"           # Must match your AWS key pair name
ssh_private_key_path = "./rs-rsa-key.pem"     # Path to your .pem file (decrypts Windows password)
```

### - Pick your mode

The choice affects three tfvars and a couple of post-deploy steps. See [[Deployment Modes|07-Deployment-Modes]] for the full decision matrix.

**Open environment** (default, public domain + Let's Encrypt):

```hcl
redirector_domain = "c2.yourdomain.tld"
```

You'll need to point your domain's A record at the redirector EIP after deploy, then run Certbot. See [[Redirector|09-Redirector]] for the cert step.

**Closed environment** (HTB / VL / PG over OpenVPN):

```hcl
redirector_domain                    = ""     # use the public IP, not a domain
enable_external_vpn                  = true   # OpenVPN client + WireGuard tunnel
enable_redirector_htaccess_filtering = false  # disable scanner blocking
```

Skip the DNS step. See [[External Targets|16-External-Targets]] for the OpenVPN routing setup.

### - Optional values worth knowing

```hcl
# Network
use_default_vpc = false              # creates a dedicated VPC
vpc_cidr        = "10.50.0.0/16"     # team server VPC

# Instance types
sliver_instance_type = "t3.small"
havoc_instance_type  = "t3.medium"

# Kali operator: "headless" (default, t3.medium) or "gui" (t3.large + XFCE/XRDP)
kali_deployment_mode = "headless"

# C2 URI prefixes (baked into payloads at deploy time)
mythic_uri_prefix = "/cdn/media/stream"
sliver_uri_prefix = "/cloud/storage/objects"
havoc_uri_prefix  = "/edge/cache/assets"

# Custom tags applied to every AWS resource
tags = {
  Owner      = "Operator"
  CostCenter = "redStack"
  Purpose    = "Boot-to-Breach Training Environment"
}
```

> [!NOTE]
> Header validation is always enabled. `c2_header_name` defaults to `X-Request-ID` and the token auto-generates at deploy time. Retrieve it after deploy with `terraform output deployment_info`. Passwords are auto-generated too, a single random password covers SSH and Guacamole admin; the Windows Administrator password is AWS-generated and decrypted automatically with your `.pem`.

**Checkpoint:** `terraform.tfvars` saved with your actual values.

---

## • Step 2: Initialize Terraform

```bash
terraform init
```

Expected:

```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Installing hashicorp/aws v5.x.x...
Terraform has been successfully initialized!
```

**Checkpoint:** No errors, providers downloaded.

---

## • Step 3: Review the Plan

```bash
terraform plan
```

Expected:

- ~50+ resources to create
- 7 EC2 instances (Mythic, Sliver, Havoc, Guacamole, Windows op, Redirector, Kali op)
- 2 VPCs (team server + redirector), peered
- 2 Elastic IPs (Guacamole and Redirector, the only public-facing hosts)
- Mythic / Sliver / Havoc / Kali / Windows: no public IPs, internal only
- No errors or warnings

**Checkpoint:** Plan shows expected resources.

---

## • Step 4: Apply

```bash
terraform apply
```

Type `yes` when prompted. Expected output:

```
Apply complete! Resources: 50+ added, 0 changed, 0 destroyed.
```

> **[GIF PLACEHOLDER]:** Time-lapse terminal recording of `terraform apply` from prompt through the final "Apply complete" line. ~30 seconds, compresses the real ~10-15 min into a watchable visual.

**Checkpoint:** `terraform apply` completed successfully.

---

## • Step 5: Capture Deployment Info

There are two outputs:

```bash
terraform output deployment_info        # all IPs, passwords, connection commands
terraform output network_architecture   # diagram populated with actual IPs
```

> [!TIP]
> Save `deployment_info` to a file for offline reference. You'll need IPs, credentials, and the C2 header throughout the lab.

```bash
terraform output deployment_info > ../deployment_info.txt
```

> **[IMAGE PLACEHOLDER]:** Screenshot of `terraform output deployment_info` printed to a clean terminal, showing all 7 host blocks (Guacamole, Mythic, Sliver, Havoc, Redirector, Windows, Kali). Useful as the "this is what you're aiming for" reference.

**Checkpoint:** Deployment info reviewed, IPs and credentials noted.

---

## • Step 6 (Open Mode Only): Point Domain to Redirector

> [!NOTE]
> **Closed environment:** skip this step. Proceed to [[Verify|04-Verify]].

Get the redirector EIP from `deployment_info` (look under **APACHE REDIRECTOR**). Then create A records at your registrar / DNS provider:

| Type | Host | Value | TTL |
|------|------|-------|-----|
| A | `@` | `<Redirector EIP>` | Automatic |
| A | `www` | `<Redirector EIP>` | Automatic (optional) |
| A | `<sub>` | `<Redirector EIP>` | Automatic (optional) |

Only `@` is required. `www` is for `www.yourdomain.tld` callbacks. The third row is for any custom subdomain you want to use (e.g. `cdn.yourdomain.tld`) to blend C2 traffic into patterns that look like legitimate service traffic.

**Verify DNS propagation:**

```bash
dig +short yourdomain.tld     # Linux/macOS
Resolve-DnsName yourdomain.tld # Windows PowerShell
```

The IP returned should match your redirector EIP. Once it resolves, proceed to [[Redirector|09-Redirector]] for Certbot.

**Checkpoint:** Domain pointed at redirector, DNS resolves correctly.

---

## • What's Happening During Cloud-Init

After `terraform apply` finishes, instances are launched but provisioning continues for ~5-10 minutes:

| Host | What's installing |
|------|-------------------|
| `mythic` | Docker, Mythic core, ~10 containers (Apollo + HTTP profile pre-installed) |
| `sliver` | Sliver C2 server binary, firewall, redstack C2 profile |
| `havoc` | Go toolchain, Havoc source, teamserver compile (this one takes the longest) |
| `guacamole` | PostgreSQL, Nginx, Docker containers, Guacamole connections |
| `windows` | Defender/Firewall disabled, RDP enabled, Chromium/VS Code/MobaXterm/7-Zip |
| `redirector` | Apache + mod_rewrite/proxy/ssl, redirect.rules, decoy page, self-signed cert |
| `kali` | User rename (`kali` → `admin`), MOTD banner, helper scripts (`install-kali-tools`, `kali-go-gui`) |

> [!TIP]
> Tail `/var/log/user-data.log` on any Linux host to watch provisioning live. Windows is opaque, wait 10-15 min and try the RDP connection.

---

## • Next: [[Verify|04-Verify]]

Confirm Guacamole is accessible, the Windows operator is reachable via RDP, and internal hostname resolution works across the lab.

---

## • See Also

- **[[Verify|04-Verify]]**, post-deploy checks before moving to C2 setup
- **[[Redirector|09-Redirector]]**, Certbot SSL cert + connectivity test (open mode)
- **[[External Targets|16-External-Targets]]**, OpenVPN routing setup (closed mode)
- **[[Troubleshooting|18-Troubleshooting]]**, when an instance doesn't come up cleanly
- **[[Cost Management|17-Cost-Management]]**, destroy vs stop tradeoffs after this session

---

← **Previous:** [[Prerequisites|02-Prerequisites]] | **Next:** [[Verify|04-Verify]] →
