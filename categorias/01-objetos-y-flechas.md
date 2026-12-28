---
title: "01 · Objetos, flechas y composición"
layout: default
nav_order: 1
permalink: /categorias/objetos-y-flechas/
parent: "01 · Categorías y composición"
---
# 01 · Objetos, flechas y composición

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** conjuntos y funciones; saber escribir funciones en Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 presentan la definición de categoría con tres familias de ejemplos y comprueban sus leyes con código. Haz a mano el conteo de la sección 4 antes de correr el programa. La sección 8 es una lectura de Richard Dedekind, quien en 1888 definió con todo cuidado qué es una función y cómo se componen dos, y demostró que esa composición es asociativa, más de medio siglo antes de que existiera la palabra categoría. Las secciones 9 a 12 presentan cuatro ideas que se usan en todo el resto del curso: los diagramas que conmutan, los isomorfismos, la categoría opuesta y las categorías libres generadas por un grafo. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Definir una categoría con sus objetos, sus flechas, la composición y las identidades.
- Comprobar las dos leyes que debe cumplir toda categoría: asociatividad e identidad.
- Reconocer tres familias de ejemplos: funciones entre conjuntos o tipos, órdenes y monoides.
- Dibujar una categoría pequeña como un diagrama y contar sus flechas.
- Explicar por qué la teoría de categorías se interesa más por las flechas que por los objetos.
- Leer y comprobar un **diagrama conmutativo**.
- Definir un **isomorfismo** y demostrar que su inverso es único.
- Construir la **categoría opuesta** y explicar el principio de dualidad.
- Construir la **categoría libre** de un grafo, cuyas flechas son los caminos.
- Leer el texto de Dedekind sobre las funciones y su composición, y reconocer en él las leyes de una categoría.

## 1. Intuición: lo importante es cómo se conectan las cosas

Cuando escribes un programa, rara vez te importa cómo está guardado un número en la memoria. Te importa qué puedes hacer con él: qué funciones lo reciben, qué devuelven y cómo se encadenan. Si una función convierte un texto en una lista de palabras y otra cuenta los elementos de una lista, puedes encadenarlas para contar las palabras de un texto. Ese encadenamiento es la **composición**.

La teoría de categorías toma esa idea en serio. En lugar de mirar dentro de los objetos, describe todo por las flechas que entran y salen de ellos y por cómo se componen. Esa mirada resulta tan general que la misma definición sirve para funciones, para órdenes, para tipos de un lenguaje de programación, para espacios topológicos y para procesos físicos.

Una comparación ayuda. Para describir a una persona puedes hacer una lista de sus rasgos: su altura, su edad, su ocupación. O puedes describir sus relaciones: con quién trabaja, a quién le escribe, de quién aprende. La teoría de categorías elige siempre el segundo camino. Un objeto no se describe por lo que tiene adentro, sino por cómo se relaciona con los demás objetos. En el módulo 05 del curso, el lema de Yoneda convierte esta idea en un teorema: un objeto queda determinado, salvo isomorfismo, por las flechas que llegan a él.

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

Hay tres detalles que conviene notar desde el principio. El primero es el orden de la notación: g ∘ f se lee "g después de f", porque se aplica primero f. Es la misma convención que en g(f(x)), y la sección 8 muestra que Dedekind ya la usaba en 1888. El segundo es que cada flecha tiene un solo origen y un solo destino. Si una función de Python recibe un entero y devuelve un entero, pero la quieres ver como una función de enteros en números reales, para la teoría de categorías son dos flechas distintas, porque tienen destinos distintos. El tercero es que la colección de flechas de A en B se escribe Hom(A, B), y puede estar vacía, tener una sola flecha o tener muchas. En un orden, Hom(a, b) tiene como mucho una flecha; en un monoide, el único Hom tiene tantas flechas como elementos tiene el monoide.

## 3. Tres familias de ejemplos

**Conjuntos y funciones.** Los objetos son conjuntos, las flechas son funciones y la composición es la de siempre: aplicar f y luego g. Esta categoría se llama **Set**. En programación tiene una prima muy cercana: los objetos son tipos (int, str, listas de enteros…) y las flechas son funciones puras entre ellos.

