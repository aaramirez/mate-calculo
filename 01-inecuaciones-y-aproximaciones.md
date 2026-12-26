---
titulo: "Inecuaciones, errores y aproximaciones"
curso: "Cálculo en una variable"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inecuaciones, errores y aproximaciones

*El cálculo casi nunca dice «es igual a»: dice «está a menos de», «queda entre», «se equivoca en menos de». Antes del primer límite hace falta soltura con ese idioma. Este capítulo enseña a resolver desigualdades con álgebra y con gráficas, a leer el valor absoluto como una distancia, a encerrar una raíz que no se puede despejar, a medir cuánto se equivoca una aproximación y a usar la desigualdad triangular, la herramienta que aparecerá en casi todas las demostraciones del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Por qué el cálculo empieza con desigualdades

Un taller que fabrica tornillos no promete que cada uno mida exactamente 10 mm: promete que mide entre 9,95 y 10,05 mm. Esa promesa, «10 mm con una tolerancia de 0,05», es una desigualdad, y es la única clase de promesa que se puede cumplir en el mundo real. El cálculo hace lo mismo con los números: en lugar de exigir igualdades imposibles, dice qué tan cerca se está.

> **Imagínalo así.** Piensa en la tolerancia de una pieza como un margen alrededor de un blanco. Al cliente no le importa dónde cae exactamente el tornillo dentro del margen; le importa que no se salga. La pregunta del cálculo es siempre de ese tipo: «¿puedo garantizar que me quedo dentro del margen?», y la respuesta se escribe con desigualdades.

El ejemplo que recorre el curso es un viaje. Sofía maneja de Valle Alto a Puerto Azul por una autopista; sale del reposo y llega en reposo cuatro horas después. Su velocidad, en km/h, a las $t$ horas de salir es

$$
v(t)=120t-30t^2,\qquad 0\le t\le 4.\tag{1.1}
$$

¿Durante qué parte del viaje iba a más de 100 km/h? No se pregunta por un instante, sino por todos los $t$ que cumplen $v(t)>100$. Eso es una **inecuación** (*inequality*): una desigualdad con una incógnita, cuya solución es un conjunto de números.

$$
120t-30t^2>100 \iff 30t^2-120t+100<0 \iff 3t^2-12t+10<0.
$$

La parábola $3t^2-12t+10$ abre hacia arriba y se anula en $t=2\pm\tfrac{\sqrt6}{3}$, así que es negativa justo entre sus dos raíces. Sofía iba a más de 100 km/h para $t\in(2-\tfrac{\sqrt6}{3},\,2+\tfrac{\sqrt6}{3})\approx(1{,}184;\ 2{,}816)$, es decir, durante $\tfrac{2\sqrt6}{3}\approx1{,}633$ horas, una hora y 38 minutos.

*Diagrama: **El viaje de Sofía por encima de 100 km/h.** La velocidad $v(t)=120t-30t^2$ entre $t=0$ y $t=4$ horas, con su máximo de 120 km/h en $t=2$. La recta horizontal $v=100$ corta la curva en $t\approx1{,}184$ y $t\approx2{,}816$; el tramo de la curva que queda por encima está resaltado, y el intervalo solución está marcado sobre el eje del tiempo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-1))

Dos detalles de este cálculo se repiten en todo el curso. Primero, al pasar de $120t-30t^2>100$ a $30t^2-120t+100<0$ se multiplicó por $-1$ y **la desigualdad se dio vuelta**. Segundo, la respuesta no es un número sino un **intervalo** (*interval*). Para los dos hay notación fija.

**Definición 1.1** (intervalos). Para $a<b$ reales, el **intervalo abierto** $(a,b)$ es el conjunto de los $x$ con $a<x<b$; el **cerrado** $[a,b]$, el de los $x$ con $a\le x\le b$; y los semiabiertos $[a,b)$ y $(a,b]$ incluyen solo uno de los extremos. Con $\infty$ se escriben los no acotados: $(a,\infty)=\{x: x>a\}$ y $(-\infty,b]=\{x: x\le b\}$. El símbolo $\infty$ no es un número: nunca lleva corchete.

Un ejemplo: $[2,5)$ contiene al $2$ y al $4{,}999$, pero no al $5$. Un contraejemplo de una confusión frecuente: $(1,2)$ no es el par ordenado de la gráfica de una función, aunque se escriba igual; el contexto decide.

Las reglas para operar con desigualdades salen de los axiomas de orden de los reales, que se demuestran en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/temario.html). Aquí se usan.

**Proposición 1.2** (reglas del orden). Sean $a,b,c$ reales con $a<b$. Entonces $a+c<b+c$; si $c>0$, $ac<bc$; si $c<0$, $ac>bc$. Si además $0<a<b$, entonces $\tfrac1a>\tfrac1b$.

*Diagrama: **Multiplicar por un negativo da vuelta la recta.** Arriba, la recta con $a=1$ a la izquierda de $b=3$. En el medio, sumar $2$ traslada los dos puntos sin cambiar su orden. Abajo, multiplicar por $-1$ refleja la recta en el cero: $-3$ queda a la izquierda de $-1$, y la desigualdad se invierte. A la derecha, las cuatro reglas en una tabla.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-2))

