[← Anterior: h.1](07-h1-manual-copies.md) · [Inici](README.md) · [Següent: I.2–I.5 →](09-I-ansible.md)

# I.1 · Vagrantfile general: quatre màquines, quatre xarxes i br0

> **Què has de saber:** Escriure el Vagrantfile complet amb US1–US4, les xarxes NAT, Host-Only, Bridge RJ45 i Interna, i el pont br0 a US1.

L'apartat I.1 demana la **configuració general** del Vagrantfile: **quatre màquines** (US1, US2, US3, US4), **quatre tipus de xarxa** (NAT, Host-Only, Bridge RJ45 i Interna) i el **pont br0 entre la Interna i el Bridge RJ45**.

## Les xarxes de cada màquina

| Xarxa | Per a què serveix | US1 | US2 | US3 | US4 |
|---|---|---|---|---|---|
| NAT (adaptador 1) | Internet per instal·lar paquets i `vagrant ssh` | ✓ | ✓ | ✓ | ✓ |
| Host-Only 192.168.6X.0 | Xarxa del portàtil: DHCP, DNS, arrencada per xarxa, Ansible | .11 fixa | .12 reserva | .13 reserva | .14 reserva |
| Interna `pr1-interna-X` | Xarxa interna 192.168.15X.0/24, compartida amb el CPD | dins de br0 | .k2 | .k3 | .k4 |
| Bridge RJ45 | Surt pel cable del portàtil cap al switch del grup | dins de br0 | — | — | — |

Segons l'esquema, **només US1** té Bridge. US2–US4 arriben al CPD per la Interna, a través del pont d'US1.

## Què és br0

Un **pont** (*bridge*) és un **switch dins de la màquina**: uneix dues targetes en un mateix segment de xarxa. A US1, br0 uneix:

- la targeta de la **xarxa interna** de VirtualBox (on hi ha US2–US4), i
- la targeta **Bridge** connectada al cable RJ45 del portàtil (on hi ha el switch del grup i el Proxmox).

Resultat: la xarxa interna del portàtil i la **vmbr0** del Proxmox (192.168.15X.0/24) són **el mateix segment**. US3 pot muntar l'NFS del TrueNAS sense passar per cap router.

El cable va al **switch del grup**. br0 arriba a la **vmbr0**, no a la vmbr1 (192.168.16X.0/24), que és la xarxa independent de dins del CPD (pàgina de context).

```mermaid
flowchart LR
  US2["US2 .k2"] --- INT(("xarxa interna<br/>VirtualBox"))
  US3["US3 .k3"] --- INT
  US4["US4 .k4"] --- INT
  INT --- E9["enp0s9"]
  subgraph US1["US1"]
    E9 --- BR["br0<br/>192.168.15X.k1"]
    BR --- E10["enp0s10"]
  end
  E10 --- RJ["Targeta RJ45<br/>del portàtil"] --- SW["Switch del grup"] --- PVE["Proxmox vmbr0<br/>TrueNAS"]
```

Tres regles del pont:

1. **La IP va a br0**, no a les targetes que en formen part (`enp0s9` i `enp0s10` es queden sense IP).
2. Les dues targetes han de tenir el **mode promiscu** permès a VirtualBox (`allow-all`); si no, VirtualBox descarta les trames que no van a la MAC de la VM i el pont no passa trànsit.
3. Fes servir **cable** (RJ45): els adaptadors Wi-Fi no deixen passar bé trames amb altres MAC.

**El DHCP d'US1 no escolta mai a br0** (només a la Host-Only): si ho fes, donaria adreces a tot el grup i al CPD.

## El Vagrantfile complet

Continua el de la RA2. Els canvis per a la RA3 estan marcats amb `# RA3`.

