![](https://github.com/Obijuan/Learn-PyCompilerExercices/raw/main/wiki/Portada.jpg)  

# Introducción

Los reyes (2023-01-06) me trajeron el libro [Writing Interpreters and Compilers for the Raspberry Pi Using Python](https://www.amazon.es/dp/B089M41NGB/?coliid=I1E3Z2LYMBAMKE&colid=3CHKS27T4TZ5O&psc=1&ref_=lv_ov_lig_dp_it). En esta wiki (y repositorio) iré poniendo los ejercicios del libro que vaya resolviendo, así como apuntes y programas de ejemplo propios

Los **programas de ejemplo** mencionados en el libro están disponibles en la carpeta [Software-packages](https://github.com/Obijuan/Learn-PyCompilerExercices/tree/main/software-packages/). Están ordenados por capítulos

En el libro se usa la consola, así que voy a aprovechar para **actualizar** algunos de los comandos:

* [exa](https://the.exa.website/): Reemplazo de `ls`. Se instala en ubuntu con:

```
sudo apt install exa
```

* [bat](https://github.com/sharkdp/bat): Reemplazo de `cat`. Se instala en Ubuntu con:

```
sudo apt install bat
``` 

# Capítulo 1: Basic Concepts

Voy a ejecutar los programas directamente desde el vscode, en vez de usar directamente el terminal. 
Este libro NO es de C, pero hay algunos mini-ejemplos en el capítulo 1. Así que voy a aprovechar para ponerlos en marcha desde el vscode:

## Instalación de las extensiones para C/C++

* Hay que instalar las extensiones de c/c++:

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-01-c-extensions.png)  

## Ejecución del ejemplo sample.c

* Abrimos el fichero `sample.c`

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-02-sample-c-edit.png)    

Como están instaladas las extensiones, vemos que aparece un menú desplegable en la parte superior izquierda, con el símbolo de "play":

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-03-sample-c-play.png) 

* Desplegamos ese botón de "play" y pinchamos en  **Run Code**

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-04-run-code-1.png)  

* Se nos abre una ventana que muestra la salida en la consola de depuración

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-05-run-code-2.png)  

Se cambia al directorio donde se encuentra el fichero `sample.c`, se llamam al `gcc` para compilar el fichero, y se ejecuta. Al hacerlo vemos el mensaje `hello`

Tabién comprobamos que en el mismo directorio aparece el ejecutable `sample`

* También se puede ejecutar mediante la opción **Run C/C++ file**

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-06-run-file-1.png)  

Lo que ocurre con esta opción es que se compila con la opción `-g` y se ejecuta a través del gdb, aunque del tirón (sin breakpoints)

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-07-run-file-2.png)  

En la otra consola se puede ver el comando usado para la compilación. Ahí es donde aparece el flag `g`

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-08-run-file-3.png)  

## Depuración de sample.c

* Para Depurar ejecutamos la opción **Debug C/C++ file**:

Primero establecemos el breakpoint, y luego pinchamos en la opción **Debug C/C++ file**

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-09-debug-file-1.png)  

Se ejecuta el gdb, cambia la interfaz al modo de depuración, y se para en la línea del breakpoint

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-09-debug-file-2.png)  

En la consola de depuracion se muestra la salida del gdb

* Ahora le damos a la opción de **step**

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-09-debug-file-3.png)  

En la consola de la derecha vemos el mensaje: "hello". 

## Ejecutando un programa en JAVA

No he tenido que intalar nada... posiblemente porque ya tenía instalada alguna extensión. Al abrir el ficehero `T.java` aparece también en la parte superior derecha el botón de "play" para ejecutar:

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-10-java-1.png)  

Al apretarlo se "compila" el programa de java y se ejecuta:

![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/wiki/ch01-11-java-2.png)  

También aparece el fichero `T.class` en el mismo directorio
 
## Ejercicios

### Ejercicio 1

Si se escribe el comando "sample" en el directorio aparece el siguiente mensaje de error:

```
Command 'sample' not found
```
Esto se debe a que el sistema operativo intenta ejecutar los comandos ejecutables que se encuentra en el **PATH**. El directorio de trabajo NO SE ENCUENTRA EN EL PATH.

Por ello es necesario ejecutarlo con el comando: `./sample`

Sin embargo, al teclear `gcc` sí que se ejecuta correctamente el compilador, porque está en el path. Sin embargo, si escribimos `./gcc` se producirá un error porque se intenta ejecutar desde el directorio actual, que no tiene el gcc

### Ejercicio 2

El programa en C es `ej2.c`:

```c
#include <stdio.h>

int main()
{
    for (size_t i = 0; i < 3; i++)
      for (size_t j = 0; j < 0xFFFFFFF; j++) {
      }
    
}
```

Lo ejecutamos en un terminal para ver cuánto tarda en ejecutarse:

```bash
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ time ./ej2 

real	0m1,091s
user	0m1,087s
sys	0m0,004s
```

Efectivamente tarda **1 segundo** aproximadamente

El programa equivalente en python es `ej2.py`:

```python
for i in range(3):
    for j in range(0xFFFFFFF):
        pass
```

Comprobamos su tiempo:

```bash
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ time python3 ej2.py 

real    0m22,561s
user    0m22,515s
sys     0m0,000s
```

Tarda casi **23 segundos**!!!!!!
La diferencia de rendimiento es increible...

### Ejercicio 3

El programa pedido es `ej3.py`

```python
import sys

# -- Ejercicio 3
# -- Leer el fichero p0103.txt
# -- Mostrar primero las palabras y después los números

FICHERO = 'p0103.txt'

# -- Abrir el fichero y leer los datos
try:
    with open(FICHERO, "r") as fd:
        # -- Data es una cadena, con la informacion leida del fichero
        data = fd.read()

except IOError:
    print(f"Error leyendo fichero {FICHERO}")
    sys.exit(1)

# -- Imprimir el contenido del fichero original
print()
print("CONTENIDO FICHERO:")
print(data)

#-- Obtener la primera linea (sin el \n)
data = data.splitlines()

#-- Separar la linea en palabras
items = data[0].split(' ')

#-- Lista de palabras
words = []

#-- Lista de numeros
nums = []

#-- Recorrer la lista original clasificando los items
#-- en palabras o numeros
for item in items:
    if item.isalpha():
        words.append(item)
    elif item.isdigit():
        nums.append(item)

# -- Imprimir las palabras:
print("PALABRAS:")
for word in words:
    print(f'{word}', end=' ')
print()

#-- Imprimir los numeros
print()
print("NUMEROS:")
for num in nums:
    print(f'{num}', end=' ')
print()
print()
```

Este es el resultado al ejecutarlo:

```bash
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ python3 ej3.py 

CONTENIDO FICHERO:
Honesty is 123 the 456 best policy 789

PALABRAS:
Honesty is the best policy 

NUMEROS:
123 456 789 

obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ 
```
### Ejercicio 4

Este es el mensaje que sale cuando se ejecuta el programa `p0104`

```bash
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ ./p0104 
Floating point exception (core dumped)
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ 
```

Y este es el mensaje cuando se ejecuta `p0104.py`:

```bash
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ python3 p0104.py 
Traceback (most recent call last):
  File "/home/obijuan/Develop/Learn-PyCompilerExercices/software-packages/CH01/p0104.py", line 4, in <module>
    a = a/b
ZeroDivisionError: division by zero
obijuan@Hoth:~/Develop/Learn-PyCompilerExercices/software-packages/CH01
$ 
```
El mensaje de python es más completo, y ofrece mayor información

### Ejercicio 5

Los programas de Java se ejecutan en la máquina virtual de Java, que es un entorno aislado. Los programas no tienen acceso a la máquina real. Sin embargo, si se permite que se ejecuten programas compilados en C, se tiene acceso a la máquina completa. Es inseguro

### Ejercicio 6

