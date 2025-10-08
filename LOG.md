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

