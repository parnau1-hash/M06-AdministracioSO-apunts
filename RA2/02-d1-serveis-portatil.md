[← Anterior: Teoria](01-processos-serveis.md) · [Inici](README.md) · [Següent: d.2 →](03-d2-vagrant.md)

# d.1 · Iniciar els serveis de les VM del portàtil

> **Què has de saber:** Engegar i deixar automàtics els serveis de WS1, UD1 i UD2, identificant-ne el procés.

L'apartat d.1 avalua els serveis de les màquines virtuals del **portàtil que no gestiona Vagrant**: sobretot **WS1** (que ja vas muntar a la RA1), i també **UD1** i **UD2**. *Iniciar* un servei vol dir tres coses: que **està en marxa**, que **s'engegarà sol** quan arrenqui la màquina i que saps **quin procés** hi ha darrere.

### Quins serveis

| Màquina | Servei | Nom curt (Windows) / unitat (Linux) |
|---|---|---|
| WS1 | Serveis de domini d'Active Directory | `NTDS` |
| WS1 | Servidor DNS | `DNS` |
| WS1 | Servidor DHCP (reserves per MAC de Windows) | `DHCPServer` |
| WS1 | Netlogon i Kerberos (KDC) | `Netlogon`, `Kdc` |
| WS1 | Escriptori remot | `TermService` |
| UD1 | Client SSSD (domini, RA1), SSH, client FOG | `sssd`, `ssh` |
| UD2 | Cap servei local: arrenca **per xarxa** (iPXE) | — |

### Windows: veure, engegar i fixar l'inici automàtic

Obre **PowerShell com a administrador** a WS1:

```powershell
Get-Service NTDS, DNS, DHCPServer, Netlogon, Kdc, TermService |
  Select-Object Name, DisplayName, Status, StartType
Start-Service DNS
Set-Service DNS -StartupType Automatic
```

Per saber quin **procés** hi ha darrere de cada servei:

```powershell
Get-CimInstance Win32_Service -Filter "Name='DNS' OR Name='DHCPServer' OR Name='NTDS'" |
  Select-Object Name, State, StartMode, ProcessId, PathName
Get-Process -Id <PID> | Select-Object Id, ProcessName, StartTime, @{n='Fils';e={$_.Threads.Count}}
```

Fixa't que **NTDS i Kdc** s'executen dins de `lsass.exe`, i el **DHCP** dins d'un `svchost.exe` que comparteix amb altres serveis. El **DNS** té procés propi, `dns.exe`. Ho pots comprovar perquè diversos serveis tenen el mateix `ProcessId`.

**Dependències.** Un servei pot necessitar-ne d'altres per arrencar:

```powershell
Get-Service DNS -RequiredServices
Get-Service NTDS -DependentServices
```

**Alternativa gràfica.** `services.msc` (Windows + R): doble clic al servei → pestanya *General* (estat i tipus d'inici) i pestanya *Dependències*. Al **Gestor de tasques → Serveis** veuràs el PID de cada servei i, amb botó dret → *Vés als detalls*, el procés.

### Linux (UD1): el mateix amb systemd

```bash
systemctl status sssd
sudo systemctl enable --now ssh
systemctl is-enabled sssd ssh ; systemctl is-active sssd ssh
ps -o pid,ppid,stat,user,cmd -C sssd
```

### UD2: arrencar sense disc

UD2 és un Puppy Linux **sense disc dur** que arrenca per la xarxa Host-Only gràcies al DHCP d'US1 i al servidor iPXE d'US4 (apartat d.2). A d.1 has de demostrar que la VM està ben preparada:

- A VirtualBox: *Configuració → Sistema → Ordre d'arrencada*: **Xarxa** la primera (o l'única), i cap disc dur connectat.
- L'adaptador de xarxa de la Host-Only, amb la **MAC fixa** que tens a la reserva del DHCP d'US1.
- En engegar-la, has de veure com demana adreça (DHCP), descarrega el carregador (TFTP) i arrenca el Puppy.

### Demostrar que torna sol

Reinicia WS1 (o UD1) i, quan torni, repeteix `Get-Service ... | Select Name, Status, StartType`. Si un servei torna a estar en *Running* sense que hagis fet res, el d.1 està complet.

**Errors habituals.** Servei en marxa però en *Manual* (no torna després del reinici). Confondre el nom visible (*Servidor DNS*) amb el nom curt (`DNS`). DNS de WS1 que no arrenca bé perquè WS1 no té IP fixa. UD2 que arrenca des d'un disc oblidat en lloc de la xarxa.

## Què has de lliurar

- Una taula amb: servei · màquina · nom curt o unitat · tipus d'inici · PID · procés.
- Les sortides de `Get-Service` i `Get-CimInstance Win32_Service` (o `systemctl status`) **després d'un reinici**.
- Les dependències d'un servei de WS1 (`-RequiredServices`).
- La configuració de VirtualBox d'UD2 (sense disc, arrencada per xarxa, MAC).

---
[← Anterior: Teoria](01-processos-serveis.md) · [Inici](README.md) · [Següent: d.2 →](03-d2-vagrant.md)