El fichero que se genera por defecto al compilar es `a.out` 

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ ls
ej2.c   ej3.py     p0104.c   sample.c   T.java
ej2.py  p0103.txt  p0104.py  sample.py
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ gcc sample.c
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ ls
a.out  ej2.py  p0103.txt  p0104.py  sample.py
ej2.c  ej3.py  p0104.c    sample.c  T.java
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ ./a.out 
hello
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$
```
### Ejercicio 7

Ventajas y desventajas de un intérprete híbrido frente a uno puro.
El intérprete híbrido "compila" a un lenguaje intermedio, que luego se ejecuta la máquina virtual
El intérprete puro parsea y ejecuta

* Ventajas
  * Es más rápido. Una vez que ya está compilado a código intermedio, la ejecución de los programas es más rápida
  * El código "compilado" ocupa menos espacio
  * El bytecode se puede optimizar más
  * Permiten crear lenguajes más complejos
  * Se pueden ejecutar los programas sin necesidad de tener las fuentes. Basta con tener el bytecode

* Desventajas
  * Es necesario compilar. El proceso es más complejo que con un intérprete puro
  * Es más complicado de programar
  * La depuración es más complicada, porque lo que se ejecuta es el bytecode. PUede haber errores en el bytecode que no se mapeen correctamente sobre el código fuente
  * El arranque es más lento, porque tiene que compilar primero y arrancar la máquina virtual

### Ejercicio 8

El tokenizador debe llevar la cuenta de la línea del código fuente donde se encuentra el token. De esta manera, si se detecta un error sintáctico, se puede determinar en qué linea del código fuente se ha producido

### Ejercicio 9

Los comentarios y las líneas en blanco no generan tokens. Es información que se utiliza para los humanos, y la descarta el tokenizador. No aportan información sobre la sintáxis del lenguaje a parsear

### Ejercicio 10

Programa en python:

```python
# Python code
x = 5
while x > 0:
    print('hello')
    x = x - 1
print('bye')
```

Listado de los tokens:

1. x
2. =
3. 5
4. NEWLINE

5. while
6. x
7. >
8. 0
9. :
    
10. NEWLINE
11. INDENT
12. print
13. (
14. hello
15. )
16. NEWLINE
17. x
18. =
19. x
20. -
21. 1
22. NEWLINE
23. DEDENT

24. print
25. (
26. byte
27. )
28. NEWLINE
29. EOF

Programa en C

```c
// C code
x = 5;
while (x > 0) {
  printf("hello");
  x = x - 1;
}
printf("bye");
```

Listado de Tokens:

1. x
2. = 
3. 5
4. ;

5. while
6. (
7. x 
8. >
9. 0
10. )

11. {
12. printf
13. (
14. hello
15. )
16. ;
17. x
18. =
19. x
20. -
21. 1
22. ;
23. }

24. printf
25. (
26. bye
27. )
28. ;
29. EOF

### Ejercicio 11

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ python3 sample.py > ch1p11.txt
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ cat ch1p11.txt 
hello
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH01$ 
```

La salida del programa sample.py, que es "hello", se reenvía al fichero `ch1p11.txt` en vez de sacarse por la pantalla

### Ejercicio 12

Un editor de texto almacena en el fichero caracteres. Es decir, bytes que están codificados en ASCII. Sin embargo en un procesador de texto lo que se guarda está directamente en binario, y no son caracteres ASCII visibles

### Ejercicio 13

Los ficheros ejecutables están en binario. Un editor de texto interpreta esos bytes según el código ASCII. Muchos de esos bytes son NO visibles, por eso se meustran como "basura"

### Ejercicio 14

El equivalente en python2 es:

```python
print "hola",
```

### Ejercicio 15

Es debido a que el carácter de línea nueva se usa para determinar el final de cada sentencia. Con ello se logra legibilidad del código. No como en C, que se pueden meter todos los \n que se quieran

### Ejercicio 16

Se necesita un diccionario donde anotar las variables, y una pila para calcular las expresiones matemáticas

### Ejercicio 17

Si. El fuente python se traduce a bytecode (fichero .pyc). Este fichero se puede entregar en lugar de las fuentes

# Capítulo 2: Defining Languages with Regular Expressions

En este capítulo estudiamos mecanismos para la definición de lenguajes, que se pueden implementar fácilmente en los procesadores de lenguajes

## Conceptos básicos de lenguajes

* **Alfabeto**: Es un **conjunto finito de símbolos** con los que se construyen **cadenas** en un **lenguaje**. El alfabeto del lenguaje python incluye todas las letras, dígitos y símbolos especiales que se pueden meter desde el teclado, y que son necesarios para escribir un programa en este lenguaje

En este capítulo utilizaremos sólo **alfabetos muy reducidos**, como este: {a, b}, para que sea todo más sencillo

* **Cadena**: Dado un alfabeto, definimos cadenas como una **secuencia finita de caracteres** de ese alfabeto. Así por ejemplo, si el alfabeto es {a,b}, estos son algunas cadenas: aa, aaa, bab, abbaab...  En los lenguajes de programa, como python, las cadenas se representan como caracteres dentro de las comillas: "aa", "aaa", "aba"... La **cadena nula** también es una cadena, que se define como "" (no hay ningún carácter entre las comillas). Cuando se trabaja con lenguajes de forma teórica se omiten las comillas. Así, para el alfabeto de prueba que tenemos, aa y baba son cadenas. La cadena nula se representa con la letra λ (λ="")

* **Lenguaje**: Un lenguaje sobre un alfabeto es cualquier conjunto de cadenas sobre ese alfabeto. Así, por ejemplo, estos conjuntos son lenguajes sobre el alfabeto {a,b}: {a,b}, {a, aa}, {b}, {a}, {}, {λ}, {baba, aba, bbaa, aaaaaaaaaaaaa}... ¡Hay infinitos lenguajes sobre ese alfabeto!!

Usamos la notación de exponente para expresar **repetición**. Así, la cadena a² representa aa. Estos son algunos ejemplos más:

* ab³ = abbb
* (ab)³ = ababab

Cualquier cadena con **exponente 0** es igual a la cadena nula: (ab)⁰=λ

Para construir lenguajes podemos utilizar la **Notación de construcción de conjuntos** que se usa en matemáticas. Por ejemplo el conjunto de todos los **número unarios** definidos sobre el alfabeto {a} lo podemos escribir así: L = { $a^i | i ≥ 1 $ } = {a, aa, aaa, aaaa, aaaaa...}

Este es otro ejemplo muy interesante: L = { $ a^i b^i | i ≥ 0 $ } = {λ, ab, aabb, aaabbb, aaaabbbb,....}. Tiene la particularidad de que tiene el mismo número de as que bs. Las a's están primero y las bs después. Este lenguaje representa cadenas que son simétricas. Por ejemplo para que haya el mismo número de paréntesis de apertura ( que de cierre. Si en vez de {a,b} usamos el alfabeto {(,)}, tendriamos cadenas como estas: (), (()), ((())), (((())))....

## Operaciones con lenguajes y cadenas

* **Concatenación de cadenas**: Consiste en yuxtaponer una cadena con la otra. La concatenación de aa y abb produce aaabb. La concatenación con la cadena nula devuelve la misma cadena: aa concatenado con λ produce aa:   aa.λ = aa
* **Concatenación de lenguajes** (Concatenación de conjuntos de cadenas): La concatenación de lenguajes produce un nuevo lenguaje mediante la concatenación de los elementos del primer conjunto con los del segundo. Ejemplos:
  * {a,bb}{caca, baca} = {acaca, abaca, bbcaca, bbbaca}
  * {a}{b} = {ab}
  * {a}{a, ab} = {aa, aab}

* **Concatenacion de cadenas con conjuntos**:
  * a{b, bb} = {ab, abb}

* **Operador star** (*): Significa zero o más: 
  * $b^*$ = {λ, b, bb, bbb, bbbb...}
  * $b^*aa$ = {aa, baa, bbaa, bbbaa, ...}
  * $a^* b^*$ = {λ, a, b, aab, aaabb, bbbbb, aaaaaa,  aaaabbbbbbbbbb, ...}

* **Aplicando el operador star**: 
  * Se puede aplicar sólo a un carácter: $a^*$
  * Aplicación a cadena de varios caracteres. En ese caso se usan paréntesis: $(ab)^*$ = {λ, ab, abab, ababab,...}
  * Aplicación a un conjunto de cadenas (lenguaje): {a, b}* = Representa el conjunto que contiene las cadenas construidas usando cero o más as y cero o más bs. {a,b}* = {λ, a, b, aa, bb, ab, ba, aaa, aab, aba, abb, baa, bab, bba, bbb, ...}. Este conjunto contiene TODAS las cadenas posibles que se pueden definir con el alfabeto {a,b}. Por ello decimos que {a, b}* es **el lenguaje universal** sobre el alfabeto {a,b}
    * Ej. {aa, ab, ba, bb}* = Conjunto de todas las cadenas de longitud par que se pueden definir con el alfabeto {a,b}

