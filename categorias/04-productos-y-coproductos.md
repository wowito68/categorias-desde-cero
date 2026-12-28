---
title: "04 · Productos y coproductos"
layout: default
nav_order: 4
permalink: /categorias/productos-y-coproductos/
parent: "01 · Categorías y composición"
---
# 04 · Productos y coproductos: la primera propiedad universal

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clases 01 a 03 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 definen el producto y el coproducto por su propiedad universal y los encuentran en los conjuntos, los tipos y los órdenes. Haz a mano los cálculos de la sección 5 antes de correr el programa. La sección 8 es una lectura de George Boole, quien en 1848 escribió con símbolos algebraicos la intersección y la reunión de clases, y descubrió sin saberlo un producto y un coproducto. Las secciones 9 a 12 completan el tema: por qué el producto es único salvo isomorfismo, los objetos inicial y terminal, el producto de dos flechas y la ley distributiva, y lo que pasa cuando un producto no existe. Al final hay diez ejercicios con respuestas razonadas. Esta clase cierra el módulo 01.

## Qué aprenderás

- Definir el producto de dos objetos por su propiedad universal, sin mirar dentro de los objetos.
- Reconocer el producto en conjuntos (pares), en tipos (tuplas y registros) y en órdenes (el máximo común divisor).
- Definir el coproducto como el producto con las flechas al revés.
- Reconocer el coproducto en conjuntos (unión disjunta), en tipos (uniones etiquetadas) y en órdenes (el mínimo común múltiplo).
- Comprobar con código que la flecha que pide la propiedad universal existe y es única.
- Demostrar que dos productos de los mismos objetos son isomorfos.
- Reconocer los objetos inicial y terminal en conjuntos, tipos y órdenes.
- Construir el producto de dos flechas y explicar por qué el producto es un funtor.
- Comprobar la ley distributiva entre productos y coproductos en conjuntos y en los divisores.
- Leer el texto de Boole sobre el cálculo de clases y reconocer en él la intersección como producto y la reunión disjunta como coproducto.

## 1. Intuición: definir algo por lo que permite hacer

¿Qué es un par de valores? Podrías decir que es una estructura con dos campos. La teoría de categorías propone otra respuesta: un par es aquello de lo que puedes sacar un primer valor y un segundo valor, y que puedes construir a partir de cualquier par de datos de manera única. Es una definición por el **uso**, no por la forma. Tiene una ventaja enorme: funciona en cualquier categoría, aunque sus objetos no tengan "campos".

Hay una manera de pensarlo que se usa mucho en programación. Un tipo de pares es la mejor manera de empaquetar dos valores juntos, en el siguiente sentido: cualquier otra manera de producir un valor de A y uno de B a partir de un mismo dato pasa, necesariamente y de una sola forma, por el par. Si alguien te da un registro con los campos nombre y edad, y otra persona te da una tupla con los mismos dos datos, siempre hay una única conversión entre los dos que respeta los campos. Esa es la "propiedad universal": el producto es el representante más general de la idea "tengo un A y un B a la vez", y todos los demás se factorizan a través de él.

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

$$
\begin{array}{ccccc}
 & & X & & \\
 & {\scriptstyle f}\swarrow & \downarrow{\scriptstyle \langle f, g\rangle} & \searrow{\scriptstyle g} & \\
A & \xleftarrow{\;\pi_1\;} & A \times B & \xrightarrow{\;\pi_2\;} & B
\end{array}
$$

El diagrama resume la definición: para cada X con sus dos flechas, hay una única flecha vertical que hace conmutar los dos triángulos. Fíjate en que la definición no dice nada sobre qué es A × B por dentro. Solo dice cómo se relaciona con todos los demás objetos de la categoría, y esa información basta para identificarlo, como la sección 9 demuestra.

## 3. Productos en tres categorías

**Conjuntos.** A × B es el conjunto de pares (a, b), las proyecciones toman la primera y la segunda componente, y ⟨f, g⟩ lleva x al par (f(x), g(x)). Es única porque un par queda determinado por sus dos componentes.

