[← Anterior: d.2](04-d2-us1.md) · [Inici](README.md) · [Següent: d.3 →](06-d3-proxmox.md)

# d.2 · Serveis d'US2, US3 i US4

> **Què has de saber:** DNS secundari i proxy invers (US2), FOG, NFS i LAMP (US3), iPXE, TFTP, Apache i RADIUS (US4).

Aquestes tres màquines reben la IP per **reserva al DHCP d'US1** i fan servir US1 com a DNS i passarel·la. Per tant, **US1 ha d'estar aixecada abans** (per això va primera al Vagrantfile). Aquesta és la primera dependència que documentaràs a l'i.2.

## US2 · DNS secundari i NGINX com a proxy invers

### DNS secundari

US2 té una **còpia** de les zones d'US1, que rep per **transferència de zona** (AXFR). Si US1 cau, US2 continua responent. Segons l'esquema, a més, ha de ser secundari de les zones dels **companys del grup**.

`/etc/bind/named.conf.local` a US2:

```text
zone "xxx.yyy" {
    type secondary;                       // en versions antigues: type slave;
    primaries { 192.168.6X.11; };         // en versions antigues: masters { ... };
    file "/var/lib/bind/db.xxx.yyy";      // BIND hi ha de poder escriure
};
zone "6X.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.6X.11; };
    file "/var/lib/bind/db.192.168.6X";
};
// Zona d'un company del grup (cal que el seu primari permeti la transferència a la IP d'US2)
// zone "<zona_company>" { type secondary; primaries { <IP_US1_company>; }; file "/var/lib/bind/db.<zona_company>"; };
```

El fitxer de la zona secundària va a `/var/lib/bind/` perquè l'usuari `bind` hi pot escriure (a `/etc/bind/` no, i AppArmor tampoc ho permet).

```bash
sudo named-checkconf && sudo systemctl enable --now named
sudo ls -l /var/lib/bind/                       # han d'aparèixer els fitxers de zona
dig @192.168.6X.12 xxx.yyy SOA +short           # el serial ha de ser el mateix que a US1
journalctl -u named | grep -i transfer          # "transfer of 'xxx.yyy/IN' from ...: Transfer completed"
```

### NGINX com a proxy invers

Un **proxy invers** rep les peticions web dels clients i les passa a un servidor intern. Així el client només veu US2, i US2 decideix on va cada petició.

`/etc/nginx/sites-available/pr1-proxy`:

```text
server {
    listen 80;
    server_name www.xxx.yyy;
    location / {
        proxy_pass http://192.168.6X.11;          # Apache d'US1
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    location /lamp/ {
        proxy_pass http://192.168.6X.13/;         # Apache + PHP d'US3
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/pr1-proxy /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t                                     # comprova la sintaxi
sudo systemctl enable nginx && sudo systemctl reload nginx
ps -o pid,ppid,user,cmd -C nginx                  # un procés master (root) i workers (www-data)
```

El **procés mestre** d'NGINX s'executa com a root (necessita obrir el port 80) i els **workers** com a `www-data`: és un bon exemple de mínim privilegi i de relació pare-fill per a la memòria.

## US3 · FOG, client NFS i Apache2 + MariaDB + PHP

### LAMP i phpinfo()

```bash
sudo apt-get install -y apache2 mariadb-server php libapache2-mod-php php-mysql
echo '<?php phpinfo();' | sudo tee /var/www/html/info.php
sudo systemctl enable --now apache2 mariadb
curl -s http://localhost/info.php | grep -m1 -o 'PHP Version [0-9.]*'
sudo mysql -e "SELECT VERSION();"
```

[C] Quan ja ho hagis comprovat, esborra o protegeix `info.php`: mostra molta informació del servidor.

### Client NFS cap al TrueNAS

```bash
sudo apt-get install -y nfs-common
showmount -e <IP_TRUENAS>                         # quins recursos exporta
sudo mkdir -p /mnt/backups
echo '<IP_TRUENAS>:/mnt/<pool>/BackUps /mnt/backups nfs defaults,_netdev,nofail 0 0' | sudo tee -a /etc/fstab
sudo mount -a && df -h /mnt/backups
```

