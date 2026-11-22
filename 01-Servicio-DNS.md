# 01 - Servicio de Resolución de Nombres (BIND / `named`)

## Objetivo
Implementar un servidor DNS autoritativo local para la zona directa **`arevalo.lab`**, permitiendo resolver los nombres de host de la infraestructura sin depender de archivos `hosts` locales.

## Registros Configurados (`/var/named/arevalo.lab.zone`)

| Nombre | Tipo | Valor / Destino | Propósito |
| :--- | :--- | :--- | :--- |
| `@` | `NS` | `ns1.arevalo.lab.` | Servidor de nombres autoritativo |
| `ns1` | `A` | `192.168.18.248` | Registro del servidor DNS |
| `www` | `A` | `192.168.18.248` | Registro del servidor Web Apache |
| `ssh` | `A` | `192.168.18.248` | Registro para administración remota SSH |

## Comandos de Validación y Despliegue
```bash
named-checkconf
named-checkzone arevalo.lab /var/named/arevalo.lab.zone
systemctl enable --now named
firewall-cmd --add-service=dns --permanent && firewall-cmd --reload