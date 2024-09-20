Las placas electrónicas de Arduino emplean el lenguaje C adaptado al desarrollo electrónico con el que podemos trabajar con señales digitales y analógicas, además de contar con todas las demás funcionalidades ya conocidas del lenguaje C, para poder programar el microcontrolador reprogramable con el que cuentan estas placas electrónicas. 
Instrucciones básicas
Antes de empezar a destacar las instrucciones básicas de la programación de ARDUINO, es importante destacar las dos principales estructuras de control que tenemos en el software de programación de Arduino, las cuáles son las 2 siguientes:  
•	void setup: Todas las líneas de código en el interior de esta estructura se ejecutarán inmediatamente, una única vez, cuando el código se haya compilado en el microcontrolador de la placa.

•	void loop: Todas las líneas de código en el interior de esta estructura de control se ejecutarán repetidamente, una vez que ya hayamos ejecutado aquellas líneas presentes en la estructura setup.
Las funcionalidades más importantes del lenguaje de programación de Arduino son aquellas que definen y/o realizan acciones sobre el estado de los distintos tipos de pines de nuestra placa. Entre estas funcionalidades destacan las siguientes: 
•	pinMode (pin, dirección): Esta instrucción se encarga de establecer el modo de operación que tendrá un determinado pin digital en concreto, el cuál vendrá determinado por el número que incluyamos en la característica ‘pin’, y dicho modo podrá especificarse como una entrada (dirección= ’INPUT’), indicando que vamos a recibir información por ese pin, o como una salida (dirección= ‘OUTPUT’), indicando que podremos enviar nosotros información por dicho pin.

•	digitalWrite (pin, estado): Se trata de una función encargada de configurar el estado lógico de un determinado pin digital, cuyo número está determinado por la característica ‘pin’, y su estado podrá estar definido de dos maneras distintas, las cuáles son ‘HIGH’ de forma que tendremos un 1 lógico a la salida del pin, o ‘LOW’, estableciendo un 0 lógico a la salida del pin.

Por ejemplo: las siguientes dos líneas de código establecen el pin digital de nuestra placa como una salida, sobre la que enviaremos información, y enviaremos un 1 lógico por dicho pin: 
pinMode(10,OUTPUT); (Importante siempre poner ; al final de cada línea de código)
digitalWrite(10,HIGH); 

Cabe destacar, que el nivel de tensión que el microcontrolador establece a la salida de un pin digital, es de 5V para el nivel ‘HIGH’ o uno lógico, y de 0v para el nivel ‘LOW’ o 0 lógico.

Es importante también destacar aquellas funcionalidades que producen una interrupción en la ejecución de las líneas del código C por parte del microcontrolador. Estas funcionalidades son:
•	delay(milisegundos): Función que hace que el microcontrolador de la placa electrónica detenga todas las tareas durante un tiempo en milisegundos dado por la característica ‘milisegundos’.

