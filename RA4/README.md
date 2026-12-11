# M06 · PR1 · RA4 — Administració remota del sistema operatiu en xarxa

Guia de consulta del CFGS ASIX (curs 2026-27). La RA4 avalua que sàpigues **administrar a distància** cada sistema del PR1 (US1–US4, WS1, WC1, UD1, el Proxmox del CPD, el TrueNAS, AWS) amb el mètode adequat (SSH amb claus, túnels, Escriptori remot, PowerShell Remoting, RSAT i consoles web), amb **comptes nominals** i per **canals xifrats**, i que ho documentis. **No substitueix la rúbrica oficial ni les indicacions del professorat.**

Versió 1.1 · 11/12/2026 · També la tens en PDF: [`pdf/PR1_M06_RA4_Guia_alumnat.pdf`](pdf/PR1_M06_RA4_Guia_alumnat.pdf) · Resum: [`RESUM.md`](RESUM.md)

## Índex

| Apartat | Què has de saber |
|---|---|
| [Context · La RA4 dins del PR1: administrar-ho tot sense ser-hi davant](00-infraestructura.md) | Quins sistemes s'administren a distància, amb quin mètode, des d'on i amb quin compte, i com es relaciona amb les altres RA |
| [Teoria · Accés i administració remota: mètodes, protocols, ports i xifratge](01-teoria-acces-remot.md) | Tipus d'accés remot, SSH (claus, túnels, transferència), RDP i NLA, WinRM, VNC i consoles web, i què vol dir orientat a sessió |
| [a.1 · Inventari dels mètodes d'accés i d'administració remota](02-a1-inventari.md) | Fer la llista de tots els mètodes d'accés remot del projecte amb la primera pàgina de la memòria on surten instal·lats, configurats i emprats |
| [a.2 · Túnel SSH: la web de Proxmox com si fos 127.0.0.1:4444](03-a2-tunel-ssh.md) | Redirigir un port remot a un port local amb ssh -L, entendre els tres extrems del túnel i demostrar-ho al navegador |
| [a.3 · SSH sense contrasenya a US1–US4: claus desplegades amb Ansible](04-a3-claus-ansible.md) | Generar el teu parell de claus, desplegar-ne la pública a les quatre màquines amb un playbook i entrar-hi sense contrasenya |
| [b.1 · Serveis orientats a sessió i no orientats a sessió](05-b1-serveis-sessio.md) | Classificar tots els serveis de xarxa del projecte segons si mantenen una sessió amb estat o funcionen per petició-resposta, i justificar-ho |
| [c.1 · Eines d'administració remota del mateix sistema operatiu](06-c1-eines-del-so.md) | Fer servir com a mínim una eina d'administració remota que ja porta cada sistema operatiu, provada des d'un altre equip |
| [d.1 · Instal·lar i configurar els serveis d'accés remot de cada sistema](07-d1-serveis-acces.md) | Deixar a cada servidor el servei d'accés remot instal·lat, engegat a l'arrencada, amb el port obert al tallafoc i configurat amb criteri |
| [d.2 · RSAT a Windows 11: administrar WS1 des de WC1](08-d2-rsat.md) | Instal·lar a WC1 les eines RSAT necessàries amb PowerShell, connectar-les a WS1 i demostrar que el que canvies des de WC1 passa al servidor |
| [e.1 · Gestionar els serveis d'accés remot: ordres i eines gràfiques](09-e1-gestio-serveis.md) | Engegar, aturar, reconfigurar sense quedar-se fora, veure qui és connectat, revisar els registres i transferir fitxers, amb ordres i amb eines gràfiques |
| [f.1 · Comptes d'usuari per a l'accés remot](10-f1-comptes-acces.md) | Crear els comptes que fan servir els accessos remots del projecte, un per persona o per servei, amb el mínim de permisos |
| [f.2 · Usuaris i grups de Proxmox](11-f2-proxmox-usuaris.md) | Crear al Proxmox del grup un usuari per persona i un grup d'administradors (amb l'usuari profe) i donar-li el rol Administrator amb una ACL |
| [f.3 · Dues o més sessions remotes simultànies al WS1 (MSTSC)](12-f3-sessions-simultanies.md) | Deixar el WS1 preparat perquè hi entrin a la vegada com a mínim dos usuaris per Escriptori remot, i saber per què el límit és dos |
| [f.4 · Un administrador del domini per membre i sessions simultànies (MSTSC i Remmina)](13-f4-administradors-domini.md) | Crear un usuari de domini per membre a Administradors del domini i documentar l'inici i el manteniment de dues sessions simultànies, des de Windows i des de Linux |
| [g.1 · Proves d'accés i administració entre sistemes heterogenis](14-g1-proves-heterogenies.md) | Fer la matriu origen × destí dels tipus de sistemes (propietari, lliure, servidor, escriptori, mòbil), amb proves reals i l'alternativa heterogènia de les proves homogènies |
| [h.1 · Xifratge de la informació transferida](15-h1-xifratge.md) | Dir quins fluxos del projecte van xifrats i amb quin mecanisme, quins no, i per què no s'ha de transferir informació sense xifrar |
| [i.1 · Documentar els processos i serveis administrats a distància](16-i1-documentacio.md) | Fer la taula de què s'administra remotament a cada sistema (servei o procés, mètode, compte, procediment i prova) i els procediments dels accessos principals |
| [Abans de lliurar · Repàs final de la RA4 i llista de comprovació](17-abans-de-lliurar.md) | Què vol dir que un apartat està acabat, quines evidències serveixen per a més d'un apartat i què has de revisar abans de lliurar |

## Com fer servir aquesta guia

Comença pel [context](00-infraestructura.md) i per la pàgina de [teoria](01-teoria-acces-remot.md): SSH, RDP, WinRM, consoles web, ports i xifratge surten a tots els apartats. Després segueix l'ordre de la rúbrica. Moltes evidències es fan una sola vegada i serveixen per a diversos apartats (per exemple, la prova de l'Escriptori remot serveix per a c.1, d.1, f.3, f.4 i g.1): la pàgina de cada apartat t'ho diu. Cada pàgina acaba amb **Què has de lliurar**. Substitueix sempre `X` (número de grup), `xxx.yyy`, `grupX` i les adreces d'exemple pels valors del teu grup.

## Fonts

- Rúbriques PR1 - M06 (RA4), la versió que teniu aquest curs.
- Esquema del projecte PR1 (Rev. 29-10-2026): és la referència que mana en noms, xarxes i serveis.
- Teoria Base 0374 (MP06), RA4, i material IOC del mòdul (*Serveis d'accés i administració remota*).
- Documentació oficial: OpenBSD/OpenSSH (ssh, sshd_config), Ubuntu Server (OpenSSH), Microsoft Learn (OpenSSH per a Windows, Escriptori remot, PowerShell Remoting, RSAT), Proxmox VE (User Management, pveum), Ansible (ansible.posix.authorized_key), Remmina i AWS (EC2).

Les ordres s'han contrastat amb la documentació oficial però **no s'han provat al laboratori**: comprova-les al teu entorn i fes instantànies abans de les accions de risc (sobretot abans de tocar la configuració d'SSH).
