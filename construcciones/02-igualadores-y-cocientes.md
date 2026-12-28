---
title: "02 · Igualadores y cocientes"
layout: default
nav_order: 2
permalink: /construcciones/igualadores-y-cocientes/
parent: "02 · Construcciones universales"
---
# 02 · Igualadores y cocientes: decidir qué cuenta como lo mismo

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** la clase 01 de este módulo y la clase 04 del módulo 01.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

El producto de la clase 04 del módulo 01 juntaba dos objetos. Esta clase estudia la construcción opuesta en espíritu: tomar un solo objeto y quedarse con una parte de él, o pegar algunos de sus elementos entre sí. Las secciones 1 a 7 definen el **igualador**, que conserva los elementos donde dos flechas coinciden, y el **coigualador**, que identifica los elementos que dos flechas mandan a lugares distintos. Haz a mano los cálculos de la sección 5 antes de correr el programa. La sección 8 es una lectura de las primeras páginas de las *Disquisitiones Arithmeticae* de Gauss, de 1801, donde aparecen por primera vez el signo ≡ y la idea de tratar como iguales a los números que dejan el mismo residuo. Las secciones 9 a 12 completan el tema: cuándo una operación pasa al cociente, la prueba del nueve como aplicación, la factorización de toda función en un cociente seguido de una inclusión, y los igualadores en otras categorías. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Definir el igualador de dos flechas paralelas por su propiedad universal y construirlo en conjuntos.
- Definir el coigualador y construirlo en conjuntos como un cociente por una relación de equivalencia.
- Reconocer los enteros módulo m como un coigualador.
- Comprobar con código la propiedad universal del cociente: una función que no distingue lo identificado pasa al cociente de una sola manera.
- Decidir cuándo una operación es compatible con una relación de equivalencia.
- Explicar con aritmética modular por qué funciona la prueba del nueve y qué errores no detecta.
- Factorizar cualquier función como un cociente seguido de una inclusión.
- Leer el texto de Gauss sobre las congruencias y reconocer en él un cociente y su compatibilidad con la suma y el producto.

## 1. Intuición: decidir qué cuenta como lo mismo

Dos tareas aparecen una y otra vez en programación. La primera es filtrar: de una colección, quedarse con los elementos que cumplen una condición. La segunda es agrupar: decidir que ciertos elementos distintos cuentan como el mismo, por ejemplo todos los correos de una persona aunque estén escritos con mayúsculas distintas, o todas las horas que marcan lo mismo en un reloj.

Las dos tareas tienen versiones categóricas, y las dos se pueden formular con un par de flechas paralelas f, g de X a Y. Filtrar es quedarse con los x donde f(x) = g(x). Agrupar es pegar, dentro de Y, los elementos f(x) y g(x) para cada x. La primera construcción es un límite, como el producto. La segunda es un colímite, como el coproducto. Y las dos se definen, como todo en este módulo, por una flecha que existe y es única.

## 2. El igualador

Sean f, g dos flechas de X a Y. Un **igualador** de f y g es un objeto E con una flecha e de E a X tal que f ∘ e = g ∘ e, y que es universal con esa propiedad: para cada objeto Z y cada flecha z de Z a X con f ∘ z = g ∘ z, existe una única flecha u de Z a E con e ∘ u = z.

Dicho en palabras, e es la manera más general de entrar en X sin que f y g se den cuenta de la diferencia. Cualquier otra manera de hacerlo pasa por E, y pasa de una sola forma.

En Set la construcción es la esperada. E es el subconjunto de X formado por los x con f(x) = g(x), y e es la inclusión. Si z es una función de Z a X con f(z(w)) = g(z(w)) para todo w, entonces cada z(w) está en E, así que u es la misma función z vista con llegada en E. Es única porque la inclusión no pierde información: si e ∘ u = e ∘ u′, entonces u = u′.

Esa última observación es importante y merece nombre. Una flecha m es un **monomorfismo** si m ∘ u = m ∘ u′ implica u = u′. En Set, los monomorfismos son las funciones inyectivas. Todo igualador es un monomorfismo, en cualquier categoría: es la unicidad de la propiedad universal, aplicada a la flecha e ∘ u.

## 3. El coigualador

El coigualador es la noción dual: se invierten todas las flechas. Sean f, g de X a Y. Un **coigualador** es un objeto Q con una flecha q de Y a Q tal que q ∘ f = q ∘ g, universal con esa propiedad: para cada objeto W y cada flecha h de Y a W con h ∘ f = h ∘ g, existe una única flecha v de Q a W con v ∘ q = h.

