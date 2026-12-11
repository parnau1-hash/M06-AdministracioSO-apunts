[← Anterior: Extra](18-extra-instal-lacions.md) · [Inici](README.md) · Següent →

# Abans de lliurar · Repàs final de la RA2

> **Què has de saber:** Què vol dir que un apartat està acabat i què has de revisar abans de lliurar.

| Bloc | Apartats |
|---|---|
| D · Iniciar serveis | d.1 · d.2 · d.3 · d.4 · d.5 |
| E · Registre dels processos | e.1 |
| G · Comprovar el funcionament i l'engegada | g.1 · g.2 · g.3 · g.4 · g.5 · g.6 |
| I · Documentar | i.1 · i.2 |
| Extra · Instal·lació de sistemes operatius | Extra.1 – Extra.5 |

**Vagrant és el centre de la RA2.** Els apartats d.2, g.2, i.1 i i.2 giren al voltant del Vagrantfile, i molta de la feina de d.1 i g.1 hi està relacionada.

Si una prova serveix per a dos apartats (per exemple, l'apagada del Proxmox per a l'e.1 i el g.6, o el Debian d'Isard per al g.5 i l'Extra.5), pots fer servir la mateixa evidència a tots dos, però explica a cada apartat què demostra.

### Iniciat ≠ funciona ≠ documentat

Que un servei estigui **instal·lat** no vol dir que estigui **en marxa**; que estigui en marxa no vol dir que **funcioni per a un client**; i que funcioni no vol dir que estigui **justificat i documentat**. Un apartat està acabat quan ho té tot: **engegat i habilitat, provat des d'un client després d'un reinici, i explicat**.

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
