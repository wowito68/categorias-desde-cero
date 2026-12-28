---
title: "01 · Objetos iniciales y recursión"
layout: default
nav_order: 1
permalink: /construcciones/objetos-iniciales-y-recursion/
parent: "02 · Construcciones universales"
---
# 01 · Objetos iniciales y recursión: los números naturales como propiedad universal

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** el módulo 01 completo, sobre todo la sección 10 de la clase 04, donde aparecen los objetos inicial y terminal.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En el módulo 01 los objetos inicial y terminal aparecieron como curiosidades: el conjunto vacío, el conjunto con un solo elemento. Esta clase muestra que un objeto inicial puede ser mucho más interesante. Las secciones 1 a 7 construyen una categoría pequeña, la de los conjuntos con un punto marcado y una flecha de sí mismos en sí mismos, y demuestran que su objeto inicial son los números naturales. La propiedad universal de ese objeto inicial resulta ser algo que todo programador usa: la definición por recursión. Haz a mano los cálculos de la sección 5 antes de correr el programa. La sección 8 es una lectura de Richard Dedekind, quien en 1888 demostró por primera vez que definir por recursión es legítimo, y quien explicó con un ejemplo de tres elementos por qué la demostración no es trivial. Las secciones 9 a 12 completan el tema: qué pasa cuando falla una de sus cuatro condiciones, cómo salen la suma, el producto y la potencia de una sola receta, por qué todos los sistemas como los naturales son el mismo salvo isomorfismo, y cómo la misma idea da las listas y los árboles de la programación. Al final hay diez ejercicios con respuestas razonadas. Esta clase abre el módulo 02.

## Qué aprenderás

- Repetir el argumento que muestra que dos objetos iniciales son isomorfos de una única manera.
- Definir la categoría de los sistemas de Dedekind: conjuntos con un punto marcado y una flecha de sí mismos en sí mismos.
- Encontrar el objeto terminal de esa categoría y demostrar que los números naturales son su objeto inicial.
- Reconocer en esa propiedad universal el teorema de definición por recursión.
- Escribir en Python el plegado que la propiedad universal garantiza y comprobar que es la única flecha posible.
- Explicar con el ejemplo de Dedekind por qué un ciclo no sirve como objeto inicial.
- Reconocer la forma de rho de cualquier cadena en un conjunto finito y relacionarla con las condiciones de Dedekind.
- Construir la suma, el producto y la potencia como plegados sucesivos.
- Leer el texto de Dedekind y reconocer en él el objeto inicial, la flecha única y la unicidad salvo isomorfismo.

## 1. Intuición: definir los números por lo que permiten hacer

¿Qué es un número natural? La respuesta escolar es "lo que sirve para contar". La respuesta de la teoría de conjuntos del siglo XX fue una construcción: el 0 es el conjunto vacío, el 1 es el conjunto que contiene al vacío, y así. Ninguna de las dos le sirve mucho a un programador, que necesita otra cosa de los números: poder **recorrerlos**. Con un número n se puede repetir algo n veces, y eso es todo lo que hace falta para definir la suma, el producto, el factorial o la sucesión de Fibonacci.

La teoría de categorías propone una tercera respuesta, en la línea de la clase 04 del módulo 01: los números naturales son aquello que permite definir funciones por recursión, de manera única. Así como el producto es "aquello de lo que puedes sacar un primer valor y un segundo valor", los naturales son "aquello sobre lo que puedes repetir una receta". La definición no dice de qué están hechos los números, igual que la del producto no decía de qué estaban hechos los pares. Y, como pasó con el producto, de esa definición por el uso saldrá que dos sistemas que la cumplan son iguales salvo isomorfismo.

## 2. Objetos inicial y terminal, otra vez

Recuerda la definición de la clase 04. Un objeto I es **inicial** si de I sale exactamente una flecha hacia cada objeto de la categoría. Un objeto T es **terminal** si a T llega exactamente una flecha desde cada objeto. En Set, el inicial es el conjunto vacío y el terminal es cualquier conjunto con un solo elemento. En los divisores de 12 ordenados por la divisibilidad, el inicial es 1, que divide a todos, y el terminal es 12, al que todos dividen.

La definición tiene la misma forma que la del producto: pide que una flecha exista y que sea única. Por eso el argumento de la sección 9 de la clase 04 se repite casi palabra por palabra. Supón que I e I′ son iniciales. Como I es inicial, hay una única flecha m de I a I′. Como I′ es inicial, hay una única flecha n de I′ a I. La composición n ∘ m va de I a I, y la identidad de I también. Pero de I a I solo sale una flecha, porque I es inicial. Así que n ∘ m es la identidad. Lo mismo vale para m ∘ n, y m es un isomorfismo. Además es el único, porque no hay otra flecha de I a I′.

Esta es la versión más pura de todas las propiedades universales. De hecho, en el módulo 02 verás que el producto, los límites y las demás construcciones universales se pueden ver como objetos terminales en categorías construidas a propósito. Por eso conviene entender bien los iniciales y los terminales antes de seguir: todo lo demás se reduce a ellos.

La pregunta que guía esta clase es la siguiente. En Set el objeto inicial es aburrido, porque el conjunto vacío no tiene nada adentro. ¿Hay alguna categoría natural cuyo objeto inicial sea interesante? La respuesta es sí, y el objeto resulta ser algo muy conocido.

