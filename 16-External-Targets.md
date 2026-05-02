<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🌐 External Target Environments (HTB / VL / PG)

[[Home]] > External Targets

> Route traffic from the internal lab (Windows operator, Kali, C2 servers) to external CTF / training platforms, HackTheBox, VulnLab, Proving Grounds Pro Labs, through the redirector's OpenVPN tunnel.

> [!NOTE]
> **Closed-environment only.** The default redStack uses a public domain, trusted TLS, and htaccess scanner filtering. Only follow this page when connecting to an isolated platform via OpenVPN where targets cannot reach the public internet.

| At a glance |  |
|--|--|
| **tfvar to enable** | `enable_external_vpn = true` |
| **Recommended companion** | `enable_redirector_htaccess_filtering = false` |
| **Default routed CIDRs** | `10.10.0.0/16`, `10.13.0.0/16`, `10.129.0.0/16` |
| **Setup time** | Fully automatic at boot. ~5 min after `apply`. |
| **Manual step per session** | drop `.ovpn` file in `~/vpn/` on redirector, `sudo systemctl start ext-vpn` |

---

## • How It Works

```text
+----------------------------------------------------------------+
|         TeamServer VPC (10.50.0.0/16)                          |
|                                                                |
|   mythic / sliver / havoc / windows / kali                     |
|       (clients sending traffic to ExtVPN target IPs)           |
|                          |                                     |
|                          |  ExtVPN-bound traffic               |
|                          |  10.10/13/129.0.0/16                |
|                          v                                     |
|   guacamole                                                    |
|   10.50.x.x                                                    |
|   wg0: 10.100.0.2/30                                           |
|   (1) VPC route -> guacamole ENI                               |
|   (2) MASQUERADE on wg0                                        |
+--------------------------+-------------------------------------+
                           |
                           |  (3) WireGuard UDP :51820
                           |       over VPC peering
                           v
+--------------------------+-------------------------------------+
|         Redirector VPC (10.60.0.0/16)                          |
|                                                                |
|   redirector                                                   |
|   10.60.x.x  +  Elastic IP                                     |
|   wg0: 10.100.0.1/30                                           |
|   (3) decapsulate WG -> forward to tun0                        |
|   (4) MASQUERADE on tun0                                       |
+--------------------------+-------------------------------------+
                           |
                           |  (5) OpenVPN UDP from Elastic IP
                           v
                  HTB / VL / PG VPN Server
                           |
                           v
                  Target Networks:
                    10.10.0.0/16
                    10.13.0.0/16
                    10.129.0.0/16
```

**Double NAT path:** teamserver source IP → `10.100.0.2` (guacamole MASQUERADE on wg0) → tun0 IP (redirector MASQUERADE on tun0). The ExtVPN target replies to tun0 IP; conntrack reverses both NATs on the way back.

### - Why WireGuard?

AWS VPC peering only delivers packets whose destination falls inside one of the two peered VPC CIDR blocks. Routing ExtVPN target traffic (e.g. `10.13.38.33`) directly via peering causes silent drops at the AWS fabric. Route tables, security groups, and `source_dest_check=false` make no difference.

WireGuard solves this with a Layer 3 encrypted tunnel between Guacamole (in the team server VPC) and the redirector (in the redirector VPC). Guacamole receives ExtVPN-bound packets via normal same-VPC routing, encapsulates them in WireGuard UDP frames, and ships them to the redirector over VPC peering. Because the WireGuard frames are addressed to the redirector's VPC IP (`10.60.x.x`), they pass peering cleanly. The ExtVPN target IP rides inside the encrypted payload.

WireGuard configuration is fully automatic, Guacamole generates both keypairs at boot, writes its own config, and SSHes into the redirector to push the server config and start the service. No pre-deployment key generation required.

---

## • Step 1: Configure tfvars

Edit `terraform.tfvars`:

