# Troubleshooting

Reference for components misbehaving after deployment. Each section names a specific failure mode with symptoms, root cause, and fix. If you don't find your issue here, check `/var/log/user-data.log` on the affected instance — that captures the full provisioning output.

---

## Connectivity Checks

### C2 Server Isolation

All three C2 servers (Mythic, Sliver, Havoc) have no public IPs. All C2 traffic must flow through the Apache redirector. From the redirector:

```bash
ping -c 3 mythic
ping -c 3 sliver
ping -c 3 havoc
```

### Verify Agent Callbacks

| C2 | Where to look |
| -- | ------------- |
| Mythic | Active Callbacks page in the web UI |
| Sliver | `sessions` command in the Sliver console |
| Havoc | Active sessions in the Havoc client |

### Review Redirector Logs

```bash
sudo tail -20 /var/log/apache2/redirector-ssl-access.log
sudo tail -20 /var/log/apache2/redirector-access.log
```

URI prefixes identify which C2 is receiving traffic:

```
/cdn/media/stream/      = Mythic
/cloud/storage/objects/ = Sliver
/edge/cache/assets/     = Havoc
```

---

## Component Health Checks

### Mythic C2 Server

```bash
cd /opt/Mythic
sudo ./mythic-cli status
```

Expected: 8 core containers + `apollo` + `http`, all `running`. The localhost-binding warnings are expected and harmless.

Get admin password:

```bash
sudo cat /opt/Mythic/.env | grep MYTHIC_ADMIN_PASSWORD
```

Web UI from the Windows workstation: `https://mythic:7443`. Login `mythic_admin` / password from above.

### Guacamole Server

```bash
docker ps
```

Expected: 3 containers all up: `guacamole/guacamole`, `postgres:15`, `guacamole/guacd`.

### Apache Redirector

```bash
sudo /home/admin/test_redirector.sh
```

Checks Apache status, VirtualHost config, connectivity to all three C2 backends, and header/decoy page behavior.

Check `redirect.rules` is loaded:

```bash
grep -c 'RewriteCond' /etc/apache2/redirect.rules
```

Test security layers manually (must use a browser User-Agent — `curl` is blocked by `redirect.rules`):

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
HEADER_VALUE="<token from terraform output deployment_info>"
TARGET="yourdomain.tld"          # or <REDIR_PUBLIC_IP> for IP-only/closed environments

# Should return decoy page (no header)
curl -sk -A "$UA" https://$TARGET/

# Should return decoy page (wrong header)
curl -sk -A "$UA" -H "X-Request-ID: wrong-value" https://$TARGET/cdn/media/stream/test

# Should proxy to Mythic (connection refused if no listener, expected)
curl -sk -A "$UA" -H "X-Request-ID: $HEADER_VALUE" https://$TARGET/cdn/media/stream/test
```

> [!NOTE]
> AWS and Azure cloud IP blocks are **commented out by default** in `redirect.rules` because this lab runs in AWS. If you deploy outside cloud environments you can re-enable them by editing `/etc/apache2/redirect.rules` and uncommenting the relevant blocks, then `sudo systemctl reload apache2`.

### Sliver C2 Server

```bash
which sliver-server
```

If missing, see [Sliver not installed](#sliver-not-installed) below.

### Havoc C2 Server

```bash
sudo systemctl status havoc
```

If not running: `sudo systemctl start havoc`. If the binary is missing, see [Havoc build failed](#havoc-build-failed) below.

### SSH Connections via Guacamole

Each Guacamole SSH connection should connect without a password prompt and land at the correct hostname:

```
Mythic C2 Server (SSH)   > admin@mythic:~$
Guacamole Server (SSH)   > admin@guac:~$
Apache Redirector (SSH)  > admin@redirector:~$
Sliver C2 Server (SSH)   > admin@sliver:~$
Havoc C2 Server (SSH)    > admin@havoc:~$
Kali Operator (SSH)      > admin@kali:~$
```

**SSH security model:** All Linux servers allow password auth from within the C2 VPC (10.x.x.x / 172.16.x.x) but require SSH keys from public IPs. This lets Guacamole connect with passwords while keeping public SSH key-only.

> **[IMAGE PLACEHOLDER]** — Screenshot of Guacamole's connection list showing all expected entries (RDP, 6 SSH, 1 VNC, optional Kali XRDP). Useful as a "what your portal should look like after deploy" reference.

---

## redirect.rules Download Fails

**Symptoms:** Apache fails to start. `apache2ctl -S` shows:

```
Invalid command '404:', perhaps misspelled or defined by a module not included
```

**Root cause:** The redirector downloads `redirect.rules` from the public [redRules repo](https://github.com/BaddKharma/redRules) at boot. If the download failed (network issue, timeout), the file may be empty or contain an error response.

**Verify:**

```bash
head -3 /etc/apache2/redirect.rules
```

**Fix — re-download manually on the redirector:**

```bash
curl -sL "https://raw.githubusercontent.com/BaddKharma/redRules/main/redirect.rules" \
  -o /etc/apache2/redirect.rules
