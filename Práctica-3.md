# Resumen

# Introducción

# Objetivos

### Objetivo General
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.

### Objetivos Específicos 
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.

# Desarrollo
## Script 1:
```#!/bin/bash

# Función para listar los usuarios existentes en el sistema
function listar_usuarios() {
    echo "Usuarios del sistema:"
    cut -d: -f1 /etc/passwd
}

# Función para listar todos los grupos existentes en el sistema
function listar_grupos() {
    echo "Grupos del sistema:"
    cut -d: -f1 /etc/group
}

# Función para listar las terminales disponibles en el sistema
function listar_terminales() {
    echo "Terminales disponibles:"
    ls /dev/pts
    echo  "Shells validos en el sistema:"
    cat /etc/shells | sort | uniq
}

# Función para mostrar los grupos a los que pertenece un usuario
function grupos_usuario() {
    read -p "Ingrese el nombre de usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos a los que pertenece $usuario:"
        groups "$usuario"
    else
        echo "Error: El usuario $usuario no existe."
    fi
}

# Función para mostrar los usuarios de un grupo
function usuarios_grupo() {
    read -p "Ingrese el nombre del grupo: " grupo
    if getent group "$grupo" &>/dev/null; then
        echo "Usuarios en el grupo $grupo:"
        getent group "$grupo" | awk -F: '{print $4}'
    else
        echo "Error: El grupo $grupo no existe."
    fi
}

# Función para mostrar toda la información disponible respecto a un usuario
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

# Función del menú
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

# Iniciar el menú
menu```



## Script 2:

# Conclusiones
*
*

# Recomendaciones
*
*

# Referencias
*
*
