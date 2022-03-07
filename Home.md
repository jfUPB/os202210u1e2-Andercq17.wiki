# Dentro de la carpeta de ejemplo, está todo implementado, el patrón directamente en su ejemplo.

# Explicación conceptual del patrón.
-> El patrón de diseño Observer, está diseñado como una comunicación de uno a muchos, siendo así, un patrón que permite notificar a todos los vinculados a ese "uno", si ha ocurrido un cambio de estado en el.
-mini ejemplos de este patrón son:

***La notificación de una tienda a sus clientes.

***La notificación de un técnico a sus jugadores.

***Comunicación de una empresa a sus empleados.

# Explicación de la implementación del patrón
-La implementación del patrón que se utilizó, fue un mundo simulado en el que los chocolates m&m están dentro de una maquina dispensadora y estos están esperando a ser sacados por un Dios (el usuario) y son avisados por la maquina dispensadora cuantos chocolates m&m fueron sacados para que ellos sepan. 

Esta maquina permite al usuario añadir chocolates, sacar chocolates, contar los chocolates, saber qué colores de chocolates hay, y por ultimo, también está la notificación de la maquina dispensadora a los chocolates cuantos fueron sacados de la maquina y cuantos quedan dentro de ella.

## Los métodos de la maquina no cambian mucho a una lista enlazada, solo que los que se enlazan son los chocolatitos haciendo de nodos, sin embargo si para comunicarle a los chocolatitos va a cambiar una bandera que cuenta como atributo de cada chocolate, si la bandera está en 1, los chocolates sabrán que hubo un cambio y reaccionarán a este cambio.


# Tutorial cómo usar el patrón
para poder usar el patrón, se tiene que guiar por medio del main. 

->primero estableces una maquina de chocolatitos

->le añades chocolatitos con el método "anadir", en este caso se estableció que fueran añadidos 10 por medio de un bucle que va creando chocolates m&m y los va añadiendo simultáneamente.

->luego pruebas la eliminación dentro de la maquina, esta eliminación se establecerá debido a un numero aleatorio, o puede ser establecido como bucle de igual modo. Cuando se realiza la eliminación, los chocolates se van sacando aleatoriamente dentro de la maquina y luego les notifica a los chocolates restantes cambiándoles la bandera de "actualizar".

->ya luego si quieres saber cuantos chocolates quedan solo tienes que utilizar la función que caracteriza esta accion (la puedes distinguir porque el nombre). Este método se implementa fácilmente debido a que la maquina tiene un contador como atributo de su clase, allí es solo agarrar el contador e imprimirlo.

-> Por ultimo está el método de "coloresm&m" o "coloresmandm", el cual va a recorrer la maquina pero antes crea cuatro variables de enteros donde se irá contabilizando cada color dentro de la maquina. Una vez crea las variables ahora sí empieza a recorrer la maquina, y como cada chocolatito tiene como atributo su color, entonces al ser recorrido hace 4 condiciones, donde si el atributo del chocolatito es de cierto color, entonces vaya aumentando el contabilizador de ese color, y una vez tenga toda la contabilización de todos los colores dentro de la maquina, entonces arrojará por consola el resultado.

->una vez entendido el funcionamiento de la maquina dispensadora de m&m, entonces procedemos con la compilación, y es que se necesita compilar todos los archivos para poder sacar un ejecutable, eso se hace con el compilador de gcc, utilizando el comando de "gcc [archivo a compilar] -o [ejecutable]", también hay otra maneras, pero te invita a mirar [este enlace](https://docs.microsoft.com/es-es/cpp/build/walkthrough-compile-a-c-program-on-the-command-line?view=msvc-170) donde Microsoft lo especifica mucho mejor.

->para ejecutar simplemente se utilizará las barras diagonales junto con el punto y el nombre del ejecutable, así "./[ejecutable]".

->Ya para acabar solo quedaría mirar los resultados reflejados en la consola.
 