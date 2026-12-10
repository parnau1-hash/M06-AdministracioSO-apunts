[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: b.1 →](02-b1-apagada-proxmox.md)

# Teoria · Automatitzar tasques: at, cron, systemd timers i el Programador de tasques

> **Què has de saber:** Per què s'automatitza, com es programa una tasca puntual o repetitiva a Linux i a Windows, i com es limita qui ho pot fer.

## Per què automatitzar

Una tasca que fas a mà cada dia acabarà fallant: un dia te n'oblidaràs, un altre la faràs diferent. Automatitzar-la té quatre avantatges:

- **Fiabilitat:** es fa sempre igual i a l'hora prevista, encara que no hi siguis.
- **Eficiència:** s'executa quan el sistema està menys carregat (de nit, en acabar la jornada).
- **Traçabilitat:** queda registrada (`journalctl`, registre de tasques de Proxmox, historial del Programador de tasques).
- **Reproductibilitat:** el mateix guió o el mateix Vagrantfile dona el mateix resultat a qualsevol màquina.

El preu és que una tasca automàtica mal feta també falla sola i sense avisar. Per això a la RA3 sempre es demana **comprovar-la** (b.2) i **documentar-la** (h.1).

## Tasques puntuals i repetitives

| Tipus | Exemple al PR1 | Eina a Linux | Eina a Windows |
|---|---|---|---|
| **Puntual** (una sola vegada) | Apagar el node avui a les 21:10 | `at`, `shutdown -h 21:10` | `shutdown /s /t <segons>`, tasca amb desencadenador *Una vegada* |
| **Repetitiva** (segons un calendari) | Còpia de les VM cada dia lectiu | `cron`, **systemd timers** | Programador de tasques (`taskschd.msc`), `schtasks`, PowerShell |
| **En un esdeveniment** | En arrencar el sistema | `@reboot` a cron, `OnBootSec=` al timer | Desencadenador *En iniciar el sistema* |

### `at`: una sola vegada

```bash
sudo apt-get install -y at
echo "/usr/local/sbin/copia-programari.sh" | sudo at 02:30     # demà a les 02:30
atq                      # tasques pendents (número, data, cua)
sudo atrm 3              # esborra la tasca número 3
```

### `cron`: la taula clàssica

El dimoni **cron** mira cada minut les taules de tasques. Cada línia té **cinc camps de temps** i l'ordre:

```text
# minut  hora  dia_mes  mes  dia_setmana   ordre
  0      21    *        *    1-5           /usr/local/sbin/apagada-jornada.sh
```

| Camp | Valors | Exemples |
|---|---|---|
| minut | 0–59 | `0`, `*/15` (cada 15 minuts) |
| hora | 0–23 | `21`, `8-14` |
| dia del mes | 1–31 | `1` |
| mes | 1–12 | `*` (tots) |
| dia de la setmana | 0–7 (0 i 7 = diumenge) | `1-5` (dilluns a divendres) |

On són les taules:

- `crontab -e` / `crontab -l`: la taula **de l'usuari** (a `/var/spool/cron/crontabs/`). No porta camp d'usuari.
- `/etc/crontab` i `/etc/cron.d/*`: taules **del sistema**, amb un camp més: l'**usuari** que executa l'ordre (`0 21 * * 1-5 root /usr/local/sbin/...`).
- `/etc/cron.daily/`, `/etc/cron.weekly/`…: guions que s'executen un cop al dia, a la setmana… (els fa servir, per exemple, `logrotate`).
- Dreceres: `@reboot`, `@daily`, `@weekly`.

Dues trampes: cron té un `PATH` molt curt (fes servir **rutes absolutes**) i la sortida de l'ordre es perd si no la rediriges (`>> /var/log/tasca.log 2>&1`).

### systemd timers: l'opció moderna

Un **timer** són **dos fitxers** a `/etc/systemd/system/`:

- `tasca.service`: **què** s'executa (normalment `Type=oneshot`).
- `tasca.timer`: **quan** s'executa (`OnCalendar=`).

```ini
# /etc/systemd/system/copia-programari.service
[Unit]
Description=Còpia del programari instal·lat
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/copia-programari.sh
```

```ini
# /etc/systemd/system/copia-programari.timer
[Unit]
Description=Còpia diària del programari
[Timer]
OnCalendar=daily
Persistent=true
[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload                       # systemd rellegeix els fitxers
sudo systemctl enable --now copia-programari.timer # s'activa el TIMER, no el service
systemctl list-timers                              # NEXT (propera execució) i LAST (última)
journalctl -u copia-programari.service             # què ha passat a cada execució
sudo systemctl start copia-programari.service      # executar-la ara, a mà, per provar-la
```

Avantatges respecte de cron: la sortida queda al **registre** (`journalctl`), pot dependre d'altres serveis (`After=network-online.target`), es pot provar a mà amb `systemctl start` i té **`Persistent=true`**: si l'equip estava apagat a l'hora prevista, la tasca s'executa en arrencar. És ideal per a un portàtil (d.2), però **perillós** per a una apagada (b.1): l'endemà al matí, en engegar, s'apagaria!

**Expressions de calendari** (`OnCalendar=`). Comprova-les sempre amb `systemd-analyze calendar`:

| Expressió | Significat |
|---|---|
| `daily` | Cada dia a les 00:00 |
| `Mon..Fri 21:00` | De dilluns a divendres a les 21:00 |
| `*-*-* 08:30` | Cada dia a les 08:30 |
| `Sat *-*-1..7 03:00` | El primer dissabte de cada mes a les 03:00 |
| `*:0/15` | Cada 15 minuts |

```bash
systemd-analyze calendar "Mon..Fri 21:00" --iterations=3   # les tres properes execucions, en hora local
```

### Windows: el Programador de tasques (eina gràfica)

- **Obrir-lo:** Inici → escriu *Programador de tasques* (o `taskschd.msc`).
- **Crear una tasca:** *Acció → Crea una tasca…*: pestanya **General** (nom, compte amb què s'executa, *Executa tant si l'usuari ha iniciat la sessió com si no*), **Desencadenadors** (quan), **Accions** (què: programa i arguments), **Condicions** i **Configuració**.
- **Historial:** a la tasca, pestanya *Historial* (cal *Habilita l'historial de totes les tasques*).

El mateix amb ordres:

```powershell
schtasks /Create /TN "PR1\CopiaGPO" /SC WEEKLY /D FRI /ST 20:00 /RU SYSTEM /TR "powershell -File C:\Scripts\copia-gpo.ps1"
schtasks /Query /TN "PR1\CopiaGPO" /V /FO LIST
```

```powershell
$a = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File C:\Scripts\copia-gpo.ps1"
$t = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Friday -At 20:00
Register-ScheduledTask -TaskName "CopiaGPO" -TaskPath "\PR1\" -Action $a -Trigger $t -User "SYSTEM"
Get-ScheduledTask -TaskPath "\PR1\" | Get-ScheduledTaskInfo     # LastRunTime, LastTaskResult (0 = correcte)
```

## Restriccions de seguretat

Programar una tasca és poder executar codi en el futur, sovint com a administrador. Per això s'ha de limitar:

| Mesura | Linux | Windows |
|---|---|---|
| Qui pot programar | `/etc/cron.allow` (si existeix, **només** els usuaris de la llista) i `/etc/cron.deny`; igual amb `/etc/at.allow` i `/etc/at.deny` | Només administradors creen tasques que s'executen com a SYSTEM |
| Fitxers de les tasques | Unitats i guions propietat de `root`, permisos `644` (unitats) i `750` o `700` (guions) | Guions en una carpeta on els usuaris no puguin escriure |
| Compte d'execució | El mínim necessari (`User=` a la unitat si no cal root) | Compte de servei; en domini, comptes de servei administrats (gMSA) |
| Secrets | Mai contrasenyes dins dels guions ni del Vagrantfile; les còpies contenen secrets (`/etc/shadow`, claus): protegeix-les | Igual |

Un atacant que pot escriure en un guió que root executa cada nit té el sistema: per això importa qui és el propietari dels guions.

## Eines gràfiques per planificar

| Eina | On | Al PR1 |
|---|---|---|
| Interfície web de Proxmox → *Centre de dades → Còpia de seguretat* | Navegador | **g.1** (és l'eina gràfica que avalua la rúbrica) |
| Programador de tasques | Windows Server / Windows 11 | Alternativa a WS1 (opcional) |
| Cockpit (`cockpit` i el seu mòdul de serveis) | Navegador, port 9090 | Veure i engegar timers d'Ubuntu (opcional) |

## Informació del sistema (continguts 3.1–3.3)

Per automatitzar has de saber on són les coses:

| Directori | Què hi ha | Relació amb la RA3 |
|---|---|---|
| `/etc` | Configuració | Unitats locals a `/etc/systemd/system/`, `/etc/crontab`, `/etc/cron.d/`. És el que més es copia (d.2) |
| `/var/log` i `journalctl` | Registres | On comproves que una tasca s'ha executat |
| `/var/spool/cron` | Taules de cron dels usuaris | `crontab -e` |
| `/usr/local/sbin` | Guions de l'administrador | Hi van `apagada-jornada.sh` i `copia-programari.sh` |
| `/proc` i `/sys` | **Sistemes de fitxers virtuals**: el nucli hi mostra processos i maquinari com si fossin fitxers | `/proc/cpuinfo`, `/proc/meminfo`, `/sys/class/net/` |

Ordres per obtenir informació del sistema (útils als guions i a la documentació): `hostnamectl`, `uname -a`, `lscpu`, `free -h`, `lsblk`, `df -h`, `ip -br address`, `timedatectl` (zona horària: imprescindible per programar a l'hora correcta).

## Infraestructura com a codi

**Vagrant** i **Ansible** també són automatització: en lloc de programar *quan* es fa una tasca, descriuen *com ha de quedar* una màquina, i l'eina la deixa així. La propietat clau és la **idempotència**: executar-ho dues vegades deixa el mateix resultat (la segona vegada no canvia res). Ho veuràs a les pàgines d.1 i I.

## Què has de lliurar

- No és un apartat de la rúbrica, però a l'examen i a les demostracions et poden preguntar: la diferència entre cron i un timer, què fa `Persistent=true`, com limites qui pot programar tasques i com mires quan s'executarà una tasca.

---
[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: b.1 →](02-b1-apagada-proxmox.md)
