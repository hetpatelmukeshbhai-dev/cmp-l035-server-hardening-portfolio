# CMP-L035 Systems and Network Security Portfolio

**Module:** CMP-L035 Systems and Network Security  
**Student ID:** A00140031  
**University:** University of Roehampton  
**VM:** ops-01 (Ubuntu 22.04.5 LTS)

## Environment Fingerprint

```
newadmin@ops-01:~$ ip -br link show enp0s8
enp0s8           UP             08:00:27:xx:xx:xx <BROADCAST,MULTICAST,UP,LOWER_UP>

newadmin@ops-01:~$ sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
256 SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx root@ops-01 (ED25519)
```

> **Note:** Replace the `xx` values above with your actual MAC address and SSH key fingerprint.

## Network Configuration

| Adapter | Interface | Network | IP Address |
|---------|-----------|---------|------------|
| Adapter 1 | enp0s3 | NAT | DHCP |
| Adapter 2 | enp0s8 | Host-Only | 192.168.56.101 |
| Adapter 3 | enp0s9 | Internal (intnet) | 192.168.100.10 |

## Repository Structure

```
week1/   - Initial server setup and baseline audit
week2/   - SSH hardening and key-based authentication
week3/   - PAM configuration and multi-factor authentication
week4/   - Network segmentation and attack surface analysis
week5/   - TLS encryption and web server hardening
week6/   - Lynis audit, risk acceptance and framework mapping
week7/   - Firewall configuration with nftables
week8/   - Advanced hardening and attack-defence validation
week9/   - WireGuard VPN and secure remote access
```

## Weekly Progress

Each folder contains configuration files and evidence from that week's lab tasks. All configurations are from the ops-01 VM environment and are consistent with the environment fingerprint above. Secrets and private keys have been sanitised.
