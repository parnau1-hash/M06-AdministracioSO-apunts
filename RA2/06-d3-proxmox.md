[← Anterior: d.2](05-d2-us2-us3-us4.md) · [Inici](README.md) · [Següent: d.4 →](07-d4-aws.md)

# d.3 · Iniciar els serveis del CPD (Proxmox)

> **Què has de saber:** Arrencada automàtica i ordenada de les VM i contenidors de Proxmox i dels serveis que hi corren.

Al CPD, el grup té un servidor **Supermicro** amb **Proxmox VE** (hipervisor de tipus 1, basat en Debian). Hi corren les màquines de l'esquema:

| Convidat | Tipus | Serveis principals |
|---|---|---|
| USP1 | VM Ubuntu Server | Apache2 amb virtualhosts, còpia de BIND9 d'US1 |
| WS1P | VM Windows Server 2025 (sense AD DS) | (opcional) agent de Wazuh amb Sysmon |
| TrueNAS | VM | NFS (disc *BackUps*), iSCSI |
| Zabbix | VM (appliance importat en `.qcow2`) | Monitoratge, notificacions a Telegram |
| Redmine | Contenidor LXC (TurnKey) | Gestió de projectes |
| FOG | VM AlmaLinux 9 | FOG i DHCP a vmbr1 (amb forward i masquerade) |
| Client lleuger | VM Xubuntu/Lubuntu a vmbr1 | Client de FOG |
| Ubuntu Desktop | VM | Docker CE, BIND9 en Docker, Portainer |
| USWA | VM Ubuntu Server | Servidor Wazuh |

**Iniciar** els serveis del CPD vol dir que, quan el node s'engega (per exemple després d'un tall de llum), **cada convidat arrenca sol i en l'ordre correcte**, i que dins de cada convidat els serveis estan habilitats.

### Arrencada automàtica i ordre

Cada VM o contenidor té dues opcions (*Opcions* a la interfície web):

- **Start at boot** (`onboot`): si és 1, el convidat s'engega quan arrenca el node.
- **Start/Shutdown order** (`startup`): `order=` (número d'ordre: primer els més petits), `up=` (segons d'espera abans d'engegar el següent) i `down=` (segons màxims d'espera per a l'apagada d'aquest convidat).

En **apagar** el node, Proxmox fa servir l'**ordre invers**: primer s'aturen els últims que han arrencat. Els convidats sense ordre s'engeguen després dels que en tenen.

**Quin ordre?** Pensa en les dependències. El TrueNAS (emmagatzematge) i els DNS han d'estar a punt abans que els clients que els fan servir:

| Ordre | Convidat | Per què |
|---|---|---|
| 1 | TrueNAS | Altres hi munten NFS |
| 2 | USP1 (DNS i web) | Resol noms per als altres |
| 3 | FOG, Zabbix, Ubuntu Desktop (Docker) | Serveis que depenen de 1 i 2 |
| 4 | Redmine (LXC), USWA | Aplicacions |
| 5 | WS1P, client lleuger | Clients |

### Des de la línia d'ordres (shell del node, com a root)

```bash
qm list ; pct list                                      # VM i contenidors (amb el seu ID)
qm set <ID_TRUENAS> --onboot 1 --startup order=1,up=60
qm set <ID_USP1>    --onboot 1 --startup order=2,up=30
pct set <ID_REDMINE> --onboot 1 --startup order=4
qm config <ID_USP1> | grep -E 'onboot|startup|agent'
```

Els ID (100, 101...) són els del vostre node. **Alternativa gràfica:** selecciona la VM → *Opcions* → doble clic a *Inicia en arrencar* i a *Ordre d'inici/aturada*.

### Agent de convidat (QEMU Guest Agent)

L'agent permet a Proxmox demanar a la VM que s'apagui i llegir-ne informació (IP, sistema). És clau per a l'apartat e.1.

```bash
qm set <ID> --agent enabled=1                 # al node (cal apagar i engegar la VM perquè s'apliqui)
sudo apt-get install -y qemu-guest-agent      # dins de la VM Ubuntu
sudo systemctl enable --now qemu-guest-agent
qm agent <ID> ping && echo "l'agent respon"   # al node
```

A Windows, l'agent ve als controladors **VirtIO** (ISO `virtio-win`). TrueNAS i l'appliance de Zabbix poden dur-lo ja instal·lat o no: comprova-ho.

### Serveis dins dels convidats

```bash
# USP1
systemctl is-enabled apache2 named ; systemctl is-active apache2 named
# Ubuntu Desktop amb Docker: el contenidor ha de tornar sol
docker ps --format 'table {{.Names}}\t{{.Status}}'
docker update --restart unless-stopped <contenidor_bind9>
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' <contenidor_bind9>
```

### La xarxa del node

Recorda la configuració de l'esquema: **vmbr0** a 192.168.15X.0/24 (amb DNS 172.30.5.6 i 172.30.5.7 i passarel·la 192.168.1.8 per tenir Internet) i **vmbr1** a 192.168.16X.0/24, independent, on el FOG fa DHCP i fa *forward* i *masquerade* per donar Internet als clients.

**Errors habituals.** VM engegades a mà però sense `onboot`. Tots els convidats amb el mateix ordre (o sense). Clients NFS que arrenquen abans del TrueNAS. Contenidors Docker sense política de reinici. VM gestionades per **HA** (alta disponibilitat): l'HA les engega pel seu compte i no segueix l'ordre.

## Què has de lliurar

- Taula d'ordre d'arrencada justificada (convidat · ID · order · up · down · per què).
- `qm config` / `pct config` de cada convidat amb `onboot` i `startup` (o captura de les opcions).
- L'estat dels serveis dins d'almenys tres convidats, inclòs el contenidor Docker amb la seva política de reinici.

---
[← Anterior: d.2](05-d2-us2-us3-us4.md) · [Inici](README.md) · [Següent: d.4 →](07-d4-aws.md)