La regla del recíproco se explica con el mismo dibujo: si $0<a<b$, dividir por el número positivo $ab$ da $\tfrac1b<\tfrac1a$. Con signos distintos falla: $-1<2$, pero $\tfrac1{-1}=-1<\tfrac12$, y el orden no se invierte.

## Inecuaciones con valor absoluto: distancias en la recta

El valor absoluto se usa en este curso para una sola cosa: medir distancias. Dos casas en una calle recta, una en el kilómetro 3 y otra en el 7, están a $|7-3|=4$ km, y también a $|3-7|=4$: la distancia no tiene dirección.

**Definición 1.3** (valor absoluto y distancia). El **valor absoluto** (*absolute value*) de $x$ es $|x|=x$ si $x\ge0$ y $|x|=-x$ si $x<0$. La **distancia** entre $x$ y $a$ en la recta es $|x-a|$.

De la definición salen tres propiedades que se usan sin pensar: $|x|\ge0$, con igualdad solo si $x=0$; $|xy|=|x|\,|y|$; y $-|x|\le x\le|x|$. Un ejemplo: $|-5|=5$ y $|{-2}\cdot3|=6=|-2|\,|3|$. Un contraejemplo: $|x+y|$ **no** es $|x|+|y|$ en general, pues $|3+(-3)|=0$ y $|3|+|-3|=6$; cuánto se separan es el tema de la última sección.

El valor absoluto convierte frases sobre cercanía en intervalos. «$x$ está a menos de $r$ del número $a$» se escribe $|x-a|<r$ y se lee en la recta como un intervalo centrado en $a$.

**Teorema 1.4** (distancia menor y mayor que r). Sea $r>0$. Entonces

$$
|x-a|<r \iff a-r<x<a+r,\tag{1.2}
$$

y $|x-a|>r$ si y solo si $x<a-r$ o $x>a+r$.

La idea: si $x-a$ es positivo, la condición es $x-a<r$; si es negativo, es $a-x<r$. Las dos juntas dicen que $x$ no se aleja de $a$ más de $r$ hacia ningún lado.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-abs-intervalo).** Como $|y|<r$ equivale a «$y<r$ y $-y<r$» (porque $|y|$ es $y$ o $-y$, y el mayor de los dos es $|y|$), se tiene $|y|<r\iff -r<y<r$. Con $y=x-a$: $-r<x-a<r$, y sumando $a$ a las tres partes, $a-r<x<a+r$. La segunda afirmación es la negación de la primera con las igualdades aparte: $|x-a|\ge r$ si y solo si $x\le a-r$ o $x\ge a+r$, y se quitan los casos $|x-a|=r$.

∎

*Diagrama: **El valor absoluto como distancia.** Arriba, la recta con el centro $a$ y el intervalo abierto $(a-r,a+r)$ en verde: son los puntos a menos de $r$ de $a$, con dos flechas de largo $r$. Abajo, los dos rayos $x<a-r$ y $x>a+r$ en naranja: los puntos a más de $r$. Debajo, dos casos con números: $|x-3|<2$ da $(1,5)$ y $|2x-1|\ge3$ da $(-\infty,-1]\cup[2,\infty)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-3))

**Ejemplo 1.5** (dos inecuaciones con valor absoluto). $|x-3|<2$ dice «a menos de 2 del 3»: por [(1.2)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-banda), $1<x<5$, el intervalo $(1,5)$.

$|2x-1|\ge3$ pide primero sacar el factor: $|2x-1|=2\,|x-\tfrac12|$, así que la condición es $|x-\tfrac12|\ge\tfrac32$, «a una distancia de al menos $\tfrac32$ del punto $\tfrac12$». Eso da $x\le-1$ o $x\ge2$: la solución es $(-\infty,-1]\cup[2,\infty)$.

> **Laboratorio interactivo: Predice el conjunto solución de |x − 3| < 2 marcándolo en la recta, y compruébalo con la distancia al 3 dibujada como un segmento**
>
> Elige una inecuación y marca tu predicción: mueve los dos extremos con los deslizadores, elige si la solución está entre ellos o fuera de ellos y si los extremos entran. «Comprobar» pinta la solución verdadera sobre la tuya. Mueve el punto de prueba $x$: el segmento que lo une con el centro es la distancia, verde si cumple la inecuación y naranja si no.
>
> Los extremos se mueven de medio en medio. El segmento del punto de prueba mide la distancia que la inecuación compara con el radio.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-3

Una inecuación con $r\le0$ es una trampa frecuente: $|x-a|<0$ no tiene solución, porque una distancia nunca es negativa, y $|x-a|<r$ con $r$ negativo tampoco. El cálculo usa estos conjuntos con un nombre propio: el intervalo $(a-\delta,a+\delta)$ es el **entorno** (*neighborhood*) de radio $\delta$ de $a$, y el conjunto $0<|x-a|<\delta$, el mismo entorno sin su centro, es el **entorno reducido** (*punctured neighborhood*). Son las piezas de la definición de límite del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html). La teoría completa del valor absoluto está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/temario.html).

