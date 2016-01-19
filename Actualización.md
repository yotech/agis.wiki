# Guía para la actualización

## Términos importantes

* **Instancia local** es la instancia local de la aplicación que puede ser ejecutada directamente desde localhost con web2py.
* **Servidor de producción** instalación de web2py con una copia de la aplicación que esta siendo usada en producción.
* **init** es el nombre que se le da a la aplicación por defecto en una instalación de web2py, cualquier petición cuya ```URL``` no coincida con ninguna otra aplicación será servida como parte de la aplicación **init** si es que está existe.

## Parte 1. Copia de seguridad

1. Desactivar la aplicación **init** en el **Servidor de producción** mediante la administración de web2py.
2. Después de desactivada _limpiar_ la aplicación y descargarla (_Empaquetar todo_). Llamaremos a esta **aplicación versión original**
3. Hacer una copia de respaldo de la base de datos. Llamaremos a esta **BD versión original**.