---
title: "02 · Funtores"
layout: default
nav_order: 2
permalink: /categorias/funtores/
parent: "01 · Categorías y composición"
---
# 02 · Funtores: mapas que respetan la composición

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** clase 01 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 presentan la definición de funtor, los funtores de la programación y los funtores entre órdenes, y comprueban sus leyes con código. Haz a mano el ejemplo de la sección 5 antes de correr el programa. La sección 8 es una lectura de Felix Klein, quien en 1872 propuso clasificar las geometrías por sus grupos de transformaciones; Eilenberg y Mac Lane presentaron la teoría de categorías como una continuación de esa idea. Las secciones 9 a 12 desarrollan cuatro temas que salen de la lectura: los funtores preservan los isomorfismos y por eso producen invariantes, las acciones de grupo son funtores, los funtores olvidadizos y libres, y los funtores contravariantes. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Definir un funtor entre dos categorías y enunciar sus dos leyes.
- Reconocer los funtores más usados en programación: la lista y el valor opcional.
- Comprobar con código si una supuesta operación `map` es de verdad un funtor.
- Ver que un funtor entre órdenes es lo mismo que una función monótona.
- Explicar por qué los funtores permiten trasladar razonamientos de una categoría a otra.
- Demostrar que un funtor lleva isomorfismos a isomorfismos y usarlo para probar que dos objetos no son isomorfos.
- Ver una acción de grupo como un funtor y reconocer en ella la idea de invariante de Klein.
- Distinguir un funtor olvidadizo de uno libre, con la lista como ejemplo.
- Reconocer un funtor contravariante, como la preimagen de los subconjuntos.
- Leer el programa de Erlangen de Klein y relacionarlo con la teoría de categorías.

## 1. Intuición: traducir sin romper la estructura

Una categoría es una red de flechas que se componen. Si quieres comparar dos categorías, necesitas una traducción que lleve objetos a objetos y flechas a flechas, y que no rompa la forma en que las flechas se encadenan. Esa traducción es un **funtor**.

En programación los usas todo el tiempo. Si tienes una función que convierte un entero en texto, la operación `map` la convierte en una función que transforma una lista de enteros en una lista de textos. La lista "levanta" la función a otro nivel sin cambiar lo que hace con cada elemento.

Una comparación con los mapas geográficos ayuda. Un mapa de una ciudad lleva cada lugar a un punto del papel y cada camino a una línea. Es útil porque respeta la estructura: si dos calles se encuentran en la ciudad, sus líneas se encuentran en el mapa, y si un camino es la continuación de otro, su línea es la continuación de la otra. Un mapa que dibujara bien cada calle pero las pegara al revés sería inútil para orientarse. Un funtor es un mapa de este tipo entre dos categorías: puede perder información, como un mapa pierde la altura de los edificios, pero nunca rompe la manera en que las flechas se encadenan.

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

Escrita como diagrama, la segunda ley dice que el triángulo formado por F(f), F(g) y F(g ∘ f) conmuta en D. Por eso a veces se dice que un funtor lleva diagramas que conmutan a diagramas que conmutan: cualquier ecuación entre composiciones que valga en C sigue valiendo después de aplicar F. Esta es la propiedad que hace a los funtores tan útiles para razonar. Un cálculo hecho en C se puede repetir en D sin rehacerlo, solo aplicando F a cada flecha.

Los funtores también se componen. Si F va de C a D y G va de D a E, entonces G ∘ F, que aplica primero F y luego G a cada objeto y a cada flecha, es un funtor de C a E, y cumple las dos leyes porque las cumplen F y G. Hay además un funtor identidad en cada categoría. Así que las categorías, con los funtores como flechas, forman a su vez una categoría, que se llama **Cat**. La teoría se aplica a sí misma, y la clase 03 da un paso más al estudiar las flechas entre funtores.

## 3. Dos funtores de la programación

