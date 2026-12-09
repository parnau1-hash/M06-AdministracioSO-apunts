[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: b.1 →](02-b1-usuaris-grups-gpo.md)

# a.1 · Identificar els objectes de l'Active Directory

> **Què has de saber:** Què és un servei de directori, LDAP, DN, i quins objectes té el teu domini.

Un **servei de directori** és una base de dades jeràrquica, pensada per ser llegida molt sovint i escrita poc, que guarda informació sobre els usuaris, els equips i els recursos d'una xarxa i permet autenticar-los des d'un únic punt. A diferència d'una base de dades relacional, no té taules sinó un arbre d'entrades anomenat **DIT** (*Directory Information Tree*).

L'accés al directori es fa amb el protocol **LDAP**, que funciona sobre TCP/IP pel port **389** (en clar o amb StartTLS) i pel **636** quan va xifrat amb TLS (LDAPS). Cada objecte té un nom únic, el **DN** (*Distinguished Name*), que es llegeix de la fulla cap a l'arrel. Per exemple, `CN=Joan Puig,OU=Alumnes,DC=grupX,DC=xxx,DC=yyy` vol dir: l'usuari Joan Puig, dins de la unitat organitzativa Alumnes, dins del domini grupX.xxx.yyy. El primer component (`CN=Joan Puig`) és l'**RDN**.

**Active Directory** és la implementació de Microsoft. A l'apartat a.1 has de demostrar que saps identificar els objectes que hi ha al teu domini i per a què serveix cadascun.

```mermaid
flowchart TD
    D["DC=grupX,DC=xxx,DC=yyy<br/>(domini)"]
    D --> DC["OU=Domain Controllers<br/>WS1"]
    D --> E["OU=Equips<br/>WC1 · UD1"]
    D --> A["OU=Alumnes<br/>usuaris"]
    D --> G["OU=Grups<br/>GG_* · DL_*"]
    E -.-> GPO1["GPO_Software"]
    A -.-> GPO2["GPO_Alumnes"]
```

Els objectes que no poden faltar al teu inventari són:

- **El controlador de domini** (WS1), que guarda la base de dades `NTDS.dit` i la carpeta `SYSVOL` amb les directives.
- **Els equips client** (WC1 i UD1), que apareixen com a objectes *computer* un cop units.
- **Els usuaris** de l'empresa, un per membre del grup com a mínim.
- **Els grups**, que serveixen per donar permisos.
- **Les unitats organitzatives** (UO), que serveixen per organitzar i per vincular-hi GPO.
- **Les GPO**, les directives que s'apliquen als usuaris o equips d'una UO.

Per fer l'inventari, recorre l'arbre amb la consola *Usuaris i equips de l'Active Directory* (`dsa.msc`) i confirma-ho amb PowerShell. Comandes útils:

```powershell
Get-ADDomain | Format-List Name,DNSRoot,NetBIOSName,DomainMode
Get-ADOrganizationalUnit -Filter * | Select DistinguishedName
Get-ADUser -Filter * | Select Name,SamAccountName
Get-ADGroup -Filter * | Select Name,GroupScope
Get-ADComputer -Filter * -Properties OperatingSystem | Select Name,OperatingSystem
Get-GPO -All | Select DisplayName,GpoStatus
```

**Errors habituals.** Copiar una taula d'objectes d'un altre lloc que no coincideix amb el teu AD; oblidar els equips perquè la cerca es limita a una UO; no dir per a què serveix cada objecte.

## Què has de lliurar

- Una taula d'inventari amb les columnes Objecte · Tipus · Ubicació (UO) · Funció · Com es comprova.
- La sortida de les comandes `Get-AD*` que confirma la taula.
- Un diagrama de l'arbre del domini (pot ser el mateix de j.1).

---
[← Anterior: Context](00-infraestructura.md) · [Inici](README.md) · [Següent: b.1 →](02-b1-usuaris-grups-gpo.md)
