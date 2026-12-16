---
titulo: "Los números naturales y los axiomas de Peano"
curso: "Sistemas numéricos"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/mate-numeros/01-naturales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los números naturales y los axiomas de Peano

*Un niño cuenta con los dedos mucho antes de saber qué es un número, y aun así nunca se equivoca en que después del tres viene el cuatro. ¿Qué sabe, exactamente? Giuseppe Peano lo escribió en cinco axiomas: un primer número, una regla para pasar al siguiente y un principio que impide que se cuele nada más. De ahí salen la suma, el producto, el orden y todas sus propiedades, sin suponer ninguna.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-numeros/01-naturales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Contar antes de saber qué es un número

Pon tres piedras sobre la mesa. Ahora tres manzanas, tres dedos levantados, tres golpes en la puerta. Las piedras y los golpes no se parecen en nada, y sin embargo todos dicen «tres». Lo que comparten no es el material ni la forma: es que se pueden emparejar uno a uno, piedra con golpe, sin que sobre ni falte nadie. Un número natural es lo que tienen en común todas las colecciones que se emparejan así.

Esa respuesta, la de la cardinalidad, ya la conoces del [capítulo 9 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html). Este capítulo toma otro camino, más cercano a cómo aprendimos a contar: no pregunta qué es el tres, sino cómo se llega a él. Se empieza en un primer número y se avanza de uno en uno: cero, uno, dos, tres. Contar es repetir una sola operación, pasar al siguiente.

> **Imagínalo así.** Piensa en una fila de casillas pintadas en el piso, como la de un juego de rayuela que no termina. Hay una casilla de salida y, desde cada casilla, un solo salto lleva a la siguiente. Nunca se vuelve a la salida saltando hacia adelante, dos casillas distintas no caen en la misma, y toda casilla se alcanza desde la salida con suficientes saltos. Esas cuatro reglas son, casi palabra por palabra, los axiomas de Peano.

*Diagrama: **Tres maneras de llegar al tres.** A la izquierda, tres piedras y tres golpes emparejados con líneas: el tres como lo que comparten dos colecciones que se emparejan sin que sobre nada. En el centro, las marcas de conteo |, ||, |||: cada número se obtiene del anterior agregando una marca. A la derecha, la cadena $0 \to 1 \to 2 \to 3$ del sucesor: el tres es lo que se alcanza desde el cero con tres saltos. El capítulo sigue la manera del centro y de la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-2))

En este curso, como en Lógica y conjuntos, los naturales empiezan en cero: $\mathbb{N} = \{0, 1, 2, \dots\}$, y escribimos $\mathbb{N}_{\ge 1}$ para los positivos. Empezar en 0 es la costumbre de la teoría de conjuntos y de la computación; Peano empezaba en 1, y nada cambia salvo dónde está la salida.

La pregunta de fondo del curso es qué números hacen falta y por qué. En los naturales se puede sumar y multiplicar, pero no siempre restar: $3 - 5$ no tiene respuesta. Cada capítulo agrega lo que falta, y la recta numérica se va llenando.

*Diagrama: **La recta del curso, al empezar.** Una recta de $-4$ a $6$ con los naturales $0, 1, 2, \dots, 6$ marcados como puntos aislados (en morado) y el resto apagado. Debajo, la escalera de ampliaciones que recorre el curso: $\mathbb{N}$ (contar, capítulos 1 y 2), $\mathbb{Z}$ (restar, capítulo 3), $\mathbb{Q}$ (repartir, capítulos 4 y 5), $\mathbb{R}$ (medir, capítulos 6 a 9) y $\mathbb{C}$ (girar, capítulos 10 y 11). Cada peldaño contiene al anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-1))

## Los axiomas de Peano: cero, sucesor e inducción

En 1888 Richard Dedekind publicó *¿Qué son y para qué sirven los números?* (*Was sind und was sollen die Zahlen?*), con un análisis de los naturales a partir de una sola función, el paso al siguiente. Un año después Giuseppe Peano, en Turín, publicó en latín *Arithmetices principia, nova methodo exposita* (1889), con una lista de axiomas escrita en símbolos. Hoy se los conoce como axiomas de Peano, aunque las ideas de los dos coinciden en lo esencial.

**Definición 1.1** (axiomas de Peano). Un **sistema de Peano** (*Peano system*) es un conjunto $\mathbb{N}$ con un elemento $0$ y una función $S\colon \mathbb{N} \to \mathbb{N}$, la **función sucesor** (*successor function*), que cumplen:

1. $0 \in \mathbb{N}$.
2. Todo $n \in \mathbb{N}$ tiene un sucesor $S(n) \in \mathbb{N}$ (es decir, $S$ es una función de $\mathbb{N}$ en $\mathbb{N}$).
3. El $0$ no es sucesor de nadie: $S(n) \ne 0$ para todo $n$.
4. Números distintos tienen sucesores distintos: si $S(m) = S(n)$, entonces $m = n$.
5. **Axioma de inducción** (*induction axiom*): si $A \subseteq \mathbb{N}$ cumple $0 \in A$ y $n \in A \Rightarrow S(n) \in A$ para todo $n$, entonces $A = \mathbb{N}$.

Los nombres de siempre son abreviaturas: $1 = S(0)$, $2 = S(1) = S(S(0))$, $3 = S(2)$, y así. Un ejemplo de sistema de Peano son los naturales de siempre con $S(n) = n + 1$. Otro, menos obvio, son los pares $\{0, 2, 4, \dots\}$ con $S(n) = n + 2$: cumplen los cinco axiomas, con el $0$ como salida. Un contraejemplo es $\mathbb{Z}$ con $S(n) = n + 1$: falla el axioma 3, porque $0 = S(-1)$.

*Diagrama: **La cadena de Peano.** Los puntos $0, 1, 2, 3, 4, \dots$ unidos por flechas $S$, cada una de un punto al siguiente. Sobre la cadena, cada axioma señala lo que prohíbe: el 3, ninguna flecha que entre al $0$; el 4, dos flechas que lleguen al mismo punto; el 5, puntos sueltos fuera de la cadena (una isla gris con una pregunta). Lo que queda es exactamente una fila que empieza en $0$ y no termina.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-3))

Cada axioma está ahí para descartar un **impostor**: una estructura que cumple los demás y no es $\mathbb{N}$.

