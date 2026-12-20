# Configuration Reference

Full VM specs and network configuration for the lab, as actually built.

## Network segment

- VMware Virtual Network Editor → **VMnet2**, type **Host-only**
- "Use local DHCP service to distribute IP addresses to VMs" — **unchecked** (pfSense is the DHCP server instead, not VMware)

## VM 1 — pfSense

| Setting | Value |
|---|---|
| vCPU | 2 |
| RAM | 2 GB |
| Disk | 20 GB |
| Network Adapter 1 | Bridged (physical network) → WAN |
| Network Adapter 2 | Custom: VMnet2 → LAN |
| Install image | pfSense Plus, local repo install option |
| Partition scheme | GPT, ZFS stripe (no redundancy needed in a VM) |

**Interface configuration:**

| Interface | Mode | Address |
|---|---|---|
| WAN (em0) | DHCP (client) | Dynamic, from home router (e.g. 192.168.1.112/24) |
| LAN (em1) | Static | 192.168.3.1/24 |

**LAN DHCP server:** enabled, range 192.168.3.100 – 192.168.3.199

webConfigurator protocol: HTTPS (default kept, not reverted to HTTP)

## VM 2 — SOC Stack (Ubuntu Server 24.04.5 LTS)

| Setting | Value |
|---|---|
| vCPU | 4 |
| RAM | 10 GB |
| Disk | 100 GB |
| Network Adapter | Custom: VMnet2 |
| Networking | DHCP (received 192.168.3.100/24 from pfSense) |
| OpenSSH server | Installed during setup |

### Wazuh

Installed via the official all-in-one installer script (`wazuh-install.sh -a`), which sets up and starts three services together:

| Component | Role |
|---|---|
| wazuh-indexer | Stores security event data (OpenSearch-based) |
| wazuh-manager | Processes incoming logs, generates alerts |
| wazuh-dashboard | Web UI, served on port **443** |

Web interface: `https://192.168.3.100:443` (self-signed certificate, CN=wazuh-dashboard)

### Shuffle (SOAR)

Deployed via Docker Compose from the official `Shuffle/Shuffle` repo. Required one configuration change from the default:

```yaml
# docker-compose.yml — opensearch service
ports:
  - "9201:9200"   # remapped from "9200:9200" to avoid colliding with Wazuh's indexer, which also uses port 9200
```

Containers running: `shuffle-frontend`, `shuffle-backend`, `shuffle-orborus`, `shuffle-opensearch`, `shuffle-security`

Web interface: `https://192.168.3.100:3443`

### Kernel tuning

```
vm.max_map_count=262144
```
Required by the Wazuh indexer (and Shuffle's OpenSearch) — both are OpenSearch-based and need a higher limit on memory-mapped areas than the Linux default allows.
