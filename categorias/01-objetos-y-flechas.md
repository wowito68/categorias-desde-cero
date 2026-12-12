---
title: "01 · Objetos, flechas y composición"
layout: default
nav_order: 1
permalink: /categorias/objetos-y-flechas/
parent: "01 · Categorías y composición"
---
# 01 · Objetos, flechas y composición

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** conjuntos y funciones; saber escribir funciones en Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir una categoría con sus objetos, sus flechas, la composición y las identidades.
- Comprobar las dos leyes que debe cumplir toda categoría: asociatividad e identidad.
- Reconocer tres familias de ejemplos: funciones entre conjuntos o tipos, órdenes y monoides.
- Dibujar una categoría pequeña como un diagrama y contar sus flechas.
- Explicar por qué la teoría de categorías se interesa más por las flechas que por los objetos.

## 1. Intuición: lo importante es cómo se conectan las cosas

Cuando escribes un programa, rara vez te importa cómo está guardado un número en la memoria. Te importa qué puedes hacer con él: qué funciones lo reciben, qué devuelven y cómo se encadenan. Si una función convierte un texto en una lista de palabras y otra cuenta los elementos de una lista, puedes encadenarlas para contar las palabras de un texto. Ese encadenamiento es la **composición**.

La teoría de categorías toma esa idea en serio. En lugar de mirar dentro de los objetos, describe todo por las flechas que entran y salen de ellos y por cómo se componen. Esa mirada resulta tan general que la misma definición sirve para funciones, para órdenes, para tipos de un lenguaje de programación, para espacios topológicos y para procesos físicos.

## 2. La definición

Una **categoría** tiene cuatro ingredientes:

- **Objetos:** A, B, C, …
- **Flechas** (también llamadas morfismos): cada flecha tiene un objeto de origen y uno de destino, y se escribe f: A → B.
- **Composición:** si f: A → B y g: B → C, hay una flecha compuesta g ∘ f: A → C. Solo se compone cuando el destino de la primera coincide con el origen de la segunda.
- **Identidades:** cada objeto A tiene una flecha identidad de A en A.

Y dos leyes. La composición es **asociativa**: para f: A → B, g: B → C y h: C → D,

$$
h \circ (g \circ f) = (h \circ g) \circ f .
$$

Y las identidades son **neutras**: para toda f: A → B,

$$
f \circ \mathrm{id}_A = f = \mathrm{id}_B \circ f .
$$

Nada más. La definición no dice qué son los objetos ni qué son las flechas; solo exige que se compongan bien.

## 3. Tres familias de ejemplos

**Conjuntos y funciones.** Los objetos son conjuntos, las flechas son funciones y la composición es la de siempre: aplicar f y luego g. Esta categoría se llama **Set**. En programación tiene una prima muy cercana: los objetos son tipos (int, str, listas de enteros…) y las flechas son funciones puras entre ellos.

**Órdenes.** Toma un conjunto con un orden, por ejemplo los divisores de 12 con la relación "divide a". Pon una flecha de a a b cuando a divide a b, y ninguna en otro caso. La composición existe porque la divisibilidad es transitiva: si a divide a b y b divide a c, entonces a divide a c. Las identidades existen porque todo número se divide a sí mismo. Entre dos objetos hay como mucho una flecha, así que las dos leyes se cumplen solas.

**Monoides.** Un monoide es un conjunto con una operación asociativa y un elemento neutro, como las cadenas de texto con la concatenación y la cadena vacía. Un monoide es una categoría con **un solo objeto**: las flechas son los elementos del monoide, componer es operar y la identidad es el neutro.

Fíjate en lo distintos que son estos ejemplos. En el primero las flechas son funciones; en el segundo, una flecha es solo el hecho de que un número divide a otro; en el tercero, una flecha es una palabra. La definición los abarca a todos.

## 4. Ejemplo a mano: los divisores de 12

Los objetos son 1, 2, 3, 4, 6 y 12. Para contar las flechas, cuenta para cada número cuántos de los objetos lo dividen:

- 1 tiene un divisor en la lista; 2 tiene dos; 3 tiene dos; 4 tiene tres; 6 tiene cuatro; 12 tiene seis.
- En total hay 1 + 2 + 2 + 3 + 4 + 6 = 18 flechas, contando las seis identidades.

La composición de 2 → 4 con 4 → 12 es la flecha 2 → 12. No hay flecha de 4 a 6, porque 4 no divide a 6, así que 2 → 4 no se puede seguir hasta 6 pasando por 4. Al dibujar esta categoría basta con trazar las flechas que no son composición de otras: 1 → 2, 1 → 3, 2 → 4, 2 → 6, 3 → 6, 4 → 12 y 6 → 12. Las demás se obtienen componiendo.

## 5. Lo que no es una categoría

Si intentas usar la resta de números como composición, con un solo objeto, falla la asociatividad: (3 − 2) − 1 = 0, pero 3 − (2 − 1) = 2. Si intentas formar una categoría con los números y la relación "es estrictamente menor que", fallan las identidades, porque ningún número es menor que sí mismo. Comprobar las leyes no es un trámite: es lo que separa una estructura en la que se puede razonar por piezas de una en la que no.

## 6. Ejemplo en Python sin dependencias

El programa comprueba las leyes en las tres familias, sobre muestras finitas, y muestra que la resta no forma una categoría.

