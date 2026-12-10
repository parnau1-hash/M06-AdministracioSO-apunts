[← Anterior: g.4](13-g4-comprovacio-aws.md) · [Inici](README.md) · [Següent: g.6 →](15-g6-apagada-supermicro.md)

# g.5 · Comprovar els serveis al núvol (Isard)

> **Què has de saber:** DD1 s'instal·la per xarxa des d'US2 i després surt a Internet amb US2 com a router.

### La idea comuna de tots els apartats g)

Els apartats g) demanen **comprovar el funcionament**. Una comprovació bona té tres parts:

1. **Des d'un client**, no des del mateix servidor (provar `localhost` no demostra que la xarxa, el tallafoc i el DNS funcionin).
2. **Després d'un reinici**, perquè la lletra G de la rúbrica parla de la **seqüència d'engegada**: el servei ha d'arrencar sol, en l'ordre correcte.
3. **Amb la seqüència d'arrencada a la vista**: `systemd-analyze critical-chain <servei>.service` a Linux o l'ordre d'arrencada a Proxmox.

### La prova: instal·lar DD1 per xarxa

1. A Isard, DD1 amb la xarxa **PersonalX** (i Default, al principi, si cal) i l'arrencada per xarxa la primera.
2. A US2, segueix el registre mentre engegues DD1:

```bash
journalctl -u isc-dhcp-server -f            # DHCPDISCOVER → DHCPOFFER → DHCPREQUEST → DHCPACK
sudo tcpdump -ni <IF_PERSONAL> port 69      # la lectura de pxelinux.0 (o bootnetx64.efi)
```

3. A DD1 apareix el menú de l'instal·lador de Debian. Instal·la Debian amb escriptori (és l'**Extra.5**).
4. Quan acabi, **treu la xarxa Default de DD1** i comprova que surt a Internet per US2:

```bash
ip route                    # default via 192.168.150.1 (US2)
ping -c2 1.1.1.1 ; ping -c2 deb.debian.org
tracepath -n 1.1.1.1        # el primer salt és US2
```

### Seqüència d'arrencada d'US2

Després de reiniciar US2: `systemd-analyze critical-chain isc-dhcp-server.service`. Si el DHCP falla a l'arrencada, sol ser perquè ha arrencat abans que la interfície tingués IP: el registre ho dirà.

**Errors habituals.** No guardar el registre del DHCP i del TFTP (només la captura de l'instal·lador). DD1 que encara té la Default i surt a Internet per allà, no per US2. Oblidar el MASQUERADE persistent.

## Què has de lliurar

- Les línies del registre de DHCP (DHCPACK) i la lectura TFTP mentre arrenca DD1.
- La captura del menú de l'instal·lador arrencat per xarxa.
- `ip route` i `tracepath` de DD1 sense la Default.

---
[← Anterior: g.4](13-g4-comprovacio-aws.md) · [Inici](README.md) · [Següent: g.6 →](15-g6-apagada-supermicro.md)
