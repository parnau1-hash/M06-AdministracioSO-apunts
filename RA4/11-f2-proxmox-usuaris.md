[← Anterior: f.1](10-f1-comptes-acces.md) · [Inici](README.md) · [Següent: f.3 →](12-f3-sessions-simultanies.md)

# f.2 · Usuaris i grups de Proxmox

> **Què has de saber:** Crear al Proxmox del grup un usuari per persona i un grup d'administradors (amb l'usuari profe) i donar-li el rol Administrator amb una ACL.

**Què demana la rúbrica:** *crea els comptes d'usuari i grups demanats a Proxmox.* L'esquema del PR1 demana, per a cada Proxmox: **un usuari per cada persona** i **un grup amb permisos d'administrador amb l'usuari `profe`/`profe`**.

## Com funcionen els permisos a Proxmox

| Peça | Què és | Exemple |
|---|---|---|
| **Realm** | D'on surt l'usuari | `pam` (usuaris Linux del node, com `root@pam`) · `pve` (usuaris propis de Proxmox, amb contrasenya a Proxmox) |
| **Usuari** | `nom@realm` | `apuig@pve`, `profe@pve` |
| **Grup** | Conjunt d'usuaris | `admins` |
| **Rol** | Conjunt de privilegis | `Administrator` (tot), `PVEAdmin`, `PVEVMUser`... |
| **ACL (permís)** | Qui (usuari o grup) + rol + camí | grup `admins` · `Administrator` · `/` (tot el node) |

Fes servir el realm **`pve`**: els usuaris no necessiten compte al Linux del node i no poden entrar per SSH. I dona el permís **al grup**, no a cada usuari: quan entra un company nou, només l'afegeixes al grup.

## Amb la interfície web

1. *Centre de dades → Permisos → **Grups** → Crea*: nom `admins`, comentari *Administradors del grup X*.
2. *Centre de dades → Permisos → **Usuaris** → Afegeix*: nom `apuig`, realm **Proxmox VE authentication server**, grup `admins`, contrasenya. Repeteix-ho per a cada membre i per a **`profe`** (contrasenya `profe`).
3. *Centre de dades → **Permisos** → Afegeix → **Permís de grup***: camí `/`, grup `admins`, rol **Administrator**, *Propaga* marcat.

## Amb ordres (shell del node)

```bash
pveum group add admins --comment "Administradors del grup X"
pveum user add apuig@pve --groups admins --comment "Anna Puig" --password
pveum user add profe@pve --groups admins --comment "Professorat" --password     # escriu: profe
pveum acl modify / --groups admins --roles Administrator
pveum user list
pveum group list
pveum acl list
```

`--password` sense valor demana la contrasenya pel teclat (no queda a l'historial). La documentació també mostra la forma curta (`-group`, `-role`).

## Comprovar-ho

- Tanca la sessió i entra amb **cada usuari** (realm *Proxmox VE authentication server*): ha de veure tot el node.
- `pveum user permissions apuig@pve --path /` mostra els privilegis efectius.

## Seguretat

- `profe/profe` és una contrasenya feble que demana l'esquema per a la correcció: no la facis servir per a res més i no la posis enlloc més.
- `root@pam` queda només per a emergències. Recomanació: **2FA** (TOTP) als usuaris del grup (*Centre de dades → Permisos → Dos factors*).

## Què has de lliurar

- Captures de *Permisos → Usuaris*, *Grups* i *Permisos* (ACL del grup `admins` a `/` amb `Administrator`).
- La sortida de `pveum user list`, `pveum group list` i `pveum acl list`.
- Una captura d'inici de sessió amb un usuari del grup (i amb `profe`).

---
[← Anterior: f.1](10-f1-comptes-acces.md) · [Inici](README.md) · [Següent: f.3 →](12-f3-sessions-simultanies.md)
