[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: d.1](05-d1-serveis.md) · [Inici](README.md) · [Següent: f.1 →](07-f1-comprovar.md)

# e.2 · Recurs NFS «BackUps» de 10 GB al TrueNAS

> **Què has de saber:** Afegir un disc de 10 GB a la VM del TrueNAS, crear-hi un pool i el dataset BackUps, compartir-lo per NFS només als equips que el fan servir i deixar el servei engegat i automàtic.

**Què demana la rúbrica:** *compartició de recursos en xarxa: crea un recurs NFS (disc «BackUps» 10 GB) en un sistema TrueNAS.* L'esquema diu, per al TrueNAS: *Disc dur de 10 GB «NFS Drive» (backups)*.

El recorregut complet té cinc peces: **disc → pool → dataset → exportació NFS → servei**. Si en falta una, el recurs no existeix o desapareix en reiniciar.

```mermaid
flowchart LR
  D["Disc virtual 10 GB<br/>(Proxmox)"] --> PO["Pool backups<br/>(ZFS)"] --> DS["Dataset BackUps<br/>preset Generic"] --> SH["Exportació NFS<br/>Hosts + Maproot"] --> SV["Servei NFS<br/>Start Automatically"]
```

## 1. El disc (Proxmox)

El TrueNAS és una VM del Proxmox. Afegeix-li un **segon disc de 10 GB** (no toquis el del sistema):

- **Web:** VM del TrueNAS → *Maquinari* (Hardware) → *Afegeix → Disc dur* → bus **SCSI**, mida **10** GB → *Afegeix*.
- **Ordre** (shell del node, la VM pot estar engegada):

```bash
qm set <VMID_TRUENAS> --scsi1 local-lvm:10,serial=BACKUPS01   # crea un disc nou de 10 GB
```

El `serial` ajuda el TrueNAS a identificar el disc (sense número de sèrie, alguns avisos de la web no el reconeixen bé). Fes servir l'emmagatzematge on hi hagi espai (`local-lvm`, `local-zfs`...).

Al TrueNAS, *Storage → Disks*: ha d'aparèixer el disc nou de 10 GiB, **sense assignar**.

## 2. El pool

*Storage → Create Pool*:

| Pas | Valor | Comentari |
|---|---|---|
| Name | `backups` | Nom del pool *[FICTÍCIA]* |
| Data → Layout | **Stripe**, 1 disc | Amb un sol disc no hi ha redundància: la web avisa. És acceptable al laboratori **si ho deixes escrit** |
| Review | → **Create Pool** | Esborra el que hi hagi al disc triat: comprova que és el de 10 GB |

## 3. El dataset

*Datasets* → selecciona `backups` → **Add Dataset**: *Name* `BackUps`, *Dataset Preset* **Generic** → *Save*. El camí complet queda **`/mnt/backups/BackUps`**.

**Per què un dataset i no el pool?** Perquè el dataset té permisos, quota i instantànies propis, i al mateix pool hi pots tenir altres recursos amb altres permisos. Compartir l'arrel del pool és mala pràctica (la mateixa web ho desaconsella).

## 4. L'exportació NFS

*Shares → Unix (NFS) Shares → Add* (valors *[FICTÍCIA]*):

| Camp | Valor (exemple) | Per què |
|---|---|---|
| Path | `/mnt/backups/BackUps` | El dataset, no el pool |
| Description | `Còpies del grup X (RA3)` | |
| Hosts | `192.168.15X.100` (Proxmox) i les adreces d'US1–US4 de cada alumne a la interna | Només els equips que hi han d'escriure (b.1). Buit = tothom |
| Maproot User / Group (*Advanced Options*) | `root` / `wheel` | `vzdump` i el guió de còpies s'executen com a root i hi han d'escriure |
| Read-Only | No | |
| Security | SYS | Kerberos (KRB5P) seria l'opció segura, però exigeix integrar el TrueNAS amb un KDC |

En desar la primera exportació, la web pregunta si vols engegar el servei: **Enable Service**.

## 5. El servei

*System → Services* → **NFS**: **en marxa** i amb **Start Automatically** activat. A la configuració del servei (icona del llapis) pots veure els protocols habilitats (NFSv3 i NFSv4); deixa els valors per defecte si no tens cap motiu per canviar-los.

## Comprovar-ho des d'un client

Des d'US3 (o un altre client autoritzat):

```bash
sudo apt install -y nfs-common
showmount -e 192.168.15X.101           # llista d'exportacions (NFSv3, necessita mountd)
sudo mkdir -p /mnt/prova
sudo mount -t nfs 192.168.15X.101:/mnt/backups/BackUps /mnt/prova
findmnt /mnt/prova ; df -h /mnt/prova  # tipus nfs o nfs4, mida ≈ 9,x GiB
sudo touch /mnt/prova/prova-$(hostname) && ls -l /mnt/prova
sudo umount /mnt/prova
```

I la prova definitiva: **reinicia el TrueNAS** i torna a muntar. Si no funciona, el servei no estava en *Start Automatically*.

## Errors habituals

| Símptoma | Causa probable | Solució |
|---|---|---|
| El disc no surt a *Disks* | Afegit a una altra VM, o el TrueNAS no l'ha detectat encara | *Maquinari* de la VM correcta; reinicia el TrueNAS |
| `access denied by server` | El client no és a *Hosts*, o el camí no és exacte | Revisa *Hosts*; camí complet `/mnt/<pool>/<dataset>` |
| `Connection timed out` | Servei NFS aturat o xarxa | *System → Services*; `nc -zv <IP> 2049` |
| *Permission denied* en escriure com a root | Sense *Maproot* (root passa a `nobody`) | *Maproot User/Group* `root`/`wheel` |
| L'NFS desapareix en reiniciar | Servei sense *Start Automatically* | Activa-ho |
| S'ha compartit `/mnt/backups` | Exportació de l'arrel del pool | Edita la ruta al dataset |


---
[← Anterior: d.1](05-d1-serveis.md) · [Inici](README.md) · [Següent: f.1 →](07-f1-comprovar.md)
