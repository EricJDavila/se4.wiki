# 5. Django para profesionales, capítulo 5. Páginas estáticas
Vamos a construir una homepage para nuestro proyecto. Por ahora esta será una _página estática_ significando que no interactuará con la base de datos en ninguna forma. Después esta será una página dinámica, mostrando libros para la venta, pero esto será más adelante.

En un proyecto maduro es común tener múltiples páginas estáticas, tales como una página 'Acerca de' así que vamos a crear una aplicación dedicada, `pages, para ellas.

## 5.1. Creación de la aplicación `pages`.
En la línea de comandos iniciamos una aplicación `pages` así:

```
docker-compose exec web python manage.py startapp pages
```

## 5.2. Incluir la aplicación en INSTALLED_APPS.

```
# En settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Local
    'accounts.apps.AccountsConfig',
    'pages.apps.PagesConfig',
]
```

## 5.3.  Actualizar templates
Actualizaremos también `TEMPLATES` de manera que Django busque un folder `templates` a nivel de proyecto. Por defecto Django busca dentro de cada aplicación por un folder de `templates`, pero organizar todos los `templates` en un espacio es más fácil de manejar.

```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / "templates"], # Nuevo
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```
Note que la actualización de la configuación de DIRS significa que Django también mirará en este nueva carpeta; pero el aún mirará en cualquiera de las carpetas de templates que están dentro de una aplicación.

## 5.4. Plantillas (templates)
Es tiempo de crear una carpeta `templates` dentro de nuestro proyecto. Dentro de dicha carpeta ceraremos dos archivos: `_base.html` y `home,html`. El primero es un archivo a nivel de base que será heredado por los otros archivos de páginas; mientras que el archivo `home.html` será nuestra homepage.

La plantilla base se nombra con un guión abajo, `_base.html`. Esta es una práctica que muchos desarrolladores prefieren, para indicar que otros archivos heredarán sus características de esta página.

Dentro del archivo `_base_html` se escribe el siguiente código:

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>{% block title %}Librería{% endblock title %}</title>
</head>
<body>
  <div class="container">
    {% block content %}
    {% endblock content %}
  </div>
</body>
</html>
```
Y en el archivo `home.html`se escribe este código:

```
{% extends "_base.html" %}

{% block title %}Home{% endblock title %}

{% block content %}
  <h1>Esta es nuestra página Home.</h1>
{% endblock content %}
```

## 5.5. URL y Vistas
Cada página de nuestro proyecto Django necesita un archivo `urls.py` y un archivo `views.py` para que vaya junto con la plantilla. Para los principiantes es confuso el hecho que el orden realmente no importa aquí, y que necesitemos todos los tres archivos y muy frecuentemente un cuarto, `models.py`, para la base de datos. Generalmente yo prefiero arrancar con el archivo `urls.py` y comienzo a trabajar desde allí, pero no hay una "forma correcta" de construir estos archivos conectados a la web de Django.

Empecemos con nuestro archivo `urls.py` a nivel de proyecto, para establecer la ruta apropiada para las páginas web dentro de la aplicación `pages`. Ya que queremos crear una página `home` no añadimos ningún prefijo adicional a la ruta URL, la cual está designada por la cadena vacía "". Nosotros también importamos `include` en la segunda línea para de manera concisa agregar la aplicación `pages`a nuestro archivo `urls.py` principal.

```
# En django_project/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path("", include("pages.urls")),
]
```
Después creamos un archivo `pages/urls.py`. Este archivo importará el `HomePageView` y establece la ruta, de nuevo, a una cadena vacía "". Note que nosotros proveemos un opcional, pero recomendado, `named URL` de "home" al final. Esto vendrá a la mano prontamente.

```
# En pages/urls.py
from django.urls import path

from .views import HomePageView

urlpatterns = [
    path("", HomePageView.as_view(), name="home"),
]
```       
Finalmente nosotros necesitamos un archivo `views.py`. Nosotros nos podemos aplancar en el `TemplateView` que ya viene construido en Django, de forma que  lo único que necesitamos es especificar nuestra plantilla deseada, `home.html`.

```
# En pages/views.py
from django.views.generic import TemplateView


class HomePageView(TemplateView):
    template_name = "home.html"
```  

Si se entra a `http://localhost:8000` se observa un error. Y si se envía el comando `docker-compose logs` en la terminal se responde que 'No existe el módulo pages.urls'. El problema es que falta actualizar el archivo `django_project/settings.py` y Django no lo hace a menos que Docker se pare y se vuelva a reiniciar. Nosotros podemos hacer lo mismo aquí escribiendo `docker-compose down` y luego `docker-compose up -d` para cargar los nuevos archivos de `bookstore` apropiadamente.

