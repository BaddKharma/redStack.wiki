<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🗺️ Lab Architecture

> Two peered VPCs, seven EC2 instances, two public Elastic IPs. Everything else lives behind Guacamole. This page covers the topology, the C2 callback flow, and why the redirector is in its own VPC.

| At a glance |  |
|--|--|
| **VPCs** | Teamserver (default `10.50.0.0/16`) + Redirector (default `10.60.0.0/16`) |
| **Public IPs** | Two: Guacamole portal + Apache redirector |
| **Connectivity** | VPC peering between the two VPCs |
| **Operator entry** | HTTPS to Guacamole · everything else is reached through it |

---

## Network Topology

```mermaid
flowchart TB
    op(["👤 Operator<br/>browser + MobaXterm"])

    subgraph TS["🏢 TeamServer VPC (10.50.0.0/16)"]
        direction TB
        guac["guacamole<br/>10.50.x.x + Public EIP<br/>HTTPS :443  ·  SSH :22"]
        clients[/"Guacamole-managed sessions<br/>RDP · SSH · VNC · XRDP"/]
        guac -.-> clients
        win["win-operator<br/>(Windows)"]
        kali["kali<br/>(Linux)"]
        mythic["mythic"]
        sliver["sliver"]
        havoc["havoc"]
        clients --> win
        clients --> kali
        clients --> mythic
        clients --> sliver
        clients --> havoc
    end

    subgraph RD["🌍 Redirector VPC (10.60.0.0/16)"]
        redir["redirector<br/>10.60.x.x + Public EIP<br/>Apache :80/:443<br/>header + URI validation"]
    end

    op -->|HTTPS| guac
    TS <-->|VPC Peering<br/>C2 callbacks via Apache proxy| RD
    redir <-->|public internet| internet["🌐 Internet<br/>(C2 callbacks from targets)"]

    style guac fill:#1a3a5a,stroke:#6bb6ff,color:#fff
    style redir fill:#5a3a1a,stroke:#ffb86b,color:#fff
    style win fill:#3a3a5a,stroke:#9b9bff,color:#fff
    style kali fill:#1a3a1a,stroke:#6bcf6b,color:#fff
    style mythic fill:#2a4a4a,stroke:#6bdada,color:#fff
    style sliver fill:#2a4a4a,stroke:#6bdada,color:#fff
    style havoc fill:#2a4a4a,stroke:#6bdada,color:#fff
    style internet fill:#4a4a4a,stroke:#aaa,color:#fff
```

---

## C2 Callback Flow (Public Internet Mode)

A target on the internet runs an agent that calls back through the redirector. The redirector validates and forwards.

```mermaid
sequenceDiagram
    participant Target as 🎯 Target / implant
    participant Redirector as 🛡️ Apache Redirector<br/>(public EIP)
    participant Backend as 📡 Mythic / Sliver / Havoc<br/>(internal only)

    Target->>Redirector: HTTPS POST yourdomain.tld/cdn/media/stream/update<br/>X-Request-ID: &lt;valid token&gt;
    Note over Redirector: 1. redirect.rules check (scanner blocks)<br/>2. X-Request-ID header validation<br/>3. URI prefix routing
    Redirector->>Backend: HTTP forward (over VPC peering)<br/>prefix stripped (Mythic/Sliver) or preserved (Havoc)
    Backend-->>Redirector: response
    Redirector-->>Target: HTTPS response
```

If any check fails: scanner match → `403 Forbidden`, missing/wrong header → CloudEdge decoy page, no URI match → CloudEdge decoy page.

See **[[Apache-Redirector]]** for the security model in full detail.

---

## Why Two VPCs?

The redirector is intentionally isolated in its own VPC to simulate the real-world architecture where C2 backends live on private infrastructure and only the redirector is exposed to the internet. This means:

- **C2 servers have no public IPs.** They are unreachable from the internet by design. The only path to them is through the redirector via VPC peering.
- **The redirector simulates an external VPS provider.** A real engagement might use a Linode/Vultr/DigitalOcean box for the redirector and corp infrastructure for the C2 backends. This lab mirrors that with VPCs instead of separate cloud providers.
- **Failure containment.** If the redirector is compromised or burns, the C2 backends are still isolated. Operationally, you can `terraform destroy` and rebuild the redirector while preserving the team server stack (advanced — most users destroy/redeploy the whole lab).

---

## Cross-Host DNS

Every Linux host has `/etc/hosts` entries for every other lab machine populated at deploy time:

```
10.50.x.x  guac
10.50.x.x  mythic
10.50.x.x  sliver
10.50.x.x  havoc
10.50.x.x  win-operator
10.50.x.x  kali
10.60.x.x  redirector
```

Windows has the same entries in `C:\Windows\System32\drivers\etc\hosts`.

This means you never type IPs from inside the lab. `ssh admin@mythic`, `ping kali`, `scp ./payload.exe admin@havoc:` — all work.

---

## Default CIDRs and Why They Matter

| Resource | Default CIDR | Where it lives |
|----------|--------------|----------------|
| Teamserver VPC | `10.50.0.0/16` | `vpc_cidr` in tfvars |
| Redirector VPC | `10.60.0.0/16` | `redirector_vpc_cidr` in tfvars |
| WireGuard tunnel (closed mode) | `10.100.0.0/30` | hardcoded in [[External-Targets]] setup |

Adjust if these collide with your home network or VPN. Both VPC CIDRs are fully customizable; the WireGuard tunnel is private so a collision is unlikely.

---

## Replay the Diagram with Your Actual IPs

```bash
terraform output network_architecture
```

The output is a populated version of the topology diagram with your real Elastic IPs and private addresses.

---

## See Also

- **[[Lab-Inventory]]** — host-by-host table of what's deployed
- **[[Apache-Redirector]]** — the three-layer security model on the redirector
- **[[SSH-Access]]** — how operator SSH actually flows
- **[[Deployment-Modes]]** — open vs closed environment (changes how the front door works, not the topology)
- **[[External-Targets]]** — adds the WireGuard + OpenVPN routing on top of the topology above
