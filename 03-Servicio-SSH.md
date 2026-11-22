# 03 - Servicio de Administración Remota (OpenSSH)

## Objetivo
Asegurar el acceso administrativo remoto mediante el cambio del puerto predeterminado (`22`) al puerto personalizado **`2222/TCP`** y el bloqueo de inicio de sesión directo como `root`.

## Endurecimiento Aplicado (`/etc/ssh/sshd_config`)
* `Port 2222`
* `PermitRootLogin no`
* `AllowUsers arevalo`

## Registro en SELinux y Firewalld
* `semanage port -a -t ssh_port_t -p tcp 2222`
* `firewall-cmd --add-port=2222/tcp --permanent && firewall-cmd --reload`
* `systemctl restart sshd`

### Evidencia 4: Conexión Remota Exitosa vía `ssh.arevalo.lab` (Puerto 2222)
![Sesión SSH en Puerto 2222](https://raw.githubusercontent.com/davidarevalo-ske/infraestructura-linux-arevalo/main/04_ssh_2222.png)