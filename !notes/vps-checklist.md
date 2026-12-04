# 🖥️ VPS Setup Checklist

> Ubuntu VPS hardening and setup notes. Replace `deploy`, `server_ip`, and `example.com` with your own values.
>
> ⚠️ **Golden rule:** keep your current SSH session open until you've confirmed a _new_ login still works after you change SSH, firewall, or network settings.

**Legend:** ✅ Done · ⬜ To do

| #   | Status | Task                                                                          | Phase      |
| --- | :----: | ----------------------------------------------------------------------------- | ---------- |
| 1   |   ✅   | [Cloud security list: SSH + ICMP](#1-cloud-security-list)                     | 🌐 Network |
| 2   |   ⬜   | [Open web ports at the provider: 80, 443](#2-open-web-ports-at-the-provider)  | 🌐 Network |
| 3   |   ✅   | [Update the packages](#3-update-the-packages)                                 | 📦 System  |
| 4   |   ⬜   | [Enable automatic package updates](#4-automatic-package-updates)              | 📦 System  |
| 5   |   ⬜   | [Regular system release upgrades](#5-release-upgrades)                        | 📦 System  |
| 6   |   ⬜   | [Set timezone and hostname](#6-timezone-and-hostname)                         | 📦 System  |
| 7   |   ✅   | [Create a non-root sudo user](#7-non-root-sudo-user)                          | 🔐 Access  |
| 8   |   ⬜   | [SSH keys, disable password and root login](#8-ssh-keys-and-lockdown)         | 🔐 Access  |
| 9   |   ✅   | [Enable firewall (ufw)](#9-firewall-ufw)                                      | 🔐 Access  |
| 10  |   ⬜   | [Install fail2ban](#10-fail2ban)                                              | 🔐 Access  |
| 11  |   ⬜   | [Terminal multiplexer (tmux / screen)](#11-tmux)                              | 🔐 Access  |
| 12  |   ✅   | [Install nginx (mainline from nginx.org)](#12-nginx)                          | 🌍 Web     |
| 13  |   ✅   | [TLS certificate with certbot](#13-tls-with-certbot)                          | 🌍 Web     |
| 14  |   ✅   | [Reject unknown hostnames (default server)](#14-reject-unknown-hostnames)     | 🌍 Web     |
| 15  |   ⬜   | [Keep secrets out of code, restrict permissions](#15-secrets-and-permissions) | 🛠️ Ops     |
| 16  |   ⬜   | [Set up backups](#16-backups)                                                 | 🛠️ Ops     |
| 17  |   ⬜   | [Set up monitoring and logs](#17-monitoring-and-logs)                         | 🛠️ Ops     |

---

## 🌐 Network

### 1. Cloud security list

The security list attached to the default subnet (in the cloud console):

| Direction | Protocol | Port | Source / Destination | Why                      |
| --------- | -------- | ---- | -------------------- | ------------------------ |
| Ingress   | TCP      | 22   | `0.0.0.0/0`          | SSH                      |
| Ingress   | ICMP     | —    | `0.0.0.0/0`          | Path MTU discovery, ping |
| Egress    | All      | All  | `0.0.0.0/0`          | Outbound traffic         |

> 💡 If you have a static home IP, set the SSH source to `your_ip/32` instead of `0.0.0.0/0`.

### 2. Open web ports at the provider

Traffic passes **two** firewalls: the provider's (security list / security group) and the server's own (ufw / iptables). Open ports 80 and 443 in both.

**At the provider:** add ingress rules to the security list:

| Direction | Protocol | Port | Source      |
| --------- | -------- | ---- | ----------- |
| Ingress   | TCP      | 80   | `0.0.0.0/0` |
| Ingress   | TCP      | 443  | `0.0.0.0/0` |

Leave everything else closed.

**On the server:** some cloud images (e.g., Oracle Cloud Ubuntu) ship with preloaded iptables rules that drop everything except SSH. Check:

```bash
sudo iptables -L INPUT -n --line-numbers
```

If you see a `REJECT` rule above where 80/443 would match, insert allow rules before it and save them:

```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save
```

> Replace `6` with the line number of the `REJECT` rule.

Verify from your local machine:

```bash
curl -I http://example.com
nc -zv server_ip 443
```

---

## 📦 System

### 3. Update the packages

```bash
sudo apt update && sudo apt upgrade -y
```

Reboot if the system asks for it:

```bash
[ -f /var/run/reboot-required ] && sudo reboot
```

### 4. Automatic package updates

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

Optional: reboot automatically at night when an update needs it. Edit `/etc/apt/apt.conf.d/50unattended-upgrades`:

```
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
```

Test it without changing anything:

```bash
sudo unattended-upgrade --dry-run --debug
```

### 5. Release upgrades

Moves to a new Ubuntu release (e.g., 24.04 → 26.04). Back up first ([#16](#16-backups)).

```bash
sudo do-release-upgrade -c   # -c: check only, shows if a new release is available
sudo do-release-upgrade      # run the upgrade (do this inside tmux, see #11)
```

### 6. Timezone and hostname

```bash
sudo timedatectl set-timezone Asia/Kolkata
sudo hostnamectl set-hostname my-hostname
```

Add the new hostname to `/etc/hosts` so `sudo` doesn't complain:

```
127.0.1.1 my-hostname
```

Verify with `timedatectl` and `hostnamectl`.

---

## 🔐 Access

### 7. Non-root sudo user

Create the user and give it sudo rights:

```bash
sudo adduser deploy
sudo usermod -aG sudo deploy
```

Copy your existing public key to it:

```bash
sudo mkdir -p /home/deploy/.ssh
sudo cp ~/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Test from your local machine **before** closing your session:

```bash
ssh -i ~/.ssh/id_ed25519 deploy@server_ip
```

**What changes for root:**

- Root no longer logs in over SSH (`PermitRootLogin no`), so you log in as `deploy`.
- Run admin commands with `sudo` instead of logging in as root.
- Root still exists locally. Use `sudo -i` if you need a root shell.

### 8. SSH keys and lockdown

Sets up key login, then disables password login and root login.

**1. Generate a key pair (on your local machine):**

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

**2. Copy the public key to the server:**

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@server_ip
```

**3. Test key login before disabling passwords:**

```bash
ssh -i ~/.ssh/id_ed25519 deploy@server_ip
```

**4. Disable password and root login (on the server):**

Put your settings in a drop-in file. Files in `sshd_config.d/` are read first, and the first value set wins:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
```

**5. Validate and restart:**

```bash
sudo sshd -t && sudo systemctl restart ssh
```

**6. Confirm the effective settings:**

```bash
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|kbdinteractive'
```

<details>
<summary>Flags explained</summary>

| Command / flag          | Meaning                                                   |
| ----------------------- | --------------------------------------------------------- |
| `ssh-keygen -t ed25519` | `-t` sets the key type. ed25519 is modern, short, secure. |
| `-C "comment"`          | Adds a label so you can identify the key later.           |
| `ssh-copy-id -i <file>` | `-i` picks which public key to copy.                      |
| `ssh -i <file>`         | `-i` picks which private key to use for login.            |
| `sshd -t`               | Tests the config for syntax errors without restarting.    |
| `sshd -T`               | Prints the effective config after all files are merged.   |
| `systemctl restart ssh` | Applies the new settings.                                 |

</details>

### 9. Firewall (ufw)

Allow SSH **first** so you don't lock yourself out:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

| Command          | Meaning                                    |
| ---------------- | ------------------------------------------ |
| `default deny`   | Block all incoming traffic unless allowed. |
| `allow OpenSSH`  | Opens port 22.                             |
| `enable`         | Turns the firewall on, including at boot.  |
| `status verbose` | Shows the rules and default policies.      |

Allow web traffic:

```bash
sudo ufw allow 80,443/tcp
```

> 💡 The `'Nginx Full'` app profile only exists with Ubuntu's nginx package. With the nginx.org package ([#12](#12-nginx)), use the port numbers above.

### 10. fail2ban

Bans IPs that fail login too many times.

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
```

Create a local config (don't edit `jail.conf`, updates overwrite it):

```bash
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
backend = systemd

[sshd]
enabled  = true
port     = ssh
maxretry = 5
findtime = 10m
bantime  = 1h
```

Apply and check:

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Unban an IP (e.g., if you locked yourself out):

```bash
sudo fail2ban-client set sshd unbanip 1.2.3.4
```

### 11. tmux
> `screen` works too: `screen -S main`, detach with `Ctrl+a` then `d`, reattach with `screen -r main`.

Keeps your commands running if the SSH connection drops.

```bash
sudo apt install tmux -y
```

| Action                      | Command / keys              |
| --------------------------- | --------------------------- |
| Start a named session       | `tmux new -s main`          |
| Detach (leave it running)   | `Ctrl+b` then `d`           |
| List sessions               | `tmux ls`                   |
| Reattach                    | `tmux attach -t main`       |
| New window                  | `Ctrl+b` then `c`           |
| Next / previous window      | `Ctrl+b` then `n` / `p`     |
| Split vertical / horizontal | `Ctrl+b` then `%` / `"`     |
| Kill session                | `tmux kill-session -t main` |

Tip: attach to your session, or create it if it doesn't exist:

```bash
tmux new -A -s main
```


---

## 🌍 Web

### 12. nginx

Installs the latest mainline nginx from the official nginx.org repo instead of Ubuntu's older package.

**1. Add the official nginx.org repo:**

```bash
sudo apt install -y curl gnupg2 ca-certificates lsb-release
curl -fsSL https://nginx.org/keys/nginx_signing.key | sudo gpg --dearmor -o /usr/share/keyrings/nginx-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] http://nginx.org/packages/mainline/ubuntu $(lsb_release -cs) nginx" | sudo tee /etc/apt/sources.list.d/nginx.list
```

**2. Pin nginx.org so it wins over Ubuntu's package:**

```bash
echo -e "Package: *\nPin: origin nginx.org\nPin-Priority: 900" | sudo tee /etc/apt/preferences.d/99nginx
```

**3. Refresh and check the candidate:**

```bash
sudo apt update
apt-cache policy nginx
```

The `Candidate` line should show a newer version (e.g., 1.29.x) with `nginx.org` listed under it.

**4. Install and start:**

```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
nginx -v
```

> 💡 The nginx.org package uses `/etc/nginx/conf.d/*.conf`, not `sites-available` / `sites-enabled`.

**Everyday commands:**

```bash
sudo nginx -t                  # test config
sudo systemctl reload nginx    # apply config without dropping connections
```

**Basic reverse-proxy site** (`/etc/nginx/conf.d/example.com.conf`):

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 13. TLS with certbot

Requires DNS `A`/`AAAA` records pointing to the server, and port 80 open ([#2](#2-open-web-ports-at-the-provider), [#9](#9-firewall-ufw)).

**1. Install certbot (snap is the recommended method):**

```bash
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

**2. Get a certificate and let certbot edit the nginx config:**

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

**3. Confirm auto-renewal works:**

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

Certificates are stored in `/etc/letsencrypt/live/example.com/`.

### 14. Reject unknown hostnames

Stops nginx from serving your site (or exposing your certificate) to requests for hostnames you don't host, such as scanners hitting the raw IP.

Create `/etc/nginx/conf.d/00-default.conf`:

```nginx
# HTTP: close the connection without a response
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 444;
}

# HTTPS: refuse the TLS handshake (nginx 1.19.4+)
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
}
```

Remove the package's sample site, then test and reload:

```bash
sudo rm /etc/nginx/conf.d/default.conf
sudo nginx -t && sudo systemctl reload nginx
```

Verify. Both should fail or return nothing:

```bash
curl -vk https://server_ip
curl -v http://server_ip
```

---

## 🛠️ Ops

### 15. Secrets and permissions

**Rules:**

- Never commit secrets (API keys, DB passwords, tokens). Add `.env` to `.gitignore`.
- Store secrets in a file only the app user can read.
- Run each app as its own non-root user.

**Create an app user and a protected env file:**

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin myapp
sudo mkdir -p /etc/myapp
sudo nano /etc/myapp/.env
sudo chown -R myapp:myapp /etc/myapp
sudo chmod 700 /etc/myapp
sudo chmod 600 /etc/myapp/.env
```

**Load it in a systemd service** (`/etc/systemd/system/myapp.service`):

```ini
[Unit]
Description=My App
After=network.target

[Service]
User=myapp
Group=myapp
WorkingDirectory=/home/myapp/app
EnvironmentFile=/etc/myapp/.env
ExecStart=/usr/bin/node server.js
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
```

**Permission cheat sheet:**

| Mode  | Use for                              |
| ----- | ------------------------------------ |
| `600` | Secrets, private keys, `.env`        |
| `644` | Public config and static files       |
| `700` | Private directories (e.g., `~/.ssh`) |
| `755` | Public directories and executables   |

Find world-writable files in your app directory:

```bash
sudo find /home/myapp -perm -o+w -type f
```

### 16. Backups

Follow the **3-2-1 rule**: 3 copies, on 2 types of storage, 1 off-site.

**Layer 1: provider snapshots.** In the cloud console, enable a scheduled boot/block volume backup policy. This gives you a full-disk restore point.

**Layer 2: file backups with restic** (encrypted, deduplicated, off-site):

```bash
sudo apt install restic -y
```

Store the repo location and password in `/root/.restic.env`, then `sudo chmod 600 /root/.restic.env`:

```bash
export RESTIC_REPOSITORY="sftp:user@backup-host:/backups/vps"
export RESTIC_PASSWORD="a-long-random-password"
```

> Restic also supports S3-compatible storage (Backblaze B2, Cloudflare R2, OCI Object Storage, etc.). Keep a copy of the password somewhere safe: without it, the backups can't be restored.

Initialize once, then run a backup:

```bash
sudo bash -c 'source /root/.restic.env && restic init'
sudo bash -c 'source /root/.restic.env && restic backup /etc /home /var/www'
```

**Schedule it daily** with `sudo crontab -e`:

```cron
0 3 * * * . /root/.restic.env && restic backup /etc /home /var/www --quiet && restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune --quiet
```

**Databases:** dump before backing up, for example:

```bash
sudo -u postgres pg_dump mydb > /var/backups/mydb.sql
```

**Test restores regularly.** An untested backup isn't a backup:

```bash
sudo bash -c 'source /root/.restic.env && restic snapshots'
sudo bash -c 'source /root/.restic.env && restic restore latest --target /tmp/restore-test'
```

### 17. Monitoring and logs

**Quick health checks:**

| What            | Command                                          |
| --------------- | ------------------------------------------------ |
| CPU / memory    | `htop` (install: `sudo apt install htop`)        |
| Memory          | `free -h`                                        |
| Disk usage      | `df -h`                                          |
| Large folders   | `sudo ncdu /` (install: `sudo apt install ncdu`) |
| Open ports      | `sudo ss -tulpn`                                 |
| Failed services | `systemctl --failed`                             |
| Uptime / load   | `uptime`                                         |

**Logs with journalctl:**

```bash
journalctl -u nginx -f                 # follow a service's logs
journalctl -u ssh --since "1 hour ago" # recent SSH activity
journalctl -p err -b                   # errors since last boot
```

**nginx logs:**

```bash
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```

**Stop logs from filling the disk.** Cap the journal size in `/etc/systemd/journald.conf`:

```ini
SystemMaxUse=500M
```

```bash
sudo systemctl restart systemd-journald
```

> Files in `/var/log` are rotated automatically by `logrotate` (`/etc/logrotate.d/`).

**Uptime alerts:** use an external checker so you're notified when the server goes down, for example UptimeRobot, Better Stack, or a self-hosted Uptime Kuma on a _different_ machine.

**Optional dashboard:** [Netdata](https://www.netdata.cloud/) shows real-time CPU, memory, disk, network, and nginx metrics. Keep its port closed and access it through an SSH tunnel:

```bash
ssh -L 19999:localhost:19999 deploy@server_ip
# then open http://localhost:19999
```
