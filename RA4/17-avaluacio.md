[← Anterior: i.1](16-i1-documentacio.md) · [Inici](README.md) · Següent →

# Avaluació · Com s'avalua la RA4 i llista de comprovació final

> **Què has de saber:** Quants punts val cada apartat, quines evidències serveixen per a més d'un apartat i què has de revisar abans de lliurar.

## Puntuació

La RA4 té **15 apartats**. Catorze valen **0 / 1 / 3** punts i el **b.1** val **0 / 1**. Total: **43 punts**. Moodle converteix els punts en la nota de la RA sobre 10.

| Nivell | Vol dir |
|---|---|
| **3 · Prou correcte** | Funciona des d'un altre equip, amb el compte previst, pel canal xifrat, i està documentat amb proves |
| **1 · Poc treballat** | Fet, però incomplet o sense proves (instal·lat sense provar, una sola màquina, matriu teòrica...) |
| **0 · No fet** | No fet, molt deficient o no verificable |

## Una evidència, diversos apartats

| Evidència | Apartats |
|---|---|
| Sessions RDP simultànies a WS1 (`qwinsta`, MSTSC + Remmina) | RA4 f.3, f.4 i **RA1 e.3** (aquest curs) · també c.1, d.1, g.1 |
| Playbook `admins.yml` i accés per clau a US1–US4 | a.3 · f.1 · d.1 (configuració d'SSH) |
| Túnel a 127.0.0.1:4444 | a.2 · h.1 · g.1 |
| RSAT a WC1 amb una acció a WS1 | d.2 · c.1 · g.1 (homogènia) |
| Usuaris i grup `admins` de Proxmox | f.2 · f.1 |

Fes servir la mateixa prova a tots els apartats on toqui: **referencia-la** (per exemple, «vegeu la pàgina 37») en lloc de repetir-la.

## Llista de comprovació final

- [ ] Inventari de mètodes amb les pàgines revisades amb la memòria acabada (a.1).
- [ ] Túnel a `https://127.0.0.1:4444` amb la web de Proxmox i el port escoltant (a.2).
- [ ] Playbook de claus; accés sense contrasenya a US1, US2, US3 i US4 amb `BatchMode=yes` (a.3).
- [ ] Taula de serveis orientats a sessió o no, amb justificació (b.1).
- [ ] Una eina pròpia del SO per sistema, provada des d'un altre equip (c.1).
- [ ] Serveis d'accés instal·lats, habilitats, amb port obert i configuració justificada (d.1).
- [ ] RSAT a WC1 i una acció feta a WS1 (d.2).
- [ ] Gestió amb ordres **i** eines gràfiques: canvi d'SSH validat, sessions, registres (e.1).
- [ ] Taula de comptes amb mínim privilegi (f.1).
- [ ] Usuaris, grup `admins` (amb `profe`) i ACL a Proxmox (f.2).
- [ ] Dues sessions RDP simultànies de comptes diferents (f.3) des de MSTSC i Remmina, mantingudes (f.4).
- [ ] Matriu heterogènia amb proves reals (i, si pots, el mòbil) (g.1).
- [ ] Taula de xifratge amb dues comprovacions i els fluxos en clar justificats (h.1).
- [ ] Taula de serveis administrats i procediments (i.1).
- [ ] **Cap clau privada ni contrasenya real** a la memòria (tret de `profe/profe`, que demana l'esquema).

## Què has de lliurar

- La memòria amb totes les evidències i la llista de comprovació revisada.

---
[← Anterior: i.1](16-i1-documentacio.md) · [Inici](README.md) · Següent →