**La lista.** A cada tipo A le asigna el tipo "lista de A". A cada función f le asigna la función que aplica f a cada elemento. Aplicar la identidad a cada elemento deja la lista igual, y aplicar f y luego g a cada elemento es lo mismo que aplicar g ∘ f a cada elemento.

**El valor opcional.** A cada tipo A le asigna "A o nada", que en Python se representa con `None` cuando falta el valor. A cada función f le asigna la función que aplica f si hay valor y devuelve `None` si no lo hay. En Haskell se llama `Maybe`; en Rust, `Option`; en Java, `Optional`.

Los dos funtores van de la categoría de tipos y funciones a ella misma. Un funtor de una categoría en sí misma se llama **endofuntor**, y casi todos los funtores de la programación lo son.

Hay otros que conviene conocer. El **funtor constante** en un tipo K manda todos los tipos a K y todas las funciones a la identidad de K; cumple las leyes sin esfuerzo, y aparece cuando una parte de una estructura no depende del tipo de los elementos. El **funtor de pares con un tipo fijo** manda A a los pares (K, A) y cada función f a la función que deja quieta la primera componente y aplica f a la segunda; en programación modela un valor acompañado de un dato extra, como un registro o un contador. Y el **funtor de funciones con un dominio fijo** manda A a las funciones de K en A y cada f a la función que compone con f por la izquierda: a una función h le asigna f ∘ h. Este último es la base del funtor lector de la programación funcional, que modela cálculos que dependen de una configuración. En todos ellos, comprobar las leyes es un ejercicio de dos líneas, y el ejercicio 2 de esta clase lo hace con los pares.

## 4. Funtores entre órdenes

Si C y D son órdenes vistos como categorías, entre dos objetos hay como mucho una flecha. Un funtor F tiene que llevar cada flecha a ≤ b a una flecha F(a) ≤ F(b). Así que un funtor entre órdenes es exactamente una **función monótona**: una que conserva el orden. Las leyes se cumplen solas, porque entre dos objetos solo hay una flecha posible.

Ejemplo a mano con los divisores de 12 y la relación "divide a". La función que multiplica por 2 es un funtor hacia los números naturales con la divisibilidad: si a divide a b, 2a divide a 2b. La función que suma 1 no lo es: 1 divide a 2, pero 2 no divide a 3.

Hay un funtor entre órdenes especialmente útil. Toma los divisores de 12 con la divisibilidad y los números enteros con la relación ≤. La función que lleva cada divisor a su número de factores primos contados con repetición, 0 para 1, 1 para 2 y para 3, 2 para 4 y para 6, y 3 para 12, es monótona: si a divide a b, b tiene al menos tantos factores primos como a. Es un funtor, y como todo funtor, traslada información. Por ejemplo, como 4 tiene dos factores primos y 3 tiene uno, 4 no puede dividir a 3: si lo hiciera, el funtor llevaría esa flecha a una flecha 2 ≤ 1, que no existe. Un funtor sirve así para demostrar que una flecha no existe, una idea que la sección 9 aplica a los isomorfismos.

## 5. Ejemplo a mano: la ley de composición en listas

Toma f(n) = n + 1, g(n) = 3n y la lista [1, 2].

- Componer primero: g ∘ f lleva 1 a 6 y 2 a 9, así que el `map` de g ∘ f da [6, 9].
- Traducir primero: el `map` de f da [2, 3] y el `map` de g sobre eso da [6, 9].

Coinciden, como exige la ley. Ahora imagina un `map` defectuoso que, además de aplicar la función, descarta el último elemento. Sobre [1, 2] daría [6] en un caso y [] en el otro, porque al traducir por separado se descartan dos elementos en lugar de uno. No es un funtor.

