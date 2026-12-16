---
titulo: "Los reales como cuerpo ordenado"
curso: "Sistemas numéricos"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los reales como cuerpo ordenado

*Desde la escuela sabes que «menos por menos es más», que una desigualdad se invierte al multiplicar por un negativo y que cero por cualquier número da cero. ¿Por qué? Este capítulo describe los números reales con una lista corta de reglas, los axiomas de cuerpo, de orden y de completitud, y demuestra desde ellas todo lo que usabas de memoria. Después usa esas reglas para lo que más se hace con la recta real: pintar intervalos, medir distancias con el valor absoluto y resolver inecuaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La axiomática: cuerpo, orden y completitud

En los capítulos anteriores cada sistema numérico se **construyó** a partir del anterior: los enteros como clases de pares de naturales, los racionales como clases de pares de enteros. Con los reales se puede hacer lo mismo, y el [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html) lo hace con las cortaduras de Dedekind. Pero esa construcción es larga, y para usar los reales no hace falta saber de qué están hechos. Basta saber qué reglas cumplen.

> **Imagínalo así.** Para jugar al ajedrez no importa si las piezas son de madera, de plástico o píxeles en una pantalla. Importa cómo se mueve cada una. Un tablero de madera y una aplicación son «el mismo juego» porque cumplen las mismas reglas. Los axiomas de los reales son las reglas del juego: cualquier objeto que las cumpla sirve como recta real, y todo lo que se demuestre desde las reglas vale en todos ellos.

Las reglas se agrupan en tres bloques. El primero dice cómo se suma y se multiplica. Es la misma definición de cuerpo del capítulo 4 ([Definición 4.8](https://aaramirez.github.io/mate-numeros/04-racionales.html.html#c04-def-cuerpo)); se repite aquí porque este capítulo numera sus axiomas y los usa uno por uno.

**Definición 6.1** (cuerpo). Un **cuerpo** (*field*) es un conjunto $K$ con dos operaciones, suma $+$ y producto $\cdot$, y dos elementos distintos $0$ y $1$, que cumplen para todos $a, b, c \in K$:

| Nombre | Suma | Producto |
|---|---|---|
| Asociativa | (A1) $(a + b) + c = a + (b + c)$ | (M1) $(ab)c = a(bc)$ |
| Conmutativa | (A2) $a + b = b + a$ | (M2) $ab = ba$ |
| Neutro | (A3) $a + 0 = a$ | (M3) $a \cdot 1 = a$ |
| Inverso | (A4) existe $-a$ con $a + (-a) = 0$ | (M4) si $a \ne 0$, existe $a^{-1}$ con $a a^{-1} = 1$ |
| Distributiva | (D) $a(b + c) = ab + ac$ |  |

La resta y la división se definen con los inversos: $a - b = a + (-b)$ y, si $b \ne 0$, $a/b = a b^{-1}$. Ejemplos: $\mathbb{Q}$ y $\mathbb{R}$ son cuerpos. También lo es $\mathbb{Z}/5$, los restos de dividir por 5 con la suma y el producto «de reloj», que se estudian en el [capítulo 13 de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html): ahí $2 \cdot 3 = 6 = 1$, así que $2^{-1} = 3$. Contraejemplos: $\mathbb{Z}$ no es un cuerpo, porque $2$ no tiene inverso entero (falla M4); $\mathbb{Z}/6$ tampoco, porque $2 \cdot 3 = 0$ y el 2 no tiene inverso. Los cuerpos en abstracto son tema de [Álgebra](https://aaramirez.github.io/mate-algebra/temario.html).

El segundo bloque dice qué números son positivos. Basta con eso, porque «$a < b$» va a querer decir «$b - a$ es positivo».

**Definición 6.2** (cuerpo ordenado). Un **cuerpo ordenado** (*ordered field*) es un cuerpo $K$ con un subconjunto $P \subseteq K$, el de los **positivos** (*positive elements*), que cumple:

- (O1) **Tricotomía** (*trichotomy*): para cada $a \in K$ pasa exactamente una de tres cosas: $a \in P$, $a = 0$ o $-a \in P$.
- (O2) Si $a, b \in P$, entonces $a + b \in P$.
- (O3) Si $a, b \in P$, entonces $ab \in P$.

Se escribe $a < b$ (o $b > a$) si $b - a \in P$, y $a \le b$ si $a < b$ o $a = b$. Los elementos con $-a \in P$ son los **negativos** (*negative elements*).

Con esta definición, $a > 0$ significa justo $a \in P$, y $\le$ resulta un orden total en el sentido del [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html) (el [Ejercicio 6.2](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-ejr-2)). Ejemplo: $\mathbb{Q}$ con $P = \{p/q : p, q \in \mathbb{N}_{\ge1}\}$ es un cuerpo ordenado. Contraejemplo: en $\mathbb{Z}/5$ ninguna elección de $P$ funciona, como se demuestra en la sección siguiente.

El tercer bloque es una sola regla, y es la que separa a los reales de los racionales. El [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) mostró que en $\mathbb{Q}$ el conjunto $\{x : x^2 < 2\}$ está acotado y no tiene supremo. La regla prohíbe exactamente eso.

**Definición 6.3** (axioma de completitud). Un cuerpo ordenado es **completo** (*complete*) si cumple el **axioma del supremo** (*least upper bound property*): todo subconjunto no vacío y acotado superiormente tiene supremo, es decir, una cota superior que es menor o igual que todas las demás.

**Definición 6.4** (los números reales). Los **números reales** (*real numbers*) $\mathbb{R}$ son un cuerpo ordenado completo.

Dicho así, parece que la definición elige uno entre muchos. No es así: el [capítulo 8](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html) demuestra que existe un cuerpo ordenado completo y que dos cualesquiera son copias uno del otro, así que «los reales» está bien dicho. El axioma del supremo y sus consecuencias son el tema del [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html). Este capítulo usa solo los dos primeros bloques, de modo que todo lo que se demuestra aquí vale también en $\mathbb{Q}$.

*Diagrama: **Tres bloques de axiomas, tres filtros.** Tres franjas apiladas: abajo, los nueve axiomas de cuerpo (A1 a A4, M1 a M4 y D); en el medio, los tres de orden (O1 a O3); arriba, el axioma del supremo. A la derecha, qué sistemas pasan cada filtro: $\mathbb{Z}/5$ pasa solo la franja de cuerpo; $\mathbb{Q}$ pasa cuerpo y orden; $\mathbb{R}$ pasa las tres. $\mathbb{Z}$, a la izquierda, se queda abajo del todo: le falta el inverso del producto.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-1))

> **Laboratorio interactivo: Modelos que fallan: cada sistema frente a la lista de axiomas**
>
> Elige un sistema: $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{Z}/5$ o $\mathbb{Z}/6$. La tabla marca qué axiomas cumple y cuáles no; toca un axioma que falla para ver el contraejemplo concreto. Con $\mathbb{Z}/5$ y $\mathbb{Z}/6$, los elementos se dibujan en un reloj: elige cuáles quieres declarar positivos y el laboratorio encuentra el axioma de orden que se rompe, sumando unos alrededor del reloj.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-3

### Práctica (en la terminal): ¿Los números de la computadora forman un cuerpo?

Vas a comparar los números de coma flotante de Python con las fracciones exactas de `fractions.Fraction` en dos axiomas de cuerpo: la asociativa y la distributiva. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `flotantes.py` dentro de `numeros`:

```
"""¿Cumplen los flotantes los axiomas de cuerpo? Comparacion con Fraction.

Uso: python flotantes.py
"""
from fractions import Fraction as F

for nombre, uno, dos, tres in [("Flotantes", 0.1, 0.2, 0.3), ("Fracciones", F(1, 10), F(2, 10), F(3, 10))]:
    a, b, c = uno, dos, tres
    print(f"{nombre}: (a + b) + c = {(a + b) + c}   a + (b + c) = {a + (b + c)}")
    print("  asociativa?", (a + b) + c == a + (b + c))
    print("  distributiva? a*(a + c) == a*a + a*c:", a * (a + c) == a * a + a * c)

grande = 1e16
print("1e16 + 1 - 1e16 =", grande + 1 - grande, "   1e16 - 1e16 + 1 =", grande - grande + 1)
print("Fraction(0.1) =", F(0.1))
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
Flotantes: (a + b) + c = 0.6000000000000001   a + (b + c) = 0.6
  asociativa? False
  distributiva? a*(a + c) == a*a + a*c: False
Fracciones: (a + b) + c = 3/5   a + (b + c) = 3/5
  asociativa? True
  distributiva? a*(a + c) == a*a + a*c: True
1e16 + 1 - 1e16 = 0.0    1e16 - 1e16 + 1 = 1.0
Fraction(0.1) = 3602879701896397/36028797018963968
```

**Qué observar:** los flotantes violan A1 y D: el orden en que se suma cambia el resultado, y en el ejemplo de $10^{16}$ el 1 se pierde por completo. Las fracciones cumplen los dos axiomas porque $\mathbb{Q}$ es un cuerpo. La última línea explica por qué: el flotante que Python llama `0.1` es en realidad la fracción $3602879701896397/2^{55}$, el racional con denominador potencia de 2 más cercano a $1/10$. Cada operación de flotantes redondea a uno de esos racionales, y el redondeo no respeta los axiomas. El [capítulo 9](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html) estudia esos números.

## Consecuencias de los axiomas de cuerpo y de orden, demostradas

Con los axiomas en la mano, las «reglas de la escuela» dejan de ser reglas y pasan a ser teoremas. Empecemos por algo que parece demasiado obvio para demostrarlo.

**Proposición 6.5** (neutros e inversos únicos). En un cuerpo, el $0$ y el $1$ son los únicos neutros, cada $a$ tiene un único opuesto $-a$, y cada $a \ne 0$ tiene un único inverso $a^{-1}$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-unicidad).** Si $0'$ también cumple $a + 0' = a$ para todo $a$, entonces $0' = 0' + 0 = 0 + 0' = 0$, usando A3 para $0$, A2 y la propiedad de $0'$. Si $b$ y $c$ cumplen $a + b = 0$ y $a + c = 0$, entonces

