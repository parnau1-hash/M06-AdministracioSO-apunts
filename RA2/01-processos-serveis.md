[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: d.1 →](02-d1-serveis-portatil.md)

# Teoria · Processos, serveis i arrencada del sistema

> **Què has de saber:** Què és un procés, els seus estats, fils, prioritats, senyals, dimonis i la seqüència d'arrencada.

Tots els apartats de la RA2 parlen de **serveis de xarxa**, però la RA es diu *Administració de processos del sistema*. La connexió és senzilla: **un servei és un procés** (o diversos) que s'executa en segon pla. Quan engegues el DNS, el que passa realment és que el sistema crea un procés `named`; quan l'atures, li envia un senyal perquè acabi. Entendre això és el que diferencia un 1 d'un 3 a la memòria.

### Procés, PID i PPID

Un **procés** és un programa en execució. El nucli li dona un número únic, el **PID**, i recorda qui l'ha creat, el **PPID** (el PID del pare). Tota la informació del procés (estat, memòria, fitxers oberts, prioritat) és al **PCB** (*bloc de control de procés*). A Linux, el primer procés és **systemd**, amb PID 1: és el pare (directe o indirecte) de tots els altres.

```bash
ps -o pid,ppid,stat,ni,nlwp,user,cmd -C named   # el procés del DNS
pstree -p | head -20                            # l'arbre de processos
```

### Tipus de processos

- **Interactius**: els que llances des d'un terminal i esperen el teclat (`nano`, `top`).
- **Per lots** (*batch*): s'executen sense interacció, sovint programats (còpies de seguretat).
- **Dimonis o serveis**: s'executen en segon pla, sense terminal, i esperen peticions (`named`, `apache2`, `sshd`, `dhcpd`). A Windows s'anomenen **serveis** i els gestiona el *Service Control Manager* (`services.exe`).

### Estats i transicions

```mermaid
stateDiagram-v2
    [*] --> Preparat: fork() / creació
    Preparat --> Execucio: el planificador li dona la CPU
    Execucio --> Preparat: s'acaba el seu torn
    Execucio --> Bloquejat: espera E/S o un esdeveniment
    Bloquejat --> Preparat: arriba la dada o l'esdeveniment
    Execucio --> Aturat: SIGSTOP / Ctrl+Z
    Aturat --> Preparat: SIGCONT / fg
    Execucio --> Zombi: exit()
    Zombi --> [*]: el pare fa wait()
```

A la columna `STAT` de `ps` els veuràs amb lletres:

| Lletra | Estat | Exemple |
|---|---|---|
| R | En execució o preparat | Un procés calculant |
| S | Dormint (espera interrompible) | Un servei esperant peticions: és l'estat normal d'un dimoni |
| D | Espera no interrompible (disc) | Un procés llegint d'un NFS que no respon |
| T | Aturat | Un programa després de Ctrl+Z |
| Z | Zombi | Ha acabat, però el pare encara no n'ha recollit el resultat |

Lletres addicionals: `s` líder de sessió, `l` multifil, `<` prioritat alta, `N` prioritat baixa, `+` primer pla.

### Fils d'execució

Un **fil** (*thread*) és una unitat que el planificador pot executar i que comparteix la memòria del seu procés. Molts serveis són multifil per atendre diverses peticions alhora: `named` o `apache2` amb el mòdul `mpm_event`. La columna `NLWP` de `ps` diu quants fils té un procés; també els pots veure a `/proc/<PID>/task/`.

### Prioritats

A Linux, la prioritat que pot tocar l'usuari és el valor **nice**, de **−20** (més prioritat, només root) a **+19** (menys prioritat). Per defecte és 0.

```bash
nice -n 10 tar czf /tmp/copia.tgz /etc     # llança amb menys prioritat
sudo renice -n 5 -p <PID>                  # canvia la prioritat d'un procés existent
```

A Windows hi ha **classes de prioritat** (Baixa, Per sota del normal, Normal, Per sobre del normal, Alta, Temps real), que es canvien des del Gestor de tasques → *Detalls* → botó dret → *Defineix la prioritat*.

### Senyals: com es parla amb un procés

| Senyal | Número | Què fa | Quan el fas servir |
|---|---|---|---|
| SIGHUP | 1 | Molts dimonis tornen a llegir la configuració | `systemctl reload` |
| SIGTERM | 15 | Demana acabar ordenadament | `systemctl stop`, `kill <PID>` |
| SIGKILL | 9 | Mata immediatament, sense netejar | Només si no respon a SIGTERM |
| SIGSTOP / SIGCONT | 19 / 18 | Atura i reprèn | Ctrl+Z, `fg` |

