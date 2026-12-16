---
titulo: "El axioma del supremo"
curso: "Sistemas numéricos"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/mate-numeros/07-supremo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
