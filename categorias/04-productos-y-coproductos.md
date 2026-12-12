---
title: "04 · Productos y coproductos"
layout: default
nav_order: 4
permalink: /categorias/productos-y-coproductos/
parent: "01 · Categorías y composición"
---
# 04 · Productos y coproductos: la primera propiedad universal

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 a 03 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir el producto de dos objetos por su propiedad universal, sin mirar dentro de los objetos.
- Reconocer el producto en conjuntos (pares), en tipos (tuplas y registros) y en órdenes (el máximo común divisor).
- Definir el coproducto como el producto con las flechas al revés.
- Reconocer el coproducto en conjuntos (unión disjunta), en tipos (uniones etiquetadas) y en órdenes (el mínimo común múltiplo).
- Comprobar con código que la flecha que pide la propiedad universal existe y es única.

## 1. Intuición: definir algo por lo que permite hacer

¿Qué es un par de valores? Podrías decir que es una estructura con dos campos. La teoría de categorías propone otra respuesta: un par es aquello de lo que puedes sacar un primer valor y un segundo valor, y que puedes construir a partir de cualquier par de datos de manera única. Es una definición por el **uso**, no por la forma. Tiene una ventaja enorme: funciona en cualquier categoría, aunque sus objetos no tengan "campos".

## 2. El producto

Un **producto** de dos objetos A y B es un objeto, que se escribe A × B, junto con dos flechas llamadas proyecciones:

$$
\pi_1 : A \times B \to A, \qquad \pi_2 : A \times B \to B ,
$$

que cumple la **propiedad universal**: para cualquier objeto X y cualquier par de flechas f: X → A y g: X → B, existe **una única** flecha h: X → A × B tal que

$$
\pi_1 \circ h = f \quad \text{y} \quad \pi_2 \circ h = g .
$$

Esa flecha se escribe ⟨f, g⟩. En palabras: dar una flecha hacia A × B es lo mismo que dar una flecha hacia A y otra hacia B.

La propiedad universal tiene una consecuencia importante: si dos objetos son productos de A y B, son isomorfos de una única manera compatible con las proyecciones. Por eso se dice "el" producto, aunque no esté definido como un conjunto concreto.

## 3. Productos en tres categorías

**Conjuntos.** A × B es el conjunto de pares (a, b), las proyecciones toman la primera y la segunda componente, y ⟨f, g⟩ lleva x al par (f(x), g(x)). Es única porque un par queda determinado por sus dos componentes.

**Tipos.** En programación, el producto es la tupla o el registro con dos campos. La flecha ⟨f, g⟩ es la función que construye el registro llamando a dos funciones sobre el mismo dato.

**Órdenes.** Entre dos objetos hay como mucho una flecha, así que la propiedad universal dice: A × B está debajo de A y de B, y cualquier X que esté debajo de los dos está debajo de A × B. Es la **mayor cota inferior**. Con la relación "divide a", el producto de dos números es su máximo común divisor.

## 4. El coproducto

Si inviertes todas las flechas de la definición, obtienes el **coproducto** A + B, con dos inclusiones:

$$
\iota_1 : A \to A + B, \qquad \iota_2 : B \to A + B ,
$$

y la propiedad de que, para flechas u: A → X y v: B → X, hay una única k: A + B → X con

$$
k \circ \iota_1 = u \quad \text{y} \quad k \circ \iota_2 = v .
$$

En conjuntos, A + B es la **unión disjunta**: los elementos de A y los de B, cada uno con una etiqueta que dice de dónde vino, para que no se mezclen aunque A y B compartan elementos. La flecha k analiza la etiqueta y aplica u o v. En programación es la **unión etiquetada**: un valor que es "o un entero o un texto", como `Either` en Haskell, los `enum` con datos de Rust o una unión de tipos en Python con su análisis por casos. En un orden, el coproducto es la **menor cota superior**; con la divisibilidad, el mínimo común múltiplo.

## 5. Ejemplo a mano

Entre los divisores de 12, ¿cuál es el producto de 4 y 6? Las cotas inferiores, los números que dividen a los dos, son 1 y 2. De ellas, 2 es la que está por encima de todas, porque 1 divide a 2. El producto es 2 = mcd(4, 6). Las cotas superiores son los múltiplos comunes dentro de la lista: solo 12. El coproducto es 12 = mcm(4, 6).

En conjuntos, toma X = {0, 1}, A = {a, b} y B = {x, y, z}, con f(0) = a, f(1) = b y g constante igual a z. La única función hacia los pares que respeta las proyecciones manda 0 a (a, z) y 1 a (b, z). Hay 6² = 36 funciones de X en A × B, y solo una sirve.

## 6. Ejemplo en Python sin dependencias