$$
b = b + 0 = b + (a + c) = (b + a) + c = 0 + c = c,
$$

por A3, la hipótesis, A1, A2 con la hipótesis y A3. Para el $1$ y para $a^{-1}$ la cuenta es la misma con el producto. $\blacksquare$

∎

Gracias a la unicidad, para demostrar que algo es el opuesto de $a$ basta ver que sumado con $a$ da $0$. Ese truco aparece en casi todas las pruebas que siguen.

**Teorema 6.6** (cero por cualquier número). En un cuerpo, $0 \cdot a = 0$ para todo $a$.

La idea: $0 \cdot a$ es igual a sí mismo más sí mismo, y el único número con esa propiedad es el $0$.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cero-por-a).** Sea $x = 0 \cdot a$. Entonces

$$
x = (0 + 0) \cdot a = 0 \cdot a + 0 \cdot a = x + x,
$$

por A3 (que da $0 + 0 = 0$) y por D con M2. Sumando $-x$ a los dos lados de $x = x + x$:

$$
0 = x + (-x) = (x + x) + (-x) = x + (x + (-x)) = x + 0 = x,
$$

por A4, A1, A4 y A3. $\blacksquare$

∎

*Diagrama: **La demostración de $0 \cdot a = 0$, paso a paso.** Una columna de seis igualdades, de arriba hacia abajo, unidas por flechas. A la derecha de cada flecha, en una etiqueta de color, el axioma que la justifica: A3 para escribir $0 = 0 + 0$, D para repartir, A4 para sumar el opuesto, A1 para reagrupar, de nuevo A4 y por último A3. Abajo, la conclusión en verde. Ningún paso usa algo que no esté en la tabla de axiomas.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-2))

> **Laboratorio interactivo: ¿Qué axioma se usó? Cada paso de una demostración, con su justificación**
>
> Elige una demostración: $0 \cdot a = 0$, $(-1)a = -a$, $(-a)(-b) = ab$ o $1 > 0$. Toca un paso y la lista de axiomas de la derecha ilumina el que lo justifica. En el modo «adivina», primero eliges tú el axioma y el laboratorio te dice si acertaste; el marcador cuenta los aciertos y la barra de abajo muestra cuántas veces se usó cada axioma en la demostración completa.
>

>
> Cuántas veces se usa cada axioma en la demostración completa:
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-4

Con el $0 \cdot a = 0$ salen las reglas de los signos. En el [capítulo 3](https://aaramirez.github.io/mate-numeros/03-enteros.html) las viste demostradas en los enteros con su construcción; aquí salen solo de los axiomas, y por eso valen en cualquier cuerpo.

**Proposición 6.7** (reglas de los signos). En un cuerpo, para todos $a, b$: (1) $(-1)a = -a$; (2) $-(-a) = a$; (3) $(-a)b = -(ab)$; (4) $(-a)(-b) = ab$.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos).** (1) $a + (-1)a = 1 \cdot a + (-1)a = (1 + (-1))a = 0 \cdot a = 0$, por M3, D, A4 y el [Teorema 6.6](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cero-por-a); por la unicidad del opuesto, $(-1)a = -a$. (2) $-a + a = 0$, así que $a$ es el opuesto de $-a$. (3) $(-a)b = ((-1)a)b = (-1)(ab) = -(ab)$, por (1), M1 y (1). (4) $(-a)(-b) = -(a(-b)) = -(-(ab)) = ab$, por (3) dos veces (con M2) y (2). $\blacksquare$

∎

**Proposición 6.8** (un producto es cero solo si un factor lo es). En un cuerpo, si $ab = 0$, entonces $a = 0$ o $b = 0$.