## Resolver inecuaciones con la gráfica

Una inecuación $f(x)>c$ tiene una lectura inmediata en la gráfica de $f$: son los $x$ donde la curva queda **por encima** de la recta horizontal $y=c$. Del mismo modo, $f(x)>g(x)$ son los $x$ donde la gráfica de $f$ queda encima de la de $g$; esta lectura se estudia con detalle en el [capítulo 11 de Funciones](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html).

La gráfica da la forma de la respuesta; el álgebra da los extremos exactos. Las dos se apoyan en un hecho que el [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html) demuestra con el teorema de Bolzano: un polinomio, y un cociente de polinomios, **solo cambia de signo donde se anula el numerador o el denominador**. Entre esos puntos el signo es constante, y basta probarlo en un punto de cada tramo.

**Ejemplo 1.6** (una inecuación racional con tabla de signos). Resolver $\dfrac{x-1}{x+2}\le0$. Los puntos críticos son $x=1$ (anula el numerador) y $x=-2$ (anula el denominador). Parten la recta en tres tramos. En $x=-3$ el cociente vale $\tfrac{-4}{-1}=4>0$; en $x=0$ vale $-\tfrac12<0$; en $x=2$ vale $\tfrac14>0$. La solución es el tramo del medio más los puntos donde el cociente vale cero: $(-2,1]$. El $-2$ queda fuera, porque ahí el cociente no existe.

*Diagrama: **Tabla de signos de $(x-1)/(x+2)$.** Una fila para cada factor y una para el cociente, con los tramos $(-\infty,-2)$, $(-2,1)$ y $(1,\infty)$. El factor $x-1$ es $-,-,+$; el factor $x+2$ es $-,+,+$; el cociente es $+,-,+$, con una doble barra en $-2$ (no existe) y un cero en $1$. Abajo, la solución de $\le0$ pintada en la recta: $(-2,1]$, con el $-2$ hueco y el $1$ lleno.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-4))

Un error clásico es multiplicar los dos lados por $x+2$ para «quitar el denominador»: si $x+2<0$, la desigualdad se invierte, y quien no separa los casos pierde la mitad de la solución. La tabla de signos evita el problema porque no multiplica nada.

*Diagrama: **Leer $|2x-1|\ge3$ en la gráfica.** La gráfica en forma de V de $y=|2x-1|$, con su vértice en $(\tfrac12,0)$, y la recta horizontal $y=3$. La curva queda encima de la recta a la izquierda de $x=-1$ y a la derecha de $x=2$; esos dos tramos están resaltados y proyectados sobre el eje $x$ como dos rayos con los extremos llenos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-5))

> **Laboratorio interactivo: Mueve una banda horizontal sobre la gráfica y mira qué intervalo de x cumple la inecuación**
>
> Elige una función y el tipo de inecuación: $f(x)>c$, $f(x)<c$ o la banda $|f(x)-c|<r$, que pide que la curva quede entre dos rectas. Mueve la altura $c$ y el ancho $r$: los tramos de la curva que cumplen se pintan de verde y sus $x$ aparecen sobre el eje. La lectura escribe el conjunto solución con sus intervalos.
>
> El ancho r solo cuenta en el modo banda. Los extremos de cada intervalo se calculan acercándose al cruce con la recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-1

El modo banda del laboratorio ya es la pregunta del límite: dada una franja horizontal alrededor de una altura, ¿qué $x$ mandan la curva adentro? En el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html) la franja se achica y la pregunta se vuelve una definición.

### Práctica (en la terminal): Inecuaciones en SymPy y en GeoGebra

Vas a resolver con SymPy tres inecuaciones del capítulo y a dibujarlas en GeoGebra. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `inecuaciones.py` dentro de `calculo` y ejecútalo con `python inecuaciones.py`.

```
"""Tres inecuaciones del capítulo 1 resueltas con SymPy."""
from sympy import Abs, Symbol, solve_univariate_inequality, sqrt

x = Symbol("x", real=True)
t = Symbol("t", real=True)

casos = [
    ("(x - 1)/(x + 2) <= 0", (x - 1) / (x + 2) <= 0, x),
    ("|2x - 1| >= 3", Abs(2 * x - 1) >= 3, x),
    ("120t - 30t^2 > 100", 120 * t - 30 * t**2 > 100, t),
]
for texto, desigualdad, var in casos:
    sol = solve_univariate_inequality(desigualdad, var, relational=False)
    print(f"{texto:22} ->  {sol}")

ini, fin = 2 - sqrt(6) / 3, 2 + sqrt(6) / 3
print("Sofía a más de 100 km/h entre", ini.evalf(4), "y", fin.evalf(4), "horas")
print("Duración:", (fin - ini).evalf(4), "horas")
```

