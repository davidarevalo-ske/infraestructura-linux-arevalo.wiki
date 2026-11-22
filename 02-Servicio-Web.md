# 02 - Servicio Web HTTP (Apache / `httpd`)

## Objetivo
Desplegar el servidor web Apache escuchando en el puerto **`80/TCP`**, sirviendo una interfaz web interactiva personalizada con fines educativos bajo el dominio **`www.arevalo.lab`** y respetando el etiquetado obligatorio de SELinux.

## Configuración y Contextos SELinux
```bash
chmod 644 /var/www/html/index.html
restorecon -Rv /var/www/html/
ls -Z /var/www/html/index.html
systemctl enable --now httpd
firewall-cmd --add-service=http --permanent && firewall-cmd --reload