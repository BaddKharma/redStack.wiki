<!-- markdownlint-disable MD041 MD060 -->

# 🛡️ Apache Redirector

> The public face of the lab. Apache with mod_proxy/mod_rewrite/mod_ssl serves a CloudEdge CDN decoy page when traffic fails ingress criteria, and proxies legitimate C2 traffic to Mythic / Sliver / Havoc based on URI prefix and a custom HTTP header.

**On this page:** SSL certificate provisioning · three-layer security model (redirect.rules + header + URI prefix) · log review.

---

## How a Request Flows Through

Every request that hits the redirector goes through three sequential checks before traffic is proxied to a backend. If any check fails, the request gets dropped or redirected to the decoy.

```mermaid
flowchart TD
    A[Internet request<br/>https://redirector] --> B{Layer 1<br/>redirect.rules<br/>scanner / AV / TOR check}
    B -->|matches blocklist| C[❌ 403 Forbidden]
    B -->|passes| D{Layer 2<br/>X-Request-ID header<br/>matches token?}
    D -->|missing / wrong| E[🪧 CloudEdge CDN<br/>decoy page]
    D -->|valid| F{Layer 3<br/>URI prefix routing}
    F -->|/cdn/media/stream/| G[✅ Mythic backend<br/>prefix stripped]
    F -->|/cloud/storage/objects/| H[✅ Sliver backend<br/>prefix stripped]
    F -->|/edge/cache/assets/| I[✅ Havoc backend<br/>full path preserved]
    F -->|no match| E

    style C fill:#5a1a1a,stroke:#ff6b6b
    style E fill:#3a3a1a,stroke:#ffd93d
    style G fill:#1a4a1a,stroke:#6bcf6b
    style H fill:#1a4a1a,stroke:#6bcf6b
    style I fill:#1a4a1a,stroke:#6bcf6b
```

---

## Step 1: Obtain SSL Certificate

> [!NOTE]
> **Closed environment (no DNS):** Skip this step. A self-signed certificate with the redirector's public IP as the Subject Alternative Name was generated automatically at deploy time. Agents and test commands work over both HTTP and HTTPS using the IP directly. Skip to [Step 2: Run the Connectivity Test](#step-2-run-the-connectivity-test).

Once DNS has propagated, SSH to the redirector and run Certbot.

> [!NOTE]
> The redirector's public Elastic IP exposes only ports 80 and 443. Port 22 is closed on the public face to keep the public attack surface limited to legitimate C2 callback traffic. SSH access is internal only, via Guacamole or a jump through Guacamole.

**Three ways to get a shell on the redirector (pick one):**

| Method | How |
| ------ | --- |
| Via Guacamole (recommended) | Click **Apache Redirector (SSH)** in the Guacamole portal |
| From Windows workstation | Open MobaXterm > **redStack Lab** > **Apache Redirector (SSH)** |
| From your host workstation | `ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@redirector` |

Then run Certbot:

```bash
sudo certbot --apache -d yourdomain.tld
```

Certbot prompts for an email address, ToS acceptance, and EFF mailing-list opt-in. After the certificate is issued, Certbot updates the Apache HTTPS VirtualHost config and configures auto-renewal. Total time: ~30 seconds.

> **[GIF PLACEHOLDER]** — Terminal recording of `sudo certbot --apache -d <domain>` from the prompts through the "Successfully deployed certificate" output line. ~30 seconds, demonstrates the typical Certbot interaction.

**Checkpoint:** SSL certificate issued, HTTPS active on redirector.

---

## Step 2: Run the Connectivity Test

A pre-installed script checks the full redirector stack in one command:

```bash
sudo /home/admin/test_redirector.sh
```

Key sections of expected output:

```
[*] Apache status:
● apache2.service - active (running) ...

[*] Active VirtualHosts:
*:80    yourdomain.tld (.../redirector-http.conf:1)
*:443   yourdomain.tld (.../redirector-https.conf:1)

[*] Testing direct backend connectivity:
  Mythic: OK
  Sliver: FAILED
  Havoc:  FAILED

[*] Testing decoy page (no header - should get CloudEdge CDN page):
<!DOCTYPE html>
<html lang="en">
...

[*] Testing C2 routing WITH correct header:
< HTTP/1.1 404 Not Found

[*] Testing C2 routing WITHOUT header (should get decoy):
< HTTP/1.1 200 OK
```

