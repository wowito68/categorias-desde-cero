---
title: "03 · Transformaciones naturales"
layout: default
nav_order: 3
permalink: /categorias/transformaciones-naturales/
parent: "01 · Categorías y composición"
---
# 03 · Transformaciones naturales: mapas entre funtores

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 10.

**Requisitos previos:** clases 01 y 02 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 presentan la definición de transformación natural, sus ejemplos en programación y la manera de comprobar la naturalidad con código. Haz a mano los dos cuadrados de la sección 4 antes de correr el programa. La sección 7 es una lectura de Henri Poincaré, quien en 1902 escribió que los matemáticos no estudian objetos sino relaciones, y que les da igual reemplazar unos objetos por otros si las relaciones no cambian; esa es, en el fondo, la idea que la naturalidad hace precisa. Las secciones 8 a 10 desarrollan tres temas: los isomorfismos naturales y el ejemplo del doble dual que motivó la teoría, las transformaciones naturales entre acciones de grupo, que son los mapas equivariantes, y las construcciones que no son naturales porque dependen de una elección. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Definir una transformación natural entre dos funtores y dibujar su cuadrado de naturalidad.
- Reconocer funciones naturales de la programación: tomar el primer elemento, invertir una lista, aplanar.
- Distinguir una función que solo reordena la estructura de una que mira los valores.
- Comprobar la naturalidad con código y encontrar el contraejemplo cuando falla.
- Entender por qué la teoría de categorías se inventó para hablar de esta idea.
- Definir un **isomorfismo natural** y explicar el ejemplo del doble dual con conjuntos y con vectores.
- Ver los mapas equivariantes entre acciones de grupo como transformaciones naturales.
- Reconocer cuándo una construcción no es natural porque depende de una elección arbitraria.
- Leer los pasajes de Poincaré sobre las relaciones y relacionarlos con la idea de naturalidad.

## 1. Intuición: hacer lo mismo para todos los tipos

Piensa en la función que invierte una lista. Funciona igual para una lista de enteros, de textos o de imágenes: nunca mira los elementos, solo cambia su posición. En cambio, una función que se queda con los números positivos solo tiene sentido para listas de números, y su resultado depende de los valores.

Las funciones del primer tipo tienen una propiedad notable: da igual si primero transformas los elementos y luego inviertes, o si primero inviertes y luego transformas. Esa propiedad se llama **naturalidad**, y es la idea por la que Eilenberg y Mac Lane inventaron la teoría de categorías.

Antes de 1945 los matemáticos ya usaban la palabra "natural" de manera informal. Decían que una construcción era natural cuando no dependía de ninguna elección arbitraria, como elegir un sistema de coordenadas o un orden para los elementos de un conjunto. Todos reconocían la diferencia cuando la veían, pero nadie sabía definirla. Eilenberg y Mac Lane se dieron cuenta de que, para decir con precisión qué significa que una construcción no dependa de elecciones, hay que decir respecto de qué transformaciones no depende. Para eso necesitaban hablar de todas las flechas de una categoría a la vez, de cómo un funtor las traduce y de cuándo una familia de flechas es compatible con esas traducciones. Así nacieron las tres nociones de este módulo, y por eso la tercera es la razón de las otras dos.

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

$$
\begin{array}{ccc}
F(A) & \xrightarrow{\;F(f)\;} & F(B) \\
{\scriptstyle \alpha_A}\downarrow & & \downarrow{\scriptstyle \alpha_B} \\
G(A) & \xrightarrow{\;G(f)\;} & G(B)
\end{array}
$$

Hay dos maneras de leer el cuadrado, y conviene tener las dos. La primera es como una regla de intercambio: da igual aplicar primero la transformación y después la función, o primero la función y después la transformación. La segunda es como una afirmación de uniformidad: las componentes de α no son flechas independientes elegidas una por una para cada objeto, sino una sola receta que funciona igual en todos, porque el cuadrado obliga a cada componente a ser compatible con todas las demás a través de las flechas de C. Si A y B son isomorfos, por ejemplo, el cuadrado obliga a que la componente en B sea la traducción de la componente en A a través del isomorfismo, sin libertad para escogerla de otra manera.

