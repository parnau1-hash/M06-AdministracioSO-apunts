[← Anterior: a.3](04-a3-claus-ansible.md) · [Inici](README.md) · [Següent: c.1 →](06-c1-eines-del-so.md)

# b.1 · Serveis orientats a sessió i no orientats a sessió

> **Què has de saber:** Classificar tots els serveis de xarxa del projecte segons si mantenen una sessió amb estat o funcionen per petició-resposta, i justificar-ho.

**Què demana la rúbrica:** *classifica els diferents serveis de xarxa emprats en el projecte, especificant si són orientats a sessió o no.* Aquest apartat val **0 o 1 punt** (fet o no fet).

## El criteri

Pregunta't: **el servidor recorda alguna cosa de mi entre dues peticions?**

- **Sí** → orientat a sessió: hi ha un inici (autenticació), un estat que dura (directori actual, escriptori obert, fitxers oberts) i un final (logout).
- **No** → no orientat a sessió: cada petició porta tot el que cal i el servidor respon i oblida.

No ho decideix TCP o UDP. HTTP és TCP i no té sessió; NFSv4 manté estat al servidor (fitxers oberts, bloquejos) i NFSv3 no.

## Taula de referència

Fes-la amb **els serveis que tu has fet servir** a tot el PR1. Aquesta és orientativa:

| Servei | Port | Orientat a sessió | Justificació |
|---|---|---|---|
| SSH / sftp | 22/TCP | Sí | Autenticació, canal interactiu i estat (directori, entorn) fins al logout |
| RDP | 3389 | Sí | Sessió gràfica amb estat al servidor; es pot desconnectar i reprendre |
| noVNC / SPICE (consoles de Proxmox) | 8006 (dins HTTPS) | Sí | Connexió contínua a la pantalla de la VM |
| PowerShell Remoting | 5985 | `Enter-PSSession`: sí · `Invoke-Command`: no | La sessió interactiva manté l'estat; l'ordre puntual s'executa i acaba |
| HTTP/HTTPS (Apache, NGINX, web de Proxmox, TrueNAS) | 80, 443, 8006 | No | Cada petició és independent; les «sessions» web són galetes de l'aplicació |
| API REST de Proxmox | 8006 | No | Petició-resposta amb un testimoni |
| DNS | 53 | No | Pregunta-resposta sense estat (la transferència de zona AXFR és una excepció curta per TCP) |
| DHCP | 67/68 UDP | No | Missatges sense connexió (DORA) |
| TFTP (iPXE, FOG) | 69/UDP | No | Transferència simple, sense autenticació ni sessió |
| NFSv4 (TrueNAS) | 2049 | Sí | El servidor guarda l'estat dels fitxers oberts i dels bloquejos |
| iSCSI (TrueNAS) | 3260 | Sí | L'iniciador obre una sessió amb el destí i la manté |
| LDAP / Kerberos (AD) | 389 / 88 | LDAP: sí, mentre dura el *bind* · Kerberos: no | LDAP manté la connexió autenticada; Kerberos dona tiquets per petició |
| SNMP / Zabbix agent | 161 / 10050 | No | Consultes puntuals |
| IPMI (RMCP+) | 623/UDP | No (consultes) · la consola KVM sí | Les ordres `ipmitool` són puntuals |

## Errors habituals

- Classificar per TCP/UDP.
- Deixar-se els serveis que no són d'accés remot (DNS, DHCP, TFTP, NFS...): la rúbrica diu **tots** els serveis de xarxa del projecte.
- No posar cap justificació.

## Què has de lliurar

- La taula amb **tots** els serveis de xarxa del teu projecte, el port, si són orientats a sessió i una justificació per fila.

---
[← Anterior: a.3](04-a3-claus-ansible.md) · [Inici](README.md) · [Següent: c.1 →](06-c1-eines-del-so.md)
