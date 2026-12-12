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
