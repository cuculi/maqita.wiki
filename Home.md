Welcome to the maqita wiki!

### ****¿Cómo evitar la ingeniería inversa de un archivo APK?**
# Preguntado el 13 de Diciembre, 2012


Estoy desarrollando un pago de procesamiento de app para Android, y quiero evitar que un hacker acceder a los recursos, activos o el código fuente del APK de archivo.

Si alguien cambia el .apk de extensión .zip, a continuación, pueden descomprimir y acceder fácilmente a todos los de la aplicación de los recursos y activos, y el uso de dex2jar y Java decompiler, también pueden acceder al código fuente. Es muy fácil de ingeniería inversa APK de Android archivo - para más detalles, véase Stack Overflow pregunta ingeniería Inversa a partir de un archivo APK a un proyecto.

He utilizado el Proguard herramienta proporcionada con el SDK de Android. Cuando yo la ingeniería inversa de un archivo APK generados usando una firma de almacén de claves y Proguard, obtengo el código ofuscado. Sin embargo, los nombres de Android componentes permanecen sin cambios y un poco de código, como valores clave se utiliza en la aplicación, se mantiene invariable. Como por Proguard documentación de la herramienta no puede ofuscar los componentes mencionados en el archivo de Manifiesto.

Ahora mis preguntas son:

    ¿Cómo puedo evitar completamente la ingeniería inversa de APK de Android? Es esto posible?
    ¿Cómo puedo proteger a todos los de la aplicación de los recursos, bienes y código fuente para que los hackers no pueden hackear el archivo APK de alguna manera?
    Hay una manera de hacer hacking más difícil, o incluso imposible? ¿Qué más puedo hacer para proteger el código fuente en mi archivo APK?

* ## AFAIK, no hay ningún truco para completar la evitación de la ingeniería inversa.

Y también muy bien dicho por @inazaruk: Lo que usted hace para su código, un potencial atacante es capaz de cambiar en cualquier manera que ella o él se lo encuentra viable. Que, básicamente, no puede proteger a su solicitud de ser modificado. Y cualquier protección que poner ahí puede ser quitada.

    2. ¿Cómo puedo proteger a todos los de la aplicación de los recursos, bienes y código fuente para que los hackers no pueden hackear el archivo APK de alguna manera?

Usted puede hacer diferentes trucos para hacer hacking más difícil sin embargo. Por ejemplo, el uso de ofuscación (si es código Java). Esto por lo general se ralentiza ingeniería inversa significativamente.

    3. Hay una manera de hacer hacking más difícil, o incluso imposible? ¿Qué más puedo hacer para proteger el código fuente en mi archivo APK?

Como todo el mundo dice, y como usted probablemente sabe, no hay 100% de seguridad. Pero el lugar para comenzar para Android, que Google ha construido en el, es ProGuard. Si usted tiene la opción de incluir las bibliotecas compartidas, se puede incluir el código necesario en C++ para comprobar los tamaños de archivo, la integración,la etc. Si necesita agregar una externa de la biblioteca nativa de su APK carpeta de la biblioteca en cada generación, a continuación, puede utilizar el siguiente sugerencia.

Poner la biblioteca en la biblioteca nativa de ruta que por defecto es "libs" en la carpeta del proyecto. Si usted construyó el código nativo para la 'armeabi' de destino, a continuación, poner bajo libs/armeabi. Si fue construido con armeabi-v7a , a continuación, ponerlo bajo libs/armeabi-v7a.

## * AFAIK, usted no puede proteger los archivos en el directorio res más de lo que ellas están protegidos ahora.

