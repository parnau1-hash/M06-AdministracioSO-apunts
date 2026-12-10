[← Anterior: g.2](11-g2-comprovacio-vagrant.md) · [Inici](README.md) · [Següent: g.4 →](13-g4-comprovacio-aws.md)

# g.3 · Comprovar els serveis del CPD (Proxmox)

> **Què has de saber:** Després de reiniciar el node, tot arrenca sol, en ordre, i els serveis responen des d'un client.

### La idea comuna de tots els apartats g)

Els apartats g) demanen **comprovar el funcionament**. Una comprovació bona té tres parts:

1. **Des d'un client**, no des del mateix servidor (provar `localhost` no demostra que la xarxa, el tallafoc i el DNS funcionin).
2. **Després d'un reinici**, perquè la lletra G de la rúbrica parla de la **seqüència d'engegada**: el servei ha d'arrencar sol, en l'ordre correcte.
3. **Amb la seqüència d'arrencada a la vista**: `systemd-analyze critical-chain <servei>.service` a Linux o l'ordre d'arrencada a Proxmox.

### La prova principal: reiniciar el node

1. Anota l'estat: `qm list`, `pct list` i els serveis de cada convidat.
2. Reinicia el node de manera ordenada (*Reboot* a la interfície web). Pacta-ho amb el grup.
3. Quan torni, **sense tocar res**, comprova:

```bash
journalctl -b -u pve-guests --no-pager      # l'ordre en què s'han engegat els convidats
qm list ; pct list                          # tots els que tenen onboot=1 han de ser "running"
```

### Proves des d'un client

| Servei | Prova | Des d'on |
|---|---|---|
| Web d'USP1 (virtualhosts) | `curl -I http://<vhost>` (amb el nom resolt pel DNS) | Una altra VM o un portàtil de l'aula |
| DNS d'USP1 | `dig @<IP_USP1> <zona> SOA +short` | Una altra VM |
| BIND9 en Docker | `dig @<IP_UBUNTU_DESKTOP> <zona> SOA +short` | Una altra VM |
| Portainer | Obrir `https://<IP_UBUNTU_DESKTOP>:9443` | Navegador |
| NFS del TrueNAS | `showmount -e <IP_TRUENAS>` i un muntatge | Un client |
| Zabbix | El panell mostra dades recents dels hosts | Navegador |
| Redmine | Obrir la web del contenidor | Navegador |
| FOG | `http://<IP_FOG>/fog/management` i un client a vmbr1 que arrenca per xarxa | Navegador / client lleuger |
| Wazuh | Els agents (1 Linux i 1 Windows) apareixen *Active* | Navegador |

Dins d'una VM, la seqüència d'arrencada: `systemd-analyze critical-chain apache2.service`.

**Errors habituals.** Engegar les VM a mà després del reinici i presentar-ho com si haguessin arrencat soles. Proves només des de la consola del node. Muntatges NFS que no tornen perquè falta `_netdev` o perquè el client arrenca abans que el TrueNAS.

## Què has de lliurar

- El registre de `pve-guests` de l'arrencada (ordre real) i `qm list` / `pct list` després del reinici.
- Almenys quatre serveis provats des d'un client després del reinici, amb sortides.
- Una cadena d'arrencada comentada d'un servei dins d'una VM.

---
[← Anterior: g.2](11-g2-comprovacio-vagrant.md) · [Inici](README.md) · [Següent: g.4 →](13-g4-comprovacio-aws.md)
