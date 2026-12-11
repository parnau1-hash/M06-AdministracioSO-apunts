[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: a.1 →](02-a1-necessitat.md)

# Teoria · Integració de sistemes: escenaris heterogenis, compartició de recursos i permisos

> **Què has de saber:** Què és un escenari heterogeni i què necessita per funcionar, quins serveis comparteixen recursos (NFS, SMB, carpetes de VirtualBox, iSCSI), com es controla l'accés i quins ports fan servir.

## Escenaris heterogenis

Una xarxa és **heterogènia** quan hi conviuen sistemes de famílies diferents que han de cooperar. És el cas normal a les empreses: Windows domina l'escriptori i el directori (Active Directory), i Linux domina els servidors de xarxa, la virtualització i l'emmagatzematge. Cada servei va al sistema que el fa millor o més barat, i el preu que es paga és la **interoperabilitat**: tots han d'entendre els mateixos protocols.

Tres condicions prèvies perquè un Linux i un Windows cooperin (Teoria Base, 6.1):

1. **DNS comú.** Tots han de resoldre els mateixos noms, i els clients del domini han de fer servir el DC com a DNS (troben el domini pels registres SRV, `_ldap._tcp.grupX.xxx.yyy`).
2. **Hora sincronitzada.** Kerberos rebutja els tiquets si la diferència de rellotge passa de **5 minuts**. A Linux, `chrony` o `systemd-timesyncd`; a Windows, el servei *Hora de Windows* (el DC és la font).
3. **Ports oberts on cal.** Els tallafocs (`ufw`, `firewalld`, *Windows Defender Firewall*) han de deixar passar els ports dels serveis compartits, i només a les xarxes que els fan servir.

## Els serveis que comparteixen recursos

| Servei | Què comparteix | Origen | Clients | Port |
|---|---|---|---|---|
| **NFS** (*Network File System*) | Directoris (sistemes de fitxers) | Unix i Linux | Linux, Proxmox, macOS, Windows (client opcional, NFSv3) | 2049/TCP (v4); v3 també 111 i ports dinàmics |
| **SMB/CIFS** | Carpetes i impressores | Windows | Windows; Linux amb `smbclient`, `mount -t cifs` o Samba | 445/TCP |
| **Samba** | Fa que un Linux sigui servidor SMB (o membre o DC d'un domini) | Linux | Windows i Linux | 445/TCP |
| **iSCSI** | Un **disc sencer** (bloc), no fitxers: el client el formata | Estàndard | Iniciadors de Windows i Linux | 3260/TCP |
| **Carpetes compartides de VirtualBox** | Una carpeta de l'amfitrió dins la VM | VirtualBox | VM amb Guest Additions | Cap (no passa per la xarxa) |
| **TFTP / HTTP** | Fitxers d'arrencada | Estàndard | Clients PXE / iPXE | 69/UDP · 80/TCP |
| **CUPS / IPP** | Impressores | Estàndard (Linux, macOS) | Tots | 631/TCP |

**Fitxers o blocs.** NFS i SMB comparteixen **fitxers**: el servidor gestiona el sistema de fitxers i molts clients hi poden escriure alhora. iSCSI comparteix un **disc**: el client el formata i el gestiona com si fos local, i normalment només un client el fa servir (o un clúster que ho sap coordinar).

### NFS

El servidor **exporta** un directori i el client el **munta** en una carpeta seva. A un Linux qualsevol, les exportacions es declaren a `/etc/exports` i s'apliquen amb `exportfs -ra`; al **TrueNAS**, es fa des de la web (*Shares → Unix (NFS) Shares*) i ell s'encarrega del fitxer.

- **NFSv3** no guarda estat (cada petició és independent) i fa servir diversos serveis auxiliars (`rpcbind` al 111, `mountd`). **NFSv4** fa servir un sol port (**2049/TCP**) i sí que guarda estat (fitxers oberts, bloquejos).
- **Qui és qui.** Amb la seguretat per defecte (`sec=sys`) el servidor **es creu l'UID i el GID** que li envia el client. Per això cal limitar quins equips poden muntar el recurs: qualsevol que sigui root a la seva màquina pot fer-se passar per qualsevol usuari.
- **root_squash.** Per defecte, el root del client es converteix al servidor en un usuari sense privilegis (`nobody`). Al TrueNAS ho controlen **Maproot User/Group** (què passa amb el root del client) i **Mapall User/Group** (tots els usuaris del client passen a ser un de sol).
- **Kerberos** (`sec=krb5`, `krb5i`, `krb5p`) afegeix autenticació d'usuari, integritat i, amb `krb5p`, xifratge. Exigeix un KDC (l'AD el té) i registrar el servidor.

