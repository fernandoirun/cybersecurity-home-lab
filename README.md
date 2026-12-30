**[Leer en español](README.es.md)**

# Cybersecurity home lab

I built this in VirtualBox in January 2026, as coursework for my systems administration degree (ASIR). There's a pfSense firewall, a Kali that plays the attacker, and an Ubuntu with WordPress as the target. The work was only the build, so you won't find any attacks in here.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-en-light-mobile.png">
  <img src="images/homelab-en-light.png" alt="pfSense between the internet and the internal network LAB-INT, where Kali Linux and the Ubuntu web server are.">
</picture>

**[The write-up I handed in, with a screenshot of every step (PDF, in Spanish)](montajelaboratorio-fernandoirun.pdf)**

## Network

Kali and Ubuntu are on an internal network called LAB-INT. pfSense is their only way out and it lets nothing in from outside. The WAN is `em0`, the LAN is `em1` with `192.168.1.1/24`, and DHCP gives out addresses from `.100` to `.200`.

From Kali I go one step further each time, and if one fails I know where to look:

```bash
ip a                       # did DHCP give me an address?
ping -c 2 192.168.1.1      # do I reach the firewall?
ping -c 2 1.1.1.1          # do I get out through it?
ping -c 2 google.com       # do names resolve?
```

## WordPress

Ubuntu 24.04 with Apache, PHP 8.3 and MariaDB 10.11. WordPress has its own user in the database:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

The first time I put a collation where the character set goes and MariaDB gave me error 1115. My write-up covers it in one line: "It gives an error, so I fix the wrong part of the code". You can also see the database password in the PDF, which is terrible on purpose and was only used here.

This is the Apache site:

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

I never set the `ServerName`, so the one answering is Apache's default site and the installer opens at `/wordpress`. With `a2dissite 000-default` it would open at `/`.

## What I'd change today

In the write-up I said I could "control and monitor all the traffic" with pfSense, but I put the attacker and the server on the same network and the firewall never sees what goes on between them. The server should be on another interface, a DMZ, with only port 80 open.

I also gave the whole WordPress folder to `www-data`, and with that a hole in a plugin can rewrite WordPress itself, when `wp-content/uploads` is enough. And I'd use HTTPS, right now the passwords travel in plain text.
