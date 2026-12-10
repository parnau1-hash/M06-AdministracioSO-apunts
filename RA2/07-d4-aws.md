[← Anterior: d.3](06-d3-proxmox.md) · [Inici](README.md) · [Següent: d.5 →](08-d5-isard.md)

# d.4 · Iniciar els serveis al núvol (AWS)

> **Què has de saber:** Instància EC2 amb IP fixa, ports mínims oberts i Apache2 habilitat.

A AWS tens una còpia d'**US1** en una instància **EC2** Ubuntu Server amb **Apache2**. Segons l'esquema: adreça IP pública fixa (IPv4, i IPv6 si en teniu), obertura només dels ports **SSH, HTTP i HTTPS**, Apache amb `mod_info`/`mod_status`, autenticació bàsica, carpeta privada amb *digest*, Webalizer i GoAccess, i certificat Let's Encrypt. Aquest apartat és **per a tothom**: no hi ha distinció dual.

### Les peces d'AWS

| Peça | Què és |
|---|---|
| **Instància EC2** | La màquina virtual |
| **AMI** | La imatge amb què es crea (Ubuntu Server) |
| **Grup de seguretat** | Tallafoc amb estat associat a la instància |
| **Elastic IP** | Adreça IPv4 pública **fixa**. Sense ella, la IP pública canvia cada vegada que atures i engegues la instància |
| **Parell de claus** | Fitxer `.pem` per entrar per SSH |
| **VPC, subxarxa, ACL** | La xarxa virtual on viu la instància |

### Engegar el servei

1. **Consola d'AWS → EC2 → Instàncies**: la instància ha d'estar *Running*.
2. **Elastic IP**: *EC2 → Elastic IPs → Allocate* i després *Associate* a la instància.
3. **Grup de seguretat**, regles d'entrada:

| Tipus | Port | Origen | Per què |
|---|---|---|---|
| SSH | 22 | **Només la IP del centre o la vostra** | Administració |
| HTTP | 80 | 0.0.0.0/0 i ::/0 | Web |
| HTTPS | 443 | 0.0.0.0/0 i ::/0 | Web segura |

4. Entra i habilita Apache:

```bash
chmod 600 clau.pem
ssh -i clau.pem ubuntu@<ELASTIC_IP>
sudo apt-get update && sudo apt-get install -y apache2
sudo systemctl enable --now apache2
systemctl status apache2 --no-pager
ps -o pid,ppid,user,cmd -C apache2
sudo ss -tlpn | grep -E ':80|:443'
sudo ufw status                      # si està actiu, ha de permetre 22, 80 i 443
```

**Hi ha dos tallafocs** entre Internet i el teu Apache: el **grup de seguretat** d'AWS i el de la mateixa VM (`ufw`). Si la web no respon, revisa'ls tots dos.

### Terraform (opcional)

L'esquema esmenta **Terraform** per crear la instància amb codi, igual que Vagrant ho fa al portàtil. Si el feu servir, lliureu el fitxer `.tf` i la sortida de `terraform plan` i `terraform apply`, sense les claus d'accés.

### Costos i seguretat

- **Stop** atura la instància (es pot tornar a engegar). **Terminate** l'**esborra** per sempre: compte.
- Atura la instància quan no la facis servir. Les adreces IPv4 públiques, incloses les Elastic IP, tenen cost.
- El fitxer `.pem` no es puja mai a cap repositori ni surt a la memòria.

**Errors habituals.** No tenir Elastic IP i que el DNS apunti a una IP vella. Falta la regla d'HTTP o només hi ha la d'IPv4. SSH obert a tot Internet. `ufw` actiu sense permetre el port 80.

## Què has de lliurar

- Captura de la consola: instància *Running*, Elastic IP associada i regles d'entrada del grup de seguretat.
- `systemctl status apache2` i `ss -tlpn` per SSH, amb el PID i els processos d'Apache.
- Si feu servir Terraform, el fitxer `.tf` sense secrets.

---
[← Anterior: d.3](06-d3-proxmox.md) · [Inici](README.md) · [Següent: d.5 →](08-d5-isard.md)