**Tipos.** En programación, el producto es la tupla o el registro con dos campos. La flecha ⟨f, g⟩ es la función que construye el registro llamando a dos funciones sobre el mismo dato.

**Órdenes.** Entre dos objetos hay como mucho una flecha, así que la propiedad universal dice: A × B está debajo de A y de B, y cualquier X que esté debajo de los dos está debajo de A × B. Es la **mayor cota inferior**. Con la relación "divide a", el producto de dos números es su máximo común divisor.

Hay un cuarto ejemplo que la lectura de la sección 8 hace importante. Toma los subconjuntos de un conjunto fijo U, ordenados por la inclusión: hay una flecha de S a T cuando S está contenido en T. Es un orden, así que el producto de S y T es su mayor cota inferior: el subconjunto más grande que está contenido en los dos, que es la **intersección**. En lógica, si cada subconjunto es el conjunto de las cosas que cumplen una propiedad, la intersección es la conjunción: las cosas que cumplen las dos propiedades a la vez. Producto, máximo común divisor, intersección y conjunción son, para la teoría de categorías, una sola idea vista en cuatro categorías distintas.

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

En el orden de los subconjuntos, la menor cota superior de S y T es su **reunión**: el subconjunto más pequeño que contiene a los dos. Aquí aparece un detalle instructivo. En Set, el coproducto es la unión disjunta, con etiquetas, y no la reunión simple, como explica el ejercicio 6. En el orden de los subconjuntos, en cambio, el coproducto sí es la reunión simple, porque en un orden no hay que distinguir entre flechas: basta con saber si un subconjunto está contenido en otro, no de cuántas maneras. Que la misma operación sea o no un coproducto depende de la categoría en la que se mire. La lectura de Boole muestra que esta diferencia ya preocupaba a los lógicos del siglo XIX.

## 5. Ejemplo a mano

Entre los divisores de 12, ¿cuál es el producto de 4 y 6? Las cotas inferiores, los números que dividen a los dos, son 1 y 2. De ellas, 2 es la que está por encima de todas, porque 1 divide a 2. El producto es 2 = mcd(4, 6). Las cotas superiores son los múltiplos comunes dentro de la lista: solo 12. El coproducto es 12 = mcm(4, 6).

En conjuntos, toma X = {0, 1}, A = {a, b} y B = {x, y, z}, con f(0) = a, f(1) = b y g constante igual a z. La única función hacia los pares que respeta las proyecciones manda 0 a (a, z) y 1 a (b, z). Hay 6² = 36 funciones de X en A × B, y solo una sirve.

Para el coproducto en conjuntos, toma A = {a, b}, B = {x, y, z}, X = {0, 1}, u(a) = 0, u(b) = 1 y v constante igual a 0. La unión disjunta tiene cinco elementos, (izq, a), (izq, b), (der, x), (der, y) y (der, z), y la única función que hace conmutar los dos triángulos manda (izq, a) a 0, (izq, b) a 1 y los tres elementos de la derecha a 0. Hay 2⁵ = 32 funciones de A + B en X, y otra vez solo una sirve. Cuenta también los pares (u, v): hay 2² = 4 funciones de A en X y 2³ = 8 de B en X, en total 32 pares. El número coincide con el de funciones de A + B en X, porque la propiedad universal establece una correspondencia uno a uno entre los pares (u, v) y las flechas que salen del coproducto.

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

En Python los dos casos se ven con claridad. Un producto es una tupla o un registro: para construir un valor de tipo `tuple[int, str]` hay que dar las dos piezas, y para usarlo basta con tomar cualquiera de ellas. Un coproducto es un tipo que puede ser una cosa o la otra, como `Union[int, str]` en las anotaciones de tipos, y para usarlo hay que decir qué hacer en cada caso. La construcción `match` con un caso por cada variante es exactamente la flecha k de la sección 4: das una función para la parte izquierda y otra para la derecha, y el lenguaje arma la única función que sale del coproducto. El tipo `Optional[A]`, que es "un A o nada", es el coproducto de A con un tipo de un solo valor, y la sección 10 explica por qué ese tipo de un solo valor ocupa un lugar especial.

## 8. Lectura: Boole y el álgebra de las clases

