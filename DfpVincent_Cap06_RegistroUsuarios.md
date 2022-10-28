# 6. Django para profesionales, capítulo 6. Registro de usuarios
El registro de usuarios es una característica fundamental en cualquier sitio web dinámico. Y estará en nuestro proyecto de Bookstore. En este capítulo implementaremos las funcionalidades `log in`, `log out` y `sign up`.

Las dos primeras son relativamente directas ya que Django nos provee con las vistas y urls necesarios para ello, sin embargo el `sign up` es más desafiante ya que no es una solución que venga construida dentro de Django.

## 6.1. Aplicacion Auth
Permítanos implementar las funcionalidades `log in` y `log out`usando la propia aplicación de Django `auth`. Django nos provee las vistas y urls necesarias, lo cual significa que nosotros solo necesitamos actualizar una plantilla para que las cosas trabajen. Esto nos ahorra mucho tiempo como desarrolladores y asegura que no haremos errores ya que _el código subyacente ya ha sido probado y usado por millones de desarrolladores_.   

    