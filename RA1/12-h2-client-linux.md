[← Anterior: h.1](11-h1-client-windows.md) · [Inici](README.md) · [Següent: i.1 →](13-i1-eines-comandes.md)

# h.2 · Integrar el client Linux al domini

> **Què has de saber:** Unió d'UD1, keytab i comprovacions des dels dos costats.

Quan `realm join` uneix UD1 al domini, passa el mateix que amb un Windows: es crea un **compte d'equip** a l'AD i UD1 en guarda la clau en un fitxer anomenat **keytab** (`/etc/krb5.keytab`). Amb aquesta clau, UD1 es pot autenticar davant del DC sense que ningú escrigui cap contrasenya.

L'estructura de h.2 és la mateixa que h.1, en tres parts:

1. **Unir UD1** al domini (ja ho has fet a g.2; aquí ho documentes com a integració de l'equip).
2. **Comprovar-ho des del DC**: l'objecte UD1 existeix i té registre DNS.
3. **Comprovar-ho des d'UD1**: el domini apareix configurat i SSSD hi està connectat.

```powershell
# Des del DC
Get-ADComputer UD1 -Properties OperatingSystem,DNSHostName
Resolve-DnsName ud1.grupX.xxx.yyy -Server localhost
```

```bash
# Des d'UD1
realm list
sudo sssctl domain-status grupX.xxx.yyy
sudo klist -k
```

`realm list` mostra el domini, el programari client (sssd) i qui hi pot entrar. `sssctl domain-status` diu si SSSD està en línia amb el DC. `klist -k` llista les claus del keytab.

**Errors habituals.** Presentar només les proves d'un costat; no tenir el registre DNS d'UD1 a WS1; confondre h.2 (l'equip és membre) amb g.2 (un usuari hi pot entrar).

## Què has de lliurar

- La unió d'UD1 al domini.
- La comprovació des del DC (`Get-ADComputer UD1`, DNS).
- La comprovació des d'UD1 (`realm list`, `sssctl domain-status`, `klist -k`).

---
[← Anterior: h.1](11-h1-client-windows.md) · [Inici](README.md) · [Següent: i.1 →](13-i1-eines-comandes.md)