Hay impostores más sutiles, que sí respetan la composición pero no las identidades, o que cumplen las leyes en algunas listas y no en otras. Un ejemplo es un `map` que aplica la función solo a los elementos de las posiciones pares y deja los demás como están. Sobre listas de enteros con funciones de enteros en enteros pasa todas las pruebas de la sección 6, pero no se puede usar con una función que convierte enteros en textos, porque la lista resultante mezclaría enteros y textos, y no sería una lista del tipo de llegada. Un funtor tiene que llevar cada flecha f: A → B a una flecha F(A) → F(B), y esa condición sobre los tipos es parte de la definición, no un detalle.

## 6. Ejemplo en Python sin dependencias

El programa define los funtores lista y opcional, comprueba sus dos leyes sobre muestras, desenmascara un impostor y verifica qué funciones entre los divisores de 12 son funtores.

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

Como práctica, agrega al programa el funtor de pares con un tipo fijo de la sección 3. Representa sus valores como tuplas (k, a) y escribe `fmap_par = lambda f: lambda p: (p[0], f(p[1]))`. Comprueba sus leyes con la función `cumple_leyes` y algunas muestras. Después escribe la preimagen de la sección 12 con conjuntos de Python y comprueba que invierte el orden de la composición.

## 7. Por qué importa

Las leyes de funtor son lo que permite optimizar sin cambiar el significado. Un compilador o una biblioteca de datos puede fusionar dos recorridos `map(g, map(f, xs))` en uno solo `map(g ∘ f, xs)` precisamente porque la segunda ley garantiza que el resultado es el mismo. Y fuera de la programación, los funtores son el modo de comparar mundos distintos: en topología, la homología es un funtor que lleva espacios a grupos y funciones continuas a homomorfismos, de modo que una pregunta difícil sobre espacios se traduce a una pregunta más fácil sobre álgebra.

La fusión de recorridos no es solo una curiosidad. En una biblioteca de datos que procesa millones de filas, cada recorrido cuesta leer y escribir la memoria entera; fusionar diez transformaciones en un solo recorrido puede hacer el programa varias veces más rápido. Las bibliotecas de procesamiento por lotes y los compiladores de Haskell aplican esta regla de manera automática, y pueden hacerlo sin preguntarle al programador justamente porque la ley de composición garantiza que el resultado no cambia. Si alguien definiera un `map` que no cumpliera la ley, esas optimizaciones cambiarían el significado del programa en silencio.

## 8. Lectura: Klein, el programa de Erlangen

**Contexto.** En 1872, Felix Klein tenía 23 años y acababa de ser nombrado profesor en la Universidad de Erlangen, en Baviera. Era costumbre que un profesor nuevo presentara un programa de investigación, y Klein escribió un folleto con un título modesto, "Consideraciones comparativas sobre las investigaciones geométricas recientes", que hoy se conoce como el programa de Erlangen. En ese momento la geometría se había dividido en muchas ramas que parecían no tener relación: la euclidiana, la proyectiva, la de las transformaciones por radios recíprocos, la que más tarde se llamaría topología. Klein, en colaboración con el noruego Sophus Lie, propuso un principio que las ordenaba todas: cada geometría es el estudio de las propiedades que no cambian bajo un grupo de transformaciones. Más de setenta años después, Eilenberg y Mac Lane escribieron en el artículo que fundó la teoría de categorías que su trabajo podía verse como una continuación del programa de Erlangen, en el que el espacio con su grupo de transformaciones se generaliza a una categoría con su álgebra de flechas.

