[← Anterior: I.1](08-I1-vagrantfile-general.md) · [Inici](README.md) · [Següent: I.2 →](10-I2-us1.md)

# I.2–I.5 · Ansible al PR1: controlador a US1 i clients a US2–US4

> **Què has de saber:** Instal·lar Ansible a US1, preparar els clients, escriure l'inventari i els playbooks i desplegar-ho tot amb una ordre.

Els quatre apartats I.2–I.5 demanen **Ansible**: US1 és el **controlador** (i client d'ell mateix) i US2, US3 i US4 són **clients**. Aquesta pàgina explica la part comuna; les pàgines següents, els serveis de cada màquina.

## Què és Ansible

**Ansible** configura màquines **per SSH**, sense instal·lar cap agent als clients (només cal SSH i Python). Des del **controlador** (US1) llegeix:

- un **inventari**: quines màquines hi ha i com s'hi arriba;
- uns **playbooks** (fitxers YAML): una llista de **tasques** que diuen *com ha de quedar* cada màquina (aquest paquet instal·lat, aquest fitxer amb aquest contingut, aquest servei engegat).

Els mòduls d'Ansible són **idempotents**: si la màquina ja està com cal, no fan res. Per això pots executar el mateix playbook vint vegades. La segona execució ha d'acabar amb `changed=0`: és la prova que la provisió és neta.

## Vagrant i Ansible: dues capes

| Capa | Qui la fa | Què fa | Per què aquí |
|---|---|---|---|
| 1 | **Vagrant** (provisió shell) | Crea les VM i les xarxes; a US1: br0, gateway i DHCP; a totes: l'usuari `ansible` amb la seva clau; a US1: instal·la Ansible | Sense això, Ansible no pot entrar a les màquines (US2–US4 reben la IP del DHCP d'US1) |
| 2 | **Ansible** (des d'US1) | Tots els serveis: DNS, Apache, Webalizer, NGINX, FOG, iPXE, TFTP… i les còpies de d.2 | És on Ansible aporta: un sol lloc, idempotent, per a les quatre màquines |

*[PENDENT DE CONFIRMAR]* Si ja tens els serveis instal·lats amb els scripts de shell de la RA2 i **es despleguen sols**, els materials ho accepten, sempre que Ansible funcioni a cada màquina i hi apliqui com a mínim el playbook comú (les còpies de d.2) i el de comprovació. Passar els serveis a playbooks és el que recomanem.

## La carpeta del projecte

```text
pr1-vagrant/
├── Vagrantfile
├── .gitignore                 # .vagrant/ i ansible/claus/
├── provision/                 # capa 1 (shell) + fitxers de configuració de la RA2
│   ├── comu.sh  us1-xarxa.sh  ansible-client.sh  ansible-controlador.sh
│   └── fitxers/us1/ us2/ us3/ us4/
└── ansible/                   # capa 2
    ├── ansible.cfg  inventari.ini
    ├── site.yml               # el principal: importa tots els altres
    ├── comu.yml  us1.yml  us2.yml  us3.yml  us4.yml  comprovacio.yml
    ├── fitxers/               # guions i unitats (p. ex. copia-programari.*)
    └── claus/                 # la crea la provisió (NO al repositori)
```

## Capa 1: preparar els clients i el controlador

`provision/ansible-client.sh` (a les quatre màquines):

```bash
#!/usr/bin/env bash
# Usuari "ansible" amb la clau pública del controlador (RA3 I.2-I.5)
set -e
CLAU=/vagrant/ansible/claus/id_ed25519
mkdir -p /vagrant/ansible/claus
[ -f "$CLAU" ] || ssh-keygen -q -t ed25519 -N '' -C "ansible@pr1" -f "$CLAU"   # només la primera vegada
id ansible >/dev/null 2>&1 || useradd -m -s /bin/bash ansible
echo "ansible ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
install -d -m 700 -o ansible -g ansible /home/ansible/.ssh
install -m 600 -o ansible -g ansible "$CLAU.pub" /home/ansible/.ssh/authorized_keys
apt-get install -y python3 openssh-server
```

`provision/ansible-controlador.sh` (només a US1):

```bash
#!/usr/bin/env bash
set -e
apt-get update && apt-get install -y ansible
# La clau privada, copiada amb permisos 600 (a /vagrant els permisos són massa oberts i SSH la rebutjaria)
install -m 600 -o ansible -g ansible /vagrant/ansible/claus/id_ed25519 /home/ansible/.ssh/id_ed25519
install -D -m 644 /vagrant/ansible/ansible.cfg  /etc/ansible/ansible.cfg
install -D -m 644 /vagrant/ansible/inventari.ini /etc/ansible/hosts
```

Per què es copien `ansible.cfg` i l'inventari a `/etc/ansible/`: si el portàtil és Windows, la carpeta `/vagrant` es veu amb permisos 777, i **Ansible no llegeix un `ansible.cfg` d'una carpeta on tothom pot escriure** (per seguretat).

## L'inventari i la configuració

`ansible/inventari.ini`:

```ini
[controlador]
us1 ansible_connection=local          ; US1 és controlador i client d'ell mateix

[clients]
us2 ansible_host=192.168.6X.12
us3 ansible_host=192.168.6X.13
us4 ansible_host=192.168.6X.14

[all:vars]
grup=X
zona=xxx.yyy
truenas_ip=<IP_TRUENAS>
truenas_export=/mnt/<pool>/BackUps
```

`ansible/ansible.cfg`:

```ini
[defaults]
inventory = /etc/ansible/hosts
remote_user = ansible
private_key_file = /home/ansible/.ssh/id_ed25519
host_key_checking = False             ; laboratori: amb destroy + up, les claus d'equip canvien
interpreter_python = auto_silent
```

## Primeres ordres (dins d'US1, com a usuari `ansible`)

```bash
vagrant ssh us1
sudo -iu ansible
ansible all -m ping                       # us1, us2, us3, us4: "ping": "pong"
ansible all -m setup -a "filter=ansible_hostname"
ansible clients -a "uptime"               # una ordre a les tres màquines
ansible-inventory --graph                 # l'inventari en forma d'arbre
```

## Els playbooks

`ansible/site.yml`:

```yaml
# Desplegament complet de la capa 2 (RA3 I.2-I.5 i d.2)
- import_playbook: comu.yml          # a totes: zona horària, eines, còpies (d.2)
- import_playbook: us1.yml           # DNS primari, Apache2, Webalizer
- import_playbook: us2.yml           # DNS secundari, NGINX
- import_playbook: us3.yml           # FOG i requisits (Apache2, MariaDB, PHP, Git)
- import_playbook: us4.yml           # iPXE: TFTP i Apache2
- import_playbook: comprovacio.yml   # comprova que tot respon
```

`ansible/comu.yml` (inici; la part de les còpies és a la pàgina d.2):

```yaml
- name: Configuració comuna de les quatre màquines
  hosts: all
  become: true
  tasks:
    - name: Zona horària
      community.general.timezone: { name: Europe/Madrid }
    - name: Eines bàsiques
      ansible.builtin.apt:
        name: [vim, curl, dnsutils, net-tools, nfs-common]
        state: present
        update_cache: true
        cache_valid_time: 3600
```

`ansible/comprovacio.yml`:

```yaml
- name: Comprovació dels serveis desplegats
  hosts: all
  become: true
  vars:
    serveis:
      us1: [isc-dhcp-server, named, apache2]
      us2: [named, nginx]
      us3: [apache2, mariadb]
      us4: [tftpd-hpa, apache2]
  tasks:
    - name: Els serveis de la màquina estan actius
      ansible.builtin.command: "systemctl is-active {{ item }}"
      loop: "{{ serveis[inventory_hostname] }}"
      changed_when: false
    - name: Còpies programades (d.2)
      ansible.builtin.command: systemctl is-enabled copia-programari.timer
      changed_when: false
```

## Desplegar-ho tot

Des del **portàtil**, a la carpeta del projecte:

```bash
vagrant up                                            # capa 1: les quatre màquines, en ordre
vagrant provision us1 --provision-with desplegament   # capa 2: Ansible des d'US1
```

O bé, dins d'US1: `sudo -iu ansible ansible-playbook /vagrant/ansible/site.yml`.

Al final, Ansible mostra el **resum** (*PLAY RECAP*): per a cada màquina, `ok`, `changed`, `unreachable` i `failed`. Ha de tenir `unreachable=0` i `failed=0`. **Executa-ho una segona vegada:** ha de sortir `changed=0` a totes (idempotència).

**La prova final de tots els apartats I:** `vagrant destroy -f`, `vagrant up`, `vagrant provision us1 --provision-with desplegament` i, sense tocar res més, tot funciona.

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `UNREACHABLE` a US2–US4 | No tenen IP a la Host-Only (DHCP d'US1 aturat o reserva amb una altra MAC) | `vagrant ssh us2 -c "ip -br a"`; revisa `dhcpd.conf` i la MAC del Vagrantfile |
| `Permission denied (publickey)` | La clau no és a `authorized_keys` o la privada té permisos oberts | `ls -l /home/ansible/.ssh/` a les dues bandes |
| *Ansible is being run in a world writable directory … ignoring it as an ansible.cfg source* | `ansible.cfg` llegit de `/vagrant` | Fes servir el de `/etc/ansible/` |
| `community.general.timezone` no es troba | Versió d'Ansible sense aquesta col·lecció | `ansible.builtin.command: timedatectl set-timezone Europe/Madrid` |
| La segona execució encara té `changed` | Tasques amb `command`/`shell` sense `creates:` o `changed_when:` | Fes servir mòduls (`apt`, `copy`, `service`) o afegeix-hi les condicions |

## Què has de lliurar

- `ansible all -m ping` amb les quatre màquines responent.
- L'inventari, `ansible.cfg` i els playbooks, comentats.
- El *PLAY RECAP* de dues execucions seguides de `site.yml`: la primera amb canvis i la segona amb `changed=0`.
- La prova final: `destroy` + `up` + desplegament, sense passos manuals.

---
[← Anterior: I.1](08-I1-vagrantfile-general.md) · [Inici](README.md) · [Següent: I.2 →](10-I2-us1.md)
