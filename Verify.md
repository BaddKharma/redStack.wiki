<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# ✅ Verify

> Three quick checks after `terraform apply` finishes: Guacamole portal reachable, Windows operator reachable via RDP, internal hostname resolution working. Total time: ~5 minutes.

| At a glance |  |
|--|--|
| **Pre-req** | [[Deploy]] complete + cloud-init finished (~5-10 min after `apply`) |
| **What you confirm** | Portal access · Windows desktop · cross-host DNS |
| **What this doesn't cover** | C2 listeners (those come later in [[Mythic-C2]] / [[Sliver-C2]] / [[Havoc-C2]]) |

All credentials and IPs come from:

```bash
terraform output deployment_info
```

> [!TIP]
> Hostnames (`mythic`, `sliver`, `havoc`, `guac`, `redirector`, `win-operator`, `kali`) are pre-configured in `/etc/hosts` on every Linux machine and `C:\Windows\System32\drivers\etc\hosts` on Windows. Use hostnames instead of IPs from anywhere inside the lab.

---

## Step 1: Access the Guacamole Portal

```
https://<GUAC_PUBLIC_IP>/guacamole
```

- **Username:** `guacadmin`
- **Password:** from `terraform output deployment_info`

> [!NOTE]
> Your browser will warn about a self-signed certificate. This is expected — the Guacamole portal runs over HTTPS with a self-signed cert. Accept and proceed. The certificate is only used to encrypt the operator session; it is not part of the C2 traffic path.

After login you should see the pre-configured connections:

```
Windows Operator Workstation  (RDP) - auto-connects with Administrator credentials
Mythic C2 Server              (SSH)
Guacamole Server              (SSH)
Apache Redirector             (SSH)
Sliver C2 Server              (SSH)
Havoc C2 Server               (SSH)
Havoc C2 Desktop              (VNC) - XFCE4 desktop with Havoc GUI client
Kali Operator                 (SSH)
Kali Operator                 (XRDP) - only when kali_deployment_mode = "gui"
```

All SSH connections use password auth (no key prompt) pre-configured with the auto-generated lab password.

> **[IMAGE PLACEHOLDER]** — Screenshot of the Guacamole portal home page after login, showing the connection list with all entries above visible. Caption: "What your portal looks like after a clean deploy."

**Checkpoint:** Guacamole accessible, all connections visible.

---

## Step 2: Access the Windows Operator

In Guacamole, click **Windows Operator Workstation**. RDP connects automatically — wait 10-30 seconds for the desktop to load.

Verify the pre-installed tools are present:

- Chromium
- VS Code
- MobaXterm (with the **redStack Lab** session folder)
- 7-Zip

> [!TIP]
> Open MobaXterm. The **redStack Lab** folder has pre-configured SSH sessions for all Linux lab machines. Each one connects without a password prompt because the lab password is baked into the bookmark.

> **[IMAGE PLACEHOLDER]** — Screenshot of the Windows operator desktop with MobaXterm open, showing the redStack Lab session folder expanded and listing all six bookmarks (Mythic / Sliver / Havoc / Redirector / Guacamole / Kali).

**If the connection fails:** wait 5 more minutes. Windows is the slowest component to initialize and the AWS-decrypted Administrator password isn't applied until late in cloud-init.

**Checkpoint:** Windows desktop accessible, tools present, MobaXterm sessions visible.

---

## Step 3: Verify Internal Connectivity

From the Windows workstation, open PowerShell and ping each lab machine to confirm hostname resolution and network connectivity:

```powershell
ping mythic
ping sliver
ping havoc
ping redirector
ping guac
ping kali
```

Expected: all hostnames resolve and respond.

> [!IMPORTANT]
> If any host fails to ping, see **[[Troubleshooting]] > Connectivity Checks** before proceeding. The C2 setup walkthroughs assume cross-host DNS is working.

**Checkpoint:** All lab machines reachable by hostname from Windows.

---

## Optional: Quick Sanity Check on Each C2 Host

Before diving into C2 setup, you can confirm each backend is healthy. These commands run on each Linux host, accessed via Guacamole SSH connections:

| Host | Command | Expected |
|------|---------|----------|
| `mythic` | `cd /opt/Mythic && sudo ./mythic-cli status` | 8+ containers running, including `apollo` and `http` |
| `sliver` | `which sliver-server && systemctl status sliver` | Binary in PATH, service active |
| `havoc` | `ls /opt/Havoc/teamserver/teamserver` | File missing on first deploy — see [[Havoc-C2]] |
| `redirector` | `sudo /home/admin/test_redirector.sh` | Apache active, modules loaded, decoy page working |
| `kali` | MOTD banner shown on login? | Mode line, `install-kali-tools` and `kali-go-gui` hints |

If anything looks off, [[Troubleshooting]] has the recipes for common failure modes.

---

## What's Next

| Goal | Page |
|------|------|
| Get TLS certificate (open mode) and confirm redirector is healthy | **[[Apache-Redirector]]** |
| Land first beacon — Mythic | **[[Mythic-C2]]** |
| Land first beacon — Sliver | **[[Sliver-C2]]** |
| Land first beacon — Havoc | **[[Havoc-C2]]** (first deploy: build Havoc first, ~20 min) |
| Set up Kali for AD work | **[[Kali-Operator]]** |
| Connect to HTB / VL / PG | **[[External-Targets]]** |
| Tear down | `terraform destroy` (see **[[Cost-Management]]**) |