> El concepto más esencial, necesario en las explicaciones que siguen, es el de un grupo de cambios del espacio. Cualquier número de transformaciones del espacio, compuestas, da siempre de nuevo una transformación. Si una serie dada de transformaciones tiene la propiedad de que todo cambio que resulta de componer las que le pertenecen le pertenece a ella misma, la serie se llamará un grupo de transformaciones.
>
> [...] Hay transformaciones del espacio que dejan sin cambio las propiedades geométricas de las figuras espaciales. Las propiedades geométricas son, en efecto, por su concepto mismo, independientes de la posición que ocupa en el espacio la figura que se estudia, de su tamaño absoluto y, finalmente, también del sentido en que están ordenadas sus partes. Las propiedades de una figura espacial quedan, pues, sin cambio bajo todos los movimientos del espacio, bajo sus transformaciones de semejanza, bajo el proceso de la reflexión y bajo todas las transformaciones que se componen de estas. Al conjunto de todas estas transformaciones lo llamamos el grupo principal de cambios del espacio: las propiedades geométricas no cambian por las transformaciones del grupo principal. También puede decirse a la inversa: las propiedades geométricas se caracterizan por su invariabilidad frente a las transformaciones del grupo principal.
>
> [...] Como generalización de la geometría surge así el siguiente problema general: dada una variedad y en ella un grupo de transformaciones, estudiar las figuras que pertenecen a la variedad respecto de aquellas propiedades que no se alteran por las transformaciones del grupo.
>
> — Klein, *Vergleichende Betrachtungen über neuere geometrische Forschungen*, § 1, 1872 (traducción propia desde el alemán)

Unas páginas después, Klein formula un principio de traslado:

> Supongamos que se ha estudiado una variedad A tomando como base un grupo B. Si luego se lleva A, mediante una transformación cualquiera, a otra variedad A′, el grupo B de cambios que transformaban A en sí misma se convierte en un grupo B′, cuyas transformaciones se refieren a A′. Es entonces un principio evidente que el modo de tratar A con base en B da el modo de tratar A′ con base en B′; es decir, toda propiedad que tiene una figura contenida en A respecto del grupo B da una propiedad de la figura correspondiente en A′ respecto del grupo B′.
>
> [...] Lo esencial es, pues, el grupo de transformaciones; el número de dimensiones que queramos atribuir a una variedad aparece como algo secundario.
>
> — Klein, *Vergleichende Betrachtungen*, §§ 4 y 5 (traducción propia)

**Preguntas guía.**

1. La definición de grupo de Klein solo pide que la composición de transformaciones del grupo esté en el grupo. ¿Qué piden hoy además las definiciones de grupo? ¿A qué estructura de la clase 01 se parece más la definición de Klein?
2. Según Klein, ¿qué tienen en común las propiedades geométricas? Da un ejemplo de propiedad de un triángulo que no sea geométrica en su sentido.
3. Klein dice que las propiedades geométricas se caracterizan por no cambiar bajo el grupo principal. ¿Qué pasa con la lista de propiedades si el grupo se hace más grande, por ejemplo si se agregan las transformaciones proyectivas?
4. En el principio de traslado, una transformación lleva A a A′ y el grupo B a un grupo B′. ¿Cómo se obtiene una transformación de B′ a partir de una de B? Escríbelo como una composición.
5. La última frase dice que lo esencial es el grupo y no la variedad. ¿Qué relación tiene con la idea de la clase 01 de que en una categoría importan las flechas más que los objetos?

**Comentario.** La definición de Klein es más pobre que la moderna: solo exige que el conjunto de transformaciones sea cerrado bajo composición. Las definiciones de hoy piden además que esté la identidad y que cada transformación tenga una inversa en el grupo. En los ejemplos de Klein esas condiciones se cumplen, porque los movimientos se pueden deshacer, pero no las enuncia. Lo curioso es que, sin ellas, lo que Klein describe es casi exactamente una categoría de un solo objeto, el espacio, cuyas flechas son las transformaciones y cuya composición es la de siempre. Un grupo, en el lenguaje de la clase 01, es una categoría de un objeto en la que toda flecha es un isomorfismo.

Las propiedades geométricas de Klein son las que no cambian al mover la figura, cambiarle el tamaño o reflejarla: los ángulos de un triángulo, la razón entre sus lados, si es isósceles. Una propiedad como "el vértice A está a la izquierda del vértice B" o "el lado más largo mide 3 centímetros" no es geométrica en su sentido, porque cambia con una reflexión o con una semejanza. La idea decisiva viene después. Si se agranda el grupo, hay menos propiedades que sobreviven: las transformaciones proyectivas, que son las de una sombra o de una perspectiva, no conservan los ángulos ni las razones entre longitudes, pero sí conservan que tres puntos estén alineados. Cada grupo define una geometría, y los grupos más grandes dan geometrías más pobres pero más generales. La topología, que Klein menciona más adelante con el nombre de análisis situs, es la geometría del grupo de todas las deformaciones continuas, en la que un círculo y un cuadrado son la misma figura.