**Demostración · [Proposición 6.8](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-sin-divisores).** Si $a \ne 0$, existe $a^{-1}$ y $b = 1 \cdot b = (a^{-1}a)b = a^{-1}(ab) = a^{-1} \cdot 0 = 0$. $\blacksquare$

∎

Esta proposición es la que permite resolver $(x - 1)(x + 2) = 0$ diciendo «$x = 1$ o $x = -2$», y la que falla en $\mathbb{Z}/6$, donde $2 \cdot 3 = 0$.

Ahora el orden. Las reglas para manipular desigualdades también son teoremas.

**Proposición 6.9** (reglas de las desigualdades). En un cuerpo ordenado, para todos $a, b, c$:

1. Pasa exactamente una de $a < b$, $a = b$, $a > b$; y si $a < b$ y $b < c$, entonces $a < c$.
2. Si $a < b$, entonces $a + c < b + c$.
3. Si $a < b$ y $c > 0$, entonces $ac < bc$.
4. Si $a < b$ y $c < 0$, entonces $ac > bc$.
5. Si $a \ne 0$, entonces $a^2 > 0$. En particular, $1 > 0$.
6. Si $a > 0$, entonces $a^{-1} > 0$; y si $0 < a < b$, entonces $0 < b^{-1} < a^{-1}$.

La idea: cada regla se traduce a «tal diferencia está en $P$» y se resuelve con O1, O2 u O3.

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).** (1) Aplica O1 a $b - a$: es positivo ($a < b$), cero ($a = b$) o su opuesto $a - b$ es positivo ($b < a$), y solo una cosa. Si $b - a$ y $c - b$ están en $P$, su suma $c - a$ también, por O2.

(2) $(b + c) - (a + c) = b - a \in P$.

(3) $bc - ac = (b - a)c$ es producto de dos positivos, que está en $P$ por O3.

(4) Si $c < 0$, entonces $-c \in P$, y $ac - bc = (b - a)(-c) \in P$ por O3 y el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos).

(5) Si $a \in P$, $a^2 \in P$ por O3. Si $-a \in P$, $a^2 = (-a)(-a) \in P$ por el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos). Como $1 \ne 0$, $1 = 1^2 > 0$.

(6) Si $a > 0$ y fuera $a^{-1} \le 0$, como $a^{-1} \ne 0$ sería $-a^{-1} \in P$, y entonces $-1 = a \cdot (-a^{-1}) \in P$ por O3, contra (5) y O1. Si $0 < a < b$, multiplica $a < b$ por el positivo $a^{-1}b^{-1}$ usando (3): queda $b^{-1} < a^{-1}$. $\blacksquare$

∎

La regla 4 es la famosa «al multiplicar por un negativo, la desigualdad se invierte». Multiplicar por $-1$ refleja la recta como un espejo en el 0: lo que estaba a la izquierda queda a la derecha.

*Diagrama: **Multiplicar por −1 es un espejo.** Arriba, la recta con dos puntos $a = -1$ y $b = 3$, con $a < b$. Abajo, la misma recta después de multiplicar por $-1$: los puntos van a $-a = 1$ y $-b = -3$, y las líneas punteadas muestran cómo cada punto cruza al otro lado del 0. Ahora $-b < -a$: el orden se invirtió. A la derecha, multiplicar por $2$, que estira la recta sin voltearla, conserva el orden: $-2 < 6$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-3))

La regla 5 tiene una consecuencia que sorprende: hay cuerpos que no se pueden ordenar de ninguna manera.

**Corolario 6.10** (los cuerpos finitos no se ordenan). Un cuerpo ordenado es infinito: los elementos $1, 1 + 1, 1 + 1 + 1, \dots$ son todos distintos. En particular, $\mathbb{Z}/5$ no admite ningún orden.

**Demostración · [Corolario 6.10](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-finito-no-ordenado).** Sea $n_k = 1 + \cdots + 1$ ($k$ unos). Como $1 > 0$, por O2 cada $n_k$ es positivo y $n_{k+1} - n_k = 1 > 0$, así que $n_1 < n_2 < n_3 < \cdots$ y, por la transitividad, todos son distintos. Un cuerpo finito no tiene infinitos elementos distintos. En $\mathbb{Z}/5$, concretamente, $1 + 1 + 1 + 1 + 1 = 0$, que tendría que ser positivo. $\blacksquare$

∎

Otro cuerpo sin orden posible aparece en el [capítulo 10](https://aaramirez.github.io/mate-numeros/10-complejos.html): en los complejos, $i^2 = -1$, y por la regla 5 un cuadrado no puede ser negativo.

## La recta real e intervalos

Un cuerpo ordenado se puede dibujar: se eligen dos puntos de una recta para el 0 y el 1, y cada número va a su lugar, los positivos a la derecha. El orden se lee como «estar a la izquierda» y la suma de $c$ como un desplazamiento. Por eso se habla de la **recta real** (*real line*). En el [capítulo 5](https://aaramirez.github.io/mate-numeros/05-irracionales.html) la recta de los racionales tenía huecos; el axioma del supremo garantiza que en la recta real no los hay, y que cada punto del dibujo es un número.

Los conjuntos que más se usan sobre la recta son los tramos sin cortes.

**Definición 6.11** (intervalos). Para $a < b$ reales, los **intervalos acotados** (*bounded intervals*) son

$$
\begin{aligned}
(a, b) &= \{x : a < x < b\}, & [a, b] &= \{x : a \le x \le b\}, \\
[a, b) &= \{x : a \le x < b\}, & (a, b] &= \{x : a < x \le b\},
\end{aligned}
$$

llamados **abierto** (*open*), **cerrado** (*closed*) y semiabiertos. Los **no acotados** (*unbounded*) son $(a, +\infty) = \{x : x > a\}$, $[a, +\infty)$, $(-\infty, b)$, $(-\infty, b]$ y $(-\infty, +\infty) = \mathbb{R}$.

Los símbolos $+\infty$ y $-\infty$ no son números: no están en $\mathbb{R}$ y no se suman ni se multiplican. Son una abreviatura de «sin límite por ese lado», y por eso siempre llevan paréntesis. Ejemplo: $[0, 1)$ contiene al 0 y a $0{,}999$, pero no al 1. Contraejemplo: $\{x : x^2 > 1\} = (-\infty, -1) \cup (1, +\infty)$ no es un intervalo, porque contiene a $-2$ y a $2$ pero no al $0$, que está entre ellos.

*Diagrama: **Los nueve intervalos, dibujados.** Una fila por tipo de intervalo, con su notación a la izquierda y su dibujo sobre la recta a la derecha. Un punto relleno indica que el extremo pertenece al intervalo; un punto vacío, que no. Los intervalos no acotados terminan en una flecha que sigue hasta el borde. En la última fila, la recta completa, sin extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-4))

