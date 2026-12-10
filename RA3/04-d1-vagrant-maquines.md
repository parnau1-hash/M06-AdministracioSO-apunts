[← Anterior: b.2](03-b2-comprovacio-apagada.md) · [Inici](README.md) · [Següent: d.2 →](05-d2-copies-programari.md)

# d.1 · Configurar les màquines virtuals amb Vagrant

> **Què has de saber:** Descriure al Vagrantfile cada VM (box, nom, recursos, xarxes, provisió) de manera que es pugui refer des de zero.

L'apartat d.1 avalua la **configuració de les màquines** al Vagrantfile: que cada VM estigui descrita sencera en el fitxer (i no retocada a mà a VirtualBox) i que el projecte es pugui **refer des de zero** en qualsevol portàtil. És la base dels apartats I.

Vas començar el Vagrantfile a la **RA2** (pàgina *Vagrant: aixecar les màquines des d'un fitxer*). Aquí el revises amb ulls d'**automatització**: tot el que la VM necessita ha d'estar escrit.

## Què ha de definir el Vagrantfile per a cada màquina

| Paràmetre | Línia del Vagrantfile | Per què |
|---|---|---|
| Box | `config.vm.box = "pr1/ubuntu-server"` | La imatge base, la mateixa per a les quatre (la box de l'institut) |
| Nom de la màquina a Vagrant | `config.vm.define "us1"` | Permet `vagrant up us1`, `vagrant ssh us1` |
| Nom de l'equip (hostname) | `m.vm.hostname = "us1"` | El nom que veuràs al prompt i als registres |
| Nom a VirtualBox | `vb.name = "US1-G#{GRUP}"` | Per reconèixer-la a VirtualBox |
| Grup a VirtualBox | `vb.customize ["modifyvm", :id, "--groups", "/PR1-G#{GRUP}"]` | Les quatre VM agrupades a la finestra de VirtualBox |
| Memòria i CPU | `vb.memory = 2048`, `vb.cpus = 2` | Justificades per la feina de cada màquina |
| Clons enllaçats | `vb.linked_clone = true` | Les VM comparteixen el disc base: ocupen molt menys |
| Xarxes | `m.vm.network ...` | Les de l'esquema (pàgina I.1) |
| Provisió | `m.vm.provision ...` | El que s'hi instal·la (pàgines I.2–I.5) |
| Temps d'espera | `config.vm.boot_timeout = 600` | Portàtils lents: evita que `vagrant up` falli a la primera |

## Recursos justificats

| Màquina | Memòria | CPU | Justificació |
|---|---|---|---|
| US1 | 2048 MB | 2 | Més serveis (DHCP, DNS, Apache, gateway) i Ansible |
| US2 | 1024 MB | 1 | DNS secundari i NGINX: poca càrrega |
| US3 | 2048 MB | 2 | FOG fa servir MariaDB, PHP i Apache; l'instal·lador necessita memòria |
| US4 | 1024 MB | 1 | TFTP i Apache serveixen fitxers estàtics |

Suma: 6 GB de RAM per a les VM. Si el portàtil en té 8, no engeguis WS1 alhora; si en té 16, sí. Escriu-ho a la memòria: és una decisió justificada.

## Variables al principi: un sol lloc per canviar

```ruby
# -*- mode: ruby -*-
GRUP    = 0                              # número del grup (X)
ALUMNE  = 1                              # número d'alumne dins del grup (1-4): bloc de la xarxa interna
HO      = "192.168.6#{GRUP}"             # Host-Only 192.168.6X.0/24
INT     = "192.168.15#{GRUP}"            # Interna 192.168.15X.0/24 (la mateixa que la vmbr0 del Proxmox)
BRIDGE  = "<nom de la targeta RJ45>"     # VBoxManage list bridgedifs | grep ^Name

MAQUINES = {
  "us1" => { ip: 11, mem: 2048, cpu: 2 },
  "us2" => { ip: 12, mem: 1024, cpu: 1 },
  "us3" => { ip: 13, mem: 2048, cpu: 2 },
  "us4" => { ip: 14, mem: 1024, cpu: 1 },
}
```

Amb aquestes variables, un company pot aixecar el teu projecte canviant només dues o tres línies. El Vagrantfile complet és a la pàgina **I.1**.

## Ordres per demostrar-ho

```bash
vagrant validate                 # comprova la sintaxi del Vagrantfile (no aixeca res)
vagrant up                       # crea i provisiona les quatre màquines, en ordre
vagrant status                   # us1..us4: running (virtualbox)
vagrant ssh us3 -c "hostname; nproc; free -m | head -2"   # el nom, les CPU i la memòria que has definit
vagrant snapshot save net        # instantània de les quatre (abans de proves de risc)
vagrant destroy -f && vagrant up # LA PROVA: tot torna igual, sense passos manuals
```

`vagrant validate` només comprova que el fitxer és correcte; no comprova que la box existeixi ni que la targeta del Bridge tingui aquest nom. La prova de veritat és **`destroy` + `up`**.

## Bones pràctiques

- **Res a mà:** si has canviat alguna cosa a VirtualBox (memòria, xarxa) o dins d'una VM sense posar-la a la provisió, desapareixerà amb `destroy`. Tot al Vagrantfile o a la provisió.
- **Comentaris:** cada bloc del Vagrantfile amb un comentari que digui què és i per què.
- **Sense secrets:** ni contrasenyes ni claus privades dins del Vagrantfile.
- **Al repositori de grup:** el Vagrantfile, la carpeta `provision/` i la carpeta `ansible/`, però **no** la carpeta `.vagrant/` ni les claus (fitxer `.gitignore`).

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `vagrant up` pregunta quina targeta fer servir per al Bridge | `bridge:` no coincideix amb cap targeta del portàtil | `VBoxManage list bridgedifs` i copia el `Name` exacte a `BRIDGE` |
| *Timed out while waiting for the machine to boot* | Portàtil lent o virtualització desactivada a la BIOS | `config.vm.boot_timeout = 600`; activa VT-x/AMD-V |
| El company no pot aixecar el teu projecte | Rutes absolutes o noms del teu portàtil | Variables al principi i rutes relatives (`provision/...`) |
| Després de `destroy` + `up` falta alguna cosa | Era un canvi fet a mà | Passa'l a la provisió |

## Què has de lliurar

- El Vagrantfile **comentat**, amb les variables al principi i els recursos justificats.
- `vagrant validate` i `vagrant status` amb les quatre màquines *running*.
- La prova `vagrant destroy -f` + `vagrant up` sense cap pas manual (captura del final i del temps que triga).
- Una taula amb la memòria i les CPU de cada màquina i per què.

---
[← Anterior: b.2](03-b2-comprovacio-apagada.md) · [Inici](README.md) · [Següent: d.2 →](05-d2-copies-programari.md)
