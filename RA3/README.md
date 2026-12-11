# M06 · PR1 · RA3 — Automatització de tasques del sistema

Guia de consulta del CFGS ASIX (curs 2026-27). La RA3 té dues parts: **planificar tasques** (apagada automàtica del Proxmox, còpies de seguretat periòdiques i el manual de les còpies) i **desplegar automàticament** la infraestructura de serveis de xarxa amb **Vagrant i Ansible** (US1–US4, les quatre xarxes i el pont br0). **No substitueix la rúbrica oficial ni les indicacions del professorat.**

Versió 1.2 · 11/12/2026 · També la tens en PDF: [`pdf/PR1_M06_RA3_Guia_alumnat.pdf`](pdf/PR1_M06_RA3_Guia_alumnat.pdf) · Resum: [`RESUM.md`](RESUM.md)

## Índex

| Apartat | Què has de saber |
|---|---|
| [Context · La RA3 dins del PR1: planificar i desplegar sense intervenció](00-infraestructura.md) | Quines tasques s'automatitzen, a quina màquina, amb quina eina i com es relaciona amb la RA2 i la RA6 |
| [Teoria · Automatitzar tasques: at, cron, systemd timers i el Programador de tasques](01-teoria-automatitzacio.md) | Per què s'automatitza, com es programa una tasca puntual o repetitiva a Linux i a Windows, i com es limita qui ho pot fer |
| [b.1 · Programar l'apagada automàtica del Proxmox](02-b1-apagada-proxmox.md) | Programar amb ordres que el node Proxmox s'apagui sol i de manera ordenada en acabar la jornada docent |
| [b.2 · Comprovar l'apagada programada abans de confiar-hi](03-b2-comprovacio-apagada.md) | Validar el calendari, provar la tasca sense apagar el CPD i comprovar les condicions de seguretat |
| [d.1 · Configurar les màquines virtuals amb Vagrant](04-d1-vagrant-maquines.md) | Descriure al Vagrantfile cada VM (box, nom, recursos, xarxes, provisió) de manera que es pugui refer des de zero |
| [d.2 · Còpies periòdiques del programari instal·lat](05-d2-copies-programari.md) | Planificar i fer còpies automàtiques de la llista de paquets, la configuració i les dades d'US1–US4, amb retenció i prova de restauració |
| [g.1 · Programar les còpies de les VM del CPD amb l'eina gràfica de Proxmox](06-g1-copies-proxmox.md) | Crear amb la interfície web de Proxmox una tasca de còpia periòdica de les VM i contenidors cap a l'NFS del TrueNAS |
| [h.1 · Manual de creació i ús de les còpies automàtiques](07-h1-manual-copies.md) | Escriure un manual perquè un altre tècnic pugui crear, vigilar i restaurar les còpies de d.2 i g.1 |
| [I.1 · Vagrantfile general: quatre màquines, quatre xarxes i br0](08-I1-vagrantfile-general.md) | Escriure el Vagrantfile complet amb US1–US4, les xarxes NAT, Host-Only, Bridge RJ45 i Interna, i el pont br0 a US1 |
| [I.2–I.5 · Ansible al PR1: controlador a US1 i clients a US2–US4](09-I-ansible.md) | Instal·lar Ansible a US1, preparar els clients, escriure l'inventari i els playbooks i desplegar-ho tot amb una ordre |
| [I.2 · US1 desplegada sola: DHCP, DNS primari, Ansible, Apache2, Webalizer i gateway](10-I2-us1.md) | Desplegar automàticament tots els serveis d'US1, inclosa la delegació del 3r nivell a WS1, i demostrar que tornen sols |
| [I.3 · US2 desplegada sola: DNS secundari, client Ansible i NGINX](11-I3-us2.md) | Desplegar amb Ansible el DNS secundari i el proxy invers d'US2 i demostrar la transferència de zona |
| [I.4 · US3 desplegada sola: FOG Project i els seus requisits](12-I4-us3.md) | Desplegar amb Ansible Git, Apache2, MariaDB i PHP i instal·lar FOG sense preguntes, sense que faci de DHCP |
| [I.5 · US4 desplegada sola: iPXE, Apache2 i TFTPD-HPA](13-I5-us4.md) | Desplegar amb Ansible el servidor d'arrencada per xarxa d'UD2 (TFTP + HTTP) i demostrar que UD2 arrenca |
| [Abans de lliurar · Repàs final de la RA3](14-abans-de-lliurar.md) | Què vol dir que un apartat està acabat, com has de presentar les evidències i què has de revisar abans de lliurar |

## Com fer servir aquesta guia

Comença pel [context](00-infraestructura.md) i per la pàgina de [teoria](01-teoria-automatitzacio.md): cron, systemd timers, el Programador de tasques de Windows i les restriccions de seguretat surten a tots els apartats. Després segueix l'ordre de la rúbrica. Els apartats **I** fan servir el mateix projecte Vagrant que la RA2: aquí el que compta és que **tot es desplegui sol, des de zero**, i que **Ansible** hi treballi. Cada pàgina acaba amb **Què has de lliurar**. Substitueix sempre `X` (número de grup), `xxx.yyy`, `grupX` i les adreces d'exemple pels valors del teu grup.

## Fonts

- Rúbriques PR1 - M06 (RA3), la versió que teniu aquest curs.
- Esquema del projecte PR1 (Rev. 29-10-2026): és la referència que mana en noms, xarxes i serveis.
- Teoria Base 0374 (MP06), RA3, i material IOC del mòdul (planificació i automatització de tasques).
- Documentació oficial: freedesktop.org (systemd.timer, systemd-analyze), Debian i Ubuntu (cron, at), Microsoft (Programador de tasques, schtasks, ScheduledTasks), Proxmox VE (vzdump, tasques de còpia, qmrestore), TrueNAS (NFS), HashiCorp (Vagrant), Canonical (netplan), Ansible i FOG Project.

Les ordres s'han contrastat amb la documentació oficial però **no s'han provat al laboratori**: comprova-les al teu entorn i fes instantànies abans de les accions de risc.
