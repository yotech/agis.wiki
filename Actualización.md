# Guía para la actualización

### Términos importantes

* **Instancia local** es la instancia local de la aplicación que puede ser ejecutada directamente desde localhost con web2py.
* **Servidor de producción** instalación de web2py con una copia de la aplicación que esta siendo usada en producción.
* **init** es el nombre que se le da a la aplicación por defecto en una instalación de web2py, cualquier petición cuya ```URL``` no coincida con ninguna otra aplicación será servida como parte de la aplicación **init** si es que está existe.

### Parte 1. Copia de seguridad

1. Desactivar la aplicación **init** en el **Servidor de producción** mediante la administración de web2py.
2. Después de desactivada _limpiar_ la aplicación y descargarla (_Empaquetar todo_). Llamaremos a esta **aplicación versión original**
3. Hacer una copia de respaldo de la base de datos. Llamaremos a esta **BD versión original**.

### Parte 2. Preparación de actualización

En el **Servidor de producción**.

1. Restaurar la copia de respaldo de la **BD versión original** con un nombre nuevo (por ejemplo ```agis20160120idb``` usando la fecha y la 'i' de incoming) vamos a asumir el nombre ```agisidb``` para este ejemplo.
2. En la página de administración de web2py restaurar la copia de la aplicación **aplicación versión original** con un nombre nuevo, para este ejemplo usaremos ```incoming```.
3. Editar los parámetros de configuración de ```incoming``` en ```private/appconfig.ini``` para que se pueda conectar a la base de datos ```agisidb``` restaurada antes.
4. Usando el navegador acceder a la aplicación ```incoming```, en caso de que de un error diciendo que ya existen las tablas se debe editar en la aplicación el archivo ```models/db.py``` cambiando la linea:

  ```python
  db = DAL(myconf.take('db.uri'), pool_size=myconf.take('db.pool_size', cast=int), check_reserved=['all'])
  ```
  por
  ```python
  db = DAL(myconf.take('db.uri'), pool_size=myconf.take('db.pool_size', cast=int), check_reserved=['all'], fake_migrate=True)
  ```
  y probar de nuevo la aplicación hasta que no de errores. Después de resolver los errores eliminar el cambio realizado a ```models/db.py```.

### Parte 3. Actualizar

1. Actualizar el repositorio git local con los últimos commits:
  ```
  $ git pull https://github.com/yotech/agis.git
  ```
2. Iniciar la **Instancia local** y desde la página de administración de web2py (```http://localhost:8000/admin```) descargar una copia limpia de la aplicación (guardar como ```actualizacion.w2p```).
3. En el **Servidor de producción** editar ```incoming``` y hacer un respaldo de la cadena de conexión a la BD del archivo ```private\appconfig.ini```.
4. En la página de administración del **Servidor de producción** subir ```actualiacion.w2p``` con el nombre ```incoming``` (igual que la que creamos en la Parte 2) y marcar la casilla _sobreescriba la aplicación instalada_
5. En el **Servidor de producción** editar ```incoming``` y restaurar la cadena de conexión a la BD del archivo ```private\appconfig.ini``` a como se encontraba antes del paso 4 (es decir decirle que se conecte a la misma BD que tenia antes de actualizar la aplicación ```incoming```).
6. Usando el navegador acceder a la aplicación ```incoming``` para que se ejecuten las migraciones y probar que se efectúen en la BD los cambios necesarios (tablas y campos nuevos).

### Parte 4. Activar nueva versión

Una vez que se haya probado bien la actualización (```incoming```) y los cambios en la BD:

1. En la administración (web2py) del **Servidor de producción** _Limpiar_ la aplicación ```incoming``` (para no dejar errores, sesiones o archivos de cache) y descargarla (_Empaquetar todo_), guardar como ```nueva.w2p```.
2. En la administración (web2py) del **Servidor de producción** subir la aplicación ```nueva.w2p``` con el nombre ```init``` y marcar la casilla _sobreescriba la aplicación instalada _
3. Activar la aplicación `init` si es necesario.

### Parte 5. Limpiesa.

* Si se cree necesario se puede eliminar la aplicación ```incoming``` en el **Servidor de producción** ya que solo es usada de forma temporal.
* Siguiendo estos pasos va a ir quedando en el servidor de BD una copia vieja de la base de datos siempre que se realice la actualización, si es necesarios estas también pueden ser eliminadas.