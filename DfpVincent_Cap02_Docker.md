# 2. Django para profesionales, capítulo 2
Se seguirá el procedimiento para usar a Docker como el ambiente virtual para realizar el desarrollo.

## 2.1. Qué es Docker?
Docker es _una forma de aislar_ un sistema operativo completo via contenedores virtuales, los cuales son como un tipo de **virtualización**.

***Docker es una forma de implementar contenedores Linux!***

## 2.2. Ambientes virtuales Vs. Contenedores
Los ambientes virtuales son una forma de aislar los paquetes de Python. Se puede usar un ambiente virtual con **venv** de la librería estándar de Python, para instalar a Django en el computador.

La distinción importante entre _ambiente virtual_ y _contenedores Docker_ es que los _ambientes virtuales_ pueden _solamente aislar paquetes Python_. Ellos no pueden aislar programas que no son de Python, tales como las bases de datos PostgresSQL o MySQL. Un ambiente virtual aún se soporta en una instalación de Python a nivel de sistema global (en otras palabras, instalado en su computador). El ambiente virtual apunta a una instalación Python existente; él no contiene a Python en sí mismo.