```ruby
# -*- mode: ruby -*-
# PR1 · M06 · Vagrantfile general (RA3 I.1) · grup X · alumne k
GRUP   = 0                               # número del grup (X)
ALUMNE = 1                               # RA3: número d'alumne dins del grup (k = 1..4)
HO     = "192.168.6#{GRUP}"              # Host-Only 192.168.6X.0/24
INT    = "192.168.15#{GRUP}"             # Interna 192.168.15X.0/24 = vmbr0 del Proxmox
BRIDGE = "<nom de la targeta RJ45>"      # RA3: VBoxManage list bridgedifs | grep ^Name

MAQUINES = [
  { nom: "us1", n: 1, mem: 2048, cpu: 2 },
  { nom: "us2", n: 2, mem: 1024, cpu: 1 },
  { nom: "us3", n: 3, mem: 2048, cpu: 2 },
  { nom: "us4", n: 4, mem: 1024, cpu: 1 },
]

Vagrant.configure("2") do |config|
  config.vm.box = "pr1/ubuntu-server"    # la box de l'institut (RA2)
  config.vm.boot_timeout = 600

  MAQUINES.each do |mq|                  # US1 primer: les altres en depenen
    config.vm.define mq[:nom], primary: (mq[:nom] == "us1") do |m|
      m.vm.hostname = mq[:nom]
      ho_ip  = "#{HO}.1#{mq[:n]}"                    # .11 .. .14
      int_ip = "#{INT}.#{ALUMNE}#{mq[:n]}"           # .k1 .. .k4
      mac_ho = "08002700#{GRUP}01#{mq[:n]}"          # MAC de la reserva DHCP

      if mq[:nom] == "us1"
        m.vm.network "private_network", ip: ho_ip, netmask: "255.255.255.0"            # NIC2 Host-Only (fixa)
        m.vm.network "private_network", ip: int_ip, auto_config: false,
                     virtualbox__intnet: "pr1-interna-#{GRUP}"                        # NIC3 Interna -> br0
        m.vm.network "public_network", bridge: BRIDGE, auto_config: false             # NIC4 Bridge RJ45 -> br0
      else
        m.vm.network "private_network", ip: ho_ip, mac: mac_ho, auto_config: false    # NIC2 Host-Only (reserva)
        m.vm.network "private_network", ip: int_ip,
                     virtualbox__intnet: "pr1-interna-#{GRUP}"                        # NIC3 Interna
      end

      m.vm.provider "virtualbox" do |vb|
        vb.name   = "#{mq[:nom].upcase}-G#{GRUP}"
        vb.memory = mq[:mem]
        vb.cpus   = mq[:cpu]
        vb.linked_clone = true
        vb.customize ["modifyvm", :id, "--groups", "/PR1-G#{GRUP}"]
        if mq[:nom] == "us1"                                                          # RA3: br0
          vb.customize ["modifyvm", :id, "--nicpromisc3", "allow-all"]
          vb.customize ["modifyvm", :id, "--nicpromisc4", "allow-all"]
        end
      end

      # Capa 1 · Vagrant (shell): el mínim perquè la màquina funcioni i Ansible hi pugui entrar
      m.vm.provision "base", type: "shell", path: "provision/comu.sh"
      if mq[:nom] == "us1"
        m.vm.provision "xarxa", type: "shell", path: "provision/us1-xarxa.sh"      # br0, gateway, DHCP
      else
        m.vm.provision "xarxa", type: "shell", path: "provision/client-xarxa.sh"   # IP per DHCP a la Host-Only (RA2)
      end
      m.vm.provision "ansible-client", type: "shell", path: "provision/ansible-client.sh"   # RA3
      if mq[:nom] == "us1"
        m.vm.provision "controlador", type: "shell", path: "provision/ansible-controlador.sh"   # RA3
        # Capa 2 · Ansible: els serveis de les quatre màquines (quan totes ja estan aixecades)
        m.vm.provision "desplegament", type: "shell", run: "never",
          inline: "sudo -iu ansible ansible-playbook /vagrant/ansible/site.yml"
      end
    end
  end
end
```

Per què cada canvi:

- La **Interna d'US1** porta `auto_config: false`: Vagrant no hi posa la IP, perquè la posarà br0. La `ip:` es posa igualment perquè Vagrant la demana en una `private_network`.
- El **Bridge** porta `bridge: BRIDGE` (el nom exacte de la targeta RJ45; si no coincideix, `vagrant up` et preguntarà) i `auto_config: false`.
- `--nicpromisc3` i `--nicpromisc4` són els adaptadors 3 (Interna) i 4 (Bridge) d'US1.
- `client-xarxa.sh` (US2–US4) és el de la RA2: posa la Host-Only (`enp0s8`) en DHCP amb mètrica 50, perquè rebin la IP de la reserva i facin servir US1 de passarel·la.
- El provisionador **`desplegament`** té `run: "never"`: no s'executa amb `vagrant up`, sinó quan tu ho demanes, quan les quatre màquines ja existeixen (pàgina *Ansible*).

