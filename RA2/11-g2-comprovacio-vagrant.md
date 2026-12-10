[← Anterior: g.1](10-g1-comprovacio-portatil.md) · [Inici](README.md) · [Següent: g.3 →](12-g3-comprovacio-proxmox.md)

# g.2 · Comprovar els serveis gestionats amb Vagrant

> **Què has de saber:** Una matriu de proves servei × client per a US1–US4, després d'un vagrant reload.

### La idea comuna de tots els apartats g)

Els apartats g) demanen **comprovar el funcionament**. Una comprovació bona té tres parts:

1. **Des d'un client**, no des del mateix servidor (provar `localhost` no demostra que la xarxa, el tallafoc i el DNS funcionin).
2. **Després d'un reinici**, perquè la lletra G de la rúbrica parla de la **seqüència d'engegada**: el servei ha d'arrencar sol, en l'ordre correcte.
3. **Amb la seqüència d'arrencada a la vista**: `systemd-analyze critical-chain <servei>.service` a Linux o l'ordre d'arrencada a Proxmox.

### Primer: reproduir

La millor prova del Vagrant és que **es reprodueix**. Fes una instantània, destrueix una màquina i torna-la a aixecar:

```bash
vagrant snapshot save us2 abans-prova
vagrant destroy -f us2 && vagrant up us2
vagrant ssh us2 -c "systemctl is-active named nginx"
```

Si torna amb els serveis actius sense tocar res a mà, el Vagrant compleix el seu objectiu.

### Matriu de proves

Fes cada prova **des d'una altra màquina** (UD1, una altra VM de Vagrant o el portàtil):

| Servei | Prova | Des d'on | Què has de veure |
|---|---|---|---|
| DHCP (US1) | `sudo dhclient -v enp0s8` · `journalctl -u isc-dhcp-server` a US1 | US2 / UD1 | DHCPACK amb la IP reservada |
| DNS primari (US1) | `dig @192.168.6X.11 us3.xxx.yyy +short` | UD1 | 192.168.6X.13 |
| DNS invers | `dig @192.168.6X.11 -x 192.168.6X.13 +short` | UD1 | us3.xxx.yyy. |
| Delegació a WS1 | `dig @192.168.6X.11 grupX.xxx.yyy NS` | UD1 | ws1.grupX.xxx.yyy |
| DNS secundari (US2) | `dig @192.168.6X.12 xxx.yyy SOA +short` | UD1 | El mateix serial que a US1 |
| Web (US1) | `curl -I http://192.168.6X.11/` | US2 / portàtil | `HTTP/1.1 200 OK` |
| Proxy invers (US2) | `curl -I http://www.xxx.yyy/` | UD1 | `200 OK` i capçalera `Server: nginx` |
| server-status | `curl -s http://192.168.6X.11/server-status?auto` | US2 | `Total Accesses`, `BusyWorkers`... |
| Passarel·la (US1) | `ip route get 1.1.1.1` · `tracepath -n 1.1.1.1` | US2 | El primer salt és 192.168.6X.11 |
| LAMP (US3) | `curl -s http://192.168.6X.13/info.php \| grep -o 'PHP Version [0-9.]*'` | US2 | La versió de PHP |
| NFS (US3) | `findmnt /mnt/backups` | US3 | Muntat des del TrueNAS |
| TFTP (US4) | `tftp 192.168.6X.14 -c get ipxe.efi` (paquet `tftp-hpa`) | US2 | Es descarrega el fitxer |
| iPXE (US4) | Engegar UD2 | — | Arrenca el Puppy |
| RADIUS (US4) | `radtest alumne1 <contrasenya> 192.168.6X.14 0 <secret>` | US2 (amb el client donat d'alta a `clients.conf`) | `Access-Accept` |

### Escoltar la xarxa

Per a DHCP i TFTP, l'evidència més clara és veure els paquets:

```bash
sudo tcpdump -ni enp0s8 port 67 or port 68 or port 69     # a US1 o US4, mentre arrenca UD2
```

### Seqüència d'arrencada

Després d'un `vagrant reload us1`:

```bash
vagrant ssh us1 -c "systemd-analyze; systemd-analyze critical-chain named.service isc-dhcp-server.service"
```

Comenta què hi veus: quant ha trigat, què ha hagut d'esperar el DNS (normalment, que la xarxa estigui a punt: `network-online.target`).

**Errors habituals.** Provar-ho tot amb `localhost`. Fer `dig` sense `@servidor` (respon el DNS de la NAT i no saps qui ha contestat). Matriu sense sortides, només amb «OK».

## Què has de lliurar

- La matriu de proves completa, amb la sortida de cada prova en text i un comentari.
- La prova de reproducció (`destroy` + `up`) d'almenys una màquina.
- `systemd-analyze critical-chain` d'un servei de cada màquina, comentat.

---
[← Anterior: g.1](10-g1-comprovacio-portatil.md) · [Inici](README.md) · [Següent: g.3 →](12-g3-comprovacio-proxmox.md)