•	delayMicroseconds(microsegundos): Función que hace que el microcontrolador de la 
placa electrónica detenga todas las tareas durante un tiempo en microsegundos dado por la característica ‘microsegundos’.
Existe una instrucción que sirve para indicarlo al microcontrolador del ARDUINO que deje de ejecutar líneas de código. Esta instrucción se conoce como ‘Return’.
Es también interesante destacar, qué si queremos hacer algún comentario sobre alguna parte de nuestro código desarrollado, podemos escribir dos barras diagonales ‘//’, quedando toda esa línea de código establecida como un comentario, de forma que el microcontrolador no la ejecutará. En caso de que queramos hacer un comentario más extenso, que ocupe varias líneas de código, podremos escribir al comienzo un barra y asterisco ‘/*’ y al final del comentario, un asterisco y una barra ‘*/’, quedando todo el código entre ambos símbolos, establecido como un comentario.
Variables y Constantes
Tanto constantes como variables, son respectivamente, registros en la memoria del microcontrolador de la placa electrónica, no modificables y si modificables sobre los que podemos realizar operaciones comparativas, aritméticas y lógicas (Por eso mismo a la hora de programar un microcontrolador es importante que el código esté altamente optimizado para que la memoria de este no se sature, llevando a un incorrecto funcionamiento).
Algunos ejemplos de constantes, ya los vimos anteriormente, como lo son el ‘HIGH’, ‘LOW’, ‘OUTPUT’…
Existen distintos tipos de variables y constantes, entre los que destacan los siguientes: 
•	Int: Es un tipo de dato numérico que únicamente almacena datos enteros. La sintaxis para declarar una variable entera es la siguiente: Int dato=’16’ (Vemos que para asignar valores a una variable o constante, empleamos un único símbolo ‘=’). En caso de que introdujésemos un valor no entero, el microcontrolador descartaría la parte decimal, quedándose únicamente con la parte entera.
•	Float: Tipo de dato que almacena valores numéricos incluyendo los decimales. Es importante tener en cuenta la memoria del microcontrolador y el número de bits con los que trabaja, de forma qué si añadimos muchos números asociado a la parte decimal, no podremos incluir muchos números asociados a la parte entera.
•	Bool: Son datos del tipo booleano, de forma que solo podrán tener dos valores, ‘true’ y ‘false’. Estos valores también pueden establecerse con las constantes anteriormente definidas de ‘HIGH’ y ‘LOW’. Los únicos valores numéricos y/o constantes que pueden asociarse al valor ‘false’ son el valor cero y la constante ‘LOW’, mientras que cualquier otro número o la constante ‘HIGH’, se asocian al valor ‘true’.
•	Char: Dato que almacena en la memoria del microcontrolador un símbolo alfanumérico. Para almacenar como un símbolo alfanumérico, podemos igualar el dato al símbolo deseado entre comillas ‘’ o igualar dicho dato al número del código ASCII asociado a dicho símbolo alfanumérico en código en decimal, en binario (empezamos indicando que vamos a escribir un valor binario poniendo una ‘B’), en hexadecimal (empezamos indicando que vamos a escribir un valor hexadecimal poniendo ‘0x’) o en octal (empezamos indicando que vamos a escribir un valor octal poniendo ‘0’).
Operadores lógicos
Los operadores son aquellos símbolos empleados para realizar operaciones de cualquier tipo dentro del microcontrolador entre las distintas constantes y variables almacenadas en los registros de las memorias. 
En función del tipo de operación que vayamos a realizar, encontraremos unos operadores u otros: 
Operaciones y operadores comparativos
Son aquellas operaciones que comparan dos datos distintos, devolviendo una variable booleana en función de si tal operación es verdadera (‘true’) o falsa (‘false’). Las distintas operaciones comparativas, y como se definen en el software de programación de Arduino, son las siguientes: 
•	¡= : Distinto que
•	< : Menor que
•	<=: Menor o igual que 
•	== : Igual que
•	> : Mayor que
•	>=: Mayor o igual que 
Operaciones y operadores lógicos
Son aquellas operaciones digitales, es decir, aquellas asociadas a las 3 principales puertas lógicas, entre dos o más variables o constantes (excepto en el caso de la operación de la puerta lógica NOT, que opera sobre una única variable booleana) booleanas distintas.
Las distintas operaciones comparativas, y como se definen en el software de programación de Arduino, son las siguientes: 
•	¡ : Puerta lógica NOT
•	&&: Puerta lógica AND
•	|| : Puerta lógica OR
Operaciones y operadores aritméticos
Son aquellas operaciones fundamentales de las matemáticas entre dos o más datos diferentes almacenados en los distintos registros de memoria del microcontrolador, es decir, la suma, la resta, la multiplicación y la división. Estas cuatro operaciones aritméticas, se definen de la siguiente forma: 
•	+ : Suma
•	-  : Resta
•	* : Multiplicación
•	/ : División 
Estructuras de control
Las estructuras de control son empleadas para controlar el flujo de operación/ ejecución de nuestro código por parte del microcontrolador de la placa de Arduino, sin necesidad de tener que ejecutar todas las líneas del código, una detrás de la otra. Existen dos tipos de estructuras de control: Las estructuras de control condicional, y las estructuras de control repetitivas.
Estructura de control condicional
Este tipo de estructura de control, ejecutará el código en su interior una única vez (el interior de una estructura de control vendrá definido en la mayoría de casos entre llaves, ‘{‘ y ‘}’) siempre que se cumpla la condición asociada, siendo la condición interpretada por el microcontrolador como una variable booleana. Las principales estructuras de control condicional que existen son las siguientes: 
If: En caso de que una determinada condición se cumpla, se ejecutará todas las instrucciones que haya dentro de dicha estructura. La condición suele venir dada por el resultado de alguna operación (lógica, aritmética o comparativa) entre distintos datos. Es posible hacer que tengan que cumplirse varias condiciones, o que tenga que cumplirse solo una entre varias, haciendo usa para ello de los operadores lógicos, ya que la condición se está interpretando como una variable booleana, y solo se ejecutan las instrucciones dentro de la estructura de control condicional si la variable booleana resultante de la condición asociada es ‘true’, no realizándose dichas instrucciones en el caso de que tal condición asociada sea ‘false’. La sintaxis de la estructura es la siguiente: 
if(condición){
Instrucciones
}
Else: Esta estructura de control condicional siempre ha de venir acompaña previamente de una del tipo ‘If’. En caso de que la condición en un anterior ‘If’ no se cumpla, se cumplirán todas aquellas instrucciones que estén en el interior de esta estructura de control. La sintaxis de la estructura es la siguiente: 
else{
Instrucciones
}
Else if: Esta estructura de control condicional siempre ha de venir acompañada previamente de una del tipo 'If’ y otra del tipo ‘Else’. Tiene el mismo funcionamiento que la estructura ‘If’, y sirve para que podamos tener más de una condición posible. La sintaxis de la estructura es la siguiente: 
else if(condición){
Instrucciones
}
Sobre estas 3 estructuras de control, es importante destacar que una vez que hemos evaluado la condición de alguna, independientemente de que hayamos realizado o no las instrucciones asociadas a tal estructura, nuestro microcontrolador seguirá evaluando las condiciones del resto de estructuras, de forma qué si la condiciones asociadas a dos estructuras de control condicional de este tipo son verdaderas, ejecutaremos las condiciones asociadas a ambas.


