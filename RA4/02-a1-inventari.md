[← Anterior: Teoria](01-teoria-acces-remot.md) · [Inici](README.md) · [Següent: a.2 →](03-a2-tunel-ssh.md)

# a.1 · Inventari dels mètodes d'accés i d'administració remota

> **Què has de saber:** Fer la llista de tots els mètodes d'accés remot del projecte amb la primera pàgina de la memòria on surten instal·lats, configurats i emprats.

**Què demana la rúbrica:** *identifica els diferents mètodes d'accés i d'administració remota de sistemes emprats en aquest projecte (nom i 1a. pàgina en què apareix: instal·lat, configurat, emprat).*

És un **índex** dels accessos remots del teu projecte. Serveix perquè el professorat trobi cada accés a la memòria i perquè tu vegis si te n'has deixat algun. Per això es fa **al final**, quan la memòria ja té els números de pàgina definitius.

## Com fer-lo

1. Repassa la memòria sencera (de totes les RA) i marca cada vegada que **entres a una màquina sense ser-hi davant**: un `ssh`, un `vagrant ssh`, la web de Proxmox, una connexió RDP, una consola RSAT, la web del TrueNAS...
2. Cada **mètode** és una fila. Si el mateix mètode es fa servir a diverses màquines (SSH a US1–US4), és una fila amb totes les màquines.
3. Per a cada fila, la **primera pàgina** on el servei apareix **instal·lat**, on el **configures** i on el **fas servir**.
4. Quan la memòria estigui acabada, **comprova les pàgines** (que hi siguin i que diguin això).

## Model de taula *[FICTÍCIA]*

| Mètode | Sistema destí | Client (des d'on) | Port | Instal·lat (pàg.) | Configurat (pàg.) | Emprat (pàg.) |
|---|---|---|---|---|---|---|
| SSH amb clau | US1–US4 | Portàtil, WC1, UD1 | 22 | 8 | 31 | 32 |
| `vagrant ssh` | US1–US4 | Portàtil | 2222→22 (NAT) | 6 | 7 | 9 |
| Ansible (per SSH) | US2–US4 des d'US1 | US1 | 22 | 40 | 41 | 42 |
| Túnel SSH | Proxmox (8006) via US1 | Portàtil o WC1 | 22 → 8006 | — | 34 | 34 |
| Escriptori remot (RDP) | WS1 | WC1 (`mstsc`), UD1 (Remmina) | 3389 | 15 | 36 | 37 |
| PowerShell Remoting | WS1 | WC1 | 5985 | 15 | 35 | 35 |
| OpenSSH de Windows | WS1 | UD1 | 22 | 15 | 35 | 38 |
| RSAT | WS1 | WC1 | LDAP, RPC | 22 | 22 | 23 |
| Web de Proxmox | Proxmox | Navegador | 8006 | 45 | 46 | 47 |
| BMC / IPMI | Supermicro | Navegador, *IPMI Tools* | 443, 623 | 44 | 44 | 48 |
| Web del TrueNAS | TrueNAS | Navegador | 443 | 50 | 50 | 51 |
| SSH amb `.pem` | AWS EC2 | Portàtil, mòbil | 22 | 55 | 55 | 56 |

## Errors habituals

- Oblidar els accessos **web** (Proxmox, TrueNAS, BMC, Portainer, FOG) i `vagrant ssh`.
- Posar pàgines que no quadren (la taula s'ha fet abans d'acabar la memòria).
- Confondre el **mètode** (SSH) amb l'**eina** (PuTTY): el mètode és el protocol o el servei; l'eina va a la columna del client.

## Què has de lliurar

- La taula d'inventari amb **tots** els mètodes del teu projecte i les pàgines (instal·lat, configurat, emprat) revisades amb la memòria acabada.

---
[← Anterior: Teoria](01-teoria-acces-remot.md) · [Inici](README.md) · [Següent: a.2 →](03-a2-tunel-ssh.md)