2. Abre la [calculadora gráfica de GeoGebra](https://www.geogebra.org/calculator) (gratuita y sin registro) y escribe, una por línea, `f(x) = (x - 1)/(x + 2)`, `g(x) = abs(2x - 1) - 3` y `h(x) = 120x - 30x^2 - 100`. Cada inecuación quedó escrita como «función comparada con cero».
3. Para cada función, mira en qué tramos la curva queda por encima o por debajo del eje $x$ y compáralos con lo que imprimió SymPy.

**Qué observar:** SymPy responde con intervalos: `Interval.Lopen(-2, 1)` es $(-2,1]$ (abierto a la izquierda), la segunda es una unión (`Union`) de dos rayos y la tercera, un `Interval.open` entre $2-\sqrt6/3$ y $2+\sqrt6/3$, es el tramo de Sofía, que dura `1.633` horas. En GeoGebra, el intervalo de SymPy coincide con la zona donde la curva queda del lado pedido del eje: por encima para $>$ y $\ge$, por debajo para $<$ y $\le$. En $x=-2$ la primera curva salta y no toca el eje: por eso el $-2$ queda fuera.

## Aproximar una solución: tantear y acotar

Muchas ecuaciones no se pueden despejar. La ecuación

$$
x^3-2x-5=0\tag{1.3}
$$

es la que usó Isaac Newton para presentar su método de aproximación (lo publicó John Wallis en 1685), y no hay una fórmula sencilla que dé su raíz. Pero se puede **acorralar**: encerrarla en un intervalo cada vez más chico.

Sea $f(x)=x^3-2x-5$. Como $f(2)=-1<0$ y $f(3)=16>0$, la curva pasa de estar bajo el eje a estar encima entre $2$ y $3$. Que en algún punto de ese intervalo valga exactamente cero lo garantiza el teorema de Bolzano, que se demuestra en el [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html); aquí se usa la idea. Para afinar, se **tantea** con décimas: $f(2{,}0)=-1$ y $f(2{,}1)=0{,}061$, así que la raíz está en $(2{,}0;\ 2{,}1)$. Con centésimas: $f(2{,}09)\approx-0{,}0507$ y $f(2{,}10)=0{,}061$, así que está en $(2{,}09;\ 2{,}10)$. Con milésimas: $f(2{,}094)\approx-0{,}0062$ y $f(2{,}095)\approx0{,}0050$.

*Diagrama: **Tantear y acotar, como algoritmo.** Un diagrama de flujo: empezar con un intervalo $[a,b]$ donde $f(a)$ y $f(b)$ tienen signos distintos; partirlo en diez pedazos iguales; evaluar $f$ en los puntos de corte; quedarse con el pedazo donde cambia el signo; preguntar si el ancho ya es menor que la tolerancia. Si no, volver a partir; si sí, entregar el punto medio y la cota de error, la mitad del ancho.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-6))

*Diagrama: **Cuatro acercamientos a la raíz de $x^3-2x-5$.** Cuatro paneles, cada uno una ventana diez veces más angosta que la anterior: $[2,3]$, $[2{,}0;\ 2{,}1]$, $[2{,}09;\ 2{,}10]$ y $[2{,}094;\ 2{,}095]$. En cada uno, la curva cruza el eje, el pedazo con cambio de signo está resaltado y la ventana siguiente se indica con un recuadro. Debajo, la cifra que se gana en cada paso: $2$, $2{,}0$, $2{,}09$, $2{,}094$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-7))

Cada intervalo es una **cota** (*bound*) de la raíz $r$: si $r\in(a,b)$ y se responde con el punto medio $m=\tfrac{a+b}2$, el error es a lo sumo la mitad del ancho,

$$
|r-m|\le\frac{b-a}{2}.\tag{1.4}
$$

Con $(2{,}094;\ 2{,}095)$ la respuesta $2{,}0945$ tiene un error de a lo sumo $0{,}0005$. Lo notable es que esto se sabe **sin conocer $r$**: la cota sale del ancho del intervalo. Esa es la diferencia entre aproximar y adivinar.

Partir en diez gana una cifra decimal por ronda, pero pide hasta nueve evaluaciones. Partir en dos, que es la **bisección** (*bisection*), pide una sola evaluación por ronda y gana una fracción de cifra: después de $n$ mitades el ancho es $\tfrac{b-a}{2^n}$, y como $2^{10}=1024\approx10^3$, diez mitades dan unas tres cifras. El [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html) la convierte en un algoritmo con su demostración; el [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html) presenta el método de Newton, que gana muchas cifras por paso.

> **Laboratorio interactivo: Acorta el intervalo que encierra la raíz de x³ − 2x − 5 y cuenta las cifras correctas en cada paso**
>
> Empieza en $[2,3]$. Cada clic en «Partir en dos» se queda con la mitad donde cambia el signo; «Partir en diez» se queda con la décima parte. La ventana se acerca sola al intervalo actual. La tabla anota, en cada paso, el intervalo, su ancho, las cifras que la cota garantiza y las cifras que son correctas de verdad.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-2

En el laboratorio se ve algo que conviene decir en voz alta: a veces el punto medio acierta más cifras de las que la cota garantiza, por suerte. La cota es una promesa pesimista y segura; la cifra correcta es un dato que solo se sabe si se conoce la respuesta.

## Error absoluto, error relativo y cifras significativas

