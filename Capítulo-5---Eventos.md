Para poder desarrollar la lógica de nuestra acción, primero es necesario entender los eventos que se producen durante la conversación y cómo interactuar con ellos. Javascript es el lenguaje con el que se implementa la lógica de los eventos. (Es necesario tener un conocimiento medio de Javascript para entender los próximos capítulos).

**1. newConversation():** Este evento se produce cuando se inicia una conversación dónde el usuario quiere realizar esta acción.

**2. nombreDelParametroSetValue():** Este evento se produce cuando se da valor a un parámetro concreto de la conversación.

**3. endConversation():** Este evento se produce antes de terminar la conversación.

Todos estos eventos reciben cómo parámetro la conversación que hay en curso con el usuario serializada en JSON.
 
El objeto conversación esta formado por los siguientes atributos:
1. valid: Indica si el evento es válido. Si se devuelve falso en el evento newConversation(), se cancela la acción; si se devuelve falso en el evento nombreDelParametroSetValue(), se vuelve a pedir el parámetro y si se devuelve falso endConversation(), se indica al usuario que la acción no se ha finalizado correctamente.
2. prompts: Se puede sobrescribir el mensaje que el Bot nos muestra por defecto devolviendo un prompt para cada lenguaje en que este soportado el intent.
3. conversation: Hace referencia a la conversación que el Bot mantiene con el usuario. Si se retorna la conversación con el atributo cancel verdadero, se cancela la acción.

![](https://github.com/joseprecio97/ariadna_bot_service/blob/master/wiki_images/eventos_1.PNG)

En el [próximo](https://github.com/joseprecio97/ariadna_bot_service/wiki/Cap%C3%ADtulo-6---Sumando-par%C3%A1metros) capítulo aprenderemos a implementar estos eventos en el caso del Bot que se está creando en este tutorial.