## 3. La categoría de los sistemas de Dedekind

Llamemos **sistema de Dedekind** a un conjunto X con dos datos adicionales: un elemento marcado x₀ de X y una función s de X en X. Piensa en x₀ como el punto de partida y en s como "dar un paso". Algunos ejemplos:

- Los números 1, 2, 3, … con el punto 1 y la función que suma uno.
- Los números 0, 1, 2, 3, 4 con el punto 0 y la función que suma uno módulo 5. Es un reloj de cinco horas.
- Las cadenas de texto con el punto "" (la cadena vacía) y la función que agrega una raya al final.
- Un conjunto de un solo elemento ∗, con el punto ∗ y la identidad.
- Los enteros positivos con el punto 1 y la función que multiplica por 2.

Una **flecha** de un sistema (X, x₀, s) a otro (Y, y₀, t) es una función h de X en Y que respeta los dos datos: manda el punto de partida al punto de partida, h(x₀) = y₀, y respeta los pasos, h(s(x)) = t(h(x)) para todo x. La segunda condición dice que dar un paso en X y luego traducir es lo mismo que traducir y luego dar un paso en Y. Es una condición de conmutación, de la misma familia que la naturalidad de la clase 03.

La composición de dos flechas es una flecha, y la identidad es una flecha, así que los sistemas de Dedekind forman una categoría. Para comprobarlo con la composición, si h va de X a Y y k de Y a Z, entonces k(h(x₀)) = k(y₀) = z₀, y k(h(s(x))) = k(t(h(x))) = u(k(h(x))), donde u es la función de Z. Las dos condiciones pasan de h y k a su composición sin esfuerzo.

**El objeto terminal.** El sistema de un solo elemento, con la identidad, es terminal. Desde cualquier sistema hay una única función hacia él, la constante, y esa función respeta el punto y los pasos porque no tiene alternativa: todo va a parar a ∗, y la identidad deja a ∗ en su lugar. El objeto terminal sigue siendo aburrido.

**El objeto inicial.** Aquí está la sorpresa. El sistema de los números naturales, con el punto 1 y la función que suma uno, es inicial. Dado cualquier sistema (Ω, ω, θ), hay una y solo una flecha ψ de los naturales a Ω. Una flecha así debe cumplir ψ(1) = ω y ψ(n + 1) = θ(ψ(n)) para todo n. Esas dos ecuaciones son exactamente una **definición por recursión**: dicen cuánto vale ψ en el primer número y cómo calcular su valor en el siguiente a partir del valor en el anterior.

En esta clase seguimos a Dedekind y empezamos a contar en 1. Hoy es más común empezar en 0, y nada cambia: los números 0, 1, 2, … con el punto 0 y el sucesor también son un objeto inicial, isomorfo al otro por la flecha que resta uno.

## 4. El teorema de recursión como propiedad universal

Que los naturales sean el objeto inicial dice dos cosas a la vez.

**Existencia.** Para cualquier punto ω y cualquier receta θ, hay una función ψ que cumple las dos ecuaciones. La construcción parece obvia: ψ(1) = ω, ψ(2) = θ(ω), ψ(3) = θ(θ(ω)), y en general ψ(n) es el resultado de aplicar θ un total de n − 1 veces a ω. Pero la frase "aplicar n − 1 veces" ya usa una definición por recursión, y ese es el círculo que Dedekind tuvo que romper. Su demostración, que verás en la lectura, construye primero las funciones ψₙ definidas solo en los números de 1 a n, prueba por inducción que cada una existe y es única, y luego las pega.

**Unicidad.** Si dos funciones ψ y χ cumplen las dos ecuaciones, son iguales. Esto sí es una inducción sencilla: ψ(1) = ω = χ(1), y si ψ(n) = χ(n), entonces ψ(n + 1) = θ(ψ(n)) = θ(χ(n)) = χ(n + 1).

Lo interesante es que la unicidad solo necesita el principio de inducción, mientras que la existencia necesita algo más: que los naturales no tengan "atajos", que nunca den la vuelta y regresen a un número ya visitado. La sección 9 muestra qué sale mal cuando hay atajos, y la lectura muestra que Dedekind ya lo había visto.

En programación, la flecha única tiene un nombre: es el **plegado** de la receta. Muchos lenguajes la llaman `fold`, o `reduce`, o `iterate` según la forma. Lo que dice la propiedad universal es que todo programa que recorre los números de uno en uno, guardando un estado, es un plegado, y que el plegado queda determinado por dos datos: el estado inicial y el paso.

## 5. Ejemplo a mano

Toma el sistema Ω formado por los enteros, con el punto ω = 1 y la receta θ(x) = 2x. La flecha ψ que da la propiedad universal cumple ψ(1) = 1, ψ(2) = θ(1) = 2, ψ(3) = θ(2) = 4, ψ(4) = 8. En general ψ(n) = 2ⁿ⁻¹. La recursión fabricó las potencias de 2 sin que nadie las haya pedido por su nombre.

Ahora toma el reloj de cinco horas: los números 0 a 4, con ω = 0 y θ(x) = x + 2 módulo 5. La flecha ψ empieza en 0 y salta de dos en dos: ψ(1) = 0, ψ(2) = 2, ψ(3) = 4, ψ(4) = 1, ψ(5) = 3, ψ(6) = 0, ψ(7) = 2. La flecha da la vuelta al reloj, pero eso no es un problema: los naturales pueden ir a parar a un ciclo, lo que no pueden es salir de uno. Esa asimetría es el corazón de la lectura.

