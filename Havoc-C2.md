<!-- markdownlint-disable MD041 MD060 MD033 MD040 -->

# 📡 Havoc C2

> Get an initial Havoc demon back through the redirector and confirm the lab is wired correctly end-to-end.

**On this page:** build Havoc from source (one-time, ~20 min) · connect the Katana GUI client over VNC · create the listener · generate a demon · deploy on the Windows operator · verify callback flow.

| At a glance |  |
|--|--|
| **Style** | Qt GUI client, evasion-focused C demons |
| **Client access** | Guacamole > **Havoc C2 Desktop (VNC)** > XFCE > Katana client |
| **URI prefix** | `/edge/cache/assets/` (full path preserved on forward) |
| **First-deploy build time** | 15-25 minutes (Go + Qt5) |
| **Time to first beacon (after build)** | ~5 minutes |
| **Full docs** | [Havoc Framework docs](https://havocframework.com/docs) |

> [!NOTE]
> About Havoc: a modern open-source C2 framework developed by Paul Ungur (5pider) with a focus on evasion and advanced post-exploitation. Qt-based GUI client (the "Katana" client) connects to a remote teamserver, similar in model to Cobalt Strike. Demons are written in C and include features like indirect syscalls and sleep obfuscation, popular for practicing modern evasion techniques.
>
> **Access model:** the Havoc client GUI runs directly on the Havoc server inside an XFCE4 desktop. Operators access it through Guacamole via VNC. No local client install required.

---

## Step 1: Build Havoc (Run Once After Deployment)

Unlike other C2 servers in the lab, Havoc is **not pre-built**. The Go compiler, Havoc source, and Qt5 client are compiled on first use.

Connect via Guacamole > **Havoc C2 Server (SSH)**, then:

```bash
~/build_havoc.sh
```

The script logs everything to `~/havoc_build.log` and takes **15-25 minutes**. Safe to re-run if anything fails.

When complete:

```
===== Havoc Build Complete ...
```

**Checkpoint:** Build script finished with no errors.

> **[GIF PLACEHOLDER]** — Time-lapse terminal recording of `~/build_havoc.sh` from start to "Build Complete" line. Compress the 15-25 min real time into ~30 seconds. Useful for setting expectations.

---

## Step 2: Verify the Teamserver

The build script starts the teamserver automatically. Confirm it's running:

```bash
sudo systemctl status havoc
```

The teamserver listens on port 40056 with the profile at `/opt/Havoc/profiles/default.yaotl`.

**Operator credentials** (same lab password as all other machines; see `terraform output deployment_info`):

- Username: `operator`
- Password: `<lab-password>`

> [!CAUTION]
> If the teamserver starts and immediately crashes, a stale database from a previous deployment may be the cause. Delete it and restart:
>
> ```bash
> rm /opt/Havoc/teamserver/data/teamserver.db
> sudo systemctl restart havoc
> ```

**Checkpoint:** Havoc teamserver running on port 40056.

---

## Step 3: Open the Desktop and Connect the Client

In Guacamole, click **Havoc C2 Desktop (VNC)**.

> [!NOTE]
> Havoc has two separate Guacamole connections. The **SSH** one is terminal-only for service checks and logs. The **VNC** one opens the full XFCE4 desktop where the GUI client runs. The Havoc client can only be used from the VNC session.

The XFCE4 desktop loads. Double-click the **Havoc Client** icon on the desktop. If prompted that the file is not executable, click **Mark Executable** then double-click again to launch.

In the login dialog:

- **Name:** `operator`
- **Host:** `localhost`
- **Port:** `40056`
- **Username:** `operator`
- **Password:** `<lab-password>`

If the icon is not on the desktop, open a terminal and run:

```bash
havoc-client client
```

**Checkpoint:** Havoc client connected to teamserver.

> **[IMAGE PLACEHOLDER]** — Screenshot of the Havoc Katana client connected and showing the empty Sessions tab, ready to receive demons. Top status bar should display "Connected to localhost".

---

## Step 4: Create Listener and Generate Demon

> [!IMPORTANT]
> Retrieve your `X-Request-ID` token before creating the listener. It's baked into the demon at generation time. Run this on your local machine:
>
> ```bash
> terraform output deployment_info
> # Look for: C2 Header: X-Request-ID: <token>
> ```

**Create the listener in the Havoc client:**

In the menu: **View > Listeners > Add**.

| Field | Value |
| ----- | ----- |
| Payload | Http |
| **Hosts** | `yourdomain.tld` (domain) or `<REDIR_PUBLIC_IP>` (IP-only/closed env), then click **Add** |
| Host (Bind) | `0.0.0.0` |
| PortBind | `80` |
| **PortConn** | `80` |
| **Uris** | `/edge/cache/assets/update`, then click **Add** (add more if desired, all must start with `/edge/cache/assets/`) |
| **Headers** | `X-Request-ID: <token>`, then click **Add** (no quotes around token) |

The **Hosts** field is the callback address baked into the demon. **Uris** and **Headers** are embedded in the demon so it sends them on every check-in. The redirector validates the URI prefix and header, then forwards the full path (prefix intact) as plain HTTP to Havoc on port 80.

Click **Save**.

> **[IMAGE PLACEHOLDER]** — Screenshot of the Havoc listener creation dialog with all fields populated as in the table above. Useful as a "fill these fields exactly" reference.

**Generate a Demon:**

> [!CAUTION]
> The **Spawn64** and **Spawn32** fields in the Injection section are required. Leaving either blank causes a silent build error.

In the menu: **Attack > Payloads**.

1. Select the listener you just created.
2. Set Arch `x64`, Format `Windows Exe`.
3. **Injection > Spawn64:** `C:\Windows\System32\notepad.exe`
4. **Injection > Spawn32:** `C:\Windows\SysWOW64\notepad.exe`
5. Click **Generate**. Output saved to `/home/admin/Desktop/demon.x64.exe`.

---

## Step 5: Initial Beacon

From the Windows machine (via Guacamole RDP or MobaXterm), pull the demon:

```powershell
scp admin@havoc:/home/admin/Desktop/demon.x64.exe C:\Users\Administrator\Desktop\
```

Execute the demon. A new session should appear in the Havoc client within a few seconds.

**Checkpoint:** Havoc Demon calling back through redirector URI prefix `/edge/cache/assets/`.

> **[IMAGE PLACEHOLDER]** — Screenshot of the Havoc Sessions tab showing the freshly-arrived `WIN-OPERATOR` demon row with Arch, User, and Last beacon time populated. The "first beacon" image.

---

## After All Three C2 Listeners Are Up

With all three C2 listeners running, re-run the redirector test script:

```bash
sudo /home/admin/test_redirector.sh
```

All three entries under **Testing direct backend connectivity** should now show `OK`.

> **[IMAGE PLACEHOLDER]** — Screenshot of `test_redirector.sh` output with Mythic / Sliver / Havoc all showing `OK`. The "lab fully operational" milestone screenshot.

---

## See Also

- [[Apache-Redirector]] — redirector configuration and three-layer security model
- [[Mythic-C2]], [[Sliver-C2]] — equivalent setups for the other C2 frameworks
- [[Troubleshooting]] — when callbacks don't arrive
