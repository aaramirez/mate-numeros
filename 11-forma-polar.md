---
titulo: "Forma polar, De Moivre y raíces de la unidad"
curso: "Sistemas numéricos"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/mate-numeros/11-forma-polar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
