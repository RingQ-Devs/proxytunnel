# RingQ Secure Tunnel Client 3.2 for linux/arm64 (Fanvil A710)

Everything in this folder as one download: [ringq-tunnel-3.2-linux-arm64.zip](https://github.com/RingQ-Devs/proxytunnel/raw/main/linux-arm64/ringq-tunnel-3.2-linux-arm64.zip). SHA-256 of the zip: `adeed8a1b6105fb662998da29f04941a0a313546ad61aa5859aa1e181bc1b487`.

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

Health check: `GET http://<admin addr>/healthz` answers `ok`. The admin address is set under `admin.addr` in the configuration.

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
