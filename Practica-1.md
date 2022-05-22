# Practica 1

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P1/wiki/MainWiki.JPG)

## Introducción:

Practica número 1 de la asignatura laboratorios de tecnologías audiovisuales en la web.

***

## Front-end
* Creación de páginas html. Pagina principal y de la tienda y otras paginas con diferentes productos. Además de la página de error.
 
* Creación de estilos con CSS. Con CSS se le ha dado estética a las diferentes páginas

## Back-end

Para realizar el servidor web se ha utilizado nodejs. Además de los siguientes módulos:

    // modules
    const http = require('http');
    const fs = require('fs');
    const url = require('url');

El puerto utilizado por el servidor es el 9090.

    const PUERTO = 9090;

Inicializamos los distintos tipos de extensión, que posteriormente será almacenada para su uso.

    var mine = {
        '/'    : 'text/html',
        'html' : 'text/html',
        'css'  : 'text/css',
        'jpg'  : 'image/jpg',
        'js'   : 'text/js',
        'png'  : 'image/png',
        'gif'  : 'image/gif',
      
    };

Creación del servidor con una función de retrollamada

    //-- Server
    const server = http.createServer(function (req, res) {


Posteriormente se procede a la extracción de la URL:

    //url solicitada
    let filename = ""
    const myUrl = new URL(req.url, 'http://' + req.headers['host']);
    console.log("\nSe ha solicitado el recurso: " + myUrl.pathname);


Un aspecto importante del servidor es la detección de errores, el código 200 corresponde a un correcto petición a la que responder sin problemas. En caso de error se responderá con el código 404 y se mostrará la página de error.

        fs.readFile(filename, function(err, data){

         //si hay error
         if (err) {           
             data = fs.readFileSync('./error.html')
             res.writeHead(404, {'Content-Type': 'text/html'});
             res.write(data);
             res.end();
            
         }else{
             res.writeHead(200, {'Content-Type': mine[content_type]});
             res.write(data);
             res.end();
          }
      });

## Manual de usuario

La tienda creada a través de nodejs es una tienda de guitarras. Podemos navegar por las distintas páginas de la tienda. Cuando accedamos a una pagina de la tienda que no exista, se nos mostrará la pagina de error.
Para arrancar la tienda tenemos en primer lugar que descargar la carpeta de la [práctica1](https://github.com/TheChupacabras/LTAW-Practicas/tree/main/P1). Una vez descargada accedemos a la ubicación con el terminal. Dentro de la ubicación de la carpeta ejecutamos en el terminal: 
     
      node tienda.js

Una vez ejecutado el servidor para acceder a la web lo hacemos através de la url http://127.0.0.1:9090/ en el navegador web.
![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P1/wiki/MainWiki.JPG)

Dentro de la pagina web podemos seleccionar las diferentes paginas pinchando sobre las fotos y la barra de tareas.

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P1/wiki/GuitarraWiki.JPG)

En caso de acceder a una pagina que no exista o una pagina cuya función aun no se ha desarrollado nos trasportará a la página de error.

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P1/wiki/ErrorWiki.JPG)

### Mejoras:
* Se ha añadido estilo a cada página web con html/CSS