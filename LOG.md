# LOG

Log sobre aprendizaje de Lenguajes, Intérpretes y compiladores, utilizando el libro de Anthony J. Dos Reis
En este log voy a describir experimentos míos

# 2005-Oct-08

Voy a comenzar por el parseo y análisis del lenguaje más simple posible: números en unario. El alfabeto, Σ, sólo contiene un único símbolo: la marca, que lo representaremos por `o`. Este es el alfabeto: Σ={ o }

El lenguaje generado por ese alfabeto contiene todos los números unarios, de cualquier longitud:

L(Σ)={λ, o, oo, ooo, oooo, ooooo, ...}, donde λ es la palabra nula, que forma parte de cualquier lenguaje

Definimos el lenguaje $L_1$ como el que está formado por el número unario de 1 dígito: $L_1$={o}

La gramática de esta lenguaje la podemos definir así:

S → o

Vamoa a hacer programas para parsear esa gramática. La entrada la situamos en un buffer de entrada. En el libro se usan los argumentos, pero como yo lo estoy ejecutando directamente desde vscode me resulta más sencillo cambiarlo en el código

La variable tokeindex contiene el índice al carácter del buffer actual. Al comenzar vale -1, que lo interpretaremos como que no está todavía inicializado, y que no se está leyendo ningún carácter

En la variable `token` se sitúa el **símbolo** actual, que se acaba de leer. Inicialmente se tiene la cadena vacía ""

Nuestro programa principal procede a leer el primer símbolo de la entrada. Para realizar esa acción tiene que incrementar el índice (tokenindex) en una unidad y leer el símbolo del buffer

El token leido se imprime en la consola

* **Fichero**: Ej001-unary.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# ───── Constantes para indicar el lenguaje de entrada
MSG0 = ""
MSG1 = "o"
MSG2 = "oo"

# ────────── Variables globales
# ── Buffer de entrada
input_buffer = MSG1

# -- Token actual
token = ''

# -- Indice para acceder al buffer
# -- Por defecto apunta al final del buffer
tokenindex = -1

# ──────────────
# ── MAIN
# ──────────────

# -- Apuntar al primer caracter
tokenindex = tokenindex + 1

# -- Leer el primer caracter
token = input_buffer[tokenindex]

print(f"Token: {token}")
```
Como resultado obtenemos que se imprime `o` en la consola, como era de esperar:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej001-unary.py
Token: o
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$
```

Ahora vamos a leer el siguiente carácter, e imprimirlo. Hacemos un copy&paste del código para leer el carácter:

* **Fichero**: Ej002-unary.py

```python
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# ───── Constantes para indicar el lenguaje de entrada
MSG0 = ""
MSG1 = "o"
MSG2 = "oo"

# ────────── Variables globales
# ── Buffer de entrada
input_buffer = MSG1

# -- Token actual
token = ''

# -- Indice para acceder al buffer
# -- Por defecto apunta al final del buffer
tokenindex = -1

# ──────────────
# ── MAIN
# ──────────────

# -- Apuntar al primer caracter
tokenindex = tokenindex + 1

# -- Leer el primer caracter
token = input_buffer[tokenindex]

# -- Imprimir el primer token
print(f"Token: {token}")

# -- Apuntar al siguiente carácter
tokenindex = tokenindex + 1

# -- Leerlo!
token = input_buffer[tokenindex]

# -- Imprimirlo!
print(f"Token: {token}")
```

Este es el resultado que obtenemos:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej002-unary.py
Token: o
Traceback (most recent call last):
  File "/home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej002-unary.py", line 41, in <module>
    token = input_buffer[tokenindex]
            ~~~~~~~~~~~~^^^^^^^^^^^^
IndexError: string index out of range
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

¡Claro! Nuestro buffer de entrada sólo tiene un único carácter. Si usamos otro buffer, como por ejemplo MSG2 sí funciona. Pero queremos que con este primer mensaje nos funcione. Antes de acceder a la lectura del símbolo hay que chequear si se ha alcanzado el final, para que no se produzca la excepción `IndexError`. Así es como se hace en el libro. Yo simplemente voy a gestionar esa excepción. Si ocurre simplemente leemos la cadena vacía

* **Fichero**: Ej002-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# ───── Constantes para indicar el lenguaje de entrada
MSG0 = ""
MSG1 = "o"
MSG2 = "oo"

# ────────── Variables globales
# ── Buffer de entrada
input_buffer = MSG1

# -- Token actual
token = ''

# -- Indice para acceder al buffer
# -- Por defecto apunta al final del buffer
tokenindex = -1

# ──────────────
# ── MAIN
# ──────────────

# -- Apuntar al primer caracter
tokenindex = tokenindex + 1

# -- Leer el primer caracter
token = input_buffer[tokenindex]

# -- Imprimir el primer token
print(f"Token: {token}")

# -- Apuntar al siguiente carácter
tokenindex = tokenindex + 1

# -- Leerlo!
try:
    token = input_buffer[tokenindex]
except IndexError:
    # -- Hemos llegado al final
    # -- Deolver la cadena vacia
    token = ''

