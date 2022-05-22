# Practica 4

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
