[← Anterior: I.5](13-I5-us4.md) · [Inici](README.md) · Següent →

# Avaluació · Com s'avalua la RA3

> **Què has de saber:** Quants punts té cada apartat, què es considera fet i com has de presentar les evidències.

## Puntuació

Cada apartat val **0, 1 o 3 punts**. Les lletres B, D, G, H i I són **títols de secció** (no puntuen soles). La RA3 té **11 apartats: 33 punts**. Moodle converteix els punts en una nota sobre 10.

| Apartat | Què es valora | Punts |
|---|---|---|
| b.1 | Apagada automàtica del Proxmox programada amb ordres | 0 / 1 / 3 |
| b.2 | Comprovació prèvia de l'apagada | 0 / 1 / 3 |
| d.1 | Configuració de les VM amb Vagrant | 0 / 1 / 3 |
| d.2 | Còpies periòdiques del programari instal·lat | 0 / 1 / 3 |
| g.1 | Còpia periòdica de les VM del CPD amb l'eina gràfica de Proxmox | 0 / 1 / 3 |
| h.1 | Manual de creació i ús de les còpies automàtiques | 0 / 1 / 3 |
| I.1 | Vagrantfile general: 4 màquines, 4 xarxes i br0 | 0 / 1 / 3 |
| I.2 | US1: DHCP, DNS primari + delegació, Ansible, Apache2, Webalizer, gateway | 0 / 1 / 3 |
| I.3 | US2: DNS secundari, Ansible, NGINX | 0 / 1 / 3 |
| I.4 | US3: Ansible, FOG i requisits | 0 / 1 / 3 |
| I.5 | US4: Ansible, iPXE, Apache2, TFTPD-HPA | 0 / 1 / 3 |
| | **Total** | **33** |

| Nivell | Què vol dir a la RA3 |
|---|---|
| **3 · Prou correcte** | La tasca **s'ha executat sola** (o la màquina **s'ha desplegat sola des de zero**), el resultat està comprovat (des d'un client, o amb una restauració) i està documentat |
| **1 · Poc treballat / documentació deficient** | Està programat o instal·lat però sense prova d'execució, amb passos manuals, incomplet o mal documentat |
| **0 · No fet / molt deficient** | No hi és o no es pot verificar |

## Errors que costen punts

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
