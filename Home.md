# Documentación Técnica: Infraestructura de Servicios de Red (`arevalo.lab`)

**Autor:** David Alejandro Arevalo Zeas  
**Sistema Operativo:** CentOS Stream 10 (`srv-arevalo`)  
**Topología de Red:** Adaptador Puente (`192.168.18.0/24`)  

## Parámetros de Red e Identidad

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Hostname (FQDN)** | `srv-arevalo.arevalo.lab` |
| **Interfaz de Red** | `enp0s3` |
| **Dirección IPv4 Servidor** | `192.168.18.248/24` |
| **Puerta de Enlace** | `192.168.18.1` |
| **Servidor DNS Primario** | `192.168.18.248` |

### Evidencia de Configuración Base de Red
![Configuración de Red y Hostname](https://raw.githubusercontent.com/davidarevalo-ske/infraestructura-linux-arevalo/main/01_red_dns.png)

---

## Índice de Módulos Documentados

* [[01-Servicio-DNS]] — Implementación de servidor autoritativo BIND (`named`).
* [[02-Servicio-Web]] — Despliegue de servidor web Apache (`httpd`) con interfaz interactiva y SELinux.
* [[03-Servicio-SSH]] — Endurecimiento de OpenSSH en puerto `2222/TCP`.
* [[04-Seguridad-y-Troubleshooting]] — Políticas de Firewalld, SELinux, respaldos y resolución de fallos.