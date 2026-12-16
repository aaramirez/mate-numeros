---
titulo: "Los números enteros: restar siempre"
curso: "Sistemas numéricos"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/mate-numeros/03-enteros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
