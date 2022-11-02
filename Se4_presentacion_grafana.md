# 20. Se4_presentación con Grafana
**La información contenida en las siguientes líneas esta basada inicialmente en https://grafana.com/docs/grafana-cloud/, que es la página oficial de Grafana**.

Grafana Cloud es una **plataforma de observabilidad**, es decir una plataforma de monitoreo, con alta disponibilidad, que es escalable, con buen desempeño, para nuestras aplicaciones e infraestructura de computación, ya sea que los datos vivan en los servicios de *Grafana Cloud Metrics** o en sus ambientes de de sus propios equipos o en sus ambientes de nube propios. Grafana tiene soporte nativo para muchas fuentes de datos como **Prometheus**. Todo lo que usted tiene que hacer para comenzar a crear _tableros de instrumentos_ ("dashboards") y consultar datos de métricas es configurar las fuentes de datos en Grafana Cloud.

## 20.1. ¿Qué es observabilidad?
Observabilidad no es exactamente lo mismo que monitoreo. El monitoreo mide algo y luego evalúa el resultado de esa medición contra un estándar definido para decirle si algo es bueno o malo, si funciona dentro de los parámetros adecuados o fuera de ellos.

En la computación en la nube, la verdadera constante es el cambio. No puede comparar su sistema con un diagrama de arquitectura para saber si las cosas están funcionando según lo diseñado cuando el sistema constantemente genera nuevos recursos y destruye nodos innecesarios en respuesta a la carga del sistema. No sabemos cómo debería verse la regla, y mucho menos cómo medirla.

La observabilidad se refiere a recopilar la mayor cantidad de información posible para permitir que los operadores del sistema, los profesionales de DevOps y los ingenieros de confiabilidad del sitio hagan preguntas sobre esa información. Son preguntas que no se anticipan de antemano, como supone el monitoreo, sino preguntas que surgen debido a eventos inesperados o novedosos dentro de un sistema.

Los tres pilares de la observabilidad: son **las métricas**, **los registros (logs)** y **los seguimientos (traces)**. Grafana Cloud los habilita a todos.

## 20.2. Métricas y visualizaciones
Las métricas te dicen cuánto existe de algo, como cuánta memoria tiene disponible un sistema informático o cuántos centímetros de largo tiene un escritorio. En el caso de Grafana, las métricas son más útiles cuando se registran repetidamente a lo largo del tiempo. Esto nos permite comparar cosas como cómo la ejecución de un programa afecta la disponibilidad de los recursos del sistema.

Métricas como estas se almacenan en una **base de datos de series temporales (TSDB)**, como Prometheus, registrando una métrica y emparejando esa entrada con una marca de tiempo. Cada TSDB usa un modelo de datos ligeramente diferente, pero todos combinan estos dos aspectos y Grafana Cloud puede aceptar sus diferentes formatos de métricas para la visualización.

Por ejemplo, uno podría estar interesado en comparar el rendimiento de E/S del sistema a medida que aumenta la cantidad de usuarios durante una mañana mientras muchos usuarios de una empresa se conectan para comenzar sus días de trabajo.

**La información de las siguientes líneas está basada en el libro de Ronald McCollam: "Getting Started with Grafana" (2022)**, en  https://learning.oreilly.com/library/view/getting-started-with/9781484283097/html/521586_1_En_BookFrontmatter_OnlinePDF.xhtml

## 20.3. Introducción
Grafana es el _estándar de oro_ para la visualización de datos en vivo y en tiempo real. Funciona con sus herramientas existentes y habla con sus datos donde residen. En lugar de ingerir volcados de CSV estáticos en un momento dado, Grafana ejecuta consultas en bases de datos o servicios. Olvídese de exportar e importar, no es necesario copiar ni mover datos; Grafana se asienta sobre su infraestructura existente y le permite verla de manera directa.

El orden que se seguirá en este libro es el siguiente:
* Primero aprenderá cómo comenzar a usar Grafana en la nube y cómo crear tableros simples.
* A partir de ahí, implementará Grafana en su propio entorno.
* Lo conectará a sus propios datos.
* Administrará el acceso y los permisos de los usuarios a esos datos.
* A continuación, verá cómo diseñar tableros hermosos y efectivos que muestren sus datos de la manera más significativa.
* Aprenderá a crear potentes flujos de trabajo que guíen a las personas hacia la información más relevante, incluso cuando esa información esté dispersa en muchas herramientas y sistemas de almacenamiento.
* Las plantillas y las variables le permitirán crear vistas completas de los datos con un esfuerzo mínimo, y las alertas le advertirán sobre los problemas que se producen cuando está ocupado en otro lugar.
* Finalmente, explorará todo el poder y la extensibilidad de Grafana. Verá cómo escalar Grafana y tratar su configuración y tableros como código. 
* Utilizará la API de Grafana para automatizar procesos y aprovisionar nuevos entornos. 
* Incluso podrá echar un vistazo a algunas de las mejoras disponibles en la versión Enterprise de Grafana.

