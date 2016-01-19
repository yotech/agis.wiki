# Guía para la actualización

## Términos importantes

* **Instancia local** es la instancia local de la aplicación que puede ser ejecutada directamente desde localhost con web2py.
* **Servidor de producción** instalación de web2py con una copia de la aplicación que esta siendo usada en producción.
* **init** es el nombre que se le da a la aplicación por defecto en una instalación de web2py, cualquier petición cuya ```URL``` no coincida con ninguna otra aplicación será servida como parte de la aplicación **init** si es que está existe.

## Parte 1. Copia de seguridad

1. Desactivar la aplicación **init** en el **Servidor de producción** mediante la administración de web2py.
2. Después de desactivada _limpiar_ la aplicación y descargarla (_Empaquetar todo_). Llamaremos a esta **aplicación versión original**
3. Hacer una copia de respaldo de la base de datos. Llamaremos a esta **BD versión original**.

## Parte 2. Preparación de actualización

En el **Servidor de producción**.

1. Restaurar la copia de respalde de la BD **BD versión original** con un nombre nuevo (por ejemplo ```agis20160120idb``` usando la fecha y la 'i' de incoming) vamos a asumir el nombre ```agisidb``` para este ejemplo.
2. En la página de administración de web2py restaurar la copia de la aplicación **aplicación versión original** con un nombre nuevo, para este ejemplo usaremos ```incoming```.
3. Editar los parámetros de configuración de ```incoming``` en ```private/appconfig.ini``` para que se pueda conectar a la base de datos ```agisidb``` restaurada antes.
4. Usando el navegador acceder a la aplicación ```incoming```, en caso de que de un error diciendo que ya existen las tablas se debe editar en la aplicación el archivo ```models/db.py``` cambiando la linea:

  ```db = DAL(myconf.take('db.uri'), pool_size=myconf.take('db.pool_size', cast=int), check_reserved=['all'])```
  por
  ```db = DAL(myconf.take('db.uri'), pool_size=myconf.take('db.pool_size', cast=int), check_reserved=['all'], fake_migrate=True)```
  y probar de nuevo la aplicación hasta que no de errores.