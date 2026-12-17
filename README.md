# Self-Hosted Password Manager: Vaultwarden on Hardened Ubuntu Server

## Project Overview

I built a self-hosted, Bitwarden-compatible password manager in my home lab (December 2026). Vaultwarden runs in a Docker container on an Ubuntu Server 24.04 VM, behind a Caddy reverse proxy that serves HTTPS from a private certificate authority. It is reachable by name (vault.home.arpa) only from the home network, and a separate Pi-hole VM provides the local DNS record.

The aim was to run a security-critical service end to end and apply the controls an employer would expect: static addressing, local DNS, key-only SSH, a default-deny firewall, TLS, automatic security patching and encrypted daily backups.

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Hosts the VMs, using bridged networking |
| Ubuntu Server 24.04 LTS | Operating system for the Vaultwarden VM |
| Vaultwarden | Bitwarden-compatible password manager server |
| Docker and Docker Compose | Runs Vaultwarden as a container |
| Caddy | Reverse proxy and HTTPS using an internal (private) certificate authority |
| Pi-hole (dedicated VM) | Local DNS record for vault.home.arpa |
| OpenSSH (ed25519 keys) | Secure remote administration |
| UFW | Host firewall |
| unattended-upgrades | Automatic security updates |
| age, systemd timer | Encrypted, scheduled backups |

## Network Architecture / Infrastructure

| Component | Address / location | Role |
|---|---|---|
| Windows PC | Home LAN | VMware host and admin workstation (SSH, browser), stores backup copies |
| Router | 192.168.1.1 | Gateway and DHCP (pool .10 to .254) |
| Pi-hole VM | 192.168.1.5 | Local DNS: vault.home.arpa resolves to 192.168.1.9 |
| Vaultwarden VM | 192.168.1.9 (static, outside DHCP pool) | Runs Caddy (host service) and Vaultwarden (container) |

```text
 PC / browser
     |  1. DNS: vault.home.arpa  ---->  Pi-hole VM (192.168.1.5)  --> 192.168.1.9
     |
     |  2. HTTPS :443  ------------->  Vaultwarden VM (192.168.1.9)
                                        +-------------------------------------+
                                        | UFW: 22/80/443 from 192.168.1.0/24  |
                                        | Caddy (host) - private CA TLS       |
                                        |      | reverse proxy                |
                                        |      v                              |
                                        | Vaultwarden container               |
                                        | listening on 127.0.0.1:8080 only    |
                                        +-------------------------------------+
```

## Implementation

### 1. Network foundation
- Created a bridged Ubuntu Server VM with a **static IP (192.168.1.9/24)** outside the router's DHCP pool, so the router cannot lease the address to another device.
- Gateway 192.168.1.1; DNS servers are the Pi-hole first and 1.1.1.1 second.
- Verified connectivity one layer at a time (address, route, DNS, router, internet) and checked for duplicate addresses with arping. Applied system updates.

### 2. SSH hardening
- Generated a passphrase-protected **ed25519** key on the PC and installed the public key with strict permissions.
- Disabled password and keyboard-interactive login, disabled root login and set `MaxAuthTries 3` in a drop-in file, `/etc/ssh/sshd_config.d/01-hardening.conf`. The 01- prefix makes it take priority over cloud-init defaults.
- Validated with `sshd -t`, applied with reload and kept a second session open. Confirmed key login works and password login is refused (`Permission denied (publickey)`).

### 3. Firewall and automatic updates
- UFW default deny incoming. SSH allowed only from 192.168.1.0/24, added *before* enabling the firewall to avoid self-lockout.
- Enabled unattended-upgrades for security updates only, checked with a dry run and the apt timers. Automatic reboots are off by design.

### 4. Vaultwarden in Docker (loopback only)
- Installed Docker from its official signed repository and deployed Vaultwarden with Docker Compose. Did not add my user to the docker group, as it is effectively root access.
- Docker bypasses UFW for published ports, so the container is published as 127.0.0.1:8080:80 and exposed only through the reverse proxy.
- Verified the port listens on 127.0.0.1 (not 0.0.0.0) and that 192.168.1.9:8080 is unreachable from the PC.

