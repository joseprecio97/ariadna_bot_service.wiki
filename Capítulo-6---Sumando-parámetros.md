Después de entender los eventos que se ejecutan en una conversación, vamos a ver como Ariadna Bot Service nos permite implementar la lógica de los eventos con un editor de código incorporado en el panel de administración. ¡Empecemos!.

El código que sumará los dos números introducidos por el usuario deberá realizarse al terminar la conversa, cuando los dos parámetros tengan valor y antes de dar por terminada la acción. Por lo tanto implementaremos el evento **endConversation()**.

Antes de empezar con el desarrollo del evento, tenemos que crear un parámetro en la acción dónde guardaremos el resultado de la operación.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/suma_1.PNG)

Este parámetro no será obligatorio, ya que le daremos valor en el evento endConversation y deberá ser numérico.

Para acceder al editor de código hacemos click sobre Script del punto de menú intent.
Desarrollamos la siguiente función:

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/suma_2.PNG)

Reiniciamos el servidor y probamos nuestro Bot.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/suma_3.PNG)
En el próximo capítulo enseñaremos a nuestro Bot a detectar parámetros de las frases de entrenamiento.