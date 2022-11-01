# 1. Introducción

Esta es la página inicial del proyecto se4_presentacion.

Este proyecto consiste en presentar en tablas y en dashboards los valores de las variables adquiridas desde los controladores de cuatro (4) reconectadores.

También se incluirá en la presentación los resultados de los análisis de estas variables.

Se pretende que los usuarios autorizados puedan consultar esta presentación desde computadores personales conectados a la red y desde equipos celulares.

## 1.1. Plataformas y marco de sitio Web
Para el sitio web del MPV (Mínimo Producto Viable) utilizaremos inicialmente el marco Django. Las razones para esto es que es un marco que trae incluidas las características que requerimos para presentar una solución de manera rápida. En especial, se valora la autorización de usuarios.

20221101. Se presentó un pivote. Se utilizrá en vez de Django la aplicación **Grafana** junto con la aplicación **Prometheus**.

[Grafana.](https://github.com/EricJDavila/se4/wiki/Se4_presentacion_grafana)  

Se elaborará un proyecto se4_presentacion_01 con el marco Django que incluya lo siguiente:

1. Autenticación de usuarios, que solo permita tener acceso a ciertas páginas.
2. Una barra de navegación que muestre los reconectadores 1, 2, 3 y 4 (RC1, RC2, RC3 y RC4) y en el cuerpo de la respectiva página del reconectador se muestre en tablas inicialmente, las variables de voltaje, corriente, potencia, factor de potencia y estado.
3. Desde el principio esta información se manejará en una base de datos robusta, de código abierto, que puede ser SQL o Postgres.
4. De aquí en adelante todos los desarrollos se harán siguiendo las prácticas recomendadas de Integración contínua (CI) y Entrega Continua (CD). Esto significa que se tratarán de seguir los siguientes pasos:

4.1. Se realizará el desarrollo del sitio web con el marco (framework) Django en el computador personal local, utilizando el editor Visual Studio Code.

4.2. Se subirá el código a Github.

4.3. El proyecto debe correr primero localmente.

4.4. Luego correrá en Docker para computador de escritorio.

4.5. Se utilizará un servicio de pruebas (test).

4.5. Se registrará la aplicación en GitLabs de Docker.

4.6. Se correrá la aplicación en Playground with Docker.

4.7. Se correrá scan para ver las advertencias de seguridad.

4.8. Se subirá la aplicación a Azure con mi cuenta de Partner.

## 1.2. Creación de se4_presentacion_01 (Django, local + Github, VS Code)

### 1.2.1. Configuración inicial del ambiente de desarrollo
1. Se crea el repositorio se4 en Github. tener en cuenta crear README.md, LICENCE y .gitignore.
2. Se hace "clone" con Github para computador personal, de este repositorio abriendolo con el computador local.
3. Se abre la carpeta "se4" con VS Code. Se guarda cómo área de trabajo.
4. Se crean cuatro caroetas para alojar los respectivos proyectos: se4_adquisicion, se4_transmision, se4_analisis y se4_presentacion.

### 1.2.2. Creación del proyecto inicial con Django en la carpeta se4_presentacion.     
Este desarrollo se basa en el libro [Django for Professionals: Production websites with Python & Django](https://www.amazon.com/gp/product/B08FNLQHGN?ref_=dbs_p_pwh_rwt_anx_cl_2&storeType=ebooks), edición Kindle de [William S. Vincent](https://www.amazon.com/William-S-Vincent/e/B07B38Y8SG/ref=dp_byline_cont_ebooks_1), que fue comprado en 20221022.

Se puede seguir el procedimiento de usar Docker en el [Capítulo 2 del libro de William S. Vincent](DfpVincent_Cap02_Docker). 

También se basa en [Django for Beginners. Build websites with Python & Django](http://leanpub.com/djangoforbeginners) de William S. Vincent, con versión de Dajngo 3.1. (2020). Este libro lo tengo en formato PDF en H:\Mi unidad\02_DesarrolloEsei\ProgramacionPython\15_Django. 

[Volver a página Home.](https://github.com/EricJDavila/se4/wiki/Home)  