sudo apache2ctl configtest && sudo systemctl reload apache2
```

---

## Mythic nginx SSL Certificate Missing

**Symptoms:** `mythic_nginx` container keeps restarting. Logs show:

```
[emerg] cannot load certificate "/etc/ssl/private/mythic-cert.crt": No such file or directory
```

**Root cause:** Mythic's `mythic-cli start` generates SSL certificates, but earlier versions of the setup script ran it as the `admin` user, which cannot write to `/etc/ssl/private/`. Fixed in the current script.

**Fix — generate the cert manually:**

```bash
sudo openssl req -x509 -newkey rsa:4096 \
  -keyout /etc/ssl/private/mythic-cert.key \
  -out /etc/ssl/private/mythic-cert.crt \
  -days 365 -nodes -subj "/CN=mythic"

cd /opt/Mythic
sudo ./mythic-cli restart
```

Verify:

```bash
sudo ./mythic-cli status
# mythic_nginx should now show "running (healthy)"
```

---

## Guacamole Connections Not Auto-Created

**Symptoms:** Some or all of the connections don't appear in Guacamole UI after deployment.

**Verify:**

```bash
docker exec -it postgres_guacamole psql -U guacamole_user -d guacamole_db \
  -c "SELECT connection_id, connection_name, protocol FROM guacamole_connection;"
```

Expected: 1 RDP (Windows) + 5–6 SSH (Mythic / Guac / Redirector / Sliver / Havoc / Kali) + 1 VNC (Havoc desktop) + optional XRDP (Kali GUI mode).

If missing, create them manually via the Guacamole UI under **Settings > Connections > New Connection**. Use the hostnames (`mythic`, `sliver`, etc. — they resolve via the Guacamole instance's `/etc/hosts`), port 22, username `admin`, and the lab password from `terraform output deployment_info`.

---

## Mythic Not Starting

**Symptoms:** `mythic-cli status` shows containers not running.

```bash
cd /opt/Mythic
sudo ./mythic-cli logs        # check for errors
sudo ./mythic-cli restart
```

Common issues:

- Docker still pulling images (wait 5 min)
- Port conflicts (check: `sudo netstat -tlnp`)
- Memory issues (upgrade to t3.large)
- Missing SSL cert — see [Mythic nginx SSL Certificate Missing](#mythic-nginx-ssl-certificate-missing)

---

## Sliver Not Installed

**Symptoms:** `sliver-server` command not found.

```bash
sudo cat /var/log/user-data.log         # check what failed during user-data
curl https://sliver.sh/install | sudo bash  # re-run the installer
```

---

## Havoc Build Failed

**Symptoms:** Havoc teamserver binary not found or service fails to start.

```bash
sudo cat /var/log/user-data.log        # check user-data log
/usr/local/go/bin/go version           # confirm Go is installed

