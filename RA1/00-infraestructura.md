← Anterior · [Inici](README.md) · [Següent: a.1 →](01-a1-objectes.md)

# Context · La infraestructura del PR1 i el paper de la RA1

> **Què has de saber:** Quines màquines intervenen a la RA1 i com es connecten.

La RA1 és la part del PR1 on muntes el **servei de directori** de la teva empresa. Tot gira al voltant de **WS1**, un Windows Server 2025 Datacenter amb interfície gràfica que serà el **controlador de domini** (DC) del domini de tercer nivell **GrupX.xxx.yyy**. A més del directori, WS1 és el **servidor DNS primari** d'aquest subdomini i el **servidor DHCP** de la xarxa Host-Only per als sistemes Windows (reserva per MAC).

Els **clients** són dos: **WC1**, un Windows 11 Pro o Enterprise que s'unirà al domini i tindrà les eines RSAT, i **UD1**, un Ubuntu Desktop que també s'unirà al domini. Tots dos han de fer servir WS1 com a servidor DNS; si no, no trobaran el domini.

Finalment, **US1** (Ubuntu Server, que podeu crear amb Vagrant) és el DNS primari del domini pare. US1 **delega** el tercer nivell a WS1 i WS1 té **US1 com a reenviador** (forwarder) per a tot el que no sap resoldre. Aquesta parella és el que fa que el domini funcioni dins de tota la xarxa del projecte.

```mermaid
flowchart LR
    US1["US1 · Ubuntu Server<br/>DNS del domini pare<br/>gateway"]
    WS1["WS1 · Windows Server 2025<br/>AD DS · DNS GrupX.xxx.yyy<br/>DHCP Windows · RDP"]
    WC1["WC1 · Windows 11<br/>membre del domini · RSAT"]
    UD1["UD1 · Ubuntu Desktop<br/>membre del domini · SSSD"]
    US1 -- "delegació NS (3r nivell)" --> WS1
    WS1 -- "reenviador" --> US1
    WC1 -- "DNS · Kerberos · LDAP" --> WS1
    UD1 -- "DNS · Kerberos · LDAP" --> WS1
```

**Xarxes.** El treball del domini es fa per la xarxa **Host-Only**, amb l'adreçament que fixa l'esquema del PR1: **192.168.6X.0**, on X és el número del grup, amb una màscara entre /22 i /25. **Mana sempre l'esquema del projecte d'aquest curs**: el Vagrantfile que circula és de l'alumnat de l'any passat i us pot ajudar, però pot tenir diferències. La NAT només serveix per instal·lar i sortir a Internet. Les adreces concretes de WS1, WC1 i UD1 les decideix el teu grup: a la wiki les escrivim com `<IP_WS1>`, `<IP_US1>`, etc.

**Versions.** L'esquema demana Ubuntu Server i Ubuntu Desktop sense fixar-ne la versió; als exemples fem servir la 22.04, però podeu fer servir una LTS més nova.

**Noms.** Substitueix sempre `X`, `xxx` i `yyy` pels valors del teu grup. Els exemples de la teoria fan servir `asix.local`, però al projecte has de fer servir el domini de tercer nivell del PR1.

### Com s'avalua la RA1

La RA1 té 14 apartats que puntuen a la rúbrica, i cadascun val 0, 1 o 3 punts. En total són **42 punts**, i Moodle converteix els punts en una nota sobre 10 (*punts / 42 × 10*). Les files de la rúbrica sense punts són títols de secció: el que puntua són les files que hi ha a sota. Els detalls són a la pàgina [Avaluació](15-avaluacio.md).

| Nivell | Què vol dir |
|---|---|
| 3 punts | Funciona per a un client, aguanta un reinici i està documentat |
| 1 punt | Fet però incomplet o sense evidències |
| 0 punts | No fet o no verificable |

## Què has de lliurar

- Un diagrama de la topologia de la RA1 amb WS1, WC1, UD1 i US1, les xarxes i les adreces reals del grup.
- La taula de noms (FQDN) i adreces de cada màquina.

---
← Anterior · [Inici](README.md) · [Següent: a.1 →](01-a1-objectes.md)