# -- Imprimirlo!
print(f"Token: {token}")
```

Ahora ya no peta:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej002-unary.py
Token: o
Token: 
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Vamos a mejorar el código. La operación de lectura del siguiente símbolo de la entrada consiste en el incremento del índice (tokenindex) y la lectura del símbolo depositándolo en `token`. Esta acción es la que en el libro han llamado `advance()`, haciendo alusión a que la entrada es una "cinta". Con advance avanzamos al siguiente símbolo, y se lee, pasando a ser el actual

Para mí esta acción es la lectura del símbolo, pero de momento lo dejamos como `advance()` para seguir la nomenclatura del libro. Refactorizamos el código con la nueva función `advance()`:

* **Fichero**: Ej003-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# ───── Constantes para indicar el lenguaje de entrada
MSG0 = ""
MSG1 = "o"
MSG2 = "oo"

# ────────── Variables globales
# ── Buffer de entrada
input_buffer = MSG1

# -- Token actual
token = ''

# -- Indice para acceder al buffer
# -- Por defecto apunta al final del buffer
tokenindex = -1


# ─────────────────────────────────────────────────
# ── AVANZAR
# ── Leer el siguiente simbolo de la entrada
#  Se incrementa el indice al buffer y se deposita
# el simbolo leido en la variable global token
# ─────────────────────────────────────────────────
def advance():
    global tokenindex, token

    # -- Apuntar al siguiente carácter
    tokenindex = tokenindex + 1

    # -- Leerlo!
    try:
        token = input_buffer[tokenindex]
    except IndexError:
        # -- Hemos llegado al final
        # -- Deolver la cadena vacia
        token = ''


# ──────────────
# ── MAIN
# ──────────────

# -- Leer primer simbolo de la entrada
advance()
print(f"Token: {token}")

# -- Leer el segundo simbolo
advance()
print(f"Token: {token}")
```

Este programa funciona igual que el anterior. Es más, ahora si introducimos incluso un buffer vacía (MSG0), también funciona. No peta

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej003-unary.py
Token: o
Token: 
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Mejorando la lectura de simbolos de entrada

El programa funciona... PERO utiliza variables globales. Si bien para estos ejemplos sencillos está bien, es mejor agruparlas dentro de una clase para mejorar su reutilización y simplificar el código

Vamos a agrupar todo lo relacionado con la entrada en la clase `Input`. Dentro de ella definimos las propiedades index, _buffer y token. De esas tres, `_buffer` es **privada** y por eso se le coloca el símbolo underscore como prefijo. `index` también podría ser privada, pero de momento se deja así

La función `advance()` la convertimos ahora en un método

* **Fichero**: Ej004-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# ─────────────────────────────────────────────────
# ── CLASE INPUT
# La usamos para gestionar todo lo relacionado con
# la entrada de los simbolos
# ─────────────────────────────────────────────────
class Input:

    # -------------------------------------------------
    # -- Crear un buffer de entrada, inicializado con
    # -- la cadena indicada
    # -------------------------------------------------
    def __init__(self, buffer=''):

        # -- Propiedad: Buffer de entrada
        self._buffer = buffer

        # -- Propiedad: Indice al buffer de entrada
        self.index = -1

        # -- Propiedad: Simbolo actual
        self.token = ''

    # ─────────────────────────────────────────────────
    # ── AVANZAR
    # ── Leer el siguiente simbolo de la entrada
    #  Se incrementa el indice al buffer y se
    # lee el simbolo actual
    # ─────────────────────────────────────────────────
    def advance(self):

        # -- Apuntar al siguiente caracter
        self.index += 1

        # -- Leer simbolo actual
        try:
            self.token = self._buffer[self.index]
        except IndexError:
            # -- Hemos llegado al final
            # -- Deolver la cadena vacia
            self.token = ''


# ──────────────
# ── MAIN
# ──────────────

# -- Crear la entrada
input = Input("o")

# -- Leer primer simbolo de la entrada
input.advance()
print(f"Token: {input.token}")

# -- Leer el segundo simbolo
input.advance()
print(f"Token: {input.token}")
```

La entrada la definimos en el propio programa principal, indicando todos los símbolos que hay. Y sabemos que inicialmente no hay ningún símbolo inicial leido hasta que no se llame a advance(). Creamos una entrada asociada a la cadena "o", que contiene sólo un único símbolo (el número 1 en unario)

Leemos el primer carácter, y luego el segundo. Como NO hay segundo, se imprime el token vacío...

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej004-unary.py
Token: o
Token: 
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Este programa es mucho más compacto que el anterior, y debido a ello podemos llevarnos la clase `Input` a un módulo separado

## Módulo LOG

Las clases y funciones de ayuda que ya sean funcionales nos las llevamos al módulo auxiliar log.py. Si en algún momento del futuro rompemos la compatibilidad, por ejemplo cambiando el nombre de los métodos, entonces lo nuevo lo metemos en el módulo log1.py. Así los ejemplos anteriores seguirán funcionando

Este es el módulo log.py actual:

* **Fichero**: log.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# ──────────────
# ── MAIN
# ──────────────

# -- Crear la entrada
input = Input("o")

# -- Leer primer simbolo de la entrada
input.advance()
print(f"Token: {input.token}")

# -- Leer el segundo simbolo
input.advance()
print(f"Token: {input.token}")
```

