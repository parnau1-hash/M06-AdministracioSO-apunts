[← Anterior: f.4](13-f4-administradors-domini.md) · [Inici](README.md) · [Següent: h.1 →](15-h1-xifratge.md)

# g.1 · Proves d'accés i administració entre sistemes heterogenis

> **Què has de saber:** Fer la matriu origen × destí dels tipus de sistemes (propietari, lliure, servidor, escriptori, mòbil), amb proves reals i l'alternativa heterogènia de les proves homogènies.

**Què demana la rúbrica:** *considerant els tipus de sistemes (propietaris, lliures, servidors, escriptori, mòbils), indica en quins casos accedeix i administra remotament els sistemes d'un tipus des d'un altre sistema d'un altre tipus i explica per què. Indica en quins casos accedeix i administra des d'un sistema del mateix tipus i explica quina seria l'alternativa heterogènia (si existeix).*

## Els tipus de sistemes del PR1

| Sistema | Propietari / lliure | Servidor / escriptori / mòbil |
|---|---|---|
| WS1 (Windows Server 2025) | Propietari | Servidor |
| WC1 (Windows 11) | Propietari | Escriptori |
| US1–US4, USP1, USC (Ubuntu Server) | Lliure | Servidor |
| UD1 (Ubuntu Desktop) | Lliure | Escriptori |
| Proxmox VE, TrueNAS | Lliure | Servidor (appliance) |
| El teu mòbil | Propietari (iOS) o mixt (Android) | Mòbil |

## La matriu: proves reals

Fes **almenys una prova real** per a cada combinació que facis servir, i marca si és **heterogènia** (tipus diferents) o **homogènia** (el mateix tipus). Per a les homogènies, digues l'**alternativa heterogènia**.

| Origen → destí | Prova | Mètode | Tipus | Per què / alternativa |
|---|---|---|---|---|
| UD1 (lliure, escriptori) → WS1 (propietari, servidor) | Sessió de Remmina | RDP | Heterogènia | RDP és un protocol obert i té clients a Linux |
| UD1 → WS1 | `ssh -l apuig@grupX.xxx.yyy ws1.grupX.xxx.yyy` i `Get-Service` | SSH (OpenSSH de Windows) | Heterogènia | Administrar Windows per ordres des de Linux |
| UD1 → AD (WS1) | `kinit apuig` i `ldapsearch -Y GSSAPI -H ldap://ws1.grupX.xxx.yyy ...` | LDAP amb Kerberos | Heterogènia | Consultar el directori des de Linux, signat i xifrat |
| WC1 (propietari, escriptori) → US1 (lliure, servidor) | `ssh apuig@192.168.6X.11` | SSH | Heterogènia | Windows 11 porta el client OpenSSH |
| WC1 → Proxmox (lliure, servidor) | Navegador a 8006 (o pel túnel de l'a.2) | Web | Heterogènia | El navegador és el client universal |
| WC1 → WS1 (propietari → propietari) | RSAT, `Enter-PSSession`, `mstsc` | RPC/LDAP, WinRM, RDP | Homogènia | **Alternativa:** Remmina o SSH des d'UD1 (files de dalt) |
| US1 → US2–US4 (lliure servidor → lliure servidor) | Ansible | SSH | Homogènia | **Alternativa:** SSH o PowerShell 7 des de WC1 |
| Mòbil → Proxmox | Navegador (vista per a mòbil) | Web 8006 | Heterogènia | Administrar el CPD sense ordinador |
| Mòbil → AWS EC2 | App SSH amb la clau | SSH | Heterogènia | Accés d'emergència des de qualsevol lloc |
| Mòbil → WS1 | App *Windows App* (Escriptori remot de Microsoft) | RDP | Heterogènia | Necessita arribar a la xarxa del WS1 |

**El mòbil.** Aquest curs, la prova des del mòbil és molt recomanable però no imprescindible per al 3. L'accés més fàcil és el **Proxmox** (té una targeta a la xarxa de l'aula; connecta el mòbil a la wifi que hi arriba) o la instància d'**AWS** (adreça pública). Al mòbil, apps com *Termius* (SSH) o *Windows App* (RDP).

## Per què heterogeni

Una infraestructura real té sistemes de tots els tipus i no sempre tens el mateix sistema a mà: has de poder administrar un Windows des d'un Linux i al revés, i el CPD des del mòbil en una urgència. Els protocols **oberts i estàndard** (SSH, RDP, HTTPS, LDAP/Kerberos) són els que ho fan possible.

## Errors habituals

- **Matriu teòrica sense proves**: cada fletxa ha de tenir la seva captura o sortida.
- Oblidar les **homogènies** i la seva alternativa.
- Oblidar el **mòbil** o les consoles web.

## Què has de lliurar

- La matriu origen × destí (propietari/lliure, servidor/escriptori, mòbil) amb una **prova real** per fila, si és heterogènia o homogènia i la justificació.
- Per a les proves homogènies, l'alternativa heterogènia (i, si l'has feta, la prova).
- Recomanat: almenys una prova real des del mòbil (captura del mòbil).

---
[← Anterior: f.4](13-f4-administradors-domini.md) · [Inici](README.md) · [Següent: h.1 →](15-h1-xifratge.md)
