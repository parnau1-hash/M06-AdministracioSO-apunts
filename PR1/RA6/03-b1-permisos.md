[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: a.1](02-a1-necessitat.md) · [Inici](README.md) · [Següent: c.1 →](04-c1-connectivitat.md)

# b.1 · Nivells de seguretat i permisos de cada recurs compartit

> **Què has de saber:** Decidir qui pot accedir a cada recurs compartit i amb quins permisos, aplicar-ho al servidor amb el mecanisme de cada sistema i demostrar-ho amb una prova positiva i una de negativa.

**Què demana la rúbrica:** *especifica i aplica els permisos d'accés a cada recurs compartit en xarxa de la infraestructura de l'empresa.*

Dues parts: **especificar** (una taula que diu qui hi pot entrar i què hi pot fer) i **aplicar** (la configuració real al servidor). La demostració bona sempre en té dues: **qui hi pot entrar ho aconsegueix** i **qui no hi ha d'entrar, no pot**.

## Els mecanismes de cada sistema

| Recurs | Capa 1: qui pot connectar-se | Capa 2: què hi pot fer |
|---|---|---|
| NFS al TrueNAS | **Allowed Hosts** de l'exportació (*Networks* i *Hosts*) | Permisos del dataset (POSIX/ACL), **Maproot** / **Mapall**, *Read-Only* |
| SMB a WS1 (`Software$`) | Permisos del **recurs compartit** | Permisos **NTFS** de la carpeta (guanya el més restrictiu) |
| Carpeta compartida de VirtualBox | Només la VM on està definida | *Només lectura* a VirtualBox; a Linux, grup `vboxsf` |
| TFTP d'US4 | Xarxa on escolta (Host-Only) | `tftpd-hpa --secure`: només el directori `/srv/tftp`, lectura |
| Web d'arrencada (US3, US4) | Xarxa on escolta | Permisos dels fitxers (`www-data` només llegeix) |

## Model de taula *[FICTÍCIA]*

| Recurs | Servidor | Qui hi accedeix | Permís | Mecanisme | Qui **no** hi accedeix (prova negativa) |
|---|---|---|---|---|---|
| NFS `BackUps` | TrueNAS | Proxmox (.100) i US1–US4 del grup | Lectura i escriptura (root es manté com a root) | *Hosts* + *Maproot* `root`/`wheel` | UD1, WC1 i qualsevol altre equip |
| `Software$` | WS1 | Usuaris autenticats del domini (WC1, UD1) | Lectura | Recurs: Usuaris autenticats → Lectura · NTFS: Lectura i execució | Usuari no autenticat; escriure-hi des de WC1 |
| `compartida` (VirtualBox) | Portàtil | UD1 (grup `vboxsf`) i WC1 | Lectura i escriptura | Carpeta de VirtualBox + grup | Un usuari d'UD1 fora de `vboxsf` |
| `/srv/tftp` | US4 | Clients PXE de la Host-Only | Lectura | `--secure` | Escriure-hi (`tftp put`) |

## Aplicar-ho: NFS

Al TrueNAS, *Shares → Unix (NFS) Shares* → l'exportació de `BackUps` → *Edit*:

- **Hosts:** l'IP del Proxmox i les d'US1–US4 de cada alumne a la interna (192.168.15X.**k**1–.**k**4). Si deixes *Networks* i *Hosts* buits, **hi pot entrar tothom**.
- **Maproot User** `root` i **Maproot Group** `wheel`: el root dels equips autoritzats escriu com a root (ho necessiten `vzdump` del Proxmox i el guió de còpies de la RA3, que s'executen com a root).
- **Read-Only**: desactivat (s'hi ha d'escriure).

Prova negativa, des d'UD1 (que no és a la llista):

```bash
sudo mount -t nfs 192.168.15X.101:/mnt/backups/BackUps /mnt/prova
# mount.nfs: access denied by server while mounting ...   ← és el resultat esperat
```

## Aplicar-ho: SMB a WS1

```powershell
Get-SmbShare -Name 'Software$' | Format-List Name, Path, Description
Get-SmbShareAccess -Name 'Software$'                       # permisos del recurs compartit
icacls C:\Software                                         # permisos NTFS de la carpeta
Grant-SmbShareAccess -Name 'Software$' -AccountName 'Authenticated Users' -AccessRight Read -Force   # com a la RA1
```

El nom del grup depèn de l'idioma del sistema (*Usuarios autentificados* en castellà). Per no dependre'n, `icacls` accepta el SID: `icacls C:\Software /grant "*S-1-5-11:(OI)(CI)RX"`.

Prova positiva i negativa des de WC1 (sessió d'un usuari normal del domini):

```powershell
Test-Path '\\ws1\Software$\7z-x64.msi'                     # True: pot llegir
New-Item '\\ws1\Software$\prova.txt'                       # Accés denegat: no pot escriure
```

## Errors habituals

- NFS sense *Hosts* ni *Networks*: obert a tota la xarxa, i el recurs conté **còpies amb secrets**.
- `Everyone` amb control total al recurs SMB «perquè funcioni».
- Confondre els permisos del recurs compartit amb els NTFS, o creure que el `$` protegeix.
- Demostrar només qui hi entra, sense la prova negativa.


---
[← Anterior: a.1](02-a1-necessitat.md) · [Inici](README.md) · [Següent: c.1 →](04-c1-connectivitat.md)