## 3. Ejemplos de la programación

**Primer elemento.** Va del funtor lista al funtor opcional: a una lista le asigna su primer elemento, o `None` si está vacía. Tiene una componente para cada tipo, y todas hacen lo mismo.

**Invertir.** Va del funtor lista a sí mismo.

**Aplanar.** Convierte una lista de listas en una lista, concatenando. Va del funtor "lista de listas" al funtor lista.

En los tres casos la función solo reorganiza la estructura. En lenguajes con tipos como Haskell, una función con un tipo genérico como "para todo a, de lista de a a opcional de a" es automáticamente natural: el sistema de tipos le impide mirar los valores. Este resultado se conoce como el teorema de la parametricidad, o "teoremas gratis".

Hay otros ejemplos que conviene tener a mano. **Envolver**, que manda un valor x a la lista [x] de un solo elemento, va del funtor identidad al funtor lista. **Duplicar**, que manda x al par (x, x), va del funtor identidad al funtor de pares de la clase 02. **Intercambiar**, que manda el par (x, y) a (y, x), va del funtor de pares a sí mismo. Y **aplanar un opcional dentro de otro**, que manda "nada" y "algo con nada" a "nada", y "algo con algo con x" a "algo con x", va del funtor opcional compuesto consigo mismo al funtor opcional. Esta última, junto con envolver, es la estructura de las mónadas, el tema del módulo 06. En todos los casos, una buena prueba mental de naturalidad es preguntarse: ¿podría escribir esta función sin saber nada del tipo de los elementos? Si la respuesta es sí, casi seguro es natural.

## 4. Ejemplo a mano

Con la función "primero" y f(n) = n + 1 sobre la lista [2, −1, 5]:

- Primero transformar: la lista se vuelve [3, 0, 6] y su primer elemento es 3.
- Primero tomar: el primer elemento es 2 y al transformarlo da 3.

El cuadrado conmuta. Ahora con la función que se queda con los positivos y la lista [−4, 0]:

- Primero filtrar: no queda nada, y transformar una lista vacía da [].
- Primero transformar: la lista se vuelve [−3, 1] y al filtrar queda [1].

El cuadrado no conmuta, así que filtrar positivos no es una transformación natural. El motivo es el que esperábamos: el resultado depende de los valores.

Un tercer caso enseña algo más. Toma la función "envolver", que manda un número n a la lista [n], y la función f(n) = n + 1, con el valor 7. Envolver y luego transformar con el `map` de la lista da [8]; transformar y luego envolver da también [8]. El cuadrado conmuta, aunque el origen sea el funtor identidad y no una lista. La naturalidad no exige que los dos funtores sean del mismo tipo de estructura, sino que la transformación sea compatible con la manera en que cada uno trata las funciones. Para el funtor identidad, tratar la función f es simplemente aplicarla.

## 5. Ejemplo en Python sin dependencias

El programa comprueba el cuadrado de naturalidad para tres funciones de listas, con varias funciones y varias listas de muestra, y devuelve el primer contraejemplo que encuentra.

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

Como práctica, agrega a la lista de candidatos la función "envolver" de la sección 3, `lambda x: [x]`, con `fmap_origen = lambda f: f`, que es el funtor identidad, y `fmap_destino = fmap_lista`. Las muestras ya no son listas sino valores sueltos, por ejemplo `[0, 3, -2]`. Después prueba la función "ordenar", `sorted`, y busca con qué función de la lista falla. Fíjate en que con `sumar_uno` el cuadrado de ordenar sí conmuta: una función creciente no cambia el orden. Un contraejemplo necesita una función que lo invierta, como `negar`.

## 6. Composición de transformaciones naturales

