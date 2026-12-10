[← Anterior: d.1](04-d1-vagrant-maquines.md) · [Inici](README.md) · [Següent: g.1 →](06-g1-copies-proxmox.md)

# d.2 · Còpies periòdiques del programari instal·lat

> **Què has de saber:** Planificar i fer còpies automàtiques de la llista de paquets, la configuració i les dades d'US1–US4, amb retenció i prova de restauració.

L'apartat d.2 demana **planificar i fer** còpies de seguretat **periòdiques** del programari instal·lat. *[PENDENT DE CONFIRMAR]* Els materials ho concreten així: a **US1–US4**, cada dia, una còpia de **què hi ha instal·lat** (llista de paquets) i de **com està configurat** (`/etc` i les dades de cada servei), en un lloc **fora de la VM**, amb **retenció** i amb una **prova de restauració**.

## Què es copia i per què

Amb el Vagrantfile pots refer la màquina, però les còpies et permeten recuperar **l'estat real** (una zona DNS que has canviat a mà, una base de dades de FOG amb clients registrats) i saber exactament què hi havia.

| Màquina | Què copiar | Per què |
|---|---|---|
| Totes | `dpkg --get-selections` i `apt-mark showmanual` | La llista de programari: es pot reinstal·lar el mateix |
| Totes | `/etc` | Tota la configuració |
| US1 | `/var/www`, `/var/lib/dhcp/dhcpd.leases` | Web, informes de Webalizer i concessions |
| US2 | `/var/lib/bind` | Còpia de les zones secundàries |
| US3 | Bolcat de la base de dades `fog` (`mysqldump`) i `/opt/fog/.fogsettings` | Clients i imatges registrats a FOG (les imatges, no: són massa grans) |
| US4 | `/srv/tftp`, `/var/www/html` (sense els fitxers grans de Puppy) | Fitxers d'arrencada per xarxa |

## On es desen

L'esquema diu que el TrueNAS té un disc **«NFS Drive» (backups)**: el destí bo és el recurs NFS de còpies del TrueNAS (RA6), muntat a `/mnt/copies`. Hi arribes per la xarxa interna, gràcies al pont br0 d'US1.

Quan treballes a casa (sense CPD), el guió desa la còpia a `/vagrant/copies`, que és una carpeta **del portàtil** (la carpeta del projecte): és fora de la VM i sobreviu a `vagrant destroy`. Ho deixa escrit al registre perquè sàpigues que aquella còpia no és al TrueNAS.

Muntatge de l'NFS (a `/etc/fstab`, el posa Ansible):

```text
<IP_TRUENAS>:/mnt/<pool>/BackUps  /mnt/copies  nfs  _netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=10  0  0
```

`nofail` i `x-systemd.automount` fan que la VM arrenqui igualment si el TrueNAS no hi és.

## El guió

`/usr/local/sbin/copia-programari.sh` (el mateix per a les quatre màquines; cada una copia els seus directoris):

```bash
#!/usr/bin/env bash
# Còpia del programari instal·lat i la seva configuració (RA3 d.2)
set -euo pipefail
HOST=$(hostname -s)
DATA=$(date +%F_%H%M)
RETENCIO=7                                   # dies que es guarden les còpies

# 1) Destí: l'NFS del TrueNAS si respon; si no, la carpeta del projecte al portàtil
#    (ls activa el muntatge automàtic; findmnt comprova que de veritat és l'NFS)
if timeout 20 ls /mnt/copies/ >/dev/null 2>&1 && findmnt -t nfs,nfs4 /mnt/copies >/dev/null; then
    BASE=/mnt/copies
else
    BASE=/vagrant/copies
    logger -t copia-programari "NFS no disponible: copio a $BASE (portàtil)"
fi
DESTI="$BASE/$HOST/$DATA"
mkdir -p "$DESTI"

# 2) Programari instal·lat
dpkg --get-selections > "$DESTI/paquets.txt"
apt-mark showmanual   > "$DESTI/paquets-manuals.txt"

# 3) Configuració i dades de cada servei
DIRS="/etc"
case "$HOST" in
    us1) DIRS="$DIRS /var/www /var/lib/dhcp" ;;
    us2) DIRS="$DIRS /var/lib/bind" ;;
    us3) if command -v mysqldump >/dev/null; then
             mysqldump --single-transaction fog > "$DESTI/fog.sql" || logger -t copia-programari "AVÍS: sense bolcat de la BD fog"
         fi ;;
    us4) DIRS="$DIRS /srv/tftp /var/www/html" ;;
esac
EXISTEIXEN=""
for d in $DIRS; do [ -e "$d" ] && EXISTEIXEN="$EXISTEIXEN $d"; done   # només els directoris que hi són
# tar retorna 1 si un fitxer canvia mentre el copia (p. ex. un registre): ho acceptem; 2 o més és un error
tar --exclude='*.sfs' --exclude='*.iso' -czf "$DESTI/config.tar.gz" $EXISTEIXEN 2>/dev/null || [ $? -eq 1 ]
sha256sum "$DESTI"/* > "$DESTI/SHA256SUMS"   # per comprovar després que la còpia no està malmesa

# 4) Retenció: esborrar les còpies de més de RETENCIO dies (NOMÉS d'aquesta màquina)
find "$BASE/$HOST" -mindepth 1 -maxdepth 1 -type d -mtime +"$RETENCIO" -print -exec rm -rf {} +

logger -t copia-programari "Còpia feta a $DESTI ($(du -sh "$DESTI" | cut -f1))"
```

Coses a fixar-s'hi:

- `set -euo pipefail`: si una ordre falla (i no l'hem previst), el guió s'atura (i el `systemctl` mostrarà *failed*), en lloc de continuar fent una còpia incompleta.
- La retenció fa servir `find ... -print`: abans d'activar el `-exec rm`, prova-la només amb `-print` per veure què esborraria.
- `sha256sum` permet comprovar la integritat abans de restaurar.
- US3: perquè `mysqldump` funcioni com a root sense contrasenya, el guió s'executa com a root (MariaDB d'Ubuntu autentica root pel *socket*).

## El timer

```ini
# /etc/systemd/system/copia-programari.service
[Unit]
Description=Còpia del programari instal·lat (RA3 d.2)
After=network-online.target remote-fs.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/copia-programari.sh
```

```ini
# /etc/systemd/system/copia-programari.timer
[Unit]
Description=Còpia diària del programari (RA3 d.2)

[Timer]
OnCalendar=daily
Persistent=true
RandomizedDelaySec=10min

[Install]
WantedBy=timers.target
```

- `Persistent=true`: el portàtil no està engegat a mitjanit, així que la còpia es fa **en engegar-lo** l'endemà. Aquí sí que és el que volem (a diferència de l'apagada de b.1).
- `RandomizedDelaySec=10min`: les quatre VM no copien exactament alhora.

## Desplegar-ho a les quatre màquines amb Ansible

En lloc de copiar els fitxers a mà quatre vegades, el **playbook comú** d'Ansible (pàgina *Ansible*) ho fa a totes alhora:

```yaml
# ansible/comu.yml (fragment)
- name: Còpies periòdiques del programari (d.2)
  hosts: all
  become: true
  tasks:
    - name: Paquet client NFS
      ansible.builtin.apt: { name: nfs-common, state: present }
    - name: Punt de muntatge de l'NFS de còpies
      ansible.posix.mount:
        path: /mnt/copies
        src: "{{ truenas_ip }}:{{ truenas_export }}"
        fstype: nfs
        opts: _netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=10
        state: present
    - name: Guió de còpia
      ansible.builtin.copy: { src: /vagrant/ansible/fitxers/copia-programari.sh, dest: /usr/local/sbin/, mode: "0750" }
    - name: Unitats de systemd
      ansible.builtin.copy: { src: "/vagrant/ansible/fitxers/{{ item }}", dest: /etc/systemd/system/, mode: "0644" }
      loop: [copia-programari.service, copia-programari.timer]
    - name: Timer habilitat i en marxa
      ansible.builtin.systemd: { name: copia-programari.timer, enabled: true, state: started, daemon_reload: true }
```

## Comprovar-ho

```bash
systemctl list-timers copia-programari.timer      # NEXT i LAST
sudo systemctl start copia-programari.service     # una còpia ara, per provar
journalctl -t copia-programari -n 3               # "Còpia feta a /mnt/copies/us1/2026-12-10_1730 (1,2M)"
ls -l /mnt/copies/$(hostname -s)/                 # una carpeta per còpia
```

Des d'US1, a les quatre alhora: `ansible all -a "systemctl list-timers copia-programari.timer --no-pager"`.

## Restaurar (la prova que la còpia serveix)

**Un fitxer de configuració** (per exemple, la zona DNS d'US1):

```bash
D=/mnt/copies/us1/<data>
cd "$D" && sha256sum -c SHA256SUMS               # tot OK
mkdir -p /tmp/rest && tar -xzf config.tar.gz -C /tmp/rest etc/bind/db.xxx.yyy
diff /tmp/rest/etc/bind/db.xxx.yyy /etc/bind/db.xxx.yyy
```

**El programari** en una màquina nova (després de `vagrant destroy` + `vagrant up`):

```bash
sudo dpkg --set-selections < "$D/paquets.txt"
sudo apt-get update && sudo apt-get -y dselect-upgrade
```

**La base de dades de FOG** (US3): `sudo mysql fog < /mnt/copies/us3/<data>/fog.sql`.

## Opcional: WS1 amb el Programador de tasques

Si vols copiar també WS1 (no ho demana la rúbrica): una tasca setmanal que executi `Backup-GPO -All -Path \\<servidor>\copies\ws1` o `wbadmin start systemstatebackup -backupTarget:E: -quiet`, creada amb el Programador de tasques (pàgina de teoria).

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| Les còpies desapareixen amb `vagrant destroy` | Es desaven dins de la VM | Destí fora de la VM: NFS o `/vagrant/copies` |
| La còpia «es fa» però no és al TrueNAS | NFS no disponible: s'ha copiat a `/vagrant/copies` | El guió ho deixa al registre; comprova `findmnt /mnt/copies` i el TrueNAS |
| El servei queda *failed* | Una ordre ha fallat (`set -e`) | `journalctl -u copia-programari.service` |
| El disc de còpies s'omple | Sense retenció | `RETENCIO` i el `find` del guió |
| `mysqldump: Access denied` | S'executa sense root | Servei com a root (per defecte) |

## Què has de lliurar

- El guió, el `.service` i el `.timer`, i com els has desplegat a les quatre màquines (playbook).
- `systemctl list-timers` i `journalctl -t copia-programari` de les quatre (millor amb una sola ordre `ansible all`).
- El llistat de còpies amb data al destí i la prova que la retenció funciona.
- Una **restauració**: un fitxer de configuració i, si pots, la llista de paquets en una màquina nova.

---
[← Anterior: d.1](04-d1-vagrant-maquines.md) · [Inici](README.md) · [Següent: g.1 →](06-g1-copies-proxmox.md)