**Órdenes.** Toma un conjunto con un orden, por ejemplo los divisores de 12 con la relación "divide a". Pon una flecha de a a b cuando a divide a b, y ninguna en otro caso. La composición existe porque la divisibilidad es transitiva: si a divide a b y b divide a c, entonces a divide a c. Las identidades existen porque todo número se divide a sí mismo. Entre dos objetos hay como mucho una flecha, así que las dos leyes se cumplen solas.

**Monoides.** Un monoide es un conjunto con una operación asociativa y un elemento neutro, como las cadenas de texto con la concatenación y la cadena vacía. Un monoide es una categoría con **un solo objeto**: las flechas son los elementos del monoide, componer es operar y la identidad es el neutro.

Fíjate en lo distintos que son estos ejemplos. En el primero las flechas son funciones; en el segundo, una flecha es solo el hecho de que un número divide a otro; en el tercero, una flecha es una palabra. La definición los abarca a todos.

Las tres familias son, además, los dos extremos y el centro de un mismo espectro. Un orden es una categoría con muchos objetos y muy pocas flechas, como mucho una entre cada par. Un monoide es una categoría con un solo objeto y muchas flechas. Set está en medio, con muchos objetos y muchas flechas entre ellos. Muchas ideas de la teoría de categorías se entienden mejor viéndolas primero en un orden, donde todo es sencillo porque no hay que distinguir entre flechas, y después en un monoide, donde todo ocurre dentro de un solo objeto.

Hay un cuarto ejemplo que une los dos últimos. Toma un conjunto finito, por ejemplo {0, 1}, y considera todas las funciones de ese conjunto en sí mismo. Son cuatro: la identidad, la que intercambia 0 y 1, la constante 0 y la constante 1. Con la composición forman un monoide, y por tanto una categoría de un solo objeto. Este monoide no es conmutativo: si c₀ es la constante 0 y s es el intercambio, entonces s ∘ c₀ es la constante 1, pero c₀ ∘ s es la constante 0. Un resultado clásico, que generaliza un teorema de Arthur Cayley sobre los grupos, dice que todo monoide se puede ver de esta manera, como un monoide de funciones de un conjunto en sí mismo.

## 4. Ejemplo a mano: los divisores de 12

Los objetos son 1, 2, 3, 4, 6 y 12. Para contar las flechas, cuenta para cada número cuántos de los objetos lo dividen:

- 1 tiene un divisor en la lista; 2 tiene dos; 3 tiene dos; 4 tiene tres; 6 tiene cuatro; 12 tiene seis.
- En total hay 1 + 2 + 2 + 3 + 4 + 6 = 18 flechas, contando las seis identidades.

La composición de 2 → 4 con 4 → 12 es la flecha 2 → 12. No hay flecha de 4 a 6, porque 4 no divide a 6, así que 2 → 4 no se puede seguir hasta 6 pasando por 4. Al dibujar esta categoría basta con trazar las flechas que no son composición de otras: 1 → 2, 1 → 3, 2 → 4, 2 → 6, 3 → 6, 4 → 12 y 6 → 12. Las demás se obtienen componiendo.

Ese dibujo de siete flechas se llama el diagrama de Hasse del orden, por el matemático alemán Helmut Hasse, que lo popularizó. Tiene forma de un rectángulo inclinado con una esquina extra: 1 abajo, 2 y 3 en el segundo piso, 4 y 6 en el tercero y 12 arriba. Cuenta cuántos caminos distintos van de 1 a 12 subiendo por las siete flechas: 1 → 2 → 4 → 12, 1 → 2 → 6 → 12 y 1 → 3 → 6 → 12. Son tres caminos, pero en la categoría hay una sola flecha de 1 a 12. Eso significa que los tres caminos dan la misma flecha compuesta. En un orden pasa siempre, porque entre dos objetos hay como mucho una flecha. La sección 9 le pone nombre a esta situación: el diagrama conmuta. La sección 12 muestra que en otras categorías dos caminos distintos pueden dar flechas distintas.

## 5. Lo que no es una categoría

Si intentas usar la resta de números como composición, con un solo objeto, falla la asociatividad: (3 − 2) − 1 = 0, pero 3 − (2 − 1) = 2. Si intentas formar una categoría con los números y la relación "es estrictamente menor que", fallan las identidades, porque ningún número es menor que sí mismo. Comprobar las leyes no es un trámite: es lo que separa una estructura en la que se puede razonar por piezas de una en la que no.

