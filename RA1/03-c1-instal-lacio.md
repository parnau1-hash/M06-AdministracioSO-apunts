[← Anterior: b.1](02-b1-usuaris-grups-gpo.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-configuracio-dc.md)

# c.1 · Instal·lar AD DS i promoure el controlador de domini

> **Què has de saber:** Rols i característiques, requisits previs, promoció i DSRM.

A Windows Server 2025 el directori és el rol **AD DS** (*Active Directory Domain Services*). Instal·lar el rol no fa que el servidor sigui controlador de domini: després cal **promoure'l**. En promoure'l es crea el bosc i el domini, s'instal·la (si ho demanes) el servidor DNS integrat i es defineix la contrasenya del **mode de restauració** (DSRM), que serveix per recuperar el directori si s'espatlla.

Abans de promoure, prepara el servidor: **nom definitiu** (WS1), **IP estàtica** a la Host-Only, **DNS apuntant a si mateix** (o a 127.0.0.1 després de la promoció) i **hora correcta**. La majoria d'errors de promoció venen d'aquí.

```mermaid
flowchart LR
    P["Preparar<br/>nom · IP fixa · hora"] --> R["Instal·lar rols<br/>AD DS + DNS"]
    R --> T["Comprovar requisits<br/>Test-ADDSForestInstallation"]
    T --> PR["Promoure<br/>nou bosc GrupX.xxx.yyy"]
    PR --> RE["Reiniciar<br/>entrar com GRUPX\Administrador"]
    RE --> V["Verificar<br/>dcdiag"]
```

Ho pots fer amb l'assistent del Server Manager o amb PowerShell:

```powershell
Install-WindowsFeature AD-Domain-Services,DNS -IncludeManagementTools
Test-ADDSForestInstallation -DomainName "grupX.xxx.yyy" -DomainNetbiosName "GRUPX"
Install-ADDSForest -DomainName "grupX.xxx.yyy" -DomainNetbiosName "GRUPX" `
  -InstallDns -CreateDnsDelegation:$false
```

El paràmetre `-CreateDnsDelegation:$false` és important al PR1: la delegació del tercer nivell no la crea Windows sinó que la configures tu a US1 (vegeu e.1). Per això és normal que l'assistent avisi que no pot crear la delegació.

El **nom NetBIOS** (GRUPX) és el nom curt del domini, el que veuràs a `GRUPX\usuari`, i no pot passar de 15 caràcters.

**Fes una instantània (snapshot) de WS1 abans de promoure.** Si alguna cosa va malament, és molt més ràpid tornar enrere que reparar el domini.

**Errors habituals.** Promoure amb IP dinàmica; DNS del servidor apuntant a un DNS extern; fer servir `asix.local` com a la teoria en lloc del domini del PR1.

## Què has de lliurar

- Els passos de la instal·lació dels rols i la promoció, amb els paràmetres escollits i per què.
- La prova que WS1 és DC: `Get-ADDomainController` i un resum de `dcdiag`.
- On has guardat la contrasenya DSRM (sense escriure-la a la memòria).

---
[← Anterior: b.1](02-b1-usuaris-grups-gpo.md) · [Inici](README.md) · [Següent: d.1 →](04-d1-configuracio-dc.md)
