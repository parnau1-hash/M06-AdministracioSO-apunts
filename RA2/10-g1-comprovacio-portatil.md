[← Anterior: e.1](09-e1-apagada-proxmox.md) · [Inici](README.md) · [Següent: g.2 →](11-g2-comprovacio-vagrant.md)

# g.1 · Comprovar els serveis de les VM del portàtil

> **Què has de saber:** Provar des dels clients que els serveis de WS1 funcionen i que UD2 arrenca per xarxa.

### La idea comuna de tots els apartats g)

Els apartats g) demanen **comprovar el funcionament**. Una comprovació bona té tres parts:

1. **Des d'un client**, no des del mateix servidor (provar `localhost` no demostra que la xarxa, el tallafoc i el DNS funcionin).
2. **Després d'un reinici**, perquè la lletra G de la rúbrica parla de la **seqüència d'engegada**: el servei ha d'arrencar sol, en l'ordre correcte.
3. **Amb la seqüència d'arrencada a la vista**: `systemd-analyze critical-chain <servei>.service` a Linux o l'ordre d'arrencada a Proxmox.

### Proves per servei

| Servei (màquina) | Prova | Des d'on | Què has de veure |
|---|---|---|---|
| DNS del domini (WS1) | `Resolve-DnsName ws1.grupX.xxx.yyy` · `nslookup grupX.xxx.yyy` | WC1 | La IP de WS1 |
| Reenviador (WS1 → US1) | `Resolve-DnsName www.debian.org` | WC1 | Resol un nom extern |
| DHCP Windows (WS1) | `ipconfig /release` i `ipconfig /renew` | WC1 | Rep la IP de la seva reserva i `Servidor DHCP` = WS1 |
| AD DS (WS1) | `nltest /dsgetdc:grupX.xxx.yyy` | WC1 | Troba WS1 com a DC |
| Domini des de Linux | `getent passwd usuari@grupX.xxx.yyy` | UD1 | Retorna l'usuari del domini |
| Arrencada per xarxa | Engegar UD2 | — | DHCP → TFTP → Puppy (captura de cada pantalla) |

### La seqüència d'arrencada de WS1

Windows no té `systemd-analyze`, però pots veure quan ha arrencat cada servei al **Visor d'esdeveniments** (*Registres de Windows → Sistema*, origen *Service Control Manager*, esdeveniment **7036**: «el servei X ha entrat en estat d'execució»):

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'; Id=7036} -MaxEvents 40 |
  Where-Object Message -match 'DNS|DHCP|Active Directory|Netlogon' |
  Format-Table TimeCreated, Message -Wrap
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Ordena'ls per hora i veuràs que el DNS i AD DS arrenquen abans que Netlogon, que en depèn.

**Errors habituals.** Fer totes les proves des de WS1. WC1 amb un DNS que no és WS1 (no troba el domini, però sí Internet, i sembla que funciona). Captures d'UD2 que no mostren que arrenca per xarxa.

## Què has de lliurar

- Una taula de proves (servei · prova · node · resultat) amb les sortides en text.
- La prova després d'un reinici de WS1 i la seqüència d'arrencada dels seus serveis (esdeveniments 7036).
- Les captures de l'arrencada d'UD2 per xarxa.

---
[← Anterior: e.1](09-e1-apagada-proxmox.md) · [Inici](README.md) · [Següent: g.2 →](11-g2-comprovacio-vagrant.md)