En palabras, q es la manera más general de salir de Y identificando f(x) con g(x) para cada x. Cualquier otra manera de identificarlos pasa por Q, y de una sola forma.

En Set, la construcción pide un poco más de trabajo. La condición q(f(x)) = q(g(x)) obliga a pegar f(x) con g(x). Pero pegar no es transitivo por sí solo: si f(x₁) = a, g(x₁) = b, f(x₂) = b y g(x₂) = c, hay que pegar a con b y b con c, y por lo tanto a con c. Lo correcto es tomar la **relación de equivalencia generada** por los pares (f(x), g(x)): la más pequeña que los contiene y que es reflexiva, simétrica y transitiva. Q es el conjunto de clases de equivalencia y q manda cada y a su clase.

La propiedad universal se lee así. Si h no distingue f(x) de g(x), tampoco distingue a dos elementos de la misma clase, porque la clase se forma con cadenas de esos pares. Entonces h define una función v en las clases, v([y]) = h(y), y es la única que cumple v ∘ q = h porque q es suprayectiva. Lo dual de monomorfismo es **epimorfismo**: q es epimorfismo si u ∘ q = u′ ∘ q implica u = u′. Todo coigualador lo es.

## 4. Los enteros módulo m como coigualador

El ejemplo central de esta clase es el siguiente. Toma X = Y = ℤ, los enteros, y dos funciones: f(x) = x y g(x) = x + m. El coigualador pega cada x con x + m. La relación generada pega x con x + m, con x + 2m, con x − m y así, es decir, pega dos enteros cuando su diferencia es múltiplo de m. Las clases son las clases de congruencia módulo m, y el coigualador es ℤ/m, los enteros módulo m.

La propiedad universal dice algo que todo programador sabe usar sin nombrarlo. Una función h de los enteros en cualquier conjunto, que cumpla h(x) = h(x + m) para todo x, es decir, una función periódica de período m, es lo mismo que una función definida en ℤ/m. La función hora del día de un contador de horas es una función de este tipo con m = 24, y la función día de la semana de un contador de días lo es con m = 7.

Gauss llegó a esta construcción por otro camino, que leerás en la sección 8: dijo que dos números son congruentes según m cuando m mide su diferencia, y luego mostró que la suma y el producto se pueden hacer con las clases en lugar de los números. La primera parte es el cociente. La segunda es lo que la sección 9 llama compatibilidad, y es lo que hace que ℤ/m no sea solo un conjunto de clases sino un sistema de números con el que se puede calcular.

## 5. Ejemplo a mano

Primero un igualador. Toma X = {0, 1, …, 9}, Y = {0, …, 9}, f(x) = x² módulo 10 y g(x) = x. El igualador son los x con x² ≡ x módulo 10. Revisa los diez casos: 0² = 0, 1² = 1, 2² = 4, 3² = 9, 4² = 16, 5² = 25, 6² = 36, 7² = 49, 8² = 64, 9² = 81. Las últimas cifras que coinciden son las de 0, 1, 5 y 6. El igualador es {0, 1, 5, 6}: son las cifras finales que se conservan al elevar al cuadrado, y por eso todo número que termina en 5 o en 6 tiene un cuadrado que termina igual.

Ahora un coigualador. Toma Y = {a, b, c, d, e} y X = {1, 2}, con f(1) = a, g(1) = b, f(2) = b, g(2) = c. El coigualador pega a con b y b con c. Por transitividad pega a con c. Las clases son {a, b, c}, {d} y {e}, así que Q tiene tres elementos. Una función h de Y a cualquier lado pasa al cociente si y solo si h(a) = h(b) = h(c).

Por último, el cociente módulo 12 de los enteros de 0 a 47. Pegar x con x + 12 deja doce clases: {0, 12, 24, 36}, {1, 13, 25, 37}, y así hasta {11, 23, 35, 47}. La función resto al dividir entre 4 no distingue x de x + 12, porque 12 es múltiplo de 4, así que pasa al cociente. La función resto al dividir entre 5 sí los distingue, y no pasa.

## 6. Ejemplo en Python sin dependencias

El programa construye un igualador por filtrado y un coigualador con el algoritmo de **unión y búsqueda**, que mantiene un representante por clase y fusiona clases a medida que llegan los pares. Luego comprueba la propiedad universal con las dos funciones del final de la sección 5.

