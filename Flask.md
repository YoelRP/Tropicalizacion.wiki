![Flask](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3c/Flask_logo.svg/460px-Flask_logo.svg.png)

Este es un microframework esto ya que tiene pocas dependencias de los tipos de bibliotecas está escrito en python y basado en las herramientas de werkzeug , una de las principales características de Flask es su simplicidad y flexibilidad, esto quiere decir que el desarrollador puede tener más control, si se desea enfocar en la experiencia on en el aprendizaje es más recomendable que otras como Django 

Características 

* Contiene un servidor y un debugger 
* Tiene una unidad de pruebas integrada
* Usa Jinja2 como template

## Modo de depuracion
el 

## Inicio en Flask
Para iniciar con flask lo primero instalar el mismo lo cual lo podemos hacer fácilmente mediante el uso de pip y el comando 
`pip3 install flask --user`


### Hello world 

`from flask import Flask`

`app = Flask(__name__)`

`@app.route("/")`
`def hello():`
  `return "Hello, World!"`
  
`if __name__ == "__main__":`
  `app.run()`


### Quickstart 
[Quickstart](http://flask.pocoo.org/docs/0.12/quickstart/#debug-mode)

### Tutorial 
[Tutorial ](https://www.youtube.com/watch?v=zRwy8gtgJ1A&t=191s)

