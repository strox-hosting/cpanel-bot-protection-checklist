# Offshore cPanel & Linux VPS Hardening Checklist

A lightweight checklist for blocking aggressive AI crawlers, headless scrapers, and brute-force traffic on cPanel shared hosting and Linux VPS servers.

## 1. Block Unwanted Bots in `.htaccess` (cPanel)

```apache
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{HTTP_USER_AGENT} (GPTBot|CCBot|Bytespider|ClaudeBot|AhrefsBot|SemrushBot) [NC]
RewriteRule .* - [F,L]
</IfModule>
```

## 2. Basic Linux VPS SSH Hardening

1. Disable root password login in `/etc/ssh/sshd_config` (`PasswordAuthentication no`).
2. Enable `ufw` or `nftables` allowing only SSH, HTTP (80), and HTTPS (443).
3. Install `fail2ban` to auto-ban repeated failed SSH attempts.
4. Keep unattended security upgrades enabled.

## Resources

- Hosted & maintained by [Strox.pw](https://strox.pw)
- Privacy-focused [No-KYC Romania Linux VPS](https://strox.pw/vps)
- Offshore cPanel comparison: [GreenBullet.su Alternative](https://strox.pw/greenbullet-alternative)