**Contexto.** George Boole (1815–1864) fue un matemático inglés que enseñó en el Queen's College de Cork, en Irlanda. En 1847 publicó *The Mathematical Analysis of Logic*, y al año siguiente resumió sus ideas en un artículo corto, "The Calculus of Logic", aparecido en el *Cambridge and Dublin Mathematical Journal*. Su propuesta era tratar las clases de objetos como si fueran símbolos de un álgebra. El símbolo x representa la operación mental de quedarse solo con las cosas que son X. Multiplicar dos símbolos es aplicar las dos selecciones una tras otra, y sumarlos es juntar dos clases en una. Siete años después, en *An Investigation of the Laws of Thought* (1854), desarrolló el sistema completo. Lo que hoy se llama álgebra de Boole nació en estas páginas, y con ella, sin que su autor lo supiera, los primeros ejemplos de productos y coproductos en una categoría: la intersección y la reunión de clases.

> El universo de los objetos concebibles se representa con 1, la unidad. Lo tomo como la concepción primaria que sirve de sujeto. Todas las concepciones subordinadas de una clase se entienden formadas a partir de ella por limitación, según el siguiente esquema. Supongamos que tenemos la concepción de un grupo cualquiera de objetos formado por equis, íes y otros, y que x, al que llamaremos símbolo electivo, representa la operación mental de seleccionar de ese grupo todos los equis que contiene, o de fijar la atención en los equis excluyendo todo lo que no es equis; y que y representa la operación mental de seleccionar las íes, y así sucesivamente.
>
> Además, de la consideración de la naturaleza de la operación mental involucrada, se verá que se cumplen las siguientes leyes. Representando con x, y, z símbolos electivos cualesquiera: x(y + z) = xy + xz, (1); xy = yx, (2); xⁿ = x, (3). De la primera se ve que los símbolos electivos son distributivos en su operación; de la segunda, que son conmutativos. A la tercera la he llamado ley del índice; es peculiar de los símbolos electivos.
>
> La verdad de estas leyes no depende en absoluto de la naturaleza, ni del número, ni de las relaciones mutuas de los individuos incluidos en las distintas clases. Puede haber un solo individuo en una clase, o puede haber mil. Puede haber individuos comunes a clases distintas, o las clases pueden excluirse mutuamente. Todos los símbolos electivos son distributivos y conmutativos, y todos satisfacen la ley expresada en (3).
>
> Estas leyes están de hecho encarnadas en toda lengua hablada o escrita. La equivalencia de las expresiones "hombre bueno y sabio" y "hombre sabio y bueno" no es una mera perogrullada, sino una afirmación de la ley de conmutación expresada en (2).
>
> Así, la unión de dos símbolos con el signo + representa la agregación de dos clases en una sola, y la unión de dos símbolos como en la multiplicación representa la operación mental de seleccionar de una clase Y aquellos miembros que pertenecen también a otra clase X.
>
> — George Boole, "The Calculus of Logic", *Cambridge and Dublin Mathematical Journal* III (1848), pp. 183–184 (traducción propia desde el inglés)

**Preguntas guía.**

1. Boole describe la clase X como el resultado de una operación: seleccionar del universo lo que es X. ¿En qué se parece esa manera de pensar a la de este curso, que describe los objetos por sus flechas y no por su contenido?
2. La ley del índice dice que xx = x: seleccionar dos veces lo mismo da lo mismo que seleccionarlo una vez. ¿Qué propiedad del producto en un orden expresa esa ley? Relaciónala con el ejercicio 4.
3. La ley (2) dice que xy = yx. ¿Es cierto en general que A × B y B × A son el mismo objeto? ¿En qué sentido sí son lo mismo? La sección 9 responde.
4. Boole escribe 1 para el universo. Más adelante en el mismo artículo escribe 1 − x para la clase de los que no son X, y usa 0 para la clase vacía. ¿Qué papel juegan 1 y 0 en el orden de las clases? La sección 10 lo explica.
5. Boole insiste en que sus leyes valen "aunque haya individuos comunes a clases distintas". ¿Por qué esa frase importa para la diferencia entre la reunión simple y la unión disjunta?

