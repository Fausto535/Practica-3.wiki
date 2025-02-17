
![logo2](https://github.com/user-attachments/assets/bbdab278-4380-4598-afe7-116150f13bce)

# Resumen
* En esta práctica, se exploran las capacidades de AWK dentro de scripts de Bash para manejar y procesar datos textuales de manera eficiente. AWK es una herramienta poderosa para el procesamiento de texto y permite realizar operaciones complejas con comandos sencillos y directos.
# Introducción
* AWK es una herramienta esencial para cualquier administrador de sistemas o programador que trabaje con datos en archivos de texto. Su capacidad para realizar operaciones complejas de manera sencilla y eficiente lo convierte en una adición poderosa a cualquier conjunto de herramientas de scripting.
El Uso de AWK en Scripts de Bash amplifica su capacidad para automatizar tareas repetitivas y complejas. Los scripts que utilizan AWK pueden procesar rápidamente grandes volúmenes de datos, lo que es especialmente útil en entornos de administración de sistemas, desarrollo web y análisis de datos.
# Objetivos

### Objetivo General
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.

### Objetivos Específicos 
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.

# Desarrollo
## Script 1:

* Función para listar los usuarios existentes en el sistema

```
#!/bin/bash
function listar_usuarios() {
    echo "Usuarios del sistema:"
    cut -d: -f1 /etc/passwd
}
```

* Función para listar todos los grupos existentes en el sistema

```
function listar_grupos() {
    echo "Grupos del sistema:"
    cut -d: -f1 /etc/group
}
```
* Función para listar las terminales disponibles en el sistema

```
function listar_terminales() {
    echo "Terminales disponibles:"
    ls /dev/pts
    echo  "Shells validos en el sistema:"
    cat /etc/shells | sort | uniq
}
```
* Función para mostrar los grupos a los que pertenece un usuario

```
function grupos_usuario() {
    read -p "Ingrese el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos a los que pertenece $usuario:"
        groups "$usuario"
    else
        echo "Error: El usuario $usuario no existe."
    fi
}
```
* Función para mostrar los usuarios de un grupo

```
function usuarios_grupo() {
    read -p "Ingrese el nombre del grupo: " grupo
    if getent group "$grupo" &>/dev/null; then
        echo "Usuarios en el grupo $grupo:"
        getent group "$grupo" | awk -F: '{print $4}'
    else
        echo "Error: El grupo $grupo no existe."
    fi
}
```
* Función para mostrar toda la información disponible respecto a un usuario

```
function informacion_usuario() {
    read -p "Ingrese el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Información del usuario $usuario:"
        echo "Grupos:"
        groups "$usuario"
        echo "Terminal:"
        finger "$usuario" | grep -i terminal
        echo "Permisos:"
        sudo -l -U "$usuario"
        echo "Contraseña:"
        sudo chage -l "$usuario"
        cat /etc/passwd | grep fgallegos
    else
        echo "Error: El usuario $usuario no existe."
    fi
}
```
* Función del menú

```
function menu() {
    while true; do
        echo "Menú de opciones:"
        echo "1. Listar los usuarios existentes en el sistema"
        echo "2. Listar todos los grupos existentes en el sistema"
        echo "3. Listar las terminales disponibles en el sistema"
        echo "4. Mostrar los grupos a los que pertenece un usuario"
        echo "5. Mostrar los usuarios de un grupo"
        echo "6. Mostrar toda la información disponible respecto a un usuario"
        echo "7. Salir"
        read -p "Seleccione una opción: " opcion

        case $opcion in
            1) listar_usuarios ;;
            2) listar_grupos ;;
            3) listar_terminales ;;
            4) grupos_usuario ;;
            5) usuarios_grupo ;;
            6) informacion_usuario ;;
            7) echo "Saliendo..."; exit 0 ;;
            *) echo "Opción no válida, por favor intente de nuevo." ;;
        esac
    done
}
```
* Iniciar el menú

```
menu
```
* El script completo se verá de la siguiente manera:
```
#!/bin/bash
function listar_usuarios() {
    echo "Usuarios del sistema:"
    cut -d: -f1 /etc/passwd
}

function listar_grupos() {
    echo "Grupos del sistema:"
    cut -d: -f1 /etc/group
}

function listar_terminales() {
    echo "Terminales disponibles:"
    ls /dev/pts
    echo  "Shells validos en el sistema:"
    cat /etc/shells | sort | uniq
}

function grupos_usuario() {
    read -p "Ingrese el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos a los que pertenece $usuario:"
        groups "$usuario"
    else
        echo "Error: El usuario $usuario no existe."
    fi
}

function usuarios_grupo() {
    read -p "Ingrese el nombre del grupo: " grupo
    if getent group "$grupo" &>/dev/null; then
        echo "Usuarios en el grupo $grupo:"
        getent group "$grupo" | awk -F: '{print $4}'
    else
        echo "Error: El grupo $grupo no existe."
    fi
}

function informacion_usuario() {
    read -p "Ingrese el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Información del usuario $usuario:"
        echo "Grupos:"
        groups "$usuario"
        echo "Terminal:"
        finger "$usuario" | grep -i terminal
        echo "Permisos:"
        sudo -l -U "$usuario"
        echo "Contraseña:"
        sudo chage -l "$usuario"
        cat /etc/passwd | grep fgallegos
    else
        echo "Error: El usuario $usuario no existe."
    fi
}

function menu() {
    while true; do
        echo "Menú de opciones:"
        echo "1. Listar los usuarios existentes en el sistema"
        echo "2. Listar todos los grupos existentes en el sistema"
        echo "3. Listar las terminales disponibles en el sistema"
        echo "4. Mostrar los grupos a los que pertenece un usuario"
        echo "5. Mostrar los usuarios de un grupo"
        echo "6. Mostrar toda la información disponible respecto a un usuario"
        echo "7. Salir"
        read -p "Seleccione una opción: " opcion

        case $opcion in
            1) listar_usuarios ;;
            2) listar_grupos ;;
            3) listar_terminales ;;
            4) grupos_usuario ;;
            5) usuarios_grupo ;;
            6) informacion_usuario ;;
            7) echo "Saliendo..."; exit 0 ;;
            *) echo "Opción no válida, por favor intente de nuevo." ;;
        esac
    done
}

menu
```
* Usar el comando chmod para dar permisos de ejecución al script:
```
chmod +x gestion_usuarios.sh
```
* Ejecutar el script:
```
./gestion_usuarios.sh
```
![image](https://github.com/user-attachments/assets/e4e08638-2ef8-4c47-9d92-e56d7452e1c1)

## Script 2:
## Subir el archivo logs al servidor usando MobaXterm:
![image](https://github.com/user-attachments/assets/9a826e46-d723-4fe9-aa80-4d836e2dba4c)
* Crear el archivo de script:
```
touch procesar_logs.sh
```
* Hacer el script ejecutable:
```
chmod +x procesar_logs.sh
```
* Creamos el script dentro del archivo procesar_logs.sh utilizando el editor de texto nano: 
```
#!/bin/bash
ARCHIVO="logs.csv"
```
* Filtrar datos únicos

```
echo "Filtrando datos únicos..."
awk -F',' '{print $2, $6, $9}' $ARCHIVO | sort | uniq > datos_unicos.txt
cat datos_unicos.txt

echo "Filtrado completo. Los valores únicos se han guardado en 'datos_unicos.txt'."
```
* Variables
```
ARCHIVO="logs.csv"
DATOS_UNICOS="datos_unicos.txt"
```
* Mostrar los nombres únicos de usuario
```
echo "Lista de nombres de usuario:"
cat $DATOS_UNICOS
```
* Seleccionar un nombre completo de usuario
```
echo "Introduce el nombre completo del usuario:"
read usuario
```
* Visualizar nombre de evento y marca de tiempo sin repetir eventos
```
echo "Mostrando eventos y marcas de tiempo para el usuario: $usuario"
awk -F',' -v user="$usuario" '$2 == "\""user"\"" {print $6, $1}' $ARCHIVO | sort | uniq
```
* Variables
```
ARCHIVO="logs.csv"
DATOS_UNICOS="datos_unicos.txt"
FECHA=$(date +%d_%m_%Y)
```
* Mostrar los nombres únicos de usuario
```
echo "Lista de nombres de usuario:"
cat $DATOS_UNICOS
```
* Seleccionar un nombre completo de usuario
```
echo "Introduce el nombre completo del usuario:"
read usuario
```
* Visualizar nombre de evento y marca de tiempo sin repetir eventos
```
echo "Mostrando eventos y marcas de tiempo para el usuario: $usuario"
awk -F',' -v user="$usuario" '$2 == "\""user"\"" {print $6, $1}' $ARCHIVO | sort | uniq
```
* Generar archivo de salida
```
ARCHIVO_SALIDA=${usuario// /_}-$FECHA.csv
awk -F',' -v user="$usuario" '$2 == "\""user"\"" {print $6 ";" $1}' $ARCHIVO | sort | uniq > $ARCHIVO_SALIDA
```
* Mostrar mensaje de éxito
```
echo "Archivo generado: $ARCHIVO_SALIDA"
```
* El script completo se verá de la siguiente manera:
```
#!/bin/bash

# Ruta del archivo de logs
ARCHIVO="logs.csv"

# Filtrar datos únicos
echo "Filtrando datos únicos..."
awk -F',' '{print $2, $6, $9}' $ARCHIVO | sort | uniq > datos_unicos.txt
echo "Filtrado completo. Los valores únicos se han guardado en 'datos_unicos.txt'."

# Variables
DATOS_UNICOS="datos_unicos.txt"
FECHA=$(date +%d_%m_%Y)

# Mostrar los nombres únicos de usuario
echo "Lista de nombres de usuario:"
cat $DATOS_UNICOS

# Seleccionar un nombre completo de usuario
echo "Introduce el nombre completo del usuario:"
read usuario

# Visualizar nombre de evento y marca de tiempo sin repetir eventos
echo "Mostrando eventos y marcas de tiempo para el usuario: $usuario"
awk -F',' -v user="$usuario" '$2 == "\""user"\"" {print $6, $1}' $ARCHIVO | sort | uniq

# Generar archivo de salida
ARCHIVO_SALIDA="${usuario// /_}-$FECHA.csv"
awk -F',' -v user="$usuario" '$2 == "\""user"\"" {print $6 ";" $1}' $ARCHIVO | sort | uniq > $ARCHIVO_SALIDA

# Mostrar mensaje de éxito
echo "Archivo generado: $ARCHIVO_SALIDA"
```
* Verificamos el archivo generado:
![image](https://github.com/user-attachments/assets/4faaaeda-0762-4da7-8c52-c37a0cffcf2b)

* Enviar el archivo fuera del servidor:
![image](https://github.com/user-attachments/assets/e55b7bd1-8a53-4447-afd6-40ffdd762cb5)

# Conclusiones

* Los scripts en bash proporcionan una forma eficiente y efectiva de automatizar tareas repetitivas en el entorno de Linux, ahorrando tiempo y reduciendo errores manuales.

* Evaluar y adaptar los scripts para asegurar su compatibilidad con cambios futuros es crucial para mantener su funcionalidad a largo plazo.

## Recomendaciones

* Continuar mejorando los scripts agregando nuevas funcionalidades según las necesidades del usuario.

* Realizar pruebas periódicas y ajustes para asegurar la compatibilidad con futuras actualizaciones del sistema operativo.

## Referencias

[1] Free Software Foundation, "Bash Reference Manual," [Online]. Available: https://www.gnu.org/software/bash/manual/bash.html. [Accessed: 10 Jan. 2025].

[1] freeCodeCamp, "Tutorial de Programación de Bash: Script de Shell de Linux y Línea de Comandos para Principiantes," [Online]. Available: https://www.freecodecamp.org/espanol/news/tutorial-de-programacion-de-bash-script-de-shell-de-linux-y-linea-de-comandos-para-principiantes/. [Accessed: 10 Jan. 2025].
