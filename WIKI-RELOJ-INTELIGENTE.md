#   RELOJ INTELIGENTE  
![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/proyecto.jpg?raw=true) 

##  1. Presentación del proyecto

<p>Este es un proyecto realizado por 4 estudiantes, que consiste en realizar el software de un reloj inteligente. Este reloj inteligente es capaz de hacer varias funciones que hemos considerado que pueden ser útiles en nuestro día a día, como la implementación de un calendario en el cual se pueden definir eventos. Otras funciones que hemos considerado importantes son las del cronometro, temporizador, calculadora y GPS. </p>

##  2. Objetivos

* **Objetivos iniciales**

<p> Inicialmente, los objetivos que queríamos obtener era que nuestro reloj pudiera hacer varias funciones que eran dar la hora y la fecha, tener calendario, cronómetro, temporizador, ciclos de tiempo, un GPS y una calculadora. </p>

* **Objetivos obtenidos**

<p> Finalmente hemos conseguido que todos nuestros objetivos se cumplan. Nuestro reloj da la hora y la fecha al inicio del programa y luego puede hacer las distintas funciones que propusimos. Dentro del calendario podemos ver, añadir, editar o eliminar recordatorios. En los ciclos de tiempo podemos seleccionar el método pomodoro y el ciclo de menstruación. Y en GPS tenemos las opciones de localización, radar covid y dirección. </p>

## 3. Funcionalidades implementadas

**a. Esquema**

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07850c90ca003951e1e5bac9a09954fec445576b/diagrama_flujo%20(2).png?raw=true)

**b. Código**

<p> Todo el código lo hemos realizado en lenguaje C y hemos utilizado el programa CodeBlocks para ir comprobando como evolucionaba nuestro programa conforme avanzábamos añadiendo el código. El código del programa está formado por librerías, funciones, bucles, estructuras, ficheros, el uso de la tabla ASCII y ANSI escape codes. A continuación vamos a explicar cada parte detalladamente. </p>

* **Librerías**

    * _<stdio.h>:_ significa "standard input-output header" (cabecera estándar E/S), es el archivo de cabecera que contiene las definiciones de las macros, las constantes, las declaraciones de funciones de la biblioteca estándar del lenguaje de programación C para hacer operaciones, estándar, de entrada y salida, así como la definición de tipos necesarias para dichas operaciones. 
    * _<time.h>:_ está relacionado con formato de hora y fecha es un archivo de cabecera de la biblioteca estándar del lenguaje de programación C que contiene funciones para manipular y formatear la fecha y hora del sistema. 
    * _<stdlib.h>:_ significa "standard library", es el archivo de cabecera de la biblioteca estándar de propósito general.
    * _<windows.h>:_ es un archivo cabecera específico de Windows para la programación en lenguaje C/C++ que contiene las declaraciones de todas las funciones de la biblioteca Windows API, todas las macros utilizadas por los programadores de aplicaciones para Windows, y todas las estructuras de datos utilizadas en gran cantidad de funciones y subsistemas.
    * _<conio.h>:_ Esta cabecera declara varias funciones útiles para mejorar el rendimiento de la «entrada y salida por consola» desde un programa.

* **Funciones**

    * Explicación de las principales funciones
        * Random(): es una función que simplemente ahorra unas líneas sacando un número entero aleatorio menor que 50 mediante el uso de rand, dividiendo el número aleatorio, para sacar su resto.
        * Función 2
    * Prototipo de las funciones
        * Prototipo 

* **Estructuras**

    * Estructura1

* **Ficheros**

    * Explicación

    * Formato

    * Utilidad 

    * Como se realiza el acceso 

* **Tabla ASCII**

    * El código ASCII es un estándar para la representación de caracteres en cualquier dispositivo electrónico, haciendo referencia a una codificación fija que asigna a caracteres imprimibles como letras, números y signos de puntuación y a caracteres de control no imprimibles un código concreto, que al pasar por el dispositivo lo traduce y muestra el carácter deseado.

    * En el programa lo hemos utilizado ya que hay algunos caracteres que no se representan correctamente (es lo que pasa con aquellas palabras que llevan alguna tilde en una letra o con la letra 'ñ', por ejemplo) y pone símbolos extraños. Para poder representar estos caracteres lo que hay que hacer es sustituirlos por su valor en la tabla ASCII. Pongo un ejemplo: printf("Es muy dif%cil...\n", **161** )

![](https://2.bp.blogspot.com/-Qa7f2nO61TU/WOpRI1CwArI/AAAAAAAAAk8/Xpm2QQnpbG4ldPedlmIGlyzpNfgoi69KgCLcB/s1600/ASCII%252BExt.jpg)

* **ANSI escape codes**

    * Los códigos de escape ANSI se utilizan para dar formato a la salida de una terminal de texto y se basan en un estándar ANSI. Cuando se intenta representar un código de escape la terminal lo intercepta y actúa en función a ese código, cambiando el color o moviendo el cursor. Las posibilidades de las secuencias de escape son muy variadas y se utilizaban para dar formato y cambiar el aspecto de lo que se va a mostrar por la terminal.

![](https://i.stack.imgur.com/KTSQa.png)

**c. Funciones de nuestro reloj**

* **_Temporizadores._** 

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/temporizador.png?raw=true)

* **_Calendario._** 

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/calendario.png?raw=true)

* **_GPS._** Este GPS hace una simulación básica de cómo funciona un GPS real, incluyendo también las funciones de localizar  pacientes de COVID-19 y dirigir al usuario a su casa, su universidad o a un punto cualquiera en el mapa. Hemos diseñado su propio logo que es el siguiente:


![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/07b34ef814b0c1c343bc7c6eae1b93bc27b3d3a0/gps.jpg?raw=true)


* **_Calculadora._** Esta calculadora hace las operaciones básicas que podemos necesitar hacer en nuestro día a día. Es posible hacer sumas, restas, multiplicaciones y divisiones. Hemos diseñado su propio logo que es el siguiente:

![](https://github.com/aigora/twIE_2021-proyecto_asfj/blob/776a825799ba66c2537f35585dd540ee1ee521f3/calculadora.png?raw=true)



## 4. Tutorial

## 5. ¿Por qué lo hemos organizado así?

<p> Lo hemos organizado de esta forma ya que hemos pensado que es la más adecuada para diseñar el software de un reloj inteligente basándonos en nuestros propios relojes. Hemos definido las funciones que nos parecían muy útiles para facilitar el día a día </p>



