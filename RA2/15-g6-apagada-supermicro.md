[← Anterior: g.5](14-g5-comprovacio-isard.md) · [Inici](README.md) · [Següent: i.1 →](16-i1-documentar-vagrant.md)

# g.6 · Comprovar l'apagada del servidor Supermicro

> **Què has de saber:** Demostrar per IPMI que el servidor físic s'apaga quan s'apaga Proxmox.

L'e.1 comprova que les **VM** s'aturen ordenadament. El g.6 comprova el pas següent: que, en acabar, **el servidor físic Supermicro s'apaga** de veritat (l'alimentació queda tallada), com a conseqüència de l'apagada de Proxmox.

### IPMI: veure el servidor sense ser-hi davant

El Supermicro té un controlador **BMC** amb **IPMI**: una petita placa amb xarxa pròpia que funciona encara que el servidor estigui apagat. Permet consultar l'estat de l'alimentació, el registre d'esdeveniments del maquinari (**SEL**) i obrir una consola remota. La IP de l'IPMI es va configurar en preparar el servidor (Extra.3).

Des d'un altre equip de la xarxa de gestió, amb `ipmitool`:

```bash
sudo apt-get install -y ipmitool
export IPMI_PASSWORD='<contrasenya_ipmi>'       # -E llegeix la contrasenya d'aquesta variable
ipmitool -I lanplus -H <IP_IPMI> -U <usuari> -E chassis power status
ipmitool -I lanplus -H <IP_IPMI> -U <usuari> -E sel elist | tail -5
```

També ho pots veure a la **interfície web de l'IPMI** (`https://<IP_IPMI>`): estat de l'alimentació i *Event Log*.

### La prova

1. **Abans**: `chassis power status` → *Chassis Power is on*.
2. Apaga Proxmox ordenadament (és la mateixa apagada de l'e.1: podeu fer les dues proves alhora).
3. Ves repetint `chassis power status` cada pocs segons i anota l'hora en què canvia a **Chassis Power is off**.
4. Mira el **SEL**: hi pot haver un esdeveniment d'apagada (depèn del model).
5. Per tornar-lo a engegar: `chassis power on` o el botó de la web de l'IPMI.

⚠ **No facis servir `chassis power off`** per a la prova: és un tall d'alimentació dur, com desendollar el servidor. El que es vol demostrar és precisament que no cal.

### Si no s'apaga

- Proxmox s'atura però el servidor queda engegat: el sistema no arriba a fer el *power-off* per ACPI; revisa la BIOS.
- El servidor s'apaga i es torna a engegar sol: revisa la política de *restauració d'alimentació* de la BIOS i del BMC.

**Errors habituals.** Una sola foto del servidor apagat, sense hores. Apagar amb el BMC. Deixar l'IPMI accessible des de la xarxa de l'aula amb la contrasenya per defecte.

## Què has de lliurar

- La seqüència amb hores: `power status` abans, ordre d'apagada a Proxmox, `power status` després.
- L'extracte del SEL o la captura del registre d'esdeveniments de l'IPMI.
- Una frase que relacioni aquesta prova amb l'e.1 (ordre: serveis → VM → node → maquinari).

---
[← Anterior: g.5](14-g5-comprovacio-isard.md) · [Inici](README.md) · [Següent: i.1 →](16-i1-documentar-vagrant.md)
