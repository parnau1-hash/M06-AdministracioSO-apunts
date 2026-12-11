[M06](../../README.md) › **Projecte 1 (PR1)** › [RA6 · Integració de sistemes](README.md)

[← Anterior: Teoria](01-teoria-integracio.md) · [Inici](README.md) · [Següent: b.1 →](03-b1-permisos.md)

# a.1 · Per què integrar sistemes lliures i propietaris

> **Què has de saber:** Justificar, amb la teva pròpia infraestructura, per què conviuen sistemes lliures i propietaris, què aporta cadascun i quins requisits d'interoperabilitat imposa.

**Què demana la rúbrica:** *explica i justifica, si és el cas, la necessitat o conveniència d'integrar en la infraestructura informàtica de l'empresa sistemes operatius lliures i propietaris. Si no és el cas i tinguessis la responsabilitat de decidir-ho, explica i justifica quin tipus de sistemes operatius integraries.*

No es tracta de dir que «Linux és gratis» o que «Windows és més fàcil». Es tracta de mirar **la teva infraestructura** i explicar per què **cada servei és al sistema on és**, què guanyes amb aquesta barreja i què et costa (els requisits per fer-la funcionar).

## Com raonar-ho

Per a cada servei important del projecte, quatre preguntes:

1. **Quin sistema el fa?** (WS1, US1, el TrueNAS...)
2. **Per què aquest?** Criteris tècnics (funcions, estàndards, rendiment, eines), econòmics (llicències, maquinari), de suport i de coneixement de l'equip.
3. **Quina alternativa hi hauria?** (un Samba com a DC, un Windows Server de fitxers, un emmagatzematge comercial...)
4. **Què necessita per conviure amb la resta?** DNS, hora, autenticació, protocols oberts.

## Exemple de taula *[FICTÍCIA]*

| Servei | Sistema triat | Per què | Alternativa |
|---|---|---|---|
| Directori, autenticació, GPO | WS1 (Windows Server 2025, propietari) | Els clients Windows s'hi integren de manera nativa; GPO; RSAT; estàndard a les empreses | Samba AD DC (lliure): compatible, però amb menys eines de gestió |
| DNS principal, DHCP, passarel·la, web | US1–US4 (Ubuntu, lliure) | BIND, ISC DHCP i Apache són estàndard, lleugers, automatitzables amb Ansible i sense llicències | Rols de Windows Server: més recursos i llicències per màquina |
| Virtualització del CPD | Proxmox VE (lliure) | KVM i LXC sense llicència; web, còpies i clúster inclosos | Hyper-V o VMware (propietaris, amb llicència) |
| Emmagatzematge de còpies | TrueNAS (lliure) | ZFS (integritat, instantànies), NFS/SMB/iSCSI des de la web | Un Windows Server de fitxers o una cabina comercial |
| Escriptori d'oficina | WC1 (Windows 11, propietari) | Programari d'oficina i de gestió que només hi ha per a Windows | Escriptori Linux (UD1) per a perfils tècnics |

## Els requisits d'interoperabilitat

La segona meitat de la resposta és **què cal perquè tot això funcioni junt**. Al PR1:

- **Un DNS que tothom fa servir**: US1 (zona `xxx.yyy`) delega `grupX.xxx.yyy` al WS1, i els clients del domini fan servir el WS1 (RA1).
- **La mateixa hora** a tots els membres del domini (Kerberos tolera 5 minuts).
- **Autenticació centralitzada**: UD1 entra al domini amb `realmd` i SSSD i els usuaris de l'AD hi poden iniciar sessió (RA1).
- **Protocols oberts** per compartir: NFS i SMB tenen clients a tots els sistemes; RDP, SSH i HTTPS també (RA4).

## Errors habituals

- Text genèric (o copiat) sense cap referència als serveis del projecte.
- Justificar només el preu: també compten les funcions, els estàndards, el suport i l'equip.
- Oblidar els **requisits** (DNS, hora, autenticació, ports): sense ells, la integració no funciona.


---
[← Anterior: Teoria](01-teoria-integracio.md) · [Inici](README.md) · [Següent: b.1 →](03-b1-permisos.md)
