[← Anterior: c.1](06-c1-eines-del-so.md) · [Inici](README.md) · [Següent: d.2 →](08-d2-rsat.md)

# d.1 · Instal·lar i configurar els serveis d'accés remot de cada sistema

> **Què has de saber:** Deixar a cada servidor el servei d'accés remot instal·lat, engegat a l'arrencada, amb el port obert al tallafoc i configurat amb criteri.

**Què demana la rúbrica:** *instal·la (i configura, si cal) en cada sistema operatiu instal·lat els serveis d'accés i administració remota necessaris per al projecte.*

Aquí es mira el **costat servidor**: el servei que espera connexions. Per a cada sistema, quatre coses: **instal·lat**, **engegat i habilitat** (arrenca sol), **port obert** al tallafoc i **configuració justificada**.

## Ubuntu (US1–US4): OpenSSH

Les boxes de Vagrant ja porten `openssh-server`. Comprova-ho i configura'l:

```bash
dpkg -l openssh-server | tail -1                 # ii = instal·lat
systemctl status ssh --no-pager                  # active (running) o, a les versions recents, ssh.socket
systemctl is-enabled ssh ssh.socket 2>/dev/null  # habilitat a l'arrencada
ss -tlnp | grep ':22 '                           # escolta al port 22
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|pubkeyauthentication"
```

A les versions recents d'Ubuntu, SSH s'activa per **socket** (`ssh.socket` escolta el 22 i engega `ssh.service` quan arriba una connexió). Per al PR1 no canvia res, excepte que si canvies el **port** o l'adreça d'escolta has de fer `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`.

La configuració va en un fitxer propi a `/etc/ssh/sshd_config.d/` (el desplega el playbook de l'a.3): `PermitRootLogin no`, `PasswordAuthentication no` (un cop funcionen les claus), `MaxAuthTries 3`. Justifica cada línia a la memòria.

**Tallafoc.** Si fas servir `ufw`, obre el 22 **abans** d'activar-lo: `sudo ufw allow OpenSSH && sudo ufw enable`.

## Windows Server 2025 (WS1)

Tres serveis possibles. L'**Escriptori remot** és el que demana la rúbrica (f.3, f.4); PowerShell Remoting i OpenSSH són els d'ordres.

| Servei | Com s'activa | Comprovació |
|---|---|---|
| **Escriptori remot** (RDP, 3389) | *Server Manager → Servidor local → Escriptori remot: Habilitat* (deixa marcat **NLA**). O amb PowerShell (a sota) | `Get-Service TermService` · `Test-NetConnection ws1 -Port 3389` des de WC1 |
| **PowerShell Remoting** (WinRM, 5985) | Ve activat als Windows Server. Si no: `Enable-PSRemoting -Force` | `Test-WSMan ws1` des de WC1 |
| **OpenSSH Server** (22) | Ve **instal·lat però aturat** a WS2025. *Server Manager → Servidor local → Accés SSH remot: Habilitat*, o amb PowerShell | `Get-Service sshd` · `ssh -l apuig@grupX.xxx.yyy ws1.grupX.xxx.yyy` des d'UD1 |

```powershell
# Escriptori remot amb NLA
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name UserAuthentication -Value 1
Enable-NetFirewallRule -Name RemoteDesktop-UserMode-In-TCP, RemoteDesktop-UserMode-In-UDP

# OpenSSH Server
Set-Service sshd -StartupType Automatic
Start-Service sshd
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP | Select-Object Name, Enabled

# PowerShell Remoting
Enable-PSRemoting -Force
```

Les regles de tallafoc es criden pel **nom intern** (`RemoteDesktop-UserMode-In-TCP`), que no canvia amb l'idioma de Windows; el nom visible sí que canvia (*Escriptori remot*, *Escritorio remoto*...).

## Proxmox, TrueNAS i BMC

Les consoles web ja venen instal·lades i engegades. La «configuració» és decidir **per quina xarxa** s'hi arriba (la interna/vmbr0, mai l'aula oberta), canviar les contrasenyes per defecte (BMC!) i, a Proxmox, crear els usuaris i el grup (f.2).

## AWS EC2

El servidor SSH ve configurat amb el parell de claus que tries en crear la instància; el **grup de seguretat** ha de permetre el 22 **només** des de les IP que facin falta (RA2).

## Taula per a la memòria *[FICTÍCIA]*

| Sistema | Servei | Instal·lat / habilitat | Port i tallafoc | Configuració i justificació |
|---|---|---|---|---|
| US1–US4 | OpenSSH | Sí (box) / `ssh.socket` enabled | 22, ufw allow OpenSSH | `10-pr1.conf`: sense root, només claus |
| WS1 | Escriptori remot | Sí / TermService automàtic | 3389 TCP/UDP, regles RemoteDesktop | NLA obligatori |
| WS1 | WinRM | Sí / automàtic | 5985, perfil de domini | Només des del domini |
| WS1 | OpenSSH Server | Sí (WS2025) / automàtic | 22, OpenSSH-Server-In-TCP | Accés heterogeni des d'UD1 |
| Proxmox | pveproxy (web) | Sí / per defecte | 8006 | Només per la vmbr0 |

## Què has de lliurar

- La taula sistema | servei | estat | port | configuració, per a **cada** sistema on hi ha accés remot.
- Les sortides que ho demostren (`systemctl status ssh`, `ss -tlnp`, `sshd -T`, `Get-Service TermService, sshd, WinRM`, regles de tallafoc).
- La justificació de cada opció de configuració (per què NLA, per què sense contrasenya, etc.).

---
[← Anterior: c.1](06-c1-eines-del-so.md) · [Inici](README.md) · [Següent: d.2 →](08-d2-rsat.md)