Un tercer fallo frecuente es que la composición no esté definida o no caiga dentro de las flechas. Si tomas como flechas las funciones de los enteros en los enteros que son "de grado 1", del tipo x ↦ ax + b, pero solo las que tienen b distinto de cero, la composición de x ↦ x + 1 con x ↦ x − 1 da la identidad, que tiene b = 0 y no está en la colección. La composición se sale de las flechas permitidas y no hay categoría. En programación, este error aparece cuando un sistema de tipos permite componer dos funciones cuyos tipos no encajan: el resultado no tiene sentido, y por eso la definición exige que solo se compongan flechas con destino y origen coincidentes.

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

Como práctica, agrega al programa el monoide de las cuatro funciones de {0, 1} en sí mismo de la sección 3. Representa cada función como una tupla con sus dos valores, por ejemplo (1, 0) para el intercambio, y escribe la composición como `lambda g, f: (g[f[0]], g[f[1]])`. Comprueba con `product` que la composición es asociativa y que (0, 1) es la identidad, y encuentra dos funciones que no conmutan.

## 7. Por qué importa para programar

Las dos leyes son exactamente lo que necesitas para refactorizar sin miedo. La asociatividad dice que puedes agrupar una cadena de transformaciones como quieras: extraer `g ∘ f` en una función auxiliar no cambia el resultado. La identidad dice que una etapa que no hace nada se puede quitar. Muchas bibliotecas, desde los *pipelines* de procesamiento de datos hasta las capas de una red neuronal, son cadenas de composición, y funcionan porque respetan estas leyes.

Las leyes también explican cuándo se puede trabajar en paralelo. Si una operación es asociativa y tiene neutro, es decir, si forma un monoide, una suma de un millón de números se puede partir en mil pedazos, sumar cada uno en una máquina distinta y juntar los resultados en cualquier agrupación. Esa es la idea detrás de los sistemas de cómputo distribuido del tipo MapReduce y de la función `reduce` de muchos lenguajes. Si la operación no fuera asociativa, como la resta, el resultado dependería de cómo se repartió el trabajo.

## 8. Lectura: Dedekind, *¿Qué son y para qué sirven los números?*

**Contexto.** Richard Dedekind fue un matemático alemán que pasó casi toda su carrera en la escuela técnica de Braunschweig, su ciudad natal. Es conocido por la construcción de los números reales mediante cortaduras, de 1872, y por la teoría de los ideales en álgebra. En 1888 publicó un librito con un título provocador, *Was sind und was sollen die Zahlen?*, en el que se propuso fundar la aritmética en una sola idea, la de aplicación, que hoy llamamos función. Dedekind no habla de categorías, que no existirían hasta 1945, pero su manera de razonar es ya categorial: define los números naturales por las funciones que actúan sobre ellos, no por lo que son. En el prólogo explica por qué la noción de aplicación es tan fundamental. Lo que hacemos al contar, dice, nos lleva a considerar

> la capacidad del espíritu de relacionar cosas con cosas, de hacer que a una cosa le corresponda una cosa, o de representar una cosa por medio de otra, sin la cual no sería posible ningún pensamiento.
>
> — Dedekind, *Was sind und was sollen die Zahlen?*, prólogo de la primera edición, 1888 (traducción propia desde el alemán)

Los fragmentos siguientes son del segundo capítulo, en la edición de 1893.

