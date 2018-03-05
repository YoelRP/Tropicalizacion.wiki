Este es el Wiki para el TCU de Tropicalización de la tecnologia !


# Desarrollo de paginas Web 

Esta es una guia para desarrollar paginas web con el obejetivo de ayudar a selecionar los [Frameworks](https://github.com/YoelRP/Tropicalizacion/wiki/framework) adecuados para su proyecto los cuales le daran a los desarrolladores lo basico para comenzar a crear una plataforma , exiten varias clasificaciones pero nos efocaremos en [MVC](https://github.com/YoelRP/Tropicalizacion/wiki/Model%E2%80%93view%E2%80%93controller) .

# Vistas 
Para lograr elegir correctamente cada uno de los frameworks para las vistas se tienen multiples opciones pero analizaremos solo 3 que son  [bootstrap](https://github.com/YoelRP/Tropicalizacion/wiki/Bootstrap), [Foundation](https://github.com/YoelRP/Tropicalizacion/wiki/Foundation) y [Skeleton](https://github.com/YoelRP/Tropicalizacion/wiki/Skeleton).

## Similitudes 

Los 3 son libres y se puede editar su código para hacer mejoras, contienen 
* Barra de navegación
* Botones
* Paginación
* Etiquetas
* Barra de progreso
* Sistema de grillas

## Ventajas de Bootstrap
* Tiene una de las comunidades más grandes con más de 41,000+ preguntas en Stack Overflow

* Mayor compatibilidad con el navegador

 Puede usar Less o Sass
## Ventajas de Foundation
* Tiene un enfoque más personalizable 
* No tiene necesidad de clases extra ya que tiene  aspectos básicos de CSS incorporados
* Admite un desarrollo rápido de proyectos.
## Ventajas de Skeleton

* Es el más ligero y sencillo de los 3 tiene solo 400 líneas de código 
* Está orientado a dispositivos móviles 

La elección de Framework depende de los diseñadores sucede lo mismo que cuando se elige un lenguaje de programación depende de la orientación que se quiere , el objetivo, el soporte del mismo, pero para cada uno de estos se encontró al menos un tutorial . 

# Modelos 
Para los modelos tenemos dos tipos los SQL como [MySQL](https://github.com/YoelRP/Tropicalizacion/wiki/MySQL) y noSQL como [MongoDB](https://github.com/YoelRP/Tropicalizacion/wiki/MONGO-DB) , en este wiki nos enfocaremos en estos dos  sistema de gestión de bases de datos uno de cada clase para dar opciones al diseñador.



MySQL	
* Transacciones ÁCIDAS
* Mesa	
* Fila	
* Columna	
* Índice secundario	
* JOINs	
* AGRUPAR POR	

MongoDB
* Transacciones ÁCIDAS 
* Colección
* Documento
* Índice secundario
* Documentos incrustados, $ lookup y $ graphLookup
* Canalización de agregación

Ventajas de MongoDB
* Crear aplicaciones más rápido
* Manejar tipos de datos muy diversos
* Administrar aplicaciones de manera más eficiente a escala.


Ventajas de MySQL

* Aplicación que requiera transacciones de múltiples filas.
* Muy amplia documentacion 

# Controladores 
Para los controladores vamos a analizar  [Flask](https://github.com/YoelRP/Tropicalizacion/wiki/Flask) y  [Django](https://github.com/YoelRP/Tropicalizacion/wiki/Django); Estos son dos de los mas usados frameworks para backend. 
Mucha de la diferencia de estos dos esta en su filosofia mientras Flask se mantiene ligero y flexible, mientras Django es extenso tiene todo lo que es necesario para  la plataforma   

Ventajas Django

* Bootstrapping  tools built (Esta preparado para usar Bootstrap )
* Tiene una comunidad mucho más grande que Flask 
* Documentacion extensa 
* Puede usar bases de datos NoSQL 

Ventajas Flask  
* Es más ligero tiene muchos menos lineas de codigo
* Es mas facil de usar 
* Generalmente puede tener un mayor rendimiento que Django 

