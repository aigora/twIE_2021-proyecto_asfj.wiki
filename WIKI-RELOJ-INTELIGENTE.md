#   RELOJ INTELIGENTE  

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/02862fafbf5d4549934a55e11ffcbcdc187fbfe8/Logo%20proyecto%20LSFJ.png?raw=true)

##  1. Presentación del proyecto

<p>Este es un proyecto realizado por 3 estudiantes, que consiste en realizar el software de un reloj inteligente. Este reloj inteligente es capaz de hacer varias funciones que hemos considerado que pueden ser útiles en nuestro día a día, como la implementación de un calendario en el cual se pueden definir eventos. Otras funciones que hemos considerado importantes son las del cronometro, temporizador, calculadora y GPS. </p>

##  2. Objetivos

* **Objetivos iniciales**

<p> Inicialmente, los objetivos que queríamos obtener era que nuestro reloj pudiera hacer varias funciones que eran dar la hora y la fecha, tener calendario, cronómetro, temporizador, ciclos de tiempo, un GPS y una calculadora. </p>

* **Objetivos obtenidos**

<p> Finalmente hemos conseguido que todos nuestros objetivos se cumplan e incluso hemos conseguido nuevas funciones que no estaban en nuestros objetivos principales. Nuestro reloj da la hora y la fecha al inicio del programa y luego puede hacer las distintas funciones que propusimos. Dentro del calendario podemos ver, añadir, editar o eliminar recordatorios. En los ciclos de tiempo podemos seleccionar el método pomodoro, el método tábata y crear nuestro propio ciclo de tiempo. Y en GPS tenemos las opciones de localización, radar covid y dirección. Hemos añadido la función de suerte, que tiene la opción de lanzar una moneda, lanzar un dado, elegir una carta de la baraja española y elegir entre 'n' opciones dadas por el usuario </p>

## 3. Funcionalidades implementadas

**a. Esquema**

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/master/Diagrama_Flujo.png?raw=true)

**b. Código**

<p> Todo el código lo hemos realizado en lenguaje C y hemos utilizado el programa CodeBlocks para ir comprobando como evolucionaba nuestro programa conforme avanzábamos añadiendo el código. El código del programa está formado por librerías, funciones, bucles, estructuras, ficheros, el uso de la tabla ASCII y ANSI escape codes. A continuación vamos a explicar cada parte detalladamente. </p>

* **Librerías**

    * _<stdio.h>:_ significa "standard input-output header" (cabecera estándar E/S), es el archivo de cabecera que contiene las definiciones de las macros, las constantes, las declaraciones de funciones de la biblioteca estándar del lenguaje de programación C para hacer operaciones, estándar, de entrada y salida, así como la definición de tipos necesarias para dichas operaciones.
 
    * _<time.h>:_ está relacionado con formato de hora y fecha es un archivo de cabecera de la biblioteca estándar del lenguaje de programación C que contiene funciones para manipular y formatear la fecha y hora del sistema. 

    * _<stdlib.h>:_ significa "standard library", es el archivo de cabecera de la biblioteca estándar de propósito general.

    * _<conio.h>:_ Esta cabecera declara varias funciones útiles para mejorar el rendimiento de la «entrada y salida por consola» desde un programa.

* **Constantes**

    * N: constante para la dimensión del mapa del gps.

    * colores/estilos: constante para modificar facilmente los colores y estilos de letra.

    * RESET: constante para resetear las modificaciones de color o estilo de texto.

    * LIMP: constante para "limpiar la pantalla" y empezar a escribir arriba. 

* **Funciones**

    * Explicación de las principales funciones

        * Random(): es una función que simplemente ahorra unas líneas sacando un número entero aleatorio menor que 50 mediante el uso de rand, dividiendo el número aleatorio, para sacar su resto.

        * int escribir_recordatorio (int n,char modo): función para escribir en el fichero de recordatorios. Escribirá n recordatorios. "modo" decide si el fichero se abre en modo escritura (eliminando lo que hubiera ya escrito) o en modo añadir (para continuar desde el ultimo recordatorio registrado).

        * void printEvento(evento x): función para sacar por pantalla la fecha y nombre de un evento. Esta función usa las estructuras definidas para guardar esos datos. 

        * int compFecha(fecha f1, fecha f2): función usada para comparar dos fechas. En el código es útil a la hora de comparar la fecha actual con la de cada recordatorio y así saber que recordatorios hay en el día de hoy, o si no hay ninguno. Devuelve dos posibles números según si son iguales o no las fechas.

        * void print_fyh(): función para sacar por pantalla la fecha y hora actual. Al estar en una función, esta se puede ejecutar en diferentes partes del programa y cada vez que se haga la hora estará actualizada.

        * int imprimir_fichero(int numeracion): está función saca por pantalla todos los recordatorios del fichero. La variable de numeracion decide si aparecen numerados o no los recordatorios (para ver todos los recordatorios aparecen sin numerar, pero para escoger cual se desea editar, sí). Devuelve el número de líneas. 

        * void imprimir_tipo_rec (char c, int nu): según se elija, sacará por pantalla los recordatorios tipo cumpleaños, tipo examen o tipo festivo. El tipo viene dado por "c" y "nu" será el número de líneas del fichero.

        * void copio_fichero(): esta función copia el fichero de recordatorios en un fichero temporal.

        * void editar_fichero(int nu, int ed, char edit): vuelve a copiar los recordatorios en el fichero original, copiándolos del fichero temporal y modificando lo que el usuario haya decidido. "nu" es el número de líneas/recordatorios totales, "ed" es el número de línea del recordatorio que se va a editar y "edit" es la variable que decide si se editará la fecha o el nombre del recordatorio.

        * char coincide (char a[]): esta función comprueba si el vector donde se almacena el tipo de recordatorio coincide con "cumple", "examen" o "festivo", para catalogarlo. Devuelve según cada caso una letra diferente.

