# M06 · PR1 · RA1 — Administració del servei de directori

Guia de consulta per a l'alumnat del CFGS ASIX (curs 2026-27). Hi trobaràs, apartat per apartat de la rúbrica, què has de saber, com es fa al projecte i què has de lliurar. **No substitueix la rúbrica oficial ni les indicacions del professorat.**

Versió 1.0 · 09/12/2026 · També la tens en PDF: [`pdf/PR1_M06_RA1_Guia_alumnat.pdf`](pdf/PR1_M06_RA1_Guia_alumnat.pdf) · Resum: [`RESUM.md`](RESUM.md)

## Índex

| Apartat | Què has de saber |
|---|---|
| [Context · La infraestructura del PR1 i el paper de la RA1](00-infraestructura.md) | Quines màquines intervenen a la RA1 i com es connecten |
| [a.1 · Identificar els objectes de l'Active Directory](01-a1-objectes.md) | Què és un servei de directori, LDAP, DN, i quins objectes té el teu domini |
| [b.1 · Crear usuaris, grups, UO i GPO](02-b1-usuaris-grups-gpo.md) | Esquema, UO, tipus de grups, AGDLP i GPO |
| [c.1 · Instal·lar AD DS i promoure el controlador de domini](03-c1-instal-lacio.md) | Rols i característiques, requisits previs, promoció i DSRM |
| [d.1 · Configurar el controlador de domini](04-d1-configuracio-dc.md) | Nom de domini, NetBIOS, nivells funcionals, FSMO, catàleg global, rutes i hora |
| [d.2 · Distribuir programari amb una GPO](05-d2-programari-gpo.md) | Assignar i publicar paquets MSI, recursos compartits i comprovació al client |
| [e.1 · Integrar el DNS amb l'Active Directory](06-e1-dns.md) | Registres SRV, zona _msdcs, delegació i reenviador entre US1 i WS1 |
| [e.3 · Dues sessions remotes simultànies al DC](07-e3-sessions-remotes.md) | Escriptori remot (RDP), NLA, drets d'inici de sessió i límit de connexions |
| [f.1 · Fer cerques al directori](08-f1-cerques.md) | Filtres de cerca, SID ben coneguts, consultes LDAP |
| [g.1 · Iniciar sessió amb un compte del domini (Windows)](09-g1-sessio-windows.md) | Autenticació centralitzada, Kerberos, sessió remota al DC i local a WC1 |
| [g.2 · Iniciar sessió amb un compte del domini (Linux)](10-g2-sessio-linux.md) | realmd, SSSD, PAM i mkhomedir a UD1 |
| [h.1 · Integrar el client Windows al domini](11-h1-client-windows.md) | Unir WC1, compte d'equip i canal segur |
| [h.2 · Integrar el client Linux al domini](12-h2-client-linux.md) | Unió d'UD1, keytab i comprovacions des dels dos costats |
| [i.1 · Eines gràfiques i comandes d'administració](13-i1-eines-comandes.md) | dcdiag, canvi de nom i nom alternatiu del DC amb netdom, i les consoles MMC |
| [j.1 · Documentar l'estructura i la implantació](14-j1-documentacio.md) | La visió de conjunt del servei: topologia, UO, AGDLP, GPO, DNS, proves i bibliografia |
| [Avaluació · Com s'avalua la RA1](15-avaluacio.md) | Escala de puntuació, càlcul de la nota i checklist abans de lliurar |

## Com fer servir aquesta guia

Comença per la pàgina de [context](00-infraestructura.md) per situar les màquines i després segueix l'ordre de la rúbrica. Cada pàgina explica els conceptes, té un diagrama quan ajuda, dona les comandes principals amb què es comprova cada cosa i acaba amb **Què has de lliurar**. Substitueix sempre `GrupX.xxx.yyy`, `GRUPX`, `<IP_WS1>` i `<IP_US1>` pels valors del teu grup.

Les marques *[PENDENT DE CONFIRMAR]* indiquen criteris provisionals que el professorat encara pot ajustar.

## Fonts

- Rúbriques PR1 - M06 (RA1), actualitzades el 09/12/2026.
- Esquema del projecte PR1 (Rev. 29-10-2026).
- Teoria Base 0374 (MP06).
- Documentació oficial de Microsoft Learn (Install-ADDSForest, dcdiag, netdom computername, nivells funcionals, instal·lació de programari per GPO) i de Canonical (SSSD amb Active Directory).

Llicència: ús docent del centre. Les comandes s'han contrastat amb la documentació oficial; comprova-les sempre al teu entorn i fes instantànies abans de les accions de risc.
