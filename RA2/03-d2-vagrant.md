[← Anterior: d.1](02-d1-serveis-portatil.md) · [Inici](README.md) · [Següent: d.2 →](04-d2-us1.md)

# d.2 · Vagrant: aixecar les màquines des d'un fitxer

> **Què has de saber:** Què és Vagrant, com és un Vagrantfile, les xarxes, la provisió i les ordres bàsiques.

**Vagrant** és una eina que crea i configura màquines virtuals a partir d'un fitxer de text, el **Vagrantfile**. En lloc d'instal·lar Ubuntu Server quatre vegades a mà, descrius les quatre màquines (US1, US2, US3, US4) en un fitxer i Vagrant les crea a VirtualBox i hi executa els scripts de configuració. L'avantatge és la **reproductibilitat**: si una màquina es trenca, fas `vagrant destroy` i `vagrant up` i torna a ser igual, amb els mateixos serveis.

A l'apartat d.2 el que es demana és exactament això: que els serveis d'US1–US4 **s'aixequin des del Vagrantfile**, no instal·lats a mà dins de la VM.

### Les peces de Vagrant

| Peça | Què és | Al PR1 |
|---|---|---|
| **Box** | Imatge base d'un sistema ja instal·lat | Ubuntu Server (p. ex. `ubuntu/jammy64` o `bento/ubuntu-24.04`) |
| **Provider** | L'hipervisor on es creen les VM | VirtualBox |
| **Vagrantfile** | Fitxer (en Ruby) que descriu les màquines | Un fitxer amb US1–US4 |
| **Provisioner** | Script que configura la VM després de crear-la | `shell` (ordres bash) |
| **Carpeta compartida** | La carpeta del Vagrantfile es veu dins de la VM com a `/vagrant` | Hi poses els fitxers de configuració |

> **Atenció a les boxes:** el registre públic de boxes de HashiCorp (Vagrant Cloud / HCP Vagrant) **tanca el 31 de desembre de 2026**. A partir de llavors, `vagrant up` no podrà baixar la box automàticament. Per això l'institut té la box del projecte (`pr1-ubuntu-server.box`) al seu **servidor en línia**: el professorat us en donarà l'adreça i la suma SHA-256. El pas per afegir-la és a la secció *Afegir la box de l'institut*.

### Instal·lació

1. Instal·la **VirtualBox** i el seu *Extension Pack* (si no els tens).
2. Instal·la **Vagrant** des de la web oficial de HashiCorp (paquet per al teu sistema).
3. Comprova-ho en un terminal del portàtil (PowerShell a Windows):

```bash
vagrant --version
VBoxManage --version
```

> **Portàtil amb Linux o macOS:** des de VirtualBox 6.1.28, les xarxes Host-Only només admeten per defecte el rang **192.168.56.0/21** (de 192.168.56.0 a 192.168.63.255). Si el teu grup fa servir 192.168.64.0 o més, crea el fitxer `/etc/vbox/networks.conf` amb la línia `* 192.168.0.0/16` (amb `sudo`). A Windows no cal.

### Afegir la box de l'institut

Substitueix `<URL_BOX_INSTITUT>` i `<SHA256_BOX>` pels valors que us doni el professorat:

```bash
vagrant box add --name pr1/ubuntu-server --checksum-type sha256 --checksum <SHA256_BOX> <URL_BOX_INSTITUT>
vagrant box list                     # ha de sortir pr1/ubuntu-server (virtualbox, 0)
```

Vagrant baixa el fitxer, comprova que la suma coincideix i registra la box amb el nom `pr1/ubuntu-server`. Només cal fer-ho una vegada per portàtil. Al Vagrantfile, llavors, posaràs `config.vm.box = "pr1/ubuntu-server"`.