```python
# Igualadores y coigualadores en conjuntos finitos
def igualador(X, f, g):
    """La parte de X donde f y g coinciden, con su inclusión."""
    return [x for x in X if f(x) == g(x)]

def coigualador(Y, f, g, X):
    """Cociente de Y por la relación generada por f(x) ~ g(x). Unión y búsqueda."""
    padre = {y: y for y in Y}
    def raiz(y):
        while padre[y] != y:
            padre[y] = padre[padre[y]]
            y = padre[y]
        return y
    for x in X:
        a, b = raiz(f(x)), raiz(g(x))
        if a != b:
            padre[max(a, b)] = min(a, b)
    clases = {}
    for y in Y:
        clases.setdefault(raiz(y), []).append(y)
    return list(clases.values())

# 1. Igualador: dónde coinciden dos funciones de 0..29 en 0..9
X = range(30)
f = lambda x: (x * x) % 10
g = lambda x: x % 10
print(igualador(X, f, g))

# 2. Coigualador: identificar x con x + 12 en los enteros de 0 a 47
Y = range(48)
X2 = range(36)                       # cada x de 0 a 35 identifica x con x + 12
clases = coigualador(Y, lambda x: x, lambda x: x + 12, X2)
print(len(clases), clases[:3])

# 3. La propiedad universal: una función h que no distingue x de x + 12
#    pasa al cociente de una sola manera
h = lambda y: y % 4                  # 12 es múltiplo de 4, así que h(x) = h(x + 12)
print(all(h(x) == h(x + 12) for x in X2))
bajada = {min(c): h(c[0]) for c in clases}
print(all(len({h(y) for y in c}) == 1 for c in clases), list(bajada.items())[:6])

# 4. Una función que sí distingue x de x + 12 no pasa al cociente
k = lambda y: y % 5
print(all(len({k(y) for y in c}) == 1 for c in clases))

# Salida:
# [0, 1, 5, 6, 10, 11, 15, 16, 20, 21, 25, 26]
# 12 [[0, 12, 24, 36], [1, 13, 25, 37], [2, 14, 26, 38]]
# True
# True [(0, 0), (1, 1), (2, 2), (3, 3), (4, 0), (5, 1)]
# False
```

La primera línea repite el igualador de la sección 5 en tres decenas: los números de 0 a 29 que terminan en 0, 1, 5 o 6. La segunda muestra las doce clases del cociente. La tercera y la cuarta comprueban que el resto entre 4 respeta las identificaciones y que, por eso, define una función en las doce clases, de la que se muestran los seis primeros valores. La quinta confirma que el resto entre 5 no pasa al cociente.

El algoritmo de unión y búsqueda merece un comentario. Construir la relación generada a mano exigiría cerrar bajo transitividad, lo que en el peor caso cuesta del orden de n³ operaciones. La unión y búsqueda lo hace en tiempo casi lineal gracias a dos trucos: acortar los caminos hacia la raíz cada vez que se consultan, que es la línea `padre[y] = padre[padre[y]]`, y fusionar siempre de manera ordenada. Robert Tarjan demostró en 1975 que su costo crece con una función tan lenta, la inversa de la función de Ackermann, que en la práctica es constante.

## 7. Por qué importa para programar

Los igualadores aparecen cada vez que escribes un filtro. La consulta SQL `SELECT * FROM t WHERE a = b` calcula el igualador de las dos proyecciones a y b de la tabla t. La propiedad universal es la garantía de que cualquier otro programa que solo produzca filas con a = b se puede reescribir como una consulta sobre ese resultado.

Los coigualadores aparecen cada vez que normalizas o deduplicas. Agrupar correos sin distinguir mayúsculas, juntar los registros de una misma persona que llegaron de dos sistemas, calcular las componentes conexas de una red, detectar qué variables de un programa deben tener el mismo tipo: todos son cocientes por la relación generada por ciertos pares, y todos se resuelven con unión y búsqueda. El inferidor de tipos de los lenguajes de la familia ML, por ejemplo, unifica variables de tipo exactamente así.

La lección práctica de la propiedad universal del cociente es la siguiente: si una función no distingue lo que identificaste, puedes definirla directamente en las clases y olvidarte de los elementos originales. Es la razón por la que un programa que trabaja con fechas puede guardar solo el día de la semana cuando eso es lo único que va a consultar, y la razón por la que los criptógrafos pueden hacer todas sus cuentas módulo un número grande sin tocar nunca los enteros completos.

## 8. Lectura: Gauss y la congruencia de los números