El principio de traslado de los §§ 4 y 5 es el que más se parece a un funtor. Si T lleva A a A′, cada transformación b de A da una transformación de A′, la que deshace T, aplica b y vuelve a aplicar T: T ∘ b ∘ T⁻¹. Esa asignación respeta la composición, porque (T ∘ b ∘ T⁻¹) ∘ (T ∘ c ∘ T⁻¹) = T ∘ (b ∘ c) ∘ T⁻¹, y respeta la identidad. Es un funtor entre los dos grupos vistos como categorías, y la sección 10 muestra que estas son exactamente las acciones de grupo. Lo que Klein llama un principio evidente es la observación de que un funtor traslada propiedades: lo que se demuestra en un lado vale en el otro.

La última frase resume el programa en una línea, y es una frase que cualquier categorista podría firmar. Klein dice que una geometría no se define por su espacio, sino por su grupo, igual que la clase 01 dijo que un objeto se describe por sus flechas. Eilenberg y Mac Lane dieron el paso siguiente: si lo que importa son las transformaciones, hay que estudiar también las transformaciones entre estructuras distintas, no solo las de una estructura en sí misma. Eso son los funtores.

## 9. Los funtores preservan los isomorfismos

Si f: A → B es un isomorfismo con inversa g, entonces F(f) es un isomorfismo con inversa F(g). La demostración usa las dos leyes de funtor y nada más:

$$
F(g) \circ F(f) = F(g \circ f) = F(\mathrm{id}_A) = \mathrm{id}_{F(A)},
$$

y lo mismo en el otro orden. Este hecho sencillo es una de las herramientas más usadas de las matemáticas, porque permite demostrar que dos objetos **no** son isomorfos. Si F(A) y F(B) no son isomorfos en D, entonces A y B no pueden ser isomorfos en C. Un funtor que se usa así se llama un **invariante**.

Un ejemplo con conjuntos: el funtor que manda cada conjunto finito a su número de elementos, visto como un objeto de un orden discreto, en el que solo hay identidades, es un invariante. Si dos conjuntos tienen números de elementos distintos, no hay biyección entre ellos. Un ejemplo de la topología: la homología de una esfera y la de un toro son distintas, así que ninguna deformación continua convierte una en otro. Es exactamente lo que Klein buscaba: una propiedad que no cambia bajo las transformaciones del grupo sirve para distinguir figuras que el grupo no puede llevar una en otra.

Un invariante solo funciona en una dirección. Si F(A) y F(B) son isomorfos, no se puede concluir que A y B lo sean: el número de elementos de dos grupos puede coincidir sin que los grupos sean isomorfos, y dos espacios pueden tener la misma homología sin ser equivalentes. Un funtor pierde información, como cualquier mapa, y por eso la búsqueda de invariantes cada vez más finos es una parte central de la topología y del álgebra.

## 10. Las acciones de grupo son funtores

Un grupo G puede verse como una categoría con un solo objeto, que llamaremos ⋆, cuyas flechas son los elementos de G, como un monoide de la clase 01 en el que todo elemento tiene inverso. Un funtor F de G a Set manda el único objeto ⋆ a un conjunto X = F(⋆), y cada elemento g a una función F(g): X → X. Las leyes de funtor dicen que F(e) es la identidad de X, si e es el neutro del grupo, y que F(g ∘ h) = F(g) ∘ F(h). Eso es exactamente lo que los algebristas llaman una **acción** del grupo G sobre el conjunto X.

