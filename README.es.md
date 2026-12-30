**[Read in English](README.md)**

# Laboratorio de ciberseguridad

Tres máquinas en VirtualBox: un cortafuegos pfSense, un Kali que hace de atacante y un Ubuntu con WordPress, que es el objetivo. Lo monté en enero de 2026 para un trabajo de clase de ASIR. El trabajo era solo montarlo, ataques no hay.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-es-light-mobile.png">
  <img src="images/homelab-es-light.png" alt="pfSense entre internet y la red interna LAB-INT, donde están Kali Linux y el servidor web Ubuntu.">
</picture>

**[El trabajo tal como lo entregué, con una captura de cada paso (PDF)](montajelaboratorio-fernandoirun.pdf)**

## La red

La WAN de pfSense es `em0` y va por el NAT de VirtualBox. La LAN es `em1`, con la `192.168.1.1/24`, y ahí están Kali y Ubuntu, en una red interna (LAB-INT) que solo sale a internet por pfSense y en la que desde fuera no entra nada. El DHCP reparte de la `.100` a la `.200`.

Para comprobarla, desde Kali pruebo primero el gateway, luego una IP pública y después la resolución DNS:

```bash
ip a                       # ¿me ha dado dirección el DHCP?
ping -c 2 192.168.1.1      # ¿llego al cortafuegos?
ping -c 2 1.1.1.1          # ¿salgo a través de él?
ping -c 2 google.com       # ¿se resuelven los nombres?
```

## El servidor web

Es un Ubuntu 24.04 con Apache, PHP 8.3 y MariaDB 10.11. WordPress no entra en la base de datos como root, tiene su usuario:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

La primera vez puse una collation donde iba el juego de caracteres y MariaDB me devolvió un error 1115. En el trabajo lo conté en una línea: «Da error así que arreglo la parte del código errónea». La contraseña que se ve en el PDF es malísima a propósito y solo se usó aquí.

Y este es el sitio de Apache:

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

No le puse `ServerName` y el que contestaba era el sitio por defecto de Apache. Se nota en las capturas, porque el instalador se abre en `/wordpress` y no en la raíz. Con `a2dissite 000-default` se arregla.

## Lo que cambiaría hoy

Pondría HTTPS, que ahora las contraseñas van sin cifrar, y a `www-data` le dejaría escribir solo en `wp-content/uploads`. Le di la carpeta entera, y con un fallo en un plugin se puede reescribir todo WordPress.

Lo otro es la red. En el trabajo escribí que con pfSense iba a poder «controlar y monitorizar todo el tráfico», y luego metí al atacante y al servidor en la misma red, así que lo que pasa entre ellos el cortafuegos ni lo ve. El servidor tendría que ir en otra interfaz, en una DMZ, con el puerto 80 abierto y nada más.
