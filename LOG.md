# LOG

Log sobre aprendizaje de Lenguajes, Intérpretes y compiladores, utilizando el libro de Anthony J. Dos Reis
En este log voy a describir experimentos míos

# 2005-Oct-08

Voy a comenzar por el parseo y análisis del lenguaje más simple posible: números en unario. El alfabeto, Σ, sólo contiene un único símbolo: la marca, que lo representaremos por `o`. Este es el alfabeto: Σ={ o }

El lenguaje generado por ese alfabeto contiene todos los números unarios, de cualquier longitud:

L(Σ)={λ, o, oo, ooo, oooo, ooooo, ...}, donde λ es la palabra nula, que forma parte de cualquier lenguaje

Definimos el lenguaje $L_1$ como el que está formado por el número unario de 1 dígito: $L_1$={o}

La gramática de esta lenguaje la posemos definir así:

S → o




