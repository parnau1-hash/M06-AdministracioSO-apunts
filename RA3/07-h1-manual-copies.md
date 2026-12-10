[← Anterior: g.1](06-g1-copies-proxmox.md) · [Inici](README.md) · [Següent: I.1 →](08-I1-vagrantfile-general.md)

# h.1 · Manual de creació i ús de les còpies automàtiques

> **Què has de saber:** Escriure un manual perquè un altre tècnic pugui crear, vigilar i restaurar les còpies de d.2 i g.1.

L'apartat h.1 demana un **manual** de les còpies automàtiques: un document que permeti a **un altre tècnic** (o a tu d'aquí a sis mesos) crear-les, comprovar que funcionen i, sobretot, **restaurar-les**. *[PENDENT DE CONFIRMAR]* Un manual sense capítol de restauració, o sense cap restauració feta seguint-lo, val com a molt 1 punt.

## Estructura mínima del manual

| Secció | Què hi va |
|---|---|
| 1. Objectiu i abast | Què protegeix el sistema de còpies i què no (per exemple: les imatges de FOG no es copien) |
| 2. Inventari de còpies | Taula: què, eina, quan, on, retenció, qui |
| 3. Com es creen | Pas a pas de la tasca de Proxmox (g.1) i del timer d'US1–US4 (d.2), amb captures i fitxers |
| 4. Com es vigilen | Què mirar cada dia o cada setmana i com saber si n'ha fallat una |
| 5. Com es restaura | Pas a pas per a cada tipus de còpia (vegeu més avall) |
| 6. Proves de restauració fetes | Data, què s'ha restaurat, resultat, temps |
| 7. Seguretat | Qui hi té accés, permisos, què passa si es perd el TrueNAS (regla 3-2-1) |
| 8. Si alguna cosa falla | Taula símptoma → causa → solució |

## 2. Inventari de còpies (model)

| Què | Eina | Quan | On | Retenció | Restauració |
|---|---|---|---|---|---|
| VM i contenidors del CPD (excepte el TrueNAS) | `vzdump` (tasca de la interfície web) | Dl–dv 20:00 | NFS `truenas-copies` | 2 còpies | Interfície web *Restaura* o `qmrestore` / `pct restore` a un ID nou |
| Programari i configuració d'US1–US4 | Guió + systemd timer | Diària (en engegar si estava apagat) | NFS `BackUps/<host>/<data>` o `/vagrant/copies` | 7 dies | `tar -x` d'un fitxer; `dpkg --set-selections` |
| Base de dades de FOG (US3) | `mysqldump` dins del mateix guió | Diària | Igual | 7 dies | `mysql fog < fog.sql` |

## 4. Com es vigilen

```bash
# Proxmox (node)
grep -A8 '^vzdump' /etc/pve/jobs.cfg               # la tasca existeix i està activa
ls -lt /mnt/pve/truenas-copies/dump/ | head        # còpies recents
# US1 (controlador Ansible): les quatre màquines d'un cop
ansible all -a "systemctl list-timers copia-programari.timer --no-pager"
ansible all -a "journalctl -t copia-programari -n 1 --no-pager"
```

## 5. Com es restaura

### Una VM del CPD (interfície web)

1. *Emmagatzematge `truenas-copies` → Còpies de seguretat* → selecciona la còpia → **Restaura**.
2. **VM ID: un número nou** (per exemple 9102 per a la 102). **Mai** sobre la VM original mentre funciona.
3. Marca **Únic** (*Unique*) perquè es generin MAC noves i desmarca *Inicia després de restaurar*.
4. Abans d'engegar-la, desconnecta-li la xarxa (*Maquinari → Dispositiu de xarxa → Desconnecta*) per no duplicar la IP de l'original.
5. Engega-la, comprova que el sistema i el servei hi són, i esborra-la (o substitueix l'original si era una restauració de veritat).

Amb ordres: `qmrestore /mnt/pve/truenas-copies/dump/vzdump-qemu-102-<data>.vma.zst 9102 --unique 1` i, per a un contenidor, `pct restore 9200 /mnt/pve/truenas-copies/dump/vzdump-lxc-200-<data>.tar.zst --unique 1`.

### Un fitxer o el programari d'US1–US4

Vegeu la pàgina d.2: `sha256sum -c`, `tar -xzf ... -C /tmp/rest <fitxer>`, `dpkg --set-selections` i `apt-get dselect-upgrade`, `mysql fog < fog.sql`.

## 6. Proves de restauració (model)

| Data | Què s'ha restaurat | Com | Resultat | Temps |
|---|---|---|---|---|
| 15/01/2027 | VM USP1 (102) com a 9102 | Interfície web, xarxa desconnectada | Arrenca; Apache i BIND actius | 6 min |
| 15/01/2027 | `/etc/bind/db.xxx.yyy` d'US1 | `tar -xzf` a `/tmp/rest` i `diff` | Idèntic a l'original | 1 min |

*Dades [FICTÍCIA] d'exemple.*

## 7. Seguretat

- Les còpies contenen **secrets** (`/etc/shadow`, claus privades, la base de dades de FOG): el recurs NFS només ha d'acceptar els equips autoritzats (llista d'equips permesos al TrueNAS, RA6).
- Només root crea i modifica les tasques; els guions són de root amb permisos `750`.
- **Regla 3-2-1:** tres còpies, en dos suports diferents, una fora del lloc. Al laboratori no la complim del tot (tot és al CPD): explica-ho i proposa com ho faries (per exemple, una exportació setmanal a un disc extern).

## Consells de redacció

- Escriu per a algú que **no** ha fet la feina: ordres completes, rutes reals, captures amb l'hora visible.
- Una restauració **feta** val més que deu pàgines de teoria.
- Mantén el manual al dia: si canvies l'hora d'una tasca, canvia el manual.

## Què has de lliurar

- El manual (PDF o pàgina de la memòria) amb les vuit seccions.
- Almenys **dues restauracions fetes seguint el manual**: una VM del CPD a un ID nou i un fitxer d'una VM de Vagrant, amb captures.
- La taula de proves de restauració omplerta amb dades reals.

---
[← Anterior: g.1](06-g1-copies-proxmox.md) · [Inici](README.md) · [Següent: I.1 →](08-I1-vagrantfile-general.md)
