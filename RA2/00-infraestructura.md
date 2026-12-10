← Anterior · [Inici](README.md) · [Següent: Teoria →](01-processos-serveis.md)

# Context · La RA2 dins del PR1: cinc entorns i molts serveis

> **Què has de saber:** Què avalua la RA2, en quins entorns treballes i com s'adrecen les màquines.

La RA2 és **el gruix del primer projecte**. A la RA1 vas muntar el domini; a la RA2 has de demostrar que **tots els serveis de xarxa** de la infraestructura del PR1 **s'engeguen** (apartats d), **funcionen** (apartats g), estan **documentats amb les seves dependències** (apartats i) i que l'**apagada** del CPD és ordenada (e.1 i g.6). I ho has de fer en **cinc entorns** diferents:

| Entorn | Què hi ha | Apartats |
|---|---|---|
| **Ordinador personal** (VirtualBox) | Les VM que no gestiona Vagrant: WS1, WC1, UD1, UD2 | d.1 · g.1 · Extra.1 · Extra.2 |
| **Vagrant** (sobre VirtualBox) | US1, US2, US3 i US4, definides en un `Vagrantfile` | d.2 · g.2 · i.1 · i.2 |
| **CPD Proxmox** (servidor Supermicro del grup) | USP1, WS1P, TrueNAS, Zabbix, Redmine, FOG, Ubuntu Desktop amb Docker, Wazuh | d.3 · g.3 · e.1 · g.6 · Extra.3 · Extra.4 |
| **Núvol AWS** | US1 a EC2 amb Apache2 | d.4 · g.4 |
| **Núvol Isard** | US2 amb DHCP i TFTP i DD1 (Debian) que s'instal·la per xarxa | d.5 · g.5 · Extra.5 |

**Vagrant és la part més important.** És on més apartats es concentren i on hi ha més feina tècnica: hi tens tots els serveis Linux del portàtil (DNS, DHCP, web, proxy, arrencada per xarxa...). Per això aquesta guia hi dedica diverses pàgines.

### Les màquines del portàtil segons l'esquema del PR1

```mermaid
flowchart LR
    subgraph VAG["Màquines de Vagrant"]
      direction TB
      US1["US1<br/>DHCP · DNS primari<br/>Apache2 · gateway"]
      US2["US2<br/>DNS secundari<br/>NGINX proxy"]
      US3["US3<br/>FOG · NFS<br/>LAMP"]
      US4["US4<br/>iPXE · TFTP<br/>Apache2 · RADIUS"]
    end
    WS1["WS1<br/>AD DS · DNS<br/>DHCP Windows"]
    WC1["WC1<br/>Windows 11"]
    UD1["UD1<br/>Ubuntu Desktop"]
    UD2["UD2<br/>Puppy sense disc"]
    US1 <-- "delegació / reenviador" --> WS1
    WC1 --> WS1
    UD1 -- "imatge FOG" --> US3
    UD2 -- "arrencada per xarxa" --> US4
```

### Xarxes i adreces

| Xarxa | Per a què serveix | Adreçament |
|---|---|---|
| **NAT** | Instal·lar paquets i sortir a Internet. A Vagrant és l'adaptador 1 i serveix per a `vagrant ssh` | La posa VirtualBox (10.0.2.x) |
| **Host-Only** | La xarxa del projecte: DHCP, DNS, web, arrencada per xarxa, domini | **192.168.6X.0**, X = número de grup, màscara entre **/22 i /25** |
| **Interna** | Xarxa privada entre VM (i cap a les màquines del CPD) | **192.168.15X.0/24** |
| **Bridge** (només US1) | Connecta US1 a la xarxa de l'aula | La de l'aula |

**Mana sempre l'esquema del PR1 d'aquest curs.** El `Vagrantfile` que circula és de l'alumnat de l'any passat (feia servir 192.168.61.x): et pot ajudar, però té diferències i algun error.

**Sobre la màscara.** L'esquema admet de /22 a /25. Recorda que una xarxa /23 ha de començar en un tercer octet parell i una /22 en un múltiple de 4 (192.168.60.0/22, 192.168.64.0/22...). Si no ho tens clar, fes servir **/24**: és vàlida per a qualsevol grup i és la que fan servir els exemples.

**Exemple d'adreçament** (grup X, màscara /24). Les adreces concretes les decideix el teu grup; aquí només són una proposta coherent:

| Node | Adreça Host-Only | Com l'obté |
|---|---|---|
| Portàtil (adaptador de VirtualBox) | 192.168.6X.1 | VirtualBox se la posa quan crea la xarxa |
| WS1 | 192.168.6X.10 | Fixa |
| US1 | 192.168.6X.11 | Fixa (és el servidor DHCP) |
| US2, US3, US4 | 192.168.6X.12, .13, .14 | Reserva per MAC al DHCP d'US1 |
| WC1 | 192.168.6X.20 | Reserva per MAC al DHCP de WS1 |
| UD1, UD2 | 192.168.6X.30, .40 | Reserva per MAC al DHCP d'US1 |

**Versions.** L'esquema demana *Ubuntu Server* i *Ubuntu Desktop* sense fixar la versió. Als exemples fem servir la 22.04, però pots fer servir una LTS més nova.

### Com s'avalua la RA2

La rúbrica de la RA2 té **14 apartats ordinaris** (d.1–d.5, e.1, g.1–g.6, i.1, i.2) i **5 apartats Extra** (instal·lació de sistemes operatius). Cada apartat val **0, 1 o 3 punts**. Les files de la rúbrica sense punts (D, E, G, I, Extra) són títols de secció. Tens els detalls a la pàgina [Avaluació](19-avaluacio.md).

| Nivell | Què vol dir |
|---|---|
| 3 punts | Funciona per a un client, aguanta un reinici i està documentat |
| 1 punt | Poc treballat o documentació deficient |
| 0 punts | No fet, molt deficient o no verificable |

## Què has de lliurar

- Un diagrama de la teva infraestructura de la RA2 amb els cinc entorns, les màquines i les xarxes.
- La taula d'adreçament real del grup (node, xarxa, adreça, com l'obté).

---
← Anterior · [Inici](README.md) · [Següent: Teoria →](01-processos-serveis.md)
