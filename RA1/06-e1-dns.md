[← Anterior: d.2](05-d2-programari-gpo.md) · [Inici](README.md) · [Següent: e.3 →](07-e3-sessions-remotes.md)

# e.1 · Integrar el DNS amb l'Active Directory

> **Què has de saber:** Registres SRV, zona _msdcs, delegació i reenviador entre US1 i WS1.

**Sense DNS no hi ha Active Directory.** Els clients no busquen el controlador de domini pel nom sinó preguntant al DNS per uns registres especials de tipus **SRV**, com `_ldap._tcp.dc._msdcs.grupX.xxx.yyy` o `_kerberos._tcp.grupX.xxx.yyy`. El DC els registra automàticament (ho fa el servei Netlogon) a la zona del domini i a la zona `_msdcs`.

Al PR1 hi ha dos servidors DNS que han de col·laborar:

- **US1** és l'autoritat del domini pare (`xxx.yyy`). Perquè la resta del món trobi `grupX.xxx.yyy`, US1 hi ha de tenir una **delegació**: uns registres **NS** que diuen "d'aquest subdomini, pregunta a WS1", i un registre A amb l'adreça de WS1 (*glue*).
- **WS1** és l'autoritat del subdomini `grupX.xxx.yyy`. Per a tot el que no és seu (noms d'Internet o del domini pare) fa servir **US1 com a reenviador**.

```mermaid
sequenceDiagram
    participant UD1 as UD1 / WC1
    participant WS1 as WS1 (DNS grupX.xxx.yyy)
    participant US1 as US1 (DNS xxx.yyy)
    UD1->>WS1: SRV _ldap._tcp.dc._msdcs.grupX.xxx.yyy ?
    WS1-->>UD1: ws1.grupX.xxx.yyy:389 (autoritat)
    UD1->>WS1: www.exemple.cat ?
    WS1->>US1: reenvia la consulta
    US1-->>WS1: resposta
    WS1-->>UD1: resposta
    Note over US1,WS1: US1 delega grupX.xxx.yyy a WS1 (registres NS)
```

Els **clients** (WC1 i UD1) han de tenir **WS1 com a únic servidor DNS**. Si tenen un DNS extern, no trobaran el domini.

Comprovacions des de diversos nodes:

```powershell
# A WS1
Get-DnsServerZone
Get-DnsServerForwarder
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.grupX.xxx.yyy -Server <IP_WS1>
dcdiag /test:DNS /v
```

```bash
# A US1
dig @<IP_US1> NS grupX.xxx.yyy
dig @<IP_WS1> SRV _ldap._tcp.dc._msdcs.grupX.xxx.yyy
# A UD1
resolvectl status
resolvectl query ws1.grupX.xxx.yyy
```

**Errors habituals.** Provar només des de WS1; oblidar el reenviador; delegació a US1 sense el registre A de WS1; clients amb el DNS del router.

## Què has de lliurar

- Les zones de WS1, els registres SRV i el reenviador cap a US1.
- La delegació NS configurada a US1.
- La resolució d'un registre SRV des de **dos nodes com a mínim** (per exemple WC1 i UD1) i des d'US1.

---
[← Anterior: d.2](05-d2-programari-gpo.md) · [Inici](README.md) · [Següent: e.3 →](07-e3-sessions-remotes.md)