- Sin el axioma 3, un **ciclo** sirve: $\{0, 1, 2, 3\}$ con $S(3) = 0$, como las horas de un reloj de cuatro horas. Es inyectivo, y la inducción vale (desde $0$ se recorre todo), pero contar vuelve al principio.
- Sin el axioma 4, sirve una **cadena con cola**: $0 \to 1 \to 2 \to 3 \to 4$ y $S(4) = 2$, con la forma de la letra griega $\rho$. El $0$ no es sucesor de nadie y todo se alcanza desde el $0$, pero el $2$ es sucesor de dos números.
- Sin el axioma 5, sirven **dos cadenas**: $\mathbb{N}$ y, al lado, una copia $0', 1', 2', \dots$ El conjunto $A = \mathbb{N}$ contiene al $0$ y es cerrado por $S$, pero no es todo: la segunda cadena se coló.

> **Laboratorio interactivo: Peano y sus impostores: quita un axioma y mira un modelo que cumple los demás y no es ℕ**
>
> Elige un modelo (los naturales, un ciclo, una cadena con cola, dos cadenas o una cadena que se corta) y su tamaño. El laboratorio dibuja los puntos y las flechas del sucesor y marca qué axiomas cumple. Toca los puntos para armar un conjunto $A$ (en verde) y mira si cumple las hipótesis de la inducción: en las dos cadenas puedes armar un $A$ que las cumple sin ser todo el conjunto.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-2

*Diagrama: **Cuatro impostores y el axioma que cada uno rompe.** Cuatro recuadros, uno por modelo: un ciclo de cuatro puntos (rompe el axioma 3: una flecha entra al $0$), una cadena con cola de cinco puntos que vuelve al $2$ (rompe el 4: dos flechas llegan al $2$), dos cadenas paralelas (rompe el 5: la cadena de abajo no se alcanza desde el $0$) y una cadena que se corta en el $3$ (rompe el 2: el $3$ no tiene sucesor). En cada recuadro, la pieza que falla está en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-4))

El axioma 5 es distinto de los demás: habla de **todos** los subconjuntos de $\mathbb{N}$. Dice que $\mathbb{N}$ es lo más chico posible, nada más que lo que se alcanza desde el $0$. De él sale el método de demostración más usado sobre los naturales, que el [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html) estudia a fondo. Aquí va su primer uso.

**Proposición 1.2** (todo natural distinto de cero es un sucesor). Para todo $n \in \mathbb{N}$: si $n \ne 0$, existe $m \in \mathbb{N}$ con $n = S(m)$. Además, $S(n) \ne n$.

La idea: el conjunto de los naturales que son $0$ o un sucesor contiene al $0$ y, trivialmente, a cada sucesor; por inducción es todo $\mathbb{N}$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor).** Sea $A = \{n \in \mathbb{N} : n = 0 \text{ o } n = S(m) \text{ para algún } m\}$. Entonces $0 \in A$, y si $n \in A$, el número $S(n)$ es un sucesor, así que $S(n) \in A$. Por el axioma 5, $A = \mathbb{N}$.

Para la segunda parte, sea $B = \{n : S(n) \ne n\}$. Por el axioma 3, $S(0) \ne 0$, así que $0 \in B$. Si $n \in B$ y fuera $S(S(n)) = S(n)$, por el axioma 4 sería $S(n) = n$, contra $n \in B$; luego $S(n) \in B$. Por el axioma 5, $B = \mathbb{N}$. $\blacksquare$

∎

¿Hay muchos sistemas de Peano distintos? Los pares con $n \mapsto n+2$ lo son, pero solo cambian los nombres: $0 \mapsto 0$, $1 \mapsto 2$, $2 \mapsto 4$. Dedekind demostró en 1888 que siempre es así: dos sistemas de Peano cualesquiera son copias uno del otro (lo veremos al final de la próxima sección). Por eso tiene sentido decir «los» naturales.

## Definir la suma y el producto por recursión

Los axiomas no mencionan la suma. ¿Cómo se define $2 + 3$ si solo se sabe pasar al siguiente? Como lo hace un niño que cuenta con los dedos: «dos… y tres más: tres, cuatro, cinco». Sumar $3$ es avanzar tres veces. Sumar $0$ es no moverse, y sumar el sucesor de $b$ es sumar $b$ y avanzar una vez más.

**Definición 1.3** (suma). La **suma** (*addition*) de naturales es la operación $+$ definida, para todo $a$, por las dos reglas

$$
a + 0 = a, \qquad a + S(b) = S(a + b).\tag{1.1}
$$

La definición es **recursiva** (*recursive*): la segunda regla define la suma con $S(b)$ usando la suma con $b$, un caso más chico. Con ella:

$$
\begin{aligned}
2 + 3 &= 2 + S(2) = S(2 + 2) = S(2 + S(1)) = S(S(2 + 1)) \\
&= S(S(2 + S(0))) = S(S(S(2 + 0))) = S(S(S(2))) = 5.
\end{aligned}
$$

En particular, $a + 1 = a + S(0) = S(a + 0) = S(a)$: el sucesor es «sumar uno», y desde ahora escribimos $n + 1$ y $S(n)$ indistintamente.

*Diagrama: **Desplegar $2 + 3$ con las dos reglas.** Una escalera de siete renglones. Cada renglón aplica una regla a la expresión del anterior: tres veces la regla $a + S(b) = S(a + b)$ (en morado), que saca una $S$ hacia afuera y baja el segundo sumando en uno, una vez la regla $a + 0 = a$ (en verde) y, al final, la lectura de $S(S(S(2)))$ como $5$. A la derecha, la recta con el $2$ y tres saltos hasta el $5$.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-5))

**Definición 1.4** (producto). El **producto** (*multiplication*) de naturales se define, para todo $a$, por

$$
a \cdot 0 = 0, \qquad a \cdot S(b) = a \cdot b + a.\tag{1.2}
$$

Multiplicar por $b + 1$ es multiplicar por $b$ y sumar una vez más $a$: el producto es suma repetida. Por ejemplo, $2 \cdot 3 = 2 \cdot 2 + 2 = (2 \cdot 1 + 2) + 2 = ((2 \cdot 0 + 2) + 2) + 2 = 6$. De la misma forma se define la potencia, $a^0 = 1$ y $a^{S(b)} = a^b \cdot a$: es producto repetido.

> **Laboratorio interactivo: La máquina de Peano: arma 2 + 3 y 2 · 3 aplicando solo la regla del sucesor, paso a paso**
>
> Elige la operación y los números $a$ y $b$, y pulsa «Un paso» para aplicar una regla. Cada renglón muestra qué regla se usó y la recta marca dónde va la cuenta. El contador dice cuántas reglas aplicaste. Prueba $2 + 3$ y $3 + 2$: dan lo mismo, pero no por el mismo camino.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-1

