[← Anterior: d.4](07-d4-aws.md) · [Inici](README.md) · [Següent: e.1 →](09-e1-apagada-proxmox.md)

# d.5 · Iniciar els serveis al núvol (Isard)

> **Què has de saber:** US2 a Isard amb DHCP i TFTP a la xarxa personal per instal·lar DD1 per xarxa.

**IsardVDI** és la plataforma d'escriptoris virtuals que fa servir el centre. Al PR1 hi muntes un petit entorn d'**instal·lació per xarxa**:

- **US2** (Ubuntu Server) amb dues xarxes: **Default** (NAT, per tenir Internet) i **PersonalX** (una xarxa interna només teva). Hi corren un **servidor DHCP** i un **servidor TFTP** amb els fitxers d'instal·lació per xarxa (*netboot*) de Debian.
- **DD1** (Debian Desktop) amb **PersonalX** i, al principi, Default. Arrenca per xarxa des d'US2, s'instal·la i, al final, se li **treu la Default**: US2 passa a ser el seu **router**.

Rang de la xarxa personal: **192.168.15X.0/28**, on X és el número del grup (16 adreces: 14 d'útils, de la .1 a la .14). És la mateixa per a tots els membres del grup: a Isard, cada escriptori té la seva xarxa personal aïllada, i per això no xoquen. Tampoc xoca amb la xarxa interna 192.168.15X.0/24 del portàtil, perquè són entorns diferents que no es veuen entre ells.

### Les peces d'Isard

| Peça | Què és |
|---|---|
| **Escriptori** | Una màquina virtual |
| **Plantilla** | Un escriptori convertit en base per crear-ne d'altres |
| **Xarxa personal** | Una xarxa aïllada que només veuen els teus escriptoris |
| **Mitjans** | ISO que pots connectar a un escriptori |

### US2: IP fixa a la xarxa personal

```yaml
# /etc/netplan/60-personal.yaml (permisos 600) · interfície i adreces d'exemple
network:
  version: 2
  ethernets:
    enp2s0:
      addresses: [192.168.15X.1/28]
```

```bash
ip -br address                       # troba quina interfície és la de PersonalX
sudo chmod 600 /etc/netplan/60-personal.yaml && sudo netplan apply
```

### DHCP lligat només a PersonalX

`/etc/default/isc-dhcp-server`: `INTERFACESv4="enp2s0"`. I a `/etc/dhcp/dhcpd.conf`:

```text
subnet 192.168.15X.0 netmask 255.255.255.240 {
  range 192.168.15X.5 192.168.15X.14;
  option routers 192.168.15X.1;            # US2 serà el router
  option domain-name-servers 192.168.15X.1, 1.1.1.1;
  next-server 192.168.15X.1;               # el TFTP és el mateix US2
  filename "pxelinux.0";                   # BIOS; en UEFI: "debian-installer/amd64/bootnetx64.efi"
}
```

**Molt important:** el DHCP **no** pot respondre a la xarxa Default. Un DHCP a la xarxa equivocada pot deixar sense adreça altres escriptoris.

### TFTP amb el netboot de Debian

```bash
sudo apt-get install -y isc-dhcp-server tftpd-hpa
cd /tmp && wget https://deb.debian.org/debian/dists/stable/main/installer-amd64/current/images/netboot/netboot.tar.gz
sudo tar -xzf netboot.tar.gz -C /srv/tftp
ls /srv/tftp                          # pxelinux.0, debian-installer/, ...
sudo systemctl enable --now isc-dhcp-server tftpd-hpa
sudo ss -ulpn | grep -E ':67|:69'      # dhcpd al 67 i in.tftpd al 69
```

### US2 com a router

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/90-router.conf && sudo sysctl --system
sudo iptables -t nat -A POSTROUTING -o <IF_DEFAULT> -j MASQUERADE
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y iptables-persistent && sudo netfilter-persistent save
```

**Errors habituals.** El DHCP escolta a la Default. La interfície de PersonalX no té IP fixa i `isc-dhcp-server` no arrenca. Falten els fitxers de netboot a `/srv/tftp`. El `filename` no correspon al mode d'arrencada de DD1 (BIOS o UEFI).

## Què has de lliurar

- Captura de l'escriptori US2 a Isard amb les dues xarxes.
- `systemctl status` d'isc-dhcp-server i tftpd-hpa, i `ss -ulpn` amb els ports 67 i 69.
- La configuració del DHCP i el contingut de `/srv/tftp`.

---
[← Anterior: d.4](07-d4-aws.md) · [Inici](README.md) · [Següent: e.1 →](09-e1-apagada-proxmox.md)