**Contexto.** Carl Friedrich Gauss (1777–1855) publicó las *Disquisitiones Arithmeticae* en Leipzig en 1801, a los veinticuatro años, con la ayuda económica del duque de Brunswick, a quien el libro está dedicado. Es el libro que convirtió la teoría de números de una colección de problemas sueltos en una disciplina con métodos propios. Gauss cuenta en el prefacio que empezó a trabajar en estas cuestiones a principios de 1795 sin conocer casi nada de lo que habían hecho Fermat, Euler, Lagrange y Legendre, y que redescubrió por su cuenta buena parte de sus resultados. La primera sección, de apenas siete páginas, introduce la noción que organiza todo el libro: la congruencia. Los pasajes que siguen son los artículos 1, 2, 4, 5, 6, 7 y 12, con la nota de Gauss sobre el signo ≡.

> 1. Si un número a mide la diferencia de los números b y c, se dice que b y c son congruentes según a; si no, incongruentes. Al número a lo llamamos módulo. Cada uno de los números b y c se llama, en el primer caso, residuo del otro, y en el segundo, no residuo. Estas nociones valen para todos los números enteros, tanto positivos como negativos, pero no deben extenderse a las fracciones. Por ejemplo, −9 y +16 son congruentes según el módulo 5; −7 es residuo de +15 según el módulo 11, pero no residuo según el módulo 5. Por lo demás, como todo número mide al cero, cada número debe considerarse congruente consigo mismo según cualquier módulo.
>
> 2. Todos los residuos de un número dado a según el módulo m están comprendidos en la fórmula a + km, donde k designa un entero indeterminado. En adelante denotaremos la congruencia de los números con este signo, ≡, añadiendo el módulo entre paréntesis cuando haga falta: −16 ≡ 9 (mod. 5), −7 ≡ 15 (mod. 11). Nota de Gauss: hemos adoptado este signo por la gran analogía que se encuentra entre la igualdad y la congruencia. Por la misma causa el ilustre Legendre, en el tratado que citaremos con frecuencia, conservó para la congruencia el signo mismo de la igualdad, lo cual nosotros dudamos en imitar para que no surgiera ambigüedad.
>
> 4. Todo número tendrá, por lo tanto, un residuo tanto en esta serie, 0, 1, 2, …, m − 1, como en esta otra, 0, −1, −2, …, −(m − 1), y a estos los llamaremos residuos mínimos.
>
> 5. Establecidas estas nociones, reunamos las propiedades de los números congruentes que se presentan a primera vista. Los números que son congruentes según un módulo compuesto lo son también según cualquiera de sus divisores. Si varios números son congruentes con un mismo número según el mismo módulo, serán congruentes entre sí. Los números congruentes tienen los mismos residuos mínimos; los incongruentes, distintos.
>
> 6. Si se tienen números cualesquiera A, B, C, etc., y otros tantos a, b, c, etc., congruentes con ellos según un módulo cualquiera, A ≡ a, B ≡ b, etc., entonces A + B + C + etc. ≡ a + b + c + etc. Si A ≡ a y B ≡ b, será A − B ≡ a − b.
>
> 7. Si A ≡ a y B ≡ b, será AB ≡ ab.
>
> 12. En los teoremas expuestos en este capítulo se apoyan varias de las reglas que suelen enseñarse en aritmética, por ejemplo las reglas para averiguar si un número propuesto es divisible entre 9, entre 11 o entre otros números. Según el módulo 9, todas las potencias del número 10 son congruentes con la unidad; por lo tanto, si el número propuesto tiene la forma a + 10b + 100c + etc., dará según el módulo 9 el mismo residuo mínimo que a + b + c + etc. […] Y no menos de lo anterior debe obtenerse la razón de las reglas que suelen recomendarse para verificar las operaciones aritméticas. A saber, si de unos números dados se han de deducir otros por adición, sustracción, multiplicación o elevación a potencias, se ponen en lugar de los datos sus residuos mínimos según un módulo arbitrario (por lo común 9 u 11, porque en nuestro sistema decimal sus residuos se encuentran con tanta facilidad). Los números que así resultan deben ser congruentes con los que se dedujeron de los números propuestos; si esto no sucede, se concluye que se ha deslizado un error en el cálculo.
>
> — Carl Friedrich Gauss, *Disquisitiones Arithmeticae*, Leipzig, Fleischer, 1801, sección primera, artículos 1, 2, 4, 5, 6, 7 y 12, pp. 1–3 y 6–7 (traducción propia desde el latín)

**Preguntas guía.**