¿Por qué estas reglas definen de verdad una operación, una sola, en todo $\mathbb{N}$? Que la definición se refiera a sí misma parece un círculo. No lo es, y la razón es el axioma de inducción.

**Teorema 1.5** (teorema de recursión). Sean $X$ un conjunto, $x_0 \in X$ y $g\colon X \to X$ una función. Existe una única función $f\colon \mathbb{N} \to X$ con

$$
f(0) = x_0, \qquad f(S(n)) = g(f(n)) \text{ para todo } n.
$$

Es el **teorema de recursión** (*recursion theorem*). La idea: la función buscada es la menor relación que contiene a $(0, x_0)$ y pasa de $(n, x)$ a $(S(n), g(x))$; la inducción muestra que a cada $n$ le toca un solo valor.

**Demostración · [Teorema 1.5](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-recursion).** *Unicidad.* Si $f$ y $f'$ cumplen las dos ecuaciones, sea $A = \{n : f(n) = f'(n)\}$. Está el $0$, porque $f(0) = x_0 = f'(0)$, y si $n \in A$, $f(S(n)) = g(f(n)) = g(f'(n)) = f'(S(n))$. Por el axioma 5, $A = \mathbb{N}$.

*Existencia.* Llamemos **admisible** a una relación $R \subseteq \mathbb{N} \times X$ con $(0, x_0) \in R$ y tal que $(n, x) \in R \Rightarrow (S(n), g(x)) \in R$. $\mathbb{N} \times X$ es admisible; sea $F$ la intersección de todas las admisibles, que también lo es. Probamos por inducción que para cada $n$ hay exactamente un $x$ con $(n, x) \in F$. Hay al menos uno: el conjunto de los $n$ que tienen alguno contiene al $0$ y es cerrado por $S$. Para $n = 0$ hay uno solo: si $(0, y) \in F$ con $y \ne x_0$, quitar el par $(0, y)$ deja una relación admisible, porque ningún par de la forma $(S(n), g(x))$ es $(0, y)$ (axioma 3); eso contradice que $F$ es la menor. Si para $n$ hay un único $x$, y $(S(n), y) \in F$ con $y \ne g(x)$, quitar $(S(n), y)$ deja una relación admisible: el único par que la admisibilidad exige con primera coordenada $S(n)$ es $(S(n), g(x))$, porque si $S(m) = S(n)$ entonces $m = n$ (axioma 4). Otra vez contradice que $F$ es la menor. Así $F$ es una función, y cumple las dos ecuaciones por ser admisible. $\blacksquare$

∎

Para la suma, se fija $a$ y se aplica el teorema con $X = \mathbb{N}$, $x_0 = a$ y $g = S$: sale la función $b \mapsto a + b$. Para el producto, $x_0 = 0$ y $g(x) = x + a$. La demostración usa los axiomas 3, 4 y 5: en un ciclo no se puede definir así la suma, porque al volver al $0$ la regla le pediría otro valor.