**Comentario.** Lo que Boole llama multiplicación de símbolos es, en el lenguaje de esta clase, el producto en la categoría de las clases ordenadas por la inclusión. La clase xy es la más grande de las que están contenidas a la vez en X y en Y: cualquier clase que quede dentro de las dos queda dentro de xy. Esa es la propiedad universal del producto en un orden, la mayor cota inferior. Y la ley del índice, xx = x, es la respuesta al ejercicio 4: en un orden, el producto de un objeto consigo mismo es el mismo objeto. En Set no pasa lo mismo, porque A × A tiene más elementos que A cuando A tiene más de uno. La ley del índice distingue a las categorías que son órdenes de las demás.

La suma es más delicada, y Boole lo sabía. En el artículo de 1848 dice que + agrega dos clases en una. En *The Laws of Thought* de 1854 fue más estricto: aceptó escribir x + y solo cuando las clases X y Y no tienen miembros en común. Con esa restricción, la suma de Boole se comporta como la unión disjunta de conjuntos, el coproducto de Set: cada elemento de x + y viene de un solo lado. Sus sucesores, empezando por William Stanley Jevons en 1864, prefirieron la reunión que admite elementos comunes, la que hoy se escribe con ∪, y con ella el álgebra quedó más simétrica: el producto y la suma se parecen como dos imágenes en un espejo. Desde el punto de vista de esta clase, las dos decisiones tienen sentido, cada una en su categoría. En el orden de las clases, la reunión con elementos comunes es el coproducto. En Set, donde importa de qué lado viene cada elemento, el coproducto es la unión disjunta, y la restricción de Boole era una manera de no perder esa información.

Hay una última lección en la frase sobre "hombre bueno y sabio". Boole buscaba las leyes del pensamiento en el lenguaje, y encontró que la conjunción de adjetivos se comporta como una multiplicación. La teoría de categorías hace una pregunta todavía más general: qué tienen en común la conjunción lógica, la intersección de conjuntos, el máximo común divisor y el tipo de pares de un lenguaje de programación. La respuesta es que todos cumplen la misma propiedad universal.

## 9. Únicos salvo isomorfismo

La propiedad universal no dice qué es el producto por dentro. Entonces, ¿por qué podemos hablar de "el" producto? Porque dos objetos que cumplan la propiedad son isomorfos, y además de una manera única.

Supón que P, con proyecciones p₁ y p₂, y Q, con proyecciones q₁ y q₂, son dos productos de A y B. Como Q es un producto y P tiene flechas hacia A y hacia B, existe una única flecha m de P a Q que respeta las proyecciones: q₁ ∘ m = p₁ y q₂ ∘ m = p₂. Por la misma razón, con los papeles cambiados, existe una única flecha n de Q a P con p₁ ∘ n = q₁ y p₂ ∘ n = q₂. Ahora mira la composición n ∘ m, que va de P a P. Cumple p₁ ∘ (n ∘ m) = p₁ y p₂ ∘ (n ∘ m) = p₂. La identidad de P también cumple esas dos ecuaciones. Pero la propiedad universal de P, aplicada al propio P con sus proyecciones, dice que solo hay una flecha de P a P que las cumple. Por lo tanto n ∘ m es la identidad. El mismo argumento muestra que m ∘ n es la identidad de Q, y m es un isomorfismo.

El argumento no usó nada de conjuntos, ni de elementos, ni de pares. Funciona en cualquier categoría y para cualquier construcción definida por una propiedad universal. Por eso es una de las demostraciones más repetidas de toda la teoría: la volverás a ver con los límites, con los objetos libres y con las adjunciones.

Un ejemplo concreto. En Set, el conjunto A × B de pares (a, b) y el conjunto B × A de pares (b, a) son conjuntos distintos. Pero B × A, con las proyecciones intercambiadas, también cumple la propiedad universal del producto de A y B. El isomorfismo m que da el argumento es la función que voltea cada par. En este sentido la ley de conmutación de Boole, xy = yx, sí es cierta en cualquier categoría con productos: no como una igualdad, sino como un isomorfismo canónico. La pregunta 3 de la lectura queda respondida así, y es un buen ejemplo de cómo la teoría de categorías reemplaza las igualdades por isomorfismos.

