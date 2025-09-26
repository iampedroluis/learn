![[97_Docker_logo_logos-512.webp | 100]]
# Que es? 
Es una plataforma que permite crear, ejecutar y administrar **contenedores**.  
Un contenedor es como una **mini máquina virtual** pero mucho más ligera: contiene todo lo necesario para que una aplicación funcione (código, dependencias, librerías, etc.), sin afectar el sistema principal.

[Documentacion Docker](https://docs.docker.com)
# Para que sirve? 
Sirve para:
- Ejecutar aplicaciones de forma aislada.
- Evitar problemas de "en mi máquina funciona y en la tuya no".
- Simular entornos de producción en tu PC.
- Probar proyectos sin instalar nada en tu sistema directamente.
- Automatizar despliegues.

###### Ejemplo típico:
En lugar de instalar PostgreSQL o Odoo en tu sistema, puedes correrlos en contenedores Docker, con solo un comando y sin ensuciar tu entorno.

# Descargar Docker:

[Web Docker Desktop](https://www.docker.com/products/docker-desktop/)

Seleccionar la opcion del S.O en este caso Windows, 


# MODO DE USO

para ejecutar Docker y que funcione primero vamos a abrir el [[WSL 2]] y luego abrimos el docker desktop

revisar que Docker desktop este corriendo ya que se puede cerrar la interfaz y al hacerle doble clic al acceso directo no abra, ya que esta corriendo en segundo plano, para eso fijarse en la barra de inicio si esta la ballena
![[Pasted image 20250528152544.png | 250]]


# COMANDOS

algunos comandos de docker que se van a utilizar son los siguientes 

```bash
docker --version
```

o

```bash
docker version
```

sirve para ver que version de docker se  instalo o se tiene instalada

![[Pasted image 20250528152928.png | 450]]


🔨 1. **Build + Up (inicial o si hiciste cambios en Dockerfile)**
```bash
docker-compose up --build
```
Este comando:
- Reconstruye las imágenes si hiciste cambios en el `Dockerfile`.
- Levanta los contenedores.

🆙 2. **Levantar sin rebuild (más rápido)**
```bash
docker-compose up
```
Esto solo inicia los contenedores **usando la imagen ya construida**. Úsalo cuando **no cambiaste el Dockerfile ni las dependencias**.

> ✅ **¿Tengo que siempre hacer `--build`?**  
> **No. Solo cuando cambias el Dockerfile o los archivos/copias que usa el build.**

🔻 **Bajar los contenedores**:
1. **Detener los servicios**
```bash
docker-compose down
```
Esto:
- Detiene y elimina los contenedores.
- **No borra los volúmenes** por defecto.
2. **Bajar y borrar volúmenes (DB, pgAdmin, etc.)**
```bash
docker-compose down -v
```

**Ver los contenedores en ejecución:**
```bash
docker ps
```

# Archivos:
## docker-compose.yml
Es un **archivo de configuración** que define y orquesta múltiples contenedores Docker como un solo servicio, se crea en la raíz del proyecto
![[Pasted image 20250528164407.png | 250]]
Se escribe en formato **YAML** y permite levantar fácilmente aplicaciones completas (por ejemplo, [[Odoo]] + PostgreSQL) con un solo comando.
### ¿Para qué sirve?
- Define servicios como: Odoo, PostgreSQL, Redis, etc.
- Configura puertos, volúmenes, variables de entorno, dependencias, etc.
- Permite levantar todo con un solo comando:
	```bash
		docker-compose up
	```

### Partes de un docker-compose.yml

🔢 `version: '3.1'`
Indica la **versión del formato** del archivo `docker-compose.yml`, **no es la versión de Docker**.  
Cada versión permite ciertas características. `3.1` es una versión estable y compatible con la mayoría de entornos.

 📦 `image:`

Especifica la **imagen de Docker** que se va a usar para crear el contenedor.

```yaml
image: postgres:13    # Imagen oficial de PostgreSQL versión 13
image: odoo:16         # Imagen oficial de Odoo versión 16
```

📁 `volumes:`

Los volumes sirven para la persintencia de datos, quiere decir que va a almacenar los datos en tu local y tambien va a hacer un linkeo de tu carpeta donde vas a estar desarrollando modulos de odoo a la carpeta de addons de odoo

**Volumen montado desde tu proyecto** (ruta local):
```yaml
./dev_addons:/mnt/extra-addons
```
→ Lo que tengas en `dev_addons` en tu carpeta local, estará dentro del contenedor en `/mnt/extra-addons`.

**Volumen nombrado (almacenamiento interno de Docker)**:
```yaml
- odoo_db_data:/var/lib/postgresql/data
```
→ Docker crea un volumen interno llamado `odoo_db_data` donde se guardan los datos de Postgres.

⛓️ `depends_on:`
Define qué contenedores deben iniciarse **antes** del actual.
```yaml
odoo:
  depends_on:
    - db
```
→ Significa: _Primero inicia `db` (Postgres), luego `odoo`._

Esto es importante porque Odoo necesita que la base de datos esté lista antes de arrancar.


❓ ¿Por qué hay más de un `volumes:`?
Porque se pueden usar **volúmenes en dos contextos diferentes**:

 **Dentro de cada servicio (para montar archivos)** (LINKEAR):
 ```yaml
 volumes:
  - ./logs:/var/log/odoo
  - ./dev_addons:/mnt/extra-addons
```
**Al final del archivo (para declarar volúmenes nombrados)** (CREAR):
```yaml
volumes:
  odoo_db_data:
```
*Esto indica a Docker que cree un volumen persistente llamado `odoo_db_data`.*

==*los volumes son carpetas que se van a crear dentro del contenedor para después dentro de la imagen decirle que guarde allí cosas*==


## Dockerfile 

Un **Dockerfile** es un archivo de texto que contiene una serie de instrucciones que Docker usa para construir una imagen personalizada.  
Esencialmente, define **qué software se instalará y cómo se comportará un contenedor al ejecutarse**.

este archivo docker se crea en la raiz del proyecto

Ejemplo Dockerfile
```dockerfile
# Imagen base: se utiliza una imagen oficial de Python con Debian Bullseye
FROM python:3.12-bullseye

# Directorio de trabajo dentro del contenedor
WORKDIR /app

# Copiar los archivos de la app local al contenedor
COPY . /app

# Instalar dependencias necesarias, incluyendo debugpy para debugging remoto
RUN pip install --no-cache-dir -r requirements.txt && \
    pip install --no-cache-dir debugpy

# Exponer el puerto que usará debugpy (5678)
EXPOSE 5678

# Comando que se ejecutará al iniciar el contenedor.
# Aquí arranca debugpy antes de lanzar la app
CMD ["python", "-m", "debugpy", "--listen", "0.0.0.0:5678", "--wait-for-client", "main.py"]
```

|Línea|Explicación|
|---|---|
|`FROM python:3.12-bullseye`|Usa como base una imagen oficial de Python con Debian.|
|`WORKDIR /app`|Define la carpeta principal dentro del contenedor.|
|`COPY . /app`|Copia el código fuente de tu proyecto local al contenedor.|
|`RUN pip install ...`|Instala dependencias de tu proyecto y `debugpy`.|
|`EXPOSE 5678`|Informa a Docker que este contenedor usará el puerto 5678 para depuración.|
|`CMD [...]`|Ejecuta la app usando `debugpy`, escuchando conexiones para depuración remota.|
