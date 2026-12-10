[← Anterior: g.1](14-g1-proves-heterogenies.md) · [Inici](README.md) · [Següent: i.1 →](16-i1-documentacio.md)

# h.1 · Xifratge de la informació transferida

> **Què has de saber:** Dir quins fluxos del projecte van xifrats i amb quin mecanisme, quins no, i per què no s'ha de transferir informació sense xifrar.

**Què demana la rúbrica:** *indica en quins casos utilitza mecanismes d'encriptació de la informació transferida en aquest projecte, quins són, i explica per què no transfereix la informació sense encriptar.*

## Per què xifrar

Per una xarxa compartida (l'aula, la wifi, Internet) qualsevol pot **capturar el trànsit** (`tcpdump`, Wireshark). Sense xifratge es veuen les **contrasenyes**, el contingut i les ordres, i algú es pot fer passar pel servidor (*man-in-the-middle*). El xifratge dona **confidencialitat** (no es llegeix), **integritat** (no es modifica) i, amb l'empremta o el certificat, **autenticitat** (el servidor és qui diu). Per això Telnet, FTP o rlogin s'han substituït per SSH, SFTP i TLS.

## Els fluxos del PR1

| Flux | Mecanisme | Com ho comproves |
|---|---|---|
| SSH a US1–US4, WS1, Proxmox, AWS; Ansible; `scp`/`sftp`; túnel de l'a.2 | **SSHv2**: intercanvi de claus (curve25519 o post-quàntic a les versions recents), xifratge simètric (chacha20-poly1305 o AES-GCM), empremta del servidor a `known_hosts` | `ssh -v` (algorismes negociats) · `ssh-keygen -lf` (empremta) |
| Escriptori remot a WS1 | **TLS** + **NLA** (CredSSP) | Certificat del servidor a `mstsc`/Remmina; NLA activat |
| PowerShell Remoting | **Kerberos** (al domini, xifra el contingut encara que vagi pel 5985) o TLS al 5986 | `Test-WSMan`; `winrm get winrm/config/service` (`AllowUnencrypted = false`) |
| Web de Proxmox (8006), TrueNAS, BMC, Portainer | **HTTPS (TLS)**, certificat autosignat | Certificat al navegador: emissor i empremta |
| Web d'AWS | **HTTPS** amb certificat **Let's Encrypt** vàlid | Cadenat del navegador |
| Consultes LDAP des d'UD1 | **Kerberos (GSSAPI)**: signat i xifrat | `ldapsearch -Y GSSAPI ...` funciona; l'autenticació simple per 389 queda rebutjada |
| RSAT (WC1 → WS1) | Kerberos (signatura i segellat de LDAP i RPC) | — |

## Els que no van xifrats (i per què s'accepten o com es protegeixen)

| Flux | Per què va en clar | Mitigació al PR1 |
|---|---|---|
| DNS (53) | Protocol clàssic sense xifratge | Xarxes internes; DNSSEC i DoT/DoH, al projecte 2 |
| DHCP (67/68) | Ha de funcionar abans que hi hagi IP | Només a la Host-Only; reserves per MAC |
| TFTP (69), arrencada per xarxa | iPXE i FOG el fan servir per carregar el primer fitxer | Només a la Host-Only; el que es baixa no té secrets |
| HTTP intern (Apache/NGINX d'US1–US2, FOG) | Webs de laboratori | Sense credencials pel 80; HTTPS on hi ha autenticació |
| NFS (`sec=sys`) cap al TrueNAS | NFSv4 sense Kerberos no xifra | Xarxa del CPD aïllada; `sec=krb5p` al projecte 2 |
| iSCSI | Sense IPsec no va xifrat | Xarxa d'emmagatzematge aïllada; CHAP per autenticar |
| IPMI | RMCP+ xifra parcialment | Xarxa de gestió aïllada; contrasenya canviada; `-I lanplus` |

**Prova pràctica (recomanada).** A US1, `sudo tcpdump -i any -A port 80` mentre fas `curl http://us2...`: veus el contingut. Fes el mateix amb el port 22 durant una sessió SSH: només soroll xifrat. És la millor manera d'explicar per què.

```bash
ssh -v apuig@192.168.6X.12 exit 2>&1 | grep -E "kex: algorithm|cipher|Server host key|Authenticated"
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub         # a US2: l'empremta que el client ha de veure
```

## Què has de lliurar

- La taula de fluxos xifrats (flux | mecanisme | comprovació) i la de fluxos en clar amb la justificació o la mitigació.
- Almenys **dues comprovacions** reals: `ssh -v` amb l'algorisme negociat i l'empremta, i el certificat de la web de Proxmox (o NLA a l'RDP).
- Recomanat: la captura de `tcpdump` d'un flux en clar comparat amb SSH.

---
[← Anterior: g.1](14-g1-proves-heterogenies.md) · [Inici](README.md) · [Següent: i.1 →](16-i1-documentacio.md)
