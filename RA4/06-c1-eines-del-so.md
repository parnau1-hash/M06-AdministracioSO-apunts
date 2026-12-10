[← Anterior: b.1](05-b1-serveis-sessio.md) · [Inici](README.md) · [Següent: d.1 →](07-d1-serveis-acces.md)

# c.1 · Eines d'administració remota del mateix sistema operatiu

> **Què has de saber:** Fer servir com a mínim una eina d'administració remota que ja porta cada sistema operatiu, provada des d'un altre equip.

**Què demana la rúbrica:** *utilitza (com a mínim 1) de les eines d'administració remota subministrades pel mateix sistema operatiu en cada sistema operatiu instal·lat en què s'empra alguna eina d'administració remota.*

«Del mateix sistema» vol dir que **ve amb el sistema** (o és un component oficial seu), no un programa extern. PuTTY, Remmina, WinSCP o MobaXterm són eines **externes** (contingut 4.5): les pots fer servir, però no compten per a c.1.

## Una eina pròpia per sistema

| Sistema | Eina pròpia del SO | Com la proves (des d'un altre equip) |
|---|---|---|
| US1–US4 (Ubuntu Server) | **OpenSSH** (`ssh`, `sshd`, `scp`, `sftp`) | `ssh apuig@us2.xxx.yyy` des de WC1 o UD1 |
| WS1 (Windows Server 2025) | **Escriptori remot** (servei *Remote Desktop Services*), **PowerShell Remoting** (WinRM), **OpenSSH Server** (component de Windows) | `mstsc` o `Enter-PSSession` des de WC1 |
| WC1 (Windows 11) | Client **`mstsc`**, **`ssh`**, PowerShell (`Enter-PSSession`), **RSAT** (característica opcional de Windows) | Administrar WS1 des de WC1 |
| UD1 (Ubuntu Desktop) | Client **`ssh`**; *Escriptori remot* de GNOME (Configuració → Sistema → Escriptori remot) com a servidor | `ssh` a US1; opcional, entrar a UD1 per RDP |
| Proxmox VE | **Interfície web** 8006 (amb noVNC/SPICE), SSH (Debian) i `pveum`/`qm` | Navegador des del portàtil |
| TrueNAS | **Interfície web** | Navegador |
| Supermicro (BMC) | **Web del BMC** i KVM-over-IP | Navegador |

Per a cada sistema, n'hi ha prou amb **una**; si en fas servir més, millor. La mateixa prova pot servir per a altres apartats (per exemple, l'RDP de WC1 a WS1 també és de d.1, f.3 i g.1).

## Exemples de prova

```bash
# Des de UD1 o WC1, a US2 (OpenSSH d'Ubuntu)
ssh apuig@192.168.6X.12 "hostnamectl; systemctl is-active ssh"
```

```powershell
# Des de WC1 (domini), a WS1 (PowerShell Remoting de Windows)
Enter-PSSession -ComputerName ws1.grupX.xxx.yyy
Get-Service NTDS, DNS, TermService
Exit-PSSession
Invoke-Command -ComputerName ws1 -ScriptBlock { hostname; (Get-ADDomain).DNSRoot }
```

**`Enter-PSSession` o `Invoke-Command`?** El primer obre una **sessió interactiva** (el prompt canvia a `[ws1]: PS>`); el segon **executa un bloc i torna**, i accepta diverses màquines alhora (`-ComputerName ws1, wc1`).

## Errors habituals

- Presentar PuTTY o Remmina com a eina del sistema.
- Fer la prova des de la mateixa màquina (`ssh localhost`): no és remota.
- Oblidar algun sistema on fas servir accés remot (el Proxmox, el TrueNAS).

## Què has de lliurar

- Una taula sistema | eina pròpia | prova, amb **tots** els sistemes on fas servir accés remot.
- Per a cada sistema, una captura o sortida de la prova feta **des d'un altre equip**.

---
[← Anterior: b.1](05-b1-serveis-sessio.md) · [Inici](README.md) · [Següent: d.1 →](07-d1-serveis-acces.md)
