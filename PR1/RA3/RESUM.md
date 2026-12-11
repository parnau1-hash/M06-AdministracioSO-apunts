[M06](../../README.md) › **Projecte 1 (PR1)** › [RA3 · Automatització de tasques](README.md)

# Resum · PR1 · RA3 · Automatització de tasques del sistema

[Inici](README.md)

Aquest resum recull en poques pàgines el que has de saber i fer a la RA3. Per a cada apartat tens el detall a la [wiki](README.md).

## La idea en un paràgraf

La RA3 és fer que el sistema **treballi sol**. Per una banda, **planificar tasques**: el Proxmox del grup té programada l'apagada en acabar la jornada (b.1, simulada aquest curs) i ho has comprovat abans (b.2); les màquines fan **còpies de seguretat periòdiques** (d.2 i, amb l'eina gràfica de Proxmox, g.1) i hi ha un **manual** per crear-les i restaurar-les (h.1). Per l'altra, **desplegar automàticament** la infraestructura: el **Vagrantfile** crea US1–US4 amb les quatre xarxes i el pont **br0** (d.1 i I.1), i **Ansible** (controlador a US1) hi instal·la els serveis (I.2–I.5). La regla: **programat ≠ executat ≠ verificat ≠ documentat**.

## Apartats, què fer i com comprovar-ho

| Apartat | Què has de fer | Comprovació principal |
|---|---|---|
| b.1 | Línia de cron (o timer) dl–dv a les 21:00 que fa l'apagada **simulada** del Proxmox (`shutdown -k`: avís i registre) | `cat /etc/cron.d/apagada-jornada` · l'endemà, `journalctl -t apagada-jornada` (línia *SIMULADA* a les 21:00) |
| b.2 | Validar el calendari i provar la tasca sense apagar | `systemd-analyze calendar` · execució a mà · línia temporal de cron d'aquí a 2 minuts · `shutdown -c` |
| d.1 | Cada VM descrita sencera al Vagrantfile | `vagrant validate` · `vagrant destroy -f && vagrant up` |
| d.2 | Còpia diària de paquets, `/etc` i dades d'US1–US4, fora de la VM, amb retenció | `journalctl -t copia-programari` · restaurar un fitxer |
| g.1 | Tasca de còpia d'USP1 i del contenidor del Redmine a l'NFS del TrueNAS (10 GB), amb la interfície web i `keep-last=2` | Registre de la tasca programada · compte de l'espai: mida real × 2 + 20 % < espai lliure |
| h.1 | Manual: què, on, quan, retenció, com es vigila i **com es restaura** | Dues restauracions fetes seguint-lo |
| I.1 | Vagrantfile: 4 màquines, NAT + Host-Only + Bridge RJ45 + Interna, br0 a US1 | `bridge link` · ping a través de br0 |
| I.2 | US1: DHCP (reserves), DNS primari + delegació a WS1, Ansible, Apache2, Webalizer, gateway | `dig` des d'un client · `curl` · `ansible all -m ping` |
| I.3 | US2: DNS secundari, client Ansible, NGINX proxy invers | Mateix serial SOA a US1 i US2 · `curl` pel proxy |
| I.4 | US3: client Ansible, FOG amb Apache2, MariaDB, PHP i Git (sense DHCP) | Web de FOG · UD1 registrat |
| I.5 | US4: client Ansible, iPXE, Apache2, TFTPD-HPA | UD2 arrenca per xarxa |

## Conceptes clau

| Concepte | En una frase |
|---|---|
| Tasca puntual / repetitiva | Una sola vegada (`at`, `shutdown -h 21:10`) / segons un calendari (cron, timer). |
| cron | Cinc camps: minut, hora, dia del mes, mes, dia de la setmana. A `/etc/cron.d/`, més l'usuari. |
| systemd timer | `.service` (què) + `.timer` (quan, `OnCalendar=`). S'habilita el **.timer**. |
| `Persistent=true` | Si l'equip estava apagat, la tasca es fa en arrencar. Sí per a còpies; **no** per a l'apagada. |
| `systemd-analyze calendar` | Diu quan s'executarà una expressió de calendari, en hora local. |
| `shutdown -k` | Només envia l'avís: serveix per provar sense apagar. `shutdown -c` cancel·la. |
| `cron.allow` / `cron.deny` | Qui pot programar tasques. |
| Programador de tasques | L'eina gràfica de Windows (`taskschd.msc`); amb ordres, `schtasks` i `Register-ScheduledTask`. |
| vzdump | L'eina de còpies de Proxmox. Mode *snapshot*: sense aturar la VM. |
| Retenció | Quantes còpies es guarden (`keep-last=2`). |
| Restaurar a un ID nou | La manera segura de provar una còpia de VM sense tocar l'original. |
| Vagrantfile · box · provisió | Fitxer que descriu les VM · imatge base · script que les configura. |
| br0 | Pont (switch dins d'US1) entre la Interna i el Bridge RJ45. La IP va a br0. |
| Mode promiscu | Cal permetre'l (`allow-all`) a les targetes del pont. |
| Ansible | Configura màquines per SSH des d'un controlador, amb inventari i playbooks. |
| Idempotència | Executar-ho dues vegades deixa el mateix resultat (`changed=0`). |

## Ordres que has de conèixer

```bash
systemctl list-timers                         # timers: propera i última execució
systemd-analyze calendar "Mon..Fri 21:00"     # comprovar un calendari
journalctl -u <unitat>.service                # què ha fet una tasca
crontab -l ; cat /etc/cron.d/*                # tasques de cron
vagrant validate ; vagrant up ; vagrant status ; vagrant destroy -f
vagrant provision us1 --provision-with desplegament   # Ansible des d'US1
ansible all -m ping ; ansible-playbook site.yml
bridge link ; ip -br address show br0
cat /etc/pve/jobs.cfg                         # tasques de còpia de Proxmox
qmrestore <fitxer> <ID_NOU> --unique 1        # restaurar una VM
```

## El calendari proposat

| Hora | Tasca |
|---|---|
| En engegar (o a mitjanit) | Còpia del programari d'US1–US4 (d.2) |
| Dl–dv 20:00 | Còpia de les VM del CPD (g.1) |
| Dl–dv 21:00 | Apagada simulada del Proxmox: avís i registre, no s'apaga (b.1) |

## Els errors més freqüents

1. Programar sense demostrar que s'ha executat sol: falta el registre de l'endemà.
2. Fer l'apagada real (paràmetre `real` o `shutdown -h`): aquest curs ha de ser **simulada**, el Proxmox és compartit.
3. Fer les còpies dins de la mateixa VM, o no restaurar-ne cap.
4. Incloure el TrueNAS o el WS1P a la còpia de Proxmox, o no fer el compte de l'espai: el disc és de 10 GB i no s'amplia.
5. br0 sense mode promiscu, o amb la IP a la targeta en lloc de br0.
6. Instal·lar serveis a mà: després de `vagrant destroy` no hi són.
7. FOG amb el seu propi DHCP: dos DHCP a la Host-Only.

**Recorda:** les ordres s'han contrastat amb la documentació oficial, però **no s'han provat al laboratori**. Fes instantànies (`vagrant snapshot save`) abans de les proves de risc.