* **Estructuras**

    * Estructura fecha: almacena 3 datos numéricos en cada fecha: día, mes y año.

    * Estructura evento: almacena en cada evento una cadena de caracteres "tipo" (para el tipo_de_recordatorio), otra cadena de caracteres para el recordatorio y una fecha (llama a la estructura anterior).

* **Ficheros**

    * Existen dos ficheros: Recordatorios_calendario.txt, donde se almacenan los recordatorios (fecha y nombre del recordatorio) y Recordatorios_copia.txt. La copia es un fichero que se usa temporalmente en la función de editar recordatorios.

    * El formato utilizado es CSV, separando los diferentes datos de cada línea con ";" en este caso. De tal manera que los datos quedan en cada línea de la siguiente manera: dia;mes;año;tipo_de_recordatorio;recordatorio\n  Escribiendo siempre la fecha en forma numérica y sin espacios en el tipo de recordatorio o en el recordatorio.

    * Los ficheros son muy útiles para guardar todos los recordatorios que se quieran y poder acceder a ellos fácilmente, además de poder crear, eliminar o editar.

    * Dependiendo que se va a hacer con los recordatorios, se accede a ellos en modo lectura (sólo leerlos), modo añadir (añadir a partir de los que ya hay) o modo escritura (eliminando lo que hay para empezar a crear otra vez). 


* **Tabla ASCII**

    * El código ASCII es un estándar para la representación de caracteres en cualquier dispositivo electrónico, haciendo referencia a una codificación fija que asigna a caracteres imprimibles como letras, números y signos de puntuación y a caracteres de control no imprimibles un código concreto, que al pasar por el dispositivo lo traduce y muestra el carácter deseado.

    * En el programa lo hemos utilizado ya que hay algunos caracteres que no se representan correctamente (es lo que pasa con aquellas palabras que llevan alguna tilde en una letra o con la letra 'ñ', por ejemplo) y pone símbolos extraños. Para poder representar estos caracteres lo que hay que hacer es sustituirlos por su valor en la tabla ASCII. Pongo un ejemplo: printf("Es muy dif%cil...\n", **161** )

![](https://2.bp.blogspot.com/-Qa7f2nO61TU/WOpRI1CwArI/AAAAAAAAAk8/Xpm2QQnpbG4ldPedlmIGlyzpNfgoi69KgCLcB/s1600/ASCII%252BExt.jpg)

* **ANSI escape codes**

    * Los códigos de escape ANSI se utilizan para dar formato a la salida de una terminal de texto y se basan en un estándar ANSI. Cuando se intenta representar un código de escape la terminal lo intercepta y actúa en función a ese código, cambiando el color o moviendo el cursor. Las posibilidades de las secuencias de escape son muy variadas y se utilizaban para dar formato y cambiar el aspecto de lo que se va a mostrar por la terminal.

    * Los códigos usados en este proyecto son los definidos como contantes: comandos para limpiar la pantalla y empezara escribir otra vez arriba, para escribir con diferentes colores (principalmente tonos de azules para seguir la estética de nuestro reloj), poner color de fondo, cambiar algún estilo de escritura (escribir en cursiva, negrita...) y para resetear todos los comandos que modifican color o estilo de letra.

![](https://i.stack.imgur.com/KTSQa.png)

**c. Funciones de nuestro reloj**

* **_Temporizadores._** Esta aplicación tiene las opciones de:
    * Cronómetro: puede comenzar, pausar y continuar usando el cronómetro siguiendo las instrucciones que el propio reloj da. Además de poder volver al menú de temporizadores cuando desee.
    * Cuenta atrás: da la opción al usuario de escribir los segundos, minutos y horas que desea para realizar cuenta atrás.
    * Ciclos de tiempo: el reloj incluye el método pomodoro (muy usado para estudiar y realizar descansos). El usuario puede escoger cuantos ciclos de estudio hacer. También esta el método tábata que es un ciclo de tiempo que se usa para hacer ejercicio, consiste en hacer ejercicio durante 25 segundos las máximas repeticiones posibles y descansar 5 (se realiza 8 veces, se dice que se realiza un tábata). También está la opción de que el usuario eleja el tiempo de trabajo, el tiempo de descanso y las veces que desea que se repita dicho ciclo.

El logo para esta aplicación es el siguiente:

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/temporizador.png?raw=true)

* **_Calendario._**  El calendario servirá para guardar y mostrar los eventos o recordatorios que el usuario desee. Dentro de calendario existen las siguientes funciones: 

    * Ver recordatorios, donde se muestra el numero de recordatorios registrados, los actuales(si hay) y da las opciones de ver los exámenes, cumpleaños o festivos registrados, además de poder mostrar todos los eventos.

    * Añadir recordatorio, donde se pueden añadir a la vez tantos como el usuario desee.

    * Editar recordatorio, donde el usuario escoge que evento editar además de si lo que quiere cambiar es la fecha o el nombre del recordatorio.

    * Eliminar recordatorios existentes y empezar a crear de nuevo. Esta opción elimina todos los registrados y da a elegir la cantidad de eventos se quieren volver a crear (0 si es que no se quiere crear ninguno).

El logo para esta aplicación es el siguiente:

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/calendario.png?raw=true)