En los dibujos de este curso, un extremo que pertenece al conjunto se marca con un punto relleno y uno que no pertenece, con un punto vacío. En algunos países se escribe $]a, b[$ en lugar de $(a, b)$; significa lo mismo. La intersección de dos intervalos es un intervalo o el vacío: por ejemplo, $[0, 3) \cap (1, 5] = (1, 3)$. La unión, en cambio, puede no serlo, como en el contraejemplo.

## Valor absoluto y la desigualdad triangular

¿A qué distancia del 0 está el $-3$? A 3 pasos, igual que el $3$. La distancia al 0 no tiene signo, y eso es lo que mide el valor absoluto.

**Definición 6.12** (valor absoluto). El **valor absoluto** (*absolute value*) de un real $a$ es

$$
|a| = \begin{cases} a & \text{si } a \ge 0, \\ -a & \text{si } a < 0. \end{cases}
$$

Ejemplos: $|3| = 3$, $|-3| = 3$, $|0| = 0$, $|1 - \sqrt 2| = \sqrt 2 - 1$, porque $1 - \sqrt 2 < 0$. Contraejemplo de un error frecuente: $|-a|$ no es siempre $a$; si $a = -2$, $|-a| = 2 = -a$. Y $|a + b|$ no es $|a| + |b|$ en general: $|3 + (-5)| = 2$, mientras que $|3| + |-5| = 8$.

**Proposición 6.13** (propiedades del valor absoluto). Para todos los reales $a, b$ y todo $r \ge 0$:

1. $|a| \ge 0$, y $|a| = 0$ si y solo si $a = 0$.
2. $|-a| = |a|$ y $-|a| \le a \le |a|$.
3. $|ab| = |a|\,|b|$.
4. $|x| \le r \Leftrightarrow -r \le x \le r$, y $|x| < r \Leftrightarrow -r < x < r$.
5. $|x| \ge r \Leftrightarrow x \le -r$ o $x \ge r$.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades).** (1) y (2) salen de la definición separando los casos $a \ge 0$ y $a < 0$. (3) En los cuatro casos de signo de $a$ y $b$ se usa el [Proposición 6.7](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-signos); por ejemplo, si $a < 0 \le b$, entonces $ab \le 0$ y $|ab| = -(ab) = (-a)b = |a|\,|b|$. (4) Si $x \ge 0$, $|x| \le r$ es $x \le r$, y $-r \le 0 \le x$ vale siempre; si $x < 0$, $|x| \le r$ es $-x \le r$, es decir, $-r \le x$, y $x < 0 \le r$ vale siempre. En los dos casos $|x| \le r$ equivale a $-r \le x \le r$. La versión estricta es igual. (5) Es la negación de la versión estricta de (4). $\blacksquare$

∎

*Diagrama: **El valor absoluto, de dos maneras.** A la izquierda, la gráfica de $y = |x|$ entre $-4$ y $4$: una V con el vértice en el origen, la rama izquierda es $y = -x$ y la derecha $y = x$. A la derecha, el valor absoluto como distancia: sobre la recta, $|-3| = 3$ y $|3| = 3$ son dos flechas de igual largo desde el 0, y $|5 - 2| = 3$ es la distancia entre 2 y 5, igual a la de $|2 - 5|$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-5))

El resultado más usado sobre el valor absoluto compara la suma con las partes. Si caminas $a$ pasos y después $b$ pasos, terminas a lo sumo a $|a| + |b|$ del inicio, y exactamente ahí cuando los dos tramos van en la misma dirección.

**Teorema 6.14** (desigualdad triangular). Para todos los reales $a, b$,

$$
|a + b| \le |a| + |b|,\tag{6.1}
$$

con igualdad si y solo si $ab \ge 0$, es decir, si $a$ y $b$ no tienen signos opuestos.

La idea: $a + b$ está entre $-(|a| + |b|)$ y $|a| + |b|$, porque cada sumando está entre su valor absoluto con signo menos y con signo más.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-triangular).** Por la propiedad 2 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), $-|a| \le a \le |a|$ y $-|b| \le b \le |b|$. Sumando (regla 2 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas), dos veces),

$$
-(|a| + |b|) \le a + b \le |a| + |b|,
$$

y por la propiedad 4 eso es $|a + b| \le |a| + |b|$. Para la igualdad: los dos lados son no negativos, así que son iguales si y solo si lo son sus cuadrados (por el [Ejercicio 6.4](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-ejr-4): para $x,y\ge0$, $x=y$ equivale a $x^2=y^2$). Como $|t|^2 = t^2$, $(a + b)^2 = a^2 + 2ab + b^2$ y $(|a| + |b|)^2 = a^2 + 2|ab| + b^2$; son iguales si y solo si $ab = |ab|$, es decir, $ab \ge 0$. $\blacksquare$

∎

**Corolario 6.15** (desigualdad triangular inversa). Para todos los reales $a, b$, $\big|\,|a| - |b|\,\big| \le |a - b|$.

**Demostración · [Corolario 6.15](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-triangular-inversa).** Por [(6.1)](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#eq:c06-triangular), $|a| = |(a - b) + b| \le |a - b| + |b|$, así que $|a| - |b| \le |a - b|$. Cambiando los papeles, $|b| - |a| \le |b - a| = |a - b|$. Las dos juntas, por la propiedad 4, dan el corolario. $\blacksquare$

∎

*Diagrama: **Cuándo la desigualdad triangular es una igualdad.** Dos filas de flechas sobre la recta. Arriba, $a = 2$ y $b = 3$, con el mismo signo: la flecha de $b$ sigue a la de $a$ y la suma llega a $5 = |2| + |3|$. Abajo, $a = 4$ y $b = -3$, con signos opuestos: la flecha de $b$ vuelve hacia atrás y la suma llega solo a $1$, mientras que $|4| + |-3| = 7$. La diferencia, 6, es el doble del tramo que se deshizo.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-6))

> **Laboratorio interactivo: La desigualdad triangular: arrastra a y b**
>
> Arrastra los puntos $a$ y $b$ sobre la recta (o usa los deslizadores). Las flechas muestran $a$ desde el 0 y $b$ a continuación, y debajo una barra compara $|a + b|$ con $|a| + |b|$. La lectura dice si la desigualdad es estricta o una igualdad, y por qué. Busca todas las posiciones donde hay igualdad: ¿qué tienen en común?
>
> Arrastra la punta de la flecha azul (a) o la de la naranja (b) en la recta, o toca el plano de la derecha. Todo avanza de 0,5 en 0,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-2

## Inecuaciones: lineales, cuadráticas, racionales y con valor absoluto

Una **inecuación** (*inequality*) es una desigualdad con una incógnita, como $3x - 5 < 7$, y resolverla es encontrar el conjunto de todos los $x$ reales que la cumplen, su **conjunto solución** (*solution set*). A diferencia de una ecuación, la respuesta casi nunca es una lista de números: es una unión de intervalos. Las herramientas son las reglas del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).

