# 4. Django para profesionales, capítulo 4. Bookstore Project
Este es el principal proyecto del libro, una librería en línea. 

En este capítulo:
* Arrancaremos un nuevo proyecto.
* Haremos el cambio a Docker.
* Agregaremos un modelo de usuario personalizado.
* Escribiremos nuestro primer programa de prueba (test).

## 4.2. Django en ambiente virtual 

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

## 4.2. Docker