Un error de 1 km en los 320 km del viaje de Sofía es poco; un error de 1 km en la distancia a la panadería de la esquina es enorme. El tamaño de un error solo tiene sentido comparado con el tamaño de lo que se mide.

**Definición 1.7** (error absoluto y relativo). Si $p^*$ es una aproximación de $p$, el **error absoluto** (*absolute error*) es $|p-p^*|$ y, si $p\ne0$, el **error relativo** (*relative error*) es $\dfrac{|p-p^*|}{|p|}$, que a menudo se da en porcentaje.

Un ejemplo: si el odómetro marca 321 km y Sofía recorrió 320, el error absoluto es 1 km y el relativo, $\tfrac1{320}\approx0{,}0031$, un $0{,}31\,\%$. Una cinta que mide $2{,}01$ m en una pared de 2 m tiene un error absoluto cien mil veces más chico, $0{,}01$ m, pero un relativo mayor, $0{,}5\,\%$. Un contraejemplo de que el relativo siempre sirve: si $p=0$, no está definido, y si $p$ es muy chico, cualquier error lo hace explotar; por eso cerca de cero se usa el absoluto.

*Diagrama: **El mismo error, dos tamaños.** Arriba, dos reglas: la de 320 km con la marca del odómetro 1 km más allá, y la de 2 m con la marca de la cinta 1 cm más allá. Abajo, dos barras de error relativo en una misma escala: $0{,}31\,\%$ y $0{,}5\,\%$. El error absoluto del viaje es cien mil veces mayor y, aun así, el relativo es menor.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-8))

Las **cifras significativas** (*significant figures*) dicen cuántos dígitos de una aproximación son de fiar. Se usa la definición de los textos de análisis numérico, como el de Burden y Faires:

**Definición 1.8** (cifras significativas). $p^*$ aproxima a $p\ne0$ con $t$ **cifras significativas** si $t$ es el mayor entero no negativo tal que

$$
\frac{|p-p^*|}{|p|}\le5\cdot10^{-t}.
$$

$p^*$ tiene $k$ **decimales correctos** si $|p-p^*|\le0{,}5\cdot10^{-k}$.

Con $\pi\approx3{,}14$: el error absoluto es $0{,}00159$ y el relativo $0{,}000507$. Como $0{,}000507\le0{,}005$ pero $0{,}000507>0{,}0005$, son 3 cifras significativas, y como $0{,}00159\le0{,}005$, 2 decimales correctos. Con $\pi\approx\tfrac{22}{7}=3{,}142857\ldots$ el relativo es $0{,}000402\le0{,}0005$: la definición le da 4 cifras significativas, aunque solo coincidan $3{,}14$. Las definiciones miden el tamaño del error, no cuántos dígitos se copian: $2{,}9999$ aproxima a $3$ con 5 cifras sin compartir ninguna.

> **Laboratorio interactivo: Calculadora de errores: escribe un valor exacto y uno aproximado y mira, paso a paso, el error absoluto, el relativo y las cifras significativas**
>
> Escribe el valor exacto (un número o una expresión como `pi`, `e`, `sqrt(2)` o `22/7`) y la aproximación. La calculadora muestra el error absoluto, el relativo y su porcentaje, y compara el relativo con la escalera $5\cdot10^{-t}$ para hallar las cifras significativas. La recta de arriba se acerca hasta que se ven los dos valores separados.
>
> Se aceptan números con coma o punto, + − * / ^, paréntesis, pi, e y sqrt(…).
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-4

Las computadoras viven de esto. Un número de **coma flotante** (*floating point*) de doble precisión, el tipo `float` de Python y el normal de NumPy, guarda 53 cifras binarias, unas 15 o 16 decimales: cada operación se redondea con un error relativo de a lo sumo $2^{-53}\approx1{,}1\cdot10^{-16}$, según la norma **IEEE 754** (del *Institute of Electrical and Electronics Engineers*, la asociación de ingenieros que la publica), la que siguen casi todos los procesadores. Por eso en Python `0.1 + 0.2` da `0.30000000000000004`: ni $0{,}1$ ni $0{,}2$ tienen una escritura binaria finita, y lo que se suma son sus aproximaciones. El error relativo es diminuto, pero comparar con `==` falla; se compara con una tolerancia, como hace `math.isclose`.

## La desigualdad triangular, la herramienta de todo el curso

Ir de una casa a otra pasando por una tercera nunca es más corto que ir directo. En la recta, esa obviedad se escribe con valores absolutos, y casi todas las demostraciones de los capítulos que siguen la usan al menos una vez.

**Teorema 1.9** (desigualdad triangular). Para todos los reales $a$ y $b$,

$$
|a+b|\le|a|+|b|,\tag{1.5}
$$

con igualdad si y solo si $a$ y $b$ no tienen signos opuestos, es decir, si $ab\ge0$.

