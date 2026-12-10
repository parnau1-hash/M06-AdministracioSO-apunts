[← Anterior: d.1](04-d1-configuracio-dc.md) · [Inici](README.md) · [Següent: e.1 →](06-e1-dns.md)

# d.2 · Distribuir programari amb una GPO

> **Què has de saber:** Assignar i publicar paquets MSI, recursos compartits i comprovació al client.

Les GPO també serveixen per **instal·lar programari** als equips o als usuaris del domini sense anar màquina per màquina. Windows ho fa amb paquets **MSI** (Windows Installer). Hi ha dues maneres:

- **Assignar**: el programa s'instal·la sol. Si l'assignes a un **equip**, s'instal·la en arrencar l'equip, abans que ningú hi entri.
- **Publicar**: el programa queda disponible perquè l'usuari l'instal·li des de *Programes i característiques*. Només es pot publicar a **usuaris**, no a equips.

Al PR1 pots distribuir **qualsevol programari** que tingui paquet MSI, **assignat o publicat**. A l'exemple d'aquesta pàgina s'assigna el 7-Zip (MSI x64) a l'equip WC1.

```mermaid
sequenceDiagram
    participant WS1 as WS1 (DC + recurs compartit)
    participant WC1 as WC1 (client)
    WC1->>WS1: Arrencada: demana les GPO
    WS1-->>WC1: GPO_Software (paquet \\WS1\Software$\7z-x64.msi)
    WC1->>WS1: Llegeix el MSI per la ruta UNC
    WC1->>WC1: Instal·la el 7-Zip abans del login
```

Passos:

1. Descarrega el MSI des del web oficial del programa.
2. Desa'l en una carpeta compartida de WS1 amb **permís de lectura** per als equips (`Authenticated Users` o `Domain Computers`).
3. Crea una GPO i vincula-la a la UO on hi ha WC1.
4. A *Configuració de l'equip → Directives → Configuració de programari → Instal·lació de programari*, afegeix el paquet escrivint la **ruta UNC** (`\\WS1\Software$\7z-x64.msi`), no amb el botó d'examinar, i tria *Assignat*.
5. A WC1: `gpupdate /force` i reinicia. El programa s'ha d'instal·lar a l'arrencada.

```powershell
New-SmbShare -Name Software$ -Path C:\Software -ReadAccess "Authenticated Users"
# A WC1, després del reinici:
gpresult /h C:\gpresult.html
Get-Package | Where Name -like "*7-Zip*"
```

**Errors habituals.** Fer servir un `.exe` en lloc d'un MSI; ruta local (`C:\...`) en lloc d'UNC; no reiniciar el client; intentar publicar a un equip.

## Què has de lliurar

- La GPO (nom, on està vinculada i configuració del paquet).
- La prova a WC1: `gpresult` amb la GPO aplicada i el programa instal·lat.
- Si cal, l'esdeveniment *MsiInstaller* del visor d'esdeveniments.

---
[← Anterior: d.1](04-d1-configuracio-dc.md) · [Inici](README.md) · [Següent: e.1 →](06-e1-dns.md)