> 21. Definición. Por una aplicación φ de un sistema S se entiende una ley según la cual a cada elemento determinado s de S le corresponde una cosa determinada, que se llama la imagen de s y se denota φ(s). Decimos también que φ(s) corresponde al elemento s, que φ(s) surge o es engendrada a partir de s por la aplicación φ, que s pasa a φ(s) por la aplicación φ. [...] Como ejemplo de una aplicación de un sistema puede verse ya la asignación a sus elementos de determinados signos o nombres. La aplicación más simple de un sistema es aquella por la cual cada uno de sus elementos pasa a sí mismo; se llamará la aplicación idéntica del sistema.
>
> [...] 25. Definición y teorema. Si φ es una aplicación de un sistema S, y ψ una aplicación de la imagen S′ = φ(S), de aquí surge siempre una aplicación θ de S, compuesta de φ y ψ, que consiste en que a cada elemento s de S le corresponde la imagen θ(s) = ψ(s′) = ψ(φ(s)), donde de nuevo se ha puesto φ(s) = s′. Esta aplicación θ puede denotarse brevemente con el símbolo ψ.φ o ψφ, y la imagen θ(s) con ψφ(s), y hay que fijarse bien en la posición de los signos φ y ψ, porque el signo φψ en general carece de significado, y solo tiene sentido cuando ψ(S′) es parte de S. Si ahora χ denota una aplicación del sistema ψ(S′) = ψφ(S), y η la aplicación χψ del sistema S′ compuesta de ψ y χ, entonces χθ(s) = χψ(s′) = η(s′) = ηφ(s); así que las aplicaciones compuestas χθ y ηφ coinciden para cada elemento s de S, es decir, χθ = ηφ. Según el significado de θ y de η, este teorema puede expresarse convenientemente por χ.ψφ = χψ.φ, y esta aplicación compuesta de φ, ψ y χ puede denotarse brevemente χψφ.
>
> — Dedekind, *Was sind und was sollen die Zahlen?*, § 2, arts. 21 y 25, segunda edición, 1893 (traducción propia desde el alemán)

**Preguntas guía.**

1. Identifica en el artículo 21 los ingredientes de una categoría que aparecen. ¿Cuáles faltan?
2. Dedekind advierte que hay que fijarse en la posición de los signos, porque φψ en general no tiene sentido. ¿Qué condición de la definición de categoría corresponde a esa advertencia?
3. Reescribe el teorema χ.ψφ = χψ.φ con la notación ∘ de la sección 2. ¿Qué ley es?
4. Dedekind define ψ solo sobre la imagen φ(S), no sobre un conjunto de llegada fijado de antemano. ¿Qué diferencia hay con la definición de flecha de la sección 2, en la que cada flecha tiene un destino?
5. En el prólogo, Dedekind dice que sin la capacidad de hacer corresponder una cosa a otra no hay pensamiento posible. ¿Qué relación tiene esta afirmación con la idea de la sección 1, según la cual lo importante son las flechas?

**Comentario.** El artículo 21 contiene dos de los cuatro ingredientes de una categoría: las flechas, que son las aplicaciones, y las identidades, que Dedekind llama aplicaciones idénticas. El artículo 25 añade el tercero, la composición, y lo que llama un teorema es exactamente la ley de asociatividad. Si se escribe con la notación moderna, θ es ψ ∘ φ y η es χ ∘ ψ, así que χθ = ηφ dice que χ ∘ (ψ ∘ φ) = (χ ∘ ψ) ∘ φ. La demostración de Dedekind es la misma que la de la sección 6: las dos funciones dan el mismo valor en cada elemento, porque las dos calculan χ(ψ(φ(s))). Y la conclusión que saca es la que hace útil la ley: como las dos agrupaciones coinciden, se puede escribir simplemente χψφ, sin paréntesis. Es uno de los primeros lugares de la literatura en que la asociatividad de la composición de funciones se enuncia y se demuestra de manera explícita.

Lo que falta en Dedekind es justamente lo que el siglo XX agregó. Para él, una aplicación es una ley que asigna a cada elemento una cosa, y su "conjunto de llegada" es simplemente el conjunto de las imágenes. La advertencia sobre φψ corresponde a la condición de que solo se compone cuando el destino de una flecha coincide con el origen de la otra, pero Dedekind la expresa con la imagen y no con un destino fijado. En una categoría, en cambio, cada flecha trae consigo su destino, y por eso las funciones de enteros en enteros y de enteros en reales son flechas distintas aunque calculen lo mismo. Esa precisión parece un detalle burocrático, pero es la que permite hablar de flechas que no son funciones, como las de un orden o las de un monoide, donde no hay elementos ni imágenes.

La frase del prólogo es la más profunda del texto, y en cierto sentido anticipa todo el curso. Dedekind dice que contar no es más que hacer corresponder: a cada cosa contada le corresponde un número. Y generaliza: sin la capacidad de relacionar una cosa con otra, no hay pensamiento. La teoría de categorías lleva esa idea a su extremo, al estudiar las estructuras únicamente por sus correspondencias. No es casual que la algebrista Emmy Noether, cuya escuela de Gotinga marcó a Saunders Mac Lane cuando estudió allí a principios de la década de 1930, admirara a Dedekind por encima de todos; según contaban sus alumnos, solía repetir que todo estaba ya en Dedekind.