Si α va de F a G y β va de G a H, la composición tiene como componente en A la flecha compuesta de las dos componentes, primero α y después β. Es natural porque se pueden pegar los dos cuadrados uno debajo del otro. Así, los funtores de C a D y las transformaciones naturales entre ellos forman a su vez una categoría. Esta construcción, categorías cuyos objetos son funtores, es una de las razones por las que la teoría es tan poderosa: cada nivel de abstracción se estudia con las mismas herramientas.

Un ejemplo concreto: "invertir" va de la lista a la lista y "primero" va de la lista al opcional. Su composición, primero invertir y luego tomar el primero, es la función "último", que va de la lista al opcional y es natural sin necesidad de comprobarlo, porque es la composición de dos transformaciones naturales. Este es el tipo de razonamiento que la categoría de funtores permite: en lugar de verificar cada función nueva, se la construye con piezas ya verificadas.

Hay una segunda manera de combinar transformaciones naturales, llamada composición horizontal, que se usa cuando los funtores mismos se componen. Si α va de F a G, con F y G de C a D, y H es un funtor de D a E, entonces aplicar H a cada componente de α da una transformación natural de H ∘ F a H ∘ G. Por ejemplo, "invertir" aplicado dentro de un opcional da una transformación del opcional de listas al opcional de listas, que invierte la lista si hay una y deja la ausencia como está. En programación esto es lo que pasa cuando se escribe `fmap(invertir)` sobre un valor opcional: la naturalidad se conserva al meter una transformación dentro de otra estructura.

## 7. Lectura: Poincaré, *La ciencia y la hipótesis*

**Contexto.** Henri Poincaré, a quien ya conoces por el curso de sistemas dinámicos, publicó en 1902 *La ciencia y la hipótesis*, un libro de divulgación que examina qué parte del conocimiento científico es descubrimiento y qué parte es convención. El libro recorre la aritmética, la geometría, la mecánica y la física, y vuelve una y otra vez a una idea: lo que la ciencia conoce no son las cosas, sino las relaciones entre las cosas. Poincaré no podía saber que medio siglo después esa idea tendría una formulación matemática precisa, pero sus frases describen con mucha exactitud lo que una transformación natural respeta. Los tres fragmentos siguientes vienen de la introducción, del segundo capítulo, sobre la magnitud matemática, y del décimo, sobre las teorías de la física moderna. El primero responde a quienes sostenían que la ciencia es solo un conjunto de convenciones creadas por el capricho del científico.

> Si así fuera, la ciencia sería impotente. Ahora bien, la vemos actuar cada día ante nuestros ojos. Eso no podría ocurrir si no nos hiciera conocer algo de la realidad; pero lo que puede alcanzar no son las cosas mismas, como piensan los dogmáticos ingenuos, sino solamente las relaciones entre las cosas. Fuera de esas relaciones no hay realidad cognoscible.
>
> — Poincaré, *La Science et l'Hypothèse*, introducción, 1902 (traducción propia desde el francés)

> Los matemáticos no estudian objetos, sino relaciones entre los objetos; les es indiferente, pues, reemplazar esos objetos por otros, con tal de que las relaciones no cambien. La materia no les importa; solo les interesa la forma.
>
> — Poincaré, *La Science et l'Hypothèse*, cap. II (traducción propia)

> Ninguna teoría parecía más sólida que la de Fresnel, que atribuía la luz a los movimientos del éter. Sin embargo, hoy se prefiere la de Maxwell. ¿Quiere decir esto que la obra de Fresnel fue en vano? No, porque el propósito de Fresnel no era saber si hay realmente un éter, si está o no formado por átomos, si esos átomos se mueven realmente en tal o cual sentido; era prever los fenómenos ópticos. Ahora bien, eso la teoría de Fresnel lo permite siempre, hoy tanto como antes de Maxwell. Las ecuaciones diferenciales siguen siendo verdaderas. [...] Estas ecuaciones expresan relaciones, y si las ecuaciones siguen siendo verdaderas, es porque esas relaciones conservan su realidad. Nos enseñan, después como antes, que hay tal relación entre algo y alguna otra cosa; solo que a ese algo antes lo llamábamos movimiento, y ahora lo llamamos corriente eléctrica. Pero esos nombres no eran más que imágenes puestas en lugar de los objetos reales que la naturaleza nos ocultará eternamente. Las relaciones verdaderas entre esos objetos reales son la única realidad que podemos alcanzar, y la única condición es que haya las mismas relaciones entre esos objetos que entre las imágenes que estamos obligados a poner en su lugar. Si conocemos esas relaciones, qué importa que juzguemos cómodo reemplazar una imagen por otra.
>
> — Poincaré, *La Science et l'Hypothèse*, cap. X (traducción propia)

