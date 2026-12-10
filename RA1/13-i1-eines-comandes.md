[← Anterior: h.2](12-h2-client-linux.md) · [Inici](README.md) · [Següent: j.1 →](14-j1-documentacio.md)

# i.1 · Eines gràfiques i comandes d'administració

> **Què has de saber:** dcdiag, canvi de nom i nom alternatiu del DC amb netdom, i les consoles MMC.

L'apartat i.1 té **quatre parts**, que a la rúbrica es diuen a.1, a.2, a.3 i b, i es puntua **sencer** amb 0, 1 o 3 punts: 3 si les quatre parts estan fetes, comprovades i comentades; 1 si en falta alguna o estan sense comentar; 0 si no està fet. Per a cada comanda has de posar **l'ordre, la sortida en text i un comentari breu**.

### a.1 · Estat del controlador de domini amb `dcdiag`

`dcdiag` fa una bateria de proves al DC i diu si cadascuna passa o falla. Executa'l amb el detall complet:

```bat
dcdiag /v > C:\informes\dcdiag.txt
dcdiag /test:dns
```

No l'enganxis sense llegir-lo. Comenta com a mínim aquestes proves: **Connectivity** (el DC respon pel nom i per LDAP/RPC), **Advertising** (s'anuncia com a DC, KDC, catàleg global...), **NetLogons** (permisos de xarxa correctes), **SYSVOL / FrsEvent / DFSREvent** (la carpeta de directives es comparteix i replica bé), **Services** (els serveis necessaris estan en marxa) i **DNS**. Si alguna prova falla, explica per què i si és esperable (per exemple, avisos de replicació amb un sol DC).

### a.2 · Canvi de nom del DC amb `netdom`

Canviar el nom d'un DC no és com canviar el d'un equip qualsevol, perquè el nom és a l'AD, al DNS i als SPN de Kerberos. La manera segura és en quatre passos:

```mermaid
flowchart LR
    A["/add:nou<br/>afegeix el nom nou"] --> B["/makeprimary:nou<br/>el fa principal"]
    B --> C["Reiniciar"]
    C --> D["/remove:antic<br/>esborra l'antic"]
```

```bat
netdom computername <nom_actual_FQDN> /add:<nou_FQDN>
netdom computername <nom_actual_FQDN> /makeprimary:<nou_FQDN>
shutdown /r /t 0
netdom computername <nou_FQDN> /remove:<antic_FQDN>
```

Si **ja vas canviar el nom per la interfície gràfica** abans de promoure, n'hi ha prou de documentar-ho (captura i explicació). **Fes una instantània abans de començar.**

### a.3 · Nom alternatiu del DC

Un **nom alternatiu** fa que el DC respongui també a un altre nom, per exemple `dc.grupX.xxx.yyy`. `netdom` el registra al DNS i als SPN.

```bat
netdom computername ws1.grupX.xxx.yyy /add:dc.grupX.xxx.yyy
netdom computername ws1.grupX.xxx.yyy /enumerate
netdom computername ws1.grupX.xxx.yyy /verify
nslookup dc.grupX.xxx.yyy        (des de WC1)
```

Fes les tres comprovacions (`/enumerate`, `/verify` i `nslookup`): demostren que el nom funciona de debò.

### b · Taula de consoles d'administració

Fes una taula amb **totes les consoles que has fet servir** a la RA1, amb el títol de la finestra, la **ruta absoluta** del fitxer i un resum de la utilitat. Comprova cada ruta amb `where`:

```bat
where dsa.msc gpmc.msc dnsmgmt.msc dhcpmgmt.msc dssite.msc domain.msc adsiedit.msc
```

| Títol de la finestra | Ruta absoluta | Utilitat |
|---|---|---|
| Usuaris i equips de l'Active Directory | `C:\Windows\System32\dsa.msc` | Usuaris, grups, equips i UO |
| Administració de directives de grup | `C:\Windows\System32\gpmc.msc` | Crear, vincular i comprovar GPO |
| DNS | `C:\Windows\System32\dnsmgmt.msc` | Zones, registres i reenviadors |
| ... | ... | ... |

*(Les rutes de la taula són un exemple: escriu les que et doni `where` al teu servidor.)*

## Què has de lliurar

- **a.1**: la sortida de `dcdiag /v` (a l'annex) i el comentari de les proves principals al cos.
- **a.2**: el canvi de nom amb `netdom` (les quatre ordres i la comprovació) o el canvi per GUI documentat.
- **a.3**: l'àlies afegit i les sortides de `/enumerate`, `/verify` i `nslookup`.
- **b**: la taula de consoles completa, amb les rutes comprovades.

---
[← Anterior: h.2](12-h2-client-linux.md) · [Inici](README.md) · [Següent: j.1 →](14-j1-documentacio.md)
