<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🔑 SSH Access

[[Home]] > SSH Access

> The lab uses two-mode SSH: keys from public sources, password from internal CIDRs. This page covers all three operator entry points and the jump pattern for hopping to internal hosts.

| At a glance |  |
|--|--|
| **Public SSH endpoint** | `guac` only (port 22 on Guacamole's Elastic IP) |
| **Internal-only hosts** | `mythic` · `sliver` · `havoc` · `redirector` · `kali` · `windows` |
| **SSH user** | `admin` on every Linux host (renamed from `kali` on the Kali AMI) |
| **Auth model** | RSA key from public sources · password from `10.0.0.0/8` and `172.16.0.0/12` |

> [!IMPORTANT]
> The redirector's Elastic IP exposes ports 80 and 443 only. Port 22 is closed on the public face. SSH to the redirector goes through Guacamole, not directly.

---

## • The Two-Mode SSH Model

Two facts make the access pattern simple:

1. The same `rs-rsa-key.pem` (the AWS key pair you created in [[Prerequisites|02-Prerequisites]]) is authorized on every Linux instance.
2. sshd on each Linux host has `PasswordAuthentication no` for public sources, but flips to `yes` for source addresses inside `172.16.0.0/12` or `10.0.0.0/8` (the lab's private space).

So:

- **From your host workstation** (a public source), use the key.
- **From a shell already inside the lab** (a private source), the auto-generated lab password works too.

Practically, this means:

- `ssh -i rs-rsa-key.pem admin@<GUAC_PUBLIC_IP>`, works (key auth from public)
- `admin@guac:~$ ssh admin@mythic`, works (password auth from inside the lab)
- `ssh admin@<MYTHIC_PUBLIC_IP>`, fails because Mythic has no public IP at all

---

## • Three Ways to Get a Shell

### - 1. Guacamole Web Portal (easiest)

Open `https://<GUAC_PUBLIC_IP>/guacamole`, log in as `guacadmin`, click any of the pre-configured SSH connections:

- Mythic (SSH)
- Sliver (SSH)
- Havoc (SSH)
- Redirector (SSH)
- Guacamole (SSH)
- Kali (SSH)

No manual auth, Guacamole has the lab password baked into the connection profiles.

### - 2. SSH Directly to Guacamole (the bastion)

```bash
ssh -i rs-rsa-key.pem admin@<GUAC_PUBLIC_IP>
```

You land at `admin@guac:~$`. From here you can hop to any internal host by hostname (see below).

### - 3. Jump From Your Host to Any Internal Box (single command)

```bash
ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@redirector
ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@mythic
ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@sliver
ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@havoc
ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@kali
```

The same `-i` key satisfies both hops because it is authorized on every box. No password prompts.

The hostname (`mythic`, `sliver`, etc.) is resolved on `guac` via `/etc/hosts`. From your host workstation the hostname is meaningless, the `-J` jump uses your local DNS for the first hop, then resolves the second hop on guac.

---

## • From Inside the Lab

From a shell already on `guac` (or any other lab Linux host), hostnames resolve directly:

```bash
admin@guac:~$ ssh admin@redirector    # password auth works (private source)
admin@guac:~$ ssh admin@mythic
admin@guac:~$ ssh admin@sliver
admin@guac:~$ ssh admin@havoc
admin@guac:~$ ssh admin@kali
```

`/etc/hosts` on every Linux host maps every other lab hostname to its private IP, so `admin@<hostname>` resolves correctly. Use `<HOST_PRIVATE_IP>` instead if you prefer.

The same applies from PowerShell on `windows`:

```powershell
ssh admin@mythic
ssh admin@kali
scp ./payload.exe admin@havoc:/tmp/
```

---

## • SCP and File Transfer

Same pattern as SSH. From your host:

```bash
scp -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> ./localfile admin@mythic:/tmp/
```

From inside the lab:

```bash
admin@guac:~$ scp ./localfile admin@mythic:/tmp/
```

> [!TIP]
> The Windows operator workstation has a `GuacShare` folder visible in File Explorer (under **This PC**). Drop files there; they appear in the Guacamole sidebar (Ctrl+Alt+Shift > Devices) for browser download to your host. Convenient for getting payloads off the lab without a direct SSH tunnel.

---

## • Special Cases

### - Kali

The official Kali AMI ships with a `kali` user. redStack renames it to `admin` during user-data so all Linux hosts share the same SSH user. **Don't try to SSH as `kali`**, that user no longer exists on the box. See [[Kali|14-Kali]].

### - Redirector (port 22 closed publicly)

Three valid paths:

1. Guacamole > **Redirector (SSH)** (recommended)
2. From Windows: MobaXterm > **redStack Lab** > **Redirector (SSH)**
3. From your host workstation: `ssh -i rs-rsa-key.pem -J admin@<GUAC_PUBLIC_IP> admin@redirector`

The host-workstation form uses Guacamole as the bastion and reuses your `rs-rsa-key.pem` for both hops, so no password prompts.

### - Windows operator

There is no SSH server on Windows. Access is RDP only, via Guacamole > **Windows (RDP)**. PowerShell on Windows can SSH out to any Linux host once the desktop is loaded.

---

## • SSH Port Forwarding (Advanced)

For tunneling Meterpreter / msf callbacks back through the redirector, see **[[Kali|14-Kali]] > Port Forwarding for Callbacks**. The redirector's sshd is configured with `GatewayPorts clientspecified` to support `ssh -R *:port:host:port` patterns from Kali.

---

## • See Also

- **[[Lab Inventory|06-Lab-Inventory]]**, host-by-host table
- **[[Lab Architecture|05-Lab-Architecture]]**, topology of how hosts connect
- **[[Kali|14-Kali]]**, port forwarding workflows
- **[[Troubleshooting|18-Troubleshooting]]**, when an SSH connection refuses