**Preguntas guía.**

1. La segunda cita dice que a los matemáticos les es indiferente reemplazar unos objetos por otros si las relaciones no cambian. ¿Qué noción de la clase 01 describe ese reemplazo?
2. En la tercera cita, ¿cuáles son los "objetos reales", cuáles son las "imágenes" y cuál es la condición que Poincaré pone para poder cambiar una imagen por otra? Escribe esa condición como un cuadrado que conmuta.
3. Poincaré dice que lo que conocemos son relaciones. En una categoría, ¿qué corresponde a las relaciones y qué a las cosas?
4. Supón que dos teorías, la de Fresnel y la de Maxwell, asignan a cada experimento una predicción. ¿Qué tendría que cumplir una traducción entre las dos teorías para que cambiar una por otra no altere ninguna predicción? ¿A qué se parece esa condición?
5. ¿Hay construcciones matemáticas en las que no sea indiferente reemplazar los objetos por otros con las mismas relaciones? Piensa en algo que dependa de cómo se numeran los elementos de un conjunto.

**Comentario.** El reemplazo de la segunda cita es exactamente un isomorfismo: dos objetos con las mismas relaciones, que se pueden intercambiar sin que nada de lo que se diga de ellos cambie. La frase de Poincaré es casi un programa para la teoría de categorías, que, como viste en la clase 01, describe los objetos por sus flechas y considera iguales a los objetos isomorfos. La primera cita lleva la idea a la física y a la filosofía: si lo único cognoscible son las relaciones, entonces dos descripciones del mundo con las mismas relaciones son, para la ciencia, la misma descripción. Esta posición, que en la filosofía de la ciencia actual se llama realismo estructural, tomó su nombre y su forma moderna a finales del siglo XX, en buena parte a partir de estas páginas de Poincaré.

La tercera cita es la más cercana a la naturalidad. Los objetos reales son lo que de verdad pasa en la luz; las imágenes son el movimiento del éter, en la teoría de Fresnel, o la corriente eléctrica, en la de Maxwell. La condición para cambiar de imagen es que haya las mismas relaciones entre las imágenes que entre los objetos. Dicho con flechas: si t traduce una imagen en otra, y r es una relación, o un proceso, entre dos estados, entonces traducir y después seguir el proceso en la imagen nueva tiene que dar lo mismo que seguir el proceso en la imagen vieja y después traducir. Es un cuadrado de naturalidad. Lo que Poincaré afirma es que el paso de Fresnel a Maxwell es una traducción natural: cambia los nombres de las cosas, pero conmuta con todas las relaciones que las ecuaciones expresan, y por eso las predicciones no cambian.

La última pregunta muestra el límite de la frase de Poincaré, y es justo el problema que resolvieron Eilenberg y Mac Lane. No toda construcción es indiferente al reemplazo de objetos. Si para definir algo hay que numerar los elementos de un conjunto, el resultado depende de la numeración elegida, y dos conjuntos isomorfos pueden dar resultados que no se corresponden. Las construcciones que sí son indiferentes son exactamente las naturales. La sección 10 muestra un ejemplo de cada tipo, y la sección 8 el ejemplo que llevó a la teoría.

## 8. Isomorfismos naturales: el ejemplo del doble dual

Una transformación natural α de F a G es un **isomorfismo natural** si cada componente es un isomorfismo. Sus inversas forman entonces otra transformación natural, de G a F. Dos funtores naturalmente isomorfos son, para la teoría, indistinguibles, del mismo modo en que dos objetos isomorfos lo son.

