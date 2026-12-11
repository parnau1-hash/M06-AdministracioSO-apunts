[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: g.2](09-g2-nfs-copies.md) · [Inici](README.md) · Següent →

# h.1 · Documentar la configuració dels serveis de compartició

> **Què has de saber:** Escriure una fitxa per a cada servei de compartició (servidor, recurs, clients, permisos, opcions, com es munta i com es comprova) perquè un altre tècnic el pugui tornar a crear.

**Què demana la rúbrica:** *documenta la configuració dels serveis instal·lats a la infraestructura informàtica de l'empresa.*

La pregunta que ha de respondre la documentació: **si demà es perd el TrueNAS (o el WS1), un company podria refer el recurs i tornar-hi a connectar els clients només amb el que has escrit?** Una captura sense explicació no respon aquesta pregunta.

## Una fitxa per recurs

Model per a l'NFS de còpies *[FICTÍCIA]*:

| Camp | NFS `BackUps` |
|---|---|
| Servidor | TrueNAS (VM `<VMID>` del Proxmox del grup X), 192.168.15X.101, web `https://192.168.15X.101` |
| Emmagatzematge | Disc SCSI de 10 GB (`serial=BACKUPS01`) → pool `backups` (stripe, **sense redundància**) → dataset `BackUps` (Generic) |
| Ruta exportada | `/mnt/backups/BackUps` |
| Clients autoritzats (*Hosts*) | 192.168.15X.100 (Proxmox), 192.168.15X.11–.14, .21–.24… (US1–US4 de cada alumne) |
| Permisos | Lectura i escriptura · *Maproot* `root`/`wheel` · usuaris normals: només lectura |
| Servei | NFS (v3 i v4), *Start Automatically* |
| Clients configurats | Proxmox: emmagatzematge `truenas-copies` (contingut VZDump) · US1–US4: `/mnt/copies` a `/etc/fstab` (`_netdev,nofail,x-systemd.automount`) |
| Com es comprova | `showmount -e 192.168.15X.101` · `pvesm status` · `findmnt /mnt/copies` · prova negativa des d'UD1 |
| Qui el fa servir | RA3 g.1 (còpies de les VM) i RA3 d.2 (còpies del programari) |
| Riscos | Sense redundància; 10 GB per a tot el grup; conté secrets → només equips autoritzats |

Fes el mateix per a `Software$` (camí `C:\Software`, permisos del recurs i NTFS, GPO que el fa servir), la carpeta compartida de VirtualBox i els serveis d'arrencada.

## Bones pràctiques

- **Text + configuració + prova:** cada fitxa diu què s'ha fet, mostra la configuració (captura o sortida d'ordre) i acaba amb la prova que funciona.
- **Coherència:** les rutes, les IP i els noms de la fitxa han de ser exactament els que hi ha muntats.
- **Sense secrets:** cap contrasenya ni clau a la documentació.
- **Les decisions també es documenten:** per què un sol disc, per què *Maproot*, per què aquests clients.

## Errors habituals

- Captures sense cap text.
- Rutes o adreces que no coincideixen amb la configuració real.
- Documentar només l'NFS i oblidar-se dels altres serveis de compartició.


---
[← Anterior: g.2](09-g2-nfs-copies.md) · [Inici](README.md) · Següent →