* **Operador +**: Significa uno o más
  * b+ = {b, bb, bbb, bbbb, ....}
  * bb* = cadenas que comienzan por b y le siguen 0 ó más bs. Es decir: b+ = bb*

* **Operador []**: Significa **opcional**. La cadena puede aparecer 0 ó 1 vez
  * a[b] = Una a seguida opcionalmente de una b = {a, ab}

* **Operador de union |**: A|B es la unión de los conjuntos A y B. Es el conjunto que contiene las cadenas de A o en B o en ambas
  * A={a,ab}, B={ab, bb}, A|B = {a, ab, bb}
* **Interseccion de conjuntos**: A∩B: Conjunto que contiene las cadenas que están en A y B. Es decir, las cadenas comunes a ambos conjuntos
* **Complementario de A: ~A**: Ej. Todas las cadenas del universo {a,b}* que NO están en A. Si A={a, ab}, ~A = {λ, b, aa, ba, bb, ...}

## Expresiones Regulares

Son expresiones en las que sólo podemos utilizar los siguientes elementos:
* El conjunto vacío: ∅
* La cadena nula: λ
* Cualquier símbolo de nuestro alfabeto
* Las operaciones * (star), + y | (union)
* Paréntesis (Para mostrar el ámbito de una expresión)

Ejemplos de expresión regular: a*|(ab)* --> Representa el lenguaje que es la unión de a* con (ab)*

TODA EXPRESION REGULAR DEFINE UN LENGUAJE

| Expresion regular  | Lenguaje que define |
|--------------------|---------------------|
|   ∅                |  {}                 |
|   λ                |  {λ}                |
|   a                |  {a}                |
|   b                |  {b}                |
|   ab               |  {ab}               |
|   a*               |  {λ, a, aa, aaa,...}|
|   b*               |  {λ, b, bb, bbb,...}|
|   a*b*             |  {λ, a, b, aa, ab, bb,...}|
|   a*|b*            |  {λ, a, b, aa, bb, aaa, bbb...}|

Los lenguajes que se pueden representar mediante expresiones regulares se llaman **LENGUAJES REGULARES**

Existen lenguajes que NO se pueden representar con expresiones regulares. Uno de ellos es este: { $a^i b^i$ | i≥0 } = {λ, ab, aabb, aaabbb, ...}. Cada cadena de este lenguaje tiene el **mismo número** de as que bs. Esto NO se puede capturar con expresiones regulares. Sí se puede expresar que las cadenas con as estén por delante de las cadenas con bs... pero NO el número. Para que tengan el mismo número necesitamos **poder contar** y las expresiones regulares no tienen potencia para ello...

Expresiones que tengan en alguna parte el mismo número de as que bs se usa por ejemplo en las expresiones matemáticas que usan paréntesis. Siempre tiene que haber el mismo número de paréntesis de apertura que de cierre

Las expresiones regulares, por tanto, no permiten definir un lenguaje de programación. PERO sí que permiten definir fácilmente los **tokens** 

Ejemplo: el nombre de una variable es una cadena que comienza con una letra seguida por cero o más letras o dígitos. Queda definida por la siguiente expresión regular: letter(letter|digit)*

Los operadores [] y + NO forman parte de la definición formal de expresión regular. PERO como se pueden convertir a los otros operadores, también se suelen incluir:

* a[b] es equivalente a a|ab
* [b] =  λ | b
* a+ = aa*

Las expresiones que usan [] y + se llaman **expresiones regulares extendidas**. PERO en realidad son expresiones regulares igual que las normales, pero usando una notación más cómoda

## Ejercicios

### Ejercicio 1

Definir el lenguage a*b* usando la notación  de construcción de conjuntos

Echamos primero un vistazo a la pinta que tiene el lenguaje generado:

a*b* = {λ, a, b, aa, bb, ab, aaa, aab, abb, bbb,...}

La restricción es que la a siempre va delante de la b, aunque puede no haber ni a ni b. Usando notación de conjunto esto lo podemos expresar así:

a*b* = { $a^i b^j$ | i≥0 ,j≥0 }

Cualquier elemento de a*b* lo podemos poner como una concatenacion de potencias

Ej. abb = a¹b², bbb=a⁰b³, aabbb=a²b³...

### Ejercicio 2

Comprobar si  a*|b* = (a|b)*

Vamos a generar los conjuntos y compararlos

a* = {λ, a, aa, aaa, aaaa, ...} Es el conjunto de números unarios sobre el alfabeto a
b* = {λ, b, bb, bbb, bbbb, ...} Conjunto de números unarios sobre el alfabeto b
a*|b* = {λ, a, b, aa, bb, aaa, bbb, aaaa, bbbb, ...} Es la unión de ambos conjutos. Números unarios usando como marcas a y b
a|b = {a, b}
(a|b)* = {a, b}* = Es el lenguaje universal sobre {a, b}

Por tanto, el conjunto de los numeros unarios con a y b NO es igual al lenguaje universal. Por ejemplo, la cadena ab ∈ (a|b)*, sin embargo ab ∉ a*|b*. Por tanto, los conjuntos NO son iguales

### Ejercicio 3

Escribir una expresión regular para definir el conjunto a*b* ∩ b*c*

Vamos a generar los diferentes conjuntos:

a*b* = {concatenacion de números unarios} = {λ, a, b, aa, ab, bb, aaa, aab, abb, bbb, ...}
b*c* = {concatenacion de números unarios} = {λ, b, c, bb, bc, cc, bbb, bbc, bcc, ccc, ...}

Ahora realizamos la intersección de ambos conjuntos, y vemos que sólo el unario basado en la marca b es común a ambos

a*b* ∩ b*c* = {λ, b, bb, bbb, bbbb, ...} = b*

Por tanto, el conjunto dado se puede expresar mediante la expresión regular b*

### Ejercicio 4

Escribir una expresión regular que defina el mismo lenguaje que ~(a*). Asumimos que el alfabeto es {a, b}

Este ejercicio es difícil. El conjunto a calcular es:  ~(a*) = {a,b}* - a*. Es el lenguaje universal al que le hemos quitado todos los números unarios sobre a. Esta es la pinta que tiene el conjunto: ~(a*) = {b, ab, ba, bb, aab, aba, abb, baa, bab, bbb, aaab, aaba, aabb, abab, abbb...}

Lo que caracteriza a este conjunto es que todos sus elementos tienen siempre una b, que puede estar en cualquier posición. La cadena nula NO forma parte de este conjunto

La forma más intuitiva que se me ocurre de definir este conjunto es pensar en una cadena genérica que tiene una b en alguna posición:

* ---------------b-------------
Lo que está delante de b puede ser cualquier cadena y lo que está por detrás de b lo mismo: cualquier cadena. El concepto cualquier cadena lo representamos como el lenguaje universal

El lenguaje universal se puede expresar mediante expresiones regulares como: (a|b)*  así que el conjunto se podría definir de esta manera:

* `~(a*) = (a|b)*b(a|b)*`

Esta solución es correcta, sin embargo, puede ser que exista otra expresión más reducida que exprese lo mismo, como la solución que se propone en el libro:

* `~(a*) = a*b(a|b)*`

Aquí la idea es la posición de la primera b en la cadena, empezando por la izquierda:

* b----------   b en el extremo izquierdo
* ab---------   b en la siguiente posicion
* aab--------   b en la siguiente....

Efectivamente esto también describe todas las cadenas con almenos una b, y es más simplificada que la que he generado yo

### Ejercicio 5

Escribir una expresión regular que defina el mismo lenguaje que ~(a*). Asumimos que el alfabeto es {a}

~(a*) = {a}* - a* = a* - a* =  ∅

Se trata del conjunto vacío, porque describe a los números unarios sobre a que NO son números unarios sobre a

### Ejercicio 6 

Escribe una expresión regular que define el lenguaje sobre {a,b} que consiste en todas las cadenas que tiene exactamente una b

Examinando ese patrón tenemos que las cadenas que cumplen esa propiedad son de esta forma:

------b-------------, donde ahora los guiones representan una a. Por tanto tiene que haber as por delante (zero o más), y as también por detrás (cero o más)

Por tanto la expresión regular pedida es `a*ba*`

### Ejercicio 7

Convertir [a]b+ en una expresión regular pura

* [a] representa una a opcional. Se escribe así: (λ|a)
* b+ representa una o más bs. Se escribe así: bb*

Por tanto [a]b+ =(λ|a)bb*

### Ejercicio 8 

Definir un entero sin signo usando una expresión regular

(0|1|2|3|4|5|6|7|8|9)+

Esta expresión permite números con 0s a la izquierda como 0001

### Ejercicio 9

Escribir una expresión regular que permita definir comentarios multilinea de C:  /*...*/. Asume que el alfabeto es {/,*,a,b}

Expresión: /* (a|b)* */

### Ejercicio 10

Utilizar operaciones regulares extendidas para representar una constante en punto flotante. Algunos ejemplos: 1., .1, .12, 12., 1.2, 12.31

Para representar números como 1., 12., 12.31... utilizamos: (0|1|2|3|4|5|6|7|8|9)+.(0|1|2|3|4|5|6|7|8|9)*
Pero tambien podemos representar numeros como .1, .12, 12.31: (0|1|2|3|4|5|6|7|8|9)*.(0|1|2|3|4|5|6|7|8|9)+

Podemos tener ambas expresiones mediante la unión: 

(0|1|2|3|4|5|6|7|8|9)+.(0|1|2|3|4|5|6|7|8|9)* | (0|1|2|3|4|5|6|7|8|9)*.(0|1|2|3|4|5|6|7|8|9)+

# Capítulo 3: Defining Languages with Context-free Grammars

## Introducción

Las gramáticas libres de contexto (CFG) son las que se usan para representar la sintaxis de los lenguajes de programación

## Definición de las gramáticas libres de contexto

Una gramática de libre contexto (CFG) es un conjunto de reglas de reemplazado, que se denominan **producciones**. Producen el lado derecho a partir del izquierdo. Ej:

* A → aAb

Esta regla de producción indica que A se puede sustituir por aAb

Los simbolos que se pueden reemplazar se denominan **símbolos NO terminales**. Se utilizan letras mayúsculas para representarlos. Los símbolos que NO se pueden reemplazar se llaman **símbolos terminales** y se representan con letras minúsculas

El lado izquierdo contiene un único símbolo no terminal (normalmente) y el lado derecho puede contener cualquier combinación de símbolos termiales y no terminales. El lado derecho puede ser también la **cadena nula**

Ejemplo de producciones válidas:

* A → bc
* A → BCD
* A → B
* A → a
* A → aBc
* A → aABAb
* A → λ

El proceso del reemplazado comienza con un símbolo no terminal que se denomina **símbolo inicial** y lo representamos por S. Al escribir las reglas el símbolo terminal lo ponemos el primero

* Ejemplo de gramática:

1. S → AB
2. A → aA
3. A → λ
4. B → bb

Partiendo de S y utilizando las reglas de producción 1, 2, 3 y 4 obtenemos la cadena abb

S $\xRightarrow{\text{1}}$ AB $\xRightarrow{\text{2}}$ aAB $\xRightarrow{\text{3}}$ aB $\xRightarrow{\text{4}}$ abb

Decimos que abb **deriva** de S, o también que S **genera** abb

En estos ejemplos se derivan las cadenas bb y aabb

S $\xRightarrow{\text{1}}$ AB $\xRightarrow{\text{3}}$ B $\xRightarrow{\text{4}}$ bb  
S $\xRightarrow{\text{1}}$ AB $\xRightarrow{\text{2}}$ aAB $\xRightarrow{\text{2}}$ aaAB $\xRightarrow{\text{3}}$ aaB $\xRightarrow{\text{4}}$ aabb  

Definimos el **Lenguaje generado por una gramática** como el conjunto de todas las cadenas terminales que se pueden derivar a partir de las reglas de la gramática. Así, el lenguaje definido por la gramática anterior es a*bb

## Ejemplos de gramáticas libres de contexto

### Ejemplo 1

En el ejemplo anterior hemos visto cómo una gramática ha generado un lenguaje que podemos representar mediante una expresión regular. En general, con las gramáticas podemos representar TODOS los lenguajes generados mediante expresiones regulares.

PERO las gramáticas son MAS PODEROSAS. Nos permiten definir lenguajes que NO se pueden representar mediante expresiones regulares

Un ejemplo de este lenguajes es { $ a^i b^i $ | i≥0 }, que NO puede representar mediante expresiones regulares. Los lenguajes regulares no pueden "contar", y por tanto no hay forma de indicar que queremos que haya el mismo número de caracteres a que de caracteres b

Sin embargo SÍ que lo podemos definir con una gramática libre de contexto:

1. S → aSb
2. S → λ

Vemos que el símbolo inicial S tiene 2 reglas. Se puede sustituir por dos cadenas. Si aplicamos la regla 2, obtenemos la cadena vacía. Esto significa que λ pertenece al lenguaje generado por esta gramática

Cada vez que se aplica la regla 1, se coloca una a y una b, de manera que siempre hay el mismo número de as que de bs

Este es un ejemplo de derivación de la cadena aabb:

S $\xRightarrow{\text{1}}$ aSb $\xRightarrow{\text{1}}$ aaSbb $\xRightarrow{\text{2}}$ aabb  

Aplicando n vecdes la regla 1 y luego la regla 2 obtenemos la cadena $a^n b^n$

### Ejemplo 2

El lenguaje generado por a* se puede generar también mediante dos gramáticas:

| Regla |  Gramática 1 | Gramática 2 |
|-------|--------------|-------------|
|  1    |  S → aS      |  S → Sa     |
|  2    |  S → λ       |  S → λ      |

Se diferencian en la regla 1. En un caso el carácter a está al comienzo y en el otro al final

Vamos a generar la cadena aa mediante estas dos gramáticas:

S $\xRightarrow{\text{1}}$ aS $\xRightarrow{\text{1}}$ aaS $\xRightarrow{\text{2}}$ aa  

La cadena terminal se genera de izquierda a derecha

S $\xRightarrow{\text{1}}$ Sa $\xRightarrow{\text{1}}$ Saa $\xRightarrow{\text{2}}$ aa  

La cadena terminal se genera de derecha a izquierda

### Ejemplo 3

Vamos a obtener el lenguaje generado por a+ mediante gramáticas

Estas gramaticas son similares, pero una genera el símbolo terminal de izquierda a derecha y el otro de derecha a izquierda:

| Regla     | Gramatica 1 | Gramatica 2 |
|-----------|-------------|-------------|
| 1         | S → aS      |  S → Sa     |
| 2         | S → a       |  S → a      |
| Descipcion| Izquierda-derecha | Derecha-izquierda |

Ejemplos de generacion de la cadena aaa:

S $\xRightarrow{\text{1}}$ aS $\xRightarrow{\text{1}}$ aaS $\xRightarrow{\text{2}}$ aaa
S $\xRightarrow{\text{1}}$ Sa $\xRightarrow{\text{1}}$ Saa $\xRightarrow{\text{2}}$ aaa    

Estas dos gramaticas también generan el mismo lenguaje que a+, por la izquierda y por la derecha. Pero ahora el símbolo no terminal A se usa para generar una lista de cero o más as. El símbolo inicial S siempre produce a y a continuación se produce A

| Regla    | Gramatica 1  | Gramatica 2 |
|----------|--------------|-------------|
| 1        | S → aA       |  S → Aa     |
| 2        | A → aA       |  S → aA     |
| 3        | A → λ        |  A → λ      |
| Descrip. | Izquierda    | Derecha     |

## Gramáticas para expresiones aritméticas