El ejemplo que motivó a Eilenberg y Mac Lane tiene una versión con conjuntos que se puede programar. Toma un conjunto A y considera las funciones de A en los valores de verdad, verdadero y falso: son las propiedades de los elementos de A, o, si prefieres, los subconjuntos de A, como en la sección 12 de la clase 02. Ahora considera las funciones que reciben una propiedad de A y devuelven un valor de verdad: son, por así decirlo, las propiedades de las propiedades. Cada elemento x de A da una de ellas, la que a cada propiedad p le asigna p(x), es decir, la que pregunta "¿tiene x esta propiedad?". Esta asignación, que se llama **evaluación**, no requiere ninguna elección: está definida igual para todos los conjuntos, y es natural respecto de todas las funciones entre conjuntos.

En álgebra lineal pasa lo mismo, con los números reales en lugar de los valores de verdad. El **dual** de un espacio vectorial V es el espacio de las funciones lineales de V en los reales, y el doble dual es el dual del dual. La evaluación, que manda cada vector v a la función que a cada φ del dual le asigna φ(v), es un isomorfismo cuando V tiene dimensión finita, y es natural: no depende de nada. En cambio, V también es isomorfo a su dual, porque los dos tienen la misma dimensión, pero para construir ese isomorfismo hay que elegir una base, y elegir otra base da otro isomorfismo. No hay ningún isomorfismo natural entre V y su dual. Además, el dual es un funtor contravariante, como la preimagen de la clase 02, mientras que el funtor identidad es covariante, así que ni siquiera tiene sentido pedir una transformación natural entre ellos. Para Eilenberg y Mac Lane, la diferencia entre los dos isomorfismos, uno que "existe solo" y otro que necesita una elección, era justamente lo que había que poder expresar con precisión.

## 9. Mapas equivariantes: naturalidad entre acciones de grupo

En la clase 02 viste que una acción de un grupo G sobre un conjunto X es un funtor de G, visto como categoría de un objeto, en Set. Si tienes dos acciones del mismo grupo, sobre X y sobre Y, ¿qué es una transformación natural entre ellas? Como G tiene un solo objeto, la transformación tiene una sola componente, una función h: X → Y. La condición de naturalidad pide que, para cada elemento g del grupo, aplicar g y después h dé lo mismo que aplicar h y después g. Las funciones que cumplen esto se llaman **equivariantes**: conmutan con la acción del grupo.

Con las rotaciones del cuadrado de la clase 02: el grupo actúa sobre las cuatro esquinas, numeradas 0, 1, 2 y 3, y sobre las dos diagonales, que llamaremos 0 y 1. La función h que manda cada esquina a la diagonal que pasa por ella, la esquina k a la diagonal k mod 2, es equivariante. Rotar un cuarto de vuelta la esquina k da la esquina k + 1, cuya diagonal es la otra; y rotar un cuarto de vuelta la diagonal de k también da la otra. El cuadrado conmuta. En cambio, la función que manda la esquina 0 a la diagonal 0 y las otras tres esquinas a la diagonal 1 no es equivariante. Toma la esquina 1, que va a la diagonal 1. Si primero rotas, obtienes la esquina 2, que también va a la diagonal 1; si primero vas a la diagonal y después rotas, la diagonal 1 se vuelve la 0. Los dos caminos no coinciden.

Este es el lenguaje preciso de lo que la clase 02 anticipó sobre las redes convolucionales. Desplazar una imagen es la acción de un grupo de desplazamientos sobre el conjunto de imágenes; desplazar un mapa de características es su acción sobre el conjunto de salidas. Una capa convolucional es una transformación natural entre esas dos acciones. El programa de Klein, en este lenguaje, dice que las figuras se estudian a través de los mapas equivariantes, y el aprendizaje profundo geométrico dice que las redes deben construirse con ellos.

## 10. Lo que no es natural: elegir

