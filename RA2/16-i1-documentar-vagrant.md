[← Anterior: g.6](15-g6-apagada-supermicro.md) · [Inici](README.md) · [Següent: i.2 →](17-i2-dependencies.md)

# i.1 · Documentar els serveis gestionats amb Vagrant

> **Què has de saber:** Una fitxa per servei d'US1–US4 coherent amb el Vagrantfile real.

L'i.1 és **documentació**, però no és copiar el Vagrantfile. Es tracta que algú que no et coneix pugui entendre **què fa cada servei**, **com l'aixeca el Vagrantfile** i **com es comprova**, en cinc minuts.

### La fitxa de cada servei

Fes una taula per màquina amb aquestes columnes:

| Servei | Paquet / unitat | Procés · usuari | Port | Configuració (i d'on surt) | Línia de provisió | Comprovació |
|---|---|---|---|---|---|---|
| DNS primari | `bind9` / `named.service` | `named` · `bind` | 53 UDP/TCP | `/etc/bind/named.conf.*`, `db.*` (de `provision/fitxers/us1/`) | `us1.sh`: `apt-get install bind9` · `cp` · `enable --now named` | `dig @192.168.6X.11 xxx.yyy SOA` |
| DHCP | `isc-dhcp-server` | `dhcpd` · `dhcpd` | 67 UDP | `/etc/dhcp/dhcpd.conf`, `/etc/default/isc-dhcp-server` | `us1.sh` | `journalctl -u isc-dhcp-server` (DHCPACK) |
| Web | `apache2` | `apache2` · root (pare) + `www-data` (fills) | 80 TCP | `/etc/apache2/...` | `us1.sh` | `curl -I http://192.168.6X.11` |
| Passarel·la | nucli + `iptables-persistent` | — | — | `/etc/sysctl.d/90-pr1-router.conf`, `/etc/iptables/rules.v4` | `us1.sh` | `ip route get 1.1.1.1` des d'US2 |

(I el mateix per a US2, US3 i US4.) Les dades del procés les treus de la mateixa VM:

```bash
for s in named isc-dhcp-server apache2; do
  pid=$(systemctl show -p MainPID --value $s)
  echo "$s -> PID $pid"; ps -o pid,ppid,user,nlwp,cmd -p $pid --no-headers
done
sudo ss -tulpn | grep -E 'named|dhcpd|apache2'
```

### El Vagrantfile comentat

Al principi del Vagrantfile i de cada script, comentaris que expliquin què fa cada bloc. I a la memòria, una explicació de:

- L'**ordre** en què s'aixequen les màquines i per què (US1 primer).
- Quines provisions són `once` (per defecte) i quines `always`, i com es reaplica una provisió (`vagrant provision`, `vagrant reload --provision`).
- **D'on surt cada fitxer** de configuració (carpeta `provision/fitxers/...` del projecte, vista com a `/vagrant` dins la VM).
- Què **no** fa el Vagrantfile (per exemple, l'instal·lador interactiu del FOG) i com s'ha fet aquesta part.

**Errors habituals.** Documentar serveis que el Vagrantfile no instal·la (comentats o fets a mà). No dir d'on surten els fitxers. Una llista de serveis sense ports, ni processos, ni comprovació.

## Què has de lliurar

- Una fitxa per a cada servei d'US1, US2, US3 i US4 amb les set columnes.
- El Vagrantfile i els scripts comentats (o un annex amb el codi i un apartat que l'expliqui).
- La sortida que confirma procés, usuari i port de cada servei.

---
[← Anterior: g.6](15-g6-apagada-supermicro.md) · [Inici](README.md) · [Següent: i.2 →](17-i2-dependencies.md)