1. En el artículo 1, Gauss define la congruencia por una propiedad de la diferencia. ¿Cuáles son los dos enteros que hacen el papel de f(x) y g(x) en el coigualador de la sección 4?
2. El artículo 2 dice que todos los residuos de a están en la fórmula a + km. ¿Qué es esa fórmula en el lenguaje de esta clase? ¿Por qué Gauss necesita que k sea un entero indeterminado y no solo positivo?
3. El artículo 5 contiene, sin decirlo, la transitividad de la congruencia. ¿Dónde? ¿Por qué es indispensable para que las clases estén bien definidas?
4. Los artículos 6 y 7 dicen que la suma y el producto respetan la congruencia. ¿Qué pasaría con la idea de "calcular con los residuos" si alguna operación no los respetara? Busca un ejemplo de operación que no los respete.
5. En la nota sobre el signo ≡, Gauss dice que hay una gran analogía entre la igualdad y la congruencia, pero que no quiso usar el mismo signo. ¿Qué se gana y qué se pierde al escribir 16 = 1 en ℤ/5, como hacen hoy muchos textos?

**Comentario.** En el lenguaje de esta clase, el artículo 1 define una relación entre enteros, el artículo 2 describe sus clases de equivalencia y el artículo 4 elige un representante en cada clase, el residuo mínimo. Es exactamente lo que hace el algoritmo de unión y búsqueda de la sección 6: formar clases y quedarse con un representante. El artículo 5 asegura que la relación es transitiva, que es lo que permite hablar de clases. El cociente ℤ/m queda construido en dos páginas, aunque Gauss nunca lo trata como un objeto: para él lo que existe son los números, y la congruencia es una manera de compararlos.

Los artículos 6 y 7 son el paso decisivo. Dicen que la suma y el producto son compatibles con la congruencia, y por lo tanto que se pueden hacer con las clases en lugar de con los números. Sin esa compatibilidad, ℤ/m sería solo un conjunto de cajas; con ella es un anillo, un sistema de números con su propia aritmética. La sección 9 formula la compatibilidad en el lenguaje de las flechas, y muestra que es una propiedad del cociente y no del conjunto.

La nota sobre el signo es un pequeño documento de historia. Legendre había escrito las congruencias con el signo de igualdad. Gauss inventó ≡ para dejar clara la diferencia, y su signo se impuso. Pero la intuición de Legendre también tenía razón: en el cociente, la congruencia es una igualdad. Por eso los textos modernos escriben a la vez 16 ≡ 1 (mod 5) cuando hablan de enteros y 16 = 1 cuando hablan de elementos de ℤ/5. Las dos notaciones dicen lo mismo desde dos categorías distintas: la de los enteros con una relación, y la de los anillos con un cociente.

El artículo 12 es la aplicación más antigua de toda la teoría: la prueba del nueve, que los calculistas usaban siglos antes de Gauss sin saber por qué funcionaba. Gauss da la razón en dos líneas. Como 10 ≡ 1 módulo 9, todo número es congruente con la suma de sus cifras, y como el producto respeta la congruencia, el residuo de un producto es el producto de los residuos. Si al final no coinciden, hubo un error. La sección 10 mide con un programa qué errores atrapa esta prueba y cuáles se le escapan.

## 9. Cuándo una operación pasa al cociente

Sea ~ una relación de equivalencia en un conjunto A y sea q la flecha de A a A/~ que manda cada elemento a su clase. Una operación binaria ∗ de A es **compatible** con ~ si x ~ x′ y y ~ y′ implican x ∗ y ~ x′ ∗ y′. En ese caso, la operación pasa al cociente: [x] ∗ [y] = [x ∗ y] está bien definida, porque no depende del representante que elijas.

La compatibilidad se puede leer como una propiedad universal. La operación ∗ es una flecha de A × A en A. Componiendo con q, da una flecha de A × A en A/~. Esa flecha pasa al cociente (A × A)/(~ × ~), que es el conjunto de pares de clases, si y solo si no distingue pares equivalentes. Eso es exactamente la compatibilidad. Y si pasa, lo hace de manera única, por la propiedad universal del coigualador.

Los artículos 6 y 7 de Gauss dicen que la suma y el producto de los enteros son compatibles con la congruencia módulo m. No todas las relaciones tienen esa suerte. La relación "tener el mismo número de cifras" es de equivalencia, pero no es compatible con la suma: 9 y 1 tienen una cifra, y también 1 y 1, pero 9 + 1 = 10 tiene dos cifras y 1 + 1 = 2 tiene una. Así que no hay manera de sumar "números de una cifra" con "números de una cifra" y obtener una clase determinada.