## 20.4. Grafana en la nube (Capítulo 1)
Como una herramienta de código abierto ampliamente utilizada, Grafana se puede implementar en un número casi ilimitado de formas y en escalas que van desde una sola instancia en una Raspberry Pi de bolsillo hasta implementaciones multirregionales de alta disponibilidad con cientos de nodos. Descubrir la mejor manera de implementarlo para su propio entorno puede parecer un poco desalentador.

Afortunadamente, Grafana también está disponible en la forma de software como servicio (SaaS), lo que significa que otra persona ya ha hecho todo el trabajo para configurarlo correctamente y ponerlo a su disposición para registrarse y usarlo automáticamente. Dado que Grafana es de código abierto, cualquiera puede alojar un servicio SaaS Grafana. Y debido a que Grafana continúa creciendo en popularidad, hay un número creciente para elegir.

### 20.4.1. Creación de una cuenta en Grafana Cloud
Inicie visitando la página web [www.grafana.com](www.grafana.com) y oprima el boton **Crear una cuenta gratis**. La cuenta que ya creamos está en la dirección [ericdavila.grafana.net](https://ericdavila.grafana.net/a/cloud-home-app). 

### 20.4.2. Un rápido repaso de Grafana en la nube
Aunque se revisará la funcionalidad de Grafana en más detalle, primero se tomará un tour de la interfase.  

#### 20.4.2.1. Navegando por Grafana
En la izquierda está una barra de menú con un conjunto de íconos de arriba a abajo. Esta es la _barra de navegación_ de Grafana, la cual provee enlaces rápidos a las funcionalidades principales ofrecidas por Grafana. La “G” naranja estilizada en la parte superior de la barra de navegación es el logotipo de Grafana, y al hacer clic en ella, siempre accederá a la página de inicio de Grafana. De forma predeterminada, esta página es una descripción general de los paneles y alertas que ha configurado, además de enlaces útiles para instalar complementos y administrar su cuenta de Grafana Cloud. Pero esto se puede personalizar o se puede configurar para presentar cualquier tablero que desee. Los otros botones hacia abajo, en la barra de navegación, le ayudarán a encontrar o crear _tableros de control o cuadros de mando (dashboards)_, explorar datos, crear y manejar reportes y alertas, manejar fuentes de datos y otros ajustes, y exponer funcionalidades extras ofrecidas por _plugins_.

#### 20.4.2.2. Cuadros de mando (dashboard) y páneles
Los _cuadros de mando_ son la parte más importante de Grafana y como tal ocupan el mayor espacio en la interfase. Todo fuera de los controles del _cuadro de mando_, en la parte de arriba de la pantalla y en la _barra de navegación_ es el espacio del _cuadro de mando_.

Un _cuadro de mando_ es una colección de _páneles_. Los _páneles_ son las reales cartas, gráficas, números, tablas y otros objetos que muestran los datos. Por diseño, Grafana puede usar cualquier pánel con cualquier fuente de datos, de forma que sin considerar de dónde están sus datos, usted tiene las mismas opciones para visualizarlos. Esto significa que usted puede combinar datos de múltiples y diferentes fuentes de datos y aún tener una representación uniforme de todo en un solo lugar. Hay muchos tipos de _páneles_ en Grafana, por lo que probablemente alguno de ellos cubrirá la forma como usted quiere representar sus datos. Pero además, con los _plugins_ se pueden agregar páneles que ofrecen adicionales formas de visualizar sus datos.       

#### 20.4.2.3. Opciones de Cuadros de Mando
Cuando se tenga abierto un _cuadro de mando_ se verá un conjunto de controles del _cuadro de mando_. En la parte superior izquierad se verá la carpeta del _cuadro de mando_ y sus subcarpetas. El ícono de la parte superior más a la derecha, con una forma de un engranaje, permitirá abrir el menú para los _ajustes del cuadro de mando_. El ícono de la parte superior más a la derecha, con una forma de pantalla, permitirá cambia el _modo de vista_ de Grafana.

##$ 2.4.3. Creación del primer Cuadro de Mando
Inicialmente crearemos algunos datos de muestra aleatorios, para tener una primera impresión del usos de Grafana.

#### 2.4.3.1. Agregando páneles
En la _barra de navegación_ escoja el ícono de cuatro cuadrados y luego seleccione _agregar cuadro de mando_. Escoja agregar panel y luego aplique. Se mostrará una gráfica de línea de una serie de tiempo.

Luego vuelva a escojer agregar panel. En la parte superior de la configuración del panel escoja la flecha de menú desplegable y seleccione "Gauge" y luego aplique. 

#### 2.4.3.2. Trabajando con páneles
Se puede cambiar el tamaño y la proporción de un panel solo con hacerle click y arrastrar. Para mover un panel, haga click y mantenga en el _título del panel_ y arrastre hasta donde lo quiera ubicar. Los otros páneles se reajustarán, ya que los _tableros de mando de Grafana_están arreglados en una malla. Los páneles automáticamente se ubicarán en la locación de malla más cercana, aeegurando que nada quede perdido o escondido detrás de otro panel.


 
 
      