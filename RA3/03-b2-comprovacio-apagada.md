[← Anterior: b.1](02-b1-apagada-proxmox.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-vagrant-maquines.md)

# b.2 · Comprovar l'apagada programada abans de confiar-hi

> **Què has de saber:** Validar el calendari, provar la tasca sense apagar el CPD i comprovar les condicions de seguretat.

Una apagada programada mal feta pot apagar el CPD de tot el grup a mitja classe. L'apartat b.2 demana la **comprovació prèvia**: demostrar, **abans** que s'executi de veritat, que la tasca farà el que toca. *[PENDENT DE CONFIRMAR]* Els materials consideren que la comprovació té quatre parts:

1. El **calendari** és el que vols (dies i hora local).
2. La **tasca funciona** (en mode prova, sense apagar).
3. Les **condicions** es respecten (no apaga si hi ha una còpia, ni si existeix `/root/NO_APAGAR`).
4. L'**apagada serà ordenada** i es pot **cancel·lar**.

## 1. Validar el calendari

```bash
systemd-analyze calendar "Mon..Fri 21:00" --iterations=5
```

Ha de mostrar les cinc properes execucions **en hora local** i cap dissabte ni diumenge:

```text
  Original form: Mon..Fri 21:00
Normalized form: Mon..Fri *-*-* 21:00:00
    Next elapse: Thu 2026-12-10 21:00:00 CET
       (in UTC): Thu 2026-12-10 20:00:00 UTC
       ...
```

```bash
systemctl list-timers apagada-jornada.timer
systemctl cat apagada-jornada.timer               # el fitxer que systemd fa servir realment
```

## 2. Provar la tasca sense apagar

El guió té un **mode prova** que només envia l'avís (`shutdown -k`):

```bash
sudo /usr/local/sbin/apagada-jornada.sh prova
journalctl -t apagada-jornada -n 5
```

Tothom que tingui una sessió al node (SSH o shell web) veu el missatge *«PROVA d'apagada programada: el node NO s'apagarà»*, i el registre diu *«PROVA: s'apagaria d'aquí a 10 minuts»*. El node no s'apaga.

**Prova del timer amb una hora propera** (sense tocar el timer bo): crea un timer temporal que executi el mode prova d'aquí a dos minuts.

```bash
sudo systemd-run --on-calendar="$(date -d '+2 min' '+%F %H:%M')" --unit=prova-apagada \
     /usr/local/sbin/apagada-jornada.sh prova
systemctl list-timers prova-apagada.timer         # NEXT: d'aquí a 2 minuts
# ... espera 2 minuts ...
journalctl -t apagada-jornada -n 3                # "PROVA: s'apagaria..."
```

`systemd-run --on-calendar` crea un timer **transitori** (desapareix en reiniciar): és la manera més segura de provar que systemd executa el guió a l'hora indicada.

## 3. Provar les condicions

**L'excepció manual:**

```bash
sudo touch /root/NO_APAGAR
sudo /usr/local/sbin/apagada-jornada.sh prova
journalctl -t apagada-jornada -n 2                # "Existeix /root/NO_APAGAR: avui no s'apaga"
ls /root/NO_APAGAR                                # ja no hi és (l'endemà torna a funcionar)
```

**Una còpia en curs.** Llança una còpia d'una VM o contenidor petit a l'emmagatzematge local i, mentre corre, executa el mode prova:

```bash
vzdump <ID_PETIT> --storage local --mode snapshot --compress zstd &
sudo /usr/local/sbin/apagada-jornada.sh prova     # en un altre terminal
journalctl -t apagada-jornada -n 3                # "Còpia (vzdump) en curs: espero 5 minuts"
```

Quan la còpia acaba, el guió continua i fa l'avís de prova. Esborra la còpia de prova des de *local → Còpies de seguretat*.

## 4. Apagada ordenada i cancel·lació

```bash
sudo shutdown -h +10 "Prova: aquesta apagada es cancel·larà"
sudo shutdown -c "Apagada cancel·lada"            # cancel·la l'apagada pendent
```

Comprova també que els convidats tenen l'ordre i els temps d'aturada de la RA2 (si no, l'apagada pot tallar-los):

```bash
for id in $(qm list | awk 'NR>1 {print $1}'); do echo "VM $id: $(qm config $id | grep -E '^(onboot|startup)' | paste -sd' ')"; done
for id in $(pct list | awk 'NR>1 {print $1}'); do echo "CT $id: $(pct config $id | grep -E '^(onboot|startup)' | paste -sd' ')"; done
```

## 5. La primera execució real

Pacta-la amb el grup i el professorat, a l'hora real (21:00). L'endemà, el registre (`journalctl -t apagada-jornada --since yesterday`, `last -x shutdown`) és l'evidència de b.1.

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `systemd-analyze` diu una hora diferent de la que esperes | Zona horària del node | `timedatectl` |
| El mode prova apaga el node | Has escrit `-h` en lloc de `-k` al bloc de prova | Revisa el guió abans de provar-lo |
| `systemd-run` diu *Unit prova-apagada.timer already exists* | Ja n'havies creat un | `sudo systemctl stop prova-apagada.timer` |
| El guió no detecta la còpia | La còpia ja ha acabat (VM massa petita) | Fes la prova amb una VM una mica més gran |

## Què has de lliurar

- La sortida de `systemd-analyze calendar` amb les properes execucions.
- La prova del timer transitori i del mode prova (`journalctl -t apagada-jornada`).
- La prova de les dues condicions: `/root/NO_APAGAR` i còpia en curs.
- La prova de cancel·lació (`shutdown -c`) i la llista d'ordre i temps d'aturada dels convidats.
- Una conclusió: per què ara pots confiar en la tasca.

---
[← Anterior: b.1](02-b1-apagada-proxmox.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-vagrant-maquines.md)