Toma las rotaciones de un cuadrado: el grupo de cuatro elementos generado por la rotación r de un cuarto de vuelta, con r ∘ r ∘ r ∘ r = e. Actúa sobre el conjunto de las cuatro esquinas, numeradas 0, 1, 2 y 3: la rotación r manda la esquina k a la esquina k + 1, contando de 4 en 4. Las leyes se cumplen, porque girar dos veces es aplicar dos veces la función. Pero el mismo grupo actúa sobre otros conjuntos: sobre las dos diagonales del cuadrado, que r intercambia, o sobre las coloraciones de las esquinas en blanco y negro, que r hace girar. Cada acción es un funtor distinto del mismo grupo.

En este lenguaje, el programa de Klein dice: dada una acción de un grupo sobre un espacio, estudia las funciones de las figuras que no cambian al aplicar el grupo. Para las coloraciones del cuadrado, el número de esquinas negras es un invariante; si dos coloraciones tienen distinto número de esquinas negras, ninguna rotación lleva una a la otra. El ejercicio 10 te pide encontrar dos coloraciones con el mismo número de esquinas negras que tampoco se pueden llevar una a la otra, lo que muestra que ese invariante no es completo.

En aprendizaje automático, esta es la idea de la **equivariancia**: una red convolucional para imágenes se diseña para que desplazar la imagen de entrada desplace igual el mapa de características de salida. En el lenguaje de esta clase, la red conmuta con la acción del grupo de los desplazamientos, y la clase 03 le dará a esa propiedad su nombre preciso.

## 11. Funtores olvidadizos y funtores libres

Muchas categorías tienen objetos que son conjuntos con estructura: los monoides, los grupos, los órdenes, los espacios topológicos. Todas tienen un funtor hacia Set que simplemente **olvida** la estructura: manda cada monoide a su conjunto de elementos y cada homomorfismo a la misma función, vista sin más. Se llama **funtor olvidadizo**. Cumple las leyes trivialmente, porque no hace nada con las flechas.

Lo interesante es que muchos funtores olvidadizos tienen un compañero que va en la dirección contraria y construye estructura de la manera más económica posible. El ejemplo más importante para la programación es la lista. A cada conjunto A, el **monoide libre** sobre A le asigna el conjunto de las listas de elementos de A, con la concatenación como operación y la lista vacía como neutro. Es libre en el sentido de la sección 12 de la clase 01: no impone ninguna ecuación entre listas, salvo las que exige ser un monoide. Y es un funtor de Set en la categoría de los monoides: una función f: A → B da un homomorfismo de las listas de A en las listas de B, que es justamente el `map` de la sección 3, porque aplicar f a cada elemento respeta la concatenación.

La propiedad que hace especial a la lista es esta: si tienes una función de A en los elementos de un monoide cualquiera M, hay exactamente un homomorfismo de las listas de A en M que la extiende, y es el que aplica la función a cada elemento y combina los resultados con la operación de M. Esa es la función `reduce`, o `fold`, de la programación funcional. Contar la longitud de una lista, sumar sus elementos o concatenar sus textos son casos particulares, cada uno con un monoide distinto. La relación entre el funtor libre y el olvidadizo tiene un nombre, **adjunción**, y es el tema del módulo 04 del curso.

## 12. Funtores contravariantes

El ejercicio 4 de esta clase muestra una función que invierte el orden: 12/n lleva cada divisor de 12 a su complemento, y si a divide a b, entonces 12/b divide a 12/a. Un funtor que invierte la dirección de las flechas se llama **contravariante**. Formalmente, es un funtor ordinario de la categoría opuesta Cᵒᵖ, de la clase 01, en D, y en lugar de la ley de composición usual cumple F(g ∘ f) = F(f) ∘ F(g).