La idea: sumar dos números del mismo signo acumula su tamaño; si tienen signos opuestos, uno descuenta al otro.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-triangular).** Por la propiedad $-|x|\le x\le|x|$, se tiene $-|a|\le a\le|a|$ y $-|b|\le b\le|b|$. Sumando, $-(|a|+|b|)\le a+b\le|a|+|b|$, que por el [Teorema 1.4](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-abs-intervalo) (con $\le$ en lugar de $<$, la misma cuenta) es $|a+b|\le|a|+|b|$. Para la igualdad: si $ab\ge0$, los dos son $\ge0$ o los dos $\le0$, y en ambos casos $|a+b|=|a|+|b|$ se comprueba directo. Si $ab<0$, digamos $a>0>b$, entonces $a+b<a=|a|$ y $-(a+b)<-b=|b|$, así que $|a+b|<\max(|a|,|b|)\le|a|+|b|$ y la desigualdad es estricta.

∎

*Diagrama: **Por qué se llama triangular.** A la izquierda, en la recta: dos flechas $a$ y $b$ del mismo sentido que se ponen una tras otra, con $|a+b|=|a|+|b|$; y dos de sentido opuesto, donde la segunda retrocede y $|a+b|<|a|+|b|$. A la derecha, en el plano: un triángulo con lados $\vec a$, $\vec b$ y $\vec a+\vec b$, donde un lado nunca es más largo que la suma de los otros dos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-9))

Dos consecuencias se usan tanto como el teorema.

**Corolario 1.10** (formas de la desigualdad triangular). Para todos los reales $a$, $b$ y $c$: (i) $|a-c|\le|a-b|+|b-c|$, y (ii) $\big||a|-|b|\big|\le|a-b|$.

**Demostración · [Corolario 1.10](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-triangular-cor).** (i) Se aplica [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular) a $a-c=(a-b)+(b-c)$. (ii) Por [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular), $|a|=|(a-b)+b|\le|a-b|+|b|$, así que $|a|-|b|\le|a-b|$. Cambiando los papeles, $|b|-|a|\le|b-a|=|a-b|$. Las dos juntas dicen que $|a|-|b|$ está entre $-|a-b|$ y $|a-b|$, que es (ii).

∎

La forma (i) es la del triángulo: la distancia de $a$ a $c$ no supera el rodeo por $b$. La forma (ii) dice que los números cercanos tienen valores absolutos cercanos.

> **Laboratorio interactivo: Arrastra los puntos a y b en la recta y compara |a + b| con |a| + |b|: mira cuándo la desigualdad triangular se vuelve igualdad**
>
> Arrastra $a$ y $b$ sobre la recta o usa los deslizadores. Debajo, las dos flechas se ponen una tras otra y se comparan dos barras: $|a+b|$ y $|a|+|b|$. La lectura dice cuánto se pierde en el rodeo y avisa cuándo hay igualdad. Con la casilla, compara también $\big||a|-|b|\big|$ con $|a-b|$.
>
> Arrastra los puntos a (azul) y b (naranja) sobre la recta de arriba, o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-5

En el cálculo la desigualdad triangular trabaja de dos maneras. La primera es **repartir un error**: si $|x-a|<\tfrac\varepsilon2$ y $|y-b|<\tfrac\varepsilon2$, entonces

$$
|(x+y)-(a+b)|\le|x-a|+|y-b|<\tfrac\varepsilon2+\tfrac\varepsilon2=\varepsilon .\tag{1.6}
$$

Es el error de una suma: si cada sumando se aproxima con error menor que la mitad de la tolerancia, la suma queda dentro de la tolerancia. La regla del límite de una suma, en el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html), es exactamente esta cuenta.

La segunda es **acotar un factor**. Si $|x-2|<1$, entonces $|x+2|=|(x-2)+4|\le|x-2|+4<5$, y por eso

$$
|x^2-4|=|x-2|\,|x+2|<5\,|x-2|.\tag{1.7}
$$

La diferencia $|x^2-4|$, que es complicada, queda controlada por $|x-2|$, que es simple. Con esta cuenta se demuestra en el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html) que $x^2$ se acerca a $4$ cuando $x$ se acerca a $2$.

*Diagrama: **Las desigualdades de este capítulo en el resto del curso.** En el centro, $|x-a|<\delta$ y la desigualdad triangular. Flechas hacia los capítulos que las usan: límites (la definición $\varepsilon$-$\delta$ y la suma de límites), continuidad (la bisección y su cota de error), derivada (el error de la recta tangente), Taylor (la cota del resto), integral (sumas superiores e inferiores que encierran el área) e impropias (la comparación con una cota).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-10))

> **En la práctica.** **Tolerancias en el código.** Las desigualdades de este capítulo están en todo programa que calcula. `math.isclose(a, b, rel_tol=1e-9)` de Python y `numpy.allclose` comparan dos números con un error relativo y uno absoluto, porque `==` falla con coma flotante. Las pruebas automáticas hacen lo mismo con `pytest.approx`. Los métodos numéricos de SciPy, como `scipy.optimize.brentq`, que encierra una raíz como en este capítulo, se detienen cuando el intervalo es más chico que una tolerancia `xtol`. El GPS del carro de Sofía da su posición con un margen de error de algunos metros, y los planos de fabricación escriben las medidas como «nominal ± tolerancia».

## Ejercicios