Por último, toma Ω igual a las cadenas de texto, con ω la cadena vacía y θ la función que agrega una raya. La flecha manda el 1 a la cadena vacía, el 2 a una raya, el 3 a dos rayas. Es la manera más antigua de escribir números, la de las muescas en un hueso, y aquí aparece como la imagen de los naturales en un sistema que no sabe nada de aritmética.

Antes de pasar al código, haz una prueba más: con ω = 2 y θ(x) = 3x + 1 módulo 7, calcula a mano ψ(1) a ψ(5). Deberías obtener 2, 0, 1, 4, 6.

## 6. Ejemplo en Python sin dependencias

El programa define el plegado, lo usa con los tres sistemas de la sección anterior, comprueba que respeta los pasos y, al final, cuenta por fuerza bruta las flechas entre ciclos. Ese recuento es el contraejemplo de Dedekind que leerás en la sección 8.

```python
# Recursión de Dedekind: la única flecha desde los naturales
from itertools import product

def plegar(omega, theta, n):
    """ψ(1) = ω y ψ(n + 1) = θ(ψ(n)), el teorema 126 de Dedekind."""
    valor = omega
    for _ in range(n - 1):
        valor = theta(valor)
    return valor

# 1. Tres sistemas de destino distintos, la misma receta
print([plegar(1, lambda x: 2 * x, n) for n in range(1, 9)])
print([plegar(0, lambda x: (x + 2) % 5, n) for n in range(1, 9)])
print([plegar("", lambda s: s + "|", n) for n in range(1, 5)])

# 2. La flecha respeta la estructura: ψ(n + 1) = θ(ψ(n))
theta = lambda x: (3 * x + 1) % 7
psi = [plegar(2, theta, n) for n in range(1, 30)]
print(all(psi[k + 1] == theta(psi[k]) for k in range(len(psi) - 1)))

# 3. El contraejemplo de Dedekind (artículo 130): de un ciclo de 2 a un ciclo de 3
def homomorfismos(m, n):
    """Funciones h de un ciclo de m elementos a uno de n con h(x + 1) = h(x) + 1."""
    total = 0
    for h in product(range(n), repeat=m):
        if all(h[(x + 1) % m] == (h[x] + 1) % n for x in range(m)):
            total += 1
    return total

print("ciclo 2 → ciclo 3:", homomorfismos(2, 3))
print("ciclo 6 → ciclo 3:", homomorfismos(6, 3))
print("ciclo 3 → ciclo 6:", homomorfismos(3, 6))
print("tabla m → n con m, n de 1 a 6:")
for m in range(1, 7):
    print(m, [homomorfismos(m, n) for n in range(1, 7)])

# Salida:
# [1, 2, 4, 8, 16, 32, 64, 128]
# [0, 2, 4, 1, 3, 0, 2, 4]
# ['', '|', '||', '|||']
# True
# ciclo 2 → ciclo 3: 0
# ciclo 6 → ciclo 3: 3
# ciclo 3 → ciclo 6: 0
# tabla m → n con m, n de 1 a 6:
# 1 [1, 0, 0, 0, 0, 0]
# 2 [1, 2, 0, 0, 0, 0]
# 3 [1, 0, 3, 0, 0, 0]
# 4 [1, 2, 0, 4, 0, 0]
# 5 [1, 0, 0, 0, 5, 0]
# 6 [1, 2, 3, 0, 0, 6]
```

Las tres primeras líneas son las de la sección 5. La cuarta confirma la condición de flecha en 28 pasos. El recuento de la parte 3 no fija el punto de partida: cuenta todas las funciones que respetan el paso. Hay flechas de un ciclo de m elementos a uno de n exactamente cuando n divide a m, y en ese caso hay n de ellas, una por cada lugar al que puede ir el primer elemento. Si además se pide que el punto marcado vaya al punto marcado, queda una sola o ninguna. Del ciclo de 2 al de 3 no hay ninguna, y por eso un ciclo de 2 no puede ser objeto inicial: le falta una flecha hacia el ciclo de 3. La primera columna de la tabla muestra además que el ciclo de 1 recibe exactamente una flecha desde cada ciclo, como corresponde al objeto terminal.

## 7. Por qué importa para programar

Cada vez que escribes un ciclo `for` que recorre los números de 1 a n con una variable acumuladora, escribes un plegado. La propiedad universal te garantiza dos cosas que normalmente das por sentadas. La primera es que ese ciclo define una función: para cada n hay un resultado y solo uno. La segunda es que cualquier otra manera de calcular la misma función, por ejemplo con una fórmula cerrada, tiene que coincidir con el ciclo, siempre que respete el punto de partida y el paso. Esa segunda garantía es la que usas al demostrar que un algoritmo es correcto: si una fórmula cumple las mismas dos ecuaciones que el ciclo, es igual al ciclo.

La misma idea se extiende más allá de los números. Una lista de elementos de tipo A es o bien la lista vacía, o bien un elemento de A seguido de otra lista. Las listas son el objeto inicial de una categoría parecida a la de los sistemas de Dedekind, y su flecha única es el `foldr` de Haskell o el `reduce` de Python. Los árboles binarios, las expresiones de un lenguaje y los documentos con estructura anidada siguen el mismo patrón. La sección 12 lo desarrolla. Lo que hay en común es que todos estos tipos se definen por cómo se construyen, y por eso todos traen de regalo una manera única de recorrerlos.

