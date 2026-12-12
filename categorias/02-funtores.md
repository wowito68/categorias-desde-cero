---
title: "02 · Funtores"
layout: default
nav_order: 2
permalink: /categorias/funtores/
parent: "01 · Categorías y composición"
---
# 02 · Funtores: mapas que respetan la composición

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clase 01 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir un funtor entre dos categorías y enunciar sus dos leyes.
- Reconocer los funtores más usados en programación: la lista y el valor opcional.
- Comprobar con código si una supuesta operación `map` es de verdad un funtor.
- Ver que un funtor entre órdenes es lo mismo que una función monótona.
- Explicar por qué los funtores permiten trasladar razonamientos de una categoría a otra.

## 1. Intuición: traducir sin romper la estructura

Una categoría es una red de flechas que se componen. Si quieres comparar dos categorías, necesitas una traducción que lleve objetos a objetos y flechas a flechas, y que no rompa la forma en que las flechas se encadenan. Esa traducción es un **funtor**.

En programación los usas todo el tiempo. Si tienes una función que convierte un entero en texto, la operación `map` la convierte en una función que transforma una lista de enteros en una lista de textos. La lista "levanta" la función a otro nivel sin cambiar lo que hace con cada elemento.

## 2. La definición

Un funtor F de una categoría C a una categoría D asigna:

- a cada objeto A de C, un objeto F(A) de D;
- a cada flecha f: A → B de C, una flecha F(f): F(A) → F(B) de D.

Y cumple dos leyes. Respeta las identidades:

$$
F(\mathrm{id}_A) = \mathrm{id}_{F(A)} ,
$$

y respeta la composición:

$$
F(g \circ f) = F(g) \circ F(f) .
$$

La segunda ley es la importante: da igual componer primero y traducir después, o traducir cada pieza y componer las traducciones.

## 3. Dos funtores de la programación

**La lista.** A cada tipo A le asigna el tipo "lista de A". A cada función f le asigna la función que aplica f a cada elemento. Aplicar la identidad a cada elemento deja la lista igual, y aplicar f y luego g a cada elemento es lo mismo que aplicar g ∘ f a cada elemento.

**El valor opcional.** A cada tipo A le asigna "A o nada", que en Python se representa con `None` cuando falta el valor. A cada función f le asigna la función que aplica f si hay valor y devuelve `None` si no lo hay. En Haskell se llama `Maybe`; en Rust, `Option`; en Java, `Optional`.

Los dos funtores van de la categoría de tipos y funciones a ella misma. Un funtor de una categoría en sí misma se llama **endofuntor**, y casi todos los funtores de la programación lo son.

## 4. Funtores entre órdenes

Si C y D son órdenes vistos como categorías, entre dos objetos hay como mucho una flecha. Un funtor F tiene que llevar cada flecha a ≤ b a una flecha F(a) ≤ F(b). Así que un funtor entre órdenes es exactamente una **función monótona**: una que conserva el orden. Las leyes se cumplen solas, porque entre dos objetos solo hay una flecha posible.

Ejemplo a mano con los divisores de 12 y la relación "divide a". La función que multiplica por 2 es un funtor hacia los números naturales con la divisibilidad: si a divide a b, 2a divide a 2b. La función que suma 1 no lo es: 1 divide a 2, pero 2 no divide a 3.

## 5. Ejemplo a mano: la ley de composición en listas

Toma f(n) = n + 1, g(n) = 3n y la lista [1, 2].

- Componer primero: g ∘ f lleva 1 a 6 y 2 a 9, así que el `map` de g ∘ f da [6, 9].
- Traducir primero: el `map` de f da [2, 3] y el `map` de g sobre eso da [6, 9].

Coinciden, como exige la ley. Ahora imagina un `map` defectuoso que, además de aplicar la función, descarta el último elemento. Sobre [1, 2] daría [6] en un caso y [] en el otro, porque al traducir por separado se descartan dos elementos en lugar de uno. No es un funtor.

## 6. Ejemplo en Python sin dependencias

