[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-integracio.md)

# Context · La RA6 dins del PR1: sistemes diferents que comparteixen recursos

> **Què has de saber:** Quins recursos es comparteixen al PR1, entre quins sistemes lliures i propietaris, per quina xarxa, i com es relaciona amb les altres RA.

La RA6 tracta la **convivència** dels sistemes lliures (Ubuntu, Proxmox, TrueNAS) i propietaris (Windows Server 2025, Windows 11) del projecte: per què hi són tots dos, com **es veuen** a la xarxa i com **comparteixen recursos** (fitxers, còpies, carpetes) amb els permisos que toquen. La peça nova és el **recurs NFS de còpies** del TrueNAS (el disc «BackUps» de 10 GB); la resta són serveis que ja has muntat a les altres RA i que aquí mires amb ulls d'integració.

La regla de tota la RA: **compartit ≠ accessible ≠ amb els permisos correctes ≠ persistent ≠ documentat**. Un recurs està ben integrat quan existeix al servidor, un client **d'un altre sistema** el fa servir, només hi entra qui ha d'entrar-hi, torna sol després de reiniciar i està descrit perquè un altre tècnic el pugui refer.

## Què es comparteix i entre qui

| Recurs o servei | Servidor (sistema) | Clients (sistema) | Protocol | Apartats |
|---|---|---|---|---|
| **NFS «BackUps» (10 GB)** | TrueNAS (lliure), VM del Proxmox | Proxmox (còpies de VM, RA3 g.1), US1–US4 (còpies del programari, RA3 d.2) | NFS 2049/TCP | b.1, e.2, f.1, g.2 |
| Carpeta `Software$` (MSI de la GPO de 7-Zip) | WS1 (propietari) | WC1 (propietari), UD1 (lliure, amb `smbclient`) | SMB 445/TCP | b.1, d.1, f.1 |
| `SYSVOL` i `NETLOGON` (directives de grup) | WS1 | WC1, UD1 (SSSD llegeix les GPO) | SMB | d.1 |
| Autenticació centralitzada (AD, Kerberos) | WS1 | WC1, UD1 (realmd + SSSD) | Kerberos 88, LDAP 389 | a.1, c.1 |
| Portapapers i carpetes compartides | VirtualBox al portàtil (amfitrió Windows, Linux o macOS) | UD1 (Linux) i WC1 (Windows) | Guest Additions (sense xarxa) | g.1 |
| Carpeta `/vagrant` | Portàtil (Vagrant) | US1–US4 | Carpeta compartida de VirtualBox | d.1 |
| Arrencada per xarxa (TFTP i HTTP) | US4 (iPXE), US3 (FOG), US2 d'Isard | UD2, UD1, DD1 | TFTP 69/UDP, HTTP 80 | d.1, f.1 |
| Imatges de FOG | US3 (NFS intern de FOG) | Clients de FOG | NFS | d.1 |

L'esquema dibuixa també un **iSCSI** al TrueNAS (LUN de 5 GB i de 20 GB) amb els iniciadors de WS1 i WC1. Aquest curs aquesta part **no es fa**: a la rúbrica, la LUN iSCSI hi surt **anul·lada**. A la teoria s'explica què és, perquè el reconeguis.

## L'esquema de la RA6

```mermaid
flowchart LR
  subgraph P["Portàtil de l'alumne (VirtualBox + Vagrant)"]
    HOST["Amfitrió VirtualBox<br/>portapapers · carpetes"]
    WC1["WC1 · Windows 11"]
    UD1["UD1 · Ubuntu Desktop"]
    WS1["WS1 · Windows Server 2025<br/>AD · DNS · SMB Software$"]
    US["US1–US4 · Ubuntu Server<br/>/mnt/copies"]
    HOST -.-|Guest Additions| WC1
    HOST -.-|Guest Additions| UD1
    WC1 -->|SMB| WS1
    UD1 -->|SMB · Kerberos| WS1
  end
  US ==>|NFS 2049 per br0| TN["TrueNAS · .101<br/>dataset BackUps"]
  PVE["Proxmox · .100<br/>truenas-copies"] ==>|NFS 2049| TN
  UD1 -.-x|NFS denegat| TN
```

## Adreçament d'exemple

| Element | Adreça d'exemple | Comentari |
|---|---|---|
| Host-Only | 192.168.6X.0/24 | X = número de grup. L'esquema admet de /22 a /25 |
| WS1 · US1 · US2–US4 | 192.168.6X.10 · .11 · .12–.14 | Com a la RA1–RA4 |
| WC1 · UD1 | 192.168.6X.20 · .30 | Per reserva (DHCP del WS1) |
| Interna (br0) | 192.168.15X.0/24 | La mateixa xarxa que la vmbr0 del Proxmox |
| US1–US4 a la interna | 192.168.15X.**k**1 … .**k**4 | **k** = número d'alumne dins del grup (l'alumne 1, .11–.14; l'alumne 2, .21–.24…) |
| Proxmox del grup | 192.168.15X.100 *[FICTÍCIA]* | El CPD, de la .100 en amunt |
| TrueNAS | 192.168.15X.101 *[FICTÍCIA]* | VM del Proxmox. Web d'administració i NFS |
| Recurs NFS | `192.168.15X.101:/mnt/backups/BackUps` *[FICTÍCIA]* | Pool `backups`, dataset `BackUps` |

## Relació amb altres RA

| Peça | On es construeix | Com la fa servir la RA6 |
|---|---|---|
| WS1, domini, GPO de 7-Zip amb la carpeta `Software$`, WC1 i UD1 al domini | RA1 (b.1, d.2, e.2) | Recurs SMB i autenticació centralitzada entre sistemes diferents |
| US1–US4 amb Vagrant, pont br0, mapa de dependències | RA2 i RA3 | Clients de l'NFS; matriu de connectivitat |
| Còpies de les VM del CPD (vzdump) i del programari d'US1–US4 | RA3 (g.1, d.2) | **L'NFS «BackUps» n'és el destí**: la RA6 el crea, la RA3 el fa servir |
| Consoles web del TrueNAS i del Proxmox, comptes nominals | RA4 | Administració dels serveis de compartició |

## Un consell abans de començar

El TrueNAS guarda les còpies de tot el grup. Abans de tocar-ne el pool o els permisos, **avisa el grup** i comprova que no hi ha cap còpia en curs: esborrar o tornar a crear el pool **destrueix totes les còpies** i no es pot desfer.


---
← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-integracio.md)
