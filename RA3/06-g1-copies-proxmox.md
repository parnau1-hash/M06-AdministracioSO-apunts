[← Anterior: d.2](05-d2-copies-programari.md) · [Inici](README.md) · [Següent: h.1 →](07-h1-manual-copies.md)

# g.1 · Programar les còpies de les VM del CPD amb l'eina gràfica de Proxmox

> **Què has de saber:** Crear amb la interfície web de Proxmox una tasca de còpia periòdica de les VM i contenidors cap a l'NFS del TrueNAS.

L'apartat g.1 és el de les **eines gràfiques** (lletra G de la rúbrica): has de programar la **còpia periòdica de les VM del CPD** amb la **interfície web de Proxmox**. Per dins, Proxmox fa servir l'eina `vzdump` i el dimoni `pvescheduler`.

## Abans de començar: l'espai

L'esquema dona al TrueNAS un disc de còpies de **10 GB** per grup, i el disc **no es fa més gran**: l'espai és limitat i per això es treballa en grups. Una VM Ubuntu Server comprimida ocupa uns 1–3 GB i un Windows Server, 8 GB o més: **no hi cap una còpia de totes les VM**. Per això part de la feina de g.1 és **triar què es copia** i **demostrar que hi cap**:

- Es copien **només USP1 i el contenidor del Redmine** (les màquines amb els serveis i les dades del grup). Mode de selecció **Inclou els seleccionats**.
- Retenció: **2 còpies** de cada convidat (`keep-last=2`).
- **No** es copien WS1P (massa gran), el TrueNAS (és el destí: es copiaria a si mateix) ni les màquines que es tornen a crear soles.

**Com es comprova que hi cap.** Després de la primera còpia (*Executa ara*), mira la mida real de cada fitxer i fes el compte:

```text
espai necessari = (mida còpia USP1 + mida còpia Redmine) x 2 còpies + marge del 20 %
```

Ha de ser més petit que l'espai lliure del disc (`pvesm status`, columna *Available*). Si no hi cap, redueix: treu el Redmine de la tasca o deixa `keep-last=1`, i explica-ho a la memòria.

## 1. Afegir l'NFS del TrueNAS com a emmagatzematge

Al TrueNAS (RA6), el recurs NFS de còpies ha de permetre l'accés del node Proxmox amb permisos d'escriptura per a root (*Maproot User* = `root` o *Mapall*). Després, a Proxmox:

**Interfície web:** *Centre de dades → Emmagatzematge → Afegeix → NFS*:

| Camp | Valor | Comentari |
|---|---|---|
| ID | `truenas-copies` | El nom de l'emmagatzematge a Proxmox |
| Servidor | `<IP_TRUENAS>` | |
| Exportació | `/mnt/<pool>/BackUps` | Es tria d'una llista si el TrueNAS respon |
| Contingut | **Fitxer de còpia VZDump** | Sense això, no apareix com a destí de còpies |

Amb ordres (equivalent): `pvesm add nfs truenas-copies --server <IP_TRUENAS> --export /mnt/<pool>/BackUps --content backup` i `pvesm status` (ha de sortir *active*).

## 2. Crear la tasca de còpia

**Interfície web:** *Centre de dades → Còpia de seguretat → Afegeix*:

| Pestanya / camp | Valor proposat | Per què |
|---|---|---|
| General → Node | El vostre node | |
| General → Emmagatzematge | `truenas-copies` | Fora del servidor |
| General → Planificació | `mon..fri 20:00` | Abans de l'apagada de les 21:00 (b.1) |
| General → Mode de selecció | **Inclou els seleccionats** + marca **USP1** i el **contenidor del Redmine** | Només el que cap als 10 GB i té dades que no es tornen a crear soles |
| General → Mode | **Instantània** (*Snapshot*) | Sense aturar les VM; amb l'agent QEMU, el sistema de fitxers es congela un moment i la còpia és coherent |
| General → Compressió | **ZSTD** | Ràpida i comprimeix bé |
| General → Notificació | Segons el sistema de notificacions configurat | Per saber si ha fallat |
| Retenció → Mantén les últimes | `2` | El disc és petit |
| Nota | `{{guestname}} · còpia programada RA3` | Apareix a la llista de còpies |