Una relación compatible con todas las operaciones de una estructura se llama **congruencia** de esa estructura, en honor a Gauss. En los grupos, las congruencias corresponden a los subgrupos normales; en los anillos, a los ideales, la noción que Dedekind, el autor de la clase 01, introdujo en 1871. En los dos casos el cociente es otra vez un grupo o un anillo, y es el coigualador en la categoría correspondiente.

## 10. La prueba del nueve, medida

El programa comprueba primero la compatibilidad: la congruencia módulo 9 lo es con la suma y el producto, y la relación del número de cifras no lo es con ninguna de las dos. Después toma algunos cientos de productos de tres cifras por tres cifras, introduce todos los errores posibles de dos tipos frecuentes al copiar un resultado, una cifra cambiada o dos cifras vecinas intercambiadas, y mide qué fracción de cada tipo detectan la prueba del nueve, la del once y las dos juntas.

```python
# Cuándo una operación pasa al cociente, y la prueba del nueve de Gauss (art. 12)
def compatible(rel, op, muestra):
    """¿x ~ x' y y ~ y' implican op(x, y) ~ op(x', y')?"""
    return all(rel(op(x, y), op(xp, yp))
               for x in muestra for xp in muestra if rel(x, xp)
               for y in muestra for yp in muestra if rel(y, yp))

muestra = range(1, 40)
mod9 = lambda a, b: (a - b) % 9 == 0
cifras = lambda a, b: len(str(a)) == len(str(b))
suma = lambda a, b: a + b
prod = lambda a, b: a * b
print(compatible(mod9, suma, muestra), compatible(mod9, prod, muestra))
print(compatible(cifras, suma, muestra), compatible(cifras, prod, muestra))

# Prueba del nueve y del once sobre productos con un error de copia
def errores(n):
    s = str(n)
    for i, c in enumerate(s):                     # una cifra cambiada
        for d in "0123456789":
            if d != c and not (i == 0 and d == "0"):
                yield "cifra", int(s[:i] + d + s[i + 1:])
    for i in range(len(s) - 1):                   # dos cifras vecinas intercambiadas
        if s[i] != s[i + 1] and not (i == 0 and s[i + 1] == "0"):
            yield "vecinas", int(s[:i] + s[i + 1] + s[i] + s[i + 2:])

cuenta = {}
for a in range(100, 1000, 37):
    for b in range(100, 1000, 41):
        p = a * b
        for tipo, q in errores(p):
            c = cuenta.setdefault(tipo, [0, 0, 0, 0])
            c[0] += 1
            c[1] += (q - p) % 9 != 0
            c[2] += (q - p) % 11 != 0
            c[3] += (q - p) % 99 != 0
for tipo, (total, n9, n11, ambos) in cuenta.items():
    print(tipo, total, round(n9 / total, 4), round(n11 / total, 4), round(ambos / total, 4))

# Salida:
# True True
# False False
# cifra 28079 0.9773 1.0 1.0
# vecinas 2269 0.0 1.0 1.0
```

Los resultados se explican con la aritmética de Gauss. Cambiar una cifra en la posición k suma al número (d − c) · 10ᵏ, donde c es la cifra vieja y d la nueva. Módulo 9, eso es d − c, que solo es cero cuando se cambia un 0 por un 9 o al revés: por eso la prueba del nueve atrapa casi el 98 % de estos errores y se le escapa el resto. Módulo 11, 10ᵏ es 1 o −1, y d − c nunca es múltiplo de 11, porque está entre −9 y 9 sin ser cero: la prueba del once los atrapa todos.

Intercambiar dos cifras vecinas c y d cambia el número en (d − c) · 9 · 10ᵏ, que siempre es múltiplo de 9. La prueba del nueve no ve ninguno de estos errores, porque la suma de las cifras no cambia al reordenarlas. La del once los ve todos, porque módulo 11 las posiciones vecinas tienen signos opuestos. Esa es la razón por la que los números de verificación de los libros, el antiguo ISBN de diez cifras, usan el módulo 11 y no el 9: el error más frecuente al teclear es justamente intercambiar dos cifras.

## 11. Toda función es un cociente seguido de una inclusión

Toda función f de X a Y se puede escribir como la composición de dos flechas más simples. Primero, el cociente de X por la relación "tener la misma imagen", que manda x a su clase. Después, la inclusión de las clases en Y, que manda la clase de x a f(x). La primera flecha es suprayectiva, la segunda es inyectiva, y entre las dos dan f. Se llama la **factorización imagen** de f.

