## Before Deployment
Before you deploy the containers, make sure you have created a key for the ddns and stored it in a file "ddns.key".

Here's an example:

```bash
key "ddns-key" {
	algorithm hmac-sha256;
	secret "Your-Key";
};
```


## Host config
1. for host permanent network rule

```bash
sudo nano /etc/systemd/network/20-vmnet1.network

# file Content
[Match]
Name=vmnet1

[Network]
Description=Lab Network DNS Routing
DNS=10.10.10.1
Domains=~lab.local

# (re)start the network daemon
sudo systemctl enable --now systemd-networkd
```

2. link of resolver
```bash
sudo ln -rsf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf

#restart resolver and network daemons
sudo systemctl restart systemd-networkd systemd-resolved

#check if everything worked
resolvectl status vmnet1

resolvectl query leader.lab.local # VM IP
```

## VM config (Clients/Followers)

Ensure your Guest VMs are configured to obtain their IP and DNS settings automatically from the Leader via DHCP.

### 1. Configure Network Interface (Netplan)
Most modern Linux VMs (Ubuntu 18.04+, Debian 11+) use Netplan.

1.  Identify your network interface name:
    ```bash
    ip link show
    # Look for the interface connected to the lab network (e.g., ens33, eth0)
    ```

2.  Create or edit the Netplan configuration file (usually in `/etc/netplan/`):
    ```bash
    sudo nano /etc/netplan/01-netcfg.yaml
    ```

3.  Add the configuration to enable the interface and DHCPv4:
    ```yaml
    network:
      renderer: networkd
      ethernets:
        ens33:   # Replace with your actual interface name
          dhcp4: true
    ```

4.  Apply the configuration:
    ```bash
    sudo netplan apply
    ```

### 2. Test Connectivity
Verify that the VM has received an IP from the `10.10.10.x` range and can resolve internal domains.

```bash
# Check IP address
ip -c a
# Should show an IP like 10.10.10.50

# Check DNS Resolution
ping -c 2 leader.lab.local
# Should succeed and resolve to 10.10.10.100 (or your leader IP)
```

