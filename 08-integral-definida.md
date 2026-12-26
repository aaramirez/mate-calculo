---
titulo: "La integral definida de Riemann"
curso: "Cálculo en una variable"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-calculo/08-integral-definida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La integral definida de Riemann

*El velocímetro dice qué tan rápido vas; el odómetro dice cuánto llevas recorrido. Si la velocidad cambiara a saltos, bastaría multiplicar cada velocidad por su tiempo y sumar. Como cambia a cada instante, hay que cortar el viaje en pedazos cada vez más finos y mirar a qué número se acercan las sumas. Ese número es la integral de Riemann. Este capítulo la define con sumas superiores e inferiores, la interpreta como área con signo, demuestra sus propiedades y el teorema del valor medio, y dice qué funciones se dejan integrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/08-integral-definida.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El odómetro: sumar velocidad por tiempo

Si Sofía manejara siempre a 80 km/h, en 4 horas recorrería $80\cdot4=320$ km: distancia es velocidad por tiempo. Pero no maneja así. Sale de Valle Alto en reposo, acelera hasta 120 km/h a las 2 horas y frena hasta detenerse en Puerto Azul a las 4. Su velocidad es

$$
v(t)=120t-30t^2\quad\text{km/h},\qquad0\le t\le4,
$$

la derivada de su posición $s(t)=60t^2-10t^3$ ([capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)). ¿Cuánto marca el odómetro al llegar, si solo se conoce $v$?

> **Imagínalo así.** Imagina que vas de copiloto, sin odómetro, y solo puedes mirar el velocímetro de vez en cuando. Cada hora anotas la velocidad y supones que se mantuvo igual toda esa hora: velocidad por una hora da kilómetros, y sumas. El resultado no es exacto, porque la aguja se movió entre dos miradas. Si miras cada media hora, cada minuto, cada segundo, la suposición se equivoca cada vez menos. La integral es lo que dirían tus anotaciones si pudieras mirar en todos los instantes.

Con miradas cada hora, al empezar cada hora el velocímetro marca $v(0)=0$, $v(1)=90$, $v(2)=120$ y $v(3)=90$. La estimación es

$$
0\cdot1+90\cdot1+120\cdot1+90\cdot1=300\ \text{km}.
$$

Cada media hora la cuenta da $315$ km; cada cuarto de hora, $318{,}75$ km. Las sumas se estabilizan cerca de $320$, la distancia real $s(4)-s(0)$. Cada sumando, velocidad por tiempo, es el área de un rectángulo bajo la gráfica de $v$: la suma de áreas se acerca al **área bajo la curva**.

*Diagrama: **El odómetro como suma.** La velocidad de Sofía (azul) con cuatro rectángulos de una hora; la altura de cada uno es lo que marcaba el velocímetro al empezar esa hora (puntos naranjas). A la derecha, la cuenta: $300$ km con lecturas cada hora, $315$ cada media hora, $318{,}75$ cada cuarto y $320$ en el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-1))

Un odómetro real también suma. El mecánico cuenta vueltas de la rueda (cada vuelta, un perímetro de llanta); el de un **GPS** (*Global Positioning System*, sistema de posicionamiento global) o el de una aplicación de entrenamiento suma, una vez por segundo, la velocidad medida por el tiempo transcurrido, o la distancia entre dos posiciones seguidas. Los dos son sumas de Riemann con una partición muy fina. El velocímetro lee la derivada; el odómetro, la integral.

## Particiones y sumas de Riemann

Para hablar de cualquier función y no solo de la velocidad de Sofía, hacen falta nombres para los cortes, los anchos y los puntos donde se mira.

**Definición 8.1** (partición y suma de Riemann). Sea $[a,b]$ un intervalo cerrado.

- Una **partición** (*partition*) de $[a,b]$ es un conjunto finito $P=\{x_0<x_1<\dots<x_n\}$ con $x_0=a$ y $x_n=b$. Corta $[a,b]$ en $n$ **subintervalos** $[x_{i-1},x_i]$ de ancho $\Delta x_i=x_i-x_{i-1}$.
- La **norma** (*mesh*) de $P$ es el ancho mayor, $\|P\|=\max_i\Delta x_i$.
- Una elección de **puntos de muestra** (*sample points* o *tags*) es una lista $T=(t_1,\dots,t_n)$ con $t_i\in[x_{i-1},x_i]$.
- Si $f$ está definida en $[a,b]$, la **suma de Riemann** (*Riemann sum*) es

$$
S(f,P,T)=\sum_{i=1}^{n}f(t_i)\,\Delta x_i .\tag{8.1}
$$

Si los cortes son iguales, la partición es **regular** (*uniform*): $\Delta x_i=(b-a)/n$ y $x_i=a+i\,(b-a)/n$. Tres elecciones de puntos tienen nombre propio: el **extremo izquierdo** $t_i=x_{i-1}$, el **derecho** $t_i=x_i$ y el **punto medio** $t_i=(x_{i-1}+x_i)/2$.

*Diagrama: **Las piezas de una suma de Riemann.** Arriba, cinco rectángulos de anchos distintos; la altura de cada uno es el valor de $f$ en su punto de muestra $t_i$ (naranja). Abajo, la partición sobre la recta: los cortes $x_0=a,\dots,x_5=b$, los puntos $t_i$ y el ancho mayor, que es la norma. A la derecha, las definiciones.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-2))

**Ejemplo 8.2** (x² en [0, 1] con cinco rectángulos). Con $f(x)=x^2$, $[0,1]$ y la partición regular de $n=5$ ($\Delta x=0{,}2$):

- izquierda: $0{,}2\,(0+0{,}04+0{,}16+0{,}36+0{,}64)=0{,}24$;
- derecha: $0{,}2\,(0{,}04+0{,}16+0{,}36+0{,}64+1)=0{,}44$;
- punto medio: $0{,}2\,(0{,}01+0{,}09+0{,}25+0{,}49+0{,}81)=0{,}33$.