### SMB i Samba

A Windows, una carpeta compartida té **dos nivells de permisos** que s'apliquen alhora: els **permisos del recurs compartit** (Lectura, Canvi, Control total) i els **permisos NTFS** de la carpeta. **Guanya el més restrictiu.** La pràctica habitual és posar el recurs compartit ample (Usuaris autenticats: Lectura, o Control total als administradors) i afinar amb NTFS.

Un `$` al final del nom (`Software$`) **amaga** el recurs a la llista de l'explorador, però no el protegeix: qui en sap el nom hi pot entrar si té permisos.

Des de Linux s'hi arriba amb `smbclient` (com un client FTP), muntant-lo amb `mount -t cifs` (paquet `cifs-utils`) o des del gestor de fitxers (`smb://servidor/recurs`). Amb **Samba**, un Linux fa el paper invers: és el servidor (configuració a `/etc/samba/smb.conf`, validada amb `testparm`).

### Permisos a Linux: tradicionals i ACL

Els permisos clàssics (propietari, grup, altres; `chmod`, `chown`) es queden curts quan dos grups diferents necessiten accés diferent a la mateixa carpeta. Les **ACL POSIX** hi afegeixen entrades per usuari o per grup: `setfacl -m g:copies:rwx /dir` i `getfacl /dir`. El TrueNAS, als datasets amb el *preset* **Generic**, fa servir permisos i ACL POSIX.

### ZFS al TrueNAS: pool i dataset

- **Pool:** un o més discos agrupats (amb redundància o sense). Amb un sol disc no hi ha redundància: si el disc falla, es perd tot.
- **Dataset:** un sistema de fitxers dins del pool, amb permisos, quota i opcions propis. **Es comparteix el dataset, mai l'arrel del pool**: així es poden tenir diversos recursos amb permisos diferents i aplicar-hi quotes i instantànies per separat.

### Les carpetes i el portapapers de VirtualBox

Les **Guest Additions** són controladors que s'instal·len **dins** de la VM i hi afegeixen el portapapers compartit, l'arrossegar i deixar anar, les carpetes compartides i el canvi automàtic de resolució. Cada funció té quatre modes: **desactivat**, **amfitrió → convidat**, **convidat → amfitrió** i **bidireccional**. A Linux, la carpeta compartida es munta a `/media/sf_<nom>` i només hi poden entrar root i el grup **`vboxsf`**. A Windows, surt com a unitat de xarxa `\\VBOXSVR\<nom>`.

## Ports dels serveis de compartició i d'integració

| Servei | Port | Comentari |
|---|---|---|
| NFSv4 | 2049/TCP | Un sol port |
| NFSv3 | 111 (rpcbind), 2049, `mountd` (dinàmic o fix) | `showmount -e` necessita `mountd` |
| SMB | 445/TCP | El 139 (NetBIOS) ja no cal |
| iSCSI | 3260/TCP | Anul·lat aquest curs |
| Kerberos · LDAP · DNS | 88 · 389 · 53 | Integració amb l'AD |
| TFTP · HTTP | 69/UDP · 80/TCP | Arrencada per xarxa |
| Web del TrueNAS | 443/TCP (80 redirigeix) | Administració |

## Eines per comprovar la xarxa

| Què vols saber | Linux | Windows |
|---|---|---|
| Adreces i rutes | `ip -br addr`, `ip route` | `ipconfig /all`, `Get-NetIPConfiguration` |
| Arriba? (capa 3) | `ping -c2 <IP>` | `ping`, `Test-NetConnection <IP>` |
| Per on passa? | `tracepath`, `traceroute` | `tracert` |
| Resol el nom? | `resolvectl query <nom>`, `dig <nom>` | `Resolve-DnsName <nom>`, `nslookup` |
| El port és obert? | `nc -zv <IP> <port>`, `nmap -p <port> <IP>` | `Test-NetConnection <IP> -Port <port>` |
| Qui escolta al servidor? | `ss -tulpn` | `Get-NetTCPConnection -State Listen` |

**Un ping que falla no vol dir que no hi hagi xarxa.** El tallafoc de Windows bloqueja l'ICMP per defecte: prova el port del servei abans de concloure res.


---
[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: a.1 →](02-a1-necessitat.md)