Estructura de control repetitiva
Este tipo de estructura de control, ejecutará el código en su interior constantemente (el interior de una estructura de control vendrá definido en la mayoría de casos entre llaves, ‘{‘ y ‘}’) siempre que se cumpla la condición asociada, siendo la condición interpretada por el microcontrolador como una variable booleana. Las principales estructuras de control repetitivas que existen son las siguientes: 
•	For: Se repiten las instrucciones en el interior de la estructura, el número de veces que la condición sea verdadera. La sintaxis de esta estructura de control es algo compleja y se verá claramente a continuación: 
For(inicialización; condición;iteración){
Instrucciones
}
La inicialización sirve para dar un valor inicial (y declarar si queremos) a un dato que usaremos para controlar la condición. La condición será fija y es la que determina cuando ejecutamos la estructura de control. La iteración se encargará de ir alterando el valor del dato establecido en la inicialización
While: En esta estructura de control, se ejecutan repetidamente las instrucciones asociadas siempre y cuando la condición sea cierta. La sintaxis de la estructura es la siguiente: 
while(condición){
Instrucciones
}

Lectura digital
Antes de realizar la lectura digital de un pin, para ver la información de tensión de ese pin digital, es importante recordar que debemos de haber establecido previamente a ese pin digital como a un pin de entrada, que recordamos que puede hacerse de la siguiente forma: 
pinMode(pin,INPUT)
Una vez declarado como una entrada a dicho pin, para leer el valor digital de un pin, emplearemos la función digital de 'digitaRead(pin)', la cuál se trata de una instrucción que devuelve el valor lógico del pin seleccionado en código binario, es decir, como ‘true’ o como ‘false’. Esta función es de utilidad cuando queremos asociar un valor físico de nuestro circuito electrónico a una variable booleana de nuestro código a ejecutar por el microcontrolador. 
Es importante destacar los rangos de tensión que el microcontrolador interpreta como un 1 lógico o como un 0 lógico. Por lo general, los conversores A/D que vienen implementados en las placas de Arduino, tienen las 3 siguientes interpretaciones que les brindan al microcontrolador (suponiendo que la fuente de alimentación de nuestro circuito electrónico es de 5V, que es la que viene dada en la gran mayoría de placas electrónicas): 
•	0V a 1.8V: 0 lógico
•	1.8V a 2.5V: Estado indefinido; el microcontrolador interpretará un valor lógico aleatorio
•	2.5V 5V: 1 lógicas