El área verdadera, como se verá, es $1/3=0{,}3333\ldots$ Como $x^2$ crece, la izquierda subestima y la derecha sobrestima; el punto medio compensa en cada rectángulo lo que pierde de un lado con lo que gana del otro.

*Diagrama: **Izquierda, derecha y punto medio.** La misma parábola $x^2$ en $[0,1]$ con cinco rectángulos y tres elecciones de altura. Debajo de cada panel, la suma y su error respecto de $1/3$: $-0{,}093$, $+0{,}107$ y $-0{,}003$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-3))

La palabra viene de Bernhard Riemann, que en 1854 definió la integral de esta forma, sin pedirle a la función más que estar acotada, en su trabajo de habilitación sobre series trigonométricas (publicado en 1868). Antes, la integral era «el área» o «la operación inversa de derivar»; Riemann la volvió un límite de sumas, como la derivada es un límite de cocientes.

> **Laboratorio interactivo: Elige el punto de cada rectángulo (izquierda, derecha, medio) y compara qué tan rápido converge**
>
> Elige la función, el punto de muestra y el número de rectángulos $n$. Arriba, los rectángulos con sus puntos de muestra; abajo, el error de las tres reglas contra $n$, con los dos ejes en escala logarítmica, y una línea naranja en tu $n$. La lectura da la suma y el error de cada regla, y los productos «error × $n$» y «error × $n^2$»: el que se estabiliza dice a qué ritmo baja el error.
>
> Abajo, los dos ejes son logarítmicos: una recta de pendiente −1 es un error que baja como 1/n; una de pendiente −2, como 1/n². Multiplica n por 10 y mira cuántos ceros gana cada regla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-2

### Práctica (en la terminal): Con NumPy y SymPy: sumas de Riemann de ∫₀¹ x² dx

Vas a calcular sumas de Riemann con $n=10$, $100$ y $1000$ rectángulos y a compararlas con el valor exacto que da `sympy.integrate` y con `scipy.integrate.quad`. Usa la carpeta `calculo` del curso; si todavía no la tienes, créala así:

```
# Windows
mkdir $HOME\calculo
cd $HOME\calculo
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/calculo
cd ~/calculo
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy scipy matplotlib
```

1. Guarda este programa como `riemann.py` dentro de `calculo`.

```
"""Sumas de Riemann de la integral de x^2 entre 0 y 1, comparadas con SymPy y con quad.

Uso: python riemann.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import quad

x = sp.symbols("x")
exacta = sp.integrate(x**2, (x, 0, 1))
print("SymPy:", exacta)
I = float(exacta)

f = lambda t: t**2
print(f"{'n':>6} {'izquierda':>12} {'err izq':>10} {'punto medio':>12} {'err medio':>10}")
for n in (10, 100, 1000):
    h = 1 / n
    xs = np.arange(n) * h          # extremos izquierdos
    izq = np.sum(f(xs)) * h
    med = np.sum(f(xs + h / 2)) * h
    print(f"{n:>6} {izq:>12.8f} {izq - I:>10.1e} {med:>12.8f} {med - I:>10.1e}")

valor, error = quad(f, 0, 1)
print(f"quad: {valor:.15f}  (error estimado {error:.1e})")

v = lambda t: 120 * t - 30 * t**2
print("Sofía, quad de v entre 0 y 4:", round(quad(v, 0, 4)[0], 10), "km")
```

2. Córrelo:

```
# Windows
python riemann.py

# macOS y Linux
python3 riemann.py
```

En esta máquina, la salida fue:

```
SymPy: 1/3
     n    izquierda    err izq  punto medio  err medio
    10   0.28500000   -4.8e-02   0.33250000   -8.3e-04
   100   0.32835000   -5.0e-03   0.33332500   -8.3e-06
  1000   0.33283350   -5.0e-04   0.33333325   -8.3e-08
quad: 0.333333333333333  (error estimado 3.7e-15)
Sofía, quad de v entre 0 y 4: 320.0 km
```

**Qué observar:** con la suma izquierda, multiplicar $n$ por 10 divide el error por 10: baja como $1/n$. Con el punto medio lo divide por 100: baja como $1/n^2$, y con $n=10$ ya es mejor que la izquierda con $n=1000$. `quad` da el valor con 15 cifras y además estima su propio error. La última línea confirma los 320 km de Sofía.

## Sumas superiores e inferiores

Una suma de Riemann depende de dónde se mire en cada trozo. Para no depender de esa elección, se toma en cada trozo la altura más alta posible y la más baja posible: las sumas que resultan encierran a todas las demás.

**Definición 8.3** (sumas inferior y superior). Sea $f$ **acotada** en $[a,b]$ y $P=\{x_0<\dots<x_n\}$ una partición. En cada subintervalo se toman

$$
m_i=\inf_{[x_{i-1},x_i]}f,\qquad M_i=\sup_{[x_{i-1},x_i]}f,
$$

y se definen la **suma inferior** $L(f,P)=\sum m_i\,\Delta x_i$ y la **suma superior** $U(f,P)=\sum M_i\,\Delta x_i$ (*lower and upper Darboux sums*, por Gaston Darboux, que las usó en 1875).

El ínfimo y el supremo existen porque $f$ está acotada; son el «más bajo» y el «más alto» de cada trozo aunque la función no los alcance (el supremo está en el [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html)). Como $m_i\le f(t_i)\le M_i$ para cualquier punto de muestra,

$$
L(f,P)\le S(f,P,T)\le U(f,P)\quad\text{para toda elección }T .\tag{8.2}
$$

**Ejemplo 8.4** (lo que puede asegurar el copiloto). Con la velocidad de Sofía y la partición en horas: $v$ crece en $[0,2]$ y decrece en $[2,4]$, así que en $[0,1]$ el mínimo es $v(0)=0$ y el máximo $v(1)=90$; en $[1,2]$, $90$ y $120$; en $[2,3]$, $90$ y $120$; en $[3,4]$, $0$ y $90$. Entonces $L=180$ y $U=420$ km. Con lecturas cada hora, lo único **seguro** es que Sofía recorrió entre 180 y 420 km. Con cortes cada media hora, entre 255 y 375; con 100 cortes, entre $315{,}17$ y $324{,}77$.