```hcl
enable_external_vpn                  = true   # installs OpenVPN + WireGuard, enables routing
enable_redirector_htaccess_filtering = false  # disables scanner/AV blocking (not needed in lab)
```

This installs OpenVPN client + the `ext-vpn` systemd service on the redirector, installs WireGuard on both endpoints, enables IP forwarding, disables AWS `source_dest_check` on both ENIs (required for forwarding), and routes the configured ExtVPN target CIDRs in the team server VPC to Guacamole's ENI.

**Custom target CIDRs (optional):**

The default covers HTB Pro Lab tunnel networks. Adjust if your platform uses different subnets:

```hcl
external_vpn_cidrs = ["10.10.0.0/16", "10.13.0.0/16", "10.129.0.0/16"]
```

> [!NOTE]
> If you already deployed without `enable_external_vpn = true`, a full `terraform destroy` followed by a fresh `terraform apply` is required. The WireGuard setup runs as part of cloud-init at first boot. It cannot be retrofitted onto a running instance via re-apply.

---

## • Step 2: Deploy and Obtain Your .ovpn File

1. Deploy with `terraform apply`.
2. Wait for cloud-init on all instances (~5 minutes). Guacamole automatically configures the WireGuard tunnel during this window.
3. Download your `.ovpn` file from your platform (HTB, VulnLab, Proving Grounds, TryHackMe, etc.).

---

## • Step 3: Get the .ovpn File to the Redirector

Drop any `.ovpn` file into `~/vpn/` on the redirector. The service picks up whichever file is there.

**Option A, Guacamole sidebar upload (browser only):**

1. In Guacamole, open the **Redirector (SSH)** connection.
2. Press `Ctrl+Alt+Shift` to open the sidebar.
3. Click **Devices** > upload your `.ovpn` file (it lands in `~`).
4. Move it: `mv ~/*.ovpn ~/vpn/`.

**Option B, SCP from windows:**

```bash
scp lab.ovpn admin@<REDIR_PRIVATE_IP>:~/vpn/
```

> [!TIP]
> MobaXterm has a built-in SFTP browser. Open a session to the redirector's private IP, navigate to `~/vpn/`, and drop the file.

---

## • Step 4: Start the Tunnel

SSH to the redirector from windows:

```bash
ssh admin@<REDIR_PRIVATE_IP>
```

Start the VPN service:

```bash
sudo systemctl start ext-vpn
```

The `ext-vpn` service runs OpenVPN under systemd. No screen or tmux needed. Persists as long as the redirector instance is running, stops cleanly with `systemctl stop`.

Stop:

```bash
sudo systemctl stop ext-vpn
```

Status and logs:

```bash
sudo systemctl status ext-vpn
journalctl -u ext-vpn -f
```