**Restart o reload?** `restart` atura el procés i en crea un de nou (canvia el PID i talla les connexions). `reload` demana al mateix procés que rellegeixi la configuració (el PID principal no canvia). Comprovar-ho és una molt bona evidència per a la memòria.

### systemd: unitats i serveis

A Ubuntu, els serveis són **unitats** de systemd (fitxers `.service`). Les ordres que faràs servir a tota la RA:

```bash
systemctl status named            # estat, PID principal, últimes línies del registre
sudo systemctl start named        # engega ara
sudo systemctl enable named       # engegarà a cada arrencada
sudo systemctl enable --now named # les dues coses
systemctl is-active named ; systemctl is-enabled named
systemctl show -p MainPID --value named
journalctl -u named -b --no-pager # registre del servei des de l'última arrencada
systemctl list-dependencies named # de què depèn
```

**Engegat no és el mateix que habilitat.** `start` l'engega ara; `enable` fa que s'engegui sol quan arrenca la màquina. Si només fas `start`, després d'un reinici el servei no hi serà. Per donar-lo per bo, cal demostrar que el servei **torna sol després de reiniciar**.

A Windows, el mateix es fa amb `services.msc` o PowerShell: `Get-Service`, `Start-Service`, `Set-Service -StartupType Automatic`, i els tipus d'inici són *Automàtic*, *Automàtic (inici retardat)*, *Manual* i *Deshabilitat*.

### La seqüència d'arrencada

**Linux:**

```mermaid
flowchart LR
    A1["UEFI / BIOS"] --> A2["GRUB2"] --> A3["nucli +<br/>initramfs"] --> A4["systemd<br/>(PID 1)"] --> A5["multi-user.target /<br/>graphical.target"]
```

**Windows:**

```mermaid
flowchart LR
    B1["UEFI"] --> B2["bootmgfw.efi<br/>(BCD)"] --> B3["winload.efi"] --> B4["ntoskrnl.exe"] --> B5["smss.exe<br/>wininit.exe"] --> B6["services.exe (SCM)<br/>lsass.exe"]
```

systemd no engega els serveis un darrere l'altre: els engega **en paral·lel** respectant les dependències (`Requires=`, `Wants=`, `After=`). Per veure què ha passat a l'arrencada:

```bash
systemd-analyze                         # quant ha trigat l'arrencada
systemd-analyze blame | head            # què ha trigat més
systemd-analyze critical-chain named.service   # la cadena que ha esperat el DNS
```

### El sistema de fitxers com a registre dels processos

Linux mostra els processos com a fitxers dins de **/proc** (un sistema de fitxers virtual: no és al disc). Cada procés té una carpeta `/proc/<PID>/`:

```bash
PID=$(systemctl show -p MainPID --value named)
cat /proc/$PID/status | head -12     # nom, estat, PPID, usuari, fils
tr '\0' ' ' < /proc/$PID/cmdline; echo   # ordre exacta amb què es va llançar
sudo ls -l /proc/$PID/exe /proc/$PID/cwd # binari i directori de treball
sudo ls /proc/$PID/fd | wc -l          # quants fitxers i sòcols té oberts
ls /run/*.pid /run/*/*.pid 2>/dev/null   # fitxers PID d'alguns serveis
```

I els **registres** (`journalctl`, `/var/log/`, el Visor d'esdeveniments de Windows) són el lloc on queda escrit quan s'ha engegat i aturat cada servei. És la base de l'apartat **e.1**.

### Processos no identificats: seguretat

Si veus un procés que no saps què és, no el matis a cegues. Primer **identifica'l**: qui l'ha llançat, quin binari és, quins ports té oberts.

```bash
ps -o pid,ppid,user,cmd -p <PID>
sudo ls -l /proc/<PID>/exe
sudo ss -tulpn | grep <PID>
dpkg -S $(sudo readlink /proc/<PID>/exe)   # de quin paquet ve el binari?
```

A Windows: Gestor de tasques → *Detalls* → botó dret → *Obre la ubicació del fitxer* i *Propietats → Signatures digitals*; o `Get-Process -Id <PID> | Select-Object Path, Company`.

## Què has de lliurar

- No es lliura com a apartat propi, però **cada apartat d) i g)** ha de mostrar que entens els processos: PID, PPID, estat, usuari del servei i com arrenca.
- Fes servir aquest vocabulari a la memòria: procés, dimoni, PID, senyal, unitat, habilitat, cadena d'arrencada.

---
[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: d.1 →](02-d1-serveis-portatil.md)