*Diagrama: **Sumas inferior y superior para Sofía.** En cada hora, el rectángulo verde llega al valor más bajo de $v$ y el rosa al más alto. Los verdes suman $L=180$; los rosas, $U=420$. A la derecha, la tabla para $n=4$, $8$, $16$ y $100$: la diferencia $U-L$ se reduce a la mitad cada vez que $n$ se duplica, y las dos sumas encierran siempre el 320.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-4))

Agregar cortes nunca empeora el encierro.

**Lema 8.5** (refinar no empeora). Si $P\subseteq P'$ (se dice que $P'$ **refina** a $P$, *refinement*), entonces

$$
L(f,P)\le L(f,P')\le U(f,P')\le U(f,P).
$$

**Demostración · [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar).** Basta probarlo cuando $P'$ tiene un punto más, $y$, dentro de un subintervalo $[x_{i-1},x_i]$ de $P$; con más puntos se repite. Sean $m'=\inf_{[x_{i-1},y]}f$ y $m''=\inf_{[y,x_i]}f$. Cada uno es el ínfimo sobre un conjunto más chico que $[x_{i-1},x_i]$, así que $m'\ge m_i$ y $m''\ge m_i$. En $L(f,P')$ el término $m_i(x_i-x_{i-1})$ se reemplaza por

$$
m'(y-x_{i-1})+m''(x_i-y)\ge m_i(y-x_{i-1})+m_i(x_i-y)=m_i(x_i-x_{i-1}),
$$

y los demás términos no cambian: $L(f,P')\ge L(f,P)$. Con supremos, las desigualdades se invierten y $U(f,P')\le U(f,P)$. La del medio vale porque $m\le M$ en cada trozo.

∎

*Diagrama: **Refinar en un dibujo.** A la izquierda, un solo trozo con su rectángulo alto (rosa) y bajo (verde). A la derecha, el mismo trozo con un punto $y$ agregado: en la parte izquierda el mínimo es más alto que antes (la franja verde oscura es lo que gana $L$) y el máximo más bajo (la franja punteada es lo que pierde $U$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-5))

**Corolario 8.6** (toda inferior está debajo de toda superior). Para dos particiones cualesquiera $P$ y $Q$ de $[a,b]$, $L(f,P)\le U(f,Q)$.

**Demostración · [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U).** $P\cup Q$ refina a las dos. Por el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar), $L(f,P)\le L(f,P\cup Q)\le U(f,P\cup Q)\le U(f,Q)$.

∎

> **Laboratorio interactivo: Refina la partición y mira cómo las sumas superior e inferior encierran el área**
>
> Elige la función y el número de trozos $n$, o duplica $n$ con el botón. Los rectángulos verdes llegan al valor más bajo de cada trozo y los rosas al más alto; la franja rosa que sobresale de los verdes es $U-L$. La lectura da $L$, $U$, el valor de la integral entre ellas y, si $n$ es par, cuánto subió $L$ y cuánto bajó $U$ respecto de la partición con la mitad de trozos.
>
> Duplica n varias veces y mira la franja rosa adelgazar: la suma inferior sube, la superior baja, y las dos aprietan el área.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-1

### Práctica (en el navegador): Sumas inferior y superior en GeoGebra

Vas a dibujar la velocidad de Sofía con sus sumas inferior y superior y un deslizador para refinar la partición. Abre la [calculadora gráfica de GeoGebra](https://www.geogebra.org/graphing) (gratuita, sin registro) y escribe cada línea en la barra de entrada:

```
v(x) = 120x - 30x^2
n = 4
L = LowerSum(v, 0, 4, n)
U = UpperSum(v, 0, 4, n)
M = RectangleSum(v, 0, 4, n, 0.5)
I = Integral(v, 0, 4)
```

1. La línea `n = 4` crea un deslizador; ajusta su rango de 1 a 100 con incremento 1.
2. Mueve $n$ y anota $L$, $U$ y $U-L$ para $n=4$, $8$, $16$ y $32$. Si tu GeoGebra está en español, también acepta `SumaInferior`, `SumaSuperior` y `SumaRectángulos`.

**Qué observar:** con $n=4$ GeoGebra da $L=180$ y $U=420$, como el ejemplo del texto. Al duplicar $n$, $U-L$ se reduce a la mitad, y $I=320$ queda siempre entre las dos. `M`, la suma con punto medio, está mucho más cerca de 320 que $L$ y $U$ con el mismo $n$.

## La integral de Riemann y el área con signo

Por el [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U), todas las sumas inferiores están a la izquierda de todas las superiores en la recta. Si entre ellas queda un solo número, ese número es la integral.

**Definición 8.7** (integral de Riemann). Sea $f$ acotada en $[a,b]$. La **integral inferior** es $\underline{\int}f=\sup_PL(f,P)$ y la **superior** es $\overline{\int}f=\inf_PU(f,P)$; por el [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U), $\underline{\int}f\le\overline{\int}f$. Si son iguales, $f$ es **integrable Riemann** (*Riemann integrable*) en $[a,b]$, y ese valor común es su **integral definida** (*definite integral*):

$$
\int_a^bf(x)\,dx .
$$

La notación es de Leibniz: $\int$ es una S alargada, de *summa*, y $dx$ recuerda el ancho $\Delta x$ de los rectángulos. La letra $x$ es **muda** (*dummy variable*): $\int_0^1x^2\,dx=\int_0^1t^2\,dt$. Por convención, $\int_a^af=0$ y $\int_b^af=-\int_a^bf$.

Calcular un supremo de infinitas sumas no es práctico; el criterio siguiente lo evita.

**Teorema 8.8** (criterio de integrabilidad de Riemann). Una función acotada $f$ es integrable en $[a,b]$ si y solo si para cada $\varepsilon>0$ existe una partición $P$ con

$$
U(f,P)-L(f,P)<\varepsilon .
$$

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio).** ($\Leftarrow$) Para toda $P$, $L(f,P)\le\underline{\int}f\le\overline{\int}f\le U(f,P)$. Si $U-L<\varepsilon$ para alguna $P$, entonces $0\le\overline{\int}f-\underline{\int}f<\varepsilon$; como $\varepsilon$ es arbitrario, son iguales.

