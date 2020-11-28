Instalar dependencias y requerimientos del proyecto
`npm install`

Correr ambiente de desarrollo
`npm run serve`

Compilar para subir a producción
`npm run build`

Subir a la nube de Firebase Hosting
`firebase deploy --only hosting`

* ¿Donde se tiene que instalar npm?
NPM se instala en la computadora del desarrollador para que pueda correr los comandos `npm install`, `npm run serve` y `npm run build`

* ¿Una vez instalado solo se corre el servicio de npm?
Si, NPM nunca se corre directamente. No es una aplicación, si no un manejador de paquetes. Solo se instala para poder correr el resto de comandos ya indicados.

* ¿Donde puedo ver que paquetes usa la aplicación?
En el archivo package.json se encuentra la lista de paquetes que son utilizados para el proyecto, así como
la versión exacta que utiliza. Sin embargo, no es necesario preocuparse por las versiones individuales pues
al correr "npm install" este comando utilizara ese archivo para instalar todo por ti localmente. 

De ser necesario actualizar las versiones de estos paquetes, se puede correr `npm update` y NPM se encargara de actualizar las versiones de manera que sean compatibles unas con otras.