**Corolario 1.6** (Dedekind: todos los sistemas de Peano son iguales). Si $(\mathbb{N}, 0, S)$ y $(N', 0', S')$ son sistemas de Peano, existe una biyección $h\colon \mathbb{N} \to N'$ con $h(0) = 0'$ y $h(S(n)) = S'(h(n))$.

**Demostración · [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-categoricidad).** El teorema de recursión da $h\colon \mathbb{N} \to N'$ con $h(0) = 0'$ y $h(S(n)) = S'(h(n))$, y aplicado a $N'$ da $k\colon N' \to \mathbb{N}$ con $k(0') = 0$ y $k(S'(m)) = S(k(m))$. La composición $k \circ h$ cumple $k(h(0)) = 0$ y $k(h(S(n))) = S(k(h(n)))$, igual que la identidad de $\mathbb{N}$; por la unicidad del teorema, $k \circ h = \mathrm{id}$. Del mismo modo $h \circ k = \mathrm{id}$, así que $h$ es biyectiva. $\blacksquare$

∎

> **Laboratorio interactivo: Contador de sucesores: compara cuántas veces se aplica S para calcular a + b, a · b y aᵇ y mira la gráfica de pasos crecer**
>
> Mueve $a$ y $b$. El laboratorio cuenta cuántas veces se aplica $S$ si se calcula todo con las reglas recursivas: $a + b$, $a \cdot b$ y $a^b$ (contando también la $S$ de $1 = S(0)$). Las barras usan escala logarítmica: cada raya es diez veces la anterior. La lectura da la cifra exacta y cuánto tardaría una computadora que aplica mil millones de $S$ por segundo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-3

Contar sucesores no es una curiosidad: muestra por qué nadie calcula así. Para $a + b$ se aplican $b$ sucesores; para $a \cdot b$, $a \cdot b$; para $a^b$, más de $a^b$. Con $a = 10$ y $b = 20$, la potencia exige más de $10^{20}$ pasos, más de tres mil años a mil millones por segundo. Las computadoras representan los números en base 2 y suman cifra por cifra, con un costo proporcional a la cantidad de cifras, no al tamaño del número. La definición de Peano dice **qué** es la suma; la escritura posicional, **cómo** calcularla rápido.

### Práctica (en la terminal): Los naturales de Peano en Python: una clase Nat con suma y producto por recursión

Vas a crear la carpeta del curso, `numeros`, con un entorno virtual de Python y la biblioteca de álgebra simbólica **SymPy**, que usarán los capítulos siguientes junto con los módulos `fractions` y `decimal`. Necesitas Python 3.10 o más reciente. Las prácticas de todo el curso usan esta misma carpeta.

```
# Windows
mkdir $HOME\numeros
cd $HOME\numeros
python -m venv .venv
.venv\Scripts\activate
pip install sympy

# macOS y Linux
mkdir -p ~/numeros
cd ~/numeros
python3 -m venv .venv
source .venv/bin/activate
pip install sympy
```

1. Guarda este programa como `peano.py` dentro de `numeros`. Un `Nat` guarda solo a su anterior: el cero no tiene, y `S()` crea un número nuevo que apunta al actual. La suma y el producto son las dos reglas de [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y [(1.2)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-producto), escritas tal cual.

```
"""Los naturales de Peano como cadenas de sucesores: suma y producto por recursión.

Uso: python peano.py
"""
from itertools import product

class Nat:
    """Un natural es CERO o el sucesor S(n) de otro natural."""

    def __init__(self, anterior=None):
        self.anterior = anterior          # None solo para el cero

    def S(self):
        return Nat(self)

    def es_cero(self):
        return self.anterior is None

    def __add__(self, otro):              # a + 0 = a ;  a + S(b) = S(a + b)
        if otro.es_cero():
            return self
        return (self + otro.anterior).S()

    def __mul__(self, otro):              # a · 0 = 0 ;  a · S(b) = a · b + a
        if otro.es_cero():
            return CERO
        return self * otro.anterior + self

    def __eq__(self, otro):               # iguales si tienen la misma cantidad de S
        if self.es_cero() or otro.es_cero():
            return self.es_cero() and otro.es_cero()
        return self.anterior == otro.anterior

    def __int__(self):                    # contar las S (solo para mostrar)
        return 0 if self.es_cero() else 1 + int(self.anterior)

    def __repr__(self):
        k = int(self)
        return "0" if k == 0 else "S(" * k + "0" + ")" * k

CERO = Nat()

def nat(k):
    """El natural S(S(...S(0)...)) con k sucesores."""
    n = CERO
    for _ in range(k):
        n = n.S()
    return n

dos, tres = nat(2), nat(3)
print("2 =", dos, " 3 =", tres)
print("2 + 3 =", dos + tres, "=", int(dos + tres))
print("2 · 3 =", int(dos * tres), " 3 · 2 =", int(tres * dos))

# Ninguna de estas propiedades está programada: solo hay dos reglas por operación
N = [nat(k) for k in range(8)]
conm_suma = all(a + b == b + a for a, b in product(N, repeat=2))
asoc_suma = all((a + b) + c == a + (b + c) for a, b, c in product(N, repeat=3))
conm_prod = all(a * b == b * a for a, b in product(N, repeat=2))
distrib = all(a * (b + c) == a * b + a * c for a, b, c in product(N, repeat=3))
print("Probado en 0..7: conmutativa +", conm_suma, "| asociativa +", asoc_suma,
      "| conmutativa ·", conm_prod, "| distributiva", distrib)

# Contar cuántas veces se aplica S en a + b y en a · b
cuenta = 0
_S = Nat.S
def S_contado(self):
    global cuenta
    cuenta += 1
    return _S(self)
Nat.S = S_contado
for a, b in [(2, 3), (3, 2), (5, 4), (4, 5)]:
    x, y = nat(a), nat(b)
    cuenta = 0; x + y; s = cuenta
    cuenta = 0; x * y; p = cuenta
    print(f"a = {a}, b = {b}: S se aplica {s} veces en a + b y {p} veces en a · b")
```

2. Córrelo:

```
# Windows
python peano.py

# macOS y Linux
python3 peano.py
```

En esta máquina, la salida fue:

```
2 = S(S(0))  3 = S(S(S(0)))
2 + 3 = S(S(S(S(S(0))))) = 5
2 · 3 = 6  3 · 2 = 6
Probado en 0..7: conmutativa + True | asociativa + True | conmutativa · True | distributiva True
a = 2, b = 3: S se aplica 3 veces en a + b y 6 veces en a · b
a = 3, b = 2: S se aplica 2 veces en a + b y 6 veces en a · b
a = 5, b = 4: S se aplica 4 veces en a + b y 20 veces en a · b
a = 4, b = 5: S se aplica 5 veces en a + b y 20 veces en a · b
```

**Qué observar:** el programa nunca dice que la suma sea conmutativa ni asociativa, y sin embargo las cuatro propiedades salen `True` en todos los casos de 0 a 7: salen de la recursión. Comprobar 512 casos no es demostrarlas para todos los naturales; eso lo hace la sección siguiente. Fíjate también en el costo: $2 + 3$ aplica 3 sucesores y $3 + 2$ solo 2, porque la recursión baja por el segundo sumando, aunque el resultado sea el mismo; el producto aplica exactamente $a \cdot b$.

## Demostrar las propiedades: asociativa, conmutativa y distributiva

Que $2 + 3 = 3 + 2$ se comprueba con la máquina. Que $a + b = b + a$ para **todos** los naturales hay que demostrarlo, y la única herramienta es el axioma 5. El esquema es siempre el mismo: se fija lo que no interesa, se forma el conjunto de los $b$ para los que vale la propiedad y se ve que contiene al $0$ y es cerrado por $S$. Las propiedades que vamos a demostrar son la **asociativa** (*associative*, $(a+b)+c = a+(b+c)$), la **conmutativa** (*commutative*, $a+b = b+a$) y la **distributiva** (*distributive*, $a(b+c) = ab+ac$). Al razonar así, «supongamos que vale para $b$» se llama **hipótesis inductiva** (*inductive hypothesis*).

**Proposición 1.7** (la suma es asociativa). Para todos $a, b, c \in \mathbb{N}$, $(a + b) + c = a + (b + c)$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-asociativa).** Fijamos $a$ y $b$, e inducimos sobre $c$. Para $c = 0$: $(a + b) + 0 = a + b = a + (b + 0)$, usando dos veces $x + 0 = x$. Si vale para $c$:

$$
(a + b) + S(c) = S((a + b) + c) = S(a + (b + c)) = a + S(b + c) = a + (b + S(c)),
$$

donde la primera, la tercera y la cuarta igualdad son la segunda regla de [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y la segunda es la hipótesis inductiva. $\blacksquare$

∎

La conmutativa es más delicada, porque la definición no trata igual a los dos sumandos: la recursión baja por el de la derecha. Hacen falta dos lemas que dicen cómo se porta el sumando de la izquierda.

**Lema 1.8** (el cero y el sucesor a la izquierda). Para todos $a, b \in \mathbb{N}$: (1) $0 + b = b$; (2) $S(a) + b = S(a + b)$.

**Demostración · [Lema 1.8](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-lemas-suma).** (1) Por inducción sobre $b$: $0 + 0 = 0$, y si $0 + b = b$, entonces $0 + S(b) = S(0 + b) = S(b)$.

(2) Fijamos $a$ e inducimos sobre $b$. Para $b = 0$: $S(a) + 0 = S(a) = S(a + 0)$. Si $S(a) + b = S(a + b)$, entonces $S(a) + S(b) = S(S(a) + b) = S(S(a + b)) = S(a + S(b))$, usando la definición, la hipótesis inductiva y otra vez la definición. $\blacksquare$

∎

**Teorema 1.9** (la suma es conmutativa). Para todos $a, b \in \mathbb{N}$, $a + b = b + a$.

La idea: inducción sobre $b$; el lema (1) da el caso base y el lema (2) permite pasar la $S$ del otro lado.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-conmutativa).** Fijamos $a$. Para $b = 0$: $a + 0 = a = 0 + a$, por la definición y el lema (1). Si $a + b = b + a$, entonces

$$
a + S(b) = S(a + b) = S(b + a) = S(b) + a,
$$

por la definición, la hipótesis inductiva y el lema (2). $\blacksquare$

∎

> **Laboratorio interactivo: La conmutativa por inducción, animada: sigue la demostración de a + b = b + a con la hipótesis inductiva resaltada en cada línea**
>
> Elige $a$ y $b$ y avanza con «Siguiente línea». La demostración de $a + b = b + a$ se apoya en la de $a + (b-1) = (b-1) + a$, que se apoya en la anterior, hasta llegar al caso base $a + 0 = 0 + a$. Cada renglón muestra la igualdad general y la misma igualdad con tus números; la hipótesis inductiva que se usa está resaltada y su flecha apunta al renglón donde se demostró.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-4

*Diagrama: **Qué propiedad se demuestra con cuál.** Un grafo de dependencias. Arriba, las definiciones de la suma y del producto y el axioma 5. De ahí salen la asociativa de la suma y los dos lemas del cero y del sucesor a la izquierda; los lemas llevan a la conmutativa de la suma. La conmutativa y la asociativa de la suma llevan a la distributiva; la distributiva, a la asociativa del producto y, con dos lemas parecidos para el producto, a la conmutativa del producto. Cada flecha es un «se usa en».* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-7))

