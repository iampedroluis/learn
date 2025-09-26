![[Pasted image 20250528153234.png | 200]]

[Documentacion Odoo](https://www.odoo.com/documentation/18.0/es_419/)
# Archivos:
## odoo.conf
*este archivo se crea en la carpeta de odoo_conf de la raiz del proyecto*
Es el **archivo de configuración principal** de Odoo.  
Define cómo se comporta la instancia: rutas, puertos, módulos, base de datos, etc.

Este archivo permite lanzar Odoo con una configuración personalizada sin tener que escribir todos los parámetros en la línea de comandos cada vez.
### ¿Para qué sirve?
Configura cosas como:
- Puerto de acceso a Odoo.
- Nombre y usuario de la base de datos.
- Ruta de los módulos personalizados (`addons_path`).
- Nivel de logs y su ubicación.
- Ruta del archivo de logs.
- Activar modo desarrollador, entre otros.

**EJEMPLO:**
```conf
[options]
; Puerto en el que se ejecuta Odoo
xmlrpc_port = 8069

; Nombre de la base de datos
db_name = nombre_de_tu_bbdd

; Usuario y contraseña de la base de datos
db_user = odoo
db_password = odoo

; Ruta a los módulos (pueden ser múltiples, separados por coma)
addons_path = /ruta/odoo/odoo/addons,/ruta/mi_proyecto/dev_addons

; Ruta del archivo de logs
logfile = /ruta/mi_proyecto/logs/odoo.log

; Nivel de detalle de los logs
log_level = info

```

