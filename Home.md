Para desplegar en heroku se uso el buildpack mars/create-react-app 


* Nos ubicamos en la carpeta de nuestro repo.
* Se inicia una app en heroku  : heroku create NOMBREAPP --buildpack mars/create-react-app
* Se pushea en el repo de heroku: git push heroku master


Mas info : https://github.com/mars/create-react-app-buildpack#usage