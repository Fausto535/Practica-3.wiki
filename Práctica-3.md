# Resumen

# Introducción
* En este proyecto, desarrollamos scripts en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
# Objetivos

### Objetivo General
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.

### Objetivos Específicos 
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.

# Desarrollo
## Script 1:
<!--Función para listar los usuarios existentes en el sistema-->
`function listar_usuarios() {
    echo "Usuarios del sistema:"
    cut -d: -f1 /etc/passwd
}
`



# Conclusiones

Los scripts en bash proporcionan una forma eficiente y efectiva de automatizar tareas repetitivas en el entorno de Linux, ahorrando tiempo y reduciendo errores manuales.

Evaluar y adaptar los scripts para asegurar su compatibilidad con cambios futuros es crucial para mantener su funcionalidad a largo plazo.

## Recomendaciones

Continuar mejorando los scripts agregando nuevas funcionalidades según las necesidades del usuario.

Realizar pruebas periódicas y ajustes para asegurar la compatibilidad con futuras actualizaciones del sistema operativo.

## Referencias

[Documentación de Bash](https://www.gnu.org/software/bash/manual/bash.html): Una guía completa sobre el uso y las funcionalidades de Bash.

[Documentación de Linux](https://www.kernel.org/doc/html/latest/): Documentación oficial del kernel de Linux.