The service uses `--pull-filter ignore "redirect-gateway"` (critical: prevents the VPN from hijacking the redirector's default route, which would break VPC peering and C2 proxy connectivity). iptables MASQUERADE rules apply automatically when `tun0` comes up and are removed when it goes down.

> [!NOTE]
> The `ext-vpn` service fails to start if no `.ovpn` file exists in `~/vpn/`. If multiple files are present, it picks the first one alphabetically.

> **[GIF PLACEHOLDER]:** Terminal recording of `sudo systemctl start ext-vpn`, then `journalctl -u ext-vpn -f` showing the OpenVPN handshake and final "Initialization Sequence Completed" line. ~20 seconds.

---

## • Step 5: Get the tun0 IP for C2 Callbacks

The OpenVPN server assigns a dynamic IP to `tun0` at connect time. In a closed environment where target machines can only reach IPs on the VPN network (not the public internet), this `tun0` IP is what you use as the C2 callback address.

```bash
ip -4 addr show tun0 | grep -oP '(?<=inet\s)\d+(\.\d+)+'
```

> [!NOTE]
> This IP is only known after the VPN connects. Generate your C2 agents **after** running `sudo systemctl start ext-vpn`. The IP changes each reconnect.

**Use HTTP (port 80) for VPN-based callbacks.** The self-signed certificate on the redirector only has the public Elastic IP as a SAN, not the `tun0` IP. HTTP avoids cert issues; traffic between target and redirector travels inside the encrypted OpenVPN tunnel anyway.

| Framework | Callback address |
| --------- | ---------------- |
| Mythic | `callback_host = "http://<tun0-ip>"`, `callback_port = 80` |
| Sliver | `--http http://<tun0-ip>/cloud/storage/objects/` |
| Havoc | Hosts: `<tun0-ip>`, PortConn: `80` |

URI prefix and `X-Request-ID` header remain the same.

<details>
<summary>Why Apache works on tun0 without a reload</summary>

Apache listens on `0.0.0.0:80` and `0.0.0.0:443` across all interfaces. The VirtualHost configs use `<VirtualHost *:80>` and `<VirtualHost *:443>`, and UFW allows 80/443 on all interfaces. When `tun0` comes up, Apache automatically handles traffic arriving on that IP with no reload or restart. Header validation and URI routing apply to all requests regardless of arrival interface.

If the target has outbound internet access (most HTB standalone boxes and many Pro Lab machines do), use the public Elastic IP with HTTPS instead. The `tun0` IP is only needed when targets are fully isolated to the VPN network.

</details>

---

## • Step 6: Verify Connectivity from Internal Machines

From the Windows workstation:

```powershell
ping 10.10.10.2
nmap -sC -sV 10.10.10.2
```

From any C2 server or Kali (via Guacamole SSH):

```bash
ping 10.10.10.2
```

> **[IMAGE PLACEHOLDER]:** Screenshot of a successful `ping` to an HTB target IP from the Windows operator workstation, demonstrating the routing path is live. Useful end-to-end validation image.

---

## • Step 7: Stop the VPN

```bash
sudo systemctl stop ext-vpn
```

Stops OpenVPN and removes the `tun0` MASQUERADE rules. The `.ovpn` file is preserved in `~/vpn/` so you can restart without re-uploading.

---

## • Important Notes

- **Only the configured CIDRs are routed:** Traffic to other destinations is unaffected. Add CIDRs to `external_vpn_cidrs` in tfvars if your platform uses different subnets.
- **The `.ovpn` file persists across reboots:** The tunnel itself doesn't auto-start. Run `sudo systemctl start ext-vpn` after a reboot. WireGuard (`wg-quick@wg0`) is enabled at boot on both instances and comes up automatically.
- **All internal machines can reach ExtVPN targets:** Routing is configured at the VPC level, Windows, all C2 servers, Kali, and Guacamole can all reach targets through the tunnel.
- **tun0 IP is dynamic:** It changes with each VPN reconnect. Agents baked with a stale `tun0` IP stop working after reconnect. Check after each reconnect and regenerate if the IP changed.
- **Callback address choice:** Targets with internet access: use the public Elastic IP (stable, no regeneration). Targets isolated to the VPN: use the `tun0` IP with HTTP.

---

## • Kali + ExtVPN Mode

Kali sits in the same Teamserver VPC, so it inherits the routing. To use Kali for AD enumeration / attack against an ExtVPN target:

1. Bring up the VPN as above.
2. From Kali (via Guacamole SSH): `ip route` should show the configured ExtVPN CIDRs routing through the Guacamole ENI.
3. Tools that hit those targets just work: `nmap -p- 10.13.x.x`, `netexec smb 10.10.x.x`, etc.

For Meterpreter / msf callbacks back into the lab in this mode, see [[Kali|14-Kali]] > Port Forwarding for Callbacks. The `ssh -R '*:port:host:port'` pattern publishes a listener on the redirector's `tun0` interface so external targets can reach a handler running on Kali.

---

## • See Also

- [[Redirector|09-Redirector]], redirector config and security layers
- [[Kali|14-Kali]], port forwarding workflows when callbacks come back through tun0
- [[Troubleshooting|18-Troubleshooting]], VPN-related diagnostics