La relación "tener la misma imagen" es el coigualador de un par de flechas especial: las dos proyecciones del conjunto de pares (x, x′) con f(x) = f(x′). Ese conjunto de pares se llama el **par núcleo** de f, y es a su vez un límite, el producto fibrado que estudiarás en la clase 03. En grupos y anillos, el par núcleo corresponde al núcleo de un homomorfismo, y la factorización imagen se conoce como el primer teorema de isomorfismo: el cociente por el núcleo es isomorfo a la imagen.

La factorización imagen existe en muchas categorías, y casi siempre es única salvo isomorfismo. Es una herramienta de uso diario: cuando una función es complicada, se separa la parte que pierde información, el cociente, de la parte que la conserva, la inclusión, y se estudian por separado.

## 12. Igualadores y coigualadores en otras categorías

En un orden, entre dos objetos hay a lo más una flecha, así que dos flechas paralelas f y g son siempre la misma. Su igualador es el objeto de partida con la identidad, y su coigualador también. Los órdenes no tienen igualadores interesantes, y eso los distingue de Set tanto como la ley del índice de Boole los distinguía en la clase 04.

En los espacios vectoriales, el igualador de dos transformaciones lineales f y g es el núcleo de f − g, el conjunto de vectores donde f y g coinciden. El coigualador es el cociente del espacio de llegada por la imagen de f − g. Así, resolver un sistema de ecuaciones lineales homogéneo es calcular un igualador, y la teoría del álgebra lineal sobre dimensiones, que la dimensión del núcleo más la de la imagen es la del espacio, es una relación entre un igualador y un coigualador.

En los grafos dirigidos, el coigualador pega vértices y aristas a la vez. En topología, el coigualador de dos funciones continuas es un espacio cociente: pegar los extremos de un segmento da una circunferencia, y pegar los lados opuestos de un cuadrado da un toro. El curso de topología computacional usa estas construcciones sin nombrarlas así. La clase 03 de este módulo las combina con los productos para obtener los productos fibrados y las sumas amalgamadas, y la clase 04 muestra que todas son casos de una sola noción, la de límite y colímite.

## 13. Ejercicios

1. Calcula el igualador de f(x) = x² y g(x) = x en ℤ/12. ¿Cuántos elementos tiene?
2. En Y = {a, b, c, d, e, f}, calcula el coigualador de las flechas f, g de X = {1, 2, 3} con f(1) = a, g(1) = c, f(2) = c, g(2) = e, f(3) = b, g(3) = d. ¿Cuántas clases quedan?
3. Demuestra que todo igualador es un monomorfismo, usando solo la propiedad universal.
4. Escribe la función de los enteros en {lunes, …, domingo} que da el día de la semana del día número n, contando el día 0 como lunes. ¿De qué coigualador sale? ¿Qué día es el día 100?
5. Comprueba con un ejemplo que la relación "tener el mismo número de cifras" no es compatible con el producto.
6. Usa la prueba del nueve para verificar 437 · 286 = 124982. ¿Detecta algo la prueba? Comprueba también con la del once.
7. Calcula el residuo módulo 9 y módulo 11 de 123456789 usando el artículo 12 de Gauss, sin dividir.
8. ¿Qué intercambio de dos cifras no vecinas tampoco detecta la prueba del once? Da un ejemplo.
9. Factoriza la función f(x) = x módulo 3, de {0, …, 8} en {0, 1, 2, 3}, como un cociente seguido de una inclusión. ¿Cuántas clases tiene el cociente? ¿Cuál es la imagen?
10. En el orden de los divisores de 12, ¿cuál es el igualador de dos flechas paralelas de 2 a 4? Explica por qué la respuesta no depende de cuáles sean las flechas.

## 14. Respuestas razonadas