Las construcciones que dependen de una elección arbitraria casi nunca son naturales, y conviene saber reconocerlas, porque en programación suelen ser fuentes de errores sutiles.

Considera la operación que a cada conjunto finito le asigna una lista con sus elementos. Para producirla hay que elegir un orden, y no hay ninguno preferido: el conjunto {gato, perro} no dice si primero va el gato o el perro. Si se fija una regla, por ejemplo el orden alfabético, la operación deja de ser natural: una función que renombre los elementos puede alterar el orden alfabético, y entonces renombrar y después listar no da lo mismo que listar y después renombrar cada elemento. El ejercicio 9 te pide encontrar un ejemplo. En Python, la función `sorted` aplicada a un conjunto es exactamente esta construcción, y la sección 5 te pidió comprobar que no es natural.

En contraste, muchas operaciones con conjuntos sí son naturales: la diagonal, que manda x al par (x, x); la proyección, que manda un par (x, y) a x; o la operación que a un conjunto le asigna el conjunto de sus pares desordenados de elementos. Ninguna de ellas necesita saber nada de los elementos. La regla práctica es la de la sección 3: si para escribir la operación necesitas comparar, ordenar o elegir entre los elementos, sospecha que no es natural; si puedes escribirla moviendo los elementos sin mirarlos, probablemente lo es.

Esta distinción tiene consecuencias prácticas. Un programa que depende del orden en que un diccionario o un conjunto devuelve sus elementos puede dar resultados distintos en dos ejecuciones o en dos versiones del lenguaje, porque ese orden es una elección de la implementación y no una propiedad de los datos. Las pruebas que solo comprueban el resultado con unos datos concretos no detectan el problema; una prueba que renombra los datos y comprueba que el resultado se renombra igual, que es una prueba de naturalidad, sí lo detecta.

## 11. Ejercicios

1. Comprueba a mano el cuadrado de naturalidad de "invertir" con f(n) = 2n y la lista [1, 2, 3].
2. ¿Es natural la función que devuelve el último elemento de una lista, o `None` si está vacía?
3. ¿Es natural la función que ordena una lista de números? Prueba con f(n) = −n.
4. ¿Es natural la función que duplica la lista, concatenándola consigo misma?
5. La función "longitud" va de listas a enteros. ¿Se puede ver como una transformación natural del funtor lista al funtor constante que manda todo tipo a los enteros y toda flecha a la identidad?
6. ¿Por qué la función "primero" no puede ir del funtor lista al funtor identidad, que manda cada tipo a sí mismo?
7. Comprueba a mano que "envolver", de la sección 3, es natural con f(n) = 2n y el valor 5. Después comprueba que "duplicar", que manda x al par (x, x), es natural con la misma función, usando el funtor de pares de la clase 02.
8. Con A = {1, 2}, escribe las cuatro propiedades de A, es decir, las cuatro funciones de A en {verdadero, falso}. Para el elemento 1, ¿qué valores toma su evaluación en cada una de esas cuatro propiedades? ¿Pueden dos elementos distintos de A dar la misma evaluación?
9. Sea "listar" la operación que a cada conjunto finito de palabras le asigna la lista de sus elementos en orden alfabético. Encuentra un conjunto y una función que renombre sus elementos con la que el cuadrado de naturalidad no conmute.
10. En la acción de las rotaciones del cuadrado, ¿hay alguna función equivariante de las diagonales en las esquinas? Pista: la rotación de media vuelta deja cada diagonal en su lugar, pero no deja ninguna esquina en su lugar.


## 12. Respuestas razonadas

