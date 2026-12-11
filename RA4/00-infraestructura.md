← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-acces-remot.md)

# Context · La RA4 dins del PR1: administrar-ho tot sense ser-hi davant

> **Què has de saber:** Quins sistemes s'administren a distància, amb quin mètode, des d'on i amb quin compte, i com es relaciona amb les altres RA.

La RA4 avalua que sàpigues **administrar cada sistema del projecte sense ser-hi davant**, amb el mètode adequat, amb un **compte nominal** (cadascú el seu) i per un **canal xifrat**. No és una RA de «muntar coses noves»: gairebé tot el que administraràs ja ho has construït a la RA1 (WS1, WC1, UD1), a la RA2 i la RA3 (US1–US4 amb Vagrant i Ansible, el CPD Proxmox, AWS) i a la RA6 (TrueNAS). Aquí es demana que hi **arribis de manera segura** i que ho **documentis**.

La regla de tota la RA: **instal·lat ≠ accessible ≠ segur ≠ documentat**. Un accés remot està ben fet quan el servei està instal·lat i engegat, l'has fet servir **des d'un altre equip**, amb el **compte previst** i amb el mínim de permisos, pel canal **xifrat**, i està a la memòria.

## Qui administra què i com

| Sistema (on és) | Mètode d'accés remot | Client que fas servir | Apartats |
|---|---|---|---|
| US1–US4 (Vagrant, portàtil) | **SSH amb clau** (port 22); claus desplegades amb **Ansible** des d'US1; `sftp`/`scp` | `ssh` (Linux, Windows), `vagrant ssh`, PuTTY/WinSCP | a.2, a.3, c.1, d.1, e.1, f.1 |
| WS1 (Windows Server 2025, DC) | **Escriptori remot** (RDP 3389, amb NLA), **PowerShell Remoting** (WinRM 5985), **OpenSSH** (ve instal·lat, cal engegar-lo), consoles **RSAT** des de WC1 | `mstsc`, Remmina, `Enter-PSSession`, `ssh` | c.1, d.1, d.2, e.1, f.3, f.4 |
| WC1 (Windows 11) | Client d'administració: **RSAT**, `mstsc`, `ssh`, PowerShell | — | d.2, g.1 |
| UD1 (Ubuntu Desktop) | Client heterogeni: **Remmina** (RDP), `ssh`, `ldapsearch -Y GSSAPI` (Kerberos) | — | f.4, g.1, h.1 |
| Proxmox del grup (CPD) | **Web HTTPS 8006** (amb consoles noVNC/SPICE de les VM), SSH, API; **usuaris i grups propis** | Navegador, `ssh`, **túnel SSH** | a.2, c.1, f.2, h.1 |
| Supermicro (BMC / IPMI) | Web del BMC i **KVM-over-IP**, `ipmitool` (fora de banda) | Navegador, *IPMI Tools* | a.1, g.1 |
| TrueNAS, Zabbix, Portainer, Redmine, FOG | **Consoles web** | Navegador | a.1, b.1, h.1 |
| AWS EC2 (USC) | **SSH amb parell de claus** (`.pem`), consola web d'AWS | `ssh -i`, navegador, mòbil | a.1, g.1, h.1 |
| Mòbil | Client: app SSH, app d'Escriptori remot, navegador | — | g.1 |

## L'esquema de la RA4

```mermaid
flowchart LR
  subgraph P["Portàtil de l'alumne (VirtualBox + Vagrant)"]
    US1["US1 · .11<br/>controlador Ansible · br0"]
    US2["US2–US4 · .12–.14"]
    WS1["WS1 · DC<br/>RDP · WinRM · OpenSSH"]
    WC1["WC1 · Windows 11<br/>RSAT · mstsc · ssh"]
    UD1["UD1 · Ubuntu Desktop<br/>Remmina · ssh"]
    US1 -- "SSH (Ansible desplega les claus)" --> US2
    WC1 -- "RDP / WinRM / RSAT" --> WS1
    UD1 -- "RDP (Remmina)" --> WS1
    WC1 -- "SSH amb clau" --> US1
  end
  US1 == "br0 · interna 192.168.15X.0/24" ==> PVE["Proxmox · 8006<br/>usuaris i grup admins"]
  WC1 -. "túnel SSH 127.0.0.1:4444 → 8006" .-> PVE
  PVE --- TN["TrueNAS · web"]
  BMC["BMC Supermicro · IPMI"] --- PVE
  MOB["Mòbil"] -. "web / SSH" .-> PVE
  MOB -. "SSH" .-> AWS["AWS EC2"]
```

## Adreçament d'exemple

| Element | Adreça d'exemple | Comentari |
|---|---|---|
| Host-Only | 192.168.6X.0/24 | X = número de grup. L'esquema admet de /22 a /25 |
| WS1 | 192.168.6X.10 | DC del domini `grupX.xxx.yyy` |
| US1 | 192.168.6X.11 | Controlador Ansible; br0 a la interna |
| US2 · US3 · US4 | 192.168.6X.12 · .13 · .14 | Per reserva MAC al DHCP d'US1 |
| WC1 · UD1 | 192.168.6X.20 · .30 | Per reserva (DHCP del WS1 per als Windows) |
| Interna (br0) | 192.168.15X.0/24 | Alumne **k**: .k1–.k4. El CPD (Proxmox, TrueNAS), de la .100 en amunt |
| Proxmox | `https://192.168.15X.1xx:8006` | El node del grup |
| Noms DNS | `us1.xxx.yyy` … · `ws1.grupX.xxx.yyy` | US1 té la teva zona `xxx.yyy` i delega `grupX.xxx.yyy` al WS1 |

## Relació amb altres RA

| Peça | On es construeix | Com la fa servir la RA4 |
|---|---|---|
| WS1, domini, usuaris nominals, WC1 i UD1 al domini | RA1 (b.1, c.1, d.1) | Comptes de f.4, RDP de f.3 i f.4, RSAT de d.2 |
| Sessions remotes simultànies al DC | RA1 e.3 | **Aquest curs, la mateixa evidència serveix per a la RA1 e.3 i per a la RA4 f.3 i f.4** |
| Projecte Vagrant US1–US4 i usuari `ansible` amb la seva clau | RA2 i RA3 (I.2–I.5) | Ansible desplega les **claus dels administradors** (a.3) |
| CPD Proxmox i AWS | RA2 (d.3–d.5, e.1) | Usuaris i grups de Proxmox (f.2), túnel a la web (a.2), SSH a EC2 |
| TrueNAS | RA6 | Consola web (a.1, h.1) |

## Un consell abans de començar

Abans de tocar la configuració d'SSH d'una màquina, **deixa una sessió oberta** i fes una **instantània** (`vagrant snapshot save <màquina> abans-ra4`). Si et quedes fora, tens la consola de VirtualBox (o `vagrant ssh`, que fa servir una altra clau) per arreglar-ho.

## Què has de lliurar

- La taula *Qui administra què i com* amb **les teves** màquines, adreces i comptes.
- Un diagrama dels accessos remots del teu projecte (pots partir del d'aquesta pàgina).
- L'adreçament real del teu grup (Host-Only, interna, el teu bloc d'adreces, Proxmox).

---
← Anterior · [Inici](README.md) · [Següent: Teoria →](01-teoria-acces-remot.md)
