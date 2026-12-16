---
titulo: "Decimales, aproximación y fracciones continuas"
curso: "Sistemas numéricos"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