## 9. Diagramas que conmutan

Un **diagrama** es un dibujo de objetos y flechas. Se dice que **conmuta** cuando todos los caminos con el mismo origen y el mismo destino dan la misma flecha compuesta. El caso más común es un cuadrado:

$$
\begin{array}{ccc}
A & \xrightarrow{\;f\;} & B \\
{\scriptstyle h}\downarrow & & \downarrow{\scriptstyle g} \\
C & \xrightarrow{\;k\;} & D
\end{array}
$$

El cuadrado conmuta si g ∘ f = k ∘ h: ir de A a D por arriba y luego por la derecha da lo mismo que ir por la izquierda y luego por abajo. Un ejemplo con funciones de enteros: f(x) = x + 1, g(y) = 2y, h(x) = 2x y k(z) = z + 2. Por arriba se obtiene 2(x + 1) y por abajo 2x + 2, que son iguales para todo x, así que el cuadrado conmuta. Si cambias k por z + 1, deja de conmutar.

Casi todos los enunciados de la teoría de categorías se escriben como diagramas que conmutan, y casi todas sus demostraciones consisten en pegar diagramas pequeños que conmutan para obtener uno grande que también conmuta. Por eso a esta manera de razonar se le llama, con algo de humor, persecución de diagramas. La ventaja es que una ecuación larga entre composiciones se convierte en un dibujo que se puede revisar con los ojos. La asociatividad, por ejemplo, dice que el diagrama de los dos caminos de A a D que pasan por B y por C conmuta, y por eso los diagramas nunca necesitan paréntesis.

## 10. Isomorfismos: cuándo dos objetos son "el mismo"

Una flecha f: A → B es un **isomorfismo** si existe una flecha g: B → A con g ∘ f = id_A y f ∘ g = id_B. Se dice entonces que A y B son **isomorfos**, y que g es la inversa de f.

El inverso, si existe, es único, y la demostración usa solo las dos leyes de una categoría. Supón que g y g′ son inversas de f. Entonces

