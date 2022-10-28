# 6. Django para profesionales, capítulo 6. Registro de usuarios
El registro de usuarios es una característica fundamental en cualquier sitio web dinámico. Y estará en nuestro proyecto de Bookstore. En este capítulo implementaremos las funcionalidades `log in`, `log out` y `sign up`.

Las dos primeras son relativamente directas ya que Django nos provee con las vistas y urls necesarios para ello, sin embargo el `sign up` es más desafiante ya que no es una solución que venga construida dentro de Django.

## 6.1. Aplicacion Auth
Permítanos implementar las funcionalidades `log in` y `log out`usando la propia aplicación de Django `auth`. Django nos provee las vistas y urls necesarias, lo cual significa que nosotros solo necesitamos actualizar una plantilla para que las cosas trabajen. Esto nos ahorra mucho tiempo como desarrolladores y asegura que no haremos errores ya que _el código subyacente ya ha sido probado y usado por millones de desarrolladores_.   

Sin embargo, esta simplicidad viene al costo de sentir que Django es "mágico", para los recién llegados. Más adelante profundizaremos para entender el código fuente subyacente. El enfoque aquí es usado para explorar cualquier otra funcionalidad construída dentro de Django.

La primera cosa que nosotros necesitamos es estar seguro que la `auth app` está incluida en nuestra configuración `INSTALLED_APPS`. Nosotros ya hemos agregado previamente nuestras propias aplicaciones aquí, pero ya ha tomado una vista detallada de las aplicaciones internas que Django agrega automáticamente por nosotros? Lo más probable es que la respuesta es no. Hagámoslo ahora.

```
# En django_project/settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth', # Sí está instalada.
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Local
    'accounts.apps.AccountsConfig',
    'pages.apps.PagesConfig',
]
```
Hay 6 aplicaciones ya listas allí que Django nos provee, con las cuales potenciamos el sitio.

## 6.2. Auth, URLs y Vistas (Views)
Para usar la aplicación `auth` construida internamente dentro de Django, nosotros explícitamente debemos agregarla a nuestro archivo `config/urls.py`. El enfoque más fácil es usar `accounts/` como el prefijo, ya que este es comúnmente usado en la comunidad Django. Haga el cambio de una línea de abajo. Note que como el archivo `urls.py` crece en longitud, agregar comentarios para cada tipo de URL-admin, user management, local apps, etc., ayuda a su lectura.

          
    