($\Rightarrow$) Sea $I$ la integral y $\varepsilon>0$. Por las definiciones de supremo e ínfimo hay particiones $P_1$ y $P_2$ con $L(f,P_1)>I-\varepsilon/2$ y $U(f,P_2)<I+\varepsilon/2$. Con $P=P_1\cup P_2$, el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar) da $U(f,P)-L(f,P)\le U(f,P_2)-L(f,P_1)<\varepsilon$.

∎

**Ejemplo 8.9** (∫₀ᵇ x² dx por la definición). Sea $b>0$ y la partición regular de $n$ trozos, $x_i=ib/n$. Como $x^2$ crece en $[0,b]$, $m_i=x_{i-1}^2$ y $M_i=x_i^2$. Con $\sum_{i=1}^ni^2=\frac{n(n+1)(2n+1)}{6}$:

$$
U=\sum_{i=1}^n\Bigl(\frac{ib}{n}\Bigr)^2\frac bn=\frac{b^3}{n^3}\cdot\frac{n(n+1)(2n+1)}{6},\qquad U-L=\frac bn\bigl(b^2-0\bigr)=\frac{b^3}{n}.
$$

$U-L\to0$, así que $x^2$ es integrable, y como $U\to\dfrac{b^3}{3}$ cuando $n\to\infty$,

$$
\int_0^bx^2\,dx=\frac{b^3}{3} .
$$

Con $b=1$ sale el $1/3$ del [Ejemplo 8.2](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2). Del mismo modo, con $\sum i=\frac{n(n+1)}{2}$, $\int_0^bx\,dx=\frac{b^2}{2}$, que es el área de un triángulo.

Con esto ya se puede calcular el odómetro de Sofía, adelantando la linealidad de la sección siguiente:

$$
\int_0^4(120t-30t^2)\,dt=120\cdot\frac{4^2}{2}-30\cdot\frac{4^3}{3}=960-640=320\ \text{km}.
$$

Es el número al que se acercaban las sumas. Que coincida con $s(4)-s(0)$ no es casualidad: lo explica el teorema fundamental del [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html).

La definición con $L$ y $U$ y la de límite de sumas de Riemann son la misma. Por la desigualdad [(8.2)](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#eq:c08-encierro), si $U(f,P)-L(f,P)<\varepsilon$, **toda** suma de Riemann sobre esa partición está a menos de $\varepsilon$ de la integral. Más todavía: si $f$ es integrable, para cada $\varepsilon$ hay un $\delta$ tal que toda suma con $\|P\|<\delta$, con cualquier elección de puntos, dista menos de $\varepsilon$ de la integral; la demostración de esa equivalencia está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

> **Laboratorio interactivo: Sorteo con semilla: elige al azar el punto de cada rectángulo, repite 200 veces y mira las sumas de Riemann agruparse alrededor de la integral**
>
> Elige la función, el número de rectángulos $n$ y una semilla, y sortea: en cada uno de los 200 sorteos, el punto de cada rectángulo se elige al azar dentro de su trozo. Arriba, la última suma sorteada; abajo, el histograma de las 200, con la integral en verde y $L$ y $U$ en rosa. El generador pseudoaleatorio está escrito en el laboratorio: la misma semilla repite los mismos sorteos. La lectura da la media, la desviación estándar, la menor y la mayor suma.
>
> Cada sorteo usa un generador pseudoaleatorio con semilla: la misma semilla repite los mismos 200 sorteos. Sube n y mira el histograma encogerse alrededor de la integral.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-4

**El área con signo.** Si $f\ge0$, la integral es el área de la región bajo la gráfica: de hecho, es la **definición** de esa área para regiones curvas. Si $f\le0$, cada $m_i$ y $M_i$ es negativo y la integral es **menos** el área. En general la integral suma con signo: lo que queda sobre el eje cuenta a favor y lo que queda debajo, en contra.

**Ejemplo 8.10** (lo de abajo resta). Con $f(x)=x^2-1$ en $[0,2]$: por la linealidad de la sección siguiente y el [Ejemplo 8.9](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2-exacta), $\int_0^2(x^2-1)\,dx=\frac83-2=\frac23$. La región está bajo el eje en $[0,1]$, con área $\frac23$, y sobre el eje en $[1,2]$, con área $\frac43$: la integral es $\frac43-\frac23$. El área geométrica total, $\int_0^2|x^2-1|\,dx$, es $2$.

*Diagrama: **Área con signo.** La parábola $x^2-1$ en $[0,2]$: la parte rosa, bajo el eje, aporta $-2/3$; la verde, sobre el eje, $+4/3$. A la derecha, la integral ($2/3$), el área sin signo ($2$) y la lectura en un viaje: con velocidad negativa el carro retrocede, la integral de $v$ es el desplazamiento neto y la de $|v|$ es lo que marca el odómetro.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-6))

> **Laboratorio interactivo: Sube y baja la función sobre el eje y mira las áreas positivas y negativas restarse en el total**
>
> Elige una forma y súbela o bájala con el deslizador $c$ o arrastrando el lienzo. Las regiones sobre el eje se pintan de verde y las de debajo, de rosa. La lectura da cada área, la integral (la resta) y el área geométrica total. Busca un $c$ que haga la integral igual a cero.
>
> Busca el c que hace la integral igual a cero: las dos áreas se cancelan aunque la región tenga área geométrica. También puedes arrastrar la curva hacia arriba o abajo en el lienzo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-3