## 8. Lectura: Dedekind y la definición por recursión

**Contexto.** Richard Dedekind (1831–1916) fue el último alumno de doctorado de Gauss en Gotinga. Pasó casi toda su vida como profesor en la Escuela Técnica Superior de Braunschweig, su ciudad natal, y desde ahí hizo contribuciones decisivas al álgebra y a la teoría de números: los ideales, los cuerpos de números y la construcción de los números reales por cortaduras, que publicó en 1872. En 1888 publicó un librito de unas sesenta páginas con un título que es una pregunta: *Was sind und was sollen die Zahlen?*, "¿Qué son y para qué sirven los números?". Allí construyó los números naturales a partir de una sola idea, la de representar cosas por cosas, es decir, la de función. Definió lo que llamó un sistema **simplemente infinito**, demostró que el razonamiento por inducción es válido en él y, sobre todo, demostró que la definición por recursión determina una única función. Un año después Giuseppe Peano publicó sus famosos axiomas, que reconoció muy cercanos a los de Dedekind. Los pasajes que siguen son del prólogo y de los artículos 71, 73, 126 y 130. Dedekind llama "representación" a lo que hoy llamamos función, "semejante" a lo que hoy llamamos inyectiva y "cadena" de un elemento al menor conjunto que lo contiene y que la función manda en sí mismo.

> Si se sigue con precisión lo que hacemos al contar la multitud o el número de unas cosas, se llega a considerar la capacidad del espíritu de referir cosas a cosas, de hacer corresponder a una cosa una cosa, o de representar una cosa por una cosa, capacidad sin la cual no sería posible pensar en absoluto. Sobre este único fundamento, que por lo demás es del todo indispensable, debe levantarse, en mi opinión, toda la ciencia de los números.
>
> 71. Definición. Un sistema N se llama simplemente infinito si existe una representación semejante φ de N en sí mismo tal que N aparece como la cadena de un elemento que no está contenido en φ(N). A este elemento, que en lo que sigue designaremos con el símbolo 1, lo llamamos el elemento base de N, y decimos a la vez que el sistema simplemente infinito N está ordenado por esta representación φ. Si conservamos las designaciones cómodas de antes para las imágenes y las cadenas, la esencia de un sistema simplemente infinito N consiste en la existencia de una representación φ de N y de un elemento 1 que satisfacen las siguientes condiciones α, β, γ, δ: α. N′ es parte de N. β. N es la cadena de 1. γ. El elemento 1 no está contenido en N′. δ. La representación φ es semejante.
>
> 73. Definición. Si al considerar un sistema simplemente infinito N, ordenado por una representación φ, se prescinde por completo de la naturaleza particular de sus elementos, se retiene solo que se pueden distinguir y se atiende únicamente a las relaciones en que los pone entre sí la representación ordenadora φ, entonces estos elementos se llaman números naturales, o números ordinales, o simplemente números, y el elemento base 1 se llama el número base de la serie numérica N. En vista de esta liberación de los elementos de todo otro contenido, que es una abstracción, se puede llamar con razón a los números una creación libre del espíritu humano.
>
> 126. Teorema de la definición por inducción. Si se da una representación cualquiera θ, semejante o no, de un sistema Ω en sí mismo, y además un elemento determinado ω de Ω, entonces hay una y solo una representación ψ de la serie numérica N que satisface las condiciones: I. ψ(N) es parte de Ω; II. ψ(1) = ω; III. ψ(n′) = θψ(n), donde n significa cualquier número.
>
> 130. Observación. Antes de pasar a las aplicaciones más importantes del teorema de la definición por inducción, vale la pena llamar la atención sobre una circunstancia por la cual este teorema se distingue esencialmente del de la demostración por inducción, por estrecho que parezca su parentesco. Mientras que el teorema de la demostración vale con toda generalidad para cualquier cadena, el teorema 126 afirma la existencia de una representación ψ, libre de contradicción, solamente del sistema simplemente infinito. Si en este último teorema se quisiera poner, en lugar de la serie numérica, una cadena cualquiera, ocurriría con mucha frecuencia que no existe tal representación, porque las condiciones pueden contradecirse entre sí. Un ejemplo bastará para convencerse. Sea S el sistema formado por los elementos distintos a y b, representado en sí mismo por φ de modo que a′ = b y b′ = a; sea además Ω el sistema formado por los elementos distintos α, β y γ, representado en sí mismo por θ de modo que θ(α) = β, θ(β) = γ, θ(γ) = α. Si se pide una representación ψ tal que ψ(a) = α y que para cada elemento n se tenga siempre ψ(n′) = θψ(n), se tropieza con una contradicción: para n = a resulta ψ(b) = θ(α) = β, y de aquí se sigue para n = b que ψ(a) = θ(β) = γ, mientras que se había puesto ψ(a) = α.
>
> — Richard Dedekind, *Was sind und was sollen die Zahlen?*, Braunschweig, Vieweg, 1888, segunda edición sin cambios 1893, prólogo p. VIII y artículos 71, 73, 126 y 130, pp. 20–21, 35 y 37–38 (traducción propia desde el alemán)

