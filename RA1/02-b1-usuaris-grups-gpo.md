[← Anterior: a.1](01-a1-objectes.md) · [Inici](README.md) · [Següent: c.1 →](03-c1-instal-lacio.md)

# b.1 · Crear usuaris, grups, UO i GPO

> **Què has de saber:** Esquema, UO, tipus de grups, AGDLP i GPO.

L'**esquema** és el conjunt de regles que diu quins tipus d'objecte (classes, com `user`, `group`, `computer` o `organizationalUnit`) i quins atributs (`sAMAccountName`, `userPrincipalName`, `mail`, `memberOf`...) pot tenir el directori. És únic per a tot el bosc. Al PR1 **no has d'ampliar l'esquema**: has de crear objectes que el fan servir.

Abans de crear res, **dissenya**. Decideix quines UO tindràs (per exemple, Equips, Alumnes, Professorat, Grups) i quina nomenclatura faràs servir per als usuaris i els grups. Una **UO** serveix per organitzar objectes, per delegar-ne l'administració i per vincular-hi GPO. Un **grup** serveix per donar permisos. No són el mateix: un usuari està dins d'una sola UO, però pot ser membre de molts grups.

Els grups tenen un **àmbit**: *global* (agrupa usuaris del mateix domini), *domain local* (s'usa per donar permisos sobre un recurs) i *universal* (per a boscos amb diversos dominis). La bona pràctica és el model **AGDLP**:

```mermaid
flowchart LR
    A["Comptes<br/>(usuaris)"] --> G["Grups Globals<br/>GG_Alumnes"]
    G --> DL["Grups Domain Local<br/>DL_Software_Lectura"]
    DL --> P["Permisos<br/>sobre el recurs"]
```

Els permisos es donen sempre a un grup *domain local*, mai a un usuari directament. Així, quan arriba una persona nova, només l'has d'afegir al seu grup global.

Una **GPO** (objecte de directiva de grup) és un conjunt de paràmetres que s'aplica als usuaris o equips d'un lloc, d'un domini o d'una UO. Es gestionen amb la consola `gpmc.msc`. L'ordre d'aplicació és local, lloc, domini i UO, i la directiva més propera a l'objecte guanya.

Exemple de creació amb PowerShell (substitueix els noms):

```powershell
New-ADOrganizationalUnit -Name "Alumnes" -Path "DC=grupX,DC=xxx,DC=yyy"
New-ADGroup -Name "GG_Alumnes" -GroupScope Global -GroupCategory Security `
  -Path "OU=Grups,DC=grupX,DC=xxx,DC=yyy"
New-ADUser -Name "Nom Cognom" -SamAccountName ncognom `
  -UserPrincipalName ncognom@grupX.xxx.yyy -Path "OU=Alumnes,DC=grupX,DC=xxx,DC=yyy" `
  -AccountPassword (Read-Host -AsSecureString "Contrasenya") -Enabled $true
Add-ADGroupMember -Identity GG_Alumnes -Members ncognom
New-GPO -Name "GPO_Alumnes" | New-GPLink -Target "OU=Alumnes,DC=grupX,DC=xxx,DC=yyy"
```

`Read-Host -AsSecureString` fa que la contrasenya no quedi escrita enlloc.

**Mínims provisionals** *[PENDENT DE CONFIRMAR]*: UO documentades, un usuari com a mínim per a cada membre del grup, dos grups seguint AGDLP i una GPO vinculada que faci alguna cosa comprovable.

**Errors habituals.** Deixar tots els usuaris al contenidor *Users*; crear la GPO però no vincular-la; no explicar per què has fet cada UO o grup.

## Què has de lliurar

- El disseny d'UO i la nomenclatura, justificats.
- La creació d'usuaris, grups i GPO (comandes o captures) i la comprovació (`Get-ADGroupMember`, `gpresult /r`).
- L'esquema AGDLP aplicat al teu cas.

---
[← Anterior: a.1](01-a1-objectes.md) · [Inici](README.md) · [Següent: c.1 →](03-c1-instal-lacio.md)
