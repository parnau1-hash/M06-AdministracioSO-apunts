[← Anterior: g.3](12-g3-comprovacio-proxmox.md) · [Inici](README.md) · [Següent: g.5 →](14-g5-comprovacio-isard.md)

# g.4 · Comprovar els serveis al núvol (AWS)

> **Què has de saber:** La web respon des de fora d'AWS per IPv4 i IPv6, amb certificat vàlid, i torna després d'un reinici.

### La idea comuna de tots els apartats g)

Els apartats g) demanen **comprovar el funcionament**. Una comprovació bona té tres parts:

1. **Des d'un client**, no des del mateix servidor (provar `localhost` no demostra que la xarxa, el tallafoc i el DNS funcionin).
2. **Després d'un reinici**, perquè la lletra G de la rúbrica parla de la **seqüència d'engegada**: el servei ha d'arrencar sol, en l'ordre correcte.
3. **Amb la seqüència d'arrencada a la vista**: `systemd-analyze critical-chain <servei>.service` a Linux o l'ordre d'arrencada a Proxmox.

### Proves des de fora d'AWS

Fes-les des del portàtil o des del mòbil, **no** des de la mateixa instància:

```bash
curl -I http://<ELASTIC_IP>/
curl -I https://amazon.<el_vostre_domini>/          # certificat vàlid: cap error de TLS
curl -6 -I https://amazon.<el_vostre_domini>/       # IPv6, si en teniu
dig +short amazon.<el_vostre_domini> A AAAA         # el DNS apunta a l'Elastic IP
nc -vz <ELASTIC_IP> 22                              # el port SSH respon (des de la IP permesa)
```

La prova amb IPv6 l'esquema demana fer-la **amb un mòbil amb IPv6** (per exemple, amb les dades mòbils i una web de prova d'IPv6).

### Després d'un reinici

```bash
sudo reboot
# quan torni:
systemctl is-active apache2 ; systemd-analyze critical-chain apache2.service
```

I repeteix el `curl` des de fora. Si la IP no ha canviat (Elastic IP) i la web respon, el g.4 està complet.

### Mòduls i autenticació

```bash
curl -s http://<ELASTIC_IP>/server-status?auto | head      # si l'has obert a la teva IP
curl -I https://<domini>/privat/                            # 401 Unauthorized sense credencials
curl -I -u usuari:contrasenya https://<domini>/privat/      # 200 amb credencials (no les posis a la memòria)
```

**Errors habituals.** Provar amb `curl localhost` dins de la instància. Certificat autosignat presentat com a vàlid. Proves fetes abans de configurar l'Elastic IP.

## Què has de lliurar

- Les sortides dels `curl` des de fora (IPv4, HTTPS i, si en teniu, IPv6) amb l'hora visible.
- La prova després d'un reinici de la instància.
- La captura de la prova amb el mòbil per IPv6.

---
[← Anterior: g.3](12-g3-comprovacio-proxmox.md) · [Inici](README.md) · [Següent: g.5 →](14-g5-comprovacio-isard.md)
