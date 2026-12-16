---
titulo: "El buen orden y el principio de inducción"
curso: "Sistemas numéricos"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/mate-numeros/02-induccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
