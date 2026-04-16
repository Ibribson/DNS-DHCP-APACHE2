# DDA

## Overview

This repository contains a small network services project for Apache, DHCP, and DNS configuration. It's a lab or demo setup for hosting a website with basic Apache virtual hosting and authentication, a DHCP subnet, and BIND DNS zones.

## Repository Layout

- `Apache/`
  - `html/` - static website files and assets
  - `sites-available/` - Apache virtual host configuration files
- `DHCP/`
  - `dhcpd.conf` - ISC DHCP server configuration
- `DNS/`
  - `db.ibrahima.sn` - BIND forward zone file for `ibrahima.sn`
  - `named.conf.default-zones` - zone declarations for BIND

## What is Included

### Apache
- `Apache/html/index.html` - main webpage
- `Apache/html/styles.css` - page styling
- `Apache/html/topSecret/index.html` - secondary protected page
- `Apache/sites-available/ibrahima.conf` - Apache virtual host for `www.ibrahima.sn`
- `Apache/sites-available/topSecret` - placeholder config text

### DHCP
- `DHCP/dhcpd.conf` - DHCP configuration with a subnet for `172.16.20.0/24`

### DNS
- `DNS/db.ibrahima.sn` - DNS zone data for `ibrahima.sn`
- `DNS/named.conf.default-zones` - BIND zone definitions, including `ibrahima.sn`

## How to Use

### 1. Install required packages

On a Debian/Ubuntu system:

```bash
sudo apt update
sudo apt install apache2 isc-dhcp-server bind9
```

### 2. Deploy Apache site files

Copy website files from the repository into the Apache document root. The Apache config uses `/var/www/html/site` so create that directory first:

```bash
sudo mkdir -p /var/www/html/site/topSecret
sudo cp -r Apache/html/* /var/www/html/site/
sudo cp -r Apache/html/topSecret /var/www/html/site/
```

If the site files are already in `/var/www/html/site`, skip this step.

### 3. Install Apache site configuration

Copy the virtual host config into `sites-available` and enable it:

```bash
sudo cp Apache/sites-available/ibrahima.conf /etc/apache2/sites-available/ibrahima.conf
sudo a2ensite ibrahima.conf
sudo systemctl reload apache2
```

If you make changes to the config later, reload Apache again with:

```bash
sudo systemctl reload apache2
```

### 4. Set up Apache authentication for the protected directory

The config references `/etc/apache2/users` as the password file. Create it with `htpasswd`:

```bash
sudo htpasswd -c /etc/apache2/users username
```

For additional users, omit `-c`:

```bash
sudo htpasswd /etc/apache2/users otheruser
```

Then reload Apache:

```bash
sudo systemctl reload apache2
```

### 5. Configure DHCP

Install or copy `DHCP/dhcpd.conf` to `/etc/dhcp/dhcpd.conf`:

```bash
sudo cp DHCP/dhcpd.conf /etc/dhcp/dhcpd.conf
```

Validate the DHCP config if desired:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

Start or restart the DHCP service:

```bash
sudo systemctl enable isc-dhcp-server
sudo systemctl restart isc-dhcp-server
```

### 6. Configure DNS

Copy `DNS/db.ibrahima.sn` to the BIND zone directory and ensure `named.conf.default-zones` includes the zone definition. On Debian/Ubuntu, the default zone files are in `/etc/bind`:

```bash
sudo cp DNS/db.ibrahima.sn /etc/bind/db.ibrahima.sn
sudo cp DNS/named.conf.default-zones /etc/bind/named.conf.default-zones
```

Validate the zone file and BIND config:

```bash
sudo named-checkzone ibrahima.sn /etc/bind/db.ibrahima.sn
sudo named-checkconf /etc/bind/named.conf.default-zones
```

Restart the DNS service:

```bash
sudo systemctl enable bind9
sudo systemctl restart bind9
```

### 7. Verify services

- Apache: open `http://www.ibrahima.sn` or `http://<server-ip>` in a browser
- DHCP: check leases in `/var/lib/dhcp/dhcpd.leases`
- DNS: query the zone using `dig`

```bash
dig @127.0.0.1 www.ibrahima.sn
```

### Notes

- Adjust paths if your distribution uses a different Apache or BIND directory layout.
- The Apache site expects `www.ibrahima.sn` to resolve to your server, so update `/etc/hosts` or your DNS resolver in a test environment.
- The DNS zone file currently uses loopback addresses such as `127.0.0.1` and `127.0.0.2`; use real host IPs for production.
