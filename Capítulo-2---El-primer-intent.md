# Algunas configuraciones
En el capítulo anterior aprendimos como desplegar nuestro servicio web y comprobamos que podíamos acceder a la ventana de login.

Antes de proceder con la creación de nuestro primer intent, tenemos que configurar el usuario y contraseña que se empleará para acceder al portal de administración de Ariadna Bot Service entre otras configuraciones.

Para ello nos dirigimos al directorio dónde tenemos ubicado nuestro fichero .jar y hacemos botón derecho sobre él.
Abrimos el comprimido .jar con nuestro programa preferido, en nuestro caso [7-zip](https://www.7-zip.org/).

![Abrir fichero .jar](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/primer_intent_1.png)

El fichero de configuración es application.yml se encuentra en el directorio BOOT-INF\classes. Para editarlo podemos hacer click derecho sobre el y lo abrimos con nuestro editor de texto preferido.
Las configuraciones que hay que modificar en este fichero son las siguientes:

![Configuración](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/primer_intent_2.png)

1. Usuario y contraseña de acceso.
2. Sistema operativo sobre el que funciona el servicio web.
3. Url del servidor.

Hecho esto guardamos los cambios y cerramos el comprimido guardando los cambios y volvemos a arrancar el servicio web 
con el siguiente comando:

![Reiniciamos el servicio](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/install_3.PNG)

# Creando nuestro primer intent
Si hemos hecho bien los puntos anteriores, tendríamos que poder acceder al portal con los credenciales tutorial/tutorial.

Para acceder al menú de creación de intents, hacemos click sobre intents > crear nuevo intent.

![Abrir el formulario de creación de un intent](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/primer_intent_3.png)

En el formulario de creación de un intent escribiremos el nombre y seleccionaremos los lenguajes para los que se encuentra disponible:

![Datos nuevo intent](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/primer_intent_4.png)

Hecho esto, hacemos click sobre guardar y ya tendremos nuestro intent creado!

En el [próximo](https://github.com/joseprecio97/ariadna_bot_service/wiki/Cap%C3%ADtulo-3-Entrenando-a-nuestro-bot) capitulo enseñaremos a nuestro bot a detectar el intent que acabamos de crear y cómo dar respuesta a él.