Y este es el ejemplo que imprime lee los dos primeros caracteres de la entrada, y los imprime:

* **Fichero**: Ej005-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# ──────────────
# ── MAIN
# ──────────────

# -- Crear la entrada
input = Input("o")

# -- Leer primer simbolo de la entrada
input.advance()
print(f"Token: {input.token}")

# -- Leer el segundo simbolo
input.advance()
print(f"Token: {input.token}")
```

Ahora el programa principal está mucho más compacto, y se entiende de un solo golpe de vista. ¡Listos para seguir avanzando!

## Impresión de símbolos

Los símbolos se imprime tal cual estén en la cadena de entrada.... pero en el caso de la cadena vacía '', se imprime el mensaje `<empty>` para indicar al usuario que se ha llegado al final, y que el token actual está **vacío**

Para ello definimos un numero método en la clase `Input` para devolver una cadena asociada al token actual:

```python
   # ─────────────────────────────────────────────────
    # ── DEVOLVER la cadena asociada al token actual
    # Si el token actual es la cadena nula, se imprime
    # el mensaje <empty>
    # De lo contrario se devuleve el propio simbolo
    # ─────────────────────────────────────────────────
    def str_token(self):
        token = "<empty>" if self.token == '' else self.token
        return token
```

En el programa principal hacemos un bucle para leer los 2 primeros caracteres de la entrada, pero definimos una entrada con un único carácter: "o"

* **Fichero**: Ej006-unary.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# ──────────────
# ── MAIN
# ──────────────

# -- Crear la entrada
input = Input("o")

# -- Leer los dos primeros simbolos
for _ in range(2):

    # -- Leer siguiente simbolo de la entrada
    input.advance()

    # -- Imprimirlo!
    print(f"Token: {input.str_token()}")

# -- Fin
print("Analisis completado!")
```
Este es el resultado que obtenemos:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej006-unary.py
Token: o
Token: <empty>
Analisis completado!
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Como le hemos pasado la cadena "o" que sólo tiene 1 carácter, en la primera pasada escribe este carácter, y en la segunda obtiene un carácter vacío, por lo que se imprime la cadena "<empty>"

## Probando con diferentes entradas

Como el diseño que tenemos ahora es modular, podemos probar fácilmente diferentes entradas sin más que definir diferentes objetos de la clase `Input`. Hemos creado la funcion `read2()` que simplemente lee los dos primeros caracteres de la entrada. Desde el programa principal creamos las entradas con diferentes valores: "", "o" y "oo" y llamamos a la función `read2()` para realizar el análisis

* **Fichero**: Ej007-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input


# ────────────────────────────────────────────────────────
# -- Funcion para lectura de los dos primeros caracteres
# -- de la entrada
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def read2(input: Input):

    print("🟢 ANALISIS:")

    # -- Leer los dos primeros simbolos
    for _ in range(2):

        # -- Leer siguiente simbolo de la entrada
        input.advance()

        # -- Imprimirlo!
        print(f"Token: {input.str_token()}")

    # -- Fin
    print()


# ──────────────
# ── MAIN
# ──────────────
# -- Crear las entradas a probar
input0 = Input("")
input1 = Input("o")
input2 = Input("oo")

print()
read2(input0)
read2(input1)
read2(input2)
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej007-unary.py

🟢 ANALISIS:
Token: <empty>
Token: <empty>

🟢 ANALISIS:
Token: o
Token: <empty>

🟢 ANALISIS:
Token: o
Token: o

obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Al analizar la cadena vacia "", sus dos primeros caracteres son los vacíos, por lo que se obtiene `<empty>` dos veces. Al analizar la cadena "o" se lee el carácter y el siguiente es `<empty>`. Y por último la tercera entrada es "oo" por lo que se imprimen los dos caracteres `o` y `o`

## Consumo de un símbolo

La operación de **Consumo** de un símbolo espera recibir por su entrada el carácter indicado. Es decir, que el carácter actual sea el indicado. Si lo es, se da por válida esa entrada y por tanto se lee el siguiente carácter. Dar por "valida" significa que no se ha cometido ningún error sintático, y que los símbolos introducidos hasta el momento cumplen con las reglas de la gramática

PERO si el carácter actual NO es el esperado, entonces hay un error sintáctico, y se imprime un mensaje de error

En este nuevo programa se define la función `consume()` que hace justamente eso. De momento NO se mete dentro de la clase Input, aunque se hará en los siguientes apartados

También se ha aprovechado para tener añadir un **modo debug** a la clase `Input`. Cada vez que se llama a `advance()` se imprime el carácter actual (solo si estamos en el modo debug)

Esta es la nueva función **advance()** (que es compatible con las anteriores):

