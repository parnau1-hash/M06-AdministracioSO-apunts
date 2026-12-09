[← Anterior: c.1](03-c1-instal-lacio.md) · [Inici](README.md) · [Següent: d.2 →](05-d2-programari-gpo.md)

# d.1 · Configurar el controlador de domini

> **Què has de saber:** Nom de domini, NetBIOS, nivells funcionals, FSMO, catàleg global, rutes i hora.

A d.1 has de mostrar **com ha quedat configurat** el controlador de domini i **justificar** cada decisió. No n'hi ha prou amb una captura de l'assistent: has de llegir cada paràmetre amb una comanda i explicar-lo.

Les dades mínimes que has de recollir *[PENDENT DE CONFIRMAR]* són:

- **Nom DNS del domini** i **nom NetBIOS**.
- **Nivell funcional** del domini i del bosc. El nivell funcional diu quines funcionalitats estan disponibles i quines versions de Windows Server poden ser DC. Un DC de Windows Server 2025 admet els nivells 2016 i 2025; el 2025 és el més alt. Explica quin has triat i per què.
- **Rols FSMO**, els cinc rols de mestre únic: mestre d'esquema, mestre de noms de domini, emulador de PDC, mestre RID i mestre d'infraestructura. Amb un sol DC, tots són a WS1.
- **Catàleg global**: si WS1 ho és (amb un sol DC, sí).
- **Rutes** de la base de dades `NTDS.dit` i de la carpeta `SYSVOL`.
- **Font horària**: l'emulador de PDC és qui dona l'hora al domini, i Kerberos no tolera més de 5 minuts de diferència.

```powershell
Get-ADDomain | Format-List DNSRoot,NetBIOSName,DomainMode,PDCEmulator,RIDMaster,InfrastructureMaster
Get-ADForest | Format-List ForestMode,SchemaMaster,DomainNamingMaster,GlobalCatalogs
Get-ADDomainController | Format-List HostName,IPv4Address,IsGlobalCatalog,OperatingSystem,Site
netdom query fsmo
w32tm /query /status
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters | Select "DSA Database file"
```

**Errors habituals.** Deixar el nivell funcional per defecte sense saber què vol dir; presentar valors que no coincideixen amb la sortida de `Get-ADDomain`.

## Què has de lliurar

- Una taula Paràmetre · Valor · Justificació amb totes les dades anteriors.
- La sortida de les comandes que demostra cada valor.

---
[← Anterior: c.1](03-c1-instal-lacio.md) · [Inici](README.md) · [Següent: d.2 →](05-d2-programari-gpo.md)
