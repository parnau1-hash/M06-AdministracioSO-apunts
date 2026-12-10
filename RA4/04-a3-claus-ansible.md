[← Anterior: a.2](03-a2-tunel-ssh.md) · [Inici](README.md) · [Següent: b.1 →](05-b1-serveis-sessio.md)

# a.3 · SSH sense contrasenya a US1–US4: claus desplegades amb Ansible

> **Què has de saber:** Generar el teu parell de claus, desplegar-ne la pública a les quatre màquines amb un playbook i entrar-hi sense contrasenya.

**Què demana la rúbrica:** *certificat SSH: connexió SSH sense contrasenya a US1, US2, US3 i US4 (desplegament amb Ansible).*

Als materials, «certificat SSH» vol dir **autenticació per parell de claus** (ed25519). Els certificats OpenSSH signats per una CA són una ampliació que no es demana.

## Dues claus diferents: no les confonguis

| Clau | De qui és | Qui la posa | Per a què |
|---|---|---|---|
| Clau de l'usuari `ansible` | Del **controlador** (US1) | La provisió de **Vagrant** (RA3, capa 1) | Que Ansible pugui entrar a US2–US4 |
| **La teva clau** (`apuig`) | **Teva**, generada al teu equip (portàtil o WC1) | Un **playbook d'Ansible** (aquest apartat) | Que **tu** entris a US1–US4 sense contrasenya |

L'a.3 avalua la segona: fer servir Ansible per **donar accés als administradors**. La gràcia és que, si demà hi ha una US5 o un company nou, n'hi ha prou d'afegir una línia i tornar a executar el playbook.

## Pas 1 · El teu parell de claus

Al **teu** equip (el portàtil o WC1, a PowerShell o al terminal):

```bash
ssh-keygen -t ed25519 -C "apuig@pr1"
# Enter per acceptar el camí (~/.ssh/id_ed25519) i posa una frase de pas
```

Es creen dos fitxers: `id_ed25519` (**privada**: no surt mai del teu equip, ni al repositori ni a la memòria) i `id_ed25519.pub` (**pública**: la pots copiar on vulguis).

Copia la **pública** a la carpeta del projecte Vagrant, que US1 veu a `/vagrant`:

```text
pr1-vagrant/ansible/claus-admins/apuig.pub
```

Si hi ha més membres del grup, cadascú hi posa la seva (`bsoler.pub`...). Les claus públiques sí que poden anar al repositori.

## Pas 2 · El playbook

`ansible/admins.yml`:

```yaml
# Usuaris administradors nominals amb la seva clau pública (RA4 a.3 i f.1)
- name: Administradors amb accés SSH per clau
  hosts: all
  become: true
  vars:
    admins: [apuig]                 # un nom per membre del grup
  tasks:
    - name: Usuari nominal amb sudo
      ansible.builtin.user:
        name: "{{ item }}"
        groups: sudo
        append: true
        shell: /bin/bash
      loop: "{{ admins }}"

    - name: La seva clau pública a authorized_keys
      ansible.posix.authorized_key:
        user: "{{ item }}"
        key: "{{ lookup('file', '/vagrant/ansible/claus-admins/' + item + '.pub') }}"
        state: present
      loop: "{{ admins }}"

    - name: SSH endurit (només claus, sense root)
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/10-pr1.conf
        content: |
          PermitRootLogin no
          PasswordAuthentication no
          KbdInteractiveAuthentication no
          MaxAuthTries 3
        mode: "0644"
        validate: /usr/sbin/sshd -t -f %s
      notify: Recarrega ssh

  handlers:
    - name: Recarrega ssh
      ansible.builtin.service:
        name: ssh
        state: reloaded
```

**Què fa:** a les quatre màquines crea el teu usuari, l'afegeix al grup `sudo`, hi posa la teva clau pública i desactiva l'accés per contrasenya i el de `root`. `validate` fa que Ansible comprovi la sintaxi amb `sshd -t` **abans** de deixar el fitxer: si està malament, no el posa i no et quedes fora.

**Per què `10-pr1.conf`.** OpenSSH aplica el **primer** valor que troba de cada opció, i llegeix `sshd_config.d/` per ordre alfabètic. Algunes imatges d'Ubuntu porten `50-cloud-init.conf` amb `PasswordAuthentication yes`: el teu `10-` va abans i guanya. Ho comproves amb `sshd -T`.

**L'usuari no té contrasenya.** Amb `PasswordAuthentication no` no la necessita per entrar. Si vols que `sudo` te la demani (recomanat), posa-n'hi una amb `sudo passwd apuig` o amb l'opció `password` del mòdul `user` (amb un *hash*, mai en clar al playbook).

**Si `ansible.posix` no hi és.** El paquet `ansible` d'Ubuntu inclou les col·leccions; si tens només `ansible-core`: `ansible-galaxy collection install ansible.posix`.

Afegeix-lo a `site.yml` (RA3) amb `- import_playbook: admins.yml` perquè també es desplegui sol des de zero.

## Pas 3 · Executar-lo

A US1, amb l'usuari `ansible`:

```bash
sudo -iu ansible
ansible-playbook /vagrant/ansible/admins.yml
ansible-playbook /vagrant/ansible/admins.yml      # segona vegada: changed=0
```

## Pas 4 · Provar l'accés sense contrasenya

Des del **teu** equip (on hi ha la clau privada):

```bash
ssh apuig@192.168.6X.11 hostname                   # US1
for ip in 11 12 13 14; do ssh -o BatchMode=yes apuig@192.168.6X.$ip hostname; done
```

`BatchMode=yes` fa que SSH **no pregunti mai** contrasenya: si entra, és per clau. Has de veure `us1`, `us2`, `us3` i `us4`. A PowerShell de Windows, el bucle és:

```powershell
11..14 | ForEach-Object { ssh -o BatchMode=yes "apuig@192.168.6X.$_" hostname }
```

I la prova que la contrasenya ja no serveix:

```bash
ssh -o PubkeyAuthentication=no apuig@192.168.6X.12      # ha de dir: Permission denied (publickey)
ssh -v apuig@192.168.6X.12 2>&1 | grep "Authenticated"   # ... using "publickey"
```

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| `Permission denied (publickey)` amb la teva clau | La pública no és a `authorized_keys`, o permisos massa oberts a `~/.ssh` | `ls -la /home/apuig/.ssh` (700 i 600); torna a executar el playbook |
| SSH ignora la clau privada a Windows | Permisos del fitxer oberts a altres usuaris | Propietats → Seguretat: només el teu usuari |
| Ansible falla amb `couldn't resolve module ansible.posix.authorized_key` | Només hi ha `ansible-core` | `ansible-galaxy collection install ansible.posix` |
| Has copiat la clau amb `ssh-copy-id` | Funciona, però **no** és desplegament amb Ansible | Fes-ho amb el playbook: és el que avalua l'a.3 |

## Què has de lliurar

- El playbook (`admins.yml`) i la sortida de les dues execucions (la segona amb `changed=0`).
- La prova d'accés sense contrasenya a **US1, US2, US3 i US4** (`BatchMode=yes`) des del teu equip.
- La prova que l'accés per contrasenya està tancat (`Permission denied (publickey)`) i `sshd -T | grep -E 'passwordauth|permitroot'`.
- Una frase sobre quina clau es copia al servidor i quina no ha de sortir mai del client. **Cap clau privada a la memòria.**

---
[← Anterior: a.2](03-a2-tunel-ssh.md) · [Inici](README.md) · [Següent: b.1 →](05-b1-serveis-sessio.md)
