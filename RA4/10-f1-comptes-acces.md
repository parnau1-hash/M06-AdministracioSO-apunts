[← Anterior: e.1](09-e1-gestio-serveis.md) · [Inici](README.md) · [Següent: f.2 →](11-f2-proxmox-usuaris.md)

# f.1 · Comptes d'usuari per a l'accés remot

> **Què has de saber:** Crear els comptes que fan servir els accessos remots del projecte, un per persona o per servei, amb el mínim de permisos.

**Què demana la rúbrica:** *crea tots els comptes d'usuari necessaris per a l'accés remot previst en el projecte (com a mínim 1).*

El principi és el **mínim privilegi**: cada accés remot es fa amb un compte que és d'**una persona** (o d'**un servei**), i que té els permisos que necessita i prou. Si tothom entra com a `root` o `Administrador`, no saps qui ha fet què i, si algú perd la contrasenya, la perd tot el grup.

## Els comptes del PR1

| Compte | Sistema | Tipus | Grup / permisos | Per a què | On es crea |
|---|---|---|---|---|---|
| `apuig` (un per membre) | US1–US4 | Nominal | `sudo` | Administrar per SSH amb clau | Playbook `admins.yml` (a.3) |
| `ansible` | US1–US4 | De servei | `sudoers.d/ansible` | Que Ansible entri als clients | Provisió de Vagrant (RA3) |
| `vagrant` | US1–US4 | De la box | `sudo` | `vagrant ssh` des del portàtil | La box |
| `GRUPX\apuig` (un per membre) | Domini (WS1, WC1, UD1) | Nominal | *Administradors del domini* | RDP, RSAT, PowerShell Remoting | RA1 b.1 i f.4 |
| `apuig@pve` (un per membre) + `profe@pve` | Proxmox | Nominal | Grup `admins` | Web 8006 | f.2 |
| `ubuntu` | AWS EC2 | De la imatge | `sudo` | SSH amb `.pem` | AWS |

**Comptes que no s'han de fer servir per a l'accés remot habitual:** `root` (SSH tancat amb `PermitRootLogin no`), l'`Administrador` del domini (només per a emergències), `root@pam` de Proxmox (només per a emergències).

## Crear un compte a Linux a mà (si no fas servir el playbook)

```bash
sudo adduser apuig                    # crea l'usuari, el directori i demana contrasenya
sudo usermod -aG sudo apuig           # permís d'administració
id apuig                              # uid, gid i grups
getent passwd apuig
```

Amb el playbook de l'a.3 el compte es crea a les quatre màquines alhora i queda documentat al codi: és la manera recomanada.

## Comprovar el mínim privilegi

```bash
sudo -l -U apuig                      # què pot fer amb sudo
sudo -l -U ansible
```

```powershell
Get-ADUser apuig -Properties MemberOf | Select-Object -ExpandProperty MemberOf
```

I una **prova d'accés remot amb cada compte** (que entra on ha d'entrar). Si un compte no ha de poder entrar en un lloc, també ho pots demostrar (per exemple, un usuari normal del domini no pot entrar per RDP al DC).

## Què has de lliurar

- La taula de comptes (compte | sistema | tipus | grup | per a què) amb **tots** els comptes d'accés remot del projecte.
- La comprovació de cada compte (`id`, `sudo -l -U`, `Get-ADUser`) i una prova d'accés remot amb cadascun.
- Una frase sobre per què no fas servir `root` ni l'`Administrador` per a l'accés habitual.

---
[← Anterior: e.1](09-e1-gestio-serveis.md) · [Inici](README.md) · [Següent: f.2 →](11-f2-proxmox-usuaris.md)
