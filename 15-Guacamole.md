<!-- markdownlint-disable -->

# 🚪 Guacamole

[[Home]] > Guacamole

> The lab's web-based remote access portal. Apache Guacamole runs in Docker on a dedicated EC2 host, exposes HTTPS publicly, and brokers SSH / RDP / VNC sessions to every other lab machine. **It is the only public SSH endpoint** in the deployment.

**On this page:** Considerations · Configuration · Initial Use · Connection Reference · Troubleshooting · See Also.

| At a glance |  |
|--|--|
| **Hostname** | `guac` |
| **Public URL** | `https://<guac-eip>/guacamole` |
| **UI login** | `guacadmin` / lab password (from `terraform output deployment_info`) |
| **Containers** | `guacamole/guacamole`, `guacamole/guacd`, `postgres:15` |
| **Pre-registered connections** | Windows (RDP), Mythic / Sliver / Havoc / Redirector / Kali / Guacamole (SSH), Havoc Desktop (VNC), optional Kali (XRDP) |
| **TLS** | Self-signed cert in front of Nginx, terminates HTTPS, proxies to Guacamole on `localhost:8080` |
| **Why a portal at all?** | Lets you reach the entire lab from any browser, no SSH client install, no key management on the operator's laptop |

---

<details open>
<summary>

## • Considerations

</summary>

### - Why Guacamole and not just SSH?

Three reasons:

1. **Single public ingress:** The redirector exposes only 80/443 (for C2 callbacks); the seven other lab hosts have no public IPs. Without Guacamole you'd need either: (a) a public SSH endpoint on every host (sprawl + risk), or (b) a separate bastion host (extra cost + complexity). Guacamole IS the bastion, plus it gives you RDP and VNC for free.
2. **No client install:** Web browser, that's it. Useful when working from a kiosk, a locked-down corporate laptop, an iPad, or any environment where you can't install a full SSH/RDP/VNC client stack.
3. **Centralized session recording (potential):** Guacamole supports session recording natively. Not enabled in redStack default but can be flipped on for training scenarios where you want to review what an operator did during a session.

### - Tradeoffs

- **Latency:** A web-based RDP session has more latency than a native RDP client because every keystroke and frame goes browser → HTTPS → guacd → RDP. Most operators don't notice for terminal work; you do notice for graphical work like the Havoc Katana client.
- **Single point of failure:** If `guac` is down, the entire lab is unreachable from the public internet. Mitigations: SSH directly via the AWS instance public IP (Guacamole has its own EIP and an SG rule for instructor SSH from `localPub_ip`), or rebuild via `terraform apply -replace`.
- **Public attack surface:** HTTPS to `guacadmin/lab_password` is exposed to the entire internet. The lab password is randomly generated per deploy (16 chars + special) but it's still a credential pair on the public internet. Mitigation: `localPub_ip` SG restriction is strongly recommended; consider not deploying to a public IP at all if your threat model warrants it.

### - Why Postgres backend?

Guacamole stores its connection database in Postgres (vs the alternative MySQL backend). Postgres handles the auto-creation of connections at deploy time well, and pgAdmin / `psql` are easier to debug than the MySQL alternative. Both work; Postgres was the redStack pick.

### - Sizing

Default `t3.small` (2 vCPU, 2 GB RAM) handles 1-2 concurrent operator sessions cleanly. Bump to `t3.medium` if multiple operators will be working simultaneously or if you start enabling session recording (which writes captures to disk under `/var/lib/guacamole/recordings/`).

</details>

---

<details open>
<summary>

## • Configuration

</summary>

### - What runs where

```
guac (Debian 12) [t3.small, EBS gp3 20 GB]
├── nginx                     :443 SSL termination, reverse-proxy to localhost:8080
├── docker
│   ├── guacamole/guacamole   :8080 (web UI + REST API)
│   ├── guacamole/guacd       :4822 (Guacamole daemon: SSH/RDP/VNC client implementation)
│   └── postgres:15           :5432 (connection database)
└── /etc/hosts                pre-populated with all lab hostnames
```

### - How connections get registered