Las otras propiedades siguen el mismo esquema. Las demostramos una y dejamos las demás como ejercicios, porque son el mejor entrenamiento para el capítulo 2.

**Proposición 1.10** (propiedad distributiva). Para todos $a, b, c \in \mathbb{N}$, $a \cdot (b + c) = a \cdot b + a \cdot c$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-distributiva).** Fijamos $a$ y $b$, e inducimos sobre $c$. Para $c = 0$: $a \cdot (b + 0) = a \cdot b = a \cdot b + 0 = a \cdot b + a \cdot 0$. Si vale para $c$:

$$
a \cdot (b + S(c)) = a \cdot S(b + c) = a \cdot (b + c) + a = (a \cdot b + a \cdot c) + a = a \cdot b + (a \cdot c + a) = a \cdot b + a \cdot S(c),
$$

usando la definición de la suma, la del producto, la hipótesis inductiva, la asociativa de la suma y otra vez la definición del producto. $\blacksquare$

∎

Con la distributiva salen la asociativa del producto, $(a \cdot b) \cdot c = a \cdot (b \cdot c)$, y la conmutativa, $a \cdot b = b \cdot a$ (ejercicios 1.4 y 1.5). La distributiva por la derecha, $(a + b) \cdot c = a \cdot c + b \cdot c$, se deduce de la conmutativa del producto. Dos propiedades más completan la lista, con la misma técnica; la primera es la **cancelación** (*cancellation*):

**Proposición 1.11** (cancelación). Para todos $a, b, c \in \mathbb{N}$: si $a + c = b + c$, entonces $a = b$. Si $a + b = 0$, entonces $a = b = 0$. Si $a \cdot b = 0$, entonces $a = 0$ o $b = 0$.

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-cancelacion).** La primera, por inducción sobre $c$: con $c = 0$ no hay nada que probar, y si $a + S(c) = b + S(c)$, entonces $S(a + c) = S(b + c)$ y, por el axioma 4, $a + c = b + c$; la hipótesis inductiva da $a = b$. Para la segunda, si $b \ne 0$, por la [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor) es $b = S(m)$ y $a + b = S(a + m) \ne 0$ por el axioma 3; así $b = 0$, y entonces $a = a + 0 = 0$. Para la tercera, si $b = S(m)$ y $a \ne 0$, entonces $a \cdot b = a \cdot m + a$, que no es $0$ por la segunda parte. $\blacksquare$

∎

*Diagrama: **El producto como rectángulo.** A la izquierda, $2 \cdot 3$ como un rectángulo de 2 filas y 3 columnas de cuadritos: la recursión $a \cdot S(b) = a \cdot b + a$ agrega una columna de $a$ cuadritos cada vez (las tres columnas en tonos distintos). A la derecha, el mismo rectángulo girado: 3 filas y 2 columnas, los mismos 6 cuadritos. El giro sugiere que $2 \cdot 3 = 3 \cdot 2$; la demostración por inducción lo garantiza para todos los naturales, aun los que no se pueden dibujar.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-6))

## El orden de los naturales

¿Cuándo un natural es menor que otro? Cuando para llegar al segundo hay que avanzar desde el primero. En la rayuela, la casilla 3 está antes de la 7 porque desde la 3 se llega a la 7 con cuatro saltos. Dar $c$ saltos desde $a$ es sumarle $c$.

**Definición 1.12** (orden de los naturales). Para $a, b \in \mathbb{N}$, $a \le b$ si existe $c \in \mathbb{N}$ con $a + c = b$. Escribimos $a < b$ si $a \le b$ y $a \ne b$.

Ejemplo: $3 \le 7$ con $c = 4$, y $0 \le b$ para todo $b$, con $c = b$ (lema (1)). Contraejemplo: $7 \le 3$ es falso. Si fuera $7 + c = 3$, entonces $3 + (4 + c) = 3 = 3 + 0$, y la cancelación daría $4 + c = 0$, que obliga a $4 = 0$. El número $c$ es único cuando existe, por la cancelación, y es la **diferencia** $b - a$: en $\mathbb{N}$, restar solo tiene sentido cuando $a \le b$.

**Teorema 1.13** (el orden de los naturales es total). La relación $\le$ es un **orden total** (*total order*) en $\mathbb{N}$: para todos $a, b, c$,

1. $a \le a$ (reflexiva);
2. si $a \le b$ y $b \le a$, entonces $a = b$ (antisimétrica);
3. si $a \le b$ y $b \le c$, entonces $a \le c$ (transitiva);
4. $a \le b$ o $b \le a$ (total).

