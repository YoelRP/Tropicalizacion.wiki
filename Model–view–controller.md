![MVC](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/ModelViewControllerDiagram2.svg/313px-ModelViewControllerDiagram2.svg.png)

Es un modelo de arquitectura de software muy usada para separar los datos de la lógica de negocio, es muy usado este esquema ya que nos permite tener seguridad , esto es usado en aplicaciones web cuyo objetivo es tener una estructura organizada que le da escalabilidad y organización 


## Componentes 


### Modelo 
 Este es el componente central es el que expresa el comportamiento de la aplicación y es la representación de las tablas en la base de datos para el caso de especies endémicas, este se puede ver como un objeto el cual tiene propiedades en este se pueden expresar los campos de variable con las características de las plantas. Este tipo de campos en el modelo son conocidos como Foreign key en muchas de estas aplicaciones de bases de datos.


### Controlador
 Esta sección es encarga de aceptar las entradas que se encarga de convertir esta en datos del tipo del modelo, este también puede enviar datos a las vistas si cambia la forma en que se presenta el modelo.

### Vista
Es como se presenta el modelo al usuario el usuario es lo que se usa para interactuar (es la interfaz de usuario )  

## Interacción de los componentes
* El usuario interactúa con la interfaz esto se logra mediante el teclado o este tipo de cosas 
* El controlador recibe las notificaciones  en forma de objeto por parte de las vistas 
* El controlador se comunica con el módulo para indicar el a este como debe modificar ,usualmente con las peticiones del usuario 
* La vista obtiene los datos del modelo cuando este ha cambiado y despliega estos 



## Gestion 
En muchos casos se utilizan aplicaciones para gestionar con mayor facilidad las diferentes partes del sistema, estas no cambian el concepto de este sino que solo facilitan el poner en práctica el uso de esto, las bases de datos se recomienda el uso mySQL o  MongoDB por el fácil uso de estos y la posibilidad de dar mantenimiento a estas bases de datos. 