Cloud-init runs `terraform/setup_scripts/guacamole_setup.sh`, which after Guacamole boots:

1. Logs in to the Guacamole REST API as `guacadmin` / default password
2. Changes the password to the lab password
3. Re-authenticates with the new password to get a fresh token
4. Issues `POST /api/session/data/postgresql/connections` for each host

This is why the connections appear automatically on first deploy. If you re-deploy, the database is destroyed and recreated, so connections are re-registered.

### - Self-signed TLS

The HTTPS cert at `/etc/nginx/ssl/` is a 4096-bit RSA cert with the public IP as the SAN. Browsers will show a "not secure" warning on first visit; accept it.

If you want a real Let's Encrypt cert on Guacamole (so the warning goes away):

1. Point a DNS A record at the Guacamole EIP.
2. SSH to `guac`, run `sudo certbot --nginx -d yourdomain.tld`.
3. Re-run on every deploy if you destroy/redeploy.

This isn't part of the default flow because Guacamole is operator-facing only and the warning click is one-time per session.

### - TLS termination model

```
Operator browser
   |
   v  HTTPS (self-signed, port 443)
nginx (on guac)
   |
   v  HTTP (port 8080, localhost)
guacamole/guacamole container
   |
   v  Guacamole protocol (port 4822, localhost)
guacd container
   |
   v  SSH/RDP/VNC to target (private IPs)
mythic / sliver / havoc / windows / kali / redirector
```

This model means the Guacamole web UI itself never sees raw operator credentials except at the initial login. Per-connection credentials (the lab password baked into each connection) are stored encrypted in Postgres.

</details>

---

<details open>
<summary>

## • Initial Use

</summary>

After [[Verify|04-Verify]] confirms portal access:

1. **Open the portal URL** from `terraform output deployment_info`.
2. **Login** as `guacadmin` / lab password.
3. **You see the connection list:** Click any pre-registered entry to open it in a new browser tab.

Recommended first session: click **Windows (RDP)**, wait ~10-30 seconds for the desktop to load, confirm the operator workstation is reachable. Then back to the portal and click **Mythic (SSH)** to land in a shell.

> **[IMAGE PLACEHOLDER]:** Screenshot of the Guacamole portal home page after login showing all pre-registered connections in a clean list. Useful "what your portal looks like after a clean deploy" reference.

### - Useful keyboard shortcuts inside a session

| Shortcut | What |
|----------|------|
| `Ctrl+Alt+Shift` | Open the Guacamole sidebar (Devices, clipboard, on-screen keyboard) |
| `Ctrl+Alt+End` | Send `Ctrl+Alt+Del` to a Windows RDP session |
| `Shift+Insert` | Paste from system clipboard into a session (after enabling clipboard sync in sidebar) |

### - Clipboard sync

By default, the host's clipboard and the session's clipboard are isolated. To enable sync:

1. Open the sidebar (`Ctrl+Alt+Shift`).
2. Click **Clipboard**.
3. Paste your content into the box and hit Send. The other direction works automatically once the panel is opened.

### - File transfer (Windows RDP only)

Open the sidebar, click **Devices**. You'll see a virtual "GuacShare" drive that maps to the **GuacShare** folder visible in the Windows operator's File Explorer. Drag files onto the sidebar to upload to the Windows host; click any file in the sidebar to download to your laptop.

</details>

---

<details open>
<summary>

## • Connection Reference

</summary>

What each pre-registered connection does and when to use it.

| Connection | Protocol | Use for | Auth |
|------------|----------|---------|------|
| **Windows (RDP)** | RDP | Driving the Windows operator workstation: Mythic UI, agent execution, payload work | Auto (Administrator + AWS-decrypted password) |
| **Mythic (SSH)** | SSH | Shell on Mythic host: `mythic-cli` operations, Docker container management | `admin` + lab password |
| **Sliver (SSH)** | SSH | Shell on Sliver host: launch `sliver-client`, manage daemon | `admin` + lab password |
| **Havoc (SSH)** | SSH | Shell on Havoc host: build script, teamserver management, log review | `admin` + lab password |
| **Havoc Desktop (VNC)** | VNC | Run the Havoc Katana GUI client (must use this connection, not SSH, for the GUI) | Lab password |
| **Redirector (SSH)** | SSH | Shell on the redirector: certbot, Apache config, log review | `admin` + lab password |
| **Guacamole (SSH)** | SSH | Shell on the Guacamole host itself: container management, nginx config, debugging | `admin` + lab password |
| **Kali (SSH)** | SSH | Shell on Kali: AD tooling, port forwarding, install-kali-tools | `admin` + lab password |
| **Kali (XRDP)** | RDP | Kali XFCE desktop (only registered if `kali_deployment_mode = "gui"`) | `admin` + lab password |

