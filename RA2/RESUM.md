# Resum de la RA2 · Processos i serveis de xarxa

[Inici](README.md)

Aquest resum recull en poques pàgines el que has de saber i fer a la RA2. Per a cada apartat tens el detall a la [wiki](README.md).

## La idea en un paràgraf

La RA2 és el **gruix del primer projecte**. Has de demostrar que **tots els serveis de xarxa** de la infraestructura **s'engeguen sols** (apartats d), **funcionen per als clients després d'un reinici** (apartats g) i estan **documentats amb les seves dependències** (apartats i), en cinc entorns: el **portàtil** (WS1, WC1, UD1, UD2), **Vagrant** (US1–US4), el **CPD Proxmox**, **AWS** i **Isard**. A més, has de demostrar que **apagar el Proxmox** atura ordenadament les VM i el servidor físic (e.1 i g.6). I tot això és **administració de processos**: cada servei és un procés amb un PID, un pare, un estat i un lloc a la seqüència d'arrencada.

## Vagrant, el centre de la RA

| Màquina | Serveis | Com obté la IP a la Host-Only |
|---|---|---|
| US1 | DHCP (reserva MAC), DNS primari + delegació a WS1, Apache2, gateway | Fixa (192.168.6X.11 a l'exemple) |
| US2 | DNS secundari, NGINX proxy invers | Reserva al DHCP d'US1 |
| US3 | FOG, client NFS, Apache2 + MariaDB + PHP | Reserva al DHCP d'US1 |
| US4 | iPXE, TFTP, Apache2 (arrencada d'UD2), RADIUS | Reserva al DHCP d'US1 |

Tots els serveis s'han d'instal·lar **des del Vagrantfile** (provisió), no a mà. La prova: `vagrant destroy` + `vagrant up` i tot torna igual. **Atenció:** el registre públic de boxes de Vagrant tanca el 31/12/2026: la box és al servidor en línia de l'institut: `vagrant box add --name pr1/ubuntu-server <URL_BOX_INSTITUT>` amb l'adreça que us doni el professorat.

## Conceptes clau

| Concepte | En una frase |
|---|---|
| Procés · PID · PPID | Programa en execució; el seu número; el número del seu pare. |
| Dimoni / servei | Procés en segon pla que espera peticions (`named`, `apache2`, `dhcpd`). |
| Estats | R en execució · S dorm (normal en un servei) · D espera de disc · T aturat · Z zombi. |
| Fil | Part d'un procés que s'executa i en comparteix la memòria (`NLWP` a `ps`). |
| nice | Prioritat de −20 (més) a +19 (menys); per defecte 0. |
| Senyals | SIGHUP recarregar · SIGTERM acabar bé · SIGKILL matar. |
| start / enable | Engegar ara / engegar a cada arrencada. Necessites les dues. |
| reload / restart | Rellegir la configuració (mateix PID) / aturar i tornar a engegar (PID nou). |
| systemd · unitat | PID 1 de Linux i la descripció d'un servei (`.service`). |
| critical-chain | `systemd-analyze critical-chain <servei>`: què ha esperat un servei per arrencar. |
| /proc/&lt;PID&gt; | Els processos vistos com a fitxers: estat, ordre, fitxers oberts. |
| Box · provisió | Imatge base de Vagrant · script que configura la VM. *Once* per defecte. |
| Reserva DHCP | Adreça fixa per a una MAC concreta. |
| Transferència de zona | El DNS secundari copia la zona del primari quan puja el serial. |
| Proxy invers | Rep les peticions i les passa a un servidor intern. |
| onboot · startup | A Proxmox: arrencar amb el node i en quin ordre. |
| IPMI | Gestió del servidor físic encara que estigui apagat. |
| Elastic IP | IP pública fixa d'AWS. |

## Ports que has de conèixer

| 22 | 53 | 67/68 | 69 | 80/443 | 623 | 1812 | 2049 | 8006 |
|---|---|---|---|---|---|---|---|---|
| SSH | DNS | DHCP | TFTP | HTTP/HTTPS | IPMI | RADIUS | NFS | Proxmox web |

## Apartats, què fer i com comprovar-ho

| Apartat | Què has de fer | Comprovació principal |
|---|---|---|
| d.1 | Serveis de WS1/UD1 en marxa i automàtics; UD2 sense disc | `Get-Service` (StartType) · `Get-CimInstance Win32_Service` (PID) |
| d.2 | US1–US4 amb tots els serveis **per provisió** | `vagrant status` · `systemctl is-enabled/is-active` |
| d.3 | Convidats del Proxmox amb arrencada automàtica i ordenada | `qm config` (onboot, startup) |
| d.4 | EC2 amb Elastic IP, ports mínims i Apache habilitat | Consola d'AWS · `systemctl status apache2` |
| d.5 | US2 a Isard amb DHCP i TFTP només a la xarxa personal | `ss -ulpn` (67 i 69) |
| e.1 | Apagada ordenada del Proxmox demostrada amb registres | `journalctl -b -1 -u pve-guests` · esdeveniments 1074/6006 |
| g.1 | Proves des de WC1/UD1 dels serveis de WS1; UD2 arrenca per xarxa | `Resolve-DnsName` · `nltest` · `ipconfig /renew` |
| g.2 | Matriu de proves servei × client després d'un `reload` | `dig @IP` · `curl -I` · `ip route get` · `tftp` |
| g.3 | Tot arrenca sol després de reiniciar el node | `journalctl -b -u pve-guests` · proves des d'un client |
| g.4 | La web respon des de fora d'AWS (IPv4, HTTPS, IPv6) | `curl -I` des del portàtil o el mòbil |
| g.5 | DD1 s'instal·la per xarxa i surt a Internet per US2 | Registre DHCPACK · `tracepath` |
| g.6 | El Supermicro s'apaga quan s'apaga Proxmox | `ipmitool chassis power status` abans i després |
| i.1 | Fitxa de cada servei d'US1–US4 | Servei · unitat · procés · port · configuració · provisió · prova |
| i.2 | Mapa i matriu de dependències + fallada controlada | Aturar un servei i observar l'efecte en una altra màquina |
| Extra | Cinc instal·lacions documentades amb decisions i versió | `lsb_release -a` · `pveversion` · `winver` |

## Com es puntua

14 apartats ordinaris de **0 / 1 / 3** punts (**42 punts**) i 5 apartats **Extra** (15 punts). Moodle converteix els punts en nota sobre 10; els Extra compten dins del total, és a dir, la nota és sobre **57 punts**. Les files de la rúbrica sense punts són títols de secció. Per tenir el màxim cal que el servei **arrenqui sol**, que ho **provis des d'un client** i que ho **expliquis**.

## Cinc errors que fan perdre punts

1. Fer `start` sense `enable`: després de reiniciar, el servei no hi és.
2. Instal·lar els serveis de Vagrant a mà dins de la VM (no compten per al d.2).
3. Provar-ho tot amb `localhost` o des del mateix servidor.
4. Editar una provisió i fer `vagrant up` (no s'executa: cal `vagrant provision`).
5. «S'ha apagat bé» sense cap registre (e.1) ni IPMI (g.6).

## Abans d'una acció de risc

Fes `vagrant snapshot save` abans de tocar la xarxa o els serveis d'una VM de Vagrant, una instantània o un `vzdump` abans d'apagar el Proxmox, i **pacta amb el grup** l'hora de les proves d'apagada. Mai engeguis un DHCP en una interfície connectada a la xarxa de l'aula. A AWS, *Stop* atura i *Terminate* esborra.
