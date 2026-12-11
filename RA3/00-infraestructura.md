← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-automatitzacio.md)

# Context · La RA3 dins del PR1: planificar i desplegar sense intervenció

> **Què has de saber:** Quines tasques s'automatitzen, a quina màquina, amb quina eina i com es relaciona amb la RA2 i la RA6.

La RA3 avalua que sàpigues fer que el sistema **treballi sol**. Té dues parts:

1. **Planificació de tasques** (apartats b, d.2, g i h): el CPD Proxmox té programada l'apagada en acabar la jornada (b.1, simulada aquest curs), ho has comprovat abans de confiar-hi (b.2), les màquines fan còpies de seguretat periòdiques (d.2 i g.1) i hi ha un manual que explica com es creen i com es restauren (h.1).
2. **Desplegament automàtic** (apartats d.1 i I): el **Vagrantfile** crea les quatre màquines US1–US4 amb les quatre xarxes de l'esquema i el pont **br0**, i els serveis s'hi instal·len sols, amb provisió i amb **Ansible** (controlador a US1, clients a US2–US4).

La regla que ho resumeix tot: **programat ≠ executat ≠ verificat ≠ documentat**. Una tasca està ben feta quan existeix, s'ha executat sola a l'hora prevista, has comprovat el resultat (i, si és una còpia, l'has restaurada) i està explicada.

## Què s'automatitza i on

| Apartat | Tasca | Màquina | Eina |
|---|---|---|---|
| b.1 | Apagada automàtica del Proxmox en acabar la jornada | Node Proxmox del grup (Supermicro) | systemd timer (o cron) + `shutdown` |
| b.2 | Comprovació prèvia de l'apagada | Node Proxmox | `systemd-analyze calendar`, apagada simulada, línia temporal de cron, `shutdown -c` |
| d.1 | Configuració de les VM amb Vagrant | Portàtil | Vagrantfile |
| d.2 | Còpia periòdica del programari instal·lat | US1–US4 | Guió + systemd timer (desplegat amb Ansible) |
| g.1 | Còpia periòdica de les VM del CPD (eina gràfica) | Proxmox → TrueNAS | Interfície web de Proxmox: *Centre de dades → Còpia de seguretat* |
| h.1 | Manual de creació i ús de les còpies | — | Document amb proves de restauració |
| I.1 | Vagrantfile general: 4 màquines, 4 xarxes, br0 | Portàtil i US1 | Vagrantfile + netplan |
| I.2–I.5 | Serveis d'US1, US2, US3 i US4 desplegats sols | US1–US4 | Provisió de Vagrant + playbooks d'Ansible |

## La infraestructura que fa servir la RA3

```mermaid
flowchart LR
  subgraph P["Portàtil de l'alumne (VirtualBox + Vagrant)"]
    US1["US1 · .11<br/>DHCP · DNS primari · Apache<br/>gateway · controlador Ansible<br/>br0"]
    US2["US2 · .12<br/>DNS secundari · NGINX"]
    US3["US3 · .13<br/>FOG · LAMP · Git"]
    US4["US4 · .14<br/>iPXE · TFTP · Apache"]
    US1 -- "Host-Only 192.168.6X.0 (SSH d'Ansible)" --- US2
    US1 --- US3
    US1 --- US4
  end
  US1 == "br0 = Interna + Bridge RJ45" ==> SW["Switch del grup"]
  SW --- PVE["Proxmox (vmbr0 192.168.15X.0/24)<br/>apagada programada · tasca de còpia"]
  PVE --- TN["TrueNAS<br/>NFS BackUps"]
  PVE -. "vmbr1 192.168.16X.0/24 (independent)" .- TN
```

La **xarxa interna** de l'esquema (192.168.15X.0/24) és la mateixa que la **vmbr0** del Proxmox: l'esquema diu *«Xarxa Interna: 192.168.15X.0/24 (també mv, contenidors a proxmox)»*. El pont **br0** d'US1 uneix la xarxa interna de VirtualBox amb la targeta RJ45 del portàtil, de manera que les VM del portàtil i les del CPD queden al mateix segment. Per això el TrueNAS (destí de les còpies) és accessible des d'US1–US4.

**On va el cable.** El cable RJ45 del portàtil va al **switch del grup**, que és on hi ha la vmbr0 del Proxmox. Mai a la xarxa de l'aula.

**Les dues xarxes del Proxmox.** L'esquema en dona dues:

- **vmbr0 · 192.168.15X.0/24:** la xarxa per on **es connecta tothom amb el Proxmox i el TrueNAS** (i on arriba br0 des del portàtil).
- **vmbr1 · 192.168.16X.0/24 (independent):** una xarxa **interna del CPD**, sense sortida directa: l'esquema hi posa FOG, el DHCP i el client lleuger, i USP1 li dona Internet amb *forward* i *masquerade*. *[INTERPRETACIÓ dels materials]* És també la xarxa d'**emmagatzematge** entre el Proxmox i el TrueNAS: si el TrueNAS hi té una targeta, les còpies `vzdump` de g.1 (i l'iSCSI de la RA6) poden anar per la vmbr1 i no carreguen la vmbr0. Per a la RA3 n'hi ha prou que l'emmagatzematge `truenas-copies` funcioni per qualsevol de les dues; a la memòria, digues per quina va.

## Adreçament d'exemple

| Element | Adreça d'exemple | Comentari |
|---|---|---|
| Host-Only | 192.168.6X.0/24 | X = número de grup. L'esquema admet de /22 a /25 |
| US1 | 192.168.6X.11 (fixa) | DHCP, DNS, gateway, controlador Ansible |
| US2 · US3 · US4 | 192.168.6X.12 · .13 · .14 | Per reserva MAC al DHCP d'US1 |
| Xarxa interna (br0) | 192.168.15X.0/24 | Compartida amb tot el grup i amb el CPD |
| US1–US4 a la interna | 192.168.15X.**k**1 … .**k**4 | **k** = número d'alumne dins del grup (1 a 4): l'alumne 1 fa servir .11–.14, l'alumne 2 .21–.24… |
| CPD (Proxmox, TrueNAS, VM) | 192.168.15X.100 i següents | Fora dels blocs dels alumnes |
| vmbr1 del Proxmox | 192.168.16X.0/24 | Xarxa **independent** del CPD (vegeu més avall). No hi arribes des del portàtil |

Per què cada alumne necessita un bloc propi a la interna: amb br0, la xarxa interna del teu portàtil i la dels companys **són el mateix segment** (el switch del grup). Si tots poséssiu US1 a la .11, hi hauria adreces duplicades.

## Relació amb altres RA

| Peça | On es construeix | Com la fa servir la RA3 |
|---|---|---|
| Projecte Vagrant amb US1–US4 i els seus serveis | RA2 (d.2, g.2, i.1) | La RA3 avalua que **es desplegui sencer, sol i des de zero**, amb br0 i Ansible |
| Arrencada i apagada ordenades dels convidats del Proxmox | RA2 (d.3, e.1, g.6) | L'apagada programada (b.1) fa servir aquesta apagada ordenada |
| TrueNAS i el recurs NFS de còpies | RA6 | Destí de les còpies (d.2 i g.1) |
| Claus SSH ed25519 | RA4 | Les fa servir Ansible per connectar-se als clients |
| WS1 i el domini `grupX.xxx.yyy` | RA1 | US1 hi delega el 3r nivell (I.2) |

## El calendari d'un dia de classe

Les tasques programades no poden trepitjar-se. Aquest és el calendari (l'hora de les 21:00 és la del professorat):

| Hora | Tasca | Apartat |
|---|---|---|
| En arrencar o a mitjanit | Còpia del programari d'US1–US4 (amb `Persistent=true`: si el portàtil estava apagat, es fa en engegar-lo) | d.2 |
| Dl–dv 20:00 | Còpia de les VM del CPD a l'NFS del TrueNAS | g.1 |
| Dl–dv 21:00 | Apagada **simulada** del Proxmox: avís i registre, el node no s'apaga (si hi ha una còpia en curs, espera) | b.1 |

## Què has de lliurar

- Una taula com la de *Què s'automatitza i on* amb **les teves** màquines, hores i eines.
- El calendari de les tasques del teu grup, justificant que no se solapen.
- L'adreçament real del teu grup (Host-Only, interna i el teu bloc d'adreces).

---
← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-automatitzacio.md)