**Preguntas guía.**

1. En el prólogo Dedekind dice que la ciencia de los números debe levantarse sobre "representar una cosa por una cosa". ¿Qué concepto del módulo 01 corresponde a esa capacidad? ¿Por qué es significativo que no empiece por los conjuntos ni por la suma?
2. Traduce las condiciones α a δ del artículo 71 al lenguaje de los sistemas de Dedekind de la sección 3. ¿Cuál dice que hay un punto de partida, cuál que el sucesor es inyectivo y cuál que no hay elementos "sobrantes"?
3. El artículo 73 define los números como lo que queda cuando se olvida la naturaleza de los elementos y se retienen solo las relaciones que pone la función. ¿En qué se parece esto a definir un objeto "salvo isomorfismo"?
4. Compara el teorema 126 con la propiedad universal del objeto inicial de la sección 3. ¿Qué parte del enunciado corresponde a "existe una flecha" y cuál a "es única"? ¿Qué papel juega que θ pueda ser "semejante o no"?
5. En el ejemplo del artículo 130, el sistema S tiene dos elementos y Ω tiene tres. ¿Por qué falla la construcción? ¿Funcionaría si Ω tuviera cuatro elementos en un ciclo? ¿Y si tuviera dos? Compara con la tabla del programa de la sección 6.

**Comentario.** El artículo 126 es, en el lenguaje de esta clase, el enunciado de que los naturales son el objeto inicial de la categoría de los sistemas de Dedekind, sesenta años antes de que existiera la palabra "categoría". La condición II dice que ψ respeta el punto marcado, la condición III dice que respeta el paso, y "una y solo una" es la existencia y la unicidad de la flecha. Lo que hace notable el texto es que Dedekind no solo enunció el teorema: vio que era un teorema, que necesitaba demostración, cuando sus contemporáneos lo usaban como una evidencia.

La observación 130 es la prueba de que lo había entendido a fondo. Distingue dos principios que hasta entonces se confundían: el de demostración por inducción y el de definición por inducción. El primero vale en cualquier cadena, incluso en un ciclo: si una propiedad vale para a y pasa de cada elemento a su sucesor, vale para todo el ciclo. El segundo no. En un ciclo de dos elementos, la receta de dar un paso en un ciclo de tres no produce ninguna función, porque al dar la vuelta completa en S hay que regresar al punto de partida, y en Ω dos pasos no regresan al punto de partida. El programa de la sección 6 generaliza el ejemplo: de un ciclo de m a uno de n hay flechas que respetan el punto si y solo si n divide a m. Con Ω de cuatro elementos tampoco habría flecha; con Ω de dos, sí.

La diferencia entre los dos principios es justamente la diferencia entre la unicidad y la existencia en la propiedad universal. La unicidad se demuestra por inducción, y por eso vale en cualquier cadena. La existencia necesita las condiciones γ y δ: que el elemento base no sea imagen de nada y que la función sea inyectiva. Esas dos condiciones dicen que los naturales nunca regresan sobre sus pasos, y por eso nunca tienen que cumplir una ecuación que la receta θ no pueda satisfacer.

El artículo 73 merece una nota aparte. Dedekind dice que los números son lo que queda al olvidar la naturaleza de los elementos y quedarse con las relaciones. Unas páginas después, en el artículo 132, demuestra que dos sistemas simplemente infinitos cualesquiera son semejantes, y en el 134 concluye que todo teorema sobre los números vale en cualquiera de ellos. Es el argumento de la sección 2 de esta clase: dos objetos iniciales son isomorfos de manera única. Que los números sean "una creación libre del espíritu humano" se puede leer hoy de una manera precisa: los números no son un conjunto particular, son el objeto inicial de una categoría, y cualquier realización concreta sirve igual que cualquier otra.

## 9. Las cuatro condiciones y la forma de rho

Las condiciones de Dedekind tienen una lectura geométrica sencilla. Toma cualquier sistema (X, x₀, s) y sigue la cadena del punto de partida: x₀, s(x₀), s(s(x₀)), y así. Hay dos posibilidades. Si nunca se repite un elemento, la cadena es una copia de los naturales. Si alguna vez se repite, la cadena tiene una forma que se parece a la letra griega rho: una cola recta, que puede estar vacía, y luego un ciclo al que entra y del que nunca sale.

En un conjunto finito siempre pasa lo segundo, porque tarde o temprano se acaban los elementos nuevos. Y cada una de las dos formas de rho rompe una condición distinta de Dedekind:

- Si la cola está vacía y la cadena es un ciclo puro, el punto de partida x₀ es la imagen de algún elemento, el último del ciclo. Falla la condición γ.
- Si la cola no está vacía, el elemento donde la cola entra al ciclo tiene dos preimágenes: el último elemento de la cola y el último del ciclo. La función no es inyectiva. Falla la condición δ.

Así que la única manera de cumplir las cuatro condiciones es que la cadena nunca se repita, y por eso un sistema simplemente infinito es necesariamente infinito. La condición β, que la cadena del punto lo abarque todo, dice que no hay elementos sobrantes fuera de la cadena. Y la condición α solo dice que s va de X en X. El artículo 72 de Dedekind demuestra el recíproco: dentro de cualquier conjunto infinito se puede encontrar un sistema simplemente infinito.

