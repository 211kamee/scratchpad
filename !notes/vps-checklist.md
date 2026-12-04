# VPS Setup Checklist

| # | Task | Status |
|---|------|--------|
| 1 | Update the system | Done |
| 2 | Create a non-root sudo user | Not done |
| 3 | Set up SSH keys and disable password login | Not done |
| 4 | Disable root SSH login | Not done |
| 5 | Enable firewall (ufw) | Done |
| 6 | Install fail2ban | Not done |
| 7 | Enable automatic security updates | Not done |
| 8 | Set timezone and hostname | Not done |
| 9 | Install nginx and get TLS certificate (certbot) | Done |
| 10 | Set up backups | Not done |
| 11 | Set up monitoring and logs | Not done |
| 12 | Keep secrets out of code and restrict file permissions | Not done |
| 13 | Test restores | Not done |
| 14 | Reject TLS handshakes for unknown hostnames (nginx default server) | Done |
| 15 | Configure hosting provider firewall and network rules (allow 22, 80, 443; block the rest) | Not done |
| 15 | Security List attached to the default subnet > Ingress: SSH (TCP 22) from anywhere, and ICMP for path discovery. > Egress: all traffic to anywhere. | Done |
