[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: b.1](03-b1-permisos.md) · [Inici](README.md) · [Següent: d.1 →](05-d1-serveis.md)

# c.1 · Connectivitat en un escenari heterogeni i resolució de problemes

> **Què has de saber:** Comprovar que tots els nodes de la infraestructura es veuen entre ells (adreça, nom i port del servei), des de Linux i des de Windows, i portar un registre dels problemes trobats i de com s'han resolt.

**Què demana la rúbrica:** *comprova la interconnectivitat dels diferents nodes de la xarxa de la infraestructura de l'empresa. Resol els problemes de connectivitat apareguts en el desplegament i ús de la infraestructura.*

Dues coses: una **matriu de connectivitat** (qui arriba a qui) i un **registre d'incidències** (què va fallar durant el projecte i com ho vas arreglar). La segona és la part que demostra que **resols** problemes, no només que fas pings.

## Tres nivells de prova

Un `ping` només diu que l'adreça respon. Per a cada parella origen → destí que importa, prova els tres nivells:

| Nivell | Pregunta | Linux | Windows |
|---|---|---|---|
| 1. Adreça (capa 3) | Hi arribo? | `ping -c2 192.168.6X.10` | `Test-NetConnection 192.168.6X.11` |
| 2. Nom (DNS) | El trobo pel nom? | `resolvectl query ws1.grupX.xxx.yyy` | `Resolve-DnsName us1.xxx.yyy` |
| 3. Servei (capa 4) | El port del servei respon? | `nc -zv 192.168.15X.101 2049` | `Test-NetConnection ws1 -Port 445` |

I des de **sistemes diferents**: la mateixa prova des d'UD1 (Linux) i des de WC1 (Windows) cap a la resta. UD1 porta **`nmap`** (ho demana l'esquema), que permet mirar molts ports de cop:

```bash
nmap -p 22,53,80,88,389,445,2049,3389 192.168.6X.10-14   # serveis de WS1 i US1–US4
```

## Model de matriu *[FICTÍCIA]*

| Origen → destí | Adreça | Nom | Port del servei | Resultat |
|---|---|---|---|---|
| WC1 → WS1 | ✔ | ✔ `ws1.grupX.xxx.yyy` | 445 ✔ · 389 ✔ · 3389 ✔ | OK |
| UD1 → WS1 | ✔ | ✔ | 88 ✔ · 445 ✔ | OK (Kerberos i SMB) |
| WC1 → US1 | ✔ | ✔ `us1.xxx.yyy` | 22 ✔ · 53 ✔ | OK |
| US3 → TrueNAS | ✔ | — (per IP) | 2049 ✔ | OK |
| Proxmox → TrueNAS | ✔ | — | 2049 ✔ | OK |
| UD1 → TrueNAS (NFS) | ✔ | — | 2049 obert, però muntatge **denegat** | OK: prova negativa (b.1) |
| UD1 → WC1 | ✘ ping | ✔ | 3389 ✔ | OK: el tallafoc de Windows bloqueja l'ICMP |
| US1 → Internet | ✔ `1.1.1.1` | ✔ | 443 ✔ | OK (sortida per NAT) |

## El registre d'incidències

Una fila per problema real que hagis tingut durant el projecte: és el que demostra que el saps resoldre.

| Data | Símptoma | Prova que ho va aclarir | Causa | Solució |
|---|---|---|---|---|
| *[FICTÍCIA]* 14/11 | UD1 no entra al domini | `resolvectl status`: DNS = 192.168.6X.11 | UD1 no feia servir el WS1 com a DNS | DNS del perfil de xarxa → WS1 |
| *[FICTÍCIA]* 20/11 | `ping ws1` falla però RDP funciona | `Test-NetConnection ws1 -Port 3389` → True | Tallafoc de Windows (ICMP) | Cap: és el comportament per defecte; o regla ICMP |
| *[FICTÍCIA]* 02/12 | US3 no arrenca (es queda esperant) | Consola: *A start job is running for /mnt/copies* | `fstab` sense `nofail` i TrueNAS aturat | `_netdev,nofail,x-systemd.automount` |
| *[FICTÍCIA]* 03/12 | `kinit` falla: *Clock skew too great* | `timedatectl` vs `w32tm /query /status` | 8 minuts de diferència | `chrony` amb el WS1 com a font |

## Errors habituals

- Només pings, i concloure «no hi ha xarxa» quan el que hi ha és un tallafoc.
- Provar només per IP: el projecte funciona per **noms**.
- Provar només des d'un sistema (o només des del servidor cap a fora).
- Cap incidència documentada: en un projecte d'aquesta mida sempre n'hi ha.

## Ordres de diagnòstic que salven la tarda

```bash
ip -br addr ; ip route                       # tinc l'adreça i la ruta que toca?
resolvectl status                            # quin DNS faig servir?
ss -tulpn | grep -E ':(53|445|2049|69) '     # al servidor: el servei escolta? a quina adreça?
sudo ufw status verbose                      # tallafoc d'Ubuntu
timedatectl                                  # hora sincronitzada (Kerberos)
```

```powershell
Get-NetIPConfiguration ; Get-DnsClientServerAddress
Get-NetFirewallProfile | Select-Object Name, Enabled
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In      # deixa respondre al ping (regla per nom intern)
w32tm /query /status
```


---
[← Anterior: b.1](03-b1-permisos.md) · [Inici](README.md) · [Següent: d.1 →](05-d1-serveis.md)