1. Los x de 0 a 11 con x² ≡ x módulo 12 son 0, 1, 4 y 9: 4² = 16 ≡ 4 y 9² = 81 = 6 · 12 + 9. El igualador tiene cuatro elementos. Son los idempotentes de ℤ/12, y hay cuatro porque 12 = 4 · 3 tiene dos factores primos distintos.
2. Se pegan a con c, c con e y b con d. Las clases son {a, c, e}, {b, d} y {f}. Quedan tres clases.
3. Sea e el igualador de f y g, y sean u, u′ flechas de Z a E con e ∘ u = e ∘ u′. Llama z a esa flecha común de Z a X. Cumple f ∘ z = f ∘ e ∘ u = g ∘ e ∘ u = g ∘ z, así que la propiedad universal da una única flecha de Z a E que compuesta con e da z. Como u y u′ lo hacen, son iguales.
4. Es la función n ↦ día número (n módulo 7), con 0 lunes, 1 martes, y así. Sale del coigualador de x ↦ x y x ↦ x + 7 en los enteros. Como 100 = 14 · 7 + 2, el día 100 es miércoles.
5. 9 y 1 tienen una cifra, y 2 y 2 también. Pero 9 · 2 = 18 tiene dos cifras y 1 · 2 = 2 tiene una, así que el producto no respeta la relación.
6. La suma de las cifras de 437 es 14, que deja 5 módulo 9; la de 286 es 16, que deja 7. El producto de los residuos es 35, que deja 8. La suma de las cifras de 124982 es 26, que deja 8. La prueba no detecta error. Módulo 11, alternando signos desde la derecha: 437 da 7 − 3 + 4 = 8, y 286 da 6 − 8 + 2 = 0. El producto de los residuos es 0. Para 124982: 2 − 8 + 9 − 4 + 2 − 1 = 0. Tampoco hay error, y en efecto 437 · 286 = 124982.
7. Módulo 9: la suma de las cifras es 45, que es múltiplo de 9, así que el residuo es 0. Módulo 11, alternando desde la derecha: 9 − 8 + 7 − 6 + 5 − 4 + 3 − 2 + 1 = 5. El residuo es 5.
8. El intercambio de dos cifras separadas por exactamente una posición. Esas dos cifras tienen el mismo signo en la suma alternada, así que la suma no cambia. Por ejemplo, 123 y 321: 3 − 2 + 1 = 2 y 1 − 2 + 3 = 2, y en efecto 321 − 123 = 198 = 18 · 11.
9. El cociente pega los x con el mismo resto: {0, 3, 6}, {1, 4, 7}, {2, 5, 8}. Tiene tres clases. La imagen es {0, 1, 2}, y la inclusión de la imagen en {0, 1, 2, 3} no alcanza al 3. La función no es suprayectiva, pero su factorización separa limpiamente lo que pierde, el cociente, de lo que no alcanza, la inclusión.
10. En un orden hay a lo más una flecha de 2 a 4, así que dos flechas paralelas son la misma. El igualador es 2 con su identidad. La respuesta no depende de las flechas porque no hay dos flechas distintas que comparar.

## 15. Conexión con la investigación

Los cocientes por relaciones de equivalencia generadas aparecen en el corazón de la verificación de programas. Los procedimientos de decisión que usan los demostradores automáticos y los verificadores SMT, como Z3, incluyen un módulo llamado **clausura de congruencia**, que mantiene clases de términos iguales con unión y búsqueda y las cierra bajo la regla de Gauss: si a ≡ b, entonces f(a) ≡ f(b). Las técnicas de **saturación por igualdades**, muy usadas hoy en compiladores y optimizadores, guardan en una sola estructura todas las versiones equivalentes de un programa, como un cociente gigante, y luego eligen la más eficiente.

En matemáticas, la idea de Gauss de calcular "módulo" algo creció hasta convertirse en el estudio de los cocientes de anillos por ideales, de Dedekind y Kummer en el siglo XIX, y de ahí en la geometría algebraica moderna. En teoría de tipos homotópica, un área reciente que une la lógica con la topología, los cocientes son un tema delicado: hay maneras distintas de pegar elementos, y elegir entre ellas cambia qué se puede demostrar. Es una versión actual de la vieja duda de Gauss sobre si la congruencia debía escribirse con un signo de igualdad.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Gauss, *Disquisitiones Arithmeticae* (1801), en Internet Archive](https://archive.org/details/disquisitionesa00gaus) — la primera edición completa; la sección primera ocupa las pp. 1–7 (latín).

**Gratuitos**

- [Leinster, *Basic Category Theory*](https://arxiv.org/abs/1612.09375) — el capítulo 5 define igualadores y coigualadores como casos de límites y colímites (inglés).
- [Fong y Spivak, *Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316) — el capítulo 3 trata límites y colímites de bases de datos, incluidos los cocientes (inglés).

**Libro comercial opcional**

- [Lawvere y Schanuel, *Conceptual Mathematics: A First Introduction to Categories*](https://www.barnesandnoble.com/w/conceptual-mathematics-f-william-lawvere/1100948021) — explica los igualadores, la factorización imagen y los cocientes con ejemplos muy concretos (inglés).
