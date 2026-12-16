---
titulo: "Los huecos: números irracionales"
curso: "Sistemas numéricos"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/mate-numeros/05-irracionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
