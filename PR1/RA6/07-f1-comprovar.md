[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: e.2](06-e2-nfs-truenas.md) · [Inici](README.md) · [Següent: g.1 →](08-g1-virtualbox.md)

# f.1 · Comprovar el funcionament de tots els serveis de compartició

> **Què has de saber:** Provar cada servei de compartició des d'un client, preferentment d'un altre sistema operatiu, i distingir «el servei està engegat» de «el servei funciona per a qui el fa servir».

**Què demana la rúbrica:** *comprova el funcionament de tots els serveis instal·lats.*

Que un servei estigui **actiu al servidor** no vol dir que **funcioni per al client**: el tallafoc, el DNS, els permisos o el camí poden fallar pel camí. La prova bona es fa **des del client que el fa servir** i, si pot ser, des d'un **sistema diferent** del servidor.

## Una prova per servei *[FICTÍCIA]*

| Servei | Des de | Prova | Resultat esperat |
|---|---|---|---|
| NFS `BackUps` | US3 (Ubuntu) | `findmnt /mnt/copies` · `touch /mnt/copies/prova-us3` | Muntat (nfs/nfs4) i es pot escriure |
| NFS `BackUps` | Proxmox | `pvesm status` | `truenas-copies` *active* |
| NFS (negativa) | UD1 | `sudo mount -t nfs <IP_TRUENAS>:/mnt/backups/BackUps /mnt/prova` | *access denied by server* |
| SMB `Software$` | WC1 (Windows) | `Test-Path '\\ws1\Software$\7z-x64.msi'` | `True` |
| SMB `Software$` | UD1 (Linux) | `smbclient '//ws1.grupX.xxx.yyy/Software$' --use-kerberos=required -c ls` | Llista amb `7z-x64.msi` |
| SYSVOL | WC1 | `gpresult /r` (o `dir \\grupX.xxx.yyy\SYSVOL`) | GPO aplicades |
| Carpeta de VirtualBox | UD1 i WC1 | `ls /media/sf_compartida` · `dir \\VBOXSVR\compartida` | Hi ha els fitxers del portàtil |
| Portapapers | Portàtil ↔ VM | Copiar i enganxar en tots dos sentits | Funciona en tots dos sentits |
| `/vagrant` | US1 | `ls /vagrant` | El Vagrantfile i els playbooks |
| TFTP | UD1 o el portàtil | `tftp 192.168.6X.14 -c get ipxe.efi` (paquet `tftp-hpa`) | Es descarrega el fitxer |
| HTTP d'arrencada | WC1 o UD1 | `curl -I http://192.168.6X.14/` | `HTTP/1.1 200 OK` |

## SMB des de Linux: la prova heterogènia

UD1 és al domini (RA1), així que pot llegir la carpeta del WS1 amb **Kerberos**, sense escriure cap contrasenya:

```bash
sudo apt install -y smbclient            # client SMB de Samba
kinit apuig@GRUPX.XXX.YYY                # tiquet de Kerberos (si no en tens de l'inici de sessió)
smbclient '//ws1.grupX.xxx.yyy/Software$' --use-kerberos=required -c 'ls'
smbclient -L ws1.grupX.xxx.yyy --use-kerberos=required   # llista els recursos (els que acaben en $ no surten)
```

O al gestor de fitxers d'Ubuntu: *Altres ubicacions → Connecta al servidor* → `smb://ws1.grupX.xxx.yyy/Software$`.

## NFS des de Windows (opcional)

Windows 11 i Windows Server porten un **client NFS** (només **NFSv3**) com a característica opcional:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName ServicesForNFS-ClientOnly, ClientForNFS-Infrastructure   # Windows 11
mount.exe -o anon \\<IP_SERVIDOR>\mnt\<pool>\<dataset> N:
```

Al PR1, **WC1 no ha de poder muntar l'NFS de còpies** (b.1). Si ho vols provar, fes-ho amb un altre dataset de proves, mai obrint el de les còpies.

## Errors habituals

- Mirar l'estat al servidor (`systemctl status`, la web) i donar-ho per bo.
- Provar des del mateix servidor (`localhost` sempre funciona).
- Deixar-se els serveis que no passen per la xarxa (portapapers, carpetes de VirtualBox).


---
[← Anterior: e.2](06-e2-nfs-truenas.md) · [Inici](README.md) · [Següent: g.1 →](08-g1-virtualbox.md)
