# 3. Django para profesionales, capítulo 3. PostgreSQL
Una de las diferencias inmediatas entre una "aplicación de juguete" y una aplicación lista para producción es la base de datos. Django es despachado con una base de datos SQLite como la escogencia por defecto para desarrollo local porque es pequeña, rápida, y está basada en un archivo, lo cual la hace fácil de usar. No se requiere de ninguna instlación o configuración adicional.

Sin embargo, esta conveniencia viene con un costo. Generalmente hablando, SQLite no es una buena selección de base de datos para sitios web profesionales. Aunque es bueno usar SQLite localmente mientras se desarrolla el prototipo de una idea, es raro que se use a SQLite como la base de datos en un proyecto en producción.

Django se despacha con soporte para cinco (5) tipos de bases de datos:
* PostgreSQL
* MySQL
* MariaDB
* Oracle
* SQLite

En este libro se usará la base de datos **PostgreSQL** porque es la más popular entre los desarrolladores de Django, sin embargo, la belleza del ORM (Object Relational Mapper) de Django es que aún si queremos usar otra base de datos, el código actual que escribimos será casi idéntico. El ORM de Django manejará la traducción automáticamente del código Python a SQL, configurado para cada tipo de base de datos.

El desafio de usar una base de datos que no funcione basada en un archivo es que se debe instalar y correr localmente si usted quiere imitar fielmente el ambiente de producción en su propio computador. Es una práctica recomendada usar la misma base de datos localmente y en el ambiente de producción.

## 3.1. Configuración de Django
Cree una carpeta che3-postgresql dentro del directorio /code.

Luego se crea el entorno virtual y s einstala Django en dicho ambiente virtual:

```
python -m venv .venv
Set-ExecutionPolicy -ExecutionPolicy RemotesSigned -Scope CurrentUser
.venv/Scripts/Activate.ps1
python -m pip install django~=4.1.0 
```
Después creamos un nuevo proyecto llamado django_project, migramos nuestra base de datos y corremos el servidor web.

```
(.venv) $ django-admin startproject django_project
(.venv) $ python manage.py migrate
(.venv) $ python manage.py runserver
```
En la página http://localhost:8000 se observa que el sitio web de Django está corriendo en el ambiente virtual. 

El último paso antes de pasar a Docker es crear el archivo `requirements.txt`.

```
(.venv) $ pip freeze > requirements.txt
```
Esta instrucción genera un nuevo archivo requirements.txt que contiene el contenido anclado de nuestro entorno virtual. 
    
## 3.2. Docker
Para pasar la aplicación al contenedor Docker, primero desactivamos el ambiente virtual y entonces creamos un archivo `Dockerfile`.

```
(.venv) $ deactivate
```

Luego creamos un archivo `Dockerfile`a nivel del archivo `manage.py` con el siguiente contenido:

```
# En Dockerfile
# Hala la imagen base
FROM python:3.10.4-slim-bullseye

# Ajusta las variables del entorno
ENV PIP_DISABLE_PIP_VERSION_CHECK 1
ENV PYTHONDOWNWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Ajusta el directorio de trabajo
WORKDIR /code

# Instale dependencias
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# Copia el proyecto
COPY . .
```
Antes de construir la imagen creamos un archivo `.dockerignore`.

```
# En .dockerignore
.venv
.git
.gitignore
```
Luego creamos la imagen de docker:

```
docker build .
```

Después creamos el archivo `docker-compose.yml`.

### 3.2.1. Modo Detached
Ahora arrancaremos nuestro contenedor, pero esta vez en modo `detached` el cual requiere que incluyamos la bandera -d o -detached (ambas hacen la misma cosa).

```
docker-compose up -d
```
En la página http://localhost:8000 se observa que el sitio web de Django está corriendo en el contenedor de Docker. 

El modo Detached corre los contenedores en segundo plano, lo cual significa que podemos usar una sola pantalla de Power Shell, sin necesidad de abrir otra pantalla separada. 

Ahora que trabajamos con Docker, a las instrucciones se les debe anteponer: `docker-compose exec [servicio]`. Por ejemplo, si queremos crear un superusuario:

```
docker-compose exec web python manage.py createsuperuser
```

## 3.3. PostgreSQL
PostgreSQL es un tipo de base de datos que puede ser usada por casi cualquier lenguaje de programación. Para conectarse a una base de datos se requiere un _adaptador_, y esto es lo que hace **Psycopg**. **Psycopg** es el más popular adaptador de bases de datos a Python.

Por ahora, lo primero es parar el contenedor Docker con la instrucción:

```
docker-compose down
```

