Para desplegar en heroku se uso el buildpack mars/create-react-app 


* Nos ubicamos en la carpeta de nuestro repo.
* Se inicia una app en heroku  : heroku create NOMBREAPP --buildpack mars/create-react-app
* Se pushea en el repo de heroku: git push heroku master


Mas info : https://github.com/mars/create-react-app-buildpack#usage

Para trabajar en local se tiene que crear un archivo .env: 
y establecer las url de la api y la fuente/carpeta de imagenes como variables de Entorno.


Librerias interesantes que uso:

* Ant Design https://ant.design/
* Material Ui https://material-ui.com/

Para trabajar con archivos locales por ejemplo un storage de imagenes se usa la extension:
* Web Server for Chrome : https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb

=============================================================
* Averiguar como usar Azure Static Web Apps