# Rebuild manually
cd /opt/Havoc/teamserver
sudo -E /usr/local/go/bin/go build -o teamserver .

# Start manually to surface errors
./teamserver server --profile /opt/Havoc/profiles/default.yaotl
```

---

## Guacamole RDP Fails

**Symptoms:** Can't connect to Windows via Guacamole.

```bash
docker logs guacamole              # check Guacamole web container logs
nc -zv win-operator 3389           # test RDP connectivity from Guacamole host
```

Common issues:

- Windows still booting/initializing (wait up to 15 min)
- Security group misconfiguration
- Guacamole did not auto-configure the connection — see [Guacamole Connections Not Auto-Created](#guacamole-connections-not-auto-created)

---

## Agent Won't Callback

**Symptoms:** Agent executes but no callback in Mythic / Sliver / Havoc.

Checklist:

- [ ] Listener is running on the C2 server
- [ ] Callback Host and Port match the redirector's domain/IP and port 443
- [ ] Agent sends the correct `X-Request-ID` header with the auto-generated token
- [ ] Agent URI uses the correct prefix (`/cdn/media/stream/`, `/cloud/storage/objects/`, or `/edge/cache/assets/`)
- [ ] Redirector Apache is running with all VirtualHosts enabled
- [ ] Redirector can reach the C2 server's private IP (`ping mythic`)
- [ ] Agent user-agent isn't blocked by `redirect.rules` (no scanner/AV strings)

Debug on the redirector:

```bash
sudo apache2ctl -S
systemctl status apache2

# Logs (differentiate by URI prefix)
sudo tail -100 /var/log/apache2/redirector-ssl-access.log
sudo tail -100 /var/log/apache2/redirector-ssl-error.log

# Pre-installed end-to-end test
sudo /home/admin/test_redirector.sh
```

---

## Terraform Errors

### `OptInRequired` on first apply

**Cause:** AWS Marketplace EULA for the Kali Linux AMI hasn't been accepted on this account.

**Fix:** Visit <https://aws.amazon.com/marketplace/pp/prodview-fznsw3f7mq7to>, click **Continue to Subscribe**, then **Accept Terms**. Re-run `terraform apply` — no state cleanup needed. See README Step 0.5.

### `InvalidKeyPair.NotFound`

```bash
# List available keys
aws ec2 describe-key-pairs --query 'KeyPairs[].KeyName'
# Update terraform.tfvars with correct name
```

### `VPCLimitExceeded`

AWS accounts have a default limit of 5 VPCs per region. redStack creates 2 (team server + redirector), so you need at least 2 free slots.

If at the limit, either delete unused VPCs or switch to the existing default VPC: in `terraform.tfvars`, set `use_default_vpc = true`.

---

## Kali-Specific Issues

These are mirrored on the [[Kali-Operator]] page where they sit alongside the workflow context. Quick reference:

- `install-kali-tools` reports failed packages — re-run after a few hours; rolling-release flux usually clears
- MOTD banner shows wrong mode after running `kali-go-gui` — edit `/etc/update-motd.d/99-kali-mode`
- Can't SSH as `kali` — expected; the AMI's default user is renamed to `admin` during user-data
- XRDP "connection refused" after `kali-go-gui` — `sudo systemctl restart xrdp` and check `/var/log/xrdp.log`
- `ssh -R` fails to bind — use the explicit bind syntax `ssh -R '*:port:host:port'` because `GatewayPorts clientspecified` is set on the redirector

See [[Kali-Operator]] for full detail on each.

---

## See Also

- [[Apache-Redirector]] — security layers, log review
- [[Mythic-C2]], [[Sliver-C2]], [[Havoc-C2]] — per-C2 setup walkthroughs
- [[External-Targets]] — HTB / VL / PG OpenVPN routing setup
