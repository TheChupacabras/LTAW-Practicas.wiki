# Practica 3

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P3/wiki/chat.JPG)

## Introducción
En esta práctica vamos a programar una aplicación Web de Chat, utilizando websockets a través de la biblioteca Socket.io

***

## Front-end
Para realizar el front se ha utilizado una pagina html acompañada con su estilo en css. Estos dos archivos se encuentran en la carpeta public acompañados de las fotos y audios necesarios para el funcionamiento de la práctica.

***

## Back-end

Para crear el chat se ha utilizado nodejs. El servidor del chat se encuentra en el archivo **chat-server.js**. En primer lugar el código requiere los módulos a utilizar.
    
    //-- Cargar las dependencias
    const socket = require('socket.io');
    const http = require('http');
    const express = require('express');
    const colors = require('colors');

Luego se inicializan algunas variables, el puerto y se gestiona la creación del servidor

    const PUERTO = 8080;
    var seudonimo = [];
    var usuario = 0;
    nombreusuario = [1];
    const tiempoTranscurrido = Date.now();
    const hoy = new Date(tiempoTranscurrido)
    //-- Crear una nueva aplciacion web
    const app = express();

    //-- Crear un servidor, asosiaco a la App de express
    const server = http.Server(app);

    //-- Crear el servidor de websockets, asociado al servidor http
    const io = socket(server);

    //-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
    //-- Definir el punto de entrada principal de mi aplicación web
    app.get('/', (req, res) => {
    res.sendFile(__dirname + "/public/main.html");
    });

    //-- Esto es necesario para que el servidor le envíe al cliente la
    //-- biblioteca socket.io para el cliente
    app.use('/', express.static(__dirname +'/'));

    //-- El directorio publico contiene ficheros estáticos
    app.use(express.static('public'));


A través del módulo socket pedimos el nick al cliente con el que se ha identificado en el chat, aumentando a su vez una variable acumulativa que nos sirve para saber el número de usuarios conectados. Una vez establecido el nombre se manda un mensaje al resto de usuarios conectados indicando que un usuario nuevo se ha conectado. Además de un mensaje de bienvenida que es únicamente visible para este. 

    //-- Evento: Nueva conexion recibida
    io.on('connect', (socket) => {
  

    //-- pedimos un nick al usuario
    socket.on("nick", (nick) => {
    seudonimo.push(nick);
    usuario += 1;
    nombreusuario.push(socket.id);
  
    socket.send('<p style="color:red">' + "Bienvenido" + '</p');
    console.log('** NUEVA CONEXIÓN **'.yellow);
   
    var index = nombreusuario.indexOf(socket.id);
    io.send('<p style="color:red">' + "Se ha conectado " + seudonimo[usuario-1] + '</p');
  
Posteriormente encontramos los eventos correspondientes a la desconexión de usuarios, restando en una unidad nuestra variable de numero de usuarios cuando un cliente se desconecta, además de un mensaje genérico para todos los usuarios indicando la desconexión. 
 
     //-- Evento de desconexión
     socket.on('disconnect', function(){
     console.log('** CONEXIÓN TERMINADA **'.yellow);
     usuario -= 1;
     io.send('<p style="color:red">'+ nick + " ha abandonado el chat" + '</p');
     let cliente = seudonimo.indexOf(nick);
     seudonimo.splice(cliente, 1);
      });  
Por ultimo están los eventos de mensaje en el chat. Los mensajes son visibles para todos los usuarios conectados a excepción de los comandos, que estos son solo visibles para quien los solicita. Todos los comandos son inicializados con el carácter "/".

    socket.on("message", (msg)=> {
    
     if (msg== '/help') { 
     socket.send('<p style="color:red">' + "Los comandos permitidos son:"   + "<br/>/list: Devolverá el número 
     de usuarios conectados" +
      "<br/>/hello: El servidor nos devolverá el saludo"  + "<br/>/users: Nos devolverá los nombres de los 
     usuarios conectados" + "<br/>/date: Nos devolverá la fecha");   
     } else if (msg== '/list') { 
        socket.send('<p style="color:red">' + "Hay: " + usuario + " usuarios conectados" + '</p');
     } else if (msg== '/hello') { 
        socket.send('<p style="color:red">' + "El servidor manda saludos a usuario" + usuario +  '</p');
     } else if (msg== '/date') { 
        socket.send('<p style="color:red">' + hoy.toDateString() +  '</p');
     } else if (msg== '/users') { 
        socket.send('<p style="color:red">' +  "Actualmente estan conectados " + seudonimo  + '</p');
     } else if (msg.split("/")[0] == "") {  
        socket.send('<p style="color:red">' + "Comando no valido consulte /help para ver los comandos 
        disponibles" + '</p'); 
      
     } else {
       console.log("Mensaje Recibido!: " + msg.blue);
       var index = nombreusuario.indexOf(socket.id);
       //-- Reenviarlo a todos los clientes conectados
       io.send(nick +  ': ' + msg);
     }
    });

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P3/wiki/Comandos.JPG)

El archivo js correspondiente a la configuración del cliente se encuentra en la carpeta **public** y se llama **chat-client.js**.
El archivo comienza con la inicialización de los elementos html y el audio que se reproduce al recibir un mensaje 

    //-- Elementos del interfaz
    const display = document.getElementById("display");
    const msg_entry = document.getElementById("msg_entry");
    const nickname = document.getElementById("nick");
    const music = new Audio('meow.mp3');

Posteriormente se solicita al cliente el nombre de usuario con el que identificarse para su posterior envio al servidor.

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P3/wiki/nick.JPG)

Además 2e crea el websocket para la comunicación entre servidor y cliente y se configura el envío de mensajes por parte del cliente.



    var nick = prompt("Escriba su nick");
    console.log(nick);

    //-- Envio el nick al servidor
    socket.emit('nick', nick);

    socket.on("message", (msg)=>{
      display.innerHTML +=   msg + '</p>';
      music.play();
      });

    //-- Al apretar el botón se envía un mensaje al servidor
     msg_entry.onchange = () => {
      if (msg_entry.value)
        socket.send(msg_entry.value);
  
    //-- Borrar el mensaje actual
    msg_entry.value = "";
    }

***

### Manual de usuario

Descarga la carpeta de la [Practica 3](https://github.com/TheChupacabras/LTAW-Practicas/tree/main/P3) y dirígete con un terminal a la ubicación de la carpeta.

1. Instala los modulos necesarios con **npm install**

2. Ejecuta **node chat-server.js**

3. Abre un navegador web y accede a **http://127.0.0.1:8080/**

4. Introduce un nick con el que serás visible para el resto de usuarios

El chat ya está listo para enviar mensajes al resto de usuarios. Además existe una función para escribir comandos, los cuales son:

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha
* /users: Devuelve el nombre de los usuarios conectados.


## Mejoras 
* Se reproduce un sonido cuando se reciben mensajes.
* El comando /users devuelve el nombre de los usuarios conectados.
* El chat permite utilizar nicks para la identificación.
* Mejoras visuales