Si ja tens el fitxer `.box` al disc (per exemple, copiat d'un llapis USB), també el pots afegir directament: `vagrant box add --name pr1/ubuntu-server ruta/al/pr1-ubuntu-server.box`.

### Un Vagrantfile comentat

Aquest és un **exemple** de l'estructura que proposem (no és una solució completa: hi falten els scripts de cada màquina). Fixa't en les variables del principi: canviant `GRUP` s'adapta tot.

```ruby
# -*- mode: ruby -*-
GRUP = 0                         # el número del vostre grup (X)
HO   = "192.168.6#{GRUP}"        # xarxa Host-Only 192.168.6X.0/24
INT  = "192.168.15#{GRUP}"       # xarxa interna 192.168.15X.0/24

Vagrant.configure("2") do |config|
  config.vm.box = "pr1/ubuntu-server"      # la box de l'institut

  # ---------- US1: DHCP, DNS primari, web, gateway
  config.vm.define "us1", primary: true do |m|
    m.vm.hostname = "us1"
    m.vm.network "private_network", ip: "#{HO}.11", netmask: "255.255.255.0"   # Host-Only
    m.vm.network "private_network", ip: "#{INT}.11", virtualbox__intnet: "pr1-interna-#{GRUP}"
    m.vm.network "public_network", auto_config: false                          # Bridge (aula)
    m.vm.provider "virtualbox" do |vb|
      vb.name = "US1-G#{GRUP}"
      vb.memory = 2048
      vb.cpus = 2
    end
    m.vm.provision "base", type: "shell", path: "provision/comu.sh"
    m.vm.provision "serveis", type: "shell", path: "provision/us1.sh", args: [GRUP]
    m.vm.provision "estat", type: "shell", run: "always",
      inline: "systemctl is-active named isc-dhcp-server apache2 | paste -sd' '"
  end

  # ---------- US2: DNS secundari + NGINX (IP per reserva MAC al DHCP d'US1)
  config.vm.define "us2" do |m|
    m.vm.hostname = "us2"
    m.vm.network "private_network", ip: "#{HO}.12", mac: "08002700#{GRUP}012", auto_config: false
    m.vm.network "private_network", ip: "#{INT}.12", virtualbox__intnet: "pr1-interna-#{GRUP}"
    m.vm.provider("virtualbox") { |vb| vb.name = "US2-G#{GRUP}"; vb.memory = 1024 }
    m.vm.provision "base", type: "shell", path: "provision/comu.sh"
    m.vm.provision "serveis", type: "shell", path: "provision/us2.sh", args: [GRUP]
  end

  # US3 i US4: igual que US2, amb la IP .13 / .14, la MAC ...013 / ...014 i el seu script
end
```

Línia a línia, el més important:

- `config.vm.define "us1"` crea una màquina amb nom. Totes les ordres poden anar a una sola màquina: `vagrant up us1`.
- **Ordre**: Vagrant aixeca les màquines en l'ordre en què estan escrites. US1 va primer perquè les altres en depenen (DHCP i DNS).
- `private_network, ip:` amb una adreça 192.168.6X.x connecta l'adaptador a una **xarxa Host-Only** de VirtualBox (si no existeix, la crea) i hi posa la IP fixa.
- `virtualbox__intnet:` connecta l'adaptador a una **xarxa interna** amb aquest nom.
- `public_network` és un adaptador **Bridge**. Vagrant et preguntarà quina targeta física fer servir (o la indiques amb `bridge: "nom"`).
- `mac:` + `auto_config: false` (US2–US4): Vagrant connecta l'adaptador a la Host-Only amb una **MAC fixa** però **no hi posa IP**. La IP la donarà el DHCP d'US1 per reserva, tal com demana l'esquema (*DHCP per reserva MAC a tots els sistemes Linux*). La MAC va sense dos punts.
- `vb.name`, `vb.memory`, `vb.cpus`: nom, memòria i CPU de la VM a VirtualBox.
- `provision ... path:` executa un script del portàtil dins de la VM, com a root. `args:` li passa paràmetres.
- `run: "always"`: aquesta provisió s'executa a **cada** `vagrant up` o `vagrant reload`. Les altres, per defecte, **només la primera vegada**.

**Organització de la carpeta del projecte:**

```text
pr1-vagrant/
├── Vagrantfile
└── provision/
    ├── comu.sh          # apt update, eines comunes, zona horària
    ├── us1.sh  us2.sh  us3.sh  us4.sh
    └── fitxers/
        ├── us1/  (named.conf.*, db.*, dhcpd.conf, sites d'apache...)
        ├── us2/  (named.conf.local, nginx...)
        └── us4/  (boot.ipxe, ...)
```

Dins de la VM, aquesta carpeta és `/vagrant`, de manera que un script pot fer `cp /vagrant/provision/fitxers/us1/dhcpd.conf /etc/dhcp/dhcpd.conf`.

### Les ordres de Vagrant

| Ordre | Què fa |
|---|---|
| `vagrant validate` | Comprova que el Vagrantfile no té errors de sintaxi |
| `vagrant up [màquina]` | Crea (la primera vegada) o engega les màquines; la primera vegada també les provisiona |
| `vagrant status` | Estat de cada màquina (*running*, *poweroff*, *not created*) |
| `vagrant ssh us1` | Entra per SSH a la màquina |
| `vagrant ssh us1 -c "ordre"` | Executa una ordre a la màquina sense entrar-hi |
| `vagrant provision us1` | Torna a executar les provisions (també les que són *once*) |
| `vagrant reload us1 [--provision]` | Reinicia la màquina (i, amb `--provision`, reprovisiona) |
| `vagrant halt [màquina]` | Apaga ordenadament |
| `vagrant snapshot save us1 nom` | Fa una instantània (i `vagrant snapshot restore us1 nom`) |
| `vagrant destroy us1` | ⚠ **Esborra** la màquina i el seu disc |
| `vagrant global-status` | Totes les màquines Vagrant del portàtil |

### La provisió és un procés

Quan fas `vagrant up`, Vagrant arrenca la VM, s'hi connecta per SSH i executa els scripts com a root. Cada ordre de l'script és un procés fill: si una falla, l'script continua (llevat que facis servir `set -e`). Per això, comença sempre els scripts així:

```bash
#!/usr/bin/env bash
set -euo pipefail                 # atura't al primer error
export DEBIAN_FRONTEND=noninteractive
```

I acaba'ls **habilitant** els serveis, no només engegant-los:

```bash
systemctl enable --now named isc-dhcp-server apache2
```

**Errors habituals.** Editar una provisió i fer `vagrant up`: no passa res perquè ja s'havia executat (cal `vagrant provision`). Fitxers que l'script copia de `/vagrant` però que no existeixen a la carpeta del projecte. Instal·lar serveis a mà dins de la VM (amb `vagrant destroy` es perden i no compten per al d.2). La box no es pot baixar perquè el registre ha tancat.

## Què has de lliurar

- El Vagrantfile complet i comentat i els scripts de provisió.
- La sortida de `vagrant status` amb les quatre màquines *running*.
- Per a cada màquina, `vagrant ssh usX -c "systemctl is-enabled ...; systemctl is-active ..."` amb els seus serveis.

---
[← Anterior: d.1](02-d1-serveis-portatil.md) · [Inici](README.md) · [Següent: d.2 →](04-d2-us1.md)
