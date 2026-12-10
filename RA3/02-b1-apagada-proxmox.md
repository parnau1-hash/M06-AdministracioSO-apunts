[← Anterior: Teoria](01-teoria-automatitzacio.md) · [Inici](README.md) · [Següent: b.2 →](03-b2-comprovacio-apagada.md)

# b.1 · Programar l'apagada automàtica del Proxmox

> **Què has de saber:** Programar amb ordres que el node Proxmox s'apagui sol i de manera ordenada en acabar la jornada docent.

L'apartat demana que el **node Proxmox del grup** s'apagui sol cada dia lectiu en acabar la jornada. S'ha de fer **amb ordres** (la lletra B de la rúbrica és *«Utilitza comandes del sistema per a la planificació de tasques»*), no amb la interfície web.

**Hora proposada:** de dilluns a divendres a les **21:00**, amb **10 minuts d'avís** (s'apaga a les 21:10) *[PENDENT DE CONFIRMAR: el professorat us dirà l'hora de final de jornada]*.

## Què passa quan el node s'apaga

Quan executes `shutdown` al node, Proxmox **atura primer els convidats** (VM i contenidors) en ordre invers al d'arrencada, cadascun amb el seu temps d'espera (`down`), i després s'apaga el servidor. Ho vas configurar i comprovar a la **RA2 (d.3, e.1 i g.6)**. Per això l'apagada programada ha de fer servir sempre una **apagada ordenada**:

- **Sí:** `shutdown -h +10 "missatge"` (avisa, espera i apaga ordenadament).
- **No:** `poweroff -f`, `halt -f` o `ipmitool chassis power off`: tallen de cop i les VM no s'aturen bé.

## Abans de començar: l'hora del node

```bash
timedatectl                                       # "Time zone" ha de ser Europe/Madrid
sudo timedatectl set-timezone Europe/Madrid       # si no ho és
```

Si la zona horària és UTC, el timer s'executarà una o dues hores més tard del que vols.

## 1. El guió

Fes-ho tot com a **root** a la shell del node (*interfície web → node → >_ Shell*, o `ssh root@<IP_PROXMOX>`).

`/usr/local/sbin/apagada-jornada.sh`:

```bash
#!/usr/bin/env bash
# Apagada programada del node Proxmox en acabar la jornada (RA3 b.1)
# Ús: apagada-jornada.sh [prova]   ("prova" = només avisa, no apaga)
set -u
MODE="${1:-real}"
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

# 3) Mode prova: només l'avís (shutdown -k no apaga)
if [ "$MODE" = "prova" ]; then
    logger -t apagada-jornada "PROVA: s'apagaria d'aquí a $AVIS minuts"
    /sbin/shutdown -k +"$AVIS" "PROVA d'apagada programada: el node NO s'apagarà"
    exit 0
fi

# 4) Apagada real i ordenada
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
- `shutdown -k` **només envia l'avís** (no apaga): és el que fem servir per provar-ho a b.2.

## 2. La unitat de servei i el timer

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
Description=Apagada del node Proxmox de dilluns a divendres a les 21:00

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

## 3. Alternativa amb cron

Si prefereixes cron (comprova que hi és: `systemctl status cron`), una sola línia a `/etc/cron.d/apagada-jornada`:

```text
# minut hora dia_mes mes dia_setmana usuari ordre
0 21 * * 1-5 root /usr/local/sbin/apagada-jornada.sh
```

Amb cron no tens `systemctl list-timers` ni el registre tan net: a la memòria, el timer s'explica millor.

## 4. Demostrar que s'ha executat sola

L'endemà, quan el node torni a estar engegat:

```bash
journalctl -t apagada-jornada --since yesterday   # els missatges del guió
journalctl -b -1 -n 30                            # final de l'arrencada anterior: l'apagada
last -x shutdown | head -3                        # data i hora de les últimes apagades
systemctl list-timers apagada-jornada.timer       # LAST: quan es va executar
```

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `list-timers` no mostra el timer | No l'has habilitat o falta `daemon-reload` | `systemctl daemon-reload` i `enable --now` del **.timer** |
| S'apaga una o dues hores tard | Zona horària UTC | `timedatectl set-timezone Europe/Madrid` |
| El node s'apaga en engegar-lo al matí | `Persistent=true` al timer | Treu-lo (per a l'apagada ha de ser `false`) |
| Les VM es tallen de cop | `poweroff -f` o temps `down` massa curts | `shutdown -h`; revisa l'ordre i els temps de la RA2 (d.3) |
| La línia de cron no fa res | Falta el camp usuari a `/etc/cron.d/` o ruta relativa | Afegeix `root` i rutes absolutes |

## Què has de lliurar

- El guió, el `.service` i el `.timer` (o la línia de cron), amb comentaris.
- `systemctl list-timers apagada-jornada.timer` amb la propera execució.
- La prova que **s'ha executat sola**: `journalctl -t apagada-jornada` i `last -x shutdown` de l'endemà, amb data i hora.
- Una frase que expliqui per què l'apagada és ordenada (relació amb la RA2) i per què el timer no és `Persistent`.

---
[← Anterior: Teoria](01-teoria-automatitzacio.md) · [Inici](README.md) · [Següent: b.2 →](03-b2-comprovacio-apagada.md)