La idea: las tres primeras son cuentas con la definición; la cuarta es una inducción sobre $b$.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-orden-total).** (1) $a + 0 = a$. (2) Si $a + c = b$ y $b + d = a$, entonces $a + (c + d) = a = a + 0$, y por la cancelación $c + d = 0$, así que $c = d = 0$ y $a = b$. (3) Si $a + u = b$ y $b + v = c$, entonces $a + (u + v) = (a + u) + v = c$ por la asociativa. (4) Fijamos $a$ e inducimos sobre $b$. Para $b = 0$, $0 \le a$. Si $a \le b$ o $b \le a$: en el primer caso $a + c = b$ y $a + S(c) = S(b)$, así que $a \le S(b)$. En el segundo, $b + c = a$; si $c = 0$, entonces $a = b$ y $a \le S(b)$ con $1$; si $c = S(d)$, entonces $S(b) + d = S(b + d) = b + S(d) = a$ por el lema (2), así que $S(b) \le a$. $\blacksquare$

∎

Los órdenes totales y sus propiedades se estudian en el [capítulo 8 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html); aquí basta saber que $\le$ es uno. Además, el orden se lleva bien con las operaciones y no deja huecos entre un número y su sucesor:

**Proposición 1.14** (compatibilidad y sucesor inmediato). Para todos $a, b, d \in \mathbb{N}$: (1) si $a \le b$, entonces $a + d \le b + d$ y $a \cdot d \le b \cdot d$; (2) $a < b$ si y solo si $S(a) \le b$; en particular, no hay ningún natural $x$ con $a < x < S(a)$.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-compatible).** (1) Si $a + c = b$, entonces $(a + d) + c = b + d$ por la asociativa y la conmutativa, y $a \cdot d + c \cdot d = b \cdot d$ por la distributiva por la derecha (que sale de la conmutativa del producto). (2) Si $a < b$, hay $c$ con $a + c = b$ y $c \ne 0$, porque $a \ne b$; por la [Proposición 1.2](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-sucesor), $c = S(d)$ y $S(a) + d = S(a + d) = a + S(d) = b$, así que $S(a) \le b$. Al revés, si $S(a) + d = b$, entonces $a + S(d) = b$, y $a \ne b$ porque $S(d) \ne 0$ y la cancelación impide $a + S(d) = a + 0$. Si fuera $a < x < S(a)$, por (2) sería $S(a) \le x$ y $x < S(a)$, contra la antisimetría. $\blacksquare$

∎

> **Laboratorio interactivo: El orden por la suma: a ≤ b si existe c con a + c = b; arrastra a y b y mira la barra c que los separa aparecer o desaparecer**
>
> Arrastra los puntos $a$ y $b$ sobre la recta (o usa los deslizadores). Si $a \le b$, aparece la barra verde de largo $c$ con $a + c = b$; si no, la barra se dibuja del otro lado, de $b$ a $a$, y la lectura explica por qué no hay $c$ para $a \le b$. Mueve $d$ para trasladar los dos puntos a la vez: la barra $c$ no cambia de largo.
>
> Se usa en la página: https://aaramirez.github.io/mate-numeros/01-naturales.html#01-lab-5

*Diagrama: **El orden se lee como una barra.** Arriba, la recta de $0$ a $10$ con $a = 3$ y $b = 7$ y una barra verde de largo $c = 4$ entre ellos: $3 + 4 = 7$, así que $3 \le 7$. En el medio, los mismos puntos trasladados en $d = 2$: $5$ y $9$, con la misma barra de largo 4 (compatibilidad con la suma). Abajo, $a = 4$ y su sucesor $5$, sin ningún natural entre ellos: el punto $4{,}5$ tachado no es un natural.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-8))