```python
    # ─────────────────────────────────────────────────
    # ── AVANZAR
    # ── Leer el siguiente simbolo de la entrada
    #  Se incrementa el indice al buffer y se
    # lee el simbolo actual
    # ─────────────────────────────────────────────────
    def advance(self):

        # -- Apuntar al siguiente caracter
        self.index += 1

        # -- Leer simbolo actual
        try:
            self.token = self._buffer[self.index]

        except IndexError:
            # -- Hemos llegado al final
            # -- Devolver la cadena vacia
            self.token = ''

        # -- En modo debug se imprime el token actual
        if self._debug:
            print(f"Token: {self.str_token()}")
```

El modo debug se establece en el constructor, que por defecto está a False, para ser compatible con los ejemplos anteriores:

```python
   # -------------------------------------------------
    # -- Crear un buffer de entrada, inicializado con
    # -- la cadena indicada
    # -------------------------------------------------
    def __init__(self, buffer='', debug=False):

        # -- Propiedad: Buffer de entrada
        self._buffer = buffer

        # -- Propiedad: Indice al buffer de entrada
        self.index = -1

        # -- Propiedad: Simbolo actual
        self.token = ''

        # -- Propiedad debug
        self._debug = debug
```

En este ejemplo se parsean las cadenas "", "o", "oo" y "a". Sólo las dos de enmedio son válidas, porque lo que se chequea es que el primer símbolo sea siempre "o". Si es otro diferente se produce un error:

* **Fichero**: Ej008-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input


# ────────────────────────────────────────────────────────
# -- CONSUMIR un simbolo de la entrada
# -- Se espera que en la entrada haya un simbolo determinado
# -- Si lo hay se consume: es decir, se da por valido y se
# -- lee el siguiente
# -- Si NO lo hay, se imprime un mensaje de error
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# --   expected: Simbolo a consumir
# ────────────────────────────────────────────────────────
def consume(input: Input, expected: str):
    if input.token == expected:
        input.advance()
    else:
        print(f'  ❌ERROR: Token esperado: {expected}')


# ────────────────────────────────────────────────────────
# -- Funcion para parseo basico
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def parse(input: Input):
    print("\n🟢 ANALISIS:")

    # -- Leer token actual
    input.advance()

    # -- Comprobar que se recibe un simbolo especifico
    consume(input, "o")
    print()


# ──────────────
# ── MAIN
# ──────────────
# -- Crear las entradas a probar
input0 = Input("", debug=True)
input1 = Input("o", debug=True)
input2 = Input("oo", debug=True)
input3 = Input("ao", debug=True)

parse(input0)
parse(input1)
parse(input2)
parse(input3)

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej008-unary.py

🟢 ANALISIS:
Token: <empty>
  ❌ERROR: Token esperado: o


🟢 ANALISIS:
Token: o
Token: <empty>


🟢 ANALISIS:
Token: o
Token: o


🟢 ANALISIS:
Token: a
  ❌ERROR: Token esperado: o


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Consumo de un simbolo (II)

Vamos a mejorar el programa anterior. La función `consume()` nos la llevamos a la clase `Input`. Y además en vez de imprimir el mensaje de error lo que generamos es una **EXCEPCION** que indique error. Se genera la cadena con el mensaje de error, pero no se imprime

```python
    # ────────────────────────────────────────────────────────
    # -- CONSUMIR un simbolo de la entrada
    # -- Se espera que en la entrada haya un simbolo determinado
    # -- Si lo hay se consume: es decir, se da por valido y se
    # -- lee el siguiente
    # -- Si NO lo hay, se genera una EXCEPCION de error
    # --
    # -- ENTRADA:
    # --   expected: Simbolo a consumir
    # ────────────────────────────────────────────────────────
    def consume(self, expected: str):
        if self.token == expected:
            self.advance()
        else:
            raise RuntimeError(f'  ❌ERROR: Token esperado: {expected}')

```

En el programa principal el parseo se refactoriza en las funciones `S()` y `parse()`. La función `S()` se encarga de parsear el símbolo auxiliar de la gramática. Es decir, es la función que realiza el parseo completo. Si hubiese algún error, se genera un excepción. Pero esta función no gestiona los errores

La función `parse()` es el comienzo del parseo. Se inicializa la entrada con la cadena a parsear, y se imprimen los mensajes de error si se reciben excepciones

* **Fichero**: Ej009-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo auxiliar inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S(input: Input):

    # -- Comprobar que se recibe un simbolo especifico
    input.consume("o")


# ────────────────────────────────────────────────────────
# -- Funcion basica de parse
# -- Se inicia el parse del simbolo auxiliar inicial de
# -- la gramatica y se gestionan los errores
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def parse(input_str: str):

    # -- Crear buffer de entrada
    input = Input(input_str, debug=True)

    print("\n🟢 ANALISIS:")

    # -- Leer token actual
    input.advance()

    # -- Analisis del simbolo inicial de la gramatica!
    try:
        S(input)

    except RuntimeError as emsg:
        # -- Ha ocurrido algun error
        print(emsg)

    print()


# ──────────────
# ── MAIN
# ──────────────
parse("")
parse("o")
parse("oo")
parse("ao")

