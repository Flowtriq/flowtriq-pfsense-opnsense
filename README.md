<h1 align="center">Flowtriq for pfSense & OPNsense</h1>

<h3 align="center">Real-time DDoS detection for your firewall.</h3>

<p align="center">
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#pfsense-setup">pfSense</a> &bull;
  <a href="#opnsense-setup">OPNsense</a> &bull;
  <a href="#what-you-get">Features</a> &bull;
  <a href="#troubleshooting">Troubleshooting</a> &bull;
  <a href="https://discord.gg/SsTWMYuyGG">Discord</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License"></a>
  <a href="https://flowtriq.com"><img src="https://img.shields.io/badge/flowtriq-dashboard-00d4aa?style=flat-square" alt="Dashboard"></a>
  <a href="https://pypi.org/project/ftagent/"><img src="https://img.shields.io/pypi/v/ftagent?style=flat-square&label=ftagent&color=3776AB" alt="ftagent"></a>
  <a href="https://discord.gg/SsTWMYuyGG"><img src="https://img.shields.io/badge/discord-join-5865F2?style=flat-square" alt="Discord"></a>
</p>

<p align="center">
  <b><a href="https://flowtriq.com/integrations/pfsense">Integration Guide</a></b> | <b><a href="https://flowtriq.com/docs">Documentation</a></b> | <b><a href="https://flowtriq.com/signup">Sign Up</a></b>
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Flowtriq/flowtriq-pfsense-opnsense/main/.github/architecture.svg" alt="Architecture" width="680">
</p>

---