## Propiedades: linealidad, monotonía y aditividad

Tres propiedades hacen de la integral una herramienta de cálculo. Todas se ven en un dibujo, y todas se demuestran con las sumas.

**Teorema 8.11** (linealidad). Si $f$ y $g$ son integrables en $[a,b]$ y $\alpha$ es un número real, entonces $f+g$ y $\alpha f$ son integrables y

$$
\int_a^b(f+g)=\int_a^bf+\int_a^bg,\qquad\int_a^b\alpha f=\alpha\int_a^bf .
$$

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-lineal).** *Suma.* En cada trozo, $\inf f+\inf g\le\inf(f+g)$ y $\sup(f+g)\le\sup f+\sup g$, porque el ínfimo de una suma no puede ser menor que la suma de los ínfimos. Entonces, para toda $P$,

$$
L(f,P)+L(g,P)\le L(f+g,P)\le U(f+g,P)\le U(f,P)+U(g,P).
$$

Dado $\varepsilon$, el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio) da $P_1$ y $P_2$ con $U-L<\varepsilon/2$ para $f$ y para $g$; con $P=P_1\cup P_2$ siguen valiendo por el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar), y la cadena muestra que $U(f+g,P)-L(f+g,P)<\varepsilon$: $f+g$ es integrable. Además $\int(f+g)$ y $\int f+\int g$ están los dos entre $L(f,P)+L(g,P)$ y $U(f,P)+U(g,P)$, que distan menos de $\varepsilon$; como $\varepsilon$ es arbitrario, son iguales.

*Múltiplo.* Si $\alpha\ge0$, $L(\alpha f,P)=\alpha L(f,P)$ y $U(\alpha f,P)=\alpha U(f,P)$. Si $\alpha<0$, multiplicar por $\alpha$ cambia ínfimos por supremos: $L(\alpha f,P)=\alpha U(f,P)$ y $U(\alpha f,P)=\alpha L(f,P)$. En los dos casos el criterio y el paso al límite dan el resultado.

∎

**Teorema 8.12** (monotonía). Si $f$ y $g$ son integrables en $[a,b]$ y $f(x)\le g(x)$ para todo $x$, entonces $\int_a^bf\le\int_a^bg$. En particular, si $m\le f\le M$ en $[a,b]$,

$$
m(b-a)\le\int_a^bf\le M(b-a).\tag{8.3}
$$

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonia).** $g-f\ge0$, así que toda suma inferior de $g-f$ es $\ge0$ y su integral también. Por la linealidad, $\int g-\int f=\int(g-f)\ge0$. Las cotas son el caso $f$ contra las constantes $m$ y $M$, cuya integral es $m(b-a)$ y $M(b-a)$ (todas sus sumas valen eso).

∎

**Teorema 8.13** (aditividad respecto del intervalo). Si $a<c<b$, $f$ es integrable en $[a,b]$ si y solo si lo es en $[a,c]$ y en $[c,b]$, y entonces

$$
\int_a^bf=\int_a^cf+\int_c^bf .
$$

Con la convención $\int_b^af=-\int_a^bf$, la fórmula vale para $a$, $b$ y $c$ en cualquier orden.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-aditiva).** Para particiones que contienen a $c$, una partición $P$ de $[a,b]$ es la unión de una $P_1$ de $[a,c]$ y una $P_2$ de $[c,b]$, y $L(f,P)=L(f,P_1)+L(f,P_2)$, lo mismo con $U$. Agregar $c$ a una partición no empeora nada ([Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar)), así que se puede suponer siempre que $c\in P$. Entonces $U(f,P)-L(f,P)$ es la suma de las dos diferencias, y es chica si y solo si las dos son chicas: eso da la equivalencia por el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio). La igualdad sale de que $\int_a^bf$ y $\int_a^cf+\int_c^bf$ están entre $L(f,P_1)+L(f,P_2)$ y $U(f,P_1)+U(f,P_2)$ para toda $P$.

∎

*Diagrama: **Las tres propiedades a la vista.** Linealidad: el área bajo $f$ (azul) apilada con la de $g$ (morado) es el área bajo $f+g$. Monotonía: si $f$ queda debajo de $g$, su área es menor. Aditividad: el área de $a$ a $c$ se parte en $b$ en dos piezas que se suman.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-7))

Dos consecuencias útiles: si $f$ es integrable, $|f|$ también lo es y $\bigl|\int_a^bf\bigr|\le\int_a^b|f|$ (la integral con signo nunca supera al área total; la demostración de que $|f|$ es integrable está en Análisis real). Y el producto de dos integrables es integrable, aunque $\int fg$ **no** es $\int f\cdot\int g$: $\int_0^1x\cdot x\,dx=\frac13$, mientras que $\bigl(\int_0^1x\,dx\bigr)^2=\frac14$.

## El teorema del valor medio para integrales

El promedio de $n$ números es su suma dividida por $n$. Para una función, el «promedio de infinitos valores» se define con la integral.

**Definición 8.14** (valor medio de una función). Si $f$ es integrable en $[a,b]$, su **valor medio** (*average value*) en $[a,b]$ es

$$
\bar f=\frac{1}{b-a}\int_a^bf(x)\,dx .
$$

Con una partición regular, $\frac1{b-a}S(f,P,T)=\frac1n\sum f(t_i)$ es el promedio de $n$ lecturas; el valor medio es su límite. La velocidad media de Sofía es $\bar v=\frac{320}{4}=80$ km/h: la altura del rectángulo de base 4 h con el mismo área que la curva.

**Teorema 8.15** (valor medio para integrales). Si $f$ es continua en $[a,b]$, existe $c\in[a,b]$ con

$$
\int_a^bf(x)\,dx=f(c)\,(b-a) .
$$

