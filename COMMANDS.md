# Command Log

Commands actually run during the build so far, organized by VM. Screenshots of each stage are in `/screenshots`.

Note: two screenshots that showed live credentials in plaintext (the Wazuh dashboard admin password, and a mistyped sudo password) were deliberately left out of this repo. Don't commit screenshots or logs containing real credentials to a public repo — rotate any credential that gets exposed accidentally.

## VM 1 — pfSense

Installed via the Netgate Installer (pfSense Plus, local repo option to avoid depending on WAN during setup). Configured through the console menu (option 2, "Set interface(s) IP address"):

- WAN (em0): DHCP, pulled an address from the home network
- LAN (em1): static, **192.168.3.1/24**
- DHCP server enabled on LAN, range **192.168.3.100 - 192.168.3.199**

(Initial attempt used 192.168.1.x for LAN, which collided with the WAN's subnet from the home router — corrected to 192.168.3.0/24, a non-overlapping network.)

## VM 2 — SOC Stack (Ubuntu Server 24.04 LTS)

```bash
# Confirm network
ip a

# Update system
sudo apt update && sudo apt upgrade -y

# Kernel parameter required by Wazuh's indexer (OpenSearch-based)
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# Install Wazuh (manager + indexer + dashboard, all-in-one)
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a

# Sanity-check the dashboard is responding (expect an HTTP 302 redirect to /app/login)
curl -k -v https://localhost

# Install Docker (for Shuffle)
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
# (log out / back in for the group change to apply)

# Clone and start Shuffle (SOAR)
git clone https://github.com/Shuffle/Shuffle
cd Shuffle
docker compose up -d
```

### Troubleshooting encountered

**DNS resolution failure** (`Temporary failure resolving 'archive.ubuntu.com'`) right after the LAN subnet change on pfSense. Diagnosed in layers:
```bash
cat /etc/resolv.conf          # confirmed VM was pointed at 192.168.3.1 for DNS
ping -c 4 192.168.3.1         # gateway reachable
ping -c 4 8.8.8.8              # raw internet reachable (so NAT/routing was fine)
resolvectl status              # confirmed correct DNS server configured
resolvectl query archive.ubuntu.com   # succeeded - resolver had just needed time to restart
```

**Port conflict on 9200** between Wazuh's indexer and Shuffle's bundled OpenSearch (`failed to bind host port 0.0.0.0:9200/tcp: address already in use`). Fixed by remapping Shuffle's OpenSearch host port in `docker-compose.yml`:
```yaml
ports:
  - "9201:9200"   # was "9200:9200"
```