Monitor your pfSense or OPNsense network for volumetric attacks, SYN floods, UDP amplification, and 7+ DDoS attack types. Your firewall exports NetFlow to [ftagent](https://github.com/Flowtriq/ftagent), which analyzes traffic in real time and reports to the [Flowtriq dashboard](https://flowtriq.com).

## Quick Start

Run this on your pfSense or OPNsense box:

```sh
curl -fsSL https://raw.githubusercontent.com/Flowtriq/flowtriq-pfsense-opnsense/main/setup.sh | sh
```

The script detects your platform, configures NetFlow export, and tells you exactly what to add to your ftagent config.

## How It Works

```
  pfSense / OPNsense                     Linux host
 ┌────────────────────┐                 ┌───────────────────────────┐
 │                    │   NetFlow v9    │                           │
 │    WAN traffic     │ ──────────────> │   ftagent flow collector  │
 │                    │   UDP :2055     │                           │
 └────────────────────┘                 └─────────────┬─────────────┘
                                                      │ HTTPS
                                                      v
                                        ┌───────────────────────────┐
                                        │    Flowtriq Dashboard     │
                                        │    flowtriq.com           │
                                        └───────────────────────────┘
```

Your firewall exports flow data. ftagent detects attacks. You get alerts, incident history, and automated mitigation in your dashboard.

## pfSense Setup

### 1. Install softflowd on pfSense

Go to **System > Package Manager > Available Packages**, search for `softflowd`, and install it.

### 2. Configure NetFlow export

Go to **Services > softflowd** and set:

| Setting | Value |
|---------|-------|
| Interface | `WAN` |
| Host | IP of your ftagent Linux host |
| Port | `2055` |
| NetFlow Version | `9` |

Enable and save.

### 3. Configure ftagent

On your Linux host, install ftagent and add the flow config:

```sh
# Recommended: one-line install
curl -sSL https://flowtriq.com/install.sh | sudo bash

# Or install manually via pip
pip install ftagent
```

Add to `/etc/ftagent/config.json`:

```json
{
  "flow_enabled": true,
  "flow_protocol": "netflow_v9",
  "flow_port": 2055,
  "flow_node_ip": "YOUR_PFSENSE_WAN_IP"
}
```

```sh
sudo systemctl restart ftagent
```

### 4. Verify

```sh
sudo journalctl -u ftagent -f | grep flow
```

You should see flow records arriving within 60 seconds.

## OPNsense Setup

OPNsense has built-in NetFlow support. No packages needed.

### 1. Enable NetFlow

Go to **Reporting > NetFlow** and configure:

| Setting | Value |
|---------|-------|
| Enable | Checked |
| Listening Interfaces | `WAN` |
| Destination IP | Your ftagent host |
| Destination Port | `2055` |

Click **Apply**.

### 2. Configure ftagent

Same as pfSense step 3 above.

## What You Get

| | |
|---|---|
| **Attack Detection** | UDP flood, SYN flood, ICMP flood, DNS/NTP/memcached amplification, multi-vector |
| **Alerting** | Discord, Slack, email, webhook, PagerDuty |
| **Mitigation** | BGP FlowSpec and RTBH automation |
| **Baselines** | Per-IP traffic learning with automatic threshold adjustment |
| **Dashboard** | Full incident timeline, traffic graphs, forensic detail |
| **Multi-node** | Monitor multiple firewalls from one dashboard |

## NetFlow vs Local Install

| | Local ftagent | NetFlow from firewall |
|---|:---:|:---:|
| Attack detection | Yes | Yes |
| Detection speed | < 1 second | 15-60 seconds |
| PCAP evidence | Yes | No |
| L7 classification | Full | Limited |
| BGP FlowSpec/RTBH | Yes | Yes |
| Alerting | Yes | Yes |
| CPU on firewall | N/A | Minimal |

For most DDoS attacks, the 15-60 second detection latency from NetFlow is fast enough. Volumetric attacks last minutes to hours. If you need sub-second detection, install ftagent directly on the server.

## Supported Platforms

| Platform | Version | Method |
|----------|---------|--------|
| pfSense CE | 2.7+ | softflowd package |
| pfSense Plus | 23.09+ | softflowd package |
| OPNsense | 24.1+ | Built-in NetFlow |
| FreeBSD | 13+ | softflowd via pkg |

## Flow Protocols

| Protocol | Port | Notes |
|----------|------|-------|
| NetFlow v9 | 2055 | Recommended. Template-based. |
| NetFlow v5 | 2055 | Cisco legacy. Fixed format. |
| IPFIX | 4739 | NetFlow v10. RFC 7011. |
| sFlow v5 | 6343 | If your switch supports it. |

## Troubleshooting

<details>
<summary><b>No flows arriving at ftagent</b></summary>

```sh
# Is ftagent listening?
sudo ss -ulnp | grep 2055

# Are packets arriving?
sudo tcpdump -i any udp port 2055 -c 5

# Check ftagent logs
sudo journalctl -u ftagent --no-pager -n 20
```

</details>

<details>
<summary><b>softflowd not exporting on pfSense</b></summary>

```sh
# Is softflowd running?
ps aux | grep softflowd

# Manual test
softflowd -i em0 -n FTAGENT_IP:2055 -v 9 -d
```

</details>

<details>
<summary><b>OPNsense NetFlow not working</b></summary>

- Verify WAN is selected under Reporting > NetFlow
- Check destination IP and port are correct
- Ensure no firewall rules block outbound UDP 2055

</details>

## Requirements

- pfSense 2.7+ or OPNsense 24.1+
- A Linux host (any distro) running [ftagent](https://github.com/Flowtriq/ftagent)
- UDP 2055 open between firewall and ftagent host
- Free [Flowtriq account](https://flowtriq.com/signup)

## Links

- [Flowtriq Dashboard](https://flowtriq.com)
- [ftagent on PyPI](https://pypi.org/project/ftagent/)
- [ftagent on GitHub](https://github.com/Flowtriq/ftagent)
- [Documentation](https://flowtriq.com/docs)
- [Discord](https://discord.gg/SsTWMYuyGG)

## Get Started

Start your free 14-day trial at [flowtriq.com/signup](https://flowtriq.com/signup).

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Flowtriq](https://flowtriq.com) - Real-time DDoS detection and mitigation.