Para que sea sencillo nos limitaremos a los símbolos a, b y las operaciones + y * (¡ojo! SON OPERACIONES ARITMÉTICAS! NO las operaciones * (star) y + de los lenguajes regulares!!

**Alfabeto**: Σ = {a, b, c, +, *, (, )}

Ejemplos de cadenas válidas de este lenguaje: a, (a), a+b, a*a, a*(b+c)

Vamos a mostrar diferentes gramáticas que generan ese lenguaje

### Gramática 1 (Ambigua)

Esta es nuestra primera gramática:

1. S → S+S
2. S → S*S
3. S → (S)
4. S → a
5. S → b
6. S → c

Como el la izquierda se tiene el mismo símbolo no terminal S, lo podemos expresar de esta otra fórma simplificada:

S → S+S | S*S | (S) | a | b | c

Ejemplo de generación de la cadena a+b

S $\xRightarrow{\text{1}}$ S+S $\xRightarrow{\text{4}}$ a+S $\xRightarrow{\text{5}}$ a+b  

Otra forma de generar a+b es visualinando el árbol de análisis sintáctico:

```
   S
 / | \
S  +  S
|     |
a     b
```

Estos son los posibles árboles que se pueden obtener para representar la cadena a+b+c

```
      S
    / | \
   S  +  S
 / | \   |
S  +  S  c
|     |
a     b
```

En este primer árbol la operación a+b se realiza primero (porque está en un nivel más bajo)

```
   S
 / | \
S  +   S
|    / | \
a   S  +  S
    |     |
    b     c 
```
En este otro árbol primer se realiza la suma b+c

Como hay 2 árboles que pueden representar la misma cadena, decimos que se trata de **UNA GRAMATICA AMBIGUA**

Esta misma ambiguedad la tenemos al generar la cadena a+b*c. De los dos árboles, el primero sería incorrecto, porque + NO tiene la prioridad sobre *. Se tiene que realizar primero la operacion b*c y luego la suma

Estas estructuras en árbol reflejan **el significado**, y por eso NO queremos que una misma cadena tenga varios significados. NO QUEREMOS GRAMATICAS AMBIGUAS

Por eso, esta primera gramática de ejemplo NO NOS VALE, y NO la usaremos

### Gramática 2 (No ambigua)

Para evaluar las expresiones matemáticas correctamente necesitamos que la gramática NO sea ambigua. También necesitamos que su árbol muestre el orden correcto de evaluación

1. S → S+T
2. S → T
3. T → T*F
4. T → F
5. F → a | b | c | (S)

Construimos el árbol para a+b+c. Sólo hay uno porque es no ambigua

```
      S
    / | \
   S  +  T
 / | \   |
S  +  T  F
|     |  |
T     F  c
|     |
F     b
|
a
```
La suma se hace de izquierda a derecha
Ahora construirmos otro para la expresión a+b*c

```
   S
 / | \
S  +   T
|    / | \
T   T  *  F
|   |     |
F   F     c
|   |
a   b
```

### Gramática 3 (No ambigua)

Esta es otra gramática NO ambigua para calcular expresiones matemáticas:

1. S → TL
2. L → +TL
3. L → λ
4. T → FM
5. M → *FM
6. M → λ
7. F → a | b | c | (S)

Este es el árbol para a+b+c

S -> TL -> FML -> aML ->aL -> a+TL -> a+FML ->a+bML -> a+bL -> a+b+TL -> a+b+FML -> a+b+cML -> a+b+cL -> a+b+c

```
     S
    / \
   T   L--------+
 /  \  | \      |
F    M +  T     L -------+
|    |    | \   | \      |
a    λ    F  M  +  T     L 
          |  |     | \   | 
          b  λ     F  M  λ
                   |  |
                   c  λ 
```

La regla 2 es la que genera la aparición de términos del tipo +T. Se generan cero o más términos +T
Por tanto podemos prescindir de L con esta regla:

S → T(+T)*

donde * es el símbolo start. Es decir, que podemos construir cadenas que tienen cero + más sumandos (+T)

Hacemos lo mismo para T. Lo podemos poner de esta forma para eliminar M:

T → F(*F)*

Es decir, que T está formado por F seguido de cero o más factores (*F). ¡OJO! El último * es la operación start! NO la multiplicación!!!

### Gramática 4 (Simplificacion)

Utilizando las simplificaciones anteriores, obtenemos esta gramática NO AMBIGUA para definir las expreiones matemáticas:

1. S → T(+T)*
2. T → F(*F)*
3. F → a | b | c | (S)

Hay un problema, el operador de multiplicación * se confunde con el operador star (*)
También hay ambiguedad con los símbolos ( y ). En las reglas 1 y 2 se refieren a la aplicación de star, pero en la 3 son símbolos no terminales

### Gramática 5 (cambio de notación)

Para evitar los problemas anteriores, cambiamos la notación. Ahora cada símbolo terminal lo metemos entre comillas simples. Podríamos decir que el alfabeto es:  Σ = {'a', 'b', 'c', '+', '*', '(', ')'}

Con esta nueva notación, la gramática queda así:

1. S → T('+' T)*
2. T → F('*' F)*
3. F → 'a' | 'b' | 'c' | '(' S ')'

Además añadimos espacios para que sea más legible

### Gramática 6 (final)

En las gramáticas de los lenguajes se utilizan muchos símbolos NO TERMINALES. Si utilizamos sólo una letra mayúscula quedaría todo muy críptico. Para documentarlo mejor los símbolos NO TERMINALES los vamos a definir mediante un identificador entre los símbolos < y >

Ejemplo de uso de esta notación:

```
<A> → <XYZ>
```

El símbolo NO termina A se sustituyo por un único simbolo NO teminal <XYZ>

Esto es otra regla de producción diferente:

```
<A> → <X><Y><Z>
```

En este caso `<A>` se sustituye por 3 símbolos NO terminales concatenados

Utilizando esta notación ya podemos definir la gramática FINAL:

```
1. <expr> → <term> ('+' <term>)*
2. <term> → <factor> ('*' <factor>)*
3. <factor> → 'a' | 'b' | 'c' | '(' <expr> ')'
```
## Ejercicios

### Ejercicio 1

Escribir una gramática que defina a* | b*

Primero estudiamos el lenguaje generado por esa expresión regular. Está compuesta por la unión de dos lenguajes

* a* = {λ, a, aa, aaa, aaaa...}  (Números unarios con marca a)  
* b* = {λ, b, bb, bbb, bbbb...}  (Números unarios con marca b)  

Este es el lenguaje generado:

* a* | b* = {λ, a, b, aa, bb, aaa, bbb, aaaa, bbbb, ...}

La gramática puede generar la cadena nula, por tanto la regla S → λ debe existir
También tenemos que ser capaces de generar as (por ejemplo por la izquierda). Eso lo hacemos con la regla S → aS. Y también generar bs por la izquierda: S → bS

Por tanto, la gramática es:

1. S → λ
2. S → aS
3. S → bS

Si utilizamos reglas con el operador *, las reglas se pueden reescribir como:

1. S → a*
2. S → b*

Utilizando el operador de unión nos queda una unica regla

1. S → a* | b*

Esto lo podemos mejorar añadiendo semántica

```
1. <expr> → <unary-a> | <unary-b>
2. <unary-a> → a*
3. <unary-b> → b*
```

Usando la notación del libro la gramática queda así:
```
1. <S> → <A> | <B>
2. <A> → 'a'<A> | λ
3. <B> → 'b'<B> | λ 
```

### Ejercicio 2

Escribir una gramática que defina `a*b*`

El lenguaje generado está formado por la concatenación de cadenas con cero o más as, y cero o más bs. La gramática para describir estas son:

```
<A> → 'a'<A> | λ
<B> → 'b'<B> | λ 
```

que las hemos calculado en el ejercicio anterior. La caddna inicial está formada por la concatenación de estas dos. Por tanto, la gramática es esta: 

```
1. <S> → <A><B>
2. <A> → 'a'<A> | λ
3. <B> → 'b'<B> | λ 
```

### Ejercicio 3

Escribe dos gramáticas para describir el lenguaje { $(ab)^i c^i$ | i>2 }

El lenguaje es este: { (ab)³c³, (ab)⁴c⁴, (ab)⁵c⁵, ... }

Una gramática es esta:

```
1. <S> → 'a' 'b' <R> 'c'
2. <R> → 'a' 'b' 'a' 'b' 'c' 'c' | <S> 
```

Y esta es otra:

```
1. <S> → <AB><R><C>
2. <R> → <AB><AB><C><C> | <S>
3. <AB> → 'a' 'b'
4. <C> → 'c'
```
### Ejercicio 4

Construir una gramática para generar el lenguaje sobre el alfabeto {a,b} formado por todas las cadenas que tienen exactamente una b

Una cadena con una sola b tiene ninguna o varias as delante, y una o ninguna as detrás. Es decir, que lo podemos definir como a*ba*

Esta sería la gramática:

```
1. <S> → <A>'b'<A>
2. <A> → λ
3. <A> → a<A> 
```

### Ejercicio 5

Conjuto de todas las cadenas sobre {a,b} que tienen al menos una b

Por el ejercicio 4 del capítulo anterior sabemos que el conjuto de las cadenas que tienen al menos una vez viene dado por la expresión regular: `a*b(a|b)*`

Vamos a hacer las dos por separado. Empezamos por `(a|b)*`. Se trata del lenguaje universal. Su gramática es como esta:

```
<S> → <L>
<L> → <B><L> | λ
<B> → a | b
```

Ahora le añadimos la parte frontal `a*b`. Así queda la gramática:

```
1. <S> → <A>b<L>
2. <A> → a<A> | λ
3. <L> → <B><L> | λ
4. <B> → a | b
```

### Ejercicio 6 

Conjuto de todas las cadenas sobre {a,b} que tienen exactamente 2 bs

La expresión regular es: `a*b*a*b*`

Esta es la gramática:

```
1. <S> → <A>b<A>b<A>
2. <A> → a<a> | λ
```

### Ejercicio 7

Ampliar esta gramática para incluir la resta y la división:

1. S → S+T
2. S → T
3. T → T*F
4. T → F
5. F → a | b | c | (S)

Esta es la gramática:

1. S → S+T
2. S → S-T
3. S → T
4. T → T*F
5. T → T/F
6. T → F
7. F → a | b | c | (S)

Para comprobarlo vamos a hacer el árbol para esta expresión a+b*c-b/c

S => S-T => S+T-T =>T+T-T => F+T-T => a+T-T => a+T*F-T => a+F*F-T => a+b*c-T => a+b*c-T/F => a+b*c-F/F => a+b*c-b/F => a+b*c-b/c

```
     S
   / |  \
  S  -    T
 /|\     /|\
S + T   T / F
|  /|\  |   |
T T * F F   c
| |   | |
F F   c b
| |
a b
```

### Ejercicio 8

Escribir una gramática que define el conjunto de todos los palíndromos sobre el alfabeto {a,b}

El lenguaje generado es: {λ, a, b, aa, bb, aaa, bab, aaaa, baab, abba, bbbb...}

La gramática es:

```
1. <S> → a | b | λ
2. <S> → a<S>a | b<S>b
```

También se puede escribir como una única regla:

```
<S> →  a<S>a | b<S>b | a | b | λ
```

### Ejercicio 9

Escribe un programa en python al que se le introduzca una cadena y determina si está en el lenguaje dado en el problema 6: lenguaje sobre el alfabeto {a,b} que tiene exactamente 2 b's

* **Fichero**: [Ej09.py](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/software-packages/CH03/Ej09.py)  

```python
#!/usr/bin/env python3
# ───────────────────────────────────────────────────────────────────
# ── Capitulo 3. Ejercicio 9
# ── Determinar si la cadena introducida pertenece al lenguaje
# ── definido sobre {a,b} que solo tiene 2 b's
# ───────────────────────────────────────────────────────────────────

ALFABETO = ['a', 'b']

# -- Pedir cadena al usuario
cad = str(input("Cadena: "))

# -- Contador de caracteres b
incb = 0

# -- Recorrer la cadena
for car in cad:
    # -- Comprobar si es un caracter del alfabeto
    if car not in ALFABETO:
        print("No pertenece al lenguaje")
        break

    # -- Si el caracter es b, incrementar el contador
    if car == 'b':
        incb = incb + 1
else:
    if incb == 2:
        print("Pertenece al lenguaje")
    else:
        print("NO pertenece al lenguaje")
```

### Ejercicio 10

Escribe un programa en python al que se le introduzca una cadena y determina si está en el lenguaje dado en el problema 8: lenguaje sobre el alfabeto {a,b} que contiene todos los palíndromos

* **Fichero**: [Ej10.py](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/software-packages/CH03/Ej10.py)  

```python
#!/usr/bin/env python3
# ───────────────────────────────────────────────────────────────────
# ── Capitulo 3. Ejercicio 10
# ── Determinar si la cadena introducida pertenece al lenguaje
# ── definido sobre {a,b} que contiene los palíndromos
# ───────────────────────────────────────────────────────────────────

ALFABETO = ['a', 'b']

# -- Pedir cadena al usuario
cad = str(input("Cadena: "))

# -- Longitud de la cadena
n = len(cad)

# -- Recorrer la cadena
for i in range(n):
    if cad[i] != cad[n-i-1]:
        print("No pertenece al lenguaje")
        break

    if cad[i] not in ALFABETO:
        print("No pertenece al lenguaje")
        break
else:
    print("Pertenece al lenguaje. ¡Es palindromo!")
```

### Ejercicio 11

Mostrar que la siguiente gramática es ambigua

```
<S> → <S><S> | 'a'
```

El lenguaje generado es el siguiente: {a, aa, aaaa, aaaaaaaa, ...}

Ejemplos de producciones:

* S => SS => aS => aSS => aaS => aaa
* S => SS => Sa => SSa => Saa => aaa

Vemos que hay 2 árboles sintácticos para producir la cadena aaa:

```
     S
   /  \
  S    S
  |   / \
  a  a   S
         |
         a
```
y

```
     S
    / \
   S   S
  / \  |
 S   a a
 |
 a
```
Por eso la gramática es ambigua

### Ejercicio 12

Dibujar el árbol sintáctico para la expresión a*b+c para las siguientes gramáticas:

#### Gramática 1 

1. S → S+T
2. S → T
3. T → T*F
4. T → F
5. F → a | b | c | (S)

S => S+T => T+T => T*F+T => F*F+T => a*F+T => a*b+T => a*b+F => a*b+c 

```
      S
    / | \
   S  +  T  
   |     |
   T     F
 / | \   |
T  *  F  c
|     |
F     b
|
a
```

#### Gramática 2 

1. S → TL
2. L → +TL
3. L → λ
4. T → FM
5. M → *FM
6. M → λ
7. F → a | b | c | (S)

a*b+c

S => TL => FML => aML => a*FML => a*bML => a*bL => a*b+TL => a*b+T => a*b+FM => a*b+cM => a*b+c

```
    S------
   /        \
  T          L---
 / \       / |   \
F    M    +  T    L
|  / | \    / \   |
a *  F  M  F   M  λ
     |  |  |   |
     b  λ  c   λ
```

### Ejercicio 13

Escribir gramáticas regulares para las expresiones `a*, aa*, a*b*, a*|b*, a*bcc*, (a|b)* y (b*ab*ab*ab*)*`
Las gramaticas regulares son aquellas en las que el lado derecho de cada producción es o bien un símbolo terminal, o bien un símbolo terminal seguido de un no terminal o bien λ

A -> a  
A -> bB  (b puede ser λ, lo que da la regla a -> B)
A -> λ  

* Lenguaje `a*`

1. S -> λ
2. S -> aS

* Lenguaje `aa*` (a+)

1. S -> a
2. S -> aS

Otra posibilidad es esta:

1. S -> aA
2. A -> aA
3. A -> λ

* Lenguaje `a*b*`

1. S -> A
2. A -> λ
3. A -> aA
4. A -> bB
5. B -> λ
6. B -> bB

Otra forma:

1. S -> A
2. S -> aS
3. A -> λ
4. A -> bA


* Lenguaje (`a*|b*`)

1. S -> A
2. S -> B
3. A -> aA
4. A -> λ
5. B -> λ
6. B -> bB

* Lenguaje `a*bcc*`

1. S -> A
2. S -> aA
3. A -> bB
4. B -> cC
5. C -> cC
6. C -> λ

* Lenguaje `(a|b)*`
1. S -> λ
2. S -> aS
3. S -> bS

* Lenguaje `(b*ab*ab*ab*)*`

Este es complicado. Seguro que se puede minimizar, pero lo que yo obtengo es esto:

1. S -> λ
2. S -> A
3. A -> B
4. A -> bA
5. B -> aC
6. C -> D
7. C -> bD
8. D -> aE
9. E -> F
10. E -> bE
11. F -> aG
12. G -> bG
13. G -> S

# Capítulo 4: Análisis sintáctico descendente recursivo 

## Introducción

En este capítulo se construye un parser descendente-recursivo. La gramática a implementar es esta:

```
1. <S> -> <A><C>
2. <A> -> 'a' 'b'
3. <C> -> 'c' <C>
4. <C> -> 'd'
```

## Analizador 1

Este es el programa del libro:

* **Fichero**:  ![](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/software-packages/CH04/sp.py)  

```python
#!/usr/bin/env python3
# sp.py parser
# Grammar:
#    <S> -> <A><C>
#    <A> -> 'a''b'
#    <C> -> 'c'<C>
#    <C> -> 'd'
import sys   # needed to access command line arg

# global variables
tokenindex = -1
token = ''


def main():
    try:
        parser()         # call the parser
    except RuntimeError as emsg:
        print(emsg)


def advance():
    global tokenindex, token
    tokenindex += 1     # move tokenindex to next token
    # check for null string or end of string
    if len(sys.argv) < 2 or tokenindex >= len(sys.argv[1]):
        token = ''      # signal the end by returning null string
    else:
        token = sys.argv[1][tokenindex]


def consume(expected):
    if expected == token:
        advance()
    else:
        raise RuntimeError('Expecting ' + expected)


def parser():
    advance()   # prime token with first character
    S()         # call function for start symbol
    # test if end of input string
    if token != '':
        print('Garbage following <S>-string')


def S():
    A()
    C()


def A():
    consume('a')
    consume('b')


def C():
    if token == 'c':
        # perform actions corresponding to production 3
        advance()
        C()
    elif token == 'd':
        # perform action corresponding to production 4
        advance()
    else:
        raise RuntimeError('Expecting c or d')


main()
```

Lo probamos:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py 
Expecting a
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py hola
Expecting a
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py a
Expecting b
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py ab
Expecting c or d
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py abc
Expecting c or d
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py abcc
Expecting c or d
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py abccd
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py abccdddd
Garbage following <S>-string
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ ./sp.py abcccccd
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices/software-packages/CH04$ 
```

## Analizador 2

Este es el mismo programa, pero rehecho por mí, utilizando el desarrollo del LOG

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → AC
# ──  A → ab
# ──  C → cC
# ──  C → d
# Lenguaje a detectar: L = {abcd, abccd, abcccd, ...}
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# ────────────────────────────────────────────────────────
def S():

    # -- Procesar las <A>-strings
    A()

    # -- Procesar las <C>-strings
    C()


# ──────────────────────────────
# -- Parseo de las cadenas <A>
# ──────────────────────────────
def A():
    input.consume('a')
    input.consume('b')


# ──────────────────────────────
# -- Parseo de las cadenas <C>
# ──────────────────────────────
def C():
    if input.token == 'c':
        input.consume('c')
        C()
    elif input.token == 'd':
        input.consume('d')
    else:
        error = "⭕ ERROR: Token esperado: 'c' o 'd'\n"
        raise RuntimeError(error)


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# ────────────────────────────────────────────────────────
def parse_start():
    # -- Que comience la fiesta!

    # -- Leer token actual
    input.advance()

    # -- Analisis del simbolo inicial de la gramatica!
    S()

    # -- Parseado termina bien, con exito
    # -- PERO hay que asegurarse que tras S no quedan
    # -- simbolos. Si hay simbolos, tecnicamente
    # -- es un error de parseo, ya que S engloba TODO
    # -- No puede haber nada tras S, por definicion
    if input.token != '':
        error = "⭕ ERROR: Token esperado: <empty>\n"\
                "☑️  Completado, PERO hay caracteres basura\n"\
               f"🗑️  Basura: {input._buffer[input.index:]}"
        raise RuntimeError(error)


# ────────────────────────────────────────────────────────
# -- Funcion basica de parseo
# -- Se inicia el parseo
# -- Se imprimen mensajes de comienzo y fin
# -- Se gestionan los errores
# --
# -- ENTRADA:
# --   input_str: Cadena a parsear
# ────────────────────────────────────────────────────────
def parse(input_str: str):

    # -- Inicializar la entrada con un nueva cadena
    input.reset(input_str, debug=True)

    # -- Quedarse solo con los 10 primeros simbolos de la
    # -- cadena a parsea, para mostrarlos al comienzo
    # -- del analisis
    cad = input_str[0:10]

    # --- UI: Mensaje de inicio
    print(f"\n🟡 ANALISIS: {cad}")

    # -- Que comience el parseo!
    try:
        # -- Parseo
        parse_start()

        # -- Mensaje final de exito
        print("✅ Exito! 🎉🎉🎉")

    # -- Ha ocurrido algun error durante el parseo
    except RuntimeError as emsg:

        # -- Mensaje final de error
        print(emsg)
        print("💔 Fail!")

    print()


# ──────────────
# ── MAIN
# ──────────────
parse("")
parse("a")
parse("ab")
parse("abc")
parse("abcc")
parse("abcd")
parse("abcccd")
parse("abcccdhola")

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/software-packages/CH04/sp-obi.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: a
💔 Fail!


🟡 ANALISIS: a
Token: a
Token: <empty>
⭕ERROR: Token esperado: b
💔 Fail!


🟡 ANALISIS: ab
Token: a
Token: b
Token: <empty>
⭕ ERROR: Token esperado: 'c' o 'd'

💔 Fail!


🟡 ANALISIS: abc
Token: a
Token: b
Token: c
Token: <empty>
⭕ ERROR: Token esperado: 'c' o 'd'

💔 Fail!


🟡 ANALISIS: abcc
Token: a
Token: b
Token: c
Token: c
Token: <empty>
⭕ ERROR: Token esperado: 'c' o 'd'

💔 Fail!


🟡 ANALISIS: abcd
Token: a
Token: b
Token: c
Token: d
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: abcccd
Token: a
Token: b
Token: c
Token: c
Token: c
Token: d
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: abcccdhola
Token: a
Token: b
Token: c
Token: c
Token: c
Token: d
Token: h
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: hola
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Descripción de los analizadores descendentes

Vamos a utilizar como ejemplo la cadena "abcd". El analizador efectivamente construye el árbol de parseado, aunque en este ejemplo no se crea directamente la estructura

Primero se llama a la función S() para analizar las cadenas <S>. Esta función a su vez llama a la función A() para analizar las cadenas <A>

```
   <S>
  /
<A>
```

La función A() consume los caracteres `a` y `b`

```
     <S>
     /
   <A>
  /  \
'a'  'b'
```

Cuando termina retorna a S(), y esta llama a C() para parsear las cadenas-<C>

```
      <S>
     /  \
   <A>  <C>
  /  \
'a'  'b'
```

La función C() elige la implementación de una regla de producción u otra en función del token recibido. Como se ha recibido una 'c' se consume y se vuelve a llamar a C(), recursivamente

```
      <S>
     /  \
   <A>   <C>
  /  \   |  \
'a'  'b' 'c' <C>
```

C() ahora elige otra regla de producción porque ha recibido `d`:

```
      <S>
     /  \
   <A>   <C>
  /  \   |  \
'a'  'b' 'c' <C>
              |
             'd'
```

C() termina la recursión vuelve hacia atrás, hasta llega de nuevo a S() y terminar. Se ha recorrido el árbol completamente. Como no se han obtenido excepciones, el análisis se ha completado y por tanto la cadena recibida pertenece al lenguaje: es una cadena válida según esa gramática

Observando el arbol vemos el flujo de la ejecución. Si ahora en cada nodo creásemos la estructura correspondiente, una vez finalizado el análisis tendríamos la estructura de datos con este árbol, y lo podríamos recorrer para su ejecución (AST)

## Cuando NO usar recursión

La regla de producción de las cadenas <C> es recursiva:

```
<C> -> 'c' <C>
<C> -> 'd'
```
La primer regla lo que genera es una lista de 0 ó más 'c's. Hacerlo recursivamente NO ES OPTIMO. Es mucho mejor hacerlo con un bucle. Por ello estas reglas se pueden sustituir por:

```
<C> -> 'c'* 'd'
```
Y esta regla se implementa mediante un bucle:

```python
def C():
    while token == 'c':
        advance()
    consume(d)
```

Así es como queda el nuevo programa:

* **Fichero**: [sp2-obi.py](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/software-packages/CH04/sp2-obi.py)  

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  <S> → <A><C>
# ──  <A> → ab
# ──  <C> → c* d
# Lenguaje a detectar: L = {abd, abcd, abccd, abcccd, ...}
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# -- <S> → <A><C>
# ────────────────────────────────────────────────────────
def S():

    # -- Procesar las <A>-strings
    A()

    # -- Procesar las <C>-strings
    C()


# ──────────────────────────────
# -- Parseo de las cadenas <A>
# -- <A> → ab
# ──────────────────────────────
def A():
    input.consume('a')
    input.consume('b')


# ──────────────────────────────
# -- Parseo de las cadenas <C>
# -- <C> → c* d
# ──────────────────────────────
def C():

    # -- Implementar operacion *
    while input.token == 'c':
        input.consume('c')

    input.consume('d')


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# ────────────────────────────────────────────────────────
def parse_start():
    # -- Que comience la fiesta!

    # -- Leer token actual
    input.advance()

    # -- Analisis del simbolo inicial de la gramatica!
    S()

    # -- Parseado termina bien, con exito
    # -- PERO hay que asegurarse que tras S no quedan
    # -- simbolos. Si hay simbolos, tecnicamente
    # -- es un error de parseo, ya que S engloba TODO
    # -- No puede haber nada tras S, por definicion
    if input.token != '':
        error = "⭕ ERROR: Token esperado: <empty>\n"\
                "☑️  Completado, PERO hay caracteres basura\n"\
               f"🗑️  Basura: {input._buffer[input.index:]}"
        raise RuntimeError(error)


# ────────────────────────────────────────────────────────
# -- Funcion basica de parseo
# -- Se inicia el parseo
# -- Se imprimen mensajes de comienzo y fin
# -- Se gestionan los errores
# --
# -- ENTRADA:
# --   input_str: Cadena a parsear
# ────────────────────────────────────────────────────────
def parse(input_str: str):

    # -- Inicializar la entrada con un nueva cadena
    input.reset(input_str, debug=True)

    # -- Quedarse solo con los 10 primeros simbolos de la
    # -- cadena a parsea, para mostrarlos al comienzo
    # -- del analisis
    cad = input_str[0:10]

    # --- UI: Mensaje de inicio
    print(f"\n🟡 ANALISIS: {cad}")

    # -- Que comience el parseo!
    try:
        # -- Parseo
        parse_start()

        # -- Mensaje final de exito
        print("✅ Exito! 🎉🎉🎉")

    # -- Ha ocurrido algun error durante el parseo
    except RuntimeError as emsg:

        # -- Mensaje final de error
        print(emsg)
        print("💔 Fail!")

    print()


# ──────────────
# ── MAIN
# ──────────────
parse("")
parse("a")
parse("ab")
parse("abc")
parse("abcc")
parse("abcd")
parse("abcccd")
parse("abcccdhola")
parse("abd")
parse("abe")

print()
```

En el caso del operador + (uno o más), la forma de implementarlo es modificando la regla de producción para tener *:

```
<A> -> ('a')+
```
Se modifica a:

```
<A> -> 'a' ('a')*
```

## Cuando SI usar recursión

Sin embargo, cuando se tienen reglas con estructuras intermedias sí que se usa recursión. Ejemplo:

```
<X> -> 'a' <X> 'b' 'c'
<X> -> 'd'
```

La función X() se implementa así:

```python
def X():
    if token == 'a':
        consume('a')
        X()
        consume('b')
        consume('c')
    elif token == 'd':
        consume('d')
    else:
        raise RuntimeError("Esperado 'a' o 'd'")  
```

## Usandok gramáticas con los operadores *,+,| y []

En las gramáticas se utilizan típicamente los operadores *,+,\ y []. Por ejemplo:

```
<A> -> 'a'* 'b'
<B> -> 'a'+
<C> -> 'a'('b'|'c')
<D> -> 'a'['b']
```

* La operación * se mapea en un while
* La operación "or" y las llaves cuadradas se mapean a un if


```python
def A():
  while token == 'a':
    consume('a')
  consume('b')

def B():
  consume('a')
  while token == 'a':
    consume('a')

def C():
  consume('a')
  if token == 'b':
    consume('b')
  elif token == 'c':
    consume('c')
  else:
    raise RuntimeError("Esperado: 'b' o 'c'")

def D():
  consume('a')
  if token == 'b':
    consume('b')
```

## Problemas

### Problema 1

Escribir un analizador para la siguiente gramática:

```
<S> -> 'a' <S> 'b'
<S> -> 'c'
```

* **Fichero**: [problema-01.py](https://github.com/Obijuan/Learn-PyCompilerExercices/blob/main/software-packages/CH04/problema-01.py)  

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Problema 1
# ── Analizador para la siguiente gramática
# ──  <S> → 'a' <S> 'b'
# ──  <S> → 'c'
# Lenguaje a detectar: L = {c, acb, aacbb, aaacbbb, ...}
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# -- <S> → 'a' <S> 'b'
# ────────────────────────────────────────────────────────
def S():

    if input.token == 'a':
        input.consume('a')
        S()
        input.consume('b')
    elif input.token == 'c':
        input.consume('c')
    else:
        raise RuntimeError("Esperado: 'a' o 'c'")


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# ────────────────────────────────────────────────────────
def parse_start():
    # -- Que comience la fiesta!

    # -- Leer token actual
    input.advance()

    # -- Analisis del simbolo inicial de la gramatica!
    S()

    # -- Parseado termina bien, con exito
    # -- PERO hay que asegurarse que tras S no quedan
    # -- simbolos. Si hay simbolos, tecnicamente
    # -- es un error de parseo, ya que S engloba TODO
    # -- No puede haber nada tras S, por definicion
    if input.token != '':
        error = "⭕ ERROR: Token esperado: <empty>\n"\
                "☑️  Completado, PERO hay caracteres basura\n"\
               f"🗑️  Basura: {input._buffer[input.index:]}"
        raise RuntimeError(error)


# ────────────────────────────────────────────────────────
# -- Funcion basica de parseo
# -- Se inicia el parseo
# -- Se imprimen mensajes de comienzo y fin
# -- Se gestionan los errores
# --
# -- ENTRADA:
# --   input_str: Cadena a parsear
# ────────────────────────────────────────────────────────
def parse(input_str: str):

    # -- Inicializar la entrada con un nueva cadena
    input.reset(input_str, debug=True)

    # -- Quedarse solo con los 10 primeros simbolos de la
    # -- cadena a parsea, para mostrarlos al comienzo
    # -- del analisis
    cad = input_str[0:10]

    # --- UI: Mensaje de inicio
    print(f"\n🟡 ANALISIS: {cad}")

    # -- Que comience el parseo!
    try:
        # -- Parseo
        parse_start()

        # -- Mensaje final de exito
        print("✅ Exito! 🎉🎉🎉")

    # -- Ha ocurrido algun error durante el parseo
    except RuntimeError as emsg:

        # -- Mensaje final de error
        print(emsg)
        print("💔 Fail!")

    print()


# ──────────────
# ── MAIN
# ──────────────
parse("c")
parse("acb")
parse("aacbb")
parse("")
parse("ca")
parse("ab")
parse("acbb")
parse("aacb")
parse("bca")

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/software-packages/CH04/problema-01.py

🟡 ANALISIS: c
Token: c
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: acb
Token: a
Token: c
Token: b
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: aacbb
Token: a
Token: a
Token: c
Token: b
Token: b
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: 
Token: <empty>
Esperado: 'a' o 'c'
💔 Fail!


🟡 ANALISIS: ca
Token: c
Token: a
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: a
💔 Fail!


🟡 ANALISIS: ab
Token: a
Token: b
Esperado: 'a' o 'c'
💔 Fail!


🟡 ANALISIS: acbb
Token: a
Token: c
Token: b
Token: b
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: b
💔 Fail!


🟡 ANALISIS: aacb
Token: a
Token: a
Token: c
Token: b
Token: <empty>
⭕ERROR: Token esperado: b
💔 Fail!


🟡 ANALISIS: bca
Token: b
Esperado: 'a' o 'c'
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Problema 2

🚧