La idea: el promedio de una función continua está entre su mínimo y su máximo, y una función continua no se salta ningún valor intermedio.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-tvm).** Por el teorema de Weierstrass ([capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)), $f$ alcanza un mínimo $m=f(x_m)$ y un máximo $M=f(x_M)$ en $[a,b]$. Las cotas [(8.3)](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#eq:c08-cotas) dan $m\le\bar f\le M$. Por el teorema del valor intermedio, aplicado a $f$ entre $x_m$ y $x_M$, existe $c$ entre ellos con $f(c)=\bar f$. Multiplicando por $b-a$ sale la fórmula. (La integrabilidad de $f$ continua se enuncia en la sección siguiente.)

∎

**Ejemplo 8.16** (cuándo marcó el velocímetro la media). Para Sofía hay que resolver $v(c)=80$: $120c-30c^2=80$, o sea $3c^2-12c+8=0$, y

$$
c=2\pm\frac{2}{\sqrt3}\approx0{,}845\ \text{h}\quad\text{y}\quad3{,}155\ \text{h}.
$$

Son los mismos instantes del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html), donde el teorema del valor medio de Lagrange pedía $s'(c)=\frac{s(4)-s(0)}{4}$. No es coincidencia: como $s'=v$ y $\int_0^4v=s(4)-s(0)$, las dos ecuaciones son la misma.

*Diagrama: **El valor medio de la velocidad.** El área bajo $v$ (azul) y el rectángulo de altura $80$ (naranja) miden lo mismo, 320. Lo que la curva tiene de más sobre la recta llena lo que le falta en los bordes. La recta corta la curva en $c\approx0{,}845$ y $c\approx3{,}155$ (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-8))

Sin continuidad el teorema falla: la función que vale $0$ en $[0,1)$ y $1$ en $[1,2]$ tiene valor medio $\frac12$, y nunca vale $\frac12$ (ejercicio).

> **Laboratorio interactivo: Mueve una altura horizontal hasta que el rectángulo tenga la misma área que la curva, y mira el punto c del valor medio donde la corta**
>
> Elige la función y mueve la altura $h$ con el deslizador o arrastrando la recta naranja en el lienzo. La lectura compara el área del rectángulo con la de la curva y dice si sobra o falta. Cuando coinciden, se marcan en verde los puntos $c$ donde $f(c)=h$. El botón pone la altura exacta, que es el valor medio.
>
> Mueve h, o arrastra la recta naranja en el lienzo, hasta que las dos áreas coincidan. Lo que la curva tiene de más sobre la recta debe llenar lo que le falta debajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-5

## Qué funciones son integrables (la demostración está en Análisis real)

Las funciones de este capítulo, polinomios, senos, exponenciales, se dejaron integrar sin problemas. ¿Siempre es así? No, pero casi todas las que aparecen en la práctica sí.

**Teorema 8.17** (las monótonas son integrables). Si $f$ es monótona en $[a,b]$, es integrable.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonas).** Sea $f$ creciente (si decrece, se usa $-f$ y la linealidad). Es acotada: $f(a)\le f\le f(b)$. En la partición regular de $n$ trozos, $m_i=f(x_{i-1})$ y $M_i=f(x_i)$, así que

$$
U(f,P)-L(f,P)=\frac{b-a}{n}\sum_{i=1}^n\bigl(f(x_i)-f(x_{i-1})\bigr)=\frac{b-a}{n}\bigl(f(b)-f(a)\bigr),
$$

porque la suma es **telescópica**: cada término cancela parte del siguiente. Eso es menor que cualquier $\varepsilon$ con $n$ grande, y el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio) concluye.

∎

La cuenta explica la tabla de Sofía: en cada mitad del viaje $v$ es monótona y $U-L$ es proporcional a $1/n$; al duplicar $n$, la diferencia se reduce a la mitad.

**Teorema 8.18** (las continuas son integrables). Si $f$ es continua en $[a,b]$, es integrable. También lo es si es acotada y tiene una cantidad finita de discontinuidades.

La demostración necesita que $f$ sea **uniformemente continua** (*uniformly continuous*) en $[a,b]$: que un mismo $\delta$ sirva en todo el intervalo para que $f$ varíe menos que $\varepsilon$. Con eso, si $\|P\|<\delta$, cada $M_i-m_i<\varepsilon$ y $U-L<\varepsilon(b-a)$. Que una continua en un intervalo cerrado sea uniformemente continua usa la completitud de $\mathbb{R}$, igual que los teoremas del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html); está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

No toda función acotada es integrable.

**Ejemplo 8.19** (la función de Dirichlet). Sea $D(x)=1$ si $x$ es racional y $D(x)=0$ si es irracional, en $[0,1]$. Todo subintervalo, por chico que sea, contiene racionales e irracionales. Entonces $M_i=1$ y $m_i=0$ en todos los trozos de cualquier partición: $U(D,P)=1$ y $L(D,P)=0$ siempre. La integral superior es $1$, la inferior es $0$, y $D$ no es integrable Riemann.

*Diagrama: **Dirichlet no se deja integrar.** Los valores $1$ en los racionales (azul) y $0$ en los irracionales (naranja) se mezclan en todo el intervalo; un trozo cualquiera (rosa) contiene de los dos. Por eso, en toda partición, $U=1$ y $L=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-9))

La respuesta completa la dio Henri Lebesgue a comienzos del siglo XX: una función acotada en $[a,b]$ es integrable Riemann si y solo si el conjunto de sus puntos de discontinuidad tiene **medida cero** (*measure zero*), es decir, se puede cubrir con intervalos de longitud total tan chica como se quiera. Por eso es integrable la función de Thomae, que es discontinua en todos los racionales (un conjunto de medida cero), y no lo es la de Dirichlet, discontinua en todas partes. La integral de Lebesgue, que sí integra a Dirichlet (y le da $0$), está en el [capítulo 6 de Teoría de la medida](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html).