En el programa de la sección 10 verás tres cadenas en los números módulo 101. Con la función x ↦ 3x empezando en 1, la cadena es un ciclo puro de 100 elementos, porque multiplicar por 3 es inyectivo módulo 101 pero 1 es imagen de 34. Con x ↦ x² empezando en 2, la cadena tiene una cola de 2 elementos y un ciclo de 20, porque elevar al cuadrado no es inyectivo: 4 y 97 tienen el mismo cuadrado. Con x ↦ x² + 1 empezando en 1, la cola mide 9 y el ciclo también. Esta última función es la que usa el algoritmo rho de Pollard para encontrar factores de números grandes, y el nombre del algoritmo viene precisamente de esta forma.

## 10. Aritmética por recursión

En las secciones 11 a 13 de su libro, Dedekind define la suma, el producto y la potencia usando solo el teorema 126. Cada operación es un plegado, y cada una usa a la anterior como receta.

- La suma m + n es el plegado que empieza en el sucesor de m y da pasos con el sucesor: m + 1 = m′ y m + n′ = (m + n)′.
- El producto m · n es el plegado que empieza en m y da pasos sumando m: m · 1 = m y m · n′ = m · n + m.
- La potencia aⁿ es el plegado que empieza en a y da pasos multiplicando por a.

Una vez definidas así, todas las leyes de la aritmética, la conmutatividad, la asociatividad y la distributividad, se demuestran por inducción. Dedekind lo hace en una docena de páginas. El programa construye las tres operaciones, comprueba que coinciden con las de Python, verifica que la flecha de los naturales a los números pares es inyectiva en los primeros dos mil números y mide las formas de rho de la sección anterior.

```python
# Aritmética por recursión y la forma de rho de las cadenas finitas
def plegar(omega, theta, n):
    valor = omega
    for _ in range(n - 1):
        valor = theta(valor)
    return valor

sig = lambda n: n + 1

# 1. Dedekind, secciones 11 a 13: suma, producto y potencia como plegados
def suma(m, n):            # m + 1 = m', m + n' = (m + n)'
    return plegar(sig(m), sig, n)

def producto(m, n):        # m · 1 = m, m · n' = m · n + m
    return plegar(m, lambda x: suma(x, m), n)

def potencia(a, n):        # a¹ = a, aⁿ' = aⁿ · a
    return plegar(a, lambda x: producto(x, a), n)

print(suma(7, 5), producto(7, 5), potencia(2, 10))
print(all(suma(m, n) == m + n and producto(m, n) == m * n
          for m in range(1, 30) for n in range(1, 30)))

# 2. Dos sistemas simplemente infinitos y la flecha entre ellos (artículo 132)
pares = lambda n: plegar(0, lambda x: x + 2, n)        # 0, 2, 4, ...
imagen = [pares(n) for n in range(1, 2001)]
print(len(set(imagen)) == 2000, imagen[:6])

# 3. La cadena de un elemento en un conjunto finito tiene forma de rho
def cadena(x0, f):
    vistos, orden = {}, []
    x = x0
    while x not in vistos:
        vistos[x] = len(orden)
        orden.append(x)
        x = f(x)
    cola = vistos[x]
    return cola, len(orden) - cola

print(cadena(1, lambda x: (x * x + 1) % 101))
print(cadena(1, lambda x: (3 * x) % 101))
print(cadena(2, lambda x: (x * x) % 101))

# Salida:
# 12 35 1024
# True
# True [0, 2, 4, 6, 8, 10]
# (9, 9)
# (0, 100)
# (2, 20)
```

Fíjate en el costo. La suma así definida da n pasos, el producto da n sumas y la potencia da n productos, así que calcular 2¹⁰ toma miles de operaciones elementales. Nadie calcula así en la práctica. El valor de estas definiciones no está en su eficiencia sino en que fijan el significado: cualquier algoritmo rápido para multiplicar es correcto si y solo si da lo mismo que este plegado lento, y la propiedad universal garantiza que basta comprobar las dos ecuaciones de la recursión para saberlo.

La línea de los números pares ilustra el artículo 132. Los pares 0, 2, 4, … con el punto 0 y el paso de sumar 2 forman otro sistema simplemente infinito. La flecha única desde los naturales manda n a 2(n − 1), y es inyectiva y suprayectiva: es un isomorfismo. Los naturales y los pares son, para la aritmética, el mismo objeto con distintos nombres.

## 11. Unicidad salvo isomorfismo: el artículo 132

El artículo 132 de Dedekind dice que todos los sistemas simplemente infinitos son semejantes a la serie numérica. Su demostración es la que viste en la sección 2, escrita con las herramientas de 1888. Toma otro sistema simplemente infinito Ω con punto ω y paso θ. El teorema 126 da una flecha ψ de N a Ω. Dedekind prueba entonces, por inducción, que ψ es inyectiva, usando que θ lo es, y que su imagen es toda Ω, usando la condición β de Ω. Con eso ψ es un isomorfismo.

Visto desde la teoría de categorías, el razonamiento se acorta. Si Ω también es simplemente infinito, también es un objeto inicial, porque el teorema 126 se puede demostrar para Ω igual que para N. Dos objetos iniciales son isomorfos de una única manera. Fin de la demostración. La ventaja del argumento categórico no es solo que sea más corto, sino que no depende de los detalles: es el mismo que dio la unicidad del producto en la clase 04 y el mismo que dará la unicidad de los límites en las clases que siguen.