Las **lineales** se despejan como una ecuación, con un cuidado: al multiplicar o dividir por un negativo, la desigualdad se invierte (regla 4).

**Ejemplo 6.16** (una inecuación lineal). $3x - 5 < 7 \Leftrightarrow 3x < 12 \Leftrightarrow x < 4$: el conjunto solución es $(-\infty, 4)$. Con $-2x + 1 \le 7$: $-2x \le 6$ y, al dividir por $-2$, $x \ge -3$, es decir, $[-3, +\infty)$. Cada paso es una equivalencia porque se puede deshacer: sumar $5$ se deshace restando $5$, y multiplicar por $1/3 > 0$ se deshace multiplicando por $3$.

Para todo lo demás hay un solo método: pasar todo a un lado, de modo que la inecuación sea $E(x) > 0$ (o $\ge$, $<$, $\le$), y estudiar el **signo** de $E$. Un producto o un cociente es positivo cuando tiene una cantidad par de factores negativos, y un factor $x - c$ cambia de signo solo en $c$. Así que el signo de $E$ solo puede cambiar en los ceros de sus factores, y entre dos de esos puntos es constante.

**Ejemplo 6.17** (una cuadrática). Resolver $x^2 - x - 6 \le 0$. Se factoriza: $x^2 - x - 6 = (x + 2)(x - 3)$. Los ceros, $-2$ y $3$, parten la recta en tres tramos:

|  | $x < -2$ | $-2 < x < 3$ | $x > 3$ |
|---|---|---|---|
| $x + 2$ | $-$ | $+$ | $+$ |
| $x - 3$ | $-$ | $-$ | $+$ |
| producto | $+$ | $-$ | $+$ |

El producto es negativo en el tramo del medio y vale 0 en $-2$ y en $3$, que se incluyen por el «$\le$». Solución: $[-2, 3]$. Si la cuadrática no tiene raíces reales, como $x^2 + 1$, su signo es el mismo en toda la recta: $x^2 + 1 \ge 1 > 0$ por la regla 5, y $x^2 + 1 > 0$ tiene solución $\mathbb{R}$.

*Diagrama: **El signo de una parábola.** La gráfica de $y = x^2 - x - 6$, que corta el eje en $-2$ y en $3$. La parte de la curva que queda debajo del eje, entre los dos cortes, está en naranja; las ramas de arriba, en azul. Debajo, la recta con el conjunto solución de $x^2 - x - 6 \le 0$: el intervalo $[-2, 3]$ con los dos extremos rellenos.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-7))

Las **racionales** tienen una trampa. Ante $\frac{x - 1}{x + 2} \ge 0$ dan ganas de multiplicar por $x + 2$, pero no se sabe si $x + 2$ es positivo o negativo, y la regla a usar depende de eso. El método del signo evita el problema: el denominador es un factor más, con una diferencia, y es que sus ceros nunca están en la solución.

**Ejemplo 6.18** (una inecuación racional). Resolver $\frac{x - 1}{x + 2} \ge 0$. Los puntos críticos son $1$ (cero del numerador) y $-2$ (cero del denominador). En $x < -2$ los dos factores son negativos y el cociente es positivo; en $-2 < x < 1$, el numerador es negativo y el denominador positivo, y el cociente es negativo; en $x > 1$, los dos son positivos. En $x = 1$ el cociente vale 0 y se incluye; en $x = -2$ no está definido y se excluye. Solución: $(-\infty, -2) \cup [1, +\infty)$.

*Diagrama: **Tabla de signos de $\frac{(x - 2)(x + 2)}{x - 3} < 0$.** Tres filas de factores, $x + 2$, $x - 2$ y $x - 3$, y una fila del cociente, sobre la recta partida por los puntos críticos $-2$, $2$ y $3$. Cada casilla lleva un $+$ azul o un $-$ naranja. La fila del cociente es $-$, $+$, $-$, $+$. Abajo, la solución: $(-\infty, -2) \cup (2, 3)$, con los tres extremos vacíos; el 3 lleva además una marca de que ahí el cociente no está definido.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-8))

Las de **valor absoluto** se resuelven con las propiedades 4 y 5 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), que quitan las barras.

**Ejemplo 6.19** (inecuaciones con valor absoluto). $|2x - 3| < 5 \Leftrightarrow -5 < 2x - 3 < 5 \Leftrightarrow -2 < 2x < 8 \Leftrightarrow -1 < x < 4$: la solución es $(-1, 4)$. En cambio, $|x - 1| \ge 2 \Leftrightarrow x - 1 \le -2$ o $x - 1 \ge 2$, es decir, $(-\infty, -1] \cup [3, +\infty)$. Cuando hay dos valores absolutos, como en $|x - 1| < |x + 2|$, se separan casos según el signo de cada uno, o se elevan al cuadrado los dos lados, que son no negativos: $(x - 1)^2 < (x + 2)^2 \Leftrightarrow -2x + 1 < 4x + 4 \Leftrightarrow x > -\tfrac12$.

> **Laboratorio interactivo: Inecuaciones en la recta: escribe una desigualdad y mira su conjunto solución**
>
> Escribe una inecuación en $x$ con `+`, `-`, `*`, `/`, `^`, paréntesis y `abs( )` (por ejemplo `(x-1)/(x+2) >= 0` o `abs(2x-3) < 5`), o elige una de la lista. El laboratorio busca los puntos críticos entre $-100$ y $100$ (ceros y puntos donde la expresión no está definida), arma la tabla de signos y pinta el conjunto solución sobre la recta, con los extremos rellenos o vacíos. Compara con tu solución a mano.
>
> Se usan +, −, *, /, ^ con exponente entero, paréntesis y abs( ); se puede omitir el * (2x, 3(x+1)). Los puntos críticos se buscan entre −100 y 100; fuera de ese rango se supone que el signo no cambia. Resuélvela primero a mano y compara.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-1

### Práctica (en la terminal): Inecuaciones con SymPy: comparar con la solución a mano