Hay otra frontera: la integral de Riemann pide funciones **acotadas** e intervalos **cerrados y acotados**. $\int_0^1\frac{dx}{\sqrt x}$ o $\int_1^\infty\frac{dx}{x^2}$ quedan afuera, y se tratan como límites de integrales en el [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

*Diagrama: **Un mapa de las integrables.** Dentro de las funciones acotadas, las integrables Riemann (azul) son las que tienen discontinuidades de medida cero. Adentro, las que tienen finitas discontinuidades (verde), que contienen a las continuas, y las monótonas (morado), que pueden tener infinitos saltos. Fuera quedan Dirichlet, acotada pero no integrable, y $1/\sqrt x$ en $(0,1]$, no acotada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-10))

> **En la práctica.** **Integrar con una computadora.** Casi ninguna integral de la ciencia y la ingeniería se calcula con fórmulas: se calcula con sumas bien elegidas. `numpy.trapezoid` suma trapecios en lugar de rectángulos, a partir de datos medidos. `scipy.integrate.quad` usa QUADPACK, una biblioteca de Fortran de 1983: evalúa la función en puntos de Gauss-Kronrod, estima el error y vuelve a partir los subintervalos donde el error es grande, una partición que se refina sola donde hace falta. En dimensiones altas, donde las particiones se vuelven imposibles, se usa **Monte Carlo** (*Monte Carlo integration*): promediar la función en puntos al azar, la misma idea del laboratorio de sorteos llevada al extremo.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula $L(f,P)$ y $U(f,P)$ para $f(x)=x$ en $[0,2]$ con la partición regular de 4 trozos. ¿Qué número tiene que estar entre las dos?

**Pista.** $f$ crece: el mínimo de cada trozo está a la izquierda y el máximo a la derecha.

**Solución.** $\Delta x=0{,}5$. $L=0{,}5\,(0+0{,}5+1+1{,}5)=1{,}5$ y $U=0{,}5\,(0{,}5+1+1{,}5+2)=2{,}5$. La integral, $\int_0^2x\,dx=2$ (el área del triángulo), está entre las dos.

**Ejercicio 8.2** ★☆☆. Estima la distancia de Sofía con la suma de punto medio de 4 trozos de una hora. ¿Por cuánto se equivoca?

**Pista.** Evalúa $v$ en $0{,}5$; $1{,}5$; $2{,}5$ y $3{,}5$.

**Solución.** $v(0{,}5)=52{,}5$, $v(1{,}5)=112{,}5$, $v(2{,}5)=112{,}5$, $v(3{,}5)=52{,}5$. La suma es $330$ km: $10$ km de más. Como $v$ es cóncava, en cada hora el rectángulo del punto medio queda un poco por encima de la curva.

**Ejercicio 8.3** ★☆☆. Sabiendo que $\int_0^\pi\operatorname{sen}x\,dx=2$, calcula $\int_0^{2\pi}\operatorname{sen}x\,dx$ y el área geométrica entre $\operatorname{sen}x$ y el eje en $[0,2\pi]$.

**Pista.** En $[\pi,2\pi]$ el seno es la misma curva reflejada bajo el eje. Usa la aditividad.

**Solución.** $\int_\pi^{2\pi}\operatorname{sen}x\,dx=-2$, así que $\int_0^{2\pi}\operatorname{sen}x\,dx=2-2=0$. El área geométrica es $\int_0^{2\pi}|\operatorname{sen}x|\,dx=2+2=4$.

**Ejercicio 8.4** ★★☆. Calcula $\int_0^1x\,dx$ con la definición, usando la partición regular y la fórmula $\sum_{i=1}^ni=\frac{n(n+1)}2$.

**Pista.** Como $x$ crece, $U=\sum\frac in\cdot\frac1n$ y $U-L=\frac1n$.

**Solución.** $U=\dfrac1{n^2}\cdot\dfrac{n(n+1)}2=\dfrac{n+1}{2n}$ y $L=U-\frac1n=\dfrac{n-1}{2n}$. Las dos tienden a $\frac12$, que es la integral.

**Ejercicio 8.5** ★★☆. Si $\int_0^3f=5$, $\int_0^3g=-2$ e $\int_2^3f=1$, calcula $\int_0^3(2f-3g)$, $\int_0^2f$ e $\int_3^0g$.

**Pista.** Linealidad para la primera, aditividad para la segunda y la convención de orientación para la tercera.

**Solución.** $\int_0^3(2f-3g)=2\cdot5-3\cdot(-2)=16$. $\int_0^2f=\int_0^3f-\int_2^3f=4$. $\int_3^0g=-\int_0^3g=2$.

**Ejercicio 8.6** ★★☆. Usa la desigualdad $e^u\ge1+u$ del [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html) y la monotonía para probar que $\frac23\le\int_0^1e^{-x^2}\,dx\le1$.

**Pista.** Con $u=-x^2$, $1-x^2\le e^{-x^2}$; y $e^{-x^2}\le1$ porque $-x^2\le0$.

**Solución.** $1-x^2\le e^{-x^2}\le1$ en $[0,1]$. Por la monotonía y el [Ejemplo 8.9](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2-exacta), $1-\frac13\le\int_0^1e^{-x^2}dx\le1$. El valor real es $0{,}7468\ldots$ Esta función no tiene primitiva elemental ([capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)), pero la integral existe porque es continua.

**Ejercicio 8.7** ★★☆. Halla el valor medio de $f(x)=x^2$ en $[0,3]$ y el punto $c$ del teorema del valor medio.

**Pista.** $\int_0^3x^2\,dx=9$.

**Solución.** $\bar f=\frac93=3$, y $c^2=3$ da $c=\sqrt3\approx1{,}732$, que está en $[0,3]$.

**Ejercicio 8.8** ★★★. Demuestra que si $f$ es continua, $f\ge0$ en $[a,b]$ y $\int_a^bf=0$, entonces $f(x)=0$ para todo $x\in[a,b]$. Muestra con un ejemplo que sin continuidad es falso.