Hay una consecuencia filosófica que Dedekind señaló en el artículo 134 y que conecta con el artículo 73. Si todos los sistemas simplemente infinitos son isomorfos, cualquier teorema sobre los números que solo hable de la estructura, del punto y del paso, vale en todos ellos. Dedekind lo compara con traducir un teorema aritmético de una lengua a otra. Los números escritos en base 10, en base 2, con muescas o con conjuntos anidados son traducciones del mismo objeto, y la traducción entre dos cualesquiera es única.

## 12. Más allá de los números: listas y árboles

La categoría de los sistemas de Dedekind tiene una generalización que es la base de los tipos de datos en programación. Observa que un sistema de Dedekind (X, x₀, s) es lo mismo que una función de 1 + X en X, donde 1 es el conjunto de un elemento y + es el coproducto de la clase 04. La función manda el único elemento de 1 al punto x₀ y cada elemento x de X a s(x). Las flechas de sistemas son las funciones h de X en Y que hacen conmutar el cuadrado obvio.

Cambia ahora 1 + X por otra expresión. Si pones 1 + A × X, un objeto es un conjunto X con un elemento marcado, que hace de lista vacía, y una función que toma un elemento de A y un elemento de X y devuelve otro elemento de X, que hace de "agregar al frente". El objeto inicial de esta categoría son las listas de elementos de A, y la flecha única es el plegado de listas: `foldr` en Haskell, `functools.reduce` en Python con la lista al revés. Si pones A + X × X, el objeto inicial son los árboles binarios con hojas en A, y la flecha única es la recursión estructural sobre árboles.

En general, a una expresión F(X) construida con productos y coproductos se le llama un **funtor polinomial**, y a una función de F(X) en X se le llama una **F-álgebra**. El teorema de Lambek, de 1968, dice que el objeto inicial de las F-álgebras, cuando existe, es un punto fijo de F: es isomorfo a F de sí mismo. Para los naturales, eso dice que N es isomorfo a 1 + N, y la lectura es inmediata: un natural es o bien el primero, o bien el sucesor de otro natural. Para las listas dice que una lista es o vacía o un elemento seguido de una lista. Los tipos algebraicos de Haskell, Rust y OCaml son exactamente estos objetos iniciales, y el módulo 07 del curso, sobre álgebras y coálgebras, desarrolla la teoría completa. Lo que conviene llevarse ahora es que la definición de Dedekind de 1888 es el primer ejemplo de toda la familia.

## 13. Ejercicios

1. En la categoría de los sistemas de Dedekind, demuestra que el sistema de un solo elemento es terminal. ¿Por qué la función constante respeta el paso?
2. Con ω = 3 y θ(x) = x + 4, calcula ψ(1) a ψ(5) y encuentra una fórmula cerrada para ψ(n). Demuestra que la fórmula es correcta comprobando las dos ecuaciones de la recursión.
3. Con ω = 1 y θ(x) = 3x módulo 7, calcula ψ(1) a ψ(10). ¿Cada cuántos pasos se repite la sucesión?
4. ¿Cuántas funciones de un ciclo de 12 elementos a un ciclo de 4 respetan el paso? ¿Y de un ciclo de 4 a uno de 12? Explica la diferencia.
5. El factorial cumple 1! = 1 y (n + 1)! = (n + 1) · n!. Esa no es directamente una receta de la forma ψ(n + 1) = θ(ψ(n)), porque el paso usa n. Encuentra un sistema Ω, un punto ω y una receta θ, usando pares, tales que el plegado dé (n, n!). Calcula ψ(5).
6. Define con un plegado la función "es par", que vale verdadero en los números pares y falso en los impares. ¿Qué sistema Ω usaste y qué receta?
7. En la cadena de 1 bajo x ↦ 3x módulo 101, ¿cuál de las condiciones de Dedekind falla? Encuentra el elemento cuya imagen es 1.
8. En la cadena de 2 bajo x ↦ x² módulo 101, la cola tiene dos elementos, 2 y 4, y el ciclo empieza en 16. ¿Qué condición falla? ¿Qué otro elemento del ciclo, además de 4, tiene a 16 como imagen?
9. Demuestra con el argumento de la sección 2 que si I es inicial y J es isomorfo a I, entonces J también es inicial.
10. En el ejemplo del artículo 130, reemplaza Ω por un ciclo de dos elementos α y β, con θ(α) = β y θ(β) = α. ¿Existe ahora la función ψ con ψ(a) = α? ¿Es única? Generaliza: ¿cuándo existe una flecha que respete el punto de un ciclo de m elementos a uno de n?

## 14. Respuestas razonadas

