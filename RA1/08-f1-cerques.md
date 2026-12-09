[← Anterior: e.3](07-e3-sessions-remotes.md) · [Inici](README.md) · [Següent: g.1 →](09-g1-sessio-windows.md)

# f.1 · Fer cerques al directori

> **Què has de saber:** Filtres de cerca, SID ben coneguts, consultes LDAP.

Un directori serveix sobretot per **buscar**. A f.1 has de fer tres cerques concretes i explicar el filtre que has fet servir:

1. Els **usuaris del grup Administradors del domini** (*Domain Admins*).
2. Els **grups d'usuaris que has creat per a l'empresa**.
3. Els **equips membres del domini**.

Pots fer-les amb la consola gràfica (`dsa.msc` → *Cerca* o *Consultes desades*) o amb PowerShell. El més important és que entenguis el filtre.

El grup Administradors del domini té un nom diferent segons l'idioma del sistema, però el seu **SID** sempre acaba en **-512**. Si busques pel SID, la cerca funciona en qualsevol idioma.

```powershell
# i) Administradors del domini (SID acabat en -512)
Get-ADGroupMember -Identity ((Get-ADDomain).DomainSID.Value + "-512") | Select Name,SamAccountName
# ii) Grups creats per a l'empresa (a la UO de grups)
Get-ADGroup -Filter * -SearchBase "OU=Grups,DC=grupX,DC=xxx,DC=yyy" | Select Name,GroupScope
# iii) Equips membres del domini
Get-ADComputer -Filter * -Properties OperatingSystem | Select Name,DNSHostName,OperatingSystem
```

Des d'un Linux també pots consultar el directori amb LDAP. Fixa't que el filtre es diu `(objectClass=computer)`, la mateixa idea que a PowerShell. Un DC nou de Windows Server 2025 **exigeix LDAP signat** i rebutja les autenticacions simples (`-D ... -W`) pel port 389 sense xifrar. Per això, des d'UD1 (ja unit al domini), autentica't amb Kerberos:

```bash
sudo apt install -y ldap-utils libsasl2-modules-gssapi-mit
kinit usuari@GRUPX.XXX.YYY
ldapsearch -LLL -Y GSSAPI -H ldap://ws1.grupX.xxx.yyy \
  -b "DC=grupX,DC=xxx,DC=yyy" "(objectClass=computer)" cn
```

**Errors habituals.** Buscar el grup per un nom en un idioma que no és el del servidor; limitar la cerca d'equips a una UO i deixar-ne fora; no explicar el filtre.

## Què has de lliurar

- Les tres cerques, cadascuna amb el filtre, la comanda o la configuració gràfica i el resultat.
- Una frase per a cada cerca que expliqui com funciona el filtre.

---
[← Anterior: e.3](07-e3-sessions-remotes.md) · [Inici](README.md) · [Següent: g.1 →](09-g1-sessio-windows.md)