print()
```

El resultado es el mismo que el programa de antes, pero ahora el main es más sencillo: Realiza el parseo de las 4 cadenas pasadas

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej009-unary.py

🟢 ANALISIS:
Token: <empty>
  ❌ERROR: Token esperado: o


🟢 ANALISIS:
Token: o
Token: <empty>


🟢 ANALISIS:
Token: o
Token: o


🟢 ANALISIS:
Token: a
  ❌ERROR: Token esperado: o


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Entrada global

Vamos a refactorizar el código para que no sea necesario incluir el parámetro `input` en las funciones de parse. En este ejemplo sólo se tiene la función `S()`, pero luego habrá muchas más. Tantas como caracteres no terminales haya en la gramática. En el libro se usan variables globales precisamente para esto. PERO en nuestro código no hay que usar la palabra `global`. Se define al principio el objeto `input` y se utiliza desde las funciones del programa que lo necesiten, sin pasarse como parámetro

Para ello se ha añadido el métido `reset()` a la clase `Input`, que inicializa todas las propiedades a sus valores iniciales o a los dados por el usuario. Esto permite llevar al buffer de entrada a su estado inicial, con nuevos símbolos a la espera

```python
# ─────────────────────────────────────────────────
# ── CLASE INPUT
# La usamos para gestionar todo lo relacionado con
# la entrada de los simbolos
# ─────────────────────────────────────────────────
class Input:

    # -------------------------------------------------
    # -- Crear un buffer de entrada, inicializado con
    # -- la cadena indicada
    # -------------------------------------------------
    def __init__(self, buffer='', debug=False):

        # -- Inicializar las propiedades
        self.reset(buffer, debug)

    # ------------------------------------------------------------
    # -- Inicializar las propiedades a sus valores iniciales
    # -- o los datos por el usuario
    # ------------------------------------------------------------
    def reset(self, buffer='', debug=False):
        # -- Inicializar todas las propiedades a sus valores iniciales
        # -- o dados por el usuario

        # -- Propiedad: Buffer de entrada
        self._buffer = buffer

        # -- Propiedad: Indice al buffer de entrada
        self.index = -1

        # -- Propiedad: Simbolo actual
        self.token = ''

        # -- Propiedad debug
        self._debug = debug
``` 

Así queda el programa principal:

* **Fichero**: Ej010-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo auxiliar inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S():

    # -- Comprobar que se recibe un simbolo especifico
    input.consume("o")


# ────────────────────────────────────────────────────────
# -- Funcion basica de parse
# -- Se inicia el parse del simbolo auxiliar inicial de
# -- la gramatica y se gestionan los errores
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def parse(input_str: str):

    # -- Inicializar la entrada con un nuevo valor
    input.reset(input_str, debug=True)

    print("\n🟢 ANALISIS:")

    # -- Leer token actual
    input.advance()

    # -- Analisis del simbolo inicial de la gramatica!
    try:
        S()

    except RuntimeError as emsg:
        # -- Ha ocurrido algun error
        print(emsg)

    print()


# ──────────────
# ── MAIN
# ──────────────
parse("")
parse("o")
parse("oo")
parse("ao")

print()
```

El resultado sigue siendo el mismo:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej010-unary.py

🟢 ANALISIS:
Token: <empty>
  ❌ERROR: Token esperado: o


🟢 ANALISIS:
Token: o
Token: <empty>


🟢 ANALISIS:
Token: o
Token: o


🟢 ANALISIS:
Token: a
  ❌ERROR: Token esperado: o


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Gestión de errores

En esta versión se mejoran los errores. Hasta ahora el único mensaje de error es el producido por `consume()` si no coincide el carácter esperado con el actual. Pero hay otro error que hay que comprobar siempre. Por definición el símbolo inicial (que es no terminal) S debe ser toda la entrada. Si se parsea la cadena y S tiene éxito, hay que verificar que tras S NO HAY MAS CARACTERES. De lo contrario el parseo NO es válido. Sí, se ha encontrado S, pero por definición tras S no puede haber nada. Si se necesita que haya algo al final, hay que incluirlo en la propia gramática, y por tanto S será otro nuevo símbolo no terminal que incluya lo nuevo

Para gestionar ese error (que está siempre), se ha refactorizado el código. La función `parse_start()` es la que comienza el parse, sin gestionar errores. Simplemente llama a `advance()` para leer el primer token (y así la entrada queda inicializada) y luego procede a llamar a `S()` para parsear el símbolo inicial. Si hay algún error durante el parseo de S(), se genera una excepción. Si S() termina, es que el parseo es correcto. Por ello hay que comprobar que la entrada está vacia, y que NO hay caracteres basura. De lo contrario se emite la excdpción de error correspondinete

La función `parse()` es la que gestiona los errores. Inicializa la entrada con la cadena a parsear y comienza el parseo llamando a `parse_start()`. Esta funcion genera los mensajes de arranque y fin del parseo, y muestra los mensajes de errores que se producen en otras funciones del parseo

