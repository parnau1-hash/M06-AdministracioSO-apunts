[← Anterior: d.1](07-d1-serveis-acces.md) · [Inici](README.md) · [Següent: e.1 →](09-e1-gestio-serveis.md)

# d.2 · RSAT a Windows 11: administrar WS1 des de WC1

> **Què has de saber:** Instal·lar a WC1 les eines RSAT necessàries amb PowerShell, connectar-les a WS1 i demostrar que el que canvies des de WC1 passa al servidor.

**Què demana la rúbrica:** *instal·la RSAT en Windows 11. Comprova el funcionament.* L'esquema del PR1 diu, per a WC1: *RSAT Tools (rsat powershell)*.

**RSAT** (*Remote Server Administration Tools*) són les consoles d'administració de Windows Server (Usuaris i equips de l'AD, DNS, Directiva de grup, DHCP...) instal·lades al **client**. Així administres el DC sense obrir-hi sessió: és el que es fa a les empreses (i és més segur que entrar per RDP al DC per a cada canvi).

## Abans de començar

- WC1 ha d'estar **al domini** (RA1) i has d'iniciar sessió amb un **compte de domini** amb permisos (p. ex. `GRUPX\apuig`, administrador del domini).
- WC1 ha de fer servir **WS1 com a DNS** i tenir accés a Internet (les RSAT es descarreguen de Windows Update).
- A Windows 11, les RSAT són **característiques opcionals**: no es baixen d'un instal·lador a part.

## Instal·lar-les amb PowerShell (com diu l'esquema)

PowerShell **com a administrador** a WC1:

```powershell
Get-WindowsCapability -Online -Name "Rsat*" | Select-Object Name, State      # la llista i l'estat
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "Rsat.Dns.Tools~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "Rsat.DHCP.Tools~~~~0.0.1.0"                # si el WS1 té DHCP
Add-WindowsCapability -Online -Name "Rsat.ServerManager.Tools~~~~0.0.1.0"      # Server Manager
Get-WindowsCapability -Online -Name "Rsat*" | Where-Object State -eq Installed | Select-Object Name
```

**Alternativa gràfica:** *Configuració → Sistema → Característiques opcionals → Visualitza les característiques* → escriu **RSAT** → marca les que calguin → *Següent* → *Instal·la*.

Copia els noms exactes de la primera ordre: poden variar lleugerament entre versions de Windows.

## Comprovar que funciona (la part que puntua)

Una consola instal·lada no demostra res: has de **fer una acció a WS1 des de WC1** i veure-la al servidor.

```powershell
dsa.msc        # Usuaris i equips de l'AD: crea un usuari de prova "prova.rsat"
dnsmgmt.msc    # DNS: connecta't a ws1.grupX.xxx.yyy i crea un registre A de prova
gpmc.msc       # Administració de directives de grup: obre el bosc i les GPO de la RA1
```

I les ordres del mòdul d'AD, que també venen amb RSAT:

```powershell
Get-ADDomain | Select-Object DNSRoot, PDCEmulator
Get-ADUser -Identity prova.rsat
Get-DnsServerResourceRecord -ComputerName ws1 -ZoneName grupX.xxx.yyy -Name prova
```

Després, **a WS1** (o des d'UD1 amb `ldapsearch -Y GSSAPI`), comprova que l'usuari i el registre hi són. Esborra'ls en acabar.

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| `Add-WindowsCapability` falla (0x800f0954) | WC1 no arriba a Windows Update (o una política el desvia a WSUS) | Comprova Internet; executa PowerShell com a administrador |
| La consola diu que no troba el domini | WC1 no fa servir WS1 com a DNS, o has entrat amb un compte local | `ipconfig /all`; tanca la sessió i entra amb `GRUPX\usuari` |
| *Accés denegat* en crear l'usuari | El compte no té permisos al domini | Fes servir un administrador del domini (f.4) |

## Què has de lliurar

- La llista de capacitats RSAT instal·lades (`Get-WindowsCapability ... Installed`).
- Captures de les consoles a WC1 **connectades a WS1** (el nom del servidor ha de sortir a la captura).
- Una acció feta des de WC1 i comprovada a WS1 (p. ex. l'usuari de prova creat a `dsa.msc` i vist amb `Get-ADUser` o a WS1).

---
[← Anterior: d.1](07-d1-serveis-acces.md) · [Inici](README.md) · [Següent: e.1 →](09-e1-gestio-serveis.md)