Vas a resolver con **SymPy** las inecuaciones de esta sección y otras parecidas, y a pedirle los puntos críticos de una racional. Entra a la carpeta `numeros` del capítulo 1 y activa su entorno. Si no la tienes, créala como en el [capítulo 1](https://aaramirez.github.io/mate-numeros/01-naturales.html).

```
# Windows
cd $HOME\numeros
.venv\Scripts\activate

# macOS y Linux
cd ~/numeros
source .venv/bin/activate
```

1. Guarda este programa como `inecuaciones.py` dentro de `numeros`. La función `solve_univariate_inequality` resuelve una inecuación en una variable; con `relational=False` devuelve el conjunto solución como intervalos.

```
"""Inecuaciones con SymPy: el conjunto solucion como intervalos.

Uso: python inecuaciones.py
"""
from sympy import Abs, Symbol, solve_univariate_inequality, solve, denom, numer, together

x = Symbol("x", real=True)
casos = [
    ("3x - 5 < 7", 3 * x - 5 < 7),
    ("x^2 - x - 6 <= 0", x**2 - x - 6 <= 0),
    ("x^2 + 1 > 0", x**2 + 1 > 0),
    ("(x - 1)/(x + 2) >= 0", (x - 1) / (x + 2) >= 0),
    ("(x^2 - 4)/(x - 3) < 0", (x**2 - 4) / (x - 3) < 0),
    ("|2x - 3| < 5", Abs(2 * x - 3) < 5),
    ("|x - 1| >= 2", Abs(x - 1) >= 2),
]
for texto, desigualdad in casos:
    sol = solve_univariate_inequality(desigualdad, x, relational=False)
    print(f"{texto:>22}   ->   {sol}")

# Donde puede cambiar el signo de una fraccion: los ceros de arriba y de abajo
expr = together((x**2 - 4) / (x - 3))
print("Ceros del numerador:", solve(numer(expr), x), "  Ceros del denominador:", solve(denom(expr), x))
```

2. Córrelo:

```
# Windows
python inecuaciones.py

# macOS y Linux
python3 inecuaciones.py
```

En esta máquina, la salida fue:

```
            3x - 5 < 7   ->   Interval.open(-oo, 4)
      x^2 - x - 6 <= 0   ->   Interval(-2, 3)
           x^2 + 1 > 0   ->   Reals
  (x - 1)/(x + 2) >= 0   ->   Union(Interval.open(-oo, -2), Interval(1, oo))
 (x^2 - 4)/(x - 3) < 0   ->   Union(Interval.open(-oo, -2), Interval.open(2, 3))
          |2x - 3| < 5   ->   Interval.open(-1, 4)
          |x - 1| >= 2   ->   Union(Interval(-oo, -1), Interval(3, oo))
Ceros del numerador: [-2, 2]   Ceros del denominador: [3]
```

**Qué observar:** SymPy escribe `Interval(a, b)` para $[a, b]$, `Interval.open(a, b)` para $(a, b)$ y `oo` para $\infty$; un extremo `oo` nunca se incluye, aunque SymPy no escriba `.open`, así que `Interval(1, oo)` es $[1, +\infty)$. Las siete respuestas coinciden con los ejemplos de la sección y con la tabla de signos de la figura. La última línea es el método del capítulo: el signo cambia solo en los ceros del numerador ($-2$ y $2$) y del denominador ($3$), y el 3 queda siempre fuera porque ahí la expresión no está definida.

## Distancia en la recta: |x − a| < ε como un intervalo

El valor absoluto convierte la recta en un lugar donde se miden distancias. Es la idea que hace funcionar todo el cálculo: «$x$ está cerca de $a$» se escribe con una desigualdad.

**Definición 6.20** (distancia en la recta). La **distancia** (*distance*) entre dos reales $x$ e $y$ es $d(x, y) = |x - y|$.

**Proposición 6.21** (propiedades de la distancia). Para todos los reales $x, y, z$: (1) $d(x, y) \ge 0$, con $d(x, y) = 0$ si y solo si $x = y$; (2) $d(x, y) = d(y, x)$; (3) $d(x, z) \le d(x, y) + d(y, z)$.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-distancia-propiedades).** (1) y (2) son las propiedades 1 y 2 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), con $x - y$ en lugar de $a$. (3) Es [(6.1)](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#eq:c06-triangular) con $a = x - y$ y $b = y - z$, porque $a + b = x - z$. $\blacksquare$

∎

Estas tres propiedades son la definición de **espacio métrico** (*metric space*), que generaliza la distancia a planos, espacios de funciones y redes; se estudia en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). La tercera es la que le da nombre a la desigualdad triangular: en un triángulo, un lado nunca es más largo que la suma de los otros dos.

La letra griega $\varepsilon$ («épsilon») se usa en matemática para una distancia pequeña, una tolerancia. La desigualdad $|x - a| < \varepsilon$ se lee «$x$ está a menos de $\varepsilon$ de $a$», y tiene una traducción exacta.

**Proposición 6.22** (la distancia como intervalo). Para todo real $a$ y todo $\varepsilon > 0$,

$$
|x - a| < \varepsilon \;\Leftrightarrow\; a - \varepsilon < x < a + \varepsilon \;\Leftrightarrow\; x \in (a - \varepsilon,\, a + \varepsilon).
$$

**Demostración · [Proposición 6.22](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-entorno).** Por la propiedad 4 del [Proposición 6.13](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-abs-propiedades), $|x - a| < \varepsilon \Leftrightarrow -\varepsilon < x - a < \varepsilon$, y sumando $a$ (regla 2 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas)) queda $a - \varepsilon < x < a + \varepsilon$. $\blacksquare$

∎

El intervalo $(a - \varepsilon, a + \varepsilon)$ se llama **entorno** (*neighborhood*) de centro $a$ y radio $\varepsilon$. Al revés, todo intervalo abierto acotado es un entorno: $(c, d)$ es el de centro $\frac{c + d}{2}$ y radio $\frac{d - c}{2}$. Ejemplo: $|x - 3| < 0{,}5$ es $(2{,}5;\ 3{,}5)$. Con «$\le$», el intervalo es cerrado: $|x - 3| \le 0{,}5$ es $[2{,}5;\ 3{,}5]$.

*Diagrama: **$|x - a| < \varepsilon$ en la recta y en la gráfica.** Arriba, la gráfica de $y = |x - a|$ con $a = 3$, una V con el vértice en $(3, 0)$, y la recta horizontal $y = \varepsilon$ con $\varepsilon = 1$. La parte de la V que queda debajo de esa recta está en verde. Abajo, su sombra sobre el eje: el intervalo $(2, 4)$, con los extremos vacíos, centrado en 3 y de radio 1.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-diagrama-9))

> **Laboratorio interactivo: El intervalo de ε: mueve a, ε y x**
>
> Mueve el centro $a$ y el radio $\varepsilon$ con los deslizadores. Arriba, la gráfica de $y = |x - a|$ con la franja $y < \varepsilon$; abajo, el intervalo $(a - \varepsilon, a + \varepsilon)$ pintado sobre la recta. Arrastra el punto $x$: se pone verde cuando $|x - a| < \varepsilon$ y la lectura muestra la cuenta exacta. Achica $\varepsilon$ hasta que tu punto quede fuera: ¿cuál es el mayor $\varepsilon$ que todavía lo deja afuera?
>
> Arrastra el punto x sobre la gráfica o sobre la recta (avanza de 0,1 en 0,1), o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#06-lab-5

Una consecuencia sencilla se usa en cada demostración de análisis: la única manera de estar más cerca que cualquier tolerancia es estar en el mismo lugar.

**Proposición 6.23** (más cerca que cualquier ε). Si $|x - a| < \varepsilon$ para todo $\varepsilon > 0$, entonces $x = a$.

**Demostración · [Proposición 6.23](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-cerca-de-todo).** Si $x \ne a$, el número $\varepsilon = |x - a|$ es positivo, y para él no se cumple $|x - a| < \varepsilon$. $\blacksquare$

