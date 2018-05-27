Para las siguientes lecciones hemos creado un intent con el que tenemos la intención de realizar una suma.

El intent desde el que partimos es el siguiente. (Puedes volver a consultar los capítulos anteriores si tienes dudas sobre como crear un intent):
 
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_1.PNG)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_2.PNG)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_3.PNG)

Los parámetros son datos que se necesitan para llevar a cabo la acción que estamos configurando en Ariadna Bot Service.
Algunos pueden ser o no requeridos, pueden ser cadenas de texto o un número y puede que sean un listado de valores.
Desde el portal de administración de Ariadna Bot Service es muy fácil añadir parámetros a nuestras acciones. ¡Empecemos!

Como hemos dicho al principio del capítulo, vamos a crear una acción que nos sume dos valores. Por lo tanto, los dos parámetros que tenemos que crear son los dos números a sumar.
Para ello hacemos click sobre parámetros del punto de menú intent.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_4.png)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_5.PNG)

Si tenemos parámetros requeridos, la acción no se terminará hasta que todos ellos tengan valor. Por lo tanto, tenemos que indicar al Bot cómo pedirnos el valor de ese parámetro.
Para ello hacemos click sobre el botón prompts del parámetro:

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_6.png)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_7.png)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_9.PNG)

Tenemos que introducir un prompt para todos los lenguajes en que está disponible la acción.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_8.PNG)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_10.PNG)

Finalmente y no menos importante indicamos a nuestro Bot cómo responder cuándo se finalice la acción:

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_11.PNG)
![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_12.PNG)

Para probar nuestra acción, reiniciamos el servicio web y chateamos con el Bot desde el escritorio.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/parametros_13.PNG)

Llegados a este punto, nuestro Bot es capaz de pedirnos valores pero no le hemos indicado que hacer con ellos.
Esto lo veremos en el [próximo](https://github.com/joseprecio97/ariadna_bot_service/wiki/Cap%C3%ADtulo-4-Creando-par%C3%A1metros) capítulo.