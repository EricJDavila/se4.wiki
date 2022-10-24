# 2. Django para profesionales, capítulo 2
Se seguirá el procedimiento para usar a Docker como el ambiente virtual para realizar el desarrollo.

## 2.1. Qué es Docker?
Docker es _una forma de aislar_ un sistema operativo completo via contenedores virtuales, los cuales son como un tipo de **virtualización**.

***Docker es una forma de implementar contenedores Linux!***

## 2.2. Ambientes virtuales Vs. Contenedores
Los ambientes virtuales son una forma de aislar los paquetes de Python. Se puede usar un ambiente virtual con **venv** de la librería estándar de Python, para instalar a Django en el computador.

La distinción importante entre _ambiente virtual_ y _contenedores Docker_ es que los _ambientes virtuales_ pueden _solamente aislar paquetes Python_. Ellos no pueden aislar programas que no son de Python, tales como las bases de datos PostgresSQL o MySQL. Un ambiente virtual aún se soporta en una instalación de Python a nivel de sistema global (en otras palabras, instalado en su computador). El ambiente virtual apunta a una instalación Python existente; él no contiene a Python en sí mismo.

Los contenedores Linux van un paso más adelante y aislan todo el sistema operativo, no aislan solamente las partes de Python. En otras palabras, se instalará dentro de cada contenedor Docker el mismo Python, como también instalamos y corremos una base de datos a nivel de producción.

### 2.2.1. Instalando Docker
Se puede instalar [Docker para Windows](https://docs.docker.com/desktop/install/windows-install/). Se asigna un usuario. Mi usuario asignado es **edavila58**.

Se puede confirmar que Dockere está correctamente instalado con:

```
$ docker --version

Docker version 20.10.20, build 9fdeb9c
```
### 2.2.2. El Hola mundo de Docker
Docker viene con su propia imagen "Hello, World" que es una ayuda para su primeros pasos. Cuando se corre el comando `docker run hello-world` se descargará la imagen del sitio oficial de Docker y se correrá dentro del contenedor.  

```
$ docker run hello-world
```
El compando que hace que se escriba "Hello from Docker!" en la pantalla realiza:

Para generar este mensaje, Docker siguió los siguientes pasos:
 1. El cliente de Docker se comunicó con el demonio de Docker.
 2. El demonio Docker extrajo la imagen "hola mundo" del Docker Hub (amd64).
 3. El demonio Docker creó un nuevo contenedor a partir de esa imagen que ejecuta el ejecutable que produce la salida que está leyendo actualmente.
 4. El demonio de Docker transmitió esa salida al cliente de Docker, que la envió a tu terminal. 

## 2.3. Instala Django
Dentro del directorio "C:\github\django_pro" creamos el directorio "code" y dentro de este creamos el directorio "cha2-hello". Para crear los directorios usamos el comando `mkdir code`.

Para crear un ambiente virtual dentro del directorio "ch2-hello" usamos el comando `python -m venv .venv`.

En Windows se debe establecer una _Política de Ejecución_ (_Execution Policy_) para habilitar la corrida de los scripts. Esta es una precaución de seguridad. [La documentación de Python](https://docs.python.org/3/library/venv.html) recomienda permitir la corrida de los scripts solamente para el `Current User`, lo cual es lo que haremos con el comando `Set-ExecutionPolicy - ExecutionPolicy RemoteSigned -Scope CurrentUser`.

Una vez creado, el ambiente se debe _activar_ con el comando `.venv\Scripts\Activate.ps1`.

Con esto el sistema responde:

```
(.venv) PS C:\github\django_pro\code\ch2-hello>
```
Lo anterior indica que estamos en el ambiente virtual _.venv_.

Ahora dentro del ambiente virtual instalamos el marco (framework) de Django con el comando `python -m pip install django~=4.2.1`.

### 2.3.1. El programa "Hello, World" de Django
Ahora podemos usar el comando `start_project` para crear un nuevo proyecto Django llamado `django_project`, agregando un punto, `.`, al final del comando. Esto es opcional, pero muchos desarrolladores de Django lo hacen. Sin el punto en el comando, Django agrega un directorio adicional al proyecto; con el punto no se agrega este directorio.

Ahora, podemos usar el comando `migrate` para inicializar la base de datos y arrancar el servidor web local con el comando `runserver`.

Los tres comandos son los siguientes:

```
(.venv) $ django-admin startproject django_project .
(.venv) $ python manage.py migrate
(.venv) $ python manage.py runserver
 
```
 
Con esto se puede ver corriendo el servidor web en la dirección `localhost:8000`.

### 2.3.2. Páginas App

#### 2.3.2.1. Creación de la aplicación pages
Ahora se creará una simple página de inicio (home page). Para ello, se para el servidor local con `Control + C` y se usa el comando `startapp` agregando el nombre de la página deseado.

```
(.venv) $ python manage.py startapp pages
```
Django instala automáticamente un nuevo directorio de `pages` y otros varios archivos.

#### 2.3.2.2. Ajuste de aplicaciones instaladas
Pero a pesar que la `app` ya ha sido creada, el proyecto `django_project` aún no la reconoce hasta que la agreguemos a la configuración en `INSTALLED_APPS` dentro del archivo `django_project/settings.py`.

Django carga las apps de arriba a abajo, de manera que es buena práctica agregar las nuevas apps abajo, ya que la construcción de las nuevas apps se pueden soportar en las otras apps como `admin`, `auth` y todas las demás que aparecen por defecto.   
 
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    #Local
    'pages.apps.PagesConfig', 
]
```
#### 2.3.2.3. Ajuste de ruta URL
Ahora, debemos establecer la ruta URL para la `pages app` en el archivo `django_project/urls.py`. Ya que queremos que nuestro mensaje aparezca en la homepage, usaremos la cadena vacia "". No se debe olvidar agregar la importación de `include` en la segunda línea.

```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path("", include("pages.urls")), #Redirige a "pages.urls".
]
```

#### 2.3.2.4. Mensaje de salida de página Home
En vez de establecer una plantilla para la vista, por ahora solo escribiremos un mensaje fijo (hardcore) en nuestra capa de vista en `pages/views.py`, la cual escribe en la salida "Hola, mundo de niños!".

```
# En pages/urls.py
from django.http import HttpResponse