El ejemplo más importante es la **preimagen**. A cada conjunto A le asigna el conjunto de sus subconjuntos, y a cada función f: A → B le asigna la función que va al revés, de los subconjuntos de B a los subconjuntos de A, y que manda cada subconjunto S de B a los elementos de A que f manda dentro de S. Es contravariante: la preimagen de una composición g ∘ f es la preimagen de f aplicada después de la de g, porque para que g(f(x)) caiga en S, f(x) tiene que caer en la preimagen de S por g.

La contravariancia aparece en cuanto se trabaja con propiedades en lugar de con elementos. Un subconjunto es una propiedad de los elementos, y la preimagen dice cómo una función traslada propiedades de su destino a su origen: si sabes qué significa "ser par" para los enteros y tienes una función de las palabras en los enteros que cuenta las letras, la preimagen te da la propiedad "tener un número par de letras". En programación, el mismo fenómeno aparece con las funciones que consumen datos, como los validadores o los comparadores: un comparador de enteros, compuesto con la función que cuenta las letras, da un comparador de palabras, pero la flecha va al revés de la función.

## 13. Ejercicios

1. Comprueba a mano la ley de composición del funtor opcional con f(n) = n + 1, g(n) = 3n y el valor `None`. ¿Y con el valor 4?
2. Define un funtor "par" que a cada tipo A le asigne los pares (A, A) y a cada función f la función que la aplica a las dos componentes. Comprueba sus leyes.
3. ¿Es un funtor la operación que a cada f le asigna la función que aplica f a cada elemento y después ordena la lista? Prueba con la lista [2, 1].
4. Entre los divisores de 12, ¿es monótona la función que lleva cada número a su cuadrado? ¿Y la que lo lleva a 12 dividido entre el número?
5. Un monoide es una categoría de un objeto. ¿Qué es un funtor entre dos monoides vistos como categorías?
6. ¿Por qué la ley de identidad no se sigue de la de composición? Piensa en un funtor que mande todas las flechas a una misma flecha que no es la identidad.
7. Para cada propiedad de un triángulo en el plano, di si es geométrica en el sentido de Klein, es decir, si no cambia por movimientos, semejanzas y reflexiones: a) tener un ángulo recto; b) tener un lado de 5 centímetros; c) tener un lado horizontal; d) la razón entre su lado más largo y el más corto.
8. Demuestra que el monoide de las cadenas sobre el alfabeto {a, b}, con la concatenación, no es isomorfo al de los naturales con la suma. Pista: cuenta en cada uno los elementos distintos del neutro que no se pueden escribir como producto de dos elementos distintos del neutro, y usa la idea de invariante de la sección 9.
9. Sea f: {1, 2, 3} → {a, b} con f(1) = f(2) = a y f(3) = b, y g: {a, b} → {x} la única función posible. Calcula la preimagen por f de {a}, la preimagen por g de {x} y la preimagen por g ∘ f de {x}. Comprueba la ley de los funtores contravariantes.
10. En la acción de las rotaciones del cuadrado sobre las coloraciones de sus esquinas en blanco y negro, encuentra dos coloraciones con dos esquinas negras que ninguna rotación lleve una a la otra. ¿Cuántas coloraciones distintas hay si se consideran iguales las que difieren por una rotación?


## 14. Respuestas razonadas