## El pont amb netplan (dins d'US1)

Primer, comprova com es diuen les targetes (amb l'ordre del Vagrantfile, normalment `enp0s3` NAT, `enp0s8` Host-Only, `enp0s9` Interna, `enp0s10` Bridge):

```bash
ip -br link                       # noms i MAC
```

`provision/fitxers/us1/60-br0.yaml` (l'script `us1-xarxa.sh` el copia a `/etc/netplan/`):

```yaml
network:
  version: 2
  ethernets:
    enp0s9:  { dhcp4: false }     # Interna (sense IP: és dins del pont)
    enp0s10: { dhcp4: false }     # Bridge RJ45 (sense IP: és dins del pont)
  bridges:
    br0:
      interfaces: [enp0s9, enp0s10]
      addresses: [192.168.15X.k1/24]     # la IP d'US1 a la interna, al pont
      parameters:
        stp: false
        forward-delay: 0
```

Fragment de `provision/us1-xarxa.sh`:

```bash
install -m 600 /vagrant/provision/fitxers/us1/60-br0.yaml /etc/netplan/60-br0.yaml   # 600: netplan ho exigeix
netplan generate && netplan apply
```

**Si a la RA2 la Bridge d'US1 prenia una IP de l'aula** (per als secundaris DNS dels companys), ara aquesta IP la pren **br0**: afegeix a br0 `dhcp4: true` i `dhcp4-overrides: { use-routes: false }` (així no canvia la ruta per defecte). br0 tindrà dues adreces: la de la interna (fixa) i la de l'aula (per DHCP). *[PENDENT DE CONFIRMAR: depèn de si el cable del portàtil va al switch del grup o a la xarxa de l'aula.]*

**No toquis `enp0s3`** (la NAT): és per on Vagrant entra a la màquina. El permís **600** és obligatori: amb permisos més oberts, netplan es queixa (*Permissions ... are too open*), i era un dels errors del Vagrantfile de l'any passat.

La resta de `us1-xarxa.sh` és el que ja tenies a la RA2: `ip_forward` i MASQUERADE persistents (gateway) i el DHCP per reserva MAC a la Host-Only. Va a la capa 1 perquè **US2–US4 necessiten el DHCP d'US1 per tenir IP a la Host-Only**, i Ansible hi entra per aquesta IP.

## Comprovar-ho

```bash
vagrant ssh us1
ip -br address show br0           # br0  UP  192.168.15X.k1/24
bridge link                       # enp0s9 i enp0s10: "master br0 state forwarding"
ip -br address show enp0s9        # sense IP (correcte)
ping -c2 192.168.15X.k2           # US2 per la interna, a través del pont
ping -c2 <IP_PROXMOX>             # el Proxmox per la Bridge, a través del pont
exit
vagrant ssh us3 -c "ping -c2 <IP_TRUENAS>"    # US3 arriba al TrueNAS a través de br0
```

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| br0 té IP però no arriba a res | Mode promiscu no permès | `--nicpromisc3/4 allow-all`; `vagrant reload us1` |
| `bridge link` no mostra res | El YAML no s'ha aplicat o els noms de targeta no són aquests | `ip -br link`; `netplan generate` mostra l'error |
| `vagrant up` es penja després d'aplicar netplan | El YAML ha tocat `enp0s3` (la NAT) | No declaris `enp0s3` al fitxer del pont |
| *Permissions for /etc/netplan/60-br0.yaml are too open* | Fitxer amb permisos 644 o 777 | `install -m 600` |
| No arribes al Proxmox però sí a US2 | El cable no està connectat, o la targeta del Bridge és la Wi-Fi | `BRIDGE` = la targeta RJ45 |
| Adreça duplicada a la interna | Dos alumnes amb el mateix bloc | Cada alumne, el seu `ALUMNE` |

## Què has de lliurar

- El Vagrantfile complet i comentat (amb els canvis de la RA3).
- El fitxer de netplan de br0 i `ip -br address` + `bridge link` a US1.
- Una prova de trànsit a través del pont: d'US2 o US3 cap al Proxmox o el TrueNAS.
- Un diagrama de les xarxes de les quatre màquines (pots partir del d'aquesta pàgina).

---
[← Anterior: h.1](07-h1-manual-copies.md) · [Inici](README.md) · [Següent: I.2–I.5 →](09-I-ansible.md)