def home_page_view(request):
    return HttpResponse("Hola mundo de niños!")
```
Ahora lo que sigue es crear un archivo `urls.py` dentro de la carpeta de la aplicación `pages` y enlazarla con `home_page_view`. En el nuevo archivo `pages/urls.py` importe `path`en la línea superior, agregue la `home_page_view`, y establezca su ruta a la cadena vacía "".

Note que también se provee un nombre opcional, home, para esta ruta, lo cual es una mejor práctica.

```
# En pages/urls.py
from django.urls import path
from .views import home_page_view

urlpatterns = [
    path("", home_page_view, name="home")
]
```
#### 2.3.2.5. El flujo compleo de la aplicación
El flujo completo de nuestra página Django es el siguiente:

1. Cuando un usuario va a la homepage, inicialmente será enrutado a `django_project/urls.py`.
2. Luego desde ahí, es enrutado a `pages/urls.py`.
3. Finalmente sigue hacia `home_page_view`.
4. Con esto se retorna la cadena "Hola, mundo de niños!".

Si se refresca el sitio web http://localhost:8000/ se verá la salida con este mensaje.

#### 2.3.2.6. Creación del archivo de requerimientos
El último paso es crear un archivo `requirements.txt` que contenga un registro de todos los paquetes Python actualmente instalados en nuestro ambiente virtual.

El comando `pip freeze` sacará el contenido de su ambiente virtual actual y mediante el uso del operador `>` podemos hacer todo esto en un solo paso: saca el contenido de los paquetes Python en un nuevo archivo llamado `requirements.txt`.

```
(.venv) $ pip freeze > requirements.txt 
```     
Se crea un nuevo archivo `requirements.txt`. Este archivo contiene los paquetes de `Django`, como también los paquetes `asgiref`y `sqlsparse`, los cuales son incluidos automáticamente cuando se instala `Django`.

```
# En requirements.txt
asgiref==3.5.2
Django==4.1.2
sqlparse==0.4.3
tzdata==2022.5
```

#### 2.3.2.7. Salida del ambiente virtual y entrada al ambiente de Docker
Se sale del ambiente virtual, ya que no se requiere para los procedmientos que siguen. Para ello, solo se requiere el comando `deactivate`.

```
(.venv) $ deactivate
```
#### 2.3.2.8. Imagen Docker
Una _imagen Docker_ es una plantilla que describe cómo crear un _contenedor Docker_. La _imagen_ son las instrucciones, los planos; mientras que el _contenedor_ es la construcción real, la instacia que está corriendo, a partir de la imagen.

Una _imagen_ es similar al plano o conjunto de planos que se requieren para construir un apartamento, mientras que el _contenedor_ es el apartamento totalmente construido.

Las imágenes frecuentemente están basadas en otras imágenes con algunos ajustes adicionales hechos a la medida.

#### 2.3.2.8. Dockerfile
Para nuestro proyecto Django necesitamos crear una imagen personalizada, que contenga a Python, pero también instalamos nuestro código y detalles de configuración adicionales.

Para crear nuestra propia imagen crearemos un archivo especial conocido como `Dockerfile`, el cual define los pasos para crear y correr nuestra imagen personalizada.

Para ello, se crea un nuevo archivo llamado `Dockerfile` en la carpeta de `cha2-hello`al mismo nivel que el archivo `manage.py`. Dentro de este archivo se agrega el siguiente código:

```
# En Dockerfile
# 1. Hala la imagen base
FROM python:3.10.4-slim-bullseye