```python
from itertools import product

def componer(g, f):
    return lambda x: g(f(x))

identidad = lambda x: x
f = lambda n: n + 1
g = lambda n: 3 * n

# El funtor lista: en los objetos, A se vuelve "lista de A"; en las flechas, f se vuelve fmap_lista(f).
def fmap_lista(f):
    return lambda xs: [f(x) for x in xs]

# El funtor opcional: un valor puede faltar (None). fmap aplica f solo si el valor está.
def fmap_opcional(f):
    return lambda x: None if x is None else f(x)

def cumple_leyes(fmap, muestras):
    ley_identidad = all(fmap(identidad)(m) == m for m in muestras)
    ley_composicion = all(fmap(componer(g, f))(m) == componer(fmap(g), fmap(f))(m) for m in muestras)
    return ley_identidad, ley_composicion

listas = [[], [1], [1, 2, 3], [5, -2]]
print("lista:", cumple_leyes(fmap_lista, listas))
print("opcional:", cumple_leyes(fmap_opcional, [None, 0, 7]))

# Un impostor: aplica f y además descarta el último elemento.
def fmap_impostor(f):
    return lambda xs: [f(x) for x in xs][:-1]

print("impostor:", cumple_leyes(fmap_impostor, listas))

# Un funtor entre órdenes es una función monótona: si a divide a b, F(a) divide a F(b).
divisores = [1, 2, 3, 4, 6, 12]
def es_monotona(F):
    return all(F(b) % F(a) == 0 for a, b in product(divisores, repeat=2) if b % a == 0)

print("n -> 2n monótona:", es_monotona(lambda n: 2 * n))
print("n -> n + 1 monótona:", es_monotona(lambda n: n + 1))

# Salida:
# lista: (True, True)
# opcional: (True, True)
# impostor: (False, False)
# n -> 2n monótona: True
# n -> n + 1 monótona: False
```

El impostor falla también la ley de identidad: el `map` de la identidad debería dejar la lista igual, y en cambio le quita un elemento.

## 7. Por qué importa

Las leyes de funtor son lo que permite optimizar sin cambiar el significado. Un compilador o una biblioteca de datos puede fusionar dos recorridos `map(g, map(f, xs))` en uno solo `map(g ∘ f, xs)` precisamente porque la segunda ley garantiza que el resultado es el mismo. Y fuera de la programación, los funtores son el modo de comparar mundos distintos: en topología, la homología es un funtor que lleva espacios a grupos y funciones continuas a homomorfismos, de modo que una pregunta difícil sobre espacios se traduce a una pregunta más fácil sobre álgebra.

## 8. Ejercicios

1. Comprueba a mano la ley de composición del funtor opcional con f(n) = n + 1, g(n) = 3n y el valor `None`. ¿Y con el valor 4?
2. Define un funtor "par" que a cada tipo A le asigne los pares (A, A) y a cada función f la función que la aplica a las dos componentes. Comprueba sus leyes.
3. ¿Es un funtor la operación que a cada f le asigna la función que aplica f a cada elemento y después ordena la lista? Prueba con la lista [2, 1].
4. Entre los divisores de 12, ¿es monótona la función que lleva cada número a su cuadrado? ¿Y la que lo lleva a 12 dividido entre el número?
5. Un monoide es una categoría de un objeto. ¿Qué es un funtor entre dos monoides vistos como categorías?
6. ¿Por qué la ley de identidad no se sigue de la de composición? Piensa en un funtor que mande todas las flechas a una misma flecha que no es la identidad.

## 9. Respuestas razonadas

1. Con `None`, los dos caminos devuelven `None`. Con 4, g ∘ f da 15, y aplicar f y luego g también da 15.
2. La identidad aplicada a las dos componentes deja el par igual, y aplicar f y luego g a cada componente es aplicar g ∘ f a cada componente. Es un funtor.
3. No. Ya falla la ley de identidad: aplicar la identidad a cada elemento y después ordenar convierte [2, 1] en [1, 2], y un funtor tendría que dejar la lista igual.
4. El cuadrado sí: si a divide a b, a² divide a b². La función 12/n invierte el orden: 1 divide a 2, pero 12 no divide a 6. Es un funtor hacia el orden al revés, lo que se llama un funtor **contravariante**.
5. Una función entre los dos monoides que respeta la operación y lleva el neutro al neutro: un **homomorfismo de monoides**. La longitud de una cadena es un ejemplo, de las cadenas con la concatenación a los naturales con la suma.
6. Si todas las flechas van a una flecha e que cumple e ∘ e = e pero no es la identidad, la composición se respeta y la identidad no. Por eso las dos leyes se piden por separado.

## 10. Conexión con la investigación

Los funtores aparecieron en el mismo artículo de 1945 de Eilenberg y Mac Lane que fundó la teoría, para formalizar la idea de que la homología se comporta bien con las funciones continuas. En programación funcional, la clase `Functor` de Haskell codifica exactamente esta definición, y sus leyes se usan para justificar optimizaciones del compilador. En aprendizaje automático, las redes que respetan simetrías, como las convolucionales, se estudian como funciones que conmutan con la acción de un grupo, y una acción de grupo es un funtor desde el grupo visto como categoría de un objeto.

## Recursos para profundizar

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Functors" muestra la lista y `Maybe` en Haskell y C++ (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — la sección 1.2 define funtores con ejemplos de álgebra y topología (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 1 trata las funciones monótonas entre órdenes (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa (inglés).
