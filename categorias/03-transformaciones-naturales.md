---
title: "03 · Transformaciones naturales"
layout: default
nav_order: 3
permalink: /categorias/transformaciones-naturales/
parent: "01 · Categorías y composición"
---
# 03 · Transformaciones naturales: mapas entre funtores

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** clases 01 y 02 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Definir una transformación natural entre dos funtores y dibujar su cuadrado de naturalidad.
- Reconocer funciones naturales de la programación: tomar el primer elemento, invertir una lista, aplanar.
- Distinguir una función que solo reordena la estructura de una que mira los valores.
- Comprobar la naturalidad con código y encontrar el contraejemplo cuando falla.
- Entender por qué la teoría de categorías se inventó para hablar de esta idea.

## 1. Intuición: hacer lo mismo para todos los tipos

Piensa en la función que invierte una lista. Funciona igual para una lista de enteros, de textos o de imágenes: nunca mira los elementos, solo cambia su posición. En cambio, una función que se queda con los números positivos solo tiene sentido para listas de números, y su resultado depende de los valores.

Las funciones del primer tipo tienen una propiedad notable: da igual si primero transformas los elementos y luego inviertes, o si primero inviertes y luego transformas. Esa propiedad se llama **naturalidad**, y es la idea por la que Eilenberg y Mac Lane inventaron la teoría de categorías.

## 2. La definición

Sean F y G dos funtores de una categoría C a una categoría D. Una **transformación natural** α de F a G da, para cada objeto A de C, una flecha de D llamada su componente en A:

$$
\alpha_A : F(A) \to G(A) ,
$$

de modo que, para toda flecha f: A → B de C, se cumple la **condición de naturalidad**:

$$
G(f) \circ \alpha_A = \alpha_B \circ F(f) .
$$

La condición se dibuja como un cuadrado con F(A) arriba a la izquierda, F(B) arriba a la derecha, G(A) abajo a la izquierda y G(B) abajo a la derecha. Los dos caminos de la esquina superior izquierda a la inferior derecha tienen que dar lo mismo: se dice que el cuadrado **conmuta**.

## 3. Ejemplos de la programación

**Primer elemento.** Va del funtor lista al funtor opcional: a una lista le asigna su primer elemento, o `None` si está vacía. Tiene una componente para cada tipo, y todas hacen lo mismo.

**Invertir.** Va del funtor lista a sí mismo.

**Aplanar.** Convierte una lista de listas en una lista, concatenando. Va del funtor "lista de listas" al funtor lista.

En los tres casos la función solo reorganiza la estructura. En lenguajes con tipos como Haskell, una función con un tipo genérico como "para todo a, de lista de a a opcional de a" es automáticamente natural: el sistema de tipos le impide mirar los valores. Este resultado se conoce como el teorema de la parametricidad, o "teoremas gratis".

## 4. Ejemplo a mano

Con la función "primero" y f(n) = n + 1 sobre la lista [2, −1, 5]:

- Primero transformar: la lista se vuelve [3, 0, 6] y su primer elemento es 3.
- Primero tomar: el primer elemento es 2 y al transformarlo da 3.

El cuadrado conmuta. Ahora con la función que se queda con los positivos y la lista [−4, 0]:

- Primero filtrar: no queda nada, y transformar una lista vacía da [].
- Primero transformar: la lista se vuelve [−3, 1] y al filtrar queda [1].

El cuadrado no conmuta, así que filtrar positivos no es una transformación natural. El motivo es el que esperábamos: el resultado depende de los valores.

## 5. Ejemplo en Python sin dependencias