1. Desde un sistema (X, x₀, s), la función constante h(x) = ∗ manda x₀ a ∗, que es el punto marcado, y cumple h(s(x)) = ∗ = id(∗) = id(h(x)), así que respeta el paso. Es la única función hacia un conjunto de un elemento, así que es la única flecha. La función constante respeta el paso porque en el destino el paso es la identidad: no hay manera de que dar un paso cambie algo.
2. La sucesión es 3, 7, 11, 15, 19, y la fórmula es ψ(n) = 4n − 1. Comprobación: ψ(1) = 3 = ω, y ψ(n + 1) = 4n + 3 = (4n − 1) + 4 = θ(ψ(n)). Por la unicidad de la propiedad universal, la fórmula y el plegado son la misma función.
3. La sucesión es 1, 3, 2, 6, 4, 5, 1, 3, 2, 6. Se repite cada seis pasos, porque 3 tiene orden 6 módulo 7: 3⁶ = 729 = 104 · 7 + 1. La cadena de 1 es un ciclo puro de seis elementos.
4. De un ciclo de 12 a uno de 4 hay 4 funciones, porque 4 divide a 12: el primer elemento puede ir a cualquiera de los 4 lugares y el resto queda determinado. De un ciclo de 4 a uno de 12 no hay ninguna, porque al dar cuatro pasos en el ciclo de 4 se regresa al inicio, y cuatro pasos en el de 12 no regresan. La regla del programa de la sección 6 dice que hay flechas solo cuando el tamaño del destino divide al del origen.
5. Toma Ω igual a los pares de números, ω = (1, 1) y θ(a, b) = (a + 1, (a + 1) · b). El plegado da ψ(1) = (1, 1), ψ(2) = (2, 2), ψ(3) = (3, 6), ψ(4) = (4, 24), ψ(5) = (5, 120). La segunda coordenada es el factorial. El truco de llevar el contador dentro del estado convierte cualquier recursión que use n en una recursión de la forma de Dedekind; se llama recursión primitiva.
6. Toma Ω igual a los valores verdadero y falso, ω = falso, porque 1 es impar, y θ igual a la negación. El plegado alterna falso, verdadero, falso, verdadero. Observa que Ω es un ciclo de dos elementos, y la flecha de los naturales a él existe sin problema: los naturales pueden ir a parar a un ciclo, solo un ciclo no puede ir a cualquier parte.
7. Falla la condición γ: el punto de partida 1 es imagen de 34, porque 3 · 34 = 102, que es 1 módulo 101. La función sí es inyectiva, así que δ se cumple. La cadena es un ciclo puro de 100 elementos.
8. Falla la condición δ, la inyectividad. El último elemento del ciclo es 97, y 97² = 9409 = 93 · 101 + 16, así que 97 también va a 16. Tiene sentido: 97 es −4 módulo 101, y un número y su opuesto tienen el mismo cuadrado.
9. Sea j un isomorfismo de I a J, con inversa k. Para cada objeto X, la composición f ∘ k, donde f es la única flecha de I a X, es una flecha de J a X. Si g es cualquier flecha de J a X, entonces g ∘ j es una flecha de I a X, así que g ∘ j = f, y componiendo con k queda g = f ∘ k. Hay exactamente una flecha de J a X, y J es inicial.
10. Sí existe: ψ(a) = α, ψ(b) = θ(α) = β, y al volver, ψ(a) = θ(β) = α, que es consistente. Es única, porque una vez fijado ψ(a) todo lo demás queda determinado. En general, hay una flecha que respeta el punto de un ciclo de m a uno de n si y solo si n divide a m, y en ese caso es única. Es la tabla del programa de la sección 6 con el punto fijado: de las n flechas que respetan el paso, solo una manda el punto al punto.

## 15. Conexión con la investigación

La definición de los naturales como objeto inicial tiene nombre propio. En 1964 William Lawvere propuso llamar **objeto de números naturales** a un objeto N de cualquier categoría con objeto terminal 1, junto con flechas de 1 a N y de N a N, que sea inicial entre todos los objetos con esos dos datos. En Set es la definición de Dedekind, pero la noción tiene sentido en categorías muy distintas, por ejemplo en los topos de la clase 04, y permite hacer aritmética en ellas sin hablar de elementos. En lógica categórica, la existencia de un objeto de números naturales es el axioma de infinito escrito sin conjuntos.

En informática, la idea de Dedekind vive en los asistentes de demostración. En Lean y en Coq los números naturales se declaran como un tipo inductivo con dos constructores, cero y sucesor, y el sistema genera automáticamente el principio de recursión, que es el teorema 126, y el de inducción, que es el teorema 80 de Dedekind. Los programas que se escriben ahí solo pueden recursar de las maneras que la propiedad universal permite, y por eso el sistema puede garantizar que terminan. En programación funcional, el estudio de los plegados y de sus duales, los desplegados, se conoce como esquemas de recursión, y el artículo de Meijer, Fokkinga y Paterson de 1991 sobre "bananas, lentes y alambre de púas" mostró cómo derivar programas eficientes razonando solo con propiedades universales.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Dedekind, *Was sind und was sollen die Zahlen?* (2.ª ed., 1893), en Internet Archive](https://archive.org/details/wassindundwasso00dedegoog) — el librito completo en letra gótica; los pasajes de la lectura están en las pp. VIII, 20–21, 35 y 37–38 (alemán).

**Gratuitos**

- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 2 trata objetos iniciales y terminales como propiedades universales (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 3 usa objetos iniciales y terminales en bases de datos (inglés).
- [Milewski, *Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/) — el capítulo sobre F-álgebras desarrolla la sección 12 con código en Haskell (inglés).

**Libro comercial opcional**

- [Lawvere y Schanuel, *Conceptual Mathematics: A First Introduction to Categories*](https://www.barnesandnoble.com/w/conceptual-mathematics-f-william-lawvere/1100948021) — introducción muy elemental escrita por el autor del objeto de números naturales; las sesiones sobre sistemas dinámicos discretos tratan los sistemas de esta clase (inglés).
