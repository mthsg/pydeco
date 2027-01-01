# pydeco

Control a **TP-Link Deco** mesh router **locally, without the app**, over its native TMP
protocol — the same channel the official app uses. Reverse-engineered from the Deco app
(`com.tplink.tpm5`) and verified against a captured live session.

> ⚠️ Unofficial. No affiliation with TP-Link. Use on your own network, at your own risk.
> Reads are safe; writes change your router and require explicit confirmation.

## How it works

The Deco app talks to the router over an SSH tunnel (dropbear on port **20001**) to a local
TMP daemon (`127.0.0.1:20002`). Authentication is your TP-Link account:
`username = hex(SHA-1(email))`, `password = account password`. Requests are small JSON documents
wrapped in a binary framing (TMP type-5 + a "business v2" header), addressed by numeric opcodes.

Key finding that makes this work: on the SSH transport there is **no application-level handshake** —
opening the channel *is* the connection. (The app's TCP/TDP transport sends a `[1,1,1,0]` CONNECT;
sending that over SSH corrupts the session.) After a one-shot `ALLOC` that returns a session token,
every setting is a `opcode + JSON` round-trip (the framing is documented in `pydeco/transport.py`).

## Install

```bash
pip install paramiko          # the only runtime dependency
pip install -e .              # from this repo
```

## Usage

```python
from pydeco import DecoClient, keychain

with DecoClient(host="192.168.0.1",
                email="me@example.com",
                password=keychain("deco"),          # or a plain string
                host_key_sha256="<sha256 of your router key>") as deco:  # optional pin
    print(deco.get_devices())                              # the Deco units
    print(deco.get("dhcp_leases"))                         # current leases
    print(deco.snapshot(categories=["network", "dhcp"]))   # bulk read

    # Writes need explicit confirmation:
    deco.set("upnp_set", {"enable": False}, confirm=True)
```

- `deco.get(name)` / `deco.snapshot()` — reads (see `pydeco.opcodes.READ`).
- `deco.set(name, params, confirm=True)` — writes (see `pydeco.opcodes.WRITE`). Opcodes only
  *inferred* from the GET/SET pattern (not yet observed in a capture) additionally require
  `allow_unconfirmed=True`.
- `deco.raw(opcode, params=None)` — escape hatch for any opcode.

## Status

v0.2.0 — 77 read domains mapped (70 live-confirmed: 66 in the read-only emulator session of
25/10, 0 CRC errors, plus wired quick mesh config, VPN client server list, parental insight
and HomeShield whitelist in later captures); 48 writes: 34 confirmed from capture or live
background syncs (UPnP, DoH, DHCP reservation add/modify/remove, DDNS, Internet backup,
IPv6, guest network, LED, WPS, manager roles, HomeShield features, DNS servers, cloud
account, language, 802.11r, network scan start/stop, data analysis, parental profiles, block
list add/remove, port forwarding, access control, MAC clone, fixed WAN port) and 14
unconfirmed: 11 inferred from the app's opcode table (parental controls, QoS, operation
mode — critical), two writes observed only for one branch (apply list with enable: false,
camera Local Only mode), and one observed write the router rejected ("anti_interference"
data-upload state). The Deco also pushes unsolicited notifications (0x4015 client_notify:
per-client event). Opcode names and codes were corrected in 0.2.0 — see CHANGELOG.md before
upgrading. Contributions welcome — capture a setting change and add its opcode/params.

## License

MIT