Sin embargo, hay pasos que usted puede tomar para proteger su código fuente, o al menos lo que no, si no todo.

    El uso de herramientas como el ProGuard. Estos se ofuscar el código, y hacer más difícil leer cuando descompilar, si no imposible.
    Mover las partes más críticas del servicio fuera de la aplicación, y en un webservice, oculto detrás de un lenguaje del lado del servidor como PHP. Por ejemplo, si usted tiene un algoritmo que toma un millón de dólares a escribir. Obviamente usted no quiere que la gente robando de su aplicación. Mover el algoritmo y tienen que procesar los datos en un servidor remoto, y utilizar la aplicación simplemente con los datos. O el uso de la NDK para escribir de forma nativa .por lo que los archivos, que son mucho menos propensos a ser descompilados de los archivos apk. No creo que un descompilador .por lo que los archivos incluso existe a partir de ahora (y aún si lo hiciera, no sería tan bueno como el de Java descompiladores). Además, como @nikolay se menciona en los comentarios, debe utilizar SSL cuando la interacción entre el servidor y el dispositivo.
    Al almacenar los valores en el dispositivo, no guardarlas en el formato raw. Por ejemplo, si usted tiene un juego, y usted está almacenando la cantidad de moneda del juego que tiene el usuario en SharedPreferences. Imaginemos 10000 monedas. En lugar de ahorrar 10000 directamente, guardarlo usando un algoritmo como ((currency*2)+1)/13. Así que en lugar de 10000, ahorrar 1538.53846154 en el SharedPreferences. Sin embargo, el ejemplo anterior no es perfecta, y usted tendrá que trabajar para llegar a una ecuación que no perderá su moneda a errores de redondeo, etc.
    Usted puede hacer algo similar para el lado del servidor de tareas. Ahora, por ejemplo, vamos a tomar realmente su pago de procesamiento de la aplicación. Digamos que el usuario tiene que hacer un pago de $200. En lugar de enviar una cruda $200 valor para el servidor, enviar una serie de pequeñas, predefinidas, los valores que se suman a $200. Por ejemplo, un archivo o una tabla en el servidor, que equivale palabras con valores. Así que vamos a decir que Charlie corresponde a $47y John a $3. Así que en lugar de enviar $200, usted puede enviar Charlie cuatro veces y John cuatro veces. En el servidor, interpretar lo que quieren decir y agregar. Esto impide que un hacker de envío de valores arbitrarios a su servidor, ya que no sé a qué palabra corresponde a lo que es de valor. Como una medida adicional de seguridad, puede tener una ecuación similar a la del punto 3 de este, y así, cambiar las palabras clave de cada n número de días.
    Por último, se puede insertar al azar inútil código fuente en su aplicación, por lo que el hacker está buscando una aguja en un pajar. Inserción aleatoria de clases que contienen fragmentos de la internet, o simplemente funciones para el cálculo de las cosas al azar como la secuencia de Fibonacci. Asegúrese de que estas clases de compilación, pero no se utilizan por la funcionalidad real de la aplicación. Añadir la cantidad suficiente de estas falsas clases, y el hacker tendría un tiempo difícil encontrar su código real.

Con todo, no hay ninguna manera de proteger a su aplicación 100%. Usted puede hacer que sea más difícil, pero no imposible. Su servidor web podría verse comprometida, el hacker podría averiguar las palabras clave por el seguimiento de varios montos de las transacciones y las palabras clave que usted envíe para ello, el hacker podría minuciosamente ir a través de la fuente y averiguar qué código es un maniquí.

## * 

En ningún momento en la historia de la computación ha sido posible para prevenir la ingeniería inversa de software, cuando te dan una copia de trabajo de la misma a su atacante. También, en la mayoría de probabilidad, nunca será posible.

Con esto entendido, no es una solución obvia: no dar sus secretos a su atacante. Mientras que usted no puede proteger el contenido de la APK, lo que puede proteger es algo que no se distribuya. Normalmente este es el lado del servidor el software usado para cosas como la activación, los pagos, la regla de la ley, y otros jugosos trozos de código. Usted puede proteger los activos valiosos por no distribuirlas en su APK. En su lugar, configure un servidor que responde a las peticiones de su aplicación, los "usos" de los activos (lo que podría significar) y, a continuación, envía el resultado de vuelta a la aplicación. Si este modelo no funciona para los activos que tiene en mente, a continuación, puede que desee volver a pensar en su estrategia.

También, si su objetivo principal es prevenir la aplicación de la piratería: no te molestes. Ya ha grabado más tiempo y dinero en este problema que cualquier medida contra la piratería podría esperar a ahorrar. El retorno de la inversión para la solución de este problema es tan baja que no tiene sentido siquiera pensar en ello.