Como estamos en el entorno de Docker, para instalar el paquete de `psycopg2-binary==2.9.3` lo incluímos en el archivo requirements.txt.

```
asgiref==3.5.2
Django==4.1.2
sqlparse==0.4.3
tzdata==2022.5
pyscopg2-binary==2.9.3
```

### 3.3.1. docker-compose.yml
En el archivo existente `docker-compose.yml` agregue un nuevo servicio llamado `db`. Un nuevo servicio significa que se crea un nuevo contenedor. Es decir, en esta aplicación habrá dos contenedores separados corriendo en nuestro host de Docker: web para el servidor local de Django y db para nuestra base de datos PostgreSQL.

El servicio **web** depende para poder correr del servicio **db**, por eso se agrega una línea al servicio web que indique esto: `depends_on: -db`. 

Dentro del servicio `web` especificamos cuál versión de PostgreSQL utilizaremos. Aunque ya se liberó la version 15, en el libro se usará la versión 13.

Los contenedores Docker son efímeros, lo que quiere decir que cuando el contenedor para, toda la información se pierde. La solución a esto es crear un montaje de `volumes` llamado postgres_data y entonces lo unimos a un directorio dedicado dentro del contenedor en la localización `/var/lib/postgresql/data/`.

El paso final es agregar una **autenticación de confianza** (`trust_authentication`) al entorno para la `db`.

Para grandes bases de datos con muchos usuarios es recomendable ser más explícito con los permisos, pero esta configuración es una buena selección cuando hay un solo desarrollador. Aquí se muestra cómo actualizamos el archivo:

```
# docker-compose.yml
version: "3.9"
services:
  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
    - "8000:8000"
    depends_on:
      - db

  db:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data/
    environment:
      - "POSTGRES_HOST_AUTH_METHOD=trust"
```

### 3.3.3. Bases de datos
El tercero y último paso es actualizar el archivo `django_project/settings.py` para usar PostgreSQL y no SQLite. Entre a la línea donde se indica la configuración de DATABASES.

Por defecto Django especifica a `db.sqlite3` como el motor de la base de datos, le da el nombre de `db.sqlite3, y la coloca en la BASE_DIR, lo cual significa que que está en el directorio a nivel de proyecto.

```
# En django_project/settings.py
# Database
# https://docs.djangoproject.com/en/4.1/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

Para hacer el cambio a PostgreSQL actualizaremos la configuración del motor (`ENGINE`). 

PostgreSQL requiere de:
* Un nombre (`NAME`).
* Un usuario (`USER`).
* Una contraseña (`PASSWORD`).
* Un computador o servidor donde se aloja la base de datos (`HOST`).
* Un puerto (`PORT`).

Por conveniencia haremos las siguientes asignaciones:
* `NAME`: postgres.
* `USER`: postgres.
* `PASSWORD`: postgres.
* `HOST`: db. # Definido en docker_compose.yml
* `PORT`: 5432. # Este es el puerto por defecto de Postgres

La modificación del archivo queda así:

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': 'postgres', # Definido en docker-compose.yml
        'PORT': 5432, # El puerto por defecto de postgres.
    }
}
```

Y eso es todo. Ahora podemos construir la nueva imagen y los dos contenedores en modo de segundo plano con el siguiente comando:

```
docker-compose up -d --build
```
### 3.3.4. Nueva base de datos
Ya que ahora estamos usando PostgreSQL y no SQLite nuestra base de datos está vacía. Por ello, cuando se consulta `http://localhost:8000/admin` se obtendrá un mensaje de error.

Para solucionar esto, se crea un nuevo superusuario. En este caso creo un superusuario llamado _edavila_, con las siguientes instrucciones:

```
docker-compose exec web python manage.py migrate
docker-compose exec web python manage.py createsuperuser
```
Para parar los dos contenedores se ejecuta:

```
docker-compose down
```
### 3.3.5. Git
Ahora, vamos a salvar nuestros cambios con Git. Iniciemos un nuevo Git y hagamos un chequeo de estado.

```
git init
git status
```

Antes de realizar el primer compromiso es buena idea agregar un archivo .gitignore. Se adiciona un archivo .gitignore:

```
# En .gitignore
.venv
db.sqlite3
__pycache__/
ch3-postgresql.code-workspace
```
Se realiza el primer compromiso:

```
git add .
git commit -m 'ch3'
```
### 3.3.6. Conclusión
La meta de este capítulo fue demostrar cómo trabajan Docker y PostgreSQL en un proyecto Django. Con Docker, ya no se requiere usar los ambientes virtuales.






 
         