# 2. Ajusta las variables del entorno
ENV PIP_DISABLE_PIP_VERSION_CHECK 1
ENV PYTHONDOWNWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# 3. Ajusta el directorio de trabajo
WORKDIR / code

# 4. Instale dependencias
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# 5. Copia el proyecto
COPY ..
```
El archivo `Dockerfile`es leído de arriba a abajo cuando se crea una imagen. 

1. La primera instrucción es un comando `FROM`que le indica a Docker la imagen base que vamos a usar en nuestra aplicación. Las imágenes Docker se pueden heredar de otras imágenes, así que en vez de crear nuestra propia imagen base, se usará una imagen oficial de Python, que ya tiene todas las herramientas y paquetes que necesitamos para nuestra aplicación Django. En este caso se usará la imagen `Python 3.10.4` con la variante `slim`, que no contiene todos los paquetes comunes contenidos en la variante con etiqueta por defecto (`default tag`). La etiqueta `bullseye` se refiere al último lanzamiento estable de Linux Debian. Es buena idea establecer esto explícitamente para minimizar el la potencial ruptura que puede existir cuando hay nuevos lanzamientos de Debian.

2. Entonces usamos el comando `ENV`para ajustar tres variables de entorno.

* PIP_DISABLE_PIP_VERSION_CHECK 1. Deshabilita el chequeo automático de `pip`, cada vez que hay una actualización.

* ENV PYTHONDOWNWRITEBYTECODE 1. Significa que Python no tratará de escribir archivos .pyc.

* ENV PYTHONUNBUFFERED 1. Asegura que la salida de nuestra consola no será almacenada (`buffered`) por Docker.

3. El comando WORKDIR es usado para establecer el directorio de trabajo cuando estén corriendo el resto de nuestros comandos. Esta instrucción le dice a Docker que use esta ruta como la localización por defecto para todos los subsecuentes comandos. Como resultado de esto, podemos usar rutas relativas basadas en el directorio de trabajo, en vez de escribir cada vez la ruta completa del archivo. En nuestro caso el directorio de trabajo es `/code` pero frecuentemente esta ruta es mucho más larga y puede ser algo como `/usr/src/app` o variaciones similares dependiendo de las necsidades específicas del proyecto.

4. El próximo paso es instalar nuestras dependencias con `pip` y el archivo `requirements.txt` que ya creamos previamente. El comando `COPY` toma dos parámetros: el primer parámetro le indica a Docker los archivos que se copiarán dentro de la imagen y el segundo parámetro le indica a Docker la localización donde los archivos serán copiados. En este caso, estamos copiando el archivo `requirements.txt` existente, de nuestro computador local en el directorio de trabajo actual, lo cual es representado por `..`
Una vez el archivo `requirements.txt`está dentro de la imagen, podemos usar nuestro último comando, `RUN` para executar `pip install`. Este comando trabaja exactamente lo mismo como si estuviera corriendo `pip install` localmente en nuestra máquina, pero esta vez los módulos están instalados dentro de la imagen. La bandera `-r` le dice a `pip` que abra un archivo `requirements.txt` y que instale su contenido. Si no incluímos la bandera `-r`, `pip` debería intentar y fallar en instalar el contenido de `requirements.txt` ya que este archivo en sí mismo no es un paquete de Python. En este momento tenemos una nueva imagen basada en la variante de Python 3.10.4 `slim_bullseye`, en la cual hemos instalado nuestras dependencias.

5. El paso final es copiar todos los archivos que están en _nuestro directorio_ dentro del _directorio de trabajo de la imagen_. Podemos hacer esto usando el comando `COPY`. Recuerde que el toma dos parámetros, de forma que copiamos el directorio actual en nuestro sistema de archivo (`filesystem`), `(.)` en el directorio de trabajo de la imagen `(.)`.

#### 2.3.2.9. .dockerignore
Un archivo `.dockerfile` es una forma de práctica recomendada para especificar ciertos archivos que no se deberían incluir en la imagen Docker. Esto puede ayudar a reducir el tamaño total de la imagen y mejorar la seguridad, al mantener ciertas cosas que se consideran secretas, fuera de Docker. Por el momento podemos ignorar de manera segura:

* El entorno local virtual (`.venv`).
* Nuestro futuro directorio `.git` y el archivo `.gitignore`.

Se crea un nuevo archivo `.dockerignore` en el directorio base, cerca al archivo existente `manage.py`.  

#### 2.3.2.10. Creación de la imagen Docker
Ahora, ya tenemos las instrucciones completas para crear nuestra imagen personalizada , pero aún no la hemos construído. El comando para hacer esto es `docker build . `, indicando que el `Dockerfile` está en el actual directorio.

Sin embargo se debe confirmar que para esta aplicación se usará el contexto por defecto de Docker, para ello se ejecuta la instrucción:
```
$ docker context use default
```
Luego, se ejecuta la instrucción:

```
$ docker build .
```
#### 2.3.2.11. El archivo docker-compose.yml
Nuestra imagen personalizada totalmente construida está ahora disponible para correr en un contenedor. Normalmente para correr el contenedor necesitamos una lista de instrucciones en un archivo llamado `docker-compose.yml`.

Con su editor de texto cree un archivo `docker-compose.yml` en el directorio a nivel del proyecto, cerca al archivo `Dockerfile`. Este archivo contendrá el siguiente código:

```
# docker-compose.yml
version: "3.9"
services:
  web:
    build: .
    ports:
      - "8000:8000"
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
```

1. En la línea de arriba se establece la versión más reciente de Docker Compose, la cual es 3.9.
2. Entonces, se especifican los servicios o contenedores que queremos tener corriendo dentro de nuestro host Docker.
3. Es posible tener varios servicios corriendo, pero por ahora solo queremos tener corriendo uno para la web.
4. Dentro de del servicio web ajustamos a build para que mire en el directorio actual para nuestro Dockerfile.
5. Usaremos los puertos por defecto de Django, que son 8000.
6. A continuación ejecutamos el comando para correr el servidor web local.
7. Por último, los `volumes` montan automáticamente los sincronismos entre los archivos del sistema de Docker y los archivos del sistema de nuestro computador local.

El paso final consiste en correr nuestro contenedor Docker usando el comando:

```
docker-compose up
```
En `localhost:8000` aparece el mismo mensaje: "Hola mundo de niños!", pero ahora la aplicación:
* Está corriendo desde un contenedor Docker y no desde un ambiente virtual.
* No fue necesario ejecutar un comando `runserver`.
* Todo el código que ahora existe en nuestro servidor Docker, está corriendo dentro de un contenedor Docker autocontenido.      

Nosotros crearemos mputiples imágenes y contenedores Docker a través del curso de este libro y con práctica el flujo comenzará a tener más sentido:

* Cree un Dockerfile con instrucciones de imagen personalizadas.
* Agregue un archivo .dockerignore.
* Construya (build) una imagen.
* Cree un archivo docker_compose.yml.
* Gire (spin up) los contenedores.                      

Pare el contenedor actual que está corriendo con `Control + C` y adicionalmente ejecute `docker-compose down`.

Los contenedores Docker toman mucha memoria, así que es buena idea pararlos cuando ya se han usado. Los contenedores no tienen estados, por esto es que usamos `volumes` para copiar nuestro código en archivos locales donde el puede ser salvado.

Se deben tener en cuenta los aspectos de seguridad de Docker, como lo que se explica en `rootless mode`.     

## 2.4. Git
Git es el sistema de control de cambios de escogencia en estos días y será el que se utilizará en este libro.

Inicialice un nuevo repositorio con `git init` y corra `git status` para ver a cuáles archivos y directorios se les hará seguimiento.

Antes de hacer el primer compromiso (commit) es buena idea incluir un archivo `.gitignore` donde se incluyan varios directorios y archivos a los que no se les desea hacer seguimiento.

```
# En .gitignore.
.venv
__pycahe__/
db.sqlite3
ch2-hello.code-workspace
```
Si se corre:

```
git status
```
Se observa que no se le hace seguimiento a los archivos y directorios que se relacionaron en .gitignore.

Ahora se crea el primer compromiso. 

```
git add .
git commit -m 'ch2-hello'
```

## 2.5. Conclusión
Docker es un ambiente autocontenido que incluye todo lo que se necesita para desarrollar localmente: servidores web, bases de datos y mucho más si usted quiere. El patrón que se sigue siempre será el mismo cuando se usa Django:

* Cree un nuevo ambiente virtual e instale Django.
* Cree un nuevo proyecto Django dentro de él.
* Escriba un `Dockerfile` y construya la imagen inicial.
* Escriba un archivo `docker-compose.yml`y corra el contenedor con  el comando `docker-compose up`.

Nosotros construiremos varios proyectos Django con Docker de forma que este flujo tendrá más sentido adelante, pero esto es todo lo que hay que hacer.

En el próximo capítulo crearemos un nuevo proyecto usando Docker y PostgreSQL como nuestra base de datos en un contenedor separado.   
  
   


  
