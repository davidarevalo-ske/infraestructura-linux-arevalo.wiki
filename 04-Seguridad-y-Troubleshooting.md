# 04 - Seguridad Perimetral, Respaldos y Troubleshooting

## Auditoría de Seguridad y Respaldos
Antes de aplicar modificaciones sobre los archivos críticos de configuración (`named.conf`, `httpd.conf`, `sshd_config`), se generaron copias de respaldo con marca de tiempo en `/root/backups_interciclo/`. El sistema opera con **SELinux en modo `Enforcing`** y **Firewalld** restringiendo el tráfico únicamente a `dns`, `http` y `2222/tcp`.

### Evidencia 5: Respaldos, SELinux Enforcing y Reglas Activas de Firewalld
![Seguridad y Respaldos](https://raw.githubusercontent.com/davidarevalo-ske/infraestructura-linux-arevalo/main/05_seguridad_backups.png)

---

## Incidentes Resueltos (Troubleshooting)

1. **Adaptación de subred doméstica (`192.168.18.0/24`):** Al trasladar el entorno virtual a la red residencial, se renovó la concesión de red en `enp0s3` (`192.168.18.248`) y se actualizaron los registros `A` y directivas de escucha en BIND (`/etc/named.conf` y `/var/named/arevalo.lab.zone`).
2. **Prioridad IPv6 en cliente Windows:** Windows priorizaba servidores DNS IPv6 del router doméstico sobre el servidor DNS IPv4 local, provocando fallos de resolución (`NXDOMAIN`). Se resolvió deshabilitando temporalmente el enlace `ms_tcpip6` en el adaptador Wi-Fi y vaciando la caché (`ipconfig /flushdns`).
3. **Etiquetado SELinux en contenido web:** Se ejecutó `restorecon -Rv /var/www/html/` para garantizar que `index.html` conservara el tipo `httpd_sys_content_t` requerido por Apache bajo SELinux `Enforcing`.