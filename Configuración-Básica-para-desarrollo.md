Configuración Básica para desarrollo

1. Clonar el repositorio con `git clone https://github.com/yotech/agis.git`
2. Descargar - sino lo tienes ya - web2py, la versión src esta bien, desde [este enlace](http://www.web2py.com/examples/static/web2py_src.zip)
3. Descompactar el `.zip` de web2py: `unzip web2py_src.zip`
4. Desde la raíz del directorio de `web2py` crear un enlace simbólico a la carpeta que contiene la aplicación en el repositorio clonado: `ln -s /dir/del/repo/app/agis applications/agis`
5. Listo, con eso podemos ejecutar la aplicación en web2py directamente desde el repositorio.

Otras cosideraciones a tener en cuenta:

+ Por defecto se utiliza sqlite como base de datos - no hace falta nada más complicado de momento - y la primera vez que se ejecuta se crearan las tablas y se inicializaran, en concreto se crean 2 entradas en la tabla `auth_groups` para los grupos `users` y `administrators`.
+ Para comenzar a utilizar la aplicación es necesario crear un usuario, para ello ir a [http://localhost:8000/agis/appadmin/index](http://localhost:8000/agis/appadmin/index) en la administración de web2py - esta es la dirección por defecto - y crear una entrada en la tabla `auth_user`. Para hacer a este usuario administrador del sistema se debe editar en esa misma página la tabla `auth_membership` y asociar al usuario recien creado con el grupo `administrators`