* **Fichero**: Ej011-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → o
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S():

    # -- Comprobar que se recibe un simbolo especifico
    input.consume("o")


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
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
parse("o")
parse("oo")
parse("ao")

print()
```

Esta es la nueva salida:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej011-unary.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oo
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Con esto se completa el parseo de la gramática más sencilla posible: la del número unario de una marca

S → o

## Numero unario de 2 marcas

Ahora queremos parsea el número unario de dos marcas: `oo`. Esta es la gramática:

S → oo

Lo único que hay que cambiar es la función S, que ahora debe consumir dos caracteres `o`, llamando dos veces a la funcion `consume()`

* **Fichero**: Ej012-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → oo
# ── Representa a el numero unario de 2 marcas
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S():

    # -- Comprobar que se recibe la primera marca
    input.consume("o")

    # -- Comprobar que se la segunda marca
    input.consume("o")


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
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
parse("o")
parse("oo")
parse("ooo")
parse("ao")
parse("oa")

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej012-unary.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: o
Token: o
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: oo
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooo
Token: o
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: oa
Token: o
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Funciona perfectamente. Sólo parsea correctamente en el caso de la cadena "oo". En el resto de casos da un error, como debe ser. ¡Sólo detecta el unario 2!!

Vemos que para detectar números unarios aislados no hay problema. Sólo hay que añadir más funciones `consume()`. Con esto ya sabríamos cómo parsear números unarios de cualquier longitud

## Consumir una cadena

Para los casos en los que hay muchos caracteres terminales, basta con llamar a `consume()` una vez por cada carácter. Para hacerlo más sencillo, voy a crear la función `consume_str()` que consume la cadena completa. Simplemente es un bucle que consume los caracteres de la cadena uno a uno, y así no hay que llamar tantas veces a `consume()`

Esta es la nueva función añadida a la clase `Input`:

```python
    # ────────────────────────────────────────────────────────
    # -- Consumir una cadena de caracteres
    # -- Se llama a CONSUMIR tantas veces como caracteres hay
    # -- en la cadena
    # ────────────────────────────────────────────────────────
    def consume_str(self, expected_str: str):

        # -- Recorrer la cadena completa
        # -- consumiendo los caracteres uno a uno
        for expected in expected_str:
            self.consume(expected)
```

Del resto del programa para detectar "oo" (unario de 2 marcas) sólo hay que cambiar la función `S()`:

* **Fichero**: Ej013-unary

```python
[...]
# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S():

    # -- Comprobar que se reciben los terminales de las marcas
    input.consume_str("oo")

[...]
```
El resultado es el mismo que antes:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej013-unary.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: o
Token: o
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: oo
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooo
Token: o
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: oa
Token: o
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$
```

Con esto ya podemos implementar cualquier gramática que tenga cualquier número finito de símbolos terminales, aunque no sean iguales:


S → abcddaa

Para implementarlo bastaría con llamar a `consume_str("abcdaa")` desde `S()`. Y ya. El resto del código sería igual

* **Fichero**: Ej014-unary.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → abcddaa
# ──────────────────────────────────────────

# -- Acceso a las funciones del modulo de apoyo
from log import Input

# -- Objeto global: Entrada. Inicialmente está
# -- asociado a la cadena nula
input = Input()


# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
# ────────────────────────────────────────────────────────
def S():

    # -- Comprobar que se reciben los terminales de las marcas
    input.consume_str("abcddaa")


# ────────────────────────────────────────────────────────
# -- Comenzar el parseado
# -- Se procede a parsear el simbolo inicial S de la gramática
# -- No se gestionan aqui los errores
# -- En caso de error genera la EXCEPCION RUNTIMEERROR
# --
# -- ENTRADA:
# --   input: Buffer de entrada a analizar(clase Input)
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
parse("abcddaa")
parse("abcdda")
parse("abcd")
parse("aaaa")
parse("abcddaaa")

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej014-unary.py

🟡 ANALISIS: abcddaa
Token: a
Token: b
Token: c
Token: d
Token: d
Token: a
Token: a
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: abcdda
Token: a
Token: b
Token: c
Token: d
Token: d
Token: a
Token: <empty>
⭕ERROR: Token esperado: a
💔 Fail!


🟡 ANALISIS: abcd
Token: a
Token: b
Token: c
Token: d
Token: <empty>
⭕ERROR: Token esperado: d
💔 Fail!


🟡 ANALISIS: aaaa
Token: a
Token: a
⭕ERROR: Token esperado: b
💔 Fail!


🟡 ANALISIS: abcddaaa
Token: a
Token: b
Token: c
Token: d
Token: d
Token: a
Token: a
Token: a
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: a
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Lenguaje con el unario 1 optativo

El lenguaje que queremos reconocer ahora es este: L={λ, o}. Es decir, que se trata del 1 unario opcional: puede estar. Pero también puede NO estar. Ambas posibilidades son válidas

La gramática se expresa ahora así:

* S → o
* S → λ

Ahora hay dos alternativas para producir S. Bien puede producir el 1 unario (o) o bien puede producir la cadena nula. Cuando se empieza a analizar S, el token es el primer carácter, que puede ser 'o' o el nulo. Por ello, para implementar la función `S()` tenemos que determinar cuál de las dos cadenas se ha producido. Lo hacemo comprobando el token actual con un if:

