---
titulo: "Los números racionales"
curso: "Sistemas numéricos"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/mate-numeros/04-racionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
