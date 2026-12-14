# RingQ Secure Tunnel Client 3.4 for linux/arm64 (Fanvil A710)

Everything in this folder as one download: [ringq-tunnel-3.4.1-linux-arm64.zip](https://github.com/RingQ-Devs/proxytunnel/raw/main/linux-arm64/ringq-tunnel-3.4.1-linux-arm64.zip). SHA-256 of the zip: `4dcbb53141b1e9b410cf322c9cbeedb8007dff66495aeed5ba15e9ce27d9f7e1`.

## What's new in 3.4

- Audio: the client now sends the PBX's audio to each phone from the same port the phone sends to. Some phones (for example Fanvil) dropped audio sent from another port, which gave one-way audio.
- Calls that end without a BYE no longer keep their media ports; a re-INVITE updates both directions.
- Remote management from the RingQ portal (Secure Tunnel, Manage): restart, reboot, clear stuck media, collect logs, daily restart. Restart and reboot can wait until no call is up.
- One-press update from the RingQ portal. The client downloads the new version from its own PBX, checks its SHA-256, tests it, and goes back to the old version by itself if the new one does not connect.
- Status page on the LAN: `http://<LAN IP>:8899/` shows the tunnel, registered phones, calls with audio counted both ways, and a connection test.
- Settings page: `http://<LAN IP>:8899/settings` changes the PBX and the tunnel key. Sign in with the current tunnel key; new settings are saved only after the PBX accepts them.
- One web page password for the status and settings pages, set from the RingQ portal (Secure Tunnel, Manage). Until one is set, the settings page asks for the tunnel key.
- The RingQ logo on the box pages.
- The service unit restarts the client every time it exits (the portal's restart and update rely on this).

## Contents

| File | What it is |
|---|---|
| `sipproxy` | The tunnel client for linux/arm64. It's a statically linked Go binary with no C dependencies and needs no extra libraries. |
| `sip-proxy.yaml.example` | Configuration template. Replace the PBX domain, tunnel auth key, LAN IP and public address. |
| `ringqproxy.service` | systemd unit (install path `/root/ringqproxy`). |
| `ringqtunnel-status` | Status helper: shows service, tunnel auth and PBX reachability. It reads `/root/ringqproxy/sip-proxy.yaml`. |
| `NOTICE.txt`, `licenses/` | Open-source licence notices. Keep them with the binary. |

## Install (systemd)

```
mkdir -p /root/ringqproxy
cp sipproxy /root/ringqproxy/ && chmod 755 /root/ringqproxy/sipproxy
cp sip-proxy.yaml.example /root/ringqproxy/sip-proxy.yaml   # then edit it
cp ringqproxy.service /etc/systemd/system/
systemctl daemon-reload && systemctl enable --now ringqproxy
```

To use a different install path, change it in `ringqproxy.service` and at the top of `ringqtunnel-status`.

Without systemd, run it directly and restart it on failure:

```
/root/ringqproxy/sipproxy -c /root/ringqproxy/sip-proxy.yaml --log-level Info
```

Health check: `GET http://<admin addr>/healthz` answers `ok`. The status page is `http://<admin addr>/` and the settings page `http://<admin addr>/settings`. The admin address is set under `admin.addr` in the configuration; keep it on the LAN address, never a public one.

## Device ID

The client identifies itself to the PBX with `device-id` from the configuration. If that's empty, it uses the first 32 hex characters of `/etc/machine-id`, which must then exist and be unique per device.

## Network and ports

TCP 6010 carries SIP signalling only. Voice (RTP) is direct UDP: the client relays the phones' audio between its LAN side and the PBX.

| Where | Port | Direction | Purpose |
|---|---|---|---|
| Device, LAN side | UDP 5060 | Inbound from phones | SIP from LAN phones |
| Device, LAN side | UDP 40000-41999 | Inbound from phones | Phone audio to the RTP relay |
| Device to PBX | TCP 6010 | Outbound | SIP tunnel |
| Device to PBX | TCP 443 | Outbound | Bind and heartbeat (`/sbc/tunnel/*`) |
| Device to PBX | UDP from 40000-41999 to 16384-32768 | Outbound (replies come back on the same flow) | RTP relay to the PBX |
| PBX cloud security group | TCP 6010, TCP 443 | Inbound | Tunnel and bind/heartbeat |
| PBX cloud security group | UDP 16384-32768 | Inbound, can be limited to the device's public IP | RTP from the relay |

Optional: the client asks https://api.ipify.org or https://ifconfig.me for its public IP when it binds. If both are blocked, the PBX takes the IP from the request instead.

## Behaviour before the tunnel is authorised

Until the PBX accepts the auth key (`/sbc/tunnel/bind`), the client answers phone requests with `503` and keeps retrying the bind with back-off.
