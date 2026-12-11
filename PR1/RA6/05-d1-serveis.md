[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: c.1](04-c1-connectivitat.md) · [Inici](README.md) · [Següent: e.2 →](06-e2-nfs-truenas.md)

# d.1 · Serveis que permeten compartir recursos en xarxa

> **Què has de saber:** Fer l'inventari dels serveis de compartició del projecte: quin servei, en quin sistema funciona, qui el fa servir, per a què serveix i per quin port.

**Què demana la rúbrica:** *especifica els serveis (i els sistemes en què funcionen) que permeten compartir recursos en xarxa a la infraestructura de l'empresa. Descriu breument la seva utilitat.*

La rúbrica demana brevetat («a la Perogrullo»): una frase per servei que digui **per a què serveix**. El que compta és que **no te'n deixis cap** i que la taula quadri amb el que tens muntat.

## Com trobar-los tots

Pregunta't: **cada vegada que un fitxer passa d'una màquina a una altra al projecte, quin servei ho fa?** Repassa el recorregut d'un MSI de la GPO, d'una còpia de seguretat, d'un fitxer d'arrencada per xarxa, d'una imatge de FOG i d'un fitxer que passes del portàtil a una VM.

## Model d'inventari *[FICTÍCIA]*

| Servei | Servidor (sistema) | Clients | Per a què serveix | Port |
|---|---|---|---|---|
| NFS `BackUps` | TrueNAS (lliure) | Proxmox, US1–US4 | Guardar les còpies de les VM i del programari fora de les màquines copiades | 2049/TCP |
| SMB `Software$` | WS1 (propietari) | WC1 (i UD1) | Repartir l'MSI de 7-Zip que instal·la la GPO | 445/TCP |
| SMB `SYSVOL` i `NETLOGON` | WS1 | WC1, UD1 | Repartir les directives de grup i els guions d'inici de sessió | 445/TCP |
| Carpetes compartides de VirtualBox | Portàtil (amfitrió) | UD1, WC1 | Passar fitxers entre el portàtil i les VM sense xarxa | — |
| Portapapers compartit | VirtualBox | UD1, WC1 | Copiar i enganxar text entre el portàtil i les VM | — |
| Carpeta `/vagrant` | Portàtil (Vagrant) | US1–US4 | Fer arribar el Vagrantfile, els guions i els playbooks a les VM | — |
| TFTP | US4 (`tftpd-hpa`) | Clients iPXE (UD2) | Servir el carregador d'arrencada (`ipxe.efi`) | 69/UDP |
| HTTP d'arrencada | US4 (Apache) | Clients iPXE | Servir el guió d'arrencada i el sistema (Puppy) | 80/TCP |
| FOG (TFTP, HTTP, NFS intern) | US3 | Clients FOG (UD1) | Capturar i desplegar imatges de disc | 69, 80, 2049 |
| TFTP + DHCP d'Isard | US2 d'Isard | DD1 | Instal·lar Debian per xarxa (netinstall) | 69/UDP |

**No hi posis l'iSCSI com a servei en funcionament**: aquest curs està anul·lat. Si l'esmentes, digues que l'esquema el preveu i que no s'ha muntat.

## Compartir no és només fitxers

El criteri parla de *recursos*: també són recursos compartits les **impressores** (SMB, IPP/CUPS) i el **directori** (l'AD comparteix usuaris i contrasenyes amb Windows i Linux). Si al projecte no hi ha cap impressora en xarxa, pots dir com es compartiria (impressores al PR2, RA5).

## Errors habituals

- Oblidar els que no passen per la xarxa (portapapers, carpetes de VirtualBox, `/vagrant`).
- Servidor o port equivocats (que no quadren amb el que hi ha muntat).
- Descripcions llargues copiades: una frase pròpia per servei.


---
[← Anterior: c.1](04-c1-connectivitat.md) · [Inici](README.md) · [Següent: e.2 →](06-e2-nfs-truenas.md)