* **_GPS._** El nuevo GPS representa un área de 50x50 unidades alrededor del usuario, el cuál tiene la opción de situarse en un área de 2000x2000, la función comienza pidiendo al usuario sus coordenadas, las de su casa y las de su escuela, las cuales se guardan en un fichero, para que el usuario pueda acceder a ellas la próxima vez que use el GPS; después el reloj tiene las siguientes opciones:

    *Radar covid: representa al usuario en un área de 50x50 y posiciona aleatoriamente un número aleatorio menor que 5 de pacientes de covid 19 en él.

    *Dirección: le da la dirección y distancia desde cualquier punto a las coordenadas del usuario, teniendo las opciones predeterminadas de casa y
universidad.

    *Localización: representa el área de 50x50 unidades alrededor del usuario, representando también casa y universidad, también le da al usuario la opción de moverse por el mapa con entradas por teclado.

El logo para esta aplicación es el siguiente:


![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/gps.jpg?raw=true)


* **_Calculadora._** Esta calculadora hace las operaciones básicas que podemos necesitar hacer en nuestro día a día. Es posible hacer sumas, restas, multiplicaciones y divisiones. También puede realizar otras funciones como calcular medias (aritmética y ponderada), resolver ecuaciones de segundo grado y sistemas de ecuaciones (de dos y tres incógnitas)

El logo para esta aplicación es el siguiente:

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/776a825799ba66c2537f35585dd540ee1ee521f3/calculadora.png?raw=true)

* **_Suerte._** Se trata de una función la cual da resultados completamente aleatorios. Tiene la posibilidad de lanzar una moneda (muestra en pantalla si salió cara o cruz), lanzar un dado (muestra en pantalla el número que quedó boca arriba), elegir una carta de la baraja española (muestra en pantalla la carta escogida) y elegir un número entre los que desee el usuario.

El logo de esta aplicación es el siguiente:



## 4. Tutorial

El propio reloj es muy intuitivo y va dando instrucciones sobre como usar sus funciones. 
Comienza mostrando la hora y fecha actual, junto con el menú principal. En este menú el reloj saluda al usuario y le da las opciones principales del reloj: Temporizadores, Calendario, GPS, Calculadora, Suerte o Cerrar sesión. Dentro de cada una de estas funciones aparecerá otro menú donde se muestran las subfunciones y la vuelta atrás al menú principal. 

Este reloj está adaptado al uso mediante teclado, por lo que la manera para moverse por las funciones y subfunciones o bien volver atrás y cerrar sesión es mediante teclas numéricas y algunas letras. En el uso de letras para el manejo del reloj deben respetarse las minúsculas dadas en las instrucciones. En cuanto a los recordatorios se pueden usar tanto mayúsculas como minúsculas. Un detalle de esta subfunción es que existen 3 tipos de recordatorios que puede sacar por pantalla si el usuario lo desea: cumples, examenes y festivos. Para que el programa lo reconozca fácilmente, el usuario debe escribir esas palabras en tipo_de_recordatorio a la hora de crear uno si es que es de ese tipo (si no, debe escribir su propio tipo).

Por último sólo decir que esperamos que disfrute de nuestro reloj!


## 5. ¿Por qué lo hemos organizado así?

<p> Lo hemos organizado de esta forma ya que hemos pensado que es la más adecuada para diseñar el software de un reloj inteligente basándonos en nuestros propios relojes. Hemos definido las funciones que nos parecían muy útiles para facilitar el día a día </p>