Este orden tiene una propiedad que $\mathbb{Z}$ y los racionales no tienen: todo subconjunto no vacío de $\mathbb{N}$ tiene un elemento mínimo. Es el **principio del buen orden** (*well-ordering principle*), y el [capítulo 2](https://aaramirez.github.io/mate-numeros/02-induccion.html) demuestra que, junto con lo que ya sabemos, equivale al axioma de inducción.

## Un modelo con conjuntos: los naturales de von Neumann (en Lógica y conjuntos)

Los axiomas de Peano dicen cómo se portan los naturales, pero no dicen qué son. ¿Existe siquiera un sistema de Peano? Si todo en matemática es un conjunto, debería poder construirse uno con conjuntos. John von Neumann dio en 1923 la construcción que se usa hoy: cada natural es el conjunto de los anteriores,

$$
0 = \varnothing,\quad 1 = \{0\},\quad 2 = \{0, 1\},\quad 3 = \{0, 1, 2\},\quad S(n) = n \cup \{n\}.
$$

El axioma del infinito de la teoría de conjuntos garantiza que existe un conjunto que contiene al $\varnothing$ y es cerrado por $S$; el menor de ellos, $\omega$, cumple los cinco axiomas, y el orden resulta ser la pertenencia: $m < n$ si y solo si $m \in n$. Todo eso está construido y demostrado en el [capítulo 11 de Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/11-paradojas-y-zfc.html), y no lo repetimos. Lo que importa aquí es la consecuencia: por la [Corolario 1.6](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-categoricidad), $\omega$ es una copia de cualquier otro sistema de Peano. Desde ahora, $\mathbb{N}$ es ese sistema, y los capítulos siguientes construirán los demás números a partir de él.

*Diagrama: **De contar a demostrar: una línea de tiempo.** Grassmann define la suma y el producto por recursión en su *Lehrbuch der Arithmetik* (1861); Peirce da una axiomática de la aritmética (1881); Dedekind publica *Was sind und was sollen die Zahlen?* (1888); Peano, *Arithmetices principia* (1889); von Neumann, los naturales como conjuntos (1923); Skolem, un modelo no estándar de la aritmética de primer orden (1933). Abajo, en una franja gris, dónde vive hoy cada idea: los naturales recursivos de Lean, los enteros sin límite de Python y el curso de Lógica matemática avanzada.* ([ver el diagrama](https://aaramirez.github.io/mate-numeros/01-naturales.html#01-diagrama-9))

Queda un detalle sutil. El axioma 5 habla de todos los subconjuntos de $\mathbb{N}$. Si se lo debilita a los subconjuntos que se pueden describir con una fórmula de la lógica de primer orden, la **aritmética de Peano** (*Peano arithmetic*) resultante admite **modelos no estándar** (*non-standard models*): estructuras que cumplen todos los axiomas así escritos y tienen, además de $0, 1, 2, \dots$, números «infinitamente grandes». Thoralf Skolem construyó uno en 1933. Eso, y los teoremas de incompletitud de Gödel sobre la aritmética, se estudian en [Lógica matemática avanzada](https://aaramirez.github.io/mate-logica-matematica-avanzada/temario.html).

> **En la práctica.** **Los naturales dentro de una computadora.** En Python, `int` no tiene tope: `2**1000` da un número de 302 cifras exacto, porque el intérprete guarda los enteros grandes como una lista de bloques de bits y la alarga cuando hace falta. En C o en Java, un entero sin signo de 64 bits es otra cosa: llega hasta $2^{64} - 1$ y el sucesor del último vuelve al $0$. Es el ciclo de los impostores, el que rompe el axioma 3, y causa errores reales de **desbordamiento** (*overflow*). En los asistentes de demostración la definición es la de este capítulo, letra por letra: en Lean, `Nat` es un tipo inductivo con dos constructores, `zero` y `succ`, y `Nat.add` está definida por las reglas `a + 0 = a` y `a + succ b = succ (a + b)`. Teoremas como `Nat.add_comm` se demuestran por inducción, y el «Natural Number Game» enseña a escribirlos uno por uno.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula $3 + 2$ y $3 \cdot 2$ desplegando solo las reglas [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) y [(1.2)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-producto), escribiendo cada paso. ¿Cuántas veces aplicaste la regla $a + S(b) = S(a + b)$ en cada cuenta?

**Pista.** $2 = S(1)$ y $1 = S(0)$. En el producto aparecen sumas que también hay que desplegar.

**Solución.** $3 + 2 = 3 + S(1) = S(3 + 1) = S(3 + S(0)) = S(S(3 + 0)) = S(S(3)) = 5$: dos veces. $3 \cdot 2 = 3 \cdot S(1) = 3 \cdot 1 + 3 = (3 \cdot 0 + 3) + 3 = (0 + 3) + 3$. La suma $0 + 3$ aplica la regla tres veces y da $3$; la suma $3 + 3$ la aplica otras tres y da $6$. En total, seis veces, como $a \cdot b = 3 \cdot 2$.

**Ejercicio 1.2** ★☆☆. Di cuáles de los axiomas de Peano cumple cada estructura: (a) $\{0, 1, 2\}$ con $S(0) = 1$, $S(1) = 2$, $S(2) = 2$; (b) los naturales con $S(n) = n + 2$; (c) los enteros $\{\dots, -1, 0, 1, \dots\}$ con $S(n) = n + 1$.

**Pista.** Para el axioma 5, pregúntate qué se alcanza desde el $0$ aplicando $S$.

**Solución.** (a) Cumple 1, 2, 3 y 5 (desde el $0$ se alcanzan los tres), y falla el 4: $S(1) = S(2)$ con $1 \ne 2$. (b) Cumple 1 a 4 y falla el 5: el conjunto de los pares contiene al $0$ y es cerrado por $S$, pero no es todo. (c) Cumple 1, 2 y 4; falla el 3, porque $S(-1) = 0$, y falla el 5: los naturales contienen al $0$ y son cerrados por $S$ sin ser todos los enteros.

**Ejercicio 1.3** ★☆☆. Demuestra que $a \cdot 1 = a$ y $1 \cdot a = a$ para todo natural $a$.

**Pista.** La primera sale directo de la definición. Para la segunda, induce sobre $a$.

**Solución.** $a \cdot 1 = a \cdot S(0) = a \cdot 0 + a = 0 + a = a$, por el lema (1). Para $1 \cdot a = a$, inducción sobre $a$: $1 \cdot 0 = 0$, y si $1 \cdot a = a$, entonces $1 \cdot S(a) = 1 \cdot a + 1 = a + 1 = S(a)$.

**Ejercicio 1.4** ★★☆. Demuestra que el producto es asociativo: $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.

**Pista.** Induce sobre $c$. En el paso usarás la distributiva [Proposición 1.10](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-distributiva).

**Solución.** Para $c = 0$ los dos lados valen $0$. Si vale para $c$: $(a \cdot b) \cdot S(c) = (a \cdot b) \cdot c + a \cdot b = a \cdot (b \cdot c) + a \cdot b = a \cdot (b \cdot c + b) = a \cdot (b \cdot S(c))$, usando la definición, la hipótesis inductiva, la distributiva y otra vez la definición.

**Ejercicio 1.5** ★★☆. Demuestra que el producto es conmutativo. Primero prueba los lemas $0 \cdot b = 0$ y $S(a) \cdot b = a \cdot b + b$.

**Pista.** Son los análogos de los lemas de la suma. El segundo se prueba por inducción sobre $b$ y usa la asociativa y la conmutativa de la suma.

**Solución.** $0 \cdot b = 0$: $0 \cdot 0 = 0$ y $0 \cdot S(b) = 0 \cdot b + 0 = 0$. Para $S(a) \cdot b = a \cdot b + b$, inducción sobre $b$: con $b = 0$ los dos lados son $0$. Si vale para $b$, $S(a) \cdot S(b) = S(a) \cdot b + S(a) = (a \cdot b + b) + S(a) = a \cdot b + S(b + a) = a \cdot b + S(a + b) = (a \cdot b + a) + S(b) = a \cdot S(b) + S(b)$, reordenando con la asociativa, la conmutativa y la definición de la suma. Ahora la conmutativa, por inducción sobre $b$: $a \cdot 0 = 0 = 0 \cdot a$, y si $a \cdot b = b \cdot a$, entonces $a \cdot S(b) = a \cdot b + a = b \cdot a + a = S(b) \cdot a$.

**Ejercicio 1.6** ★★☆. Demuestra que si $a \le b$ y $c \le d$, entonces $a + c \le b + d$, y que si $a \cdot c = b \cdot c$ con $c \ne 0$, entonces $a = b$.

**Pista.** Para la segunda, usa que el orden es total y escribe $b = a + e$ (o $a = b + e$) con la cancelación.

**Solución.** Si $a + u = b$ y $c + v = d$, entonces $(a + c) + (u + v) = b + d$, reordenando. Para la segunda, por el orden total podemos suponer $a \le b$, con $a + e = b$. Entonces $a \cdot c + e \cdot c = b \cdot c = a \cdot c = a \cdot c + 0$, y por la cancelación de la suma $e \cdot c = 0$. Como $c \ne 0$, por la [Proposición 1.11](https://aaramirez.github.io/mate-numeros/01-naturales.html#c01-cancelacion) $e = 0$ y $a = b$.

**Ejercicio 1.7** ★★★. El teorema de recursión necesita el axioma 3. En el ciclo $\{0, 1\}$ con $S(0) = 1$ y $S(1) = 0$, que cumple los axiomas 1, 2, 4 y 5, intenta definir $f\colon \{0, 1\} \to \mathbb{N}$ por $f(0) = 0$ y $f(S(n)) = f(n) + 1$ («cuántos saltos llevo»). ¿Qué pasa? ¿Existe alguna función que cumpla esas dos ecuaciones?

**Pista.** Calcula $f(1) = f(S(0))$ y después $f(0) = f(S(1))$.

**Solución.** $f(1) = f(S(0)) = f(0) + 1 = 1$, y entonces $f(0) = f(S(1)) = f(1) + 1 = 2$, pero también $f(0) = 0$. Ninguna función cumple las dos ecuaciones: el teorema de recursión falla. En la demostración del teorema, el paso que usa el axioma 3 es justo el que asegura que el $0$ recibe un solo valor; en el ciclo, el $0$ es también un sucesor y recibe un segundo valor. Por eso en un ciclo no se puede definir la suma con las reglas [(1.1)](https://aaramirez.github.io/mate-numeros/01-naturales.html#eq:c01-suma) sin contradicciones como esta.

**Ejercicio 1.8** ★★★. Demuestra que $a^{b + c} = a^b \cdot a^c$ y $(a^b)^c = a^{b \cdot c}$, con la potencia definida por $a^0 = 1$ y $a^{S(b)} = a^b \cdot a$.

**Pista.** Las dos por inducción sobre $c$, usando la asociativa y la conmutativa del producto.

**Solución.** Para la primera, con $c = 0$: $a^{b+0} = a^b = a^b \cdot 1 = a^b \cdot a^0$. Si vale para $c$, $a^{b + S(c)} = a^{S(b + c)} = a^{b + c} \cdot a = (a^b \cdot a^c) \cdot a = a^b \cdot (a^c \cdot a) = a^b \cdot a^{S(c)}$. Para la segunda, con $c = 0$ los dos lados valen $1$. Si vale para $c$, $(a^b)^{S(c)} = (a^b)^c \cdot a^b = a^{b \cdot c} \cdot a^b = a^{b \cdot c + b} = a^{b \cdot S(c)}$, por la primera parte.

## Con la IA

### Prompt para la IA: Revisa mi inducción

```
Voy a demostrar por inducción una propiedad de la suma o del producto de naturales usando solo las reglas $a + 0 = a$, $a + S(b) = S(a + b)$, $a \cdot 0 = 0$, $a \cdot S(b) = a \cdot b + a$ y lo que ya haya demostrado. Revisa cada igualdad y dime qué regla, qué lema o qué hipótesis inductiva justifica cada una. Si uso algo que todavía no está demostrado (por ejemplo, la conmutativa antes de probarla), señálalo, pero no me des la corrección hasta que lo intente de nuevo.
```

### Prompt para la IA: Inventa impostores

```
Propónme estructuras con un punto de partida y una flecha «siguiente» (ciclos, ramas, cadenas que se cortan, copias de los naturales con cosas agregadas) y pídeme que diga cuáles de los cinco axiomas de Peano cumple cada una. Después de cada respuesta, dime si acerté y muéstrame el conjunto que rompe la inducción cuando corresponda.
```

## La idea clave

Los naturales no se definen diciendo qué son, sino cómo se portan: un primer número, una función sucesor inyectiva que nunca vuelve al cero y el axioma de inducción, que deja fuera todo lo que no se alcanza desde el cero. Cada axioma descarta un impostor: el ciclo, la cadena con cola, las dos cadenas. El teorema de recursión convierte esos axiomas en definiciones: la suma es sucesor repetido, el producto es suma repetida y la potencia es producto repetido, y el mismo teorema muestra que todos los sistemas de Peano son copias uno del otro. La asociativa, la conmutativa, la distributiva y el orden total no se suponen: se demuestran, una por una, con inducción. Todo lo que se sabe de los naturales sale de cinco axiomas y de definir por recursión.

## Pruébate

### Pruébate

- **¿Qué axioma de Peano falla en un reloj de doce horas, donde después del 11 viene el 0?**
  Respuesta: El 3: el $0$ es sucesor del $11$.
- **¿Cuánto vale $a + 1$ según la definición?**
  Respuesta: $a + S(0) = S(a + 0) = S(a)$: sumar uno es aplicar el sucesor.
- **¿Por qué hacen falta los lemas $0 + b = b$ y $S(a) + b = S(a + b)$ para la conmutativa?**
  Respuesta: Porque la definición solo dice cómo se porta el sumando de la derecha; los lemas dicen cómo se porta el de la izquierda.
- **¿Cuándo vale $a \le b$?**
  Respuesta: Cuando existe un natural $c$ con $a + c = b$; ese $c$ es único y es $b - a$.
- **¿Cuántas veces se aplica el sucesor al calcular $4 \cdot 5$ con las reglas recursivas?**
  Respuesta: $4 \cdot 5 = 20$ veces.
- **¿Qué natural hay entre $6$ y $7$?**
  Respuesta: Ninguno: $a < x$ implica $S(a) \le x$, así que no hay naturales entre un número y su sucesor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la aritmética de Presburger, que tiene solo la suma, y por qué es decidible mientras que la aritmética con suma y producto no lo es?
   Pista: busca «Presburger arithmetic decidable».
2. ¿Qué afirma el teorema de Goodstein y por qué no se puede demostrar en la aritmética de Peano de primer orden?
   Pista: busca «Goodstein's theorem Kirby Paris».
3. ¿Cómo representa CPython un `int` muy grande en memoria, y qué algoritmo usa para multiplicar números de miles de cifras?
   Pista: busca «CPython long integer implementation Karatsuba».
4. ¿Qué son los numerales de Church y cómo definen la suma y el producto sin números, solo con funciones?
   Pista: busca «Church numerals lambda calculus».
5. ¿Qué es el logicismo de Frege y qué es el «principio de Hume» con el que intentó definir los números?
   Pista: busca «Frege's theorem Hume's principle».

## Para saber más

### Para saber más

- [Giuseppe Peano en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Peano/) · su vida, los Arithmetices principia de 1889 y el Formulario, en inglés
- [Richard Dedekind en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Dedekind/) · el autor de Was sind und was sollen die Zahlen?, en inglés
- [Peano axioms](https://en.wikipedia.org/wiki/Peano_axioms) · los axiomas, su historia y los modelos no estándar, en inglés
- [Natural Number Game](https://adam.math.hhu.de/) · un juego en el navegador para demostrar en Lean las propiedades de la suma y el producto, desde los axiomas, en inglés
- [Frege's Theorem and Foundations for Arithmetic](https://plato.stanford.edu/entries/frege-theorem/) · otra manera de fundar los naturales, en la Stanford Encyclopedia of Philosophy, en inglés
