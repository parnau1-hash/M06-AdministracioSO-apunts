[← Anterior: b.1](02-b1-apagada-proxmox.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-vagrant-maquines.md)

# b.2 · Comprovar l'apagada programada abans de confiar-hi

> **Què has de saber:** Validar el calendari, provar la tasca sense apagar el CPD i comprovar les condicions de seguretat.

Una apagada programada mal feta pot apagar el CPD de tot el grup a mitja classe. L'apartat b.2 demana la **comprovació prèvia**: demostrar, **abans** que s'executi de veritat, que la tasca farà el que toca. *[PENDENT DE CONFIRMAR]* Els materials consideren que la comprovació té quatre parts:

1. El **calendari** és el que vols (dies i hora local).
2. La **tasca funciona** (apagada simulada, sense apagar).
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

(`systemd-analyze calendar` fa servir la sintaxi dels timers, però serveix igual per comprovar la línia de cron `0 21 * * 1-5`: totes dues volen dir dl–dv a les 21:00.)

```bash
cat /etc/cron.d/apagada-jornada                   # la línia que cron farà servir realment
```

## 2. Provar la tasca sense apagar

Sense paràmetre, el guió fa l'**apagada simulada**: només envia l'avís (`shutdown -k`):

```bash
sudo /usr/local/sbin/apagada-jornada.sh
journalctl -t apagada-jornada -n 5
sudo shutdown -c                                  # treu l'avís pendent
```

Tothom que tingui una sessió al node (SSH o shell web) veu el missatge *«Apagada SIMULADA del CPD: el node NO s'apagarà»*, i el registre diu *«SIMULADA: s'apagaria d'aquí a 10 minuts»*. El node no s'apaga.

**Prova de cron amb una hora propera** (sense esperar a les 21:00): crea una línia temporal que executi el guió d'aquí a dos minuts.

```bash
date '+%H:%M'                                     # mira l'hora: per exemple, 18:40
echo "42 18 * * * root /usr/local/sbin/apagada-jornada.sh" | sudo tee /etc/cron.d/prova-apagada
# ... espera fins a les 18:42 i un minut més ...
journalctl -t apagada-jornada -n 3                # "SIMULADA: s'apagaria..." amb l'hora 18:42
sudo rm /etc/cron.d/prova-apagada                 # esborra la línia temporal
sudo shutdown -c
```

Posa a la línia temporal **l'hora d'ara més dos minuts** (minut primer, hora després). És la prova que cron executa el guió sol a l'hora indicada. (Amb l'alternativa del timer: `systemd-run --on-calendar="$(date -d '+2 min' '+%F %H:%M')" /usr/local/sbin/apagada-jornada.sh`.)

## 3. Provar les condicions

**L'excepció manual:**

```bash
sudo touch /root/NO_APAGAR
sudo /usr/local/sbin/apagada-jornada.sh
journalctl -t apagada-jornada -n 2                # "Existeix /root/NO_APAGAR: avui no s'apaga"
ls /root/NO_APAGAR                                # ja no hi és (l'endemà torna a funcionar)
```

**Una còpia en curs.** Llança una còpia d'una VM o contenidor petit a l'emmagatzematge local i, mentre corre, executa el guió:

```bash
vzdump <ID_PETIT> --storage local --mode snapshot --compress zstd &
sudo /usr/local/sbin/apagada-jornada.sh           # en un altre terminal
journalctl -t apagada-jornada -n 3                # "Còpia (vzdump) en curs: espero 5 minuts"
```

Quan la còpia acaba, el guió continua i fa l'avís simulat (treu-lo amb `sudo shutdown -c`). Esborra la còpia de prova des de *local → Còpies de seguretat*.

## 4. Si fos real: apagada ordenada i cancel·lació

```bash
sudo shutdown -h +10 "Prova: aquesta apagada es cancel·larà"
sudo shutdown -c "Apagada cancel·lada"            # cancel·la l'apagada pendent
```

Comprova també que els convidats tenen l'ordre i els temps d'aturada de la RA2 (si no, l'apagada pot tallar-los):

```bash
for id in $(qm list | awk 'NR>1 {print $1}'); do echo "VM $id: $(qm config $id | grep -E '^(onboot|startup)' | paste -sd' ')"; done
for id in $(pct list | awk 'NR>1 {print $1}'); do echo "CT $id: $(pct config $id | grep -E '^(onboot|startup)' | paste -sd' ')"; done
```

## 5. La primera execució programada

Deixa la línia de `/etc/cron.d/apagada-jornada` i espera a les 21:00 d'un dia feiner. L'endemà, el registre (`journalctl -t apagada-jornada --since yesterday`) és l'evidència de b.1.

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `systemd-analyze` diu una hora diferent de la que esperes | Zona horària del node | `timedatectl` |
| L'apagada simulada apaga el node | Has escrit `-h` en lloc de `-k` al bloc 3, o has passat el paràmetre `real` | Revisa el guió abans de provar-lo; `shutdown -c` si hi ha una apagada pendent |
| La línia temporal de cron no fa res | Hora mal escrita (el **minut** va primer) o ja havia passat | `date '+%H:%M'` i torna-la a escriure amb dos minuts més |
| El guió no detecta la còpia | La còpia ja ha acabat (VM massa petita) | Fes la prova amb una VM una mica més gran |

## Què has de lliurar

- La sortida de `systemd-analyze calendar` amb les properes execucions.
- La prova de la línia temporal de cron i de l'execució a mà (`journalctl -t apagada-jornada`).
- La prova de les dues condicions: `/root/NO_APAGAR` i còpia en curs.
- La prova de cancel·lació (`shutdown -c`) i la llista d'ordre i temps d'aturada dels convidats.
- Una conclusió: per què ara pots confiar en la tasca.

---
[← Anterior: b.1](02-b1-apagada-proxmox.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-vagrant-maquines.md)
