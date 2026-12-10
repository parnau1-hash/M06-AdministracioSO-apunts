[← Anterior: Extra](18-extra-instal-lacions.md) · [Inici](README.md) · Següent →

# Avaluació · Com s'avalua la RA2

> **Què has de saber:** Escala de puntuació, càlcul de la nota i checklist abans de lliurar.

La rúbrica de la RA2 té aquests apartats que puntuen. Cadascun val:

| Nivell | Punts | Què vol dir |
|---|---|---|
| Prou correcte | 3 | Funciona per a un client, aguanta un reinici i està documentat |
| Poc treballat | 1 | Fet però incomplet, o amb documentació deficient |
| No fet | 0 | No fet, molt deficient o no verificable |

Les files de la rúbrica que no tenen punts (D, E, G, I i Extra) són **títols de secció**: el que puntua són les files que hi ha a sota.

| Bloc | Apartats | Punts màxims |
|---|---|---|
| D · Iniciar serveis | d.1 · d.2 · d.3 · d.4 · d.5 | 15 |
| E · Registre dels processos | e.1 | 3 |
| G · Comprovar el funcionament i l'engegada | g.1 · g.2 · g.3 · g.4 · g.5 · g.6 | 18 |
| I · Documentar | i.1 · i.2 | 6 |
| **Apartats ordinaris** | **14** | **42** |
| Extra · Instal·lació de sistemes operatius | Extra.1 – Extra.5 | 15 |

**Moodle** converteix els punts de la rúbrica en una nota sobre 10: el pes de cada apartat és proporcional als seus punts. Els apartats Extra **compten dins del total**: la nota de la RA2 és sobre **57 punts** (42 ordinaris + 15 Extra). Per exemple, 45 punts sobre 57 són un 7,9.

**Vagrant és el centre de la RA2.** Els apartats d.2, g.2, i.1 i i.2 (12 punts) giren al voltant del Vagrantfile, i molta de la feina de d.1 i g.1 hi està relacionada.

Si una prova serveix per a dos apartats (per exemple, l'apagada del Proxmox per a l'e.1 i el g.6, o el Debian d'Isard per al g.5 i l'Extra.5), pots fer servir la mateixa evidència a tots dos, però explica a cada apartat què demostra.

### Iniciat ≠ funciona ≠ documentat

Que un servei estigui **instal·lat** no vol dir que estigui **en marxa**; que estigui en marxa no vol dir que **funcioni per a un client**; i que funcioni no vol dir que estigui **justificat i documentat**. Per tenir 3 punts cal tot: **engegat i habilitat, provat des d'un client després d'un reinici, i explicat**.

### Checklist abans de lliurar

- [ ] PDF únic amb portada, índex i numeració.
- [ ] Diagrama dels cinc entorns i taula d'adreçament real (Host-Only 192.168.6X.0).
- [ ] d.1: serveis de WS1/UD1 amb tipus d'inici, PID i prova de reinici; UD2 sense disc.
- [ ] d.2: Vagrantfile i scripts que aixequen **tots** els serveis d'US1–US4; `vagrant status`.
- [ ] d.3: ordre d'arrencada del Proxmox justificat (`onboot`, `startup`).
- [ ] d.4: instància EC2 amb Elastic IP, regles mínimes i Apache habilitat.
- [ ] d.5: US2 a Isard amb DHCP i TFTP a la xarxa personal.
- [ ] e.1: registres de l'apagada del node i de les VM (Linux i Windows).
- [ ] g.1–g.5: proves des d'un client, després d'un reinici, amb la cadena d'arrencada.
- [ ] g.6: estat de l'alimentació per IPMI abans i després, amb hores.
- [ ] i.1: una fitxa per servei d'US1–US4.
- [ ] i.2: mapa, matriu i una fallada controlada.
- [ ] Extra: les instal·lacions amb decisions i versió.
- [ ] Sortides de comandes en text i comentades; captures amb node, hora i peu de figura.
- [ ] Cap contrasenya, clau `.pem` ni dada personal real.
- [ ] Bibliografia amb títol, organització, URL i data.

## Què has de lliurar

- La memòria completa de la RA2 en PDF, seguint la checklist.

---
[← Anterior: Extra](18-extra-instal-lacions.md) · [Inici](README.md) · Següent →
