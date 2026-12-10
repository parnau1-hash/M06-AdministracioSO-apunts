[← Anterior: f.3](12-f3-sessions-simultanies.md) · [Inici](README.md) · [Següent: g.1 →](14-g1-proves-heterogenies.md)

# f.4 · Un administrador del domini per membre i sessions simultànies (MSTSC i Remmina)

> **Què has de saber:** Crear un usuari de domini per membre a Administradors del domini i documentar l'inici i el manteniment de dues sessions simultànies, des de Windows i des de Linux.

**Què demana la rúbrica:** *crea un usuari per membre de l'equip i l'afegeix al grup d'Administradors del Domini. Documenta l'inici i manteniment de dues o més sessions simultànies de diferents usuaris (via MSTSC o Remmina) al controlador de domini.*

## Per què un compte per membre

Encara que tots siguin administradors, cadascú ha de tenir **el seu compte**: el registre de seguretat diu **qui** ha fet cada canvi, cadascú pot canviar la seva contrasenya i, si algú marxa del grup, es desactiva el seu compte sense tocar els altres. El compte `Administrador` queda per a emergències.

## Crear els usuaris i afegir-los al grup

Els usuaris nominals ja els has creat a la RA1 (b.1). Si no, a WS1 o a WC1 amb RSAT:

```powershell
New-ADUser -Name "Anna Puig" -SamAccountName apuig -UserPrincipalName apuig@grupX.xxx.yyy `
  -AccountPassword (Read-Host -AsSecureString "Contrasenya") -Enabled $true
$admins = Get-ADGroup -Identity "$((Get-ADDomain).DomainSID)-512"      # Administradors del domini, en qualsevol idioma
Add-ADGroupMember -Identity $admins -Members apuig, bsoler
Get-ADGroupMember -Identity $admins | Select-Object SamAccountName
```

El grup *Administradors del domini* té el **RID 512**: buscar-lo pel SID (`<SID del domini>-512`) evita problemes amb el nom, que canvia segons l'idioma (*Domain Admins*, *Admins. del dominio*).

**Gràfic:** `dsa.msc` → *Users* → *Administradors del domini* → *Membres* → *Afegeix*.

## Les dues sessions: una des de Windows i una des de Linux

**Des de WC1 (MSTSC):** `mstsc /v:ws1.grupX.xxx.yyy` → *Més opcions* → usuari `GRUPX\apuig`.

**Des d'UD1 (Remmina):**

```bash
sudo apt install -y remmina remmina-plugin-rdp        # si no hi és
remmina -c rdp://bsoler@ws1.grupX.xxx.yyy
```

O amb la interfície: *Remmina → +* → Protocol **RDP**, Servidor `ws1.grupX.xxx.yyy`, Usuari `bsoler`, Domini `GRUPX`, *Avançat → Seguretat: NLA* → **Connecta**. Accepta el certificat la primera vegada (comprova'n l'empremta).

## Documentar l'inici i el manteniment

«Manteniment» vol dir que les dues sessions **continuen actives a la vegada** una estona i fent feina. Proposta de documentació:

1. Captura de cada client en el moment de connectar (hora visible).
2. A WS1, `qwinsta` amb les dues sessions `Active`.
3. Una acció a cada sessió (per exemple, cadascú obre `dsa.msc` i fa una consulta).
4. Uns minuts després, `qwinsta` una altra vegada: continuen les dues.
5. Al Visor d'esdeveniments, els dos esdeveniments **4624** de tipus **10** (inici remot) amb els dos noms d'usuari.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 50 |
  Where-Object { $_.Properties[8].Value -eq 10 } |
  Select-Object TimeCreated, @{n='Usuari';e={$_.Properties[5].Value}}, @{n='Origen';e={$_.Properties[18].Value}}
```

Aquesta ordre mostra l'hora, l'usuari i l'**adreça d'origen** de cada inici remot: així demostres des de quin equip ve cada sessió.

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| Remmina no connecta | Falta el connector RDP o format d'usuari incorrecte | `remmina-plugin-rdp`; usuari + domini separats o `GRUPX\usuari` |
| *La connexió ha estat denegada perquè el compte no està autoritzat* | L'usuari no és a Administradors del domini | `Get-ADGroupMember` |
| La segona sessió expulsa la primera | Mateix compte | Comptes diferents |

## Què has de lliurar

- `Get-ADGroupMember` del grup Administradors del domini amb **un usuari per membre**.
- Captures de les dues connexions (MSTSC des de WC1 i Remmina des d'UD1) amb l'hora.
- `qwinsta` al principi i uns minuts després, amb les dues sessions actives, i els esdeveniments 4624 (tipus 10) amb l'usuari i l'origen.

---
[← Anterior: f.3](12-f3-sessions-simultanies.md) · [Inici](README.md) · [Següent: g.1 →](14-g1-proves-heterogenies.md)