## 10. Objetos inicial y terminal

Un objeto T es **terminal** si de cada objeto de la categoría sale exactamente una flecha hacia T. Un objeto I es **inicial** si de I sale exactamente una flecha hacia cada objeto. Son duales: el terminal de una categoría es el inicial de su opuesta, como en la clase 01.

En Set, el terminal es cualquier conjunto con un solo elemento, porque desde cualquier conjunto hay una única función hacia él: la que manda todo al único elemento. El inicial es el conjunto vacío, porque desde el vacío hay exactamente una función hacia cualquier conjunto, la función vacía, que no tiene que decidir nada. En los tipos de Python, el terminal es el tipo de `None`, que tiene un solo valor, y el inicial sería un tipo sin valores, que el módulo `typing` llama `Never`.

En un orden, el terminal es el elemento máximo, si existe, y el inicial el mínimo. Entre los divisores de 12 con la relación "divide a", el terminal es 12, porque todos lo dividen, y el inicial es 1, porque divide a todos. En las clases de Boole, ordenadas por la inclusión, el terminal es el universo y el inicial es la clase vacía. Boole los escribió 1 y 0, y no fue casualidad: 1 se comporta como el neutro de su multiplicación, porque 1x = x, y 0 como el neutro de su suma, porque 0 + x = x.

Esa observación se generaliza. El terminal es un producto de cero objetos: es el objeto que tiene flechas hacia "todos los objetos de una lista vacía", lo cual es trivial, y por el que pasa cualquier otro de una sola manera. Del mismo modo, el inicial es un coproducto de cero objetos. Y como en la aritmética, se cumplen A × 1 ≅ A y A + 0 ≅ A. En Set, los pares (a, ∗), con ∗ el único elemento, están en correspondencia con los elementos de A; y la unión disjunta de A con el vacío es una copia de A. El conteo de los tipos algebraicos de la sección 7 vuelve a aparecer: un tipo con un valor cuenta como 1 y un tipo sin valores cuenta como 0.

## 11. El producto de flechas y la ley distributiva

Si tienes una flecha f de A en A′ y otra g de B en B′, hay una manera natural de obtener una flecha de A × B en A′ × B′: aplicar f a la primera componente y g a la segunda. En el lenguaje de la propiedad universal, es la flecha

$$
f \times g = \langle f \circ \pi_1,\; g \circ \pi_2 \rangle : A \times B \to A' \times B'.
$$

Se puede comprobar que (f′ × g′) ∘ (f × g) = (f′ ∘ f) × (g′ ∘ g) y que la identidad por la identidad es la identidad. Esas son exactamente las condiciones de la clase 02 para un funtor. El producto es, entonces, un funtor que recibe dos objetos y devuelve uno, y dos flechas y devuelve una. Lo mismo pasa con el coproducto: f + g aplica f a los elementos que vienen de la izquierda y g a los que vienen de la derecha.

La primera ley de Boole, x(y + z) = xy + xz, tiene su versión categórica. En Set hay un isomorfismo

$$
A \times (B + C) \;\cong\; (A \times B) + (A \times C),
$$

porque un par cuya segunda componente es "un B o un C" es lo mismo que "un par con un B, o un par con un C". El conteo lo confirma: a(b + c) = ab + ac. En el orden de las clases de Boole, la ley dice que la intersección se distribuye sobre la reunión. Entre los divisores de 12 dice que el máximo común divisor se distribuye sobre el mínimo común múltiplo. Por ejemplo, el máximo común divisor de 6 y el mínimo común múltiplo de 4 y 3, que es 12, es 6; y el mínimo común múltiplo de los máximos comunes divisores de 6 con 4 y de 6 con 3, que son 2 y 3, también es 6.

