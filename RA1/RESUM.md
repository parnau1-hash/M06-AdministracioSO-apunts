# Resum de la RA1 · Administració del servei de directori

[Inici](README.md)

Aquest resum recull en poques pàgines el que has de saber i fer a la RA1. Per a cada apartat tens el detall a la [wiki](README.md).

## La idea en un paràgraf

Muntes un **domini d'Active Directory** (GrupX.xxx.yyy) a **WS1**, que n'és el controlador i el servidor DNS. Hi crees l'estructura de l'empresa (UO, usuaris, grups i GPO), hi uneixes un client Windows (**WC1**) i un client Linux (**UD1**) i demostres que els usuaris del domini poden entrar a tots dos. El DNS de WS1 col·labora amb el d'**US1**: US1 li delega el subdomini i WS1 li reenvia el que no sap resoldre. Tot ha de quedar **funcionant, provat des dels clients i documentat**.

## Conceptes clau

| Concepte | En una frase |
|---|---|
| Servei de directori | Base de dades jeràrquica, optimitzada per a lectura, que centralitza usuaris, equips i autenticació. |
| LDAP | Protocol d'accés al directori: port 389 (en clar o StartTLS) i 636 (LDAPS). |
| DN / RDN | Nom únic d'un objecte, de la fulla a l'arrel: `CN=Joan,OU=Alumnes,DC=grupX,DC=xxx,DC=yyy`. |
| Esquema | Regles de classes i atributs del directori. Únic per bosc. No l'amplies al PR1. |
| Domini · arbre · bosc | Domini: base de dades i polítiques comunes. Bosc: límit de seguretat, comparteix esquema i catàleg global. |
| Controlador de domini | Servidor amb AD DS que guarda `NTDS.dit` i `SYSVOL`. |
| Nivell funcional | Quines funcions té el domini i quines versions de Windows poden ser DC (WS2025: 2016 o 2025). |
| FSMO | Cinc rols de mestre únic (esquema, noms de domini, PDC, RID, infraestructura). |
| UO / grup | UO per organitzar i vincular GPO; grup per donar permisos. |
| AGDLP | Comptes → grups Globals → grups Domain Local → Permisos. |
| GPO | Directiva vinculada a un lloc, domini o UO. Pot instal·lar programari MSI (assignar o publicar). |
| Registres SRV | Com els clients troben el DC al DNS (`_ldap._tcp.dc._msdcs...`). |
| Delegació / reenviador | US1 delega el subdomini a WS1 (NS); WS1 reenvia a US1 el que no és seu. |
| Kerberos | Autenticació amb tiquets (TGT i TGS), port 88, màxim 5 minuts de desfasament horari. |
| realmd · SSSD | Uneixen un Linux a l'AD i n'autentiquen els usuaris. |
| RDP · NLA | Escriptori remot (3389); NLA autentica abans de crear la sessió. Sense RDS, màxim 2 sessions. |

## Ports que has de conèixer

| 53 | 88 | 123 | 389 | 445 | 636 | 3268 | 3389 |
|---|---|---|---|---|---|---|---|
| DNS | Kerberos | Hora | LDAP | SMB (SYSVOL) | LDAPS | Catàleg global | RDP |

## Apartats, què fer i com comprovar-ho

| Apartat | Què has de fer | Comprovació principal |
|---|---|---|
| a.1 | Inventari dels objectes del domini | `Get-ADUser`, `Get-ADGroup`, `Get-ADComputer`, `Get-GPO` |
| b.1 | UO, un usuari per membre, 2 grups AGDLP, 1 GPO vinculada | `Get-ADGroupMember`, `gpresult /r` |
| c.1 | Instal·lar AD DS i promoure WS1 | `Get-ADDomainController`, `dcdiag` |
| d.1 | Taula de configuració del DC justificada | `Get-ADDomain`, `Get-ADForest`, `netdom query fsmo` |
| d.2 | Un programari MSI assignat o publicat per GPO (p. ex. 7-Zip) | `gpresult /h`, programa instal·lat |
| e.1 | SRV, delegació a US1 i reenviador | `Resolve-DnsName -Type SRV`, `dig` des de 2 nodes |
| e.3 | 2 sessions RDP simultànies de comptes diferents | `qwinsta` |
| f.1 | 3 cerques: admins del domini, grups de l'empresa, equips | `Get-ADGroupMember` (SID -512), `Get-ADComputer` |
| g.1 | Sessió de domini per RDP a WS1 i local a WC1 | `whoami`, `%LOGONSERVER%`, `klist` |
| g.2 | Sessió de domini a UD1 | `id usuari@domini`, `/home` creat |
| h.1 | Unir WC1 i comprovar-ho des del DC i des del client | `Get-ADComputer WC1`, `Test-ComputerSecureChannel` |
| h.2 | Unir UD1 i comprovar-ho des del DC i des del client | `Get-ADComputer UD1`, `realm list`, `sssctl` |
| i.1 | a.1 estat del DC comentat · a.2 canvi de nom del DC (o GUI documentat) · a.3 nom alternatiu · b taula de consoles amb ruta absoluta | `dcdiag /v`, `netdom computername` (`/add`, `/makeprimary`, `/remove`, `/enumerate`, `/verify`), `nslookup`, `where` |
| j.1 | Visió de conjunt del servei | Topologia, UO, AGDLP, GPO, DNS, proves, bibliografia |

## Com es puntua

14 apartats de **0 / 1 / 3** punts. Total **42 punts**. **Nota = punts / 42 × 10** (ho calcula Moodle). Les files de la rúbrica sense punts són títols de secció. Per tenir el màxim cal que funcioni, que ho provis des d'un client i que ho expliquis.

## Cinc errors que fan perdre punts

1. Clients amb un DNS que no és WS1: no troben el domini.
2. Hora desfasada més de 5 minuts: Kerberos falla i UD1 no s'uneix.
3. Captures sense dir de quin node són ni què demostren.
4. Provar-ho tot només des de WS1.
5. Contrasenyes visibles a la memòria.

## Abans d'una acció de risc

Fes una **instantània** de la màquina abans de promoure el DC, de canviar-li el nom o d'esborrar objectes. Tornar WC1 o WS1 a una instantània antiga pot trencar la relació de confiança: si passa, torna a unir l'equip.
