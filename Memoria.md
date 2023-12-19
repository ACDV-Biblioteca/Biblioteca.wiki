# Memoria del proyecto de Ingeniería del Software II - Biblioteca
## Miembros de la empresa
* Victor Centellas Castañares
* David García Rivera
* Antonio Linuesa Albarrán
* Carlos López Muñoz

## Introducción
En este informe, se detallarán las diversas actividades llevadas a cabo durante la creación del software destinado a la administración de una biblioteca. En la ejecución de este proyecto, aplicamos los métodos, técnicas y herramientas enseñadas en clase y presentadas en los laboratorios.

Construimos un sistema informático para la gestión de una Biblioteca. El proyecto tendrá una duración aproximada de 3 meses y el modelo de proceso que vamos a seguir es basado en un desarrollo incremental, ya que estará formado por diferentes iteraciones.

## Maven
Maven es la herramienta que hemos utilizado para desarrollar y automatizar el proyecto. Esta herramienta nos permite manejar las pruebas, el empaquetado, gestionar las dependencias del proyecto y el despliegue de la salida final. En resumen, Maven es una herramienta que nos permite la creación de la infraestructura de nuestro proyecto.

Usar Maven nos ha permitido:

* Generar documentación
* Generar informes
* Realizar la configuración del software
* Realizar publicaciones
* Generar builds
* Gestionar dependencias

## Metodología de desarrollo

En este proyecto la metodología de desarrollo que seguimos es una metodología llamada Scrum. Esta metodología nos permite trabajar de manera adaptativa mediante un ciclo iterativo incremental, para ello debemos dividir las tareas del proyecto en incrementos con una planificación mínima y una corta duración.

Las diferentes funcionalidades del software las describimos en historias de usuario. Estas historias de usuario pasaran a formar parte del product backlog, una pila de producto donde tendremos todo el trabajo que hay que realizar. Al comienzo del desarrollo del proyecto decidimos realizar las iteraciones por parejas, ya que tenemos una empresa formada por 4 integrantes, tras una recomendación del cliente optamos por realizar las iteraciones individualmente.

El progreso de un proyecto scrum se realiza en series de iteraciones o sprints, en nuestro caso los sprints tienen una duración aproximada de una semana o 2 semanas. En la reunión de planificación del sprint conformamos el sprint backlog, un subconjunto del product backlog con las historias de usuario objetivo del sprint. Los sprints tiene como objetivo crear un prototipo operativo.

Git hub nos permite organizar nuestro proyecto en el apartado projects. En este apartado nos creamos nuestras historias de usuario junto con el product backlog y el sprint backlog. A continuación mostramos una imágen de la planificación de un sprint, como podemos observar disponemos de diferentes columnas que nos van a servir para saber el estado de cada historia de uso (in progress, in review y done).

## Calidad
Para realizar los analisis de calidad utilizamos SonarCloud y lo configuramos siguiendo el pdf de la práctica 3. Tras la configuración del proyecto con SonarCloud ejecutamos un análisis con maven

<img width="1039" alt="image" src="https://github.com/ACDV-Biblioteca/Biblioteca/assets/70472512/beff4a44-06ef-4633-beee-23ec1e69d964">



## Testing 
Para el apartado del testing hemos realizado pruebas unitarias de solo algunos métodos de los controladores, ya que no disponiamos del tiempo y la capacidad suficiente de realizar el resto, se ha realizado tanto el diseño, como la implementacion. Dicho diseño es realizado en un 
[Tests-Biblioteca.xlsx](https://github.com/ACDV-Biblioteca/Biblioteca/files/13720071/Tests-Biblioteca.xlsx)

## Mantenimiento

El concepto de mantenibilidad de un producto software se mide en la capacidad de un producto software a ser modificado. Hay varios tipos de mantenimiento, el mantenimiento correctivo, el mantenimiento preventivo, el mantenimiento perfectivo y el mantenimiento adaptativo.

Hemos llevado a cabo un plan de mantenimiento correctivo con el objetivo de minimizar los bugs producidos en el software y cumplir el Qualitygate mencionado en el apartado de calidad.

Nos hemos apoyado en la herramienta SonarCloud para conocer el origen de los bugs y saber como corregirlos.


