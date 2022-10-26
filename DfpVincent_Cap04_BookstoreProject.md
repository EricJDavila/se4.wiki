# 4. Django para profesionales, capítulo 4. Bookstore Project
Este es el principal proyecto del libro, una librería en línea.

En este capítulo:
* Arrancaremos un nuevo proyecto.
* Haremos el cambio a Docker.
* Agregaremos un modelo de usuario personalizado.
* Escribiremos nuestro primer programa de prueba (test).

## 4.1. Django en ambiente virtual 

A continuación, creamos un directorio `ch4-bookstore`, creamos un ambiente virtual e instalamos Django y psycopg2.

```
# En C:/github/django_pro/code:
mkdir ch4-bookstore
cd ch4-bookstore
python -m venv .venv
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.venv\Scripts\Activate.ps1
(.venv) $ python -m pip install django~=4.0.0 pyscopg2==2.9.3
```
Luego, usamos `startproject` para crear un nuevo proyecto llamado `django_project` y luego arranque el servidor web local de Django:

```
(.venv) $ django-admin startproject djnago_project
(.venv) $ python manage.py runserver
```
También cambio los valores de settings.py dentro del django_project a 'es-co' y a 'America/Bogota'.

La página web funcionó a la perfección.

Ahora paramos el servidor local de Django con `Control + C`.

Lo que sigue es crear un archivo de `requirements.txt`, así:

```
(.venv) $ pip freeze > requirements.txt
```

## 4.2. Django en Docker
Ahora, haremos el cambio de nuestro proyecto a Docker.

Primero,  desactivamos el ambiente virtual:

```
(.venv) $ deactivate
```
Luego necesitamos crear un archivo `Dockerfile` y un archivo `docker-compose.yml`.

```
# En Dockerfile
# Pull base image
FROM python:3.10.4-slim-bullseye

# Set environment variables
ENV PIP_DISABLE_PIP_VERSION_CHECK 1
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Set work directory
WORKDIR /code

# Install dependencies
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# Copy project
COPY . .
```

```
# En docker-compose.yml
version: "3.9"

services:
  web:
    build: .
    command: python /code/manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
      - 8000:8000
    depends_on:
      - db
  db:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data/
    environment:
      - "POSTGRES_HOST_AUTH_METHOD=trust"

volumes:
  postgres_data:
```
Antes de correr los contenedores es conveniente agregar dos archivos: `.dockerignore` y `.gitignore`.

```
# En .dockerignore
.venv
db.sqlite3
.git
.gitignore
ch4-bookstore.code-workspace
```


```
# En .gitignore
.venv
__pycache__/
db.sqlite3
ch4-bookstore.code-workspace
```
Y después corremos los contenedores:

```
django-compose up -d --build
```
Con esto aparece corrrectamente la página de bienvenida de Django en http://localhost:8000.

## 4.3. PostgreSQL con Django en Docker
Aunque ya tenemos instalado el paquete `psycopg2-binary` y tenemos a PostgreSQL disponible en nuestro archivo `docker-compose.yml`, tenemos que decirle explícitamente a Django cuál tipo de base de datos utilizar.

```
# Database
# https://docs.djangoproject.com/en/4.0/ref/settings/#databases

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "postgres",
        "USER": "postgres",
        "PASSWORD": "postgres",
        "HOST": "db",  # set in docker-compose.yml
        "PORT": 5432,  # default postgres port
    }
}
```

## 4.4. Modelo de usuario personalizado
La documentación oficial de Django **recomienda fuertemente** que se implemente un _modelo de usuario personalizado_. ¿Por qué? Porque en algún momento de la vida de su proyecto usted necesitará hacer cambios al modelo de `User` que ya viene incluido en Django y si usted no ha arrancado con un modelo de usuario personalizado desde el principio con el primer comando `migrate` que usted corra, entonces usted estará en un mundo de heridas porque `User` esta atado de manera muy entrelazada con el resto de Django internamente. Es muy desafiante cambiar el modelo de usuario de un cliente a mitad de un proyecto.

Un punto de confusión para muchas personas, es que los modelos de usuario personalizados fueron agregados en Django 1.5. Hasta ese momento el enfoque recomendado era agregar un `CampoUnoAUno`, frecuentemente llamdo el `El modelo del Perfil` para el `User`. Esto se verá frecuentemente en proyectos antiguos. Pero en estos días un modelo de usuario de cliente es el enfoque más común. Sin embargo, como todas las cosas relacionadas con Django, hay escogencias para la implementación:

* Extender `AbstractUser`, el cual mantiene los campos y permisos por defecto de `User`.
* Extender `AbstractBaseUser`, el cual es aún más granular y flexible, pero requiere más trabajo.

Nosotros usaremos el más simple `AbstractUser` en este libro y `AbstractBaseUser` puede ser agregado más adelante si es necesario.

Hay cuatro pasos que se requieren realizar para agregar un modelo de usuario de cliente a nuestro proyecto:
1. Cree un modelo `CustomUser`.
2. Actualice `django_project/settings.py`.
3. Personalice `UserCreationForm` y `UserChangeForm`.
4. Agregue el modelo de usuario cliente a `admin.py`.
        
