# Practica 4

![](https://github.com/TheChupacabras/LTAW-Practicas/blob/main/P4/wiki/App.JPG)

## Introducción
En la practica 4 gracias a  Electron vamos a convertir el servidor de chat de la práctica 3 en una aplicación nativa. El objetivo será que personas sin muchos conocimientos puedan descargarse esta app para sus plataformas, ejecutarla y ya tendrán el chat disponible para conectarse desde los dispositivos de su red privada: móviles, portátiles, tablets... y chatear entre ellos en su casa.

## Front-end
En la carpeta **Chat** se encuentran todos los archivos html y css que forman el front de la aplicación, es igual que en **la practica 3** pero se le han añadido los correspondientes a la aplicación.

## Back-end
Tenemos los archivos **main.js** que es el mismo que en la p3 y el archivo **index.js**

El archivo index.js comienza con la inicialización de los paquetes.
     
     const electron = require('electron');
     const address = require('ip');

Después se procede a la obtención de elementos del archivo html.

     //-- Obtener elementos de la interfaz
     const btn_test = document.getElementById("btn_test");
     const display = document.getElementById("display");
     const info1 = document.getElementById("info1");
     const info2 = document.getElementById("info2");
     const info3 = document.getElementById("info3");
     const info4 = document.getElementById("info4");
     const info5 = document.getElementById("info5");
     const info6 = document.getElementById("info6");
     const print = document.getElementById("print");

Se procede a acceder a la API para obtener la información del sistema.

    info1.textContent = process.versions.node;
    info2.textContent = process.versions.electron;
    info3.textContent = process.cwd();
    info4.textContent = process.versions.chrome;

Se configura el botón que al pulsarlo genera un mensaje de prueba.

     btn_test.onclick = () => {
     display.innerHTML += "TEST! ";
     electron.ipcRenderer.invoke('test', "Mensaje de prueba");
     console.log("Botón apretado!");
     }

recibimos los mensajes del proceso MAIN.
     electron.ipcRenderer.on('print', (event, message) => {
       console.log("Recibido: " + message);
       print.textContent = message;
       });

Obtención de la URL del chat server.

     electron.ipcRenderer.on('ip', (event, address) => {
       info6.textContent = address;
       console.log(address);
     });

Obtención del número de usuarios.
  
    electron.ipcRenderer.on('usuario', (event, usuario) => {
      info5.textContent = usuario;
      console.log(usuario);
    });
 
Impresión de mensajes en el display.

    electron.ipcRenderer.on('msg', (event, msg) => {
      display.innerHTML += msg + "<br>";
      });

## Manual de usuario.

Descarga la carpeta de la [Practica 4](https://github.com/TheChupacabras/LTAW-Practicas/tree/main/P4/Version-10) y dirígete con un terminal a la ubicación de la carpeta.

1. Instala los modulos necesarios con **npm install**

2. Ejecuta **npm start**

Una vez la aplicación en funcionamiento nos mostrará distintos datos de interés, entre ellos el link de acceso al chat-server. Nuestra aplicación también mostrará todos los mensajes que lleguen al chat server.

## Mejoras
Se han implementado diferentes mejoras visuales a la aplicación.
Se ha implementado el apartado dirección que permite ver el directorio del archivo