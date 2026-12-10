[← Anterior: f.2](11-f2-proxmox-usuaris.md) · [Inici](README.md) · [Següent: f.4 →](13-f4-administradors-domini.md)

# f.3 · Dues o més sessions remotes simultànies al WS1 (MSTSC)

> **Què has de saber:** Deixar el WS1 preparat perquè hi entrin a la vegada com a mínim dos usuaris per Escriptori remot, i saber per què el límit és dos.

**Què demana la rúbrica:** *augmenta el nombre d'usuaris amb login remot simultani al WS1 (mínim 2 funcionant (MSTSC)).*

**Aquest curs, la mateixa evidència serveix per a la RA1 e.3 i per a la RA4 f.3 i f.4.** Fes la prova una vegada, ben documentada, i referencia-la a les tres.

## El límit de dues sessions

Un Windows Server **sense** el rol *Remote Desktop Session Host* (RDS) permet **dues sessions remotes d'administració simultànies** (més la consola). Per a més usuaris alhora caldria instal·lar el rol RDS amb llicències d'accés de client (CAL): **no es demana** al PR1, però has de saber explicar-ho. «Augmentar el nombre d'usuaris» vol dir, aquí, passar d'«un sol administrador que entra» a **com a mínim dos usuaris diferents connectats a la vegada**.

## Què cal deixar preparat al WS1

1. **Escriptori remot activat amb NLA** (d.1).
2. Regles de tallafoc **RemoteDesktop-UserMode-In-TCP/UDP** actives.
3. **Comptes diferents** amb dret d'entrar per RDP al DC. Als controladors de domini, el dret *Permet l'inici de sessió a través dels Serveis d'Escriptori remot* el tenen els **Administradors** (i, per tant, els *Administradors del domini*, f.4). Per a un usuari no administrador, caldria afegir-lo a *Remote Desktop Users* del domini **i** a la directiva de seguretat dels DC: per al PR1 fes servir els comptes nominals d'administrador.
4. **Una sessió per usuari** (`fSingleSessionPerUser`, el valor per defecte): si el mateix usuari torna a entrar, recupera la seva sessió en lloc d'obrir-ne una altra.

```powershell
(Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server").fDenyTSConnections   # 0 = RDP activat
(Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp").UserAuthentication   # 1 = NLA
Get-NetFirewallRule -Name RemoteDesktop-UserMode-In-* | Select-Object Name, Enabled
```

## La prova

Des de **dos equips diferents** i amb **dos comptes diferents**, alhora:

- **WC1:** `mstsc /v:ws1.grupX.xxx.yyy` → usuari `GRUPX\apuig`.
- **Un altre Windows** (el portàtil) amb `mstsc`, o **UD1 amb Remmina** (és el que demana f.4) → usuari `GRUPX\bsoler`.

A WS1 (des de qualsevol de les dues sessions):

```powershell
qwinsta
query user
```

Has de veure **dues sessions `Active`** (`rdp-tcp#…`) de dos usuaris diferents, amb l'hora d'inici.

**Què passa amb una tercera?** Si un tercer usuari intenta entrar, Windows li diu que hi ha massa usuaris i li ofereix desconnectar-ne un. Fes-ne una captura: demostra que entens el límit.

## Errors habituals

- Fer les dues connexions amb el **mateix compte**: la segona agafa la sessió de la primera.
- Fer-les **una darrere l'altra** en lloc de simultànies.
- No mostrar `qwinsta` amb les dues sessions alhora.

## Què has de lliurar

- La configuració del WS1 (RDP, NLA, tallafoc) amb les sortides de comprovació.
- La captura de `qwinsta` amb **dues sessions `Active` simultànies** de comptes diferents (i, si vols, el missatge de la tercera).
- Una frase sobre el límit de dues sessions i què caldria per tenir-ne més (rol RDS i llicències).

---
[← Anterior: f.2](11-f2-proxmox-usuaris.md) · [Inici](README.md) · [Següent: f.4 →](13-f4-administradors-domini.md)
