
docker-compose.yml
```yaml
version: '3.8'

  

services:

  db:

    image: postgres:15-bullseye

    restart: always

    container_name: odoo18-db

    environment:

      POSTGRES_USER: odoo

      POSTGRES_PASSWORD: odoo

      POSTGRES_DB: postgres

    volumes:

      - db_data:/var/lib/postgresql/data

    ports:

      - "5432:5432"

  

  odoo-18:

    build:

      context: .

      dockerfile: Dockerfile

    container_name: odoo18

    depends_on:

      - db

    tty: true

    stdin_open: true

    volumes:

      - ./odoo:/home/bo/odoo

      - ./config-odoo:/etc/odoo

      - ./dev-addons:/home/bo/extra-addons

      - ./log:/var/log/odoo

    ports:

      - "8069:8069"

      - "5678:5678"

    environment:

      AUTOINSTALL: "YES"

    extra_hosts:

      - "host.docker.internal:host-gateway"

  

  pgadmin:

    image: dpage/pgadmin4

    container_name: odoo18-pgadmin

    depends_on:

      - db

    environment:  

      PGADMIN_DEFAULT_EMAIL: admin@admin.com

      PGADMIN_DEFAULT_PASSWORD: admin

    ports:

      - "5050:80"

    volumes:

      - pgadmin_data:/var/lib/pgadmin

  

volumes:

  db_data:

  pgadmin_data:
```

dockerfile
```text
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