∎

Las sucesiones que se acercan a un número, los límites y la continuidad se escriben todos con desigualdades $|x - a| < \varepsilon$; están en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html) y en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). Las funciones como $x \mapsto |x|$, con sus gráficas, son tema de [Funciones](https://aaramirez.github.io/mate-funciones/temario.html).

> **En la práctica.** **Tolerancias en la computadora.** Como los flotantes no cumplen los axiomas, comparar dos resultados con `==` es mala idea: `0.1 + 0.2 == 0.3` da `False`. Lo correcto es preguntar si están a menos de una tolerancia, que es exactamente $|x - a| < \varepsilon$. La función `math.isclose(a, b)` de Python acepta `rel_tol` y `abs_tol` y devuelve `True` si `abs(a - b) <= max(rel_tol * max(abs(a), abs(b)), abs_tol)`; NumPy tiene `numpy.isclose` y los marcos de pruebas, como `pytest.approx`, hacen lo mismo. La **aritmética de intervalos** (*interval arithmetic*) va más lejos: en lugar de un número guarda un intervalo $[a, b]$ que seguro lo contiene, y usa las reglas del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas) para saber el intervalo de cada resultado; con un factor negativo, por ejemplo, los extremos se intercambian. Así trabajan las demostraciones asistidas por computadora que necesitan cuentas con flotantes y garantías al mismo tiempo.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Demuestra, citando el axioma de cada paso, que en un cuerpo $a + b = a + c$ implica $b = c$ (ley de cancelación), y que $(a + b)^2 = a^2 + 2ab + b^2$, donde $2 = 1 + 1$ y $x^2 = x \cdot x$.

**Pista.** Para la cancelación, suma $-a$ por la izquierda en los dos lados. Para el cuadrado, usa D dos veces.

**Solución.** $b = 0 + b = ((-a) + a) + b = (-a) + (a + b) = (-a) + (a + c) = ((-a) + a) + c = 0 + c = c$, por A3 con A2, A4 con A2, A1, la hipótesis, A1, A4 con A2 y A3 con A2. Para el cuadrado: $(a + b)(a + b) = (a + b)a + (a + b)b = a^2 + ba + ab + b^2$ (D con M2, dos veces) $= a^2 + (ab + ab) + b^2$ (M2, A1) y $ab + ab = ab \cdot 1 + ab \cdot 1 = ab(1 + 1) = 2ab$ (M3, D, M2).

**Ejercicio 6.2** ★☆☆. Demuestra que en un cuerpo ordenado la relación $\le$ es un orden total: reflexiva, antisimétrica, transitiva y total.

**Pista.** Usa la regla 1 del [Proposición 6.9](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-orden-reglas).

**Solución.** Reflexiva: $a \le a$ porque $a = a$. Antisimétrica: si $a \le b$ y $b \le a$ con $a \ne b$, serían a la vez $a < b$ y $b < a$, contra la tricotomía de la regla 1. Transitiva: si $a \le b \le c$, o hay una igualdad y es inmediato, o $a < b < c$ y la regla 1 da $a < c$. Total: por la regla 1, siempre $a < b$, $a = b$ o $b < a$, así que $a \le b$ o $b \le a$.

**Ejercicio 6.3** ★☆☆. Resuelve y escribe la solución como intervalos: (a) $5 - 3x \ge 11$; (b) $x^2 > 4x$; (c) $\frac{2x + 1}{x - 4} \le 0$; (d) $|3 - x| \le 2$.

**Pista.** En (b), no dividas por $x$: pasa todo a un lado y factoriza.

**Solución.** (a) $-3x \ge 6$, $x \le -2$: $(-\infty, -2]$. (b) $x^2 - 4x = x(x - 4) > 0$: positivo fuera de las raíces, $(-\infty, 0) \cup (4, +\infty)$. Dividir por $x$ habría perdido los negativos. (c) Puntos críticos $-\tfrac12$ y $4$; el cociente es $\le 0$ en $[-\tfrac12, 4)$, con el $4$ excluido por anular el denominador. (d) $|3 - x| = |x - 3| \le 2 \Leftrightarrow 1 \le x \le 5$: $[1, 5]$.

**Ejercicio 6.4** ★★☆. Demuestra que si $0 \le a < b$, entonces $a^2 < b^2$, y que si $a, b \ge 0$ y $a^2 < b^2$, entonces $a < b$. ¿Por qué hace falta la hipótesis $a \ge 0$?

**Pista.** $b^2 - a^2 = (b - a)(b + a)$.

**Solución.** Si $0 \le a < b$, entonces $b - a > 0$ y $b + a > 0$ (porque $b > 0$ y $a \ge 0$), así que $b^2 - a^2 = (b - a)(b + a) > 0$ por O3. Para la segunda, si fuera $b \le a$, la primera parte (o la igualdad) daría $b^2 \le a^2$, contra la hipótesis. Sin $a \ge 0$ falla: $-3 < 2$ pero $9 > 4$.