**Pista.** Si $f(x_0)>0$, la continuidad da un intervalo alrededor de $x_0$ donde $f>f(x_0)/2$. Usa la aditividad y la monotonía.

**Solución.** Supón $f(x_0)=2\eta>0$. Por la continuidad hay un intervalo $J\subseteq[a,b]$ de longitud $\ell>0$ que contiene a $x_0$ con $f>\eta$ en $J$. Partiendo $[a,b]$ en $J$ y el resto, la aditividad, la monotonía y $f\ge0$ dan $\int_a^bf\ge\int_Jf\ge\eta\,\ell>0$, una contradicción. Sin continuidad: la función que vale $1$ en $x=0$ y $0$ en el resto de $[0,1]$ es $\ge0$, no es nula, y su integral es $0$ (toda suma inferior es $0$ y la superior vale $\Delta x_1$, que se hace tan chica como se quiera).

**Ejercicio 8.9** ★★★. Sea $H(x)=0$ en $[0,1)$ y $H(x)=1$ en $[1,2]$. Prueba que $H$ es integrable con $\int_0^2H=1$ y que el teorema del valor medio para integrales falla.

**Pista.** $H$ es monótona. Para el valor medio, compara $\frac12$ con los valores que toma $H$.

**Solución.** $H$ es creciente, así que es integrable por el [Teorema 8.17](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonas). Por la aditividad, $\int_0^2H=\int_0^1H+\int_1^2H=0+1=1$ (en $[0,1]$, $H$ difiere de $0$ en un solo punto, que no cambia la integral, como en el ejercicio anterior). El valor medio es $\frac12$, y $H$ solo toma los valores $0$ y $1$: no hay $c$ con $H(c)=\frac12$. El teorema necesita continuidad.

## Con la IA

### Prompt para la IA: Revisar mis sumas

```
Voy a calcular sumas superiores, inferiores y de Riemann a mano para varias funciones y particiones. No me des la respuesta: revisa si elegí bien el mínimo y el máximo de cada trozo (cuidado con las funciones que no son monótonas) y si mis sumas encierran el valor de la integral. Empieza con $f(x)=4-x^2$ en $[-1,2]$ y tres trozos iguales.
```

### Prompt para la IA: Integrales en la vida real

```
Dame cuatro situaciones de física, economía, medicina o datos donde una cantidad total se obtiene integrando una tasa (como el odómetro integra la velocidad). Para cada una, pídeme que diga qué es la función, qué es la variable, qué unidades tiene la integral y qué significaría que la función fuera negativa en algún tramo.
```

## La idea clave

La integral es el límite de sumas: cortar en pedazos, aproximar cada uno y refinar. En cada trozo de una partición, la suma inferior usa la altura más baja y la superior la más alta; refinar sube la una y baja la otra, y si entre todas ellas queda un único número, ese número es la integral de Riemann. Es un área con signo, lineal, monótona y aditiva respecto del intervalo, y para una función continua se alcanza como $f(c)(b-a)$ en algún punto $c$. Las continuas y las monótonas se dejan integrar; la función de Dirichlet no. El odómetro de Sofía, que suma velocidad por tiempo, marca $\int_0^4v=320$ km.

## Pruébate

### Pruébate

- **¿Qué es la norma de una partición?**
  Respuesta: El ancho del subintervalo más largo, $\|P\|=\max\Delta x_i$.
- **¿Por qué toda suma de Riemann está entre $L(f,P)$ y $U(f,P)$?**
  Respuesta: Porque en cada trozo $m_i\le f(t_i)\le M_i$ para cualquier punto de muestra.
- **¿Qué pasa con $L$ y con $U$ al agregar un punto a la partición?**
  Respuesta: $L$ sube o se queda igual y $U$ baja o se queda igual.
- **¿Cuánto vale $\int_0^{2\pi}\operatorname{sen}x\,dx$ y por qué no es un área?**
  Respuesta: $0$: la parte bajo el eje resta lo mismo que suma la de arriba.
- **¿Qué dice el teorema del valor medio para integrales sobre el viaje de Sofía?**
  Respuesta: Que en algún instante la velocidad fue exactamente la media, 80 km/h (a las 0,845 h y a las 3,155 h).
- **¿Es integrable toda función acotada en $[a,b]$?**
  Respuesta: No: la de Dirichlet tiene $L=0$ y $U=1$ en toda partición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la regla de Simpson y por qué su error baja como $1/n^4$?
   Pista: busca «Simpson's rule error term».
2. ¿Qué son las cuadraturas de Gauss y por qué con pocos puntos integran exactamente polinomios de grado alto?
   Pista: busca «Gaussian quadrature exact polynomial degree 2n − 1».
3. ¿Cómo funciona la función de Thomae, por qué es continua en los irracionales y cuánto vale su integral?
   Pista: busca «Thomae's function popcorn function integral».
4. ¿Por qué el error de la integración de Monte Carlo baja como $1/\sqrt n$ sin importar la dimensión?
   Pista: busca «Monte Carlo integration convergence rate dimension».
5. ¿Qué es la integral de Riemann-Stieltjes y para qué se usa en probabilidad?
   Pista: busca «Riemann–Stieltjes integral cumulative distribution function».

## Para saber más

### Para saber más

- [The Definite Integral (OpenStax Calculus 1)](https://openstax.org/books/calculus-volume-1/pages/5-2-the-definite-integral) · definición, área con signo y propiedades, en inglés
- [Riemann integral](https://en.wikipedia.org/wiki/Riemann_integral) · definiciones, criterio de Lebesgue y ejemplos, en inglés
- [Darboux integral](https://en.wikipedia.org/wiki/Darboux_integral) · las sumas superiores e inferiores y su equivalencia con Riemann, en inglés
- [Definition of the Definite Integral (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/DefnOfDefiniteIntegral.aspx) · ejemplos resueltos de sumas y propiedades, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la integración numérica de QUADPACK que usa la práctica, en inglés