Lectura analógica
Para leer el nivel de tensión analógica que existe en un pin analógico de la placa electrónica, hacemos uso de la instrucción ‘analogRead’.
La sintaxis de esta instrucción es: analogRead(pin)
Esta instrucción lee la tensión analógica que existe a en el pin, resultante de nuestro circuito electrónico, y le asocia a un número binario en concreto entre 0V y 5V (volvemos a suponer que la fuente de tensión de nuestro circuito electrónico es de 5V) que es el valor resultante de dicha lectura. El número binario asociado del nivel de tensión analógico, dependerá de la resolución del proceso de conversión A/D. Un caso muy común en las placas de Arduino es que el conversor de los pines analógicos sea de 1024 valores binarios, dándole el valor binario 0 al valor de tensión de 0V, y el valor 1023 en binario al valor de tensión de 5V.
Librerías
Las librerías son unos archivos de código que permiten ampliar el entorno de Arduino, brindando de funcionalidades extra. Por lo general, se distinguen 3 tipos de librerías, las cuales son las de tipo núcleo, las de tipo estándar y las de tipo contribuciones. La diferencia existente entre los distintos tipos de librería no nos será de gran interés a la hora de programar las líneas de código, sin embargo, es importante, en función del proyecto que queramos realizar, informarnos sobre las librerías que debemos de incluir a nuestro código. Para incluir una librería externa en nuestro código, usaremos la función ‘include’ precedida de una almohadilla, indicando entre llaves la librería que queramos añadir terminada en .h, tal y como vemos en la siguiente sintaxis: 
#include<librería.h>
Comunicación Serial
La comunicación serie consiste en el proceso de envío de datos de un bit a la vez sobre un canal de comunicación o un bus en concreto. En el caso de ARDUINO, la información se transmite en paquetes de 8 bits, es decir, en bytes. 
Para realizar una comunicación seria, empleamos la librería ‘Serial’, la cuál permite enviar y recibir de una forma muy sencilla la información a través del puerto USART. Este protocolo de comunicación debe de iniciarse indicando la velocidad a la que queremos que se de la comunicación, tal y como vemos en la función siguiente con su sintaxis: 
Serial.begin(velocidad);
Otras funcionalidades que pueden realizarse con la librería ‘Serial’ son las siguientes: 
•	Serial.print(val): Sirve para imprimir información por pantalla
•	Serial.println(val): Imprime información en pantalla haciendo un salto de línea
•	Serial.write(val): Escribimos un valor binario desde el Arduino al ordenador
•	Serial.read(val): Leemos el primer dato que llegó al microcontrolador
•	Serial.available(): Devuelve por pantalla la cantidad de datos que han llegado al microcontrolador del Arduino procedentes del ordenador
