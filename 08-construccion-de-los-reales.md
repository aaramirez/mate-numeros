---
titulo: "La construcción de los números reales"
curso: "Sistemas numéricos"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
