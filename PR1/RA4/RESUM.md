[M06](../../README.md) › **Projecte 1 (PR1)** › [RA4 · Administració remota](README.md)

# Resum · PR1 · RA4 · Administració remota del sistema operatiu en xarxa

[Inici](README.md)

Aquest resum recull en poques pàgines el que has de saber i fer a la RA4. Per a cada apartat tens el detall a la [wiki](README.md).

## La idea en un paràgraf

La RA4 és **administrar cada sistema del PR1 sense ser-hi davant**: US1–US4 per **SSH amb clau** (les claus dels administradors, desplegades amb **Ansible**), el Proxmox per la **web** (també a través d'un **túnel SSH**), el WS1 per **Escriptori remot**, **PowerShell Remoting**, **OpenSSH** i les **RSAT** de WC1, i tot amb **comptes nominals** (un per persona), el **mínim de permisos** i **canals xifrats**. Has de provar-ho **des d'altres equips**, també **heterogenis** (Linux → Windows, Windows → Linux, el mòbil), i documentar-ho. La regla: **instal·lat ≠ accessible ≠ segur ≠ documentat**.

## Apartats, què fer i com comprovar-ho

| Apartat | Què has de fer | Comprovació principal |
|---|---|---|
| a.1 | Taula de tots els mètodes d'accés remot amb la 1a. pàgina instal·lat / configurat / emprat | Pàgines revisades amb la memòria acabada |
| a.2 | Túnel SSH: la web de Proxmox (8006) a `https://127.0.0.1:4444` | `ssh -N -L 4444:<IP_PROXMOX>:8006 usuari@us1` · `ss -tlnp` · navegador |
| a.3 | La teva clau pública desplegada amb **Ansible** a US1–US4 | `for ip in 11 12 13 14; do ssh -o BatchMode=yes ...; done` · playbook amb `changed=0` |
| b.1 | Classificar **tots** els serveis de xarxa: orientats a sessió o no | Taula amb justificació per fila |
| c.1 | Una eina remota **pròpia** de cada SO (OpenSSH, RDP/PowerShell, web de Proxmox...) | Prova des d'un altre equip |
| d.1 | Serveis d'accés instal·lats, habilitats, amb port obert i configurats | `systemctl status ssh` · `sshd -T` · `Get-Service TermService, sshd, WinRM` |
| d.2 | RSAT a WC1 amb PowerShell i una acció feta a WS1 | `Get-WindowsCapability Rsat*` · `dsa.msc` → `Get-ADUser` a WS1 |
| e.1 | Gestionar els serveis: config. segura, sessions, registres, transferència (ordres i gràfic) | `sshd -t` + `reload` · `who`, `last` · `qwinsta`, `logoff` · 4624 |
| f.1 | Comptes per a l'accés remot amb mínim privilegi | Taula de comptes · `id`, `sudo -l -U` |
| f.2 | Proxmox: un usuari per persona, grup `admins` amb `profe`/`profe`, rol Administrator a `/` | `pveum user list` · `pveum acl list` · login de cada usuari |
| f.3 | ≥ 2 sessions RDP simultànies a WS1 (RDP amb NLA) | `qwinsta` amb dues `Active` |
| f.4 | Un administrador del domini per membre; sessions MSTSC (WC1) i Remmina (UD1) mantingudes | `Get-ADGroupMember` · `qwinsta` dues vegades · 4624 tipus 10 |
| g.1 | Matriu origen × destí (propietari/lliure, servidor/escriptori, mòbil) amb proves reals | Una captura per fila; alternativa de les homogènies |
| h.1 | Quins fluxos van xifrats (i com), quins no i per què | `ssh -v`, empremta, certificat de Proxmox |
| i.1 | Què administres a distància a cada sistema, com, amb quin compte i procediments | Taula + procediments provats |

**Aquest curs**, les sessions simultànies de f.3 i f.4 són **la mateixa evidència** que la RA1 e.3: fes-les una vegada i referencia-les.

## Conceptes clau

| Concepte | En una frase |
|---|---|
| Orientat a sessió | El servidor recorda qui ets entre peticions (SSH, RDP). HTTP, DNS i DHCP no. |
| Parell de claus | Privada (es queda al teu equip) + pública (a `authorized_keys` del servidor). |
| `known_hosts` | Empremtes dels servidors coneguts: avisa si un servidor canvia. |
| Túnel `-L` | Port local → pel servidor SSH → destí remot. El destí es veu des del pont. |
| `sshd -t` / `sshd -T` | Comprova la sintaxi / mostra la configuració efectiva. |
| NLA | L'Escriptori remot autentica abans de crear la sessió. |
| Límit de sessions | Windows Server sense RDS: 2 sessions remotes d'administració. |
| WinRM | PowerShell Remoting (5985/5986). `Enter-PSSession` (sessió) · `Invoke-Command` (ordre). |
| RSAT | Consoles d'administració de Windows Server al client (WC1). |
| Realm `pve` / `pam` | Usuari propi de Proxmox / usuari del Linux del node. |
| ACL de Proxmox | Qui (grup) + rol + camí: `admins` · `Administrator` · `/`. |
| Fora de banda | IPMI/BMC: arribar al maquinari amb el SO aturat. |

## Ordres que has de conèixer

```bash
ssh-keygen -t ed25519 -C "usuari@pr1"         # parell de claus
ssh -o BatchMode=yes usuari@192.168.6X.12 hostname   # entra només si és per clau
ssh -N -L 4444:<IP_PROXMOX>:8006 usuari@192.168.6X.11   # túnel
scp fitxer usuari@host:/tmp/ ; sftp usuari@host
sudo sshd -t && sudo systemctl reload ssh     # canviar la configuració sense quedar-te fora
who ; last -n 5 ; journalctl -u ssh --since today
ansible-playbook /vagrant/ansible/admins.yml  # desplegar les claus
pveum user list ; pveum acl list              # Proxmox
kinit usuari@GRUPX.XXX.YYY ; ldapsearch -LLL -Y GSSAPI -H ldap://ws1.grupX.xxx.yyy -b "DC=grupX,DC=xxx,DC=yyy" "(sAMAccountName=usuari)"
```

```powershell
mstsc /v:ws1.grupX.xxx.yyy
Enter-PSSession -ComputerName ws1.grupX.xxx.yyy ; Invoke-Command -ComputerName ws1 -ScriptBlock { Get-Service DNS }
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
qwinsta ; logoff <ID>
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20
```

## Els errors més freqüents

1. Confondre la clau de l'usuari `ansible` (la posa Vagrant) amb la **teva** (la posa Ansible): l'a.3 és la teva.
2. Copiar les claus a mà amb `ssh-copy-id`: funciona, però no és desplegament amb Ansible.
3. Tancar `PasswordAuthentication` sense haver provat la clau ni tenir una sessió de reserva.
4. Fer les dues sessions RDP amb el **mateix compte**, o una darrere l'altra.
5. Escriure al túnel el destí tal com el veu el portàtil, no el pont.
6. Proxmox: usuaris al realm `pam`, o el permís a cada usuari en lloc del grup.
7. Matriu de g.1 sense proves reals; oblidar les homogènies o el mòbil.
8. Dir que «tot va xifrat»: DNS, DHCP, TFTP o NFS van en clar.
9. Posar claus privades o contrasenyes a la memòria.

**Recorda:** les ordres s'han contrastat amb la documentació oficial, però **no s'han provat al laboratori**. Fes una instantània abans de tocar la configuració d'SSH.
