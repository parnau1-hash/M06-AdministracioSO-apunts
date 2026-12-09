[← Anterior: g.1](09-g1-sessio-windows.md) · [Inici](README.md) · [Següent: h.1 →](11-h1-client-windows.md)

# g.2 · Iniciar sessió amb un compte del domini (Linux)

> **Què has de saber:** realmd, SSSD, PAM i mkhomedir a UD1.

Un equip Linux també pot fer servir l'Active Directory per autenticar els usuaris. A Ubuntu es fa amb tres peces:

- **realmd** (`realm`): descobreix el domini i hi uneix l'equip.
- **SSSD**: és el dimoni que, cada cop que algú inicia sessió, pregunta a l'AD qui és l'usuari (LDAP) i comprova la contrasenya (Kerberos). També guarda una memòria cau.
- **PAM** amb **mkhomedir**: crea automàticament la carpeta personal (`/home/...`) el primer cop que un usuari del domini entra.

```mermaid
flowchart LR
    L["Login a UD1<br/>usuari@grupX.xxx.yyy"] --> PAM["PAM"]
    PAM --> SSSD["SSSD"]
    SSSD -- "LDAP 389: qui és?" --> WS1["WS1"]
    SSSD -- "Kerberos 88: contrasenya" --> WS1
    PAM --> MK["mkhomedir<br/>crea /home/..."]
```

Abans de començar, UD1 ha de tenir **WS1 com a DNS** i l'**hora sincronitzada**. Després:

```bash
resolvectl status ; timedatectl
sudo apt install -y sssd-ad sssd-tools realmd adcli
sudo realm -v discover grupX.xxx.yyy
sudo realm join -v -U Administrator grupX.xxx.yyy
sudo pam-auth-update --enable mkhomedir
getent passwd usuari@grupX.xxx.yyy
id usuari@grupX.xxx.yyy
```

Finalment, tanca la sessió i **entra a UD1 a la pantalla gràfica** amb `usuari@grupX.xxx.yyy`. També ho pots provar a la consola amb `su - usuari@grupX.xxx.yyy`.

**Errors habituals.** `realm discover` no troba res perquè el DNS no és WS1; `realm join` falla per hora desfasada; l'usuari es resol però no es crea el `/home` perquè falta mkhomedir; `sssd.conf` amb permisos diferents de 0600.

## Què has de lliurar

- La configuració prèvia (DNS i hora) i la unió amb `realm`.
- `getent` o `id` d'un usuari del domini i la seva carpeta personal creada.
- Una captura de la sessió gràfica a UD1 amb el compte del domini.

---
[← Anterior: g.1](09-g1-sessio-windows.md) · [Inici](README.md) · [Següent: h.1 →](11-h1-client-windows.md)
