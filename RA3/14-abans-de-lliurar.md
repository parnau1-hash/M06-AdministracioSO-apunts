[← Anterior: I.5](13-I5-us4.md) · [Inici](README.md) · Següent →

# Abans de lliurar · Repàs final de la RA3

> **Què has de saber:** Què vol dir que un apartat està acabat, com has de presentar les evidències i què has de revisar abans de lliurar.

## Els apartats

| Apartat | Què demana |
|---|---|
| b.1 | Apagada automàtica del Proxmox programada amb ordres |
| b.2 | Comprovació prèvia de l'apagada |
| d.1 | Configuració de les VM amb Vagrant |
| d.2 | Còpies periòdiques del programari instal·lat |
| g.1 | Còpia periòdica de les VM del CPD amb l'eina gràfica de Proxmox |
| h.1 | Manual de creació i ús de les còpies automàtiques |
| I.1 | Vagrantfile general: 4 màquines, 4 xarxes i br0 |
| I.2 | US1: DHCP, DNS primari + delegació, Ansible, Apache2, Webalizer, gateway |
| I.3 | US2: DNS secundari, Ansible, NGINX |
| I.4 | US3: Ansible, FOG i requisits |
| I.5 | US4: Ansible, iPXE, Apache2, TFTPD-HPA |

Un apartat està acabat quan la tasca **s'ha executat sola** (o la màquina **s'ha desplegat sola des de zero**), el resultat està comprovat (des d'un client, o amb una restauració) i està documentat. Programat o instal·lat però sense prova d'execució, amb passos manuals o mal documentat no n'hi ha prou.

## Errors habituals

- Presentar com a automàtica una tasca que has executat a mà (cal el registre de l'execució programada, amb data i hora).
- Una apagada amb `poweroff -f` o que talla les VM.
- Còpies sense cap restauració, o desades dins de la mateixa VM.
- Serveis instal·lats a mà dins de la VM: després de `vagrant destroy` + `vagrant up` no hi són.
- Dos DHCP a la Host-Only (el de VirtualBox, el de FOG o el de WS1 amb rang).

## Com presentar les evidències

- **Una secció per apartat**, amb l'etiqueta (b.1, b.2, …) al títol.
- **Fitxers de text** (Vagrantfile, playbooks, guions, unitats) a l'annex o al repositori del grup, i no en captura.
- **Sortides d'ordres** amb el prompt visible (es veu la màquina) i la data (`date` abans de l'ordre).
- Noms de captures entenedors: `RA3_b1_registre-apagada.png`, `RA3_g1_tasca-copia.png`.
- Una frase per evidència que digui **què demostra**.

## Llista de comprovació final

- [ ] Apagada simulada amb cron (o timer) i el registre que demostra que s'ha executat sola a les 21:00 (b.1).
- [ ] Calendari validat, execució a mà, línia temporal de cron, condicions i cancel·lació (b.2).
- [ ] Vagrantfile comentat i `destroy` + `up` sense passos manuals (d.1).
- [ ] Còpies del programari a les quatre màquines, retenció i una restauració (d.2).
- [ ] Tasca de còpia de Proxmox executada sola i còpies a l'NFS (g.1).
- [ ] Manual de còpies amb dues restauracions fetes (h.1).
- [ ] br0 i les quatre xarxes demostrades (I.1).
- [ ] Serveis d'US1–US4 desplegats sols i provats des d'un client (I.2–I.5).
- [ ] `ansible all -m ping` i dues execucions de `site.yml` (la segona amb `changed=0`).

## Què has de lliurar

- La memòria de la RA3 amb una secció per apartat i la llista de comprovació marcada.

---
[← Anterior: I.5](13-I5-us4.md) · [Inici](README.md) · Següent →
