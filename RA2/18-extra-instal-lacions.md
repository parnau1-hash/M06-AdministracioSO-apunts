[← Anterior: i.2](17-i2-dependencies.md) · [Inici](README.md) · [Següent: Abans de lliurar →](19-abans-de-lliurar.md)

# Extra · Documentar la instal·lació de sistemes operatius

> **Què has de saber:** Com documentar les cinc instal·lacions: Ubuntu Server, Windows Server, Proxmox, Ubuntu Server a Proxmox i Debian a Isard.

Els apartats **Extra** demanen documentar la instal·lació de sistemes operatius lliures i propietaris. Una instal·lació ben documentada **no és una galeria de captures**: és la llista de **decisions** que has pres (disc, particions, xarxa, usuari, serveis) i **per què**.

| Apartat | Què | Entorn | Què no pot faltar |
|---|---|---|---|
| Extra.1 | Ubuntu Server | VirtualBox | Recursos de la VM (CPU, RAM, disc), particionat, usuari, xarxes, servidor SSH, versió instal·lada (`lsb_release -a`), Guest Additions si cal |
| Extra.2 | Windows Server 2025 Datacenter (Experiència d'escriptori) | VirtualBox | Requisits (CPU de 64 bits amb SLAT, TPM 2.0 i Secure Boot si es demanen, 2 GB de RAM o més), Guest Additions, nom i IP fixa. És la base de WS1 |
| Extra.3 | Proxmox VE | Supermicro del CPD | Preparació (IPMI amb IP fixa, BIOS, FreeDOS), ISO de la darrera versió estable, disc SSD, xarxa (vmbr0), repositoris, **un usuari per persona i el grup d'administradors amb l'usuari profe** |
| Extra.4 | Ubuntu Server | VM a Proxmox | Disc i xarxa **VirtIO**, `qemu-guest-agent` (enllaça amb l'e.1), `onboot` (d.3). És la base d'USP1 |
| Extra.5 | Debian Desktop | Isard | Instal·lació **per xarxa** des d'US2 (enllaça amb el d.5 i el g.5) |

### Com documentar una instal·lació

1. **Objectiu i requisits**: per a què serà la màquina i quins recursos li dones (i per què).
2. **Origen**: d'on surt la ISO, quina versió és i com has comprovat que no està corrupta (suma SHA-256).
3. **Decisions**: una taula amb cada pantalla important i la tria (idioma, teclat, disc, particions, xarxa, usuari, programari).
4. **Post-instal·lació**: actualitzacions, eines del convidat, xarxa definitiva, SSH.
5. **Comprovació**: la versió (`lsb_release -a`, `winver`, `pveversion`), la xarxa (`ip a`, `ipconfig`) i que arrenca sola.

### Ordres útils de comprovació

```bash
lsb_release -a ; uname -r ; hostnamectl         # Ubuntu / Debian
pveversion -v | head -3                          # Proxmox
sha256sum fitxer.iso                             # integritat de la ISO
```

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsHardwareAbstractionLayer
```

**Errors habituals.** Captures sense explicació. No dir la versió instal·lada. A Proxmox, oblidar els usuaris i el grup d'administradors que demana l'esquema. Instal·lar Ubuntu a Proxmox amb controladors emulats lents en lloc de VirtIO.

## Què has de lliurar

- Per a cada Extra: objectiu, origen i versió, taula de decisions, post-instal·lació i comprovació.

---
[← Anterior: i.2](17-i2-dependencies.md) · [Inici](README.md) · [Següent: Abans de lliurar →](19-abans-de-lliurar.md)
