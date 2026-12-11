[← Anterior: h.1](15-h1-xifratge.md) · [Inici](README.md) · [Següent: Abans de lliurar →](17-abans-de-lliurar.md)

# i.1 · Documentar els processos i serveis administrats a distància

> **Què has de saber:** Fer la taula de què s'administra remotament a cada sistema (servei o procés, mètode, compte, procediment i prova) i els procediments dels accessos principals.

**Què demana la rúbrica:** *documenta els processos i serveis del sistema administrats de forma remota.*

L'a.1 és l'**índex** dels mètodes d'accés. L'i.1 és el **manual d'operació**: per a cada sistema, **què** hi administres a distància (quins serveis i processos), **com** (mètode i eina), **amb quin compte** i **com es fa** (procediment). La pregunta que ha de respondre: *si demà no pots anar al CPD ni tocar el portàtil, podries administrar-ho tot amb aquesta documentació?*

## La taula *[FICTÍCIA]*

| Sistema | Servei o procés administrat | Mètode i eina | Compte | Procediment | Prova (pàg.) |
|---|---|---|---|---|---|
| US1 | `named` (DNS), `isc-dhcp-server`, `apache2`, reenviament i NAT | SSH amb clau; Ansible (`site.yml`) | `apuig` / `ansible` | P1 | 32 |
| US2 | `named` (secundari), `nginx` | SSH; Ansible | `apuig` / `ansible` | P1 | 33 |
| US3–US4 | FOG (`apache2`, `mariadb`, `FOGImageReplicator`...), `tftpd-hpa` | SSH; Ansible | `apuig` / `ansible` | P1 | 33 |
| US1–US4 | `ssh` mateix (configuració, sessions, registres) | SSH | `apuig` | P2 | 34 |
| WS1 | AD DS (`NTDS`), DNS, DHCP, GPO | RSAT des de WC1; `Enter-PSSession`; RDP | `GRUPX\apuig` | P3 | 37 |
| WS1 | Serveis i processos (`Get-Service`, `Get-Process`), sessions RDP | PowerShell Remoting; `qwinsta` | `GRUPX\apuig` | P3 | 38 |
| Proxmox | VM i contenidors (engegar, aturar, consola), còpies, usuaris | Web 8006 (o túnel) | `apuig@pve` | P4 | 47 |
| Supermicro | Energia, consola, BIOS | Web del BMC (fora de banda) | usuari del BMC | P5 | 48 |
| AWS | Apache, certificats | SSH amb `.pem` | `ubuntu` | P1 | 56 |

## Els procediments

Per als **tres o quatre accessos més importants**, un procediment curt que un company pugui seguir sense tu. Model:

> **P1 · Administrar un servei d'US1–US4 per SSH**
> 1. Des del portàtil o WC1: `ssh apuig@192.168.6X.1N` (clau a `~/.ssh/id_ed25519`).
> 2. Estat del servei: `systemctl status named`; registres: `journalctl -u named -n 50`.
> 3. Canvi de configuració: millor al playbook i `ansible-playbook site.yml --limit us1` des d'US1; si és urgent, editar i validar (`named-checkconf`), `systemctl reload named`.
> 4. Comprovació des d'una altra màquina: `dig @192.168.6X.11 us2.xxx.yyy`.
> 5. Si no hi pots entrar per SSH: `vagrant ssh us1` o la consola de VirtualBox.

## Errors habituals

- Repetir la taula de l'a.1 sense dir **què** s'administra.
- Procediments que no s'han provat mai.
- Barrejar-hi contrasenyes o claus privades.

## Què has de lliurar

- La taula sistema | servei o procés | mètode | compte | procediment | prova, coherent amb l'a.1.
- Els procediments (P1, P2...) dels accessos principals, provats.

---
[← Anterior: h.1](15-h1-xifratge.md) · [Inici](README.md) · [Següent: Abans de lliurar →](17-abans-de-lliurar.md)