</details>

---

<details open>
<summary>

## • Troubleshooting

</summary>

### - Portal returns 502 Bad Gateway

Nginx is up but can't reach the Guacamole container. Check Docker:

```bash
ssh admin@guac
docker ps
```

Expected: 3 containers (guacamole, guacd, postgres_guacamole) all `Up`. If any are restarting:

```bash
docker logs guacamole
docker logs guacd
docker logs postgres_guacamole
```

Most common cause is Postgres taking longer than expected to come up on first deploy. Wait 2-3 minutes and retry.

### - Can't log in as `guacadmin`

The default password is changed to the lab password during cloud-init. If cloud-init was interrupted, the password change may not have happened. Try `guacadmin/guacadmin` (the default).

If that works, you'll need to manually change the password:

1. Login as `guacadmin/guacadmin`.
2. **Settings** > **Users** > **guacadmin** > **Change password**. Set it to the lab password from `terraform output deployment_info`.

### - Connections list is empty

Cloud-init's connection-registration step failed. Verify by querying Postgres directly:

```bash
ssh admin@guac
docker exec -it postgres_guacamole psql -U guacamole_user -d guacamole_db \
  -c "SELECT connection_id, connection_name, protocol FROM guacamole_connection;"
```

If empty, see [[Troubleshooting|18-Troubleshooting]] > Guacamole Connections Not Auto-Created.

### - Specific connection fails: "connection refused"

Three checks in order:

1. **Is the target host up?** From `guac`: `ping mythic` (or whichever host).
2. **Is the target port listening?** From `guac`: `nc -zv mythic 22` (SSH), `nc -zv windows 3389` (RDP), `nc -zv havoc 5901` (VNC).
3. **Is the target service running?** SSH into the target and check with `systemctl status sshd` / `systemctl status xrdp` / etc.

### - RDP works but I can't see the GuacShare drive in Windows

The Windows host loads the drive lazily. Open **File Explorer** > **This PC** and wait 10-30 seconds. If it still doesn't appear, disconnect and reconnect the RDP session.

### - Havoc VNC connects but desktop is black

TigerVNC sometimes loses its X session if the Havoc host was restarted. SSH to havoc, restart the VNC server:

```bash
ssh admin@havoc
sudo systemctl restart havoc-vnc.service
```

Reconnect via Guacamole.

### - Latency feels really high

The Guacamole protocol is sensitive to network round-trip time. If your operator laptop is far from the AWS region (e.g. you're in EU, region is `us-east-1`), browser RDP will feel sluggish. Options:

1. Deploy to a closer region by setting `aws_region = "eu-west-1"` (or similar) in tfvars.
2. Use SSH directly from your laptop (`ssh -i rs-rsa-key.pem admin@guac`) for terminal work, reserve RDP for graphical needs.
3. Use a native RDP client to RDP directly to `windows` after SSH-tunneling port 3389 through `guac`. Faster but more setup.

### - Locked out / forgot the lab password

The lab password is stored in Terraform state and printed by `terraform output deployment_info`. Run that. If state is gone, your only path is `terraform destroy && terraform apply` to regenerate.

</details>

---

## • See Also

- **[[SSH Access|08-SSH-Access]]**, three ways to get a shell on internal hosts
- **[[Verify|04-Verify]]**, confirms portal access during initial deployment
- **[[Lab Architecture|05-Lab-Architecture]]**, where Guacamole sits in the topology
- **[[Troubleshooting|18-Troubleshooting]]**, broader lab troubleshooting reference
