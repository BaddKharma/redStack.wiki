<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🗺️ Lab Architecture

[[Home]] > Lab Architecture

> Two peered VPCs, seven EC2 instances, two public Elastic IPs. Everything else lives behind Guacamole. This page covers the topology, the C2 callback flow, and why the redirector is in its own VPC.

| At a glance |  |
|--|--|
| **VPCs** | Teamserver (default `10.50.0.0/16`) + Redirector (default `10.60.0.0/16`) |
| **Public IPs** | Two: Guacamole portal + redirector |
| **Connectivity** | VPC peering between the two VPCs |
| **Operator entry** | HTTPS to Guacamole · everything else is reached through it |

---

## • Network Topology

```text
+----------------------------------------------------------------------+
|                    redStack Network Architecture                     |
+----------------------------------------------------------------------+

                          [ Operator ]
                       Browser / MobaXterm
                              |
                   HTTPS :443  |  SSH (key)
                              |
+-----------------------------+----------------------------------+
|             TeamServer VPC (10.50.0.0/16)                      |
|   +--------------------------------------------------------+   |
|   | guacamole                Elastic IP: <Public IP>       |   |
|   | 10.50.x.x                                              |   |
|   +--+----+----+-----+----+----+----------------------------+   |
|      |    |    |     |    |    |   Guacamole-managed sessions   |
|     SSH  SSH  SSH   RDP  SSH                                    |
|      v    v    v     v    v                                     |
|  +------++------++------++--------++------+                     |
|  |mythic||sliver||havoc ||windows ||kali  |                     |
|  +------++------++------++--------++------+                     |
|                ( no public IPs )                                |
+-----------------------------+----------------------------------+
                              |
              VPC Peering: 10.50.0.0/16 <-> 10.60.0.0/16
              C2 callbacks: Apache proxy -> teamservers
                              |
+-----------------------------+----------------------------------+
|             Redirector VPC (10.60.0.0/16)                      |
|   +--------------------------------------------------------+   |
|   | redirector              Elastic IP: <Public IP>        |   |
|   | 10.60.x.x                                              |   |
|   | Apache :80/:443  (X-Request-ID + URI validation)       |   |
|   | Decoy page served to unvalidated requests              |   |
|   +--------------------------------------------------------+   |
+-----------------------------+----------------------------------+
                              ^
                              |
                       public internet / cloud DNS
                              |
                              v
                   [ Targets / Implants ]
```

---

## • C2 Callback Flow (Public Internet Mode)

A target on the internet runs an agent that calls back through the redirector. The redirector validates and forwards.

```text
[ target / implant ]
        |
        |  HTTPS POST yourdomain.tld/cdn/media/stream/update
        |  X-Request-ID: <valid token>
        v
+--------------------------------------+
|             Redirector              |
|   1. redirect.rules check           |
|      (scanner / IP block)           |
|   2. X-Request-ID header validation |
|   3. URI prefix routing             |
+------------------+------------------+
                   |
                   |  forward over VPC peering
                   |  (prefix stripped: Mythic / Sliver)
                   |  (prefix preserved: Havoc)
                   v
+--------------------------------------+
|     mythic / sliver / havoc         |
|         ( no public IP )            |
+------------------+------------------+
                   |
                   |  response
                   v
              Redirector
                   |
                   v
          [ target / implant ]

Failure paths at the redirector:
  scanner match          ->  403 Forbidden
  missing/wrong header   ->  CloudEdge decoy page
  no URI prefix match    ->  CloudEdge decoy page
```

If any check fails: scanner match → `403 Forbidden`, missing/wrong header → CloudEdge decoy page, no URI match → CloudEdge decoy page.

See **[[Redirector|09-Redirector]]** for the security model in full detail.

---

## • Why Two VPCs?

The redirector is intentionally isolated in its own VPC to simulate the real-world architecture where C2 backends live on private infrastructure and only the redirector is exposed to the internet. This means:

- **C2 servers have no public IPs:** They are unreachable from the internet by design. The only path to them is through the redirector via VPC peering.
- **The redirector simulates an external VPS provider:** A real engagement might use a Linode/Vultr/DigitalOcean box for the redirector and corp infrastructure for the C2 backends. This lab mirrors that with VPCs instead of separate cloud providers.
- **Failure containment:** If the redirector is compromised or burns, the C2 backends are still isolated. Operationally, you can `terraform destroy` and rebuild the redirector while preserving the team server stack (advanced, most users destroy/redeploy the whole lab).

---

## • Cross-Host DNS

Every Linux host has `/etc/hosts` entries for every other lab machine populated at deploy time:

```
10.50.x.x  guac
10.50.x.x  mythic
10.50.x.x  sliver
10.50.x.x  havoc
10.50.x.x  windows
10.50.x.x  kali
10.60.x.x  redirector
```

Windows has the same entries in `C:\Windows\System32\drivers\etc\hosts`.

This means you never type IPs from inside the lab. `ssh admin@mythic`, `ping kali`, `scp ./payload.exe admin@havoc:`, all work.

---

## • Default CIDRs and Why They Matter

| Resource | Default CIDR | Where it lives |
|----------|--------------|----------------|
| Teamserver VPC | `10.50.0.0/16` | `vpc_cidr` in tfvars |
| Redirector VPC | `10.60.0.0/16` | `redirector_vpc_cidr` in tfvars |
| WireGuard tunnel (closed mode) | `10.100.0.0/30` | hardcoded in [[External Targets|16-External-Targets]] setup |

Adjust if these collide with your home network or VPN. Both VPC CIDRs are fully customizable; the WireGuard tunnel is private so a collision is unlikely.

---

## • Replay the Diagram with Your Actual IPs

```bash
terraform output network_architecture
```

The output is a populated version of the topology diagram with your real Elastic IPs and private addresses.

---

## • See Also

- **[[Lab Inventory|06-Lab-Inventory]]**, host-by-host table of what's deployed
- **[[Redirector|09-Redirector]]**, the three-layer security model on the redirector
- **[[SSH Access|08-SSH-Access]]**, how operator SSH actually flows
- **[[Deployment Modes|07-Deployment-Modes]]**, open vs closed environment (changes how the front door works, not the topology)
- **[[External Targets|16-External-Targets]]**, adds the WireGuard + OpenVPN routing on top of the topology above
