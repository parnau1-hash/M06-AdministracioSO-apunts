[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: f.1](07-f1-comprovar.md) · [Inici](README.md) · [Següent: g.2 →](09-g2-nfs-copies.md)

# g.1 · VirtualBox: portapapers bidireccional i carpetes compartides

> **Què has de saber:** Instal·lar les Guest Additions, activar el portapapers en tots dos sentits i compartir una carpeta del portàtil amb una VM Linux (UD1) i una VM Windows (WC1), i demostrar-ho en tots dos sentits.

**Què demana la rúbrica:** *VirtualBox: configuració i demostració de la còpia bidireccional (portapapers) i les carpetes compartides.* L'esquema demana VirtualBox **amb Guest Additions i extensions**.

**Bidireccional** vol dir **en tots dos sentits**: del portàtil a la VM **i** de la VM al portàtil. I els dos sistemes de convidat del projecte són diferents: **UD1** (Linux) i **WC1** (Windows).

## Les peces

| Peça | On s'instal·la | Per a què |
|---|---|---|
| VirtualBox | Portàtil (amfitrió) | Executa les VM |
| *Extension Pack* | Portàtil | USB 2/3, RDP de la VM (VRDE), xifratge de disc. No cal per al portapapers ni les carpetes |
| **Guest Additions** | **Dins de cada VM** | Portapapers, arrossegar, carpetes compartides, resolució automàtica |

Les Guest Additions han de ser de la **mateixa versió** que el VirtualBox (`VBoxManage --version` al portàtil).

## 1. Instal·lar les Guest Additions

**UD1 (Ubuntu Desktop).** Menú de la finestra de la VM: *Dispositius → Insereix la imatge de CD de les Guest Additions*. Després, al terminal d'UD1:

```bash
sudo apt install -y build-essential dkms linux-headers-$(uname -r) bzip2   # per compilar els mòduls
sudo sh /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run
sudo reboot
lsmod | grep -E 'vboxguest|vboxsf'      # mòduls carregats
```

Les Guest Additions dels repositoris d'Ubuntu (`virtualbox-guest-*`) poden ser d'una altra versió: millor les del CD del teu VirtualBox.

**WC1 (Windows 11).** El mateix menú → a WC1, obre la unitat de CD → `VBoxWindowsAdditions.exe` → *Següent* fins al final → reinicia.

## 2. El portapapers bidireccional

**Gràfic:** VM aturada o engegada → *Configuració → General → Avançat → Porta-retalls compartit:* **Bidireccional** (i, si vols, *Arrossega i deixa anar:* Bidireccional). També al menú *Dispositius* de la VM engegada.

**Ordres** (al portàtil):

```bash
VBoxManage modifyvm "UD1" --clipboard-mode=bidirectional --drag-and-drop=bidirectional   # VM aturada
VBoxManage controlvm "WC1" clipboard mode bidirectional                                  # VM engegada
VBoxManage showvminfo "UD1" | grep -i -E 'clipboard|drag'                                 # comprovar-ho
```

**La prova:** copia un text al portàtil i enganxa'l a la VM; copia un altre text a la VM i enganxa'l al portàtil. A totes dues VM.

## 3. La carpeta compartida

**Gràfic:** *Configuració → Carpetes compartides → +* → *Camí de la carpeta:* una carpeta **concreta** del portàtil (p. ex. `C:\VM\compartida` o `~/VM/compartida`), *Nom:* `compartida`, **Muntatge automàtic** marcat.

**Ordre** (VM aturada; amb `--transient`, només mentre la VM és engegada):

```bash
VBoxManage sharedfolder add "UD1" --name=compartida --hostpath="C:\VM\compartida" --automount
```

**A UD1 (Linux):** la carpeta surt a `/media/sf_compartida`, però només hi poden entrar root i el grup **`vboxsf`**:

```bash
sudo usermod -aG vboxsf $USER       # després, tanca la sessió i torna a entrar
ls /media/sf_compartida
echo "des d'UD1" > /media/sf_compartida/des-de-UD1.txt
```

**A WC1 (Windows):** surt com a unitat de xarxa (lletra automàtica) o a l'*Explorador → Xarxa → VBOXSVR*. També `\\VBOXSVR\compartida`.

**La prova:** un fitxer creat al portàtil es veu a la VM, i un de creat a la VM es veu al portàtil. A totes dues VM.

## «Treballa en grup»

L'apartat G del currículum és *treballar en grup per accedir a sistemes de fitxers des d'equips amb sistemes operatius diferents*. Organitzeu-vos perquè **cada membre** faci alguna de les proves (amb el seu portàtil i les seves VM) i que consti a la memòria qui ha fet què.

## Seguretat

- Comparteix **una carpeta concreta**, mai el disc sencer ni la carpeta d'usuari del portàtil.
- Si la VM no hi ha d'escriure, marca **Només lectura**.
- El portapapers bidireccional pot passar contrasenyes d'un costat a l'altre: en una VM sensible, desactiva'l quan no el facis servir.

## Errors habituals

| Símptoma | Causa | Solució |
|---|---|---|
| `/media/sf_compartida`: *Permission denied* | L'usuari no és al grup `vboxsf` | `usermod -aG vboxsf`, i tornar a entrar |
| No hi ha `/media/sf_...` | Guest Additions no instal·lades o sense muntatge automàtic | `lsmod | grep vboxsf`; marca *Muntatge automàtic* |
| El portapapers només va en un sentit | Mode *Amfitrió a convidat* o *Convidat a amfitrió* | **Bidireccional** |
| Les Guest Additions no compilen | Falten les capçaleres del nucli, o versió diferent | `linux-headers-$(uname -r)`; CD del teu VirtualBox |
| Res no funciona després d'actualitzar VirtualBox | Guest Additions antigues | Reinstal·la-les des del CD nou |


---
[← Anterior: f.1](07-f1-comprovar.md) · [Inici](README.md) · [Següent: g.2 →](09-g2-nfs-copies.md)
