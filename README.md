**[Leer en español](README.es.md)**

# Cybersecurity home lab

This is a small virtual network to practise on without touching anybody else's. It has a firewall, an attacker's machine and a web server as the target. I put it together in VirtualBox in January 2026, as coursework for my systems administration degree (ASIR). The work only covers the build, so no attacks are documented.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-en-light-mobile.png">
  <img src="images/homelab-en-light.png" alt="pfSense sits between the internet, reached through VirtualBox NAT, and an isolated internal network called LAB-INT, 192.168.1.0/24, with two machines: Kali Linux and an Ubuntu web server with Apache, PHP, MariaDB and WordPress.">
</picture>

**[The write-up as I handed it in, with a screenshot of every step (PDF, in Spanish)](montajelaboratorio-fernandoirun.pdf)**

## Machines

- **pfSense**, `192.168.1.1/24`. Firewall, gateway and DHCP. WAN on `em0`, LAN on `em1`.
- **Kali Linux**, `.100` from DHCP. It plays an attacker who has already got into the network.
- **Ubuntu 24.04**, `.101` from DHCP. Apache, PHP 8.3, MariaDB 10.11 and WordPress.

DHCP hands out addresses from `.100` to `.200`. The internal network can only get out through pfSense, which does not let anything in from outside.

## Checking the network

Run these from Kali, in this order. The first one that fails shows where the problem is:

```bash
ip a                       # did DHCP give me an address?
ping -c 2 192.168.1.1      # do I reach the firewall?
ping -c 2 1.1.1.1          # do I get out through it?
ping -c 2 google.com       # do names resolve?
```

## The web server

```bash
apt update && apt upgrade -y
apt install apache2 php libapache2-mod-php php-mysql -y
apt install mariadb-server mariadb-client -y
```

WordPress gets its own database user, with permissions only on that database:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

It also has its own site in Apache:

```apache
<VirtualHost *:80>
        DocumentRoot /var/www/html/wordpress
        <Directory /var/www/html/wordpress>
                AllowOverride All
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

```bash
a2ensite wordpress && a2enmod rewrite && systemctl reload apache2
```

The last check is made from Kali: the WordPress installer opens at `http://192.168.1.101/wordpress`.

## Error with the character set

The first `CREATE DATABASE` failed with `ERROR 1115: Unknown character set: 'utf8_unicode_ci'`. I had written a collation where the character set goes. The line above has each one in its place, and it uses `utf8mb4`, which holds every character.

## Improvements

This is what I would change today:

- The installer opens at `/wordpress`, which means that Apache's default site is answering instead of mine: with no `ServerName`, Apache uses the first one it loads. With `a2dissite 000-default`, WordPress would be at `/`, on its own site.
- Kali and Ubuntu share a segment, so the traffic between them never goes through pfSense, and the firewall cannot see the attack or stop it. The web server should be on a third interface (a DMZ), with a rule only for port 80.
- I gave the whole WordPress folder to `www-data`, so a hole in a plugin could rewrite WordPress itself. Only `wp-content/uploads` needs to be writable.
- The passwords travel unencrypted. I would use HTTPS, even in here.

The passwords in the PDF were only used inside this lab. The database one is deliberately weak.
