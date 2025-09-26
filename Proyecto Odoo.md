
Estructura de Proyecto Odoo (Desarrollo)

Para iniciar el proyecto odoo comencemos creando carpetas:

### 📁 Carpeta raíz del proyecto

Primero, se crea una carpeta principal que contendrá todo el desarrollo del proyecto. Puedes nombrarla como quieras (por ejemplo: `mi_proyecto_odoo`).

## Crear Carpeta:

en tu terminal de WSL2 ingresa las siguientes lineas de comando  por separado
[[WSL 2#COMANDOS]]

```bash
mkdir nombre_de_la_carpeta
cd nombre_de_la_carpeta
```

## Dentro de la carpeta principal, crear las siguientes subcarpetas:

📁 odoo_conf
     ↳ Aquí va el archivo de configuración: odoo.conf

📁 dev_addons
     ↳ Aquí se colocarán los módulos personalizados que se van a desarrollar.

📁 logs
     ↳ Aquí se almacenarán los logs que genere Odoo.

Para realizar esto puedes utilizar la siguiente linea de comandos que creara las carpetas 
```bash
mkdir odoo_conf dev_addons logs
```

## Clonar el repositorio de Odoo

Dentro de la carpeta raíz del proyecto, clona el repositorio oficial de Odoo community o Enterprise dependiendo cual se va a utilizar y tambien la version

###### Recomendación: usar SSH

```bash
git clone git@github.com:odoo/odoo.git
```
*repositorios odoo community*
## Crear odoo.conf
este archivo odoo.conf se crea dentro de la carpeta odoo_conf de la raiz del proyecto
[[Odoo#odoo.conf]]

odoo.conf utilizado para levantar el proyecto:
![[odoo.conf]]


## Crear docker-compose.yml
este archivo docker-compose.yml se creara en la raiz del proyecto
[[Docker#docker-compose.yml]]

docker-compose.yml utilizado para levantar el proyecto
![[docker-compose.yml]]


## Crear el Dockerfile
Este Dockerfile se va a crear porque se tiene que hacer debug y para eso necesitamos instalar dentro del contenedor la libreria de python **debugpy** 

dockerfile utilizado para levantar el proyecto

```dockerfile
FROM --platform=linux/amd64 python:3.12-bullseye

  

ARG ODOO_VERSION=18.0

ARG AUTOINSTALL

ENV AUTOINSTALL=$AUTOINSTALL

  

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

ENV LANG C.UTF-8

  

RUN apt-get update && apt-get upgrade -y && apt-get install -y curl

  

RUN curl https://raw.githubusercontent.com/odoo/odoo/${ODOO_VERSION}/debian/control > /tmp/control && \

    sed -n '/^Depends:/,/^[A-Z]/p' "/tmp/control" | \

    awk '/^ [a-z]/ { gsub(/,/,"") ; gsub(" ", "") ; print $NF }' | sort -u | \

    DEBIAN_FRONTEND=noninteractive xargs apt-get install -y --no-install-recommends

  

RUN apt-get install -y --no-install-recommends \

    ca-certificates npm node-less xz-utils swig python3-dev libldap2-dev libsasl2-dev && \

    curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.bullseye_amd64.deb && \

    echo '9df8dd7b1e99782f1cfa19aca665969bbd9cc159 wkhtmltox.deb' | sha1sum -c - && \

    apt-get install -y ./wkhtmltox.deb

  

RUN npm install -g rtlcss

  

RUN python3 -m pip install --upgrade pip setuptools debugpy \

    pytest==7.4.4 pytest-cov==4.1.0 pytest-odoo \

    phonenumbers google-auth

  

RUN curl https://raw.githubusercontent.com/odoo/odoo/${ODOO_VERSION}/requirements.txt > /tmp/requirements.txt && \

    pip3 install -r /tmp/requirements.txt

  

RUN sed -i "s/\(CipherString *= *\).*/\1DEFAULT@SECLEVEL=1 /" "/etc/ssl/openssl.cnf"

  

COPY ./entrypoint.sh /

RUN chmod +x /entrypoint.sh && \

    mkdir -p /home/bo /etc/odoo /var/lib/odoo

  

VOLUME ["/var/lib/odoo"]

EXPOSE 8069 5678

  

ENV ODOO_RC /etc/odoo/odoo.conf

ENV PYTHONPATH=/home/bo/odoo

  

ENTRYPOINT ["./entrypoint.sh"]

CMD python3 -m debugpy --listen 0.0.0.0:5678 /home/bo/odoo/odoo-bin -c /etc/odoo/odoo.conf
```

# Crear archivo entrypoint.sh
se crea este archivo.sh para que puedan instalarse los requerimientos que se van a utilizar

entrypoint.sh que se utiliza para el proyecto
```sh
#!/bin/bash

if [ "$AUTOINSTALL" = "YES" ]; then

  find /home/bo/extra-addons -name 'requirements.txt' 2>/dev/null | while read -r file; do

    echo "Instalando dependencias de: $file"

    pip3 install -r "$file"

  done

fi

  

exec "$@"
```