```python
def fmap_lista(f):
    return lambda xs: [f(x) for x in xs]

def fmap_opcional(f):
    return lambda x: None if x is None else f(x)

# Componentes de posibles transformaciones naturales.
def primero(xs):            # lista -> opcional
    return xs[0] if xs else None

def invertir(xs):           # lista -> lista
    return xs[::-1]

def solo_positivos(xs):     # lista -> lista, mira los valores
    return [x for x in xs if x > 0]

def es_natural(alfa, fmap_origen, fmap_destino, funciones, muestras):
    """Cuadrado de naturalidad: fmap_destino(f)(alfa(xs)) == alfa(fmap_origen(f)(xs))."""
    for f in funciones:
        for xs in muestras:
            if fmap_destino(f)(alfa(xs)) != alfa(fmap_origen(f)(xs)):
                return False, f.__name__, xs
    return True, None, None

def sumar_uno(n): return n + 1
def negar(n): return -n
def a_texto(n): return str(n)

funciones = [sumar_uno, negar, a_texto]
muestras = [[], [3], [2, -1, 5], [-4, 0]]

print("primero:", es_natural(primero, fmap_lista, fmap_opcional, funciones, muestras))
print("invertir:", es_natural(invertir, fmap_lista, fmap_lista, funciones, muestras))
print("solo_positivos:", es_natural(solo_positivos, fmap_lista, fmap_lista, [sumar_uno, negar], muestras))

# Salida:
# primero: (True, None, None)
# invertir: (True, None, None)
# solo_positivos: (False, 'sumar_uno', [-4, 0])
```

El programa devuelve el primer contraejemplo que encuentra: la función con la que falla y la lista. Es exactamente el ejemplo a mano de la sección anterior.

## 6. Composición de transformaciones naturales

Si α va de F a G y β va de G a H, la composición tiene como componente en A la flecha compuesta de las dos componentes, primero α y después β. Es natural porque se pueden pegar los dos cuadrados uno debajo del otro. Así, los funtores de C a D y las transformaciones naturales entre ellos forman a su vez una categoría. Esta construcción, categorías cuyos objetos son funtores, es una de las razones por las que la teoría es tan poderosa: cada nivel de abstracción se estudia con las mismas herramientas.

## 7. Ejercicios

1. Comprueba a mano el cuadrado de naturalidad de "invertir" con f(n) = 2n y la lista [1, 2, 3].
2. ¿Es natural la función que devuelve el último elemento de una lista, o `None` si está vacía?
3. ¿Es natural la función que ordena una lista de números? Prueba con f(n) = −n.
4. ¿Es natural la función que duplica la lista, concatenándola consigo misma?
5. La función "longitud" va de listas a enteros. ¿Se puede ver como una transformación natural del funtor lista al funtor constante que manda todo tipo a los enteros y toda flecha a la identidad?
6. ¿Por qué la función "primero" no puede ir del funtor lista al funtor identidad, que manda cada tipo a sí mismo?

## 8. Respuestas razonadas

1. Duplicar y luego invertir da [6, 4, 2]; invertir y luego duplicar da [6, 4, 2]. Conmuta.
2. Sí: como "primero", solo elige una posición sin mirar el valor.
3. No. Con [1, 2]: ordenar y luego negar da [−1, −2]; negar y luego ordenar da [−2, −1].
4. Sí: transformar cada elemento y duplicar da lo mismo que duplicar y transformar cada elemento.
5. Sí. El cuadrado pide que la longitud de la lista transformada sea la longitud de la original, y transformar cada elemento no cambia la cantidad.
6. Porque la lista vacía no tiene primer elemento: no hay ningún valor del tipo A que devolver. Por eso el destino tiene que ser el funtor opcional, que admite la ausencia de valor.

## 9. Conexión con la investigación

El artículo fundacional de Eilenberg y Mac Lane se titula *General theory of natural equivalences* (1945): definieron categorías y funtores para poder definir con precisión las transformaciones naturales. El ejemplo que los motivó viene del álgebra lineal: un espacio vectorial de dimensión finita es isomorfo a su doble dual de una manera que no depende de elegir una base, mientras que el isomorfismo con su dual sí depende. En informática, el resultado de Philip Wadler conocido como *Theorems for free!* (1989) usa la parametricidad para deducir propiedades de una función solo a partir de su tipo.

## Recursos para profundizar

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Natural Transformations" usa los mismos ejemplos con listas y `Maybe` (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — la sección 1.3 trata transformaciones naturales y el ejemplo del doble dual (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa de *Seven Sketches* (inglés).