**Ejercicio 1.1** ★☆☆. Resuelve $|x+2|<5$ y escribe la solución como intervalo. ¿Qué distancia describe?

**Pista.** $|x+2|=|x-(-2)|$ es la distancia de $x$ a $-2$.

**Solución.** Por [(1.2)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-banda) con $a=-2$ y $r=5$: $-7<x<3$, el intervalo $(-7,3)$. Son los puntos a menos de 5 del $-2$.

**Ejercicio 1.2** ★☆☆. Calcula el error absoluto, el relativo y las cifras significativas de la aproximación $\sqrt2\approx1{,}41$. Usa $\sqrt2=1{,}41421356\ldots$

**Pista.** Compara el relativo con $5\cdot10^{-2}$, $5\cdot10^{-3}$ y $5\cdot10^{-4}$.

**Solución.** Error absoluto: $0{,}00421$. Relativo: $\tfrac{0{,}00421}{1{,}414}\approx0{,}00298$. Como $0{,}00298\le0{,}005$ pero $>0{,}0005$, son 3 cifras significativas.

**Ejercicio 1.3** ★★☆. Resuelve (a) $x^2-5x+6\le0$ y (b) $\dfrac{x+1}{x-3}>0$.

**Pista.** Factoriza (a) y haz una tabla de signos en los dos casos.

**Solución.** (a) $x^2-5x+6=(x-2)(x-3)$, negativo entre las raíces y cero en ellas: $[2,3]$. (b) Los puntos críticos son $-1$ y $3$; el cociente es positivo en $(-\infty,-1)$ y en $(3,\infty)$ y negativo entre ellos. La solución es $(-\infty,-1)\cup(3,\infty)$.

**Ejercicio 1.4** ★★☆. ¿Durante qué parte del viaje iba Sofía a 90 km/h o más? ¿Cuánto tiempo fue?

**Pista.** Plantea $120t-30t^2\ge90$ y divide por $-30$ con cuidado.

**Solución.** $120t-30t^2\ge90\iff t^2-4t+3\le0\iff(t-1)(t-3)\le0\iff t\in[1,3]$. Fueron dos horas, de la primera a la tercera.

**Ejercicio 1.5** ★★☆. Resuelve $|x-1|+|x+1|<4$. Interpreta el resultado con distancias.

**Pista.** $|x-1|+|x+1|$ es la suma de las distancias de $x$ a $1$ y a $-1$. Separa los casos $x\le-1$, $-1<x<1$ y $x\ge1$.

**Solución.** Si $x\ge1$: $2x<4$, es decir $x<2$. Si $-1<x<1$: la suma vale $2<4$ siempre. Si $x\le-1$: $-2x<4$, es decir $x>-2$. La solución es $(-2,2)$: los puntos cuya distancia total a $-1$ y $1$ es menor que 4.

**Ejercicio 1.6** ★★☆. La ecuación $x^3+x-1=0$ tiene una raíz en $[0,1]$. Encuéntrala en un intervalo de ancho $0{,}01$ y da una aproximación con su cota de error.

**Pista.** Evalúa en $0{,}6$, $0{,}7$ y luego en $0{,}68$ y $0{,}69$.

**Solución.** $f(0{,}6)=-0{,}184$ y $f(0{,}7)=0{,}043$: la raíz está en $(0{,}6;\ 0{,}7)$. $f(0{,}68)\approx-0{,}0056$ y $f(0{,}69)\approx0{,}0185$: está en $(0{,}68;\ 0{,}69)$. La aproximación $0{,}685$ tiene un error de a lo sumo $0{,}005$ por [(1.4)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-cota-medio). (La raíz es $0{,}6823\ldots$)

**Ejercicio 1.7** ★★★. Demuestra que si $|x-3|<1$, entonces $|x^2-9|<7\,|x-3|$. Deduce que si $|x-3|<\min\!\big(1,\tfrac{\varepsilon}{7}\big)$, entonces $|x^2-9|<\varepsilon$.

**Pista.** Imita [(1.7)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-acotar-factor): escribe $x+3=(x-3)+6$.

**Solución.** $|x+3|=|(x-3)+6|\le|x-3|+6<7$, así que $|x^2-9|=|x-3|\,|x+3|<7\,|x-3|$. Si además $|x-3|<\tfrac\varepsilon7$, entonces $|x^2-9|<7\cdot\tfrac\varepsilon7=\varepsilon$. Este es el modelo de las demostraciones de límites del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html).

**Ejercicio 1.8** ★★★. Demuestra que $|a_1+a_2+\dots+a_n|\le|a_1|+|a_2|+\dots+|a_n|$ para todo $n\ge1$.

**Pista.** Inducción: escribe $a_1+\dots+a_{n+1}=(a_1+\dots+a_n)+a_{n+1}$ y usa [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular).

**Solución.** Para $n=1$ es una igualdad. Si vale para $n$, entonces $|a_1+\dots+a_{n+1}|\le|a_1+\dots+a_n|+|a_{n+1}|\le|a_1|+\dots+|a_n|+|a_{n+1}|$, por la desigualdad triangular y luego la hipótesis. Así el error de una suma de $n$ aproximaciones no supera la suma de los errores.

