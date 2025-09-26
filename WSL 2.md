![[ubuntu-logo-vector.svg | 100]]
# Que es? 
Es un subsistema de Windows que permite correr una distribución de Linux directamente en Windows, sin necesidad de una máquina virtual completa. Es ligero y rápido. Se pueden ejecutar comandos de Linux y usar herramientas como [[Docker]].
[Documentacion WSL](https://learn.microsoft.com/es-es/windows/wsl/)
# Para que Sirve?
Sirve para trabajar en un entorno Linux desde Windows, ideal para desarrollo de software que necesita herramientas o entornos Linux (como Python, PostgreSQL u Odoo).  
Permite:
- Usar comandos Linux.
- Instalar y usar PostgreSQL fácilmente.
- Correr proyectos que requieren entorno Linux (como Odoo).
- Mantener el sistema Windows más limpio.
### Instalación WSL:

-1 Abrir **PowerShell como Administrador**.

1. Opcion 1: 
	1. `Win + R`  → escribir `powershell` → Enter 
	2. ![[Pasted image 20250528115425.png]]
2. Opcion 2: 
	1. Buscar "PowerShell" en el menu de inicio → ejecutar como administrador
	2. ![[Pasted image 20250528115450.png]]


Una vez que se tenga abierta la terminal ejecutar el siguiente comando:

```bash
wsl --install
```


🔧 Este comando instala WSL 2 por defecto y descarga Ubuntu como distro base. Luego de reiniciar, se termina la instalación.

![[Pasted image 20250528114518.png]]
![[Pasted image 20250528114731.png]]

### Descargar la Terminal de Ubuntu

Para tener un mejor manejo visual y directo de WSL2:

1. Abrir la **Microsoft Store**.
    
2. Buscar **Ubuntu**.
    
3. Descargar e instalar la aplicación.
   
![[Pasted image 20250528115759.png]]
![[Pasted image 20250528115831.png]]


> [!NOTE] Recordatorio
>Cuando estás usando WSL, estás dentro de una "máquina virtual ligera" (distro Linux). Todo lo que instales como [[Docker]], Python, PostgreSQL, etc., **se ejecutará y guardará dentro de esa máquina virtual**, **no en Windows**.
>
🔸 **Recomendación**: Instala todo lo que vayas a usar (Python, [[Docker]], Postgres, etc.) **dentro de WSL**, no en Windows, para evitar conflictos de rutas, puertos o versiones.





# COMANDOS

```bash
mkdir
```
*se utiliza para crear nuevas carpetas*

```bash
cd
```
*se utiliza para cambiar entre directorios*

```bash
clear
```
*se utiliza para limpiar la consola*

```bash
tail -f odoo.log
```
*Para ver los logs que se van escribiendo en el archivo `odoo.log`* 