$$
g = g \circ \mathrm{id}_B = g \circ (f \circ g') = (g \circ f) \circ g' = \mathrm{id}_A \circ g' = g'.
$$

Fíjate en que la demostración no menciona elementos ni funciones: vale en cualquier categoría. Esa es la clase de argumento que la teoría de categorías permite hacer una sola vez y aplicar en todas partes.

Lo que significa un isomorfismo depende de la categoría. En Set, es una función biyectiva, y dos conjuntos son isomorfos cuando tienen el mismo número de elementos. En un orden, como los divisores de 12, el único isomorfismo de cada objeto es su identidad, porque si a divide a b y b divide a a, entonces a = b. En un monoide, un isomorfismo es un elemento con inverso: en las cadenas con la concatenación, solo la cadena vacía lo tiene. Y en la sección 3, el intercambio de {0, 1} es un isomorfismo, porque compuesto consigo mismo da la identidad, mientras que las constantes no lo son.

El artículo 26 de Dedekind, justo después del fragmento de la lectura, define las aplicaciones que él llama semejantes, las que mandan elementos distintos a imágenes distintas, y muestra que tienen una aplicación inversa definida sobre su imagen. Es la versión de Dedekind de los isomorfismos de Set. La teoría de categorías hace de esta idea el criterio de igualdad: dos objetos isomorfos son indistinguibles para todo lo que se pueda decir con flechas, y por eso la teoría casi nunca pregunta si dos objetos son iguales, sino si son isomorfos.

## 11. La categoría opuesta y la dualidad

Toda categoría C tiene una **categoría opuesta**, que se escribe Cᵒᵖ. Tiene los mismos objetos y las mismas flechas, pero cada flecha f: A → B de C se considera en Cᵒᵖ como una flecha de B en A. La composición se invierte en consecuencia: lo que en C es g ∘ f, en Cᵒᵖ es f ∘ g. Las dos leyes se siguen cumpliendo, así que Cᵒᵖ es una categoría.

En un orden, la categoría opuesta es el orden al revés: en la opuesta de los divisores de 12 hay una flecha de a a b cuando b divide a a. En un monoide, la opuesta es el monoide con la operación al revés: en las cadenas, componer x con y en la opuesta da y + x en lugar de x + y.

La categoría opuesta parece un juego formal, pero da un principio muy poderoso, el de **dualidad**. Todo enunciado sobre categorías tiene un enunciado dual, que se obtiene invirtiendo todas las flechas, y si el primero vale en todas las categorías, el dual también, porque es el primero aplicado a las categorías opuestas. Cada teorema demostrado trae así otro de regalo. La clase 04 de este módulo lo usa por primera vez: los coproductos son exactamente los productos de la categoría opuesta.

## 12. Categorías libres: caminos en un grafo

Un **grafo dirigido** es un conjunto de vértices y de aristas, cada una con un vértice de origen y uno de destino. Un grafo no es una categoría, porque no tiene composición, pero genera una de manera natural. La **categoría libre** de un grafo tiene como objetos los vértices y como flechas los caminos: sucesiones de aristas en las que cada una empieza donde termina la anterior. Componer dos caminos es ponerlos uno después del otro, y la identidad de un vértice es el camino vacío que empieza y termina en él. La asociatividad se cumple porque concatenar sucesiones es asociativo.

Dos ejemplos muestran lo que puede pasar. El grafo con vértices A, B y C y aristas f: A → B y g: B → C genera una categoría con seis flechas: tres identidades, las dos aristas y el camino g ∘ f. El grafo con un solo vértice y una sola arista que sale y vuelve a él, un lazo ℓ, genera una categoría con un objeto y una flecha por cada número natural n, el camino que recorre el lazo n veces. Componer es sumar el número de vueltas, así que esta categoría es el monoide de los naturales con la suma del ejercicio 3.

En una categoría libre, dos caminos distintos son siempre flechas distintas: nada obliga a que conmuten. Ahí está la diferencia con el orden de los divisores de 12, en el que los tres caminos de 1 a 12 de la sección 4 dan la misma flecha. Si quieres que en una categoría libre dos caminos coincidan, tienes que imponerlo como una ecuación, igual que un grupo se describe con generadores y relaciones. Esta construcción aparece en muchos lugares: los diagramas de estados de un programa, las bases de datos, en las que las tablas son vértices y las claves foráneas son aristas, y los autómatas, cuyas palabras aceptadas son caminos en un grafo.

## 13. Ejercicios

1. Cuenta las flechas de la categoría que forman los divisores de 18 con la relación "divide a".
2. En la categoría de los divisores de 12, ¿cuántas flechas salen de 2? ¿Cuántas llegan a 6?
3. Los números naturales con la suma forman un monoide. ¿Cuál es la identidad de la categoría de un objeto que le corresponde? ¿Y si usas la multiplicación?
4. Una categoría tiene objetos A y B, una flecha f: A → B, una flecha g: B → A y las identidades, y nada más. ¿Qué tiene que valer g ∘ f? ¿Y f ∘ g?
5. ¿Forman una categoría los enteros con la relación "a ≤ b"? ¿Y con la relación "a y b tienen la misma paridad"?
6. En Python, la función `max` de dos argumentos es asociativa. ¿Qué le falta a los enteros con `max` para ser un monoide? ¿Cómo lo arreglarías?
7. Con la notación de Dedekind, sea φ(n) = n + 1 y ψ(n) = 2n, las dos de los enteros en los enteros. Calcula ψφ(3) y φψ(3). ¿Qué te dice el resultado sobre la advertencia de Dedekind acerca de la posición de los signos?
8. ¿Cuántos isomorfismos hay de {1, 2, 3} en {a, b, c} en Set? En la categoría de los divisores de 12, ¿hay algún isomorfismo que no sea una identidad?
9. Cuenta las flechas de la categoría opuesta de los divisores de 12. Dibuja su diagrama de Hasse. ¿Qué objeto queda abajo?
10. Considera el grafo con vértices A, B, C y D y aristas f: A → B, g: B → D, h: A → C y k: C → D. ¿Cuántas flechas tiene su categoría libre? ¿Son iguales g ∘ f y k ∘ h? ¿Qué cambia si le impones al cuadrado la ecuación g ∘ f = k ∘ h?


## 14. Respuestas razonadas

1. Los divisores de 18 son 1, 2, 3, 6, 9 y 18, que tienen 1, 2, 2, 4, 3 y 6 divisores en la lista. Hay 18 flechas.
2. De 2 salen flechas a 2, 4, 6 y 12: cuatro. A 6 llegan flechas desde 1, 2, 3 y 6: cuatro.
3. Con la suma, la identidad es 0. Con la multiplicación, es 1.
4. g ∘ f va de A a A, y la única flecha de A a A es la identidad, así que g ∘ f es la identidad de A. Por lo mismo, f ∘ g es la identidad de B. Se dice que f y g son **isomorfismos** inversos.
5. Sí: ≤ es reflexiva y transitiva. La misma paridad también: es reflexiva y transitiva, así que da una categoría con una flecha entre dos números exactamente cuando tienen la misma paridad.
6. Le falta el neutro: ningún entero x cumple max(x, y) = y para todo y. Se arregla añadiendo un elemento menor que todos, como −∞; en Python, `float("-inf")` cumple ese papel.
7. ψφ(3) = ψ(4) = 8 y φψ(3) = φ(6) = 7. Las dos composiciones existen porque las dos funciones van de los enteros en los enteros, pero dan resultados distintos: la composición no es conmutativa, y por eso el orden de los signos importa aunque, a diferencia del caso que advierte Dedekind, las dos tengan sentido.
8. Hay 3 · 2 · 1 = 6 biyecciones, así que hay seis isomorfismos. En los divisores de 12 no hay ninguno que no sea una identidad: si a → b y b → a, entonces a divide a b y b divide a a, y por tanto a = b.
9. Tiene las mismas 18 flechas, con la dirección cambiada. El diagrama de Hasse es el mismo dibujo de cabeza: 12 queda abajo, 4 y 6 en el segundo piso, 2 y 3 en el tercero y 1 arriba.
10. Tiene cuatro identidades, cuatro aristas y dos caminos de longitud dos, g ∘ f y k ∘ h: diez flechas. En la categoría libre, g ∘ f y k ∘ h son caminos distintos, así que son flechas distintas y el cuadrado no conmuta. Si impones la ecuación, los dos caminos se identifican, quedan nueve flechas y el cuadrado conmuta, como el de la sección 9.


## 15. Conexión con la investigación

La teoría de categorías nació en 1945, cuando Samuel Eilenberg y Saunders Mac Lane la definieron para hablar con precisión de las transformaciones naturales en topología algebraica. Hoy aparece en el diseño de lenguajes de programación como Haskell, en la semántica de la computación, en la física cuántica y en la llamada teoría de categorías aplicada, que estudia sistemas compuestos de partes: circuitos, bases de datos, redes químicas o modelos de aprendizaje automático.

La idea de la sección 12 tiene una aplicación muy concreta en las bases de datos. El matemático David Spivak y otros han propuesto describir el esquema de una base de datos como una categoría presentada por un grafo con ecuaciones: las tablas son los objetos, las claves foráneas son las flechas y las ecuaciones dicen qué caminos deben coincidir, por ejemplo que el departamento del jefe de un empleado sea el departamento del empleado. Con esa descripción, migrar datos de un esquema a otro se convierte en una construcción con funtores, el tema de la clase 02. La herramienta CQL, desarrollada a partir de esas ideas, se usa para integrar bases de datos de fuentes distintas sin perder su consistencia.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Dedekind, *Was sind und was sollen die Zahlen?*, en Internet Archive (PDF)](https://www.archive.org/download/bub_gb_LZ5tAAAAMAAJ/bub_gb_LZ5tAAAAMAAJ.pdf) — el libro completo, con el prólogo y el capítulo sobre las aplicaciones (alemán).

**Panoramas y artículos (gratuitos)**

- [Reck, "Dedekind's Contributions to the Foundations of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/Dedekind-foundations/) — explica el papel de las aplicaciones en el libro de Dedekind y su influencia posterior (inglés).

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — los primeros capítulos presentan la composición y las categorías desde la programación (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — introducción aplicada; el capítulo 1 trata los órdenes como categorías y el capítulo 3 las bases de datos como categorías (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 1 define categorías con muchos ejemplos, isomorfismos y la categoría opuesta (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — la edición impresa de *Seven Sketches* (inglés).