Perfecto. Funcionó bien!

## 5.6. Pruebas
Es tiempo de las pruebas. Para nuestra homepage podemos usar el `SimpleTestCase` de Django, el cual es un subconjunto especial del `TestCase` de Django y que está diseñado para páginas web que no tienen un modelo incluído.

La realización de pruebas se puede sentir abrumadora al principio, pero rápidamente llega a ser un poco aburridora. Usted usará la misma estructura y técnicas, una y otra vez. Actualicemos el archivo `pages/test.py`. Primero probaremos la plantilla.

```
# En pages/test.py
from django.test import SimpleTestCase
from django.urls import reverse, resolve  # new

from .views import HomePageView  # new


class HomepageTests(SimpleTestCase):
    def setUp(self):  
        url = reverse("home")
        self.response = self.client.get(url)

    def test_url_exists_at_correct_location(self):
        self.assertEqual(self.response.status_code, 200)

    def test_homepage_template(self):
        self.assertTemplateUsed(self.response, "home.html")

    def test_homepage_contains_correct_html(self):
        self.assertContains(self.response, "home page")

    def test_homepage_does_not_contain_incorrect_html(self):
        self.assertNotContains(self.response, "Hi there! I should not be on the page.")

    def test_homepage_url_resolves_homepageview(self):  # new
        view = resolve("/")
        self.assertEqual(view.func.__name__, HomePageView.as_view().__name__)
```
Encima del archivo importamos el `SimpleTestCase` también como el `reverse`, el cual es útil para probar nuestro URL. Entonces creamos una clase llamada `HomepageTests` que extiende el `SimpleTestCase` y dentro de él agregamos un método para cada prueba unitaria.

Note que agregamos `self` como el primer argumento de cada prueba unitaria. Esta es `convención de Python` que es valiosa repetir. 

Es mejor ser suficientemente descriptivo con sus nombres de pruebas unitarias, pero esté atento en que cada método debe arrancar con la palabra `test` para que sea corrida con la suite pruebas de Django.

Las dos pruebas de aquí chequean el código de estado de el HTTP para ver si el código de la homepage es igual a 200, lo cual significa que la página existe. Esto no nos permite aún decir algo acerca del contenido de la página. Para la prueba `test_url_exist_at_correct_location` nosotros estamos creando una variable llamada `response` que tiene acceso a la homepage (/) y entonces usa el `assertEqual`de Python para chequear que el código de estado iguala a 200. Un patrón similar existe para `test_homepage_url_name` exepto que nosotros estamos llamando el nombre URL de home vía el método `reverse`. Recuerde que nosotros añadimos esto al archivo `pages/urls.py` comouna mejor prática. Aún si nosotros cambiamos la ruta actual de esta página en el futuro, nosotros podemos aún referirnos a ella por el mismo nombre URL home. Para correr nuestras pruebas ejecutamos el comando prologado con las instrucciones `docker-compose exec web` de forma que el corra dentro de Docker en sí mismo.

```
docker-compose exec web python manage.py test
```       
Las pruebas pasaron Ok.

## 5.7. Probando las plantillas
Hasta este momento hemos probado que la homepage existe, pero nosotros deberíamos confirmar que el usa la correcta plantilla. `SimpleTemplateUsed` viene con un método `assertTemplateUsed` precisamente para este propósito. Vamos a usarlo.

## 5.8. Probando el HTML
Confirmemos qie nuestra página tiene el código HTML correcto y qu eno tiene textos incorrectos. Es bueno siempre probar ambos,  la prueba que pasa y la prueba que nosotros esperamos que falle, realmente falle.
 
## 5.9. Git

## Conlcusión
Hemos configurado nuestra plantilla y agregado la primera página a nuestro proyecto, una página home estática. También agregamos pruebas que _siempre_ deben ser incluídas con nuevos cambios de código. Algunos desarrolladores prefieren el método llamado _Desarrollo impulsado por pruebas_ donde ellos primero escriben la prueba y luego el código. Personalmente, yo prefiero escribir las pruebas _inmediatamente después_, lo cual es lo que hacemos aquí. Ambos enfoques trabajan, la cosa clave es ser riguroso con sus pruebas. Como los proyectos Django crecen rápidamente en tamaño, es difícil recordar todas las piezas del trabajo en su cabeza.
  
     