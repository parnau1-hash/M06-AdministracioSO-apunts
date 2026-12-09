[← Anterior: f.1](08-f1-cerques.md) · [Inici](README.md) · [Següent: g.2 →](10-g2-sessio-linux.md)

# g.1 · Iniciar sessió amb un compte del domini (Windows)

> **Què has de saber:** Autenticació centralitzada, Kerberos, sessió remota al DC i local a WC1.

L'avantatge principal d'un domini és l'**autenticació centralitzada**: un usuari té un sol compte, guardat a WS1, i el pot fer servir a qualsevol equip del domini. Qui comprova la contrasenya és el controlador de domini, amb el protocol **Kerberos** (port 88).

Kerberos funciona amb **tiquets**. En iniciar sessió, el client demana al DC (que fa de KDC) un tiquet inicial anomenat **TGT**. Després, amb aquest TGT, demana tiquets de servei (**TGS**) per a cada recurs que fa servir, sense tornar a enviar la contrasenya. Com que els tiquets porten l'hora, **els rellotges no poden diferir més de 5 minuts**.

```mermaid
sequenceDiagram
    participant U as WC1 (usuari)
    participant KDC as WS1 (KDC)
    participant S as Servei (p. ex. SYSVOL)
    U->>KDC: AS-REQ (usuari, prova de contrasenya)
    KDC-->>U: TGT
    U->>KDC: TGS-REQ (TGT + servei)
    KDC-->>U: tiquet de servei
    U->>S: accés amb el tiquet
```

A g.1 has de demostrar dues coses:

1. **Sessió remota al DC** amb un compte del domini (RDP a WS1).
2. **Sessió local a WC1** amb un compte del domini: a la pantalla d'inici, tria *Un altre usuari* i escriu `GRUPX\usuari` o `usuari@grupX.xxx.yyy`.

Un cop dins, demostra que és un compte del domini i qui t'ha autenticat:

```bat
whoami
echo %USERDOMAIN% %LOGONSERVER%
klist
nltest /sc_query:grupX.xxx.yyy
```

Compte: si WS1 està apagat, WC1 et pot deixar entrar amb les **credencials en memòria cau**. Per això cal mostrar `LOGONSERVER` i els tiquets de `klist`.

**Errors habituals.** Entrar amb un compte local amb el mateix nom; desfasament horari; contrasenya caducada o que s'ha de canviar en el primer inici.

## Què has de lliurar

- La sessió RDP a WS1 amb un compte del domini.
- La sessió local a WC1 amb un compte del domini i la sortida de `whoami`, `%LOGONSERVER%` i `klist`.

---
[← Anterior: f.1](08-f1-cerques.md) · [Inici](README.md) · [Següent: g.2 →](10-g2-sessio-linux.md)