`_netdev` diu a systemd que és un disc de xarxa (s'ha de muntar després que la xarxa estigui a punt) i `nofail` evita que la VM es quedi encallada a l'arrencada si el TrueNAS no hi és. El TrueNAS és al CPD: com arriba el portàtil fins allà ho heu de concretar amb el professorat. Aquesta és una dependència **entre entorns** per a l'i.2.

### Servidor FOG

**FOG** és un servidor per capturar i desplegar imatges de disc per xarxa. Fa servir Apache, MariaDB, PHP, TFTP i NFS: per això conviu amb el LAMP. S'instal·la amb l'script oficial (interactiu, triga una estona):

```bash
sudo apt-get install -y git
git clone https://github.com/FOGProject/fogproject.git ~/fogproject
cd ~/fogproject/bin && sudo ./installfog.sh
```

Respostes importants: tipus d'instal·lació **Normal**, interfície **la de la Host-Only**, **no** instal·lar el DHCP de FOG (el DHCP és el d'US1). En acabar, obre `http://<IP_US3>/fog/management` i completa l'actualització de la base de dades. Com que l'instal·lador és interactiu, a la provisió de Vagrant pots deixar els paquets previs i documentar la instal·lació del FOG a part. Perquè UD1 arrenqui contra FOG, la seva reserva al DHCP d'US1 porta `next-server <IP_US3>;` i `filename "ipxe.efi";` (o `undionly.kpxe` si arrenca en mode BIOS).

## US4 · iPXE, TFTP, Apache i RADIUS

L'objectiu és que **UD2**, una VM **sense disc**, arrenqui un Puppy Linux per la xarxa:

```mermaid
sequenceDiagram
    participant UD2 as UD2 (sense disc)
    participant US1 as US1 · DHCP
    participant US4 as US4 · TFTP + Apache
    UD2->>US1: DHCPDISCOVER (soc la MAC de UD2)
    US1-->>UD2: IP .40 + next-server US4 + filename ipxe.efi
    UD2->>US4: TFTP: descarrega ipxe.efi
    Note over UD2: s'executa iPXE i torna a demanar DHCP
    UD2->>US1: DHCP (user-class = iPXE)
    US1-->>UD2: filename http://US4/boot.ipxe
    UD2->>US4: HTTP: script iPXE, nucli i initrd del Puppy
    Note over UD2: arrenca el Puppy en memòria
```

### TFTP

```bash
sudo apt-get install -y tftpd-hpa ipxe
sudo cp /usr/lib/ipxe/ipxe.efi /usr/lib/ipxe/undionly.kpxe /srv/tftp/
ls -l /srv/tftp/
grep -E 'TFTP_(DIRECTORY|ADDRESS)' /etc/default/tftpd-hpa   # /srv/tftp i :69
sudo systemctl enable --now tftpd-hpa
```

El paquet `ipxe` d'Ubuntu porta els carregadors ja compilats. L'esquema diu que **`ipxe.efi`** ha d'estar a l'**arrel** del TFTP (arrencada UEFI); `undionly.kpxe` és per si la VM arrenca en mode BIOS.

### Apache amb els fitxers d'arrencada

A `/var/www/html/` hi van els fitxers que indica l'esquema (`index.html`, `real_boot_script.php.html` i la carpeta del Puppy, que us facilitarà el professorat). Un script iPXE mínim, `/var/www/html/boot.ipxe`, té aquest aspecte (els noms del nucli i de l'initrd depenen de la versió del Puppy):

```text
#!ipxe
dhcp
kernel http://192.168.6X.14/puppy/vmlinuz
initrd http://192.168.6X.14/puppy/initrd.gz
boot
```

### Opcions del DHCP d'US1 per a UD2

A `dhcpd.conf` d'US1 (basat en la guia d'ipxe.org que enllaça l'esquema):

```text
option client-arch code 93 = unsigned integer 16;

host ud2 {
  hardware ethernet <MAC_UD2>;
  fixed-address 192.168.6X.40;
  next-server 192.168.6X.14;                       # US4
  if exists user-class and option user-class = "iPXE" {
    filename "http://192.168.6X.14/boot.ipxe";     # segona volta: ja és iPXE
  } elsif option client-arch != 00:00 {
    filename "ipxe.efi";                           # UEFI
  } else {
    filename "undionly.kpxe";                      # BIOS
  }
}
```

### RADIUS amb autenticació local

```bash
sudo apt-get install -y freeradius freeradius-utils
```

Afegeix un usuari de prova al principi de `/etc/freeradius/3.0/users`:

```text
alumne1  Cleartext-Password := "<contrasenya_de_prova>"
```

```bash
sudo freeradius -C                                  # comprova la configuració
sudo systemctl enable freeradius && sudo systemctl restart freeradius
radtest alumne1 <contrasenya_de_prova> localhost 0 testing123   # ha de dir Access-Accept
```

`testing123` és el secret per defecte del client `localhost` (a `clients.conf`). No posis contrasenyes reals a la memòria.

## Què has de lliurar

- Els scripts `us2.sh`, `us3.sh` i `us4.sh` i els seus fitxers de configuració.
- Per a cada màquina, la taula de serveis amb unitat, port, procés i usuari, i `systemctl is-enabled` + `is-active`.
- La configuració del DHCP d'US1 per a UD2 (i UD1 si feu FOG).

---
[← Anterior: d.2](04-d2-us1.md) · [Inici](README.md) · [Següent: d.3 →](06-d3-proxmox.md)
