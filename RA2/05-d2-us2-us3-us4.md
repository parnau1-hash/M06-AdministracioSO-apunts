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

#### Secundari de les zones dels companys

Cada company té el seu portàtil amb les mateixes IP que tu a la Host-Only (192.168.6X.11…), així que no hi pots arribar per aquesta xarxa. Hi arribes per la **xarxa Bridge de l'aula**: el seu US1 té una IP de l'aula a l'adaptador Bridge (`enp0s10`, vegeu el client NFS a la pàgina d'US3) i el teu US2 hi surt a través del teu US1, que emmascara per la Bridge.

1. **El company**, al seu US1: afegeix la IP de la seva Bridge a `listen-on` i permet la transferència a la IP de la Bridge del **teu** US1 (és l'adreça amb què arriben les teves peticions, perquè US1 emmascara):
   `allow-transfer { 192.168.6X.12; <IP_BRIDGE_US1_TEVA>; };` i `also-notify { 192.168.6X.12; <IP_BRIDGE_US1_TEVA>; };`
2. **Tu**, al teu US2: una zona secundària per a cada company, amb el seu nom de zona i la IP de la Bridge del seu US1:
   `zone "<xxx.yyy_company>" { type secondary; primaries { <IP_BRIDGE_US1_COMPANY>; }; file "/var/lib/bind/db.<xxx.yyy_company>"; };`
3. Comprova-ho: `dig @192.168.6X.12 <xxx.yyy_company> SOA +short` ha de donar el mateix serial que el primari del company.

Si les IP de l'aula són dinàmiques, demaneu una reserva o torneu a comprovar-les abans de la demostració.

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

`_netdev` diu a systemd que és un disc de xarxa (s'ha de muntar després que la xarxa estigui a punt) i `nofail` evita que la VM es quedi encallada a l'arrencada si el TrueNAS no hi és. El TrueNAS és al CPD i el portàtil hi arriba per la **xarxa Bridge de l'aula**. US3 no té adaptador Bridge: hi arriba a través d'US1, que és la seva passarel·la. Per això, a US1 l'adaptador Bridge (`enp0s10`) ha de tenir IP de l'aula i US1 ha d'emmascarar també per aquesta interfície:

```bash
# A US1: IP de l'aula per DHCP a la Bridge, sense ruta per defecte (la ruta per defecte continua sent la NAT)
sudo tee /etc/netplan/61-pr1-bridge.yaml >/dev/null <<'YAML'
network:
  version: 2
  ethernets:
    enp0s10:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
YAML
sudo chmod 600 /etc/netplan/61-pr1-bridge.yaml
sudo netplan apply
ip -br a show enp0s10                       # ha de tenir una IP de la xarxa de l'aula
sudo iptables -t nat -A POSTROUTING -o enp0s10 -j MASQUERADE
sudo netfilter-persistent save
# Si el TrueNAS és en una altra xarxa del CPD, afegeix la ruta cap a ella per la passarel·la de l'aula:
# sudo ip route add <XARXA_CPD> via <PASSARELLA_AULA> dev enp0s10   (i fes-la persistent a 61-pr1-bridge.yaml amb routes:)
```

Després, des d'US3, `ping -c2 <IP_TRUENAS>` i `tracepath <IP_TRUENAS>` (el primer salt ha de ser US1). El professorat us donarà la IP del TrueNAS i us dirà si cal la ruta cap al CPD. Aquesta és una dependència **entre entorns** per a l'i.2: si US1 no té IP a la Bridge, US3 no munta el disc.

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

L'esquema demana que l'Apache d'US4 tingui `index.html`, `real_boot_script.php.html` i **Puppy 9.5**. **Els has de crear tu.** Tot va a `provision/fitxers/us4/www/`, que `us4.sh` copia a `/var/www/html/` (així el `vagrant destroy` no ho esborra). La cadena és: el DHCP d'US1 dona `boot.ipxe` → aquest fa `chain` a `real_boot_script.php.html` → aquest carrega el nucli i l'initrd de Puppy.

A `us4.sh`, la part de l'Apache és aquesta:

```bash
apt-get install -y apache2
cp -r /vagrant/provision/fitxers/us4/www/. /var/www/html/
systemctl enable --now apache2
```

**1. `boot.ipxe`**, el primer script (és el que diu el DHCP d'US1):

```text
#!ipxe
echo PR1 - UD2 ha arrencat per xarxa des d'US4
echo Adreca IP: ${net0/ip}   Servidor: ${next-server}
sleep 5
chain --autofree http://192.168.6X.14/real_boot_script.php.html || shell
```

**2. `real_boot_script.php.html`**, el menú d'arrencada. És un script d'iPXE encara que acabi en `.php.html`: iPXE només mira que la primera línia sigui `#!ipxe`. Sense accents, perquè la consola d'iPXE no els mostra bé:

```text
#!ipxe
# PR1 - US4 - Script real d'arrencada per xarxa. El llegeix iPXE, no un navegador.
# Sense accents: la consola d'iPXE no els mostra be.
set servidor http://192.168.6X.14
menu PR1 - Arrencada per xarxa des d'US4
item puppy   Puppy Linux 9.5 (en memoria)
item shell   Consola d'iPXE
item reboot  Reiniciar
choose --default puppy --timeout 15000 opcio && goto ${opcio}

:puppy
echo Carregant el nucli i l'initrd de Puppy (uns 400 MB, pot trigar un minut)...
kernel ${servidor}/puppy/vmlinuz initrd=initrd.gz pfix=ram
initrd ${servidor}/puppy/initrd.gz
boot || goto error

:shell
shell

:reboot
reboot

:error
echo No s'ha pogut arrencar Puppy. Revisa /var/www/html/puppy a US4.
shell
```

`pfix=ram` diu a Puppy que no busqui cap disc (UD2 no en té). `initrd=initrd.gz` cal quan UD2 arrenca en mode UEFI.

**3. `index.html`**, una pàgina per a persones (UD2 no la llegeix). Serveix per comprovar des d'un navegador d'UD1 que US4 publica els fitxers:

```html
<!DOCTYPE html>
<html lang="ca">
<head><meta charset="utf-8"><title>PR1 · US4 · Arrencada per xarxa</title></head>
<body>
<h1>US4 · Servidor d'arrencada per xarxa del PR1</h1>
<p>Aquesta pàgina és per a persones. UD2 no la llegeix: iPXE carrega directament l'script.</p>
<ul>
  <li><a href="boot.ipxe">boot.ipxe</a>: primer script, el que dona el DHCP d'US1.</li>
  <li><a href="real_boot_script.php.html">real_boot_script.php.html</a>: menú d'arrencada.</li>
  <li><a href="puppy/">puppy/</a>: nucli (vmlinuz) i initrd de Puppy Linux 9.5.</li>
</ul>
<p>TFTP: ipxe.efi (UEFI) i undionly.kpxe (BIOS) a l'arrel de /srv/tftp.</p>
</body>
</html>
```

**4. Puppy 9.5.** Puppy no sap baixar per HTTP els seus fitxers de sistema (`.sfs`), així que els poses **dins de l'initrd** (un initrd «gros», d'uns 400 MB). Baixa la ISO de **FossaPup64 9.5** de [puppylinux.com](https://puppylinux.com/), desa-la a `provision/fitxers/us4/fossapup64-9.5.iso` i fes aquest script, `provision/fitxers/us4/fer-puppy.sh`:

```bash
#!/usr/bin/env bash
# US4 · Prepara Puppy Linux 9.5 per arrencar per xarxa.
# Fa un initrd "gros": hi posa a dins els fitxers .sfs del sistema, perquè Puppy
# no sap baixar-los per HTTP. Només cal executar-lo UNA vegada.
set -euo pipefail
F=/vagrant/provision/fitxers/us4
ISO=$F/fossapup64-9.5.iso          # canvia el nom si la teva ISO es diu diferent
DEST=$F/www/puppy
TMP=$(mktemp -d)

apt-get install -y cpio file
mkdir -p /mnt/puppy "$DEST"
mount -o loop,ro "$ISO" /mnt/puppy
ls -lh /mnt/puppy                  # vmlinuz, initrd.gz i diversos .sfs

cp /mnt/puppy/vmlinuz "$DEST/"
cd "$TMP"
if file -L /mnt/puppy/initrd.gz | grep -qi xz; then
  xzcat /mnt/puppy/initrd.gz | cpio -id
else
  zcat /mnt/puppy/initrd.gz | cpio -id
fi
cp /mnt/puppy/*.sfs .
find . | cpio -o -H newc | gzip -1 > "$DEST/initrd.gz"

cd /
umount /mnt/puppy
rm -rf "$TMP"
ls -lh "$DEST"                     # vmlinuz (uns MB) i initrd.gz (uns 400 MB)
```

Executa'l **una vegada** i torna a provisionar:

```bash
vagrant ssh us4 -c "sudo bash /vagrant/provision/fitxers/us4/fer-puppy.sh"
vagrant provision us4
curl -I http://192.168.6X.14/puppy/initrd.gz     # des d'una altra VM: 200 OK i un Content-Length gran
```

UD2 necessita com a mínim **2 GB de RAM**, perquè Puppy s'executa sencer en memòria. La demo 7 fa tot això pas a pas.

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