Desa-la. La tasca apareix a la llista amb la **propera execució**.

**Prova-la ara:** selecciona la tasca → **Executa ara** (*Run now*). Ves a *Tasques* (a baix de tot) i obre la tasca *Backup Job*: hi veuràs cada convidat amb el seu temps i mida i, al final, *TASK OK*.

## 3. Comprovar que s'ha executat sola

L'endemà de la primera execució programada:

- *Centre de dades → Còpia de seguretat*: la columna de la propera execució ha avançat.
- *Emmagatzematge `truenas-copies` → Còpies de seguretat*: una còpia per convidat amb data d'ahir a les 20:xx.
- *Tasques* del node: una tasca *Backup Job* a les 20:00 executada per `root@pam` **sense que ningú l'hagi llançada**.
- *Centre de dades → Còpia de seguretat → Convidats sense tasca de còpia*: hi han de sortir **només** els que heu decidit no copiar (WS1P, TrueNAS...), i cap més.

Amb ordres (per a la memòria):

```bash
cat /etc/pve/jobs.cfg                            # la tasca tal com l'ha desada la interfície
pvesh get /cluster/backup --output-format yaml   # el mateix per l'API
ls -lh /mnt/pve/truenas-copies/dump/             # fitxers vzdump-qemu-<ID>-... i vzdump-lxc-<ID>-..., i els .log
du -ch /mnt/pve/truenas-copies/dump/*.zst | tail -1   # total que ocupen les còpies
pvesm status                                     # espai total, usat i lliure del disc de còpies
```

Amb dues còpies de cada convidat, el total que dona `du` és l'espai fix que necessitareu cada dia (la tercera còpia fa esborrar la més antiga).

## 4. Coordinació amb l'apagada (b.1)

La còpia de les 20:00 ha d'acabar abans de l'apagada (simulada) de les 21:00. Mira quant ha trigat l'*Executa ara* (al registre de la tasca) i ajusta l'hora si cal. El guió d'apagada, a més, **espera** si troba una còpia en marxa (pàgina b.1).

## Errors típics

| Símptoma | Causa | Solució |
|---|---|---|
| `truenas-copies` no surt com a destí | Contingut sense *Fitxer de còpia VZDump* | Edita l'emmagatzematge i marca'l |
| Emmagatzematge amb estat desconegut (interrogant) | TrueNAS aturat, xarxa o exportació | `pvesm status`, `showmount -e <IP_TRUENAS>` |
| *Permission denied* en escriure | El TrueNAS no deixa escriure a root | *Maproot User* a l'exportació NFS (RA6) |
| *No space left on device* | Les còpies no caben als 10 GB | Torna a fer el compte; treu un convidat o deixa `keep-last=1` i justifica-ho |
| La còpia del TrueNAS es penja | El TrueNAS és dins de la selecció | Exclou-lo |
| No s'ha executat a les 20:00 | El node estava apagat | És normal si no hi havia classe. *Repeteix les perdudes* la faria en engegar (no ho recomanem en hores de classe) |

## Què has de lliurar

- Captura de l'emmagatzematge NFS amb el contingut de còpies i estat *active*.
- Captura de la tasca de còpia (totes les pestanyes) i `cat /etc/pve/jobs.cfg`.
- Captura del registre d'una execució **programada** (no *Executa ara*), amb l'hora, i de la llista de còpies a l'emmagatzematge.
- El compte de l'espai: mida real de cada còpia, x 2 còpies, + marge, comparat amb l'espai lliure (`pvesm status`).
- La justificació de la selecció (per què USP1 i el Redmine, i per què ni WS1P ni el TrueNAS), del mode, de la retenció i de l'hora.

---
[← Anterior: d.2](05-d2-copies-programari.md) · [Inici](README.md) · [Següent: h.1 →](07-h1-manual-copies.md)
