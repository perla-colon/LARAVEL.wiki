
**# Clonando un proyecto github**

Para iniciar un repo nuevo
Git init
Git remote add origin URL
Git pull origin master
Git config user.email “email”
Git config user.name “nombre git”



Después de instalar Laravel, debes configurar algunos permisos

sudo chmod -R 777 (folder donde clonaste el repositorio)

LO SIGUIENTE SE DEBE HACER DENTRO DE LA CARPETA DONDE TIENES EL PROYECTO

Instala dependencias con composer

	composer install
copiar archivo .env de ejemplo con:

	cp .env.example .env
Crear una nueva apy key

	php artisan key:generate

CREAR LA BASE DE DATOS
	mysql -u(usuario local) -p(contraseña)
	mysql> CREATE DATABASE notificaciones;

Posteriormente debes agregar las credenciales al archivo .env

	DB_HOST=localhost
	DB_DATABASE=notificaciones
	DB_USERNAME= tu usuario
	DB_PASSWORD= tu password
Luego debes migrar desde la consola con artisan en la carpeta del proyecto

	php artisan migrate 
Después ejecutar los siguientes comandos en la carpeta del proyecto
	sudo npm install
	npm run watch
Y en una consola nueva :
	 php artisan serve


Nota si no funciona npm run watch debes instalar node  con nvm
https://gist.github.com/d2s/372b5943bce17b964a79
Yo utilice esa versión
	nvm install v12.18.3
	nvm use v12.18.3
