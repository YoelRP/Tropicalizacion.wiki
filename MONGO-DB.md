# Mongo DB 
tiene como caracteristica principal que es NoSQL lo que quiere deci que es una base de datos no ralacionada este tipo de mecanismos de de almacenamiento estas son utiliazadas para bigf data y aplicaciones web en tiempo real entre sus ventajas esta que se pueden crar documentos sin una estructura definida cada documento puede tener una estructura propia, la sintaxis puede varias entre bases de datos y se pueden agregar archivos sobre la marcha. 


## Uso 
Esta aplicacion es de codigo libre  libre y se puede descargar de github,
Windows despues de intalar se puede usar la terminal de windows 
usamos la terminal CMD 

usamos el comando "cd" para ir a la direccion  
`C:\mongodb\bin `

ahora ejecutamos el comando : 

`mongo `

usamos el comando 

`Show dbs `

para ver los las dbs basicas que tenemos 

luego de esto podemos usar el comando 

`use <nombre de la base de datos>`

para crear una base de datos con sus caracteristicas 

`db.<nombre de la clase >.insert<<atributo1:"valor",atributo2:"valor2",atributo3:"valor3">>`

en el caso de las plantas que es uno de los primeros proyectos en este TCU podemos usar por ejemplo: 

`db.plantas.insert<<Nombre : "Dactylorhiza sambucina" , familia:"Orchidoideae", tipo :"Hierba" >>`

podemos usar el metodo find para encontrar todos los datos dentro de un documento:
db.<nombre de la clase>.find()