1. Duplicar y luego invertir da [6, 4, 2]; invertir y luego duplicar da [6, 4, 2]. Conmuta.
2. Sí: como "primero", solo elige una posición sin mirar el valor.
3. No. Con [1, 2]: ordenar y luego negar da [−1, −2]; negar y luego ordenar da [−2, −1].
4. Sí: transformar cada elemento y duplicar da lo mismo que duplicar y transformar cada elemento.
5. Sí. El cuadrado pide que la longitud de la lista transformada sea la longitud de la original, y transformar cada elemento no cambia la cantidad.
6. Porque la lista vacía no tiene primer elemento: no hay ningún valor del tipo A que devolver. Por eso el destino tiene que ser el funtor opcional, que admite la ausencia de valor.
7. Envolver y después transformar da [10]; transformar y después envolver da [10]. Duplicar y después aplicar la función a las dos componentes da (10, 10); aplicar la función y después duplicar da (10, 10). Los dos cuadrados conmutan.
8. Las cuatro propiedades son: falsa en los dos, verdadera solo en 1, verdadera solo en 2 y verdadera en los dos. La evaluación de 1 da falso, verdadero, falso y verdadero, en ese orden. La de 2 da falso, falso, verdadero y verdadero. Son distintas, porque la propiedad "verdadera solo en 1" separa los dos elementos. En general, dos elementos distintos siempre dan evaluaciones distintas, así que la evaluación no pierde información.
9. Toma el conjunto {árbol, casa} y la función que manda árbol a zorro y casa a ave. Listar y después renombrar da [zorro, ave]; renombrar y después listar da [ave, zorro]. No conmuta: el orden alfabético no se lleva bien con los renombres.
10. No hay ninguna. Una función equivariante h tendría que cumplir que h de la rotación de media vuelta aplicada a una diagonal fuera la rotación de media vuelta aplicada a h de la diagonal. La media vuelta deja la diagonal igual, así que h(d) tendría que ser una esquina que la media vuelta deja igual, y no existe ninguna. Las funciones equivariantes van con facilidad de las esquinas a las diagonales, que tienen menos información, pero no al revés.


## 13. Conexión con la investigación

El artículo fundacional de Eilenberg y Mac Lane se titula *General theory of natural equivalences* (1945): definieron categorías y funtores para poder definir con precisión las transformaciones naturales. El ejemplo que los motivó viene del álgebra lineal: un espacio vectorial de dimensión finita es isomorfo a su doble dual de una manera que no depende de elegir una base, mientras que el isomorfismo con su dual sí depende. En informática, el resultado de Philip Wadler conocido como *Theorems for free!* (1989) usa la parametricidad para deducir propiedades de una función solo a partir de su tipo.

La sección 10 tiene una versión muy práctica en la verificación de programas. Las bibliotecas de pruebas basadas en propiedades, como Hypothesis en Python o QuickCheck en Haskell, generan datos al azar y comprueban que una función cumple ciertas leyes, y las leyes de naturalidad, como "renombrar y después procesar da lo mismo que procesar y después renombrar", están entre las más útiles para descubrir dependencias ocultas de un orden o de un valor particular. En física, el cambio de imagen de Poincaré tiene su versión moderna en las transformaciones de gauge: dos descripciones de un campo electromagnético que difieren en una de esas transformaciones predicen exactamente lo mismo, y la teoría se construye para que todas sus cantidades observables sean naturales respecto de ese cambio. En la filosofía de la ciencia, el realismo estructural que nació de las páginas de Poincaré se ha intentado formular con categorías: algunos filósofos proponen describir una teoría física por la categoría de sus modelos y no por un modelo en particular.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, *La Science et l'Hypothèse*, en Wikisource](https://fr.wikisource.org/wiki/La_Science_et_l%E2%80%99Hypoth%C3%A8se/Texte_entier) — el libro completo; los fragmentos están en la introducción y en los capítulos II y X (francés).

**Gratuitos**

- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo "Natural Transformations" usa los mismos ejemplos con listas y `Maybe` (inglés).
- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — la sección 1.3 trata transformaciones naturales, los isomorfismos naturales y el ejemplo del doble dual (inglés).

**Libro comercial opcional**

- [Fong y Spivak, *An Invitation to Applied Category Theory*](https://www.cambridge.org/core/product/D4C5E5C2B019B2F9B8CE9A4E9E84D6BC) — edición impresa de *Seven Sketches* (inglés).
