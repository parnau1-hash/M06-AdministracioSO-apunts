[← Anterior: a.1](02-a1-inventari.md) · [Inici](README.md) · [Següent: a.3 →](04-a3-claus-ansible.md)

# a.2 · Túnel SSH: la web de Proxmox com si fos 127.0.0.1:4444

> **Què has de saber:** Redirigir un port remot a un port local amb ssh -L, entendre els tres extrems del túnel i demostrar-ho al navegador.

**Què demana la rúbrica:** *connexió d'accés remot pel port 22 o un altre port redirigint un port remot a un port local (túnel). Per exemple: mostrar el port 8006 de Proxmox com si fos el port 4444 de l'ordinador personal (127.0.0.1:4444).*

## Per què serveix un túnel

El teu portàtil (o WC1) no sempre arriba directament a un servei: el Proxmox és a la xarxa interna del CPD, o el servei només escolta a `127.0.0.1`, o no vols obrir-ne el port. Si tens accés **SSH** a una màquina que **sí** hi arriba, pots fer passar la connexió **dins del túnel SSH xifrat**.

```mermaid
flowchart LR
  N["Navegador del portàtil<br/>https://127.0.0.1:4444"] -- "1 · entrada<br/>127.0.0.1:4444" --> C["Client ssh<br/>(portàtil / WC1)"]
  C == "2 · túnel SSH xifrat (port 22)" ==> S["Servidor SSH<br/>US1 (br0 a la interna)"]
  S -- "3 · sortida<br/>connexió normal" --> P["Proxmox<br/>192.168.15X.1xx:8006"]
```

Els tres extrems que has de saber explicar:

1. **Entrada:** el port local que obre el client (`4444` a `127.0.0.1`).
2. **Pont:** el servidor SSH on et connectes (US1). La connexió fins aquí va xifrada.
3. **Sortida:** la màquina i el port de destí (`IP_PROXMOX:8006`). **És el pont qui fa aquesta connexió**, i per això el destí s'escriu tal com el veu el pont.

## L'ordre

Des del portàtil o WC1 (Linux, macOS o PowerShell de Windows, tots porten `ssh`):

```bash
ssh -N -L 4444:192.168.15X.100:8006 apuig@192.168.6X.11
#   -N   només el túnel, sense terminal
#   -L   4444 (entrada local) : 192.168.15X.100 (destí, vist des d'US1) : 8006 (port de destí)
#   apuig@192.168.6X.11  el pont (US1) amb el teu usuari i la teva clau (a.3)
```

Deixa aquesta finestra oberta i obre el navegador a **`https://127.0.0.1:4444`**: veuràs la pantalla d'inici de Proxmox (amb l'avís del certificat autosignat, normal al laboratori).

Des del portàtil amfitrió també ho pots fer amb Vagrant, que ja sap la clau:

```bash
vagrant ssh us1 -- -N -L 4444:192.168.15X.100:8006
```

**Alternativa directa al node.** Si arribes per SSH al Proxmox (p. ex. des d'una màquina de la interna), el pont pot ser el mateix node i el destí, ell mateix:

```bash
ssh -N -L 4444:127.0.0.1:8006 apuig@192.168.15X.100
```

**Amb PuTTY (Windows, gràfic).** *Connection → SSH → Tunnels*: *Source port* `4444`, *Destination* `192.168.15X.100:8006`, *Local* → **Add**; després *Session* → host `192.168.6X.11` → **Open**.

**Sense CPD (per practicar a casa).** El mateix amb un servei de les teves VM: `ssh -N -L 8080:192.168.6X.12:80 apuig@192.168.6X.11` i `http://127.0.0.1:8080` mostra l'NGINX d'US2.

## Com demostrar-ho

```bash
ss -tlnp | grep 4444                              # Linux: el túnel escolta al client
netstat -ano | findstr 4444                       # Windows: el mateix
```

A la memòria: l'ordre, la sortida de `ss`/`netstat`, una captura del navegador amb `127.0.0.1:4444` a la barra d'adreces i la web de Proxmox, i el dibuix del túnel amb els tres extrems.

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| `bind [127.0.0.1]:4444: Address already in use` | El port local ja és ocupat (un altre túnel obert) | Tanca l'altre túnel o tria un altre port local |
| El navegador no carrega res | El pont no arriba al destí | Des d'US1: `curl -k https://192.168.15X.100:8006` |
| `channel 2: open failed: administratively prohibited` | El servidor SSH no permet túnels | `AllowTcpForwarding yes` (és el valor per defecte; algú l'ha canviat) |
| La web diu *connection refused* | Has posat `http://` en lloc de `https://` | Proxmox només serveix HTTPS al 8006 |

## Què has de lliurar

- L'ordre del túnel explicada (entrada, pont, sortida).
- La prova: `ss -tlnp` (o `netstat`) amb el port 4444 escoltant i una captura del navegador a `https://127.0.0.1:4444` amb la web de Proxmox.
- Un dibuix del túnel.

---
[← Anterior: a.1](02-a1-inventari.md) · [Inici](README.md) · [Següent: a.3 →](04-a3-claus-ansible.md)
