![MongoDB](https://zdnet3.cbsistatic.com/hub/i/r/2017/10/19/58167892-60ef-4eec-a43a-3e5cda4a7ea5/resize/370xauto/44143a11635e1f75ab8ec36318aaa16d/mongo-db-logo.png)

# Mongo DB 



tiene como caracteristica principal que es NoSQL lo que quiere deci que es una base de datos no ralacionada este tipo de mecanismos de de almacenamiento estas son utiliazadas para bigf data y aplicaciones web en tiempo real entre sus ventajas esta que se pueden crar documentos sin una estructura definida cada documento puede tener una estructura propia, la sintaxis puede varias entre bases de datos y se pueden agregar archivos sobre la marcha. 


## Uso 
Esta aplicacion es de codigo libre  libre y se puede descargar de github [mongoDBGIT](https://www.youtube.com/redirect?q=https%3A%2F%2Fgithub.com%2FFaztTech%2Fmongodb-course%2Fblob%2Fmaster%2Ffirst-db.js&redir_token=6873QmRgjEyKgNmqbHmelonvRcp8MTUyMDIxMzgwMkAxNTIwMTI3NDAy&event=video_description&v=Apbk83XL8L8),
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

el comando 

`db `

muestra la base de datos donde estoy trabajando 

para crear una base de datos con sus caracteristicas 

`db.<nombre de la clase >.insert<<atributo1:"valor",atributo2:"valor2",atributo3:"valor3">>`

en el caso de las plantas que es uno de los primeros proyectos en este TCU podemos usar por ejemplo: 

`db.plantas.insert<<Nombre : "Dactylorhiza sambucina" , familia:"Orchidoideae", tipo :"Hierba" >>`

podemos usar el metodo find para encontrar todos los datos dentro de un documento:
db.<nombre de la clase>.find()

esta operacion tambien no permite sabe si alguno cumple un determinado valor por ejemplo
db.<nombre de la clase>.find({"valor": 15.0})

encuantra todos los que cumplan que en el campo de valor tener 15.0 tambian se puede usar para encontrar otras condiciones como

db.<nombre de la clase>.find({"valor": {$lt: 20.0}})

este va a buscar todos los que sean menores que 20 esto es porque lt= less than(menos que ) al igual hay otas condiciones como: 
* $lte menor o igual 
* $gt mayor 
* $gte mayor o igual 
* $ne No es igual 


para agregar mas de una condicion en forma de AND usamos una ","  y

para agregar mas en forma de or usamos $or : [{key1: valor1},{key2: valor2}]

tambien puedo limitar la cantidad de documentos 

db.<nombre de la clase>.limit(<cantidad de datos a limitar>)

tambien puedo pedir los datos ordenados con la funcion sort 

db.<nombre de la clase>.sort({valor:1})

