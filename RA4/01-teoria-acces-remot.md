[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: a.1 →](02-a1-inventari.md)

# Teoria · Accés i administració remota: mètodes, protocols, ports i xifratge

> **Què has de saber:** Tipus d'accés remot, SSH (claus, túnels, transferència), RDP i NLA, WinRM, VNC i consoles web, i què vol dir orientat a sessió.

## Per què administrar a distància

En una empresa no tens els servidors al costat: són al CPD, en un altre edifici o al núvol. L'administració remota permet **gestionar-los des de qualsevol lloc**, **automatitzar** (Ansible entra per SSH), **donar suport** als usuaris i **arribar al maquinari** encara que el sistema estigui aturat (IPMI). El preu és que qualsevol accés remot és una **porta d'entrada**: per això la RA4 demana comptes nominals, mínim privilegi i canals xifrats.

## Tipus d'accés remot

| Tipus | Què veus | Exemples al PR1 |
|---|---|---|
| **Línia d'ordres** | Un terminal del sistema remot | SSH a US1–US4, a WS1 i al Proxmox; PowerShell Remoting |
| **Escriptori gràfic** | L'escriptori sencer | RDP (`mstsc`, Remmina) a WS1; noVNC/SPICE de les VM a la web de Proxmox; visor d'Isard |
| **Aplicació gràfica local** | Una consola al teu equip que administra el remot | RSAT a WC1 (Usuaris i equips de l'AD, DNS, GPO), Server Manager, WinSCP |
| **Web** | Una pàgina d'administració al navegador | Proxmox 8006, TrueNAS, BMC del Supermicro, Portainer, FOG, consola d'AWS |
| **Fora de banda** | El maquinari, encara que el SO estigui apagat | IPMI/BMC del Supermicro (KVM-over-IP, encendre i apagar) |
| **Automatització** | Res: s'executen tasques | Ansible (per SSH) |

## Orientat a sessió o no

Un servei **orientat a sessió** manté una **connexió interactiva amb estat** entre client i servidor des que entres fins que en surts: el servidor recorda qui ets i què estàs fent (SSH, RDP, VNC/SPICE, una sessió `Enter-PSSession`). Un servei **no orientat a sessió** funciona per **petició-resposta**: cada petició és independent i el servidor no recorda res entre l'una i l'altra (DNS, DHCP, HTTP, l'API REST de Proxmox, una ordre `Invoke-Command`, una consulta IPMI).

**Compte amb la trampa:** que un servei faci servir TCP **no vol dir** que sigui orientat a sessió. HTTP va sobre TCP però no té estat; les «sessions» d'una web són una galeta (*cookie*) de l'aplicació, no del protocol.

## SSH: el mètode principal

**OpenSSH** és el servidor (`sshd`, port **22/TCP**) i el client (`ssh`) estàndard a Linux, i ve inclòs a Windows 11 (client) i a Windows Server 2025 (client i servidor, instal·lat però aturat). Xifra tot el trànsit (SSHv2) i autentica el servidor amb la seva **empremta**, que el client desa a `~/.ssh/known_hosts`.

### Contrasenya o clau

| Autenticació | Com funciona | Per al PR1 |
|---|---|---|
| Contrasenya | Escrius la contrasenya de l'usuari remot (va xifrada pel túnel) | Només per començar |
| **Parell de claus** | `ssh-keygen -t ed25519` crea una **clau privada** (es queda al client, protegida) i una **pública** (es copia a `~/.ssh/authorized_keys` del servidor) | La que demana a.3 |
| Certificat OpenSSH | Una CA signa la clau pública; el servidor confia en la CA | Ampliació (no es demana) |

```bash
ssh-keygen -t ed25519 -C "apuig@pr1"        # crea ~/.ssh/id_ed25519 (privada) i id_ed25519.pub (pública)
ssh apuig@192.168.6X.11                       # connexió (la primera vegada pregunta l'empremta)
ssh -v apuig@192.168.6X.11                    # el mateix, explicant què negocia (diagnòstic)
```

### Transferir fitxers

```bash
scp informe.txt apuig@192.168.6X.11:/tmp/     # copia un fitxer al servidor
sftp apuig@192.168.6X.11                      # sessió interactiva: put, get, ls, cd, bye
```

A Windows, WinSCP fa el mateix amb una interfície gràfica.

### Túnels (reenviament de ports)

Un túnel SSH porta un port d'una banda a l'altra **dins de la connexió xifrada**:

| Opció | Què fa | Exemple |
|---|---|---|
| `-L port_local:destí:port_destí` | Obre `port_local` al **teu** equip; el que hi entra surt pel servidor SSH cap a `destí:port_destí` | `ssh -L 4444:192.168.15X.100:8006 apuig@us1` → `https://127.0.0.1:4444` és la web de Proxmox |
| `-R port_remot:destí:port_destí` | El mateix a l'inrevés: obre un port al servidor SSH que torna cap al teu costat | Donar accés temporal a un servei del teu equip |
| `-D port` | Proxy SOCKS dinàmic | Navegar «des de» el servidor |
| `-N` | No obre cap terminal: només el túnel | Combinat amb `-L` |

### Gràfics per SSH

`ssh -X usuari@host` reenvia les finestres X11 d'un programa remot al teu escriptori (cal servidor X al client). És el model clàssic de Unix que explica el material del mòdul; avui s'hi fa servir poc.

## RDP: l'escriptori remot de Windows

**RDP** (port **3389** TCP i UDP) obre una sessió gràfica a Windows des de `mstsc` (Windows) o **Remmina** (Linux). Amb **NLA** (*Network Level Authentication*) l'usuari s'autentica **abans** que el servidor creï la sessió, cosa que evita que un desconegut consumeixi recursos o vegi la pantalla d'inici. Un Windows Server **sense** el rol *Remote Desktop Session Host* admet **dues sessions d'administració simultànies**; per tenir-ne més cal el rol RDS i llicències.

## WinRM i PowerShell Remoting

**WinRM** (ports **5985** HTTP i **5986** HTTPS) és el servei que permet executar PowerShell a distància. Dins del domini, el contingut va xifrat per Kerberos encara que sigui pel 5985.

```powershell
Enter-PSSession -ComputerName ws1.grupX.xxx.yyy        # sessió interactiva (com un ssh)
Invoke-Command -ComputerName ws1 -ScriptBlock { Get-Service NTDS, DNS }   # una ordre, i torna
```

## Consoles web, VNC i fora de banda

- **Proxmox** (8006 HTTPS): administració del node i de les VM, i consoles **noVNC**/**SPICE** de cada VM. Té usuaris i grups propis (realm `pve`) o del sistema (realm `pam`).
- **VNC** és un protocol d'escriptori remot multiplataforma (5900+); per si sol xifra poc, i per això es fa servir dins d'un túnel o, com a Proxmox, dins de HTTPS.
- **IPMI / BMC** (web HTTPS, i RMCP+ 623/UDP): el controlador del Supermicro té IP pròpia i permet encendre, apagar i veure la pantalla del servidor encara que el SO estigui aturat. S'ha de posar en una xarxa de gestió aïllada.

## Ports i xifratge del PR1

| Servei | Port | Orientat a sessió | Xifrat |
|---|---|---|---|
| SSH / sftp / scp | 22/TCP | Sí | Sí (SSHv2) |
| RDP | 3389/TCP i UDP | Sí | Sí (TLS; NLA amb CredSSP) |
| WinRM | 5985 / 5986 TCP | No (ordre) / sí (`Enter-PSSession`) | 5985: Kerberos al domini · 5986: TLS |
| Web de Proxmox (i noVNC) | 8006/TCP | No (HTTP); les consoles sí | Sí (TLS, certificat autosignat) |
| Web del TrueNAS, BMC, Portainer | 443/TCP (Portainer 9443) | No | Sí (TLS) |
| IPMI (RMCP+) | 623/UDP | No | Parcial: `lanplus`, xarxa aïllada |
| LDAP (consultes a l'AD) | 389/TCP | No | Amb Kerberos (`-Y GSSAPI`) va signat i xifrat; l'autenticació simple, en clar |
| Telnet | 23/TCP | Sí | **No**: no s'ha de fer servir |

## Seguretat de l'accés remot (el mínim)

- Un **compte per persona**; res de compartir `root` ni `Administrador`.
- **Claus** en lloc de contrasenyes a SSH; `PermitRootLogin no`.
- **NLA** a l'Escriptori remot.
- Les consoles de gestió (8006, BMC, 3389) **mai** a la xarxa de l'aula ni a Internet sense protecció.
- Revisar qui ha entrat: `last`, `journalctl -u ssh`, el Visor d'esdeveniments de Windows (4624 inici correcte, 4625 error).

## Què has de lliurar

- No hi ha cap lliurament propi: aquesta pàgina és la base de b.1, h.1 i de totes les justificacions de la memòria.

---
[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: a.1 →](02-a1-inventari.md)
