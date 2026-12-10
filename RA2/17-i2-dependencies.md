[← Anterior: i.1](16-i1-documentar-vagrant.md) · [Inici](README.md) · [Següent: Extra →](18-extra-instal-lacions.md)

# i.2 · Relació i dependència entre serveis de diferents màquines

> **Què has de saber:** Un mapa de dependències, una matriu i una prova de fallada controlada.

Cap servei del PR1 funciona sol. L'i.2 et demana **explicar qui depèn de qui** perquè la infraestructura funcioni, i **demostrar-ho**.

### Tipus de dependència

| Tipus | Exemple |
|---|---|
| **Xarxa** | Les VM internes necessiten US1 com a passarel·la per sortir a Internet |
| **Adreça** | US2–US4, UD1 i UD2 necessiten el DHCP d'US1 per tenir IP |
| **Nom** | Tothom necessita un DNS; WS1 reenvia a US1; US1 delega el 3r nivell a WS1 |
| **Dades** | US2 copia les zones d'US1; US3 munta l'NFS del TrueNAS; USP1 és una còpia d'US1 |
| **Autenticació** | WC1 i UD1 necessiten AD DS de WS1 (Kerberos, LDAP) |
| **Arrencada** | UD2 necessita DHCP (US1) + TFTP i HTTP (US4); DD1 necessita US2 a Isard |

### El mapa

```mermaid
flowchart LR
    US1["US1<br/>DHCP · DNS · gateway"]
    US2["US2<br/>DNS sec. · NGINX"]
    US3["US3<br/>FOG · LAMP · NFS"]
    US4["US4<br/>iPXE · TFTP · Apache"]
    WS1["WS1<br/>AD DS · DNS · DHCP"]
    WC1["WC1"]
    UD1["UD1"]
    UD2["UD2"]
    TN["TrueNAS (CPD)"]
    US2 -- "IP, gateway, zona" --> US1
    US3 -- "IP, gateway, nom" --> US1
    US4 -- "IP, gateway, nom" --> US1
    US2 -- "proxy cap a" --> US3
    US3 -- "NFS" --> TN
    UD2 -- "DHCP" --> US1
    UD2 -- "TFTP + HTTP" --> US4
    UD1 -- "DHCP" --> US1
    UD1 -- "imatge" --> US3
    UD1 -- "DNS · auth" --> WS1
    WC1 -- "DNS · DHCP · auth" --> WS1
    WS1 -- "reenviador" --> US1
    US1 -- "delegació" --> WS1
```

Afegeix-hi també les dependències dels altres entorns (Proxmox: tothom → TrueNAS i USP1; Isard: DD1 → US2).

### La matriu

| Servei (qui el fa servir) | Necessita | Tipus | Si la dependència cau... |
|---|---|---|---|
| US2, US3, US4, UD1, UD2 | DHCP d'US1 | Adreça | En renovar, es queden sense IP a la Host-Only |
| Totes les VM internes | US1 passarel·la | Xarxa | Sense Internet ni actualitzacions |
| US2 DNS secundari | US1 DNS primari | Dades | Continua responent fins que caduca la zona (*expire* del SOA) |
| WS1 (noms externs) | US1 reenviador | Nom | Els clients del domini no resolen noms d'Internet |
| Qui pregunta a US1 per grupX | WS1 (delegació) | Nom | No es resol el subdomini del domini |
| WC1, UD1 | WS1 AD DS + DNS | Autenticació | No es pot iniciar sessió de domini (excepte credencials en memòria cau) |
| UD2 | US1 DHCP + US4 TFTP/HTTP | Arrencada | No arrenca cap sistema |
| US3 | TrueNAS NFS | Dades | Sense còpies al disc de xarxa |

### Dependències dins d'una màquina

systemd també té dependències entre unitats. Pots mostrar-ne alguna:

```bash
systemctl list-dependencies named.service | head
systemctl cat isc-dhcp-server.service | grep -E 'After|Wants|Requires'
```

A Windows: `Get-Service DNS -RequiredServices` i `Get-Service NTDS -DependentServices`.

### Fallada controlada

Tria una dependència, **atura-la** i observa l'efecte en una altra màquina. Després torna-la a engegar. Exemple:

```bash
# A US1:
sudo systemctl stop named
# A UD1 / WC1: intenta resoldre un nom extern a través de WS1 (reenviador)
#   Resolve-DnsName www.debian.org      -> falla o triga
# A US2: el secundari continua responent la zona
#   dig @192.168.6X.12 us3.xxx.yyy +short -> 192.168.6X.13
# A US1:
sudo systemctl start named
```

Documenta-ho com un experiment: hipòtesi (què esperes que passi), prova, resultat i conclusió.

**Errors habituals.** Un diagrama de xarxa físic (cables i xarxes) en lloc d'un de dependències entre serveis. Oblidar la passarel·la. No detectar la dependència circular entre DNS i AD DS a WS1. Cap prova.

## Què has de lliurar

- El diagrama de dependències entre serveis de diferents màquines (de tots els entorns).
- La matriu (servei · necessita · tipus · efecte si cau).
- Almenys una fallada controlada documentada com a experiment.

---
[← Anterior: i.1](16-i1-documentar-vagrant.md) · [Inici](README.md) · [Següent: Extra →](18-extra-instal-lacions.md)
