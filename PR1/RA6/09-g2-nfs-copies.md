[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: g.1](08-g1-virtualbox.md) · [Inici](README.md) · [Següent: h.1 →](10-h1-documentacio.md)

# g.2 · Accedir a l'NFS del TrueNAS per gestionar les còpies de seguretat

> **Què has de saber:** Muntar l'NFS BackUps des del Proxmox i des d'un Linux de manera persistent, i fer-hi les operacions de gestió de les còpies (llistar, comprovar, restaurar, esborrar) amb els permisos previstos.

**Què demana la rúbrica:** *accedeix al recurs NFS de TrueNAS per tal de gestionar els fitxers de còpia de seguretat.*

L'NFS que has creat a l'[e.2](06-e2-nfs-truenas.md) és el destí de les còpies de la **RA3**: les de les VM del CPD (Proxmox, `vzdump`) i les del programari d'US1–US4. Aquí es tracta d'**arribar-hi** des dels sistemes que el fan servir, que el muntatge **torni sol** després de reiniciar i de **gestionar** les còpies.

## Des del Proxmox

**Web:** *Centre de dades → Emmagatzematge → Afegeix → NFS* (valors *[FICTÍCIA]*):

| Camp | Valor (exemple) |
|---|---|
| ID | `truenas-copies` (el nom que fa servir la RA3) |
| Servidor | `192.168.15X.101` |
| Export | `/mnt/backups/BackUps` (es tria de la llista si el TrueNAS respon) |
| Contingut | **Fitxer de còpia VZDump** |

**Ordres** (shell del node):

```bash
pvesm add nfs truenas-copies --server 192.168.15X.101 --export /mnt/backups/BackUps --content backup
pvesm status                       # truenas-copies ... active
ls /mnt/pve/truenas-copies/dump/   # Proxmox el munta sol a /mnt/pve/<ID>
```

El Proxmox torna a muntar l'emmagatzematge sol quan arrenca: no cal `fstab`.

## Des d'un Linux (US3, o US1–US4)

L'esquema posa US3 com a **client NFS** del TrueNAS. A la RA3 (d.2), Ansible ja deixa el muntatge a `/etc/fstab` d'US1–US4; si el fas a mà:

```bash
sudo apt install -y nfs-common
sudo mkdir -p /mnt/copies
echo '192.168.15X.101:/mnt/backups/BackUps  /mnt/copies  nfs  _netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=10  0  0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
ls /mnt/copies ; findmnt /mnt/copies
```

| Opció | Què fa |
|---|---|
| `_netdev` | És un sistema de fitxers de xarxa: s'ha de muntar quan ja hi ha xarxa |
| `nofail` | Si el TrueNAS no respon, la VM **arrenca igualment** (sense, es queda penjada) |
| `x-systemd.automount` | Es munta la primera vegada que algú entra a `/mnt/copies` |
| `x-systemd.mount-timeout=10` | No s'espera més de 10 s |

**Persistència:** `sudo reboot` i, en tornar, `ls /mnt/copies` ha de funcionar.

## Gestionar les còpies

| Operació | Proxmox | Linux (US3) |
|---|---|---|
| Llistar | *Emmagatzematge `truenas-copies` → Còpies de seguretat* · `pvesm list truenas-copies` | `ls -lh /mnt/copies/dump/ /mnt/copies/us*/` |
| Espai | Resum de l'emmagatzematge · `pvesm status` | `df -h /mnt/copies` · `du -sh /mnt/copies/*` |
| Integritat | Restauració de prova a un ID nou | `sha256sum -c` dels fitxers de la RA3 d.2 |
| Restaurar | Selecciona la còpia → **Restaura** (a un **ID nou**, `--unique`) | `tar -xf <còpia> -C /tmp/restaura` d'una còpia del programari |
| Protegir | Còpia → **Protegeix** (la retenció no l'esborra) | — |
| Esborrar | Còpia → **Elimina** (o la retenció `keep-last`) | `rm` d'una còpia **antiga** del teu equip, mai de les dels altres |

L'espai és de **10 GB per a tot el grup** (RA3): mira-ho abans de fer còpies noves i esborra les que sobren amb criteri.

## Permisos

Recorda la regla de [b.1](03-b1-permisos.md): només els equips autoritzats munten el recurs, i dins d'ells, només root (i qui fa les còpies) hi hauria d'escriure. Un usuari normal d'US3 no ha de poder esborrar les còpies:

```bash
ls -ld /mnt/copies /mnt/copies/dump
touch /mnt/copies/prova-usuari      # com a usuari normal: Permission denied (correcte)
```

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| L'emmagatzematge del Proxmox surt amb un interrogant | TrueNAS aturat, export canviat o xarxa | `pvesm status`, `showmount -e`, `nc -zv <IP> 2049` |
| La VM es penja en arrencar | `fstab` sense `nofail` i TrueNAS aturat | Opcions de la taula; arreglar-ho des de la consola |
| *Permission denied* com a root | Sense *Maproot* al TrueNAS | e.2, pas 4 |
| Els fitxers surten com a `nobody` o amb números | UID/GID diferents entre client i servidor | Normal amb `sec=sys`; per això *Maproot* |
| `Stale file handle` | S'ha tornat a crear el dataset amb el recurs muntat | `umount -f` i tornar a muntar |


---
[← Anterior: g.1](08-g1-virtualbox.md) · [Inici](README.md) · [Següent: h.1 →](10-h1-documentacio.md)
