[← Anterior: i.1](13-i1-eines-comandes.md) · [Inici](README.md) · [Següent: Abans de lliurar →](15-abans-de-lliurar.md)

# j.1 · Documentar l'estructura i la implantació

> **Què has de saber:** La visió de conjunt del servei: topologia, UO, AGDLP, GPO, DNS, proves i bibliografia.

L'apartat j.1 **no és repetir els procediments** dels altres apartats. És la **visió de conjunt** que permetria a una altra persona entendre el teu servei de directori i reproduir-lo sense preguntar-te res. Pensa-ho com el capítol que llegiria qui hagués d'administrar el teu domini demà.

El contingut mínim és aquest:

1. **Topologia i adreçament**: diagrama amb WS1, WC1, UD1 i US1, les xarxes i una taula de noms i IP.
2. **Arbre d'UO**: l'estructura del domini, en diagrama o en llista sagnada.
3. **Taula d'usuaris i grups (AGDLP)**: qui és a cada grup global, a quin grup domain local pertany cada global i quins permisos té.
4. **Taula de GPO**: nom, on està enllaçada i què fa.
5. **Estructura DNS**: zona del domini, delegació des d'US1 i reenviador cap a US1.
6. **Resum de proves i errors resolts**: una taula amb la prova, el node, el resultat i, si hi va haver un problema, com el vas resoldre.
7. **Bibliografia**: títol, organització, URL i data de consulta.

```mermaid
flowchart TD
    J["j.1 · Visió de conjunt"] --> T["Topologia i adreçament"]
    J --> O["Arbre d'UO"]
    J --> AG["Usuaris i grups (AGDLP)"]
    J --> GP["Taula de GPO"]
    J --> DNS["Estructura DNS"]
    J --> PR["Proves i errors resolts"]
    J --> B["Bibliografia"]
```

### Com ha de ser la memòria en general

- Un **document únic** amb portada, índex i pàgines numerades.
- Per a cada apartat: **objectiu, procediment, prova i resultat**.
- Les sortides de comandes **en text** (no només captures) i amb un comentari.
- Cada captura amb un peu que digui **de quin node és i què demostra**: *Figura 4 — WC1: whoami i klist amb compte de domini (g.1)*.
- **Cap contrasenya** ni dada personal real a la memòria.
- Els noms del PR1 (WS1, WC1, UD1, US1, GrupX.xxx.yyy).

## Què has de lliurar

- Un capítol de visió de conjunt amb els set elements de la llista.
- La memòria completa de la RA1 en un PDF únic amb índex.

---
[← Anterior: i.1](13-i1-eines-comandes.md) · [Inici](README.md) · [Següent: Abans de lliurar →](15-abans-de-lliurar.md)