```python
from itertools import product
from math import gcd

# 1. En un orden, el producto es la "mayor cota inferior". Con divisibilidad: el máximo común divisor.
divisores = [1, 2, 3, 4, 6, 12]
divide = lambda a, b: b % a == 0

def producto_en_orden(a, b):
    cotas = [c for c in divisores if divide(c, a) and divide(c, b)]
    mejores = [p for p in cotas if all(divide(c, p) for c in cotas)]
    return mejores

def coproducto_en_orden(a, b):
    cotas = [c for c in divisores if divide(a, c) and divide(b, c)]
    mejores = [s for s in cotas if all(divide(s, c) for c in cotas)]
    return mejores

print("producto de 4 y 6:", producto_en_orden(4, 6), "| mcd:", gcd(4, 6))
print("coproducto de 4 y 6:", coproducto_en_orden(4, 6), "| mcm:", 4 * 6 // gcd(4, 6))

# 2. En conjuntos, el producto son los pares y el coproducto es la unión disjunta con etiquetas.
X = [0, 1]
A = ["a", "b"]
B = ["x", "y", "z"]
AxB = list(product(A, B))
p1 = lambda par: par[0]
p2 = lambda par: par[1]

f = {0: "a", 1: "b"}           # f: X -> A
g = {0: "z", 1: "z"}           # g: X -> B

# Recorre todas las funciones h: X -> A x B y cuenta las que hacen conmutar los dos triángulos.
validas = []
for imagen in product(AxB, repeat=len(X)):
    h = dict(zip(X, imagen))
    if all(p1(h[x]) == f[x] and p2(h[x]) == g[x] for x in X):
        validas.append(h)
print("funciones X -> A x B que sirven:", len(validas), validas)

AmasB = [("izq", a) for a in A] + [("der", b) for b in B]
u = {"a": 0, "b": 1}           # u: A -> X
v = {"x": 1, "y": 0, "z": 0}   # v: B -> X
validas = []
for imagen in product(X, repeat=len(AmasB)):
    k = dict(zip(AmasB, imagen))
    if all(k[("izq", a)] == u[a] for a in A) and all(k[("der", b)] == v[b] for b in B):
        validas.append(k)
print("funciones A + B -> X que sirven:", len(validas))

# Salida:
# producto de 4 y 6: [2] | mcd: 2
# coproducto de 4 y 6: [12] | mcm: 12
# funciones X -> A x B que sirven: 1 [{0: ('a', 'z'), 1: ('b', 'z')}]
# funciones A + B -> X que sirven: 1
```

La búsqueda por fuerza bruta muestra las dos mitades de la propiedad universal: existe una flecha que sirve, y es la única.

## 7. Por qué importa para programar

Los productos y coproductos son las dos formas básicas de construir tipos: "esto y aquello" y "esto o aquello". Por eso los lenguajes modernos los llaman **tipos algebraicos**, y el módulo 03 de este curso explica de dónde sale ese nombre: el número de valores de A × B es el producto de los números de valores, y el de A + B es la suma. Los errores también se modelan como coproductos: una función que "devuelve un resultado o un error" tiene como tipo de salida un coproducto.

## 8. Ejercicios

1. Entre los divisores de 12, calcula el producto y el coproducto de 3 y 4. ¿Y de 2 y 4?
2. En conjuntos, ¿cuántos elementos tiene A × B si A tiene 2 y B tiene 3? ¿Y A + B?
3. Con X = {0, 1}, A = {a, b} y B = {x, y, z}, ¿cuántos pares de funciones (f, g) hay? ¿Cuántas funciones de X en A × B? Explica por qué los números coinciden.
4. En un orden, ¿qué es el producto de un objeto consigo mismo?
5. En Python, escribe la función ⟨f, g⟩ que recibe dos funciones y devuelve la que construye el par.
6. ¿Por qué la unión de conjuntos sin etiquetas no es el coproducto? Piensa en A = B = {1}.

## 9. Respuestas razonadas

1. Producto de 3 y 4: mcd = 1; coproducto: mcm = 12. Producto de 2 y 4: 2; coproducto: 4. Cuando un objeto está debajo del otro, el producto es el menor y el coproducto el mayor.
2. A × B tiene 6 elementos y A + B tiene 5.
3. Hay 2² = 4 funciones de X en A y 3² = 9 de X en B, así que 36 pares (f, g). Hay 6² = 36 funciones de X en A × B. Coinciden porque la propiedad universal establece una correspondencia uno a uno entre los pares (f, g) y las flechas hacia el producto.
4. El mismo objeto: la mayor cota inferior de a y a es a.
5. `def par(f, g): return lambda x: (f(x), g(x))`.
6. Con A = B = {1}, la unión es {1}, con un solo elemento. Si u y v mandan ese 1 a valores distintos de X, ninguna función desde {1} puede hacer las dos cosas a la vez. La unión disjunta tiene dos elementos, uno etiquetado como "de A" y otro como "de B", y ahí sí existe k.

## 10. Conexión con la investigación

Las propiedades universales son el corazón de la teoría de categorías: casi todas las construcciones importantes, desde los límites hasta las adjunciones, se definen así. El módulo 02 generaliza el producto a los **límites**, que incluyen las intersecciones, los núcleos y las uniones de tablas en bases de datos. En teoría de tipos, la correspondencia de Curry y Howard identifica el producto con la conjunción lógica "y" y el coproducto con la disyunción "o", una conexión que el módulo 09 desarrolla.

## Recursos para profundizar

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Products and Coproducts" muestra tuplas y `Either` (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 5 trata productos como caso de los límites (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 1 trata la mayor cota inferior y la menor cota superior en órdenes (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa (inglés).