El primer paso es crear un modelo `CustomerUser` el cual vivirá dentro de su propia aplicación. Se nombra esta aplicación como `accounts`. De aquí en adelante corrermos la mayoría de los comandos dentro de Docker en sí mismo. Porque nosotros configuramos `volumes` dentro del servicio web de `docker-compose.yml`, cualquier cambio en los archivos de sistema dentro de Docker serán reflejados en el sistema de archivos locales.

```
docker-compose exec web python manage.py startapp accounts
```
Cree un nuevo modelo `CustomerUser`, el cual extiende `AbstractUser`. Esto significa que nosotros estamos escencialmente haciendo una copia donde `CustomerUser` ha heredado toda la funcionalidad de `AbstractUser`, pero nosotros pasamos por alto o agregamos nuevas funcionalidades, si es necesario.

Nosotros no estamos haciendo ningún cambio aún, asi que incluimos la cláusula de Python `pass`, la cual actua como un marcador de posición para nuestro código futuro.

```
# En accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

# Create your models here.
class CustomUser(AbstractUser):
    pass
``` 
Ahora vamos y ajustamos el archivo models.py y el archivo `settings.py` para indicar que hay una nueva aplicación instalada:

```
# En accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

# Create your models here.
class CustomUser(AbstractUser):
    pass

```
 
```
# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Local
    'accounts.apps.AccountsConfig',
]
``` 
Nosotros también agregaremos una configuración `AUTH_USER_MODEL` al fondo del archivo con lo cual causaremos que nuestro proyecto use `CustomUser` en vez del modelo por defecto `User`.

```
AUTH_USER_MODEL = 'accounts.CustomUser'
```
Es tiempo de crear un archivo de migraciones para los cambios. Nosotros agregaremos el nombre de la aplicación opcional, `accounts`, al comando, de forma que únicamente los cambios para esa aplicación son incluídos.

```
docker-compose exec web python manage.py makemigrations accounts
```
Entonces corra `migrate` para inicializar la base de datos por primera vez:

```
docker-compose exec web python manage.py migrate
```
## 4.5. Formas de Usuario personalizado
Un modelo de usuario puede ser creado y editado dentro de la aplicación de administración Django. Así que nosotros necesitamos actualizar las formas que ya vienen construidas por defecto y hacerlas apuntar a `CustomUser`en vez de `User`.

En el editor de texto cree un nuevo archivo llamado `accounts/forms.py` y agregue el siguiente código, para cambiar a `CustomUser`.

```
# En accounts/forms.py
from django.contrib.auth import get_user_model
from django.contrib.auth.forms import UserCreationForm, UserChangeForm

class CustomUserCreationForm(UserCreationForm):
    class Meta:
        model = get_user_model()
        fields = (
            "email",
            "username",
        )

class CustomUserChangeForm (UserChangeForm):
    class Meta:
        model = get_user_model()
        fields = (
            "email",
            "username",
        )
``` 
Muy al comienzo importamos el modelo `CustomerUser` por medio de **get_user_model**, el cual mira a nuestra configuración de `AUTH_USER_MODEL` en `settings.py`. Esto se puede ver un poco como circular que si se importara directamente `CustomerUser`aquí, pero esto refuerza la idea de hacer una única referencia al modelo de usuario personalizado en vez de referirse directamente a él, durante todo nuestro proyecto.

Después, nosotros importamos `UserCreationForm` y `UserChangeForm`, ambos de los cuáles serán extendidos. Entonces, creamos dos nuevas formas o plantillas, `CustomUserCreationForm` y `CustomUserChangeForm`, que extiende las formas del usuario base importadas previamente y especifica el intercambio en nuestro modelo `CustomerUser` y despliega los campos `mail` y `username`. _El campo `password` está implícitamente incluido por defecto y no se necesita nombralo explícitamente_.

## 4.6. Administración de Usuario Personalizado
Finalmente tenemos que actualizar nuestro archivo `accounts/admin.py`.

El `admin` es un lugar común para manipular los datos de los usuarios y hay un acople ajustado entre el `User` que ya viene construido en Django y el `admin`. 

Nosotros extenderemos el `UserAdmin` a `CustomerUserAdmin` y le decimos a Django que use nuestras nuevas formas y el modelo de usario personalizado. Nosotros también podemos listar *cualquiera de los atributos de usuario* que queramos, pero por ahora nos enfocaremos en tres: email, username y status del superusuario.

```
# En accounts/admin.py
from django.contrib import admin
from django.contrib.auth import get_user_model
from django.contrib.auth.admin import UserAdmin

from .forms import CustomUserCreationForm, CustomUserChangeForm

CustomUser = get_user_model()

class CustomUserAdmin(UserAdmin):
    add_form = CustomUserCreationForm
    form = CustomUserChangeForm
    model = CustomUser
    lis_display = [
        "email",
        "username",
        "is_superuser",
    ]

admin.site.register(CustomUser, CustomUserAdmin)
```        