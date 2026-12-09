[← Anterior: g.2](10-g2-sessio-linux.md) · [Inici](README.md) · [Següent: h.2 →](12-h2-client-linux.md)

# h.1 · Integrar el client Windows al domini

> **Què has de saber:** Unir WC1, compte d'equip i canal segur.

**Unir** un equip al domini vol dir crear-hi un **compte d'equip** (un objecte *computer*) amb una contrasenya pròpia que l'equip i el DC comparteixen. Amb aquesta contrasenya es manté un **canal segur** entre l'equip i el DC. Si la contrasenya es desincronitza (per exemple, perquè tornes WC1 a una instantània antiga), apareix l'error *"La relació de confiança entre aquesta estació de treball i el domini principal ha fallat"*.

Per unir WC1 cal que tingui **WS1 com a DNS**, connectivitat per la Host-Only i un compte amb dret a unir equips.

A h.1 se t'avalua en tres parts:

1. **Unir WC1** al domini.
2. **Comprovar-ho des del DC**: l'objecte WC1 existeix a l'AD i té registre DNS.
3. **Comprovar-ho des del client**: WC1 sap que és del domini i el canal segur funciona.

```powershell
# A WC1, abans d'unir
Resolve-DnsName grupX.xxx.yyy
Test-NetConnection <IP_WS1> -Port 389
Add-Computer -DomainName grupX.xxx.yyy -Credential GRUPX\Administrador -Restart

# Des del DC
Get-ADComputer WC1 -Properties OperatingSystem,LastLogonDate
Resolve-DnsName wc1.grupX.xxx.yyy -Server localhost

# Des del client
Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
```

Recorda també instal·lar les **RSAT** a WC1 (les eines per administrar l'AD des del client).

**Errors habituals.** El DNS de WC1 no és WS1; WC1 només té la NAT activa; tornar WC1 a un snapshot antic i trencar el canal segur.

## Què has de lliurar

- La unió de WC1 al domini.
- La comprovació des del DC (`Get-ADComputer`, DNS).
- La comprovació des de WC1 (`PartOfDomain`, `Test-ComputerSecureChannel`).

---
[← Anterior: g.2](10-g2-sessio-linux.md) · [Inici](README.md) · [Següent: h.2 →](12-h2-client-linux.md)
