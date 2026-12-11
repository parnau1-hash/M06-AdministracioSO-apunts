[M06](../../README.md) › **Projecte 1 (PR1)** › **RA6 · Integració de sistemes**

# M06 · PR1 · RA6 — Integració de sistemes operatius lliures i propietaris

Guia de consulta del CFGS ASIX (curs 2026-27). La RA6 tracta la **convivència** dels sistemes lliures (Ubuntu, Proxmox, TrueNAS) i propietaris (Windows Server 2025, Windows 11) del PR1: per què hi són tots dos, com es comprova que es veuen a la xarxa i com **comparteixen recursos** (l'NFS de còpies del TrueNAS, les carpetes SMB del WS1, el portapapers i les carpetes de VirtualBox) amb els permisos que toquen. **No substitueix la rúbrica oficial ni les indicacions del professorat.**

Versió 1.0 · 11/12/2026 · També la tens en PDF: [`pdf/PR1_M06_RA6_Guia.pdf`](pdf/PR1_M06_RA6_Guia.pdf) · Resum: [`RESUM.md`](RESUM.md)

## Índex

| Apartat | Què has de saber |
|---|---|
| [Context · La RA6 dins del PR1: sistemes diferents que comparteixen recursos](00-infraestructura.md) | Quins recursos es comparteixen al PR1, entre quins sistemes lliures i propietaris, per quina xarxa, i com es relaciona amb les altres RA |
| [Teoria · Integració de sistemes: escenaris heterogenis, compartició de recursos i permisos](01-teoria-integracio.md) | Què és un escenari heterogeni i què necessita per funcionar, quins serveis comparteixen recursos (NFS, SMB, carpetes de VirtualBox, iSCSI), com es controla l'accés i quins ports fan servir |
| [a.1 · Per què integrar sistemes lliures i propietaris](02-a1-necessitat.md) | Justificar, amb la teva pròpia infraestructura, per què conviuen sistemes lliures i propietaris, què aporta cadascun i quins requisits d'interoperabilitat imposa |
| [b.1 · Nivells de seguretat i permisos de cada recurs compartit](03-b1-permisos.md) | Decidir qui pot accedir a cada recurs compartit i amb quins permisos, aplicar-ho al servidor amb el mecanisme de cada sistema i demostrar-ho amb una prova positiva i una de negativa |
| [c.1 · Connectivitat en un escenari heterogeni i resolució de problemes](04-c1-connectivitat.md) | Comprovar que tots els nodes de la infraestructura es veuen entre ells (adreça, nom i port del servei), des de Linux i des de Windows, i portar un registre dels problemes trobats i de com s'han resolt |
| [d.1 · Serveis que permeten compartir recursos en xarxa](05-d1-serveis.md) | Fer l'inventari dels serveis de compartició del projecte: quin servei, en quin sistema funciona, qui el fa servir, per a què serveix i per quin port |
| [e.2 · Recurs NFS «BackUps» de 10 GB al TrueNAS](06-e2-nfs-truenas.md) | Afegir un disc de 10 GB a la VM del TrueNAS, crear-hi un pool i el dataset BackUps, compartir-lo per NFS només als equips que el fan servir i deixar el servei engegat i automàtic |
| [f.1 · Comprovar el funcionament de tots els serveis de compartició](07-f1-comprovar.md) | Provar cada servei de compartició des d'un client, preferentment d'un altre sistema operatiu, i distingir «el servei està engegat» de «el servei funciona per a qui el fa servir» |
| [g.1 · VirtualBox: portapapers bidireccional i carpetes compartides](08-g1-virtualbox.md) | Instal·lar les Guest Additions, activar el portapapers en tots dos sentits i compartir una carpeta del portàtil amb una VM Linux (UD1) i una VM Windows (WC1), i demostrar-ho en tots dos sentits |
| [g.2 · Accedir a l'NFS del TrueNAS per gestionar les còpies de seguretat](09-g2-nfs-copies.md) | Muntar l'NFS BackUps des del Proxmox i des d'un Linux de manera persistent, i fer-hi les operacions de gestió de les còpies (llistar, comprovar, restaurar, esborrar) amb els permisos previstos |
| [h.1 · Documentar la configuració dels serveis de compartició](10-h1-documentacio.md) | Escriure una fitxa per a cada servei de compartició (servidor, recurs, clients, permisos, opcions, com es munta i com es comprova) perquè un altre tècnic el pugui tornar a crear |

## Com fer servir aquesta guia

Comença pel [context](00-infraestructura.md) i per la pàgina de [teoria](01-teoria-integracio.md): NFS, SMB, permisos, ZFS i VirtualBox surten a tots els apartats. Després segueix l'ordre de la rúbrica. Moltes proves serveixen per a diversos apartats (per exemple, la prova negativa de l'NFS des d'UD1 és de b.1, c.1 i f.1): la pàgina de cada apartat t'ho diu. La LUN iSCSI que dibuixa l'esquema **no es fa aquest curs** (anul·lada). Substitueix sempre `X` (número de grup), `xxx.yyy`, `grupX` i les adreces d'exemple pels valors del teu grup.

## Fonts

- Rúbriques PR1 - M06 (RA6), la versió que teniu aquest curs.
- Esquema del projecte PR1 (Rev. 29-10-2026): és la referència que mana en noms, xarxes i serveis.
- Teoria Base 0374 (MP06), RA6, i material IOC del mòdul (*Integració de sistemes operatius en xarxa lliures i propietaris*).
- Documentació oficial: TrueNAS 25.10 (*Adding NFS Shares*, *Storage*), Proxmox VE (*Storage: NFS*, `pvesm`, *Backup and Restore*), Oracle VirtualBox 7.2 (*Guest Additions*, `VBoxManage`), Microsoft Learn (`New-SmbShare`, `Get-SmbShareAccess`, client NFS), Samba (`smbclient`) i Ubuntu Server (NFS).

Les ordres s'han contrastat amb la documentació oficial però **no s'han provat al laboratori**: comprova-les al teu entorn i fes instantànies abans de les accions de risc (sobretot abans de crear o esborrar un pool al TrueNAS).