> [!NOTE]
> **Sliver and Havoc show FAILED.** Expected. Their listeners are not started until you complete the per-C2 setup (see [[Sliver-C2]] and [[Havoc-C2]]). Mythic shows OK because its HTTP port is reachable before any listener is configured.
>
> **C2 routing WITH header returns 404.** The request was proxied to Mythic (header check passed) but Mythic has no listener running yet, so it returns 404. Correct.
>
> **C2 routing WITHOUT header returns 200.** The decoy CloudEdge page is served as expected.

**Checkpoint:** Apache active, required modules loaded, VirtualHosts on 80/443, decoy page and header validation working.

> **[IMAGE PLACEHOLDER]** — Browser screenshot of the CloudEdge CDN decoy page served at `https://<redirector-domain>/` (no header, any URI). Shows what an unauthorized visitor / casual scanner sees.

---

## Step 3: Review Configuration

```bash
# View Active VirtualHosts
sudo apache2ctl -S

# HTTP config (all C2 routes in one file)
sudo cat /etc/apache2/sites-available/redirector-http.conf

# HTTPS config
sudo cat /etc/apache2/sites-available/redirector-https.conf
```

Each VirtualHost uses three security layers before proxying traffic.

---

## Step 4: Security Layer Details

### Layer 1: redirect.rules (Automated Scanner Blocking)

The file `/etc/apache2/redirect.rules` is downloaded at boot from the public [redRules GitHub repo](https://github.com/BaddKharma/redRules), which maintains an adapted version of [curi0usJack's redirect rules](https://gist.github.com/curi0usJack/971385e8334e189d93a6cb4671238b10):

- All `302` redirects replaced with `403 Forbidden` responses.
- Setup directives stripped (`Define REDIR_TARGET`, `RewriteEngine On`, `RewriteOptions Inherit`).
- AWS / Azure / cloud IP blocks **commented out** (would block our own AWS-hosted C2 callbacks).
- Included in both HTTP and HTTPS VirtualHosts via `Include /etc/apache2/redirect.rules`.

```bash
# Check installed rules
grep -c 'RewriteCond' /etc/apache2/redirect.rules
```

To update redirect.rules manually:

```bash
curl -sL "https://raw.githubusercontent.com/BaddKharma/redRules/main/redirect.rules" \
  -o /etc/apache2/redirect.rules
sudo systemctl reload apache2
```

### Layer 2: Header Validation

Requests must include the correct `X-Request-ID` header. Without it, Apache serves the CloudEdge CDN decoy page instead of proxying to C2 backends.

Get the required header value from your local machine:

```bash
terraform output deployment_info
# Look for: C2 Header: X-Request-ID: <token>
```

### Layer 3: URI Prefix Routing

| URI Prefix | Backend | Forwarded as |
| ---------- | ------- | ------------ |
| `/cdn/media/stream/` | Mythic | Prefix stripped > Mythic receives `/callback` |
| `/cloud/storage/objects/` | Sliver | Prefix stripped > Sliver receives `/session` |
| `/edge/cache/assets/` | Havoc | Full path preserved > Havoc receives `/edge/cache/assets/update` |

Mythic and Sliver have the URI prefix stripped before forwarding. Havoc receives the full path including the prefix because Havoc's listener validates URIs against the same paths embedded in the demon.

**Checkpoint:** Understand header validation, URI routing, and scanner blocking.

---

## Step 5: Review Logs

All C2 traffic is logged to separate access/error log files:

```bash
# HTTP access / error logs
sudo tail -50 /var/log/apache2/redirector-access.log
sudo tail -50 /var/log/apache2/redirector-error.log

# HTTPS access / error logs
sudo tail -50 /var/log/apache2/redirector-ssl-access.log
sudo tail -50 /var/log/apache2/redirector-ssl-error.log
```

When debugging callbacks: an entry in the access log with HTTP 200 means the request reached the backend. HTTP 403 from Apache means redirect.rules matched (probably a scanner). HTTP 200 with the CloudEdge decoy body means the header check failed.

**Checkpoint:** Redirector logging understood.

---

## See Also

- [[Mythic-C2]], [[Sliver-C2]], [[Havoc-C2]] — backend listener setup
- [[Kali-Operator]] — SSH port forwarding through the redirector for non-HTTP callbacks
- [[External-Targets]] — adding HTB / VL / PG OpenVPN routing
- [[Troubleshooting]] — when the connectivity test fails
