*Copiar el archivo .env.example y cambiarle el nombre a .env
*Cambiar las variables de configuracion en el archivo .env

La aplicación funciona con un Firebase, que es una base de datos "serverless" en la Google Cloud.

No se requiere ningún tipo de configuración local de ninguna base pues esta se encuentra en la nube.
Tampoco se necesita configuración de un servidor web debido a que el ambiente es de desarrollo local.

Se corre con "npm run serve" como indico en la sección de comandos y para subir al servidor web de Firebase (que
no requiere configuración porque es un servicio llamado Firebase Hosting ya incluido al crear el proyecto).

Solo se necesita correr el comando `npm run build` y `firebase deploy --only hosting` como igualmente se marca en la sección de comandos.

No existe Apache, MySQL, NGINX, Oracle, Java, o ningún otro servicio necesario de instalar. La única herramienta a instalar es Node y la única configuración es insertar las claves de acceso al proyecto en el archivo ".env" como 
se indica para que el proyecto pueda conectarse a la nube y funcionar en un ambiente local de 
desarrollo o producción.