```python
from itertools import product

# 1. Funciones de Python: la composición es asociativa y la identidad no cambia nada.
def componer(g, f):
    """g ∘ f: primero f, después g."""
    return lambda x: g(f(x))

identidad = lambda x: x
f = lambda n: n + 1          # int -> int
g = lambda n: 2 * n          # int -> int
h = lambda n: str(n)         # int -> str

muestras = range(-5, 6)
asociativa = all(componer(h, componer(g, f))(x) == componer(componer(h, g), f)(x) for x in muestras)
neutra = all(componer(f, identidad)(x) == f(x) == componer(identidad, f)(x) for x in muestras)
print("funciones: asociativa", asociativa, "| identidad neutra", neutra)

# 2. Un orden como categoría: los divisores de 12, con una flecha a -> b cuando a divide a b.
objetos = [1, 2, 3, 4, 6, 12]
flechas = [(a, b) for a, b in product(objetos, repeat=2) if b % a == 0]

def compuesta(g, f):
    """Si f: a -> b y g: b -> c, la compuesta es la única flecha a -> c."""
    assert f[1] == g[0], "no se pueden componer"
    return (f[0], g[1])

cerrada = all(compuesta(g, f) in flechas for f in flechas for g in flechas if f[1] == g[0])
identidades = all((a, a) in flechas for a in objetos)
print("divisores de 12:", len(flechas), "flechas | composición cerrada", cerrada, "| identidades", identidades)

# 3. Un monoide como categoría con un solo objeto: las flechas son cadenas y componer es concatenar.
palabras = ["", "ab", "c", "aba"]
asoc = all((x + y) + z == x + (y + z) for x, y, z in product(palabras, repeat=3))
neutro = all("" + x == x == x + "" for x in palabras)
print("cadenas: asociativa", asoc, "| la cadena vacía es la identidad", neutro)

# 4. Algo que NO es una categoría: la resta como composición.
asoc_resta = all((x - y) - z == x - (y - z) for x, y, z in product(range(4), repeat=3))
print("resta asociativa:", asoc_resta)

# Salida:
# funciones: asociativa True | identidad neutra True
# divisores de 12: 18 flechas | composición cerrada True | identidades True
# cadenas: asociativa True | la cadena vacía es la identidad True
# resta asociativa: False
```

Una comprobación sobre muestras no es una demostración: para las funciones, la asociatividad vale siempre porque las dos expresiones calculan h(g(f(x))). El código sirve para ver las leyes funcionando y para descubrir rápido cuándo algo no las cumple.

## 7. Por qué importa para programar

Las dos leyes son exactamente lo que necesitas para refactorizar sin miedo. La asociatividad dice que puedes agrupar una cadena de transformaciones como quieras: extraer `g ∘ f` en una función auxiliar no cambia el resultado. La identidad dice que una etapa que no hace nada se puede quitar. Muchas bibliotecas, desde los *pipelines* de procesamiento de datos hasta las capas de una red neuronal, son cadenas de composición, y funcionan porque respetan estas leyes.

## 8. Ejercicios

1. Cuenta las flechas de la categoría que forman los divisores de 18 con la relación "divide a".
2. En la categoría de los divisores de 12, ¿cuántas flechas salen de 2? ¿Cuántas llegan a 6?
3. Los números naturales con la suma forman un monoide. ¿Cuál es la identidad de la categoría de un objeto que le corresponde? ¿Y si usas la multiplicación?
4. Una categoría tiene objetos A y B, una flecha f: A → B, una flecha g: B → A y las identidades, y nada más. ¿Qué tiene que valer g ∘ f? ¿Y f ∘ g?
5. ¿Forman una categoría los enteros con la relación "a ≤ b"? ¿Y con la relación "a y b tienen la misma paridad"?
6. En Python, la función `max` de dos argumentos es asociativa. ¿Qué le falta a los enteros con `max` para ser un monoide? ¿Cómo lo arreglarías?

## 9. Respuestas razonadas

1. Los divisores de 18 son 1, 2, 3, 6, 9 y 18, que tienen 1, 2, 2, 4, 3 y 6 divisores en la lista. Hay 18 flechas.
2. De 2 salen flechas a 2, 4, 6 y 12: cuatro. A 6 llegan flechas desde 1, 2, 3 y 6: cuatro.
3. Con la suma, la identidad es 0. Con la multiplicación, es 1.
4. g ∘ f va de A a A, y la única flecha de A a A es la identidad, así que g ∘ f es la identidad de A. Por lo mismo, f ∘ g es la identidad de B. Se dice que f y g son **isomorfismos** inversos.
5. Sí: ≤ es reflexiva y transitiva. La misma paridad también: es reflexiva y transitiva, así que da una categoría con una flecha entre dos números exactamente cuando tienen la misma paridad.
6. Le falta el neutro: ningún entero x cumple max(x, y) = y para todo y. Se arregla añadiendo un elemento menor que todos, como −∞; en Python, `float("-inf")` cumple ese papel.

## 10. Conexión con la investigación

La teoría de categorías nació en 1945, cuando Samuel Eilenberg y Saunders Mac Lane la definieron para hablar con precisión de las transformaciones naturales en topología algebraica. Hoy aparece en el diseño de lenguajes de programación como Haskell, en la semántica de la computación, en la física cuántica y en la llamada teoría de categorías aplicada, que estudia sistemas compuestos de partes: circuitos, bases de datos, redes químicas o modelos de aprendizaje automático.

## Recursos para profundizar

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — los primeros capítulos presentan la composición y las categorías desde la programación (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — introducción aplicada; el capítulo 1 trata los órdenes como categorías (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 1 define categorías con muchos ejemplos (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — la edición impresa de *Seven Sketches* (inglés).