* **Fichero**: Ej015-unary

```python
[...]
# ────────────────────────────────────────────────────────
# -- Funcion para parseo del simbolo no terminal inicial
# -- de la gramatica
# ────────────────────────────────────────────────────────
def S():

    # -- Ahora S puede generar dos cadenas, bien `o` o bien la nula
    # -- Por tanto hay que decidir cual es la cadena producida
    # -- segun el valor del token actual
    # -- CASO 1:
    if input.token == 'o':
        # -- Consumir este token
        input.consume('o')

    # -- Caso 2: token nulo
    elif input.token == '':
        pass  # -- no se hace nada

    # -- Resto de casos: Error
    else:
        raise RuntimeError("⭕ ERROR: Token esperados: o | <empty>")
[...]
```

En el programa principal comprobamos las siguientes cadenas:

```python
[...]
# ──────────────
# ── MAIN
# ──────────────
parse("")
parse("o")
parse("oo")
parse("oa")
parse("ao")

print()

```

La primera que comprobamos es la cadena nula. En todos los ejemplos anteriores daba error, porque tenía que haber al menos una marca unaria. Sin embargo en este ejemplo sí está permitida

Este es el resultado de las pruebas:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej015-unary.py

🟡 ANALISIS: 
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oo
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: oa
Token: o
Token: a
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: a
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ ERROR: Token esperados: o | <empty>
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

Efectivamente, las dos primeras cadenas se parsean exitosamente: "" y "o". Las otras dan error, porque no pertenecen al lenguaje especificado. O bien deben ser nulas o bien tener sólo una marca unaria

## Lenguaje con los unarios 1 y 2

En este ejemplo reconocemos como válidas las cadenas que pertenecen a este lenguaje L={o, oo}. Es decir, que la cadena comprobar tiene que ser o bien un 1 unario (o) o bien un 2 unario (oo). No se permite la cadena vacía

La gramática de este lenguaje la podemos definir así:

* S → o
* S → oo

Esta grámatica la podemos transformar en otra. Vemos que ambas tienen un `o` en la izquierda, por lo que los elementos de este lenguaje SIEMPRE comienzan por 'o'. Podemos sacar una especie de "factor común" y crear esta otra gramática:

* S → oA
* A → o
* A → λ

Esta gramática nos dice explícitamente que todos los elementos de este lenguaje comienzan por 'o' y luego van seguidos del símbolo no terminal A, que puede bien ser `o` o bien la cadena nula

* **Fichero**: Ej016-unary.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → oA
# ──  A → o
# ──  A → λ
# Lenguaje a detectar: L = {o, oo}
# Se detecta si la cadena es bien un 1 en unario
# o bien un 2 en unario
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

    # -- Consumir caracter terminal
    input.consume('o')

    # -- Procesar simbolo no terminal
    A()


# ──────────────────────────────
# -- Parseo de las cadenas A
# ──────────────────────────────
def A():

    # -- Tenemos dos opciones, que se determinan
    # -- segun el valor del token actual
    # -- CASO 1
    if input.token == 'o':
        # -- consumir este token
        input.consume('o')

    # -- CASO 2: cadena nula
    elif input.token == '':
        pass  # -- No se hace nada

    # -- Resto de casos: Error
    else:
        raise RuntimeError("⭕ ERROR: Token esperados: o | <empty>")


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
parse("o")
parse("oo")
parse("ooo")
parse("ao")

print()
```

Este es el resultado. Ahora la cadena nula "" produce un error. Sólo se detectan correctamente "o" y "oo". El resto fallan, como debe ser

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej016-unary.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oo
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooo
Token: o
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ERROR: Token esperado: o
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Unarios 1 y 2 opcionales

El lenguaje a procesar ahora es L = {λ, o, oo}. Las cadenas válidas son la nula, el unario 1 y el unario 2. Es decir, es lo mismo que antes, pero ahora los numeros unarios 1 y 2 son opciones. No tiene porqué haber uno de ellos

Esta es la gramática:

* S → λ
* S → o
* S → oo

La convertimos a esta otra:

* S → λ
* S → oA
* A → o
* A → λ

Sólo hay que modificar la función `S()`, añadiendo los dos casos y generando un error si no se detecta ninguno de ellos

* **Fichero**: Ej017-unary.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → λ
# ──  S → oA
# ──  A → o
# ──  A → λ
# Lenguaje a detectar: L = {λ, o, oo}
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

    # -- Comprobar los casos, segun el token actual
    # -- CASO 1: Cadena nula
    if input.token == '':
        pass

    # -- CASO 2: marca unaria
    elif input.token == 'o':

        # -- Consumir caracter terminal
        input.consume('o')

        # -- Procesar simbolo no terminal
        A()

    # -- Resto de casos: Error
    else:
        raise RuntimeError("⭕ ERROR: Token esperados: o | <empty>")


# ──────────────────────────────
# -- Parseo de las cadenas A
# ──────────────────────────────
def A():

    # -- Tenemos dos opciones, que se determinan
    # -- segun el valor del token actual
    # -- CASO 1
    if input.token == 'o':
        # -- consumir este token
        input.consume('o')

    # -- CASO 2: cadena nula
    elif input.token == '':
        pass  # -- No se hace nada

    # -- Resto de casos: Error
    else:
        raise RuntimeError("⭕ ERROR: Token esperados: o | <empty>")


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
parse("o")
parse("oo")
parse("ooo")
parse("ao")

print()
```

