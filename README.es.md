**[Read in English](README.md)**

# Laboratorio de ciberseguridad

Es una red virtual pequeña para hacer prácticas sin tocar la de otros, con un cortafuegos, una máquina que hace de atacante y un servidor web como objetivo. La monté en VirtualBox en enero de 2026, como trabajo de clase de ASIR. El trabajo es solo el montaje, así que no hay ataques documentados.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-es-light-mobile.png">
  <img src="images/homelab-es-light.png" alt="pfSense está entre internet, al que sale por el NAT de VirtualBox, y una red interna aislada llamada LAB-INT, 192.168.1.0/24, con dos máquinas: Kali Linux y un servidor web Ubuntu con Apache, PHP, MariaDB y WordPress.">
</picture>

**[El trabajo tal como lo entregué, con una captura de cada paso (PDF)](montajelaboratorio-fernandoirun.pdf)**

## Máquinas

- **pfSense**, `192.168.1.1/24`. Cortafuegos, puerta de enlace y DHCP. WAN en `em0`, LAN en `em1`.
- **Kali Linux**, `.100` por DHCP. Hace el papel de un atacante que ya ha entrado en la red.
- **Ubuntu 24.04**, `.101` por DHCP. Apache, PHP 8.3, MariaDB 10.11 y WordPress.

El DHCP reparte direcciones de la `.100` a la `.200`. La red interna solo puede salir por pfSense, que no deja entrar nada desde fuera.

## Comprobar la red

Se hace desde Kali y en este orden. La primera orden que falla indica dónde está el problema:

```bash
ip a                       # ¿me ha dado dirección el DHCP?
ping -c 2 192.168.1.1      # ¿llego al cortafuegos?
ping -c 2 1.1.1.1          # ¿salgo a través de él?
ping -c 2 google.com       # ¿se resuelven los nombres?
```

## El servidor web

```bash
apt update && apt upgrade -y
apt install apache2 php libapache2-mod-php php-mysql -y
apt install mariadb-server mariadb-client -y
```

WordPress tiene su propio usuario de base de datos, con permisos solo sobre la suya:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

También tiene su propio sitio en Apache:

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

La última comprobación se hace desde Kali: el instalador de WordPress se abre en `http://192.168.1.101/wordpress`.

## Error con el juego de caracteres

El primer `CREATE DATABASE` dio `ERROR 1115: Unknown character set: 'utf8_unicode_ci'`, porque había puesto una collation donde va el juego de caracteres. En la línea de arriba ya está cada cosa en su sitio, y con `utf8mb4`, que admite todos los caracteres.

## Mejoras

Esto es lo que cambiaría hoy:

- El instalador se abre en `/wordpress`, y eso quiere decir que está contestando el sitio por defecto de Apache y no el mío. Como no puse `ServerName`, Apache usa el primero que carga. Con `a2dissite 000-default`, WordPress quedaría en `/`, en su propio sitio.
- Kali y Ubuntu están en el mismo segmento, así que el tráfico entre las dos no pasa por pfSense y el cortafuegos no puede ver ni parar el ataque. Habría que poner el servidor web en una tercera interfaz (una DMZ), con una regla solo para el puerto 80.
- Le di la carpeta entera de WordPress a `www-data`, y con eso un fallo en un plugin podría reescribir el propio WordPress. Solo hace falta poder escribir en `wp-content/uploads`.
- Las contraseñas van sin cifrar. Pondría HTTPS, aunque sea un laboratorio.

Las contraseñas del PDF solo se usaron en este laboratorio, y la de la base de datos es débil a propósito.