**Ejercicio 1.9** ★★★. Con la bisección, empezando en un intervalo de ancho 1, ¿cuántas mitades hacen falta para que el punto medio tenga un error garantizado menor que $10^{-6}$?

**Pista.** Después de $n$ mitades el ancho es $2^{-n}$ y la cota del punto medio es la mitad del ancho.

**Solución.** Se pide $2^{-n}/2=2^{-(n+1)}<10^{-6}$, es decir $2^{n+1}>10^6$. Como $2^{19}=524\,288<10^6<1\,048\,576=2^{20}$, hace falta $n+1\ge20$: 19 mitades.

## Con la IA

### Prompt para la IA: Revisa mi tabla de signos

```
Te voy a dar una inecuación racional y mi tabla de signos, tramo por tramo. Revisa cada signo, dime si olvidé algún punto crítico (un cero del denominador cuenta) y si decidí bien qué extremos entran en la solución. No me des la respuesta completa: señala solo el primer error y espera mi corrección.
```

### Prompt para la IA: Practica con la desigualdad triangular

```
Dame cinco desigualdades del tipo «si $|x-a|<1$ entonces $|p(x)-p(a)|<C\,|x-a|$», con $p$ un polinomio de grado 2 o 3, para que yo encuentre una constante $C$ válida usando la desigualdad triangular. Cuando responda, comprueba mi $C$ y dime si se podía obtener una más chica.
```

## La idea clave

Acotar un error es decir cuán cerca estás sin saber exactamente dónde estás. Una inecuación se resuelve buscando dónde cambia el signo, y $|x-a|<r$ es el intervalo de los puntos a menos de $r$ de $a$. Una raíz que no se puede despejar se encierra en intervalos cada vez más chicos, y la mitad del ancho es una cota garantizada del error. El error relativo compara el error con el tamaño de lo que se mide, y la desigualdad triangular permite repartir una tolerancia entre varias partes: con ella empiezan los límites.

## Pruébate

### Pruébate

- **¿Por qué se invierte la desigualdad al multiplicar por $-1$?**
  Respuesta: Porque multiplicar por $-1$ refleja la recta en el cero: lo que estaba a la izquierda pasa a la derecha.
- **¿Qué conjunto es $|x-a|<r$, con $r>0$?**
  Respuesta: El intervalo abierto $(a-r,a+r)$: los puntos a menos de $r$ de $a$.
- **¿Por qué se excluye $-2$ en la solución de $\frac{x-1}{x+2}\le0$?**
  Respuesta: Porque ahí el denominador se anula y el cociente no existe.
- **Si la raíz está en $(2{,}094;\ 2{,}095)$, ¿qué error tiene $2{,}0945$?**
  Respuesta: A lo sumo $0{,}0005$, la mitad del ancho.
- **¿Cuándo conviene el error relativo y cuándo el absoluto?**
  Respuesta: El relativo, para comparar errores de cantidades de tamaños distintos; el absoluto, cerca de cero, donde el relativo no existe o explota.
- **¿Cuándo vale la igualdad $|a+b|=|a|+|b|$?**
  Respuesta: Cuando $a$ y $b$ no tienen signos opuestos ($ab\ge0$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo guarda la norma IEEE 754 un número de doble precisión en 64 bits, y qué son el signo, el exponente y la mantisa?
   Pista: busca «IEEE 754 double precision format».
2. ¿Qué es el épsilon de la máquina y por qué en Python vale `2.220446049250313e-16`?
   Pista: busca «machine epsilon» y `sys.float_info`.
3. ¿Qué es la desigualdad de las medias aritmética y geométrica, y cómo se demuestra con un cuadrado?
   Pista: busca «AM-GM inequality proof».
4. ¿Por qué el método de Newton converge tan rápido y qué quiere decir «convergencia cuadrática»?
   Pista: busca «Newton's method quadratic convergence».
5. ¿Qué es una norma en un espacio de vectores y por qué se le exige la desigualdad triangular?
   Pista: busca «norm vector space triangle inequality».

## Para saber más

### Para saber más

- [SymPy: resolver inecuaciones](https://docs.sympy.org/latest/modules/solvers/inequalities.html) · la documentación de solve_univariate_inequality, en inglés
- [Python: aritmética de coma flotante](https://docs.python.org/3/tutorial/floatingpoint.html) · por qué 0.1 + 0.2 no da 0.3, en inglés
- [GeoGebra, calculadora gráfica](https://www.geogebra.org/calculator) · para dibujar inecuaciones y mirar sus soluciones, gratuita
- [Triangle inequality](https://en.wikipedia.org/wiki/Triangle_inequality) · la desigualdad triangular en la recta, el plano y los espacios métricos, en inglés
- [Approximation error](https://en.wikipedia.org/wiki/Approximation_error) · error absoluto y relativo con ejemplos, en inglés
- [OpenStax, Calculus Volume 1](https://openstax.org/details/books/calculus-volume-1) · libro libre de cálculo con un repaso de desigualdades y valor absoluto, en inglés
