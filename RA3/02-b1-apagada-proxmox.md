[← Anterior: Teoria](01-teoria-automatitzacio.md) · [Inici](README.md) · [Següent: b.2 →](03-b2-comprovacio-apagada.md)

# b.1 · Programar l'apagada automàtica del Proxmox

> **Què has de saber:** Programar amb ordres que el node Proxmox s'apagui sol i de manera ordenada en acabar la jornada docent.

L'apartat demana que el **node Proxmox del grup** s'apagui sol cada dia lectiu en acabar la jornada. S'ha de fer **amb ordres** (la lletra B de la rúbrica és *«Utilitza comandes del sistema per a la planificació de tasques»*), no amb la interfície web.

**Hora:** de dilluns a divendres a les **21:00**, amb **10 minuts d'avís**.

> **Apagada simulada (curs 2026-27).** El Proxmox del grup és **compartit**: si s'apagués de veritat, deixaria sense servei la feina de tothom. Per això la tasca fa **tot el procés real** (s'executa sola a l'hora, comprova les condicions, avisa les sessions obertes i ho deixa escrit al registre), però en lloc d'apagar crida `shutdown -k`, que **només envia l'avís**. L'evidència de b.1 és **el registre** de cada execució. El mateix guió, amb el paràmetre `real`, apagaria el node: és el que faries en un servidor propi.

## Què passa quan el node s'apaga

Quan executes `shutdown` al node, Proxmox **atura primer els convidats** (VM i contenidors) en ordre invers al d'arrencada, cadascun amb el seu temps d'espera (`down`), i després s'apaga el servidor. Ho vas configurar i comprovar a la **RA2 (d.3, e.1 i g.6)**. Per això, quan una apagada és real, ha de ser sempre **ordenada**:

- **Sí:** `shutdown -h +10 "missatge"` (avisa, espera i apaga ordenadament).
- **No:** `poweroff -f`, `halt -f` o `ipmitool chassis power off`: tallen de cop i les VM no s'aturen bé.

## Abans de començar: l'hora del node

```bash
timedatectl                                       # "Time zone" ha de ser Europe/Madrid
sudo timedatectl set-timezone Europe/Madrid       # si no ho és
```

Si la zona horària és UTC, la tasca s'executarà una o dues hores més tard del que vols.

## 1. El guió

Fes-ho tot com a **root** a la shell del node (*interfície web → node → >_ Shell*, o `ssh root@<IP_PROXMOX>`).

`/usr/local/sbin/apagada-jornada.sh`:

```bash
#!/usr/bin/env bash
# Apagada programada del node Proxmox en acabar la jornada (RA3 b.1)
# Ús: apagada-jornada.sh          -> apagada SIMULADA: avisa i ho registra, NO apaga (curs 2026-27)
#     apagada-jornada.sh real     -> apagada real i ordenada (només en un servidor propi)
set -u
MODE="${1:-simulada}"
AVIS=10                     # minuts d'avís
ESPERA_MAX=12               # vegades que esperem 5 minuts si hi ha una còpia (12 x 5 = 1 hora)

# 1) Excepció manual: si algú ha de treballar fins tard, crea /root/NO_APAGAR
if [ -e /root/NO_APAGAR ]; then
    logger -t apagada-jornada "Existeix /root/NO_APAGAR: avui no s'apaga"
    rm -f /root/NO_APAGAR
    exit 0
fi

# 2) No apaguem enmig d'una còpia de seguretat (g.1)
n=0
while pgrep -f vzdump >/dev/null && [ "$n" -lt "$ESPERA_MAX" ]; do
    logger -t apagada-jornada "Còpia (vzdump) en curs: espero 5 minuts"
    sleep 300; n=$((n+1))
done
if pgrep -f vzdump >/dev/null; then
    logger -t apagada-jornada "La còpia continua després d'una hora: avui no s'apaga"
    exit 0
fi

# 3) Apagada simulada (per defecte): només l'avís (shutdown -k no apaga)
if [ "$MODE" != "real" ]; then
    logger -t apagada-jornada "SIMULADA: s'apagaria d'aquí a $AVIS minuts"
    /sbin/shutdown -k +"$AVIS" "Apagada SIMULADA del CPD: el node NO s'apagarà"
    exit 0
fi

# 4) Apagada real i ordenada (només amb el paràmetre real)
logger -t apagada-jornada "Apagada programada d'aquí a $AVIS minuts"
/sbin/shutdown -h +"$AVIS" "Apagada programada del CPD d'aquí a $AVIS minuts. Deseu la feina."
```

```bash
sudo chown root:root /usr/local/sbin/apagada-jornada.sh
sudo chmod 750 /usr/local/sbin/apagada-jornada.sh
```

Què fa cada part:

- `logger -t apagada-jornada` escriu al registre del sistema: així ho podràs demostrar amb `journalctl -t apagada-jornada`.
- `/root/NO_APAGAR` és una **excepció manual**: si un dia el grup treballa fins tard, `touch /root/NO_APAGAR` i aquella nit no s'apaga (l'endemà torna a funcionar).
- `pgrep -f vzdump` busca una còpia de Proxmox en marxa. Si n'hi ha, espera (fins a una hora) i, si no acaba, no apaga.
- Sense paràmetre, el guió fa l'**apagada simulada**: `shutdown -k` **només envia l'avís** (no apaga) i el registre diu `SIMULADA`. Amb `real`, apagaria el node ordenadament.

## 2. Programar-la amb cron

Comprova que cron funciona (`systemctl status cron`) i crea el fitxer `/etc/cron.d/apagada-jornada`:

```text
# Apagada SIMULADA del node Proxmox de dilluns a divendres a les 21:00 (RA3 b.1)
# minut hora dia_mes mes dia_setmana usuari ordre
0 21 * * 1-5 root /usr/local/sbin/apagada-jornada.sh
```

```bash
sudo chmod 644 /etc/cron.d/apagada-jornada
cat /etc/cron.d/apagada-jornada
```

- Els fitxers de `/etc/cron.d/` porten un camp més que el `crontab` d'un usuari: l'**usuari** que executa l'ordre (`root`).
- `1-5` vol dir de dilluns a divendres. Les rutes han de ser **absolutes**.
- cron llegeix el fitxer sol, no cal reiniciar-lo. Si el nom del fitxer té un punt (`apagada.cron`), cron **l'ignora**.

## 3. Alternativa: un systemd timer

Si prefereixes un timer (té registre per tasca i `systemctl list-timers`), en lloc de la línia de cron fes servir aquestes dues unitats.

`/etc/systemd/system/apagada-jornada.service`:

```ini
[Unit]
Description=Apagada del node Proxmox en acabar la jornada (RA3 b.1)

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/apagada-jornada.sh
```

`/etc/systemd/system/apagada-jornada.timer`:

```ini
[Unit]
Description=Apagada simulada del node Proxmox de dilluns a divendres a les 21:00

[Timer]
OnCalendar=Mon..Fri 21:00
# Persistent=false (el valor per defecte): si el node estava apagat a les 21:00,
# NO s'ha d'executar en arrencar l'endemà, o s'apagaria a primera hora!

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now apagada-jornada.timer
systemctl list-timers apagada-jornada.timer       # columna NEXT: la propera execució
```

No facis les dues coses alhora: o cron o timer.

## 4. Demostrar que s'ha executat sola

L'endemà al matí (el node continua engegat, perquè l'apagada és simulada):

```bash
journalctl -t apagada-jornada --since yesterday   # "SIMULADA: s'apagaria d'aquí a 10 minuts" a les 21:00
journalctl -u cron --since yesterday | grep apagada   # cron va llançar el guió (CMD ... apagada-jornada.sh)
```

Aquestes dues línies, amb **data i hora**, són l'evidència de b.1: la tasca s'ha executat **sola** a l'hora prevista. (Si fas servir el timer: `systemctl list-timers apagada-jornada.timer`, columna LAST.)

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| A les 21:00 no hi ha res al registre | Fitxer de `/etc/cron.d/` sense camp usuari, amb un punt al nom o sense permisos 644 | Revisa'l amb `cat` i `ls -l`; mira `journalctl -u cron` |
| `list-timers` no mostra el timer (alternativa) | No l'has habilitat o falta `daemon-reload` | `systemctl daemon-reload` i `enable --now` del **.timer** |
| S'apaga una o dues hores tard | Zona horària UTC | `timedatectl set-timezone Europe/Madrid` |
| El node s'apaga en engegar-lo al matí | `Persistent=true` al timer | Treu-lo (per a l'apagada ha de ser `false`) |
| Les VM es tallen de cop | `poweroff -f` o temps `down` massa curts | `shutdown -h`; revisa l'ordre i els temps de la RA2 (d.3) |
| El node s'apaga de veritat | Has posat `real` a la línia de cron | Treu el paràmetre: aquest curs l'apagada és simulada |

## Què has de lliurar

- El guió i el fitxer `/etc/cron.d/apagada-jornada` (o el `.service` i el `.timer`), amb comentaris.
- La prova que **s'ha executat sola**: `journalctl -t apagada-jornada` i `journalctl -u cron` de l'endemà, amb la línia *SIMULADA* a les 21:00.
- Una frase que expliqui per què l'apagada és simulada aquest curs, què canviaria per fer-la real (`real`) i per què ha de ser ordenada (relació amb la RA2).

---
[← Anterior: Teoria](01-teoria-automatitzacio.md) · [Inici](README.md) · [Següent: b.2 →](03-b2-comprovacio-apagada.md)
