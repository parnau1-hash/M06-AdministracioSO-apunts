[← Anterior: e.1](06-e1-dns.md) · [Inici](README.md) · [Següent: f.1 →](08-f1-cerques.md)

# e.3 · Dues sessions remotes simultànies al DC

> **Què has de saber:** Escriptori remot (RDP), NLA, drets d'inici de sessió i límit de connexions.

L'**Escriptori remot** (RDP, port TCP/UDP **3389**) permet obrir una sessió gràfica a WS1 des d'un altre equip amb el client `mstsc` (a Windows) o Remmina (a Linux). Amb **NLA** (*Network Level Authentication*) l'usuari s'ha d'autenticar abans que el servidor creï la sessió, cosa que protegeix el servidor.

Un Windows Server sense el rol de *Remote Desktop Session Host* permet **dues connexions simultànies d'administració**. Per tenir-ne més caldria el rol RDS amb llicències, i el PR1 només en demana dues. Has de **documentar com a mínim dues sessions remotes simultànies de comptes diferents**.

Per entrar per RDP a un controlador de domini, el compte ha de tenir el dret *Permetre l'inici de sessió a través de Serveis d'Escriptori remot*. Els administradors del domini ja el tenen; per a altres usuaris cal afegir-los al grup corresponent i comprovar la directiva.

```mermaid
flowchart LR
    WC1["WC1 · mstsc<br/>GRUPX\usuari1"] -- "RDP 3389" --> WS1["WS1<br/>2 sessions actives"]
    UD1["UD1 · Remmina<br/>GRUPX\usuari2"] -- "RDP 3389" --> WS1
```

```powershell
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"   # el nom del grup canvia segons l'idioma
mstsc /v:ws1.grupX.xxx.yyy
qwinsta          # a WS1: llista les sessions
```

Aquest apartat coincideix amb part de la RA4: **l'evidència compta una sola vegada** i la pots fer servir a totes dues RA.

**Errors habituals.** Fer les dues connexions amb el mateix compte (la segona expulsa la primera); fer-les en moments diferents; no mostrar `qwinsta` amb les dues sessions alhora.

## Què has de lliurar

- Com has activat RDP i quins comptes hi poden entrar.
- Una captura de `qwinsta` (o del Gestor de tasques → Usuaris) amb **dues sessions simultànies de comptes diferents**, i de quins equips venen.
- Una frase sobre el límit de dues connexions i què caldria per tenir-ne més.

---
[← Anterior: e.1](06-e1-dns.md) · [Inici](README.md) · [Següent: f.1 →](08-f1-cerques.md)
