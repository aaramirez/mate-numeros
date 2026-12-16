---
titulo: "Los números complejos"
curso: "Sistemas numéricos"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/mate-numeros/10-complejos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