### 5. Local DNS and HTTPS
- Added a Pi-hole local record for vault.home.arpa.
- Installed Caddy on the host (not in Docker, so UFW controls ports 80/443) and configured `tls internal` with a reverse proxy to 127.0.0.1:8080. Ports 80 and 443 are open to the home LAN only.
- Copied Caddy's root certificate to the PC, **compared SHA-256 hashes on both machines** before trusting it, and installed it in the Trusted Root store.

### 6. Account lockdown
- Created the account only after the browser showed a trusted certificate, then set `SIGNUPS_ALLOWED` to false (checked with `docker compose config`) and enabled authenticator-app two-step login. Recovery details are kept offline on paper.

### 7. Encrypted backups
- A script runs daily from a systemd timer, making a consistent copy of the Vaultwarden data and encrypting it with age before saving it to the server and copying it to the PC.
- The server holds only the public key, so it can create backups but cannot read them. The private key is stored off the server.
- Backup verification: I decrypted a backup, extracted it and confirmed the database is a valid SQLite file. This is not a full restoration into a running Vaultwarden.

## Security Measures

- **Authentication and access control:** key-only SSH, root login disabled, `MaxAuthTries 3`; vault signups closed and two-step login enabled; no docker group membership; Vaultwarden data folder restricted to root.
- **Network security:** UFW default deny, ports 22/80/443 open to 192.168.1.0/24 only; Vaultwarden bound to loopback and reachable only through Caddy; not exposed to the internet.
- **Encryption and certificates:** HTTPS using Caddy's private CA; root certificate verified by hash before installation.
- **Backups:** encrypted with a public key, so a compromised server cannot read them; private key kept off the server.
- **Maintenance:** unattended security updates; change workflow with a second session kept open, config validation before reload, and a documented rollback.

## Challenges 

### Challenges encountered

- **PC bypassing the Pi-hole:** `nslookup vault.home.arpa 192.168.1.5` worked, but the default lookup failed. Comparing the two showed the PC was asking an IPv6 DNS server advertised by the router, which returned "non-existent domain". I disabled IPv6 on the PC adapter and flushed the DNS cache.
- **Server unable to resolve its own vault name:** curl on the server failed with "Could not resolve host". resolvectl showed systemd-resolved using 1.1.1.1, which does not know private names. I added a `127.0.0.1 vault.home.arpa` entry to `/etc/hosts` rather than removing the public resolver.

## Screenshots & Evidence

### Network configuration

The Vaultwarden VM has a static address of `192.168.1.9/24` on `ens33`, a default route via the router at `192.168.1.1`, and working connectivity to the gateway.

![IP Address Configuration](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/IP%20addr.png)

![Routing Configuration](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/IP%20route.png)

![Ping test](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/Ping.png)

### SSH hardening

Password, keyboard-interactive and root logins are disabled in the effective SSH configuration. A password login attempt from the PC is refused with `Permission denied (publickey)`.

![SSH hardening](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/SSH%20Hardening.png)

![SSH Password Login Refused](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/SSH%20Password%20Refused.png)

### Firewall

UFW allows only SSH (22), HTTP (80) and HTTPS (443), and only from the home network (`192.168.1.0/24`).

![UFW firewall status](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/UFW%20Status.png)

### Container network isolation

The container is published on `127.0.0.1:8080` only. A connection to port 8080 from the PC times out, so the service is reachable only through the Caddy reverse proxy.

![Loopback binding on the server](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/Loopback.png)

![Port 8080 unreachable from the PC](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/Loopback%20binding.png)

### HTTPS access via local domain

The Vaultwarden web interface loads at `vault.home.arpa`, using the Pi-hole DNS record and the Caddy reverse proxy.

![Vaultwarden login page](https://raw.githubusercontent.com/Aziyah-Tech/Vaultwarden-Homelab/main/vault.home.arpa.png)