Este es el resultado. Ahora si que detecta la cadena nula como buena:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej017-unary.py

🟡 ANALISIS: 
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oo
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooo
Token: o
Token: o
Token: o
⭕ ERROR: Token esperado: <empty>
☑️  Completado, PERO hay caracteres basura
🗑️  Basura: o
💔 Fail!


🟡 ANALISIS: ao
Token: a
⭕ ERROR: Token esperados: o | <empty>
💔 Fail!


obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

## Parseador de números unarios

Vamos a parsear ahora números unarios, de cualquier longitud. Es obligatorio que haya al menos un número unario... si se recibe la cadena nula entonces falla

El conjunto que se quiere reconocer es: L = {o, oo, ooo, oooo, ...}, que es el de TODOS los números unarios, salvo el nulo: λ

Este conjunto se puede escribir de esta manera: L = { $o^i | i>0$  }

También se puede poner como una expresión regular:  L = $oo^* = o^+$  

La gramática la definimos así:

1. S → o
2. S → oS

La regla 1 dice que "o es un número unario"
La regla 2 dice que si S es un número unario, entonces oS es también un número unario. Este número se ha formado añadiendo una marca o delante del número unario

Vamos a generar los primeros 3 números unarios usando estas reglas:

* Generación del unario 1: S $\xRightarrow{\text{1}}$ o
* Generación del unario 2: S $\xRightarrow{\text{2}}$ oS $\xRightarrow{\text{1}}$ oo 
* Generación del unario 3: S $\xRightarrow{\text{2}}$ oS $\xRightarrow{\text{2}}$ ooS $\xRightarrow{\text{1}}$ ooo  

Para implementar el parser hay que modificar la gramática porque esta tiene el mismo símbolo terminal `o` para ambas reglas. Por ello sacamos "factor común" y obtenemos estas nuevas:

1. S → oA
2. A → λ
3. A → oA

Ahora, la función `S()` se implementa directamente, como hemos hecho en los ejemplos: Se consume `o` y se llama a `A()`. La función `A()` tiene dos casos que los distinguimos ahora bien, según el valor del token. Si es `o` se usa la implementación oA y si es nulo no se hace nada. En cualquier otro caso se devuelve error

* **Fichero**: Ej018-unary

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────
# ── Analisis sintáctico de un lenguaje
# ── Gramatica:
# ──  S → oA
# ──  A → λ
# ──  A → oA
# Lenguaje a detectar: L = {o, oo, ooo, oooo, ...}
# (Todos los unarios menos el nulo)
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

    # -- Consumir caracter terminal
    input.consume('o')

    # -- Llamar a la funcion no terminal A
    A()


# ──────────────────────────────
# -- Parseo de las cadenas A
# ──────────────────────────────
def A():

    # -- Tenemos dos opciones, que se determinan
    # -- segun el valor del token actual
    # -- CASO 1
    if input.token == 'o':
        # -- consumir este token
        input.consume('o')

        # -- Llamar a la funcion no terminal A
        A()

    # -- CASO 2: cadena nula
    elif input.token == '':
        pass  # -- No se hace nada

    # -- Resto de casos: Error
    else:
        raise RuntimeError("⭕ ERROR: Token esperados: o | <empty>")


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
parse("o")
parse("oo")
parse("ooo")
parse("oooo")
parse("ooaaa")
parse("aooooo")

print()
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ /usr/bin/python /home/obijuan/Develop/Learn-PyCompilerExercices/wiki/LOG/Examples/Ej018-unary.py

🟡 ANALISIS: 
Token: <empty>
⭕ERROR: Token esperado: o
💔 Fail!


🟡 ANALISIS: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oo
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooo
Token: o
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: oooo
Token: o
Token: o
Token: o
Token: o
Token: <empty>
✅ Exito! 🎉🎉🎉


🟡 ANALISIS: ooaaa
Token: o
Token: o
Token: a
⭕ ERROR: Token esperados: o | <empty>
💔 Fail!


🟡 ANALISIS: aooooo
Token: a
⭕ERROR: Token esperado: o
💔 Fail!

obijuan@JANEL:~/Develop/Learn-PyCompilerExercices$ 
```

# TODO 🚧

* Parseador de unarios, incluyendo la cadena nula
* Pasar a un alfabeto binario:  Σ = {0, 1}, y empezar a reconocer números de distintas longitudes
* Unario con paréntesis: L = {o, (o), ((o)), (((o)))...}
* Suma de binarios: L = {0+0, 0+1, 1+0, 1+1}