1. Con `None`, los dos caminos devuelven `None`. Con 4, g ∘ f da 15, y aplicar f y luego g también da 15.
2. La identidad aplicada a las dos componentes deja el par igual, y aplicar f y luego g a cada componente es aplicar g ∘ f a cada componente. Es un funtor.
3. No. Ya falla la ley de identidad: aplicar la identidad a cada elemento y después ordenar convierte [2, 1] en [1, 2], y un funtor tendría que dejar la lista igual.
4. El cuadrado sí: si a divide a b, a² divide a b². La función 12/n invierte el orden: 1 divide a 2, pero 12 no divide a 6. Es un funtor hacia el orden al revés, lo que se llama un funtor **contravariante**.
5. Una función entre los dos monoides que respeta la operación y lleva el neutro al neutro: un **homomorfismo de monoides**. La longitud de una cadena es un ejemplo, de las cadenas con la concatenación a los naturales con la suma.
6. Si todas las flechas van a una flecha e que cumple e ∘ e = e pero no es la identidad, la composición se respeta y la identidad no. Por eso las dos leyes se piden por separado.
7. a) Sí: un ángulo recto sigue siéndolo tras moverlo, reflejarlo o cambiar la escala. b) No: una semejanza cambia las longitudes. c) No: una rotación cambia la dirección de los lados. d) Sí: una semejanza multiplica todos los lados por el mismo factor, y las razones no cambian.
8. Con un alfabeto de dos letras, a y b, hay dos cadenas de longitud 1 que no se pueden escribir como concatenación de dos cadenas no vacías: a y b. En los naturales con la suma solo hay un elemento distinto de 0 que no es suma de dos distintos de 0: el 1. Un isomorfismo de monoides llevaría los elementos "indescomponibles" de uno a los del otro, porque respeta la operación y el neutro, así que el número de esos elementos es un invariante. Como 2 es distinto de 1, los monoides no son isomorfos. Con un alfabeto de una sola letra, en cambio, las cadenas y los naturales sí son isomorfos, con la longitud como isomorfismo.
9. La preimagen por f de {a} es {1, 2}. La preimagen por g de {x} es {a, b}, y su preimagen por f es {1, 2, 3}. La preimagen por g ∘ f de {x} es también {1, 2, 3}. Coinciden, y fíjate en el orden: primero se aplicó la preimagen de g y después la de f, al revés que en g ∘ f.
10. Las coloraciones con las dos esquinas negras vecinas, como 0 y 1, y con las dos negras opuestas, como 0 y 2. Una rotación lleva esquinas vecinas a esquinas vecinas, así que nunca convierte una en la otra. En total hay 2⁴ = 16 coloraciones, y salvo rotación quedan seis: toda blanca, una negra, dos negras vecinas, dos negras opuestas, tres negras y toda negra. Contarlas en general es el tema del lema de Burnside, un resultado clásico sobre acciones de grupo.


## 15. Conexión con la investigación

Los funtores aparecieron en el mismo artículo de 1945 de Eilenberg y Mac Lane que fundó la teoría, para formalizar la idea de que la homología se comporta bien con las funciones continuas. En programación funcional, la clase `Functor` de Haskell codifica exactamente esta definición, y sus leyes se usan para justificar optimizaciones del compilador. En aprendizaje automático, las redes que respetan simetrías, como las convolucionales, se estudian como funciones que conmutan con la acción de un grupo, y una acción de grupo es un funtor desde el grupo visto como categoría de un objeto.

La herencia de Klein sigue muy presente. En física, las simetrías de un sistema se describen con acciones de grupo, y los teoremas de conservación, como el de la energía o el del momento, son invariantes en el sentido del programa de Erlangen. En el aprendizaje automático, el programa de investigación llamado aprendizaje profundo geométrico, propuesto alrededor de 2021 por Michael Bronstein y sus colaboradores, se presenta explícitamente como un programa de Erlangen para las redes neuronales: clasifica las arquitecturas, desde las convolucionales hasta las de grafos y los transformadores, por el grupo de simetrías que respetan. Y en la teoría de tipos, los funtores contravariantes de la sección 12 son la base de la noción de varianza de los lenguajes con genéricos, que decide si una lista de gatos puede usarse donde se espera una lista de animales.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Klein, *Vergleichende Betrachtungen über neuere geometrische Forschungen*, en Project Gutenberg](https://gutenberg.org/ebooks/38033) — el programa de Erlangen completo, con sus notas (alemán).

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Functors" muestra la lista y `Maybe` en Haskell y C++, y los capítulos siguientes tratan los funtores lector y contravariantes (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — la sección 1.2 define funtores con ejemplos de álgebra y topología, incluidos los olvidadizos, los libres y las acciones de grupo (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 1 trata las funciones monótonas entre órdenes (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa (inglés).
