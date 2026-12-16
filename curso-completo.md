# Sistemas numéricos

> De los naturales a los complejos, construidos uno sobre otro: axiomas de Peano e inducción, enteros y racionales como cocientes, irracionales, el axioma del supremo, la construcción de los reales, decimales y aproximación, y los números complejos en forma polar.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-numeros/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Contar: los naturales y los enteros

Los números para contar, el principio de inducción que los gobierna y la ampliación que permite restar.

### 01. Los números naturales y los axiomas de Peano

Cinco axiomas bastan para definir los naturales, su suma, su producto y su orden.

- Contar antes de saber qué es un número
- Los axiomas de Peano: cero, sucesor e inducción
- Definir la suma y el producto por recursión
- Demostrar las propiedades: asociativa, conmutativa y distributiva
- El orden de los naturales
- Un modelo con conjuntos: los naturales de von Neumann (en Lógica y conjuntos)

**Laboratorios**

- La máquina de Peano: arma 2 + 3 y 2 · 3 aplicando solo la regla del sucesor, paso a paso
- Peano y sus impostores: quita un axioma y mira un modelo que cumple los demás y no es ℕ: un ciclo, dos cadenas o una cadena con cola
- Contador de sucesores: compara cuántas veces se aplica S para calcular a + b, a · b y aᵇ y mira la gráfica de pasos crecer
- La conmutativa por inducción, animada: sigue la demostración de a + b = b + a con la hipótesis inductiva resaltada en cada línea
- El orden por la suma: a ≤ b si existe c con a + c = b; arrastra a y b y mira la barra c que los separa aparecer o desaparecer

**Prácticas**

- Programa en Python los naturales como cadenas de sucesores con una clase `Nat` y define la suma y el producto por recursión. Qué observar: las propiedades conmutativa y asociativa no están programadas, salen de la recursión.

**La idea clave:** Todo lo que se sabe de los naturales sale de cinco axiomas y de definir por recursión.

### 02. El buen orden y el principio de inducción

Del principio del mínimo entero a la inducción, sus variantes y sus aplicaciones, hasta el binomio de Newton.

- El principio del buen orden
- Deducir la inducción del buen orden (y al revés)
- Inducción fuerte y con base desplazada
- Sumas que se demuestran por inducción: Σk, Σk², la geométrica
- Desigualdades por inducción: Bernoulli
- Los números combinatorios y el binomio de Newton, demostrado por inducción
- El conteo y las demostraciones combinatorias están en Matemáticas discretas

**Laboratorios**

- La escalera infinita: mueve el paso base y el paso inductivo y mira hasta dónde llega la demostración
- Suma de cuadrados en bloques: apila cubos y mira por qué Σk² = n(n+1)(2n+1)/6
- El menor contraejemplo: el laboratorio propone una afirmación falsa, busca el menor n donde falla y muestra el eslabón que rompe el paso inductivo
- Estampillas de 3 y 5: arma cualquier monto desde 8 y mira por qué la inducción fuerte necesita tres casos base
- Bernoulli en la gráfica: mueve x > −1 y n y compara (1 + x)ⁿ con 1 + nx lado a lado
- El triángulo de Pascal que se arma solo: construye fila por fila y mira cada coeficiente del binomio salir de los dos de arriba

**Prácticas**

- Con SymPy, calcula `summation(k**2, (k, 1, n))` y verifica la igualdad del paso inductivo con `simplify`. Qué observar: el paso inductivo es una identidad algebraica que SymPy confirma.

**La idea clave:** Si el primero cumple y cada uno arrastra al siguiente, cumplen todos: el buen orden lo garantiza.

### 03. Los números enteros: restar siempre

Los enteros construidos como clases de pares de naturales, su anillo y su orden.

- Por qué 3 − 5 no existe en los naturales
- Los enteros como clases de pares (a, b) que representan a − b
- La suma y el producto bien definidos
- El anillo ordenado de los enteros
- Valor absoluto y la regla de los signos demostrada
- Divisibilidad, primos y congruencias están en Matemáticas discretas

**Laboratorios**

- Pares que son el mismo entero: marca (a, b) en la cuadrícula y mira la diagonal que forma su clase
- Restar siempre: en los naturales, 3 − 5 se queda sin respuesta; mira la recta crecer hacia la izquierda a medida que se agregan las clases
- ¿Bien definida? Cambia los representantes de dos enteros y mira que la suma y el producto de pares caen siempre en la misma clase
- El orden de los enteros: arrastra a, b y c y mira cuándo a < b implica a·c < b·c y cuándo la desigualdad se invierte
- La regla de los signos demostrada: sigue la cadena de axiomas que lleva de 0 = 0·(−1) a (−1)(−1) = 1, paso a paso

**La idea clave:** Para ampliar un sistema numérico se toman pares y se identifican los que deben ser iguales.

## Parte 2 · Repartir: los racionales y sus huecos

Las fracciones permiten dividir y están por todas partes en la recta, pero dejan huecos.

### 04. Los números racionales

Las fracciones como clases de pares de enteros: un cuerpo ordenado, denso y numerable.

- Las fracciones como clases de equivalencia
- Operaciones y propiedades: el cuerpo de los racionales
- El orden y la densidad: entre dos fracciones siempre hay otra
- Decimales finitos y periódicos son exactamente los racionales
- Los racionales son numerables (con la cardinalidad de Lógica y conjuntos)
- El árbol de Stern-Brocot: todas las fracciones, una sola vez

**Laboratorios**

- Acércate a la recta: haz zoom entre dos fracciones y mira que siempre aparecen más
- Periodo de un decimal: elige p/q y mira la división larga repetir el ciclo de restos
- Fracciones iguales en una recta: marca (p, q) en la cuadrícula y mira que todas las fracciones equivalentes viven en la misma recta por el origen
- Del periódico a la fracción: escribe 0,1272727… y mira el truco de multiplicar por potencias de 10 y restar, paso a paso
- Baja por Stern-Brocot: elige izquierda o derecha en el árbol y mira cómo te acercas a una fracción dada, que aparece una sola vez

**Prácticas**

- Con `fractions.Fraction` de Python, convierte decimales periódicos en fracciones y calcula la longitud del periodo de 1/q para q primo distinto de 2 y 5. Qué observar: el periodo divide a q − 1.

**La idea clave:** Densos no es lo mismo que completos: los racionales están en todas partes y aun así dejan huecos.

### 05. Los huecos: números irracionales

La raíz de 2 no es racional, y el conjunto de racionales con cuadrado menor que 2 no tiene supremo racional.

- El descubrimiento pitagórico: la diagonal del cuadrado
- Demostración de que √2 no es racional, y su generalización a √n
- Un conjunto de racionales acotado sin supremo racional
- La suma y el producto de irracionales
- e y π son irracionales (enunciados; la de e se demuestra en Sucesiones y series)
- Algebraicos y trascendentes en una mirada

**Laboratorios**

- La caza del hueco: encierra √2 entre fracciones cada vez más cercanas y mira que ninguna cae justo encima
- Lado y diagonal sin medida común: resta el lado de la diagonal una y otra vez y mira que el proceso no termina nunca
- √n por el absurdo: elige n y sigue la demostración de la irracionalidad; cuando n es un cuadrado, mira el paso exacto donde falla
- Sin supremo racional: en {x ∈ ℚ : x² < 2}, propón una cota racional y mira al laboratorio construir otra más pequeña
- Irracional más irracional: elige dos irracionales (√2, −√2, π, 1 − π), predice si la suma y el producto son racionales y compruébalo

**La idea clave:** Un argumento por el absurdo basta para mostrar que la recta racional tiene huecos.

## Parte 3 · Medir: los números reales

Un axioma tapa los huecos; todo el análisis se apoya en él.

### 06. Los reales como cuerpo ordenado

Los axiomas de cuerpo y de orden, el valor absoluto, los intervalos y la resolución de inecuaciones.

- La axiomática: cuerpo, orden y completitud
- Consecuencias de los axiomas de cuerpo y de orden, demostradas
- La recta real e intervalos
- Valor absoluto y la desigualdad triangular
- Inecuaciones: lineales, cuadráticas, racionales y con valor absoluto
- Distancia en la recta: |x − a| < ε como un intervalo

**Laboratorios**

- Inecuaciones en la recta: escribe una desigualdad y mira el conjunto solución pintado sobre la recta, con sus extremos abiertos o cerrados
- La desigualdad triangular: arrastra a y b y mira cuándo |a + b| es igual a |a| + |b|
- Modelos que fallan: compara ℚ, ℝ y un cuerpo con pocos elementos frente a la lista de axiomas y mira cuál cae en cada uno
- ¿Qué axioma se usó? Una demostración de 0·a = 0 con cada paso etiquetado: toca un paso y mira el axioma que lo justifica
- El intervalo de ε: mueve a y ε y mira |x − a| < ε pintarse como un intervalo centrado en a

**Prácticas**

- Con `sympy.solve_univariate_inequality` resuelve inecuaciones racionales y con valor absoluto y compara con tu solución a mano. Qué observar: el signo cambia solo en los ceros del numerador y del denominador.

**La idea clave:** Una inecuación se resuelve mirando dónde cambia el signo, y |x − a| < ε es un intervalo centrado en a.

### 07. El axioma del supremo

Cotas, supremo e ínfimo, el axioma que distingue a los reales y sus consecuencias: Arquímedes, densidad y raíces.

- Conjuntos acotados, cotas superiores e inferiores
- Supremo e ínfimo: la menor de las cotas
- El axioma del supremo
- La propiedad arquimediana
- Densidad de los racionales y de los irracionales en la recta
- Existencia de √2 y de las raíces n-ésimas
- La parte entera

**Laboratorios**

- Busca el supremo: arrastra una cota hacia abajo hasta que deja de ser cota, sobre conjuntos con y sin máximo
- Arquímedes: elige un ε pequeño y mira cuántos pasos de tamaño ε hacen falta para pasar a M
- La franja del supremo: en {1 − 1/n}, mueve ε y mira el primer elemento que entra en (s − ε, s]
- Un racional entre dos reales: arrastra a < b, achica el paso 1/n hasta que cabe y mira el racional m/n que cae entre ellos
- √2 existe: sigue las dos ramas de la prueba sobre el supremo s de {x : x² < 2} y mira cómo s² < 2 y s² > 2 llevan a contradicción

**La idea clave:** El supremo es la menor cota superior; el axioma dice que en los reales siempre existe.

### 08. La construcción de los números reales

Las cortaduras de Dedekind demuestran que existe un cuerpo ordenado completo, y es único.

- Por qué construir lo que ya se tiene por axioma
- Las cortaduras de Dedekind
- Orden, suma y producto de cortaduras
- Las cortaduras satisfacen el axioma del supremo
- La otra construcción, por sucesiones de Cauchy (las sucesiones están en Sucesiones y series)
- Unicidad: dos cuerpos ordenados completos son isomorfos
- Los reales no son numerables

**Laboratorios**

- Arma una cortadura: elige qué racionales van a la izquierda y mira si el corte cae en un racional o en un hueco
- Sumar cortaduras: elige dos cortaduras y mira cómo se suman elemento a elemento sus lados izquierdos
- El supremo de cortaduras: apila varias cortaduras y mira la unión de sus lados izquierdos convertirse en la cortadura supremo
- Dos caminos al mismo real: elige dos sucesiones de racionales que se acercan a √2 y mira que su diferencia tiende a cero
- Un isomorfismo obligado: manda 1 a 1 y mira cómo quedan forzados los enteros, los racionales y, por supremos, todos los reales

**La idea clave:** Un número real es un corte en los racionales, y todo cuerpo ordenado completo es una copia de los reales.

### 09. Decimales, aproximación y fracciones continuas

Representar un real con dígitos, acotar el error y encontrar las mejores fracciones que lo aproximan.

- La representación decimal de un real y por qué 0,999… = 1
- Notación científica y cifras significativas
- Aproximar por exceso y por defecto, y el error
- Otras bases: binaria y hexadecimal
- Fracciones continuas y las mejores aproximaciones racionales
- Los números de la computadora: punto flotante (su análisis está en Análisis numérico)

**Laboratorios**

- Fracciones continuas de π, √2 y del número de oro: mira cada convergente y su error
- La recta en punto flotante: mira qué números representa una computadora con pocos bits y cómo se espacian
- ¿0,999… = 1? Agrega nueves y mira la distancia a 1 caer por debajo de cualquier ε que elijas
- Cifras que sobreviven: mide una cantidad con instrumentos de distinta precisión y mira cuántas cifras significativas quedan al multiplicar y dividir
- Cambio de base: escribe un número y mira las divisiones sucesivas que lo pasan a binario y a hexadecimal; mira 0,1 volverse periódico en base 2

**Prácticas**

- Con `decimal` y `sympy.continued_fraction_iterator`, calcula los convergentes de π y compara 22/7 y 355/113 con su error. Qué observar: el error de cada convergente es menor que 1/q².
- En Python, evalúa `0.1 + 0.2 == 0.3`. Qué observar: la computadora trabaja con aproximaciones binarias, no con los reales.

**La idea clave:** Todo real se aproxima por racionales con el error que se quiera; las fracciones continuas dan las mejores aproximaciones.

## Parte 4 · Girar: los números complejos

Un número cuyo cuadrado es −1 convierte el plano en un sistema numérico donde multiplicar es girar.

### 10. Los números complejos

De las fórmulas de Cardano a la definición como pares de reales: operaciones, conjugado y módulo.

- Una raíz cuadrada de −1 que aparece al resolver cúbicas
- La definición formal: pares de reales con un producto nuevo
- El plano complejo: parte real, parte imaginaria
- Suma, producto y cociente
- Conjugado y módulo, con sus propiedades
- Los complejos no se pueden ordenar como cuerpo

**Laboratorios**

- Suma como traslación: arrastra dos complejos en el plano y mira su suma y su producto
- Cardano y la raíz de −1: resuelve x³ = 15x + 4 con la fórmula y mira aparecer √−121 y cancelarse hasta dar 4
- Dos productos de pares: compara la regla de los complejos con el producto componente a componente; solo una da i² = −1 y permite dividir
- Conjugado y módulo: arrastra z y mira z̄ reflejado, |z| como distancia y z·z̄ caer siempre sobre el eje real
- Ordenar los complejos: propón un orden (lexicográfico o por módulo) y el laboratorio encuentra el axioma de cuerpo ordenado que falla

**Prácticas**

- Con los números `complex` de Python y SymPy, resuelve una cúbica con tres raíces reales por la fórmula de Cardano. Qué observar: los complejos aparecen en el camino aunque las raíces sean reales.

**La idea clave:** Los complejos son el plano con un producto: ampliar el sistema cuesta el orden.

### 11. Forma polar, De Moivre y raíces de la unidad

Módulo y argumento: multiplicar es girar y estirar, y las raíces n-ésimas forman un polígono regular.

- Módulo y argumento: la forma polar o trigonométrica (seno y coseno como razones del triángulo; como funciones están en Funciones)
- Multiplicar es sumar ángulos y multiplicar módulos
- La fórmula de De Moivre y las potencias
- Raíces n-ésimas de un complejo
- Las raíces de la unidad y los polígonos regulares
- La notación e^(iθ) (su justificación con series está en Sucesiones y series)
- El teorema fundamental del álgebra: enunciado; su demostración está en Variable compleja

**Laboratorios**

- Multiplicar es girar: arrastra z y mira cómo z·w rota y se estira; sube la potencia y mira la espiral
- Raíces de la unidad: mueve n y mira el polígono regular inscrito en el círculo
- De cartesiana a polar: arrastra z y mira el módulo y el argumento cambiar, con el salto del argumento al cruzar el eje real negativo
- De Moivre como calculadora: elige n, desarrolla (cos θ + i sen θ)ⁿ y mira salir las fórmulas de cos nθ y sen nθ
- Raíces de cualquier z: elige z y n y mira las n raíces repartidas en un círculo de radio |z|^(1/n)

**Prácticas**

- Con NumPy, calcula las raíces de zⁿ − 1 con `np.roots` y dibújalas con Matplotlib. Qué observar: forman un polígono regular y suman cero.

**La idea clave:** En forma polar, multiplicar complejos es multiplicar longitudes y sumar ángulos.

---

# Los números naturales y los axiomas de Peano

*Un niño cuenta con los dedos mucho antes de saber qué es un número, y aun así nunca se equivoca en que después del tres viene el cuatro. ¿Qué sabe, exactamente? Giuseppe Peano lo escribió en cinco axiomas: un primer número, una regla para pasar al siguiente y un principio que impide que se cuele nada más. De ahí salen la suma, el producto, el orden y todas sus propiedades, sin suponer ninguna.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/01-naturales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Contar antes de saber qué es un número

Pon tres piedras sobre la mesa. Ahora tres manzanas, tres dedos levantados, tres golpes en la puerta. Las piedras y los golpes no se parecen en nada, y sin embargo todos dicen «tres». Lo que comparten no es el material ni la forma: es que se pueden emparejar uno a uno, piedra con golpe, sin que sobre ni falte nadie. Un número natural es lo que tienen en común todas las colecciones que se emparejan así.

Esa respuesta, la de la cardinalidad, ya la conoces del [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html). Este capítulo toma otro camino, más cercano a cómo aprendimos a contar: no pregunta qué es el tres, sino cómo se llega a él. Se empieza en un primer número y se avanza de uno en uno: cero, uno, dos, tres. Contar es repetir una sola operación, pasar al siguiente.

> **Imagínalo así.** Piensa en una fila de casillas pintadas en el piso, como la de un juego de rayuela que no termina. Hay una casilla de salida y, desde cada casilla, un solo salto lleva a la siguiente. Nunca se vuelve a la salida saltando hacia adelante, dos casillas distintas no caen en la misma, y toda casilla se alcanza desde la salida con suficientes saltos. Esas cuatro reglas son, casi palabra por palabra, los axiomas de Peano.

*Diagrama: **Tres maneras de llegar al tres.** A la izquierda, tres piedras y tres golpes emparejados con líneas: el tres como lo que comparten dos colecciones que se emparejan sin que sobre nada. En el centro, las marcas de conteo |, ||, |||: cada número se obtiene del anterior agregando una marca. A la derecha, la cadena $0 \to 1 \to 2 \to 3$ del sucesor: el tres es lo que se alcanza desde el cero con tres saltos. El capítulo sigue la manera del centro y de la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-2))

En este curso, como en Lógica y conjuntos, los naturales empiezan en cero: $\mathbb{N} = \{0, 1, 2, \dots\}$, y escribimos $\mathbb{N}_{\ge 1}$ para los positivos. Empezar en 0 es la costumbre de la teoría de conjuntos y de la computación; Peano empezaba en 1, y nada cambia salvo dónde está la salida.

La pregunta de fondo del curso es qué números hacen falta y por qué. En los naturales se puede sumar y multiplicar, pero no siempre restar: $3 - 5$ no tiene respuesta. Cada capítulo agrega lo que falta, y la recta numérica se va llenando.

*Diagrama: **La recta del curso, al empezar.** Una recta de $-4$ a $6$ con los naturales $0, 1, 2, \dots, 6$ marcados como puntos aislados (en morado) y el resto apagado. Debajo, la escalera de ampliaciones que recorre el curso: $\mathbb{N}$ (contar, capítulos 1 y 2), $\mathbb{Z}$ (restar, capítulo 3), $\mathbb{Q}$ (repartir, capítulos 4 y 5), $\mathbb{R}$ (medir, capítulos 6 a 9) y $\mathbb{C}$ (girar, capítulos 10 y 11). Cada peldaño contiene al anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-1))

## Los axiomas de Peano: cero, sucesor e inducción

En 1888 Richard Dedekind publicó *¿Qué son y para qué sirven los números?* (*Was sind und was sollen die Zahlen?*), con un análisis de los naturales a partir de una sola función, el paso al siguiente. Un año después Giuseppe Peano, en Turín, publicó en latín *Arithmetices principia, nova methodo exposita* (1889), con una lista de axiomas escrita en símbolos. Hoy se los conoce como axiomas de Peano, aunque las ideas de los dos coinciden en lo esencial.

**Definición 1.1** (axiomas de Peano). Un **sistema de Peano** (*Peano system*) es un conjunto $\mathbb{N}$ con un elemento $0$ y una función $S\colon \mathbb{N} \to \mathbb{N}$, la **función sucesor** (*successor function*), que cumplen:

1. $0 \in \mathbb{N}$.
2. Todo $n \in \mathbb{N}$ tiene un sucesor $S(n) \in \mathbb{N}$ (es decir, $S$ es una función de $\mathbb{N}$ en $\mathbb{N}$).
3. El $0$ no es sucesor de nadie: $S(n) \ne 0$ para todo $n$.
4. Números distintos tienen sucesores distintos: si $S(m) = S(n)$, entonces $m = n$.
5. **Axioma de inducción** (*induction axiom*): si $A \subseteq \mathbb{N}$ cumple $0 \in A$ y $n \in A \Rightarrow S(n) \in A$ para todo $n$, entonces $A = \mathbb{N}$.

Los nombres de siempre son abreviaturas: $1 = S(0)$, $2 = S(1) = S(S(0))$, $3 = S(2)$, y así. Un ejemplo de sistema de Peano son los naturales de siempre con $S(n) = n + 1$. Otro, menos obvio, son los pares $\{0, 2, 4, \dots\}$ con $S(n) = n + 2$: cumplen los cinco axiomas, con el $0$ como salida. Un contraejemplo es $\mathbb{Z}$ con $S(n) = n + 1$: falla el axioma 3, porque $0 = S(-1)$.

*Diagrama: **La cadena de Peano.** Los puntos $0, 1, 2, 3, 4, \dots$ unidos por flechas $S$, cada una de un punto al siguiente. Sobre la cadena, cada axioma señala lo que prohíbe: el 3, ninguna flecha que entre al $0$; el 4, dos flechas que lleguen al mismo punto; el 5, puntos sueltos fuera de la cadena (una isla gris con una pregunta). Lo que queda es exactamente una fila que empieza en $0$ y no termina.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-3))

Cada axioma está ahí para descartar un **impostor**: una estructura que cumple los demás y no es $\mathbb{N}$.

- Sin el axioma 3, un **ciclo** sirve: $\{0, 1, 2, 3\}$ con $S(3) = 0$, como las horas de un reloj de cuatro horas. Es inyectivo, y la inducción vale (desde $0$ se recorre todo), pero contar vuelve al principio.
- Sin el axioma 4, sirve una **cadena con cola**: $0 \to 1 \to 2 \to 3 \to 4$ y $S(4) = 2$, con la forma de la letra griega $\rho$. El $0$ no es sucesor de nadie y todo se alcanza desde el $0$, pero el $2$ es sucesor de dos números.
- Sin el axioma 5, sirven **dos cadenas**: $\mathbb{N}$ y, al lado, una copia $0', 1', 2', \dots$ El conjunto $A = \mathbb{N}$ contiene al $0$ y es cerrado por $S$, pero no es todo: la segunda cadena se coló.

> **Laboratorio interactivo: Peano y sus impostores: quita un axioma y mira un modelo que cumple los demás y no es ℕ**
>
> Elige un modelo (los naturales, un ciclo, una cadena con cola, dos cadenas o una cadena que se corta) y su tamaño. El laboratorio dibuja los puntos y las flechas del sucesor y marca qué axiomas cumple. Toca los puntos para armar un conjunto $A$ (en verde) y mira si cumple las hipótesis de la inducción: en las dos cadenas puedes armar un $A$ que las cumple sin ser todo el conjunto.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-2

*Diagrama: **Cuatro impostores y el axioma que cada uno rompe.** Cuatro recuadros, uno por modelo: un ciclo de cuatro puntos (rompe el axioma 3: una flecha entra al $0$), una cadena con cola de cinco puntos que vuelve al $2$ (rompe el 4: dos flechas llegan al $2$), dos cadenas paralelas (rompe el 5: la cadena de abajo no se alcanza desde el $0$) y una cadena que se corta en el $3$ (rompe el 2: el $3$ no tiene sucesor). En cada recuadro, la pieza que falla está en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-4))

El axioma 5 es distinto de los demás: habla de **todos** los subconjuntos de $\mathbb{N}$. Dice que $\mathbb{N}$ es lo más chico posible, nada más que lo que se alcanza desde el $0$. De él sale el método de demostración más usado sobre los naturales, que el [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html) estudia a fondo. Aquí va su primer uso.

**Proposición 1.2** (todo natural distinto de cero es un sucesor). Para todo $n \in \mathbb{N}$: si $n \ne 0$, existe $m \in \mathbb{N}$ con $n = S(m)$. Además, $S(n) \ne n$.

La idea: el conjunto de los naturales que son $0$ o un sucesor contiene al $0$ y, trivialmente, a cada sucesor; por inducción es todo $\mathbb{N}$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor).** Sea $A = \{n \in \mathbb{N} : n = 0 \text{ o } n = S(m) \text{ para algún } m\}$. Entonces $0 \in A$, y si $n \in A$, el número $S(n)$ es un sucesor, así que $S(n) \in A$. Por el axioma 5, $A = \mathbb{N}$.

Para la segunda parte, sea $B = \{n : S(n) \ne n\}$. Por el axioma 3, $S(0) \ne 0$, así que $0 \in B$. Si $n \in B$ y fuera $S(S(n)) = S(n)$, por el axioma 4 sería $S(n) = n$, contra $n \in B$; luego $S(n) \in B$. Por el axioma 5, $B = \mathbb{N}$. $\blacksquare$

∎

¿Hay muchos sistemas de Peano distintos? Los pares con $n \mapsto n+2$ lo son, pero solo cambian los nombres: $0 \mapsto 0$, $1 \mapsto 2$, $2 \mapsto 4$. Dedekind demostró en 1888 que siempre es así: dos sistemas de Peano cualesquiera son copias uno del otro (lo veremos al final de la próxima sección). Por eso tiene sentido decir «los» naturales.

## Definir la suma y el producto por recursión

Los axiomas no mencionan la suma. ¿Cómo se define $2 + 3$ si solo se sabe pasar al siguiente? Como lo hace un niño que cuenta con los dedos: «dos… y tres más: tres, cuatro, cinco». Sumar $3$ es avanzar tres veces. Sumar $0$ es no moverse, y sumar el sucesor de $b$ es sumar $b$ y avanzar una vez más.

**Definición 1.3** (suma). La **suma** (*addition*) de naturales es la operación $+$ definida, para todo $a$, por las dos reglas

$$
a + 0 = a, \qquad a + S(b) = S(a + b).\tag{1.1}
$$

La definición es **recursiva** (*recursive*): la segunda regla define la suma con $S(b)$ usando la suma con $b$, un caso más chico. Con ella:

$$
\begin{aligned}
2 + 3 &= 2 + S(2) = S(2 + 2) = S(2 + S(1)) = S(S(2 + 1)) \\
&= S(S(2 + S(0))) = S(S(S(2 + 0))) = S(S(S(2))) = 5.
\end{aligned}
$$

En particular, $a + 1 = a + S(0) = S(a + 0) = S(a)$: el sucesor es «sumar uno», y desde ahora escribimos $n + 1$ y $S(n)$ indistintamente.

*Diagrama: **Desplegar $2 + 3$ con las dos reglas.** Una escalera de siete renglones. Cada renglón aplica una regla a la expresión del anterior: tres veces la regla $a + S(b) = S(a + b)$ (en morado), que saca una $S$ hacia afuera y baja el segundo sumando en uno, una vez la regla $a + 0 = a$ (en verde) y, al final, la lectura de $S(S(S(2)))$ como $5$. A la derecha, la recta con el $2$ y tres saltos hasta el $5$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-5))

**Definición 1.4** (producto). El **producto** (*multiplication*) de naturales se define, para todo $a$, por

$$
a \cdot 0 = 0, \qquad a \cdot S(b) = a \cdot b + a.\tag{1.2}
$$

Multiplicar por $b + 1$ es multiplicar por $b$ y sumar una vez más $a$: el producto es suma repetida. Por ejemplo, $2 \cdot 3 = 2 \cdot 2 + 2 = (2 \cdot 1 + 2) + 2 = ((2 \cdot 0 + 2) + 2) + 2 = 6$. De la misma forma se define la potencia, $a^0 = 1$ y $a^{S(b)} = a^b \cdot a$: es producto repetido.

> **Laboratorio interactivo: La máquina de Peano: arma 2 + 3 y 2 · 3 aplicando solo la regla del sucesor, paso a paso**
>
> Elige la operación y los números $a$ y $b$, y pulsa «Un paso» para aplicar una regla. Cada renglón muestra qué regla se usó y la recta marca dónde va la cuenta. El contador dice cuántas reglas aplicaste. Prueba $2 + 3$ y $3 + 2$: dan lo mismo, pero no por el mismo camino.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-1

¿Por qué estas reglas definen de verdad una operación, una sola, en todo $\mathbb{N}$? Que la definición se refiera a sí misma parece un círculo. No lo es, y la razón es el axioma de inducción.

**Teorema 1.5** (teorema de recursión). Sean $X$ un conjunto, $x_0 \in X$ y $g\colon X \to X$ una función. Existe una única función $f\colon \mathbb{N} \to X$ con

$$
f(0) = x_0, \qquad f(S(n)) = g(f(n)) \text{ para todo } n.
$$

Es el **teorema de recursión** (*recursion theorem*). La idea: la función buscada es la menor relación que contiene a $(0, x_0)$ y pasa de $(n, x)$ a $(S(n), g(x))$; la inducción muestra que a cada $n$ le toca un solo valor.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-recursion).** *Unicidad.* Si $f$ y $f'$ cumplen las dos ecuaciones, sea $A = \{n : f(n) = f'(n)\}$. Está el $0$, porque $f(0) = x_0 = f'(0)$, y si $n \in A$, $f(S(n)) = g(f(n)) = g(f'(n)) = f'(S(n))$. Por el axioma 5, $A = \mathbb{N}$.

*Existencia.* Llamemos **admisible** a una relación $R \subseteq \mathbb{N} \times X$ con $(0, x_0) \in R$ y tal que $(n, x) \in R \Rightarrow (S(n), g(x)) \in R$. $\mathbb{N} \times X$ es admisible; sea $F$ la intersección de todas las admisibles, que también lo es. Probamos por inducción que para cada $n$ hay exactamente un $x$ con $(n, x) \in F$. Hay al menos uno: el conjunto de los $n$ que tienen alguno contiene al $0$ y es cerrado por $S$. Para $n = 0$ hay uno solo: si $(0, y) \in F$ con $y \ne x_0$, quitar el par $(0, y)$ deja una relación admisible, porque ningún par de la forma $(S(n), g(x))$ es $(0, y)$ (axioma 3); eso contradice que $F$ es la menor. Si para $n$ hay un único $x$, y $(S(n), y) \in F$ con $y \ne g(x)$, quitar $(S(n), y)$ deja una relación admisible: el único par que la admisibilidad exige con primera coordenada $S(n)$ es $(S(n), g(x))$, porque si $S(m) = S(n)$ entonces $m = n$ (axioma 4). Otra vez contradice que $F$ es la menor. Así $F$ es una función, y cumple las dos ecuaciones por ser admisible. $\blacksquare$

∎

Para la suma, se fija $a$ y se aplica el teorema con $X = \mathbb{N}$, $x_0 = a$ y $g = S$: sale la función $b \mapsto a + b$. Para el producto, $x_0 = 0$ y $g(x) = x + a$. La demostración usa los axiomas 3, 4 y 5: en un ciclo no se puede definir así la suma, porque al volver al $0$ la regla le pediría otro valor.

**Corolario 1.6** (Dedekind: todos los sistemas de Peano son iguales). Si $(\mathbb{N}, 0, S)$ y $(N', 0', S')$ son sistemas de Peano, existe una biyección $h\colon \mathbb{N} \to N'$ con $h(0) = 0'$ y $h(S(n)) = S'(h(n))$.

**Demostración · [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-categoricidad).** El teorema de recursión da $h\colon \mathbb{N} \to N'$ con $h(0) = 0'$ y $h(S(n)) = S'(h(n))$, y aplicado a $N'$ da $k\colon N' \to \mathbb{N}$ con $k(0') = 0$ y $k(S'(m)) = S(k(m))$. La composición $k \circ h$ cumple $k(h(0)) = 0$ y $k(h(S(n))) = S(k(h(n)))$, igual que la identidad de $\mathbb{N}$; por la unicidad del teorema, $k \circ h = \mathrm{id}$. Del mismo modo $h \circ k = \mathrm{id}$, así que $h$ es biyectiva. $\blacksquare$

∎

> **Laboratorio interactivo: Contador de sucesores: compara cuántas veces se aplica S para calcular a + b, a · b y aᵇ y mira la gráfica de pasos crecer**
>
> Mueve $a$ y $b$. El laboratorio cuenta cuántas veces se aplica $S$ si se calcula todo con las reglas recursivas: $a + b$, $a \cdot b$ y $a^b$ (contando también la $S$ de $1 = S(0)$). Las barras usan escala logarítmica: cada raya es diez veces la anterior. La lectura da la cifra exacta y cuánto tardaría una computadora que aplica mil millones de $S$ por segundo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-3

Contar sucesores no es una curiosidad: muestra por qué nadie calcula así. Para $a + b$ se aplican $b$ sucesores; para $a \cdot b$, $a \cdot b$; para $a^b$, más de $a^b$. Con $a = 10$ y $b = 20$, la potencia exige más de $10^{20}$ pasos, más de tres mil años a mil millones por segundo. Las computadoras representan los números en base 2 y suman cifra por cifra, con un costo proporcional a la cantidad de cifras, no al tamaño del número. La definición de Peano dice **qué** es la suma; la escritura posicional, **cómo** calcularla rápido.

### Práctica (en la terminal): Los naturales de Peano en Python: una clase Nat con suma y producto por recursión

Vas a crear la carpeta del curso, `numeros`, con un entorno virtual de Python y la biblioteca de álgebra simbólica **SymPy**, que usarán los capítulos siguientes junto con los módulos `fractions` y `decimal`. Necesitas Python 3.10 o más reciente. Las prácticas de todo el curso usan esta misma carpeta.

```
# Windows
mkdir $HOME\numeros
cd $HOME\numeros
python -m venv .venv
.venv\Scripts\activate
pip install sympy

# macOS y Linux
mkdir -p ~/numeros
cd ~/numeros
python3 -m venv .venv
source .venv/bin/activate
pip install sympy
```

1. Guarda este programa como `peano.py` dentro de `numeros`. Un `Nat` guarda solo a su anterior: el cero no tiene, y `S()` crea un número nuevo que apunta al actual. La suma y el producto son las dos reglas de [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y [(1.2)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-producto), escritas tal cual.

```
"""Los naturales de Peano como cadenas de sucesores: suma y producto por recursión.

Uso: python peano.py
"""
from itertools import product

class Nat:
    """Un natural es CERO o el sucesor S(n) de otro natural."""

    def __init__(self, anterior=None):
        self.anterior = anterior          # None solo para el cero

    def S(self):
        return Nat(self)

    def es_cero(self):
        return self.anterior is None

    def __add__(self, otro):              # a + 0 = a ;  a + S(b) = S(a + b)
        if otro.es_cero():
            return self
        return (self + otro.anterior).S()

    def __mul__(self, otro):              # a · 0 = 0 ;  a · S(b) = a · b + a
        if otro.es_cero():
            return CERO
        return self * otro.anterior + self

    def __eq__(self, otro):               # iguales si tienen la misma cantidad de S
        if self.es_cero() or otro.es_cero():
            return self.es_cero() and otro.es_cero()
        return self.anterior == otro.anterior

    def __int__(self):                    # contar las S (solo para mostrar)
        return 0 if self.es_cero() else 1 + int(self.anterior)

    def __repr__(self):
        k = int(self)
        return "0" if k == 0 else "S(" * k + "0" + ")" * k

CERO = Nat()

def nat(k):
    """El natural S(S(...S(0)...)) con k sucesores."""
    n = CERO
    for _ in range(k):
        n = n.S()
    return n

dos, tres = nat(2), nat(3)
print("2 =", dos, " 3 =", tres)
print("2 + 3 =", dos + tres, "=", int(dos + tres))
print("2 · 3 =", int(dos * tres), " 3 · 2 =", int(tres * dos))

# Ninguna de estas propiedades está programada: solo hay dos reglas por operación
N = [nat(k) for k in range(8)]
conm_suma = all(a + b == b + a for a, b in product(N, repeat=2))
asoc_suma = all((a + b) + c == a + (b + c) for a, b, c in product(N, repeat=3))
conm_prod = all(a * b == b * a for a, b in product(N, repeat=2))
distrib = all(a * (b + c) == a * b + a * c for a, b, c in product(N, repeat=3))
print("Probado en 0..7: conmutativa +", conm_suma, "| asociativa +", asoc_suma,
      "| conmutativa ·", conm_prod, "| distributiva", distrib)

# Contar cuántas veces se aplica S en a + b y en a · b
cuenta = 0
_S = Nat.S
def S_contado(self):
    global cuenta
    cuenta += 1
    return _S(self)
Nat.S = S_contado
for a, b in [(2, 3), (3, 2), (5, 4), (4, 5)]:
    x, y = nat(a), nat(b)
    cuenta = 0; x + y; s = cuenta
    cuenta = 0; x * y; p = cuenta
    print(f"a = {a}, b = {b}: S se aplica {s} veces en a + b y {p} veces en a · b")
```

2. Córrelo:

```
# Windows
python peano.py

# macOS y Linux
python3 peano.py
```

En esta máquina, la salida fue:

```
2 = S(S(0))  3 = S(S(S(0)))
2 + 3 = S(S(S(S(S(0))))) = 5
2 · 3 = 6  3 · 2 = 6
Probado en 0..7: conmutativa + True | asociativa + True | conmutativa · True | distributiva True
a = 2, b = 3: S se aplica 3 veces en a + b y 6 veces en a · b
a = 3, b = 2: S se aplica 2 veces en a + b y 6 veces en a · b
a = 5, b = 4: S se aplica 4 veces en a + b y 20 veces en a · b
a = 4, b = 5: S se aplica 5 veces en a + b y 20 veces en a · b
```

**Qué observar:** el programa nunca dice que la suma sea conmutativa ni asociativa, y sin embargo las cuatro propiedades salen `True` en todos los casos de 0 a 7: salen de la recursión. Comprobar 512 casos no es demostrarlas para todos los naturales; eso lo hace la sección siguiente. Fíjate también en el costo: $2 + 3$ aplica 3 sucesores y $3 + 2$ solo 2, porque la recursión baja por el segundo sumando, aunque el resultado sea el mismo; el producto aplica exactamente $a \cdot b$.

## Demostrar las propiedades: asociativa, conmutativa y distributiva

Que $2 + 3 = 3 + 2$ se comprueba con la máquina. Que $a + b = b + a$ para **todos** los naturales hay que demostrarlo, y la única herramienta es el axioma 5. El esquema es siempre el mismo: se fija lo que no interesa, se forma el conjunto de los $b$ para los que vale la propiedad y se ve que contiene al $0$ y es cerrado por $S$. Las propiedades que vamos a demostrar son la **asociativa** (*associative*, $(a+b)+c = a+(b+c)$), la **conmutativa** (*commutative*, $a+b = b+a$) y la **distributiva** (*distributive*, $a(b+c) = ab+ac$). Al razonar así, «supongamos que vale para $b$» se llama **hipótesis inductiva** (*inductive hypothesis*).

**Proposición 1.7** (la suma es asociativa). Para todos $a, b, c \in \mathbb{N}$, $(a + b) + c = a + (b + c)$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-asociativa).** Fijamos $a$ y $b$, e inducimos sobre $c$. Para $c = 0$: $(a + b) + 0 = a + b = a + (b + 0)$, usando dos veces $x + 0 = x$. Si vale para $c$:

$$
(a + b) + S(c) = S((a + b) + c) = S(a + (b + c)) = a + S(b + c) = a + (b + S(c)),
$$

donde la primera, la tercera y la cuarta igualdad son la segunda regla de [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y la segunda es la hipótesis inductiva. $\blacksquare$

∎

La conmutativa es más delicada, porque la definición no trata igual a los dos sumandos: la recursión baja por el de la derecha. Hacen falta dos lemas que dicen cómo se porta el sumando de la izquierda.

**Lema 1.8** (el cero y el sucesor a la izquierda). Para todos $a, b \in \mathbb{N}$: (1) $0 + b = b$; (2) $S(a) + b = S(a + b)$.

**Demostración · [Lema 1.8](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-lemas-suma).** (1) Por inducción sobre $b$: $0 + 0 = 0$, y si $0 + b = b$, entonces $0 + S(b) = S(0 + b) = S(b)$.

(2) Fijamos $a$ e inducimos sobre $b$. Para $b = 0$: $S(a) + 0 = S(a) = S(a + 0)$. Si $S(a) + b = S(a + b)$, entonces $S(a) + S(b) = S(S(a) + b) = S(S(a + b)) = S(a + S(b))$, usando la definición, la hipótesis inductiva y otra vez la definición. $\blacksquare$

∎

**Teorema 1.9** (la suma es conmutativa). Para todos $a, b \in \mathbb{N}$, $a + b = b + a$.

La idea: inducción sobre $b$; el lema (1) da el caso base y el lema (2) permite pasar la $S$ del otro lado.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-conmutativa).** Fijamos $a$. Para $b = 0$: $a + 0 = a = 0 + a$, por la definición y el lema (1). Si $a + b = b + a$, entonces

$$
a + S(b) = S(a + b) = S(b + a) = S(b) + a,
$$

por la definición, la hipótesis inductiva y el lema (2). $\blacksquare$

∎

> **Laboratorio interactivo: La conmutativa por inducción, animada: sigue la demostración de a + b = b + a con la hipótesis inductiva resaltada en cada línea**
>
> Elige $a$ y $b$ y avanza con «Siguiente línea». La demostración de $a + b = b + a$ se apoya en la de $a + (b-1) = (b-1) + a$, que se apoya en la anterior, hasta llegar al caso base $a + 0 = 0 + a$. Cada renglón muestra la igualdad general y la misma igualdad con tus números; la hipótesis inductiva que se usa está resaltada y su flecha apunta al renglón donde se demostró.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-4

*Diagrama: **Qué propiedad se demuestra con cuál.** Un grafo de dependencias. Arriba, las definiciones de la suma y del producto y el axioma 5. De ahí salen la asociativa de la suma y los dos lemas del cero y del sucesor a la izquierda; los lemas llevan a la conmutativa de la suma. La conmutativa y la asociativa de la suma llevan a la distributiva; la distributiva, a la asociativa del producto y, con dos lemas parecidos para el producto, a la conmutativa del producto. Cada flecha es un «se usa en».* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-7))

Las otras propiedades siguen el mismo esquema. Las demostramos una y dejamos las demás como ejercicios, porque son el mejor entrenamiento para el capítulo 2.

**Proposición 1.10** (propiedad distributiva). Para todos $a, b, c \in \mathbb{N}$, $a \cdot (b + c) = a \cdot b + a \cdot c$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-distributiva).** Fijamos $a$ y $b$, e inducimos sobre $c$. Para $c = 0$: $a \cdot (b + 0) = a \cdot b = a \cdot b + 0 = a \cdot b + a \cdot 0$. Si vale para $c$:

$$
a \cdot (b + S(c)) = a \cdot S(b + c) = a \cdot (b + c) + a = (a \cdot b + a \cdot c) + a = a \cdot b + (a \cdot c + a) = a \cdot b + a \cdot S(c),
$$

usando la definición de la suma, la del producto, la hipótesis inductiva, la asociativa de la suma y otra vez la definición del producto. $\blacksquare$

∎

Con la distributiva salen la asociativa del producto, $(a \cdot b) \cdot c = a \cdot (b \cdot c)$, y la conmutativa, $a \cdot b = b \cdot a$ (ejercicios 1.4 y 1.5). La distributiva por la derecha, $(a + b) \cdot c = a \cdot c + b \cdot c$, se deduce de la conmutativa del producto. Dos propiedades más completan la lista, con la misma técnica; la primera es la **cancelación** (*cancellation*):

**Proposición 1.11** (cancelación). Para todos $a, b, c \in \mathbb{N}$: si $a + c = b + c$, entonces $a = b$. Si $a + b = 0$, entonces $a = b = 0$. Si $a \cdot b = 0$, entonces $a = 0$ o $b = 0$.

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-cancelacion).** La primera, por inducción sobre $c$: con $c = 0$ no hay nada que probar, y si $a + S(c) = b + S(c)$, entonces $S(a + c) = S(b + c)$ y, por el axioma 4, $a + c = b + c$; la hipótesis inductiva da $a = b$. Para la segunda, si $b \ne 0$, por la [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor) es $b = S(m)$ y $a + b = S(a + m) \ne 0$ por el axioma 3; así $b = 0$, y entonces $a = a + 0 = 0$. Para la tercera, si $b = S(m)$ y $a \ne 0$, entonces $a \cdot b = a \cdot m + a$, que no es $0$ por la segunda parte. $\blacksquare$

∎

*Diagrama: **El producto como rectángulo.** A la izquierda, $2 \cdot 3$ como un rectángulo de 2 filas y 3 columnas de cuadritos: la recursión $a \cdot S(b) = a \cdot b + a$ agrega una columna de $a$ cuadritos cada vez (las tres columnas en tonos distintos). A la derecha, el mismo rectángulo girado: 3 filas y 2 columnas, los mismos 6 cuadritos. El giro sugiere que $2 \cdot 3 = 3 \cdot 2$; la demostración por inducción lo garantiza para todos los naturales, aun los que no se pueden dibujar.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-6))

## El orden de los naturales

¿Cuándo un natural es menor que otro? Cuando para llegar al segundo hay que avanzar desde el primero. En la rayuela, la casilla 3 está antes de la 7 porque desde la 3 se llega a la 7 con cuatro saltos. Dar $c$ saltos desde $a$ es sumarle $c$.

**Definición 1.12** (orden de los naturales). Para $a, b \in \mathbb{N}$, $a \le b$ si existe $c \in \mathbb{N}$ con $a + c = b$. Escribimos $a < b$ si $a \le b$ y $a \ne b$.

Ejemplo: $3 \le 7$ con $c = 4$, y $0 \le b$ para todo $b$, con $c = b$ (lema (1)). Contraejemplo: $7 \le 3$ es falso. Si fuera $7 + c = 3$, entonces $3 + (4 + c) = 3 = 3 + 0$, y la cancelación daría $4 + c = 0$, que obliga a $4 = 0$. El número $c$ es único cuando existe, por la cancelación, y es la **diferencia** $b - a$: en $\mathbb{N}$, restar solo tiene sentido cuando $a \le b$.

**Teorema 1.13** (el orden de los naturales es total). La relación $\le$ es un **orden total** (*total order*) en $\mathbb{N}$: para todos $a, b, c$,

1. $a \le a$ (reflexiva);
2. si $a \le b$ y $b \le a$, entonces $a = b$ (antisimétrica);
3. si $a \le b$ y $b \le c$, entonces $a \le c$ (transitiva);
4. $a \le b$ o $b \le a$ (total).

La idea: las tres primeras son cuentas con la definición; la cuarta es una inducción sobre $b$.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-orden-total).** (1) $a + 0 = a$. (2) Si $a + c = b$ y $b + d = a$, entonces $a + (c + d) = a = a + 0$, y por la cancelación $c + d = 0$, así que $c = d = 0$ y $a = b$. (3) Si $a + u = b$ y $b + v = c$, entonces $a + (u + v) = (a + u) + v = c$ por la asociativa. (4) Fijamos $a$ e inducimos sobre $b$. Para $b = 0$, $0 \le a$. Si $a \le b$ o $b \le a$: en el primer caso $a + c = b$ y $a + S(c) = S(b)$, así que $a \le S(b)$. En el segundo, $b + c = a$; si $c = 0$, entonces $a = b$ y $a \le S(b)$ con $1$; si $c = S(d)$, entonces $S(b) + d = S(b + d) = b + S(d) = a$ por el lema (2), así que $S(b) \le a$. $\blacksquare$

∎

Los órdenes totales y sus propiedades se estudian en el [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html); aquí basta saber que $\le$ es uno. Además, el orden se lleva bien con las operaciones y no deja huecos entre un número y su sucesor:

**Proposición 1.14** (compatibilidad y sucesor inmediato). Para todos $a, b, d \in \mathbb{N}$: (1) si $a \le b$, entonces $a + d \le b + d$ y $a \cdot d \le b \cdot d$; (2) $a < b$ si y solo si $S(a) \le b$; en particular, no hay ningún natural $x$ con $a < x < S(a)$.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-compatible).** (1) Si $a + c = b$, entonces $(a + d) + c = b + d$ por la asociativa y la conmutativa, y $a \cdot d + c \cdot d = b \cdot d$ por la distributiva por la derecha (que sale de la conmutativa del producto). (2) Si $a < b$, hay $c$ con $a + c = b$ y $c \ne 0$, porque $a \ne b$; por la [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor), $c = S(d)$ y $S(a) + d = S(a + d) = a + S(d) = b$, así que $S(a) \le b$. Al revés, si $S(a) + d = b$, entonces $a + S(d) = b$, y $a \ne b$ porque $S(d) \ne 0$ y la cancelación impide $a + S(d) = a + 0$. Si fuera $a < x < S(a)$, por (2) sería $S(a) \le x$ y $x < S(a)$, contra la antisimetría. $\blacksquare$

∎

> **Laboratorio interactivo: El orden por la suma: a ≤ b si existe c con a + c = b; arrastra a y b y mira la barra c que los separa aparecer o desaparecer**
>
> Arrastra los puntos $a$ y $b$ sobre la recta (o usa los deslizadores). Si $a \le b$, aparece la barra verde de largo $c$ con $a + c = b$; si no, la barra se dibuja del otro lado, de $b$ a $a$, y la lectura explica por qué no hay $c$ para $a \le b$. Mueve $d$ para trasladar los dos puntos a la vez: la barra $c$ no cambia de largo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-5

*Diagrama: **El orden se lee como una barra.** Arriba, la recta de $0$ a $10$ con $a = 3$ y $b = 7$ y una barra verde de largo $c = 4$ entre ellos: $3 + 4 = 7$, así que $3 \le 7$. En el medio, los mismos puntos trasladados en $d = 2$: $5$ y $9$, con la misma barra de largo 4 (compatibilidad con la suma). Abajo, $a = 4$ y su sucesor $5$, sin ningún natural entre ellos: el punto $4{,}5$ tachado no es un natural.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-8))

Este orden tiene una propiedad que $\mathbb{Z}$ y los racionales no tienen: todo subconjunto no vacío de $\mathbb{N}$ tiene un elemento mínimo. Es el **principio del buen orden** (*well-ordering principle*), y el [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html) demuestra que, junto con lo que ya sabemos, equivale al axioma de inducción.

## Un modelo con conjuntos: los naturales de von Neumann (en Lógica y conjuntos)

Los axiomas de Peano dicen cómo se portan los naturales, pero no dicen qué son. ¿Existe siquiera un sistema de Peano? Si todo en matemática es un conjunto, debería poder construirse uno con conjuntos. John von Neumann dio en 1923 la construcción que se usa hoy: cada natural es el conjunto de los anteriores,

$$
0 = \varnothing,\quad 1 = \{0\},\quad 2 = \{0, 1\},\quad 3 = \{0, 1, 2\},\quad S(n) = n \cup \{n\}.
$$

El axioma del infinito de la teoría de conjuntos garantiza que existe un conjunto que contiene al $\varnothing$ y es cerrado por $S$; el menor de ellos, $\omega$, cumple los cinco axiomas, y el orden resulta ser la pertenencia: $m < n$ si y solo si $m \in n$. Todo eso está construido y demostrado en el [capítulo 11 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/11-paradojas-y-zfc.html), y no lo repetimos. Lo que importa aquí es la consecuencia: por la [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-categoricidad), $\omega$ es una copia de cualquier otro sistema de Peano. Desde ahora, $\mathbb{N}$ es ese sistema, y los capítulos siguientes construirán los demás números a partir de él.

*Diagrama: **De contar a demostrar: una línea de tiempo.** Grassmann define la suma y el producto por recursión en su *Lehrbuch der Arithmetik* (1861); Peirce da una axiomática de la aritmética (1881); Dedekind publica *Was sind und was sollen die Zahlen?* (1888); Peano, *Arithmetices principia* (1889); von Neumann, los naturales como conjuntos (1923); Skolem, un modelo no estándar de la aritmética de primer orden (1933). Abajo, en una franja gris, dónde vive hoy cada idea: los naturales recursivos de Lean, los enteros sin límite de Python y el curso de Lógica matemática avanzada.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-9))

Queda un detalle sutil. El axioma 5 habla de todos los subconjuntos de $\mathbb{N}$. Si se lo debilita a los subconjuntos que se pueden describir con una fórmula de la lógica de primer orden, la **aritmética de Peano** (*Peano arithmetic*) resultante admite **modelos no estándar** (*non-standard models*): estructuras que cumplen todos los axiomas así escritos y tienen, además de $0, 1, 2, \dots$, números «infinitamente grandes». Thoralf Skolem construyó uno en 1933. Eso, y los teoremas de incompletitud de Gödel sobre la aritmética, se estudian en [Lógica matemática avanzada](https://aaramirez.github.io/mate-logica-matematica-avanzada/temario.html).

> **En la práctica.** **Los naturales dentro de una computadora.** En Python, `int` no tiene tope: `2**1000` da un número de 302 cifras exacto, porque el intérprete guarda los enteros grandes como una lista de bloques de bits y la alarga cuando hace falta. En C o en Java, un entero sin signo de 64 bits es otra cosa: llega hasta $2^{64} - 1$ y el sucesor del último vuelve al $0$. Es el ciclo de los impostores, el que rompe el axioma 3, y causa errores reales de **desbordamiento** (*overflow*). En los asistentes de demostración la definición es la de este capítulo, letra por letra: en Lean, `Nat` es un tipo inductivo con dos constructores, `zero` y `succ`, y `Nat.add` está definida por las reglas `a + 0 = a` y `a + succ b = succ (a + b)`. Teoremas como `Nat.add_comm` se demuestran por inducción, y el «Natural Number Game» enseña a escribirlos uno por uno.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula $3 + 2$ y $3 \cdot 2$ desplegando solo las reglas [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y [(1.2)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-producto), escribiendo cada paso. ¿Cuántas veces aplicaste la regla $a + S(b) = S(a + b)$ en cada cuenta?

**Pista.** $2 = S(1)$ y $1 = S(0)$. En el producto aparecen sumas que también hay que desplegar.

**Solución.** $3 + 2 = 3 + S(1) = S(3 + 1) = S(3 + S(0)) = S(S(3 + 0)) = S(S(3)) = 5$: dos veces. $3 \cdot 2 = 3 \cdot S(1) = 3 \cdot 1 + 3 = (3 \cdot 0 + 3) + 3 = (0 + 3) + 3$. La suma $0 + 3$ aplica la regla tres veces y da $3$; la suma $3 + 3$ la aplica otras tres y da $6$. En total, seis veces, como $a \cdot b = 3 \cdot 2$.

**Ejercicio 1.2** ★☆☆. Di cuáles de los axiomas de Peano cumple cada estructura: (a) $\{0, 1, 2\}$ con $S(0) = 1$, $S(1) = 2$, $S(2) = 2$; (b) los naturales con $S(n) = n + 2$; (c) los enteros $\{\dots, -1, 0, 1, \dots\}$ con $S(n) = n + 1$.

**Pista.** Para el axioma 5, pregúntate qué se alcanza desde el $0$ aplicando $S$.

**Solución.** (a) Cumple 1, 2, 3 y 5 (desde el $0$ se alcanzan los tres), y falla el 4: $S(1) = S(2)$ con $1 \ne 2$. (b) Cumple 1 a 4 y falla el 5: el conjunto de los pares contiene al $0$ y es cerrado por $S$, pero no es todo. (c) Cumple 1, 2 y 4; falla el 3, porque $S(-1) = 0$, y falla el 5: los naturales contienen al $0$ y son cerrados por $S$ sin ser todos los enteros.

**Ejercicio 1.3** ★☆☆. Demuestra que $a \cdot 1 = a$ y $1 \cdot a = a$ para todo natural $a$.

**Pista.** La primera sale directo de la definición. Para la segunda, induce sobre $a$.

**Solución.** $a \cdot 1 = a \cdot S(0) = a \cdot 0 + a = 0 + a = a$, por el lema (1). Para $1 \cdot a = a$, inducción sobre $a$: $1 \cdot 0 = 0$, y si $1 \cdot a = a$, entonces $1 \cdot S(a) = 1 \cdot a + 1 = a + 1 = S(a)$.

**Ejercicio 1.4** ★★☆. Demuestra que el producto es asociativo: $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.

**Pista.** Induce sobre $c$. En el paso usarás la distributiva [Proposición 1.10](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-distributiva).

**Solución.** Para $c = 0$ los dos lados valen $0$. Si vale para $c$: $(a \cdot b) \cdot S(c) = (a \cdot b) \cdot c + a \cdot b = a \cdot (b \cdot c) + a \cdot b = a \cdot (b \cdot c + b) = a \cdot (b \cdot S(c))$, usando la definición, la hipótesis inductiva, la distributiva y otra vez la definición.

**Ejercicio 1.5** ★★☆. Demuestra que el producto es conmutativo. Primero prueba los lemas $0 \cdot b = 0$ y $S(a) \cdot b = a \cdot b + b$.

**Pista.** Son los análogos de los lemas de la suma. El segundo se prueba por inducción sobre $b$ y usa la asociativa y la conmutativa de la suma.

**Solución.** $0 \cdot b = 0$: $0 \cdot 0 = 0$ y $0 \cdot S(b) = 0 \cdot b + 0 = 0$. Para $S(a) \cdot b = a \cdot b + b$, inducción sobre $b$: con $b = 0$ los dos lados son $0$. Si vale para $b$, $S(a) \cdot S(b) = S(a) \cdot b + S(a) = (a \cdot b + b) + S(a) = a \cdot b + S(b + a) = a \cdot b + S(a + b) = (a \cdot b + a) + S(b) = a \cdot S(b) + S(b)$, reordenando con la asociativa, la conmutativa y la definición de la suma. Ahora la conmutativa, por inducción sobre $b$: $a \cdot 0 = 0 = 0 \cdot a$, y si $a \cdot b = b \cdot a$, entonces $a \cdot S(b) = a \cdot b + a = b \cdot a + a = S(b) \cdot a$.

**Ejercicio 1.6** ★★☆. Demuestra que si $a \le b$ y $c \le d$, entonces $a + c \le b + d$, y que si $a \cdot c = b \cdot c$ con $c \ne 0$, entonces $a = b$.

**Pista.** Para la segunda, usa que el orden es total y escribe $b = a + e$ (o $a = b + e$) con la cancelación.

**Solución.** Si $a + u = b$ y $c + v = d$, entonces $(a + c) + (u + v) = b + d$, reordenando. Para la segunda, por el orden total podemos suponer $a \le b$, con $a + e = b$. Entonces $a \cdot c + e \cdot c = b \cdot c = a \cdot c = a \cdot c + 0$, y por la cancelación de la suma $e \cdot c = 0$. Como $c \ne 0$, por la [Proposición 1.11](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-cancelacion) $e = 0$ y $a = b$.

**Ejercicio 1.7** ★★★. El teorema de recursión necesita el axioma 3. En el ciclo $\{0, 1\}$ con $S(0) = 1$ y $S(1) = 0$, que cumple los axiomas 1, 2, 4 y 5, intenta definir $f\colon \{0, 1\} \to \mathbb{N}$ por $f(0) = 0$ y $f(S(n)) = f(n) + 1$ («cuántos saltos llevo»). ¿Qué pasa? ¿Existe alguna función que cumpla esas dos ecuaciones?

**Pista.** Calcula $f(1) = f(S(0))$ y después $f(0) = f(S(1))$.

**Solución.** $f(1) = f(S(0)) = f(0) + 1 = 1$, y entonces $f(0) = f(S(1)) = f(1) + 1 = 2$, pero también $f(0) = 0$. Ninguna función cumple las dos ecuaciones: el teorema de recursión falla. En la demostración del teorema, el paso que usa el axioma 3 es justo el que asegura que el $0$ recibe un solo valor; en el ciclo, el $0$ es también un sucesor y recibe un segundo valor. Por eso en un ciclo no se puede definir la suma con las reglas [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) sin contradicciones como esta.

**Ejercicio 1.8** ★★★. Demuestra que $a^{b + c} = a^b \cdot a^c$ y $(a^b)^c = a^{b \cdot c}$, con la potencia definida por $a^0 = 1$ y $a^{S(b)} = a^b \cdot a$.

**Pista.** Las dos por inducción sobre $c$, usando la asociativa y la conmutativa del producto.

**Solución.** Para la primera, con $c = 0$: $a^{b+0} = a^b = a^b \cdot 1 = a^b \cdot a^0$. Si vale para $c$, $a^{b + S(c)} = a^{S(b + c)} = a^{b + c} \cdot a = (a^b \cdot a^c) \cdot a = a^b \cdot (a^c \cdot a) = a^b \cdot a^{S(c)}$. Para la segunda, con $c = 0$ los dos lados valen $1$. Si vale para $c$, $(a^b)^{S(c)} = (a^b)^c \cdot a^b = a^{b \cdot c} \cdot a^b = a^{b \cdot c + b} = a^{b \cdot S(c)}$, por la primera parte.

## Con la IA

### Prompt para la IA: Revisa mi inducción

```
Voy a demostrar por inducción una propiedad de la suma o del producto de naturales usando solo las reglas $a + 0 = a$, $a + S(b) = S(a + b)$, $a \cdot 0 = 0$, $a \cdot S(b) = a \cdot b + a$ y lo que ya haya demostrado. Revisa cada igualdad y dime qué regla, qué lema o qué hipótesis inductiva justifica cada una. Si uso algo que todavía no está demostrado (por ejemplo, la conmutativa antes de probarla), señálalo, pero no me des la corrección hasta que lo intente de nuevo.
```

### Prompt para la IA: Inventa impostores

```
Propónme estructuras con un punto de partida y una flecha «siguiente» (ciclos, ramas, cadenas que se cortan, copias de los naturales con cosas agregadas) y pídeme que diga cuáles de los cinco axiomas de Peano cumple cada una. Después de cada respuesta, dime si acerté y muéstrame el conjunto que rompe la inducción cuando corresponda.
```

## La idea clave

Los naturales no se definen diciendo qué son, sino cómo se portan: un primer número, una función sucesor inyectiva que nunca vuelve al cero y el axioma de inducción, que deja fuera todo lo que no se alcanza desde el cero. Cada axioma descarta un impostor: el ciclo, la cadena con cola, las dos cadenas. El teorema de recursión convierte esos axiomas en definiciones: la suma es sucesor repetido, el producto es suma repetida y la potencia es producto repetido, y el mismo teorema muestra que todos los sistemas de Peano son copias uno del otro. La asociativa, la conmutativa, la distributiva y el orden total no se suponen: se demuestran, una por una, con inducción. Todo lo que se sabe de los naturales sale de cinco axiomas y de definir por recursión.

## Pruébate

### Pruébate

- **¿Qué axioma de Peano falla en un reloj de doce horas, donde después del 11 viene el 0?**
  Respuesta: El 3: el $0$ es sucesor del $11$.
- **¿Cuánto vale $a + 1$ según la definición?**
  Respuesta: $a + S(0) = S(a + 0) = S(a)$: sumar uno es aplicar el sucesor.
- **¿Por qué hacen falta los lemas $0 + b = b$ y $S(a) + b = S(a + b)$ para la conmutativa?**
  Respuesta: Porque la definición solo dice cómo se porta el sumando de la derecha; los lemas dicen cómo se porta el de la izquierda.
- **¿Cuándo vale $a \le b$?**
  Respuesta: Cuando existe un natural $c$ con $a + c = b$; ese $c$ es único y es $b - a$.
- **¿Cuántas veces se aplica el sucesor al calcular $4 \cdot 5$ con las reglas recursivas?**
  Respuesta: $4 \cdot 5 = 20$ veces.
- **¿Qué natural hay entre $6$ y $7$?**
  Respuesta: Ninguno: $a < x$ implica $S(a) \le x$, así que no hay naturales entre un número y su sucesor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la aritmética de Presburger, que tiene solo la suma, y por qué es decidible mientras que la aritmética con suma y producto no lo es?
   Pista: busca «Presburger arithmetic decidable».
2. ¿Qué afirma el teorema de Goodstein y por qué no se puede demostrar en la aritmética de Peano de primer orden?
   Pista: busca «Goodstein's theorem Kirby Paris».
3. ¿Cómo representa CPython un `int` muy grande en memoria, y qué algoritmo usa para multiplicar números de miles de cifras?
   Pista: busca «CPython long integer implementation Karatsuba».
4. ¿Qué son los numerales de Church y cómo definen la suma y el producto sin números, solo con funciones?
   Pista: busca «Church numerals lambda calculus».
5. ¿Qué es el logicismo de Frege y qué es el «principio de Hume» con el que intentó definir los números?
   Pista: busca «Frege's theorem Hume's principle».

## Para saber más

### Para saber más

- [Giuseppe Peano en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Peano/) · su vida, los Arithmetices principia de 1889 y el Formulario, en inglés
- [Richard Dedekind en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Dedekind/) · el autor de Was sind und was sollen die Zahlen?, en inglés
- [Peano axioms](https://en.wikipedia.org/wiki/Peano_axioms) · los axiomas, su historia y los modelos no estándar, en inglés
- [Natural Number Game](https://adam.math.hhu.de/) · un juego en el navegador para demostrar en Lean las propiedades de la suma y el producto, desde los axiomas, en inglés
- [Frege's Theorem and Foundations for Arithmetic](https://plato.stanford.edu/entries/frege-theorem/) · otra manera de fundar los naturales, en la Stanford Encyclopedia of Philosophy, en inglés

---

# El buen orden y el principio de inducción

*Una fila de personas con número de turno siempre tiene un primero, por larga que sea: ese es el buen orden de los naturales. Una fila de fichas de dominó alcanza para tirarlas todas si cae la primera y cada una empuja a la siguiente: eso es la inducción. Parecen ideas distintas y son la misma. Este capítulo las enuncia, las demuestra una desde la otra, las pule en variantes (fuerte, con base desplazada) y las usa para demostrar sumas, una desigualdad de Bernoulli y el binomio de Newton.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/02-induccion.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El principio del buen orden

En una ventanilla reparten turnos numerados. Aunque la fila sea larga, si hay alguien esperando hay un primero: el que tiene el número más chico. No importa cuántas personas lleguen ni en qué orden: nunca ocurre que la fila exista y nadie sea el primero. Con las fracciones entre $0$ y $1$ pasa lo contrario. Si alguien reclama ser el primero con $\tfrac1{100}$, siempre llega $\tfrac1{101}$, que es más chico. El [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html) ya anunció que los naturales tienen la primera propiedad; aquí se demuestra y se usa.

> **Imagínalo así.** Piensa en una escalera que baja hacia un sótano. Si te sueltan en cualquier escalón de una escalera de los naturales, bajas y bajas, pero **no puedes bajar para siempre**: tarde o temprano llegas a un escalón del que no se puede bajar más. En una escalera que bajara por los enteros, o por las fracciones, sí podrías.

**Definición 2.1** (elemento mínimo). Sea $C \subseteq \mathbb{N}$. Un natural $m$ es el **mínimo** (*minimum*, *least element*) de $C$ si $m \in C$ y $m \le c$ para todo $c \in C$.

Ejemplo: $\min\{3, 5, 8, 11\} = 3$. Si existe, el mínimo es único: dos mínimos $m$ y $m'$ cumplen $m \le m'$ y $m' \le m$, y por la antisimetría son iguales. Contraejemplos: $\mathbb{Z}$ no tiene mínimo, el conjunto de los racionales positivos tampoco, y $\{1, \tfrac12, \tfrac13, \dots\}$ no tiene un primero, aunque sus elementos sean todos positivos.

*Diagrama: **Tres conjuntos ordenados y la pregunta «¿quién es el primero?».** Arriba, $\mathbb{N}$ con el subconjunto $\{3, 5, 8, 11\}$ en morado: su mínimo es el $3$. En el medio, $\mathbb{Z}$ con el subconjunto de los enteros no positivos: una flecha hacia la izquierda dice que siempre hay uno más chico, y no hay primero. Abajo, $1, \tfrac12, \tfrac13, \tfrac14, \dots$ entre los racionales positivos: se amontonan contra el $0$, que no pertenece al conjunto, y tras cada $\tfrac1n$ viene un $\tfrac1{n+1}$ más chico.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-1))

**Teorema 2.2** (principio del buen orden). Todo subconjunto no vacío de $\mathbb{N}$ tiene un elemento mínimo. Es el **principio del buen orden** (*well-ordering principle*).

La idea: si un conjunto no tuviera primero, podríamos ir descartando números sin parar, y la inducción mostraría que ningún natural está en el conjunto.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-buen-orden).** Sea $C \subseteq \mathbb{N}$ no vacío y supongamos que no tiene mínimo. Sea

$$
A = \{n \in \mathbb{N} : \text{ningún } k \le n \text{ pertenece a } C\}.
$$

El $0 \in A$: si $0 \in C$, sería el mínimo, porque $0 \le c$ para todo $c$. Supongamos $n \in A$. Un $k \le S(n)$ cumple $k \le n$ o $k = S(n)$: si fuera $n < k$, por la [Proposición 1.14](https://aaramirez.github.io/mate-numeros/01-naturales.html.html#c01-compatible) sería $S(n) \le k$ y, junto con $k \le S(n)$, $k = S(n)$. Entonces los únicos candidatos nuevos son $S(n)$ mismo, y si $S(n)$ estuviera en $C$ sería su mínimo (todo lo menor que él es $\le n$ y está fuera de $C$). Luego $S(n) \notin C$ y $S(n) \in A$. Por el axioma 5, $A = \mathbb{N}$. Pero $C$ no es vacío: si $c \in C$, entonces $c \in A$ y $c \le c$ es un elemento de $C$ menor o igual que $c$, contra la definición de $A$. $\blacksquare$

∎

Este principio es, en la práctica, una herramienta para demostrar: el **método del menor contraejemplo** (*minimal counterexample*). Para probar que algo vale para todo $n$, se supone que falla para alguno; entonces el conjunto de los $n$ donde falla no es vacío, tiene un mínimo $m$, y se busca una contradicción usando que la afirmación **sí** vale para todo lo menor que $m$.

**Ejemplo 2.3** (n < 2ⁿ por el menor contraejemplo). Para todo natural $n$, $n < 2^n$. Si no, sea $m$ el menor natural con $2^m \le m$. No es $0$, porque $2^0 = 1 > 0$. Entonces $m = k + 1$ con $k < m$, así que $k < 2^k$, es decir $k + 1 \le 2^k$. Multiplicando por $2$: $2^m = 2 \cdot 2^k \ge 2k + 2 \ge k + 2 > m$. Esto contradice $2^m \le m$. $\blacksquare$

Una consecuencia que se usa mucho más adelante: no se puede bajar para siempre en los naturales.

**Corolario 2.4** (descenso infinito imposible). No existe una sucesión infinita estrictamente decreciente de naturales $a_0 > a_1 > a_2 > \cdots$ (el **descenso infinito**, *infinite descent*, es imposible).

**Demostración · [Corolario 2.4](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-descenso).** El conjunto $\{a_0, a_1, a_2, \dots\}$ no es vacío, así que tiene un mínimo $a_j$. Pero $a_{j+1} < a_j$ también está en el conjunto: contradicción. $\blacksquare$

∎

Con este corolario se prueba que un proceso de restas sucesivas, como el de [lado y diagonal](https://aaramirez.github.io/mate-numeros/05-irracionales.html) o el algoritmo de Euclides (en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)), termina siempre: si cada paso deja un natural más chico, no puede haber infinitos pasos. Fíjate en qué se usa y qué no: no se supuso nada de la suma ni del producto, solo el orden. Por eso otros conjuntos con un orden así, los **órdenes bien fundados** (*well-founded orders*), también permiten razonar por inducción.

## Deducir la inducción del buen orden (y al revés)

El axioma 5 de Peano ya dio un método de demostración en el capítulo 1. Escrito para propiedades en lugar de conjuntos, es el principio que se usa todos los días.

> **Imagínalo así.** Una fila de fichas de dominó, puestas lo bastante juntas, cae entera si se cumplen dos cosas: **la primera cae** y **cada ficha, al caer, tira a la siguiente**. No hace falta mirar las fichas una por una. Si una de las dos condiciones falla, no hay garantía: sin primera ficha caída nada empieza, y con una ficha demasiado lejos la cadena se corta ahí.

**Teorema 2.5** (principio de inducción). Sea $P(n)$ una propiedad de los naturales. Si $P(0)$ es cierta (**paso base**, *base case*) y, para todo $n$, $P(n) \Rightarrow P(n+1)$ (**paso inductivo**, *inductive step*), entonces $P(n)$ es cierta para todo $n \in \mathbb{N}$.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-induccion).** Sea $A = \{n \in \mathbb{N} : P(n)\}$. El paso base dice $0 \in A$ y el paso inductivo dice que $n \in A$ implica $S(n) \in A$. Por el axioma 5, $A = \mathbb{N}$. $\blacksquare$

∎

En el paso inductivo, «$P(n)$ es cierta» es la **hipótesis inductiva** (*inductive hypothesis*): no se demuestra, se supone para ver que arrastra a $P(n+1)$.

*Diagrama: **La escalera: un primer escalón firme y un paso que siempre sube.** Seis escalones, cada vez más altos, rotulados $P(0)$ a $P(5)$, y uno apagado con puntos suspensivos. El primero, en verde, es el paso base: $P(0)$ es cierta. Las flechas curvas llevan de cada escalón al siguiente y son el paso inductivo: si $P(n)$, entonces $P(n+1)$. Los escalones que se alcanzan desde el primero van en morado.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-2))

**Ejemplo 2.6** (la suma de los primeros n impares). Para todo $n \ge 1$, $1 + 3 + 5 + \dots + (2n-1) = n^2$. *Base:* con $n = 1$, $1 = 1^2$. *Paso:* si $1 + 3 + \dots + (2n-1) = n^2$, sumando $2n + 1$ a los dos lados, $1 + 3 + \dots + (2n-1) + (2n+1) = n^2 + 2n + 1 = (n+1)^2$. $\blacksquare$

Según los historiadores, Francesco Maurolico ya usaba este tipo de argumento para esta fórmula en 1575 (*Arithmeticorum libri duo*), y Blaise Pascal dio la primera formulación explícita del principio en su *Traité du triangle arithmétique* (1665).

Los dos ingredientes son indispensables, y el laboratorio deja romperlos uno por uno. Sin el paso base, el paso inductivo prueba una implicación vacía: la afirmación «$n^2 + n + 1$ es par» pasa de $n$ a $n + 1$ sin problema (la diferencia es $2n + 2$), pero es falsa para todo $n$. Sin el paso inductivo, mirar muchos casos no prueba nada: $n^2 + n + 41$ es primo para $n = 0, 1, \dots, 39$ y falla en $n = 40$, donde vale $41^2$.

> **Laboratorio interactivo: La escalera infinita: mueve el paso base y el paso inductivo y mira hasta dónde llega la demostración**
>
> Hay tres controles. El primero elige en qué escalón es cierta la afirmación (el último valor es «ninguno»). El segundo dice desde qué $n$ vale el paso inductivo, como en las desigualdades que solo funcionan desde cierto punto. El tercero rompe un eslabón. «Empujar el primer escalón» anima cómo la demostración sube. La lectura dice hasta qué $n$ llega y por qué se detiene.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-1

Ahora la otra dirección. El buen orden se demostró con el axioma 5. ¿Se puede ir al revés, es decir, tomar el buen orden como punto de partida y deducir la inducción? Sí, y es lo que hace que sean dos formas de una misma propiedad de $\mathbb{N}$.

**Teorema 2.7** (el buen orden implica la inducción). Supón que en $\mathbb{N}$ solo se sabe que: $\le$ es un orden con $n < S(n)$ para todo $n$; todo $m \ne 0$ es el sucesor de algún $k$; y todo subconjunto no vacío tiene mínimo. Si $A \subseteq \mathbb{N}$ cumple $0 \in A$ y $n \in A \Rightarrow S(n) \in A$, entonces $A = \mathbb{N}$.

La idea es el método del menor contraejemplo: si $A$ no fuera todo, el menor natural que queda fuera sería el sucesor de uno que sí está adentro, y eso lo metería adentro.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-buen-orden-implica-induccion).** Supón $A \ne \mathbb{N}$. El conjunto $C = \mathbb{N} \setminus A$ no es vacío, y tiene un mínimo $m$. No es el $0$, porque $0 \in A$. Entonces $m = S(k)$ para algún $k$, y $k < m$. Como $m$ es el mínimo de $C$, $k \notin C$, es decir, $k \in A$. Pero $A$ es cerrado por sucesor: $m = S(k) \in A$, contra $m \in C$. $\blacksquare$

∎

*Diagrama: **Dos principios y las dos pruebas que los unen.** A la izquierda, el axioma de inducción; a la derecha, el buen orden. La flecha de arriba, de la inducción al buen orden, aplica la inducción al conjunto $A$ de los $n$ tales que ningún $k \le n$ está en $C$: si $C$ no tuviera mínimo, $A$ sería todo $\mathbb{N}$ y $C$ estaría vacío. La flecha de abajo, del buen orden a la inducción, toma el menor natural fuera de un conjunto cerrado por sucesor: es $S(k)$ con $k$ adentro, y eso lo mete adentro.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-3))

Mientras valgan el orden y la propiedad de que todo no nulo es sucesor, tener la inducción es tener el buen orden, y al revés. Por eso en $\mathbb{Z}$ no hay inducción: sí hay un «siguiente» para cada número, pero no hay primer elemento desde donde arrancar. En $\mathbb{Q}$ falla además lo otro: entre dos fracciones siempre hay otra, y no hay un «siguiente». Y por eso el método del menor contraejemplo es la inducción vista desde el otro lado: el menor contraejemplo $m$ es justo el escalón donde se rompe la cadena. El laboratorio lo muestra con afirmaciones falsas.

> **Laboratorio interactivo: El menor contraejemplo: el laboratorio propone una afirmación falsa, busca el menor n donde falla y muestra el eslabón que rompe el paso inductivo**
>
> Elige una afirmación $P(n)$. El laboratorio calcula su valor de verdad para cada $n$: verde si es cierta y naranja si es falsa. El anillo naranja marca el menor contraejemplo $m$ y el verde, el escalón anterior, que sí es cierto: entre los dos está el eslabón que ningún paso inductivo puede arreglar. Mueve el control para revisar menos casos y mira cómo, con pocos, una afirmación falsa puede parecer cierta. Toca un número para ver la cuenta. Al final hay una afirmación cierta, sin contraejemplo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-2

La inducción es un método de demostración entre otros. [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/03-metodos-de-demostracion.html) estudia los métodos en conjunto; aquí interesa lo propio de $\mathbb{N}$.

## Inducción fuerte y con base desplazada

A veces $P(n+1)$ no sale de $P(n)$ sola, sino de un caso anterior que está más atrás: dividir un número, partir una pila, quitar una estampilla. En la **inducción fuerte** (*strong induction*) se supone que la afirmación vale para **todos** los casos anteriores.

**Teorema 2.8** (inducción fuerte). Sea $P(n)$ una propiedad de los naturales. Si para todo $n$ se cumple

$$
\bigl(P(k) \text{ para todo } k < n\bigr) \Rightarrow P(n),\tag{2.1}
$$

entonces $P(n)$ es cierta para todo $n \in \mathbb{N}$.

La hipótesis de [(2.1)](https://aaramirez.github.io/mate-numeros/02-induccion.html#eq:c02-fuerte) para $n = 0$ no supone nada (no hay $k < 0$), así que el caso base va incluido: hay que demostrar $P(0)$ sin ayuda. En la práctica los casos base se escriben aparte, porque a menudo el argumento general no sirve para los primeros números.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-induccion-fuerte).** Supón que $P$ no vale para todo $n$. El conjunto $C = \{n : P(n) \text{ es falsa}\}$ no es vacío y, por el [Teorema 2.2](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-buen-orden), tiene un mínimo $m$. Para todo $k < m$, $k \notin C$: $P(k)$ es cierta. Por [(2.1)](https://aaramirez.github.io/mate-numeros/02-induccion.html#eq:c02-fuerte), $P(m)$ es cierta, contra $m \in C$. $\blacksquare$

∎

La demostración es el método del menor contraejemplo con otro nombre, y por eso la inducción fuerte no es más poderosa: demuestra lo mismo, solo que más cómodamente. La otra variante cambia el punto de partida.

**Teorema 2.9** (inducción con base desplazada). (*induction with shifted base*) Sea $k_0 \in \mathbb{N}$ y $P(n)$ una propiedad. Si $P(k_0)$ es cierta y, para todo $n \ge k_0$, $P(n) \Rightarrow P(n+1)$, entonces $P(n)$ es cierta para todo $n \ge k_0$.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-induccion-base).** Sea $Q(m)$ la propiedad « $P(k_0 + m)$ es cierta». Entonces $Q(0)$ es el paso base y $Q(m) \Rightarrow Q(m+1)$ es el paso inductivo, así que por el [Teorema 2.5](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-induccion), $Q(m)$ vale para todo $m$, es decir, $P(n)$ vale para todo $n \ge k_0$. $\blacksquare$

∎

Ejemplo: $n! > 2^n$ para todo $n \ge 4$. Base: $4! = 24 > 16$. Paso: si $n! > 2^n$ y $n \ge 4$, entonces $(n+1)! = (n+1)\,n! > 2 \cdot 2^n = 2^{n+1}$. La afirmación es falsa para $n = 0, 1, 2, 3$, y por eso la base no puede ser $0$. Contraejemplo de lo que no hay que hacer: demostrar «$n! > 2^n$ para todo $n$» con base $0$ es imposible, porque $P(0)$ ya es falsa.

*Diagrama: **Cuatro formas de arrastrar al siguiente.** Cuatro filas de círculos numerados. Inducción simple: una flecha de cada $n$ al siguiente, desde el $0$. Fuerte: para llegar al $6$ se usan flechas desde todos los anteriores, del $0$ al $5$. Base desplazada: los círculos $0, 1, 2$ están apagados, el $3$ es el paso base y las flechas van de $n$ a $n+1$ desde el $3$. Fuerte con varios casos base, como en las estampillas: $8$, $9$ y $10$ son los casos base y cada $n \ge 11$ recibe una flecha desde $n-3$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-4))

El ejemplo clásico de inducción fuerte con varios casos base son las estampillas.

**Ejemplo 2.10** (estampillas de 3 y de 5). Todo monto $n \ge 8$ se puede formar con estampillas de $3$ y de $5$. *Casos base:* $8 = 3 + 5$, $9 = 3 + 3 + 3$ y $10 = 5 + 5$. *Paso fuerte:* sea $n \ge 11$ y supongamos el resultado para todo monto $k$ con $8 \le k < n$. Como $n - 3 \ge 8$ y $n - 3 < n$, el monto $n - 3$ se puede formar, y agregando una estampilla de $3$ se forma $n$. $\blacksquare$

¿Por qué tres casos base? El paso retrocede de $3$ en $3$, y desde $n = 11$ tiene que caer en $8$, $9$ o $10$. Con solo el $8$ de base, el $9$ quedaría sin cubrir: $9 - 3 = 6$ está fuera de la zona demostrada. Hacen falta tantos casos base como lo que retrocede el paso. Y no se puede empezar antes del $8$: el monto $7$ es imposible.

> **Laboratorio interactivo: Estampillas de 3 y 5: arma cualquier monto desde 8 y mira por qué la inducción fuerte necesita tres casos base**
>
> Elige las dos estampillas y cuántos casos base demuestras a mano. En la cuadrícula, el verde son los casos base, el azul los montos que la demostración alcanza retrocediendo de a una estampilla menor, y el naranja los que se pueden pagar pero la demostración no cubre. Toca un monto para ver cómo se paga y su cadena hasta un caso base. Con una sola base, la demostración deja montos sin cubrir. Prueba también otras parejas: el mayor monto imposible es $ab - a - b$, y siempre hacen falta tantas bases como la estampilla más chica.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-3

Que el mayor monto imposible con estampillas de $a$ y $b$ (primos entre sí) sea $ab - a - b$ lo demostró Sylvester en el siglo XIX; es el *problema de las monedas* (*coin problem*). La inducción fuerte demuestra que desde ese monto todo se puede formar, con $\min(a,b)$ casos base. Otro ejemplo que necesita inducción fuerte es que todo $n \ge 2$ es producto de primos: si $n$ no es primo, $n = ab$ con $1 < a, b < n$, y la hipótesis fuerte factoriza $a$ y $b$ por separado. La **unicidad** de esa factorización está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html).

## Sumas que se demuestran por inducción: Σk, Σk², la geométrica

Una suma con «puntos suspensivos» ($1 + 2 + \dots + n$) es una definición apoyada en la intuición. La inducción permite escribirla con precisión: la suma de $n+1$ términos es la suma de los primeros $n$ más el último. Esa es una definición por recursión, como la del capítulo 1.

**Definición 2.11** (sumatoria). Dada una lista de números $a_1, a_2, \dots$, la **sumatoria** (*summation*) se define por recursión: $\displaystyle\sum_{k=1}^{0} a_k = 0$ y $\displaystyle\sum_{k=1}^{n+1} a_k = \sum_{k=1}^{n} a_k + a_{n+1}$.

Ejemplo: $\sum_{k=1}^{3} k^2 = 1 + 4 + 9 = 14$. Contraejemplo de una confusión común: $\sum k^2 \ne \bigl(\sum k\bigr)^2$, porque $14 \ne 36$. Una aclaración de método: las fórmulas de esta sección tienen fracciones y razones, que se construyen en los capítulos siguientes; aquí se usa la aritmética de siempre de los racionales y los reales, y la inducción solo corre sobre $n \in \mathbb{N}$. Cada fórmula con división tiene una versión en naturales (por ejemplo $2(1 + \dots + n) = n(n+1)$) que no necesita nada más.

**Proposición 2.12** (suma de los primeros n naturales). Para todo $n \ge 0$, $\displaystyle\sum_{k=1}^{n} k = \frac{n(n+1)}{2}$.

La idea: dos escaleras de cuadritos, una al revés de la otra, forman un rectángulo de $n$ por $n+1$.

**Demostración · [Proposición 2.12](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-suma-gauss).** *Base:* $n = 0$, la suma vacía es $0 = \frac{0 \cdot 1}{2}$. *Paso:* si $\sum_{k=1}^n k = \frac{n(n+1)}{2}$, entonces

$$
\sum_{k=1}^{n+1} k = \frac{n(n+1)}{2} + (n+1) = \frac{(n+1)(n+2)}{2}. \qquad \blacksquare
$$

∎

*Diagrama: **Dos escaleras forman un rectángulo.** Un rectángulo de 5 filas por 6 columnas. La escalera morada tiene $1, 2, 3, 4, 5$ cuadritos por fila y suma $15$; la rosa, que encaja con ella girada, tiene $5, 4, 3, 2, 1$ y también suma $15$. Juntas llenan los $30$ cuadritos: $2(1 + \dots + 5) = 5 \cdot 6$. La inducción confirma la fórmula sin dibujar: al pasar de $n$ a $n+1$ se agrega una fila de $n+1$ cuadritos a cada escalera.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-5))

La inducción no inventa fórmulas: solo confirma las que ya se tienen. Las dos escaleras son una forma de ver por qué la de Gauss es cierta, pero no son una inducción. Para adivinar la de $\sum k^2$ se puede ver que la suma crece como un polinomio de grado $3$ (cada término es de grado $2$) y se ajustan sus coeficientes con los primeros casos, o se usa un programa, como en la práctica de abajo.

**Proposición 2.13** (suma de cuadrados). Para todo $n \ge 0$, $\displaystyle\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-suma-cuadrados).** *Base:* $n = 0$: ambos lados son $0$. *Paso:* si vale para $n$, entonces

$$
\sum_{k=1}^{n+1} k^2 = \frac{n(n+1)(2n+1)}{6} + (n+1)^2 = \frac{(n+1)\bigl[n(2n+1) + 6(n+1)\bigr]}{6} = \frac{(n+1)(2n^2 + 7n + 6)}{6}.
$$

Como $2n^2 + 7n + 6 = (n+2)(2n+3)$, queda $\frac{(n+1)(n+2)(2n+3)}{6}$, que es la fórmula con $n+1$. $\blacksquare$

∎

Hay una demostración sin inducción que sirve de intuición: se escriben tres triángulos de números, uno con $k$ repetido $k$ veces y otros dos que son giros del primero, y en cada celda los tres números suman $2n+1$. Como hay $\frac{n(n+1)}{2}$ celdas, $3\sum k^2 = (2n+1)\frac{n(n+1)}{2}$.

*Diagrama: **$\sum k^2$ con tres triángulos de números ($n = 4$).** Tres triángulos: el morado tiene en la fila $k$ el número $k$ repetido $k$ veces; el rosa y el verde son giros del primero. Un cuarto triángulo muestra la suma celda por celda: en las diez celdas aparece $9 = 2n+1$. Como hay $10$ celdas, $3\sum k^2 = 90$ y la suma de $1, 4, 9, 16$ es $30$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-6))

> **Laboratorio interactivo: Suma de cuadrados en bloques: apila cubos y mira por qué Σk² = n(n+1)(2n+1)/6**
>
> Mueve $n$. La vista de capas pone un cuadrado de $1 \times 1$, uno de $2 \times 2$ y así hasta $n \times n$, hechos de cubitos; la capa $n$ va en naranja, para ver qué se agrega en el paso inductivo. La vista de triángulos muestra los tres giros con los que cada celda suma $2n+1$. La lectura compara la suma con la fórmula (sin dividir: $6\sum k^2 = n(n+1)(2n+1)$) y calcula el paso de $n$ a $n+1$ con tus números.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-4

La tercera suma es la **geométrica** (*geometric sum*), la de una razón $r$ que se multiplica en cada término.

**Proposición 2.14** (suma geométrica). Para todo número $r \ne 1$ y todo $n \ge 0$, $\displaystyle\sum_{k=0}^{n} r^k = \frac{r^{n+1} - 1}{r - 1}$. Sin dividir: $(r - 1)\bigl(1 + r + \dots + r^n\bigr) = r^{n+1} - 1$.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-geometrica).** *Base:* $n = 0$: $1 = \frac{r - 1}{r - 1}$. *Paso:* si vale para $n$, entonces

$$
\sum_{k=0}^{n+1} r^k = \frac{r^{n+1} - 1}{r - 1} + r^{n+1} = \frac{r^{n+1} - 1 + r^{n+2} - r^{n+1}}{r - 1} = \frac{r^{n+2} - 1}{r - 1}. \qquad \blacksquare
$$

∎

Con $r = 2$ sale $1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1$, el mayor número que cabe en $n+1$ bits (las bases de numeración están en el [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html)). Con $r = \tfrac12$ la suma $\tfrac12 + \tfrac14 + \dots + \tfrac1{2^n} = 1 - \tfrac1{2^n}$ se ve en un cuadrado: cada término llena la mitad de lo que falta.

*Diagrama: **Cada paso llena la mitad del hueco.** Un cuadrado de área $1$ partido en trozos de $\tfrac12$, $\tfrac14$, $\tfrac18$ y $\tfrac1{16}$ y un último $\tfrac1{16}$ que queda sin llenar. Las sumas sucesivas son $\tfrac12, \tfrac34, \tfrac78, \tfrac{15}{16}$, siempre «uno menos lo que falta». El paso inductivo es $\bigl(1 - \tfrac1{2^n}\bigr) + \tfrac1{2^{n+1}} = 1 - \tfrac1{2^{n+1}}$ porque $\tfrac1{2^n} = \tfrac2{2^{n+1}}$ y se llena la mitad.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-7))

### Práctica (en la terminal): Sumas por inducción con SymPy: calcular la fórmula, comprobar el paso inductivo y ver cuándo falla

Vas a pedirle a SymPy la forma cerrada de $\sum k^2$, a verificar que el paso inductivo es una identidad algebraica y a ver qué pasa con una fórmula equivocada. Usa la carpeta `numeros` del [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html); si no la tienes, créala como allí.

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `induccion.py` dentro de `numeros`. `summation` calcula la suma en forma cerrada y `simplify` reduce una expresión; si el paso inductivo «fórmula($n$) + $(n+1)^2$ − fórmula($n+1$)» se reduce a $0$, es una identidad.

```
"""La suma de cuadrados y su paso inductivo con SymPy.

Uso: python induccion.py
"""
from sympy import Eq, Integer, Symbol, simplify, summation, factor

n, k = Symbol("n", integer=True, positive=True), Symbol("k", integer=True, positive=True)

# 1. SymPy calcula la suma en forma cerrada
S = summation(k**2, (k, 1, n))
print("suma de k^2 =", S)
print("factorizada  =", factor(S))
print("suma de k    =", summation(k, (k, 1, n)))
print("suma de k^3  =", factor(summation(k**3, (k, 1, n))))

# 2. La fórmula de la afirmación P(n) y el paso inductivo: P(n) => P(n+1)
formula = lambda m: m * (m + 1) * (2 * m + 1) / 6
paso = formula(n) + (n + 1) ** 2 - formula(n + 1)
print("fórmula(n) + (n+1)^2 - fórmula(n+1) =", simplify(paso))
print("¿el paso inductivo es una identidad?", simplify(paso) == 0)

# 3. Una fórmula equivocada: el paso inductivo NO se cumple
mala = lambda m: m * (m + 1) * (2 * m + 2) / 6
print("con una fórmula mala, la diferencia queda en", factor(simplify(mala(n) + (n + 1) ** 2 - mala(n + 1))))

# 4. El paso base y unos cuantos casos
print("paso base n = 1:", Eq(formula(Integer(1)), Integer(1)))
print("casos 1..8:", [(m, summation(k**2, (k, 1, m)), formula(Integer(m))) for m in range(1, 9)])
```

2. Córrelo:

```
# Windows
python induccion.py

# macOS y Linux
python3 induccion.py
```

En esta máquina, la salida fue:

```
suma de k^2 = n**3/3 + n**2/2 + n/6
factorizada  = n*(n + 1)*(2*n + 1)/6
suma de k    = n**2/2 + n/2
suma de k^3  = n**2*(n + 1)**2/4
fórmula(n) + (n+1)^2 - fórmula(n+1) = 0
¿el paso inductivo es una identidad? True
con una fórmula mala, la diferencia queda en -(n + 1)/3
paso base n = 1: True
casos 1..8: [(1, 1, 1), (2, 5, 5), (3, 14, 14), (4, 30, 30), (5, 55, 55), (6, 91, 91), (7, 140, 140), (8, 204, 204)]
```

**Qué observar:** el paso inductivo es una identidad entre polinomios, y SymPy la confirma con una sola llamada a `simplify`: eso es el paso de la demostración de la [Proposición 2.13](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-suma-cuadrados). Con la fórmula equivocada (el factor $2n+2$ en lugar de $2n+1$) la diferencia no se anula: queda $-(n+1)/3$, y el paso falla. La suma de cubos sale con una fórmula parecida: $\bigl(n(n+1)/2\bigr)^2$, el cuadrado de la suma de Gauss. Que las ocho filas del final coincidan no demuestra la fórmula, como no lo hacen los casos de $n^2+n+41$; lo que la demuestra es la identidad. SymPy descubre la fórmula; la inducción la valida.

## Desigualdades por inducción: Bernoulli

Con las desigualdades hay una novedad respecto a las igualdades: al pasar de $n$ a $n+1$ no se suma lo mismo a los dos lados, sino que se **multiplica** por un factor. Y multiplicar una desigualdad por un número solo la conserva si ese número es positivo. La desigualdad de Bernoulli es el ejemplo más limpio.

**Teorema 2.15** (desigualdad de Bernoulli). Si $x \ge -1$ es un número real y $n \in \mathbb{N}$, entonces $(1 + x)^n \ge 1 + nx$. Aquí también se usa la aritmética de los reales antes de construirla (capítulos 4 a 9); la inducción corre solo sobre $n$.

La idea: $(1+x)^{n+1} = (1+x)(1+x)^n$. Se usa la hipótesis para acotar el segundo factor y se multiplica por $1 + x \ge 0$; sobra un término $nx^2$ que nunca es negativo.

**Demostración · [Teorema 2.15](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-bernoulli).** *Base:* $n = 0$: $1 \ge 1$. *Paso:* supón $(1+x)^n \ge 1 + nx$. Como $1 + x \ge 0$, multiplicar por $1+x$ conserva la desigualdad:

$$
(1+x)^{n+1} \ge (1+x)(1+nx) = 1 + (n+1)x + nx^2 \ge 1 + (n+1)x,
$$

porque $nx^2 \ge 0$. $\blacksquare$

∎

Ejemplo: con $x = 0{,}01$ y $n = 100$, $(1{,}01)^{100} \ge 2$ (el valor real es cerca de $2{,}7048$): crecer $1\,\%$ cien veces seguidas, compuesto, supera al menos el doble. Con $x = 1$ sale $2^n \ge 1 + n$, que es casi el resultado que se probó por el menor contraejemplo. Para $r > 1$, la desigualdad da $r^n \ge 1 + n(r - 1)$: las potencias de $r$ crecen más allá de cualquier tope (el estudio de esos límites es de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html)).

Contraejemplo: la hipótesis $x \ge -1$ no se puede quitar. Con $x = -4$ y $n = 3$: $(1 + x)^3 = (-3)^3 = -27$, que es **menor** que $1 + 3x = -11$. El paso inductivo falla porque $1 + x = -3 < 0$ y multiplicar por un negativo voltea la desigualdad.

*Diagrama: **Bernoulli para $n = 3$: la curva no baja de su tangente.** La curva morada $y = (1+x)^3$ y la recta rosa $y = 1 + 3x$, con $x$ entre $-1$ y $2$. La recta toca a la curva en $x = 0$ y la curva queda por encima en todo el intervalo: en $x = 1$ vale $8$ frente a $4$, en $x = -\tfrac12$ vale $\tfrac18$ frente a $-\tfrac12$. La zona entre las dos está sombreada.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-8))

> **Laboratorio interactivo: Bernoulli en la gráfica: mueve x > −1 y n y compara (1 + x)ⁿ con 1 + nx lado a lado**
>
> Mueve $x$ y $n$. A la izquierda, las curvas $(1+x)^n$ y $1 + nx$ y el valor actual de $x$ marcado con un punto en cada una. A la derecha, un par de barras por cada $k$ de $0$ a $n$ que compara $(1+x)^k$ con $1 + kx$ en ese $x$. La lectura calcula la brecha y el paso de $n-1$ a $n$ con tus números. La zona $x < -1$ (sombreada) está ahí para que veas cómo la desigualdad se rompe donde deja de valer el paso inductivo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-5

Otro ejemplo de desigualdad con base desplazada, esta vez con base $5$ en lugar de $0$ o $4$:

**Ejemplo 2.16** (2ⁿ > n² para n ≥ 5). *Base:* $2^5 = 32 > 25 = 5^2$. *Paso:* si $2^n > n^2$ con $n \ge 5$, entonces $2^{n+1} > 2n^2$. Para $n \ge 3$ se cumple $n^2 \ge 2n + 1$ (equivale a $(n-1)^2 \ge 2$), luego $2n^2 = n^2 + n^2 \ge n^2 + 2n + 1 = (n+1)^2$. Así $2^{n+1} > (n+1)^2$. $\blacksquare$ La afirmación es falsa para $n = 2, 3, 4$ y por eso la base es $5$: el laboratorio de arriba lo mostró.

## Los números combinatorios y el binomio de Newton, demostrado por inducción

El producto $(a+b)^2 = a^2 + 2ab + b^2$ lo conoces desde siempre. ¿Y $(a+b)^5$? Al multiplicar $(a+b)$ por sí mismo cinco veces, cada término elige $a$ o $b$ en cada factor, y los que tienen $k$ letras $b$ se juntan: el coeficiente dice **de cuántas maneras** se pueden elegir. Eso es lo que cuenta el número combinatorio; la inducción lo demuestra sin contar.

**Definición 2.17** (factorial y número combinatorio). El **factorial** (*factorial*) se define por recursión: $0! = 1$ y $(n+1)! = (n+1) \cdot n!$. Para $0 \le k \le n$, el **número combinatorio** o **coeficiente binomial** (*binomial coefficient*) es

$$
\binom{n}{k} = \frac{n!}{k!\,(n-k)!}.
$$

Se define también $\binom{n}{k} = 0$ si $k < 0$ o $k > n$.

Ejemplo: $\binom{5}{2} = \frac{120}{2 \cdot 6} = 10$. Contraejemplo de una confusión: $\binom{5}{2}$ no es $\frac52$. Siempre $\binom{n}{0} = \binom{n}{n} = 1$. Ya aparece algo curioso: la fórmula divide, pero el resultado siempre es un natural. Eso y la regla que arma el triángulo salen de un solo cálculo.

**Lema 2.18** (regla de Pascal). Para $0 \le k \le n$, $\displaystyle\binom{n+1}{k+1} = \binom{n}{k} + \binom{n}{k+1}$.

**Demostración · [Lema 2.18](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-pascal).** Si $k = n$, el lado derecho es $1 + 0 = 1 = \binom{n+1}{n+1}$. Si $k < n$, con denominador común $(k+1)!\,(n-k)!$:

$$
\frac{n!}{k!\,(n-k)!} + \frac{n!}{(k+1)!\,(n-k-1)!} = \frac{n!\,\bigl[(k+1) + (n-k)\bigr]}{(k+1)!\,(n-k)!} = \frac{(n+1)!}{(k+1)!\,(n-k)!} = \binom{n+1}{k+1}. \qquad \blacksquare
$$

∎

**Corolario 2.19** (los combinatorios son naturales). Cada $\binom{n}{k}$ es un número natural.

**Demostración · [Corolario 2.19](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-combinatorio-natural).** Por inducción sobre $n$. Para $n = 0$, $\binom00 = 1$. Si todos los $\binom{n}{k}$ son naturales, los bordes $\binom{n+1}{0} = \binom{n+1}{n+1} = 1$ lo son, y los del medio son la suma de dos naturales por la [Lema 2.18](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-pascal). $\blacksquare$

∎

Por la regla de Pascal, cada número es la suma de los dos que tiene encima: el **triángulo de Pascal** (*Pascal's triangle*) se arma solo, con unos en los bordes. Se conocía en China y en la India mucho antes de Pascal; él lo estudió con la inducción en su *Traité*, escrito hacia 1654 y publicado en 1665.

*Diagrama: **El triángulo de Pascal, filas 0 a 6.** Cada número es la suma de los dos de arriba: el $6$ de la fila $4$ es $3 + 3$, con dos flechas. A la derecha, la fila $4$ como los coeficientes de $(a+b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$, y la comprobación de que la fila suma $16 = 2^4$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/02-induccion.html#02-diagrama-9))

**Teorema 2.20** (binomio de Newton). Para números $a, b$ y todo $n \in \mathbb{N}$,

$$
(a + b)^n = \sum_{k=0}^{n} \binom{n}{k}\, a^{n-k} b^k.\tag{2.2}
$$

Aquí también se usa la aritmética de los reales antes de construirla; la inducción corre solo sobre $n$. La idea: multiplicar por $(a+b)$ el desarrollo de $(a+b)^n$ reparte cada término en dos, uno que gana una $a$ y otro que gana una $b$. Los dos que caen en el mismo término de $(a+b)^{n+1}$ se suman, y eso es la regla de Pascal.

**Demostración · [Teorema 2.20](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-binomio).** *Base:* $n = 0$: $(a+b)^0 = 1 = \binom00 a^0 b^0$. *Paso:* supón [(2.2)](https://aaramirez.github.io/mate-numeros/02-induccion.html#eq:c02-binomio) para $n$ y multiplica por $(a+b)$:

$$
(a+b)^{n+1} = \sum_{k=0}^{n} \binom{n}{k} a^{n+1-k} b^k + \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^{k+1}.
$$

En la segunda suma cambia el índice, $j = k + 1$: queda $\sum_{j=1}^{n+1} \binom{n}{j-1} a^{n+1-j} b^j$. Con la convención $\binom{n}{-1} = \binom{n}{n+1} = 0$, las dos sumas corren de $0$ a $n+1$ y se juntan. En los bordes $k = 0$ y $k = n+1$ el coeficiente es $1$ en los dos lados, porque $\binom{n}{0} = \binom{n}{n} = 1$ (y $\binom{n+1}{0} = \binom{n+1}{n+1} = 1$); la regla de Pascal solo hace falta para $1 \le k \le n$:

$$
(a+b)^{n+1} = \sum_{k=0}^{n+1} \Bigl[\binom{n}{k} + \binom{n}{k-1}\Bigr] a^{n+1-k} b^k = \sum_{k=0}^{n+1} \binom{n+1}{k}\, a^{n+1-k} b^k,
$$

por la [Lema 2.18](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-pascal). $\blacksquare$

∎

Dos casos particulares que salen al instante: con $a = b = 1$, $\sum_k \binom{n}{k} = 2^n$ (cada fila suma una potencia de $2$) y, para $n \ge 1$, con $a = 1$ y $b = -1$, $\sum_k (-1)^k \binom{n}{k} = 0$. Una consecuencia de la versión con $a = 1$, $b = x$ es otra demostración de Bernoulli para $x \ge 0$: $(1+x)^n = 1 + nx + \binom n2 x^2 + \cdots \ge 1 + nx$.

> **Laboratorio interactivo: El triángulo de Pascal que se arma solo: construye fila por fila y mira cada coeficiente del binomio salir de los dos de arriba**
>
> Agrega filas una por una: cada número nuevo es la suma de los dos de arriba. Toca cualquier número para resaltar a sus dos padres y ver la cuenta. Bajo el triángulo, la lectura da la fila como los coeficientes de $(a+b)^n$ y su suma, $2^n$. El botón de impares pinta los números impares: con más filas aparece un dibujo que se repite en triángulos cada vez más chicos.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/02-induccion.html#02-lab-6

### Práctica (en la terminal): El binomio de Newton y el triángulo de Pascal con SymPy

Vas a desarrollar $(a+b)^6$ con SymPy y a comparar sus coeficientes con la fila 6 del triángulo, a comprobar la regla de Pascal para muchos casos y a ver las sumas de las filas. Usa el mismo entorno de la práctica anterior.

1. Guarda este programa como `binomio.py` dentro de `numeros`.

```
"""El triángulo de Pascal y el binomio de Newton con SymPy.

Uso: python binomio.py
"""
from sympy import Poly, binomial, expand, factorial, symbols

a, b = symbols("a b")

# 1. Los coeficientes de (a + b)^6 son la fila 6 del triángulo de Pascal
desarrollo = expand((a + b) ** 6)
print("(a + b)^6 =", desarrollo)
coef = Poly(desarrollo, a, b).coeffs()
print("coeficientes:", coef, " binomial(6, k):", [binomial(6, j) for j in range(7)])

# 2. La regla de Pascal, comprobada para n hasta 12
ok = all(binomial(m + 1, j + 1) == binomial(m, j) + binomial(m, j + 1) for m in range(13) for j in range(m + 1))
print("regla de Pascal hasta n = 12:", ok)

# 3. La definición con factoriales da siempre un entero
print("C(10, 4) = 10!/(4! 6!) =", factorial(10) / (factorial(4) * factorial(6)), "=", binomial(10, 4))

# 4. Cada fila suma 2^n, y la suma alternada es 0
print("sumas de fila:", [sum(binomial(m, j) for j in range(m + 1)) for m in range(8)])
print("alternadas   :", [sum((-1) ** j * binomial(m, j) for j in range(m + 1)) for m in range(8)])

# 5. Las filas con todos los números impares
impares = [m for m in range(1, 64) if all(binomial(m, j) % 2 == 1 for j in range(m + 1))]
print("filas de números impares hasta 63:", impares)
```

2. Córrelo:

```
# Windows
python binomio.py

# macOS y Linux
python3 binomio.py
```

En esta máquina, la salida fue:

```
(a + b)^6 = a**6 + 6*a**5*b + 15*a**4*b**2 + 20*a**3*b**3 + 15*a**2*b**4 + 6*a*b**5 + b**6
coeficientes: [1, 6, 15, 20, 15, 6, 1]  binomial(6, k): [1, 6, 15, 20, 15, 6, 1]
regla de Pascal hasta n = 12: True
C(10, 4) = 10!/(4! 6!) = 210 = 210
sumas de fila: [1, 2, 4, 8, 16, 32, 64, 128]
alternadas   : [1, 0, 0, 0, 0, 0, 0, 0]
filas de números impares hasta 63: [1, 3, 7, 15, 31, 63]
```

**Qué observar:** los coeficientes de $(a+b)^6$ son exactamente la fila 6 del triángulo, y la regla de Pascal se cumple en los 91 casos revisados, aunque revisar 91 casos no es una demostración: la demostración es el paso inductivo de arriba. La suma de la fila $n$ es $2^n$ y la suma con signos alternados es $0$ desde $n = 1$ (el primer valor, $1$, es el de $n = 0$). Las filas formadas solo por impares, hasta la 63, son $1, 3, 7, 15, 31, 63$: todas de la forma $2^m - 1$.

## El conteo y las demostraciones combinatorias están en Matemáticas discretas

Hasta aquí $\binom{n}{k}$ fue una fórmula con factoriales que se demostró por inducción. Su significado más natural es otro: es el número de subconjuntos de $k$ elementos de un conjunto de $n$. Con esa lectura, la regla de Pascal es un argumento de conteo (un subconjunto de $k+1$ elementos de $\{1, \dots, n+1\}$ contiene o no al último) y el binomio de Newton, otra demostración «contando de dos maneras». Contar, las permutaciones, las combinaciones, las estrellas y barras y las demostraciones combinatorias son de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/02-conteo.html), que se apoya en este capítulo. Allí también está lo que aquí solo se menciona: la [inducción estructural y la recursión](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html), que llevan la idea de los naturales a listas y árboles, y los errores clásicos (por ejemplo, la «demostración» de que todos los caballos son del mismo color).

> **En la práctica.** **La inducción dentro de un programa.** Un bucle `while` que suma los primeros $n$ números mantiene un **invariante de bucle** (*loop invariant*): una afirmación que es cierta antes de entrar, y que cada vuelta conserva. Es un paso base y un paso inductivo: «al entrar, la suma es $0$» y «si la suma era $1 + \dots + i$ antes de la vuelta, es $1 + \dots + (i+1)$ después». Para saber que el bucle **termina** se usa el buen orden: se busca una cantidad natural que baje en cada vuelta (el *variante*), y por el corolario del descenso no puede bajar para siempre. Así se razona la corrección del algoritmo de Euclides, de la búsqueda binaria y de toda recursión que se llama con argumentos más chicos. Los asistentes de demostración hacen lo mismo con rigor: en Lean, una definición recursiva sobre `Nat` solo es aceptada si sus llamadas bajan según un orden bien fundado, y la táctica `induction` corre el esquema de este capítulo. En Python, una función recursiva sobre $n$ sin caso base nunca termina: es un escalón sin primer escalón.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Demuestra por inducción que $1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1$ para todo $n \in \mathbb{N}$. ¿Qué caso de la [Proposición 2.14](https://aaramirez.github.io/mate-numeros/02-induccion.html#c02-geometrica) es este?

**Pista.** En el paso, suma $2^{n+1}$ a los dos lados y recuerda que $2^{n+1} + 2^{n+1} = 2^{n+2}$.

**Solución.** Base: $n = 0$, $1 = 2^1 - 1$. Paso: $(2^{n+1} - 1) + 2^{n+1} = 2 \cdot 2^{n+1} - 1 = 2^{n+2} - 1$. Es el caso $r = 2$.

**Ejercicio 2.2** ★☆☆. Di cuál es el mínimo, si existe, de cada conjunto: (a) $\{n \in \mathbb{N} : n^2 > 50\}$; (b) $\{n \in \mathbb{N} : n \text{ es primo y } n > 20\}$; (c) $\{\tfrac1n : n \in \mathbb{N},\ n \ge 1\}$; (d) $\{n \in \mathbb{Z} : n^2 < 50\}$.

**Pista.** Para los dos primeros, el buen orden asegura que existe; busca el primero que cumple. Los otros dos no están en $\mathbb{N}$: ahí el buen orden no garantiza nada.

**Solución.** (a) $8$, porque $7^2 = 49 \le 50 < 64 = 8^2$. (b) $23$ ($21 = 3 \cdot 7$ y $22$ es par). (c) No tiene mínimo: tras $\tfrac1n$ viene $\tfrac1{n+1}$, más chico. (d) Es $\{-7, \dots, 7\}$: es finito y su mínimo es $-7$. Lo salva ser finito: $\mathbb{Z}$ entero no está bien ordenado, y $\{n \in \mathbb{Z} : n < 0\}$ no tiene mínimo.

**Ejercicio 2.3** ★☆☆. Encuentra el error: «Demostración» de que $n^2 + n + 1$ es par para todo $n$. Supón que $n^2 + n + 1$ es par. Entonces $(n+1)^2 + (n+1) + 1 = (n^2 + n + 1) + 2(n+1)$ es par más par, así que es par. Por inducción, vale siempre.

**Pista.** Una inducción tiene dos partes. ¿Cuál de las dos se omitió? Prueba con $n = 0$.

**Solución.** Falta el paso base. El paso inductivo es correcto, pero $n = 0$ da $0 + 0 + 1 = 1$, que es impar. Como nunca se tiene un primer escalón cierto, la implicación $P(n) \Rightarrow P(n+1)$ no prueba nada. De hecho $n^2 + n = n(n+1)$ es siempre par y $n^2 + n + 1$ es siempre impar.

**Ejercicio 2.4** ★★☆. Demuestra por inducción que $\displaystyle\sum_{k=1}^{n} k^3 = \Bigl(\frac{n(n+1)}{2}\Bigr)^2$.

**Pista.** En el paso, la hipótesis da el cuadrado de la suma de Gauss. Suma $(n+1)^3$ y saca $(n+1)^2$ como factor común.

**Solución.** Base: $0 = 0$. Paso: $\bigl(\tfrac{n(n+1)}{2}\bigr)^2 + (n+1)^3 = (n+1)^2\bigl[\tfrac{n^2}{4} + (n+1)\bigr] = (n+1)^2 \cdot \tfrac{n^2 + 4n + 4}{4} = (n+1)^2 \tfrac{(n+2)^2}{4} = \bigl(\tfrac{(n+1)(n+2)}{2}\bigr)^2$.

**Ejercicio 2.5** ★★☆. Con estampillas de $4$ y de $7$, ¿cuál es el mayor monto que **no** se puede formar? Escribe una demostración por inducción fuerte de que todo monto mayor se puede formar, diciendo cuántos casos base necesitas.

**Pista.** El mayor monto imposible es $ab - a - b$. El paso retrocede de a $4$, así que necesitas $4$ casos base consecutivos justo después del monto imposible.

**Solución.** El mayor imposible es $4 \cdot 7 - 4 - 7 = 17$. Casos base: $18 = 4 + 7 + 7$, $19 = 4 + 4 + 4 + 7$, $20 = 4 \cdot 5$, $21 = 7 \cdot 3$. Paso: si $n \ge 22$ y todo monto $k$ con $18 \le k < n$ se puede formar, entonces $n - 4 \ge 18$ y se puede formar; agrega una estampilla de $4$. Hacen falta $4$ casos base porque el paso retrocede de $4$ en $4$ y hay $4$ clases de resto.

**Ejercicio 2.6** ★★☆. Demuestra que $n! > 2^n$ para todo $n \ge 4$ y que $3^n > n^3$ para todo $n \ge 4$.

**Pista.** Para la segunda, necesitas $3n^3 \ge (n+1)^3$ cuando $n \ge 3$, que equivale a $\bigl(1 + \tfrac1n\bigr)^3 \le 3$.

**Solución.** La primera está en el texto. Para la segunda: base $3^4 = 81 > 64 = 4^3$. Paso: $3^{n+1} = 3 \cdot 3^n > 3n^3$, y $3n^3 \ge (n+1)^3$ porque $\bigl(1 + \tfrac1n\bigr)^3 \le \bigl(\tfrac54\bigr)^3 = \tfrac{125}{64} < 3$ para $n \ge 4$.

**Ejercicio 2.7** ★★★. Sea $a_0 = 1$, $a_1 = 3$ y $a_{n+2} = 3a_{n+1} - 2a_n$. Demuestra que $a_n = 2^{n+1} - 1$ para todo $n$. ¿Por qué hacen falta dos casos base y una hipótesis que mire dos pasos atrás?

**Pista.** El paso usa $a_{n+1}$ y $a_n$ a la vez: es inducción fuerte con $P(n)$ y $P(n+1)$ como hipótesis.

**Solución.** Casos base: $a_0 = 1 = 2^1 - 1$ y $a_1 = 3 = 2^2 - 1$. Paso: si vale para $n$ y $n+1$, $a_{n+2} = 3(2^{n+2} - 1) - 2(2^{n+1} - 1) = 3 \cdot 2^{n+2} - 2^{n+2} - 3 + 2 = 2 \cdot 2^{n+2} - 1 = 2^{n+3} - 1$. Hacen falta dos casos base porque el paso mira dos atrás: para obtener $a_2$ se necesitan $a_0$ y $a_1$, y ninguno sale del paso.

**Ejercicio 2.8** ★★★. Demuestra la desigualdad de Weierstrass: si $x_1, \dots, x_n \ge -1$ son todos del mismo signo (todos $\ge 0$ o todos $\le 0$), entonces $(1+x_1)(1+x_2)\cdots(1+x_n) \ge 1 + x_1 + \dots + x_n$. ¿Qué caso es la de Bernoulli?

**Pista.** En el paso, multiplica la hipótesis por $1 + x_{n+1} \ge 0$ y usa que $(x_1 + \dots + x_n)\,x_{n+1} \ge 0$ porque todos tienen el mismo signo.

**Solución.** Base: $n = 1$ es una igualdad. Paso: llama $s = x_1 + \dots + x_n$. Por la hipótesis y por $1 + x_{n+1} \ge 0$, $\prod_{i \le n+1}(1+x_i) \ge (1+s)(1+x_{n+1}) = 1 + s + x_{n+1} + s\,x_{n+1} \ge 1 + s + x_{n+1}$, porque $s$ y $x_{n+1}$ tienen el mismo signo (o $s = 0$) y $s\,x_{n+1} \ge 0$. Con todos los $x_i = x$ se obtiene Bernoulli para $x \ge -1$.

## Con la IA

### Prompt para la IA: Revisa mi inducción

```
Voy a demostrar por inducción una fórmula sobre una suma o una desigualdad con $n$. Escribiré el enunciado $P(n)$, mi paso base, mi hipótesis inductiva y mi paso inductivo. Revísalo así: dime si cada paso base está bien calculado, si el paso inductivo usa realmente la hipótesis (y dónde), y si hay algún lugar donde multiplico una desigualdad por algo que podría ser negativo. No me des la demostración completa: señálame el paso dudoso y espera mi segundo intento.
```

### Prompt para la IA: Inventa una falsa

```
Dame cinco afirmaciones sobre los naturales de la forma «para todo $n$, ...» que parezcan ciertas: tres que sean ciertas y dos que sean falsas, mezcladas. Para cada una, yo digo si creo que es cierta. Después dime si acerté y, en las falsas, cuál es el menor contraejemplo y qué eslabón del paso inductivo se rompe ahí. En las ciertas, dime qué tipo de inducción pide (simple, fuerte o con base desplazada).
```

## La idea clave

El principio del buen orden dice que todo conjunto no vacío de naturales tiene un primero, y es lo mismo que el axioma de inducción visto de otro lado: un conjunto cerrado por sucesor que contiene al $0$ lo llena todo, y el menor número que queda fuera no puede existir. De ahí salen el método del menor contraejemplo, la inducción fuerte (que supone todos los casos anteriores), la base desplazada (que arranca en un $k_0$) y la certeza de que un proceso que baja en los naturales termina. Con ellas se demuestran las sumas $\sum k$, $\sum k^2$ y la geométrica, la desigualdad de Bernoulli, que depende de multiplicar por un factor no negativo, y el binomio de Newton, cuyo paso inductivo es la regla de Pascal. Si el primero cumple y cada uno arrastra al siguiente, cumplen todos: el buen orden lo garantiza.

## Pruébate

### Pruébate

- **¿Cuál es el mínimo del conjunto $\{n \in \mathbb{N} : n^2 \ge 30\}$?**
  Respuesta: El $6$, porque $5^2 = 25 < 30 \le 36 = 6^2$.
- **¿Por qué el conjunto $\{x \in \mathbb{Q} : x > 0\}$ no contradice el principio del buen orden?**
  Respuesta: Porque el principio habla de subconjuntos de $\mathbb{N}$, y ese no lo es; no tiene mínimo, ya que tras $x$ viene $x/2$.
- **¿Qué falla en una inducción sin paso base?**
  Respuesta: Que el paso inductivo prueba solo una implicación: si ningún escalón es cierto, ninguno queda demostrado, aunque todos los eslabones funcionen.
- **¿Cuántos casos base necesita la inducción fuerte para estampillas de $5$ y de $7$ a partir del mayor monto imposible?**
  Respuesta: Cinco: el mayor imposible es $5 \cdot 7 - 5 - 7 = 23$ y los casos base son $24, \dots, 28$.
- **¿Cuándo vale $(1 + x)^n \ge 1 + nx$ y qué falla si $x < -1$?**
  Respuesta: Para todo $n$ si $x \ge -1$; con $x < -1$ el factor $1 + x$ es negativo y multiplicar voltea la desigualdad (por ejemplo, $x = -4$, $n = 3$).
- **¿Qué regla hace que el triángulo de Pascal se arme solo y de dónde sale?**
  Respuesta: $\binom{n+1}{k+1} = \binom nk + \binom n{k+1}$, se demuestra con factoriales y es el paso del binomio de Newton.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la inducción transfinita y cómo extiende el buen orden más allá de los naturales, a los ordinales?
   Pista: busca «transfinite induction ordinal numbers».
2. ¿Qué es la lógica de Hoare y cómo se escriben las tripletas {P} programa {Q} para demostrar que un programa es correcto?
   Pista: busca «Hoare logic triple».
3. ¿Qué dice el binomio de Newton para exponentes que no son naturales y por qué da una serie infinita?
   Pista: busca «generalized binomial theorem series».
4. ¿Qué es la inducción estructural y cómo demuestra propiedades de listas y árboles, donde no hay un número $n$ que recorrer?
   Pista: busca «structural induction lists trees».
5. ¿Por qué se llama «inducción» a un método deductivo, y en qué se distingue de la inducción de las ciencias empíricas?
   Pista: busca «mathematical induction vs inductive reasoning».

## Para saber más

### Para saber más

- [Mathematical induction](https://en.wikipedia.org/wiki/Mathematical_induction) · variantes, historia (al-Karaji, Maurolico, Pascal) y ejemplos, en inglés
- [Well-ordering principle](https://en.wikipedia.org/wiki/Well-ordering_principle) · el buen orden y su equivalencia con la inducción, en inglés
- [Bernoulli's inequality](https://en.wikipedia.org/wiki/Bernoulli%27s_inequality) · la desigualdad, sus variantes y su historia, en inglés
- [Binomial theorem](https://en.wikipedia.org/wiki/Binomial_theorem) · el teorema, el caso de exponentes generales y la historia del desarrollo, en inglés
- [Pascal's triangle](https://en.wikipedia.org/wiki/Pascal%27s_triangle) · el triángulo en distintas culturas y sus propiedades, en inglés
- [Coin problem](https://en.wikipedia.org/wiki/Coin_problem) · el problema de las estampillas y la fórmula ab - a - b de Sylvester, en inglés
- [Blaise Pascal en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Pascal/) · su vida y el Traité du triangle arithmétique, en inglés
- [Sumas en SymPy](https://docs.sympy.org/latest/modules/concrete.html) · la documentación de summation y de las sumas simbólicas, en inglés

---

# Los números enteros: restar siempre

*Un termómetro marca 3 grados y la temperatura baja 5. Con los números para contar, la cuenta 3 − 5 no tiene respuesta: ningún natural sumado a 5 da 3. Este capítulo fabrica la respuesta sin inventar nada nuevo: un entero es un par de naturales, «lo que tengo» y «lo que debo», y dos pares son el mismo entero cuando dejan el mismo saldo. Con esa idea se demuestran la suma, el producto, el orden y por qué menos por menos es más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/03-enteros.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Por qué 3 − 5 no existe en los naturales

En un edificio con sótanos, el ascensor está en el piso 3 y baja 5 pisos. Cualquiera sabe dónde termina: en el segundo sótano. Pero si los únicos números disponibles son los naturales del [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html), $\mathbb{N}=\{0,1,2,\dots\}$, el ascensor no tiene adónde llegar: el tablero se acaba en la planta baja.

Restar es responder una pregunta sobre la suma. «¿Cuánto es $7-4$?» quiere decir «¿qué número hay que sumarle a 4 para llegar a 7?». Es decir, $7-4$ es la solución de la ecuación $4+x=7$. En $\mathbb{N}$ la suma siempre se puede hacer; la pregunta inversa no siempre tiene respuesta, y la frontera la marca el orden del capítulo 1, donde $b\le a$ quiere decir que existe un $c\in\mathbb{N}$ con $b+c=a$.

**Proposición 3.1** (la resta en los naturales). Sean $a,b\in\mathbb{N}$. La ecuación $b+x=a$ tiene una solución $x\in\mathbb{N}$ si y solo si $b\le a$, y en ese caso la solución es única. Se llama la **diferencia** (*difference*) y se escribe $a-b$.

La idea: que exista la solución es, literalmente, la definición de $b\le a$; que sea única es la ley de cancelación de la suma.

**Demostración · [Proposición 3.1](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-diferencia-n).** Por la definición del orden de $\mathbb{N}$, existe un $c$ con $b+c=a$ si y solo si $b\le a$: eso es la existencia. Si $x$ e $y$ son dos soluciones, $b+x=a=b+y$, y la cancelación de la suma, que se demuestra por inducción en el capítulo 1, da $x=y$. $\blacksquare$

∎

Así, $3-5$ no es una cuenta difícil: no existe, porque $5\le3$ es falso. No hay ningún natural que, sumado a 5, dé 3.

*Diagrama: **La recta de los naturales se acaba a la izquierda.** Once puntos, del 0 al 10, separados por saltos de una unidad. Arriba, la resta $7-4$: una flecha sale del 7, da cuatro saltos hacia la izquierda y aterriza en el 3. Abajo, la resta $3-5$: la flecha sale del 3, da tres saltos hasta el 0 y los dos saltos que faltan caen al vacío, a la izquierda del 0, donde no hay ningún natural.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-1))

Durante mucho tiempo la respuesta fue esa: no se puede. En China, los *Nueve capítulos sobre el arte matemático*, de la época de la dinastía Han, ya usaban varillas de contar rojas para las cantidades positivas y negras para las negativas, y Liu Hui, en el siglo III, dio reglas para sumarlas y restarlas. En la India, Brahmagupta escribió en 628 el *Brahmasphutasiddhanta*, con reglas para operar con «fortunas» y «deudas»: el producto de dos deudas es una fortuna. En Europa, en cambio, hubo matemáticos que siguieron llamando «falsas» o «absurdas» a las soluciones negativas hasta bien entrado el siglo XVII. Todos sabían calcular con deudas; lo que faltaba era decir **qué es** un número negativo.

La pista está en la palabra «deuda». Para saber cuánto dinero tiene alguien no hace falta un número nuevo: basta anotar dos naturales, lo que tiene y lo que debe.

> **Imagínalo así.** Piensa en una libreta de cuentas con dos columnas, «tengo» y «debo». Quien tiene 3 y debe 5 está igual que quien tiene 0 y debe 2, o que quien tiene 10 y debe 12: a todos les faltan 2 para quedar en cero. La libreta no necesita números negativos; necesita una regla que diga cuándo dos libretas dejan **el mismo saldo**. Esa regla es la definición de los enteros.

Si la resta existiera, el par $(3,5)$ «sería» el número $3-5$, y dos pares $(a,b)$ y $(c,d)$ serían el mismo número cuando $a-b=c-d$. Pero esa condición usa la resta, que es justo lo que no tenemos. El truco es pasar los términos de lado: $a-b=c-d$ se puede escribir $a+d=b+c$, y esa igualdad solo usa la suma de los naturales, que sí existe siempre.

> **Laboratorio interactivo: Restar siempre: mira la recta crecer hacia la izquierda**
>
> Elige $a$ y $b$ con los deslizadores. La flecha sale de $a$ y da $b$ saltos hacia la izquierda. Con «clases agregadas» en 0 trabajas solo en $\mathbb{N}$: si $b>a$, la flecha se cae del borde y la lectura dice cuántos saltos quedan sin lugar. Sube «clases agregadas» para añadir a la recta los enteros $-1,-2,\dots$, cada uno con su par canónico $(0,n)$, y mira en qué momento la resta $a-b$ encuentra dónde aterrizar.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/03-enteros.html#03-lab-2

## Los enteros como clases de pares (a, b) que representan a − b

Con la regla de la libreta se define una relación sobre los pares de naturales. Las relaciones de equivalencia, las clases y el conjunto cociente son del [capítulo 6 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html); aquí se usan sin volver a explicarlos.

**Definición 3.2** (mismo saldo). Sobre $\mathbb{N}\times\mathbb{N}$ se define la relación

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad a+d=b+c.\tag{3.1}
$$

Ejemplo: $(3,5)\sim(0,2)$, porque $3+2=5+0$, y $(3,5)\sim(10,12)$, porque $3+12=5+10$. Contraejemplo: $(3,5)\not\sim(5,3)$, porque $3+3\ne5+5$: tener 3 y deber 5 no es lo mismo que tener 5 y deber 3.

**Proposición 3.3** (mismo saldo es una equivalencia). La relación $\sim$ de [(3.1)](https://aaramirez.github.io/mate-numeros/03-enteros.html#eq:c03-relacion) es reflexiva, simétrica y transitiva.

La idea: las dos primeras son la conmutatividad de la suma; para la transitiva se suman las dos igualdades y se cancela lo que sobra.

**Demostración · [Proposición 3.3](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-equivalencia).** Reflexiva: $a+b=b+a$, así que $(a,b)\sim(a,b)$. Simétrica: si $a+d=b+c$, entonces $c+b=d+a$, que es $(c,d)\sim(a,b)$. Transitiva: si $(a,b)\sim(c,d)$ y $(c,d)\sim(e,f)$, tenemos $a+d=b+c$ y $c+f=d+e$. Sumando las dos igualdades,

$$
a+d+c+f=b+c+d+e,
$$

y cancelando $c+d$ en los dos lados queda $a+f=b+e$, es decir, $(a,b)\sim(e,f)$. $\blacksquare$

∎

**Definición 3.4** (los números enteros). Un **número entero** (*integer*) es una clase de equivalencia de $\sim$. El conjunto de los enteros es el cociente

$$
\mathbb{Z}=(\mathbb{N}\times\mathbb{N})/{\sim}.
$$

La clase del par $(a,b)$ se escribe $[a,b]$, en lugar de $[(a,b)]$, y se piensa como «$a-b$».

La letra $\mathbb{Z}$ viene del alemán *Zahlen*, «números». Ejemplo: $[3,5]=[0,2]=[10,12]$ es un solo entero, escrito de tres maneras; la idea es que sea el $-2$. Contraejemplo: $[3,5]$ y $[5,3]$ son enteros distintos, por el contraejemplo anterior.

Dibujados en una cuadrícula, los pares $(a,b)$ con el mismo saldo forman una diagonal: si se suma 1 a las dos columnas de la libreta, el saldo no cambia, y el punto se mueve en diagonal. Cada entero es una de esas diagonales.

*Diagrama: **Cada entero es una diagonal de la cuadrícula.** Los puntos $(a,b)$ con $a$ y $b$ de 0 a 7, con $a$ en el eje horizontal y $b$ en el vertical. Siete diagonales están coloreadas, una por clase: la de los pares con $a+0=b+0$, que pasa por el origen, es el 0; las de abajo a la derecha son los positivos 1, 2 y 3, y las de arriba a la izquierda, los negativos $-1$, $-2$ y $-3$. Cada diagonal empieza en un punto de un eje, su representante canónico, marcado con un círculo: $(n,0)$ en el eje horizontal o $(0,n)$ en el vertical. Debajo, la recta de los enteros con cada número del color de su diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-2))

La figura sugiere que cada diagonal toca los ejes en un solo punto. Ese punto es el **representante canónico** (*canonical representative*) de la clase, el más cómodo, y conviene demostrarlo.

**Proposición 3.5** (forma canónica). Cada entero tiene exactamente un representante de la forma $(n,0)$ o $(0,n)$ con $n\in\mathbb{N}$, salvo el $[0,0]$, cuyo representante $(0,0)$ es de las dos formas. Si $b\le a$, ese representante es $(a-b,0)$; si $a<b$, es $(0,b-a)$.

La idea: de las dos columnas de la libreta se resta la más pequeña, y la que es más pequeña la decide el orden total de $\mathbb{N}$.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica).** Sea $(a,b)$ un par. Por ser total el orden de $\mathbb{N}$ (capítulo 1), o bien $b\le a$, o bien $a<b$. Si $b\le a$, la [Proposición 3.1](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-diferencia-n) da $n=a-b$ con $b+n=a$, y entonces $(a,b)\sim(n,0)$ porque $a+0=b+n$. Si $a<b$, hay un $n\ge1$ con $a+n=b$, y $(a,b)\sim(0,n)$ porque $a+n=b+0$.

Unicidad: si $(m,0)\sim(n,0)$, entonces $m+0=0+n$, así que $m=n$; lo mismo para $(0,m)\sim(0,n)$. Y si $(m,0)\sim(0,n)$, entonces $m+n=0$, lo que en $\mathbb{N}$ solo pasa con $m=n=0$. $\blacksquare$

∎

Desde ahora se usan los nombres de siempre: para $n\in\mathbb{N}$, el entero $[n,0]$ se escribe $n$, y el entero $[0,n]$ se escribe $-n$. Por la [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica), la lista

$$
\dots,\ -3,\ -2,\ -1,\ 0,\ 1,\ 2,\ 3,\ \dots
$$

nombra a cada entero exactamente una vez. Que esta lista quepa en una sola sucesión, es decir, que $|\mathbb{Z}|=|\mathbb{N}|$, se demuestra en el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html).

> **Laboratorio interactivo: Pares que son el mismo entero: la diagonal de una clase**
>
> Mueve $a$ y $b$ con los deslizadores o toca un punto de la cuadrícula. El laboratorio enciende el par $(a,b)$ y toda su clase, que es una diagonal; marca con un círculo el representante canónico y, en la recta de abajo, el entero que representa. La lectura dice cuántos pares de la ventana están en la misma clase. Reto: encuentra tres pares distintos que representen $-4$ y uno que represente $0$ sin usar el $(0,0)$.
>
> Toca un punto de la cuadrícula o mueve los deslizadores. La diagonal es la clase: todos los pares con el mismo saldo a − b.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/03-enteros.html#03-lab-1

## La suma y el producto bien definidos

¿Cómo se suman dos enteros si cada uno es una diagonal entera de pares? Se elige un par de cada clase, se opera con los pares y se toma la clase del resultado. La fórmula sale de pensar qué **debería** pasar si las restas existieran:

$$
\begin{aligned}
(a-b)+(c-d)&=(a+c)-(b+d),\\
(a-b)\cdot(c-d)&=(ac+bd)-(ad+bc).
\end{aligned}
$$

Esas cuentas no son una demostración (usan restas que todavía no existen), pero dicen qué definir. Los dos lados derechos solo usan sumas y productos de naturales.

**Definición 3.6** (suma y producto de enteros). Para $[a,b],[c,d]\in\mathbb{Z}$,

$$
\begin{aligned}
[a,b]+[c,d]&=[a+c,\ b+d],\\
[a,b]\cdot[c,d]&=[ac+bd,\ ad+bc].
\end{aligned}\tag{3.2}
$$

Hay un problema. La definición está escrita con representantes: dice qué hacer con $(a,b)$ y $(c,d)$, no con las clases. Si alguien elige otros representantes de las mismas clases, ¿obtiene la misma clase como resultado? Si no fuera así, la «suma» dependería de cómo se escribió cada número y no sería una operación entre enteros. Es el problema de las funciones **bien definidas** (*well defined*) sobre un cociente, que el capítulo 6 de Lógica y conjuntos resuelve en general con el paso al cociente.

**Teorema 3.7** (la suma y el producto están bien definidos). Si $(a,b)\sim(a',b')$ y $(c,d)\sim(c',d')$, entonces

$$
(a+c,\ b+d)\sim(a'+c',\ b'+d')\qquad\text{y}\qquad(ac+bd,\ ad+bc)\sim(a'c'+b'd',\ a'd'+b'c').
$$

La idea: para la suma basta reordenar; para el producto se cambia un representante a la vez y se saca factor común.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-bien-definidas).** Las hipótesis son $a+b'=b+a'$ y $c+d'=d+c'$.

*Suma.* Usando las propiedades asociativa y conmutativa de $\mathbb{N}$,

$$
(a+c)+(b'+d')=(a+b')+(c+d')=(b+a')+(d+c')=(b+d)+(a'+c'),
$$

que es justo $(a+c,\ b+d)\sim(a'+c',\ b'+d')$.

*Producto, cambiando el primer factor.* Queremos $(ac+bd,\ ad+bc)\sim(a'c+b'd,\ a'd+b'c)$, es decir,

$$
ac+bd+a'd+b'c=ad+bc+a'c+b'd.
$$

Agrupando por $c$ y por $d$, el lado izquierdo es $c(a+b')+d(b+a')$ y el derecho es $c(b+a')+d(a+b')$. Como $a+b'=b+a'$, los dos lados son iguales.

*Producto, cambiando el segundo factor.* La fórmula del producto es simétrica: $(c,d)\cdot(a,b)$ da $(ca+db,\ cb+da)$, el mismo par que $(a,b)\cdot(c,d)$. Por eso el mismo cálculo, con los papeles cambiados, da $(a'c+b'd,\ a'd+b'c)\sim(a'c'+b'd',\ a'd'+b'c')$.

Por la transitiva ([Proposición 3.3](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-equivalencia)), encadenando los dos cambios se obtiene lo que se quería. $\blacksquare$

∎

**Ejemplo 3.8** (menos dos por menos cinco). Calculemos $(-2)\cdot(-5)$ con dos elecciones distintas de representantes. Con $(3,5)$ y $(2,7)$:

$$
[3,5]\cdot[2,7]=[3\cdot2+5\cdot7,\ 3\cdot7+5\cdot2]=[41,31]=[10,0].
$$

Con los canónicos $(0,2)$ y $(0,5)$: $[0\cdot0+2\cdot5,\ 0\cdot5+2\cdot0]=[10,0]$. Las dos cuentas caen en la misma clase, la del 10, como garantiza el [Teorema 3.7](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-bien-definidas).

No toda regla que «parece razonable» pasa la prueba. Considera $[a,b]\circledast[c,d]=[ac,\ bd]$, que multiplica columna con columna. Como $(1,0)\sim(2,1)$, las dos cuentas $[1,0]\circledast[1,0]=[1,0]$ y $[2,1]\circledast[1,0]=[2,0]$ deberían dar lo mismo, y dan $1$ y $2$. La regla depende de cómo se escribió el número: no define ninguna operación entre enteros. Es el mismo fenómeno que la suma de fracciones «numerador con numerador» del capítulo 6 de Lógica y conjuntos.

*Diagrama: **Dos caminos que llegan a la misma clase.** A la izquierda, el entero $-2$ escrito de dos maneras, $(3,5)$ y $(0,2)$, y el entero $4$ escrito como $(6,2)$ y $(4,0)$. Las flechas de arriba suman los primeros representantes, $(3,5)+(6,2)=(9,7)$; las de abajo, los segundos, $(0,2)+(4,0)=(4,2)$. Los dos resultados son pares distintos, pero los dos caen en la diagonal del 2, a la derecha. La segunda franja repite el recorrido con el producto: $(28,36)$ y $(0,8)$, distintos, los dos en la clase del $-8$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-3))

> **Laboratorio interactivo: ¿Bien definida? Cambia los representantes y mira dónde cae el resultado**
>
> Elige dos enteros $x$ e $y$ y una operación: la suma, el producto o la regla «columna con columna» $[ac,\ bd]$. Los deslizadores de desplazamiento cambian los representantes, $(a+k,\ b+k)$ en lugar de $(a,b)$. La gráfica dibuja el par resultado y la diagonal de la clase esperada; con «Probar todos» se dibujan los 36 resultados de seis representantes de cada entero. Si todos caen en una misma diagonal, la operación está bien definida para esos enteros; si se dispersan, la lectura muestra dos representantes de las mismas clases con resultados distintos.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/03-enteros.html#03-lab-3

Los naturales viven dentro de los enteros, y con sus mismas operaciones.

**Proposición 3.9** (los naturales dentro de los enteros). La función $\iota\colon\mathbb{N}\to\mathbb{Z}$, $\iota(n)=[n,0]$, es inyectiva y cumple $\iota(m+n)=\iota(m)+\iota(n)$ e $\iota(mn)=\iota(m)\,\iota(n)$.

**Demostración · [Proposición 3.9](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-inmersion).** Es inyectiva por la unicidad de la [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica). Además, $[m,0]+[n,0]=[m+n,\ 0]$ y $[m,0]\cdot[n,0]=[mn+0\cdot0,\ m\cdot0+0\cdot n]=[mn,\ 0]$. $\blacksquare$

∎

Por eso se identifica cada natural $n$ con el entero $[n,0]$ y se escribe $\mathbb{N}\subseteq\mathbb{Z}$: sumar o multiplicar dos naturales da lo mismo dentro de $\mathbb{N}$ que dentro de $\mathbb{Z}$.

## El anillo ordenado de los enteros

Los enteros heredan casi todas las propiedades de los naturales y ganan una: cada número tiene un opuesto. La lista de propiedades tiene nombre, porque aparece en muchos sistemas numéricos.

**Definición 3.10** (anillo conmutativo con unidad). Un **anillo conmutativo con unidad** (*commutative ring with identity*) es un conjunto $A$ con dos operaciones, $+$ y $\cdot$, y dos elementos distintos $0$ y $1$, tales que para todos $x,y,z\in A$:

| Suma | Producto |
|---|---|
| (A1) asociativa: $(x+y)+z=x+(y+z)$ | (M1) asociativa: $(xy)z=x(yz)$ |
| (A2) conmutativa: $x+y=y+x$ | (M2) conmutativa: $xy=yx$ |
| (A3) neutro: $x+0=x$ | (M3) neutro: $x\cdot1=x$ |
| (A4) opuesto: existe $-x$ con $x+(-x)=0$ | (D) distributiva: $x(y+z)=xy+xz$ |

Ejemplo: $\mathbb{Z}$, como se demuestra enseguida. Contraejemplo: $\mathbb{N}$ cumple todo salvo (A4), porque el 3 no tiene opuesto. El estudio de los anillos en general es del curso de [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html); aquí basta la lista.

**Teorema 3.11** (los enteros forman un anillo). $\mathbb{Z}$, con las operaciones de [(3.2)](https://aaramirez.github.io/mate-numeros/03-enteros.html#eq:c03-operaciones), el cero $0=[0,0]$, la unidad $1=[1,0]$ y el opuesto $-[a,b]=[b,a]$, es un anillo conmutativo con unidad.

La idea: cada axioma, escrito con pares, se reduce a propiedades de los naturales coordenada por coordenada.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-anillo).** Por el [Teorema 3.7](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-bien-definidas) basta comprobar cada igualdad con representantes. (A1), (A2) y (A3) salen de las mismas propiedades de $\mathbb{N}$ en cada coordenada; por ejemplo, $[a,b]+[0,0]=[a,b]$. (A4): el opuesto está bien definido, porque si $(a,b)\sim(a',b')$, es decir $a+b'=b+a'$, entonces $b+a'=a+b'$ dice que $(b,a)\sim(b',a')$. Y $[a,b]+[b,a]=[a+b,\ b+a]$, y $(a+b,\ b+a)\sim(0,0)$ porque $(a+b)+0=(b+a)+0$. (M2) es la simetría de la fórmula ya usada en el [Teorema 3.7](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-bien-definidas). (M3): $[a,b]\cdot[1,0]=[a\cdot1+b\cdot0,\ a\cdot0+b\cdot1]=[a,b]$. (D):

$$
\begin{aligned}
[a,b]\big([c,d]+[e,f]\big)&=[a(c+e)+b(d+f),\ a(d+f)+b(c+e)]\\
&=[ac+bd,\ ad+bc]+[ae+bf,\ af+be],
\end{aligned}
$$

que es $[a,b][c,d]+[a,b][e,f]$. La asociativa del producto (M1) es una cuenta parecida, más larga, y queda como ejercicio. Por último, $1\ne0$ porque $(1,0)\not\sim(0,0)$. $\blacksquare$

∎

Ahora la resta existe siempre: es sumar el opuesto.

**Corolario 3.12** (restar siempre). Para $x,y\in\mathbb{Z}$, la ecuación $y+z=x$ tiene exactamente una solución, $z=x+(-y)$, que se escribe $x-y$.

**Demostración · [Corolario 3.12](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-resta).** Existe: $y+\big(x+(-y)\big)=x+\big(y+(-y)\big)=x+0=x$, por (A1), (A2), (A4) y (A3). Es única: si $y+z=x$, sumando $-y$ a los dos lados, $z=(-y)+y+z=(-y)+x$. $\blacksquare$

∎

Por fin: $3-5=[3,0]+[0,5]=[3,5]=[0,2]=-2$. Y en general $[a,0]-[b,0]=[a,0]+[0,b]=[a,b]$: la clase $[a,b]$ es, literalmente, $a-b$. El símbolo que se usó como motivación quedó convertido en un teorema.

*Diagrama: **La recta que creció hacia la izquierda.** A la derecha, en azul, los naturales $0,1,\dots,6$, cada uno con su par canónico $(n,0)$ debajo. A la izquierda, en rosa, los enteros nuevos $-1,\dots,-6$, con su par canónico $(0,n)$. La flecha de $3-5$, que en la primera figura caía al vacío, ahora da cinco saltos desde el 3 y aterriza en el $-2$, cuyo par es $(0,2)$. Una flecha curva une cada $n$ con su opuesto $-n$, a la misma distancia del 0.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-4))

Falta el orden. En $\mathbb{N}$ el orden venía de la suma; en $\mathbb{Z}$ conviene construirlo a partir de los positivos.

**Definición 3.13** (positivos y orden de los enteros). Los **enteros positivos** (*positive integers*) son $P=\{[n,0]:n\in\mathbb{N}_{\ge1}\}$. Para $x,y\in\mathbb{Z}$ se define $x<y$ si $y-x\in P$, y $x\le y$ si $x<y$ o $x=y$. Los $x$ con $-x\in P$ son los **negativos** (*negative integers*).

**Teorema 3.14** (el orden de los enteros). 1. **Tricotomía** (*trichotomy*): para cada $x\in\mathbb{Z}$ pasa exactamente una de tres cosas: $x\in P$, $x=0$ o $-x\in P$.
2. $P$ es cerrado bajo la suma y el producto: si $x,y\in P$, entonces $x+y\in P$ y $xy\in P$.
3. Con pares: $[a,b]\le[c,d]$ si y solo si $a+d\le b+c$ en $\mathbb{N}$.
4. $\le$ es un orden total y, si $x\le y$, entonces $x+z\le y+z$ para todo $z$.

La idea: todo sale de la forma canónica, que dice que cada entero es $n$, $0$ o $-n$ con $n\ge1$, y de una sola manera.

**Demostración · [Teorema 3.14](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-orden).** (1) Por la [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica), $x=[n,0]$ con $n\ge1$, o $x=[0,0]$, o $x=[0,n]$ con $n\ge1$, y exactamente una de las tres. En el primer caso $x\in P$; en el tercero, $-x=[n,0]\in P$. En el segundo, ni $0$ ni $-0=0$ están en $P$.

(2) $[m,0]+[n,0]=[m+n,0]$ y $[m,0][n,0]=[mn,0]$. Si $m,n\ge1$, también $m+n\ge1$ y $mn\ge1$, porque en $\mathbb{N}$ el producto de dos naturales no nulos no es nulo (capítulo 1).

(3) $[c,d]-[a,b]=[c,d]+[b,a]=[c+b,\ d+a]$. Por la forma canónica, un entero $[p,q]$ está en $P$ si y solo si $q<p$. Así, $[a,b]<[c,d]$ si y solo si $d+a<c+b$, y $[a,b]=[c,d]$ si y solo si $a+d=b+c$. Juntando, $[a,b]\le[c,d]$ si y solo si $a+d\le b+c$.

(4) Reflexiva, por definición. Antisimétrica: si $x<y$ y $y<x$, entonces $y-x$ y $-(y-x)=x-y$ estarían los dos en $P$, contra la tricotomía. Transitiva: si $y-x$ y $z-y$ están en $P$, su suma $z-x$ también, por (2). Total: aplicando la tricotomía a $y-x$, o $x<y$, o $x=y$, o $y<x$. Compatible con la suma: $(y+z)-(x+z)=y-x$. $\blacksquare$

∎

Un anillo con un conjunto $P$ que cumple (1) y (2) se llama **anillo ordenado** (*ordered ring*). La parte (3) dice que el orden de los enteros, visto con pares, es la misma regla de la libreta: tener $a$ y deber $b$ es menos que tener $c$ y deber $d$ si $a+d\le b+c$. Y el orden extiende al de $\mathbb{N}$: $[m,0]\le[n,0]$ si y solo si $m\le n$.

La regla más usada del orden es la que confunde en la escuela: multiplicar una desigualdad por un negativo la invierte.

**Proposición 3.15** (multiplicar desigualdades). Sean $x,y,z\in\mathbb{Z}$ con $x<y$. Si $z>0$, entonces $xz<yz$; si $z<0$, entonces $xz>yz$. Además, $w^2>0$ para todo $w\ne0$, y en particular $1>0$.

**Demostración · [Proposición 3.15](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-desigualdades).** Como el producto es conmutativo (M2), la distributiva también vale por la derecha, y $yz-xz=(y-x)z$ (usando $(-x)z=-(xz)$, parte (3) del [Teorema 3.20](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-signos)). Si $z>0$, esto es producto de dos positivos y está en $P$. Si $z<0$, entonces $-z\in P$ y $xz-yz=(y-x)(-z)$ está en $P$; aquí se usa que $(y-x)(-z)=-\big((y-x)z\big)$, que es la parte (3) del [Teorema 3.20](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-signos) de la sección siguiente, demostrada solo con los axiomas de anillo, sin usar el orden. Si $w\ne0$, por la tricotomía $w\in P$ o $-w\in P$, y $w^2=w\cdot w=(-w)(-w)$ es producto de positivos. Como $1=1^2$ y $1\ne0$, $1>0$. $\blacksquare$

∎

*Diagrama: **Multiplicar por un negativo da vuelta la recta.** Tres rectas. Arriba, $a=-1$ y $b=3$, con $a<b$. En el medio, multiplicados por $c=2$: $-2$ y $6$, en el mismo orden y el doble de separados. Abajo, multiplicados por $c=-2$: $2$ y $-6$; las flechas que bajan de $a$ y de $b$ se cruzan, porque el producto refleja la recta respecto del 0 y la estira. Ahora $ac>bc$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-5))

> **Laboratorio interactivo: El orden de los enteros: cuándo se conserva y cuándo se invierte**
>
> Arrastra los puntos $a$ y $b$ sobre la recta de arriba (o usa los deslizadores) y elige el multiplicador $c$. La recta de abajo muestra $ac$ y $bc$, con flechas desde $a$ y desde $b$. La lectura dice si $a<b$, $a=b$ o $a>b$, y qué pasa con los productos: el orden se conserva si $c>0$, se invierte si $c<0$ y los dos productos coinciden en 0 si $c=0$. Busca la posición en que las flechas se cruzan.
>
> Arrastra a o b sobre la recta de arriba (se ajustan a los enteros), o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/03-enteros.html#03-lab-4

En $\mathbb{Z}$ un producto solo es cero si lo es algún factor. Parece obvio, pero falla en otros anillos, y es lo que va a permitir construir las fracciones en el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html).

**Corolario 3.16** (sin divisores de cero). Si $x,y\in\mathbb{Z}$ y $xy=0$, entonces $x=0$ o $y=0$. En consecuencia, si $xz=yz$ y $z\ne0$, entonces $x=y$.

**Demostración · [Corolario 3.16](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-integridad).** Si $x\ne0$ e $y\ne0$, por la tricotomía $\pm x\in P$ y $\pm y\in P$ para alguna elección de signos, y el producto de esos dos positivos, que es $xy$ o $-xy$ por la regla de los signos, está en $P$. Entonces $xy\ne0$. Para la cancelación: $xz=yz$ da $(x-y)z=0$, y como $z\ne0$, $x-y=0$. $\blacksquare$

∎

Un par de elementos no nulos cuyo producto es $0$ son **divisores de cero** (*zero divisors*). Un anillo conmutativo con unidad que no los tiene se llama **dominio de integridad** (*integral domain*). Contraejemplo: en los enteros módulo 6, $2\cdot3=0$ sin que ninguno de los dos sea 0.

Por último, una diferencia con $\mathbb{N}$. Los enteros no están bien ordenados: $\mathbb{Z}$ mismo no tiene mínimo, porque $x-1<x$ para todo $x$. Pero el principio del buen orden del [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html) sobrevive en una forma que se usa todo el tiempo.

**Proposición 3.17** (buen orden de los acotados inferiormente). Todo subconjunto no vacío $S\subseteq\mathbb{Z}$ acotado inferiormente (es decir, con un $m\in\mathbb{Z}$ tal que $m\le s$ para todo $s\in S$) tiene un mínimo.

**Demostración · [Proposición 3.17](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-minimo).** El conjunto $T=\{s-m:s\in S\}$ está formado por enteros $\ge0$, que por la forma canónica son los naturales $[n,0]$; así que $T$ es un subconjunto no vacío de $\mathbb{N}$ y, por el buen orden, tiene un mínimo $t_0=s_0-m$. Para todo $s\in S$, $s-m\ge s_0-m$, y sumando $m$, $s\ge s_0$. Luego $s_0$ es el mínimo de $S$. $\blacksquare$

∎

### Práctica (en la terminal): Los enteros como pares en Python

Vas a programar los enteros como pares de naturales, con la relación y las operaciones de este capítulo, y a compararlos con los `int` de Python. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `enteros.py` dentro de `numeros`. La clase `Entero` guarda un par `(a, b)`; `==` es la relación $\sim$, y `+`, `*`, `-` y `<=` son las definiciones del capítulo. La función `representantes(n)` da varios pares de la misma clase, desplazados por $(k,k)$.

```
"""Los enteros como clases de pares de naturales, comparados con los int de Python.

Uso: python enteros.py
"""
from itertools import product

class Entero:
    """La clase [a, b] de un par de naturales, que representa a - b."""

    def __init__(self, a, b):
        assert a >= 0 and b >= 0, "a y b deben ser naturales"
        self.a, self.b = a, b

    def __eq__(self, otro):            # (a, b) ~ (c, d)  si  a + d = b + c
        return self.a + otro.b == self.b + otro.a

    def __add__(self, otro):           # [a, b] + [c, d] = [a + c, b + d]
        return Entero(self.a + otro.a, self.b + otro.b)

    def __mul__(self, otro):           # [a, b] · [c, d] = [ac + bd, ad + bc]
        a, b, c, d = self.a, self.b, otro.a, otro.b
        return Entero(a * c + b * d, a * d + b * c)

    def __neg__(self):                 # -[a, b] = [b, a]
        return Entero(self.b, self.a)

    def __le__(self, otro):            # [a, b] <= [c, d]  si  a + d <= b + c
        return self.a + otro.b <= self.b + otro.a

    def canonico(self):                # quitar a los dos lados el menor de los dos
        m = min(self.a, self.b)
        return (self.a - m, self.b - m)

    def __repr__(self):
        return "[%d,%d]" % self.canonico()

def representantes(n, cuantos=4):
    """Varios pares de la clase del int n: el canónico y otros desplazados por (k, k)."""
    base = (n, 0) if n >= 0 else (0, -n)
    return [Entero(base[0] + k, base[1] + k) for k in range(cuantos)]

def como_int(x):
    a, b = x.canonico()
    return a if b == 0 else -b

rango = range(-5, 6)

# 1. Suma y producto bien definidos: todos los representantes dan la misma clase
pruebas = 0
for x, y in product(rango, repeat=2):
    sumas = {como_int(p + q) for p in representantes(x) for q in representantes(y)}
    prods = {como_int(p * q) for p in representantes(x) for q in representantes(y)}
    assert sumas == {x + y} and prods == {x * y}
    pruebas += 2 * 16
print("Suma y producto: %d cuentas con representantes distintos, ninguna discrepa" % pruebas)

# 2. Una regla que parece razonable y no está bien definida: [a, b] * [c, d] = [ac, bd]
falsa = lambda p, q: Entero(p.a * q.a, p.b * q.b)
p1, p2, q = Entero(1, 0), Entero(2, 1), Entero(1, 0)
print("(1,0) ~ (2,1):", p1 == p2, "| con la regla falsa dan", falsa(p1, q), "y", falsa(p2, q))

# 3. Axiomas de anillo en una caja de enteros
caja = [representantes(n, 2)[1] for n in range(-4, 5)]
fallas = 0
for x, y, z in product(caja, repeat=3):
    fallas += not (x * (y + z) == x * y + x * z)      # distributiva
    fallas += not ((x * y) * z == x * (y * z))        # asociativa del producto
    fallas += not (x + (-x) == Entero(0, 0))          # opuesto
print("Distributiva, asociativa y opuesto en %d ternas: %d fallas" % (len(caja) ** 3, fallas))

# 4. El orden: multiplicar por un positivo conserva, por un negativo invierte
cero = Entero(0, 0)
menor = lambda u, v: u <= v and not (v <= u)          # u < v
pos = [(menor(x * z, y * z)) for x, y, z in product(caja, repeat=3) if menor(x, y) and menor(cero, z)]
neg = [(menor(y * z, x * z)) for x, y, z in product(caja, repeat=3) if menor(x, y) and menor(z, cero)]
print("x < y, z > 0 => xz < yz: %d de %d casos" % (sum(pos), len(pos)))
print("x < y, z < 0 => yz < xz: %d de %d casos" % (sum(neg), len(neg)))

# 5. La regla de los signos con pares
menos_uno = Entero(0, 1)
print("(-1)(-1) con pares:", menos_uno * menos_uno, "= 1")

# 6. Los int de Python no tienen tope
grande = 2 ** 100 - 3 ** 70
print("2**100 - 3**70 =", grande)
print("como par de naturales:", Entero(2 ** 100, 3 ** 70), "| int:", grande.bit_length(), "bits")
```

2. Córrelo:

```
# Windows
python enteros.py

# macOS y Linux
python3 enteros.py
```

En esta máquina, la salida fue:

```
Suma y producto: 3872 cuentas con representantes distintos, ninguna discrepa
(1,0) ~ (2,1): True | con la regla falsa dan [1,0] y [2,0]
Distributiva, asociativa y opuesto en 729 ternas: 0 fallas
x < y, z > 0 => xz < yz: 144 de 144 casos
x < y, z < 0 => yz < xz: 144 de 144 casos
(-1)(-1) con pares: [1,0] = 1
2**100 - 3**70 = -2501887854393013371914075282880473
como par de naturales: [0,2501887854393013371914075282880473] | int: 111 bits
```

**Qué observar:** el programa nunca resta dos naturales cuando el resultado sería negativo: `canonico` solo le quita a cada coordenada la menor de las dos, como en la [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica). Aun así, la suma y el producto de pares coinciden con los de `int` en las 3.872 cuentas, con cualquier representante, mientras que la regla «columna con columna» da `[1,0]` y `[2,0]` con dos representantes del mismo entero. Las 144 desigualdades con $z>0$ se conservan y las 144 con $z<0$ se invierten, y $(-1)(-1)$ da el par `[1,0]` sin que nadie lo haya programado. La última línea muestra que los `int` de Python son de **precisión arbitraria** (*arbitrary precision*): un número de 111 bits cabe sin desbordarse.

## Valor absoluto y la regla de los signos demostrada

El valor absoluto mide la distancia al 0 sin importar el lado: el sótano 2 está tan lejos de la planta baja como el piso 2.

**Definición 3.18** (valor absoluto). El **valor absoluto** (*absolute value*) de $x\in\mathbb{Z}$ es $|x|=x$ si $x\ge0$, y $|x|=-x$ si $x<0$.

Ejemplo: $|-7|=7$, $|7|=7$ y $|0|=0$. Con pares, $|[a,b]|$ es el natural que queda en el representante canónico: $|[3,5]|=|[0,2]|=2$. Contraejemplo de un error común: $|x+y|$ no es $|x|+|y|$ en general, porque $|3+(-5)|=2$ y $|3|+|-5|=8$.

**Proposición 3.19** (propiedades del valor absoluto). Para $x,y,c\in\mathbb{Z}$:

1. $|x|\ge0$, y $|x|=0$ si y solo si $x=0$.
2. $|xy|=|x|\,|y|$.
3. $-|x|\le x\le|x|$, y $|x|\le c$ si y solo si $-c\le x\le c$.
4. **Desigualdad triangular** (*triangle inequality*): $|x+y|\le|x|+|y|$, con igualdad si y solo si $xy\ge0$.

La idea de la triangular: $x+y$ queda atrapado entre $-(|x|+|y|)$ y $|x|+|y|$, y eso es lo que dice (3).

**Demostración · [Proposición 3.19](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-abs).** (1) Si $x\ge0$, $|x|=x\ge0$; si $x<0$, $|x|=-x>0$. Solo el 0 da 0. (2) Por casos de signo: si $x,y\ge0$, es inmediato; si $x<0\le y$, entonces $xy\le0$ y $|xy|=-(xy)=(-x)y=|x||y|$; los demás casos son iguales, usando la regla de los signos. (3) Si $x\ge0$, $-|x|\le0\le x=|x|$; si $x<0$, $-|x|=x<0<|x|$. Para la segunda parte, si $|x|\le c$, entonces $-c\le-|x|\le x\le|x|\le c$; y si $-c\le x\le c$, entonces $x\le c$ y $-x\le c$, y $|x|$ es uno de los dos. (4) Sumando $-|x|\le x\le|x|$ y $-|y|\le y\le|y|$ queda $-(|x|+|y|)\le x+y\le|x|+|y|$, y (3) con $c=|x|+|y|$ da la desigualdad. Si $x,y\ge0$ o $x,y\le0$, hay igualdad por la definición; si tienen signos opuestos y ninguno es 0, $|x+y|$ es la diferencia de $|x|$ y $|y|$, menor que su suma. $\blacksquare$

∎

La misma desigualdad, para los reales y con su lectura como distancia, vuelve en el [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html).

Ahora, la regla que todos recitan y casi nadie demuestra: menos por menos es más. Primero, un argumento que convence sin demostrar. Escribe la tabla del $-2$ empezando por arriba: $3\cdot(-2)=-6$, $2\cdot(-2)=-4$, $1\cdot(-2)=-2$, $0\cdot(-2)=0$. Cada vez que el primer factor baja 1, el producto **sube** 2. Si el patrón sigue, $(-1)\cdot(-2)=2$ y $(-2)\cdot(-2)=4$.

*Diagrama: **La tabla del −2 sube de 2 en 2.** Seis barras verticales, una por producto: $3\cdot(-2)=-6$, $2\cdot(-2)=-4$, $1\cdot(-2)=-2$, $0\cdot(-2)=0$, $(-1)\cdot(-2)=2$ y $(-2)\cdot(-2)=4$. Las cuatro primeras, ya conocidas, cuelgan bajo el eje en naranja; las dos últimas, en verde, suben sobre él. Una escalera de flechas marca que de cada barra a la siguiente el producto aumenta 2. El patrón sugiere la regla de los signos; la demostración la da el teorema.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-6))

El patrón sugiere, pero no obliga: alguien podría decidir que el patrón se rompe en el 0. Lo que obliga es la distributiva. Si se quiere que los negativos cumplan las mismas leyes que los naturales, la regla de los signos no es una convención: es una consecuencia.

**Teorema 3.20** (regla de los signos). En todo anillo conmutativo con unidad, para todos $x,y$:

1. $0\cdot x=0$;
2. $(-1)\,x=-x$;
3. $(-x)\,y=-(xy)=x\,(-y)$;
4. $(-x)(-y)=xy$; en particular, $(-1)(-1)=1$.

La idea: $0\cdot x$ es igual a su propio doble, y lo único que es igual a su doble es el 0; después, $(-1)x$ sumado a $x$ da $0\cdot x=0$, así que es el opuesto de $x$.

**Demostración · [Teorema 3.20](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-signos).** Primero, el opuesto es único: si $x+u=0$ y $x+v=0$, entonces $u=u+(x+v)=(u+x)+v=v$. Así, para probar que algo es $-x$, basta ver que sumado a $x$ da 0. En particular, $-(-x)=x$, porque $(-x)+x=0$.

Como el producto es conmutativo (M2), la distributiva también vale por la derecha, $(y+z)x=yx+zx$, y $1\cdot x=x$.

(1) Por (A3), $0+0=0$; por la distributiva por la derecha (M2 y D), $0\cdot x=(0+0)\,x=0\cdot x+0\cdot x$. Sumando $-(0\cdot x)$ a los dos lados queda $0=0\cdot x$.

(2) $x+(-1)\,x=1\cdot x+(-1)\,x=\big(1+(-1)\big)\,x=0\cdot x=0$, por (M3) con (M2), (D) con (M2), (A4) y (1). Por la unicidad del opuesto, $(-1)\,x=-x$.

(3) $(-x)\,y=\big((-1)x\big)\,y=(-1)(xy)=-(xy)$, por (2) y (M1). Por (M2), lo mismo vale para $x\,(-y)$.

(4) $(-x)(-y)=-\big(x\,(-y)\big)=-\big(-(xy)\big)=xy$, por (3) dos veces y $-(-z)=z$. Con $x=y=1$ queda $(-1)(-1)=1\cdot1=1$. $\blacksquare$

∎

La demostración no usa pares: vale en cualquier sistema que cumpla los axiomas de anillo. Por eso dice algo más fuerte que «así se definió»: **cualquier** ampliación de los naturales que conserve la distributiva tiene que cumplir $(-1)(-1)=1$. Y en el modelo de pares se puede comprobar directamente: $[0,1]\cdot[0,1]=[0\cdot0+1\cdot1,\ 0\cdot1+1\cdot0]=[1,0]$.

*Diagrama: **La cadena que lleva de 0 = 0·(−1) a (−1)(−1) = 1.** Seis cajas unidas por flechas, de arriba abajo, cada una con la igualdad del paso y, a la derecha, en una etiqueta de color, el axioma que lo justifica: $0=0\cdot(-1)$ (parte 1 del teorema); $0\cdot(-1)=\big(1+(-1)\big)(-1)$ (opuesto, A4); $=1\cdot(-1)+(-1)(-1)$ (distributiva, D); $=(-1)+(-1)(-1)$ (neutro, M3, con la conmutativa M2); se suma 1 a los dos lados (A1, A2, A4, A3); conclusión $1=(-1)(-1)$. La distributiva, en rosa, es el único paso donde el producto y la suma se tocan.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-7))

> **Laboratorio interactivo: La regla de los signos demostrada, paso a paso**
>
> Avanza con «Siguiente» por la cadena que va de $0=0\cdot(-1)$ a $(-1)(-1)=1$. La gráfica dibuja la cadena de pasos y enciende el actual; la lectura muestra la igualdad y el axioma que la justifica. Después elige un axioma en «Quitar un axioma»: los pasos que lo usan se marcan como rotos y la lectura dice dónde se corta la demostración. Prueba a quitar la distributiva: ¿queda algún camino?
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/03-enteros.html#03-lab-5

## Divisibilidad, primos y congruencias están en Matemáticas discretas

Con el anillo ordenado y la [Proposición 3.17](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-minimo) ya se puede dividir con resto. El enunciado es el que se aprende en la escuela, ahora para enteros cualesquiera.

**Teorema 3.21** (división con resto). Sean $a,b\in\mathbb{Z}$ con $b>0$. Existen enteros únicos $q$ y $r$ con $a=qb+r$ y $0\le r<b$.

La demostración toma $r$ como el mínimo del conjunto $\{a-kb:k\in\mathbb{Z},\ a-kb\ge0\}$, que existe por la [Proposición 3.17](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-minimo) (está acotado inferiormente por 0), y está completa en el [capítulo de teoría de números de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html). Fíjate en el resto de un negativo: $-17=(-4)\cdot5+3$, con resto 3 y no $-2$, porque el resto tiene que estar entre 0 y $b-1$.

A partir de ahí, la aritmética de los enteros es de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/temario.html): la divisibilidad, los primos y su infinitud, el teorema fundamental de la aritmética, el máximo común divisor con el algoritmo de Euclides y la identidad de Bézout están en su [capítulo 12](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html), y las congruencias, el pequeño teorema de Fermat y los enteros módulo $n$, en su [capítulo 13](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html). Los enteros módulo $n$ son otro cociente, ahora de $\mathbb{Z}$ por la congruencia, como explica el capítulo 6 de Lógica y conjuntos: forman un anillo, pero no un anillo ordenado, y tienen divisores de cero cuando $n$ no es primo.

*Diagrama: **De dónde vienen los enteros y adónde van.** En el centro, $\mathbb{Z}$. Desde la izquierda llega $\mathbb{N}\times\mathbb{N}$ con la flecha «pares con el mismo saldo, $a+d=b+c$». Desde $\mathbb{Z}$ salen tres flechas: hacia arriba, a los enteros módulo $n$, «cociente por la congruencia» (Matemáticas discretas); hacia la derecha, a $\mathbb{Q}$, «pares con $b\ne0$ y $ad=bc$» (capítulo 4); hacia abajo, a «anillos e ideales» (Álgebra). Debajo de cada conjunto, la ecuación que ya se puede resolver: $x+5=3$ en $\mathbb{Z}$, $4x=3$ en $\mathbb{Q}$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/03-enteros.html#03-diagrama-8))

> **En la práctica.** **Los enteros de la computadora.** Python usa enteros de precisión arbitraria: `2**100 - 3**70` se calcula exacto, con tantos dígitos como haga falta. La mayoría de los lenguajes, en cambio, usan enteros de tamaño fijo, como los de 32 bits de Java, que van de $-2^{31}$ a $2^{31}-1$. En Java, `Integer.MAX_VALUE + 1` da `-2147483648`: la suma «da la vuelta». Esos enteros no son $\mathbb{Z}$, sino los enteros módulo $2^{32}$ con representantes elegidos entre $-2^{31}$ y $2^{31}-1$. Forman un anillo, pero no un anillo ordenado: dos positivos pueden sumar un negativo, y falla la parte (2) del [Teorema 3.14](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-orden). El desbordamiento tiene historia: el primer vuelo del Ariane 5, el 4 de junio de 1996, terminó con la destrucción del cohete después de que la conversión de un número en coma flotante de 64 bits a un entero con signo de 16 bits se desbordara. En los verificadores de demostraciones, la construcción de este capítulo está a la vista: en Lean 4, el tipo `Int` tiene dos constructores, `Int.ofNat n`, que es el entero $n$, e `Int.negSucc n`, que es $-(n+1)$; es la forma canónica de la [Proposición 3.5](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-canonica), con el 0 contado una sola vez.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Decide si los pares son equivalentes: (a) $(7,2)$ y $(12,7)$; (b) $(4,9)$ y $(9,4)$; (c) $(0,0)$ y $(5,5)$. Después, encuentra el representante canónico de $(13,20)$ y de $(20,13)$.

**Pista.** Usa $a+d=b+c$, sin restar. Para el canónico, quita a las dos coordenadas la menor de ellas.

**Solución.** (a) Sí: $7+7=2+12$. (b) No: $4+4\ne9+9$. (c) Sí: $0+5=0+5$. El canónico de $(13,20)$ es $(0,7)$, el entero $-7$; el de $(20,13)$ es $(7,0)$, el entero $7$.

**Ejercicio 3.2** ★☆☆. Calcula con pares $[2,6]+[5,1]$ y $[2,6]\cdot[5,1]$, reduce los resultados a su forma canónica y comprueba que coinciden con $(-4)+4$ y $(-4)\cdot4$.

**Pista.** $[a,b]\cdot[c,d]=[ac+bd,\ ad+bc]$.

**Solución.** $[2,6]+[5,1]=[7,7]=[0,0]=0$. $[2,6]\cdot[5,1]=[2\cdot5+6\cdot1,\ 2\cdot1+6\cdot5]=[16,32]=[0,16]=-16$. Coinciden con $-4+4=0$ y $(-4)\cdot4=-16$.

**Ejercicio 3.3** ★☆☆. Demuestra directamente que la regla «$[a,b]\le[c,d]$ si $a+d\le b+c$» no depende del representante del primer entero: si $(a,b)\sim(a',b')$, entonces $a+d\le b+c$ si y solo si $a'+d\le b'+c$.

**Pista.** Suma $b'$ a los dos lados de $a+d\le b+c$ y usa $a+b'=b+a'$. En $\mathbb{N}$, $u\le v$ si y solo si $u+w\le v+w$ (el «solo si» sale de la cancelación de la suma, capítulo 1).

**Solución.** $a+d\le b+c$ equivale a $a+d+b'\le b+c+b'$. Como $a+b'=b+a'$, el lado izquierdo es $b+a'+d$, así que la desigualdad es $b+(a'+d)\le b+(b'+c)$, que equivale a $a'+d\le b'+c$ cancelando $b$.

**Ejercicio 3.4** ★★☆. Demuestra la asociativa del producto de enteros (M1) calculando con pares $([a,b][c,d])[e,f]$ y $[a,b]([c,d][e,f])$.

**Pista.** Desarrolla los dos lados hasta tener cuatro sumandos en cada coordenada y compáralos.

**Solución.** $[a,b][c,d]=[ac+bd,\ ad+bc]$, y multiplicado por $[e,f]$ da $[ace+bde+adf+bcf,\ acf+bdf+ade+bce]$. Por otro lado, $[c,d][e,f]=[ce+df,\ cf+de]$, y $[a,b]$ por eso da $[ace+adf+bcf+bde,\ acf+ade+bce+bdf]$. Las primeras coordenadas tienen los mismos cuatro sumandos, y también las segundas: los pares son iguales, no solo equivalentes.

**Ejercicio 3.5** ★★☆. ¿Cuáles de estas reglas definen una función de $\mathbb{Z}$ en $\mathbb{Z}$? (a) $f([a,b])=[b,a]$; (b) $g([a,b])=[a+1,\ b]$; (c) $h([a,b])=[a^2,\ b^2]$; (d) $k([a,b])=[a^2+b^2,\ 2ab]$. Para cada una que no lo sea, da dos representantes del mismo entero con imágenes distintas.

**Pista.** Compara cada regla con operaciones que ya sabes bien definidas. Para (c), prueba con $(1,0)$ y $(2,1)$.

**Solución.** (a) Sí: es el opuesto, $x\mapsto-x$. (b) Sí: es $[a,b]+[1,0]$, es decir, $x\mapsto x+1$. (c) No: $(1,0)\sim(2,1)$, pero $h$ da $[1,0]=1$ y $[4,1]=3$. (d) Sí: $[a,b]\cdot[a,b]=[a^2+b^2,\ 2ab]$, así que $k(x)=x^2$, bien definida por el [Teorema 3.7](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-bien-definidas).

**Ejercicio 3.6** ★★☆. Demuestra que $\big||x|-|y|\big|\le|x-y|$ para todos los enteros $x$ e $y$.

**Pista.** Aplica la desigualdad triangular a $x=(x-y)+y$ y a $y=(y-x)+x$.

**Solución.** $|x|=|(x-y)+y|\le|x-y|+|y|$, así que $|x|-|y|\le|x-y|$. Del mismo modo, $|y|-|x|\le|y-x|=|x-y|$. Entonces $-|x-y|\le|x|-|y|\le|x-y|$, y la parte (3) de la [Proposición 3.19](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-abs) da la desigualdad.

**Ejercicio 3.7** ★★☆. Usando solo los axiomas de anillo y el [Teorema 3.20](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-signos), demuestra que $(x+y)(x-y)=x^2-y^2$ y que $(-x)^2=x^2$.

**Pista.** $x-y=x+(-y)$. Aplica la distributiva dos veces y la parte (3) del teorema.

**Solución.** $(x+y)(x+(-y))=x^2+x(-y)+yx+y(-y)=x^2-xy+xy-y^2=x^2-y^2$, usando (D), (M2), la parte (3) del teorema y que $-xy+xy=0$. Y $(-x)^2=(-x)(-x)=xx=x^2$ por la parte (4).

**Ejercicio 3.8** ★★★. Demuestra que el orden de $\mathbb{Z}$ es el único que lo hace un anillo ordenado: si $P'\subseteq\mathbb{Z}$ cumple la tricotomía y es cerrado bajo la suma y el producto, entonces $P'=P$.

**Pista.** Primero prueba que todo cuadrado no nulo está en $P'$, y de ahí que $1\in P'$. Después usa la inducción.

**Solución.** Si $w\ne0$, por la tricotomía $w\in P'$ o $-w\in P'$, y en los dos casos $w^2=w\cdot w=(-w)(-w)\in P'$ por la cerradura. Como $1=1^2\ne0$, $1\in P'$. Por inducción, $n=1+\dots+1\in P'$ para todo $n\ge1$: el paso es $n+1\in P'$ por la cerradura bajo la suma. Así $P\subseteq P'$. Si hubiera un $x\in P'$ con $x\notin P$, sería $x\ne0$ (el 0 no está en $P'$) y, por la tricotomía de $P$, $-x\in P\subseteq P'$: $x$ y $-x$ estarían los dos en $P'$, contra su tricotomía. Luego $P'=P$.

**Ejercicio 3.9** ★★★. Demuestra que los enteros módulo 5 no se pueden convertir en un anillo ordenado: no existe un $P\subseteq\mathbb{Z}_5$ con la tricotomía y cerrado bajo la suma y el producto. ¿Qué dice esto de los enteros de 32 bits de Java?

**Pista.** El argumento del ejercicio anterior da $1\in P$. Suma 1 cinco veces.

**Solución.** Como en el ejercicio anterior, $1\in P$, y por la cerradura $1+1+1+1+1\in P$. Pero esa suma es 0 en $\mathbb{Z}_5$, y el 0 no puede estar en $P$ por la tricotomía. Lo mismo pasa en todo $\mathbb{Z}_n$: sumar 1 $n$ veces da 0. Los enteros de 32 bits son $\mathbb{Z}_{2^{32}}$, así que ninguna elección de «positivos» los hace un anillo ordenado: el desbordamiento no es un defecto de diseño que se pueda arreglar eligiendo mejor, es inevitable en un anillo finito.

**Ejercicio 3.10** ★★★. Aplica la misma construcción a la multiplicación: sobre $\mathbb{N}_{\ge1}\times\mathbb{N}_{\ge1}$, define $(a,b)\approx(c,d)$ si $ad=bc$. Demuestra que es una equivalencia, define un producto de clases bien definido y muestra que cada clase tiene un inverso. ¿Qué conjunto conocido obtienes?

**Pista.** Repite la demostración de la [Proposición 3.3](https://aaramirez.github.io/mate-numeros/03-enteros.html#c03-equivalencia) cambiando sumas por productos; para cancelar, usa que en $\mathbb{N}$ se puede cancelar un factor no nulo.

**Solución.** Reflexiva y simétrica, por la conmutativa del producto. Transitiva: de $ad=bc$ y $cf=de$, multiplicando, $adcf=bcde$, y cancelando $cd\ne0$, $af=be$. El producto $[a,b]\cdot[c,d]=[ac,\ bd]$ está bien definido: si $ab'=ba'$ y $cd'=dc'$, entonces $(ac)(b'd')=(ab')(cd')=(ba')(dc')=(bd)(a'c')$. La clase $[1,1]$ es el neutro y $[b,a]$ es el inverso de $[a,b]$, porque $[ab,\ ba]=[1,1]$. Son los racionales positivos, $\frac ab$, con su producto: es la construcción del [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html) restringida a los positivos.

## Con la IA

### Prompt para la IA: Revisa mi demostración con pares

```
Voy a demostrar, usando los enteros como clases $[a,b]$ de pares de naturales, una propiedad de la suma, el producto o el orden. Revisa cada paso y dime si en algún momento resté dos naturales sin saber que el resultado existe, si confundí igualdad de pares con equivalencia de pares o si usé una propiedad de los enteros que todavía no estaba demostrada. No me des la demostración correcta hasta que yo corrija la mía.
```

### Prompt para la IA: ¿Bien definida o no?

```
Dame seis reglas escritas con representantes sobre los enteros como pares $[a,b]$ (por ejemplo $[a,b]\mapsto[a+b,\ 0]$ o $[a,b]\mapsto[2a,\ 2b]$). No me digas cuáles definen una función. Para cada una que yo diga que no está bien definida, pídeme dos representantes del mismo entero con imágenes distintas; para las que diga que sí, pídeme la demostración.
```

## La idea clave

En los naturales, $a-b$ solo existe cuando $b\le a$. Para restar siempre, un entero se define como una clase de pares de naturales: $(a,b)$ representa «$a-b$», y dos pares son el mismo entero cuando $a+d=b+c$, una condición que no usa la resta. Cada clase tiene un representante canónico, $(n,0)$ o $(0,n)$, que da los nombres $n$ y $-n$. La suma y el producto se definen con representantes y se demuestra que no dependen de ellos; así $\mathbb{Z}$ es un anillo conmutativo con unidad, ordenado por los positivos, sin divisores de cero, y en él $3-5=[3,5]=-2$. La regla de los signos no es una convención: la impone la distributiva en cualquier anillo. Para ampliar un sistema numérico se toman pares y se identifican los que deben ser iguales.

## Pruébate

### Pruébate

- **¿Por qué la definición de $\sim$ usa $a+d=b+c$ y no $a-b=c-d$?**
  Respuesta: Porque la resta de naturales no siempre existe; $a+d=b+c$ dice lo mismo usando solo la suma, que siempre existe.
- **¿Qué entero representa el par $(8,13)$ y cuál es su representante canónico?**
  Respuesta: El $-5$; su representante canónico es $(0,5)$.
- **¿Qué significa que la suma de enteros esté bien definida?**
  Respuesta: Que el resultado, como clase, no depende de los representantes elegidos para sumar.
- **¿Por qué $[a,b]\circledast[c,d]=[ac,\ bd]$ no es una operación entre enteros?**
  Respuesta: Porque $(1,0)\sim(2,1)$ y, operadas con $(1,0)$, dan $1$ y $2$.
- **Si $x<y$ y $z<0$, ¿qué relación hay entre $xz$ e $yz$?**
  Respuesta: $xz>yz$: multiplicar por un negativo invierte la desigualdad.
- **¿Qué axioma de anillo obliga a que $(-1)(-1)=1$?**
  Respuesta: La distributiva, junto con el neutro y el opuesto; sin la distributiva la demostración se corta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el complemento a dos y por qué con él un mismo circuito sumador sirve para enteros con signo y sin signo?
   Pista: busca «two's complement» y relaciónalo con los enteros módulo $2^n$.
2. ¿Por qué en C y C++ el desbordamiento de un entero con signo es «comportamiento indefinido», mientras que en Java da la vuelta de forma garantizada?
   Pista: busca «signed integer overflow undefined behavior» y la especificación del lenguaje Java.
3. La construcción de este capítulo se llama, en general, el **grupo de Grothendieck** de un monoide conmutativo. ¿Qué pasa si el monoide no cumple la cancelación?
   Pista: busca «Grothendieck group» y mira el papel de la transitividad.
4. ¿Cómo justificaban los matemáticos europeos de los siglos XVI a XVIII los números negativos, y por qué algunos seguían desconfiando de ellos?
   Pista: busca «history of negative numbers» en MacTutor.
5. ¿Qué son los enteros de Gauss $\mathbb{Z}[i]$ y por qué tampoco son un anillo ordenado?
   Pista: busca «Gaussian integers» y piensa en el cuadrado de $i$.

## Para saber más

### Para saber más

- [Brahmagupta en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Brahmagupta/) · su vida y sus reglas para fortunas y deudas, en inglés
- [Negative number](https://en.wikipedia.org/wiki/Negative_number) · la historia de los números negativos, de los Nueve capítulos a la Europa moderna, en inglés
- [Integers en la referencia de Lean](https://lean-lang.org/doc/reference/latest/Basic-Types/Integers/) · el tipo Int, con sus constructores ofNat y negSucc, en inglés
- [Tipos numéricos de Python](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex) · la documentación de int, con su precisión ilimitada, en inglés
- [Teoría de números en Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html) · la división con resto, los primos y Euclides, a continuación de este capítulo

---

# Los números racionales

*Tres pizzas para cuatro personas: a cada una le tocan tres cuartos. En los enteros esa respuesta no existe, porque ningún entero multiplicado por 4 da 3. Este capítulo construye las fracciones con la misma idea que los enteros, como clases de pares, y demuestra lo que las hace especiales: se puede dividir por cualquier número distinto de cero, entre dos fracciones siempre hay otra, sus decimales terminan o se repiten, y aun así caben todas en una lista, cada una una sola vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/04-racionales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las fracciones como clases de equivalencia

Tres pizzas se reparten entre cuatro personas. A cada una le tocan tres cuartos de pizza, y nadie duda de que esa cantidad existe: se puede cortar, pesar y comer. Pero en los enteros del [capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) la ecuación $4x=3$ no tiene solución, porque $4\cdot0=0<3<4=4\cdot1$ y no hay ningún entero entre 0 y 1. Los enteros permiten restar siempre; ahora falta poder **dividir**.

La escuela ya dio la respuesta: la fracción $\frac34$. Y también dio la dificultad, que es la misma que con los enteros: la misma cantidad se escribe de muchas maneras. Tres cuartos de pizza son seis octavos, o nueve doceavos. Una fracción no es un par de números, sino lo que tienen en común todos los pares que reparten lo mismo.

> **Imagínalo así.** Piensa en una receta para 4 personas que lleva 3 tazas de harina. La misma receta para 8 personas lleva 6 tazas, y para 12, 9 tazas. Son recetas distintas en tamaño, pero con la misma **proporción**: quien las prueba no nota la diferencia. Dos pares (tazas, personas) dan la misma proporción cuando, al cruzar los números, salen iguales: $3\cdot8=4\cdot6$. Esa prueba cruzada es la definición de las fracciones.

Si la división existiera, $(a,b)$ «sería» $a/b$, y dos pares darían lo mismo cuando $a/b=c/d$. Como en el capítulo 3, se pasan los términos de lado para no usar lo que todavía no existe: $a/b=c/d$ se escribe $ad=bc$, que solo usa el producto de enteros. Las relaciones de equivalencia y los cocientes son del [capítulo 6 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html).

**Definición 4.1** (misma proporción). Sobre $\mathbb{Z}\times(\mathbb{Z}\setminus\{0\})$, el conjunto de los pares de enteros con el segundo distinto de cero, se define

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad ad=bc.\tag{4.1}
$$

Ejemplo: $(3,4)\sim(6,8)\sim(-9,-12)$, porque $3\cdot8=4\cdot6$ y $3\cdot(-12)=4\cdot(-9)$. Contraejemplo: $(1,2)\not\sim(2,1)$, porque $1\cdot1\ne2\cdot2$.

**Proposición 4.2** (misma proporción es una equivalencia). La relación $\sim$ de [(4.1)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-relacion) es reflexiva, simétrica y transitiva.

La idea: la transitiva se obtiene multiplicando las dos igualdades y cancelando un factor que no es cero, lo que en $\mathbb{Z}$ se puede hacer porque no hay divisores de cero.

**Demostración · [Proposición 4.2](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-equivalencia).** Reflexiva: $ab=ba$. Simétrica: si $ad=bc$, entonces $cb=da$. Transitiva: si $ad=bc$ y $cf=de$, multiplicando la primera por $f$ y usando la segunda, $adf=bcf=bde$, es decir, $d\,(af-be)=0$. Como $d\ne0$, el [corolario de integridad del capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) da $af=be$: $(a,b)\sim(e,f)$. $\blacksquare$

∎

La hipótesis $d\ne0$ es imprescindible, y por eso se excluyen los pares con segundo término 0. Si se permitieran, $(1,1)\sim(0,0)$ y $(0,0)\sim(2,1)$, pero $(1,1)\not\sim(2,1)$: todo sería equivalente a $(0,0)$ y la transitiva se rompería. Es el ejercicio del capítulo 6 de Lógica y conjuntos, y es la razón matemática de que no se divida entre cero.

**Definición 4.3** (los números racionales). Un **número racional** (*rational number*) es una clase de equivalencia de $\sim$. El conjunto de los racionales es el cociente

$$
\mathbb{Q}=\big(\mathbb{Z}\times(\mathbb{Z}\setminus\{0\})\big)/{\sim},
$$

y la clase del par $(a,b)$ se escribe $\frac ab$ o $a/b$. El entero $a$ es el **numerador** (*numerator*) y $b$, el **denominador** (*denominator*) de ese representante.

Ejemplo: $\frac34=\frac68=\frac{-9}{-12}$ es un solo racional. Contraejemplo: $\frac12\ne\frac21$.

Hay una forma de ver las clases que convierte la definición en geometría. Dibuja cada par $(a,b)$ como el punto de coordenadas $(b,a)$, con el denominador en el eje horizontal y el numerador en el vertical. La condición $ad=bc$ dice que $(b,a)$ y $(d,c)$ están sobre la misma recta que pasa por el origen: las dos rectas tienen pendiente $a/b=c/d$. Cada racional es una recta por el origen, y sus representantes son los puntos de coordenadas enteras sobre ella. La recta vertical, la del denominador 0, está prohibida.

*Diagrama: **Cada fracción es una recta por el origen.** Una cuadrícula con el denominador $b$ en el eje horizontal, de $-6$ a $6$, y el numerador $a$ en el vertical, de $-4$ a $4$. Tres rectas por el origen: la de pendiente $\frac12$ pasa por $(2,1)$, $(4,2)$, $(6,3)$ y, del otro lado, por $(-2,-1)$, $(-4,-2)$ y $(-6,-3)$; la de pendiente $\frac{-2}{3}$ pasa por $(3,-2)$, $(-3,2)$, $(6,-4)$ y $(-6,4)$; la de pendiente 2 pasa por $(1,2)$, $(2,4)$, $(-1,-2)$ y $(-2,-4)$. En cada recta, el punto con denominador positivo más cercano al origen va con un círculo: es la forma irreducible. El eje vertical, el de denominador 0, va tachado.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-1))

> **Laboratorio interactivo: Fracciones iguales en una recta: marca (p, q) en la cuadrícula**
>
> Toca un punto de la cuadrícula o usa los deslizadores para elegir el numerador $p$ y el denominador $q$. El laboratorio dibuja la recta por el origen que pasa por ese punto y enciende todos los puntos enteros que hay sobre ella en la ventana: son las fracciones equivalentes a $p/q$. La lectura las lista, dice cuál es la forma irreducible y compara con el punto marcado antes, con la prueba cruzada $p\,q'=q\,p'$. Los puntos de la columna $q=0$ no se pueden marcar.
>
> Toca un punto de la cuadrícula o mueve los deslizadores. La columna q = 0 no se puede marcar. El punto anterior queda como un aro naranja para comparar.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/04-racionales.html#04-lab-3

Entre todos los representantes hay uno preferido, el que la escuela llama «fracción simplificada». Que exista y sea único es la fracción análoga a la forma canónica de los enteros, y usa la aritmética de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html): el máximo común divisor $\gcd(a,b)$ y el lema de Euclides (si $q$ divide a $pq'$ y $\gcd(q,p)=1$, entonces $q$ divide a $q'$).

**Proposición 4.4** (forma irreducible). Cada racional tiene exactamente un representante $(p,q)$ con $q\ge1$ y $\gcd(p,q)=1$. Se llama su **forma irreducible** o fracción en **términos mínimos** (*lowest terms*).

La idea: se divide por el máximo común divisor; si hubiera dos formas irreducibles, cada denominador dividiría al otro.

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-irreducible).** Existencia. Sea $(a,b)$ un representante. Si $b<0$, cambiamos a $(-a,-b)$, equivalente porque $a(-b)=b(-a)$. Con $b\ge1$, sea $g=\gcd(a,b)\ge1$ y $p=a/g$, $q=b/g$. Entonces $q\ge1$, $\gcd(p,q)=1$ y $(p,q)\sim(a,b)$, porque $pb=\frac{ab}{g}=qa$.

Unicidad. Si $(p,q)$ y $(p',q')$ son irreducibles y equivalentes, $pq'=qp'$. Entonces $q$ divide a $pq'$ y $\gcd(q,p)=1$, así que, por el lema de Euclides, $q$ divide a $q'$. Por simetría, $q'$ divide a $q$, y como los dos son positivos, $q=q'$. Cancelando $q\ne0$ en $pq'=qp'$, queda $p=p'$. $\blacksquare$

∎

Así, la fracción $\frac{84}{-126}$ tiene la forma irreducible $\frac{-2}{3}$: se cambia el signo para que el denominador sea positivo y se divide entre $\gcd(84,126)=42$. Los programas que calculan con fracciones guardan siempre esa forma, como se verá al final del capítulo.

Los enteros están dentro de los racionales: el entero $n$ se identifica con $\frac n1$. Esa función es inyectiva, porque $\frac m1=\frac n1$ quiere decir $m\cdot1=1\cdot n$, y respeta la suma y el producto que se definen a continuación.

## Operaciones y propiedades: el cuerpo de los racionales

Las operaciones salen, otra vez, de lo que **debería** pasar:

**Definición 4.5** (suma y producto de racionales). Para $\frac ab,\frac cd\in\mathbb{Q}$,

$$
\frac ab+\frac cd=\frac{ad+bc}{bd},\qquad\qquad \frac ab\cdot\frac cd=\frac{ac}{bd}.\tag{4.2}
$$

Los denominadores de los resultados no son cero, porque $b\ne0$ y $d\ne0$ implican $bd\ne0$, otra vez por la ausencia de divisores de cero en $\mathbb{Z}$. Como en el capítulo 3, la definición usa representantes, y hay que ver que el resultado no depende de ellos.

**Teorema 4.6** (la suma y el producto están bien definidos). Si $(a,b)\sim(a',b')$ y $(c,d)\sim(c',d')$, entonces $(ad+bc,\ bd)\sim(a'd'+b'c',\ b'd')$ y $(ac,\ bd)\sim(a'c',\ b'd')$.

La idea: se cambia un representante a la vez y se usa $ab'=ba'$ para pasar de uno al otro.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-bien-definidas).** Las hipótesis son $ab'=ba'$ y $cd'=dc'$. Para el producto: $(ac)(b'd')=(ab')(cd')=(ba')(dc')=(bd)(a'c')$. Para la suma, cambiando solo el primer racional, hay que ver $(ad+bc)\,b'd=(a'd+b'c)\,bd$. El lado izquierdo es $ab'd^2+bb'cd$ y el derecho es $a'bd^2+bb'cd$; son iguales porque $ab'=a'b$. Cambiar el segundo es lo mismo con los papeles cambiados, porque la fórmula de la suma es simétrica, y la transitiva encadena los dos cambios. $\blacksquare$

∎

**Ejemplo 4.7** (sumar con otros representantes). $\frac12+\frac13=\frac{1\cdot3+2\cdot1}{2\cdot3}=\frac56$. Con los representantes $(2,4)$ y $(-3,-9)$: $\frac{2\cdot(-9)+4\cdot(-3)}{4\cdot(-9)}=\frac{-30}{-36}$, y $(-30)\cdot6=-180=(-36)\cdot5$, así que también es $\frac56$.

La regla que muchos estudiantes prueban primero, «numerador con numerador y denominador con denominador», da la **mediante** (*mediant*) $\frac{a+c}{b+d}$, y no está bien definida: $\frac12$ y $\frac24$ son el mismo racional, pero sus mediantes con $\frac13$ son $\frac25$ y $\frac37$, distintas. El capítulo 6 de Lógica y conjuntos la usa como ejemplo de regla que depende de los representantes. Como operación entre racionales no sirve; como operación entre **pares** va a ser la herramienta central de la densidad y del árbol de Stern-Brocot, al final del capítulo.

Las propiedades de la suma y el producto son las del anillo de los enteros, más una que los enteros no tienen. La lista completa tiene nombre.

**Definición 4.8** (cuerpo). Un **cuerpo** (*field*) es un anillo conmutativo con unidad, con $1\ne0$, en el que todo elemento $x\ne0$ tiene un **inverso** (*multiplicative inverse*) $x^{-1}$, es decir, un elemento con $x\cdot x^{-1}=1$.

Ejemplo: $\mathbb{Q}$, como se demuestra enseguida. Contraejemplo: $\mathbb{Z}$ es un anillo pero no un cuerpo, porque el 2 no tiene inverso: $2y=1$ no tiene solución entera. Los enteros módulo un primo $p$ sí son un cuerpo, como se ve en el [capítulo de congruencias de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html); los cuerpos en abstracto son del curso de [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html).

**Teorema 4.9** (los racionales forman un cuerpo). $\mathbb{Q}$, con las operaciones de [(4.2)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-operaciones), el cero $\frac01$, la unidad $\frac11$ y el opuesto $-\frac ab=\frac{-a}{b}$, es un cuerpo. El inverso de $\frac ab\ne0$ es $\frac ba$.

La idea: los axiomas de anillo se reducen, con representantes, a los de $\mathbb{Z}$; el inverso es dar vuelta la fracción.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-cuerpo).** Por el [Teorema 4.6](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-bien-definidas) se comprueba con representantes. Neutro: $\frac ab+\frac01=\frac{a\cdot1+b\cdot0}{b}=\frac ab$. Opuesto: $\frac ab+\frac{-a}{b}=\frac{ab-ba}{b^2}=\frac0{b^2}=\frac01$, porque $0\cdot1=b^2\cdot0$. Distributiva:

$$
\frac ab\Big(\frac cd+\frac ef\Big)=\frac{a(cf+de)}{bdf}\qquad\text{y}\qquad \frac{ac}{bd}+\frac{ae}{bf}=\frac{acbf+bdae}{b^2df}=\frac{b\,a(cf+de)}{b\cdot bdf},
$$

que son el mismo racional (se cancela $b$ en el segundo: $(bx,\ by)\sim(x,y)$ siempre). Las asociativas y conmutativas son cuentas parecidas. $1\ne0$ porque $1\cdot1\ne1\cdot0$. Inverso: $\frac ab\ne\frac01$ quiere decir $a\cdot1\ne b\cdot0$, es decir, $a\ne0$; entonces $(b,a)$ es un par permitido y $\frac ab\cdot\frac ba=\frac{ab}{ba}=\frac11$. $\blacksquare$

∎

Con el inverso, la división existe: $x\div y=x\cdot y^{-1}$ para $y\ne0$. La ecuación del reparto, $4x=3$, tiene la solución única $x=\frac34$, y en general $ax=b$ con $a\ne0$ tiene la solución $x=a^{-1}b$. Cada ampliación del curso resuelve una ecuación que la anterior no podía.

*Diagrama: **La escalera de los sistemas numéricos.** Cinco cajas, una dentro de otra: $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$ y $\mathbb{C}$. En el borde de cada caja, la ecuación que obligó a construirla: $x+5=3$ para $\mathbb{Z}$, $4x=3$ para $\mathbb{Q}$, $x^2=2$ para $\mathbb{R}$ y $x^2=-1$ para $\mathbb{C}$. Las tres primeras cajas, ya construidas, van en color; $\mathbb{R}$ y $\mathbb{C}$, en gris, con el capítulo donde se construyen.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-2))

## El orden y la densidad: entre dos fracciones siempre hay otra

Para comparar $\frac34$ con $\frac57$, la escuela cruza: $3\cdot7=21$ y $4\cdot5=20$, y como $21>20$, $\frac34>\frac57$. Cruzar funciona si los denominadores son positivos, y todo racional tiene un representante así.

**Definición 4.10** (orden de los racionales). Un racional es **positivo** si tiene un representante $(a,b)$ con $a>0$ y $b>0$. Para $x,y\in\mathbb{Q}$, $x<y$ si $y-x$ es positivo. Con representantes de denominador positivo, $\frac ab<\frac cd$ si y solo si $ad<bc$.

La última frase es una cuenta: con $b,d>0$, $\frac cd-\frac ab=\frac{bc-ad}{bd}$, y como $bd>0$, ese racional es positivo exactamente cuando $bc-ad>0$. Que la definición no depende del representante elegido es el ejercicio 5.

**Teorema 4.11** (cuerpo ordenado). Los racionales positivos cumplen la tricotomía (cada racional es positivo, cero o su opuesto es positivo, y solo una de las tres) y son cerrados bajo la suma y el producto. Por eso $\mathbb{Q}$ es un **cuerpo ordenado** (*ordered field*), y su orden extiende al de $\mathbb{Z}$.

**Demostración · [Teorema 4.11](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-orden).** Tomemos el representante con denominador positivo, $\frac ab$ con $b\ge1$. Por la tricotomía de $\mathbb{Z}$, $a>0$, $a=0$ o $a<0$, y entonces el racional es positivo, cero o tiene opuesto $\frac{-a}{b}$ positivo; esto no depende del representante elegido con $b\ge1$, porque dos de ellos, $(a,b)$ y $(a',b')$, cumplen $ab'=ba'$ con $b,b'>0$, y así $a$ y $a'$ tienen el mismo signo. Si $\frac ab$ y $\frac cd$ son positivos con $a,b,c,d>0$, la suma $\frac{ad+bc}{bd}$ y el producto $\frac{ac}{bd}$ tienen numerador y denominador positivos. Para enteros, $\frac m1<\frac n1$ si y solo si $m\cdot1<1\cdot n$. $\blacksquare$

∎

Todas las reglas de las desigualdades del capítulo 3 (sumar a los dos lados, multiplicar por un positivo, invertir al multiplicar por un negativo) valen igual en $\mathbb{Q}$, con las mismas demostraciones, porque solo usaban los axiomas de anillo y las propiedades de los positivos. Y hay una más: si $0<x<y$, entonces $0<y^{-1}<x^{-1}$.

Ahora la diferencia grande con los enteros. En $\mathbb{Z}$, después del 3 viene el 4 y no hay nada en medio: cada entero tiene un **siguiente**. En $\mathbb{Q}$ no hay siguiente para nadie: se dice que los racionales son **densos** (*dense*).

**Teorema 4.12** (densidad de los racionales). Si $x,y\in\mathbb{Q}$ y $x<y$, entonces $x<\frac{x+y}2<y$. Además, si $x=\frac ab$ e $y=\frac cd$ con $b,d>0$, la mediante cumple $\frac ab<\frac{a+c}{b+d}<\frac cd$.

La idea: el promedio está a mitad de camino; la mediante es la proporción de juntar las dos recetas, y queda entre las dos.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-densidad).** Como $x<y$, sumando $x$ a los dos lados, $2x<x+y$; sumando $y$, $x+y<2y$. Multiplicando por $\frac12>0$ queda $x<\frac{x+y}2<y$. Para la mediante, la hipótesis es $ad<bc$. Entonces

$$
\frac{a+c}{b+d}-\frac ab=\frac{b(a+c)-a(b+d)}{b(b+d)}=\frac{bc-ad}{b(b+d)}>0,
$$

y del mismo modo $\frac cd-\frac{a+c}{b+d}=\frac{bc-ad}{d(b+d)}>0$. $\blacksquare$

∎

**Corolario 4.13** (infinitos entre dos). Entre dos racionales distintos hay infinitos racionales. En particular, ningún racional tiene un siguiente.

**Demostración · [Corolario 4.13](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-infinitos).** Si entre $x<y$ hubiera solo una cantidad finita, sea $z$ el menor de ellos, o $z=y$ si no hay ninguno: el promedio de $x$ y $z$ estaría entre $x$ y $y$ y sería menor que $z$, una contradicción. Si $y$ fuera el siguiente de $x$, el promedio estaría en medio. $\blacksquare$

∎

Una propiedad más, que en los racionales es fácil y en los reales será un teorema importante: para todo racional $x$ hay un natural $n$ con $n>x$. Si $x=\frac ab$ con $b\ge1$, basta $n=|a|+1$, porque $\frac ab\le|a|<|a|+1$. Es la **propiedad arquimediana** (*Archimedean property*), y su versión para los reales, que necesita el axioma del supremo, está en el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html).

*Diagrama: **Discreto contra denso.** Arriba, la recta de los enteros de $-2$ a $2$: cinco puntos con huecos de una unidad, y entre el 0 y el 1 no hay nada. Abajo, tres acercamientos sucesivos a los racionales. Primero el tramo de 0 a 1 con las fracciones de denominador hasta 4: $0$, $\frac14$, $\frac13$, $\frac12$, $\frac23$, $\frac34$, $1$. Después, el tramo entre $\frac13$ y $\frac12$ ampliado, donde aparecen $\frac25$, $\frac37$ y $\frac38$. Por último, el tramo entre $\frac25$ y $\frac12$, con $\frac37$, $\frac49$ y $\frac5{12}$. Unas líneas unen cada tramo con su ampliación: a cada acercamiento aparecen fracciones nuevas.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-3))

> **Laboratorio interactivo: Acércate a la recta: siempre aparecen más fracciones**
>
> La recta muestra un tramo entre dos fracciones, con todas las fracciones de denominador hasta $N$ que caen dentro; las de denominador pequeño tienen marcas más altas. Sube $N$ y mira aparecer fracciones nuevas. Elige un hueco entre dos marcas vecinas con el deslizador «hueco» (o tocándolo) y pulsa «Acercar»: el tramo se amplía y, al subir $N$, vuelve a llenarse. La lectura dice cuántas fracciones hay a la vista, cuál es la más simple del tramo y la mediante de los dos extremos, que siempre está entre ellos.
>
> Toca un hueco entre dos marcas para elegirlo, o usa el deslizador «hueco». Sube N para llenar el tramo y pulsa «Acercar» para ampliar el hueco elegido.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/04-racionales.html#04-lab-1

Densos, sin embargo, no quiere decir sin huecos. Entre las fracciones hay puntos de la recta que no son fracciones, como la diagonal de un cuadrado de lado 1, y el [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) lo demuestra. La recta racional está en todas partes y, aun así, está llena de agujeros.

## Decimales finitos y periódicos son exactamente los racionales

Divide 1 entre 7 a mano. El primer paso: 10 entre 7 da 1 y sobran 3. Luego 30 entre 7 da 4 y sobran 2; 20 entre 7 da 2 y sobran 6; luego 60 da 8 y sobran 4; 40 da 5 y sobran 5; 50 da 7 y sobra 1. Y con resto 1 estamos de nuevo al principio: las cifras $142857$ se van a repetir para siempre. ¿Pasa siempre? Sí, y la razón es el **principio del palomar** (*pigeonhole principle*).

Primero, qué hace exactamente la división larga. Para $0\le p<q$, sea $r_0=p$; en cada paso se divide $10\,r_n$ entre $q$ con resto (la división con resto del [capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html)):

$$
10\,r_n=q\,d_{n+1}+r_{n+1},\qquad 0\le r_{n+1}<q.\tag{4.3}
$$

La cifra $d_{n+1}$ está entre 0 y 9, porque $10\,r_n<10\,q$.

**Lema 4.14** (lo que dice la división larga). Para todo $n\in\mathbb{N}$,

$$
\frac pq=\frac{d_1}{10}+\frac{d_2}{10^2}+\dots+\frac{d_n}{10^n}+\frac{r_n}{q\cdot10^n}.
$$

En particular, el decimal $0{,}d_1d_2\dots d_n$ aproxima a $\frac pq$ por defecto con un error menor que $\frac1{10^n}$.

**Demostración · [Lema 4.14](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-division-larga).** Por inducción en $n$. Con $n=0$ dice $\frac pq=\frac{r_0}{q}$, cierto. Si vale para $n$, por [(4.3)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-paso), $\frac{r_n}{q\,10^n}=\frac{q\,d_{n+1}+r_{n+1}}{q\,10^{n+1}}=\frac{d_{n+1}}{10^{n+1}}+\frac{r_{n+1}}{q\,10^{n+1}}$, que da la igualdad para $n+1$. El error es $\frac{r_n}{q\,10^n}$, que está entre 0 y $\frac1{10^n}$ porque $0\le r_n<q$. $\blacksquare$

∎

Este lema no habla de sumas infinitas: es una igualdad exacta entre racionales para cada $n$. Qué significa una expresión decimal **infinita** como número real, y por qué $0{,}999\ldots=1$, es del [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html). Aquí la pregunta es sobre la sucesión de cifras que fabrica el algoritmo.

**Teorema 4.15** (los decimales de una fracción). Sea $\frac pq$ con $0\le p<q$ y $\gcd(p,q)=1$. La sucesión de cifras $d_1,d_2,\dots$ de la división larga es **periódica a partir de algún lugar**: existen $i\ge0$ y $k\ge1$ con $d_{n+k}=d_n$ para todo $n>i$, y se puede tomar $i+k\le q$. Además, el decimal es **finito** (todas las cifras son 0 a partir de algún lugar) si y solo si $q$ no tiene más factores primos que 2 y 5.

La idea: los restos solo pueden tomar $q$ valores, así que alguno se repite, y desde ahí la cuenta se repite igual porque cada paso depende solo del resto anterior.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-periodico).** Los restos $r_0,r_1,\dots,r_q$ son $q+1$ números en $\{0,1,\dots,q-1\}$, así que, por el principio del palomar, hay dos iguales: $r_i=r_{i+k}$ con $k\ge1$ e $i+k\le q$. Por [(4.3)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-paso), el resto $r_n$ determina $d_{n+1}$ y $r_{n+1}$; por inducción, $r_{n+k}=r_n$ y $d_{n+1+k}=d_{n+1}$ para todo $n\ge i$.

Si algún resto es 0, todos los siguientes son 0 y el decimal es finito. Supón que $r_n=0$; por el [Lema 4.14](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-division-larga), $\frac pq=\frac D{10^n}$ con $D$ entero, es decir, $p\cdot10^n=qD$. Entonces $q$ divide a $p\cdot10^n$ y, como $\gcd(q,p)=1$, divide a $10^n=2^n5^n$: por el teorema fundamental de la aritmética, $q=2^\alpha5^\beta$. Recíprocamente, si $q=2^\alpha5^\beta$ y $n=\max(\alpha,\beta)$, entonces $q$ divide a $10^n$ y $\frac pq=\frac N{10^n}$ con $N$ entero. El lema da $\frac{r_n}{q\,10^n}=\frac{N-D}{10^n}$, con $D=d_1d_2\dots d_n$ leído como entero; así $\frac{r_n}q=N-D$ es un entero entre 0 y 1, sin llegar a 1: es 0, y $r_n=0$. $\blacksquare$

∎

El bloque que se repite es el **periodo** (*repetend*) y las cifras anteriores, el **anteperiodo**. Se escribe el periodo entre paréntesis o con una barra: $\frac17=0{,}(142857)$, $\frac16=0{,}1(6)$, $\frac38=0{,}375$. Para una fracción mayor que 1 o negativa, se separa la parte entera y el signo: $\frac{-7}{3}=-2{,}(3)$.

*Diagrama: **El ciclo de restos de 1/7.** Seis círculos dispuestos en un anillo, con los restos posibles distintos de 0 en el orden en que aparecen: 1, 3, 2, 6, 4, 5. Cada flecha va de un resto al siguiente y lleva la cifra que produce ese paso: de 1 a 3 sale el 1, de 3 a 2 el 4, de 2 a 6 el 2, de 6 a 4 el 8, de 4 a 5 el 5 y de 5 vuelve a 1 con el 7. Recorrer el anillo una vez escribe el periodo 142857. En el centro, la regla de cada paso: $10\,r=7\,d+r'$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-4))

> **Laboratorio interactivo: Periodo de un decimal: mira la división larga repetir el ciclo de restos**
>
> Elige el numerador $p$ y el denominador $q$. El laboratorio hace la división larga paso a paso («Siguiente paso» o «Hasta el ciclo»): cada resto se marca sobre un reloj de $q$ posiciones y una línea une cada resto con el siguiente. Cuando un resto se repite, el ciclo se pinta de otro color y la lectura escribe el decimal con su anteperiodo y su periodo, y en qué paso se repitió el resto. Prueba $q=7$, $q=13$, $q=12$ y $q=40$, y compara los largos de los periodos.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/04-racionales.html#04-lab-2

Falta el camino de vuelta: dado un decimal periódico, encontrar la fracción. El truco escolar es multiplicar por potencias de 10 para alinear los periodos y restar. Con $x=0{,}1272727\ldots$:

$$
\begin{aligned}
1000\,x&=127{,}272727\ldots\\
10\,x&=1{,}272727\ldots\\
990\,x&=126,
\end{aligned}
$$

así que $x=\frac{126}{990}=\frac7{55}$. Pero la resta de dos expresiones infinitas es justo lo que todavía no está justificado. La versión rigurosa da la fracción directamente y comprueba que la división larga la devuelve.

**Proposición 4.16** (de periódico a fracción). Sean $a_1\dots a_m$ (el anteperiodo, $m\ge0$ cifras) y $b_1\dots b_k$ (el periodo, $k\ge1$ cifras, no todas 9), y sean $A$ y $B$ los enteros que forman. La división larga del racional

$$
x=\frac{A\,(10^k-1)+B}{10^m\,(10^k-1)}\tag{4.4}
$$

produce exactamente las cifras $0{,}a_1\dots a_m\,b_1\dots b_k\,b_1\dots b_k\dots$

La idea: el racional $y=\frac B{10^k-1}$ cumple $10^k\,y=B+y$; correr la coma $k$ lugares devuelve las mismas cifras $B$ y otra vez $y$, y eso es un periodo.

**Demostración · [Proposición 4.16](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-reciproco).** Por el [Lema 4.14](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-division-larga), $10^n\,x=D_n+\frac{r_n}{q}$ con $D_n$ el entero $d_1\dots d_n$ y $0\le\frac{r_n}q<1$; así $D_n$ es la parte entera de $10^nx$, y las cifras de cualquier racional entre 0 y 1 quedan determinadas por las partes enteras de $10^nx$. Sea $y=\frac B{10^k-1}$. Como $B<10^k-1$, es $0\le y<1$, y $10^k\,y=B+y$. Entonces la parte entera de $10^k y$ es $B$: las primeras $k$ cifras de $y$ son las de $B$, completadas con ceros a la izquierda; y como después de esas $k$ cifras lo que queda es otra vez $y$, por inducción las cifras de $y$ son $B$ repetido. Por último, [(4.4)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-reciproco) es $x=\frac{A+y}{10^m}$: las primeras $m$ cifras de $x$ son las de $A$ y las siguientes son las de $y$. $\blacksquare$

∎

Con $x=0{,}1(27)$: $A=1$, $m=1$, $B=27$, $k=2$, y $x=\frac{1\cdot99+27}{10\cdot99}=\frac{126}{990}=\frac7{55}$, lo mismo que con el truco. El caso excluido, el periodo formado solo por nueves, es el de $0{,}999\ldots$: la fórmula daría $y=1$, y ninguna división larga produce infinitos nueves, porque el resto tendría que valer $q$. Ese caso es del capítulo 9.

*Diagrama: **El truco de restar para borrar el periodo.** Dos filas de casillas, una cifra por casilla, alineadas por la coma. Arriba, $1000x=127{,}272727\ldots$; abajo, $10x=1{,}272727\ldots$. Las colas periódicas $272727\ldots$ de las dos filas van en el mismo color y quedan una debajo de la otra, cifra con cifra. Una línea de resta debajo da $990x=126$, sin cola. A la derecha, la fórmula general: multiplicar por $10^{m+k}$ y por $10^m$, con $m$ cifras de anteperiodo y $k$ de periodo, y restar.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-5))

> **Laboratorio interactivo: Del periódico a la fracción, paso a paso**
>
> Escribe la parte entera, el anteperiodo y el periodo (por ejemplo, 0, 1 y 27 para $0{,}1272727\ldots$). El laboratorio dibuja las dos filas multiplicadas por $10^{m+k}$ y por $10^m$, con las colas periódicas alineadas, hace la resta, simplifica la fracción con el máximo común divisor y, para comprobar, hace la división larga de la fracción obtenida y muestra que devuelve las mismas cifras. Prueba también con periodo 9.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/04-racionales.html#04-lab-4

¿Cuánto mide el periodo? En la división de $\frac17$ el periodo tiene 6 cifras, el máximo posible con 6 restos no nulos. Para $\frac1{13}=0{,}(076923)$ también son 6, aunque había 12 restos disponibles. Hay una regla.

**Proposición 4.17** (el largo del periodo de 1/q). Sea $q$ un primo distinto de 2 y de 5. El decimal de $\frac1q$ es periódico desde la primera cifra, y su periodo tiene $k$ cifras, donde $k$ es el menor entero $\ge1$ con $10^k\equiv1\pmod q$. Además, $k$ divide a $q-1$.

La idea: el resto del paso $n$ es $10^n$ módulo $q$; el periodo se cierra cuando una potencia de 10 vuelve a dar resto 1, y el pequeño teorema de Fermat dice que $10^{q-1}$ lo da.

**Demostración · [Proposición 4.17](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-periodo).** Por [(4.3)](https://aaramirez.github.io/mate-numeros/04-racionales.html#eq:c04-paso) y por inducción, $r_n\equiv10^n\pmod q$, y como $0\le r_n<q$, $r_n$ es el resto de $10^n$ al dividir entre $q$. Si $r_i=r_j$ con $i<j$, entonces $q$ divide a $10^i(10^{j-i}-1)$ y, como $q$ es primo y no divide a 10, divide a $10^{j-i}-1$: $r_{j-i}=1=r_0$. Así que el primer resto que se repite es $r_0$, el periodo empieza en la primera cifra y su largo es el menor $k\ge1$ con $10^k\equiv1\pmod q$. Por el pequeño teorema de Fermat, del [capítulo de congruencias de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html), $10^{q-1}\equiv1\pmod q$. Divide $q-1=sk+t$ con $0\le t<k$; entonces $10^t\cdot(10^k)^s\equiv1$ y, como $10^k\equiv1$, $10^t\equiv1\pmod q$. Si fuera $t\ge1$, contradiría que $k$ es el menor; luego $t=0$ y $k$ divide a $q-1$. $\blacksquare$

∎

### Práctica (en la terminal): Decimales periódicos con Fraction y SymPy

Vas a convertir decimales periódicos en fracciones con la fórmula de la [Proposición 4.16](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-reciproco) y a medir el periodo de $\frac1q$ para varios primos. La clase `fractions.Fraction` de la biblioteca estándar de Python guarda cada racional en su forma irreducible, y `n_order(10, q)` de **SymPy** calcula el menor $k$ con $10^k\equiv1\pmod q$. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `periodos.py` dentro de `numeros`.

```
"""Decimales periódicos y fracciones, con fractions.Fraction y SymPy.

Uso: python periodos.py
"""
from fractions import Fraction
from sympy import primerange
from sympy.ntheory import n_order

def periodico_a_fraccion(entero, ante, periodo):
    """El número entero,ante(periodo): 2,4(3) es periodico_a_fraccion("2", "4", "3")."""
    m, k = len(ante), len(periodo)
    A = int(entero + ante)                 # las cifras antes del periodo, sin la coma
    B = int(entero + ante + periodo)       # las mismas, seguidas de un periodo
    return Fraction(B - A, 10 ** m * (10 ** k - 1))   # (10^(m+k) x - 10^m x) / (10^(m+k) - 10^m)

def division_larga(p, q, cifras):
    """Las primeras cifras decimales de p/q (0 <= p < q) y los restos de cada paso."""
    salida, restos, r = [], [], p
    for _ in range(cifras):
        restos.append(r)
        salida.append(str(10 * r // q))
        r = 10 * r % q
    return "".join(salida), restos

def periodo(q):
    """Largo del periodo de 1/q, con q coprimo con 10: pasos hasta que el resto vuelve a 1."""
    r, pasos = 10 % q, 1
    while r != 1:
        r, pasos = 10 * r % q, pasos + 1
    return pasos

for e, a, p in [("0", "1", "27"), ("0", "", "142857"), ("2", "4", "3"), ("0", "", "9")]:
    x = periodico_a_fraccion(e, a, p)
    print("%s,%s(%s) = %s" % (e, a, p, x))

cifras, restos = division_larga(1, 7, 12)
print("1/7 = 0,%s...  restos: %s" % (cifras, restos))

print(" q  periodo  (q-1)/periodo  n_order(10, q)")
for q in primerange(3, 60):
    if q == 5:
        continue
    L = periodo(q)
    assert L == n_order(10, q) and (q - 1) % L == 0
    print("%2d  %7d  %13d  %14d" % (q, L, (q - 1) // L, n_order(10, q)))
```

2. Córrelo:

```
# Windows
python periodos.py

# macOS y Linux
python3 periodos.py
```

En esta máquina, la salida fue:

```
0,1(27) = 7/55
0,(142857) = 1/7
2,4(3) = 73/30
0,(9) = 1
1/7 = 0,142857142857...  restos: [1, 3, 2, 6, 4, 5, 1, 3, 2, 6, 4, 5]
 q  periodo  (q-1)/periodo  n_order(10, q)
 3        1              2               1
 7        6              1               6
11        2              5               2
13        6              2               6
17       16              1              16
19       18              1              18
23       22              1              22
29       28              1              28
31       15              2              15
37        3             12               3
41        5              8               5
43       21              2              21
47       46              1              46
53       13              4              13
59       58              1              58
```

**Qué observar:** `Fraction` simplifica sola: $\frac{126}{990}$ sale como `7/55`, la forma irreducible de la [Proposición 4.4](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-irreducible). La fórmula aplicada a $0{,}(9)$ da `1`, el caso que la proposición excluye. Los restos de $\frac17$ recorren 1, 3, 2, 6, 4, 5 y vuelven a 1, el anillo de la figura. En la tabla, el periodo divide a $q-1$ en todos los casos (la tercera columna es siempre entera) y coincide con `n_order(10, q)`: unas veces es $q-1$, como en 7, 17 y 19, y otras es mucho menor, como el 3 de $\frac1{37}=0{,}(027)$.

## Los racionales son numerables (con la cardinalidad de Lógica y conjuntos)

Los racionales están en todas partes de la recta: entre dos cualesquiera hay infinitos. Parecería que tienen que ser «muchos más» que los naturales, que están aislados y separados por huecos de una unidad. No lo son: son **numerables** (*countable*), se pueden poner en una lista. En el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html) se demuestra que $|\mathbb{Q}|=|\mathbb{N}|$ con una sobreyección desde los pares de enteros. Con la forma irreducible hay una prueba todavía más corta.

**Teorema 4.18** (los racionales son numerables). La función $f\colon\mathbb{Q}\to\mathbb{N}$ que a la forma irreducible $\frac pq$ le asigna

$$
f\Big(\frac pq\Big)=2^{|p|}\,3^{q}\,5^{s},\qquad s=\begin{cases}1&\text{si }p<0,\\0&\text{si }p\ge0,\end{cases}
$$

es inyectiva. Por lo tanto $\mathbb{Q}$ es numerable.

La idea: la forma irreducible da a cada racional un trío de naturales (tamaño del numerador, denominador y signo) que lo determina, y la factorización en primos guarda el trío en un solo número sin perder nada.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-numerable).** Si $f(\frac pq)=f(\frac{p'}{q'})$, por la unicidad de la factorización en primos (el teorema fundamental de la aritmética de Matemáticas discretas) los exponentes coinciden: $|p|=|p'|$, $q=q'$ y los dos tienen el mismo signo. Entonces $p=p'$, y como la forma irreducible es única ([Proposición 4.4](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-irreducible)), los racionales son iguales. Una función inyectiva hacia $\mathbb{N}$ dice que $\mathbb{Q}$ es a lo sumo numerable, por la caracterización del capítulo 9 de Lógica y conjuntos, y $\mathbb{Q}$ es infinito porque contiene a $\mathbb{N}$. $\blacksquare$

∎

Por ejemplo, $f(\frac{-2}{3})=2^2\cdot3^3\cdot5=540$ y $f(\frac12)=2\cdot3^2=18$. La función no es sobreyectiva (el 7 no es imagen de nadie), pero no hace falta: alcanza con no repetir. Si se quiere una lista sin huecos, basta recorrer los naturales en orden y anotar los racionales que van apareciendo como imagen.

Hay listas más elegantes. Si se recorren las fracciones positivas $\frac pq$ por diagonales, con $p+q=2$, luego $p+q=3$, y así, saltando las que no son irreducibles, cada racional positivo aparece una sola vez.

*Diagrama: **Una lista de los racionales positivos.** Una cuadrícula con $p$ de 1 a 5 en el eje horizontal y $q$ de 1 a 5 en el vertical; cada casilla tiene la fracción $\frac pq$. Las fracciones que no son irreducibles, como $\frac22$, $\frac24$, $\frac42$ y $\frac33$, van en gris. Una línea recorre las diagonales $p+q=2,3,4,5,6$ y numera solo las irreducibles: $\frac11$ es la 0; $\frac12$ y $\frac21$, la 1 y la 2; $\frac13$ y $\frac31$, la 3 y la 4; $\frac14$, $\frac23$, $\frac32$ y $\frac41$, de la 5 a la 8; $\frac15$ y $\frac51$, la 9 y la 10.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-6))

La paradoja aparente se disuelve al mirar la lista sobre la recta: salta de un lado a otro sin orden. Ninguna lista de los racionales puede recorrerlos de menor a mayor, porque no hay un siguiente (el [Corolario 4.13](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-infinitos)). Ser denso es una propiedad del orden; ser numerable, del tamaño. Son cosas distintas.

## El árbol de Stern-Brocot: todas las fracciones, una sola vez

La lista por diagonales tiene que saltarse las fracciones repetidas. ¿Existe una manera de **fabricar** las fracciones positivas, cada una una sola vez, ya simplificada y en su lugar en la recta? Existe, y usa la mediante, la «suma incorrecta» de los estudiantes.

Empieza con dos fracciones, $\frac01$ y $\frac10$. La segunda no es un racional, sino un marcador del infinito: un denominador 0 que solo sirve de extremo. Entre cada par de fracciones vecinas inserta su mediante. En la primera ronda aparece $\frac{0+1}{1+0}=\frac11$; en la segunda, $\frac12$ entre $\frac01$ y $\frac11$, y $\frac21$ entre $\frac11$ y $\frac10$; en la tercera, $\frac13$, $\frac23$, $\frac32$ y $\frac31$. Si cada fracción nueva cuelga de la más reciente de sus dos vecinas, se forma un árbol binario: el **árbol de Stern-Brocot** (*Stern–Brocot tree*). Lo describió el matemático alemán Moritz Stern en 1858 y, de forma independiente, el relojero francés Achille Brocot en 1861, que lo usaba para elegir engranajes con números de dientes pequeños cuya razón se acercara a una dada.

*Diagrama: **Las cuatro primeras filas del árbol de Stern-Brocot.** En la cima, $\frac11$, entre los extremos $\frac01$ y $\frac10$, dibujados en gris a los lados. Debajo, $\frac12$ y $\frac21$; luego $\frac13$, $\frac23$, $\frac32$ y $\frac31$; y en la cuarta fila, $\frac14$, $\frac25$, $\frac35$, $\frac34$, $\frac43$, $\frac53$, $\frac52$ y $\frac41$. Leídas de izquierda a derecha, las fracciones de cada fila, junto con las de las filas de arriba, quedan de menor a mayor. El camino de $\frac11$ a $\frac35$ va resaltado: izquierda, derecha, izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-7))

Todo descansa en una propiedad de las fracciones vecinas.

**Lema 4.19** (vecinas de Stern-Brocot). En cada ronda de la construcción, si $\frac ab$ y $\frac cd$ son vecinas, con $\frac ab$ a la izquierda, entonces $bc-ad=1$.

**Demostración · [Lema 4.19](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-vecinas).** Por inducción en las rondas. Al principio, $\frac01$ y $\frac10$ dan $1\cdot1-0\cdot0=1$. Si $\frac ab$ y $\frac cd$ son vecinas con $bc-ad=1$ y se inserta $\frac{a+c}{b+d}$, los dos nuevos pares de vecinas cumplen

$$
b(a+c)-a(b+d)=bc-ad=1\qquad\text{y}\qquad(b+d)\,c-(a+c)\,d=bc-ad=1.
$$

Los demás pares de vecinas no cambian. $\blacksquare$

∎

**Teorema 4.20** (Stern-Brocot). 1. Cada fracción del árbol está en forma irreducible.
2. En cada ronda, las fracciones están ordenadas de menor a mayor.
3. Cada racional positivo aparece en el árbol, y aparece una sola vez.

La idea de la parte (3): una fracción $\frac pq$ que todavía no apareció está atrapada entre dos vecinas, y la suma de los cuatro números de esas vecinas no puede superar $p+q$; como esa suma crece en cada ronda, la fracción tiene que aparecer en un número finito de pasos.

**Demostración · [Teorema 4.20](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-stern-brocot).** (1) Si $\frac mn$ aparece en una ronda, tiene una vecina $\frac ab$ a su izquierda, y por el lema $bm-an=1$. Todo divisor común de $m$ y $n$ divide a $bm-an=1$; luego $\gcd(m,n)=1$.

(2) En la primera ronda, $\frac01<\frac10$, con la convención de que $\frac10$ está por encima de todo. Al insertar la mediante entre dos vecinas ordenadas, queda estrictamente entre ellas por el [Teorema 4.12](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-densidad) (si la de la derecha es $\frac10$, la mediante $\frac{a+1}{b}$ es mayor que $\frac ab$). Por inducción, cada ronda está ordenada.

(3) Sea $\frac pq$ irreducible y positiva, y supón que no ha aparecido en alguna ronda. Por (2) está estrictamente entre dos vecinas $\frac ab<\frac pq<\frac cd$, lo que en enteros dice $bp-aq\ge1$ y $cq-dp\ge1$ (también si $\frac cd=\frac10$, porque entonces $cq-dp=q\ge1$). Entonces

$$
a+b+c+d\le(c+d)(bp-aq)+(a+b)(cq-dp)=(bc-ad)(p+q)=p+q,
$$

donde la igualdad del medio es una cuenta en la que se cancelan los términos cruzados, y la última usa el lema. En la ronda siguiente, o $\frac pq$ es la mediante $\frac{a+c}{b+d}$, o queda entre dos vecinas cuya suma de numeradores y denominadores es mayor que $a+b+c+d$, porque una de ellas es la mediante. Como esas sumas crecen y no pasan de $p+q$, después de un número finito de rondas $\frac pq$ es una mediante: aparece. Y aparece una sola vez, porque desde entonces está en la lista y las rondas siguientes solo insertan fracciones estrictamente entre vecinas, por (2). $\blacksquare$

∎

El teorema convierte cada racional positivo en un camino. Para encontrar $\frac pq$ se baja desde $\frac11$: si $\frac pq$ es menor que la fracción del nodo, a la izquierda (L); si es mayor, a la derecha (R). Es una **búsqueda binaria** (*binary search*) con fracciones, y termina siempre. Por ejemplo, $\frac35$ es LRL: menor que $\frac11$, mayor que $\frac12$ y menor que $\frac23$, cuya mediante con $\frac12$ es $\frac35$. Los largos de los tramos de letras iguales son los cocientes de la fracción continua de $\frac pq$, una forma de escribir un número que da muy buenas aproximaciones racionales y que presenta el [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html).

*Diagrama: **Las fracciones de 0 a 1, fila por fila.** Cinco filas, una por cada denominador máximo $n$ de 1 a 5, con las fracciones de $[0,1]$ de denominador hasta $n$ en orden, sobre una recta: la primera tiene $\frac01$ y $\frac11$; la quinta, $\frac01$, $\frac15$, $\frac14$, $\frac13$, $\frac25$, $\frac12$, $\frac35$, $\frac23$, $\frac34$, $\frac45$ y $\frac11$. Las fracciones nuevas de cada fila van resaltadas, y cada una es la mediante de sus dos vecinas de la fila anterior. Debajo de un par de vecinas, $\frac25$ y $\frac12$, la cuenta $5\cdot1-2\cdot2=1$, la propiedad de las vecinas.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/04-racionales.html#04-diagrama-8))

> **Laboratorio interactivo: Baja por Stern-Brocot hasta una fracción dada**
>
> Escribe una fracción positiva (por ejemplo $\frac{7}{5}$) y baja por el árbol con «Izquierda» y «Derecha». El dibujo muestra el tramo del árbol alrededor de donde estás, con el camino recorrido resaltado, y una recta con el intervalo entre las dos vecinas actuales, la mediante y la fracción buscada. La lectura dice el camino en letras L y R, si la fracción buscada sigue dentro del intervalo y, cuando la encuentras, en qué fila aparece. «Camino automático» la busca solo. Comprueba que la fracción aparece una sola vez: con cualquier otra elección, se sale del intervalo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/04-racionales.html#04-lab-5

> **En la práctica.** **Racionales exactos en el software.** Python trae `fractions.Fraction`, que guarda numerador y denominador en forma irreducible y opera sin redondeo; su método `limit_denominator(n)` devuelve la fracción con denominador a lo sumo $n$ más cercana a un número, el mismo problema que resolvía Brocot con sus engranajes. SymPy usa racionales exactos (`Rational`) en todos sus cálculos simbólicos. La biblioteca multimedia FFmpeg representa las bases de tiempo y las tasas de cuadros con una estructura `AVRational`, un par numerador y denominador, para que los tiempos de video y audio no acumulen errores de redondeo. Y en Lean 4 el tipo `Rat` es exactamente la forma irreducible de la [Proposición 4.4](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-irreducible): una estructura con un numerador entero `num`, un denominador natural `den`, una prueba de que `den` no es cero y otra de que son coprimos. Una curiosidad de diseño: en Lean, dividir entre cero da 0 por convención, porque toda función tiene que dar algún valor; los teoremas que importan llevan la hipótesis de que el divisor no es cero.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Decide si los pares son equivalentes: (a) $(6,-8)$ y $(-9,12)$; (b) $(2,3)$ y $(3,2)$; (c) $(0,5)$ y $(0,-7)$. Después, escribe la forma irreducible de $\frac{84}{-126}$ y de $\frac{-35}{-21}$.

**Pista.** Cruza: $ad=bc$. Para la forma irreducible, haz positivo el denominador y divide entre el máximo común divisor.

**Solución.** (a) Sí: $6\cdot12=72=(-8)(-9)$. (b) No: $4\ne9$. (c) Sí: $0\cdot(-7)=0=5\cdot0$. $\frac{84}{-126}=\frac{-84}{126}=\frac{-2}{3}$, porque $\gcd(84,126)=42$. $\frac{-35}{-21}=\frac{35}{21}=\frac53$.

**Ejercicio 4.2** ★☆☆. Calcula con las definiciones $\frac23+\frac{-5}{4}$, $\frac23\cdot\frac{-5}{4}$ y el inverso de $\frac{-6}{10}$, y da cada resultado en forma irreducible.

**Pista.** $\frac ab+\frac cd=\frac{ad+bc}{bd}$; el inverso de $\frac ab$ es $\frac ba$.

**Solución.** $\frac{2\cdot4+3\cdot(-5)}{12}=\frac{-7}{12}$. $\frac{-10}{12}=\frac{-5}{6}$. El inverso de $\frac{-6}{10}=\frac{-3}{5}$ es $\frac{5}{-3}=\frac{-5}{3}$; comprobación: $\frac{-3}{5}\cdot\frac{-5}{3}=\frac{15}{15}=1$.

**Ejercicio 4.3** ★☆☆. Escribe $0{,}3181818\ldots$ como fracción irreducible, con la [Proposición 4.16](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-reciproco), y escribe $\frac5{12}$ como decimal, señalando anteperiodo y periodo.

**Pista.** Anteperiodo 3 ($m=1$), periodo 18 ($k=2$). Para $\frac5{12}$, haz la división larga y mira cuándo se repite un resto.

**Solución.** $x=\frac{3\cdot99+18}{10\cdot99}=\frac{315}{990}=\frac7{22}$. $\frac5{12}=0{,}41666\ldots=0{,}41(6)$: anteperiodo 41 y periodo 6; los restos son 5, 2, 8, 8, … y el 8 se repite desde el tercer paso.

**Ejercicio 4.4** ★★☆. Encuentra tres racionales entre $\frac7{10}$ y $\frac57$ usando mediantes, y ordénalos. ¿Hay alguno con denominador menor que 17?

**Pista.** Calcula $5\cdot10-7\cdot7$: ¿qué dice el [Lema 4.19](https://aaramirez.github.io/mate-numeros/04-racionales.html#c04-vecinas)?

**Solución.** La mediante es $\frac{12}{17}$. Entre $\frac7{10}$ y $\frac{12}{17}$ está $\frac{19}{27}$, y entre $\frac{12}{17}$ y $\frac57$ está $\frac{17}{24}$. En orden: $\frac7{10}<\frac{19}{27}<\frac{12}{17}<\frac{17}{24}<\frac57$. Como $10\cdot5-7\cdot7=1$, las dos fracciones son vecinas en la construcción de Stern-Brocot, y la demostración de la parte (3) del teorema dice que toda fracción $\frac pq$ entre ellas cumple $p+q\ge7+10+5+7=29$; la mediante, con $12+17=29$, es la más simple, y ninguna fracción del intervalo tiene denominador menor que 17 (si $\frac pq<\frac57$, entonces $p<\frac57q$ y $p+q<\frac{12}7q$; con $q\le16$ eso es menos de $27{,}5$, menor que 29).

**Ejercicio 4.5** ★★☆. Demuestra que el orden de los racionales está bien definido: si $(a,b)\sim(a',b')$ con $b,b'>0$, y $d>0$, entonces $ad<bc$ si y solo si $a'd<b'c$.

**Pista.** Multiplica $ad<bc$ por $b'>0$ y usa $ab'=ba'$.

**Solución.** $ad<bc$ equivale a $ab'd<bb'c$ (multiplicar por $b'>0$ conserva y, por la tricotomía, también refleja la desigualdad). Como $ab'=ba'$, el lado izquierdo es $ba'd$, y queda $b\,(a'd)<b\,(b'c)$, que equivale a $a'd<b'c$ porque $b>0$.

**Ejercicio 4.6** ★★☆. Sin hacer la división, decide cuáles de estas fracciones tienen decimal finito y, en ese caso, cuántas cifras: $\frac7{80}$, $\frac{11}{30}$, $\frac3{125}$, $\frac{21}{14}$.

**Pista.** Primero simplifica. Con $q=2^\alpha5^\beta$, el decimal tiene $\max(\alpha,\beta)$ cifras.

**Solución.** $\frac7{80}$: $80=2^4\cdot5$, finito con 4 cifras, $0{,}0875$. $\frac{11}{30}$: $30=2\cdot3\cdot5$ tiene el factor 3, periódico: $0{,}3(6)$. $\frac3{125}$: $125=5^3$, finito con 3 cifras, $0{,}024$. $\frac{21}{14}=\frac32$: aunque 14 tiene el factor 7, la fracción simplificada tiene denominador 2, y es $1{,}5$. La hipótesis $\gcd(p,q)=1$ del teorema importa.

**Ejercicio 4.7** ★★☆. Encuentra el camino de $\frac75$ en el árbol de Stern-Brocot y la fracción a la que lleva el camino RRLLR.

**Pista.** En cada paso, guarda las dos vecinas del intervalo y compara con su mediante.

**Solución.** Para $\frac75=1{,}4$, se parte de $\frac11$ y en cada nodo se compara:

- En $\frac11$: $1{,}4>1$, letra R. Se baja al nodo $\frac21$ (intervalo $(\frac11,\frac10)$).
- En $\frac21$: $1{,}4<2$, letra L. Se baja a $\frac32$ (intervalo $(\frac11,\frac21)$).
- En $\frac32$: $1{,}4<1{,}5$, letra L. Se baja a $\frac43$ (intervalo $(\frac11,\frac32)$).
- En $\frac43$: $1{,}4>1{,}33$, letra R. Se baja a $\frac75$ (intervalo $(\frac43,\frac32)$): llegamos.

Camino: RLLR. Para RRLLR, se sigue cada letra desde $\frac11$:

- R: nodo $\frac21$.
- R: nodo $\frac31$, mediante de $\frac21$ y $\frac10$.
- L: nodo $\frac52$, mediante de $\frac21$ y $\frac31$.
- L: nodo $\frac73$, mediante de $\frac21$ y $\frac52$.
- R: nodo $\frac{12}5$, mediante de $\frac73$ y $\frac52$.

Llega a $\frac{12}{5}$.

**Ejercicio 4.8** ★★★. Demuestra que $\mathbb{Q}$ es el cuerpo más pequeño que contiene a $\mathbb{Z}$: si $K$ es un cuerpo y $j\colon\mathbb{Z}\to K$ es inyectiva y respeta la suma, el producto y el 1, entonces $\frac ab\mapsto j(a)\,j(b)^{-1}$ está bien definida, es inyectiva y respeta las operaciones.

**Pista.** $j(b)\ne0$ si $b\ne0$, porque $j$ es inyectiva y $j(0)=0$. Para ver que está bien definida, multiplica $ab'=ba'$ por $j(b)^{-1}j(b')^{-1}$.

**Solución.** $j(0)=0$ porque $j(0)=j(0+0)=j(0)+j(0)$. Si $b\ne0$, $j(b)\ne j(0)=0$ y tiene inverso. Si $ab'=ba'$, aplicando $j$, $j(a)j(b')=j(b)j(a')$, y multiplicando por $j(b)^{-1}j(b')^{-1}$ queda $j(a)j(b)^{-1}=j(a')j(b')^{-1}$: está bien definida. Inyectiva: si $j(a)j(b)^{-1}=j(c)j(d)^{-1}$, multiplicando por $j(b)j(d)$, $j(ad)=j(bc)$, y como $j$ es inyectiva, $ad=bc$. Respeta las operaciones: por ejemplo, $j(ad+bc)\,j(bd)^{-1}=\big(j(a)j(d)+j(b)j(c)\big)j(b)^{-1}j(d)^{-1}=j(a)j(b)^{-1}+j(c)j(d)^{-1}$. Esta construcción, para un dominio de integridad cualquiera, es el **cuerpo de fracciones**, del curso de Álgebra.

**Ejercicio 4.9** ★★★. En el **árbol de Calkin-Wilf** (*Calkin–Wilf tree*), la raíz es $\frac11$ y cada $\frac ab$ tiene dos hijos, $\frac a{a+b}$ y $\frac{a+b}b$. Demuestra que cada racional positivo aparece en él exactamente una vez. (Neil Calkin y Herbert Wilf lo publicaron en 2000 con el título *Recounting the rationals*.)

**Pista.** Mira hacia arriba: si $a<b$, la fracción $\frac ab$ solo puede ser hija izquierda, de $\frac a{b-a}$; si $a>b$, solo derecha, de $\frac{a-b}b$. Usa inducción fuerte sobre $a+b$.

**Solución.** Por inducción fuerte en $a+b$, con $\frac ab$ positiva e irreducible. Si $a+b=2$, es $\frac11$, la raíz, que no es hija de nadie (los hijos de cualquier nodo tienen numerador o denominador mayor que 1). Si $a+b>2$, entonces $a\ne b$. Si $a<b$, $\frac ab$ no puede ser hija derecha (esas son mayores que 1) y es hija izquierda exactamente de $\frac a{b-a}$, que es irreducible y tiene suma menor; por hipótesis inductiva esa aparece una sola vez, y entonces $\frac ab$ también. Si $a>b$, igual con $\frac{a-b}b$. Además, todos los nodos son irreducibles: si $\gcd(a,b)=1$, también $\gcd(a,a+b)=\gcd(a+b,b)=1$. El camino hacia arriba es el algoritmo de Euclides por restas.

## Con la IA

### Prompt para la IA: Practicar la conversión de decimales

```
Dame cinco decimales periódicos, con y sin anteperiodo, de dificultad creciente. Para cada uno, pídeme la fracción irreducible y que diga qué valores toman $m$, $k$, $A$ y $B$ en la fórmula $\frac{A(10^k-1)+B}{10^m(10^k-1)}$. Después pídeme que compruebe mi resultado con la división larga. No me des la respuesta hasta que yo responda, y si me equivoco, señálame en qué cifra se separa mi fracción del decimal.
```

### Prompt para la IA: Revisa mi demostración de Stern-Brocot

```
Voy a explicar con mis palabras por qué cada racional positivo aparece una sola vez en el árbol de Stern-Brocot. Revisa si uso la propiedad $bc-ad=1$ de las vecinas, si justifico que la búsqueda termina y si distingo entre «aparece» y «aparece una sola vez». Hazme preguntas sobre los pasos flojos en lugar de corregirlos tú.
```

## La idea clave

Para dividir siempre, un racional se define como una clase de pares de enteros $(a,b)$ con $b\ne0$, donde dos pares son la misma fracción cuando $ad=bc$; la falta de divisores de cero de $\mathbb{Z}$ es lo que hace transitiva esa relación, y la razón de que no se divida entre cero. Cada racional tiene una única forma irreducible. Con la suma y el producto, que no dependen de los representantes, $\mathbb{Q}$ es un cuerpo ordenado: todo número distinto de cero tiene inverso. Es denso, porque entre dos racionales siempre está su promedio y su mediante, y sus decimales son exactamente los finitos y los periódicos, porque los restos de la división larga se repiten. Aun así es numerable, y el árbol de Stern-Brocot fabrica cada fracción positiva una sola vez, ya simplificada. Densos no es lo mismo que completos: los racionales están en todas partes y aun así dejan huecos.

## Pruébate

### Pruébate

- **¿Por qué se excluyen los pares con segundo término 0 en la definición de $\mathbb{Q}$?**
  Respuesta: Porque con ellos la relación deja de ser transitiva: $(1,1)\sim(0,0)\sim(2,1)$, pero $(1,1)\not\sim(2,1)$.
- **¿Cuál es la forma irreducible de $\frac{18}{-24}$?**
  Respuesta: $\frac{-3}{4}$.
- **¿Qué propiedad tiene $\mathbb{Q}$ que no tiene $\mathbb{Z}$?**
  Respuesta: Todo elemento distinto de cero tiene inverso: $\mathbb{Q}$ es un cuerpo.
- **Da un racional entre $\frac23$ y $\frac34$ con el menor denominador posible.**
  Respuesta: $\frac57$, la mediante: como $3\cdot3-2\cdot4=1$, las dos son vecinas de Stern-Brocot.
- **¿El decimal de $\frac{3}{40}$ es finito o periódico?**
  Respuesta: Finito, porque $40=2^3\cdot5$: $\frac3{40}=0{,}075$.
- **¿Por qué el periodo de $\frac1q$ tiene a lo sumo $q-1$ cifras?**
  Respuesta: Porque los restos no nulos de la división larga son a lo sumo $q-1$ valores distintos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los números $p$-ádicos y en qué sentido completan $\mathbb{Q}$ de una manera distinta de los reales?
   Pista: busca «números p-ádicos» y «valor absoluto p-ádico».
2. ¿Qué es un número cíclico como 142857 y para qué primos $q$ el periodo de $\frac1q$ tiene exactamente $q-1$ cifras? ¿Qué dice la conjetura de Artin sobre ellos?
   Pista: busca «full reptend prime» y «Artin's conjecture on primitive roots».
3. ¿Qué es el cuerpo de fracciones de un dominio de integridad y qué se obtiene al aplicarlo a los polinomios con coeficientes racionales?
   Pista: busca «field of fractions» y «funciones racionales».
4. ¿Qué relación hay entre el árbol de Stern-Brocot y la función de interrogación de Minkowski $?(x)$?
   Pista: busca «Minkowski question mark function».
5. ¿Por qué los videos de televisión de la norma NTSC usan una tasa de 30000/1001 cuadros por segundo y cómo la representa FFmpeg?
   Pista: busca «29.97 fps NTSC» y la documentación de `AVRational`.

## Para saber más

### Para saber más

- [fractions en la documentación de Python](https://docs.python.org/3/library/fractions.html) · la clase Fraction y su método limit_denominator, en inglés
- [Stern–Brocot tree](https://en.wikipedia.org/wiki/Stern%E2%80%93Brocot_tree) · el árbol, su historia con Stern y Brocot y su relación con las fracciones continuas, en inglés
- [Calkin–Wilf tree](https://en.wikipedia.org/wiki/Calkin%E2%80%93Wilf_tree) · el árbol del ejercicio 9 y la fórmula de Newman para recorrerlo, en inglés
- [Rat en la documentación de Lean](https://leanprover-community.github.io/mathlib4_docs/Init/Data/Rat/Basic.html) · el tipo de los racionales en forma irreducible, en inglés
- [Cardinalidad en Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html) · la numerabilidad de los racionales con el emparejamiento de Cantor

---

# Los huecos: números irracionales

*Dibuja un cuadrado de lado 1, gira su diagonal con un compás hasta acostarla sobre la recta y mira dónde cae. Las fracciones están por todas partes en la recta, tan apretadas que entre dos siempre hay otra, y aun así ninguna cae en ese punto. Este capítulo demuestra que la recta de los racionales está llena de huecos, encuentra un conjunto de fracciones que se amontona contra uno de ellos sin poder tocarlo y separa los irracionales en dos familias: los algebraicos y los trascendentes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/05-irracionales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El descubrimiento pitagórico: la diagonal del cuadrado

En el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html) la recta numérica se llenó de fracciones. Entre dos fracciones siempre hay otra, así que no hay un tramo de recta, por pequeño que sea, que no tenga fracciones adentro. Parece que ya no queda lugar para nada más. Haz este experimento: dibuja un cuadrado de lado 1 apoyado sobre la recta, con un vértice en el 0. Pon la punta de un compás en el 0, ábrelo hasta el vértice opuesto y gira la diagonal hasta que se acueste sobre la recta. El compás marca un punto entre 1 y 2. ¿Qué fracción es?

Por el teorema de Pitágoras, la diagonal $d$ cumple $d^2 = 1^2 + 1^2 = 2$. La pregunta es entonces si existe una fracción $p/q$ con $(p/q)^2 = 2$. La respuesta, que se conoce desde la Grecia del siglo V antes de nuestra era, es que no: el compás cae en un **hueco** de la recta racional.

*Diagrama: **La diagonal cae en un hueco.** Un cuadrado de lado 1 apoyado sobre la recta, con su diagonal desde el 0. El arco del compás baja la diagonal hasta la recta y marca un punto entre 1 y 2. Debajo, la recta ampliada entre 1,4 y 1,5 con las fracciones de denominador hasta 12 que caen en ese tramo, extremos incluidos ($7/5$, $17/12$, $10/7$, $13/9$, $16/11$ y $3/2$). El punto del compás, en rosa, no coincide con ninguna, y el texto de la derecha recuerda que tampoco coincide con ninguna otra fracción.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-1))

> **Imagínalo así.** Tienes dos varillas y quieres medirlas con una misma regla, sin decimales: una regla con marcas iguales donde las dos varillas terminen justo en una marca. Si una mide 3 marcas y la otra 5, la regla sirve. Con dos varillas cualesquiera parece que siempre se podrá, eligiendo marcas lo bastante finas. Los griegos descubrieron que no: el lado y la diagonal de un cuadrado son dos varillas para las que no existe ninguna regla común, por fina que sea.

**Definición 5.1** (magnitudes conmensurables). Dos longitudes positivas $a$ y $b$ son **conmensurables** (*commensurable*) si existe una longitud $u > 0$, una **medida común**, y naturales $m, n \in \mathbb{N}_{\ge1}$ con $a = m u$ y $b = n u$. Si no existe, son **inconmensurables** (*incommensurable*).

Ejemplo: $a = 0{,}6$ y $b = 1{,}5$ son conmensurables con $u = 0{,}3$, porque $a = 2u$ y $b = 5u$. En general, $a$ y $b$ son conmensurables exactamente cuando el cociente $a/b = m/n$ es racional. Contraejemplo, que es el tema del capítulo: el lado y la diagonal de un cuadrado.

Los números que no se escriben como fracción tienen nombre. En este capítulo se usa la recta de los reales $\mathbb{R}$ como la usaste siempre, como el conjunto de todas las longitudes con signo; el [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html) la convierte en una lista de axiomas y el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html) demuestra que en ella existe un número positivo cuyo cuadrado es 2, que se escribe $\sqrt 2$.

**Definición 5.2** (número irracional). Un número real $x$ es **irracional** (*irrational*) si no es racional, es decir, si no existen $p \in \mathbb{Z}$ y $q \in \mathbb{N}_{\ge1}$ con $x = p/q$. El conjunto de los irracionales es $\mathbb{R} \setminus \mathbb{Q}$.

Ejemplo: el número $0{,}101001000100001\ldots$, con un 1 seguido de cada vez más ceros, es irracional, porque su desarrollo decimal no es periódico y, por el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html), los racionales son exactamente los decimales finitos o periódicos. Contraejemplo: $0{,}142857142857\ldots$ parece desordenado, pero repite el bloque $142857$ y es $1/7$.

La tradición cuenta que el descubrimiento ocurrió entre los pitagóricos, la escuela que enseñaba que «todo es número» (número entero, o razón entre enteros). Una leyenda tardía lo atribuye a Hipaso de Metaponto y dice que fue castigado por divulgarlo, pero ningún autor antiguo le atribuye explícitamente el descubrimiento, y los historiadores lo tratan como leyenda. Lo seguro es posterior: en el diálogo *Teeteto* de Platón se cuenta que Teodoro de Cirene (siglo V a. C.; lo cuenta Platón en el *Teeteto*, del siglo IV) demostró que los lados de los cuadrados de área $3, 5, 6, 7, 8, 10, \dots, 17$, es decir, de los que no son cuadrados perfectos, son inconmensurables con la unidad. La interpretación habitual es que empezó en el 3 porque el caso del 2 ya se conocía; el texto no lo dice, y tampoco explica por qué se detuvo en el 17.

### Restar una y otra vez: el método de los griegos

¿Cómo se busca una medida común? Igual que el máximo común divisor con el algoritmo de Euclides: se resta la longitud menor de la mayor tantas veces como quepa, se cambia el papel de las dos y se repite. Los griegos llamaban a este proceso **antifairesis** (*anthyphairesis*, «restar alternadamente»). Con $a = 21$ y $b = 8$: $21 - 8 - 8 = 5$, luego $8 - 5 = 3$, $5 - 3 = 2$, $3 - 2 = 1$ y $2 - 1 - 1 = 0$. El proceso termina, y el último resto que no es cero, 1, es la medida común.

**Proposición 5.3** (Euclides, Elementos X.2). Si dos longitudes son conmensurables, el proceso de restar alternadamente la menor de la mayor termina después de una cantidad finita de pasos. En consecuencia, si el proceso no termina, las longitudes son inconmensurables.

La idea: si las dos longitudes son múltiplos de la misma $u$, todos los restos también lo son, y una sucesión de múltiplos positivos de $u$ que decrece no puede durar para siempre.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-antifairesis).** Sean $a = mu$ y $b = nu$. Restar un múltiplo de $u$ de otro deja un múltiplo de $u$, así que cada resto del proceso es de la forma $ku$ con $k \in \mathbb{N}$. Mientras el proceso sigue, los restos son positivos y cada uno es menor que el anterior, de modo que sus coeficientes $k$ forman una sucesión estrictamente decreciente de naturales positivos. Por el principio del buen orden del [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html), una sucesión así no puede ser infinita: el conjunto de sus coeficientes tendría un mínimo, y el siguiente coeficiente sería todavía menor. Así que algún resto es $0$ y el proceso termina. La segunda frase es la contrarrecíproca de la primera. $\blacksquare$

∎

En el cuadrado, el proceso no termina nunca, y se ve con una figura. Resta el lado $\ell$ de la diagonal $d$: queda un segmento $d - \ell$, más corto que el lado. Con ese segmento como lado se arma un cuadrado nuevo, más pequeño, en la esquina del original, y su diagonal resulta ser $\ell - (d - \ell) = 2\ell - d$. Es la misma situación que al principio, a otra escala: un cuadrado con su lado y su diagonal. Como la figura se repite, el proceso también, y por la [Proposición 5.3](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-antifairesis) el lado y la diagonal son inconmensurables.

*Diagrama: **El cuadrado que se repite adentro de sí mismo.** El cuadrado grande tiene lado $\ell$ y diagonal $d$. Sobre la diagonal se marca, desde un vértice, un segmento igual al lado; lo que sobra, $d - \ell$, en naranja, es el lado de un cuadrado pequeño que se forma en la esquina opuesta. La diagonal de ese cuadrado pequeño mide $2\ell - d$. A la derecha, la cuenta de las restas: el lado cabe una vez en la diagonal y, desde ahí, cada lado nuevo cabe dos veces en el anterior, siempre con resto: 1, 2, 2, 2…* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-2))

> **Laboratorio interactivo: Lado y diagonal sin medida común: resta y mira si el proceso termina**
>
> Elige un par de longitudes: dos enteros, o el lado y la diagonal de un cuadrado. Cada clic en «Restar» quita la longitud menor de la mayor tantas veces como cabe y dibuja los cuadrados que se van cortando en el rectángulo. La lectura lleva la cuenta exacta de los restos (con $\sqrt 2$ escrito como símbolo, sin redondear) y de cuántas veces cupo cada uno. Con enteros, el proceso llega a cero; con la diagonal, los cocientes se quedan en 2 para siempre.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-lab-1

> **Laboratorio interactivo: La caza del hueco: encierra la raíz entre fracciones cada vez más cercanas**
>
> Elige $n$ y un método: agregar una cifra decimal por clic, partir el intervalo por la mitad o escribir tú una fracción. El laboratorio dice si cada fracción cae a la izquierda o a la derecha de $\sqrt n$ comparando $p^2$ con $n q^2$ con enteros exactos, sin coma flotante, y la recta hace zoom sobre el intervalo que queda. Con $n = 2$ ninguna fracción cae justo encima; prueba con $n = 4$ o $n = 9$ y mira la diferencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-lab-2

## Demostración de que √2 no es racional, y su generalización a √n

El argumento de la figura es convincente, pero está escrito con dibujos. La versión aritmética más conocida, la de la paridad («si $p^2 = 2q^2$, entonces $p$ y $q$ son pares»), está en el [capítulo 3 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/03-metodos-de-demostracion.html) como ejemplo de reducción al absurdo. Aquí va otra, que traduce el cuadrado que se repite a números y que, con un cambio mínimo, sirve para todas las raíces.

**Teorema 5.4** (√2 es irracional). No existen naturales $p, q \ge 1$ con $p^2 = 2q^2$. Es decir, $\sqrt 2$ es irracional.

La idea: si hubiera una fracción con cuadrado 2, la figura del cuadrado pequeño daría otra con denominador más chico, y eso no puede seguir para siempre.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-dos).** Supongamos que sí existen, y entre todos los pares $(p, q)$ con $p^2 = 2q^2$ tomemos uno con $q$ mínimo, que existe por el buen orden. Como $q^2 < p^2 = 2q^2 < 4q^2$, se tiene $q < p < 2q$. Definimos

$$
p' = 2q - p, \qquad q' = p - q.
$$

Por las desigualdades anteriores, $p' \ge 1$ y $0 < q' < q$. Y el par nuevo también cumple la ecuación:

$$
\begin{aligned}
p'^2 - 2q'^2 &= (4q^2 - 4pq + p^2) - 2(p^2 - 2pq + q^2) \\
&= 2q^2 - p^2 = 0 .
\end{aligned}
$$

Así $(p', q')$ es un par con $p'^2 = 2q'^2$ y $q' < q$, contra la minimalidad de $q$. $\blacksquare$

∎

Las fórmulas $p' = 2q - p$ y $q' = p - q$ son la figura del cuadrado pequeño: si el cuadrado grande tuviera lado $q$ y diagonal $p$, el pequeño tendría lado $p - q$ y diagonal $2q - p$. Este estilo de prueba, que de una solución fabrica otra más pequeña sin fin, se llama **descenso infinito** (*infinite descent*), y Fermat lo usó en el siglo XVII para varios teoremas de números.

*Diagrama: **El descenso como cuadrados que se superponen.** Si $p^2 = 2q^2$, un cuadrado de lado $p$ tendría la misma área que dos cuadrados de lado $q$. Se ponen los dos cuadrados de lado $q$ (en azul) en esquinas opuestas del cuadrado de lado $p$. Se superponen en un cuadrado central de lado $2q - p$ (en morado) y dejan dos esquinas sin cubrir, cada una de lado $p - q$ (en naranja). Como el área cubierta dos veces debe igualar a la que queda sin cubrir, $(2q - p)^2 = 2(p - q)^2$: una solución más pequeña de la misma ecuación.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-3))

Con la misma idea se resuelve cualquier raíz cuadrada. Un natural $n$ es un **cuadrado perfecto** (*perfect square*) si $n = m^2$ para algún $m \in \mathbb{N}$: $0, 1, 4, 9, 16, \dots$

**Teorema 5.5** (la raíz de un natural). Sea $n \in \mathbb{N}$. Si $n$ no es un cuadrado perfecto, $\sqrt n$ es irracional. Así, $\sqrt n$ es racional si y solo si es un natural.

La idea: se repite el descenso, usando la parte entera $k$ de $\sqrt n$ en lugar del 1 que se usó para $\sqrt 2$.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n).** Sea $k$ el natural con $k^2 < n < (k+1)^2$; existe porque $n$ no es un cuadrado y está entre dos cuadrados consecutivos. Supongamos que $\sqrt n = p/q$ con $p, q \ge 1$, y tomemos $q$ mínimo. Entonces $p^2 = nq^2$ y, como $k < p/q < k + 1$, se tiene $0 < p - kq < q$. Definimos

$$
q' = p - kq, \qquad p' = nq - kp .
$$

Usando $p^2 = nq^2$:

$$
q' \cdot \frac{p}{q} = \frac{p^2 - kpq}{q} = \frac{nq^2 - kpq}{q} = nq - kp = p' .
$$

Así $p'/q' = p/q = \sqrt n$ con $0 < q' < q$ (y $p' > 0$ porque es $q'\sqrt n$), contra la minimalidad de $q$. La última frase del teorema sale de aquí: si $\sqrt n$ es racional, $n$ es un cuadrado $m^2$ y $\sqrt n = m$. $\blacksquare$

∎

Con $n = 2$ y $k = 1$ salen exactamente las fórmulas del [Teorema 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-dos). ¿Y dónde falla con $n = 9$? La demostración necesita $k < \sqrt n < k + 1$ para que $q' = p - kq$ sea positivo. Con $n = 9$, la fracción $3/1$ cumple $p^2 = 9q^2$, el único $k$ posible es $3$ y $q' = 3 - 3 \cdot 1 = 0$: el descenso no tiene a dónde bajar.

*Diagrama: **La espiral de Teodoro.** Dieciséis triángulos rectángulos pegados uno tras otro alrededor de un mismo vértice, cada uno con un cateto exterior de longitud 1 y el otro igual a la hipotenusa del anterior. Los radios que salen del vértice miden $\sqrt 1, \sqrt 2, \sqrt 3, \dots, \sqrt{17}$, y de $\sqrt 3$ a $\sqrt{17}$ son la lista de Teodoro en el *Teeteto*. Los cuatro radios enteros, $\sqrt 1 = 1$, $\sqrt 4 = 2$, $\sqrt 9 = 3$ y $\sqrt{16} = 4$, van en verde; los otros trece, irracionales por el [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n), en rosa.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-4))

Hay otra demostración, más corta si se tiene a mano el **teorema fundamental de la aritmética** (*fundamental theorem of arithmetic*): todo natural mayor que 1 se escribe como producto de primos de una sola manera, salvo el orden. Está demostrado en el [capítulo 12 de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html), y aquí solo se usa.

**Corolario 5.6** (los exponentes de un cuadrado son pares). Si $n \ge 1$ tiene algún primo con exponente impar en su factorización, no existen $p, q \ge 1$ con $p^2 = nq^2$.

**Demostración · [Corolario 5.6](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-paridad-exponentes).** Sea $r$ un primo con exponente impar $e$ en $n$. Si $r$ aparece con exponente $a$ en $p$ y $b$ en $q$, entonces aparece con exponente $2a$ (par) en $p^2$ y con exponente $e + 2b$ (impar) en $nq^2$. Por la unicidad de la factorización, $p^2 \ne nq^2$. $\blacksquare$

∎

Un natural es un cuadrado perfecto exactamente cuando todos los exponentes de su factorización son pares, así que el corolario es otra forma del [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n). Tiene una ventaja: se generaliza sin esfuerzo a raíces cúbicas y de cualquier orden (el [Ejercicio 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-ejr-4)).

> **Laboratorio interactivo: √n por el absurdo: busca el primo que rompe la igualdad**
>
> Elige $n$ con el deslizador. El laboratorio factoriza $n$ en primos y marca uno con exponente impar. Después escribe una fracción candidata $p/q$ (o usa la que propone el laboratorio, muy cercana a $\sqrt n$) y mira, en las barras, el exponente de ese primo en $p^2$ y en $nq^2$: uno es par y el otro impar, así que nunca son iguales. Cuando $n$ es un cuadrado perfecto no hay primo con exponente impar, el paso falla y la lectura muestra la fracción exacta.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-lab-3

## Un conjunto de racionales acotado sin supremo racional

Saber que $\sqrt 2$ no es racional dice que **un** punto de la recta no es una fracción. Hay una forma más fuerte de decir lo mismo, que solo habla de racionales y no necesita saber qué es $\sqrt 2$. Mira el conjunto

$$
A = \{x \in \mathbb{Q} : x^2 < 2\}.
$$

Contiene a $1$, $1{,}4$, $1{,}41$, $1{,}414$… y a sus negativos. Está acotado: ningún elemento pasa de 2, porque si $x \ge 2$, entonces $x^2 \ge 4$. Su borde derecho debería ser el número cuyo cuadrado es 2. Si solo se tienen los racionales, ese borde no existe.

Recuerda del [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html) que, en un conjunto ordenado $X$, una **cota superior** (*upper bound*) de $A \subseteq X$ es un $c \in X$ con $a \le c$ para todo $a \in A$, y que el **supremo** (*supremum*) de $A$ es la menor de las cotas superiores, si existe. El [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html) estudia el supremo en los reales; aquí basta la definición. La herramienta para mover fracciones hacia el hueco es una sola función.

**Lema 5.7** (una fracción mejor). Para cada racional $x > 0$, sea

$$
f(x) = \frac{2x + 2}{x + 2}.
$$

Entonces $f(x)$ es racional y positivo, y

$$
f(x) - x = \frac{2 - x^2}{x + 2}, \qquad f(x)^2 - 2 = \frac{2(x^2 - 2)}{(x + 2)^2}.
$$

En consecuencia: si $x^2 < 2$, entonces $x < f(x)$ y $f(x)^2 < 2$; si $x^2 > 2$, entonces $f(x) < x$ y $f(x)^2 > 2$.

**Demostración · [Lema 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-funcion-mejora).** $f(x)$ es un cociente de racionales con denominador $x + 2 > 0$, luego es racional y positivo. Para la primera igualdad, $f(x) - x = \frac{2x + 2 - x^2 - 2x}{x+2} = \frac{2 - x^2}{x + 2}$. Para la segunda,

$$
(2x+2)^2 - 2(x+2)^2 = 4x^2 + 8x + 4 - 2x^2 - 8x - 8 = 2(x^2 - 2),
$$

y se divide por $(x+2)^2$. Como $x + 2 > 0$, el signo de $f(x) - x$ es el de $2 - x^2$ y el signo de $f(x)^2 - 2$ es el de $x^2 - 2$, que es lo que dice la última frase. $\blacksquare$

∎

Desde abajo, $f$ empuja cada fracción hacia la derecha sin dejarla salir de $A$: $1 \mapsto 4/3 \mapsto 7/5 \mapsto 24/17 \mapsto 41/29$. Desde arriba la empuja hacia la izquierda sin dejarla entrar: $2 \mapsto 3/2 \mapsto 10/7 \mapsto 17/12 \mapsto 58/41$. Las dos sucesiones se acercan al hueco y ninguna llega.

**Teorema 5.8** (un hueco en Q). El conjunto $A = \{x \in \mathbb{Q} : x^2 < 2\}$ es no vacío y está acotado superiormente en $\mathbb{Q}$, pero no tiene supremo en $\mathbb{Q}$.

La idea: un supremo racional $s$ tendría que cumplir $s^2 < 2$, $s^2 = 2$ o $s^2 > 2$. Lo segundo es imposible por el [Teorema 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-dos), y en los otros dos casos $f(s)$ demuestra que $s$ no era el supremo.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-sin-supremo).** $1 \in A$ y $2$ es una cota superior, como se vio arriba. Supongamos que $s \in \mathbb{Q}$ es el supremo de $A$. Como $1 \in A$, $s \ge 1 > 0$. Por el [Teorema 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-dos), $s^2 \ne 2$, así que hay dos casos.

*Caso $s^2 < 2$.* Entonces $s \in A$ y, por el [Lema 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-funcion-mejora), $f(s) \in A$ con $f(s) > s$: hay un elemento de $A$ mayor que $s$, y $s$ no es cota superior.

*Caso $s^2 > 2$.* Entonces $f(s) < s$ y $f(s)^2 > 2$. Para todo $a \in A$: si $a \le 0$, es $a < f(s)$; si $a > 0$ y fuera $a \ge f(s)$, sería $a^2 \ge f(s)^2 > 2$, imposible. Así $f(s)$ es una cota superior de $A$ menor que $s$, y $s$ no era la menor.

En los dos casos hay contradicción. $\blacksquare$

∎

*Diagrama: **Dos filas de fracciones que se amontonan contra el hueco.** La recta entre 1 y 2. En azul, los elementos de $A$ que produce $f$ desde abajo: $1$, $4/3$, $7/5$, $24/17$; en naranja, las cotas superiores desde arriba: $2$, $3/2$, $10/7$, $17/12$. Las flechas de cada fila apuntan al punto $\sqrt 2$, marcado con un círculo vacío: no pertenece a $\mathbb{Q}$. Debajo, la lupa muestra que $24/17 \approx 1{,}4118$ y $17/12 \approx 1{,}4167$ no se distinguen en la recta de arriba, pero la lupa los separa, y el hueco sigue entre las dos filas.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-5))

> **Laboratorio interactivo: Sin supremo racional: propón una cota y mira cómo el laboratorio la mejora**
>
> Escribe una fracción $r$ como cota superior de $A = \{x \in \mathbb{Q} : x^2 < 2\}$, o muévete con los botones. Si $r^2 > 2$, el laboratorio calcula $f(r)$, una cota más pequeña, y la dibuja; si $r^2 < 2$, muestra que $r$ ni siquiera es cota, porque $f(r)$ es un elemento de $A$ más grande. Todo con fracciones exactas: mira cómo crecen el numerador y el denominador y cómo $r^2 - 2$ se acerca a cero sin llegar nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-lab-4

El [Teorema 5.8](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-sin-supremo) es el defecto que el resto del curso repara. Un sistema numérico donde todo conjunto no vacío y acotado superiormente tiene supremo se llama **completo** (*complete*), y los reales se definen en el [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html) como un cuerpo ordenado completo. En ese mundo el conjunto $\{x \in \mathbb{R} : x^2 < 2\}$ sí tiene supremo, y el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html) demuestra que su cuadrado es exactamente 2.

## La suma y el producto de irracionales

Los racionales forman un cuerpo: sumar, restar, multiplicar y dividir (por algo distinto de cero) fracciones da fracciones. ¿Pasa lo mismo con los irracionales? La mitad de la respuesta es una regla fija y la otra mitad es «depende».

**Proposición 5.9** (un racional no arregla un irracional). Sean $r \in \mathbb{Q}$ y $x$ irracional. Entonces $r + x$ y $-x$ son irracionales, y si $r \ne 0$, también $rx$, $x/r$ y $1/x$ son irracionales.

La idea: si el resultado fuera racional, se podría despejar $x$ con operaciones de cuerpo entre racionales, y $x$ sería racional.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-racional-irracional).** Si $r + x = s \in \mathbb{Q}$, entonces $x = s - r \in \mathbb{Q}$, una contradicción. Si $-x = s$, entonces $x = -s$. Si $r \ne 0$ y $rx = s$, entonces $x = s/r$. Si $x/r = s$, entonces $x = rs$. Si $1/x = s$, entonces $s \ne 0$ y $x = 1/s$. En cada caso $x$ sería racional. $\blacksquare$

∎

Así, $3 + \sqrt 2$, $5\sqrt 2$, $\sqrt 2/7$ y $1/\sqrt 2$ son irracionales sin más trabajo. Entre dos irracionales, en cambio, puede pasar cualquier cosa:

| $x$ | $y$ | $x + y$ | $x \cdot y$ |
|---|---|---|---|
| $\sqrt 2$ | $\sqrt 2$ | $2\sqrt 2$, irracional | $2$, racional |
| $\sqrt 2$ | $-\sqrt 2$ | $0$, racional | $-2$, racional |
| $\sqrt 2$ | $2 - \sqrt 2$ | $2$, racional | $2\sqrt 2 - 2$, irracional |
| $\sqrt 2$ | $\sqrt 3$ | $\sqrt 2 + \sqrt 3$, irracional | $\sqrt 6$, irracional |

Los irracionales no son cerrados ni para la suma ni para el producto. No forman un cuerpo, ni un grupo, ni nada parecido: son lo que sobra de la recta cuando se quitan los racionales.

**Ejemplo 5.10** (√2 + √3 es irracional). Si $s = \sqrt 2 + \sqrt 3$ fuera racional, también lo sería $s^2 = 2 + 2\sqrt 6 + 3 = 5 + 2\sqrt 6$, y entonces $\sqrt 6 = (s^2 - 5)/2$ sería racional. Pero $6$ no es un cuadrado perfecto, y por el [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n) $\sqrt 6$ es irracional. Fíjate en la estrategia: no se trabaja con la suma directamente, sino con una expresión racional en $s$ que obliga a un irracional conocido a ser racional.

*Diagrama: **Qué se puede saber de antemano.** Una tabla de dos por dos con las combinaciones de racional ($\mathbb{Q}$) e irracional ($\mathbb{I}$) para la suma (izquierda) y el producto (derecha). Las casillas $\mathbb{Q} + \mathbb{Q}$ y $\mathbb{Q} \cdot \mathbb{Q}$ son verdes: siempre racional. $\mathbb{Q} + \mathbb{I}$ y $\mathbb{Q} \cdot \mathbb{I}$ (con el racional distinto de cero) son rosas: siempre irracional. $\mathbb{I} + \mathbb{I}$ e $\mathbb{I} \cdot \mathbb{I}$ son grises, con un ejemplo de cada resultado posible, porque depende de los números.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-6))

> **Laboratorio interactivo: Irracional más irracional: predice y comprueba**
>
> Elige dos números de la lista ($\sqrt 2$, $-\sqrt 2$, $2 - \sqrt 2$, $1/\sqrt 2$, $\pi$, $-\pi$, $1 - \pi$ y algunos racionales). Antes de mirar, predice si la suma y el producto son racionales; después pulsa «Comprobar». La recta marca los dos números, su suma y su producto, y la lectura explica la razón con la forma exacta del resultado. El marcador cuenta tus aciertos: busca un par irracional con suma racional y producto irracional, y otro con los dos resultados racionales.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-lab-5

Lo que el laboratorio sabe de $\pi$ descansa en un resultado profundo: como $\pi$ es trascendente (lo verás dos secciones más adelante), una expresión como $a + b\sqrt 2 + c\pi + d\pi\sqrt 2 + e\pi^2$ con coeficientes racionales solo es racional si todos los coeficientes salvo $a$ son cero. Sin ese teorema, $\pi + \sqrt 2$ podría ser racional, y nadie lo sabría.

## e y π son irracionales (enunciados; la de e se demuestra en Sucesiones y series)

Los irracionales que aparecen al resolver ecuaciones, como $\sqrt 2$ o $\sqrt 2 + \sqrt 3$, se tratan con álgebra. Los dos números más importantes del análisis, $\pi$ y $e$, no vienen de ninguna ecuación con coeficientes enteros, y demostrar que son irracionales requiere herramientas de cálculo.

**Teorema 5.11** (Euler). El número $e = \sum_{k \ge 0} \frac{1}{k!} = 2{,}71828\ldots$ es irracional.

Leonhard Euler lo demostró en 1737 en un trabajo sobre **fracciones continuas** (*continued fractions*), publicado en 1744. La demostración que se enseña hoy, atribuida a Fourier, compara $e$ con las sumas parciales de su serie: si $e = p/q$, el número $q!\,(e - \sum_{k \le q} 1/k!)$ tendría que ser un entero estrictamente entre 0 y 1. Usa series convergentes, que son el tema de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html), y allí se demuestra completa.

**Teorema 5.12** (Lambert). El número $\pi$, el cociente entre la longitud de una circunferencia y su diámetro, es irracional.

Johann Heinrich Lambert lo demostró en la década de 1760, con un desarrollo en fracción continua de la tangente, y lo publicó en 1768. En 1947 Ivan Niven publicó una demostración de una página que solo usa integrales. Las dos quedan fuera de este curso.

Que dos números sean irracionales no dice nada de su suma, como vimos. Hoy nadie sabe si $e + \pi$ o $e\pi$ son racionales, aunque se sabe que al menos uno de los dos es irracional (el [Ejercicio 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-ejr-7)). Otros resultados son recientes: en 1978 Roger Apéry demostró que $\zeta(3) = 1 + \frac{1}{2^3} + \frac{1}{3^3} + \cdots$ es irracional.

*Diagrama: **De la diagonal a los trascendentes, en el tiempo.** Una línea de tiempo con nueve hitos: la inconmensurabilidad entre los pitagóricos (siglo V a. C.), Teodoro (siglo V a. C.) y las raíces hasta $\sqrt{17}$, que cuenta el *Teeteto* de Platón, el libro X de los *Elementos* de Euclides (hacia 300 a. C.), Euler y $e$ (1737), Lambert y $\pi$ (publicado en 1768), Liouville y los primeros trascendentes (1844), Hermite y $e$ trascendente (1873), Lindemann y $\pi$ trascendente (1882) y Gelfond y Schneider (1934). Los hitos sobre irracionalidad van arriba, en rosa; los de trascendencia, abajo, en morado.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-7))

## Algebraicos y trascendentes en una mirada

¿Por qué $\sqrt 2$ y $\pi$ se sienten distintos? Porque $\sqrt 2$ es solución de una ecuación muy simple, $x^2 - 2 = 0$, y $\pi$ no es solución de ninguna ecuación así.

**Definición 5.13** (algebraico y trascendente). Un número real (o complejo) $\alpha$ es **algebraico** (*algebraic*) si es raíz de algún polinomio no nulo con coeficientes enteros: existen $a_0, \dots, a_d \in \mathbb{Z}$, no todos cero, con $a_d\alpha^d + \cdots + a_1\alpha + a_0 = 0$. Si no es algebraico, es **trascendente** (*transcendental*).

Ejemplos: todo racional $p/q$ es algebraico, raíz de $qx - p$. También $\sqrt 2$ (raíz de $x^2 - 2$), $\sqrt[3]{5}$ (de $x^3 - 5$), el número de oro $\frac{1 + \sqrt 5}{2}$ (de $x^2 - x - 1$) y $\sqrt 2 + \sqrt 3$, que es raíz de $x^4 - 10x^2 + 1$: eleva al cuadrado $s - \sqrt 2 = \sqrt 3$ y vuelve a elevar. Contraejemplos: $e$ y $\pi$, como dicen los teoremas de abajo. Así, todo trascendente es irracional, pero no al revés: $\sqrt 2$ es irracional y algebraico.

Durante siglos nadie supo si existía algún número trascendente. Joseph Liouville dio los primeros en 1844, números como $\sum_{k \ge 1} 10^{-k!} = 0{,}110001000\ldots$, que se dejan aproximar por fracciones tan bien que ningún polinomio puede anularlos. Después llegaron los famosos:

**Teorema 5.14** (Hermite y Lindemann). El número $e$ es trascendente (Charles Hermite, 1873), y el número $\pi$ es trascendente (Ferdinand von Lindemann, 1882).

El teorema de Lindemann cerró un problema de dos mil años. Con **regla y compás** (*straightedge and compass*) solo se construyen longitudes algebraicas, así que no se puede construir un segmento de longitud $\sqrt\pi$: es imposible **cuadrar el círculo** (*squaring the circle*), es decir, construir un cuadrado con la misma área que un círculo dado. Las construcciones con regla y compás son tema de [Geometría](https://aaramirez.github.io/mate-geometria/temario.html).

Hay una manera de ver que los trascendentes existen sin exhibir ninguno. Georg Cantor demostró en 1874 que los números algebraicos se pueden poner en una lista, es decir, que son **numerables** (*countable*), mientras que los reales no lo son; la demostración está en el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html). Si se quitan de la recta los algebraicos, queda casi todo: en el sentido del tamaño, casi todos los reales son trascendentes, aunque probar que un número concreto lo es sea muy difícil. El estudio de cuán bien se aproxima un irracional por fracciones sigue en el [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html), con las fracciones continuas, y en [Teoría de números analítica](https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html).

*Diagrama: **El mapa de los números reales.** Rectángulos anidados: $\mathbb{N}$ dentro de $\mathbb{Z}$, dentro de $\mathbb{Q}$, dentro de los reales algebraicos, dentro de $\mathbb{R}$. Una línea discontinua separa $\mathbb{Q}$ del resto: lo que queda fuera son los irracionales. En cada región hay ejemplos: $3$ en $\mathbb{N}$; $-2$ en $\mathbb{Z}$; $3/4$ y $0{,}\overline{3}$ en $\mathbb{Q}$; $\sqrt 2$, $\sqrt[3]{5}$ y el número de oro entre los algebraicos irracionales; $\pi$, $e$ y el número de Liouville entre los trascendentes. Al costado, la cardinalidad: las cuatro primeras cajas son numerables y la franja de los trascendentes no lo es.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/05-irracionales.html#05-diagrama-8))

### Práctica (en la terminal): El hueco con fracciones exactas, y lo que SymPy sabe de los irracionales

Vas a iterar la función $f$ del [Lema 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-funcion-mejora) con `fractions.Fraction`, que guarda cada fracción exacta con enteros de cualquier tamaño, a confirmar que ninguna fracción con denominador hasta 10.000 tiene cuadrado 2 y a preguntarle a **SymPy** qué sabe de algunos irracionales. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `huecos.py` dentro de `numeros`. En SymPy, `is_rational` y `is_algebraic` devuelven `True`, `False` o `None`; `None` quiere decir «no lo sé».

```
"""El hueco de raíz de 2 con fracciones exactas, y lo que SymPy sabe de los irracionales.

Uso: python huecos.py
"""
from fractions import Fraction
from math import isqrt
from sympy import sqrt, pi, E, Symbol, minimal_polynomial

# 1. La función f(x) = (2x + 2)/(x + 2): mejora cualquier fracción, desde abajo o desde arriba
f = lambda x: (2 * x + 2) / (x + 2)
for inicio in (Fraction(1), Fraction(2)):
    x = inicio
    print(f"Desde {inicio}:")
    for _ in range(5):
        print(f"  x = {str(x):>9}   x^2 - 2 = {str(x * x - 2):>12}")
        x = f(x)

# 2. Ninguna fracción con denominador hasta 10.000 tiene cuadrado 2
choques = [(isqrt(2 * q * q), q) for q in range(1, 10_001) if isqrt(2 * q * q) ** 2 == 2 * q * q]
print("Fracciones p/q con p^2 = 2q^2 y q <= 10000:", choques)

# 3. Lo que SymPy sabe (True, False) y lo que no sabe (None)
x = Symbol("x")
print("sqrt(8) =", sqrt(8), "  sqrt(2)*sqrt(8) =", sqrt(2) * sqrt(8))
for nombre, numero in [("sqrt(2)", sqrt(2)), ("sqrt(2) - sqrt(2)", sqrt(2) - sqrt(2)),
                       ("sqrt(2)*sqrt(2)", sqrt(2) * sqrt(2)), ("pi", pi), ("pi + E", pi + E)]:
    print(f"{nombre:>18}: racional? {numero.is_rational}   algebraico? {numero.is_algebraic}")
print("Polinomio minimo de sqrt(2) + sqrt(3):", minimal_polynomial(sqrt(2) + sqrt(3), x))
```

2. Córrelo:

```
# Windows
python huecos.py

# macOS y Linux
python3 huecos.py
```

En esta máquina, la salida fue:

```
Desde 1:
  x =         1   x^2 - 2 =           -1
  x =       4/3   x^2 - 2 =         -2/9
  x =       7/5   x^2 - 2 =        -1/25
  x =     24/17   x^2 - 2 =       -2/289
  x =     41/29   x^2 - 2 =       -1/841
Desde 2:
  x =         2   x^2 - 2 =            2
  x =       3/2   x^2 - 2 =          1/4
  x =      10/7   x^2 - 2 =         2/49
  x =     17/12   x^2 - 2 =        1/144
  x =     58/41   x^2 - 2 =       2/1681
Fracciones p/q con p^2 = 2q^2 y q <= 10000: []
sqrt(8) = 2*sqrt(2)   sqrt(2)*sqrt(8) = 4
           sqrt(2): racional? False   algebraico? True
 sqrt(2) - sqrt(2): racional? True   algebraico? True
   sqrt(2)*sqrt(2): racional? True   algebraico? True
                pi: racional? False   algebraico? False
            pi + E: racional? None   algebraico? None
Polinomio minimo de sqrt(2) + sqrt(3): x**4 - 10*x**2 + 1
```

**Qué observar:** desde abajo, $x^2 - 2$ es siempre negativo y desde arriba siempre positivo, como dice el [Lema 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-funcion-mejora), y en ninguna fila es cero. Los denominadores de $x^2 - 2$ son los cuadrados de los denominadores de $x$ ($841 = 29^2$, $1681 = 41^2$), mientras que los numeradores se quedan en 1 o 2: el error baja como $1/q^2$, tema del [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html). La búsqueda hasta 10.000 no demuestra nada (el teorema sí), pero tampoco encuentra nada. SymPy sabe que $\pi$ no es algebraico, porque se lo enseñaron con el teorema de Lindemann, y responde `None` ante $\pi + e$: es la pregunta abierta de la sección anterior.

> **En la práctica.** **Las computadoras no guardan irracionales.** Un número de coma flotante de la norma IEEE 754 (*Institute of Electrical and Electronics Engineers*, la norma de aritmética binaria que usan casi todos los procesadores) es siempre una fracción cuyo denominador es una potencia de 2, así que `math.sqrt(2)` en Python es un racional muy cercano a $\sqrt 2$, no $\sqrt 2$. Hay tres maneras de trabajar con irracionales de verdad. Los **sistemas de álgebra computacional** (*computer algebra systems*), como SymPy, guardan $\sqrt 2$ como un símbolo con la regla $(\sqrt 2)^2 = 2$, y por eso `sqrt(2)*sqrt(8)` da exactamente 4. La **aritmética de intervalos** (*interval arithmetic*) guarda un par de fracciones que encierran al número, como en el primer laboratorio, y garantiza que el valor verdadero está adentro. Y los **asistentes de demostración** (*proof assistants*) guardan el teorema: en la biblioteca Mathlib de Lean, `Irrational x` significa que $x$ no es imagen de ningún racional, y `irrational_sqrt_two` es el [Teorema 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-dos) verificado por la máquina.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Di si son racionales o irracionales, y justifica: (a) $\sqrt{50}$; (b) $\sqrt{0{,}49}$; (c) $3 - 2\sqrt 7$; (d) $\sqrt{12}/\sqrt 3$; (e) $0{,}1234567891011121314\ldots$ (los naturales escritos uno tras otro).

**Pista.** Simplifica antes de decidir, usa el [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n) y la [Proposición 5.9](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-racional-irracional). Para (e), piensa en los bloques de ceros de $10^k$.

**Solución.** (a) $\sqrt{50} = 5\sqrt 2$, irracional ($5$ racional no nulo por irracional). (b) $\sqrt{0{,}49} = 0{,}7 = 7/10$, racional. (c) $\sqrt 7$ es irracional porque 7 no es cuadrado perfecto; $-2\sqrt 7$ y $3 - 2\sqrt 7$ también. (d) $\sqrt{12}/\sqrt 3 = \sqrt 4 = 2$, racional: un cociente de irracionales. (e) Irracional: si fuera periódico a partir de cierta cifra con periodo $L$, al escribir un $10^k$ que aparezca después de esa cifra, con $k > L$, habría $L$ ceros seguidos dentro de la parte periódica; el bloque que se repite sería solo de ceros y el desarrollo terminaría en ceros, lo que no pasa porque después vienen $10^k + 1$, $10^k + 2$, etc.

**Ejercicio 5.2** ★☆☆. Aplica el proceso de restas alternadas a las longitudes 34 y 13. ¿Cuántas veces cabe cada resto en el anterior, y cuál es la medida común? Compara con la sucesión de cocientes del lado y la diagonal del cuadrado.

**Pista.** Resta 13 de 34 todas las veces que quepa, y repite con 13 y el resto.

**Solución.** $34 = 2 \cdot 13 + 8$, $13 = 1 \cdot 8 + 5$, $8 = 1 \cdot 5 + 3$, $5 = 1 \cdot 3 + 2$, $3 = 1 \cdot 2 + 1$, $2 = 2 \cdot 1$. Cocientes $2, 1, 1, 1, 1, 2$ y medida común $1$: el proceso termina, como exige la [Proposición 5.3](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-antifairesis). Con el cuadrado, los cocientes son $1, 2, 2, 2, \dots$ sin fin. (34 y 13 son números de Fibonacci; con el lado y la diagonal del pentágono regular los cocientes son $1, 1, 1, \dots$ sin fin.)

**Ejercicio 5.3** ★★☆. Usa el método del [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n) con $n = 3$: escribe las fórmulas de $p'$ y $q'$, comprueba que $p'^2 = 3q'^2$ si $p^2 = 3q^2$ y explica por qué $0 < q' < q$.

**Pista.** Aquí $k = 1$, porque $1 < 3 < 4$.

**Solución.** Con $k = 1$: $q' = p - q$ y $p' = 3q - p$. Entonces $p'^2 - 3q'^2 = 9q^2 - 6pq + p^2 - 3p^2 + 6pq - 3q^2 = 6q^2 - 2p^2 = -2(p^2 - 3q^2) = 0$. Como $1 < p/q < 2$ (porque $1 < 3 < 4$), $q < p < 2q$, y por eso $0 < p - q < q$. Además $p' = 3q - p > 3q - 2q > 0$.

**Ejercicio 5.4** ★★☆. Generaliza el [Corolario 5.6](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-paridad-exponentes): demuestra que si $n \ge 1$ y $k \ge 2$ son naturales y $\sqrt[k]{n}$ es racional, entonces $n = m^k$ para algún natural $m$. Concluye que $\sqrt[3]{2}$ y $\sqrt[3]{9}$ son irracionales.

**Pista.** Si $p^k = nq^k$, mira el exponente de un primo módulo $k$.

**Solución.** Si $\sqrt[k]{n} = p/q$, entonces $p^k = n q^k$. Para cada primo $r$, sea $e$ su exponente en $n$, $a$ en $p$ y $b$ en $q$. Por la unicidad de la factorización, $ka = e + kb$, así que $e = k(a - b)$ es múltiplo de $k$. Como todos los exponentes de $n$ son múltiplos de $k$, $n = m^k$. El 2 tiene exponente 1 en 2, y el 3 tiene exponente 2 en 9; ninguno es múltiplo de 3.

**Ejercicio 5.5** ★★☆. Demuestra que $\log_{10} 2$ es irracional. ¿Qué dice eso de las potencias de 2 y las de 10?

**Pista.** Si $\log_{10} 2 = p/q$ con $p, q \ge 1$, entonces $10^p = 2^q$.

**Solución.** Como $1 < 2 < 10$, $0 < \log_{10} 2 < 1$; si fuera $p/q$ con $p, q \ge 1$, entonces $10^{p/q} = 2$ y $10^p = 2^q$. El lado izquierdo es múltiplo de 5 y el derecho no: contradicción. Dice que ninguna potencia positiva de 2 es una potencia de 10.

**Ejercicio 5.6** ★★☆. Encuentra dos irracionales $x, y$ con $x + y$ irracional y $xy$ racional, y otros dos con $x + y$ y $xy$ racionales. ¿Puede ser $x + y$ racional y $x - y$ racional, con $x$ irracional?

**Pista.** Para la última pregunta, suma las dos expresiones.

**Solución.** $x = y = \sqrt 2$: $x + y = 2\sqrt 2$ irracional, $xy = 2$. $x = \sqrt 2$, $y = -\sqrt 2$: $x + y = 0$, $xy = -2$. Para la última: si $x + y$ y $x - y$ fueran racionales, también lo sería $x = \frac{(x+y) + (x-y)}{2}$. No puede.

**Ejercicio 5.7** ★★★. Sabiendo que $\pi$ es trascendente, demuestra que al menos uno de los números $e + \pi$ y $e\pi$ es irracional.

**Pista.** $e$ y $\pi$ son las dos raíces de $x^2 - (e + \pi)x + e\pi$.

**Solución.** Supongamos que $s = e + \pi$ y $t = e\pi$ son racionales, $s = a/b$ y $t = c/d$. Entonces $\pi$ es raíz de $x^2 - sx + t$, porque $\pi^2 - (e + \pi)\pi + e\pi = 0$. Multiplicando por $bd$, $\pi$ es raíz de $bd\,x^2 - ad\,x + bc$, un polinomio no nulo con coeficientes enteros, y $\pi$ sería algebraico. Contradice el [Teorema 5.14](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-trascendentes). (Con un resultado más, que las sumas y productos de algebraicos son algebraicos, el mismo argumento muestra que al menos uno de los dos es trascendente.)

**Ejercicio 5.8** ★★★. Demuestra que $\{x \in \mathbb{Q} : x^3 < 2\}$ no tiene supremo en $\mathbb{Q}$. Puedes usar el [Ejercicio 5.4](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-ejr-4) y la función $g(x) = x - \frac{x^3 - 2}{3x^2 + 4}$, que cumple $g(x) > x$ si $x^3 < 2$, $g(x) < x$ si $x^3 > 2$, y $g(x)^3 - 2$ tiene el mismo signo que $x^3 - 2$ cuando $1 \le x \le 2$ (no hace falta demostrar estas tres propiedades).

**Pista.** Sigue la demostración del [Teorema 5.8](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-sin-supremo), cambiando $f$ por $g$ y $\sqrt 2$ por $\sqrt[3]{2}$. Un supremo $s$ cumple $1 \le s \le 2$.

**Solución.** El conjunto contiene a 1 y está acotado por 2 (si $x \ge 2$, $x^3 \ge 8$). Un supremo racional $s$ cumple $1 \le s \le 2$ y $s^3 \ne 2$, porque $\sqrt[3]{2}$ es irracional. Si $s^3 < 2$, $g(s) > s$ y $g(s)^3 < 2$, así que $g(s)$ es un elemento mayor que $s$. Si $s^3 > 2$, $g(s) < s$ y $g(s)^3 > 2$; como $x \mapsto x^3$ es creciente, todo elemento $a$ cumple $a^3 < 2 < g(s)^3$ y por eso $a < g(s)$, así que $g(s)$ es una cota menor que $s$. En los dos casos, $s$ no era el supremo. ($g$ es racional si $x$ lo es, porque solo usa operaciones de cuerpo.)

## Con la IA

### Prompt para la IA: Otra demostración de la irracionalidad

```
Conozco dos demostraciones de que $\sqrt 2$ es irracional: la de paridad y la de descenso con $p' = 2q - p$, $q' = p - q$. Muéstrame una tercera, distinta de esas dos (por ejemplo, con el último dígito de $p^2$ y $2q^2$ en base 10, o con el teorema de la raíz racional), pero no me la des entera: dame el primer paso y deja que yo intente el siguiente. Después pídeme que diga dónde falla esa misma demostración para $\sqrt 4$.
```

### Prompt para la IA: Revisa mi demostración de irracionalidad

```
Voy a demostrar que un número es irracional (por ejemplo $\sqrt 5 - \sqrt 2$ o $\log_2 3$). Revisa cada paso: si uso algún hecho que no justifiqué (como «la suma de irracionales es irracional», que es falso), señálalo y dame un contraejemplo que muestre por qué no vale. No reescribas la demostración por mí.
```

## La idea clave

La diagonal de un cuadrado de lado 1 no es una fracción: si $p^2 = 2q^2$, la figura del cuadrado pequeño fabrica otra solución con denominador menor, y eso no puede seguir para siempre. El mismo descenso muestra que $\sqrt n$ es irracional siempre que $n$ no sea un cuadrado perfecto. Dicho solo con racionales, el conjunto de fracciones con cuadrado menor que 2 está acotado y no tiene supremo racional: la función $f(x) = (2x+2)/(x+2)$ mejora cualquier candidato. Un racional no puede arreglar un irracional, pero dos irracionales pueden sumar o multiplicar cualquier cosa. Entre los irracionales hay algebraicos, como $\sqrt 2$, y trascendentes, como $e$ y $\pi$, que son casi todos. Un argumento por el absurdo basta para mostrar que la recta racional tiene huecos.

## Pruébate

### Pruébate

- **¿Es irracional $\sqrt{18}/\sqrt 2$?**
  Respuesta: No: es $\sqrt 9 = 3$. Un cociente de irracionales puede ser racional.
- **¿Por qué el proceso de restas alternadas termina siempre con dos longitudes enteras?**
  Respuesta: Porque los restos son naturales positivos que decrecen, y por el buen orden una sucesión así no es infinita.
- **En la demostración del [Teorema 5.5](https://aaramirez.github.io/mate-numeros/05-irracionales.html#c05-raiz-n) con $n = 16$, ¿qué paso falla?**
  Respuesta: El que necesita $k < \sqrt n < k + 1$: con $p/q = 4$ y $k = 4$, $q' = p - 4q = 0$ y no hay descenso.
- **Si $s \in \mathbb{Q}$ cumple $s^2 > 2$, ¿qué hace $f(s)$?**
  Respuesta: Es una cota superior de $\{x \in \mathbb{Q} : x^2 < 2\}$ más pequeña que $s$.
- **¿Es $5 + \pi$ racional?**
  Respuesta: No: un racional más un irracional es irracional.
- **¿Todo irracional es trascendente?**
  Respuesta: No: $\sqrt 2$ es irracional y algebraico, raíz de $x^2 - 2$. Al revés sí: todo trascendente es irracional.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la medida de irracionalidad de un número y por qué la de un número de Liouville es infinita?
   Pista: busca «irrationality measure» y el teorema de Thue-Siegel-Roth.
2. ¿Por qué la duplicación del cubo y la trisección del ángulo son imposibles con regla y compás?
   Pista: busca «números construibles» y el trabajo de Pierre Wantzel de 1837.
3. ¿Qué dice la conjetura de Schanuel y qué consecuencias tendría para $e + \pi$?
   Pista: busca «Schanuel's conjecture».
4. ¿Qué es un número normal y se sabe si $\sqrt 2$ o $\pi$ lo son?
   Pista: busca «número normal Borel 1909».
5. ¿Cómo clasificó Euclides en el libro X de los *Elementos* las longitudes de la forma $\sqrt{a} \pm \sqrt{b}$?
   Pista: busca «Euclid Book X binomials apotomes».

## Para saber más

### Para saber más

- [The real numbers: Pythagoras to Stevin](https://mathshistory.st-andrews.ac.uk/HistTopics/Real_numbers_1/) · el artículo de MacTutor sobre la inconmensurabilidad, Teodoro y el libro X de Euclides, en inglés
- [Proof that π is irrational](https://en.wikipedia.org/wiki/Proof_that_%CF%80_is_irrational) · las demostraciones de Lambert, Hermite y Niven, con sus referencias originales, en inglés
- [Irrationality of √2: different proofs](https://seewoo5.github.io/DifferentProofs/Irrationality-of-___2/) · una colección de demostraciones de la irracionalidad de \sqrt 2, en inglés
- [Irrational en Mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/NumberTheory/Real/Irrational.html) · la definición y los teoremas de irracionalidad de la biblioteca de Lean, entre ellos irrational_sqrt_two, en inglés
- [Assumptions en SymPy](https://docs.sympy.org/latest/guides/assumptions.html) · cómo responde SymPy a is_rational e is_algebraic, y qué significa None, en inglés

---

# Los reales como cuerpo ordenado

*Desde la escuela sabes que «menos por menos es más», que una desigualdad se invierte al multiplicar por un negativo y que cero por cualquier número da cero. ¿Por qué? Este capítulo describe los números reales con una lista corta de reglas, los axiomas de cuerpo, de orden y de completitud, y demuestra desde ellas todo lo que usabas de memoria. Después usa esas reglas para lo que más se hace con la recta real: pintar intervalos, medir distancias con el valor absoluto y resolver inecuaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La axiomática: cuerpo, orden y completitud

En los capítulos anteriores cada sistema numérico se **construyó** a partir del anterior: los enteros como clases de pares de naturales, los racionales como clases de pares de enteros. Con los reales se puede hacer lo mismo, y el [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html) lo hace con las cortaduras de Dedekind. Pero esa construcción es larga, y para usar los reales no hace falta saber de qué están hechos. Basta saber qué reglas cumplen.

> **Imagínalo así.** Para jugar al ajedrez no importa si las piezas son de madera, de plástico o píxeles en una pantalla. Importa cómo se mueve cada una. Un tablero de madera y una aplicación son «el mismo juego» porque cumplen las mismas reglas. Los axiomas de los reales son las reglas del juego: cualquier objeto que las cumpla sirve como recta real, y todo lo que se demuestre desde las reglas vale en todos ellos.

Las reglas se agrupan en tres bloques. El primero dice cómo se suma y se multiplica. Es la misma definición de cuerpo del capítulo 4 ([Definición 4.8](https://aaramirez.github.io/mate-numeros/04-racionales.html.html#c04-def-cuerpo)); se repite aquí porque este capítulo numera sus axiomas y los usa uno por uno.

**Definición 6.1** (cuerpo). Un **cuerpo** (*field*) es un conjunto $K$ con dos operaciones, suma $+$ y producto $\cdot$, y dos elementos distintos $0$ y $1$, que cumplen para todos $a, b, c \in K$:

| Nombre | Suma | Producto |
|---|---|---|
| Asociativa | (A1) $(a + b) + c = a + (b + c)$ | (M1) $(ab)c = a(bc)$ |
| Conmutativa | (A2) $a + b = b + a$ | (M2) $ab = ba$ |
| Neutro | (A3) $a + 0 = a$ | (M3) $a \cdot 1 = a$ |
| Inverso | (A4) existe $-a$ con $a + (-a) = 0$ | (M4) si $a \ne 0$, existe $a^{-1}$ con $a a^{-1} = 1$ |
| Distributiva | (D) $a(b + c) = ab + ac$ |  |

La resta y la división se definen con los inversos: $a - b = a + (-b)$ y, si $b \ne 0$, $a/b = a b^{-1}$. Ejemplos: $\mathbb{Q}$ y $\mathbb{R}$ son cuerpos. También lo es $\mathbb{Z}/5$, los restos de dividir por 5 con la suma y el producto «de reloj», que se estudian en el [capítulo 13 de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html): ahí $2 \cdot 3 = 6 = 1$, así que $2^{-1} = 3$. Contraejemplos: $\mathbb{Z}$ no es un cuerpo, porque $2$ no tiene inverso entero (falla M4); $\mathbb{Z}/6$ tampoco, porque $2 \cdot 3 = 0$ y el 2 no tiene inverso. Los cuerpos en abstracto son tema de [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html).

El segundo bloque dice qué números son positivos. Basta con eso, porque «$a < b$» va a querer decir «$b - a$ es positivo».

**Definición 6.2** (cuerpo ordenado). Un **cuerpo ordenado** (*ordered field*) es un cuerpo $K$ con un subconjunto $P \subseteq K$, el de los **positivos** (*positive elements*), que cumple:

- (O1) **Tricotomía** (*trichotomy*): para cada $a \in K$ pasa exactamente una de tres cosas: $a \in P$, $a = 0$ o $-a \in P$.
- (O2) Si $a, b \in P$, entonces $a + b \in P$.
- (O3) Si $a, b \in P$, entonces $ab \in P$.

Se escribe $a < b$ (o $b > a$) si $b - a \in P$, y $a \le b$ si $a < b$ o $a = b$. Los elementos con $-a \in P$ son los **negativos** (*negative elements*).

Con esta definición, $a > 0$ significa justo $a \in P$, y $\le$ resulta un orden total en el sentido del [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html) (el [Ejercicio 6.2](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-ejr-2)). Ejemplo: $\mathbb{Q}$ con $P = \{p/q : p, q \in \mathbb{N}_{\ge1}\}$ es un cuerpo ordenado. Contraejemplo: en $\mathbb{Z}/5$ ninguna elección de $P$ funciona, como se demuestra en la sección siguiente.

El tercer bloque es una sola regla, y es la que separa a los reales de los racionales. El [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) mostró que en $\mathbb{Q}$ el conjunto $\{x : x^2 < 2\}$ está acotado y no tiene supremo. La regla prohíbe exactamente eso.

**Definición 6.3** (axioma de completitud). Un cuerpo ordenado es **completo** (*complete*) si cumple el **axioma del supremo** (*least upper bound property*): todo subconjunto no vacío y acotado superiormente tiene supremo, es decir, una cota superior que es menor o igual que todas las demás.

**Definición 6.4** (los números reales). Los **números reales** (*real numbers*) $\mathbb{R}$ son un cuerpo ordenado completo.

Dicho así, parece que la definición elige uno entre muchos. No es así: el [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html) demuestra que existe un cuerpo ordenado completo y que dos cualesquiera son copias uno del otro, así que «los reales» está bien dicho. El axioma del supremo y sus consecuencias son el tema del [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html). Este capítulo usa solo los dos primeros bloques, de modo que todo lo que se demuestra aquí vale también en $\mathbb{Q}$.

*Diagrama: **Tres bloques de axiomas, tres filtros.** Tres franjas apiladas: abajo, los nueve axiomas de cuerpo (A1 a A4, M1 a M4 y D); en el medio, los tres de orden (O1 a O3); arriba, el axioma del supremo. A la derecha, qué sistemas pasan cada filtro: $\mathbb{Z}/5$ pasa solo la franja de cuerpo; $\mathbb{Q}$ pasa cuerpo y orden; $\mathbb{R}$ pasa las tres. $\mathbb{Z}$, a la izquierda, se queda abajo del todo: le falta el inverso del producto.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-1))

> **Laboratorio interactivo: Modelos que fallan: cada sistema frente a la lista de axiomas**
>
> Elige un sistema: $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{Z}/5$ o $\mathbb{Z}/6$. La tabla marca qué axiomas cumple y cuáles no; toca un axioma que falla para ver el contraejemplo concreto. Con $\mathbb{Z}/5$ y $\mathbb{Z}/6$, los elementos se dibujan en un reloj: elige cuáles quieres declarar positivos y el laboratorio encuentra el axioma de orden que se rompe, sumando unos alrededor del reloj.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-3

### Práctica (en la terminal): ¿Los números de la computadora forman un cuerpo?

Vas a comparar los números de coma flotante de Python con las fracciones exactas de `fractions.Fraction` en dos axiomas de cuerpo: la asociativa y la distributiva. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `flotantes.py` dentro de `numeros`:

```
"""¿Cumplen los flotantes los axiomas de cuerpo? Comparacion con Fraction.

Uso: python flotantes.py
"""
from fractions import Fraction as F

for nombre, uno, dos, tres in [("Flotantes", 0.1, 0.2, 0.3), ("Fracciones", F(1, 10), F(2, 10), F(3, 10))]:
    a, b, c = uno, dos, tres
    print(f"{nombre}: (a + b) + c = {(a + b) + c}   a + (b + c) = {a + (b + c)}")
    print("  asociativa?", (a + b) + c == a + (b + c))
    print("  distributiva? a*(a + c) == a*a + a*c:", a * (a + c) == a * a + a * c)

grande = 1e16
print("1e16 + 1 - 1e16 =", grande + 1 - grande, "   1e16 - 1e16 + 1 =", grande - grande + 1)
print("Fraction(0.1) =", F(0.1))
```

2. Córrelo:

```
# Windows
python flotantes.py

# macOS y Linux
python3 flotantes.py
```

En esta máquina, la salida fue:

```
Flotantes: (a + b) + c = 0.6000000000000001   a + (b + c) = 0.6
  asociativa? False
  distributiva? a*(a + c) == a*a + a*c: False
Fracciones: (a + b) + c = 3/5   a + (b + c) = 3/5
  asociativa? True
  distributiva? a*(a + c) == a*a + a*c: True
1e16 + 1 - 1e16 = 0.0    1e16 - 1e16 + 1 = 1.0
Fraction(0.1) = 3602879701896397/36028797018963968
```

**Qué observar:** los flotantes violan A1 y D: el orden en que se suma cambia el resultado, y en el ejemplo de $10^{16}$ el 1 se pierde por completo. Las fracciones cumplen los dos axiomas porque $\mathbb{Q}$ es un cuerpo. La última línea explica por qué: el flotante que Python llama `0.1` es en realidad la fracción $3602879701896397/2^{55}$, el racional con denominador potencia de 2 más cercano a $1/10$. Cada operación de flotantes redondea a uno de esos racionales, y el redondeo no respeta los axiomas. El [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html) estudia esos números.

## Consecuencias de los axiomas de cuerpo y de orden, demostradas

Con los axiomas en la mano, las «reglas de la escuela» dejan de ser reglas y pasan a ser teoremas. Empecemos por algo que parece demasiado obvio para demostrarlo.

**Proposición 6.5** (neutros e inversos únicos). En un cuerpo, el $0$ y el $1$ son los únicos neutros, cada $a$ tiene un único opuesto $-a$, y cada $a \ne 0$ tiene un único inverso $a^{-1}$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-unicidad).** Si $0'$ también cumple $a + 0' = a$ para todo $a$, entonces $0' = 0' + 0 = 0 + 0' = 0$, usando A3 para $0$, A2 y la propiedad de $0'$. Si $b$ y $c$ cumplen $a + b = 0$ y $a + c = 0$, entonces

$$
b = b + 0 = b + (a + c) = (b + a) + c = 0 + c = c,
$$

por A3, la hipótesis, A1, A2 con la hipótesis y A3. Para el $1$ y para $a^{-1}$ la cuenta es la misma con el producto. $\blacksquare$

∎

Gracias a la unicidad, para demostrar que algo es el opuesto de $a$ basta ver que sumado con $a$ da $0$. Ese truco aparece en casi todas las pruebas que siguen.

**Teorema 6.6** (cero por cualquier número). En un cuerpo, $0 \cdot a = 0$ para todo $a$.

La idea: $0 \cdot a$ es igual a sí mismo más sí mismo, y el único número con esa propiedad es el $0$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cero-por-a).** Sea $x = 0 \cdot a$. Entonces

$$
x = (0 + 0) \cdot a = 0 \cdot a + 0 \cdot a = x + x,
$$

por A3 (que da $0 + 0 = 0$) y por D con M2. Sumando $-x$ a los dos lados de $x = x + x$:

$$
0 = x + (-x) = (x + x) + (-x) = x + (x + (-x)) = x + 0 = x,
$$

por A4, A1, A4 y A3. $\blacksquare$

∎

*Diagrama: **La demostración de $0 \cdot a = 0$, paso a paso.** Una columna de seis igualdades, de arriba hacia abajo, unidas por flechas. A la derecha de cada flecha, en una etiqueta de color, el axioma que la justifica: A3 para escribir $0 = 0 + 0$, D para repartir, A4 para sumar el opuesto, A1 para reagrupar, de nuevo A4 y por último A3. Abajo, la conclusión en verde. Ningún paso usa algo que no esté en la tabla de axiomas.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-2))

> **Laboratorio interactivo: ¿Qué axioma se usó? Cada paso de una demostración, con su justificación**
>
> Elige una demostración: $0 \cdot a = 0$, $(-1)a = -a$, $(-a)(-b) = ab$ o $1 > 0$. Toca un paso y la lista de axiomas de la derecha ilumina el que lo justifica. En el modo «adivina», primero eliges tú el axioma y el laboratorio te dice si acertaste; el marcador cuenta los aciertos y la barra de abajo muestra cuántas veces se usó cada axioma en la demostración completa.
>

>
> Cuántas veces se usa cada axioma en la demostración completa:
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-4

Con el $0 \cdot a = 0$ salen las reglas de los signos. En el [capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) las viste demostradas en los enteros con su construcción; aquí salen solo de los axiomas, y por eso valen en cualquier cuerpo.

**Proposición 6.7** (reglas de los signos). En un cuerpo, para todos $a, b$: (1) $(-1)a = -a$; (2) $-(-a) = a$; (3) $(-a)b = -(ab)$; (4) $(-a)(-b) = ab$.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos).** (1) $a + (-1)a = 1 \cdot a + (-1)a = (1 + (-1))a = 0 \cdot a = 0$, por M3, D, A4 y el [Teorema 6.6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cero-por-a); por la unicidad del opuesto, $(-1)a = -a$. (2) $-a + a = 0$, así que $a$ es el opuesto de $-a$. (3) $(-a)b = ((-1)a)b = (-1)(ab) = -(ab)$, por (1), M1 y (1). (4) $(-a)(-b) = -(a(-b)) = -(-(ab)) = ab$, por (3) dos veces (con M2) y (2). $\blacksquare$

∎

**Proposición 6.8** (un producto es cero solo si un factor lo es). En un cuerpo, si $ab = 0$, entonces $a = 0$ o $b = 0$.

**Demostración · [Proposición 6.8](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-sin-divisores).** Si $a \ne 0$, existe $a^{-1}$ y $b = 1 \cdot b = (a^{-1}a)b = a^{-1}(ab) = a^{-1} \cdot 0 = 0$. $\blacksquare$

∎

Esta proposición es la que permite resolver $(x - 1)(x + 2) = 0$ diciendo «$x = 1$ o $x = -2$», y la que falla en $\mathbb{Z}/6$, donde $2 \cdot 3 = 0$.

Ahora el orden. Las reglas para manipular desigualdades también son teoremas.

**Proposición 6.9** (reglas de las desigualdades). En un cuerpo ordenado, para todos $a, b, c$:

1. Pasa exactamente una de $a < b$, $a = b$, $a > b$; y si $a < b$ y $b < c$, entonces $a < c$.
2. Si $a < b$, entonces $a + c < b + c$.
3. Si $a < b$ y $c > 0$, entonces $ac < bc$.
4. Si $a < b$ y $c < 0$, entonces $ac > bc$.
5. Si $a \ne 0$, entonces $a^2 > 0$. En particular, $1 > 0$.
6. Si $a > 0$, entonces $a^{-1} > 0$; y si $0 < a < b$, entonces $0 < b^{-1} < a^{-1}$.

La idea: cada regla se traduce a «tal diferencia está en $P$» y se resuelve con O1, O2 u O3.

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).** (1) Aplica O1 a $b - a$: es positivo ($a < b$), cero ($a = b$) o su opuesto $a - b$ es positivo ($b < a$), y solo una cosa. Si $b - a$ y $c - b$ están en $P$, su suma $c - a$ también, por O2.

(2) $(b + c) - (a + c) = b - a \in P$.

(3) $bc - ac = (b - a)c$ es producto de dos positivos, que está en $P$ por O3.

(4) Si $c < 0$, entonces $-c \in P$, y $ac - bc = (b - a)(-c) \in P$ por O3 y el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos).

(5) Si $a \in P$, $a^2 \in P$ por O3. Si $-a \in P$, $a^2 = (-a)(-a) \in P$ por el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos). Como $1 \ne 0$, $1 = 1^2 > 0$.

(6) Si $a > 0$ y fuera $a^{-1} \le 0$, como $a^{-1} \ne 0$ sería $-a^{-1} \in P$, y entonces $-1 = a \cdot (-a^{-1}) \in P$ por O3, contra (5) y O1. Si $0 < a < b$, multiplica $a < b$ por el positivo $a^{-1}b^{-1}$ usando (3): queda $b^{-1} < a^{-1}$. $\blacksquare$

∎

La regla 4 es la famosa «al multiplicar por un negativo, la desigualdad se invierte». Multiplicar por $-1$ refleja la recta como un espejo en el 0: lo que estaba a la izquierda queda a la derecha.

*Diagrama: **Multiplicar por −1 es un espejo.** Arriba, la recta con dos puntos $a = -1$ y $b = 3$, con $a < b$. Abajo, la misma recta después de multiplicar por $-1$: los puntos van a $-a = 1$ y $-b = -3$, y las líneas punteadas muestran cómo cada punto cruza al otro lado del 0. Ahora $-b < -a$: el orden se invirtió. A la derecha, multiplicar por $2$, que estira la recta sin voltearla, conserva el orden: $-2 < 6$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-3))

La regla 5 tiene una consecuencia que sorprende: hay cuerpos que no se pueden ordenar de ninguna manera.

**Corolario 6.10** (los cuerpos finitos no se ordenan). Un cuerpo ordenado es infinito: los elementos $1, 1 + 1, 1 + 1 + 1, \dots$ son todos distintos. En particular, $\mathbb{Z}/5$ no admite ningún orden.

**Demostración · [Corolario 6.10](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-finito-no-ordenado).** Sea $n_k = 1 + \cdots + 1$ ($k$ unos). Como $1 > 0$, por O2 cada $n_k$ es positivo y $n_{k+1} - n_k = 1 > 0$, así que $n_1 < n_2 < n_3 < \cdots$ y, por la transitividad, todos son distintos. Un cuerpo finito no tiene infinitos elementos distintos. En $\mathbb{Z}/5$, concretamente, $1 + 1 + 1 + 1 + 1 = 0$, que tendría que ser positivo. $\blacksquare$

∎

Otro cuerpo sin orden posible aparece en el [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html): en los complejos, $i^2 = -1$, y por la regla 5 un cuadrado no puede ser negativo.

## La recta real e intervalos

Un cuerpo ordenado se puede dibujar: se eligen dos puntos de una recta para el 0 y el 1, y cada número va a su lugar, los positivos a la derecha. El orden se lee como «estar a la izquierda» y la suma de $c$ como un desplazamiento. Por eso se habla de la **recta real** (*real line*). En el [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) la recta de los racionales tenía huecos; el axioma del supremo garantiza que en la recta real no los hay, y que cada punto del dibujo es un número.

Los conjuntos que más se usan sobre la recta son los tramos sin cortes.

**Definición 6.11** (intervalos). Para $a < b$ reales, los **intervalos acotados** (*bounded intervals*) son

$$
\begin{aligned}
(a, b) &= \{x : a < x < b\}, & [a, b] &= \{x : a \le x \le b\}, \\
[a, b) &= \{x : a \le x < b\}, & (a, b] &= \{x : a < x \le b\},
\end{aligned}
$$

llamados **abierto** (*open*), **cerrado** (*closed*) y semiabiertos. Los **no acotados** (*unbounded*) son $(a, +\infty) = \{x : x > a\}$, $[a, +\infty)$, $(-\infty, b)$, $(-\infty, b]$ y $(-\infty, +\infty) = \mathbb{R}$.

Los símbolos $+\infty$ y $-\infty$ no son números: no están en $\mathbb{R}$ y no se suman ni se multiplican. Son una abreviatura de «sin límite por ese lado», y por eso siempre llevan paréntesis. Ejemplo: $[0, 1)$ contiene al 0 y a $0{,}999$, pero no al 1. Contraejemplo: $\{x : x^2 > 1\} = (-\infty, -1) \cup (1, +\infty)$ no es un intervalo, porque contiene a $-2$ y a $2$ pero no al $0$, que está entre ellos.

*Diagrama: **Los nueve intervalos, dibujados.** Una fila por tipo de intervalo, con su notación a la izquierda y su dibujo sobre la recta a la derecha. Un punto relleno indica que el extremo pertenece al intervalo; un punto vacío, que no. Los intervalos no acotados terminan en una flecha que sigue hasta el borde. En la última fila, la recta completa, sin extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-4))

En los dibujos de este curso, un extremo que pertenece al conjunto se marca con un punto relleno y uno que no pertenece, con un punto vacío. En algunos países se escribe $]a, b[$ en lugar de $(a, b)$; significa lo mismo. La intersección de dos intervalos es un intervalo o el vacío: por ejemplo, $[0, 3) \cap (1, 5] = (1, 3)$. La unión, en cambio, puede no serlo, como en el contraejemplo.

## Valor absoluto y la desigualdad triangular

¿A qué distancia del 0 está el $-3$? A 3 pasos, igual que el $3$. La distancia al 0 no tiene signo, y eso es lo que mide el valor absoluto.

**Definición 6.12** (valor absoluto). El **valor absoluto** (*absolute value*) de un real $a$ es

$$
|a| = \begin{cases} a & \text{si } a \ge 0, \\ -a & \text{si } a < 0. \end{cases}
$$

Ejemplos: $|3| = 3$, $|-3| = 3$, $|0| = 0$, $|1 - \sqrt 2| = \sqrt 2 - 1$, porque $1 - \sqrt 2 < 0$. Contraejemplo de un error frecuente: $|-a|$ no es siempre $a$; si $a = -2$, $|-a| = 2 = -a$. Y $|a + b|$ no es $|a| + |b|$ en general: $|3 + (-5)| = 2$, mientras que $|3| + |-5| = 8$.

**Proposición 6.13** (propiedades del valor absoluto). Para todos los reales $a, b$ y todo $r \ge 0$:

1. $|a| \ge 0$, y $|a| = 0$ si y solo si $a = 0$.
2. $|-a| = |a|$ y $-|a| \le a \le |a|$.
3. $|ab| = |a|\,|b|$.
4. $|x| \le r \Leftrightarrow -r \le x \le r$, y $|x| < r \Leftrightarrow -r < x < r$.
5. $|x| \ge r \Leftrightarrow x \le -r$ o $x \ge r$.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades).** (1) y (2) salen de la definición separando los casos $a \ge 0$ y $a < 0$. (3) En los cuatro casos de signo de $a$ y $b$ se usa el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos); por ejemplo, si $a < 0 \le b$, entonces $ab \le 0$ y $|ab| = -(ab) = (-a)b = |a|\,|b|$. (4) Si $x \ge 0$, $|x| \le r$ es $x \le r$, y $-r \le 0 \le x$ vale siempre; si $x < 0$, $|x| \le r$ es $-x \le r$, es decir, $-r \le x$, y $x < 0 \le r$ vale siempre. En los dos casos $|x| \le r$ equivale a $-r \le x \le r$. La versión estricta es igual. (5) Es la negación de la versión estricta de (4). $\blacksquare$

∎

*Diagrama: **El valor absoluto, de dos maneras.** A la izquierda, la gráfica de $y = |x|$ entre $-4$ y $4$: una V con el vértice en el origen, la rama izquierda es $y = -x$ y la derecha $y = x$. A la derecha, el valor absoluto como distancia: sobre la recta, $|-3| = 3$ y $|3| = 3$ son dos flechas de igual largo desde el 0, y $|5 - 2| = 3$ es la distancia entre 2 y 5, igual a la de $|2 - 5|$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-5))

El resultado más usado sobre el valor absoluto compara la suma con las partes. Si caminas $a$ pasos y después $b$ pasos, terminas a lo sumo a $|a| + |b|$ del inicio, y exactamente ahí cuando los dos tramos van en la misma dirección.

**Teorema 6.14** (desigualdad triangular). Para todos los reales $a, b$,

$$
|a + b| \le |a| + |b|,\tag{6.1}
$$

con igualdad si y solo si $ab \ge 0$, es decir, si $a$ y $b$ no tienen signos opuestos.

La idea: $a + b$ está entre $-(|a| + |b|)$ y $|a| + |b|$, porque cada sumando está entre su valor absoluto con signo menos y con signo más.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-triangular).** Por la propiedad 2 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), $-|a| \le a \le |a|$ y $-|b| \le b \le |b|$. Sumando (regla 2 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas), dos veces),

$$
-(|a| + |b|) \le a + b \le |a| + |b|,
$$

y por la propiedad 4 eso es $|a + b| \le |a| + |b|$. Para la igualdad: los dos lados son no negativos, así que son iguales si y solo si lo son sus cuadrados (por el [Ejercicio 6.4](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-ejr-4): para $x,y\ge0$, $x=y$ equivale a $x^2=y^2$). Como $|t|^2 = t^2$, $(a + b)^2 = a^2 + 2ab + b^2$ y $(|a| + |b|)^2 = a^2 + 2|ab| + b^2$; son iguales si y solo si $ab = |ab|$, es decir, $ab \ge 0$. $\blacksquare$

∎

**Corolario 6.15** (desigualdad triangular inversa). Para todos los reales $a, b$, $\big|\,|a| - |b|\,\big| \le |a - b|$.

**Demostración · [Corolario 6.15](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-triangular-inversa).** Por [(6.1)](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#eq:c06-triangular), $|a| = |(a - b) + b| \le |a - b| + |b|$, así que $|a| - |b| \le |a - b|$. Cambiando los papeles, $|b| - |a| \le |b - a| = |a - b|$. Las dos juntas, por la propiedad 4, dan el corolario. $\blacksquare$

∎

*Diagrama: **Cuándo la desigualdad triangular es una igualdad.** Dos filas de flechas sobre la recta. Arriba, $a = 2$ y $b = 3$, con el mismo signo: la flecha de $b$ sigue a la de $a$ y la suma llega a $5 = |2| + |3|$. Abajo, $a = 4$ y $b = -3$, con signos opuestos: la flecha de $b$ vuelve hacia atrás y la suma llega solo a $1$, mientras que $|4| + |-3| = 7$. La diferencia, 6, es el doble del tramo que se deshizo.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-6))

> **Laboratorio interactivo: La desigualdad triangular: arrastra a y b**
>
> Arrastra los puntos $a$ y $b$ sobre la recta (o usa los deslizadores). Las flechas muestran $a$ desde el 0 y $b$ a continuación, y debajo una barra compara $|a + b|$ con $|a| + |b|$. La lectura dice si la desigualdad es estricta o una igualdad, y por qué. Busca todas las posiciones donde hay igualdad: ¿qué tienen en común?
>
> Arrastra la punta de la flecha azul (a) o la de la naranja (b) en la recta, o toca el plano de la derecha. Todo avanza de 0,5 en 0,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-2

## Inecuaciones: lineales, cuadráticas, racionales y con valor absoluto

Una **inecuación** (*inequality*) es una desigualdad con una incógnita, como $3x - 5 < 7$, y resolverla es encontrar el conjunto de todos los $x$ reales que la cumplen, su **conjunto solución** (*solution set*). A diferencia de una ecuación, la respuesta casi nunca es una lista de números: es una unión de intervalos. Las herramientas son las reglas del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).

Las **lineales** se despejan como una ecuación, con un cuidado: al multiplicar o dividir por un negativo, la desigualdad se invierte (regla 4).

**Ejemplo 6.16** (una inecuación lineal). $3x - 5 < 7 \Leftrightarrow 3x < 12 \Leftrightarrow x < 4$: el conjunto solución es $(-\infty, 4)$. Con $-2x + 1 \le 7$: $-2x \le 6$ y, al dividir por $-2$, $x \ge -3$, es decir, $[-3, +\infty)$. Cada paso es una equivalencia porque se puede deshacer: sumar $5$ se deshace restando $5$, y multiplicar por $1/3 > 0$ se deshace multiplicando por $3$.

Para todo lo demás hay un solo método: pasar todo a un lado, de modo que la inecuación sea $E(x) > 0$ (o $\ge$, $<$, $\le$), y estudiar el **signo** de $E$. Un producto o un cociente es positivo cuando tiene una cantidad par de factores negativos, y un factor $x - c$ cambia de signo solo en $c$. Así que el signo de $E$ solo puede cambiar en los ceros de sus factores, y entre dos de esos puntos es constante.

**Ejemplo 6.17** (una cuadrática). Resolver $x^2 - x - 6 \le 0$. Se factoriza: $x^2 - x - 6 = (x + 2)(x - 3)$. Los ceros, $-2$ y $3$, parten la recta en tres tramos:

|  | $x < -2$ | $-2 < x < 3$ | $x > 3$ |
|---|---|---|---|
| $x + 2$ | $-$ | $+$ | $+$ |
| $x - 3$ | $-$ | $-$ | $+$ |
| producto | $+$ | $-$ | $+$ |

El producto es negativo en el tramo del medio y vale 0 en $-2$ y en $3$, que se incluyen por el «$\le$». Solución: $[-2, 3]$. Si la cuadrática no tiene raíces reales, como $x^2 + 1$, su signo es el mismo en toda la recta: $x^2 + 1 \ge 1 > 0$ por la regla 5, y $x^2 + 1 > 0$ tiene solución $\mathbb{R}$.

*Diagrama: **El signo de una parábola.** La gráfica de $y = x^2 - x - 6$, que corta el eje en $-2$ y en $3$. La parte de la curva que queda debajo del eje, entre los dos cortes, está en naranja; las ramas de arriba, en azul. Debajo, la recta con el conjunto solución de $x^2 - x - 6 \le 0$: el intervalo $[-2, 3]$ con los dos extremos rellenos.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-7))

Las **racionales** tienen una trampa. Ante $\frac{x - 1}{x + 2} \ge 0$ dan ganas de multiplicar por $x + 2$, pero no se sabe si $x + 2$ es positivo o negativo, y la regla a usar depende de eso. El método del signo evita el problema: el denominador es un factor más, con una diferencia, y es que sus ceros nunca están en la solución.

**Ejemplo 6.18** (una inecuación racional). Resolver $\frac{x - 1}{x + 2} \ge 0$. Los puntos críticos son $1$ (cero del numerador) y $-2$ (cero del denominador). En $x < -2$ los dos factores son negativos y el cociente es positivo; en $-2 < x < 1$, el numerador es negativo y el denominador positivo, y el cociente es negativo; en $x > 1$, los dos son positivos. En $x = 1$ el cociente vale 0 y se incluye; en $x = -2$ no está definido y se excluye. Solución: $(-\infty, -2) \cup [1, +\infty)$.

*Diagrama: **Tabla de signos de $\frac{(x - 2)(x + 2)}{x - 3} < 0$.** Tres filas de factores, $x + 2$, $x - 2$ y $x - 3$, y una fila del cociente, sobre la recta partida por los puntos críticos $-2$, $2$ y $3$. Cada casilla lleva un $+$ azul o un $-$ naranja. La fila del cociente es $-$, $+$, $-$, $+$. Abajo, la solución: $(-\infty, -2) \cup (2, 3)$, con los tres extremos vacíos; el 3 lleva además una marca de que ahí el cociente no está definido.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-8))

Las de **valor absoluto** se resuelven con las propiedades 4 y 5 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), que quitan las barras.

**Ejemplo 6.19** (inecuaciones con valor absoluto). $|2x - 3| < 5 \Leftrightarrow -5 < 2x - 3 < 5 \Leftrightarrow -2 < 2x < 8 \Leftrightarrow -1 < x < 4$: la solución es $(-1, 4)$. En cambio, $|x - 1| \ge 2 \Leftrightarrow x - 1 \le -2$ o $x - 1 \ge 2$, es decir, $(-\infty, -1] \cup [3, +\infty)$. Cuando hay dos valores absolutos, como en $|x - 1| < |x + 2|$, se separan casos según el signo de cada uno, o se elevan al cuadrado los dos lados, que son no negativos: $(x - 1)^2 < (x + 2)^2 \Leftrightarrow -2x + 1 < 4x + 4 \Leftrightarrow x > -\tfrac12$.

> **Laboratorio interactivo: Inecuaciones en la recta: escribe una desigualdad y mira su conjunto solución**
>
> Escribe una inecuación en $x$ con `+`, `-`, `*`, `/`, `^`, paréntesis y `abs( )` (por ejemplo `(x-1)/(x+2) >= 0` o `abs(2x-3) < 5`), o elige una de la lista. El laboratorio busca los puntos críticos entre $-100$ y $100$ (ceros y puntos donde la expresión no está definida), arma la tabla de signos y pinta el conjunto solución sobre la recta, con los extremos rellenos o vacíos. Compara con tu solución a mano.
>
> Se usan +, −, *, /, ^ con exponente entero, paréntesis y abs( ); se puede omitir el * (2x, 3(x+1)). Los puntos críticos se buscan entre −100 y 100; fuera de ese rango se supone que el signo no cambia. Resuélvela primero a mano y compara.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-1

### Práctica (en la terminal): Inecuaciones con SymPy: comparar con la solución a mano

Vas a resolver con **SymPy** las inecuaciones de esta sección y otras parecidas, y a pedirle los puntos críticos de una racional. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `inecuaciones.py` dentro de `numeros`. La función `solve_univariate_inequality` resuelve una inecuación en una variable; con `relational=False` devuelve el conjunto solución como intervalos.

```
"""Inecuaciones con SymPy: el conjunto solucion como intervalos.

Uso: python inecuaciones.py
"""
from sympy import Abs, Symbol, solve_univariate_inequality, solve, denom, numer, together

x = Symbol("x", real=True)
casos = [
    ("3x - 5 < 7", 3 * x - 5 < 7),
    ("x^2 - x - 6 <= 0", x**2 - x - 6 <= 0),
    ("x^2 + 1 > 0", x**2 + 1 > 0),
    ("(x - 1)/(x + 2) >= 0", (x - 1) / (x + 2) >= 0),
    ("(x^2 - 4)/(x - 3) < 0", (x**2 - 4) / (x - 3) < 0),
    ("|2x - 3| < 5", Abs(2 * x - 3) < 5),
    ("|x - 1| >= 2", Abs(x - 1) >= 2),
]
for texto, desigualdad in casos:
    sol = solve_univariate_inequality(desigualdad, x, relational=False)
    print(f"{texto:>22}   ->   {sol}")

# Donde puede cambiar el signo de una fraccion: los ceros de arriba y de abajo
expr = together((x**2 - 4) / (x - 3))
print("Ceros del numerador:", solve(numer(expr), x), "  Ceros del denominador:", solve(denom(expr), x))
```

2. Córrelo:

```
# Windows
python inecuaciones.py

# macOS y Linux
python3 inecuaciones.py
```

En esta máquina, la salida fue:

```
            3x - 5 < 7   ->   Interval.open(-oo, 4)
      x^2 - x - 6 <= 0   ->   Interval(-2, 3)
           x^2 + 1 > 0   ->   Reals
  (x - 1)/(x + 2) >= 0   ->   Union(Interval.open(-oo, -2), Interval(1, oo))
 (x^2 - 4)/(x - 3) < 0   ->   Union(Interval.open(-oo, -2), Interval.open(2, 3))
          |2x - 3| < 5   ->   Interval.open(-1, 4)
          |x - 1| >= 2   ->   Union(Interval(-oo, -1), Interval(3, oo))
Ceros del numerador: [-2, 2]   Ceros del denominador: [3]
```

**Qué observar:** SymPy escribe `Interval(a, b)` para $[a, b]$, `Interval.open(a, b)` para $(a, b)$ y `oo` para $\infty$; un extremo `oo` nunca se incluye, aunque SymPy no escriba `.open`, así que `Interval(1, oo)` es $[1, +\infty)$. Las siete respuestas coinciden con los ejemplos de la sección y con la tabla de signos de la figura. La última línea es el método del capítulo: el signo cambia solo en los ceros del numerador ($-2$ y $2$) y del denominador ($3$), y el 3 queda siempre fuera porque ahí la expresión no está definida.

## Distancia en la recta: |x − a| < ε como un intervalo

El valor absoluto convierte la recta en un lugar donde se miden distancias. Es la idea que hace funcionar todo el cálculo: «$x$ está cerca de $a$» se escribe con una desigualdad.

**Definición 6.20** (distancia en la recta). La **distancia** (*distance*) entre dos reales $x$ e $y$ es $d(x, y) = |x - y|$.

**Proposición 6.21** (propiedades de la distancia). Para todos los reales $x, y, z$: (1) $d(x, y) \ge 0$, con $d(x, y) = 0$ si y solo si $x = y$; (2) $d(x, y) = d(y, x)$; (3) $d(x, z) \le d(x, y) + d(y, z)$.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-distancia-propiedades).** (1) y (2) son las propiedades 1 y 2 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), con $x - y$ en lugar de $a$. (3) Es [(6.1)](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#eq:c06-triangular) con $a = x - y$ y $b = y - z$, porque $a + b = x - z$. $\blacksquare$

∎

Estas tres propiedades son la definición de **espacio métrico** (*metric space*), que generaliza la distancia a planos, espacios de funciones y redes; se estudia en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). La tercera es la que le da nombre a la desigualdad triangular: en un triángulo, un lado nunca es más largo que la suma de los otros dos.

La letra griega $\varepsilon$ («épsilon») se usa en matemática para una distancia pequeña, una tolerancia. La desigualdad $|x - a| < \varepsilon$ se lee «$x$ está a menos de $\varepsilon$ de $a$», y tiene una traducción exacta.

**Proposición 6.22** (la distancia como intervalo). Para todo real $a$ y todo $\varepsilon > 0$,

$$
|x - a| < \varepsilon \;\Leftrightarrow\; a - \varepsilon < x < a + \varepsilon \;\Leftrightarrow\; x \in (a - \varepsilon,\, a + \varepsilon).
$$

**Demostración · [Proposición 6.22](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-entorno).** Por la propiedad 4 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), $|x - a| < \varepsilon \Leftrightarrow -\varepsilon < x - a < \varepsilon$, y sumando $a$ (regla 2 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas)) queda $a - \varepsilon < x < a + \varepsilon$. $\blacksquare$

∎

El intervalo $(a - \varepsilon, a + \varepsilon)$ se llama **entorno** (*neighborhood*) de centro $a$ y radio $\varepsilon$. Al revés, todo intervalo abierto acotado es un entorno: $(c, d)$ es el de centro $\frac{c + d}{2}$ y radio $\frac{d - c}{2}$. Ejemplo: $|x - 3| < 0{,}5$ es $(2{,}5;\ 3{,}5)$. Con «$\le$», el intervalo es cerrado: $|x - 3| \le 0{,}5$ es $[2{,}5;\ 3{,}5]$.

*Diagrama: **$|x - a| < \varepsilon$ en la recta y en la gráfica.** Arriba, la gráfica de $y = |x - a|$ con $a = 3$, una V con el vértice en $(3, 0)$, y la recta horizontal $y = \varepsilon$ con $\varepsilon = 1$. La parte de la V que queda debajo de esa recta está en verde. Abajo, su sombra sobre el eje: el intervalo $(2, 4)$, con los extremos vacíos, centrado en 3 y de radio 1.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-9))

> **Laboratorio interactivo: El intervalo de ε: mueve a, ε y x**
>
> Mueve el centro $a$ y el radio $\varepsilon$ con los deslizadores. Arriba, la gráfica de $y = |x - a|$ con la franja $y < \varepsilon$; abajo, el intervalo $(a - \varepsilon, a + \varepsilon)$ pintado sobre la recta. Arrastra el punto $x$: se pone verde cuando $|x - a| < \varepsilon$ y la lectura muestra la cuenta exacta. Achica $\varepsilon$ hasta que tu punto quede fuera: ¿cuál es el mayor $\varepsilon$ que todavía lo deja afuera?
>
> Arrastra el punto x sobre la gráfica o sobre la recta (avanza de 0,1 en 0,1), o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-5

Una consecuencia sencilla se usa en cada demostración de análisis: la única manera de estar más cerca que cualquier tolerancia es estar en el mismo lugar.

**Proposición 6.23** (más cerca que cualquier ε). Si $|x - a| < \varepsilon$ para todo $\varepsilon > 0$, entonces $x = a$.

**Demostración · [Proposición 6.23](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cerca-de-todo).** Si $x \ne a$, el número $\varepsilon = |x - a|$ es positivo, y para él no se cumple $|x - a| < \varepsilon$. $\blacksquare$

∎

Las sucesiones que se acercan a un número, los límites y la continuidad se escriben todos con desigualdades $|x - a| < \varepsilon$; están en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html) y en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). Las funciones como $x \mapsto |x|$, con sus gráficas, son tema de [Funciones](https://aaramirez.github.io/mate-funciones/temario.html).

> **En la práctica.** **Tolerancias en la computadora.** Como los flotantes no cumplen los axiomas, comparar dos resultados con `==` es mala idea: `0.1 + 0.2 == 0.3` da `False`. Lo correcto es preguntar si están a menos de una tolerancia, que es exactamente $|x - a| < \varepsilon$. La función `math.isclose(a, b)` de Python acepta `rel_tol` y `abs_tol` y devuelve `True` si `abs(a - b) <= max(rel_tol * max(abs(a), abs(b)), abs_tol)`; NumPy tiene `numpy.isclose` y los marcos de pruebas, como `pytest.approx`, hacen lo mismo. La **aritmética de intervalos** (*interval arithmetic*) va más lejos: en lugar de un número guarda un intervalo $[a, b]$ que seguro lo contiene, y usa las reglas del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas) para saber el intervalo de cada resultado; con un factor negativo, por ejemplo, los extremos se intercambian. Así trabajan las demostraciones asistidas por computadora que necesitan cuentas con flotantes y garantías al mismo tiempo.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Demuestra, citando el axioma de cada paso, que en un cuerpo $a + b = a + c$ implica $b = c$ (ley de cancelación), y que $(a + b)^2 = a^2 + 2ab + b^2$, donde $2 = 1 + 1$ y $x^2 = x \cdot x$.

**Pista.** Para la cancelación, suma $-a$ por la izquierda en los dos lados. Para el cuadrado, usa D dos veces.

**Solución.** $b = 0 + b = ((-a) + a) + b = (-a) + (a + b) = (-a) + (a + c) = ((-a) + a) + c = 0 + c = c$, por A3 con A2, A4 con A2, A1, la hipótesis, A1, A4 con A2 y A3 con A2. Para el cuadrado: $(a + b)(a + b) = (a + b)a + (a + b)b = a^2 + ba + ab + b^2$ (D con M2, dos veces) $= a^2 + (ab + ab) + b^2$ (M2, A1) y $ab + ab = ab \cdot 1 + ab \cdot 1 = ab(1 + 1) = 2ab$ (M3, D, M2).

**Ejercicio 6.2** ★☆☆. Demuestra que en un cuerpo ordenado la relación $\le$ es un orden total: reflexiva, antisimétrica, transitiva y total.

**Pista.** Usa la regla 1 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).

**Solución.** Reflexiva: $a \le a$ porque $a = a$. Antisimétrica: si $a \le b$ y $b \le a$ con $a \ne b$, serían a la vez $a < b$ y $b < a$, contra la tricotomía de la regla 1. Transitiva: si $a \le b \le c$, o hay una igualdad y es inmediato, o $a < b < c$ y la regla 1 da $a < c$. Total: por la regla 1, siempre $a < b$, $a = b$ o $b < a$, así que $a \le b$ o $b \le a$.

**Ejercicio 6.3** ★☆☆. Resuelve y escribe la solución como intervalos: (a) $5 - 3x \ge 11$; (b) $x^2 > 4x$; (c) $\frac{2x + 1}{x - 4} \le 0$; (d) $|3 - x| \le 2$.

**Pista.** En (b), no dividas por $x$: pasa todo a un lado y factoriza.

**Solución.** (a) $-3x \ge 6$, $x \le -2$: $(-\infty, -2]$. (b) $x^2 - 4x = x(x - 4) > 0$: positivo fuera de las raíces, $(-\infty, 0) \cup (4, +\infty)$. Dividir por $x$ habría perdido los negativos. (c) Puntos críticos $-\tfrac12$ y $4$; el cociente es $\le 0$ en $[-\tfrac12, 4)$, con el $4$ excluido por anular el denominador. (d) $|3 - x| = |x - 3| \le 2 \Leftrightarrow 1 \le x \le 5$: $[1, 5]$.

**Ejercicio 6.4** ★★☆. Demuestra que si $0 \le a < b$, entonces $a^2 < b^2$, y que si $a, b \ge 0$ y $a^2 < b^2$, entonces $a < b$. ¿Por qué hace falta la hipótesis $a \ge 0$?

**Pista.** $b^2 - a^2 = (b - a)(b + a)$.

**Solución.** Si $0 \le a < b$, entonces $b - a > 0$ y $b + a > 0$ (porque $b > 0$ y $a \ge 0$), así que $b^2 - a^2 = (b - a)(b + a) > 0$ por O3. Para la segunda, si fuera $b \le a$, la primera parte (o la igualdad) daría $b^2 \le a^2$, contra la hipótesis. Sin $a \ge 0$ falla: $-3 < 2$ pero $9 > 4$.

**Ejercicio 6.5** ★★☆. Demuestra que en un cuerpo ordenado, si $a < b$, entonces $a < \frac{a + b}{2} < b$. Concluye que un cuerpo ordenado no tiene dos elementos «consecutivos», y que entre dos racionales siempre hay otro (la densidad del [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html)).

**Pista.** $2 = 1 + 1 > 0$ por O2, así que $\frac12 > 0$. Suma $a$ a los dos lados de $a < b$.

**Solución.** De $a < b$, sumando $a$: $2a < a + b$; sumando $b$: $a + b < 2b$. Multiplicando por $\frac12 > 0$ (regla 3 y regla 6): $a < \frac{a+b}{2} < b$. Así, entre dos elementos distintos siempre hay un tercero, y ninguno es «el siguiente» de otro. En $\mathbb{Q}$, $\frac{a+b}{2}$ es racional si $a$ y $b$ lo son.

**Ejercicio 6.6** ★★☆. Resuelve $|x - 1| + |x + 2| < 5$ separando casos según los signos de $x - 1$ y $x + 2$. Interpreta el resultado como distancias en la recta.

**Pista.** Los casos son $x < -2$, $-2 \le x < 1$ y $x \ge 1$.

**Solución.** Si $x < -2$: $-(x - 1) - (x + 2) = -2x - 1 < 5 \Leftrightarrow x > -3$, y queda $(-3, -2)$. Si $-2 \le x < 1$: $-(x - 1) + (x + 2) = 3 < 5$, siempre, y queda $[-2, 1)$. Si $x \ge 1$: $2x + 1 < 5 \Leftrightarrow x < 2$, y queda $[1, 2)$. Solución: $(-3, 2)$. Son los puntos cuya suma de distancias a $1$ y a $-2$ es menor que 5; entre $-2$ y $1$ esa suma es siempre 3, la distancia entre ellos.

**Ejercicio 6.7** ★★★. Demuestra que en $\mathbb{Z}/3 = \{0, 1, 2\}$ no existe ningún subconjunto $P$ que cumpla O1, O2 y O3, revisando a mano las posibles elecciones de $P$ (sin usar el [Corolario 6.10](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-finito-no-ordenado)).

**Pista.** Por O1, el 0 no está en $P$ y exactamente uno de $1$ y $2 = -1$ está en $P$.

**Solución.** En $\mathbb{Z}/3$, $-1 = 2$ y $-2 = 1$. O1 obliga a $0 \notin P$ y a que esté exactamente uno de 1 y 2. Si $P = \{1\}$, O2 exige $1 + 1 = 2 \in P$: falla. Si $P = \{2\}$, O2 exige $2 + 2 = 1 \in P$: falla (y O3 exige $2 \cdot 2 = 1 \in P$, que también falla). No hay más opciones.

**Ejercicio 6.8** ★★★. Demuestra la **desigualdad de las medias** para dos números: si $a, b \ge 0$, entonces $\sqrt{ab} \le \frac{a + b}{2}$, con igualdad si y solo si $a = b$. Puedes usar que todo $t \ge 0$ tiene una raíz cuadrada $\sqrt t \ge 0$ (se demuestra en el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html)).

**Pista.** Escribe $a = u^2$ y $b = v^2$ con $u, v \ge 0$ y mira $(u - v)^2$.

**Solución.** Con $u = \sqrt a$ y $v = \sqrt b$, por la regla 5, $(u - v)^2 \ge 0$, con igualdad solo si $u = v$. Desarrollando, $u^2 - 2uv + v^2 \ge 0$, es decir, $uv \le \frac{u^2 + v^2}{2}$. Como $uv \ge 0$ y $(uv)^2 = ab$, $uv = \sqrt{ab}$, y queda $\sqrt{ab} \le \frac{a + b}{2}$. La igualdad pide $u = v$, que equivale a $a = b$.

## Con la IA

### Prompt para la IA: ¿Qué axioma usé?

```
Voy a demostrar una propiedad de los números reales (por ejemplo, $-(a + b) = -a - b$ o «si $a < b$ y $c < d$, entonces $a + c < b + d$») usando solo los axiomas de cuerpo (A1 a A4, M1 a M4, D) y de orden (O1 a O3). Revisa mi demostración línea por línea: para cada paso, dime qué axioma lo justifica o si estoy usando algo que todavía no demostré. No me des la demostración correcta hasta que yo lo intente dos veces.
```

### Prompt para la IA: Inecuaciones con trampa

```
Propónme cinco inecuaciones racionales y con valor absoluto, de dificultad creciente, en las que el error típico (multiplicar por un denominador de signo desconocido, olvidar excluir un cero del denominador, quitar las barras mal) cambie la respuesta. Cuando te mande mi solución, dime si es correcta y, si no, dame un valor concreto de $x$ que esté en mi respuesta y no cumpla la inecuación, o al revés.
```

## La idea clave

Los reales se describen con tres bloques de reglas: nueve axiomas de cuerpo para la suma y el producto, tres de orden que dicen qué números son positivos y el axioma del supremo que tapa los huecos. Desde los dos primeros salen como teoremas todas las reglas de la escuela: $0 \cdot a = 0$, menos por menos es más, la desigualdad se invierte al multiplicar por un negativo, los cuadrados no son negativos y $1 > 0$; por eso un cuerpo finito no se puede ordenar. El valor absoluto mide distancias y cumple la desigualdad triangular, con igualdad cuando los sumandos no tienen signos opuestos. Una inecuación se resuelve mirando dónde cambia el signo, y $|x - a| < \varepsilon$ es un intervalo centrado en $a$.

## Pruébate

### Pruébate

- **¿Qué axioma de cuerpo no cumple $\mathbb{Z}$?**
  Respuesta: El inverso del producto (M4): por ejemplo, $2$ no tiene inverso entero.
- **¿Por qué $-1 < 0$ en cualquier cuerpo ordenado?**
  Respuesta: Porque $-1 < 0$ significa que $0 - (-1) = 1$ es positivo, y $1 > 0$ es la regla 5.
- **Si $a < b$, ¿qué relación hay entre $-3a$ y $-3b$?**
  Respuesta: $-3a > -3b$: multiplicar por un negativo invierte la desigualdad.
- **¿Cuánto vale $|a + b|$ si $a = 7$ y $b = -2$, y cuánto $|a| + |b|$?**
  Respuesta: $5$ y $9$: la desigualdad triangular es estricta porque $a$ y $b$ tienen signos opuestos.
- **¿Por qué el $-2$ no está en la solución de $\frac{x - 1}{x + 2} \ge 0$?**
  Respuesta: Porque ahí el denominador vale 0 y la expresión no está definida.
- **Escribe $|x + 1| < 0{,}1$ como intervalo.**
  Respuesta: $(-1{,}1;\ -0{,}9)$, el entorno de centro $-1$ y radio $0{,}1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuerpo ordenado no arquimediano y por qué en él existen números «infinitamente pequeños»?
   Pista: busca «non-Archimedean ordered field» y el cuerpo de las funciones racionales.
2. ¿Qué dice el teorema de Tarski sobre la teoría de los cuerpos reales cerrados, y por qué es decidible?
   Pista: busca «Tarski real closed fields decidability».
3. ¿Qué es la eliminación de cuantificadores por descomposición algebraica cilíndrica y qué programas la usan para resolver sistemas de inecuaciones?
   Pista: busca «cylindrical algebraic decomposition Collins».
4. ¿Qué significa en Lean y Mathlib la clase de los cuerpos ordenados y cómo se declara un cuerpo ordenado completo?
   Pista: busca «Mathlib ordered field ConditionallyCompleteLinearOrderedField».
5. ¿Cómo garantiza la aritmética de intervalos que el resultado de un cálculo con flotantes contiene el valor exacto, y qué es el redondeo dirigido de la norma IEEE 754?
   Pista: busca «interval arithmetic directed rounding IEEE 754».

## Para saber más

### Para saber más

- [Book of Proof](https://richardhammack.github.io/BookOfProof/) · el libro gratuito de Richard Hammack, con demostraciones sobre desigualdades y valor absoluto para quien empieza, en inglés
- [Inequality solvers en SymPy](https://docs.sympy.org/latest/modules/solvers/inequalities.html) · la documentación de solve_univariate_inequality y de las demás funciones para inecuaciones, en inglés
- [math.isclose](https://docs.python.org/3/library/math.html#math.isclose) · la documentación de Python sobre la comparación con tolerancia, en inglés
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo de David Goldberg sobre por qué los flotantes no cumplen las reglas de los reales, en inglés

---

# El axioma del supremo

*Los racionales llenan la recta de puntos y aun así dejan huecos: el conjunto de las fracciones con cuadrado menor que 2 no tiene una menor cota racional. Un solo axioma tapa todos los huecos a la vez: todo conjunto de reales no vacío y acotado tiene una menor cota superior. De esa frase salen la propiedad arquimediana, la densidad de los racionales y de los irracionales, la existencia de √2 y de todas las raíces, y la parte entera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/07-supremo.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Conjuntos acotados, cotas superiores e inferiores

Imagina un ascensor con un cartel que dice «carga máxima: 600 kg». Ese número es un techo: ningún grupo que entre puede pesar más. Pero 700 kg también sería un techo verdadero, y 1.000 kg también. Lo que interesa del cartel no es cualquier techo, sino el más ajustado. En la recta numérica pasa lo mismo: un conjunto de números puede tener muchos techos, y la pregunta de este capítulo es si siempre hay uno que sea el más bajo de todos.

En los [capítulos 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) y [6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html) la recta quedó a medio llenar. Los racionales están por todas partes, pero el conjunto de las fracciones cuyo cuadrado es menor que 2 se acerca a un punto que no es una fracción. Los reales se presentaron como un **cuerpo ordenado** (*ordered field*) con un axioma más, el de completitud, que quedó anunciado. Aquí se enuncia, se entiende y se usa.

**Definición 7.1** (cotas y conjuntos acotados). Sea $A\subseteq\mathbb{R}$.

- Un número $u\in\mathbb{R}$ es una **cota superior** (*upper bound*) de $A$ si $a\le u$ para todo $a\in A$. Si $A$ tiene alguna cota superior, se dice **acotado superiormente** (*bounded above*).
- Un número $\ell\in\mathbb{R}$ es una **cota inferior** (*lower bound*) de $A$ si $\ell\le a$ para todo $a\in A$. Si tiene alguna, se dice **acotado inferiormente** (*bounded below*).
- $A$ es **acotado** (*bounded*) si lo es superior e inferiormente.

Es la misma definición que en el [capítulo de órdenes de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html), ahora dentro de $\mathbb{R}$ con su orden usual. Ejemplo: $A=[1,3)$ tiene como cotas superiores a todos los $u\ge3$ y como cotas inferiores a todos los $\ell\le1$; es acotado. Contraejemplo: $\mathbb{N}=\{0,1,2,\dots\}$ está acotado inferiormente por $0$ (y por $-5$), pero no superiormente, como se demostrará en la sección de Arquímedes. Y el conjunto vacío es un caso raro: todo número es cota superior de $\varnothing$, porque no hay ningún elemento que lo contradiga.

*Diagrama: **Las cotas de $A=[1,3)$ sobre la recta.** El intervalo $A$ va pintado en azul, con un punto lleno en 1 y un círculo vacío en 3. A la derecha, en rosa, la semirrecta $[3,\infty)$ de todas las cotas superiores; a la izquierda, en verde, la semirrecta $(-\infty,1]$ de todas las cotas inferiores. Las flechas marcan las dos cotas más ajustadas: el 3, que no pertenece a $A$, y el 1, que sí pertenece.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-1))

Fíjate en que las cotas superiores forman una semirrecta: si $u$ es cota superior, todo número mayor que $u$ también lo es. Por eso no tiene sentido buscar la cota superior más grande, sino la más pequeña.

## Supremo e ínfimo: la menor de las cotas

**Definición 7.2** (supremo, ínfimo, máximo y mínimo). Sea $A\subseteq\mathbb{R}$.

- Un número $s$ es el **supremo** (*supremum*, *least upper bound*) de $A$, y se escribe $s=\sup A$, si (i) $s$ es cota superior de $A$ y (ii) $s\le u$ para toda cota superior $u$ de $A$.
- Un número $t$ es el **ínfimo** (*infimum*, *greatest lower bound*) de $A$, $t=\inf A$, si es cota inferior y $\ell\le t$ para toda cota inferior $\ell$.
- Si el supremo pertenece a $A$, se llama **máximo** (*maximum*), $\max A$; si el ínfimo pertenece a $A$, **mínimo** (*minimum*), $\min A$.

Ejemplo: $\sup[1,3)=3$ e $\inf[1,3)=1$; el ínfimo es mínimo y el supremo no es máximo. Otro: $\sup\{1-\tfrac1n : n\in\mathbb{N}_{\ge1}\}=1$, y tampoco es máximo, porque $1-\tfrac1n<1$ para todo $n$. Contraejemplo: $\mathbb{N}$ no tiene supremo en $\mathbb{R}$, porque no tiene ninguna cota superior.

**Proposición 7.3** (el supremo es único). Un conjunto tiene a lo sumo un supremo y a lo sumo un ínfimo.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-unico).** Si $s$ y $s'$ son supremos de $A$, los dos son cotas superiores. Por (ii) aplicado a $s$, $s\le s'$; aplicado a $s'$, $s'\le s$. Por la antisimetría del orden, $s=s'$. Para el ínfimo es igual. $\blacksquare$

∎

*Diagrama: **Tres conjuntos, tres situaciones.** Arriba, $[0,1]$: tiene supremo 1 y además es máximo (punto lleno). En el medio, $[0,1)$: el supremo sigue siendo 1, pero queda fuera del conjunto (círculo vacío). Abajo, $[0,\infty)$: la flecha sigue sin fin hacia la derecha; no hay cota superior y por eso no hay supremo. En cada fila, la columna de la derecha resume si hay cota, supremo y máximo.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-2))

La condición (ii) es difícil de comprobar directamente, porque habla de todas las cotas. La forma práctica es mirar desde adentro: $s$ es el supremo cuando ningún número menor que $s$ es cota, es decir, cuando por debajo de $s$, tan cerca como se quiera, siempre hay elementos de $A$.

**Proposición 7.4** (caracterización del supremo con ε). Sea $s$ una cota superior de $A$. Entonces $s=\sup A$ si y solo si para todo $\varepsilon>0$ existe $a\in A$ con $s-\varepsilon<a$.

La idea de la demostración: «$s-\varepsilon$ no es cota» y «hay un elemento de $A$ por encima de $s-\varepsilon$» dicen exactamente lo mismo.

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps).** ($\Rightarrow$) Si $s=\sup A$ y $\varepsilon>0$, entonces $s-\varepsilon<s$, así que $s-\varepsilon$ no es cota superior (si lo fuera, (ii) daría $s\le s-\varepsilon$). Que no sea cota quiere decir que algún $a\in A$ cumple $a>s-\varepsilon$.

($\Leftarrow$) Sea $u$ una cota superior y supongamos $u<s$. Con $\varepsilon=s-u>0$, la hipótesis da $a\in A$ con $a>s-\varepsilon=u$, y $u$ no sería cota. Luego $s\le u$ para toda cota $u$: se cumple (ii). $\blacksquare$

∎

*Diagrama: **La franja de ancho ε debajo del supremo.** Los puntos $1-\tfrac1n$ se amontonan contra $s=1$. La franja rosa es $(s-\varepsilon,s]$ con $\varepsilon=0{,}15$: el primer punto que entra es $1-\tfrac17\approx0{,}857$, y desde ahí entran todos los siguientes. Debajo, la misma franja con $\varepsilon=0{,}06$: ahora el primero que entra es $1-\tfrac1{17}\approx0{,}941$. Por pequeña que sea la franja, nunca queda vacía.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-3))

**Ejemplo 7.5** (el supremo de 1 − 1/n). Sea $A=\{1-\tfrac1n : n\in\mathbb{N}_{\ge1}\}=\{0,\tfrac12,\tfrac23,\tfrac34,\dots\}$. El 1 es cota superior, porque $1-\tfrac1n<1$. Dado $\varepsilon>0$, si se encuentra un $n$ con $\tfrac1n<\varepsilon$, entonces $1-\tfrac1n>1-\varepsilon$, y por la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps) $\sup A=1$. Que ese $n$ exista para todo $\varepsilon$ parece evidente, pero no se sigue de los axiomas de cuerpo ordenado: es la **propiedad arquimediana** (*Archimedean property*), que se demuestra más abajo con el axioma del supremo.

> **Laboratorio interactivo: La franja del supremo: en {1 − 1/n}, mueve ε y mira el primer elemento que entra en (s − ε, s]**
>
> Elige el conjunto y mueve $\varepsilon$ con el deslizador. La franja $(s-\varepsilon,s]$ se pinta sobre la recta, los elementos que caen adentro se encienden y la lectura dice cuál es el primer $n$ que entra, calculado con aritmética exacta, y por qué todos los siguientes también entran. Lleva $\varepsilon$ a su valor más pequeño: el $n$ crece, pero siempre existe.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/07-supremo.html#07-lab-3

Ínfimo y supremo son simétricos: al mirar la recta en un espejo, uno se convierte en el otro. Si $-A=\{-a : a\in A\}$, las cotas inferiores de $A$ son exactamente los opuestos de las cotas superiores de $-A$, porque $\ell\le a\Leftrightarrow -a\le-\ell$. Por eso $\inf A=-\sup(-A)$ cada vez que uno de los dos existe, y todo lo que se diga del supremo vale, dado vuelta, para el ínfimo.

## El axioma del supremo

¿Tiene supremo todo conjunto no vacío y acotado superiormente? En $\mathbb{Q}$, no. El [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) mostró que $\{x\in\mathbb{Q} : x^2<2\}$ está acotado por 2, pero que cualquier cota racional se puede mejorar con otra cota racional más pequeña: no hay una menor. La recta racional tiene un hueco justo donde debería estar $\sqrt2$, y en el cuerpo ordenado $\mathbb{Q}$ nada lo prohíbe. Hace falta pedirlo.

> **Imagínalo así.** Piensa en una regla de carpintero que solo tuviera marcas en las fracciones. Por densas que sean las marcas, una diagonal de un cuadrado de lado 1 no cae en ninguna: siempre queda entre dos. El axioma del supremo es la promesa de que la regla verdadera no tiene esos huecos: si una fila de marcas se acerca a un punto desde la izquierda sin pasarlo, ese punto existe en la regla.

**Definición 7.6** (axioma del supremo). Todo subconjunto $A\subseteq\mathbb{R}$ no vacío y acotado superiormente tiene supremo en $\mathbb{R}$.

Este es el **axioma del supremo** o **axioma de completitud** (*least upper bound property*, *completeness axiom*). Con los axiomas de cuerpo y de orden del [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html), completa la definición: los reales son un **cuerpo ordenado completo** (*complete ordered field*). Las dos hipótesis son necesarias: $\varnothing$ no tiene supremo (todo real es cota, y no hay una menor) y $\mathbb{N}$ tampoco (no tiene cotas).

*Diagrama: **El hueco de los racionales y el axioma que lo tapa.** Arriba, la recta racional: los puntos azules de $A=\{x\in\mathbb{Q}:x^2<2\}$ suben hacia la derecha y las cotas racionales en rosa, $1{,}5$, $1{,}42$, $1{,}415$, $1{,}4143$, bajan hacia ellos; en medio queda un círculo vacío con un signo de interrogación, porque ninguna cota racional es la menor. Abajo, la recta real: el mismo conjunto y las mismas cotas, y en el lugar del hueco un punto lleno, $\sup A=\sqrt2$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-4))

**Corolario 7.7** (la versión del ínfimo). Todo subconjunto de $\mathbb{R}$ no vacío y acotado inferiormente tiene ínfimo.

**Demostración · [Corolario 7.7](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-infimo).** Si $A$ es no vacío y acotado inferiormente por $\ell$, entonces $-A$ es no vacío y acotado superiormente por $-\ell$. Por el axioma tiene supremo $s$, y $-s$ es el ínfimo de $A$ por la simetría de la sección anterior. $\blacksquare$

∎

> **Laboratorio interactivo: Busca el supremo: arrastra una cota hacia abajo hasta que deja de ser cota**
>
> Elige un conjunto y arrastra la línea rosa (o usa el deslizador) desde la derecha hacia la izquierda. Mientras es cota, la lectura lo confirma; cuando deja de serlo, señala un elemento concreto del conjunto que la supera. Compara los conjuntos con máximo, donde la última cota es un elemento, con los que no lo tienen, donde la última cota queda fuera, y con $\{x : x^2<2\}$, donde ninguna marca del deslizador es exactamente el supremo.
>
> Arrastra sobre la recta para mover la cota, o usa el deslizador (con el teclado, de a una milésima).
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/07-supremo.html#07-lab-1

La palabra «completo» se ganó su lugar en la historia del cálculo. En el siglo XIX, Bernard Bolzano, Augustin Cauchy y otros demostraban teoremas como el del valor intermedio sin una definición precisa de los números reales, apoyados en la idea de que la recta «no tiene agujeros». Richard Dedekind contó que la idea de definir esa continuidad con precisión se le ocurrió el 24 de noviembre de 1858, mientras preparaba sus primeras clases de cálculo, y la publicó en 1872 en *Continuidad y números irracionales*. Allí no la pide como axioma: construye los reales y demuestra que no tienen huecos. Esa construcción es el tema del [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html).

Todo el análisis descansa sobre este axioma. Que una sucesión creciente y acotada converja, que una función continua que cambia de signo tenga un cero o que una función continua en $[a,b]$ alcance su máximo son, en el fondo, el axioma del supremo aplicado a un conjunto bien elegido. Esos teoremas están en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html) y en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html). Aquí se sacan las cuatro consecuencias que necesita cualquier curso: Arquímedes, densidad, raíces y parte entera.

## La propiedad arquimediana

Con una regla de 30 cm se puede medir la distancia a la Luna si uno tiene paciencia: basta colocarla una vez detrás de otra suficientes veces. Con un paso de un milímetro también se pasa cualquier distancia. Esa certeza, que un paso fijo repetido muchas veces supera cualquier medida, tiene nombre propio. Aparece en los *Elementos* de Euclides (libro V, definición 4) y Arquímedes la toma como postulado en *Sobre la esfera y el cilindro*, atribuyéndola a Eudoxo; el nombre «arquimediana» se lo dio Otto Stolz en la década de 1880.

**Teorema 7.8** (propiedad arquimediana). $\mathbb{N}$ no está acotado superiormente en $\mathbb{R}$. Equivalentemente, para todo $\varepsilon>0$ y todo $M\in\mathbb{R}$ existe $n\in\mathbb{N}$ con $n\varepsilon>M$.

La idea de la demostración: si los naturales tuvieran un techo, tendrían uno más bajo, el supremo $s$; pero entonces algún natural estaría por encima de $s-1$, y su siguiente estaría por encima de $s$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-arquimedes).** Supongamos que $\mathbb{N}$ está acotado superiormente. Como no es vacío, el axioma del supremo da $s=\sup\mathbb{N}$. Por la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps) con $\varepsilon=1$, existe $n\in\mathbb{N}$ con $n>s-1$. Entonces $n+1>s$ y $n+1\in\mathbb{N}$, así que $s$ no es cota: contradicción.

Para la segunda forma: dados $\varepsilon>0$ y $M$, el número $M/\varepsilon$ no es cota de $\mathbb{N}$, así que hay $n\in\mathbb{N}$ con $n>M/\varepsilon$, es decir, $n\varepsilon>M$. Recíprocamente, con $\varepsilon=1$ la segunda forma dice que ningún $M$ es cota de $\mathbb{N}$. $\blacksquare$

∎

**Corolario 7.9** (formas de usar a Arquímedes). (1) Para todo $\varepsilon>0$ existe $n\in\mathbb{N}_{\ge1}$ con $\tfrac1n<\varepsilon$. (2) Si $x\ge0$ y $x\le\tfrac1n$ para todo $n\in\mathbb{N}_{\ge1}$, entonces $x=0$. (3) $\inf\{\tfrac1n : n\in\mathbb{N}_{\ge1}\}=0$.

**Demostración · [Corolario 7.9](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-1n).** (1) Por el [Teorema 7.8](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-arquimedes) con $M=1$ hay $n$ con $n\varepsilon>1$; ese $n$ no es 0, y $\tfrac1n<\varepsilon$. (2) Si fuera $x>0$, por (1) con $\varepsilon=x$ habría $n$ con $\tfrac1n<x$. (3) El 0 es cota inferior, y por (1) ningún $\varepsilon>0$ lo es; aplica la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps) a $-A$ (por simetría, $\inf A=-\sup(-A)$). $\blacksquare$

∎

La parte (2) es la que más se usa en análisis: para probar que dos números $x$ e $y$ son iguales, basta probar que $|x-y|$ es menor que cualquier $\tfrac1n$. Y con (1) queda cerrado el [Ejemplo 7.5](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-ej-1-1n): el supremo de $\{1-\tfrac1n\}$ es 1.

*Diagrama: **Pasos de tamaño ε hasta pasar a M.** Sobre la recta de 0 a $M=1$, pasos rosados de tamaño $\varepsilon=0{,}15$ uno detrás de otro: con 6 pasos se llega a $0{,}9$, todavía antes de $M$, y el séptimo cae en $1{,}05$, ya pasado. Debajo, el razonamiento de la demostración en tres cajas: si $\mathbb{N}$ tuviera techo, tendría supremo $s$; algún $n$ cae en la franja $(s-1,s]$; y entonces $n+1$ queda a la derecha de $s$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-5))

> **Laboratorio interactivo: Arquímedes: elige un ε pequeño y mira cuántos pasos de tamaño ε hacen falta para pasar a M**
>
> Elige $\varepsilon=a\cdot10^{-d}$ con los dos deslizadores y la distancia $M$ con el tercero. La recta muestra los pasos (si son demasiados para dibujarlos, una banda con la cuenta de pasos, y el final se ve en la lupa) y la lectura da el menor $n$ con $n\varepsilon>M$, calculado con enteros exactos, junto con $(n-1)\varepsilon\le M$. Lleva $d$ al extremo: el número de pasos tiene muchas cifras, pero siempre es un natural.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/07-supremo.html#07-lab-2

**Observación 7.10** (cuerpos ordenados que no son arquimedianos). La propiedad arquimediana no sale de los axiomas de cuerpo ordenado solos. Hay cuerpos ordenados que contienen elementos «infinitamente grandes», mayores que todo natural, como el de las fracciones de polinomios $p(t)/q(t)$ ordenadas por su comportamiento cuando $t$ crece: allí $t>n$ para todo $n$. En ese cuerpo el conjunto de los naturales está acotado por $t$ y no tiene supremo, así que tampoco es completo. Los números infinitesimales del análisis no estándar viven en cuerpos así.

## Densidad de los racionales y de los irracionales en la recta

El [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html) mostró que entre dos fracciones siempre hay otra. Ahora la pregunta es más fuerte: entre dos **reales** cualesquiera, por cercanos que estén, ¿hay siempre una fracción? Piensa en una regla con marcas cada $\tfrac1n$: si el intervalo $(a,b)$ es más ancho que la separación entre marcas, alguna marca tiene que caer adentro. Arquímedes dice que siempre se puede achicar la separación lo suficiente.

**Teorema 7.11** (densidad de los racionales). Si $a<b$ son reales, existe $r\in\mathbb{Q}$ con $a<r<b$.

La idea de la demostración: se eligen marcas con separación $\tfrac1n<b-a$ y se toma la primera marca a la derecha de $a$; no puede saltarse el intervalo.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-densidad).** Por el [Corolario 7.9](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-1n) hay $n\in\mathbb{N}_{\ge1}$ con $\tfrac1n<b-a$. Sea $m=\lfloor na\rfloor+1$, donde $\lfloor\cdot\rfloor$ es la parte entera, cuya existencia se demuestra al final del capítulo sin usar este teorema. Entonces $m-1\le na<m$, y dividiendo por $n$,

$$
a<\frac mn\le a+\frac1n<a+(b-a)=b.
$$

El racional $r=m/n$ cumple $a<r<b$. $\blacksquare$

∎

**Corolario 7.12** (densidad de los irracionales). Si $a<b$ son reales, existe un irracional $t$ con $a<t<b$. En consecuencia, todo intervalo abierto no vacío contiene infinitos racionales e infinitos irracionales.

**Demostración · [Corolario 7.12](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-densidad-irr).** Aplica el [Teorema 7.11](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-densidad) a $a-\sqrt2<b-\sqrt2$: hay un racional $r$ con $a-\sqrt2<r<b-\sqrt2$, y $t=r+\sqrt2$ cumple $a<t<b$. Es irracional, porque si lo fuera, $\sqrt2=t-r$ sería racional, y el [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) demostró que no lo es. (La existencia de $\sqrt2$ como real se demuestra en la sección siguiente.) Para la segunda parte, si solo hubiera finitos racionales en $(a,b)$, entre $a$ y el menor de ellos no habría ninguno. Lo mismo con los irracionales. $\blacksquare$

∎

*Diagrama: **Un racional y un irracional entre $a=1{,}4142$ y $b=1{,}4143$, con lupa.** Arriba, la recta de 1 a 2 con el intervalo $(a,b)$ tan angosto que parece un punto. La lupa lo agranda: las marcas de la regla de paso $\tfrac1{10001}$, más fino que $b-a=0{,}0001$, y la primera marca a la derecha de $a$, $m/n=14144/10001\approx1{,}414259$, adentro. En rosa, el irracional $r+\sqrt2$ que da el corolario: como $a-\sqrt2<0<b-\sqrt2$, sirve $r=0$, y el irracional es el propio $\sqrt2\approx1{,}414214$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-6))

> **Laboratorio interactivo: Un racional entre dos reales: arrastra a < b, achica el paso 1/n hasta que cabe y mira el racional m/n que cae entre ellos**
>
> Arrastra los puntos $a$ y $b$ sobre la recta (o usa sus deslizadores) y elige el denominador $n$. Las marcas $k/n$ aparecen como una regla. La lectura dice si alguna marca cae en $(a,b)$, cuál es $m=\lfloor na\rfloor+1$ y el $n$ que garantiza Arquímedes, $n>1/(b-a)$. Acerca mucho $a$ y $b$ y busca el $n$ más chico que funciona: a veces alcanza con uno menor que el garantizado.
>
> Arrastra a o b sobre la recta de arriba; los deslizadores mueven de a una milésima.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/07-supremo.html#07-lab-4

La densidad tiene una consecuencia que choca con la intuición. Entre dos racionales hay un irracional y entre dos irracionales hay un racional, así que los dos conjuntos están completamente entremezclados. Pero el [capítulo de cardinalidad de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html) mostró que los racionales caben en una lista y los irracionales no: son muchísimos más, aunque ninguno de los dos deje un hueco libre para el otro.

## Existencia de √2 y de las raíces n-ésimas

Hasta aquí se usó $\sqrt2$ como si existiera. En $\mathbb{Q}$ no existe, y los axiomas de cuerpo ordenado no la crean. El axioma del supremo sí: $\sqrt2$ es el supremo del conjunto de los números con cuadrado menor que 2, y hay que demostrar que ese supremo, al cuadrado, da exactamente 2.

**Teorema 7.13** (existencia de √2). Existe un único real $s>0$ con $s^2=2$.

La idea de la demostración: sea $s$ el supremo de $A=\{x\in\mathbb{R}:x^2<2\}$. Si $s^2<2$, un poco más a la derecha sigue habiendo cuadrados menores que 2, y $s$ no sería cota. Si $s^2>2$, un poco más a la izquierda todavía hay una cota, y $s$ no sería la menor. Solo queda $s^2=2$.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-raiz2).** $A$ no es vacío ($1\in A$) y está acotado por 2: si $x>2$, entonces $x^2>4>2$. Sea $s=\sup A$; como $1\in A$, $s\ge1$.

*Si $s^2<2$.* Sea $h=\dfrac{2-s^2}{2s+1}$. Es positivo y menor que 1, porque $2-s^2\le1<2s+1$. Como $h^2<h$,

$$
(s+h)^2=s^2+2sh+h^2<s^2+h(2s+1)=2.
$$

Entonces $s+h\in A$ y $s+h>s$: $s$ no es cota. Contradicción.

*Si $s^2>2$.* Sea $k=\dfrac{s^2-2}{2s}$. Es positivo y $k<s$, porque $s^2-2<2s^2$. Entonces

$$
(s-k)^2=s^2-2sk+k^2>s^2-2sk=2.
$$

Si algún $x\in A$ cumpliera $x>s-k>0$, sería $x^2>(s-k)^2>2$, contra $x\in A$. Así que $s-k$ es una cota superior menor que $s$. Contradicción.

Por la tricotomía, $s^2=2$. Para la unicidad, si $0<s<s'$, entonces $s^2<s s'<s'^2$, y no pueden ser los dos iguales a 2. $\blacksquare$

∎

*Diagrama: **Las dos ramas de la demostración de $\sqrt2$.** Arriba, la caja «$s=\sup\{x:x^2<2\}$» se abre en tres ramas por tricotomía. A la izquierda, si $s^2<2$, el número $s+h$ con $h=(2-s^2)/(2s+1)$ todavía está en el conjunto: $s$ no es cota, contradicción. A la derecha, si $s^2>2$, el número $s-k$ con $k=(s^2-2)/(2s)$ todavía es cota: $s$ no es la menor, contradicción. En el centro, la única rama que sobrevive: $s^2=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-7))

> **Laboratorio interactivo: √2 existe: sigue las dos ramas de la prueba sobre el supremo s de {x : x² < 2} y mira cómo s² < 2 y s² > 2 llevan a contradicción**
>
> Elige con el deslizador un candidato racional $s$ a supremo. Si $s^2<2$, el laboratorio calcula el $h$ de la demostración y muestra que $s+h$ sigue en el conjunto; si $s^2>2$, calcula el $k$ y muestra que $s-k$ sigue siendo cota. Todo con fracciones exactas. Pulsa «Reemplazar $s$» para tomar el número nuevo como candidato y repítelo: los candidatos se acercan a $\sqrt2$ sin tocarlo nunca, porque ningún racional tiene cuadrado 2.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/07-supremo.html#07-lab-5

La rama $s^2>2$ esconde un algoritmo famoso. El reemplazo $s\mapsto s-k=s-\frac{s^2-2}{2s}=\frac12\left(s+\frac2s\right)$ es el **método babilónico** o de Herón para calcular raíces cuadradas, que hoy se reconoce como el método de Newton aplicado a $x^2-2$. Cada vez que se aplica, el número de cifras correctas se duplica, aproximadamente. En el laboratorio se ve: $\tfrac32$, $\tfrac{17}{12}$, $\tfrac{577}{408}$, $\tfrac{665857}{470832}$.

La misma idea, con una desigualdad más, da todas las raíces.

**Teorema 7.14** (raíces n-ésimas). Para todo real $a>0$ y todo $n\in\mathbb{N}_{\ge1}$ existe un único real $s>0$ con $s^n=a$. Se escribe $s=\sqrt[n]a$ o $a^{1/n}$.

La idea de la demostración: la misma que para $\sqrt2$, con la factorización $z^n-y^n=(z-y)(z^{n-1}+z^{n-2}y+\dots+y^{n-1})$, que para $0\le y<z$ da

$$
z^n-y^n\le(z-y)\,n\,z^{n-1}.\tag{7.1}
$$

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-raices).** Sea $A=\{x\ge0 : x^n<a\}$. Contiene a $0$ y a $t=\frac a{1+a}$, que cumple $0<t<1$ y $t<a$, así que $t^n\le t<a$. Está acotado por $\max(1,a)$: si $x>\max(1,a)$, entonces $x^n\ge x>a$. Sea $s=\sup A\ge t>0$.

*Si $s^n<a$.* Elige $h$ con $0<h<1$ y $h<\dfrac{a-s^n}{n(s+1)^{n-1}}$. Por [(7.1)](https://aaramirez.github.io/mate-numeros/07-supremo.html#eq:c07-cota) con $y=s$ y $z=s+h$, $(s+h)^n-s^n\le h\,n(s+h)^{n-1}\le h\,n(s+1)^{n-1}<a-s^n$. Así $(s+h)^n<a$ y $s+h\in A$: $s$ no es cota.

*Si $s^n>a$.* Sea $k=\dfrac{s^n-a}{n s^{n-1}}$, que cumple $0<k<\frac sn\le s$. Si $s-k\le x<s$, por [(7.1)](https://aaramirez.github.io/mate-numeros/07-supremo.html#eq:c07-cota) con $y=x$ y $z=s$, $s^n-x^n\le(s-x)\,n s^{n-1}\le k\,n s^{n-1}=s^n-a$, así que $x^n\ge a$ y $x\notin A$. Si $x\ge s$, también $x^n\ge s^n>a$. Entonces $s-k$ es cota de $A$ y es menor que $s$.

Las dos ramas son imposibles, así que $s^n=a$. La unicidad sale de que $x\mapsto x^n$ es estrictamente creciente en $[0,\infty)$: si $0\le y<z$, multiplicando la desigualdad $n$ veces, $y^n<z^n$. $\blacksquare$

∎

Con las raíces se definen las potencias racionales, $a^{m/n}=(\sqrt[n]a)^m$, y con supremos, las potencias reales: para $a>1$, $a^x=\sup\{a^r : r\in\mathbb{Q},\ r<x\}$. Esa definición, junto con las funciones exponencial y logaritmo, se estudia en [Funciones](https://aaramirez.github.io/mate-funciones/temario.html).

## La parte entera

Un estacionamiento cobra por hora completa empezada; una edad se cuenta en años cumplidos; un programa reparte 17 tareas entre 5 procesos y le toca 3 a cada uno. Detrás de las tres cuentas está la misma operación: redondear hacia abajo al entero más cercano.

**Teorema 7.15** (parte entera). Para todo $x\in\mathbb{R}$ existe un único $m\in\mathbb{Z}$ con $m\le x<m+1$. Ese entero se llama **parte entera** o **piso** (*floor*) de $x$ y se escribe $\lfloor x\rfloor$.

La idea de la demostración: Arquímedes pone a $x$ entre dos enteros, y el buen orden de los naturales elige el primer entero que lo pasa.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-parte-entera).** Por el [Teorema 7.8](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-arquimedes) hay $N\in\mathbb{N}$ con $N>|x|$, así que $-N<x<N$. Sea $T=\{j\in\mathbb{N} : j-N>x\}$. No es vacío, porque $2N-N=N>x$. Por el principio del buen orden del [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html), $T$ tiene un mínimo $j_0$. No es $0$, porque $0-N=-N<x$. Entonces $j_0-1\in\mathbb{N}$ y no está en $T$: $(j_0-1)-N\le x$. Con $m=j_0-1-N\in\mathbb{Z}$ queda $m\le x<m+1$.

Si $m'$ es otro entero con $m'\le x<m'+1$, restando las desigualdades se obtiene $-1<m-m'<1$, y el único entero en ese intervalo es el 0. $\blacksquare$

∎

Ejemplos: $\lfloor3{,}5\rfloor=3$, $\lfloor5\rfloor=5$ y $\lfloor-3{,}5\rfloor=-4$, no $-3$: el piso redondea hacia abajo, también en los negativos. El **techo** (*ceiling*) $\lceil x\rceil=-\lfloor-x\rfloor$ es el menor entero mayor o igual que $x$. Y la **parte fraccionaria** (*fractional part*) $x-\lfloor x\rfloor$ siempre está en $[0,1)$.

*Diagrama: **La escalera de la parte entera.** La gráfica de $y=\lfloor x\rfloor$ entre $x=-3$ y $x=3$: seis escalones horizontales, cada uno con un punto lleno a la izquierda (el valor se alcanza) y un círculo vacío a la derecha (el salto). Marcados, $\lfloor-2{,}5\rfloor=-3$, $\lfloor0{,}7\rfloor=0$ y $\lfloor2\rfloor=2$. En gris punteado, la recta $y=x$, siempre por encima o tocando cada escalón y nunca a distancia 1 o más.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/07-supremo.html#07-diagrama-8))

**Proposición 7.16** (propiedades de la parte entera). Para $x\in\mathbb{R}$ y $k\in\mathbb{Z}$: (1) $\lfloor x+k\rfloor=\lfloor x\rfloor+k$; (2) $x-1<\lfloor x\rfloor\le x$; (3) $\lfloor x\rfloor+\lfloor y\rfloor\le\lfloor x+y\rfloor\le\lfloor x\rfloor+\lfloor y\rfloor+1$.

**Demostración · [Proposición 7.16](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-piso-prop).** (1) De $\lfloor x\rfloor\le x<\lfloor x\rfloor+1$ sale $\lfloor x\rfloor+k\le x+k<\lfloor x\rfloor+k+1$, y por la unicidad, $\lfloor x+k\rfloor=\lfloor x\rfloor+k$. (2) Es la definición reescrita. (3) Sumando $\lfloor x\rfloor\le x$ y $\lfloor y\rfloor\le y$, el entero $\lfloor x\rfloor+\lfloor y\rfloor$ es menor o igual que $x+y$, y por eso que $\lfloor x+y\rfloor$, que es el mayor entero con esa propiedad. Sumando $x<\lfloor x\rfloor+1$ e $y<\lfloor y\rfloor+1$, $x+y<\lfloor x\rfloor+\lfloor y\rfloor+2$, así que $\lfloor x+y\rfloor\le\lfloor x\rfloor+\lfloor y\rfloor+1$. $\blacksquare$

∎

La división con resto de los enteros, $a=qb+r$ con $0\le r<b$, es la parte entera disfrazada: $q=\lfloor a/b\rfloor$. Sus usos en divisibilidad y congruencias están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html).

### Práctica (en la terminal): Supremos, Arquímedes y parte entera con fracciones exactas y SymPy

Vas a encerrar $\sup\{x : x^2<2\}$ entre dos fracciones por **bisección** (*bisection*), a calcular el $n$ de Arquímedes, a encontrar un racional entre dos números muy cercanos, a probar la parte entera con negativos y a preguntarle supremos a SymPy. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `supremo.py` dentro de `numeros`. En la bisección, `lo` siempre está en el conjunto y `hi` siempre es cota: es la demostración de $\sqrt2$ convertida en algoritmo.

```
"""El supremo de {x : x^2 < 2} por bisección, Arquímedes, un racional entre dos reales y la parte entera.

Uso: python supremo.py
"""
from fractions import Fraction
from math import floor
from sympy import Interval, Union, FiniteSet, Lambda, S, Symbol, imageset, solveset

# 1. Bisección exacta: lo siempre está en A = {x : x^2 < 2} y hi siempre es cota superior
lo, hi = Fraction(1), Fraction(2)
for paso in range(1, 31):
    medio = (lo + hi) / 2
    if medio * medio < 2:
        lo = medio
    else:
        hi = medio
    if paso in (1, 2, 3, 10, 20, 30):
        print(f"paso {paso:2}: {float(lo):.10f} < sup < {float(hi):.10f}   ancho = 1/{(hi - lo).denominator}")
print("¿lo^2 < 2 < hi^2?", lo * lo < 2 < hi * hi)

# 2. Arquímedes: el menor n con n * eps > M
def arquimedes(eps, M):
    return floor(M / eps) + 1

for eps, M in [(Fraction(1, 10), 1), (Fraction(1, 1000), 50), (Fraction(3, 10**9), 7)]:
    n = arquimedes(eps, M)
    print(f"eps = {eps}, M = {M}: n = {n}, n*eps = {n * eps} > M, (n-1)*eps = {(n - 1) * eps} <= M")

# 3. Un racional entre a y b: n > 1/(b - a), m = floor(n a) + 1
a, b = Fraction(14142, 10000), Fraction(14143, 10000)
n = floor(1 / (b - a)) + 1
m = floor(n * a) + 1
print(f"entre {float(a)} y {float(b)}: n = {n}, m = {m}, m/n = {Fraction(m, n)}, ¿a < m/n < b? {a < Fraction(m, n) < b}")

# 4. La parte entera, también de negativos
for x in [Fraction(7, 2), Fraction(-7, 2), Fraction(5), Fraction(-1, 3)]:
    print(f"floor({x}) = {floor(x)}")

# 5. SymPy calcula supremos de intervalos y uniones
x = Symbol("x", real=True)
print("sup [0, 1) =", Interval.Ropen(0, 1).sup, "  ¿está 1 en [0, 1)?", Interval.Ropen(0, 1).contains(1))
print("sup ([0, 1] U {2}) =", Union(Interval(0, 1), FiniteSet(2)).sup)
A = solveset(x**2 < 2, x, S.Reals)
print("{x : x^2 < 2} =", A, "  sup =", A.sup, "~", A.sup.evalf(15))
n = Symbol("n", integer=True, positive=True)
B = imageset(Lambda(n, 1 - 1 / n), S.Naturals)
try:
    print("sup {1 - 1/n} =", B.sup)
except NotImplementedError:
    print("sup {1 - 1/n}: SymPy no sabe calcularlo (NotImplementedError)")
```

2. Córrelo:

```
# Windows
python supremo.py

# macOS y Linux
python3 supremo.py
```

En esta máquina, la salida fue:

```
paso  1: 1.0000000000 < sup < 1.5000000000   ancho = 1/2
paso  2: 1.2500000000 < sup < 1.5000000000   ancho = 1/4
paso  3: 1.3750000000 < sup < 1.5000000000   ancho = 1/8
paso 10: 1.4140625000 < sup < 1.4150390625   ancho = 1/1024
paso 20: 1.4142131805 < sup < 1.4142141342   ancho = 1/1048576
paso 30: 1.4142135615 < sup < 1.4142135624   ancho = 1/1073741824
¿lo^2 < 2 < hi^2? True
eps = 1/10, M = 1: n = 11, n*eps = 11/10 > M, (n-1)*eps = 1 <= M
eps = 1/1000, M = 50: n = 50001, n*eps = 50001/1000 > M, (n-1)*eps = 50 <= M
eps = 3/1000000000, M = 7: n = 2333333334, n*eps = 3500000001/500000000 > M, (n-1)*eps = 6999999999/1000000000 <= M
entre 1.4142 y 1.4143: n = 10001, m = 14144, m/n = 14144/10001, ¿a < m/n < b? True
floor(7/2) = 3
floor(-7/2) = -4
floor(5) = 5
floor(-1/3) = -1
sup [0, 1) = 1   ¿está 1 en [0, 1)? False
sup ([0, 1] U {2}) = 2
{x : x^2 < 2} = Interval.open(-sqrt(2), sqrt(2))   sup = sqrt(2) ~ 1.41421356237310
sup {1 - 1/n}: SymPy no sabe calcularlo (NotImplementedError)
```

**Qué observar:** después de 30 pasos, `lo` y `hi` son fracciones exactas separadas por $1/2^{30}$, una con cuadrado menor que 2 y otra con cuadrado mayor: el supremo queda encerrado, pero ninguna fracción lo alcanza. El $n$ de Arquímedes es siempre $\lfloor M/\varepsilon\rfloor+1$, y con $(n-1)\varepsilon\le M$ se ve que es el menor. Entre $1{,}4142$ y $1{,}4143$ el método de la demostración encuentra $14144/10001$, con denominador $n=10001>1/(b-a)$. La parte entera de $-7/2$ es $-4$. SymPy conoce el supremo de un intervalo, de una unión y del conjunto $\{x:x^2<2\}$, que resuelve como el intervalo abierto $(-\sqrt2,\sqrt2)$; el de $\{1-1/n\}$ no lo sabe calcular, aunque la [Corolario 7.9](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-1n) lo da en una línea.

> **En la práctica.** **El supremo como algoritmo.** La bisección de la práctica es la forma en que muchas bibliotecas buscan un número que no pueden escribir: `scipy.optimize.bisect` encierra un cero de una función continua entre un punto donde es negativa y otro donde es positiva, y en programación competitiva la «búsqueda binaria sobre la respuesta» encuentra el menor valor que cumple una condición que, una vez cierta, sigue siéndolo. La **aritmética de intervalos** (*interval arithmetic*) lleva la idea a cada cuenta: en lugar de un número aproximado guarda un intervalo $[\ell,u]$ con cotas garantizadas, y la biblioteca `mpmath`, que se instala con SymPy, la ofrece en su contexto `iv`. La parte entera está en cada lenguaje (`math.floor` en Python, `Math.floor` en JavaScript) y en las finanzas, al redondear centavos hacia abajo con `Decimal.quantize(..., rounding=ROUND_FLOOR)`. En Lean, la biblioteca Mathlib tiene la densidad como `exists_rat_btwn` y `exists_irrational_btwn`, y la parte entera como `Int.floor`.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Para cada conjunto, di si es acotado superior e inferiormente y, cuando existan, da su supremo, su ínfimo, su máximo y su mínimo: (a) $(-2,5]$; (b) $\{\tfrac{(-1)^n}{n} : n\in\mathbb{N}_{\ge1}\}$; (c) $\{x\in\mathbb{R} : x^2\le9\}$; (d) $\{2^{-n} : n\in\mathbb{N}\}$.

**Pista.** Escribe los primeros elementos de (b) y (d) y ubícalos en la recta. Para los ínfimos que no son mínimos, usa la [Corolario 7.9](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-1n).

**Solución.** (a) Acotado; $\sup=\max=5$, $\inf=-2$, sin mínimo. (b) Los elementos son $-1,\tfrac12,-\tfrac13,\tfrac14,\dots$; $\max=\sup=\tfrac12$ (en $n=2$) y $\min=\inf=-1$ (en $n=1$). (c) Es $[-3,3]$: máximo 3, mínimo $-3$. (d) Es $\{1,\tfrac12,\tfrac14,\dots\}$: $\max=\sup=1$; $\inf=0$ sin mínimo, porque $2^{-n}\le\tfrac1n$ para $n\ge1$ y por la [Corolario 7.9](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-1n) ningún $\varepsilon>0$ es cota inferior.

**Ejercicio 7.2** ★☆☆. Demuestra con la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps) que $\sup\{\tfrac n{n+1} : n\in\mathbb{N}\}=1$. Para $\varepsilon=0{,}01$, ¿cuál es el primer $n$ cuyo elemento entra en $(1-\varepsilon,1]$?

**Pista.** $\tfrac n{n+1}=1-\tfrac1{n+1}$.

**Solución.** Todos los elementos son menores que 1. Dado $\varepsilon>0$, por Arquímedes hay $n$ con $\tfrac1{n+1}<\varepsilon$, y entonces $\tfrac n{n+1}>1-\varepsilon$. Con $\varepsilon=0{,}01$ hace falta $n+1>100$, es decir $n\ge100$: el primero es $\tfrac{100}{101}$.

**Ejercicio 7.3** ★☆☆. Calcula $\lfloor-0{,}2\rfloor$, $\lfloor\sqrt{50}\rfloor$, $\lceil-2{,}7\rceil$ y $\lfloor\tfrac{-17}5\rfloor$. Comprueba que $\lfloor x\rfloor+\lfloor -x\rfloor$ vale $0$ si $x$ es entero y $-1$ si no.

**Pista.** $7^2=49<50<64=8^2$. Para la última parte, usa la [Proposición 7.16](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-piso-prop) (1) con $x=m+f$, $0\le f<1$.

**Solución.** $\lfloor-0{,}2\rfloor=-1$, $\lfloor\sqrt{50}\rfloor=7$, $\lceil-2{,}7\rceil=-2$, $\lfloor-3{,}4\rfloor=-4$. Si $x=m+f$ con $m=\lfloor x\rfloor$ y $0\le f<1$: si $f=0$, $\lfloor x\rfloor+\lfloor-x\rfloor=m-m=0$; si $0<f<1$, $-x=-m-1+(1-f)$ con $0<1-f<1$, así que $\lfloor-x\rfloor=-m-1$ y la suma es $-1$.

**Ejercicio 7.4** ★★☆. Sean $A,B\subseteq\mathbb{R}$ no vacíos y acotados superiormente, y $A+B=\{a+b : a\in A,\ b\in B\}$. Demuestra que $\sup(A+B)=\sup A+\sup B$.

**Pista.** Para la cota es directo. Para «es la menor», usa la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps) con $\varepsilon/2$ en cada conjunto.

**Solución.** Sean $s=\sup A$ y $t=\sup B$. Para $a\in A$, $b\in B$, $a+b\le s+t$: es cota. Dado $\varepsilon>0$, hay $a\in A$ con $a>s-\varepsilon/2$ y $b\in B$ con $b>t-\varepsilon/2$, así que $a+b>(s+t)-\varepsilon$. Por la [Proposición 7.4](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-eps), $\sup(A+B)=s+t$.

**Ejercicio 7.5** ★★☆. Sea $A$ no vacío y acotado, y $c<0$. Demuestra que $\sup(cA)=c\inf A$, donde $cA=\{ca : a\in A\}$.

**Pista.** Multiplicar por un negativo invierte las desigualdades: las cotas inferiores de $A$ se vuelven cotas superiores de $cA$.

**Solución.** Sea $t=\inf A$. Para $a\in A$, $t\le a$ y, al multiplicar por $c<0$, $ca\le ct$: $ct$ es cota superior de $cA$. Si $u$ es cota superior de $cA$, para todo $a$ es $ca\le u$, es decir $a\ge u/c$; así $u/c$ es cota inferior de $A$ y $u/c\le t$, de donde $u\ge ct$. Luego $ct$ es la menor cota: $\sup(cA)=c\inf A$.

**Ejercicio 7.6** ★★☆. Calcula $\sqrt[3]{5}$ con dos cifras decimales encerrándola entre racionales, siguiendo la demostración del [Teorema 7.14](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-raices). Después demuestra que entre $\sqrt2$ y $\sqrt3$ hay un racional con denominador 3 y di cuál.

**Pista.** $1{,}7^3=4{,}913$ y $1{,}71^3=5{,}000211$. Para la segunda parte, prueba $\tfrac43$ y $\tfrac53$ elevando al cuadrado.

**Solución.** $1{,}70^3=4{,}913<5$ y $1{,}71^3=5{,}000211>5$, así que $1{,}70<\sqrt[3]5<1{,}71$ (de hecho $\sqrt[3]5\approx1{,}70998$). Para la segunda: $(\tfrac43)^2=\tfrac{16}9\approx1{,}78<2$ y $(\tfrac53)^2=\tfrac{25}9\approx2{,}78$, que está entre 2 y 3. Como $x\mapsto x^2$ es creciente en los positivos, $\sqrt2<\tfrac53<\sqrt3$.

**Ejercicio 7.7** ★★☆. Demuestra que si $x>0$, existe $n\in\mathbb{N}$ con $n-1\le x<n$, sin usar la parte entera, solo el axioma del supremo aplicado al conjunto $\{k\in\mathbb{N} : k\le x\}$.

**Pista.** Ese conjunto es no vacío y acotado; su supremo $s$ cumple que algún $k$ está en $(s-1,s]$. Muestra que ese $k$ es el máximo.

**Solución.** $K=\{k\in\mathbb{N}:k\le x\}$ contiene al 0 y está acotado por $x$. Sea $s=\sup K$; hay $k\in K$ con $k>s-1$. Entonces $k+1>s$, así que $k+1\notin K$, es decir $k+1>x$; y como $k\in K$, $k\le x$. Con $n=k+1$ queda $n-1\le x<n$.

**Ejercicio 7.8** ★★★. Demuestra que el axioma del supremo equivale, en un cuerpo ordenado, al **principio de los intervalos encajados** (*nested intervals principle*) junto con la propiedad arquimediana: si $[a_1,b_1]\supseteq[a_2,b_2]\supseteq\cdots$, la intersección no es vacía. Haz al menos la dirección supremo ⇒ intervalos encajados.

**Pista.** Toma $s=\sup\{a_n\}$. Cada $b_m$ es cota superior de todos los $a_n$, porque $a_n\le a_{\max(n,m)}\le b_{\max(n,m)}\le b_m$.

**Solución.** Las $a_n$ crecen y las $b_n$ decrecen, y $a_n\le b_n$. Para $n,m$ cualesquiera, con $p=\max(n,m)$, $a_n\le a_p\le b_p\le b_m$. Así $\{a_n\}$ es no vacío y acotado por cada $b_m$; sea $s$ su supremo. Entonces $a_n\le s$ para todo $n$, y $s\le b_m$ para todo $m$, porque $s$ es la menor cota y $b_m$ es una cota. Luego $s\in[a_n,b_n]$ para todo $n$. (La otra dirección construye el supremo por bisección, como en la práctica, y usa Arquímedes para que los intervalos se achiquen hasta un punto.)

**Ejercicio 7.9** ★★★. Demuestra que en el cuerpo $\mathbb{Q}$ el conjunto $\{x\in\mathbb{Q} : x^3<2\}$ no tiene supremo, adaptando la demostración del [Teorema 7.14](https://aaramirez.github.io/mate-numeros/07-supremo.html#c07-raices).

**Pista.** Si existiera un supremo racional $s$, la demostración del teorema muestra que $s^3=2$, y se usan solo operaciones de cuerpo ordenado. ¿Puede un racional tener cubo 2?

**Solución.** Supón que $s\in\mathbb{Q}$ es el supremo en $\mathbb{Q}$. Las dos ramas de la demostración construyen $s+h$ y $s-k$ con $h$ y $k$ dados por fórmulas racionales en $s$ (se puede elegir $h$ racional por la densidad), así que siguen siendo válidas dentro de $\mathbb{Q}$ y descartan $s^3<2$ y $s^3>2$. Queda $s^3=2$. Pero si $s=p/q$ en términos mínimos, $p^3=2q^3$ hace par a $p$, luego $8\mid 2q^3$ y $q$ es par: contradicción, como con $\sqrt2$ en el [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html).

## Con la IA

### Prompt para la IA: Revisar mi demostración con ε

```
Te paso mi demostración de que $\sup\{1-\frac{1}{n^2} : n\ge1\}=1$. No la reescribas: dime si probé las dos condiciones del supremo, en qué paso usé la propiedad arquimediana y si mi elección de $n$ en función de $\varepsilon$ funciona para todo $\varepsilon>0$, también los muy grandes.
```

### Prompt para la IA: Donde se usa el axioma

```
Muéstrame tres teoremas del cálculo (por ejemplo el del valor intermedio o el de las sucesiones monótonas) y, para cada uno, el conjunto concreto al que se le aplica el axioma del supremo en su demostración. Después dame un ejemplo en $\mathbb{Q}$ donde el teorema falla por culpa del hueco. Pregúntame cuál quiero ver completo.
```

## La idea clave

Un conjunto acotado tiene muchas cotas superiores, y el supremo es la menor de ellas: una cota tal que, por debajo de ella, tan cerca como se quiera, siempre hay elementos del conjunto. En los racionales esa menor cota puede faltar, y eso es un hueco en la recta. El axioma del supremo pide que en los reales nunca falte, y con eso basta para demostrar que los naturales no tienen techo (Arquímedes), que entre dos reales siempre hay un racional y un irracional, que $\sqrt2$ y todas las raíces $n$-ésimas de positivos existen, y que todo real está entre dos enteros consecutivos. El supremo es la menor cota superior; el axioma dice que en los reales siempre existe.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre supremo y máximo?**
  Respuesta: El supremo es la menor cota superior y puede estar fuera del conjunto; el máximo es un supremo que pertenece al conjunto. $[0,1)$ tiene supremo 1 y no tiene máximo.
- **¿Qué hay que comprobar para decir que $s=\sup A$, usando ε?**
  Respuesta: Que $s$ es cota superior y que para todo $\varepsilon>0$ hay un elemento de $A$ mayor que $s-\varepsilon$.
- **¿Por qué el axioma exige que el conjunto sea no vacío?**
  Respuesta: Porque todo real es cota superior de $\varnothing$, y no hay una menor.
- **¿Qué natural da Arquímedes para $\varepsilon=0{,}3$ y $M=2$?**
  Respuesta: El menor $n$ con $0{,}3n>2$ es $n=7$, porque $0{,}3\cdot6=1{,}8$ y $0{,}3\cdot7=2{,}1$.
- **¿Cuánto vale $\lfloor-1{,}5\rfloor$?**
  Respuesta: $-2$: la parte entera redondea hacia abajo.
- **En la demostración de $\sqrt2$, ¿qué número contradice $s^2<2$?**
  Respuesta: $s+h$ con $h=(2-s^2)/(2s+1)$, que sigue teniendo cuadrado menor que 2 y es mayor que $s$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de Bolzano-Weierstrass y por qué también se usa como forma de la completitud de los reales?
   Pista: busca «Bolzano-Weierstrass equivalent completeness axiom».
2. ¿Qué son los números hiperreales del análisis no estándar de Abraham Robinson y cómo conviven con un cuerpo no arquimediano?
   Pista: busca «hiperreales Robinson análisis no estándar».
3. ¿Qué es un retículo completo y por qué $[0,1]$ lo es, mientras $\mathbb{R}$ no?
   Pista: busca «complete lattice» y «conditionally complete lattice».
4. ¿Por qué el método de Newton duplica las cifras correctas en cada paso, y qué quiere decir «convergencia cuadrática»?
   Pista: busca «convergencia cuadrática método de Newton».
5. ¿Qué norma fija los modos de redondeo hacia abajo, hacia arriba y al par más cercano en los procesadores, y por qué existen cuatro?
   Pista: busca «IEEE 754 rounding modes».

## Para saber más

### Para saber más

- [Richard Dedekind en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Dedekind/) · su vida, la idea del 24 de noviembre de 1858 y el libro de 1872 sobre la continuidad, en inglés
- [Archimedean property](https://en.wikipedia.org/wiki/Archimedean_property) · la propiedad en Euclides y en Arquímedes, el nombre de Stolz y los cuerpos que no la cumplen, en inglés
- [Elementary Real Analysis](https://classicalrealanalysis.info/com/Elementary-Real-Analysis.php) · el libro abierto de Thomson, Bruckner y Bruckner, con un primer capítulo dedicado al axioma del supremo, en inglés
- [Conjuntos en SymPy](https://docs.sympy.org/latest/modules/sets.html) · la documentación de Interval, Union y la propiedad sup que usa la práctica, en inglés
- [Parte entera en Mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Algebra/Order/Floor/Defs.html) · la definición formal de Int.floor en Lean, en inglés

---

# La construcción de los números reales

*El capítulo 6 describió los reales con una lista de reglas y el 7 sacó consecuencias de ella, pero falta algo: nadie ha mostrado que exista un cuerpo ordenado completo. Una lista de requisitos puede ser imposible de cumplir. Este capítulo la cumple: un número real se define como un corte de los racionales en dos mitades, y la suma, el producto y el orden salen de los de ℚ. Después se demuestra que lo construido cumple el axioma del supremo (la unión de cortaduras es su supremo), se presenta la otra construcción, con sucesiones de Cauchy, se prueba que cualquier cuerpo ordenado completo es una copia exacta del construido y se muestra que, por ser completo, no se puede poner en una lista.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Por qué construir lo que ya se tiene por axioma

Una oferta de trabajo dice: «Se busca persona de 25 años, con 40 años de experiencia y que hable siete idiomas». Antes de entrevistar a nadie conviene preguntarse si esa persona puede existir. Una lista de requisitos no garantiza que alguien la cumpla.

> **Imagínalo así.** Los axiomas de los reales son una lista de requisitos: sumar y multiplicar con las reglas de un cuerpo, ordenar con las reglas de un cuerpo ordenado y, además, que todo conjunto acotado tenga supremo. Los capítulos [6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html) y [7](https://aaramirez.github.io/mate-numeros/07-supremo.html) demostraron lo que se sigue de esa lista, como se estudian las propiedades de un candidato sin haberlo encontrado. Este capítulo hace la entrevista: presenta a alguien, construido con material que ya se tiene, que cumple todos los requisitos.

Quedan dos preguntas abiertas, y cada una pesa.

- **Existencia.** ¿Hay algún cuerpo ordenado completo? Si no lo hubiera, «para todo real…» sería una frase sobre nada, y todos los teoremas de los capítulos 6 y 7 serían ciertos de manera vacía.
- **Unicidad.** Si hay uno, ¿hay uno solo, salvo cambiar los nombres de los elementos? Si hubiera dos esencialmente distintos, «los reales» no designaría un objeto. El [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html) tuvo la misma pregunta con los naturales y la respondió con el [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html.html#c01-categoricidad): todos los sistemas de Peano son iguales.

La respuesta a la existencia es una **construcción**: partir de los racionales, que ya existen, y fabricar con ellos un cuerpo ordenado completo. Es el tercer escalón de una escalera que ya conoces. Los enteros fueron clases de pares de naturales, y los racionales, clases de pares de enteros. Con los reales el material cambia: un par de racionales, o cualquier cantidad finita de ellos, solo produce una lista numerable de objetos, y la última sección de este capítulo mostrará que los reales no caben en una lista. Cada real tiene que estar hecho de **infinitos** racionales: un conjunto de racionales (una cortadura) o una sucesión infinita de racionales (una sucesión de Cauchy).

*Diagrama: **La escalera de construcciones.** Cinco cajas en fila, de izquierda a derecha: $\mathbb{N}$ (contar; axiomas de Peano), $\mathbb{Z}$ (restar; pares de naturales), $\mathbb{Q}$ (repartir; pares de enteros), $\mathbb{R}$ (medir sin huecos; objetos hechos de infinitos racionales) y $\mathbb{C}$ (girar; pares de reales). Bajo cada caja, el capítulo que la construye. De la caja de $\mathbb{R}$ salen dos flechas hacia dos cajas más: las cortaduras de Dedekind, que este capítulo desarrolla, y las sucesiones de Cauchy de Cantor y Méray. Debajo de las dos, la caja verde del resultado común: un cuerpo ordenado completo, y es el mismo por la sección de unicidad.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-1))

La idea apareció a la vez por varios lados en 1869-1872 (Méray, Cantor, Heine, Dedekind; la historia está en el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html)). Las de Dedekind y Cantor sobreviven: aquí se hace la primera completa, se muestra la segunda y se prueba que dan el mismo cuerpo.

> **En la práctica.** **¿Cómo guarda un programa un número real?** No puede: tiene infinitas cifras. Guarda una regla que produce las cifras que se pidan, es decir, una sucesión de Cauchy con cota de error. Así funcionan los **reales constructivos** de la calculadora de Android, y así define Lean (biblioteca Mathlib) el tipo `ℝ`. Los lenguajes comunes usan **punto flotante** (*floating point*), racionales con denominador potencia de 2: el [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html) estudia qué se pierde.

## Las cortaduras de Dedekind

Imagina todas las fracciones puestas en fila sobre la recta, y un cuchillo que las corta en dos montones: las que quedan a su izquierda y las que quedan a su derecha. Hay tres maneras de que el cuchillo caiga. Sobre una fracción, como $\tfrac32$: esa fracción va a un lado. Entre dos fracciones que no se tocan: imposible, porque entre dos fracciones siempre hay otra. Y en un hueco, como el de $\sqrt2$: todas las fracciones están ya de un lado o del otro, y en el filo no hay ninguna. Dedekind se dio cuenta de que no hace falta saber **dónde** cae el cuchillo: el corte mismo, el montón de la izquierda, ya es el número.

**Definición 8.1** (cortadura de Dedekind). Una **cortadura** (*Dedekind cut*) es un subconjunto $\alpha\subseteq\mathbb{Q}$ que cumple:

- (C1) $\alpha\ne\varnothing$ y $\alpha\ne\mathbb{Q}$;
- (C2) si $p\in\alpha$ y $q\in\mathbb{Q}$ con $q<p$, entonces $q\in\alpha$ (está cerrado hacia abajo);
- (C3) $\alpha$ no tiene máximo: para todo $p\in\alpha$ hay $p'\in\alpha$ con $p<p'$.

El conjunto de todas las cortaduras se llama $\mathcal{D}$. El montón de la derecha es el complemento $\mathbb{Q}\setminus\alpha$ y no hace falta nombrarlo.

La condición (C3) evita contar dos veces un mismo corte (sin ella, $\{q\le 1\}$ y $\{q<1\}$ describirían el mismo punto).

*Diagrama: **Tres cortes sobre la recta racional.** Fila de arriba, $\alpha=\{q:q<\tfrac32\}$: el lado izquierdo (azul) termina en un círculo vacío en $\tfrac32$, que no le pertenece, y el lado derecho (rosa) empieza con un punto lleno en $\tfrac32$: el corte cae en una fracción, que es el primer elemento de la derecha. Fila del medio, $\alpha=\{q:q<0\text{ o }q^2<2\}$: el corte cae en $1{,}4142\dots$ y no hay ninguna fracción ahí; un círculo punteado con una interrogación marca el hueco. Abajo, el orden: la cortadura de $\sqrt2$ está contenida en la de $\tfrac32$, y por eso $\sqrt2<\tfrac32$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-2))

**Lema 8.2** (lo que está fuera queda arriba). Sea $\alpha$ una cortadura. Si $p\in\alpha$ y $q\notin\alpha$, entonces $p<q$. En consecuencia, si $q\notin\alpha$ y $r>q$, también $r\notin\alpha$.

**Demostración · [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas).** Si fuera $q\le p$, la condición (C2) (o el hecho de que $q=p$) daría $q\in\alpha$. La segunda frase es la primera dicha al revés: si $r\in\alpha$, entonces $q<r$ está en $\alpha$. $\blacksquare$

∎

**Ejemplo 8.3** (la cortadura de una fracción). Para cada $r\in\mathbb{Q}$, el conjunto $r^*=\{q\in\mathbb{Q}:q<r\}$ es una cortadura. (C1): $r-1\in r^*$ y $r\notin r^*$. (C2) es transitividad. (C3): si $p<r$, el promedio $\tfrac{p+r}2$ está entre $p$ y $r$ (densidad de los racionales, [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html)). Así cada racional produce una cortadura; $0^*$ y $1^*$ serán el cero y el uno de $\mathcal{D}$.

**Ejemplo 8.4** (la cortadura de √2). $S=\{q\in\mathbb{Q}:q<0\text{ o }q^2<2\}$ es una cortadura. (C1): $1\in S$ y $2\notin S$. (C2): si $p\in S$ y $q<p$, o $q<0$, o $0\le q<p$ y entonces $q^2<p^2<2$. (C3): si $p<0$, el número $0$ está en $S$ y es mayor; si $p\ge0$, el [Lema 5.7](https://aaramirez.github.io/mate-numeros/05-irracionales.html.html#c05-funcion-mejora) da una fracción $f(p)>p$ con $f(p)^2<2$. Y no es de la forma $r^*$ para ningún $r$: por el [Teorema 5.8](https://aaramirez.github.io/mate-numeros/05-irracionales.html.html#c05-sin-supremo), los elementos de $S$ no tienen una menor cota racional. Es un corte en un hueco.

Contraejemplos, uno por condición. $\varnothing$ y $\mathbb{Q}$ fallan (C1). $\{q:q>1\}$ falla (C2): contiene a $2$ pero no a $0$. $\{q:q\le1\}$ falla (C3): su máximo es $1$.

*Diagrama: **Las tres condiciones, una por fila.** Cuatro filas, cada una con un conjunto sobre la recta y un veredicto a la derecha. Primera fila, $\{q:q<1\}$: cumple las tres (tres marcas verdes). Segunda, $\{q:q\le1\}$: el punto lleno en $1$ es un máximo y falla (C3). Tercera, $\{q:1<q<2\}$: no es cerrado hacia abajo, porque contiene a $1{,}5$ y no al $0$, y falla (C2). Cuarta, $\mathbb{Q}$ entero: falla (C1), porque no deja nada a la derecha; lo mismo pasa con $\varnothing$, que no deja nada a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-3))

> **Laboratorio interactivo: Arma una cortadura: elige qué racionales van a la izquierda y mira si el corte cae en un racional o en un hueco**
>
> Elige una regla para el lado izquierdo (por ejemplo «todo $q<r$», «$q^2<n$» o «$q^3<n$») y sus parámetros, o una regla que no sea cortadura. Cada fila del peine es un denominador: los racionales con ese denominador se pintan de azul si quedan a la izquierda y de rosa si quedan a la derecha. La lectura revisa (C1), (C2) y (C3) con aritmética exacta, y dice si el corte cae en un racional (que queda como primer elemento de la derecha) o en un hueco. Sube el denominador máximo: los puntos se amontonan alrededor del corte, pero en un hueco ninguno cae exactamente en él.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-lab-1

## Orden, suma y producto de cortaduras

Hay que fabricar el cuerpo $\mathcal{D}$ con lo único que se tiene: conjuntos de racionales. La idea es calcar las operaciones de $\mathbb{Q}$ **elemento a elemento**. Para el orden hay una definición que casi no necesita explicación: un número es menor que otro si su montón de la izquierda está contenido en el del otro.

**Definición 8.5** (orden de las cortaduras). Para $\alpha,\beta\in\mathcal{D}$, se define $\alpha<\beta$ si $\alpha\subsetneq\beta$, y $\alpha\le\beta$ si $\alpha\subseteq\beta$.

**Teorema 8.6** (el orden de las cortaduras es total). Para $\alpha,\beta\in\mathcal{D}$ pasa exactamente una de tres cosas: $\alpha<\beta$, $\alpha=\beta$ o $\beta<\alpha$. Además $<$ es transitiva.

La idea de la demostración: si $\alpha$ no cabe en $\beta$, un elemento de $\alpha$ que $\beta$ no tiene deja a todo $\beta$ por debajo, y así $\beta$ cabe en $\alpha$.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-orden-total).** La transitividad es la de la inclusión. Que no pasen dos cosas a la vez es inmediato. Supón $\alpha\ne\beta$ y $\alpha\not\subseteq\beta$: hay $p\in\alpha$ con $p\notin\beta$. Para cualquier $q\in\beta$, el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas) aplicado a $\beta$ da $q<p$, y por (C2) de $\alpha$, $q\in\alpha$. Entonces $\beta\subseteq\alpha$, y como $\alpha\ne\beta$, $\beta\subsetneq\alpha$. $\blacksquare$

∎

Una cortadura es **positiva** si $0^*<\alpha$, es decir, si contiene algún racional positivo. Ahora las operaciones. La suma toma todas las sumas posibles de un elemento de cada una.

**Definición 8.7** (suma de cortaduras). $\alpha+\beta=\{p+q : p\in\alpha,\ q\in\beta\}$.

Ejemplo: $r^*+s^*=(r+s)^*$. Un $p+q$ con $p<r$ y $q<s$ es menor que $r+s$; y si $t<r+s$, con $\varepsilon=\tfrac{r+s-t}2>0$, $t=(r-\varepsilon)+(s-\varepsilon)$.

**Proposición 8.8** (la suma es una cortadura). Si $\alpha,\beta\in\mathcal{D}$, entonces $\alpha+\beta\in\mathcal{D}$.

**Demostración · [Proposición 8.8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-suma-corte).** (C1) No es vacío. Elige $r\notin\alpha$ y $s\notin\beta$. Si fuera $r+s=p+q$ con $p\in\alpha$, $q\in\beta$, el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas) daría $p<r$ y $q<s$, así que $p+q<r+s$: absurdo. Luego $r+s\notin\alpha+\beta$. (C2) Si $t<p+q$, entonces $t-q<p$, así que $t-q\in\alpha$ y $t=(t-q)+q\in\alpha+\beta$. (C3) Dado $p+q$, hay $p'\in\alpha$ con $p'>p$, y $p'+q>p+q$ está en $\alpha+\beta$. $\blacksquare$

∎

La suma es asociativa y conmutativa porque lo son los racionales: $(\alpha+\beta)+\gamma$ y $\alpha+(\beta+\gamma)$ son los dos el conjunto de los $p+q+r$. El neutro es $0^*=\{q<0\}$.

**Proposición 8.9** (el neutro de la suma). $\alpha+0^*=\alpha$ para toda cortadura $\alpha$.

**Demostración · [Proposición 8.9](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-neutro).** Si $p\in\alpha$ y $q<0$, entonces $p+q<p$ está en $\alpha$ por (C2): $\alpha+0^*\subseteq\alpha$. Recíprocamente, si $p\in\alpha$, por (C3) hay $r\in\alpha$ con $r>p$, y $p=r+(p-r)$ con $p-r<0$: $p\in\alpha+0^*$. $\blacksquare$

∎

Para el opuesto hay que ser cuidadoso. Reflejar $\alpha$ da $\{-p:p\in\alpha\}$, que está cerrado hacia **arriba** y no sirve. El opuesto toma los racionales cuyo reflejo queda estrictamente fuera de $\alpha$:

**Definición 8.10** (opuesto de una cortadura). $-\alpha=\{p\in\mathbb{Q} : \text{existe } r>0 \text{ racional con } -p-r\notin\alpha\}$.

**Proposición 8.11** (el opuesto es una cortadura y suma cero). $-\alpha\in\mathcal{D}$ y $\alpha+(-\alpha)=0^*$.

La idea de la demostración: el opuesto es el reflejo de la «zona de afuera» de $\alpha$, sin su primer elemento, y cada pareja $p\in\alpha$, $q\in-\alpha$ suma menos que $0$.

**Demostración · [Proposición 8.11](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-opuesto-corte).** *Es cortadura.* (C1) Si $s\notin\alpha$, el número $-s-1$ está en $-\alpha$ (con $r=1$). Y si $p\in\alpha$, entonces $-p\notin-\alpha$: de lo contrario habría $r>0$ con $p-r\notin\alpha$, y $p-r<p\in\alpha$ daría $p-r\in\alpha$. (C2) Si $p\in-\alpha$ con su $r$ y $q<p$, entonces $-q-r>-p-r\notin\alpha$, así que $-q-r\notin\alpha$ por el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas): $q\in-\alpha$. (C3) Si $p\in-\alpha$ con su $r$, el número $p'=p+\tfrac r2>p$ cumple $-p'-\tfrac r2=-p-r\notin\alpha$: $p'\in-\alpha$.

*Suma cero.* Si $p\in\alpha$ y $q\in-\alpha$ con su $r$, el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas) da $p<-q-r$, es decir, $p+q<-r<0$: $\alpha+(-\alpha)\subseteq0^*$. Recíprocamente, sea $v<0$ y $w=-\tfrac v2>0$. Los múltiplos enteros $kw$ salen de $\alpha$ al crecer $k$ y entran en $\alpha$ al decrecer (por la propiedad arquimediana de $\mathbb{Q}$ y por (C2)), así que hay un menor entero $m$ con $mw\notin\alpha$. Con $n=m-1$ queda $nw\in\alpha$. El número $q=-(n+2)w$ está en $-\alpha$, con $r=w$: $-q-w=(n+1)w\notin\alpha$. Entonces $v=-2w=nw+q\in\alpha+(-\alpha)$. $\blacksquare$

∎

Así $(\mathcal{D},+)$ cumple los cuatro axiomas A1 a A4 del [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html). Además la suma respeta el orden: si $\alpha<\beta$, entonces $\alpha+\gamma\subseteq\beta+\gamma$, y no son iguales, porque si lo fueran, sumando $-\gamma$ en los dos lados saldría $\alpha=\beta$.

*Diagrama: **Sumar cortaduras es sumar elementos.** Tres rectas con la misma escala. Arriba, $\alpha=\sqrt2$ (el lado izquierdo termina en $1{,}414\dots$). En el medio, $\beta=\tfrac12^*$ (termina en $0{,}5$). Abajo, $\alpha+\beta$, que termina en $1{,}914\dots$. En la recta de abajo, dos flechas encadenadas: la primera, de longitud $p=1{,}2\in\alpha$, y la segunda, de longitud $q=0{,}3\in\beta$; la punta cae en $p+q=1{,}5$, dentro de $\alpha+\beta$. Un círculo punteado marca la frontera de la suma, $\sqrt2+\tfrac12$, que no es racional y por eso no pertenece a nadie.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-4))

> **Laboratorio interactivo: Sumar cortaduras: elige dos cortaduras y mira cómo se suman elemento a elemento sus lados izquierdos**
>
> Elige $\alpha$ y $\beta$ entre varias cortaduras (fracciones, $\sqrt2$, $\sqrt3$, el número de oro, el opuesto de otra). Con los deslizadores eliges un $p\in\alpha$ y un $q\in\beta$ y el laboratorio coloca $p+q$ sobre la recta de $\alpha+\beta$. El botón «Muestra de sumas» dibuja cientos de sumas $p+q$ al azar: llenan toda la zona de la izquierda y nunca cruzan la frontera. Con el tercer deslizador eliges un racional $t$ y el laboratorio busca un testigo $p\in\alpha$ con $t-p\in\beta$ (si $t\in\alpha+\beta$) o explica por qué no hay ninguno.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-lab-2

El producto se define igual, calcando el de los racionales, pero hay que cuidar los signos. Para las positivas:

**Definición 8.12** (producto de cortaduras). Si $\alpha,\beta>0^*$, $\alpha\beta=\{p\in\mathbb{Q} : p\le rs \text{ para algunos } r\in\alpha,\ s\in\beta \text{ positivos}\}$. Para las demás: $\alpha\cdot0^*=0^*\cdot\alpha=0^*$; si $\alpha,\beta<0^*$, $\alpha\beta=(-\alpha)(-\beta)$; si $\alpha<0^*<\beta$, $\alpha\beta=-\big((-\alpha)\beta\big)$, y simétricamente si $\beta<0^*<\alpha$.

Se necesita el «$p\le rs$» y no «$p=rs$» para que el conjunto contenga los racionales negativos y esté cerrado hacia abajo. El producto de dos positivas es una cortadura: (C1) si $u\notin\alpha$ y $v\notin\beta$ son positivos, todo $rs$ cumple $rs<uv$, y $uv\notin\alpha\beta$; (C2) se ve en la definición; (C3) si $p\le rs$, un $r'\in\alpha$ con $r'>r$ da $p<r's$. El uno es $1^*$:

**Proposición 8.13** (el neutro del producto). Si $\alpha>0^*$, entonces $\alpha\cdot1^*=\alpha$.

**Demostración · [Proposición 8.13](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-uno).** Si $p\le rs$ con $r\in\alpha$, $0<s<1$ y $r>0$, entonces $p\le rs<r$, así que $p\in\alpha$. Recíprocamente, sea $p\in\alpha$. Si $p\le0$, es $p\le rs$ para cualesquiera positivos $r\in\alpha$, $s\in1^*$. Si $p>0$, por (C3) hay $r\in\alpha$ con $r>p$, y $s=\tfrac pr$ cumple $0<s<1$ y $p=rs$. $\blacksquare$

∎

*Diagrama: **Multiplicar cortaduras positivas es multiplicar áreas.** Un rectángulo de lados $a=1{,}5$ (lado izquierdo de $\alpha$) y $b=2$ (el de $\beta$). Cada pareja $r\in\alpha$, $s\in\beta$ es un rectángulo menor con la esquina en el origen, y su área es $rs$: se muestra el de $r=1{,}2$ y $s=1{,}6$, de área $1{,}92$. A la derecha, la recta de los productos: la zona azul ($p\le rs$ para alguna pareja) llega hasta $ab=3$ sin tocarlo, con tres áreas $rs$ que se acercan por la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-5))

Para el inverso, si $\alpha>0^*$, $\alpha^{-1}=\{p\in\mathbb{Q} : p<\tfrac1u \text{ para algún } u\notin\alpha\}$ (todo lo que queda debajo de algún $\tfrac1u$; los $u\notin\alpha$ son positivos), y si $\alpha<0^*$, $\alpha^{-1}=-\big((-\alpha)^{-1}\big)$. Probar que $\alpha^{-1}$ es una cortadura con $\alpha\alpha^{-1}=1^*$ es el [Ejercicio 8.4](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ejr-4), y la distributiva de las positivas, el [Ejercicio 8.7](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ejr-10): las dos se hacen elemento a elemento, y se dejan al lector. Las propiedades con signos se reducen al caso positivo con reglas como $-(\alpha\beta)=(-\alpha)\beta$. Con eso:

**Teorema 8.14** (las cortaduras forman un cuerpo ordenado). $(\mathcal{D},+,\cdot,<)$ es un cuerpo ordenado, con $0^*$ como cero y $1^*$ como uno, y su conjunto de positivos es $P=\{\alpha:0^*<\alpha\}$.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-cuerpo).** Los axiomas A1 a A4 están probados arriba, y M3 también para las positivas (el [Proposición 8.13](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-uno)). M1 y M2 salen para las positivas de que el producto de racionales es asociativo y conmutativo. Quedan al lector las piezas que dependen del caso positivo: el inverso (M4), que es el [Ejercicio 8.4](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ejr-4) para $\alpha>0^*$ y, para $\alpha<0^*$, sale de $\alpha\alpha^{-1}=(-\alpha)(-\alpha)^{-1}=1^*$; la distributiva (D), que es el [Ejercicio 8.7](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ejr-10) para positivas; y los casos con signo de M1, M2, M3 y D, que se reducen al positivo con $-(\alpha\beta)=(-\alpha)\beta$. Para el orden: (O1) por el [Teorema 8.6](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-orden-total) pasa $\alpha>0^*$, $\alpha=0^*$ o $\alpha<0^*$; y en el último caso, sumando $-\alpha$, $0^*<-\alpha$, así que $-\alpha\in P$. (O2) Si $\alpha,\beta>0^*$, entonces $\alpha+\beta>0^*+\beta=\beta>0^*$ porque la suma respeta el orden. (O3) Si $\alpha,\beta>0^*$, existen racionales positivos $r\in\alpha$ y $s\in\beta$, y $rs\in\alpha\beta$ es positivo: $\alpha\beta>0^*$. $\blacksquare$

∎

Los racionales viven dentro de $\mathcal{D}$:

**Proposición 8.15** (ℚ dentro de las cortaduras). La función $r\mapsto r^*$ de $\mathbb{Q}$ en $\mathcal{D}$ es inyectiva, cumple $(r+s)^*=r^*+s^*$ y $(rs)^*=r^*s^*$, y $r<s$ si y solo si $r^*<s^*$. Por eso se identifica cada racional $r$ con su cortadura $r^*$.

La suma ya se probó en el ejemplo de arriba. Para el orden: si $r<s$, el racional $r$ está en $s^*$ y no en $r^*$, y $r^*\subseteq s^*$. El producto se hace igual para positivas, y los signos se reducen a ese caso. Y así, los números que ya conocíamos siguen siendo los mismos; los nuevos son las cortaduras que no son de la forma $r^*$, como la de $\sqrt2$.

### Práctica (en la terminal): Cortaduras como programas: suma y opuesto con fracciones exactas

Vas a representar una cortadura por su «lado izquierdo» (una función que dice si una fracción pertenece), a sumar dos cortaduras buscando un testigo $p+q$ y a construir el opuesto con su definición. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `cortaduras.py` dentro de `numeros`. Una cortadura es una función que recibe una `Fraction` y responde `True` si está en el lado izquierdo. La suma busca el mayor $p$ de $\alpha$ que se pueda encontrar por bisección (cuanto mayor es $p$, más fácil es que $t-p$ caiga en $\beta$), así que solo falla a menos de $2^{-60}$ de la frontera.

```
"""Cortaduras de Dedekind como funciones sobre Fraction: suma y opuesto.

Uso: python cortaduras.py
"""
from fractions import Fraction as F

def raiz(n):                      # cortadura de sqrt(n): q < 0 o q^2 < n
    return lambda q: q < 0 or q * q < n

def mayor_miembro(a, lo=F(-100), hi=F(100), pasos=60):
    """Biseccion: lo siempre esta en a, hi nunca. Devuelve lo."""
    for _ in range(pasos):
        m = (lo + hi) / 2
        lo, hi = (m, hi) if a(m) else (lo, m)
    return lo

def suma(a, b):                   # t esta en a+b si t = p + q con p en a y q en b
    def en_suma(t):
        p = mayor_miembro(a)
        return b(t - p)
    return en_suma

def opuesto(a):                   # p esta en -a si existe r > 0 con -p - r fuera de a
    return lambda p: any(not a(-p - F(1, 10**k)) for k in range(0, 40))

# 1. sqrt(2) + sqrt(2) contra sqrt(8)
dos = suma(raiz(2), raiz(2))
ocho = raiz(8)
for t in [F("2.82"), F("2.828"), F("2.8284"), F("2.82843"), F("2.83")]:
    print(f"t = {float(t)}:  en sqrt2+sqrt2: {dos(t)!s:5}  en sqrt8: {ocho(t)!s:5}")

# 2. a + (-a) = 0*: solo los t < 0
cero = suma(raiz(2), opuesto(raiz(2)))
print("sqrt2 + (-sqrt2) =", {str(t): cero(F(t)) for t in ["-0.1", "-0.000001", "0", "0.000001", "0.1"]})
```

2. Córrelo:

```
# Windows
python cortaduras.py

# macOS y Linux
python3 cortaduras.py
```

En esta máquina, la salida fue:

```
t = 2.82:  en sqrt2+sqrt2: True   en sqrt8: True 
t = 2.828:  en sqrt2+sqrt2: True   en sqrt8: True 
t = 2.8284:  en sqrt2+sqrt2: True   en sqrt8: True 
t = 2.82843:  en sqrt2+sqrt2: False  en sqrt8: False
t = 2.83:  en sqrt2+sqrt2: False  en sqrt8: False
sqrt2 + (-sqrt2) = {'-0.1': True, '-0.000001': True, '0': False, '0.000001': False, '0.1': False}
```

**Qué observar:** la suma de cortaduras sí se comporta como una suma: $\sqrt2+\sqrt2$ y $\sqrt8$ aceptan y rechazan exactamente las mismas fracciones, con la frontera en $2{,}828427\dots$, que ninguna fracción alcanza. La suma de $\sqrt2$ con su opuesto deja pasar solo los $t<0$: es $0^*$, aunque cada uno de los dos sumandos tiene un hueco por frontera.

## Las cortaduras satisfacen el axioma del supremo

Falta lo esencial: que $\mathcal{D}$ no tiene huecos. Para los racionales, el conjunto $\{q:q^2<2\}$ no tenía supremo. Para las cortaduras, la demostración es casi un dibujo: una pila de cortaduras tiene siempre un tope, y el tope es la unión de la pila.

**Teorema 8.16** (completitud de las cortaduras (Dedekind)). Si $\mathcal{A}\subseteq\mathcal{D}$ es no vacío y está acotado superiormente en $\mathcal{D}$, entonces $\sigma=\bigcup_{\alpha\in\mathcal{A}}\alpha$ es una cortadura y es el supremo de $\mathcal{A}$.

La idea de la demostración: la unión de conjuntos cerrados hacia abajo y sin máximo sigue siendo cerrada hacia abajo y sin máximo, y cualquier cota de la pila contiene a todos los conjuntos, así que contiene a su unión.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-completo).** Sea $\beta$ una cota superior de $\mathcal{A}$: $\alpha\subseteq\beta$ para todo $\alpha\in\mathcal{A}$. (C1) $\sigma\ne\varnothing$, porque contiene los elementos de cualquier $\alpha\in\mathcal{A}$; y $\sigma\subseteq\beta\ne\mathbb{Q}$. (C2) Si $p\in\sigma$, está en algún $\alpha$, y todo $q<p$ también está en $\alpha\subseteq\sigma$. (C3) Si $p\in\alpha\subseteq\sigma$, hay $p'\in\alpha$ con $p'>p$, y $p'\in\sigma$. Así $\sigma\in\mathcal{D}$. Es cota superior de $\mathcal{A}$, porque $\alpha\subseteq\sigma$ para todo $\alpha$. Y si $\gamma$ es otra cota superior, $\alpha\subseteq\gamma$ para todo $\alpha$, luego $\sigma\subseteq\gamma$: $\sigma\le\gamma$. Es la menor cota superior. $\blacksquare$

∎

**Corolario 8.17** (existencia de los reales). Existe un cuerpo ordenado completo: $(\mathcal{D},+,\cdot,<)$.

Esa es la respuesta a la primera pregunta: los reales **existen**, construidos solo con naturales, enteros y racionales, sin ningún axioma nuevo, y todo lo demostrado en los capítulos [6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html) y [7](https://aaramirez.github.io/mate-numeros/07-supremo.html) es verdad de algo.

*Diagrama: **El supremo es la unión.** Cinco barras horizontales apiladas, una por cortadura $\alpha_k=(1-\tfrac1k)^*$ con $k=2,\dots,6$; cada una termina en un círculo vacío más a la derecha que la anterior ($0{,}5$; $0{,}667$; $0{,}75$; $0{,}8$; $0{,}833$). Debajo, la barra verde de la unión: llena todo lo que hay a la izquierda de $1$ y termina en un círculo vacío en $1$, así que la unión es $1^*$ aunque ninguna $\alpha_k$ llegue a $1$. Arriba, en rosa, una cota superior cualquiera, $\tfrac76^*$: contiene a todas las barras y, por eso, a la unión.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-6))

> **Laboratorio interactivo: El supremo de cortaduras: apila varias cortaduras y mira la unión de sus lados izquierdos convertirse en la cortadura supremo**
>
> Elige una familia de cortaduras (los $1-\tfrac1k$, los truncamientos decimales de $\sqrt2$, una familia finita o una sin cota) y con el deslizador cuántas apilas. Cada barra es el lado izquierdo de una cortadura; la barra de abajo es la unión. La lectura revisa (C1), (C2) y (C3) para la unión, dice dónde termina y si es una cortadura nueva (con los truncamientos de $\sqrt2$, la unión es la cortadura de un hueco, que ninguna de las barras tenía). Con una cota $\beta$ que mueves tú, comprueba que la unión siempre cabe en $\beta$. Con la familia sin cota, la unión es $\mathbb{Q}$ y deja de ser una cortadura.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-lab-3

Primera consecuencia: **cada real es el supremo de los racionales que tiene a su izquierda**.

**Corolario 8.18** (cada real es un supremo de racionales). Para toda $\alpha\in\mathcal{D}$, $\alpha=\sup\{r^*:r\in\alpha\}$. Además, para un racional $q$, $q\in\alpha$ si y solo si $q^*<\alpha$.

**Demostración · [Corolario 8.18](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-sup-racionales).** La unión de las cortaduras $r^*$ con $r\in\alpha$ es $\alpha$: cada $r\in\alpha$ cumple $r\in r'^*$ para un $r'\in\alpha$ mayor (C3), y cada $r^*\subseteq\alpha$ por (C2). Por el [Teorema 8.16](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-completo), es el supremo. Si $q\in\alpha$, entonces $q^*\subseteq\alpha$ y el elemento $q$ de $\alpha$ no está en $q^*$, así que $q^*<\alpha$. Recíprocamente, si $q^*\subsetneq\alpha$, algún $p\in\alpha$ no está en $q^*$, es decir, $p\ge q$, y $q\in\alpha$ por (C2). $\blacksquare$

∎

La segunda: la cortadura $S$ del hueco de $\sqrt2$ es, de verdad, la raíz de $2$ en $\mathcal{D}$. El [Teorema 7.13](https://aaramirez.github.io/mate-numeros/07-supremo.html.html#c07-raiz2) ya demostró que en un cuerpo ordenado completo existe un único $t>0$ con $t^2=2$, así que existe en $\mathcal{D}$. Ese $t$ es la cortadura $S$ del [Ejemplo 8.4](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ej-raiz2): para un racional positivo $q$, $q\in t$ equivale a $q^*<t$, que equivale a $q^2<t^2=2$ porque elevar al cuadrado respeta el orden entre positivos; y los $q\le0$ están en $t$ porque $t>0^*$. El hueco ya no es un hueco: es un punto de $\mathcal{D}$.

**Observación 8.19** (el ínfimo no es la intersección). En $\mathcal{D}$ hay ínfimos (el [Corolario 7.7](https://aaramirez.github.io/mate-numeros/07-supremo.html.html#c07-infimo) vale en cualquier cuerpo ordenado completo), pero no son simplemente la intersección. Por ejemplo, las cortaduras $(1+\tfrac1k)^*$ se intersecan en $\{q:q\le1\}$, que tiene máximo y no es cortadura; su ínfimo es $1^*$, la intersección sin su máximo. Es una asimetría de la definición, que usa solo el lado izquierdo.

### Práctica (en la terminal): El supremo es la unión: dos familias de cortaduras con fracciones exactas

Vas a comprobar con fracciones exactas que la unión de una familia de cortaduras es su supremo, con la familia $1-\tfrac1k$ y con los truncamientos decimales de $\sqrt2$. Entra a la carpeta `numeros` y activa su entorno, como en la práctica anterior.

1. Guarda este programa como `union.py` dentro de `numeros`:

```
"""El supremo de una familia de cortaduras es su union.

Uso: python union.py
"""
from fractions import Fraction as F
from math import isqrt

def racional(r):                  # r* = {q : q < r}
    return lambda q: q < r

def raiz(n):                      # cortadura de sqrt(n): q < 0 o q^2 < n
    return lambda q: q < 0 or q * q < n

def union(familia):               # el supremo de una familia de cortaduras
    return lambda q: any(c(q) for c in familia)

# 1. La union de las cortaduras de 1 - 1/k es la cortadura de 1
u = union([racional(1 - F(1, k)) for k in range(1, 100001)])
print("union de {1 - 1/k}:", {t: u(F(t)) for t in ["0.5", "0.99", "0.9999", "1", "1.1"]})

# 2. La union de las cortaduras de los truncamientos de sqrt(2) es la cortadura de sqrt(2)
trunc = [racional(F(isqrt(2 * 10**(2 * k)), 10**k)) for k in range(0, 40)]
v = union(trunc)
for t in [F("1.4142"), F("1.41421356237"), F("1.41421356238"), F(3, 2)]:
    print(f"t = {float(t):.11f}: en la union: {v(t)!s:5}  en la cortadura de sqrt2: {raiz(2)(t)!s:5}")
```

2. Córrelo:

```
# Windows
python union.py

# macOS y Linux
python3 union.py
```

En esta máquina, la salida fue:

```
union de {1 - 1/k}: {'0.5': True, '0.99': True, '0.9999': True, '1': False, '1.1': False}
t = 1.41420000000: en la union: True   en la cortadura de sqrt2: True 
t = 1.41421356237: en la union: True   en la cortadura de sqrt2: True 
t = 1.41421356238: en la union: False  en la cortadura de sqrt2: False
t = 1.50000000000: en la union: False  en la cortadura de sqrt2: False
```

**Qué observar:** la unión de las cortaduras de $1-\tfrac1k$ es la de $1$, que no estaba en la familia. Y la unión de los truncamientos de $\sqrt2$ acepta justo las fracciones menores que $\sqrt2$: es la cortadura del hueco, que ningún truncamiento tenía.

## La otra construcción, por sucesiones de Cauchy

Un real es una lista de medidas cada vez más finas, y dos listas que se acercan entre sí cuentan como el mismo real, sin conocer el valor. Así lo definieron Cantor y Méray.

**Definición 8.20** (sucesión de Cauchy de racionales). Una sucesión $(a_n)$ de racionales es de **Cauchy** (*Cauchy sequence*) si para todo racional $\varepsilon>0$ existe $N$ tal que $|a_m-a_n|<\varepsilon$ para todos $m,n\ge N$. Es **nula** (*null*) si para todo racional $\varepsilon>0$ existe $N$ con $|a_n|<\varepsilon$ para todo $n\ge N$.

Ejemplo: los truncamientos $a_n=1;\ 1{,}4;\ 1{,}41;\ 1{,}414;\dots$ de $\sqrt2$ son de Cauchy, porque $|a_m-a_n|<10^{-N}$ si $m,n\ge N$. Contraejemplos: $a_n=n$ (los términos se separan) y $a_n=(-1)^n$ (salta entre $1$ y $-1$) no lo son. La sucesión $\tfrac1n$ es nula, por la propiedad arquimediana. Esta sucesión de truncamientos «se acerca» a un hueco: no tiene límite en $\mathbb{Q}$, pero es de Cauchy.

**Definición 8.21** (sucesiones equivalentes y el conjunto 𝒞). Dos sucesiones de Cauchy $(a_n)$ y $(b_n)$ son **equivalentes**, $(a_n)\sim(b_n)$, si $(a_n-b_n)$ es nula. El conjunto $\mathcal{C}$ tiene como elementos las clases $[a]$ de sucesiones de Cauchy. Se define $[a]+[b]=[(a_n+b_n)]$ y $[a][b]=[(a_nb_n)]$, y $[a]>0$ si existen un racional $\varepsilon>0$ y un $N$ con $a_n>\varepsilon$ para todo $n\ge N$.

Aquí aparece una relación de equivalencia, como en las construcciones de $\mathbb{Z}$ y $\mathbb{Q}$ ([capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) y [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html)); su teoría general está en el [capítulo de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html). Dos sucesiones que se diferencian por una sucesión nula son «la misma» y representan el mismo real.

*Diagrama: **Dos sucesiones de racionales que se acercan entre sí.** Los términos de dos sucesiones, en azul los truncamientos decimales ($1{,}4$; $1{,}41$; $1{,}414$; $1{,}4142$; $1{,}41421$) y en rosa las aproximaciones de Herón ($1{,}5$; $1{,}41667$; $1{,}414216$; $1{,}41421356$), contra el índice $n$. La línea punteada es $\sqrt2$, que no es racional, y la franja gris de ancho $\varepsilon=0{,}01$ la rodea: desde $n=2$ todos los términos de las dos sucesiones están dentro, y por eso están a menos de $0{,}02$ entre sí. A la derecha, la condición de Cauchy y la de equivalencia, en una caja.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-7))

**Teorema 8.22** (las sucesiones de Cauchy dan otro cuerpo ordenado completo). Las operaciones y el orden de $\mathcal{C}$ están bien definidos, y $(\mathcal{C},+,\cdot,<)$ es un cuerpo ordenado completo. Las sucesiones constantes dan una copia de $\mathbb{Q}$.

La demostración completa es larga y no se hace aquí; sigue el guion de las cortaduras con $\varepsilon$ y $N$ en lugar de inclusiones. Las ideas: una sucesión de Cauchy está acotada, y de ahí salen la suma y el producto; si $[a]\ne0$, $(1/a_n)$ es de Cauchy, así que hay inversos; cada clase $[a]$ es el límite de las constantes $[a_N]$; y un conjunto acotado se encierra por bisección entre una cota y una no-cota, cuyas cotas forman una sucesión de Cauchy que es el supremo.

Ejemplo: la clase $[a]$ de los truncamientos de $\sqrt2$ cumple $[a][a]=2$, porque $a_n^2-2\to0$. Es la misma $\sqrt2$ que la cortadura $S$; la sección siguiente dice por qué.

> **Laboratorio interactivo: Dos caminos al mismo real: elige dos sucesiones de racionales que se acercan a √2 y mira que su diferencia tiende a cero**
>
> Elige dos sucesiones entre varias, todas de racionales exactos: truncamientos decimales de $\sqrt2$ por defecto y por exceso, las aproximaciones de Herón, los convergentes de la fracción continua, una versión «lenta» con un ruido de $\tfrac{(-1)^n}{n+1}$ y, para contrastar, una que se acerca a $\tfrac75$. Con $n$ ves los términos sobre la recta (con lupa) y con $\varepsilon=10^{-k}$ ves la gráfica de $\log_{10}|a_n-b_n|$. La lectura dice desde qué $n$ la diferencia baja de $\varepsilon$ y si las dos sucesiones representan el mismo real. Con la de $\tfrac75$, la diferencia no baja de $0{,}014$: representa otro real.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-lab-4

### Práctica (en la terminal): Dos sucesiones de racionales, un solo real

Vas a comparar, con fracciones exactas, los truncamientos decimales de $\sqrt2$ con las aproximaciones de Herón, y a medir qué tan cerca están entre sí y de $\sqrt2$. Entra a la carpeta `numeros` y activa su entorno, como en las prácticas anteriores.

1. Guarda este programa como `cauchy.py` dentro de `numeros`:

```
"""Dos sucesiones de racionales con el mismo limite sqrt(2): su diferencia tiende a cero.

Uso: python cauchy.py
"""
from fractions import Fraction as F
from math import isqrt

def truncamiento(n):              # floor(sqrt(2) * 10^n) / 10^n, exacto con enteros
    return F(isqrt(2 * 10**(2 * n)), 10**n)

def heron(n):                     # x0 = 1, x_{k+1} = (x_k + 2/x_k) / 2
    x = F(1)
    for _ in range(n):
        x = (x + 2 / x) / 2
    return x

print(" n   a_n (truncamiento)   b_n (Heron)           |a_n - b_n|")
for n in range(0, 9):
    a, b = truncamiento(n), heron(n)
    print(f"{n:2}   {float(a):<18.12f}  {float(b):<20.15f}  {float(abs(a - b)):.3e}")

# Ninguna de las dos llega a sqrt(2): los cuadrados nunca valen 2, pero se acercan
for n in (4, 8):
    print(f"n={n}: a^2 - 2 = {float(truncamiento(n)**2 - 2):.3e}   b^2 - 2 = {float(heron(n)**2 - 2):.3e}")

# Cauchy: dos terminos lejanos de la cola se parecen entre si
for N in (2, 4, 6):
    cola = [truncamiento(n) for n in range(N, 12)]
    print(f"desde N={N}: max |a_m - a_n| = {float(max(cola) - min(cola)):.3e}  (< 10^-{N})")
```

2. Córrelo:

```
# Windows
python cauchy.py

# macOS y Linux
python3 cauchy.py
```

En esta máquina, la salida fue:

```
 n   a_n (truncamiento)   b_n (Heron)           |a_n - b_n|
 0   1.000000000000      1.000000000000000     0.000e+00
 1   1.400000000000      1.500000000000000     1.000e-01
 2   1.410000000000      1.416666666666667     6.667e-03
 3   1.414000000000      1.414215686274510     2.157e-04
 4   1.414200000000      1.414213562374690     1.356e-05
 5   1.414210000000      1.414213562373095     3.562e-06
 6   1.414213000000      1.414213562373095     5.624e-07
 7   1.414213500000      1.414213562373095     6.237e-08
 8   1.414213560000      1.414213562373095     2.373e-09
n=4: a^2 - 2 = -3.836e-05   b^2 - 2 = 4.511e-12
n=8: a^2 - 2 = -6.712e-09   b^2 - 2 = 8.355e-196
desde N=2: max |a_m - a_n| = 4.214e-03  (< 10^-2)
desde N=4: max |a_m - a_n| = 1.356e-05  (< 10^-4)
desde N=6: max |a_m - a_n| = 5.624e-07  (< 10^-6)
```

**Qué observar:** la distancia entre los dos caminos cae como una potencia de $10$ y los cuadrados se acercan a $2$ sin llegar. Herón es mucho más rápido ($b_8^2-2\sim10^{-196}$), pero para que representen el mismo real solo importa que $a_n-b_n\to0$. Las tres últimas líneas son la definición de Cauchy.

## Unicidad: dos cuerpos ordenados completos son isomorfos

Hay dos construcciones, cortaduras y sucesiones, y una definición axiomática. Si $\mathbb{R}$ es «cualquier cuerpo ordenado completo», hay que probar que las tres opciones no son números distintos. Un **isomorfismo de cuerpos ordenados** (*ordered field isomorphism*) es una biyección $\varphi\colon K\to L$ que cumple $\varphi(x+y)=\varphi(x)+\varphi(y)$, $\varphi(xy)=\varphi(x)\varphi(y)$ y $x<y\Rightarrow\varphi(x)<\varphi(y)$: un cambio de nombres que respeta todo lo que se puede hacer con los números.

**Teorema 8.23** (unicidad de los reales). Si $K$ y $L$ son cuerpos ordenados completos, existe un único isomorfismo de cuerpos ordenados $\varphi\colon K\to L$.

La idea: un cuerpo ordenado completo $K$ contiene una copia de $\mathbb{Q}$, y cada elemento $x$ queda determinado por qué racionales hay a su izquierda. Eso lo manda a una cortadura, y a todo $K$ en $\mathcal{D}$, así que dos cuerpos completos son copias de $\mathcal{D}$ y por tanto uno del otro.

Lo que hace falta primero. En un cuerpo ordenado $K$, los elementos $1,1+1,1+1+1,\dots$ son todos distintos ([Corolario 6.10](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html.html#c06-finito-no-ordenado)), así que $K$ contiene una copia de $\mathbb{Z}$ y de $\mathbb{Q}$: $\tfrac mn$ es $(m\cdot1)(n\cdot1)^{-1}$, y se escribe $r$ en lugar de $r\cdot1$. Si $K$ es completo, es arquimediano ([Teorema 7.8](https://aaramirez.github.io/mate-numeros/07-supremo.html.html#c07-arquimedes)) y $\mathbb{Q}$ es denso en $K$ ([Teorema 7.11](https://aaramirez.github.io/mate-numeros/07-supremo.html.html#c07-densidad)); ambos resultados se demostraron desde los axiomas de cuerpo ordenado completo, así que valen en $K$.

**Proposición 8.24** (un cuerpo completo es el de las cortaduras). Sea $K$ un cuerpo ordenado completo. La función $\psi\colon K\to\mathcal{D}$ dada por $\psi(x)=\{r\in\mathbb{Q}:r<x\}$ es una biyección que cumple $x<y\Leftrightarrow\psi(x)<\psi(y)$, $\psi(x+y)=\psi(x)+\psi(y)$ y $\psi(xy)=\psi(x)\psi(y)$.

**Demostración · [Proposición 8.24](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-psi).** *Es una cortadura.* (C1) Por Arquímedes hay enteros $n$ con $-n<x<n$; así $-n\in\psi(x)$ y $n\notin\psi(x)$. (C2) es transitividad. (C3) Si $r<x$, la densidad da un racional $r'$ con $r<r'<x$.

*Orden e inyectividad.* Si $x<y$, la densidad da un racional $r$ con $x<r<y$: $r\in\psi(y)\setminus\psi(x)$ y $\psi(x)\subseteq\psi(y)$. Así $\psi(x)<\psi(y)$, y $\psi$ es inyectiva.

*Sobreyectividad.* Sea $\alpha\in\mathcal{D}$. El conjunto de las copias en $K$ de los racionales de $\alpha$ no es vacío y está acotado por cualquier $s\notin\alpha$ (el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas)); sea $x$ su supremo en $K$. Si $r\in\alpha$, hay $r'\in\alpha$ con $r<r'\le x$ y $r\in\psi(x)$. Si $r<x$, $r$ no es cota de $\alpha$, hay $r'\in\alpha$ con $r<r'$ y $r\in\alpha$. Entonces $\psi(x)=\alpha$.

*Suma.* Si $r<x$ y $s<y$, entonces $r+s<x+y$: $\psi(x)+\psi(y)\subseteq\psi(x+y)$. Recíprocamente, sea $t<x+y$ racional y $\varepsilon=\tfrac{x+y-t}2>0$. Por la densidad hay un racional $r$ con $x-\varepsilon<r<x$, y $s=t-r<t-x+\varepsilon=y-\varepsilon<y$. Así $t=r+s\in\psi(x)+\psi(y)$.

*Producto.* Si $x,y>0$: un $p\le rs$ con $0<r<x$, $0<s<y$ cumple $p<xy$, así $\psi(x)\psi(y)\subseteq\psi(xy)$. Recíprocamente, sea $t<xy$ racional. Si $t\le0$, es $t\le rs$ para cualesquiera racionales positivos $r<x$, $s<y$. Si $t>0$, entonces $\tfrac ty<x$ y hay un racional $r$ con $\tfrac ty<r<x$; entonces $\tfrac tr<y$ y hay un racional $s$ con $\tfrac tr<s<y$, y $t<rs$. Para otros signos, $\psi(0)=0^*$ y la suma dan $\psi(-x)=-\psi(x)$, y las reglas de los signos ([Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html.html#c06-signos)) reducen todo al caso positivo. $\blacksquare$

∎

**Demostración · [Teorema 8.23](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-unicidad).** *Existencia.* Con $\psi_K\colon K\to\mathcal{D}$ y $\psi_L\colon L\to\mathcal{D}$ de la proposición, $\varphi=\psi_L^{-1}\circ\psi_K$ es una biyección que respeta suma, producto y orden.

*Unicidad.* Sea $\theta\colon K\to L$ un isomorfismo cualquiera. Cumple $\theta(1)=1$: de $\theta(1)=\theta(1\cdot1)=\theta(1)^2$ sale $\theta(1)\in\{0,1\}$, y $\theta(1)=0$ contradice que sea inyectiva. Por la suma, $\theta(n)=n$, y por el producto, $\theta(\tfrac mn)=\tfrac mn$: $\theta$ fija los racionales. Como respeta el orden, $r<x\Leftrightarrow r<\theta(x)$ para todo racional $r$, es decir, $\psi_L(\theta(x))=\psi_K(x)$ y $\theta(x)=\psi_L^{-1}(\psi_K(x))=\varphi(x)$. $\blacksquare$

∎

*Diagrama: **El isomorfismo está obligado, paso a paso.** Arriba, dos rectas, $K$ y $L$, con flechas verticales de una a otra: $0\mapsto0$, $1\mapsto1$, $2\mapsto2$ y también $\tfrac12\mapsto\tfrac12$, $\tfrac32\mapsto\tfrac32$ y un punto $x$ (con círculo) que se queda en el mismo lugar. Abajo, cuatro cajas encadenadas que dicen por qué: (1) $\varphi(1)=1$ porque $\varphi(1)=\varphi(1)^2$ y no es $0$; (2) $\varphi(n)=n$, sumando unos; (3) $\varphi(\tfrac mn)=\tfrac mn$, por el producto; (4) $\varphi(x)=\sup\{\varphi(r):r<x\}$, por el orden y la completitud.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-8))

> **Laboratorio interactivo: Un isomorfismo obligado: manda 1 a 1 y mira cómo quedan forzados los enteros, los racionales y, por supremos, todos los reales**
>
> Elige a qué número mandas el $1$ (prueba con $2$, con $0$ y con $-1$: el laboratorio dice qué falla). Con $1\mapsto1$, avanza por las etapas: los enteros $n=1+\dots+1$, los racionales $\tfrac mq$ (con un deslizador para el denominador $q$) y un real $x$ que eliges (como $\tfrac13$, $\sqrt2$, el número de oro, $\pi$ o $e$), cuya imagen es el supremo de las imágenes de los racionales de su izquierda. Las dos rectas, $K$ y $L$, quedan unidas por flechas verticales: no hay ninguna otra manera de dibujarlas.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-lab-5

**Corolario 8.25** (los reales no tienen simetrías). El único isomorfismo de cuerpos ordenados de $\mathbb{R}$ en sí mismo es la identidad.

La demostración es la unicidad del teorema con $K=L=\mathbb{R}$: $\theta$ fija los racionales y cada real queda fijo por el orden. El orden es en realidad consecuencia de las operaciones: si $x=y^2$, entonces $\varphi(x)=\varphi(y)^2\ge0$, así que todo homomorfismo de cuerpos $\mathbb{R}\to\mathbb{R}$ es creciente, y es la identidad. En cambio, $\mathbb{C}$ sí tiene un **automorfismo** (*automorphism*, un isomorfismo de un cuerpo consigo mismo) no trivial, la conjugación $z\mapsto\bar z$ del [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html), porque en $\mathbb{C}$ no hay un orden que respetar. Da igual construir los reales con cortaduras, con sucesiones o de otro modo: todo lo que se dice con operaciones y orden es lo mismo. Es el fenómeno del [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html.html#c01-categoricidad) para los naturales.

## Los reales no son numerables

Un libro de invitados con una línea por persona siempre se puede numerar: invitado 1, invitado 2, invitado 3… Un conjunto **numerable** (*countable*) es uno que se puede poner así en una lista infinita; $\mathbb{N}$, $\mathbb{Z}$ y $\mathbb{Q}$ lo son ([capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html) y el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html)). Los reales, que se construyeron con infinitos racionales por cada número, no. La demostración de aquí es la de Cantor (1874) y muestra de dónde viene la no numerabilidad: de la completitud. Hay otra más corta, el **argumento diagonal** (1891), en el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html).

**Lema 8.26** (intervalos encajados). Si $[a_1,b_1]\supseteq[a_2,b_2]\supseteq\cdots$ son intervalos cerrados de $\mathbb{R}$, existe un real $z$ que está en todos.

**Demostración · [Lema 8.26](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-encajados).** Las $a_n$ crecen y las $b_n$ decrecen, y para cualesquiera $n,m$, con $p=\max(n,m)$, $a_n\le a_p\le b_p\le b_m$. Así $\{a_n\}$ es no vacío y acotado por cada $b_m$, y por el axioma del supremo tiene supremo $z$. Entonces $a_n\le z$ para todo $n$ y $z\le b_m$ para todo $m$ (porque $b_m$ es una cota y $z$ es la menor): $z\in[a_n,b_n]$ para todo $n$. $\blacksquare$

∎

El lema es falso en $\mathbb{Q}$. Los intervalos $[a_n,a_n+10^{-n}]$, con $a_n$ el truncamiento decimal de $\sqrt2$, tienen intersección vacía en $\mathbb{Q}$.

**Teorema 8.27** (los reales no son numerables (Cantor, 1874)). Ninguna sucesión $x_1,x_2,x_3,\dots$ de números reales contiene a todos los reales.

La idea de la demostración: se construye una cadena de intervalos cada vez más chicos, de modo que el $n$-ésimo esquive al $x_n$; el real que está en todos los intervalos no es ninguno de la lista.

**Demostración · [Teorema 8.27](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-no-numerable).** Dada la sucesión, sea $I_1=[x_1+1,x_1+2]$, que no contiene a $x_1$. Si ya se tiene $I_n=[a,b]$ con $a<b$, se divide en tres intervalos cerrados iguales de largo $h=\tfrac{b-a}3$: $[a,a+h]$, $[a+h,a+2h]$ y $[a+2h,b]$. El número $x_{n+1}$ está a lo sumo en dos de ellos (en dos solo si es un extremo común), así que alguno no lo contiene: ese es $I_{n+1}$. Resulta $I_1\supseteq I_2\supseteq\cdots$ y $x_n\notin I_n$ para todo $n$. Por el [Lema 8.26](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-encajados) hay un real $z$ en todos los $I_n$; como $z\in I_n$ y $x_n\notin I_n$, $z\ne x_n$ para todo $n$: $z$ no aparece en la lista. $\blacksquare$

∎

*Diagrama: **Una cadena de intervalos que esquiva cada número de la lista** (un ejemplo, con otra elección del primer intervalo). Cuatro rectas, una debajo de otra, con la misma escala. $I_1=[0,1]$ (el $x_1=1{,}1$ queda afuera, marcado con una cruz). $I_2=[0,\tfrac13]$ (el $x_2=0{,}5$ queda afuera). $I_3=[\tfrac19,\tfrac29]$ (el $x_3=0{,}05$ queda afuera). $I_4=[\tfrac1{9},\tfrac4{27}]$ (el $x_4=0{,}16$ queda afuera). Una línea vertical punteada cruza los cuatro intervalos por el punto $z\approx0{,}13$, que ninguna cruz toca. Debajo, la cuenta: cada intervalo mide un tercio del anterior, así que el $n$-ésimo mide $3^{1-n}$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#08-diagrama-9))

Dos consecuencias. La primera: lo único que usó la demostración fueron los axiomas de cuerpo ordenado completo (dividir en tres partes iguales y el supremo), así que **ningún cuerpo ordenado completo es numerable**. Como $\mathbb{Q}$ sí lo es, $\mathbb{Q}$ no puede ser completo: es una segunda demostración de que tiene huecos, que no exhibe ninguno. La segunda: los irracionales no son numerables, porque $\mathbb{R}=\mathbb{Q}\cup(\mathbb{R}\setminus\mathbb{Q})$ y la unión de dos numerables sería numerable. Y los algebraicos del [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) no los agotan: existen reales trascendentes. El **cardinal del continuo** es tema del [capítulo 10 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/10-cardinales.html).

## Ejercicios

**Ejercicio 8.1** ★☆☆. Decide cuáles son cortaduras y, en las que lo sean, di si el corte cae en un racional o en un hueco: (a) $\{q:q<-2\}$; (b) $\{q:q\le5\}$; (c) $\{q:q<0\text{ o }q^3<4\}$; (d) $\{q:q^2<4\text{ o }q<0\}$; (e) $\{q:q\ne1\}$.

**Pista.** Revisa (C1), (C2) y (C3) una por una. Para (c), ¿qué número real tiene cubo $4$ y es racional? Para (d), ¿cuál es el supremo?

**Solución.** (a) Es $(-2)^*$: cortadura, corte en el racional $-2$. (b) Tiene máximo $5$: no cumple (C3). (c) Cortadura (positivos con $q^3<4$ y los negativos), corte en $\sqrt[3]{4}$, que es irracional: hueco. (d) Son $\{q<2\}$ (si $q^2<4$ y $q\ge0$, $q<2$): la cortadura $2^*$, corte en el racional $2$. (e) No es cerrado hacia abajo: contiene a $2$ y no a $1$, y falla (C2).

**Ejercicio 8.2** ★☆☆. Demuestra que $-(r^*)=(-r)^*$ para todo racional $r$, y que $\tfrac12^*<\sqrt2<\tfrac32^*$ en $\mathcal{D}$ (donde $\sqrt2$ es la cortadura $S$ del [Ejemplo 8.4](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-ej-raiz2)), dando en cada caso un racional que esté en una y no en la otra.

**Pista.** Para el opuesto usa la definición con un $\rho>0$ y, para la inclusión de $(-r)^*$, elige $\rho$ como la mitad de la distancia. Para el orden, un racional entre $\tfrac12$ y $\sqrt2$ es $1$.

**Solución.** Si $p\in-(r^*)$, hay $\rho>0$ con $-p-\rho\notin r^*$, es decir, $-p-\rho\ge r$, y entonces $p\le-r-\rho<-r$. Si $p<-r$, con $\rho=\tfrac{-r-p}2>0$ se tiene $-p-\rho=\tfrac{r-p}2=r+\rho\ge r$, así que $-p-\rho\notin r^*$ y $p\in-(r^*)$. Para el orden: si $q<\tfrac12$ y $q\ge0$, $q^2<\tfrac14<2$, así que $\tfrac12^*\subseteq S$, y $1\in S\setminus\tfrac12^*$. Si $q\in S$ y $q\ge\tfrac32$, sería $q^2\ge\tfrac94>2$: absurdo; así $S\subseteq\tfrac32^*$, y $1{,}45\in\tfrac32^*\setminus S$ porque $1{,}45^2=2{,}1025>2$.

**Ejercicio 8.3** ★☆☆. Si $\alpha=\sqrt2$ y $\beta=\sqrt3$ (las cortaduras de los huecos), da dos racionales $p\in\alpha$ y $q\in\beta$ cuya suma sea mayor que $3$, y explica por qué ninguna suma $p+q$ llega a $\sqrt2+\sqrt3\approx3{,}146$.

**Pista.** Prueba con $p=1{,}41$ y $q=1{,}73$. Usa el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas).

**Solución.** $1{,}41^2=1{,}9881<2$ y $1{,}73^2=2{,}9929<3$, así que $p+q=3{,}14>3$. Ninguna suma llega a $\sqrt2+\sqrt3$, porque todo $p\in\alpha$ cumple $p<\sqrt2$ y todo $q\in\beta$ cumple $q<\sqrt3$ (el lema de las cortaduras), y se suman las desigualdades; de hecho la frontera de $\alpha+\beta$ es $\sqrt2+\sqrt3$, que no pertenece a $\alpha+\beta$.

**Ejercicio 8.4** ★★★. Sea $\alpha>0^*$ y $\alpha^{-1}=\{p\in\mathbb{Q}:p<\tfrac1u\text{ para algún }u\notin\alpha\}$. Demuestra que es una cortadura, que contiene racionales positivos (así $\alpha^{-1}>0^*$) y que $\alpha\cdot\alpha^{-1}=1^*$.

**Pista.** Los $u\notin\alpha$ son positivos y mayores que todo elemento de $\alpha$. Para $1^*\subseteq\alpha\alpha^{-1}$ necesitas un $r\in\alpha$ y un $u\notin\alpha$ tan cercanos que $\tfrac ru$ pase de un $w<1$ dado: busca, con denominador $n$ grande, el mayor $\tfrac kn$ que está en $\alpha$.

**Solución.** *Cortadura.* (C1) Hay algún $u\notin\alpha$, y $\tfrac1u-1\in\alpha^{-1}$ es un elemento; también lo es $\tfrac1{2u}>0$, así que contiene racionales positivos y $\alpha^{-1}>0^*$. Si $r\in\alpha$ es positivo, $\tfrac1r\notin\alpha^{-1}$: sería $\tfrac1r<\tfrac1u$ con $u\notin\alpha$, es decir $u<r$, contra el [Lema 8.2](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html#c08-lema-cotas). (C2) es inmediato. (C3) Si $p<\tfrac1u$, el promedio $\tfrac12(p+\tfrac1u)$ sigue siendo menor que $\tfrac1u$ y mayor que $p$. *Producto, $\subseteq$.* Si $p\le rs$ con $r\in\alpha$, $s\in\alpha^{-1}$ positivos y $s<\tfrac1u$, el lema da $r<u$, y $rs<us<1$: $p\in1^*$. *Producto, $\supseteq$.* Sea $w\in1^*$. Si $w\le0$, ya es $\le rs$ para cualesquiera positivos. Si $0<w<1$: sea $c>0$ en $\alpha$ y $n$ con $\tfrac1n<(1-w)c$ y $\tfrac1n<c$. Entre los $\tfrac kn\in\alpha$ hay un mayor $r=\tfrac kn$ (los múltiplos $\tfrac kn$ de $\alpha$ están acotados) y $u=\tfrac{k+1}n\notin\alpha$. Como $\alpha$ contiene un múltiplo de $\tfrac1n$ en $(c-\tfrac1n,c]$ y $\tfrac1n<c$, es $r>0$; y $u-r=\tfrac1n<(1-w)c<(1-w)u$, es decir, $\tfrac ru>w$. El racional $s=\tfrac wr$ cumple $s<\tfrac1u$, así que $s\in\alpha^{-1}$, y $w=rs$.

**Ejercicio 8.5** ★★☆. Demuestra que toda sucesión de Cauchy de racionales está acotada, y que si $(a_n)$ y $(b_n)$ son de Cauchy, también lo es $(a_nb_n)$. ¿Es de Cauchy $\left(\tfrac{(-1)^n}n\right)$? ¿Y $(n^2)$?

**Pista.** Con $\varepsilon=1$ la cola entra en $(a_N-1,a_N+1)$. Para el producto: $a_mb_m-a_nb_n=a_m(b_m-b_n)+b_n(a_m-a_n)$.

**Solución.** Con $\varepsilon=1$ y su $N$, $|a_n|\le\max(|a_1|,\dots,|a_N|)+1$ para todo $n$. Si $|a_n|,|b_n|\le M$, $|a_mb_m-a_nb_n|\le M(|b_m-b_n|+|a_m-a_n|)$, y se elige $N$ para que cada diferencia sea menor que $\tfrac\varepsilon{2M}$. La sucesión $\tfrac{(-1)^n}n$ sí es de Cauchy (tiende a $0$: es nula). $(n^2)$ no lo es: no está acotada.

**Ejercicio 8.6** ★★☆. Sean $(a_n)$ y $(b_n)$ sucesiones de Cauchy de racionales positivos, con $a_n^2-2\to0$ y $b_n^2-2\to0$ y con $a_n,b_n\ge1$. Demuestra que $(a_n-b_n)$ es nula, es decir, que las dos representan el mismo real.

**Pista.** $a_n-b_n=\dfrac{a_n^2-b_n^2}{a_n+b_n}$ y $a_n+b_n\ge2$.

**Solución.** $|a_n-b_n|=\dfrac{|a_n^2-2-(b_n^2-2)|}{a_n+b_n}\le\tfrac12\left(|a_n^2-2|+|b_n^2-2|\right)$, que tiende a $0$. Así los truncamientos decimales y las aproximaciones de Herón son equivalentes: ambas tienen $a_n^2\to2$ y términos mayores o iguales que $1$.

**Ejercicio 8.7** ★★☆. Sean $\alpha,\beta,\gamma>0^*$. Demuestra que $\alpha(\beta+\gamma)=\alpha\beta+\alpha\gamma$. ¿Cómo se pasa de aquí a cortaduras con signo?

**Pista.** Para «$\subseteq$» usa $r(s+t)=rs+rt$. Para «$\supseteq$», un elemento de la suma es $\le r_1s+r_2t$; acótalo por $r(s+t)$ con $r=\max(r_1,r_2)$.

**Solución.** *$\subseteq$.* Un $p\in\alpha(\beta+\gamma)$ cumple $p\le rw$ con $r\in\alpha$ y $w\in\beta+\gamma$ positivos, y $w=s+t$ con $s\in\beta$, $t\in\gamma$. Si $s\le0$, se cambia $s$ por un positivo de $\beta$: la suma crece, así que se puede suponer $s,t>0$ (igual con $t$). Entonces $p\le rs+rt$, con $rs\in\alpha\beta$ y $rt\in\alpha\gamma$: $p\in\alpha\beta+\alpha\gamma$ (que es cerrado hacia abajo). *$\supseteq$.* Un elemento de $\alpha\beta+\alpha\gamma$ es $p_1+p_2$ con $p_1\le r_1s$ y $p_2\le r_2t$ ($r_i\in\alpha$, $s\in\beta$, $t\in\gamma$, positivos). Con $r=\max(r_1,r_2)\in\alpha$, $p_1+p_2\le r_1s+r_2t\le r(s+t)$, y $s+t\in\beta+\gamma$ es positivo: $p_1+p_2\in\alpha(\beta+\gamma)$. *Con signo.* Los demás casos se reducen a este con $-(\alpha\beta)=(-\alpha)\beta$ y con la suma de opuestos: por ejemplo, si $\alpha>0^*>\beta$ y $\beta+\gamma>0^*$, se aplica el caso positivo a $\beta+\gamma$ y $-\beta$ (que suman $\gamma$) y se pasa $\alpha\beta$ al otro lado.

## Con la IA

### Prompt para la IA: Revisar mi demostración de una cortadura

```
Te paso mi demostración de que cierto conjunto $\alpha\subseteq\mathbb{Q}$ es una cortadura de Dedekind (por ejemplo $\{q: q<0\text{ o }q^3<5\}$). No la reescribas: dime si probé las tres condiciones (C1), (C2) y (C3), cuál usé sin darme cuenta y qué ejemplo concreto de racional rompería la que me falta.
```

### Prompt para la IA: Dos construcciones, una pregunta

```
Explícame con un ejemplo numérico concreto cómo el mismo real $\sqrt3$ aparece como una cortadura y como una clase de sucesiones de Cauchy de racionales, y por qué el teorema de unicidad dice que son «el mismo». Después dame tres ejercicios, de fácil a difícil, para comprobar que lo entendí, y no me des las soluciones hasta que te las pida.
```

## La idea clave

Una lista de requisitos no prueba que alguien la cumpla. Dedekind lo resolvió con material ya conocido: un número real es una cortadura, un conjunto de racionales cerrado hacia abajo y sin máximo. El orden es la inclusión, la suma y el producto se calculan elemento a elemento y el supremo de una familia es su unión, así que no queda ningún hueco. Cantor y Méray lo hicieron con sucesiones de Cauchy, y dos cuerpos ordenados completos cualesquiera se corresponden de una sola manera, porque cada elemento queda determinado por los racionales a su izquierda. Y como cada número exige infinitos racionales, el resultado no cabe en una lista.

## Pruébate

### Pruébate

- **¿Por qué $\{q:q\le1\}$ no es una cortadura?**
  Respuesta: Porque tiene máximo, $1$, y (C3) lo prohíbe. La cortadura del $1$ es $\{q:q<1\}$.
- **¿Cuándo el corte de una cortadura cae en un racional y cuándo en un hueco?**
  Respuesta: Cae en un racional cuando el lado derecho tiene primer elemento, como en $\tfrac32^*$; cae en un hueco cuando no lo tiene, como en $\sqrt2$.
- **¿Cuál es el supremo de $\{(1-\tfrac1k)^*:k\ge1\}$?**
  Respuesta: Su unión, que es $\{q:q<1\}=1^*$.
- **¿Por qué no se puede construir $\mathbb{R}$ con pares de racionales?**
  Respuesta: Porque eso daría solo una cantidad numerable de números, y $\mathbb{R}$ no es numerable.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los números $p$-ádicos y qué dice el teorema de Ostrowski sobre las maneras de completar $\mathbb{Q}$?
   Pista: busca «Ostrowski theorem p-adic numbers completion of Q».
2. ¿Qué son los números surreales de Conway y cómo generalizan las cortaduras de Dedekind?
   Pista: busca «surreal numbers Conway construction».
3. ¿Qué es la compleción de Dedekind–MacNeille de un conjunto ordenado y qué sale si se empieza con un orden distinto de $\mathbb{Q}$?
   Pista: busca «Dedekind–MacNeille completion».
4. ¿Por qué en la matemática constructiva no se puede decidir en general si un real es cero o no?
   Pista: busca «constructive real numbers decidable equality».

## Para saber más

### Para saber más

- [Dedekind cut](https://en.wikipedia.org/wiki/Dedekind_cut) · la definición y las variantes de la cortadura, con sus propiedades, en inglés
- [Construction of the real numbers](https://en.wikipedia.org/wiki/Construction_of_the_real_numbers) · las construcciones por cortaduras, sucesiones de Cauchy y otras, comparadas, en inglés

---

# Decimales, aproximación y fracciones continuas

*Nadie ha escrito nunca √2 completo, ni π, ni siquiera 1/3 en decimales: se escriben unas cifras y se promete un error. Este capítulo convierte esa promesa en matemática. Cada real tiene un nombre hecho de cifras, que es único salvo por las colas de nueves; las cifras significativas miden el error relativo; la base 2 explica por qué 0,1 no cabe en una computadora, y las fracciones continuas encuentran las mejores fracciones para aproximar un número: 22/7 y 355/113 para π.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La representación decimal de un real y por qué 0,999… = 1

Imagina que mides el largo de una mesa con una cinta métrica. Primero ves que pasa de 1 metro y no llega a 2: el largo está en el tramo $[1, 2)$. La cinta divide ese metro en diez decímetros, y el borde de la mesa cae entre la marca 1,4 y la marca 1,5. Cada decímetro está dividido en diez centímetros, y el borde cae entre 1,41 y 1,42. Si la cinta tuviera marcas cada vez más finas, sin fin, cada paso elegiría uno de diez tramos, y la lista de elecciones sería el **desarrollo decimal** (*decimal expansion*) del largo: $1{,}41\dots$

> **Imagínalo así.** Un desarrollo decimal funciona como una dirección postal que nunca termina: país, ciudad, barrio, calle, edificio, piso, apartamento… Cada dato elige una parte entre diez y achica la zona de búsqueda. Ninguna dirección finita señala un punto exacto de la recta, pero la dirección infinita sí: es el único punto que está en todas las zonas a la vez.

En el [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html) la recta quedó completa: ya no tiene huecos. Ahora le ponemos nombre a cada uno de sus puntos, y para eso basta lo que ya sabemos de los reales: la parte entera $\lfloor x\rfloor$, la propiedad arquimediana y el axioma del supremo del [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html). Trabajamos con $x \ge 0$; un real negativo se escribe con un signo menos delante del desarrollo de $-x$.

*Diagrama: **Cada cifra elige un tramo entre diez.** Cuatro rectas, una debajo de otra, cada una diez veces más ampliada que la anterior. La primera va de 1 a 2 y su décimo $[1{,}4;\ 1{,}5]$ está resaltado; las líneas punteadas lo llevan a la segunda recta, que va de 1,4 a 1,5 y resalta $[1{,}41;\ 1{,}42]$. La tercera resalta $[1{,}414;\ 1{,}415]$ y la cuarta muestra el punto $\sqrt2 = 1{,}41421\dots$ dentro de ese último tramo. A la derecha, la desigualdad que cada recta añade.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-1))

**Definición 9.1** (desarrollo decimal). Un **desarrollo decimal** es una expresión $a_0{,}d_1d_2d_3\dots$ con $a_0 \in \mathbb{N}$ y cifras $d_k \in \{0, 1, \dots, 9\}$. Sus **truncamientos** (*truncations*) son los racionales

$$
t_n = a_0 + \frac{d_1}{10} + \frac{d_2}{10^2} + \cdots + \frac{d_n}{10^n}, \qquad n \in \mathbb{N}.
$$

El número que representa el desarrollo es $\sup_n t_n$, y escribimos $a_0{,}d_1d_2\dots = \sup_n t_n$.

El supremo existe por el axioma del capítulo 7: los truncamientos crecen y están acotados por $a_0 + 1$, porque $0{,}99\dots9$ con $n$ nueves vale $1 - 10^{-n}$. Ejemplo: $0{,}333\dots$ tiene truncamientos $0{,}3;\ 0{,}33;\ 0{,}333;\dots$, y su supremo es $1/3$, porque $1/3 - t_n = 10^{-n}/3$ se hace menor que cualquier positivo.

La definición dice qué número nombra un desarrollo. La pregunta al revés es la importante: ¿todo real tiene un desarrollo? La receta es la de la cinta métrica: $\lfloor 10^n x \rfloor$ cuenta cuántas marcas de tamaño $10^{-n}$ caben antes de $x$.

**Teorema 9.2** (todo real tiene desarrollo decimal). Sea $x \ge 0$ y sea $m_n = \lfloor 10^n x \rfloor$ para $n \in \mathbb{N}$. Las cifras $a_0 = m_0$ y $d_n = m_n - 10\,m_{n-1}$ (para $n \ge 1$) están en $\{0, \dots, 9\}$, el truncamiento $n$ del desarrollo $a_0{,}d_1d_2\dots$ es $t_n = m_n/10^n$, y

$$
t_n \le x < t_n + 10^{-n} \quad\text{para todo } n, \qquad x = a_0{,}d_1d_2d_3\dots
$$

**Demostración · [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia).** Por definición de parte entera, $m_n \le 10^n x < m_n + 1$. Multiplicando por 10 la desigualdad del paso $n-1$, se obtiene $10\,m_{n-1} \le 10^n x < 10\,m_{n-1} + 10$. Como $10\,m_{n-1}$ es un entero menor o igual que $10^n x$ y $m_n$ es el mayor de esos enteros, $10\,m_{n-1} \le m_n$; y como $m_n \le 10^n x < 10\,m_{n-1} + 10$, también $m_n \le 10\,m_{n-1} + 9$. Así $0 \le d_n \le 9$.

Por inducción, $t_n = m_n/10^n$: vale para $n = 0$, y si vale para $n-1$, entonces $t_n = t_{n-1} + d_n/10^n = (10\,m_{n-1} + d_n)/10^n = m_n/10^n$. Dividiendo $m_n \le 10^n x < m_n + 1$ entre $10^n$ queda $t_n \le x < t_n + 10^{-n}$.

Falta ver que $x = \sup_n t_n$. Ya sabemos que $x$ es cota superior de los $t_n$. Si $y < x$, la propiedad arquimediana da un $n$ con $1/n < x - y$, y como $10^n > n$, también $10^{-n} < x - y$. Entonces $t_n > x - 10^{-n} > y$, y $y$ no es cota superior. Luego $x$ es la menor cota superior. $\blacksquare$

∎

Por ejemplo, para $x = \sqrt2$: $m_3 = 1414$, porque $1414^2 = 1\,999\,396 \le 2\,000\,000 < 1415^2$: solo se comparan cuadrados de enteros.

Ahora el resultado que asombra a todo el que lo ve por primera vez. Todo depende de cuánto puede valer una «cola» de cifras.

**Lema 9.3** (lo que vale una cola). Para cualquier sucesión de cifras, $0 \le 0{,}d_1d_2d_3\dots \le 1$. Vale $1$ si y solo si todas las cifras son 9, y vale $0$ si y solo si todas son 0.

**Demostración · [Lema 9.3](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-cola).** Cada truncamiento cumple $0 \le t_n \le 0{,}99\dots9 = 1 - 10^{-n} < 1$, así que el supremo está en $[0, 1]$. Si todas las cifras son 9, entonces $t_n = 1 - 10^{-n}$, y ningún $y < 1$ es cota superior: por la propiedad arquimediana hay un $n$ con $10^{-n} < 1 - y$, es decir, $t_n > y$. El supremo es 1. Si alguna cifra $d_j$ es como mucho 8, cada truncamiento con $n \ge j$ es a lo sumo $0{,}99\dots9$ con la cifra $j$ rebajada en uno, es decir, $t_n \le 1 - 10^{-n} - 10^{-j} < 1 - 10^{-j}$, y el supremo es a lo sumo $1 - 10^{-j} < 1$. Lo de los ceros es más fácil: si alguna cifra $d_j$ es positiva, $t_j \ge 10^{-j} > 0$. $\blacksquare$

∎

**Ejemplo 9.4** (0,999… = 1). Por el [Lema 9.3](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-cola) con todas las cifras iguales a 9, $0{,}999\dots = 1$. No es una aproximación ni un límite que «nunca llega»: los dos desarrollos $0{,}999\dots$ y $1{,}000\dots$ nombran el **mismo** real. Otra forma de verlo: si $0{,}999\dots$ fuera menor que 1, la diferencia $d = 1 - 0{,}999\dots$ sería positiva y, como $0{,}999\dots \ge t_n = 1 - 10^{-n}$, cumpliría $d \le 10^{-n}$ para todo $n$. Ningún positivo es menor que todas las potencias $10^{-n}$, por Arquímedes.

La objeción de siempre es «se acerca a 1, pero nunca llega». Esa frase describe la sucesión $0{,}9;\ 0{,}99;\ 0{,}999;\dots$, que en efecto nunca llega a 1. Pero el símbolo $0{,}999\dots$ no es la sucesión, sino su supremo: un solo número, fijo, que no se mueve. El truco escolar ($10x - x = 9$) supone que se pueden restar desarrollos infinitos cifra a cifra, y eso hay que demostrarlo; con supremos no hace falta.

> **Laboratorio interactivo: ¿0,999… = 1? Agrega nueves y mira la distancia a 1 caer por debajo de cualquier ε que elijas**
>
> Elige un $\varepsilon$ con los deslizadores (una cifra y una potencia de 10) y agrega nueves con el deslizador de abajo o con el botón. La recta muestra, a la misma escala, la distancia $1 - 0{,}99\dots9 = 10^{-n}$ y el tramo de largo $\varepsilon$ que termina en 1, y se amplía sola para que se vean. La lectura dice desde qué cantidad de nueves la distancia queda por debajo de tu $\varepsilon$. Prueba con $\varepsilon = 1 \times 10^{-12}$ y con $\varepsilon = 2 \times 10^{-12}$: ¿por qué uno pide un nueve más que el otro?
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-lab-3

Solo los números con dos desarrollos son los que tienen una cola de nueves, y eso los identifica.

**Teorema 9.5** (unicidad del desarrollo decimal). Dos desarrollos decimales distintos representan el mismo real si y solo si son de la forma

$$
a_0{,}d_1\dots d_{n-1}\,d_n\,999\dots \quad\text{y}\quad a_0{,}d_1\dots d_{n-1}\,(d_n + 1)\,000\dots
$$

con $d_n \le 8$ (o, si $n = 0$, $a_0{,}999\dots$ y $(a_0+1){,}000\dots$). En particular, todo $x \ge 0$ tiene exactamente un desarrollo que no termina en una cola de nueves, el del [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia), y los únicos reales con dos desarrollos son los de la forma $m/10^n$ con $m, n \in \mathbb{N}$.

La idea de la demostración: si dos desarrollos se separan en la cifra $n$, el de la cifra menor queda a la izquierda de la marca $t_n + 10^{-n}$ y el otro a la derecha; solo pueden coincidir justo en la marca.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-unicidad).** Un desarrollo se parte en su truncamiento y su cola: $a_0{,}d_1d_2\dots = t_n + 10^{-n}\cdot 0{,}d_{n+1}d_{n+2}\dots$, porque los truncamientos de la izquierda son $t_n$ más $10^{-n}$ por los de la cola, y el supremo respeta esa cuenta. Supón que dos desarrollos se separan por primera vez en la cifra $n$ (contando la parte entera como cifra 0), con $d_n < d'_n$, y que los dos tienen el mismo truncamiento $t_{n-1}$ antes de esa cifra (con $t_{-1} = 0$ si $n = 0$). Por el [Lema 9.3](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-cola), el primero vale como mucho $t_{n-1} + d_n 10^{-n} + 10^{-n}$ y el segundo vale al menos $t_{n-1} + d'_n 10^{-n} \ge t_{n-1} + (d_n + 1)10^{-n}$. Si son iguales, todas las desigualdades son igualdades: $d'_n = d_n + 1$, la cola del primero vale 1 (todo nueves) y la del segundo vale 0 (todo ceros). La recíproca es el [Lema 9.3](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-cola). El desarrollo del [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia) no termina en nueves: si $d_k = 9$ para todo $k > N$, se tendría $x \ge t_k = t_N + 10^{-N} - 10^{-k}$ para todo $k$, luego $x \ge t_N + 10^{-N}$, contra $x < t_N + 10^{-N}$. $\blacksquare$

∎

*Diagrama: **Dos nombres para el mismo punto.** Arriba, lo que le falta a $0{,}9$, a $0{,}99$, a $0{,}999$ y a $0{,}9999$ para llegar a 1: cuatro barras, cada una diez veces más corta que la anterior ($0{,}1$; $0{,}01$; $0{,}001$; $0{,}0001$). Ningún número positivo cabe debajo de todas ellas. Abajo, el tramo de $0{,}2$ a $0{,}3$ con sus diez marcas: el punto $0{,}25$ cae justo en una marca, la frontera entre $[0{,}24;\ 0{,}25]$ y $[0{,}25;\ 0{,}26]$. Si en cada paso eliges el tramo de la izquierda, escribes $0{,}24999\dots$; si eliges el de la derecha, $0{,}25000\dots$* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-2))

Este teorema cumple una promesa: el argumento diagonal de Cantor, en el [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html), usa que el desarrollo sin colas de nueves es único. Y responde una pregunta práctica: los números con dos nombres son justo los decimales finitos, los que una calculadora muestra completos. Qué desarrollos son **periódicos** (*repeating decimals*), y por qué son exactamente los racionales, se demostró en el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html).

## Notación científica y cifras significativas

La unidad astronómica, la distancia media de la Tierra al Sol, es de unos $149\,597\,870\,700$ metros; el radio de Bohr, de unos $0{,}000\,000\,000\,052\,9$. Escritos así, lo que importa se pierde entre ceros. La solución es separar las dos informaciones: $1{,}496 \times 10^{11}$ y $5{,}29 \times 10^{-11}$.

**Definición 9.6** (notación científica). Un real $x \ne 0$ está escrito en **notación científica** (*scientific notation*) si $x = \pm\, m \times 10^{e}$ con $1 \le m < 10$ y $e \in \mathbb{Z}$. El número $m$ es la **mantisa** (*significand*) y $e$ es el **exponente** (*exponent*), que también se llama **orden de magnitud** (*order of magnitude*).

Ejemplo: $0{,}00304 = 3{,}04 \times 10^{-3}$. Contraejemplo: $30{,}4 \times 10^{-4}$ es el mismo número, pero no está en notación científica, porque la mantisa no está entre 1 y 10. Calculadoras y lenguajes de programación escriben $3{,}04 \times 10^{-3}$ como `3.04e-3`, con punto y una `e` que se lee «por diez a la».

**Proposición 9.7** (la notación científica existe y es única). Todo real $x \ne 0$ se escribe en notación científica de una sola manera.

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-cientifica-unica).** Basta el caso $x > 0$. El conjunto $E = \{e \in \mathbb{Z} : 10^e \le x\}$ no es vacío: por Arquímedes hay $n$ con $10^{-n} < x$. Está acotado superiormente: hay $n$ con $10^n > x$, y entonces ningún $e \ge n$ está en $E$. Un conjunto de enteros no vacío y acotado superiormente tiene máximo (es el buen orden del [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html), aplicado a $\{n - e : e \in E\}$). Sea $e$ ese máximo: $10^e \le x < 10^{e+1}$, y $m = x/10^e$ cumple $1 \le m < 10$. Si también $x = m'\,10^{e'}$ con $1 \le m' < 10$, entonces $10^{e'} \le x < 10^{e'+1}$; los intervalos $[10^e, 10^{e+1})$ son disjuntos para exponentes distintos, así que $e' = e$ y $m' = m$. $\blacksquare$

∎

*Diagrama: **Una regla de potencias de 10.** El eje marca los exponentes de $10^{-11}$ a $10^{12}$ metros, con la misma distancia entre cada potencia y la siguiente. Seis longitudes en notación científica: el radio de Bohr ($5{,}29 \times 10^{-11}$ m), la longitud de onda de la luz verde (unos $5{,}5 \times 10^{-7}$ m), una persona ($1{,}7$ m, es decir, $1{,}7 \times 10^{0}$), el Everest ($8{,}849 \times 10^{3}$ m), el radio medio de la Tierra ($6{,}371 \times 10^{6}$ m) y la unidad astronómica ($1{,}496 \times 10^{11}$ m). El exponente dice en qué casilla cae cada una; la mantisa, dónde dentro de la casilla.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-3))

¿Por qué escribir $1{,}496 \times 10^{11}$ y no $1{,}5 \times 10^{11}$, o $1{,}495\,978\,707 \times 10^{11}$? Porque las cifras de la mantisa son una promesa. Quien escribe que una tabla mide $3{,}40$ m dice algo distinto de quien escribe $3{,}4$ m: el primero garantiza los centímetros; el segundo, solo los decímetros.

**Definición 9.8** (cifras significativas). Un valor aproximado escrito $a = \pm\, c_0{,}c_1\dots c_{n-1} \times 10^{e}$, con $c_0 \ne 0$, tiene $n$ **cifras significativas** (*significant figures*). Si el valor exacto $x$ cumple

$$
|x - a| \le \tfrac12 \times 10^{\,e-n+1},
$$

es decir, si el error no pasa de media unidad de la última cifra escrita, decimos que las $n$ cifras de $a$ son **correctas**.

Ejemplo: $0{,}00450 = 4{,}50 \times 10^{-3}$ tiene 3 cifras significativas; los ceros de la izquierda no cuentan, porque solo dicen dónde va la coma, y el cero final sí cuenta, porque afirma que la cifra de las cienmilésimas es 0. Si son correctas, el valor exacto está entre $0{,}004495$ y $0{,}004505$. Contraejemplo: «$1200$» es ambiguo (dos o cuatro cifras); la notación científica lo aclara.

*Diagrama: **Cómo contar cifras significativas.** Una tabla con cinco valores escritos: $0{,}00450$; $12{,}30$; $1200$; $3{,}14159$; $100{,}0$. Para cada uno, su notación científica, cuántas cifras significativas tiene y el error que promete (media unidad de la última cifra). Las cifras significativas van resaltadas; los ceros que solo ubican la coma, en gris. La fila de $1200$ tiene dos versiones, porque escrito así es ambiguo.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-4))

Las cifras significativas miden el **error relativo**, no el absoluto. Esa es su razón de ser.

**Proposición 9.9** (cifras correctas y error relativo). Si $a \ne 0$ tiene $n$ cifras significativas correctas como aproximación de $x$, entonces

$$
\frac{|x - a|}{|a|} \le 5 \times 10^{-n}.
$$

**Demostración · [Proposición 9.9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-relativo).** Con $a = \pm\, m \times 10^e$ y $1 \le m < 10$, se tiene $|a| \ge 10^e$. Entonces $|x - a|/|a| \le \tfrac12 10^{e-n+1}/10^e = \tfrac12 10^{1-n} = 5 \times 10^{-n}$. $\blacksquare$

∎

Por eso $1{,}496 \times 10^{11}$ m y $5{,}29 \times 10^{-11}$ m son igual de «precisos», aunque el error del primero sea de millones de metros: los dos están garantizados a unas pocas partes por mil.

## Aproximar por exceso y por defecto, y el error

Para hablar de aproximaciones sin vaguedad hacen falta tres palabras.

**Definición 9.10** (error, defecto y exceso). Sea $a$ una aproximación del real $x$. El **error absoluto** (*absolute error*) es $|x - a|$ y, si $x \ne 0$, el **error relativo** (*relative error*) es $|x - a|/|x|$. La aproximación es **por defecto** (*from below*) si $a \le x$ y **por exceso** (*from above*) si $a \ge x$.

Ejemplo: $3{,}14$ aproxima a $\pi$ por defecto, con error de unos $0{,}0016$; $22/7$ lo aproxima por exceso, con error de unos $0{,}0013$. En la práctica casi nunca se conoce el error exacto (si se conociera $x - a$, se conocería $x$): lo que se publica es una **cota**, como «$|x - a| \le 0{,}005$».

Las dos formas de cortar un desarrollo decimal dan dos cotas distintas.

**Proposición 9.11** (truncar y redondear). Sea $x \ge 0$ con truncamientos $t_n$ como en el [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia). Entonces $t_n$ aproxima a $x$ por defecto y $t_n + 10^{-n}$ por exceso, los dos con error a lo sumo $10^{-n}$ (menor que $10^{-n}$ el de defecto). El **redondeo** (*rounding*) $r_n$, el más cercano de los dos (el de arriba si $x$ está justo en el medio), tiene un **error de redondeo** (*rounding error*) $|x - r_n| \le \tfrac12 \times 10^{-n}$.

**Demostración · [Proposición 9.11](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-truncar).** Del [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia), $0 \le x - t_n < 10^{-n}$ y $0 < (t_n + 10^{-n}) - x \le 10^{-n}$. Las dos distancias suman $10^{-n}$, así que la menor es como mucho la mitad. $\blacksquare$

∎

*Diagrama: **Por defecto, por exceso y redondeo.** Un tramo de recta de 3,14 a 3,15, con su punto medio 3,145 marcado. El punto $\pi = 3{,}14159\dots$ está en la mitad izquierda. Debajo, tres llaves: de 3,14 a $\pi$, el error del truncamiento por defecto; de $\pi$ a 3,15, el error por exceso; las dos suman $0{,}01$. Como $\pi$ está antes de 3,145, el redondeo es 3,14, con error menor que $0{,}005$. Más abajo, en otra escala, $22/7 = 3{,}142857\dots$ aparece a la derecha de $\pi$: es una aproximación por exceso con error de unos $0{,}0013$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-5))

Con los truncamientos, el patrón del capítulo ya se puede demostrar en su forma más simple: todo real tiene racionales tan cerca como se quiera, por debajo y por encima.

**Teorema 9.12** (aproximar con el error que se quiera). Para todo real $x$ y todo $\varepsilon > 0$ hay racionales $a$ y $b$, con desarrollo decimal finito, tales que $a \le x \le b$ y $b - a < \varepsilon$. En particular, $|x - a| < \varepsilon$ y $|x - b| < \varepsilon$.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-aproximacion).** Si $x \ge 0$, toma $n$ con $10^{-n} < \varepsilon$ (Arquímedes, como antes), $a = t_n$ y $b = t_n + 10^{-n}$, y usa la [Proposición 9.11](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-truncar). Si $x < 0$, aplica lo anterior a $-x$ y cambia los signos. $\blacksquare$

∎

Es la densidad de los racionales del capítulo 7, ahora con receta: cada cifra nueva divide el error entre diez.

¿Qué pasa con el error cuando se opera con aproximaciones?

**Proposición 9.13** (cómo se propagan los errores). Si $|x - a| \le \alpha$ y $|y - b| \le \beta$, entonces

$$
\begin{aligned}
|(x + y) - (a + b)| &\le \alpha + \beta, \\
|xy - ab| &\le |a|\,\beta + |b|\,\alpha + \alpha\beta.
\end{aligned}
$$

En términos relativos, si $a, b \ne 0$, $\delta_1 = \alpha/|a|$ y $\delta_2 = \beta/|b|$, el error del producto relativo a $|ab|$ es como mucho $\delta_1 + \delta_2 + \delta_1\delta_2$.

**Demostración · [Proposición 9.13](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-propagacion).** La primera es la desigualdad triangular. Para la segunda, $xy - ab = a(y - b) + b(x - a) + (x - a)(y - b)$, que se comprueba desarrollando, y se acota cada término con la desigualdad triangular. Dividiendo entre $|ab|$ sale la versión relativa. $\blacksquare$

∎

Las dos líneas dicen cosas muy distintas. En la suma se suman los errores **absolutos**; en el producto, casi exactamente los **relativos**, porque $\delta_1\delta_2$ es diminuto. De ahí sale la regla práctica de las cifras significativas: un producto o un cociente se escribe con tantas cifras como el factor que tenga menos, porque el error relativo del resultado es, más o menos, el del peor factor. La regla es una guía; la cota es la verdad.

La resta esconde una trampa, la **cancelación** (*cancellation*). Si $x = 1{,}2345$ y $y = 1{,}2344$, cada uno con cinco cifras correctas (error hasta $0{,}00005$), la diferencia $x - y = 0{,}0001$ tiene error hasta $0{,}0001$: un error relativo del 100 %. Restar dos números casi iguales borra las cifras que comparten y deja al descubierto las que no se conocían bien.

> **Laboratorio interactivo: Cifras que sobreviven: mide un rectángulo con instrumentos de distinta precisión y mira cuántas cifras quedan al multiplicar y dividir**
>
> Elige con qué instrumento mides cada lado: una regla en centímetros, una en milímetros, un calibre o un micrómetro. Cada uno da una lectura con su error máximo, la mitad de su división más fina. El laboratorio calcula el área y la razón entre los lados como lo haría una calculadora, con muchas cifras, y debajo pinta el intervalo donde puede estar el valor verdadero. Las cifras en verde son las que todo el intervalo comparte al redondear; las grises son ruido. Compara cuántas sobreviven con la regla de «tantas cifras como el factor que tenga menos», y pulsa «Ver los valores verdaderos» al final.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-lab-4

## Otras bases: binaria y hexadecimal

Todo lo que hicimos con el 10 funciona con cualquier entero $b \ge 2$, la **base** (*base* o *radix*). Una computadora usa la base 2, la **binaria** (*binary*), porque sus circuitos distinguen dos estados, y quien lee su memoria usa la base 16, la **hexadecimal** (*hexadecimal*), que agrupa los bits de cuatro en cuatro. En hexadecimal las cifras de 10 a 15 se escriben con letras: A, B, C, D, E, F.

Para los enteros, la herramienta es la división con resto, que en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html) se demuestra: todo $n$ se escribe de una sola manera como $n = qb + r$ con $0 \le r < b$.

**Teorema 9.14** (escritura en base b). Sea $b \ge 2$. Todo $n \in \mathbb{N}_{\ge1}$ se escribe de una sola manera como

$$
n = c_L b^L + c_{L-1} b^{L-1} + \cdots + c_1 b + c_0, \qquad c_k \in \{0, \dots, b - 1\},\ c_L \ne 0.
$$

Se escribe $n = (c_L \dots c_1 c_0)_b$.

La idea de la demostración: la última cifra es el resto de dividir entre $b$; el cociente es más chico que $n$ y ya tiene su escritura, por inducción fuerte.

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-base).** Inducción fuerte sobre $n$ (del [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html)). Divide: $n = qb + c_0$ con $0 \le c_0 < b$. Si $q = 0$, entonces $n = c_0$ es una escritura con $L = 0$. Si $q \ge 1$, como $q \le n/b < n$, por hipótesis inductiva $q = (c_L \dots c_1)_b$ con $c_L \ne 0$, y $n = qb + c_0 = (c_L \dots c_1 c_0)_b$. Unicidad: en cualquier escritura de $n$, $n = b\,(c_L b^{L-1} + \cdots + c_1) + c_0$ con $0 \le c_0 < b$, así que $c_0$ es el resto de dividir $n$ entre $b$, que es único, y lo que multiplica a $b$ es el cociente $q$, que por hipótesis inductiva tiene una sola escritura. $\blacksquare$

∎

La demostración es un algoritmo: dividir entre $b$ una y otra vez y leer los restos de abajo hacia arriba. Para $13$ en base 2: $13 = 2 \cdot 6 + 1$, $6 = 2 \cdot 3 + 0$, $3 = 2 \cdot 1 + 1$, $1 = 2 \cdot 0 + 1$; leídos al revés, $13 = (1101)_2$. Y como $16 = 2^4$, cada grupo de cuatro bits es una cifra hexadecimal: $(1101\,0110)_2 = (\mathrm{D}6)_{16} = 13 \cdot 16 + 6 = 214$.

Para la parte fraccionaria se repite la primera sección cambiando 10 por $b$: las cifras son $d_k = \lfloor b^k x\rfloor - b\lfloor b^{k-1}x\rfloor$, el desarrollo existe, y es único salvo por las colas de cifras $b - 1$. En base 2, por ejemplo, $0{,}0111\dots_2 = 0{,}1_2 = 1/2$. En la práctica las cifras se obtienen **multiplicando**: se multiplica la parte fraccionaria por $b$, la parte entera del resultado es la cifra siguiente, y se sigue con lo que queda.

*Diagrama: **Dos algoritmos para pasar a base 2.** A la izquierda, la parte entera: $13$ se divide entre 2 cuatro veces (cocientes 6, 3, 1, 0; restos 1, 0, 1, 1) y los restos se leen de abajo hacia arriba: $(1101)_2$, que en hexadecimal es la cifra D. A la derecha, la parte fraccionaria $0{,}1$: se multiplica por 2 y se anota la parte entera: $0{,}2 \to 0$; $0{,}4 \to 0$; $0{,}8 \to 0$; $1{,}6 \to 1$; $1{,}2 \to 1$; y lo que queda, $0{,}2$, ya había aparecido. Una flecha vuelve al paso de $0{,}2$: el ciclo $0011$ se repite para siempre, y $0{,}1 = 0{,}0\overline{0011}_2$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-6))

El ejemplo de la figura es el más famoso de la computación: **un décimo no tiene desarrollo finito en base 2**. No es un defecto de la base 2; en base 10 le pasa lo mismo a $1/3$. La regla es esta.

**Proposición 9.15** (cuándo un desarrollo es finito). Sea $p/q$ una fracción irreducible con $q \ge 1$, y sea $b \ge 2$. El desarrollo de $p/q$ en base $b$ es finito si y solo si todo primo que divide a $q$ divide a $b$.

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-finito-base).** El desarrollo es finito si y solo si $p/q = N/b^k$ para algunos $N \in \mathbb{Z}$ y $k \in \mathbb{N}$, es decir, si y solo si $q$ divide a $p\,b^k$ para algún $k$. Como $p$ y $q$ no tienen factores comunes, eso equivale a que $q$ divida a $b^k$. Por el teorema fundamental de la aritmética (en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html)), $q \mid b^k$ para algún $k$ si y solo si cada primo de $q$ es primo de $b$: si un primo $r$ de $q$ no divide a $b$, tampoco divide a $b^k$; y si todos los primos de $q$ dividen a $b$, basta tomar $k$ igual al mayor exponente de la factorización de $q$. $\blacksquare$

∎

Así, $3/8 = 0{,}011_2$ es finito en base 2, porque $8 = 2^3$, y $1/10$ no lo es, porque $10 = 2 \cdot 5$ y el 5 no divide a 2. En base 10 son finitos los denominadores con solo doses y cincos ($1/8 = 0{,}125$), y en base 3, $1/3 = 0{,}1_3$.

> **Laboratorio interactivo: Cambio de base: escribe un número y mira las divisiones sucesivas que lo pasan a binario y a hexadecimal; mira 0,1 volverse periódico en base 2**
>
> Escribe un número con coma decimal (por ejemplo 13,1 o 0,625) o usa los botones (uno pasa 0,5 a base 3), y elige la base de llegada: además de la 2 y la 16, ofrece las bases 3, 5 y 8. La tabla de la izquierda muestra las divisiones de la parte entera; la de la derecha, las multiplicaciones de la parte fraccionaria, con el resto exacto como fracción. Cuando un resto se repite, el laboratorio marca el ciclo y escribe el periodo. Abajo, la recta de 0 a 1 se parte en $b$ tramos por cada cifra y muestra en qué tramo cae tu número. La lectura explica, con los primos del denominador, por qué el desarrollo termina o no.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-lab-5

Esa diferencia costó vidas: en 1991 una batería de misiles Patriot guardaba $0{,}1$ cortado a 24 bits, y tras 100 horas encendida su reloj llevaba un retraso de unos $0{,}34$ s.

## Fracciones continuas y las mejores aproximaciones racionales

Los decimales aproximan bien, pero no aprovechan el denominador. Con denominador 100, lo mejor que da $\pi$ es $314/100$, con error de unos $0{,}0016$; $22/7$ tiene error de unos $0{,}0013$ con un denominador catorce veces más chico. Zu Chongzhi, en el siglo V, dio $355/113$, que acierta seis cifras decimales de $\pi$. ¿Cómo se encuentran estas fracciones, y hay mejores?

> **Imagínalo así.** Piensa en embaldosar un piso rectangular de $43 \times 30$ con baldosas cuadradas, siempre la más grande que quepa. Primero entra un cuadrado de $30 \times 30$ y sobra una franja de $13 \times 30$. En ella caben dos cuadrados de $13 \times 13$ y sobra una de $13 \times 4$. Ahí caben tres de $4 \times 4$ y sobra una de $4 \times 1$, que se llena con cuatro de $1 \times 1$. La lista 1, 2, 3, 4 describe la forma del rectángulo mejor que cualquier decimal.

*Diagrama: **Embaldosar un rectángulo de 43 × 30.** A la izquierda, el rectángulo cortado en cuadrados, uno por color de paso: un cuadrado de 30, dos de 13, tres de 4 y cuatro de 1. A la derecha, las divisiones que hacen lo mismo con números: $43 = 1 \cdot 30 + 13$, $30 = 2 \cdot 13 + 4$, $13 = 3 \cdot 4 + 1$, $4 = 4 \cdot 1$. Los cocientes 1, 2, 3, 4 son los términos de la fracción continua $43/30 = [1; 2, 3, 4]$, escrita debajo como fracciones dentro de fracciones.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-7))

Esas divisiones son el algoritmo de Euclides, que se estudia en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html). Escritas como fracciones dicen

$$
\frac{43}{30} = 1 + \cfrac{1}{2 + \cfrac{1}{3 + \cfrac{1}{4}}}.
$$

Lo nuevo es que el procedimiento no necesita que el número sea una fracción: solo usa la parte entera y el recíproco.

**Definición 9.16** (fracción continua de un real). Sea $x$ un real. Pon $x_0 = x$ y, mientras $x_k$ no sea entero,

$$
a_k = \lfloor x_k \rfloor, \qquad x_{k+1} = \frac{1}{x_k - a_k}.
$$

Si algún $x_N$ es entero, el proceso termina con $a_N = x_N$. Los enteros $a_0, a_1, a_2, \dots$ son los **términos** o **cocientes parciales** (*partial quotients*) de la **fracción continua** (*continued fraction*) de $x$, y se escribe $x = [a_0; a_1, a_2, \dots]$. El racional $[a_0; a_1, \dots, a_n]$, que se obtiene cortando en el término $n$, es el **convergente** (*convergent*) $n$ de $x$.

Como $0 < x_k - a_k < 1$, cada $x_{k+1}$ es mayor que 1, así que todos los términos desde $a_1$ son enteros positivos; $a_0$ puede ser cualquier entero. Ejemplo: para $x = \sqrt2$, $a_0 = 1$ y $x_1 = 1/(\sqrt2 - 1) = \sqrt2 + 1$, cuya parte entera es 2; entonces $x_2 = 1/(\sqrt2 + 1 - 2) = 1/(\sqrt2 - 1) = \sqrt2 + 1$ otra vez, y el proceso se repite: $\sqrt2 = [1; 2, 2, 2, \dots]$. Como $\varphi = (1 + \sqrt5)/2$ cumple $\varphi = 1 + 1/\varphi$, $\varphi = [1; 1, 1, \dots]$. Para $\pi$ no hay patrón conocido: $\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, \dots]$. Contraejemplo: la fracción continua de $43/30$ termina, y no es casualidad.

**Proposición 9.17** (fracciones continuas finitas). La fracción continua de $x$ termina si y solo si $x$ es racional.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-fc-racional).** Si termina, $x = [a_0; \dots, a_N]$ se obtiene de enteros con sumas y recíprocos, y es racional. Si $x = u/v$ con $v \ge 1$, cada $x_k$ es una fracción $u_k/v_k$ con $u_0 = u$, $v_0 = v$, y el paso es $x_{k+1} = v_k/(u_k - a_k v_k)$: el nuevo denominador es el resto de dividir $u_k$ entre $v_k$, que es menor que $v_k$. Los denominadores son naturales que bajan estrictamente mientras $x_k$ no sea entero, así que el proceso termina. Es exactamente el algoritmo de Euclides con $u$ y $v$. $\blacksquare$

∎

Una recurrencia da los convergentes uno tras otro, de izquierda a derecha.

**Teorema 9.18** (la recurrencia de los convergentes). Dados enteros $a_0$ y $a_1, a_2, \dots \ge 1$, define $p_{-2} = 0$, $p_{-1} = 1$, $q_{-2} = 1$, $q_{-1} = 0$ y, para $n \ge 0$,

$$
p_n = a_n\,p_{n-1} + p_{n-2}, \qquad q_n = a_n\,q_{n-1} + q_{n-2}.
$$

Entonces, para todo $n \ge 0$ y todo real $t > 0$,

$$
[a_0; a_1, \dots, a_{n-1}, t] = \frac{t\,p_{n-1} + p_{n-2}}{t\,q_{n-1} + q_{n-2}},
$$

y en particular el convergente $n$ es $[a_0; \dots, a_n] = p_n/q_n$.

**Demostración · [Teorema 9.18](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-recurrencia).** Inducción sobre $n$. Para $n = 0$, el lado izquierdo es $[t] = t$ y el derecho es $(t \cdot 1 + 0)/(t \cdot 0 + 1) = t$. Si vale para $n$, entonces

$$
[a_0; \dots, a_{n-1}, a_n, t] = [a_0; \dots, a_{n-1}, a_n + \tfrac1t] = \frac{(a_n + \frac1t)\,p_{n-1} + p_{n-2}}{(a_n + \frac1t)\,q_{n-1} + q_{n-2}} = \frac{t\,p_n + p_{n-1}}{t\,q_n + q_{n-1}},
$$

usando la hipótesis con $a_n + 1/t > 0$ en lugar de $t$, y después multiplicando arriba y abajo por $t$. Con $t = a_n$ sale $p_n/q_n$ (para $n = 0$ la fórmula vale con cualquier $t$, aunque $a_0 \le 0$). $\blacksquare$

∎

Para $\pi$, con los términos 3, 7, 15, 1, 292 la recurrencia da $3/1$, $22/7$, $333/106$, $355/113$ y $103\,993/33\,102$. Para $\sqrt2$, $1/1$, $3/2$, $7/5$, $17/12$, $41/29$. Las fracciones famosas eran convergentes.

**Lema 9.19** (el determinante de dos convergentes). Para todo $n \ge -1$, $p_n\,q_{n-1} - p_{n-1}\,q_n = (-1)^{n-1}$. En consecuencia, cada convergente $p_n/q_n$ es una fracción irreducible.

**Demostración · [Lema 9.19](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-determinante).** Para $n = -1$: $p_{-1}q_{-2} - p_{-2}q_{-1} = 1$. Si vale para $n - 1$, al sustituir la recurrencia se cancelan los términos con $a_n$:

$$
p_nq_{n-1} - p_{n-1}q_n = p_{n-2}q_{n-1} - p_{n-1}q_{n-2} = -(-1)^{n-2} = (-1)^{n-1}.
$$

Un divisor común de $p_n$ y $q_n$ divide a $(-1)^{n-1}$, así que es $\pm1$. $\blacksquare$

∎

Con estas dos herramientas sale el teorema central: el error de cada convergente es más chico que uno sobre el cuadrado de su denominador.

**Teorema 9.20** (el error de un convergente). Sea $x$ irracional, con convergentes $p_n/q_n$. Para todo $n \ge 0$,

$$
x - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n\,(x_{n+1}\,q_n + q_{n-1})},
$$

así que los convergentes pares aproximan a $x$ por defecto, los impares por exceso, y

$$
\frac{1}{q_n\,(q_n + q_{n+1})} < \left|x - \frac{p_n}{q_n}\right| < \frac{1}{q_n\,q_{n+1}} \le \frac{1}{q_n^2}.
$$

La idea de la demostración: $x$ es una fracción continua «cortada» en $x_{n+1}$, así que la recurrencia lo escribe con $p_n, q_n, p_{n-1}, q_{n-1}$, y el lema del determinante simplifica la resta.

**Demostración · [Teorema 9.20](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-error-fc).** Por la construcción, $x = [a_0; \dots, a_n, x_{n+1}]$, y por el [Teorema 9.18](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-recurrencia) con $t = x_{n+1}$, $x = (x_{n+1}p_n + p_{n-1})/(x_{n+1}q_n + q_{n-1})$. Restando $p_n/q_n$ con denominador común, el numerador es $q_np_{n-1} - p_nq_{n-1} = -(-1)^{n-1} = (-1)^n$ por el [Lema 9.19](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-determinante). Eso da la fórmula y el signo. Como $x$ es irracional, $x_{n+1}$ no es entero y $a_{n+1} < x_{n+1} < a_{n+1} + 1$; multiplicando por $q_n$ y sumando $q_{n-1}$, $q_{n+1} < x_{n+1}q_n + q_{n-1} < q_{n+1} + q_n$. Eso da las dos cotas. Por último, $q_{n+1} = a_{n+1}q_n + q_{n-1} \ge q_n$, porque $a_{n+1} \ge 1$. $\blacksquare$

∎

La fórmula explica por qué $355/113$ es tan bueno. El término siguiente de $\pi$ es 292, enorme, así que $q_4 = 292 \cdot 113 + 106 = 33\,102$ y el error es menor que $1/(113 \cdot 33\,102) \approx 2{,}67 \times 10^{-7}$. Un término grande en la fracción continua anuncia un convergente excepcional justo antes.

**Corolario 9.21** (aproximación de Dirichlet). Si $x$ es irracional, hay infinitas fracciones $p/q$ con $\left|x - p/q\right| < 1/q^2$, y los convergentes tienden a $x$.

**Demostración · [Corolario 9.21](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-dirichlet).** Los convergentes son distintos entre sí (alternan de lado y se acercan) y todos cumplen la cota del [Teorema 9.20](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-error-fc). Para $n \ge 1$, $q_{n+1} = a_{n+1}q_n + q_{n-1} > q_n$, así que los $q_n$ son enteros estrictamente crecientes, $q_n \to \infty$ y $1/q_n^2 \to 0$. $\blacksquare$

∎

*Diagrama: **Los convergentes de $\sqrt2$ saltan de un lado al otro.** Tres rectas, cada una una ampliación de la anterior alrededor de $\sqrt2 = 1{,}41421\dots$, marcado con una línea vertical. En la primera, de 1 a 1,5, están $1/1$ a la izquierda y $3/2$ a la derecha. En la segunda, de 1,39 a 1,43, están $7/5 = 1{,}4$ a la izquierda y $17/12 = 1{,}41\overline{6}$ a la derecha. En la tercera, de 1,4135 a 1,4145, $41/29 = 1{,}41379\dots$ a la izquierda. A la derecha, una tabla con el error de cada convergente y la cota $1/q^2$, siempre mayor.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-8))

Aproximar bien no es solo tener error pequeño: es tenerlo pequeño para el denominador que se paga. Los convergentes son óptimos en ese sentido.

**Teorema 9.22** (los convergentes son las mejores aproximaciones). Sea $x$ irracional y $n \ge 1$. Si $r, s$ son enteros con $0 < s \le q_n$, entonces $\left|x - r/s\right| \ge \left|x - p_n/q_n\right|$: ninguna fracción con denominador menor o igual que $q_n$ está más cerca de $x$ que el convergente $p_n/q_n$.

La idea de la demostración: el par $(r, s)$ se escribe como combinación entera de $(p_n, q_n)$ y $(p_{n+1}, q_{n+1})$, y como los dos convergentes están en lados opuestos de $x$, los errores se suman en lugar de cancelarse.

**Demostración · [Teorema 9.22](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-mejor).** Primero probamos algo más fuerte: si $0 < s < q_{n+1}$, entonces $|sx - r| \ge |q_nx - p_n|$. Por el [Lema 9.19](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-determinante), el sistema $r = u\,p_n + v\,p_{n+1}$, $s = u\,q_n + v\,q_{n+1}$ tiene solución entera $(u, v)$. Como $0 < s < q_{n+1}$, $u \ne 0$, y si $v \ne 0$, $u$ y $v$ tienen signos opuestos; por el [Teorema 9.20](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-error-fc), $q_nx - p_n$ y $q_{n+1}x - p_{n+1}$ también. Entonces los dos sumandos de

$$
sx - r = u\,(q_nx - p_n) + v\,(q_{n+1}x - p_{n+1})
$$

tienen el mismo signo, y $|sx - r| \ge |u|\,|q_nx - p_n| \ge |q_nx - p_n|$ (si $v = 0$ es inmediato).

Ahora, si $0 < s \le q_n$, como $q_n < q_{n+1}$ para $n \ge 1$, lo anterior da

$$
\left|x - \frac rs\right| = \frac{|sx - r|}{s} \ge \frac{|q_nx - p_n|}{s} \ge \frac{|q_nx - p_n|}{q_n} = \left|x - \frac{p_n}{q_n}\right|. \qquad \blacksquare
$$

∎

Así, ninguna fracción con denominador hasta 113 se acerca a $\pi$ más que $355/113$, y ninguna con denominador hasta 7 se acerca más que $22/7$. El caso extremo es el número de oro: todos sus términos son 1, y sus convergentes, cocientes de números de Fibonacci, son los que más despacio se acercan.

> **Laboratorio interactivo: Fracciones continuas de π, √2 y del número de oro: mira cada convergente y su error**
>
> Elige un número (o escribe una fracción $p/q$) y mueve el deslizador para recorrer sus convergentes. La recta de arriba es una lupa que se amplía sola alrededor del número: muestra el convergente actual y el anterior, cada uno de su lado. La gráfica de abajo pone, en escala logarítmica, el error de cada convergente (puntos) y la cota $1/q^2$ (cuadrados huecos): el punto siempre queda debajo de su cuadrado. Reto: encuentra el primer convergente de $\pi$ con error menor que $10^{-6}$ y mira qué término grande viene después.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-lab-1

### Práctica (en la terminal): Los convergentes de π con SymPy y su error con decimal

Vas a pedirle a **SymPy** los términos de la fracción continua de $\pi$ y sus convergentes, y a medir cada error con el módulo `decimal` de Python, que calcula con las cifras que le pidas. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `convergentes.py` dentro de `numeros`. `continued_fraction_iterator` entrega los términos uno a uno y `continued_fraction_convergents` los convierte en convergentes con la recurrencia del [Teorema 9.18](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-recurrencia).

```
"""Convergentes de pi con SymPy y su error, calculado con decimal.

Uso: python convergentes.py
"""
from decimal import Decimal, getcontext
from itertools import islice
from sympy import pi, N, continued_fraction_iterator, continued_fraction_convergents

getcontext().prec = 50                      # 50 cifras significativas
PI = Decimal(str(N(pi, 60)))                # pi con 60 cifras, pasado a Decimal

# 1. Los primeros términos de la fracción continua de pi
terminos = list(islice(continued_fraction_iterator(pi), 8))
print("pi = [3; 7, 15, ...]:", terminos)

# 2. Cada convergente p/q, su error y la cota 1/q^2
print(f"{'convergente':>15} {'error |pi - p/q|':>24} {'1/q^2':>12}  error < 1/q^2")
for c in islice(continued_fraction_convergents(terminos), 8):
    p, q = c.p, c.q
    error = abs(PI - Decimal(p) / Decimal(q))
    cota = Decimal(1) / Decimal(q * q)
    print(f"{str(c):>15} {error:24.3E} {cota:12.3E}  {error < cota}")

# 3. Convergentes frente a decimales: el error medido en unidades de 1/q^2
for p, q in [(22, 7), (314, 100), (355, 113), (3141593, 1000000)]:
    error = abs(PI - Decimal(p) / Decimal(q))
    print(f"{p:>7}/{q:<7}  error {error:.3E}   q^2 * error = {q * q * error:.4f}")
```

2. Córrelo:

```
# Windows
python convergentes.py

# macOS y Linux
python3 convergentes.py
```

En esta máquina, la salida fue:

```
pi = [3; 7, 15, ...]: [3, 7, 15, 1, 292, 1, 1, 1]
    convergente         error |pi - p/q|        1/q^2  error < 1/q^2
              3                 1.416E-1     1.000E+0  True
           22/7                 1.264E-3     2.041E-2  True
        333/106                 8.322E-5     8.900E-5  True
        355/113                 2.668E-7     7.831E-5  True
   103993/33102                5.779E-10    9.126E-10  True
   104348/33215                3.316E-10    9.064E-10  True
   208341/66317                1.224E-10    2.274E-10  True
   312689/99532                2.914E-11    1.009E-10  True
     22/7        error 1.264E-3   q^2 * error = 0.0620
    314/100      error 1.593E-3   q^2 * error = 15.9265
    355/113      error 2.668E-7   q^2 * error = 0.0034
3141593/1000000  error 3.464E-7   q^2 * error = 346410.2068
```

**Qué observar:** la última columna dice `True` en las ocho filas: el error de cada convergente es menor que $1/q^2$, como afirma el [Teorema 9.20](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-error-fc). El error de $333/106$ queda muy cerca de su cota, porque el término siguiente es 1, mientras que el de $355/113$ queda casi 300 veces por debajo, porque el siguiente es 292. En la última tabla, los convergentes tienen $q^2 \cdot \text{error}$ menor que 1 y los decimales no: con el mismo denominador se podría aproximar mucho mejor.

## Los números de la computadora: punto flotante (su análisis está en Análisis numérico)

Una calculadora de bolsillo que muestra diez cifras dice que $1 \div 3 \times 3 = 0{,}9999999999$. Lo que ocurre es que la calculadora no trabaja con los reales, sino con un conjunto **finito** de números, y cada resultado se redondea al más cercano de ese conjunto. En la recta de una computadora no solo faltan los irracionales: faltan casi todos los racionales, incluido $0{,}1$.

La idea para elegir ese conjunto finito es la notación científica en base 2: guardar una mantisa con un número fijo de bits y un exponente. Así se cubren a la vez números diminutos y enormes con el mismo error relativo.

**Definición 9.23** (sistema de punto flotante). Sean $p \ge 1$ (la **precisión**, *precision*) y enteros $e_{\min} \le e_{\max}$. El **sistema de punto flotante** (*floating-point system*) binario $F$ está formado por el 0 y los números

$$
\pm\,(1{,}f_1f_2\dots f_{p-1})_2 \times 2^{e}, \qquad f_i \in \{0, 1\},\quad e_{\min} \le e \le e_{\max}.
$$

Sus elementos se llaman **números de punto flotante** (*floating-point numbers*), o simplemente flotantes.

La mantisa empieza siempre en 1, que por eso no hace falta guardar: es el **bit implícito** (*hidden bit*). Ejemplo: con $p = 3$, los flotantes entre 1 y 2 son $1{,}00_2 = 1$, $1{,}01_2 = 1{,}25$, $1{,}10_2 = 1{,}5$ y $1{,}11_2 = 1{,}75$. Contraejemplo: $1{,}1$ no es un flotante para ningún $p$, porque su desarrollo binario no termina, por la [Proposición 9.15](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-finito-base). Los sistemas reales agregan subnormales, infinito y NaN («no es un número»), pero la forma del conjunto es esta.

**Proposición 9.24** (la recta de los flotantes). En cada tramo $[2^e, 2^{e+1})$ con $e_{\min} \le e \le e_{\max}$ hay exactamente $2^{p-1}$ flotantes, igualmente espaciados, a distancia $2^{e-p+1}$ uno del otro. La separación se duplica en cada potencia de 2, pero relativa al tamaño del número es siempre la misma.

**Demostración · [Proposición 9.24](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-espaciado).** Los flotantes del tramo son $(1{,}f_1\dots f_{p-1})_2 \times 2^e = 2^e + k \cdot 2^{e-p+1}$, donde $k = (f_1\dots f_{p-1})_2$ recorre los enteros de 0 a $2^{p-1} - 1$. Son $2^{p-1}$ y están a distancia $2^{e-p+1}$. Dividida entre $2^e$, la separación es $2^{1-p}$, que no depende de $e$. $\blacksquare$

∎

> **Laboratorio interactivo: La recta en punto flotante: mira qué números representa una computadora con pocos bits y cómo se espacian**
>
> Elige la precisión $p$ y el rango de exponentes con los deslizadores, y mira las marcas de todos los flotantes positivos sobre la recta. Cambia a escala logarítmica para ver que cada tramo entre potencias de 2 tiene la misma cantidad de flotantes. Después mueve el número $x$: el laboratorio lo redondea al flotante más cercano y compara el error relativo con la cota $2^{-p}$. Acerca $x$ al cero y mira qué pasa por debajo del flotante positivo más chico.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-lab-2

Que la separación relativa sea constante da la garantía que vuelve útil todo el sistema.

**Proposición 9.25** (el error de redondear a un flotante). Sea $x$ un real con $2^{e_{\min}} \le |x| \le \max F$, y sea $\operatorname{fl}(x)$ el flotante más cercano a $x$. Entonces

$$
\operatorname{fl}(x) = x\,(1 + \delta) \quad\text{con}\quad |\delta| \le u = 2^{-p}.
$$

El número $u$ se llama **unidad de redondeo** (*unit roundoff*).

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-unidad).** Supón $x > 0$ y sea $e$ con $2^e \le x < 2^{e+1}$. Los flotantes del tramo, junto con $2^{e+1}$ si $x$ está en el último trecho, están a distancia $2^{e-p+1}$; como $x \le \max F$, siempre hay un flotante a cada lado. El más cercano está a distancia como mucho la mitad, $2^{e-p}$. Entonces $|\operatorname{fl}(x) - x| \le 2^{e-p} \le 2^{-p}\,x$, y $\delta = (\operatorname{fl}(x) - x)/x$ cumple $|\delta| \le 2^{-p}$. $\blacksquare$

∎

Es la [Proposición 9.9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-relativo) en base 2: $p$ bits correctos garantizan error relativo $2^{-p}$. La norma que usan casi todos los procesadores es **IEEE 754** (*IEEE Standard for Floating-Point Arithmetic*), de 1985 y revisada en 2008 y 2019. Su formato de **doble precisión** (*double precision*), el `float` de Python y el `double` de C, usa 64 bits: 1 de signo, 11 de exponente y 52 de mantisa, más el bit implícito, así que $p = 53$ y los exponentes van de $-1022$ a $1023$. Su unidad de redondeo es $2^{-53} \approx 1{,}11 \times 10^{-16}$: entre 15 y 17 cifras decimales significativas. La distancia de 1 al flotante siguiente, $2^{-52} \approx 2{,}22 \times 10^{-16}$, se llama **épsilon de máquina** (*machine epsilon*).

*Diagrama: **Cómo guarda una computadora el número 0,1.** Arriba, los 64 bits de un flotante de doble precisión en tres cajas: 1 bit de signo (0, positivo), 11 bits de exponente (01111111011, que codifica $2^{-4}$) y 52 bits de mantisa (1001 1001 … 1001 1010, el ciclo 1001 cortado y redondeado hacia arriba al final). Debajo, el valor que representan: $(1{,}1001\,1001\dots1010)_2 \times 2^{-4}$, que no es $0{,}1$ sino $0{,}1000000000000000055511\dots$ Abajo, la recta de un sistema de juguete con $p = 3$ entre $1/4$ y $8$: cuatro marcas por tramo entre potencias de 2, y la distancia entre marcas se duplica de un tramo al siguiente.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#09-diagrama-9))

Ahora se entiende el ejemplo que sorprende a quien programa. Ni $0{,}1$ ni $0{,}2$ son flotantes, así que se guardan redondeados; su suma se redondea otra vez, y el resultado no es el flotante más cercano a $0{,}3$. Cada paso cumple la [Proposición 9.25](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-unidad), pero los errores no se cancelan. Por la misma razón, la suma de flotantes no es asociativa, y se comparan resultados con una tolerancia (`math.isclose`), no con `==`. Cómo se acumulan estos errores a lo largo de un cálculo largo, y cómo diseñar algoritmos que no los amplifiquen, es el tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): 0.1 + 0.2 en Python: lo que de verdad guarda la computadora

Vas a ver el flotante exacto que Python guarda en lugar de $0{,}1$, la separación entre flotantes y lo que cambia al usar los módulos `decimal` y `fractions`. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno, como en la práctica anterior.

1. Guarda este programa como `flotantes.py` dentro de `numeros`. `Decimal(0.1)` y `Fraction(0.1)` convierten el flotante sin redondear nada, así que muestran su valor exacto; `math.ulp(x)` da la distancia de `x` al flotante siguiente.

```
"""Lo que de verdad guarda una computadora cuando escribes 0.1.

Uso: python flotantes.py
"""
import math
import sys
from decimal import Decimal
from fractions import Fraction

# 1. La comparación famosa
print("0.1 + 0.2 == 0.3 ->", 0.1 + 0.2 == 0.3)
print("0.1 + 0.2       ->", repr(0.1 + 0.2))

# 2. El número exacto que la máquina guarda en lugar de 0,1
print("Decimal(0.1)    ->", Decimal(0.1))
print("Fraction(0.1)   ->", Fraction(0.1))
print("0.1 en hexadecimal ->", (0.1).hex())

# 3. La separación entre flotantes: crece con el número
print("epsilon de maquina ->", sys.float_info.epsilon, "=", Fraction(sys.float_info.epsilon))
for x in [1.0, 1000.0, 1e16]:
    print(f"distancia de {x:g} al siguiente flotante -> {math.ulp(x)}")
print("1e16 + 1 == 1e16 ->", 1e16 + 1 == 1e16)

# 4. La suma de flotantes no es asociativa
print("(0.1 + 0.2) + 0.3 ->", (0.1 + 0.2) + 0.3)
print("0.1 + (0.2 + 0.3) ->", 0.1 + (0.2 + 0.3))

# 5. Con decimal y con fracciones, la cuenta es exacta
print("Decimal('0.1') + Decimal('0.2') == Decimal('0.3') ->", Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))
print("Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10) ->", Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10))
```

2. Córrelo:

```
# Windows
python flotantes.py

# macOS y Linux
python3 flotantes.py
```

En esta máquina, la salida fue:

```
0.1 + 0.2 == 0.3 -> False
0.1 + 0.2       -> 0.30000000000000004
Decimal(0.1)    -> 0.1000000000000000055511151231257827021181583404541015625
Fraction(0.1)   -> 3602879701896397/36028797018963968
0.1 en hexadecimal -> 0x1.999999999999ap-4
epsilon de maquina -> 2.220446049250313e-16 = 1/4503599627370496
distancia de 1 al siguiente flotante -> 2.220446049250313e-16
distancia de 1000 al siguiente flotante -> 1.1368683772161603e-13
distancia de 1e+16 al siguiente flotante -> 2.0
1e16 + 1 == 1e16 -> True
(0.1 + 0.2) + 0.3 -> 0.6000000000000001
0.1 + (0.2 + 0.3) -> 0.6
Decimal('0.1') + Decimal('0.2') == Decimal('0.3') -> True
Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10) -> True
```

**Qué observar:** el denominador de `Fraction(0.1)` es $36\,028\,797\,018\,963\,968 = 2^{55}$: el flotante es una fracción con denominador potencia de 2, la más cercana a $1/10$ que cabe en 53 bits. En hexadecimal se ven las cifras 9 del periodo de $0{,}1$, cortadas y redondeadas en una `a` al final, como en la figura. El épsilon es $1/2^{52}$, y la separación crece con el número hasta valer 2 cerca de $10^{16}$, por eso sumar 1 no cambia nada: es la [Proposición 9.24](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-espaciado). Con `Decimal` construido desde el texto `"0.1"` y con `Fraction`, la igualdad sí se cumple, porque esos números no pasan por la base 2.

> **En la práctica.** **Dónde vive cada idea de este capítulo.** Los enteros de Python tienen **precisión arbitraria** (*arbitrary precision*): `2**1000` se calcula exacto, con tantas cifras como haga falta. El módulo `fractions` guarda racionales exactos y `decimal` hace aritmética en base 10 con la precisión que se le pida, por eso se usa para dinero, igual que el tipo `DECIMAL` de las bases de datos SQL; la propia norma IEEE 754 incluye formatos decimales desde 2008. La **aritmética de intervalos** (*interval arithmetic*) guarda cada número como un intervalo $[a, b]$ que seguro lo contiene y lo propaga con cotas como las de la [Proposición 9.13](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-propagacion); la biblioteca `mpmath` de Python la trae. SymPy guarda $\sqrt2$ y $\pi$ como símbolos y solo los convierte en cifras cuando se les pide, con `N(pi, 60)`.

## Ejercicios

**Ejercicio 9.1** ★☆☆. ¿Cuáles de estos números tienen dos desarrollos decimales? Escribe los dos cuando existan: $3/8$, $1/3$, $2{,}5$, $7/20$, $\sqrt2$.

**Pista.** Por el [Teorema 9.5](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-unicidad), tienen dos desarrollos exactamente los de la forma $m/10^n$.

**Solución.** $3/8 = 375/1000 = 0{,}375 = 0{,}374999\dots$; $2{,}5 = 2{,}4999\dots$; $7/20 = 35/100 = 0{,}35 = 0{,}34999\dots$ Los otros dos tienen uno solo: $1/3 = 0{,}333\dots$ no es de la forma $m/10^n$ (el 3 no divide a ninguna potencia de 10), y $\sqrt2$ es irracional.

**Ejercicio 9.2** ★☆☆. Escribe en notación científica $0{,}0003040$ y $6\,371\,000$ (sabiendo que este último tiene cuatro cifras correctas). Para cada uno, di cuántas cifras significativas tiene y entre qué valores está el valor exacto.

**Pista.** Los ceros de la izquierda no cuentan; el cero final de $0{,}0003040$ sí.

**Solución.** $0{,}0003040 = 3{,}040 \times 10^{-4}$, con 4 cifras: el valor exacto está entre $0{,}00030395$ y $0{,}00030405$. $6\,371\,000 = 6{,}371 \times 10^{6}$, con 4 cifras: está entre $6\,370\,500$ y $6\,371\,500$.

**Ejercicio 9.3** ★☆☆. Sin calcular raíces, con el [Teorema 9.2](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-existencia), encuentra el truncamiento $t_3$ de $\sqrt3$, su aproximación por exceso con tres decimales y su redondeo a tres decimales.

**Pista.** Busca el mayor entero $m$ con $m^2 \le 3\,000\,000$. Para el redondeo, compara $x$ con el punto medio: $1{,}7325^2 = 3{,}00155\dots$

**Solución.** $1732^2 = 2\,999\,824 \le 3\,000\,000 < 3\,003\,289 = 1733^2$, así que $m_3 = 1732$ y $t_3 = 1{,}732$; por exceso, $1{,}733$. Como $1{,}7325^2 > 3$, $\sqrt3 < 1{,}7325$, y el redondeo es $1{,}732$.

**Ejercicio 9.4** ★★☆. Calcula la fracción continua de $\sqrt3$ y sus cinco primeros convergentes. Comprueba el [Lema 9.19](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html#c09-determinante) con dos convergentes seguidos y verifica que el error de $26/15$ es menor que $1/15^2$.

**Pista.** $1/(\sqrt3 - 1) = (\sqrt3 + 1)/2$, cuya parte entera es 1. Sigue racionalizando.

**Solución.** $x_1 = (\sqrt3 + 1)/2 \approx 1{,}37$, $a_1 = 1$; $x_2 = 1/((\sqrt3 - 1)/2) = \sqrt3 + 1$, $a_2 = 2$; $x_3 = 1/(\sqrt3 - 1) = x_1$, y se repite: $\sqrt3 = [1; 1, 2, 1, 2, \dots]$. Convergentes: $1$, $2$, $5/3$, $7/4$, $19/11$, y el siguiente es $26/15$. Determinante: $7 \cdot 3 - 5 \cdot 4 = 1$. Error: $26/15 = 1{,}7\overline{3}$ y $\sqrt3 = 1{,}73205\dots$, así que el error es de unos $0{,}00128 < 1/225 \approx 0{,}0044$.

**Ejercicio 9.5** ★★★. Demuestra que los convergentes $p_n/q_n$ de $\sqrt2$ cumplen $p_n^2 - 2q_n^2 = (-1)^{n+1}$ y deduce que $p_n + q_n\sqrt2 = (1 + \sqrt2)^{n+1}$.

**Pista.** Con $a_0 = 1$ y $a_k = 2$, la recurrencia es $p_n = 2p_{n-1} + p_{n-2}$. Comprueba que $(p_n, q_n) = (p_{n-1} + 2q_{n-1},\ p_{n-1} + q_{n-1})$ por inducción.

**Solución.** Primero, por inducción, $p_n = p_{n-1} + 2q_{n-1}$ y $q_n = p_{n-1} + q_{n-1}$ para $n \ge 1$: vale para $n = 1$ ($3 = 1 + 2$, $2 = 1 + 1$), y si vale hasta $n$, $p_{n+1} = 2p_n + p_{n-1} = p_n + (p_{n-1} + 2q_{n-1}) + p_{n-1} = p_n + 2q_n$; lo mismo para $q$. Entonces $p_n + q_n\sqrt2 = (p_{n-1} + q_{n-1}\sqrt2)(1 + \sqrt2)$, y como $p_0 + q_0\sqrt2 = 1 + \sqrt2$, queda $(1 + \sqrt2)^{n+1}$. Además $p_n^2 - 2q_n^2 = (p_{n-1} + 2q_{n-1})^2 - 2(p_{n-1} + q_{n-1})^2 = -(p_{n-1}^2 - 2q_{n-1}^2)$, y con $p_0^2 - 2q_0^2 = -1$ sale $(-1)^{n+1}$.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Te paso mi demostración de que $0{,}999\dots = 1$. No la reescribas: dime qué definición de desarrollo decimal estoy usando sin decirlo, si en algún paso opero con infinitas cifras sin justificarlo y qué propiedad de los reales (Arquímedes, supremo) uso en cada línea.
```

## La idea clave

Un desarrollo decimal es el nombre de un real: la sucesión de tramos, cada uno diez veces más chico, que lo encierran, y su valor es el supremo de los truncamientos. Todo real tiene ese nombre, y es único salvo por las colas de nueves, que por eso $0{,}999\dots = 1$. Al aproximar, lo que se publica es una cota del error: los decimales miden el error absoluto; las cifras significativas, el relativo, que es el que se suma en los productos. Cambiar de base cambia qué fracciones terminan: $0{,}1$ es periódico en base 2, y por eso la recta finita de los flotantes no lo contiene, aunque garantiza un error relativo de $2^{-p}$. Las fracciones continuas, el algoritmo de Euclides aplicado a cualquier real, dan convergentes con error menor que $1/q^2$ que ninguna fracción de denominador menor supera.

## Pruébate

### Pruébate

- **¿Qué número representa el desarrollo $a_0{,}d_1d_2\dots$?**
  Respuesta: El supremo de sus truncamientos $t_n = a_0 + d_1/10 + \cdots + d_n/10^n$.
- **¿Qué reales tienen dos desarrollos decimales?**
  Respuesta: Los de la forma $m/10^n$: uno termina en ceros y el otro en nueves, como $0{,}25 = 0{,}24999\dots$
- **¿Por qué $1/10$ no tiene desarrollo finito en base 2?**
  Respuesta: Porque el denominador 10 tiene el primo 5, que no divide a 2.
- **¿Por qué $355/113$ aproxima tan bien a $\pi$?**
  Respuesta: Es un convergente, y el término siguiente de la fracción continua es 292: el error es menor que $1/(113 \cdot 33\,102) \approx 2{,}7 \times 10^{-7}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la fracción continua de la raíz cuadrada de cualquier natural que no es un cuadrado es periódica, como las de $\sqrt2$ y $\sqrt3$?
   Pista: busca «teorema de Lagrange fracciones continuas periódicas» e «irracionales cuadráticos».
2. ¿Qué son los números subnormales de IEEE 754 y qué problema resuelven cerca del cero?
   Pista: busca «gradual underflow» y «subnormal numbers».
3. ¿Qué es el formato `bfloat16` y por qué en aprendizaje automático se prefiere a veces a `float16`, aunque tenga menos bits de mantisa?
   Pista: busca «bfloat16 rango dinámico».
4. ¿Qué dice el teorema de Roth sobre cuán bien se pueden aproximar por racionales los números algebraicos?
   Pista: busca «teorema de Thue-Siegel-Roth».

## Para saber más

### Para saber más

- [Zu Chongzhi en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Zu_Chongzhi/) · el astrónomo chino del siglo V que dio 355/113 para π, en inglés
- [Floating-Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html) · el capítulo del tutorial oficial de Python sobre 0,1 y los flotantes, en inglés
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg (1991) sobre redondeo, épsilon e IEEE 754, en inglés
- [Sucesión A001203 en la OEIS](https://oeis.org/A001203) · los términos de la fracción continua de π, con referencias, en inglés

---

# Los números complejos

*La ecuación x³ = 15x + 4 tiene una solución a la vista, x = 4, y sin embargo la fórmula que debía encontrarla pasa por la raíz cuadrada de −121. En el siglo XVI eso parecía absurdo; hoy es la puerta del último sistema numérico del curso. Un número cuyo cuadrado es −1, definido sin misterio como un par de reales, convierte la recta en un plano donde se puede sumar, multiplicar y dividir, aunque ya no se pueda decir cuál número es mayor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/10-complejos.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Una raíz cuadrada de −1 que aparece al resolver cúbicas

La recta numérica quedó completa en la parte 3: el axioma del supremo tapó todos sus huecos y no le falta ningún punto. Aun así, hay ecuaciones muy sencillas sin solución en ella. La más corta es $x^2 + 1 = 0$. En un cuerpo ordenado el cuadrado de cualquier número es mayor o igual que cero (es una de las consecuencias de los axiomas del [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html)), así que $x^2 = -1$ no tiene solución real.

Cada ampliación del curso respondió a una operación que no se podía hacer: los enteros permitieron restar siempre, los racionales dividir y los reales medir cualquier longitud. Pero nadie inventó los números complejos para resolver $x^2 = -1$. Durante siglos, cuando una ecuación cuadrática pedía la raíz de un negativo, la respuesta era simplemente «no hay solución», y no había nada que lamentar. Lo que obligó a tomarse en serio esas raíces fueron las ecuaciones de tercer grado, donde la raíz de un negativo aparecía **en el camino** hacia una solución real que se podía comprobar a mano.

> **Imagínalo así.** Imagina una carretera entre dos ciudades que, a mitad de camino, entra en un túnel bajo una montaña. Quien solo cree en lo que ve desde arriba diría que la carretera «desaparece» y que no puede llevar a ninguna parte. Pero el auto que entra por un lado sale por el otro, en la ciudad correcta. Los números complejos fueron, al principio, ese túnel: el cálculo entraba en ellos y salía con una respuesta real.

### La fórmula de Cardano

Hacia 1515 Scipione del Ferro, en Bolonia, encontró cómo resolver las cúbicas de la forma $x^3 + mx = n$, y guardó el método en secreto. Niccolò Tartaglia lo redescubrió, se lo confió a Gerolamo Cardano bajo promesa de no publicarlo, y Cardano lo publicó de todos modos en su *Ars Magna* (1545), el primer gran tratado de álgebra en latín. En notación de hoy, para la ecuación

$$
x^3 = px + q
$$

se busca la solución como una suma $x = u + v$. Al elevar al cubo, $(u+v)^3 = u^3 + v^3 + 3uv(u+v)$, y la ecuación queda así:

$$
u^3 + v^3 + 3uv\,(u+v) = p\,(u+v) + q .
$$

Basta pedir dos cosas: que $3uv = p$ y que $u^3 + v^3 = q$. Entonces $u^3$ y $v^3$ son dos números cuya suma es $q$ y cuyo producto es $(p/3)^3$, es decir, las dos raíces de una cuadrática, $t^2 - qt + (p/3)^3 = 0$. La fórmula de la cuadrática da

$$
u^3,\ v^3 \;=\; \frac q2 \pm \sqrt{\Delta}, \qquad \Delta = \Big(\frac q2\Big)^2 - \Big(\frac p3\Big)^3,
$$

y la solución de la cúbica es la **fórmula de Cardano** (*Cardano's formula*):

$$
x = \sqrt[3]{\frac q2 + \sqrt{\Delta}} \;+\; \sqrt[3]{\frac q2 - \sqrt{\Delta}} .\tag{10.1}
$$

Con $x^3 = 6x + 40$, por ejemplo, $\Delta = 400 - 8 = 392$ y la fórmula da $x = \sqrt[3]{20 + \sqrt{392}} + \sqrt[3]{20 - \sqrt{392}}$, que vale exactamente 4: todo en números reales.

### El caso que no tenía sentido

Ahora prueba con $x^3 = 15x + 4$. Aquí $q/2 = 2$, $p/3 = 5$ y $\Delta = 4 - 125 = -121$. La fórmula pide $\sqrt{-121}$:

$$
x = \sqrt[3]{2 + \sqrt{-121}} + \sqrt[3]{2 - \sqrt{-121}} .
$$

Y sin embargo $x = 4$ es solución a simple vista: $4^3 = 64 = 15 \cdot 4 + 4$. Cardano se topó con esta dificultad: escribió a Tartaglia por los casos en que aparecía la raíz cuadrada de un negativo, sin obtener respuesta útil. La fórmula, que funcionaba tan bien en otros casos, aquí parecía hablar de algo que no existe.

Quien desató el nudo fue Rafael Bombelli, en su *Álgebra* (1572). Bombelli se atrevió a calcular con $\sqrt{-1}$ como si fuera un número más, con una sola regla nueva: su cuadrado es $-1$. Escribamos $i$ para ese número (el símbolo es posterior, de Euler) y supongamos que $\sqrt{-121} = 11i$. Bombelli intuyó que la raíz cúbica de $2 + 11i$ tenía que ser de la forma $2 + bi$, y probó con $b = 1$:

$$
(2 + i)^3 = 8 + 3 \cdot 4 \cdot i + 3 \cdot 2 \cdot i^2 + i^3 = 8 + 12i - 6 - i = 2 + 11i .
$$

Del mismo modo $(2 - i)^3 = 2 - 11i$. Entonces la fórmula de Cardano dice

$$
x = (2 + i) + (2 - i) = 4 ,
$$

y las partes imaginarias se cancelan. El túnel tenía salida.

*Diagrama: **El cálculo de Bombelli, paso a paso.** Cinco cajas de izquierda a derecha: la ecuación $x^3 = 15x + 4$; los valores $q/2 = 2$ y $p/3 = 5$; el **discriminante** (*discriminant*) $\Delta = 4 - 125 = -121$, en naranja porque es negativo; las dos raíces cúbicas $2 + i$ y $2 - i$, comprobadas debajo con $(2 \pm i)^3 = 2 \pm 11i$; y la suma $4$, en verde, sobre la recta real. La franja de abajo marca qué pasos ocurren en los reales y cuáles dentro de los complejos: el cálculo sale de la recta en el tercer paso y vuelve a ella en el quinto.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-2))

**Ejemplo 10.1** (las otras dos raíces). La cúbica $x^3 - 15x - 4$ tiene grado 3, así que puede tener hasta tres raíces. Como $x = 4$ es una, se divide: $x^3 - 15x - 4 = (x - 4)(x^2 + 4x + 1)$. La cuadrática da $x = -2 \pm \sqrt 3$, dos raíces reales más, aproximadamente $-0{,}268$ y $-3{,}732$. La fórmula de Cardano también las produce: un número complejo distinto de cero tiene tres raíces cúbicas (el [capítulo 11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html) lo demuestra), y cada elección de $u$, con $v = p/(3u)$, da una de las tres raíces. Las tres son reales, y las tres se obtienen pasando por los complejos.

> **Laboratorio interactivo: Cardano y la raíz de −1: resuelve x³ = px + q con la fórmula**
>
> Mueve $p$ y $q$, o elige un ejemplo. Arriba, la gráfica de $x^3 - px - q$ con sus raíces reales. Abajo, el plano complejo con $u^3 = q/2 + \sqrt{\Delta}$, sus tres raíces cúbicas $u$ y las sumas $u + v$, que caen en el eje real cuando son raíces reales. La lectura escribe $\Delta$ como fracción exacta y dice si la fórmula tuvo que pasar por la raíz de un negativo. Busca un ejemplo con tres raíces reales en la gráfica: en todos, $\Delta$ sale negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/10-complejos.html#10-lab-2

Lo del ejemplo no es una casualidad de esta ecuación. Cuando una cúbica tiene tres raíces reales distintas, $\Delta$ es siempre negativo, así que la fórmula pasa por los complejos aunque, como aquí, el polinomio tenga una raíz racional ($x = 4$). Y cuando las tres raíces son reales y el polinomio es irreducible sobre $\mathbb{Q}$ (no se factoriza con coeficientes racionales), ninguna fórmula con radicales de números reales evita los complejos, como demostró Pierre Wantzel en 1843. Es el **caso irreducible** (*casus irreducibilis*). El rodeo de Bombelli no era un truco: en la fórmula de Cardano, los complejos son parte del camino.

## La definición formal: pares de reales con un producto nuevo

Bombelli calculó con $i$ sin saber qué era, y durante más de dos siglos los matemáticos hicieron lo mismo con buenos resultados y una incomodidad de fondo. René Descartes los llamó «imaginarios» en 1637, y el nombre quedó. La incomodidad tenía motivos: con reglas sin definición se cometen errores. Por ejemplo, si se usa la regla $\sqrt a\,\sqrt b = \sqrt{ab}$, que vale para reales no negativos, sale

$$
-1 = i \cdot i = \sqrt{-1}\,\sqrt{-1} \overset{?}{=} \sqrt{(-1)(-1)} = \sqrt 1 = 1 ,
$$

un disparate. ¿Cuáles reglas siguen valiendo y cuáles no? Para responder con seguridad hace falta lo mismo que en todo el curso: **construir** el sistema nuevo con piezas del anterior y demostrar sus propiedades.

La pieza ya la conoces. En el [capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) los enteros se construyeron como pares de naturales, y en el [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html) los racionales como pares de enteros. Un número complejo tiene dos «coordenadas», la parte real y la parte imaginaria, así que la idea natural es que sea un par de reales. Esta vez no hace falta identificar pares: cada par será un número distinto. Lo nuevo es el producto.

¿De dónde sale el producto? De exigir que valgan las reglas de siempre más $i^2 = -1$. Si se pudiera multiplicar $a + bi$ por $c + di$ distribuyendo, saldría

$$
(a + bi)(c + di) = ac + adi + bci + bd\,i^2 = (ac - bd) + (ad + bc)\,i .
$$

Esa cuenta es la que se toma como definición, ahora sin ningún $i$ misterioso: solo pares de reales.

**Definición 10.2** (números complejos). Un **número complejo** (*complex number*) es un par ordenado $(a, b)$ de números reales. El conjunto de los números complejos es $\mathbb{C} = \mathbb{R} \times \mathbb{R}$, con la suma y el producto

$$
(a, b) + (c, d) = (a + c,\ b + d), \qquad (a, b)\cdot(c, d) = (ac - bd,\ ad + bc).\tag{10.2}
$$

Ejemplo: $(1, 2) \cdot (3, -1) = (3 + 2,\ -1 + 6) = (5, 5)$. Y el ejemplo que importa: $(0, 1) \cdot (0, 1) = (0 - 1,\ 0 + 0) = (-1, 0)$. Contraejemplo de una definición que parece igual de natural: el producto **componente a componente**, $(a, b) \odot (c, d) = (ac, bd)$, que es el que se usa con los vectores en programación. Con él, $(1, 0) \odot (0, 1) = (0, 0)$: dos factores distintos de cero dan cero. En un cuerpo eso no puede pasar (si $xy = 0$ y $x \ne 0$, se multiplica por $x^{-1}$ y queda $y = 0$), así que $(1, 0)$ no tiene inverso para $\odot$ y $\mathbb{R}^2$ con ese producto no es un cuerpo.

> **Laboratorio interactivo: Dos productos de pares: solo uno da i² = −1 y permite dividir**
>
> Mueve los pares $z = (a, b)$ y $w = (c, d)$ con los deslizadores o arrastrándolos en el plano, y cambia la regla del producto. La lectura muestra el producto, cuánto da $(0,1)$ por sí mismo con esa regla, cuál es el neutro y si $w$ tiene inverso. Reto: con el producto componente a componente, encuentra dos pares distintos de $(0,0)$ cuyo producto sea $(0,0)$. Después intenta lo mismo con el producto de los complejos.
>
> Arrastra z o w en el plano (se mueve el más cercano al punto que tocas).
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/10-complejos.html#10-lab-3

Con el producto de la definición, todo funciona.

**Teorema 10.3** (los complejos forman un cuerpo). $(\mathbb{C}, +, \cdot)$ es un cuerpo: la suma y el producto son asociativos y conmutativos, el producto se distribuye sobre la suma, el neutro de la suma es $(0, 0)$, el del producto es $(1, 0)$, el opuesto de $(a, b)$ es $(-a, -b)$, y todo $(a, b) \ne (0, 0)$ tiene inverso

$$
(a, b)^{-1} = \Big(\frac{a}{a^2 + b^2},\ \frac{-b}{a^2 + b^2}\Big).\tag{10.3}
$$

La idea de la demostración: cada axioma se reduce a una identidad entre números reales, que ya forman un cuerpo; lo único delicado es el inverso, donde hace falta que $a^2 + b^2 \ne 0$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-cuerpo).** Las propiedades de la suma se heredan coordenada por coordenada de las de $\mathbb{R}$. La conmutatividad del producto se ve en la fórmula: cambiar $(a,b)$ con $(c,d)$ deja igual $ac - bd$ y $ad + bc$. El neutro: $(a, b)(1, 0) = (a - 0,\ 0 + b) = (a, b)$.

La asociatividad del producto es una cuenta. Por un lado, $\big((a,b)(c,d)\big)(e,f) = (ac - bd,\ ad + bc)(e, f)$, cuya primera coordenada es $ace - bde - adf - bcf$ y la segunda $acf - bdf + ade + bce$. Por el otro, $(a,b)\big((c,d)(e,f)\big) = (a,b)(ce - df,\ cf + de)$, con primera coordenada $ace - adf - bcf - bde$ y segunda $acf + ade + bce - bdf$. Son los mismos cuatro términos en cada coordenada. La distributiva es parecida y más corta: $(a,b)\big((c,d) + (e,f)\big) = \big(a(c+e) - b(d+f),\ a(d+f) + b(c+e)\big)$, que es la suma de $(ac - bd,\ ad + bc)$ y $(ae - bf,\ af + be)$.

Para el inverso, si $(a, b) \ne (0, 0)$, entonces $a^2 + b^2 > 0$, porque es una suma de cuadrados reales con al menos uno positivo. Llamando $N = a^2 + b^2$,

$$
(a, b)\cdot\Big(\frac aN,\ \frac{-b}N\Big) = \Big(\frac{a^2 + b^2}{N},\ \frac{-ab + ba}{N}\Big) = (1, 0). \qquad \blacksquare
$$

∎

El teorema dice que en $\mathbb{C}$ se puede sumar, restar, multiplicar y dividir (entre algo distinto de cero) con todas las reglas del álgebra de un cuerpo. Falta ver que los reales siguen ahí.

**Proposición 10.4** (los reales viven dentro de los complejos). La función $\iota\colon \mathbb{R} \to \mathbb{C}$, $\iota(a) = (a, 0)$, es inyectiva y respeta las operaciones: $\iota(a + b) = \iota(a) + \iota(b)$ e $\iota(ab) = \iota(a)\,\iota(b)$. Además, el complejo $i = (0, 1)$ cumple $i^2 = \iota(-1)$, y todo complejo se escribe de una sola manera como $(a, b) = \iota(a) + \iota(b)\, i$.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-copia-reales).** Si $(a, 0) = (b, 0)$, entonces $a = b$. Las operaciones: $(a, 0) + (b, 0) = (a + b, 0)$ y $(a, 0)(b, 0) = (ab - 0,\ 0 + 0) = (ab, 0)$. Ya calculamos $(0,1)^2 = (-1, 0)$. Por último, $\iota(b)\,i = (b, 0)(0, 1) = (0, b)$, así que $\iota(a) + \iota(b)\,i = (a, 0) + (0, b) = (a, b)$, y la escritura es única porque un par determina sus dos coordenadas. $\blacksquare$

∎

Desde aquí se identifica cada real $a$ con el complejo $(a, 0)$, como se hizo al ver los naturales dentro de los enteros, y se escribe $a + bi$ en lugar de $(a, b)$. La forma $a + bi$ es la **forma binómica** o cartesiana (*Cartesian form*, *algebraic form*). La cuenta que motivó la definición ahora es legítima: se distribuye porque $\mathbb{C}$ es un cuerpo, y se reemplaza $i^2$ por $-1$ porque la proposición lo garantiza. Esta construcción la presentó William Rowan Hamilton en 1833, en un trabajo leído ante la Real Academia Irlandesa, donde llamó a los complejos «parejas algebraicas».

¿Y el error de $-1 = 1$? El paso falso es $\sqrt{-1}\,\sqrt{-1} = \sqrt{(-1)(-1)}$. En $\mathbb{C}$ todo número distinto de cero tiene **dos** raíces cuadradas ($i$ y $-i$ lo son de $-1$), y la regla $\sqrt a\sqrt b = \sqrt{ab}$ deja de valer porque no hay forma de elegir una raíz en cada caso que la respete. Por eso el curso escribe $i$ y evita $\sqrt{-1}$. El [capítulo 11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html) vuelve sobre las raíces.

## El plano complejo: parte real, parte imaginaria

Un par de reales es un punto del plano. Esa observación, que hoy parece obvia, tardó más de dos siglos en llegar después de Bombelli, y cambió la forma de pensar en los complejos: dejaron de ser «imaginarios» para ser puntos que se pueden dibujar.

**Definición 10.5** (parte real, parte imaginaria). Si $z = a + bi$ con $a, b \in \mathbb{R}$, el número $a$ es la **parte real** (*real part*) de $z$, $\operatorname{Re} z = a$, y el número real $b$ es su **parte imaginaria** (*imaginary part*), $\operatorname{Im} z = b$. Si $\operatorname{Re} z = 0$, $z$ es un **imaginario puro** (*purely imaginary*).

Ejemplo: $\operatorname{Re}(3 - 2i) = 3$ e $\operatorname{Im}(3 - 2i) = -2$. Contraejemplo de un error frecuente: la parte imaginaria de $3 - 2i$ no es $-2i$, es el número **real** $-2$. Dos complejos son iguales si y solo si tienen la misma parte real y la misma parte imaginaria, porque son pares ordenados: una sola igualdad entre complejos equivale a dos igualdades entre reales.

El **plano complejo** (*complex plane*) dibuja $a + bi$ en el punto $(a, b)$. El eje horizontal es el **eje real** (*real axis*), los números $(a, 0)$: es la recta numérica de todo el curso, entera, que ahora queda como una línea dentro del plano. El eje vertical es el **eje imaginario** (*imaginary axis*). También se puede pensar en $z$ como la flecha que va del origen al punto, y esa lectura como vector es la que explica la suma.

*Diagrama: **La recta que se llena, y se vuelve plano.** Cuatro rectas apiladas resumen el curso: los naturales como puntos aislados a la derecha del 0; los enteros, que agregan los puntos a la izquierda; los racionales, una nube densa con un hueco marcado en $\sqrt2$; y la recta real, continua. Abajo, la misma recta real convertida en el eje horizontal de un plano, con el eje imaginario vertical y cuatro puntos marcados: $1$, $i$, $-1$ y $-i$. Cada sistema contiene al anterior: $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-1))

*Diagrama: **Un complejo es un punto y una flecha.** En el plano, los ejes real e imaginario y cuatro puntos: $3 + 2i$, $-1 + i$, $-2i$ y $2$. El primero aparece también como flecha desde el origen, con su parte real $3$ medida sobre el eje horizontal y su parte imaginaria $2$ sobre el vertical, en líneas punteadas. El punto $2$ está sobre el eje real (es un real) y $-2i$ sobre el eje imaginario (es un imaginario puro).* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-4))

La idea de dibujar los complejos llegó tres veces, por separado. Caspar Wessel, un agrimensor noruego-danés, la presentó a la Real Academia Danesa de Ciencias en 1797 y la publicó en 1799, pero su trabajo pasó casi un siglo sin que nadie lo leyera. Jean-Robert Argand, un contador suizo, la publicó en 1806. Y Carl Friedrich Gauss la difundió en 1831, con la autoridad suficiente para que se volviera estándar. Por eso el plano complejo también se llama **plano de Argand** (*Argand plane*) o plano de Gauss.

*Diagrama: **Tres siglos para aceptar un número.** Una línea de tiempo de 1500 a 1850 con siete hitos: el *Ars Magna* de Cardano (1545), el *Álgebra* de Bombelli (1572), la palabra «imaginario» de Descartes (1637), el plano de Wessel (presentado en 1797, publicado en 1799), el de Argand (1806), el de Gauss (1831) y los pares de Hamilton (1833). Arriba de la línea, los hitos del cálculo; abajo, los de la geometría y la definición.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-3))

Mirar el plano cambia preguntas algebraicas en preguntas geométricas. Por ejemplo, ¿qué le hace a un número multiplicarlo por $i$? Con la regla del producto, $i\,(a + bi) = ai + bi^2 = -b + ai$. El punto $(a, b)$ va a parar a $(-b, a)$: es el mismo punto **girado un cuarto de vuelta** en sentido contrario al de las agujas del reloj, alrededor del origen. Multiplicar por $i$ dos veces es girar media vuelta, que es multiplicar por $-1$: eso es exactamente lo que dice $i^2 = -1$. Lo que parecía una regla arbitraria es una afirmación sobre giros: dos cuartos de vuelta hacen media vuelta.

*Diagrama: **Multiplicar por $i$ es girar un cuarto de vuelta.** A la izquierda, el ciclo $1 \to i \to -1 \to -i \to 1$ sobre los ejes, con una flecha curva en cada paso marcada «$\times i$». A la derecha, el punto $2 + i$ y su imagen $i(2 + i) = -1 + 2i$, con el ángulo recto entre las dos flechas desde el origen y las dos de la misma longitud. Abajo, la tabla de las potencias: $i^0 = 1$, $i^1 = i$, $i^2 = -1$, $i^3 = -i$, $i^4 = 1$, y vuelve a empezar.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-6))

De ahí sale un cálculo práctico: como $i^4 = 1$, las potencias de $i$ se repiten cada cuatro. Para calcular $i^n$ basta el resto de dividir $n$ entre 4: $i^{2026} = i^{4 \cdot 506 + 2} = (i^4)^{506}\, i^2 = -1$.

## Suma, producto y cociente

Con la definición y el plano, las operaciones se pueden hacer de dos maneras: con la cuenta y con el dibujo. Conviene saber las dos.

La **suma** suma partes reales y partes imaginarias: $(3 + 2i) + (1 - 4i) = 4 - 2i$. En el plano es la regla del paralelogramo de los vectores: se pone la flecha de $w$ a continuación de la de $z$, y la flecha que va del origen a la punta es $z + w$. Otra forma de verlo: sumar $w$ a todos los puntos del plano **traslada** el plano entero, sin girarlo ni estirarlo. La resta $z - w$ es la flecha que va de la punta de $w$ a la punta de $z$, y por eso $|z - w|$, que pronto tendrá nombre, va a ser la distancia entre $z$ y $w$.

*Diagrama: **Sumar es trasladar, multiplicar por un real es estirar.** Tres paneles. En el primero, $z = 2 + i$ y $w = 1 + 2i$ como flechas desde el origen, el paralelogramo que forman en líneas punteadas y su diagonal $z + w = 3 + 3i$. En el segundo, la resta: la flecha que va de $w$ a $z$ es $z - w = 1 - i$, la misma que sale del origen trasladada. En el tercero, $z$ multiplicado por los reales $2$, $\tfrac12$ y $-1$: la flecha se estira, se encoge o se da vuelta, sin salir de su recta.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-5))

El **producto** es más interesante. Multiplicar por un real $t$ estira la flecha (o la da vuelta si $t < 0$): $t(a + bi) = ta + tbi$. Multiplicar por $i$ la gira un cuarto de vuelta. Y multiplicar por un complejo cualquiera combina las dos cosas, porque $(c + di)z = cz + d\,(iz)$ es una flecha estirada más una flecha estirada y girada. El [capítulo 11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html) dirá exactamente cuánto gira y cuánto estira: el producto suma los ángulos y multiplica las longitudes. Por ahora, la cuenta:

$$
(2 + 3i)(1 - i) = 2 - 2i + 3i - 3i^2 = 2 + i + 3 = 5 + i .
$$

> **Laboratorio interactivo: Suma como traslación: arrastra dos complejos y mira su suma y su producto**
>
> Arrastra los puntos $z$ y $w$ en el plano, o usa los deslizadores (cada coordenada va de $-3$ a $3$ en pasos de $0{,}5$). Con los botones eliges qué se dibuja: la suma, con su paralelogramo, o el producto. La lectura hace las dos cuentas con los números que elegiste. Pon $w = i$ y mueve $z$: el producto gira un cuarto de vuelta. Pon $w$ real y mira cómo el producto solo estira.
>
> Arrastra z o w en el plano (se mueve el más cercano al punto que tocas); se ajustan a pasos de 0,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/10-complejos.html#10-lab-1

El **cociente** $z / w$ es $z \cdot w^{-1}$, y la fórmula [(10.3)](https://aaramirez.github.io/mate-numeros/10-complejos.html#eq:c10-inverso) del inverso lo resuelve. En la práctica se usa un atajo que da lo mismo: multiplicar arriba y abajo por el número que se obtiene al cambiar el signo de la parte imaginaria del denominador. Así el denominador se vuelve real:

$$
\frac{3 + 4i}{1 - 2i} = \frac{(3 + 4i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{3 + 6i + 4i + 8i^2}{1 - 4i^2} = \frac{-5 + 10i}{5} = -1 + 2i .
$$

Comprobación: $(-1 + 2i)(1 - 2i) = -1 + 2i + 2i - 4i^2 = 3 + 4i$. El número $1 + 2i$ que hizo el truco es el **conjugado** de $1 - 2i$, el tema de la sección siguiente.

**Ejemplo 10.6** (una cuadrática sin raíces reales). La ecuación $z^2 - 4z + 13 = 0$ tiene discriminante $16 - 52 = -36$. En $\mathbb{C}$ la fórmula de la cuadrática funciona igual, porque su deducción solo usa operaciones de cuerpo: completar el cuadrado da $(z - 2)^2 = -9$, y los números cuyo cuadrado es $-9$ son $3i$ y $-3i$, ya que $(3i)^2 = 9i^2 = -9$. Entonces $z = 2 \pm 3i$. Comprobación con $z = 2 + 3i$: $z^2 = 4 + 12i - 9 = -5 + 12i$, y $-5 + 12i - 8 - 12i + 13 = 0$. Las dos raíces son conjugadas, y no es casualidad, como se verá enseguida.

Los complejos no son solo de pizarra: casi todos los lenguajes los traen. En Python, `3+4j` es un número de tipo `complex`, con `.real`, `.imag`, `.conjugate()` y `abs()`, y el módulo `cmath` tiene sus funciones; la letra `j` viene de la ingeniería eléctrica, donde la $i$ ya se usaba para la corriente. El lenguaje C los incorporó en la norma C99 con `double complex`, Fortran los trae como tipo básico (`COMPLEX`), y en NumPy un arreglo puede ser de tipo `complex128`: dos números de 64 bits por elemento, la parte real y la imaginaria, tal como en la [Definición 10.2](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-def-complejos).

### Práctica (en la terminal): La fórmula de Cardano en Python: complejos en el camino, raíces reales al final

Vas a programar la fórmula de Cardano con los números `complex` de Python y a repetir el cálculo de Bombelli de forma exacta con **SymPy**. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `cardano.py` dentro de `numeros`. La raíz cúbica `u3 ** (1/3)` de Python da una de las tres raíces cúbicas; las otras dos salen al multiplicar por $w = -\tfrac12 + \tfrac{\sqrt3}{2}i$, que cumple $w^3 = 1$.

```
"""La fórmula de Cardano con números complejos, en x³ = 15x + 4 y en x³ = 7x + 6.

Uso: python cardano.py
"""
import cmath
from sympy import I, sqrt, expand, symbols, solve

def cardano(p, q):
    """Las tres raíces de x³ = p·x + q por la fórmula de Cardano, con complex de Python."""
    delta = (q / 2) ** 2 - (p / 3) ** 3   # lo que va dentro de la raíz cuadrada
    u3 = q / 2 + cmath.sqrt(delta)        # u³; si delta < 0, es un complejo
    u = u3 ** (1 / 3)                     # una raíz cúbica de u³
    w = complex(-0.5, 3 ** 0.5 / 2)       # w³ = 1: da las otras dos raíces cúbicas
    raices = []
    for k in range(3):
        uk = u * w ** k
        raices.append(uk + p / (3 * uk))  # x = u + v con u·v = p/3
    return delta, u3, raices

for p, q in [(15, 4), (7, 6)]:
    delta, u3, raices = cardano(p, q)
    print(f"x³ = {p}x + {q}:  delta = {delta:.4f}   u³ = {u3:.4f}")
    for x in raices:
        print(f"   raíz {x.real:+.6f} {x.imag:+.1e}i   comprobación x³ - {p}x - {q} = {abs(x**3 - p*x - q):.1e}")

# Lo mismo, exacto, con SymPy: el cálculo de Bombelli
print("sqrt(-121) =", sqrt(-121))
print("(2 + i)³ =", expand((2 + I) ** 3), "   (2 - i)³ =", expand((2 - I) ** 3))
print("(2 + i) + (2 - i) =", (2 + I) + (2 - I))
x = symbols("x")
print("Raíces exactas de x³ = 15x + 4:", solve(x**3 - 15*x - 4, x))
```

2. Córrelo:

```
# Windows
python cardano.py

# macOS y Linux
python3 cardano.py
```

En esta máquina, la salida fue:

```
x³ = 15x + 4:  delta = -121.0000   u³ = 2.0000+11.0000j
   raíz +4.000000 +0.0e+00i   comprobación x³ - 15x - 4 = 0.0e+00
   raíz -3.732051 -2.2e-16i   comprobación x³ - 15x - 4 = 9.3e-15
   raíz -0.267949 +0.0e+00i   comprobación x³ - 15x - 4 = 1.1e-14
x³ = 7x + 6:  delta = -3.7037   u³ = 3.0000+1.9245j
   raíz +3.000000 +1.1e-16i   comprobación x³ - 7x - 6 = 2.2e-15
   raíz -2.000000 +0.0e+00i   comprobación x³ - 7x - 6 = 1.8e-15
   raíz -1.000000 -2.2e-16i   comprobación x³ - 7x - 6 = 2.0e-15
sqrt(-121) = 11*I
(2 + i)³ = 2 + 11*I    (2 - i)³ = 2 - 11*I
(2 + i) + (2 - i) = 4
Raíces exactas de x³ = 15x + 4: [4, -2 - sqrt(3), -2 + sqrt(3)]
```

**Qué observar:** en las dos cúbicas `delta` es negativo y `u3` es un complejo con parte imaginaria distinta de cero, aunque las tres raíces que salen son reales: $4$, $-2 - \sqrt3 \approx -3{,}732$ y $-2 + \sqrt3 \approx -0{,}268$ en la primera, y $3$, $-2$ y $-1$ en la segunda. Las partes imaginarias que quedan son del orden de $10^{-16}$: no son de las raíces, son el error de redondeo de la coma flotante del [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html), y la comprobación da un residuo igual de pequeño. SymPy, que calcula de forma exacta, no deja restos: $\sqrt{-121} = 11i$, $(2 \pm i)^3 = 2 \pm 11i$ y la suma es exactamente $4$.

## Conjugado y módulo, con sus propiedades

En el cociente apareció un número que ayuda: el que tiene la misma parte real y la parte imaginaria cambiada de signo. En el plano es el reflejo en el eje real, como si la recta numérica fuera un espejo.

**Definición 10.7** (conjugado y módulo). El **conjugado** (*complex conjugate*) de $z = a + bi$ es $\bar z = a - bi$. El **módulo** o valor absoluto (*modulus*, *absolute value*) de $z$ es el número real $|z| = \sqrt{a^2 + b^2}$, que es la distancia del punto $(a, b)$ al origen.

Ejemplo: si $z = 3 + 4i$, entonces $\bar z = 3 - 4i$ y $|z| = \sqrt{9 + 16} = 5$. Para un real $a$, $|a| = \sqrt{a^2}$ es el valor absoluto de siempre: la definición nueva extiende la del [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html). Contraejemplo de una confusión: $|a + bi|$ no es $|a| + |b|$; con $3 + 4i$ eso daría $7$ en lugar de $5$, que sería la distancia caminando por las calles de una cuadrícula, no en línea recta. El módulo es el teorema de Pitágoras: la parte real y la imaginaria son los catetos, y $|z|$ es la hipotenusa.

*Diagrama: **El conjugado es un espejo; el módulo, una distancia.** El punto $z = 3 + 2i$ y su conjugado $\bar z = 3 - 2i$, simétricos respecto del eje real, que se dibuja como un espejo. El círculo de radio $|z| = \sqrt{13}$ alrededor del origen pasa por los dos. A la derecha, el triángulo rectángulo con catetos $3$ y $2$ e hipotenusa $|z|$. Abajo, sobre el eje real, el punto $z + \bar z = 6 = 2\operatorname{Re} z$, y sobre el eje imaginario, $z - \bar z = 4i = 2i\operatorname{Im} z$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-7))

**Proposición 10.8** (propiedades del conjugado). Para todos $z, w \in \mathbb{C}$:

1. $\overline{z + w} = \bar z + \bar w$ y $\overline{zw} = \bar z\,\bar w$;
2. $\bar{\bar z} = z$;
3. $z + \bar z = 2\operatorname{Re} z$ y $z - \bar z = 2i\operatorname{Im} z$;
4. $z$ es real si y solo si $z = \bar z$.

**Demostración · [Proposición 10.8](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-conjugado).** Sean $z = a + bi$ y $w = c + di$. (1) $\overline{z + w} = (a + c) - (b + d)i = (a - bi) + (c - di)$. Para el producto, $zw = (ac - bd) + (ad + bc)i$, así que $\overline{zw} = (ac - bd) - (ad + bc)i$; por otro lado, $\bar z\,\bar w = (a - bi)(c - di) = (ac - bd) + (-ad - bc)i$, que es lo mismo. (2) Cambiar dos veces el signo de $b$ lo deja igual. (3) $(a + bi) + (a - bi) = 2a$ y $(a + bi) - (a - bi) = 2bi$. (4) $z = \bar z$ equivale a $bi = -bi$, es decir, a $2bi = 0$, es decir, a $b = 0$. $\blacksquare$

∎

La propiedad (1) dice que conjugar respeta las dos operaciones. Tiene una consecuencia que se usa todo el tiempo.

**Corolario 10.9** (las raíces no reales vienen en parejas). Si $P(z) = c_n z^n + \dots + c_1 z + c_0$ tiene coeficientes reales y $P(z_0) = 0$, entonces también $P(\bar z_0) = 0$.

**Demostración · [Corolario 10.9](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-raices-conjugadas).** Por la propiedad (1), aplicada varias veces, $\overline{P(z_0)} = \bar c_n\,\bar z_0^{\,n} + \dots + \bar c_1\,\bar z_0 + \bar c_0$. Como los $c_k$ son reales, $\bar c_k = c_k$ por la propiedad (4), y queda $\overline{P(z_0)} = P(\bar z_0)$. Como $P(z_0) = 0$, su conjugado también es $0$. $\blacksquare$

∎

Por eso las raíces de $z^2 - 4z + 13$ del ejemplo anterior son $2 + 3i$ y $2 - 3i$, y por eso en el cálculo de Bombelli aparecieron $2 + i$ y $2 - i$ juntas.

**Proposición 10.10** (propiedades del módulo). Para todos $z, w \in \mathbb{C}$:

1. $|z| \ge 0$, y $|z| = 0$ si y solo si $z = 0$;
2. $z\,\bar z = |z|^2$; en particular, si $z \ne 0$, entonces $z^{-1} = \bar z / |z|^2$;
3. $|zw| = |z|\,|w|$ y $|\bar z| = |z|$;
4. $|\operatorname{Re} z| \le |z|$ e $|\operatorname{Im} z| \le |z|$.

La idea: todo sale de la propiedad (2), que convierte el módulo, con su raíz cuadrada, en un producto sin raíces.

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-modulo).** Sea $z = a + bi$. (1) $a^2 + b^2 \ge 0$, y es $0$ solo si $a = b = 0$. (2) $(a + bi)(a - bi) = a^2 - abi + abi - b^2 i^2 = a^2 + b^2$. Si $z \ne 0$, entonces $z \cdot \bar z / |z|^2 = 1$, así que $\bar z / |z|^2$ es el inverso, la misma fórmula [(10.3)](https://aaramirez.github.io/mate-numeros/10-complejos.html#eq:c10-inverso). (3) Por (2) y por la [Proposición 10.8](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-conjugado), $|zw|^2 = zw\,\overline{zw} = z\bar z\,w\bar w = |z|^2|w|^2$. Los dos lados de $|zw| = |z||w|$ son reales no negativos con el mismo cuadrado, así que son iguales. La otra igualdad es inmediata: $|a - bi| = \sqrt{a^2 + b^2}$. (4) $|a| = \sqrt{a^2} \le \sqrt{a^2 + b^2}$, porque la raíz cuadrada es creciente; igual con $b$. $\blacksquare$

∎

**Ejemplo 10.11** (sumas de dos cuadrados). La propiedad $|zw|^2 = |z|^2|w|^2$, escrita en coordenadas con $z = a + bi$ y $w = c + di$, es una identidad entre enteros:

$$
(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 .
$$

Dice que el producto de dos sumas de dos cuadrados es otra suma de dos cuadrados. Con $5 = 1^2 + 2^2$ y $13 = 2^2 + 3^2$, tomando $z = 1 + 2i$ y $w = 2 + 3i$, sale $zw = -4 + 7i$ y $65 = 4^2 + 7^2$. Con $\bar z$ en lugar de $z$, sale $\bar z\,w = 8 - i$ y $65 = 8^2 + 1^2$, otra manera. La identidad se conocía mucho antes que los complejos (aparece en la obra de Diofanto y en la *Liber quadratorum* de Fibonacci, de 1225), pero con complejos se recuerda sin esfuerzo.

La propiedad más importante del módulo es geométrica: en un triángulo, un lado nunca es más largo que la suma de los otros dos.

**Teorema 10.12** (desigualdad triangular (triangle inequality)). Para todos $z, w \in \mathbb{C}$, $|z + w| \le |z| + |w|$.

La idea: se compara el cuadrado de los dos lados; la diferencia es el doble de $|z\bar w| - \operatorname{Re}(z \bar w)$, que nunca es negativa.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-triangular).** Por la propiedad (2) del módulo y la del conjugado,

$$
|z + w|^2 = (z + w)(\bar z + \bar w) = z\bar z + z\bar w + w \bar z + w\bar w = |z|^2 + 2\operatorname{Re}(z\bar w) + |w|^2,
$$

porque $w\bar z = \overline{z \bar w}$ y un número más su conjugado es el doble de su parte real. Por las propiedades (4) y (3), $\operatorname{Re}(z\bar w) \le |z\bar w| = |z|\,|w|$. Entonces $|z + w|^2 \le |z|^2 + 2|z||w| + |w|^2 = (|z| + |w|)^2$, y como los dos lados son no negativos, $|z + w| \le |z| + |w|$. $\blacksquare$

∎

Como $|z - w|$ es la distancia entre los puntos $z$ y $w$, la desigualdad aplicada a $z - u$ y $u - w$ dice $|z - w| \le |z - u| + |u - w|$: ir de $z$ a $w$ pasando por $u$ nunca es más corto que ir directo. Y el conjunto $\{z : |z - a| < \varepsilon\}$, que en la recta era un intervalo centrado en $a$, en el plano es un **disco** (*disk*) de radio $\varepsilon$. Así se trasladan a los complejos la convergencia y la continuidad, el punto de partida de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html).

> **Laboratorio interactivo: Conjugado y módulo: arrastra z y mira su reflejo, su distancia y z·z̄ sobre la recta**
>
> Arrastra $z$ en el plano o usa los deslizadores. Verás $\bar z$ reflejado en el eje real, el círculo de radio $|z|$ y, abajo, la recta real con dos marcas: $|z|$ y $z\bar z = |z|^2$. Activa «Mostrar 1/z» para ver el inverso, que tiene la dirección de $\bar z$ y el módulo $1/|z|$. Busca un $z$ cuyo módulo sea un número racional sin que $z$ sea real ni imaginario puro: la lectura avisa cuando $|z|$ es exacto.
>
> Arrastra z en el plano; se ajusta a pasos de 0,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/10-complejos.html#10-lab-4

## Los complejos no se pueden ordenar como cuerpo

¿Cuál es mayor, $i$ o $1$? ¿Y $i$ o $0$? En los reales, cada par de números distintos se compara, y el orden convive con las operaciones: sumar lo mismo a los dos lados no cambia una desigualdad, y multiplicar por un positivo tampoco. Esa convivencia es la que hace de $\mathbb{R}$ un **cuerpo ordenado** (*ordered field*), con los axiomas del [capítulo 6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html). Recuerda lo que piden, escritos con el conjunto $P$ de los positivos:

- **tricotomía:** para cada $x$, pasa exactamente una de estas tres cosas: $x \in P$, $x = 0$ o $-x \in P$;
- **suma:** si $x, y \in P$, entonces $x + y \in P$;
- **producto:** si $x, y \in P$, entonces $xy \in P$.

Con $x < y$ definido como $y - x \in P$, estas tres condiciones equivalen a que $<$ sea un orden total compatible con la suma y con el producto por positivos. La pregunta es si se puede elegir un $P$ en $\mathbb{C}$ que cumpla las tres. La respuesta es que no, y la razón está en $i^2 = -1$.

**Teorema 10.13** (ℂ no es un cuerpo ordenado). No existe ningún subconjunto $P \subseteq \mathbb{C}$ que cumpla la tricotomía y sea cerrado para la suma y el producto. Es decir, no hay un orden en $\mathbb{C}$ que lo convierta en cuerpo ordenado.

La idea de la demostración: en un cuerpo ordenado todo cuadrado distinto de cero es positivo; entonces $1 = 1^2$ y $-1 = i^2$ serían los dos positivos, y su suma, $0$, también.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-no-orden).** Supongamos que existe un tal $P$. Primero, para todo $x \ne 0$, $x^2 \in P$: por tricotomía, $x \in P$ o $-x \in P$; en el primer caso $x^2 = x \cdot x \in P$, y en el segundo $x^2 = (-x)(-x) \in P$, por ser $P$ cerrado para el producto. Aplicado a $x = 1$, da $1 \in P$. Aplicado a $x = i$, que no es cero, da $i^2 = -1 \in P$. Como $P$ es cerrado para la suma, $1 + (-1) = 0 \in P$. Pero la tricotomía dice que $0$ no está en $P$ (para $x = 0$ pasa «$x = 0$», y solo una de las tres cosas puede pasar). Contradicción. $\blacksquare$

∎

*Diagrama: **Por qué ningún orden sirve.** Dos columnas que empiezan con la única elección posible para $i$. En la izquierda, «$i > 0$»: multiplicar por el positivo $i$ da $i \cdot i = -1 > 0$. En la derecha, «$i < 0$», es decir, $-i > 0$: multiplicar por el positivo $-i$ da $(-i)(-i) = -1 > 0$. Las dos columnas desembocan en la misma caja: $-1 > 0$. Al lado, $1 = 1^2 > 0$. Las dos flechas se juntan abajo en $0 = 1 + (-1) > 0$, en naranja: la contradicción.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-8))

Ojo con lo que dice y lo que no dice el teorema. Sí hay órdenes totales en $\mathbb{C}$: el **orden lexicográfico** (*lexicographic order*), el del diccionario, compara primero las partes reales y, si empatan, las imaginarias. Es un orden total en el sentido del [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html), y hasta es compatible con la suma. Lo que falla es el producto: en ese orden $0 < i$, porque empatan las partes reales y $0 < 1$ en las imaginarias, pero $i \cdot i = -1 < 0$. Comparar por el módulo tampoco sirve, por otro motivo: $|1| = |i|$ sin que $1 = i$, así que no es un orden total. Lo que el teorema prohíbe es la **convivencia** del orden con las operaciones.

> **Laboratorio interactivo: Ordenar los complejos: propón un orden y el laboratorio encuentra el axioma que falla**
>
> Elige un orden de la lista. El plano pinta de verde los puntos que ese orden declara positivos, de naranja los negativos y de gris los que no se pueden comparar con $0$. El laboratorio revisa los cuatro axiomas de un cuerpo ordenado (tricotomía, transitividad, suma y producto) en los complejos con partes enteras entre $-2$ y $2$, y para cada uno que falla muestra un contraejemplo en el plano. También puedes arrastrar $a$, $b$ y $c$ para probar tus propios casos.
>
> Contraejemplos encontrados por el laboratorio (toca uno para verlo en el plano):
>
> Arrastra a, b o c (se mueve el más cercano); van a puntos de coordenadas enteras entre −2 y 2.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/10-complejos.html#10-lab-5

Esta es la primera ampliación del curso que cuesta algo. Cada paso anterior conservó todo lo que había: los enteros siguen ordenados como los naturales, los racionales como los enteros, los reales como los racionales, y además ganaron una operación o la completitud. Los complejos ganan la raíz de $-1$ y, como verás en el capítulo siguiente, la solución de **todas** las ecuaciones polinómicas, pero pierden el orden. Por eso en $\mathbb{C}$ no tienen sentido frases como «$z > 0$» o «$z \le w$» (salvo que $z$ y $w$ sean reales), y las desigualdades del análisis complejo son siempre entre módulos: $|z| < 1$, $|z - a| < \varepsilon$. Python lo respeta: `1j < 2` produce el error `TypeError: '<' not supported between instances of 'complex' and 'int'`.

*Diagrama: **Qué gana y qué pierde cada sistema.** Una tabla con cinco columnas, $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$ y $\mathbb{C}$, y seis filas: restar siempre, dividir entre no nulos, supremo de los conjuntos acotados, raíz de $-1$, orden compatible con las operaciones y buen orden. Las casillas verdes marcan lo que el sistema tiene y las naranjas lo que le falta. $\mathbb{C}$ es la única columna con verde en «raíz de $-1$» y naranja en «orden compatible»; el buen orden solo lo tiene $\mathbb{N}$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/10-complejos.html#10-diagrama-9))

¿Se puede seguir ampliando? Hamilton pasó años buscando un producto para las ternas de reales que se portara como el de los complejos, y no lo encontró: el 16 de octubre de 1843 se le ocurrió que con **cuatro** coordenadas sí se podía, si se renunciaba a la conmutatividad. Son los **cuaterniones** (*quaternions*), donde $ij \ne ji$. Más adelante se probó que no hay más cuerpos que contengan a $\mathbb{R}$ en dimensión finita aparte de $\mathbb{R}$ y $\mathbb{C}$: cada ampliación posterior pierde una propiedad del álgebra. Ese estudio está en [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html).

> **En la práctica.** **Los fasores de la corriente alterna.** En una red eléctrica la tensión y la corriente oscilan como sinusoides de la misma frecuencia (50 o 60 hercios, según el país), y lo que distingue a una de otra es su amplitud y su desfase. Los ingenieros eléctricos representan cada sinusoide con un número complejo, el **fasor** (*phasor*), cuyo módulo es la amplitud y cuyo ángulo es el desfase, y escriben $j$ en lugar de $i$. Una resistencia, una bobina y un condensador se describen con una **impedancia** (*impedance*) compleja $Z = R + jX$: la parte real es la resistencia y la imaginaria, la **reactancia** (*reactance*). Las impedancias en serie se suman como complejos, la ley de Ohm $V = ZI$ es un producto de complejos, y el módulo $|Z|$ dice cuánto se opone el circuito al paso de la corriente. Los simuladores de circuitos, como SPICE (*Simulation Program with Integrated Circuit Emphasis*, un programa de simulación de circuitos electrónicos) y sus derivados, hacen así su análisis en corriente alterna.

> **Un caso real.** **El conjunto de Mandelbrot, en una línea de código.** Las imágenes de **fractales** (*fractals*, figuras que repiten su forma a cualquier escala) que se ven en los protectores de pantalla y en las clases de programación salen de la aritmética de este capítulo y de nada más. Para cada punto $c$ del plano se calcula la sucesión $z_0 = 0$, $z_{k+1} = z_k^2 + c$, que usa solo el producto y la suma de complejos. Si en algún momento $|z_k| > 2$, la sucesión se escapa al infinito (se demuestra con la desigualdad triangular) y el punto se pinta según cuántos pasos tardó; si no se escapa, el punto pertenece al conjunto y se pinta de negro. Los programas que dibujan estas imágenes, de los tutoriales de Python a los generadores en la tarjeta gráfica, comparan $|z|^2 = (\operatorname{Re} z)^2 + (\operatorname{Im} z)^2$ con $4$ para no calcular raíces cuadradas: la [Proposición 10.10](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-modulo) convertida en ahorro de tiempo.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe en la forma $a + bi$: (a) $(2 - 3i) + (-1 + 5i)$; (b) $(2 - 3i)(-1 + 5i)$; (c) $(1 + i)^2$; (d) $i^{15}$; (e) $\dfrac{1}{i}$.

**Pista.** Para (d), divide 15 entre 4. Para (e), multiplica arriba y abajo por $-i$, o usa $i \cdot (-i) = 1$.

**Solución.** (a) $1 + 2i$. (b) $-2 + 10i + 3i - 15i^2 = 13 + 13i$. (c) $1 + 2i + i^2 = 2i$. (d) $15 = 4 \cdot 3 + 3$, así que $i^{15} = i^3 = -i$. (e) $\frac1i = \frac{-i}{i(-i)} = \frac{-i}{1} = -i$: el inverso de $i$ es $-i$, porque girar un cuarto de vuelta se deshace girando un cuarto en sentido contrario.

**Ejercicio 10.2** ★☆☆. Calcula $\dfrac{5 + 5i}{3 - 4i}$ y comprueba el resultado multiplicando.

**Pista.** Multiplica arriba y abajo por el conjugado del denominador; $|3 - 4i|^2 = 25$.

**Solución.** $\frac{(5 + 5i)(3 + 4i)}{25} = \frac{15 + 20i + 15i + 20i^2}{25} = \frac{-5 + 35i}{25} = -\frac15 + \frac75 i$. Comprobación: $\big(-\tfrac15 + \tfrac75 i\big)(3 - 4i) = -\tfrac35 + \tfrac45 i + \tfrac{21}5 i - \tfrac{28}{5} i^2 = \tfrac{25}5 + \tfrac{25}5 i = 5 + 5i$.

**Ejercicio 10.3** ★☆☆. Dibuja en el plano complejo los conjuntos (a) $\{z : \operatorname{Re} z = 2\}$; (b) $\{z : |z| = 2\}$; (c) $\{z : |z - i| < 1\}$; (d) $\{z : z = \bar z\}$.

**Pista.** $|z - a|$ es la distancia de $z$ a $a$.

**Solución.** (a) La recta vertical que corta al eje real en $2$. (b) La circunferencia de centro $0$ y radio $2$. (c) El disco abierto (sin el borde) de centro $i$ y radio $1$; toca el origen en su borde, pero no lo contiene. (d) El eje real, por la propiedad (4) de la [Proposición 10.8](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-conjugado).

**Ejercicio 10.4** ★★☆. Resuelve en $\mathbb{C}$ la ecuación $z^2 = -5 + 12i$ escribiendo $z = x + yi$ e igualando partes reales e imaginarias.

**Pista.** Salen $x^2 - y^2 = -5$ y $2xy = 12$. Usa también que $|z|^2 = |z^2|$, o sea $x^2 + y^2 = 13$.

**Solución.** $(x + yi)^2 = (x^2 - y^2) + 2xyi$, así que $x^2 - y^2 = -5$ y $xy = 6$. Además $x^2 + y^2 = |z|^2 = |{-5} + 12i| = 13$. Sumando y restando: $x^2 = 4$, $y^2 = 9$. Como $xy = 6 > 0$, $x$ e $y$ tienen el mismo signo: $z = 2 + 3i$ o $z = -2 - 3i$. Comprobación: $(2 + 3i)^2 = 4 + 12i - 9 = -5 + 12i$.

**Ejercicio 10.5** ★★☆. Demuestra que si $|z| = 1$, entonces $\bar z = 1/z$. Usa eso para probar que, si $|z| = 1$ y $z \ne 1$, el número $\dfrac{1 + z}{1 - z}$ es imaginario puro.

**Pista.** Un número $u$ es imaginario puro si y solo si $\bar u = -u$. Conjuga la fracción y reemplaza $\bar z$ por $1/z$.

**Solución.** Por la [Proposición 10.10](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-prop-modulo), $z\bar z = |z|^2 = 1$, así que $\bar z = 1/z$. Sea $u = \frac{1 + z}{1 - z}$. Como conjugar respeta las operaciones, $\bar u = \frac{1 + \bar z}{1 - \bar z} = \frac{1 + 1/z}{1 - 1/z}$. Multiplicando arriba y abajo por $z$: $\bar u = \frac{z + 1}{z - 1} = -\frac{1 + z}{1 - z} = -u$. Y $\bar u = -u$ equivale a $2\operatorname{Re} u = u + \bar u = 0$, por la propiedad (3) del conjugado.

**Ejercicio 10.6** ★★☆. Usa la identidad del [Ejemplo 10.11](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-ej-dos-cuadrados) para escribir $5 \cdot 17 = 85$ como suma de dos cuadrados de dos maneras distintas, a partir de $5 = 1^2 + 2^2$ y $17 = 1^2 + 4^2$.

**Pista.** Multiplica $(1 + 2i)(1 + 4i)$ y $(1 - 2i)(1 + 4i)$.

**Solución.** $(1 + 2i)(1 + 4i) = 1 + 4i + 2i + 8i^2 = -7 + 6i$, así que $85 = 7^2 + 6^2 = 49 + 36$. $(1 - 2i)(1 + 4i) = 1 + 4i - 2i - 8i^2 = 9 + 2i$, así que $85 = 9^2 + 2^2 = 81 + 4$.

**Ejercicio 10.7** ★★☆. Demuestra la **desigualdad triangular inversa**: $\big||z| - |w|\big| \le |z - w|$ para todos $z, w \in \mathbb{C}$.

**Pista.** Aplica la [Teorema 10.12](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-triangular) a $z = (z - w) + w$, y después cambia los papeles de $z$ y $w$.

**Solución.** $|z| = |(z - w) + w| \le |z - w| + |w|$, así que $|z| - |w| \le |z - w|$. Cambiando $z$ por $w$: $|w| - |z| \le |w - z| = |z - w|$. Las dos desigualdades juntas dicen que $\big||z| - |w|\big| \le |z - w|$, porque el valor absoluto de un real es el mayor entre él y su opuesto.

**Ejercicio 10.8** ★★★. Considera el conjunto $\mathbb{R}^2$ con la suma de siempre y el producto componente a componente, $(a, b) \odot (c, d) = (ac, bd)$. (a) Encuentra el neutro del producto. (b) Describe exactamente qué pares tienen inverso. (c) ¿Existe algún par $x$ cuyo cuadrado $x \odot x$ sea el opuesto del neutro? ¿Y alguno con $x \odot x = (-1, 0)$? Concluye que con este producto no hay «raíz cuadrada de menos uno».

**Pista.** Con $\odot$, cada coordenada se multiplica por separado, como dos copias de $\mathbb{R}$ que no se hablan.

**Solución.** (a) El neutro es $(1, 1)$, porque $(a, b) \odot (1, 1) = (a, b)$, y no $(1, 0)$. (b) $(a, b)$ tiene inverso si y solo si $a \ne 0$ y $b \ne 0$, y entonces es $(1/a, 1/b)$; los pares con una sola coordenada nula, como $(1, 0)$, no son cero y no tienen inverso. (c) El opuesto del neutro es $(-1, -1)$. Si $x = (a, b)$, entonces $x \odot x = (a^2, b^2)$ tiene las dos coordenadas no negativas, así que nunca es $(-1, -1)$ ni $(-1, 0)$. Con este producto, $\mathbb{R}^2$ es un anillo con divisores de cero y sin raíz de menos uno: la regla de los complejos no es una de muchas opciones equivalentes.

**Ejercicio 10.9** ★★★. Sea $\mathbb{Q}(i) = \{a + bi : a, b \in \mathbb{Q}\}$. Demuestra que es un cuerpo con las operaciones de $\mathbb{C}$ (basta ver que es cerrado para la suma, el producto, los opuestos y los inversos de sus elementos no nulos) y que tampoco se puede ordenar como cuerpo.

**Pista.** Para el inverso, usa la fórmula [(10.3)](https://aaramirez.github.io/mate-numeros/10-complejos.html#eq:c10-inverso): si $a$ y $b$ son racionales, ¿lo son $a/(a^2+b^2)$ y $-b/(a^2+b^2)$? Para el orden, la demostración del [Teorema 10.13](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-no-orden) solo usó $1$ e $i$.

**Solución.** Si $a, b, c, d \in \mathbb{Q}$, entonces $a + c$, $b + d$, $ac - bd$, $ad + bc$, $-a$ y $-b$ son racionales, porque $\mathbb{Q}$ es cerrado para esas operaciones. Si $a + bi \ne 0$, entonces $a^2 + b^2$ es un racional positivo y $a/(a^2+b^2)$ y $-b/(a^2+b^2)$ son racionales. Los demás axiomas de cuerpo (asociativas, distributiva, conmutativas) valen porque valen en $\mathbb{C}$. La demostración del [Teorema 10.13](https://aaramirez.github.io/mate-numeros/10-complejos.html#c10-no-orden) funciona sin cambios, porque $1$, $-1$, $i$ y $0$ están en $\mathbb{Q}(i)$: todo cuerpo que contenga una raíz cuadrada de $-1$ es imposible de ordenar.

## Con la IA

### Prompt para la IA: Pon a prueba mi aritmética compleja

```
Dame ocho ejercicios de aritmética con números complejos en forma binómica, de dificultad creciente: sumas, productos, potencias de $i$, cocientes y una ecuación $z^2 = a + bi$. Dámelos de a uno y espera mi respuesta. Si me equivoco, no me des el resultado: dime en qué paso está el error (un signo, un $i^2$ olvidado, el conjugado mal tomado) y deja que lo intente de nuevo.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a demostrar que en ningún cuerpo que contenga un elemento $j$ con $j^2 = -1$ puede haber un orden compatible con las operaciones. Revisa mi demostración línea por línea y dime qué axioma de cuerpo ordenado justifica cada paso. Si uso algo que no está demostrado (por ejemplo, que los cuadrados son positivos), pídeme que lo demuestre antes de seguir.
```

## La idea clave

Los complejos aparecieron como un rodeo inevitable: la fórmula de Cardano encuentra las raíces reales de algunas cúbicas solo pasando por la raíz de un negativo. Se definen sin misterio como pares de reales, con la suma por coordenadas y el producto $(a, b)(c, d) = (ac - bd, ad + bc)$, que es la única regla que hace $i^2 = -1$ y deja un cuerpo. Los reales quedan dentro como el eje real, y el plano da a cada operación un dibujo: sumar traslada, multiplicar por $i$ gira un cuarto de vuelta, conjugar refleja y el módulo mide distancias, con $z\bar z = |z|^2$, $|zw| = |z||w|$ y la desigualdad triangular. El precio es el orden: como $i^2 = -1$ tendría que ser positivo, ningún orden convive con las operaciones. Los complejos son el plano con un producto: ampliar el sistema cuesta el orden.

## Pruébate

### Pruébate

- **¿Qué es $\operatorname{Im}(4 - 7i)$?**
  Respuesta: El número real $-7$, no $-7i$.
- **¿Cuánto vale $i^{100}$?**
  Respuesta: $1$, porque $100$ es múltiplo de $4$.
- **¿Qué le hace al punto $z$ multiplicarlo por $i$?**
  Respuesta: Lo gira un cuarto de vuelta, en sentido antihorario, alrededor del origen.
- **¿Por qué $z\bar z$ siempre es un real no negativo?**
  Respuesta: Porque $(a + bi)(a - bi) = a^2 + b^2 = |z|^2$.
- **Si $2 - 5i$ es raíz de un polinomio con coeficientes reales, ¿qué otro número lo es seguro?**
  Respuesta: Su conjugado, $2 + 5i$.
- **¿Por qué el orden lexicográfico no hace de $\mathbb{C}$ un cuerpo ordenado?**
  Respuesta: Porque $0 < i$ en ese orden, pero $i \cdot i = -1 < 0$: multiplicar dos positivos da un negativo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los cuaterniones de Hamilton, cuál es la regla que grabó en el puente de Broome en Dublín y por qué los motores de videojuegos los usan para girar objetos en tres dimensiones?
   Pista: busca «quaternion rotation» y «Broome Bridge».
2. ¿Qué dice el teorema de Frobenius sobre las álgebras de división reales y qué lugar ocupan allí los octoniones?
   Pista: busca «Frobenius theorem real division algebras».
3. ¿Qué son los enteros gaussianos $a + bi$ con $a, b \in \mathbb{Z}$ y cómo se factoriza el primo $5$ entre ellos?
   Pista: busca «Gaussian integers primes» y relaciónalo con las sumas de dos cuadrados.
4. ¿Cómo resolvió Ludovico Ferrari la ecuación de cuarto grado, y por qué Abel y Galois demostraron que no hay fórmula con radicales para la de quinto?
   Pista: busca «Ferrari quartic» y «Abel–Ruffini theorem».
5. ¿Cómo trata la norma IEEE 754 y el anexo G de C99 un complejo con una parte infinita y la otra `NaN`?
   Pista: busca «C99 Annex G complex infinity».

## Para saber más

### Para saber más

- [Rafael Bombelli en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Bombelli/) · su vida y su Álgebra, donde calculó por primera vez con raíces de negativos, en inglés
- [Quadratic, cubic and quartic equations](https://mathshistory.st-andrews.ac.uk/HistTopics/Quadratic_etc_equations/) · la historia de del Ferro, Tartaglia, Cardano y la ecuación x^3 = 15x + 4, en MacTutor, en inglés
- [cmath: funciones matemáticas para números complejos](https://docs.python.org/es/3/library/cmath.html) · la documentación oficial de Python
- [Complex numbers en SymPy](https://docs.sympy.org/latest/modules/functions/elementary.html#complex-functions) · re, im, Abs, arg y conjugate, en inglés
- [A Visual, Intuitive Guide to Imaginary Numbers](https://betterexplained.com/articles/a-visual-intuitive-guide-to-imaginary-numbers/) · el artículo de Kalid Azad sobre i como giro, en inglés

---

# Forma polar, De Moivre y raíces de la unidad

*Un complejo se puede dar por sus coordenadas, como se da una dirección con «tres cuadras al este y cuatro al norte», o por una distancia y un rumbo, como se da con «cinco cuadras hacia el noreste». En esa segunda escritura multiplicar deja de ser una cuenta enredada: se multiplican las distancias y se suman los rumbos. De ahí salen las potencias, las n raíces de cualquier número, el polígono regular de las raíces de la unidad y la notación e^(iθ). Es el último capítulo del curso: con él, la recta de los naturales termina en un plano donde toda ecuación polinómica tiene solución.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/11-forma-polar.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Módulo y argumento: la forma polar o trigonométrica

Para llegar a una dirección hay dos maneras de dar la ruta. Una dice «tres cuadras al este y cuatro al norte». La otra dice «cinco cuadras, mirando hacia el noreste, un poco más al norte que al este». Las dos señalan el mismo punto. La primera es la forma **cartesiana**: dos medidas sobre dos ejes perpendiculares, como la forma $a + bi$ del [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html). La segunda es la forma **polar** (*polar form*): una distancia y un ángulo. Los radares, los GPS que dan «rumbo y distancia» y los giros de un videojuego piensan casi siempre así.

> **Imagínalo así.** Piensa en una brújula con una regla pegada. Para ubicar un punto no hace falta una cuadrícula: se gira la aguja hasta apuntarle y se lee cuánto hay que estirar la regla. El ángulo de la aguja es el **argumento** y el largo de la regla es el **módulo**. Con la cuadrícula, sumar es fácil (se suman las coordenadas). Con la brújula, lo fácil será multiplicar.

Para medir el ángulo hace falta una unidad. Los grados dividen la vuelta en 360 partes. El **radián** (*radian*) la mide con la longitud de arco: en el círculo de radio 1, un ángulo de $\theta$ radianes abarca un arco de longitud $\theta$. Como el círculo mide $2\pi$, la vuelta completa son $2\pi$ radianes y media vuelta, $\pi$: $180^\circ = \pi$ rad, $90^\circ = \pi/2$, $60^\circ = \pi/3$, $45^\circ = \pi/4$. En el curso los ángulos van en radianes, con los grados a un lado cuando ayudan.

El **coseno** y el **seno** (*cosine*, *sine*) de un ángulo agudo son razones de un triángulo rectángulo: $\cos\theta$ es el cateto adyacente sobre la hipotenusa y $\operatorname{sen}\theta$ el opuesto sobre la hipotenusa. Para cualquier ángulo se leen en el círculo de radio 1: el punto que está a un ángulo $\theta$ del eje real positivo tiene coordenadas $(\cos\theta,\ \operatorname{sen}\theta)$. De ahí salen $\cos^2\theta + \operatorname{sen}^2\theta = 1$ y que ambos se repiten cada $2\pi$. Su estudio como funciones (gráficas, periodicidad, límites, series) es de [Funciones](https://aaramirez.github.io/mate-funciones/temario.html); aquí solo se necesitan como razones y las fórmulas de suma de ángulos, que se citan donde hacen falta.

**Definición 11.1** (módulo, argumento y forma polar). Sea $z = a + bi \ne 0$ y $r = |z| = \sqrt{a^2 + b^2}$. Un **argumento** (*argument*) de $z$ es cualquier número real $\theta$ que cumpla

$$
\cos\theta = \frac{a}{r}, \qquad \operatorname{sen}\theta = \frac{b}{r}.\tag{11.1}
$$

Entonces $a = r\cos\theta$, $b = r\operatorname{sen}\theta$ y

$$
z = r\,(\cos\theta + i\operatorname{sen}\theta).\tag{11.2}
$$

Esta es la **forma polar** o **trigonométrica** de $z$, y $r$ es su módulo. El número $0$ tiene módulo $0$ y ningún argumento. El argumento que está en el intervalo $(-\pi, \pi]$ es el **argumento principal** (*principal argument*), $\operatorname{Arg} z$.

Que existe un $\theta$ se ve en el círculo: el punto $(a/r,\ b/r)$ tiene distancia $1$ al origen, así que está en el círculo unidad y le corresponde un ángulo. Y como el seno y el coseno se repiten cada vuelta, un número tiene **infinitos** argumentos: $\theta$, $\theta + 2\pi$, $\theta - 2\pi$, … Pero el principal es uno solo. Eso se resume en una proposición.

**Proposición 11.2** (la forma polar es única salvo vueltas). Si $r, r' > 0$, entonces $r(\cos\theta + i\operatorname{sen}\theta) = r'(\cos\theta' + i\operatorname{sen}\theta')$ si y solo si $r = r'$ y $\theta - \theta'$ es un múltiplo entero de $2\pi$.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-unicidad-polar).** El módulo de $\cos\theta + i\operatorname{sen}\theta$ es $\sqrt{\cos^2\theta + \operatorname{sen}^2\theta} = 1$, así que el módulo del primer número es $r$ y el del segundo, $r'$. Si los números son iguales, también sus módulos: $r = r'$. Dividiendo entre $r$ quedan iguales el coseno y el seno de los dos ángulos, es decir, el mismo punto del círculo, y dos ángulos llevan al mismo punto solo si difieren en un número entero de vueltas. El recíproco es inmediato. $\blacksquare$

∎

*Diagrama: **Un complejo con distancia y ángulo.** El punto $z = 3 + 4i$ en el plano, con la flecha desde el origen de longitud $r = |z| = 5$ y el ángulo $\theta \approx 53{,}13^\circ$ marcado con un arco desde el eje real positivo. El triángulo rectángulo tiene el cateto $a = r\cos\theta$ sobre el eje real, el cateto $b = r\operatorname{sen}\theta$ en vertical y la hipotenusa $r$. A la derecha, las fórmulas: $r = \sqrt{a^2 + b^2}$, $\cos\theta = a/r$, $\operatorname{sen}\theta = b/r$ y $z = r(\cos\theta + i\operatorname{sen}\theta)$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-1))

Ejemplos. $1 + i$ tiene $r = \sqrt2$ y ángulo $\pi/4$, así que $1 + i = \sqrt2\,(\cos\tfrac\pi4 + i\operatorname{sen}\tfrac\pi4)$. El número $-1$ tiene $r = 1$ y $\operatorname{Arg}(-1) = \pi$: $-1 = \cos\pi + i\operatorname{sen}\pi$. Y $-2i = 2\,(\cos(-\tfrac\pi2) + i\operatorname{sen}(-\tfrac\pi2))$. El caso general $3 + 4i$ tiene $r = 5$ y $\theta = \arctan\tfrac43 \approx 0{,}9273$ rad, unos $53{,}13^\circ$.

Contraejemplo, el error más frecuente: tomar siempre $\theta = \arctan(b/a)$. La arcotangente solo devuelve ángulos entre $-\pi/2$ y $\pi/2$, es decir, del primer y cuarto cuadrante. Para $-1 + i$ da $\arctan(-1) = -\pi/4$, que es el ángulo de $1 - i$, el punto opuesto. El argumento correcto de $-1 + i$ es $3\pi/4$: hay que sumar o restar $\pi$ cuando $a < 0$. Los lenguajes de programación resuelven esto con la función de **dos** argumentos `atan2(b, a)`, que mira los dos signos y devuelve justamente $\operatorname{Arg} z$; en Python, `cmath.phase(z)` hace lo mismo.

*Diagrama: **Los cuatro cuadrantes y la arcotangente.** A la izquierda, el plano con cuatro puntos, $1 + i$, $-1 + i$, $-1 - i$ y $1 - i$, con sus ángulos $45^\circ$, $135^\circ$, $-135^\circ$ y $-45^\circ$. A la derecha, una tabla con tres columnas: $\arctan(b/a)$, que da $45^\circ$ o $-45^\circ$ en los cuatro casos; el argumento correcto; y la corrección que hay que hacer: ninguna en los cuadrantes primero y cuarto, $+180^\circ$ en el segundo y $-180^\circ$ en el tercero. Debajo, una nota: sobre el eje real negativo, $\operatorname{Arg}(-1) = \pi$ y no $-\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-2))

El intervalo $(-\pi, \pi]$ es abierto a la izquierda y cerrado a la derecha por una razón: el eje real negativo tiene que recibir **un** valor, y se elige $\pi$. Un punto apenas por encima del eje real negativo tiene argumento casi $\pi$; uno apenas por debajo, casi $-\pi$. Al cruzar ese eje, $\operatorname{Arg} z$ **salta** casi $2\pi$, aunque el punto se mueva muy poco. No es un defecto del plano: es un precio de elegir un solo ángulo para cada punto, y volverá cuando se hable de raíces.

> **Laboratorio interactivo: De cartesiana a polar: arrastra z y mira r, θ y el salto del argumento**
>
> Arrastra $z$ en el plano o usa los deslizadores de $\operatorname{Re} z$ e $\operatorname{Im} z$. El plano dibuja la flecha de longitud $r$, el arco del ángulo y el triángulo rectángulo con sus catetos; la lectura da $r$, $\operatorname{Arg} z$ en grados y en radianes, y compara con $\arctan(b/a)$ para que veas cuándo hay que corregir. Abajo, la gráfica del argumento cuando $z$ da una vuelta completa desde donde está: $\operatorname{Arg} z$ en verde, que salta, y el ángulo continuo en gris punteado, que no. El botón «Dar la vuelta al círculo» mueve $z$ por esa gráfica, y el otro lo pone justo encima del eje real negativo, donde el salto está a un paso.
>
> Arrastra z en el plano. Abajo, la gráfica del argumento al dar una vuelta completa desde la posición de z, con la marca en el punto donde está ahora.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-lab-3

### Práctica (en el navegador): Mira el módulo y el ángulo con GeoGebra

Entra a GeoGebra Clásico (https://www.geogebra.org/classic, gratuito y sin registro). En la barra de entrada escribe `Z = (-1, 1)`. GeoGebra dibuja el punto $Z = -1 + i$ en el plano. Escribe `r = sqrt(x(Z)^2 + y(Z)^2)` y `ang = atan2(y(Z), x(Z))`: son el módulo y el argumento principal, este último en radianes. Después arrastra el punto $Z$ por los cuatro cuadrantes y mira cómo cambian los dos números.

**Qué observar:** `r` es siempre la distancia al origen y `ang` es el argumento principal, entre $-\pi$ y $\pi$. En $(-1, 1)$ da $2{,}356 = 3\pi/4$, no $-\pi/4$ (que es lo que daría `atan(y(Z) / x(Z))`, la arcotangente sola). Al cruzar el eje horizontal negativo, `ang` pasa de cerca de $\pi \approx 3{,}14$ a cerca de $-\pi$.

## Multiplicar es sumar ángulos y multiplicar módulos

El [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html) dejó una promesa: multiplicar un complejo por otro estira y gira, y la forma polar dirá exactamente cuánto de cada cosa. La respuesta es de las más limpias de las matemáticas.

**Teorema 11.3** (el producto en forma polar). Si $z = r(\cos\alpha + i\operatorname{sen}\alpha)$ y $w = s(\cos\beta + i\operatorname{sen}\beta)$, entonces

$$
zw = rs\,\big(\cos(\alpha + \beta) + i\operatorname{sen}(\alpha + \beta)\big).\tag{11.3}
$$

Es decir, $|zw| = |z|\,|w|$ y un argumento de $zw$ es $\alpha + \beta$: **los módulos se multiplican y los ángulos se suman**.

La idea de la demostración: al multiplicar los dos paréntesis aparecen exactamente los productos de senos y cosenos de las fórmulas de la suma de ángulos.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-producto).** Se multiplica distribuyendo, con $i^2 = -1$:

$$
zw = rs\big[(\cos\alpha\cos\beta - \operatorname{sen}\alpha\operatorname{sen}\beta) + i(\cos\alpha\operatorname{sen}\beta + \operatorname{sen}\alpha\cos\beta)\big].
$$

Las fórmulas de la suma de ángulos de la trigonometría dicen que el primer paréntesis es $\cos(\alpha + \beta)$ y el segundo, $\operatorname{sen}(\alpha + \beta)$. $\blacksquare$

∎

*Diagrama: **Por qué el producto gira y estira.** El plano con $z$ de módulo $1{,}5$ y ángulo $50^\circ$, $w$ de módulo $2$ y ángulo $30^\circ$, y su producto $zw$ de módulo $3$ y ángulo $80^\circ$. Dos triángulos punteados son semejantes: el de vértices $0$, $1$ y $w$, y el de vértices $0$, $z$ y $zw$. El segundo es el primero girado el ángulo de $z$ y estirado $|z|$ veces. Los arcos marcan $50^\circ$, $+30^\circ$ y el total $80^\circ$. A la derecha, las dos reglas: $1{,}5 \cdot 2 = 3$ y $50^\circ + 30^\circ = 80^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-3))

La demostración tiene una lectura geométrica. Multiplicar todo el plano por $z$ lleva el $1$ al punto $z$ y el punto $w$ al punto $zw$. Como el producto por $z$ conserva las proporciones, el triángulo $0, 1, w$ se convierte en el triángulo $0, z, zw$, semejante al primero. Por eso la razón entre los lados es $|z|$ y el ángulo en el origen se repite. Multiplicar por $z$ es una **semejanza** (*similarity*): gira un ángulo $\operatorname{Arg} z$ y estira $|z|$ veces. Es la explicación de por qué $i$ gira un cuarto de vuelta ($|i| = 1$, $\operatorname{Arg} i = \pi/2$), por qué un real positivo solo estira y por qué uno negativo gira media vuelta y estira. Caspar Wessel, el agrimensor que dibujó por primera vez el plano complejo, ya definía así el producto de segmentos dirigidos en su trabajo de 1797.

**Ejemplo 11.4** (el coseno de 75°, sin calculadora). Sean $z = 1 + i = \sqrt2\,(\cos 45^\circ + i\operatorname{sen} 45^\circ)$ y $w = \sqrt3 + i = 2\,(\cos 30^\circ + i\operatorname{sen} 30^\circ)$. El teorema dice que $zw$ tiene módulo $2\sqrt2$ y ángulo $75^\circ$. Por otro lado, multiplicando en forma binómica, $zw = (\sqrt3 - 1) + (\sqrt3 + 1)i$. Comparando, $2\sqrt2\cos 75^\circ = \sqrt3 - 1$, y entonces

$$
\cos 75^\circ = \frac{\sqrt3 - 1}{2\sqrt2} = \frac{\sqrt6 - \sqrt2}{4} \approx 0{,}2588.
$$

La misma cuenta da $\operatorname{sen} 75^\circ = (\sqrt6 + \sqrt2)/4$. Comprobación del módulo: $(\sqrt3 - 1)^2 + (\sqrt3 + 1)^2 = 8 = (2\sqrt2)^2$.

El producto se lleva bien con el inverso y el cociente.

**Corolario 11.5** (cociente e inverso en forma polar). Si $w = s(\cos\beta + i\operatorname{sen}\beta) \ne 0$, entonces

$$
\frac zw = \frac rs\,\big(\cos(\alpha - \beta) + i\operatorname{sen}(\alpha - \beta)\big), \qquad \frac1w = \frac1s\,\big(\cos(-\beta) + i\operatorname{sen}(-\beta)\big).
$$

**Demostración · [Corolario 11.5](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-cociente).** Sea $q$ el número del lado derecho de la primera igualdad. Por el [Teorema 11.3](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-producto), $q\,w = r(\cos\alpha + i\operatorname{sen}\alpha) = z$. Como $w \ne 0$ tiene inverso, $q = z\,w^{-1} = z/w$. La segunda fórmula es la primera con $z = 1$, que tiene $r = 1$ y $\alpha = 0$. $\blacksquare$

∎

Cuidado con una trampa. El teorema dice que $\alpha + \beta$ **es un** argumento de $zw$, no que sea el argumento principal. Si la suma se sale de $(-\pi, \pi]$, hay que restarle o sumarle una vuelta. Por ejemplo, $-1 + i$ tiene argumento principal $3\pi/4$, y su cuadrado es $(-1 + i)^2 = -2i$, cuyo argumento principal es $-\pi/2$: la suma $3\pi/4 + 3\pi/4 = 3\pi/2$ es un argumento válido, y $3\pi/2 - 2\pi = -\pi/2$ es el principal. En símbolos, $\operatorname{Arg}(zw) = \operatorname{Arg} z + \operatorname{Arg} w - 2\pi m$ con $m \in \{-1, 0, 1\}$.

> **Laboratorio interactivo: Multiplicar es girar: arrastra z y w y mira cómo z·w rota y se estira; sube la potencia y mira la espiral**
>
> Arrastra $z$ y $w$ en el plano de la izquierda, o usa los deslizadores. A la derecha, el plano del resultado con $z$, $w$ y $zw$ y los arcos de los ángulos: el ángulo de $z$, el de $w$ puesto a continuación y el total. La lectura compara $|z|\,|w|$ con $|zw|$ y $\operatorname{Arg} z + \operatorname{Arg} w$ con $\operatorname{Arg}(zw)$, y avisa cuando la suma se sale de $(-180^\circ, 180^\circ]$ y hay que restarle una vuelta. Con $w = i$, el producto gira un cuarto de vuelta; con $w$ real positivo, solo estira. El botón «Potencias zⁿ» cambia a $z, z^2, \dots, z^n$: sube $n$ con $|z| > 1$, con $|z| = 1$ y con $|z| < 1$, y mira la espiral.
>
> Arrastra z o w en el plano de la izquierda; se ajustan a pasos de 0,25.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-lab-1

## La fórmula de De Moivre y las potencias

Si el producto suma ángulos, la potencia, que es un producto repetido, **multiplica** el ángulo. Es la **fórmula de De Moivre** (*De Moivre's formula*). Abraham de Moivre, matemático francés exiliado en Londres, trabajó con expresiones equivalentes en 1707 y 1722, pero nunca la escribió en esta forma; la forma actual es de Euler, de 1748.

**Teorema 11.6** (fórmula de De Moivre). Para todo $\theta \in \mathbb{R}$ y todo $n \in \mathbb{N}$,

$$
(\cos\theta + i\operatorname{sen}\theta)^n = \cos n\theta + i\operatorname{sen} n\theta.\tag{11.4}
$$

En general, si $z = r(\cos\theta + i\operatorname{sen}\theta)$, entonces $z^n = r^n(\cos n\theta + i\operatorname{sen} n\theta)$.

La idea de la demostración: se pasa de $n$ a $n + 1$ multiplicando una vez más, y esa multiplicación suma un ángulo $\theta$ al ángulo que ya hay.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-moivre).** Por inducción sobre $n$, como en el [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html). Para $n = 0$ los dos lados valen $1$, y para $n = 1$ es una identidad. Si vale para $n$, entonces, por el [Teorema 11.3](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-producto),

$$
(\cos\theta + i\operatorname{sen}\theta)^{n+1} = (\cos n\theta + i\operatorname{sen} n\theta)(\cos\theta + i\operatorname{sen}\theta) = \cos(n+1)\theta + i\operatorname{sen}(n+1)\theta.
$$

La segunda forma sale de la primera sacando $r^n$: $z^n = r^n(\cos\theta + i\operatorname{sen}\theta)^n$. $\blacksquare$

∎

Con el [Corolario 11.5](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-cociente), la fórmula también vale para exponentes enteros negativos: $z^{-n} = r^{-n}(\cos(-n\theta) + i\operatorname{sen}(-n\theta))$.

**Ejemplo 11.7** ((1 + i) elevado a 20). Con $1 + i = \sqrt2\,(\cos\tfrac\pi4 + i\operatorname{sen}\tfrac\pi4)$,

$$
(1 + i)^{20} = (\sqrt2)^{20}\Big(\cos\tfrac{20\pi}4 + i\operatorname{sen}\tfrac{20\pi}4\Big) = 2^{10}(\cos 5\pi + i\operatorname{sen} 5\pi) = -1024.
$$

Sin la forma polar habría que hacer veinte productos. Comprobación con la forma binómica: $(1 + i)^2 = 2i$, y $(2i)^{10} = 2^{10}\,i^{10} = 1024 \cdot (-1)$.

Dos formas de ver la fórmula. Si $|z| = 1$, elevar a la $n$ lleva el punto a un ángulo $n$ veces mayor, y los puntos $z, z^2, z^3, \dots$ van saltando por el círculo de a $\theta$. Si $\theta$ es un múltiplo racional de $2\pi$, la lista vuelve al $1$ y se repite, y de eso se trata la sección de las raíces de la unidad. Si $|z| \ne 1$, cada potencia además estira por $|z|$: la lista dibuja una **espiral**.

*Diagrama: **Las potencias de $z$ con ángulo de $30^\circ$ y tres módulos distintos.** Tres paneles, cada uno con $1, z, z^2, z^3, \dots$ unidos por una poligonal. A la izquierda, $|z| = 1{,}15 > 1$: la espiral se aleja del origen. Al centro, $|z| = 1$: las doce primeras potencias son los vértices de un dodecágono regular en el círculo unidad y $z^{12} = 1$. A la derecha, $|z| = 0{,}85 < 1$: la espiral se acerca al origen. Cada panel tiene su escala.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-4))

La fórmula de De Moivre es también una calculadora de identidades. Desarrollando el lado izquierdo de [(11.4)](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#eq:c11-moivre) con el binomio de Newton y separando la parte real de la imaginaria, el lado derecho entrega $\cos n\theta$ y $\operatorname{sen} n\theta$ como polinomios en $\cos\theta$ y $\operatorname{sen}\theta$.

**Ejemplo 11.8** (el coseno y el seno del ángulo triple). Con $c = \cos\theta$ y $s = \operatorname{sen}\theta$, el desarrollo es $(c + is)^3 = c^3 + 3c^2 s\,i + 3c\,s^2 i^2 + s^3 i^3 = (c^3 - 3c\,s^2) + (3c^2 s - s^3)\,i$. Igualando partes reales e imaginarias con $\cos 3\theta + i\operatorname{sen} 3\theta$:

$$
\cos 3\theta = c^3 - 3c\,s^2, \qquad \operatorname{sen} 3\theta = 3c^2 s - s^3.
$$

Con $s^2 = 1 - c^2$ salen las versiones conocidas: $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$ y $\operatorname{sen} 3\theta = 3\operatorname{sen}\theta - 4\operatorname{sen}^3\theta$. Comprobación con $\theta = 60^\circ$: $\cos 180^\circ = 4 \cdot \tfrac18 - 3 \cdot \tfrac12 = -1$.

> **Laboratorio interactivo: De Moivre como calculadora: elige n, desarrolla (cos θ + i sen θ)ⁿ y mira salir las fórmulas de cos nθ y sen nθ**
>
> Elige $n$ de 1 a 8 y el ángulo $\theta$ con los deslizadores. El círculo unidad muestra el punto de ángulo $\theta$, el de ángulo $n\theta$ y las potencias intermedias. La lectura desarrolla el binomio, separa lo real de lo imaginario (con $i^2 = -1$, $i^3 = -i$, $i^4 = 1$) y escribe $\cos n\theta$ y $\operatorname{sen} n\theta$ primero con senos y cosenos mezclados y después, usando $\operatorname{sen}^2\theta = 1 - \cos^2\theta$, como polinomio en $\cos\theta$. Al final compara los dos lados con números: el valor de $\cos n\theta$ y el de la fórmula coinciden. Con $n = 3$ aparecen las fórmulas del ejemplo; con $n = 4$ y $n = 5$, las que nadie recuerda.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-lab-4

## Raíces n-ésimas de un complejo

Una **raíz n-ésima** (*n-th root*) de $z$ es un número $w$ con $w^n = z$. En los reales positivos hay una sola raíz positiva ([Teorema 7.14](https://aaramirez.github.io/mate-numeros/07-supremo.html.html#c07-raices)). En los complejos la situación es otra, y es justo la que el [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html) prometió resolver: las dos raíces cuadradas de $-1$, las tres raíces cúbicas de $2 + 11i$. La fórmula de De Moivre las encuentra todas: si $w^n = z$, el módulo de $w$ es la raíz $n$-ésima real de $|z|$ y el ángulo de $w$ es una $n$-ésima parte de un ángulo de $z$. Como $z$ tiene infinitos ángulos, hay varios candidatos, y resultan ser exactamente $n$.

**Teorema 11.9** (las n raíces n-ésimas). Sea $z = r(\cos\theta + i\operatorname{sen}\theta) \ne 0$ y $n \ge 1$. Entonces $z$ tiene exactamente $n$ raíces $n$-ésimas distintas:

$$
w_k = \sqrt[n]{r}\,\Big(\cos\frac{\theta + 2\pi k}{n} + i\operatorname{sen}\frac{\theta + 2\pi k}{n}\Big), \qquad k = 0, 1, \dots, n - 1,\tag{11.5}
$$

donde $\sqrt[n]r > 0$ es la raíz real. Están en el círculo de radio $\sqrt[n]r$, separadas por un ángulo de $2\pi/n$: son los vértices de un polígono regular de $n$ lados.

La idea de la demostración: elevar $w_k$ a la $n$ da $z$ por De Moivre; los $n$ ángulos son distintos porque difieren en menos de una vuelta; y no hay más, porque cualquier raíz tiene que tener ese módulo y un ángulo de esa forma.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raices).** *Cada $w_k$ es raíz.* Por De Moivre, $w_k^n = r\,(\cos(\theta + 2\pi k) + i\operatorname{sen}(\theta + 2\pi k)) = r(\cos\theta + i\operatorname{sen}\theta) = z$, porque sumar $2\pi k$ no cambia el seno ni el coseno.

*Son distintas.* Si $w_j = w_k$ con $0 \le j < k \le n - 1$, por la [Proposición 11.2](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-unicidad-polar) los ángulos difieren en un múltiplo de $2\pi$: $\frac{2\pi(k - j)}{n} = 2\pi m$, es decir, $k - j = nm$. Pero $0 < k - j < n$, y no hay múltiplos de $n$ entre $0$ y $n$.

*No hay más.* Sea $w = \rho(\cos\varphi + i\operatorname{sen}\varphi)$ con $w^n = z$. Por De Moivre, $\rho^n(\cos n\varphi + i\operatorname{sen} n\varphi) = r(\cos\theta + i\operatorname{sen}\theta)$. La [Proposición 11.2](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-unicidad-polar) da $\rho^n = r$, de donde $\rho = \sqrt[n]r$ por la unicidad de la raíz real positiva, y $n\varphi = \theta + 2\pi m$ para algún entero $m$. Se divide $m$ entre $n$: $m = qn + k$ con $0 \le k < n$, y queda $\varphi = \frac{\theta + 2\pi k}{n} + 2\pi q$, que es el ángulo de $w_k$ más $q$ vueltas. Entonces $w = w_k$. $\blacksquare$

∎

*Diagrama: **Las raíces cúbicas de $-8$ en cuatro pasos.** Cuatro cajas de izquierda a derecha: el número $z = -8$; su forma polar, con $r = 8$ y $\theta = \pi$; el módulo de las raíces, $\sqrt[3]8 = 2$, y sus ángulos $(\pi + 2\pi k)/3$ para $k = 0, 1, 2$, que son $60^\circ$, $180^\circ$ y $300^\circ$; y de vuelta a la forma binómica: $1 + \sqrt3\,i$, $-2$ y $1 - \sqrt3\,i$. Abajo a la izquierda, la comprobación de que el cubo de cada una es $-8$; abajo a la derecha, las tres raíces como vértices de un triángulo equilátero en el círculo de radio $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-5))

**Ejemplo 11.10** (las tres raíces cúbicas de 2 + 11i). El [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html) usó, sin demostrarlo, que $2 + 11i$ tiene tres raíces cúbicas. El módulo es $\sqrt{4 + 121} = \sqrt{125} = 5\sqrt5$, así que las raíces tienen módulo $\sqrt[6]{125} = \sqrt5$, que es justo el módulo de $2 + i$. El argumento de $2 + 11i$ es $\arctan\tfrac{11}{2} \approx 79{,}7^\circ$, un tercio es $26{,}57^\circ$, y ese es el ángulo de $2 + i$: la raíz $w_0$ es el número que Bombelli adivinó. Las otras dos se obtienen girando $120^\circ$ y $240^\circ$, es decir, multiplicando por $\omega = -\tfrac12 + \tfrac{\sqrt3}{2}i$ y por $\omega^2 = -\tfrac12 - \tfrac{\sqrt3}{2}i$:

$$
(2 + i)\,\omega \approx -1{,}866 + 1{,}232\,i, \qquad (2 + i)\,\omega^2 \approx -0{,}134 - 2{,}232\,i.
$$

Con el esquema de Cardano del capítulo anterior ($x = u + v$ con $uv = p/3 = 5$), a cada raíz cúbica $u$ le toca $v = 5/u$. Para $u = (2 + i)\omega$ resulta $v = (2 - i)\bar\omega$, el conjugado de $u$, y $u + v = 2\operatorname{Re}u = -2 - \sqrt3$. Para $u = (2 + i)\omega^2$ sale $u + v = 2\operatorname{Re}u = -2 + \sqrt3$. Son las otras dos raíces reales de $x^3 = 15x + 4$, que el ejemplo del capítulo anterior encontró dividiendo: la fórmula de Cardano las da todas, pasando por los complejos.

Las raíces de un número real positivo $z$ siguen el mismo reparto: una es la raíz real de siempre, $w_0$, y las otras $n - 1$ son sus giros de $2\pi/n$. Para $z = 1$ son las de la sección siguiente. Para $z = -1$ y $n = 2$ salen $i$ y $-i$, y con eso queda cerrado el problema de la raíz de $-1$ que dejó el [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html).

La palabra «la raíz» es peligrosa en los complejos, porque hay $n$. Para escribir una de ellas con símbolo hay que **elegir**: la **raíz principal** (*principal root*) es $w_0$, la que usa el argumento principal, y se escribe $\sqrt[n]{z}$ solo con esa convención. Con ella, $\sqrt{-1} = i$ y $\sqrt{-4} = 2i$. Pero la elección tiene un costo, que explica el disparate del capítulo anterior.

**Proposición 11.11** (cuándo vale √z·√w = √(zw)). Para $z, w \ne 0$ y con raíces cuadradas principales, $\sqrt z\,\sqrt w = \sqrt{zw}$ si $-\pi < \operatorname{Arg} z + \operatorname{Arg} w \le \pi$, y $\sqrt z\,\sqrt w = -\sqrt{zw}$ en caso contrario.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raiz-producto).** Sean $\alpha = \operatorname{Arg} z$ y $\beta = \operatorname{Arg} w$. Por el [Teorema 11.3](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-producto), $\sqrt z\,\sqrt w = \sqrt{rs}\,(\cos\tfrac{\alpha + \beta}2 + i\operatorname{sen}\tfrac{\alpha + \beta}2)$. Si $\alpha + \beta \in (-\pi, \pi]$, ese es el argumento principal de $zw$ y el número es $\sqrt{zw}$. Si no, el argumento principal de $zw$ es $\alpha + \beta \mp 2\pi$, y su mitad difiere de $\frac{\alpha + \beta}2$ en $\mp\pi$: el coseno y el seno cambian de signo. $\blacksquare$

∎

Con $z = w = -1$ la suma de argumentos es $2\pi$, fuera del intervalo: $\sqrt{-1}\,\sqrt{-1} = i \cdot i = -1$ y $\sqrt{(-1)(-1)} = \sqrt1 = 1$, justo el signo contrario. La regla de los reales no desaparece por arte de magia: falla exactamente cuando los argumentos suman más de media vuelta. Por eso el curso escribe $i$ y no $\sqrt{-1}$, y por eso las raíces complejas se dan siempre como la lista completa de $n$ valores.

> **Laboratorio interactivo: Raíces de cualquier z: elige z y n y mira las n raíces repartidas en un círculo de radio |z|^(1/n)**
>
> Elige la parte real y la imaginaria de $z$ (de $-12$ a $12$, de a $0{,}5$) y $n$ de 1 a 12. A la izquierda, $z$ con el círculo de su módulo; a la derecha, las $n$ raíces repartidas en el círculo de radio $|z|^{1/n}$, separadas $360^\circ/n$, con la raíz principal $w_0$ resaltada. La lectura da el radio, el ángulo de arranque, cada raíz en la forma $a + bi$ y su potencia $n$-ésima, que vuelve a dar $z$. Los botones cargan casos: $2 + 11i$ con $n = 3$ (la raíz principal es $2 + i$), $-8$ con $n = 3$, $-1$ con $n = 2$, $1$ con $n = 5$ e $i$ con $n = 4$.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-lab-5

### Práctica (en la terminal): Las raíces de un complejo con NumPy

Vas a calcular con `np.roots` las raíces de $z^n - 1$ y de $z^3 - (2 + 11i)$, y a dibujar los polígonos con Matplotlib. Crea un entorno virtual en una carpeta nueva `polar` e instala las dos bibliotecas.

```
# Windows
mkdir $HOME\polar
cd $HOME\polar
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib

# macOS y Linux
mkdir ~/polar
cd ~/polar
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
```

1. Guarda este programa como `raices.py`. `np.roots` recibe los coeficientes del polinomio, de mayor a menor grado, y devuelve sus raíces complejas.

```
"""Raíces de z^n - 1 y de z^3 - (2 + 11i) con NumPy; dibujo con Matplotlib.

Uso: python raices.py   (guarda raices.png y abre la figura)
"""
import numpy as np
import matplotlib.pyplot as plt

def raices_unidad(n):
    """Raíces de z^n - 1: coeficientes [1, 0, ..., 0, -1]."""
    return np.roots([1] + [0] * (n - 1) + [-1])

ns = (3, 4, 5, 8)
fig, ejes = plt.subplots(1, len(ns), figsize=(12, 3.4))
t = np.linspace(0, 2 * np.pi, 400)
for ax, n in zip(ejes, ns):
    r = raices_unidad(n)
    exactas = np.exp(2j * np.pi * np.arange(n) / n)
    desvio = max(min(abs(r - e)) for e in exactas)
    angulos = np.sort(np.degrees(np.angle(r)))
    print(f"n = {n}: |raíz| entre {abs(r).min():.12f} y {abs(r).max():.12f}")
    print(f"   ángulos (grados): {np.round(angulos, 3)}")
    print(f"   |suma| = {abs(r.sum()):.1e}   producto = {np.prod(r).real:+.6f}   distancia a e^(2πik/n): {desvio:.1e}")
    p = np.append(r[np.argsort(np.angle(r))], r[np.argsort(np.angle(r))][0])
    ax.plot(np.cos(t), np.sin(t), "--", color="gray", lw=1)
    ax.plot(p.real, p.imag, "o-")
    ax.set_title(f"n = {n}")
    ax.set_aspect("equal")
    ax.axhline(0, color="gray", lw=0.5)
    ax.axvline(0, color="gray", lw=0.5)

# Las tres raíces cúbicas de 2 + 11i
c = np.roots([1, 0, 0, -(2 + 11j)])
print("raíces cúbicas de 2 + 11i:", np.round(c, 6))
print("módulo de cada una:", np.round(abs(c), 6), "  sqrt(5) =", round(5 ** 0.5, 6))
print("cada raíz al cubo:", np.round(c ** 3, 6))

# De Moivre: (cos t + i sen t)^n frente a cos nt + i sen nt
theta, n = 0.7, 9
izq = (np.cos(theta) + 1j * np.sin(theta)) ** n
der = np.cos(n * theta) + 1j * np.sin(n * theta)
print("De Moivre, diferencia:", abs(izq - der))

plt.tight_layout()
plt.savefig("raices.png", dpi=130)
plt.show()
```

2. Córrelo:

```
# Windows
python raices.py

# macOS y Linux
python3 raices.py
```

En esta máquina, la salida fue:

```
n = 3: |raíz| entre 1.000000000000 y 1.000000000000
   ángulos (grados): [-120.    0.  120.]
   |suma| = 1.1e-15   producto = +1.000000   distancia a e^(2πik/n): 1.0e-15
n = 4: |raíz| entre 1.000000000000 y 1.000000000000
   ángulos (grados): [-90.   0.  90. 180.]
   |suma| = 4.4e-16   producto = -1.000000   distancia a e^(2πik/n): 5.2e-16
n = 5: |raíz| entre 1.000000000000 y 1.000000000000
   ángulos (grados): [-144.  -72.    0.   72.  144.]
   |suma| = 7.8e-16   producto = +1.000000   distancia a e^(2πik/n): 3.5e-16
n = 8: |raíz| entre 1.000000000000 y 1.000000000000
   ángulos (grados): [-135.  -90.  -45.    0.   45.   90.  135.  180.]
   |suma| = 2.1e-15   producto = -1.000000   distancia a e^(2πik/n): 1.4e-15
raíces cúbicas de 2 + 11i: [-1.866025+1.232051j -0.133975-2.232051j  2.      +1.j      ]
módulo de cada una: [2.236068 2.236068 2.236068]   sqrt(5) = 2.236068
cada raíz al cubo: [2.+11.j 2.+11.j 2.+11.j]
De Moivre, diferencia: 7.065756787731808e-16
```

**Qué observar:** las raíces de $z^n - 1$ tienen módulo 1 y ángulos separados $360^\circ/n$ (para $n = 8$, de $45^\circ$ en $45^\circ$): forman el polígono regular de la figura. La suma da del orden de $10^{-15}$, que es cero salvo el redondeo de la coma flotante del [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html), y el producto es $+1$ para $n$ impar y $-1$ para $n$ par, o sea $(-1)^{n+1}$. Las tres raíces cúbicas de $2 + 11i$ tienen módulo $\sqrt5 \approx 2{,}236$, una de ellas es $2 + i$, y elevadas al cubo dan todas $2 + 11i$: las tres son raíces del mismo número. La fórmula de De Moivre se cumple con una diferencia de $10^{-16}$, otra vez el redondeo. Si pones `n = 7` o `n = 12` en `ns`, el polígono sigue siendo regular.

## Las raíces de la unidad y los polígonos regulares

El caso $z = 1$ merece su propia sección: es el más simétrico y el que más se usa. Las soluciones de $z^n = 1$ se llaman **raíces n-ésimas de la unidad** (*n-th roots of unity*). Como $1 = \cos 0 + i\operatorname{sen} 0$, el [Teorema 11.9](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raices) las da todas con $r = 1$ y $\theta = 0$.

**Teorema 11.12** (raíces de la unidad). Sea $\omega = \cos\frac{2\pi}n + i\operatorname{sen}\frac{2\pi}n$. Las soluciones de $z^n = 1$ son exactamente

$$
1,\ \omega,\ \omega^2,\ \dots,\ \omega^{n-1}, \qquad \omega^k = \cos\frac{2\pi k}n + i\operatorname{sen}\frac{2\pi k}n.
$$

Son los vértices de un polígono regular de $n$ lados inscrito en el círculo unidad, con un vértice en $1$. El producto de dos de ellas es otra de ellas: $\omega^j\omega^k = \omega^{(j+k) \bmod n}$.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-unidad).** Es el [Teorema 11.9](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raices) con $r = 1$ y $\theta = 0$, escrito con De Moivre: $\omega^k = \cos\frac{2\pi k}n + i\operatorname{sen}\frac{2\pi k}n$. Para el producto, $\omega^j\omega^k = \omega^{j+k}$ y, como $\omega^n = 1$, se pueden quitar las vueltas completas: $\omega^{j+k} = \omega^{(j+k) \bmod n}$. $\blacksquare$

∎

La última fórmula es la aritmética del reloj de los enteros módulo $n$, que se estudia en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html): multiplicar raíces de la unidad es sumar sus posiciones, y las posiciones se leen en un reloj de $n$ horas.

*Diagrama: **Los polígonos de las raíces de la unidad para $n = 3, 4, 5$ y $6$.** Cuatro paneles con el círculo unidad y el polígono regular cuyos vértices son las raíces, todos con el vértice $1$ resaltado a la derecha. El triángulo tiene $120^\circ$ entre vértices, con $\omega = -\tfrac12 + \tfrac{\sqrt3}2 i$; el cuadrado, $90^\circ$ y $\omega = i$; el pentágono, $72^\circ$; el hexágono, $60^\circ$ y $\omega = \tfrac12 + \tfrac{\sqrt3}2 i$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-6))

Para $n = 2$ salen $\pm 1$. Para $n = 4$ salen $1, i, -1, -i$, las de la [figura del capítulo anterior](https://aaramirez.github.io/mate-numeros/10-complejos.html). Para $n = 3$, $1$ y $\omega, \omega^2 = -\tfrac12 \pm \tfrac{\sqrt3}2 i$, que son las que aparecían en el cálculo con Cardano. Una propiedad de todas es que están **equilibradas**.

**Proposición 11.13** (las raíces de la unidad suman cero). Si $n \ge 2$, entonces $1 + \omega + \omega^2 + \dots + \omega^{n-1} = 0$.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-suma-cero).** Sea $S$ la suma. Multiplicando por $\omega$ se corre cada término: $\omega S = \omega + \omega^2 + \dots + \omega^{n-1} + \omega^n = S - 1 + \omega^n = S$, porque $\omega^n = 1$. Entonces $(\omega - 1)S = 0$, y como $\omega \ne 1$ cuando $n \ge 2$, el producto de números complejos solo es cero si un factor lo es: $S = 0$. $\blacksquare$

∎

Hay una forma geométrica de verlo: si se ponen las $n$ flechas del origen a las raíces una a continuación de la otra, cada una girada $2\pi/n$ respecto de la anterior, forman un polígono regular que se cierra. Se vuelve al punto de partida, y la suma, que es el desplazamiento total, es cero. En términos físicos, el centro de masa de las $n$ raíces es el origen.

*Diagrama: **Por qué suman cero, para $n = 5$.** A la izquierda, las cinco raíces quintas de la unidad, $1, \omega, \omega^2, \omega^3, \omega^4$, como puntos del círculo unidad. A la derecha, las cinco flechas puestas una a continuación de la otra, cada una girada $72^\circ$ respecto de la anterior: forman un pentágono regular que se cierra. Arriba, la igualdad $1 + \omega + \omega^2 + \omega^3 + \omega^4 = 0$. Abajo, el argumento algebraico: $(\omega - 1)(1 + \omega + \dots + \omega^4) = \omega^5 - 1 = 0$ y $\omega - 1 \ne 0$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-7))

**Ejemplo 11.14** (el coseno de 72°, exacto). La suma cero con $n = 5$ da el valor exacto de $\cos 72^\circ$. Agrupando por conjugados, $\omega + \omega^4 = 2\cos 72^\circ$ y $\omega^2 + \omega^3 = 2\cos 144^\circ$, así que $1 + 2\cos 72^\circ + 2\cos 144^\circ = 0$. Como $144^\circ = 2 \cdot 72^\circ$ y De Moivre con $n = 2$ da $\cos 2\theta = 2\cos^2\theta - 1$, con $x = \cos 72^\circ$ queda $1 + 2x + 2(2x^2 - 1) = 0$, es decir, $4x^2 + 2x - 1 = 0$. Como $x > 0$,

$$
\cos 72^\circ = \cos\frac{2\pi}5 = \frac{\sqrt5 - 1}4 \approx 0{,}309.
$$

Es la **razón áurea** (*golden ratio*) disfrazada: $\tfrac{\sqrt5 - 1}4 = \tfrac1{2\varphi}$ con $\varphi = \tfrac{1 + \sqrt5}2$. Con regla y compás se dibujan los números que se escriben con sumas, productos, cocientes y raíces cuadradas, y por eso el pentágono, cuyo coseno solo lleva una raíz cuadrada, se puede construir. Gauss, siendo estudiante, descubrió en 1796 que el polígono de 17 lados también, y lo publicó en las *Disquisitiones Arithmeticae* (1801).

No todas las raíces de la unidad son iguales. $\omega$ genera todas las demás con sus potencias, pero hay otras que no: si $n = 6$, las potencias de $\omega^2$ son $1, \omega^2, \omega^4$ y vuelven al $1$ después de 3 pasos, sin tocar el resto. Una raíz es **primitiva** (*primitive root of unity*) si sus potencias recorren las $n$ raíces. Resulta que $\omega^k$ es primitiva exactamente cuando $k$ y $n$ no tienen divisores comunes (cuando el **máximo común divisor**, *greatest common divisor*, es 1): un salto de $k$ posiciones en un reloj de $n$ horas pasa por todas solo en ese caso. La cantidad de primitivas es el número de enteros entre $1$ y $n$ primos con $n$, la **función $\varphi$ de Euler** (*Euler's totient function*). El laboratorio la cuenta.

> **Laboratorio interactivo: Raíces de la unidad: mueve n y mira el polígono regular inscrito en el círculo**
>
> Mueve $n$ de 1 a 24 con el deslizador. El plano muestra las $n$ raíces $n$-ésimas de la unidad como vértices del polígono regular, con el $1$ resaltado. La lectura da el ángulo entre vértices, $\omega$ en forma $a + bi$ (con la forma exacta cuando es corta, como $n = 3, 4, 6$), la suma de las $n$ raíces y su producto. Activa «Dibujar los saltos» y mueve $k$: el recorrido $1 \to \omega^k \to \omega^{2k} \to \dots$ dibuja polígonos o estrellas, y la lectura dice cuántos saltos tarda en volver al 1 y si $\omega^k$ es primitiva.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-lab-2

Hay una última pieza, que dice que las raíces de la unidad son **todas** las que necesita el polinomio $z^n - 1$.

**Corolario 11.15** (la factorización de zⁿ − 1). $z^n - 1 = (z - 1)(z - \omega)(z - \omega^2)\cdots(z - \omega^{n-1})$.

**Demostración · [Corolario 11.15](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-factorizacion-unidad).** La diferencia $D(z) = (z^n - 1) - \prod_k (z - \omega^k)$ tiene grado menor que $n$, porque en los dos polinomios el término de mayor grado es $z^n$ y se cancela. Pero $D$ se anula en las $n$ raíces $\omega^k$, que son distintas. Un polinomio no nulo de grado $d$ sobre un cuerpo tiene a lo sumo $d$ raíces (se prueba dividiendo por $z - c$ cada vez que $c$ es raíz, y se ve en [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html)), así que $D$ es el polinomio cero. $\blacksquare$

∎

> **En la práctica.** **La transformada de Fourier discreta y su versión rápida.** Para analizar una señal de $N$ muestras (un sonido, una fila de píxeles, una señal de radio), la **transformada discreta de Fourier** (*discrete Fourier transform*, DFT) la compara con $N$ ondas de frecuencias distintas, y esa comparación es una suma con los números $\omega_N^{jk}$, las raíces $N$-ésimas de la unidad. Hecha directamente cuesta del orden de $N^2$ operaciones. El algoritmo de Cooley y Tukey, publicado en 1965, usa la simetría de las raíces ($\omega^{j+N/2} = -\omega^j$ y $\omega^{2}$ es raíz de orden $N/2$) para bajarlo a del orden de $N\log N$: es la **transformada rápida de Fourier** (*fast Fourier transform*, FFT), que en Python ofrece `numpy.fft` y que está dentro del análisis de audio, del procesamiento de imágenes y de la modulación de las redes WiFi, 4G y 5G, que reparten los datos en muchas ondas a la vez.

> **Un caso real.** **Los puntos de una modulación de fase.** Para mandar bits por radio, una de las técnicas más simples es la **modulación por desplazamiento de fase** (*phase-shift keying*, PSK): cada grupo de bits se manda como una onda de la misma amplitud pero con una fase distinta. Representada como número complejo, cada fase es un punto del círculo unidad, y los puntos están **equiespaciados**, como las raíces de la unidad. Con 4 puntos (QPSK, *quadrature phase-shift keying*, «modulación de fase en cuadratura») se mandan 2 bits por símbolo, con 8 (8-PSK, *8-phase-shift keying*) se mandan 3, y 8-PSK se usa, por ejemplo, en la televisión por satélite del estándar DVB-S2 (*Digital Video Broadcasting – Satellite, second generation*, la segunda generación del estándar europeo de televisión digital por satélite), donde cada símbolo es uno de ocho puntos del círculo. Los puntos se reparten parejo para que, aunque el ruido los desplace un poco, siga siendo claro cuál es el más cercano.

## La notación e^(iθ)

La fórmula de De Moivre y el teorema del producto tienen una forma que recuerda a otra cosa. El producto dice $(\cos\alpha + i\operatorname{sen}\alpha)(\cos\beta + i\operatorname{sen}\beta) = \cos(\alpha + \beta) + i\operatorname{sen}(\alpha + \beta)$, y De Moivre dice que la potencia $n$-ésima multiplica el ángulo. Son las leyes de las **potencias**: $e^x e^y = e^{x+y}$ y $(e^x)^n = e^{nx}$. Eso sugiere abreviar.

**Definición 11.16** (notación e^(iθ)). Para $\theta \in \mathbb{R}$ se escribe

$$
e^{i\theta} = \cos\theta + i\operatorname{sen}\theta.\tag{11.6}
$$

Con esta notación, todo $z \ne 0$ se escribe $z = r\,e^{i\theta}$, y el producto, el cociente y las potencias son $\ r e^{i\alpha}\cdot s e^{i\beta} = rs\,e^{i(\alpha+\beta)}$, $\ \dfrac{re^{i\alpha}}{se^{i\beta}} = \dfrac rs e^{i(\alpha-\beta)}$ y $(re^{i\theta})^n = r^ne^{in\theta}$.

Aquí $e^{i\theta}$ es solo una **abreviatura** de $\cos\theta + i\operatorname{sen}\theta$, y las tres reglas son el [Teorema 11.3](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-producto), el [Corolario 11.5](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-cociente) y el [Teorema 11.6](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-moivre) con otra letra: no se supone nada de la exponencial. Lo que da peso a la notación es que las reglas de los exponentes se cumplen. Sus consecuencias se leen casi solas: $e^{i\cdot 0} = 1$; $e^{i\pi} = -1$, que se acostumbra a escribir $e^{i\pi} + 1 = 0$ y reúne en una línea los cinco números más usados, $0$, $1$, $e$, $i$ y $\pi$; y las raíces de la unidad son $\omega^k = e^{2\pi i k/n}$. Las raíces de un complejo son $\sqrt[n]r\,e^{i(\theta + 2\pi k)/n}$.

*Diagrama: **Cuatro escrituras del mismo número, $z = 1 + i$.** Una tabla con tres columnas (la escritura, el número y lo que se hace con ella sin esfuerzo) y cuatro filas. El par ordenado $(1, 1)$, la definición, que sirve para definir los complejos y sumar por coordenadas. La forma binómica $1 + i$, para sumar, restar y conjugar. La forma polar $\sqrt2\,(\cos 45^\circ + i\operatorname{sen} 45^\circ)$, para multiplicar, dividir, elevar a potencias y sacar raíces. La forma exponencial $\sqrt2\,e^{i\pi/4}$, que es la polar más corta. Debajo, una frase: son el mismo número, cambia la escritura y no el punto del plano.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-8))

La notación fue elegida por Euler. En su *Introductio in analysin infinitorum* (1748), el libro que fijó la forma moderna del análisis, aparece la **fórmula de Euler** [(11.6)](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#eq:c11-euler), que Euler obtuvo con series infinitas: si en la serie $e^x = \sum x^n/n!$ se pone $x = i\theta$ y se separan los términos reales de los imaginarios, salen las series del coseno y del seno. La sustitución $x = i\theta$ en la serie exponencial es de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html), y la convergencia de las series es de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html). Lo que **no** es de este capítulo es la exponencial $e^z$ para un complejo $z$ cualquiera y su inversa, el logaritmo complejo: son de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html). Aquí $e^{i\theta}$ se usa solo como notación para escribir el ángulo.

Con una advertencia. Como $e^{i\theta} = e^{i(\theta + 2\pi)}$, no se puede «despejar» $\theta$ sin más: el logaritmo de un complejo tiene infinitos valores, uno por cada vuelta, como los infinitos argumentos del principio del capítulo. Es el mismo fenómeno, y por eso el logaritmo complejo necesita, como el argumento, elegir una rama.

## El teorema fundamental del álgebra

En $\mathbb{R}$, $x^2 + 1 = 0$ no tiene solución. Se amplió el sistema y apareció $i$, con una pregunta de fondo: ¿habrá que ampliar otra vez para $z^3 + z + 1 = 0$, para $z^5 - 3z + 7 = 0$, para cualquier polinomio? La respuesta es lo contrario de una cadena infinita de ampliaciones: es el **teorema fundamental del álgebra** (*fundamental theorem of algebra*).

**Teorema 11.17** (teorema fundamental del álgebra). Todo polinomio no constante con coeficientes complejos tiene al menos una raíz en $\mathbb{C}$.

Este es solo el enunciado. Su demostración es de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html), por ejemplo con el teorema de Liouville; también hay demostraciones algebraicas, con la teoría de Galois. Todas usan, de una forma u otra, la completitud de los reales: la algebraica necesita que un polinomio real de grado impar tenga una raíz real, y eso sale del teorema del valor intermedio, que descansa en el axioma del supremo del [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html). El nombre «fundamental» es histórico: el teorema es difícil y no es de álgebra pura. D'Alembert dio en 1746 una demostración incompleta, y Gauss presentó otra en su tesis de 1799 y dio tres más, entre 1815 y 1849.

El teorema ya se ve en acción en las raíces: para los polinomios de la forma $z^n - a$ lo demostró el [Teorema 11.9](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raices). Y se junta con el **teorema del factor** (*factor theorem*), que dice que si $c$ es raíz de $P$ entonces $z - c$ divide a $P$, para dar el resultado que explica el nombre.

**Corolario 11.18** (todo polinomio se factoriza en lineales). Todo polinomio $P(z) = a_n z^n + \dots + a_0$ de grado $n \ge 1$ con coeficientes complejos se escribe $P(z) = a_n(z - z_1)(z - z_2)\cdots(z - z_n)$, con $z_1, \dots, z_n \in \mathbb{C}$ (no necesariamente distintos). Tiene exactamente $n$ raíces contadas con **multiplicidad** (*multiplicity*: una raíz doble cuenta dos veces).

**Demostración · [Corolario 11.18](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-factorizacion).** Por inducción sobre $n$. Si $n = 1$, $a_1 z + a_0 = a_1(z - (-a_0/a_1))$. Si $n > 1$, el [Teorema 11.17](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-tfa) da una raíz $z_1$, y por el teorema del factor $P(z) = (z - z_1)Q(z)$ con $Q$ de grado $n - 1$ y el mismo coeficiente principal; se aplica la hipótesis de inducción a $Q$. $\blacksquare$

∎

Para polinomios reales hay una versión más cercana a lo que se estudia en cálculo.

**Corolario 11.19** (factores reales de grado 1 o 2). Todo polinomio con coeficientes **reales** es un producto de polinomios reales de grado 1 o 2.

**Demostración · [Corolario 11.19](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-factorizacion-real).** Por el [Corolario 11.18](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-factorizacion) se factoriza en lineales complejas. Las raíces reales dan factores reales $z - c$. Una raíz no real $z_0$ viene acompañada de su conjugada $\bar z_0$ (por el [Corolario 10.9](https://aaramirez.github.io/mate-numeros/10-complejos.html.html#c10-raices-conjugadas)), y el producto $(z - z_0)(z - \bar z_0) = z^2 - 2\operatorname{Re}(z_0)\,z + |z_0|^2$ tiene coeficientes reales. $\blacksquare$

∎

**Ejemplo 11.20** (z⁴ + 1 en dos cuadráticas reales). Las raíces de $z^4 = -1$ son las raíces cuartas de $-1$: $e^{i\pi/4}, e^{3i\pi/4}, e^{5i\pi/4}, e^{7i\pi/4}$, es decir, $\tfrac{\sqrt2}2(\pm 1 \pm i)$. Agrupando cada una con su conjugada, $z^4 + 1 = (z^2 - \sqrt2\,z + 1)(z^2 + \sqrt2\,z + 1)$. Ningún factor tiene raíces reales, y los dos se escribieron sin salir de coeficientes reales: se usó $z_0 + \bar z_0 = \sqrt2$, $|z_0|^2 = 1$ para el primero y los opuestos para el segundo.

Los complejos son, además, el único sistema del curso que no necesita ampliarse para resolver ecuaciones polinómicas. Es lo que cierra la escalera.

*Diagrama: **La escalera de los números y la ecuación que resolvió cada peldaño.** Cinco cajas en escalera, de $\mathbb{N}$ a $\mathbb{C}$. En $\mathbb{N}$, $x + 3 = 1$ no tiene solución («falta restar»), y $\mathbb{Z}$ la resuelve. En $\mathbb{Z}$, $2x = 1$ no la tiene («falta dividir»), y $\mathbb{Q}$ la resuelve. En $\mathbb{Q}$, $x^2 = 2$ no la tiene («falta medir»), y $\mathbb{R}$ la resuelve. En $\mathbb{R}$, $x^2 = -1$ no la tiene («falta girar»), y $\mathbb{C}$ la resuelve. En $\mathbb{C}$, toda ecuación polinómica de grado al menos 1 tiene solución: no falta nada.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#11-diagrama-9))

Se podría pensar que la historia del curso termina aquí. En cierto sentido sí: la recta que empezó con puntos aislados terminó siendo un plano donde se suma, se multiplica, se divide, se toman todas las raíces y se resuelve cualquier ecuación polinómica, al precio de renunciar al orden. En otro sentido es el comienzo. El plano complejo y sus funciones, con derivadas, integrales y series, es el tema de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html); las funciones trigonométricas y exponenciales que aquí se usaron como si ya se conocieran se estudian a fondo en [Funciones](https://aaramirez.github.io/mate-funciones/temario.html); la lectura de las multiplicaciones complejas como giros y semejanzas es la puerta a las transformaciones de [Geometría](https://aaramirez.github.io/mate-geometria/temario.html); y los cuaterniones y los demás cuerpos están en [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Escribe en forma polar, con el argumento principal en radianes: (a) $1 + \sqrt3\,i$; (b) $-3$; (c) $-\sqrt3 + i$; (d) $-2 - 2i$.

**Pista.** Calcula $r = \sqrt{a^2 + b^2}$ y mira el cuadrante. Para (c) y (d), el ángulo que da la arcotangente hay que corregirlo cuando $a < 0$.

**Solución.** (a) $r = 2$ y $\theta = \pi/3$: $2(\cos\tfrac\pi3 + i\operatorname{sen}\tfrac\pi3)$. (b) $r = 3$ y $\theta = \pi$: $3(\cos\pi + i\operatorname{sen}\pi)$. (c) $r = 2$; está en el segundo cuadrante y $\cos\theta = -\tfrac{\sqrt3}2$, $\operatorname{sen}\theta = \tfrac12$: $\theta = 5\pi/6$. (d) $r = 2\sqrt2$; está en el tercer cuadrante y $\theta = -3\pi/4$ (no $\pi/4$, que es el de $2 + 2i$).

**Ejercicio 11.2** ★☆☆. Sin pasar por la forma binómica, calcula en forma polar $z\,w$ y $z/w$ para $z = 3(\cos 20^\circ + i\operatorname{sen} 20^\circ)$ y $w = 2(\cos 70^\circ + i\operatorname{sen} 70^\circ)$, y escribe $zw$ como $a + bi$.

**Pista.** Módulos: se multiplican y se dividen. Ángulos: se suman y se restan.

**Solución.** $zw = 6(\cos 90^\circ + i\operatorname{sen} 90^\circ) = 6i$. $z/w = \tfrac32(\cos(-50^\circ) + i\operatorname{sen}(-50^\circ))$. Como el ángulo de $zw$ es $90^\circ$, $zw = 6i$: es un imaginario puro.

**Ejercicio 11.3** ★☆☆. Calcula con la fórmula de De Moivre: (a) $(1 + \sqrt3\,i)^6$; (b) $(1 - i)^{12}$; (c) $\Big(\dfrac{1 + i}{\sqrt2}\Big)^{8}$.

**Pista.** Pasa cada base a forma polar y multiplica el ángulo por el exponente. Para (c), el módulo es 1.

**Solución.** (a) $2^6(\cos 2\pi + i\operatorname{sen} 2\pi) = 64$. (b) $1 - i = \sqrt2\,(\cos(-\tfrac\pi4) + i\operatorname{sen}(-\tfrac\pi4))$, y $(\sqrt2)^{12} = 64$ con ángulo $-3\pi \equiv \pi$: el resultado es $-64$. (c) La base es $\cos\tfrac\pi4 + i\operatorname{sen}\tfrac\pi4$, de módulo $1$; la potencia 8 tiene ángulo $2\pi$: da $1$.

**Ejercicio 11.4** ★★☆. Encuentra las cuatro raíces cuartas de $-16$ en forma $a + bi$ y dibuja el cuadrado que forman. ¿Cuál es la raíz principal?

**Pista.** $-16 = 16(\cos\pi + i\operatorname{sen}\pi)$; las raíces tienen módulo $\sqrt[4]{16}$ y ángulos $(\pi + 2\pi k)/4$.

**Solución.** Módulo $2$ y ángulos $45^\circ, 135^\circ, 225^\circ, 315^\circ$: las raíces son $\sqrt2\,(\pm 1 \pm i)$, un cuadrado de lado $2\sqrt2$ centrado en el origen. La principal es la de $k = 0$: $\sqrt2 + \sqrt2\,i$. Comprobación: $(\sqrt2(1 + i))^4 = 4\,(1 + i)^4 = 4 \cdot (2i)^2 = -16$.

**Ejercicio 11.5** ★★☆. Con la fórmula de De Moivre para $n = 4$ demuestra que $\cos 4\theta = 8\cos^4\theta - 8\cos^2\theta + 1$.

**Pista.** Desarrolla $(c + is)^4$ y toma la parte real: $c^4 - 6c^2 s^2 + s^4$. Después sustituye $s^2 = 1 - c^2$.

**Solución.** La parte real de $(c + is)^4$ es $c^4 - 6c^2s^2 + s^4$. Con $s^2 = 1 - c^2$: $c^4 - 6c^2(1 - c^2) + (1 - c^2)^2 = c^4 - 6c^2 + 6c^4 + 1 - 2c^2 + c^4 = 8c^4 - 8c^2 + 1$.

**Ejercicio 11.6** ★★☆. Demuestra que si $|z| = 1$ y $n \in \mathbb{Z}$, entonces $z^n + z^{-n} = 2\cos n\theta$, donde $\theta$ es un argumento de $z$. Úsalo para demostrar que $\cos^3\theta = \tfrac14(\cos 3\theta + 3\cos\theta)$.

**Pista.** Si $|z| = 1$, entonces $z^{-1} = \bar z$. Para la segunda parte, desarrolla $(z + z^{-1})^3$.

**Solución.** Por De Moivre, $z^n = \cos n\theta + i\operatorname{sen} n\theta$ y $z^{-n} = \bar z^{\,n} = \cos n\theta - i\operatorname{sen} n\theta$; la suma es $2\cos n\theta$. Entonces $(2\cos\theta)^3 = (z + z^{-1})^3 = z^3 + 3z + 3z^{-1} + z^{-3} = 2\cos 3\theta + 3 \cdot 2\cos\theta$, y dividiendo entre $8$ queda $\cos^3\theta = \tfrac14(\cos 3\theta + 3\cos\theta)$.

**Ejercicio 11.7** ★★☆. Demuestra que las $n$ raíces $n$-ésimas de cualquier complejo $z \ne 0$ suman cero cuando $n \ge 2$. ¿Cuánto vale su producto?

**Pista.** Si $w_0$ es una raíz, las demás son $w_0\,\omega^k$.

**Solución.** Por el [Teorema 11.9](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raices), $w_k = w_0\,\omega^k$ (el módulo es el mismo y los ángulos se separan $2\pi/n$). La suma es $w_0(1 + \omega + \dots + \omega^{n-1}) = 0$ por la [Proposición 11.13](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-suma-cero). El producto es $w_0^n\,\omega^{0 + 1 + \dots + (n-1)} = z\,\omega^{n(n-1)/2}$. Como $\omega^{n(n-1)/2} = e^{\pi i (n-1)} = (-1)^{n-1}$, el producto es $(-1)^{n+1}\,z$.

**Ejercicio 11.8** ★★★. Sea $\omega$ una raíz primitiva $n$-ésima de la unidad y $k$ un entero. Demuestra que $\displaystyle\sum_{j=0}^{n-1}\omega^{jk}$ vale $n$ si $k$ es múltiplo de $n$ y vale $0$ si no. (Es la relación de ortogonalidad que hace funcionar la transformada discreta de Fourier.)

**Pista.** Si $n \mid k$, cada término es 1. Si no, $\omega^k \ne 1$ y la suma es geométrica con razón $\omega^k$.

**Solución.** Si $k = nm$, entonces $\omega^{jk} = (\omega^n)^{jm} = 1$ y la suma es $n$. Si $n \nmid k$, entonces $q = \omega^k \ne 1$ (porque $\omega$ es primitiva, $\omega^k = 1$ solo cuando $n \mid k$), y la suma de la progresión geométrica es $\dfrac{q^n - 1}{q - 1}$, con $q^n = (\omega^n)^k = 1$: da $0$. Es el mismo argumento de la [Proposición 11.13](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-suma-cero).

**Ejercicio 11.9** ★★★. Resuelve $z^2 = 3 + 4i$ de dos maneras: (a) con la forma polar, aproximando el ángulo; (b) igualando partes real e imaginaria, como en el ejercicio 4 del capítulo anterior. Después usa la [Proposición 11.11](https://aaramirez.github.io/mate-numeros/11-forma-polar.html#c11-raiz-producto) para decidir si $\sqrt{3 + 4i}\,\sqrt{3 + 4i} = \sqrt{(3 + 4i)^2}$ con raíces principales.

**Pista.** En (a), $r = 5$ y $\theta = \arctan\tfrac43 \approx 53{,}13^\circ$; las raíces tienen módulo $\sqrt5$ y ángulos $\theta/2$ y $\theta/2 + 180^\circ$. En (b), $x^2 - y^2 = 3$, $xy = 2$ y $x^2 + y^2 = 5$. Para la última parte, calcula $\operatorname{Arg}(3 + 4i) + \operatorname{Arg}(3 + 4i)$.

**Solución.** (a) El módulo es $\sqrt5 \approx 2{,}236$ y el ángulo $26{,}57^\circ$: $2{,}236\,(\cos 26{,}57^\circ + i\operatorname{sen} 26{,}57^\circ) \approx 2 + i$; la otra raíz es su opuesta, $-2 - i$. (b) Con $x^2 - y^2 = 3$ y $x^2 + y^2 = 5$ salen $x^2 = 4$, $y^2 = 1$ y, como $xy = 2 > 0$, $z = 2 + i$ o $z = -2 - i$. Comprobación: $(2 + i)^2 = 4 + 4i - 1 = 3 + 4i$. Para la última parte, $\operatorname{Arg}(3 + 4i) \approx 53{,}13^\circ$ y la suma de los dos argumentos es $106{,}26^\circ$, dentro de $(-180^\circ, 180^\circ]$: la igualdad vale, y las dos partes dan $(2 + i)^2 = 3 + 4i$ por un lado y $\sqrt{(3+4i)^2} = \sqrt{-7 + 24i} = 3 + 4i$ por el otro.

## Con la IA

### Prompt para la IA: Practica la forma polar conmigo

```
Dame ocho ejercicios de números complejos en forma polar, de dificultad creciente: pasar de $a + bi$ a $r(\cos\theta + i\operatorname{sen}\theta)$ (con números en los cuatro cuadrantes), multiplicar y dividir, elevar a una potencia con De Moivre y sacar raíces. Dámelos de a uno y espera mi respuesta. Si me equivoco, no me des el resultado: dime en qué paso está el error (el cuadrante del ángulo, un módulo mal elevado, una raíz que falta) y deja que lo intente de nuevo.
```

### Prompt para la IA: Revisa mi demostración

```
Quiero demostrar que las raíces $n$-ésimas de la unidad suman cero usando un dibujo de $n$ flechas que se cierran, y también con la fórmula de la suma geométrica. Revisa mi razonamiento y dime qué falla si $n = 1$, qué hipótesis uso para dividir entre $\omega - 1$ y si el dibujo es una demostración o solo una intuición. No reescribas mi texto: pídeme que lo corrija yo.
```

## La idea clave

Un complejo no nulo se puede dar por su distancia al origen, el módulo $r$, y por su ángulo, el argumento $\theta$: $z = r(\cos\theta + i\operatorname{sen}\theta) = re^{i\theta}$, con un argumento único salvo vueltas completas. En esa escritura el producto es lo que prometía el capítulo anterior: los módulos se multiplican y los ángulos se suman, de modo que multiplicar por $w$ gira un ángulo $\operatorname{Arg} w$ y estira $|w|$ veces. De ahí salen la fórmula de De Moivre, que multiplica el ángulo al elevar a una potencia, las $n$ raíces $n$-ésimas de cualquier complejo no nulo, repartidas como un polígono regular de radio $\sqrt[n]{r}$, y las raíces de la unidad, que suman cero y llevan a la transformada de Fourier. Para cerrar, el teorema fundamental del álgebra dice que $\mathbb{C}$ resuelve toda ecuación polinómica: la recta de los naturales termina en el plano, y ahí la escalera se detiene. En forma polar, multiplicar complejos es multiplicar longitudes y sumar ángulos.

## Pruébate

### Pruébate

- **¿Cuál es el módulo y un argumento de $-i$?**
  Respuesta: Módulo $1$ y argumento $-\pi/2$ (o $3\pi/2$, o cualquiera que difiera en vueltas completas).
- **¿Por qué $\arctan(b/a)$ no siempre es el argumento de $a + bi$?**
  Respuesta: Porque solo da ángulos entre $-\pi/2$ y $\pi/2$, y los complejos con $a < 0$ están en el segundo y tercer cuadrante: hay que sumar o restar $\pi$.
- **¿Qué le hace al punto $z$ multiplicarlo por $2i$?**
  Respuesta: Lo gira un cuarto de vuelta (por la $i$) y lo estira al doble (por el 2).
- **¿Cuántas raíces cúbicas tiene $-27$ y dónde están?**
  Respuesta: Tres; en el círculo de radio $3$, a $60^\circ$, $180^\circ$ y $300^\circ$ (una es $-3$), vértices de un triángulo equilátero.
- **¿Cuánto vale la suma de las seis raíces sextas de la unidad?**
  Respuesta: $0$, porque son el $1$ y las potencias de $\omega$ y su suma es $(\omega^6 - 1)/(\omega - 1) = 0$.
- **¿Qué afirma el teorema fundamental del álgebra y dónde falla si se cambia $\mathbb{C}$ por $\mathbb{R}$?**
  Respuesta: Todo polinomio no constante con coeficientes complejos tiene una raíz compleja. En $\mathbb{R}$ falla: $x^2 + 1$ no tiene raíces reales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánto vale $i^i$ y por qué tiene infinitos valores, todos reales?
   Pista: busca «i to the power of i» y «complex exponentiation multivalued».
2. ¿Qué polígonos regulares se pueden construir con regla y compás y qué tienen que ver los primos de Fermat?
   Pista: busca «Gauss–Wantzel theorem constructible polygon».
3. ¿Cómo hace la transformada rápida de Fourier para bajar de $N^2$ a $N \log N$ operaciones?
   Pista: busca «Cooley Tukey FFT radix-2 butterfly».
4. ¿Qué son los polinomios ciclotómicos y por qué sus raíces son las raíces primitivas de la unidad?
   Pista: busca «cyclotomic polynomial primitive roots of unity».
5. ¿Qué es la esfera de Riemann y cómo se agrega un punto «infinito» al plano complejo?
   Pista: busca «Riemann sphere stereographic projection».

## Para saber más

### Para saber más

- [Abraham de Moivre en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/De_Moivre/) · su vida, sus trabajos de 1707 y 1722 y la forma en que se llegó a la fórmula que lleva su nombre, en inglés
- [Caspar Wessel en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Wessel/) · el agrimensor que definió el producto de segmentos dirigidos en 1797, en inglés
- [De Moivre's formula](https://en.wikipedia.org/wiki/De_Moivre%27s_formula) · la fórmula, sus demostraciones y sus aplicaciones, en inglés
- [Root of unity](https://en.wikipedia.org/wiki/Root_of_unity) · las raíces de la unidad, las primitivas y su papel en la transformada de Fourier, en inglés
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · la documentación de la función que usa la práctica, en inglés
