[← Anterior: d.5](08-d5-isard.md) · [Inici](README.md) · [Següent: g.1 →](10-g1-comprovacio-portatil.md)

# e.1 · Comprovar l'apagada ordenada del Proxmox

> **Què has de saber:** Demostrar amb els registres que apagar Proxmox apaga ordenadament les VM i els seus serveis.

L'apartat e.1 et demana **comprovar** (no suposar) què passa amb les màquines virtuals i els seus serveis quan **apagues el node Proxmox**. La lletra E de la rúbrica diu *«utilitza el sistema de fitxers com a mitjà lògic per al registre dels processos»*: l'evidència surt dels **registres**.

### Què fa Proxmox quan l'apagues

```mermaid
sequenceDiagram
    participant N as Node Proxmox
    participant V3 as Convidat order=3
    participant V2 as Convidat order=2
    participant V1 as Convidat order=1 (TrueNAS)
    N->>V3: apagada (ACPI o agent)
    V3-->>N: aturat (abans del seu temps "down")
    N->>V2: apagada
    V2-->>N: aturat
    N->>V1: apagada (l'últim, perquè va arrencar el primer)
    V1-->>N: aturat
    Note over N: systemd atura el node i s'apaga
```

1. El servei `pve-guests` atura els convidats en **ordre invers** al d'arrencada.
2. A cada VM li envia una petició d'apagada: per **ACPI** (com prémer el botó d'engegada) o pel **QEMU Guest Agent** si està activat i instal·lat.
3. La VM fa la seva apagada normal: systemd atura els serveis (SIGTERM als processos) i s'apaga.
4. Si una VM no s'ha aturat quan passa el seu temps `down` (per defecte, 180 s), Proxmox la **força**. Això és una **apagada no ordenada** per a aquella VM.

### Preparar la prova

- Totes les VM Linux amb `qemu-guest-agent` (o, com a mínim, `acpid`), i l'agent activat a Proxmox.
- A WS1P, comprova que s'apaga per ACPI sense sessió oberta.
- Anota quins serveis tenen en marxa (taula de d.3).
- **Pacta l'hora amb el grup i el professorat**: apagar el node atura tota la feina del CPD.
- Fes una còpia o instantània (`vzdump`) abans.

### Fer la prova

Apaga el node **de manera ordenada**: interfície web → node → **Shutdown**, o al shell `shutdown -h now`. ⚠ **No** facis servir *Stop* de les VM ni el botó d'alimentació: seria un tall dur.

### Llegir els registres quan torna a engegar

Al **node** (l'arrencada anterior és `-b -1`):

```bash
journalctl -b -1 -u pve-guests --no-pager    # l'aturada de cada convidat i quan
journalctl -b -1 -n 50 --no-pager            # els últims missatges abans d'apagar-se
last -x shutdown reboot | head -5            # quan s'ha apagat i engegat
```

A cada **VM Linux**:

```bash
journalctl --list-boots | tail -3
journalctl -b -1 -n 40 --no-pager            # ha d'acabar amb "Reached target ... Power-Off" o semblant
journalctl -b -1 -u apache2 -u named --no-pager | tail
```

A la **VM Windows** (PowerShell):

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1074,6006,6008} -MaxEvents 6 |
  Format-Table TimeCreated, Id, Message -Wrap
```

| Esdeveniment | Significat |
|---|---|
| **1074** | Algú o alguna cosa ha demanat l'apagada (i qui) |
| **6006** | El registre d'esdeveniments s'ha aturat netament: **apagada ordenada** |
| **6008** | L'apagada anterior **no** va ser esperada: **apagada forçada** |

### Què has de concloure

Una taula: convidat · com s'ha aturat (ACPI o agent) · hora d'inici i fi de l'aturada · ha caldut forçar-lo? · prova (línia del registre). Si algun s'ha forçat, explica per què (sense agent, Windows amb sessió bloquejada, temps `down` curt) i com ho has corregit.

**Errors habituals.** Dir *«s'ha apagat bé»* sense cap registre. Fer la prova amb *Stop*. VM sense agent ni ACPI que Proxmox acaba forçant. VM amb HA, que segueixen les seves pròpies regles.

## Què has de lliurar

- Els serveis actius abans de la prova.
- Les línies de `journalctl -b -1 -u pve-guests` del node, comentades (ordre i temps).
- Els registres d'apagada d'almenys una VM Linux i una de Windows (1074/6006, sense 6008).
- La taula de conclusions.

---
[← Anterior: d.5](08-d5-isard.md) · [Inici](README.md) · [Següent: g.1 →](10-g1-comprovacio-portatil.md)