La ley distributiva no se cumple en todas las categorías con productos y coproductos, y eso la hace interesante. Toma los subespacios del plano, ordenados por la inclusión. El producto de dos subespacios es su intersección y el coproducto es el subespacio más pequeño que los contiene a los dos. Ahora toma tres rectas distintas que pasan por el origen, L₁, L₂ y L₃. El coproducto de L₂ y L₃ es todo el plano, así que la intersección de L₁ con él es L₁. Pero la intersección de L₁ con L₂ es solo el origen, y lo mismo con L₃, y el coproducto de dos veces el origen es el origen. Las dos expresiones dan L₁ y el origen: la ley falla. Los órdenes en los que sí se cumple se llaman **retículos distributivos**, y las clases de Boole son el ejemplo más famoso. Las categorías en las que el producto se distribuye sobre el coproducto, como Set, se llaman categorías distributivas, y son las que se usan para dar significado a los lenguajes con `if` y `match`.

## 12. Cuando un producto no existe

La definición pide que exista un objeto con cierta propiedad, y nada garantiza que exista. Ver casos en que falta ayuda a entender lo que pide.

En un orden, el producto de a y b no existe cuando las cotas inferiores comunes no tienen un máximo. Toma los números 2, 3, 12 y 18 con la relación "divide a". Las cotas inferiores comunes de 12 y 18 son 2 y 3, porque los dos dividen a 12 y a 18. Pero ni 2 divide a 3 ni 3 divide a 2, así que ninguna de las dos es la mayor. En los divisores de 36 el producto existiría, porque 6 estaría disponible, pero en este orden recortado falta.

En una categoría con dos objetos y ninguna flecha más que las identidades, el producto de los dos no existe por una razón más simple: no hay ningún objeto con flechas hacia los dos. Y hay casos famosos en el álgebra. En la categoría de los cuerpos, con sus homomorfismos, no existe el producto del cuerpo de dos elementos y el de tres elementos, porque un homomorfismo de cuerpos conserva la característica, y ningún cuerpo puede tener característica 2 y 3 a la vez.

Cuando una construcción no existe en una categoría, a veces conviene pasar a una categoría más grande donde sí exista. Es lo que hizo Boole sin decirlo, al añadir la clase vacía 0 a su universo de clases: sin ella, la intersección de dos clases sin miembros comunes no tendría a dónde ir. El módulo 02 retoma esta idea con los límites, y el módulo 05 con el lema de Yoneda, que muestra que toda categoría se puede meter dentro de otra con todos los límites.

## 13. Ejercicios
1. Entre los divisores de 12, calcula el producto y el coproducto de 3 y 4. ¿Y de 2 y 4?
2. En conjuntos, ¿cuántos elementos tiene A × B si A tiene 2 y B tiene 3? ¿Y A + B?
3. Con X = {0, 1}, A = {a, b} y B = {x, y, z}, ¿cuántos pares de funciones (f, g) hay? ¿Cuántas funciones de X en A × B? Explica por qué los números coinciden.
4. En un orden, ¿qué es el producto de un objeto consigo mismo?
5. En Python, escribe la función ⟨f, g⟩ que recibe dos funciones y devuelve la que construye el par.
6. ¿Por qué la unión de conjuntos sin etiquetas no es el coproducto? Piensa en A = B = {1}.
7. Demuestra que, en Set, A × 1 es isomorfo a A, donde 1 es un conjunto con un solo elemento. En un orden con un elemento máximo t, ¿cuál es el producto de a y t?
8. Entre los divisores de 12, comprueba la ley distributiva con a = 4, b = 3 y c = 6: calcula el máximo común divisor de a con el mínimo común múltiplo de b y c, y compáralo con el mínimo común múltiplo de los dos máximos comunes divisores.
9. En el lenguaje de Boole, 1 − x es la clase de los que no son X. Usa la ley del índice para demostrar que x(1 − x) = 0. ¿Qué dice esa ecuación en palabras?
10. Considera el orden formado solo por los números 2, 3, 12 y 18 con la relación "divide a". ¿Existe el producto de 12 y 18? ¿Existe el coproducto de 2 y 3?

