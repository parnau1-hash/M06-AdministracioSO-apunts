[← Anterior: d.2](08-d2-rsat.md) · [Inici](README.md) · [Següent: f.1 →](10-f1-comptes-acces.md)

# e.1 · Gestionar els serveis d'accés remot: ordres i eines gràfiques

> **Què has de saber:** Engegar, aturar, reconfigurar sense quedar-se fora, veure qui és connectat, revisar els registres i transferir fitxers, amb ordres i amb eines gràfiques.

**Què demana la rúbrica:** *utilitza tots els comandaments i totes les eines gràfiques necessàries per gestionar correctament els serveis d'accés i d'administració remota necessaris en el projecte.*

A d.1 has deixat els serveis funcionant; aquí es mira que els sàpigues **gestionar**: canviar-ne la configuració amb seguretat, saber **qui hi és connectat**, **expulsar** una sessió, mirar els **registres** i transferir fitxers. Calen **ordres i eines gràfiques**.

## SSH a Linux

| Què | Ordre | Per a què |
|---|---|---|
| Validar abans de recarregar | `sudo sshd -t` | Comprova la sintaxi: si falla, **no** recarreguis |
| Configuració efectiva | `sudo sshd -T \| less` | El valor real de cada opció després de tots els fitxers |
| Aplicar canvis | `sudo systemctl reload ssh` | Torna a llegir la configuració **sense tallar** les sessions obertes |
| Qui és connectat | `who` · `w` · `ss -tnp state established '( sport = :22 )'` | Usuaris i connexions actives |
| Qui ha entrat | `last -n 10` · `journalctl -u ssh --since today` | Historial i intents fallits |
| Expulsar una sessió | `sudo pkill -KILL -t pts/1` | Tanca la sessió d'aquell terminal |
| Transferir | `scp`, `sftp` · WinSCP (gràfic) | Copiar fitxers pel canal xifrat |

**El procediment segur per canviar la configuració d'SSH:** (1) obre una **segona** sessió i deixa-la oberta; (2) edita el fitxer; (3) `sshd -t`; (4) `systemctl reload ssh`; (5) obre una **tercera** sessió nova per comprovar que pots entrar; (6) només llavors tanca la de reserva.

## Escriptori remot i Windows

| Què | Ordre | Eina gràfica |
|---|---|---|
| Qui és connectat | `qwinsta` · `query user` | Gestor de tasques → *Usuaris* |
| Tancar una sessió | `logoff <ID>` | Gestor de tasques → botó dret → *Tanca la sessió* |
| Enviar un missatge | `msg <usuari> "Reinicio a les 14:00"` | — |
| Estat dels serveis | `Get-Service TermService, WinRM, sshd` | `services.msc` |
| Activar / desactivar RDP | `Set-ItemProperty ... fDenyTSConnections` | *Server Manager → Servidor local → Escriptori remot* |
| Qui pot entrar per RDP | `Get-LocalGroupMember "Remote Desktop Users"` (no DC) | `sysdm.cpl` → *Remot* → *Selecciona els usuaris* |
| Registre d'inicis de sessió | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625} -MaxEvents 10` | Visor d'esdeveniments → *Seguretat* (4624 correcte, 4625 error; tipus 10 = remot) |
| Sessions remotes de PowerShell | `Get-PSSession` · `Remove-PSSession` | — |

## Proxmox (web)

- **Qui hi és i què fa:** el panell inferior *Tasques* i *Registre del clúster*; `journalctl -u pveproxy` per SSH.
- **Usuaris:** *Centre de dades → Permisos → Usuaris* (activar, desactivar, caducitat) i `pveum user list`.
- **Consoles de les VM:** botó **Consola** (noVNC) de cada VM.

## Eines gràfiques externes (contingut 4.5)

PuTTY (SSH i túnels a Windows), WinSCP (transferència), Remmina (RDP, SSH i VNC des de Linux), MobaXterm. No compten per a c.1, però sí com a eines de gestió per a e.1.

## Taula per a la memòria

| Servei | Acció de gestió | Ordre | Eina gràfica | Evidència |
|---|---|---|---|---|
| SSH (US1) | Canvi de configuració validat | `sshd -t` + `reload` | — | Sortides i nova connexió |
| SSH (US1) | Qui hi ha entrat | `last`, `journalctl -u ssh` | — | Sortida |
| RDP (WS1) | Sessions actives i tancar-ne una | `qwinsta`, `logoff` | Gestor de tasques | Captures |
| RDP (WS1) | Inicis remots | `Get-WinEvent ... 4624` | Visor d'esdeveniments | Captura |
| Fitxers | Pujar la memòria a US1 | `scp` | WinSCP | Captura |

## Què has de lliurar

- La taula de gestió (servei | acció | ordre | eina gràfica | evidència) amb ordres **i** eines gràfiques.
- Un canvi de configuració d'SSH fet amb el procediment segur (`sshd -t`, `reload`, nova connexió).
- Les sessions actives d'un servei i com en tanques una; els registres d'accés (Linux i Windows).

---
[← Anterior: d.2](08-d2-rsat.md) · [Inici](README.md) · [Següent: f.1 →](10-f1-comptes-acces.md)
