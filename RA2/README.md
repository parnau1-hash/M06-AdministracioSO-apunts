# M06 · PR1 · RA2 — Administració de processos i serveis de xarxa

Guia de consulta del CFGS ASIX (curs 2026-27). La RA2 és el **gruix del primer projecte**: has d'iniciar, comprovar i documentar els serveis de xarxa de tota la infraestructura en cinc entorns (portàtil, **Vagrant**, CPD Proxmox, AWS i Isard). **No substitueix la rúbrica oficial ni les indicacions del professorat.**

Versió 1.2 · 11/12/2026 · També la tens en PDF: [`pdf/PR1_M06_RA2_Guia_alumnat.pdf`](pdf/PR1_M06_RA2_Guia_alumnat.pdf) · Resum: [`RESUM.md`](RESUM.md)

## Índex

| Apartat | Què has de saber |
|---|---|
| [Context · La RA2 dins del PR1: cinc entorns i molts serveis](00-infraestructura.md) | Què avalua la RA2, en quins entorns treballes i com s'adrecen les màquines |
| [Teoria · Processos, serveis i arrencada del sistema](01-processos-serveis.md) | Què és un procés, els seus estats, fils, prioritats, senyals, dimonis i la seqüència d'arrencada |
| [d.1 · Iniciar els serveis de les VM del portàtil](02-d1-serveis-portatil.md) | Engegar i deixar automàtics els serveis de WS1, UD1 i UD2, identificant-ne el procés |
| [d.2 · Vagrant: aixecar les màquines des d'un fitxer](03-d2-vagrant.md) | Què és Vagrant, com és un Vagrantfile, les xarxes, la provisió i les ordres bàsiques |
| [d.2 · Serveis d'US1: DHCP, DNS primari, web i passarel·la](04-d2-us1.md) | Configurar per provisió el DHCP per reserva MAC, el DNS primari, Apache2 i el gateway d'US1 |
| [d.2 · Serveis d'US2, US3 i US4](05-d2-us2-us3-us4.md) | DNS secundari i proxy invers (US2), FOG, NFS i LAMP (US3), iPXE, TFTP, Apache i RADIUS (US4) |
| [d.3 · Iniciar els serveis del CPD (Proxmox)](06-d3-proxmox.md) | Arrencada automàtica i ordenada de les VM i contenidors de Proxmox i dels serveis que hi corren |
| [d.4 · Iniciar els serveis al núvol (AWS)](07-d4-aws.md) | Instància EC2 amb IP fixa, ports mínims oberts i Apache2 habilitat |
| [d.5 · Iniciar els serveis al núvol (Isard)](08-d5-isard.md) | US2 a Isard amb DHCP i TFTP a la xarxa personal per instal·lar DD1 per xarxa |
| [e.1 · Comprovar l'apagada ordenada del Proxmox](09-e1-apagada-proxmox.md) | Demostrar amb els registres que apagar Proxmox apaga ordenadament les VM i els seus serveis |
| [g.1 · Comprovar els serveis de les VM del portàtil](10-g1-comprovacio-portatil.md) | Provar des dels clients que els serveis de WS1 funcionen i que UD2 arrenca per xarxa |
| [g.2 · Comprovar els serveis gestionats amb Vagrant](11-g2-comprovacio-vagrant.md) | Una matriu de proves servei × client per a US1–US4, després d'un vagrant reload |
| [g.3 · Comprovar els serveis del CPD (Proxmox)](12-g3-comprovacio-proxmox.md) | Després de reiniciar el node, tot arrenca sol, en ordre, i els serveis responen des d'un client |
| [g.4 · Comprovar els serveis al núvol (AWS)](13-g4-comprovacio-aws.md) | La web respon des de fora d'AWS per IPv4 i IPv6, amb certificat vàlid, i torna després d'un reinici |
| [g.5 · Comprovar els serveis al núvol (Isard)](14-g5-comprovacio-isard.md) | DD1 s'instal·la per xarxa des d'US2 i després surt a Internet amb US2 com a router |
| [g.6 · Comprovar l'apagada del servidor Supermicro](15-g6-apagada-supermicro.md) | Demostrar per IPMI que el servidor físic s'apaga quan s'apaga Proxmox |
| [i.1 · Documentar els serveis gestionats amb Vagrant](16-i1-documentar-vagrant.md) | Una fitxa per servei d'US1–US4 coherent amb el Vagrantfile real |
| [i.2 · Relació i dependència entre serveis de diferents màquines](17-i2-dependencies.md) | Un mapa de dependències, una matriu i una prova de fallada controlada |
| [Extra · Documentar la instal·lació de sistemes operatius](18-extra-instal-lacions.md) | Com documentar les cinc instal·lacions: Ubuntu Server, Windows Server, Proxmox, Ubuntu Server a Proxmox i Debian a Isard |
| [Abans de lliurar · Repàs final de la RA2](19-abans-de-lliurar.md) | Què vol dir que un apartat està acabat i què has de revisar abans de lliurar |

## Com fer servir aquesta guia

Comença pel [context](00-infraestructura.md) i per la pàgina de [teoria](01-processos-serveis.md): tots els apartats fan servir el vocabulari de processos (PID, senyals, systemd, arrencada). Després segueix l'ordre de la rúbrica. Les pàgines de **Vagrant** (d.2, en tres parts) són les més llargues perquè és on hi ha més feina. Cada pàgina acaba amb **Què has de lliurar**. Substitueix sempre `X` (número de grup), `xxx.yyy`, `grupX` i les adreces d'exemple pels valors del teu grup.

## Fonts

- Rúbriques PR1 - M06 (RA2), la versió que teniu aquest curs.
- Esquema del projecte PR1 (Rev. 29-10-2026): és la referència que mana en noms, xarxes i serveis.
- Teoria Base 0374 (MP06), RA2, i material IOC del mòdul (administració de processos).
- Documentació oficial: HashiCorp (Vagrant), Oracle (VirtualBox), Canonical (Ubuntu Server: BIND9, isc-dhcp-server, netplan), ISC (BIND 9 i dhcpd), iPXE (ipxe.org), nginx.org, FOG Project, FreeRADIUS, Proxmox VE (qm, onboot/startup, guest agent), AWS (EC2, grups de seguretat, Elastic IP), Debian (instal·lació per xarxa), IsardVDI.

Les ordres s'han contrastat amb la documentació oficial però **no s'han provat al laboratori**: comprova-les al teu entorn i fes instantànies abans de les accions de risc.