## 14. Respuestas razonadas
1. Producto de 3 y 4: mcd = 1; coproducto: mcm = 12. Producto de 2 y 4: 2; coproducto: 4. Cuando un objeto está debajo del otro, el producto es el menor y el coproducto el mayor.
2. A × B tiene 6 elementos y A + B tiene 5.
3. Hay 2² = 4 funciones de X en A y 3² = 9 de X en B, así que 36 pares (f, g). Hay 6² = 36 funciones de X en A × B. Coinciden porque la propiedad universal establece una correspondencia uno a uno entre los pares (f, g) y las flechas hacia el producto.
4. El mismo objeto: la mayor cota inferior de a y a es a.
5. `def par(f, g): return lambda x: (f(x), g(x))`.
6. Con A = B = {1}, la unión es {1}, con un solo elemento. Si u y v mandan ese 1 a valores distintos de X, ninguna función desde {1} puede hacer las dos cosas a la vez. La unión disjunta tiene dos elementos, uno etiquetado como "de A" y otro como "de B", y ahí sí existe k.
7. A cada elemento a le corresponde el par (a, ∗), donde ∗ es el único elemento de 1, y a cada par (a, ∗) le corresponde a. Las dos funciones son inversas una de la otra, así que forman un isomorfismo. En un orden, todo a está debajo de t, así que a es una cota inferior de a y de t, y cualquier otra cota inferior está debajo de a: el producto es a. Es la versión en órdenes de la igualdad 1x = x de Boole.
8. El mínimo común múltiplo de 3 y 6 es 6, y el máximo común divisor de 4 y 6 es 2. Por otro lado, el máximo común divisor de 4 y 3 es 1 y el de 4 y 6 es 2, y el mínimo común múltiplo de 1 y 2 es 2. Las dos expresiones dan 2, como pide la ley.
9. Al multiplicar, x(1 − x) = x − xx. Por la ley del índice, xx = x, así que la expresión vale x − x = 0. En palabras: ninguna cosa es a la vez X y no X. Boole presentó este resultado en 1854 como una deducción del principio de contradicción a partir de la ley del índice, y lo consideró una de las pruebas de que sus leyes eran las del pensamiento.
10. Las cotas inferiores comunes de 12 y 18 son 2 y 3, y ninguna divide a la otra, así que no hay una mayor y el producto no existe. Las cotas superiores comunes de 2 y 3 son 12 y 18, y tampoco una divide a la otra, así que el coproducto tampoco existe. En los divisores de 36, los dos existirían: serían 6 y 6.

## 15. Conexión con la investigación
Las propiedades universales son el corazón de la teoría de categorías: casi todas las construcciones importantes, desde los límites hasta las adjunciones, se definen así. El módulo 02 generaliza el producto a los **límites**, que incluyen las intersecciones, los núcleos y las uniones de tablas en bases de datos. En teoría de tipos, la correspondencia de Curry y Howard identifica el producto con la conjunción lógica "y" y el coproducto con la disyunción "o", una conexión que el módulo 09 desarrolla.

La lectura de Boole tiene una larga descendencia. En 1938 Claude Shannon mostró en su tesis de maestría que el álgebra de Boole describe los circuitos de relevadores, y desde entonces es el lenguaje de todo el diseño digital. En los años sesenta y setenta, William Lawvere y Myles Tierney definieron los **topos**, categorías que se parecen a Set lo suficiente como para hacer matemáticas dentro de ellas. En un topos, los subobjetos de un objeto forman un orden con productos y coproductos, igual que las clases de Boole, pero ese orden no siempre cumple el principio del tercero excluido. La lógica que resulta, llamada intuicionista, es la que usan los asistentes de demostración como Lean y Coq, y explica por qué en ellos no siempre se puede razonar "o es cierto o es falso".

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Boole, "The Calculus of Logic" (1848), en Project Gutenberg](https://www.gutenberg.org/ebooks/69512) — el artículo completo, de unas quince páginas (inglés).
- [Boole, *An Investigation of the Laws of Thought* (1854), en Project Gutenberg](https://www.gutenberg.org/ebooks/15114) — el libro donde desarrolla el sistema; el capítulo II trata los signos y sus leyes (inglés).

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Products and Coproducts" muestra tuplas y `Either` (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 5 trata productos como caso de los límites (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 1 trata la mayor cota inferior y la menor cota superior en órdenes (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa (inglés).