**Ejercicio 6.5** ★★☆. Demuestra que en un cuerpo ordenado, si $a < b$, entonces $a < \frac{a + b}{2} < b$. Concluye que un cuerpo ordenado no tiene dos elementos «consecutivos», y que entre dos racionales siempre hay otro (la densidad del [capítulo 4](https://aaramirez.github.io/mate-numeros/04-racionales.html)).

**Pista.** $2 = 1 + 1 > 0$ por O2, así que $\frac12 > 0$. Suma $a$ a los dos lados de $a < b$.

**Solución.** De $a < b$, sumando $a$: $2a < a + b$; sumando $b$: $a + b < 2b$. Multiplicando por $\frac12 > 0$ (regla 3 y regla 6): $a < \frac{a+b}{2} < b$. Así, entre dos elementos distintos siempre hay un tercero, y ninguno es «el siguiente» de otro. En $\mathbb{Q}$, $\frac{a+b}{2}$ es racional si $a$ y $b$ lo son.

**Ejercicio 6.6** ★★☆. Resuelve $|x - 1| + |x + 2| < 5$ separando casos según los signos de $x - 1$ y $x + 2$. Interpreta el resultado como distancias en la recta.

**Pista.** Los casos son $x < -2$, $-2 \le x < 1$ y $x \ge 1$.

**Solución.** Si $x < -2$: $-(x - 1) - (x + 2) = -2x - 1 < 5 \Leftrightarrow x > -3$, y queda $(-3, -2)$. Si $-2 \le x < 1$: $-(x - 1) + (x + 2) = 3 < 5$, siempre, y queda $[-2, 1)$. Si $x \ge 1$: $2x + 1 < 5 \Leftrightarrow x < 2$, y queda $[1, 2)$. Solución: $(-3, 2)$. Son los puntos cuya suma de distancias a $1$ y a $-2$ es menor que 5; entre $-2$ y $1$ esa suma es siempre 3, la distancia entre ellos.

**Ejercicio 6.7** ★★★. Demuestra que en $\mathbb{Z}/3 = \{0, 1, 2\}$ no existe ningún subconjunto $P$ que cumpla O1, O2 y O3, revisando a mano las posibles elecciones de $P$ (sin usar el [Corolario 6.10](https://aaramirez.github.io/mate-numeros/06-axiomas-de-los-reales.html#c06-finito-no-ordenado)).

**Pista.** Por O1, el 0 no está en $P$ y exactamente uno de $1$ y $2 = -1$ está en $P$.

**Solución.** En $\mathbb{Z}/3$, $-1 = 2$ y $-2 = 1$. O1 obliga a $0 \notin P$ y a que esté exactamente uno de 1 y 2. Si $P = \{1\}$, O2 exige $1 + 1 = 2 \in P$: falla. Si $P = \{2\}$, O2 exige $2 + 2 = 1 \in P$: falla (y O3 exige $2 \cdot 2 = 1 \in P$, que también falla). No hay más opciones.

**Ejercicio 6.8** ★★★. Demuestra la **desigualdad de las medias** para dos números: si $a, b \ge 0$, entonces $\sqrt{ab} \le \frac{a + b}{2}$, con igualdad si y solo si $a = b$. Puedes usar que todo $t \ge 0$ tiene una raíz cuadrada $\sqrt t \ge 0$ (se demuestra en el [capítulo 7](https://aaramirez.github.io/mate-numeros/07-supremo.html)).

**Pista.** Escribe $a = u^2$ y $b = v^2$ con $u, v \ge 0$ y mira $(u - v)^2$.

**Solución.** Con $u = \sqrt a$ y $v = \sqrt b$, por la regla 5, $(u - v)^2 \ge 0$, con igualdad solo si $u = v$. Desarrollando, $u^2 - 2uv + v^2 \ge 0$, es decir, $uv \le \frac{u^2 + v^2}{2}$. Como $uv \ge 0$ y $(uv)^2 = ab$, $uv = \sqrt{ab}$, y queda $\sqrt{ab} \le \frac{a + b}{2}$. La igualdad pide $u = v$, que equivale a $a = b$.

## Con la IA

### Prompt para la IA: ¿Qué axioma usé?

```
Voy a demostrar una propiedad de los números reales (por ejemplo, $-(a + b) = -a - b$ o «si $a < b$ y $c < d$, entonces $a + c < b + d$») usando solo los axiomas de cuerpo (A1 a A4, M1 a M4, D) y de orden (O1 a O3). Revisa mi demostración línea por línea: para cada paso, dime qué axioma lo justifica o si estoy usando algo que todavía no demostré. No me des la demostración correcta hasta que yo lo intente dos veces.
```

### Prompt para la IA: Inecuaciones con trampa

```
Propónme cinco inecuaciones racionales y con valor absoluto, de dificultad creciente, en las que el error típico (multiplicar por un denominador de signo desconocido, olvidar excluir un cero del denominador, quitar las barras mal) cambie la respuesta. Cuando te mande mi solución, dime si es correcta y, si no, dame un valor concreto de $x$ que esté en mi respuesta y no cumpla la inecuación, o al revés.
```

## La idea clave

Los reales se describen con tres bloques de reglas: nueve axiomas de cuerpo para la suma y el producto, tres de orden que dicen qué números son positivos y el axioma del supremo que tapa los huecos. Desde los dos primeros salen como teoremas todas las reglas de la escuela: $0 \cdot a = 0$, menos por menos es más, la desigualdad se invierte al multiplicar por un negativo, los cuadrados no son negativos y $1 > 0$; por eso un cuerpo finito no se puede ordenar. El valor absoluto mide distancias y cumple la desigualdad triangular, con igualdad cuando los sumandos no tienen signos opuestos. Una inecuación se resuelve mirando dónde cambia el signo, y $|x - a| < \varepsilon$ es un intervalo centrado en $a$.

## Pruébate

### Pruébate

- **¿Qué axioma de cuerpo no cumple $\mathbb{Z}$?**
  Respuesta: El inverso del producto (M4): por ejemplo, $2$ no tiene inverso entero.
- **¿Por qué $-1 < 0$ en cualquier cuerpo ordenado?**
  Respuesta: Porque $-1 < 0$ significa que $0 - (-1) = 1$ es positivo, y $1 > 0$ es la regla 5.
- **Si $a < b$, ¿qué relación hay entre $-3a$ y $-3b$?**
  Respuesta: $-3a > -3b$: multiplicar por un negativo invierte la desigualdad.
- **¿Cuánto vale $|a + b|$ si $a = 7$ y $b = -2$, y cuánto $|a| + |b|$?**
  Respuesta: $5$ y $9$: la desigualdad triangular es estricta porque $a$ y $b$ tienen signos opuestos.
- **¿Por qué el $-2$ no está en la solución de $\frac{x - 1}{x + 2} \ge 0$?**
  Respuesta: Porque ahí el denominador vale 0 y la expresión no está definida.
- **Escribe $|x + 1| < 0{,}1$ como intervalo.**
  Respuesta: $(-1{,}1;\ -0{,}9)$, el entorno de centro $-1$ y radio $0{,}1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuerpo ordenado no arquimediano y por qué en él existen números «infinitamente pequeños»?
   Pista: busca «non-Archimedean ordered field» y el cuerpo de las funciones racionales.
2. ¿Qué dice el teorema de Tarski sobre la teoría de los cuerpos reales cerrados, y por qué es decidible?
   Pista: busca «Tarski real closed fields decidability».
3. ¿Qué es la eliminación de cuantificadores por descomposición algebraica cilíndrica y qué programas la usan para resolver sistemas de inecuaciones?
   Pista: busca «cylindrical algebraic decomposition Collins».
4. ¿Qué significa en Lean y Mathlib la clase de los cuerpos ordenados y cómo se declara un cuerpo ordenado completo?
   Pista: busca «Mathlib ordered field ConditionallyCompleteLinearOrderedField».
5. ¿Cómo garantiza la aritmética de intervalos que el resultado de un cálculo con flotantes contiene el valor exacto, y qué es el redondeo dirigido de la norma IEEE 754?
   Pista: busca «interval arithmetic directed rounding IEEE 754».

## Para saber más

### Para saber más

- [Book of Proof](https://richardhammack.github.io/BookOfProof/) · el libro gratuito de Richard Hammack, con demostraciones sobre desigualdades y valor absoluto para quien empieza, en inglés
- [Inequality solvers en SymPy](https://docs.sympy.org/latest/modules/solvers/inequalities.html) · la documentación de solve_univariate_inequality y de las demás funciones para inecuaciones, en inglés
- [math.isclose](https://docs.python.org/3/library/math.html#math.isclose) · la documentación de Python sobre la comparación con tolerancia, en inglés
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo de David Goldberg sobre por qué los flotantes no cumplen las reglas de los reales, en inglés
