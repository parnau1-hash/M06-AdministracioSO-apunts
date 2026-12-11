[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

# Resum · PR1 · RA6 · Integració de sistemes operatius lliures i propietaris

[Inici](README.md)

Aquest resum recull en poques pàgines el que has de saber i fer a la RA6. Per a cada apartat tens el detall a la [wiki](README.md).

## La idea en un paràgraf

La RA6 és fer **conviure i compartir recursos** els sistemes lliures (Ubuntu, Proxmox, TrueNAS) i propietaris (Windows Server 2025, Windows 11) del PR1. Has de saber **per què** hi ha de tots dos (a.1), comprovar que **es veuen** per adreça, per nom i per port (c.1), fer l'inventari dels **serveis que comparteixen recursos** (d.1), crear al TrueNAS el recurs **NFS «BackUps» de 10 GB** (e.2) i fer-lo servir des del Proxmox i des d'un Linux per **gestionar les còpies** de la RA3 (g.2), posar **permisos** a cada recurs i demostrar-los amb una prova positiva i una de negativa (b.1), **provar tots els serveis** des dels clients (f.1), fer funcionar el **portapapers i les carpetes de VirtualBox** en tots dos sentits (g.1) i **documentar-ho** tot (h.1). La regla: **compartit ≠ accessible ≠ amb els permisos correctes ≠ persistent ≠ documentat**.

## Apartats, què fer i com comprovar-ho

| Apartat | Què has de fer | Comprovació principal |
|---|---|---|
| a.1 | Justificar per què cada servei és al sistema on és i quins requisits d'interoperabilitat hi ha | Taula servei · sistema · per què · alternativa, amb el teu projecte |
| b.1 | Permisos de cada recurs compartit, especificats i aplicats | Taula + configuració + prova **positiva i negativa** |
| c.1 | Matriu de connectivitat entre nodes de sistemes diferents i registre d'incidències | `ping`, `resolvectl query`, `nc -zv` · `Test-NetConnection -Port` |
| d.1 | Inventari dels serveis de compartició: servidor, clients, utilitat, port | Taula completa i coherent amb el que hi ha muntat |
| e.2 | Disc de 10 GB → pool → dataset `BackUps` → NFS amb *Hosts* i *Maproot* → servei automàtic | `showmount -e` · `mount -t nfs` · reiniciar el TrueNAS i tornar-ho a provar |
| f.1 | Una prova de cada servei des del client que el fa servir | NFS, SMB (també des de Linux), TFTP, HTTP, carpetes de VirtualBox |
| g.1 | Guest Additions, portapapers **bidireccional** i carpeta compartida a UD1 i a WC1 | Copiar i enganxar i un fitxer **en tots dos sentits**, a totes dues VM |
| g.2 | NFS al Proxmox (`truenas-copies`) i a un Linux (`/mnt/copies`, persistent) i gestió de les còpies | `pvesm status` · `findmnt /mnt/copies` després de reiniciar · llistar, restaurar, esborrar |
| h.1 | Una fitxa per recurs compartit | Un company podria refer el recurs amb la fitxa |

L'**e.1** (LUN iSCSI al TrueNAS) està **anul·lat** aquest curs: no es fa, i tampoc els iniciadors iSCSI de WS1 i WC1 de l'esquema.

## Conceptes clau

| Concepte | En una frase |
|---|---|
| Escenari heterogeni | Sistemes de famílies diferents que cooperen: necessiten DNS comú, hora sincronitzada i ports oberts. |
| NFS | Compartició de directoris d'Unix. NFSv4: un sol port, el 2049/TCP. |
| `sec=sys` | El servidor es creu l'UID del client: per això cal limitar quins equips el munten. |
| root_squash / Maproot | Què passa amb el root del client al servidor (per defecte, passa a `nobody`). |
| Pool i dataset | El pool agrupa discos; el dataset és el que es comparteix (mai l'arrel del pool). |
| SMB | Compartició de Windows (445/TCP). A Linux: `smbclient`, `mount -t cifs`, Samba. |
| Recurs compartit vs NTFS | S'apliquen tots dos i guanya el més restrictiu. El `$` amaga, no protegeix. |
| iSCSI | Comparteix un disc sencer (blocs), no fitxers. Anul·lat aquest curs. |
| Guest Additions | Controladors dins la VM: portapapers, carpetes, resolució. Mateixa versió que VirtualBox. |
| `vboxsf` | Grup de Linux que pot entrar a les carpetes compartides (`/media/sf_*`). |
| `_netdev`, `nofail` | Opcions de `fstab` perquè un NFS es munti amb xarxa i no pengi l'arrencada. |

## Ordres que has de conèixer

```bash
showmount -e <IP_TRUENAS>                              # exportacions NFS
sudo mount -t nfs <IP_TRUENAS>:/mnt/backups/BackUps /mnt/prova
findmnt /mnt/copies ; df -h /mnt/copies                # està muntat? quant espai?
pvesm add nfs truenas-copies --server <IP_TRUENAS> --export /mnt/backups/BackUps --content backup
pvesm status ; pvesm list truenas-copies               # Proxmox
smbclient '//ws1.grupX.xxx.yyy/Software$' --use-kerberos=required -c ls
nc -zv <IP> 2049 ; nmap -p 22,53,445,2049,3389 192.168.6X.10-14
resolvectl query ws1.grupX.xxx.yyy ; timedatectl
sudo usermod -aG vboxsf $USER ; ls /media/sf_compartida
VBoxManage modifyvm "UD1" --clipboard-mode=bidirectional
VBoxManage sharedfolder add "UD1" --name=compartida --hostpath="C:\VM\compartida" --automount
```

```powershell
Test-NetConnection ws1 -Port 445 ; Resolve-DnsName us1.xxx.yyy
Get-SmbShare ; Get-SmbShareAccess -Name 'Software$' ; icacls C:\Software
Test-Path '\\ws1\Software$\7z-x64.msi'
dir \\VBOXSVR\compartida
```

## Els errors més freqüents

1. Compartir l'NFS **sense *Hosts*** (obert a tothom) quan hi ha còpies amb secrets.
2. Compartir l'arrel del pool en lloc del dataset.
3. Servei NFS sense *Start Automatically*: desapareix en reiniciar el TrueNAS.
4. `fstab` sense `nofail`: la VM es penja si el TrueNAS no hi és.
5. Fer només la prova positiva dels permisos, sense la negativa.
6. Concloure «no hi ha xarxa» perquè falla un ping a un Windows (és el tallafoc).
7. Portapapers en un sol sentit, o carpeta compartida només a una VM.
8. Oblidar el grup `vboxsf` a Linux.
9. Documentar amb captures sense text, o amb rutes que no són les reals.

**Recorda:** les ordres s'han contrastat amb la documentació oficial, però **no s'han provat al laboratori**. Avisa el grup abans de tocar el pool del TrueNAS: esborrar-lo destrueix les còpies de tothom.
