# Flowtriq for pfSense & OPNsense

Real-time DDoS detection for pfSense and OPNsense firewalls. Monitor your network for volumetric attacks, SYN floods, UDP amplification, and 7+ attack types with sub-minute detection.

Works by exporting NetFlow from your firewall to [Flowtriq's agent](https://github.com/Flowtriq/ftagent), which analyzes traffic patterns and reports to the [Flowtriq dashboard](https://flowtriq.com).

## How it works

```
pfSense / OPNsense                    Linux host (any VM, VPS, or bare metal)
┌──────────────────┐                  ┌──────────────────────────────┐
│                  │   NetFlow v9     │                              │
│   WAN traffic    │ ───────────────> │   ftagent (flow collector)   │
│                  │   UDP :2055      │                              │
└──────────────────┘                  └──────────┬───────────────────┘
                                                 │
                                                 │ HTTPS
                                                 v
                                      ┌──────────────────────┐
                                      │  Flowtriq Dashboard   │
                                      │  flowtriq.com         │
                                      └──────────────────────┘
```

Your firewall exports NetFlow data to a Linux host running ftagent. ftagent analyzes the flows in real time, detects attacks, and reports to your Flowtriq dashboard where you get alerts, incident history, and automated mitigation.

## Quick start

### One-liner (run on your pfSense/OPNsense box)

```sh
curl -fsSL https://raw.githubusercontent.com/Flowtriq/flowtriq-pfsense-opnsense/main/setup.sh | sh
```

The script auto-detects your platform and walks you through the setup.

### Manual setup

#### pfSense

1. **Install softflowd** on pfSense:
   - Go to **System > Package Manager > Available Packages**
   - Search for `softflowd` and install it

2. **Configure NetFlow export:**
   - Go to **Services > softflowd**
   - Interface: `WAN`
   - Host: IP of your Linux host running ftagent
   - Port: `2055`
   - NetFlow version: `9`
   - Enable and save

3. **Configure ftagent** on your Linux host:
   ```sh
   # Install ftagent
   pip install ftagent

   # Add flow collector config
   sudo nano /etc/ftagent/config.json
   ```

   Add these fields to your config:
   ```json
   {
     "flow_enabled": true,
     "flow_protocol": "netflow_v9",
     "flow_port": 2055,
     "flow_node_ip": "YOUR_PFSENSE_WAN_IP"
   }
   ```

4. **Restart ftagent:**
   ```sh
   sudo systemctl restart ftagent
   ```

5. **Verify flows are arriving:**
   ```sh
   sudo journalctl -u ftagent -f | grep flow
   ```

#### OPNsense

OPNsense has **built-in NetFlow support** (no packages needed):

1. Go to **Reporting > NetFlow**
2. Check **Enable NetFlow capture**
3. Set **Listening Interfaces** to `WAN`
4. Under **Destinations**, add:
   - IP: your ftagent host
   - Port: `2055`
5. Click **Apply**

Then configure ftagent the same way as step 3 above.

## What you get

- **Real-time DDoS detection** from your firewall's traffic perspective
- **7+ attack types**: UDP flood, SYN flood, ICMP flood, DNS amplification, NTP amplification, memcached, multi-vector
- **Automated alerting**: Discord, Slack, email, webhook, PagerDuty
- **BGP FlowSpec / RTBH automation**: auto-mitigate at the network edge
- **Incident history**: full timeline of every attack with traffic graphs
- **Per-IP baselines**: learns your normal traffic and detects deviations

## What's different from local install

| Feature | Local ftagent | NetFlow from firewall |
|---------|:---:|:---:|
| Attack detection | Yes | Yes |
| Detection speed | < 1 second | 15-60 seconds |
| PCAP evidence | Yes | No |
| L7 classification | Full | Limited |
| BGP FlowSpec/RTBH | Yes | Yes |
| Alerting | Yes | Yes |
| Multi-node dashboard | Yes | Yes |
| CPU overhead on firewall | N/A | Minimal |

For most DDoS attacks (which are volumetric and last minutes to hours), the 15-60 second detection latency from NetFlow is more than fast enough. If you need sub-second detection, install ftagent directly on the server being protected.

## Supported platforms

| Platform | Version | NetFlow method |
|----------|---------|---------------|
| pfSense CE | 2.7+ | softflowd package |
| pfSense Plus | 23.09+ | softflowd package |
| OPNsense | 24.1+ | Built-in NetFlow |
| FreeBSD | 13+ | softflowd (pkg install) |

## Supported flow protocols

- NetFlow v5 (Cisco legacy, fixed format)
- NetFlow v9 (recommended, template-based)
- IPFIX / NetFlow v10 (RFC 7011)
- sFlow v5 (if your switch supports it)

## Requirements

- A pfSense or OPNsense firewall
- A Linux host (any distro) to run ftagent
- Network connectivity between the firewall and the ftagent host on UDP port 2055
- A free [Flowtriq account](https://flowtriq.com/signup)

## Troubleshooting

**No flows arriving at ftagent:**
```sh
# Check ftagent is listening
sudo ss -ulnp | grep 2055

# Check firewall rules aren't blocking UDP 2055
# On the ftagent host:
sudo tcpdump -i any udp port 2055 -c 5
```

**softflowd not exporting on pfSense:**
```sh
# Check softflowd is running
ps aux | grep softflowd

# Manual test export
softflowd -i em0 -n FTAGENT_IP:2055 -v 9 -d
```

**OPNsense NetFlow not working:**
- Verify the WAN interface is selected under Reporting > NetFlow
- Check that the destination IP and port are correct
- Ensure no firewall rules block outbound UDP 2055 from the OPNsense box itself

## Links

- [Flowtriq Dashboard](https://flowtriq.com)
- [ftagent on PyPI](https://pypi.org/project/ftagent/)
- [ftagent on GitHub](https://github.com/Flowtriq/ftagent)
- [Documentation](https://flowtriq.com/docs)
- [Discord](https://discord.gg/SsTWMYuyGG)

## License

MIT License. See [LICENSE](LICENSE) for details.
