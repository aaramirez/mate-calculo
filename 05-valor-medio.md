---
titulo: "Los teoremas del valor medio y la regla de L'Hôpital"
curso: "Cálculo en una variable"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-calculo/05-valor-medio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los teoremas del valor medio y la regla de L'Hôpital

*Sofía recorrió 320 km en 4 horas: su velocidad media fue de 80 km/h. ¿Hubo un instante en que el velocímetro marcó exactamente 80? El sentido común dice que sí, y el teorema del valor medio lo demuestra para cualquier función derivable. Ese puente entre lo que pasa en un intervalo y lo que pasa en un punto sostiene casi todo lo que sigue: que derivada nula significa función constante, que derivada positiva significa función creciente, las desigualdades con derivadas y la regla de L'Hôpital para los límites indeterminados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/05-valor-medio.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Teorema de Rolle, con demostración

Lanza una pelota hacia arriba y atrápala a la misma altura de la que salió. En algún momento del vuelo dejó de subir y empezó a bajar, y en ese instante su velocidad vertical fue cero. No hace falta saber nada de la pelota (cuánto pesa, con qué fuerza la lanzaste) para afirmarlo: basta que salga y llegue a la misma altura sin saltos. Ese es el teorema de Rolle.

> **Imagínalo así.** Piensa en una caminata por un cerro que empieza y termina en el mismo pueblo, a la misma altura. Si el camino sube en algún tramo, en algún punto llegas a lo más alto, y ahí el camino está plano: ni sube ni baja. Si nunca sube ni baja, todo el camino es plano. En cualquier caso hay un punto plano.

El viaje de Sofía da un ejemplo inmediato. Sale de Valle Alto en reposo y llega a Puerto Azul en reposo: su velocidad $v(t)=120t-30t^2$ km/h vale $0$ en $t=0$ y en $t=4$. Rolle, aplicado a $v$, dice que en algún instante la aceleración $a(t)=v'(t)$ fue cero. En efecto, $a(t)=120-60t$ se anula en $t=2$: es el instante en que deja de acelerar y empieza a frenar, el de la velocidad máxima de $120$ km/h.

La demostración se apoya en un hecho sobre los extremos. En la cima de un cerro liso el suelo está plano: si la pendiente fuera positiva, un paso adelante subiría más; si fuera negativa, un paso atrás.

**Lema 5.1** (Fermat: en un extremo interior la derivada se anula). Sea $f$ definida en un intervalo abierto que contiene a $c$. Si $f$ tiene en $c$ un máximo o un mínimo local y es derivable en $c$, entonces $f'(c)=0$.

**Demostración · [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat).** Supón que es un máximo local: hay $\delta>0$ tal que $f(c+h)\le f(c)$ si $|h|<\delta$. Para $0<h<\delta$, el cociente $\dfrac{f(c+h)-f(c)}{h}$ es $\le0$, porque el numerador es $\le0$ y el denominador positivo; su límite cuando $h\to0^+$, que es $f'(c)$, es entonces $\le0$. Para $-\delta<h<0$ el numerador sigue siendo $\le0$ y el denominador es negativo, así que el cociente es $\ge0$ y su límite por la izquierda, otra vez $f'(c)$, es $\ge0$. Juntas, $f'(c)=0$. Un mínimo local de $f$ es un máximo local de $-f$.

∎

El lema dice dónde **buscar** extremos, no que los haya: $f(x)=x^3$ tiene $f'(0)=0$ y no tiene extremo en $0$. Y pide que $c$ sea interior: $f(x)=x$ en $[0,1]$ tiene su máximo en $1$, con $f'(1)=1$.

**Teorema 5.2** (Rolle). Sea $f$ continua en $[a,b]$ y derivable en $(a,b)$, con $f(a)=f(b)$. Entonces existe $c\in(a,b)$ con $f'(c)=0$.

La idea: una función continua en un intervalo cerrado alcanza su máximo y su mínimo; si los dos están en los extremos, la función es constante, y si no, uno de ellos es interior y el lema de Fermat hace el resto.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-rolle).** Por el teorema de los valores extremos de Weierstrass ([cap. 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)), $f$ alcanza en $[a,b]$ un máximo $M$ y un mínimo $m$. Si $M=m$, $f$ es constante y $f'(c)=0$ para todo $c\in(a,b)$. Si $M>m$, como $f(a)=f(b)$, al menos uno de los dos valores, $M$ o $m$, es distinto de $f(a)$, y se alcanza en un punto $c$ que no es $a$ ni $b$. Ese $c$ está en $(a,b)$, $f$ es derivable allí y tiene un extremo, así que $f'(c)=0$ por el [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat).

∎

*Diagrama: **Rolle en tres pasos.** A la izquierda, una curva que sale y llega a la misma altura $f(a)=f(b)$, con la recta de puntos que une los extremos. En el centro, Weierstrass marca su máximo, que cae dentro del intervalo. A la derecha, Fermat dibuja ahí la tangente horizontal: $f'(c)=0$. Debajo, el caso en que el máximo y el mínimo están en los bordes: la función es constante y cualquier $c$ sirve.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-1))

Las tres hipótesis hacen falta, y cada una tiene su contraejemplo. Sin continuidad en un extremo, $f(x)=x$ en $[0,1)$ con $f(1)=0$ cumple $f(0)=f(1)$ pero $f'=1$ en todo el interior. Sin derivabilidad, $f(x)=|x|$ en $[-1,1]$ tiene $f(-1)=f(1)$ y su mínimo en $0$, donde hay pico y no derivada; en el resto, $f'=\pm1$. Y sin alturas iguales, $f(x)=x$ en $[0,1]$ no tiene ninguna tangente horizontal.

*Diagrama: **Lo que pasa si falta una hipótesis.** Tres paneles. Primero, una recta que sube y un extremo derecho que salta hacia abajo: no es continua en $[a,b]$. Segundo, el pico de $|x|$: no es derivable en $0$, justo donde está el mínimo. Tercero, una recta inclinada: las alturas de los extremos no son iguales. En ninguno hay tangente horizontal.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-2))

**Ejemplo 5.3** (una raíz y no más). La ecuación $x^5+x-1=0$ tiene una raíz real, y solo una. Que tiene una lo dice Bolzano ([cap. 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)): $p(x)=x^5+x-1$ vale $-1$ en $0$ y $1$ en $1$. Si tuviera dos, $r<s$, entonces $p(r)=p(s)=0$ y Rolle daría un $c$ entre ellas con $p'(c)=5c^4+1=0$, imposible porque $5c^4+1\ge1$. Bolzano encuentra raíces y Rolle las cuenta.

> **Laboratorio interactivo: Rolle paso a paso: la animación iguala las alturas de los extremos, busca el máximo en el interior y muestra que ahí la tangente es horizontal**
>
> Elige una curva y pulsa «Reproducir», o mueve el deslizador de progreso. Primero la curva se inclina hasta que sus extremos quedan a la misma altura (se le resta una recta). Después una línea vertical barre el intervalo y va guardando el punto más alto visto. Al final dibuja la tangente en ese máximo, horizontal. La lectura dice en qué fase estás, la diferencia de alturas y el punto $c$ con su derivada.
>
> Fase 1 (0 a 100): se resta una recta hasta igualar las alturas. Fase 2 (100 a 200): el barrido busca el extremo. Fase 3 (200 a 300): la tangente horizontal.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-lab-3

## Teorema del valor medio de Lagrange y su lectura en el viaje: en algún instante el velocímetro marcó la media

Sofía recorrió $s(4)=320$ km en $4$ horas. Su **velocidad media** (*average velocity*) fue $\dfrac{s(4)-s(0)}{4-0}=80$ km/h, la pendiente de la **cuerda** (*secant line*) que une los extremos de la gráfica de $s$. El velocímetro, en cambio, marca la **velocidad instantánea**, la pendiente de la tangente. ¿Marcó $80$ en algún momento? Al principio iba más despacio que $80$ y en la hora $2$ iba a $120$: tuvo que pasar por $80$. El teorema del valor medio lo garantiza siempre, aunque no se conozca la fórmula.

**Teorema 5.4** (del valor medio, de Lagrange). Sea $f$ continua en $[a,b]$ y derivable en $(a,b)$. Entonces existe $c\in(a,b)$ con

$$
f'(c)=\frac{f(b)-f(a)}{b-a}.\tag{5.1}
$$

Es Rolle con la cabeza inclinada: si se mira la curva tomando la cuerda como si fuera el suelo, los dos extremos quedan a la misma altura, y Rolle da un punto donde la curva va paralela a ese suelo.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm).** Sea $m=\dfrac{f(b)-f(a)}{b-a}$, la pendiente de la cuerda, y sea $h(x)=f(x)-\bigl[f(a)+m(x-a)\bigr]$, la distancia vertical entre la curva y la cuerda. Es continua en $[a,b]$ y derivable en $(a,b)$, por serlo $f$ y la recta, y $h(a)=0$, $h(b)=f(b)-f(a)-m(b-a)=0$. Por el [Teorema 5.2](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-rolle) hay $c\in(a,b)$ con $h'(c)=f'(c)-m=0$.

∎

*Diagrama: **La demostración: restar la cuerda.** A la izquierda, la curva $f$ entre $a$ y $b$, su cuerda de pendiente $m$ y, en el punto $c$, la tangente paralela a la cuerda. A la derecha, la función $h=f-\text{cuerda}$: sus extremos están a altura cero, su máximo está en el mismo $c$ y allí su tangente es horizontal. Lagrange es Rolle aplicado a $h$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-3))

En el viaje, la ecuación $v(c)=80$ es $120c-30c^2=80$, es decir, $3c^2-12c+8=0$, con soluciones $c=2\pm\tfrac{2}{\sqrt3}$: $c\approx0{,}845$ h (unos 51 minutos después de salir, acelerando) y $c\approx3{,}155$ h (frenando antes de llegar). El teorema prometía al menos uno; hay dos. Nunca dice cuántos ni dónde, solo que existe.

*Diagrama: **El velocímetro marcó la media dos veces.** Arriba, la posición $s(t)=60t^2-10t^3$ con la cuerda de $(0,0)$ a $(4,320)$, de pendiente $80$, y las dos tangentes paralelas en $t\approx0{,}845$ y $t\approx3{,}155$. Abajo, la velocidad $v(t)=120t-30t^2$ con la recta horizontal $v=80$, que la corta en esos mismos dos instantes. La cuerda de arriba es la recta de abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-4))

La misma idea se lee con incrementos: para cualquier $x$ y $x+\Delta x$ del intervalo,

$$
f(x+\Delta x)-f(x)=f'(c)\,\Delta x\quad\text{para algún } c \text{ entre } x \text{ y } x+\Delta x.\tag{5.2}
$$

El cambio de la función es la derivada por el cambio de la variable, **exactamente**, si la derivada se evalúa en el punto adecuado. La aproximación lineal del [cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html), $\Delta f\approx f'(x)\Delta x$, usaba el punto de partida; [(5.2)](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#eq:c05-incrementos) dice que hay un punto intermedio que no comete error. El precio es que no se sabe cuál es.

> **Laboratorio interactivo: Arrastra los extremos de un arco y mira dónde aparece la tangente paralela a la cuerda**
>
> Elige una función (el viaje de Sofía, una cúbica, el seno o la raíz) y arrastra los dos puntos naranjas que limitan el arco, o usa los deslizadores de $a$ y $b$. La cuerda es la recta gris; en verde, todas las tangentes paralelas a ella, en cada punto $c$ de $(a,b)$ donde $f'(c)$ es igual a la pendiente de la cuerda. La lectura da la pendiente, cada $c$ y el valor de $f'(c)$.
>
> Arrastra los puntos naranjas sobre la curva, o usa los deslizadores. Las tangentes verdes aparecen en cada c de (a, b) donde f′(c) es la pendiente de la cuerda.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-lab-1

> **En la práctica.** **El radar de tramo.** En varias autopistas del mundo la velocidad no se mide en un punto, sino en un tramo: una cámara lee la placa a la entrada, otra a la salida, y el sistema divide la distancia entre el tiempo. Si un carro recorrió 30 km en 15 minutos, su media fue de 120 km/h, y la multa por pasar de 110 se apoya en este teorema: si la media fue 120, en algún instante el velocímetro marcó exactamente 120. Estas **cámaras de velocidad media** (*average speed cameras*) funcionan con el reconocimiento automático de placas. Una aplicación de rutas que guarda las posiciones del **GPS** (*Global Positioning System*, sistema de posicionamiento global) hace la cuenta al revés: estima la velocidad con dos posiciones muy próximas en el tiempo, una cuerda cortísima que casi es tangente.

### Práctica (en la terminal): Con SymPy: los puntos c del valor medio para cinco funciones

Vas a pedirle a SymPy que resuelva $f'(c)=m$, con $m$ la pendiente de la cuerda, dentro de $(a,b)$ y a dibujar uno de los casos en GeoGebra. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `valor_medio.py` dentro de `calculo`.

```
"""Busca los puntos c del teorema del valor medio para cinco funciones.

Uso: python valor_medio.py
"""
import sympy as sp

x = sp.symbols("x", real=True)

casos = [
    ("x**3 en [-2, 2]", x**3, -2, 2),
    ("sen x en [0, 4*pi]", sp.sin(x), 0, 4 * sp.pi),
    ("e**x en [0, 1]", sp.exp(x), 0, 1),
    ("raiz de x en [0, 4]", sp.sqrt(x), 0, 4),
    ("viaje de Sofia en [0, 4]", 60 * x**2 - 10 * x**3, 0, 4),
]

for nombre, f, a, b in casos:
    m = sp.simplify((f.subs(x, b) - f.subs(x, a)) / (b - a))   # pendiente de la cuerda
    ecuacion = sp.Eq(sp.diff(f, x), m)                       # f'(c) = m
    cs = sp.solveset(ecuacion, x, sp.Interval.open(a, b))     # solo c dentro de (a, b)
    valores = ", ".join(f"{float(c):.4f}" for c in sorted(cs, key=float))
    print(f"{nombre}: pendiente {m} = {float(m):.4f}  ->  c = {valores}")
```

2. Córrelo:

```
# Windows
python valor_medio.py

# macOS y Linux
python3 valor_medio.py
```

En esta máquina, la salida fue:

```
x**3 en [-2, 2]: pendiente 4 = 4.0000  ->  c = -1.1547, 1.1547
sen x en [0, 4*pi]: pendiente 0 = 0.0000  ->  c = 1.5708, 4.7124, 7.8540, 10.9956
e**x en [0, 1]: pendiente -1 + E = 1.7183  ->  c = 0.5413
raiz de x en [0, 4]: pendiente 1/2 = 0.5000  ->  c = 1.0000
viaje de Sofia en [0, 4]: pendiente 80 = 80.0000  ->  c = 0.8453, 3.1547
```

3. En la [calculadora gráfica de GeoGebra](https://www.geogebra.org/calculator), gratuita y sin registro, escribe, una línea a la vez: `f(x) = x^3`, `A = (-2, f(-2))`, `B = (2, f(2))`, `Recta(A, B)`, `Tangente(-1.1547, f)` y `Tangente(1.1547, f)`.

**Qué observar:** que puede haber más de un $c$ ($x^3$ y el viaje tienen dos; el seno en $[0,4\pi]$, cuatro) y que el teorema solo asegura que existe uno. En GeoGebra las dos tangentes salen paralelas a la cuerda. La raíz no es derivable en $0$ y aun así hay $c$: el teorema pide derivabilidad solo en el intervalo abierto. Y $c=\ln(e-1)\approx0{,}5413$ para $e^x$ no es el punto medio: el teorema no dice dónde cae.

## Consecuencias: derivada nula implica constante, derivada positiva implica creciente

Que una función constante tiene derivada cero es una cuenta del [cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html). Lo contrario parece obvio y no lo es: ¿cómo se pasa de saber algo **en cada punto** (la pendiente es cero) a saber algo **en todo el intervalo** (no hay cambio)? Hace falta un puente, y el puente es [(5.2)](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#eq:c05-incrementos).

**Corolario 5.5** (derivada nula implica constante). Si $f'(x)=0$ para todo $x$ de un intervalo $I$, entonces $f$ es constante en $I$.

**Demostración · [Corolario 5.5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-constante).** Sean $x<y$ en $I$. $f$ es derivable, y por tanto continua, en $[x,y]$. Por el [Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm) hay $c\in(x,y)$ con $f(y)-f(x)=f'(c)(y-x)=0$. Así, $f$ toma el mismo valor en dos puntos cualesquiera.

∎

**Corolario 5.6** (misma derivada, misma función salvo una constante). Si $f'(x)=g'(x)$ para todo $x$ de un intervalo $I$, existe una constante $C$ con $f=g+C$ en $I$.

**Demostración · [Corolario 5.6](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-misma-derivada).** Se aplica el [Corolario 5.5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-constante) a $f-g$, cuya derivada es nula.

∎

Este segundo corolario es el que permite, en el [cap. 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html), reconstruir la posición de Sofía a partir de su velocidad: dos funciones con la misma velocidad difieren en el punto de partida, y nada más. Por eso las primitivas llevan su «$+\,C$».

**Corolario 5.7** (el signo de la derivada y la monotonía). Sea $f$ continua en un intervalo $I$ y derivable en su interior. Si $f'>0$ en el interior, $f$ es estrictamente creciente en $I$; si $f'\ge0$, es creciente (no decreciente). Con $f'<0$ y $f'\le0$, estrictamente decreciente y decreciente.

**Demostración · [Corolario 5.7](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-creciente).** Sean $x<y$ en $I$. Por el [Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm), $f(y)-f(x)=f'(c)(y-x)$ con $c$ interior. Si $f'(c)>0$, la diferencia es positiva; si $f'(c)\ge0$, es $\ge0$. Los casos decrecientes son iguales con el signo cambiado.

∎

*Diagrama: **De la derivada a la función, siempre por el valor medio.** A la izquierda, lo que se sabe en cada punto: $f'=0$, $f'>0$, $f'<0$ o $|f'|\le M$. En el centro, el puente: $f(y)-f(x)=f'(c)(y-x)$. A la derecha, lo que se concluye en todo el intervalo: constante, creciente, decreciente o $|f(y)-f(x)|\le M|y-x|$. Abajo, aparte, la condición que no se puede saltar: el dominio tiene que ser un intervalo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-5))

La hipótesis «intervalo» no es decorativa. La función $f(x)=1/x$ tiene $f'(x)=-1/x^2<0$ en todo su dominio y, sin embargo, $f(-1)=-1<1=f(1)$: no es decreciente en $\mathbb{R}\setminus\{0\}$, aunque sí en cada uno de sus dos pedazos. Y la función que vale $0$ en $x<0$ y $1$ en $x>0$ tiene derivada nula en todo su dominio sin ser constante. En los dos casos el dominio tiene un hueco, y el valor medio no puede cruzarlo.

El recíproco del [Corolario 5.7](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-creciente) tampoco es exacto: $x^3$ es estrictamente creciente y $f'(0)=0$. Una función estrictamente creciente puede tener derivada nula en puntos aislados.

Con desigualdades en lugar de signos se obtiene la versión cuantitativa, la que de verdad se usa: si $|f'(x)|\le M$ en un intervalo, entonces

$$
|f(y)-f(x)|\le M\,|y-x|.\tag{5.3}
$$

Es la **desigualdad del valor medio** (*mean value inequality*). En el viaje: si el velocímetro nunca pasó de $120$ km/h, en $4$ horas Sofía no pudo recorrer más de $480$ km, sin saber nada más de su manejo. Y sale una desigualdad que se usa a menudo: como $|\cos|\le1$,

$$
|\operatorname{sen} x-\operatorname{sen} y|\le|x-y|\quad\text{para todo } x,y.
$$

**Ejemplo 5.8** (una desigualdad con el valor medio). Para $x>0$ se cumple $\dfrac{x}{1+x}<\ln(1+x)<x$. Se aplica el [Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm) a $\ln t$ en $[1,1+x]$: $\ln(1+x)-\ln1=\dfrac1c\,x$ con $1<c<1+x$. Como $\dfrac1{1+x}<\dfrac1c<1$, multiplicando por $x>0$ salen las dos desigualdades. Con $x=0{,}1$ queda $0{,}0909<\ln1{,}1\approx0{,}0953<0{,}1$.

## Teorema del valor medio de Cauchy

A veces hay dos funciones del mismo tiempo, como dos corredores en una pista. Si al final uno avanzó el doble que el otro, ¿hubo un instante en que su velocidad era exactamente el doble? El teorema de Cauchy responde que sí, y no es lo mismo que aplicar Lagrange a cada uno, porque Lagrange da un instante para el primero y otro, quizá distinto, para el segundo. Cauchy encuentra un **mismo** instante para los dos.

**Teorema 5.9** (del valor medio, de Cauchy). Sean $f$ y $g$ continuas en $[a,b]$ y derivables en $(a,b)$. Entonces existe $c\in(a,b)$ con

$$
\bigl(f(b)-f(a)\bigr)\,g'(c)=\bigl(g(b)-g(a)\bigr)\,f'(c).\tag{5.4}
$$

Si además $g'$ no se anula en $(a,b)$, entonces $g(b)\ne g(a)$ y $\dfrac{f(b)-f(a)}{g(b)-g(a)}=\dfrac{f'(c)}{g'(c)}$.

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-cauchy).** Sea $h(x)=\bigl(f(b)-f(a)\bigr)g(x)-\bigl(g(b)-g(a)\bigr)f(x)$. Es continua en $[a,b]$ y derivable en $(a,b)$, y una cuenta directa da $h(a)=f(b)g(a)-g(b)f(a)=h(b)$. Por el [Teorema 5.2](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-rolle) hay $c$ con $h'(c)=0$, que es [(5.4)](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#eq:c05-cauchy). Si $g'$ no se anula, $g(b)\ne g(a)$ por Rolle aplicado a $g$, y se puede dividir.

∎

Con $g(x)=x$ el teorema de Cauchy es el de Lagrange. Su dibujo es el de Lagrange en el plano de una curva **paramétrica** (*parametric curve*): el punto $(g(t),f(t))$ recorre una curva cuando $t$ va de $a$ a $b$. La cuerda que une el punto inicial y el final tiene pendiente $\dfrac{f(b)-f(a)}{g(b)-g(a)}$, y la tangente en el instante $t$ tiene pendiente $\dfrac{f'(t)}{g'(t)}$, la razón de las velocidades vertical y horizontal. Cauchy dice que en algún instante la tangente es paralela a la cuerda, aunque la curva no sea la gráfica de una función.

*Diagrama: **Cauchy como dibujo.** El punto $(g(t),f(t))$ recorre un arco de $t=a$ a $t=b$. La cuerda une los dos extremos; en $t=c$ la tangente, de pendiente $f'(c)/g'(c)$, es paralela a ella. A la derecha, por qué no basta Lagrange: aplicado a $f$ y a $g$ por separado da dos instantes distintos, $c_1$ y $c_2$, y el cociente de las dos derivadas no tiene por qué ser el de la cuerda.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-6))

**Ejemplo 5.10** (un mismo instante). Con $f(t)=t^3$ y $g(t)=t^2$ en $[0,1]$: $f(1)-f(0)=1$ y $g(1)-g(0)=1$, así que [(5.4)](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#eq:c05-cauchy) pide $2c=3c^2$, es decir, $c=\tfrac23$. Por separado, Lagrange da $3c_1^2=1$, $c_1=1/\sqrt3\approx0{,}577$, para $f$, y $2c_2=1$, $c_2=\tfrac12$, para $g$. Los tres instantes son distintos.

> **Laboratorio interactivo: Mueve t por la curva (g(t), f(t)) y mira la tangente paralela a la cuerda: el valor medio de Cauchy hecho dibujo**
>
> Elige una pareja $(g,f)$ y mueve $t$ con el deslizador (o arrastra el punto naranja por la curva). La cuerda une $(g(a),f(a))$ con $(g(b),f(b))$; la recta rosa es la tangente en el instante $t$. Cuando las dos pendientes coinciden la tangente se pone verde: has encontrado un $c$. Con el deslizador $b$ cambias dónde termina el arco. La lectura compara las dos pendientes y lista todos los $c$.
>
> Arrastra el punto naranja por la curva o usa el deslizador de t. Cuando la tangente se vuelve verde, ese t es un c del teorema de Cauchy.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-lab-4

## La regla de L'Hôpital y su demostración

El [cap. 2](https://aaramirez.github.io/mate-calculo/02-limites.html) dejó límites que no se resuelven sustituyendo, como $\lim_{x\to0}\dfrac{1-\cos x}{x^2}$: arriba y abajo tienden a $0$ y el cociente es una **forma indeterminada** (*indeterminate form*) $\tfrac00$. La regla de L'Hôpital dice que, en esos casos, el límite del cociente es el límite del cociente de las **derivadas**.

La idea cabe en un dibujo. Si $f(a)=g(a)=0$, cerca de $a$ las dos curvas se parecen a sus tangentes: $f(x)\approx f'(a)(x-a)$ y $g(x)\approx g'(a)(x-a)$. El factor $(x-a)$ se cancela y queda $\dfrac{f'(a)}{g'(a)}$: el cociente de dos cantidades que se anulan es el cociente de la rapidez con que se anulan.

*Diagrama: **Por qué funciona.** A la izquierda, $f(x)=\operatorname{sen}x$ y $g(x)=e^{2x}-1$ cerca de $0$, las dos llegando a cero. En el centro, la ampliación: muy cerca de $0$ las dos curvas son casi rectas, de pendientes $f'(0)=1$ y $g'(0)=2$. A la derecha, en un $x=h$ pequeño las alturas son casi $1\cdot h$ y $2\cdot h$: su cociente es casi $\tfrac12$, el de las pendientes, porque la misma $h$ multiplica arriba y abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-7))

**Teorema 5.11** (regla de L'Hôpital). Sean $f$ y $g$ derivables en $(a,b)$, con $g'(x)\ne0$ en ese intervalo, y supón que existe $\displaystyle\lim_{x\to a^+}\frac{f'(x)}{g'(x)}=L$, con $L$ real, $+\infty$ o $-\infty$. Si se cumple una de las dos condiciones

- (a) $\lim_{x\to a^+}f(x)=\lim_{x\to a^+}g(x)=0$, o
- (b) $\lim_{x\to a^+}|g(x)|=\infty$,

entonces $\displaystyle\lim_{x\to a^+}\frac{f(x)}{g(x)}=L$. Lo mismo vale por la izquierda, en un punto por los dos lados, y cuando $x\to\pm\infty$.

La demostración de (a) es el teorema de Cauchy: entre $a$ y $x$ hay un $c$ que convierte el cociente de valores en un cociente de derivadas, y cuando $x$ se acerca a $a$, $c$ también.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-lhopital).** *Caso (a).* Se definen $f(a)=g(a)=0$; así $f$ y $g$ son continuas en $[a,x]$ para cada $x\in(a,b)$ y derivables en $(a,x)$. Como $g'\ne0$, el [Teorema 5.9](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-cauchy) da $c_x\in(a,x)$ con

$$
\frac{f(x)}{g(x)}=\frac{f(x)-f(a)}{g(x)-g(a)}=\frac{f'(c_x)}{g'(c_x)}.
$$

Si $x\to a^+$, entonces $c_x\to a^+$, porque $a<c_x<x$, y el último cociente tiende a $L$. Formalmente: para cada entorno $V$ de $L$ hay $\delta>0$ con $\frac{f'(t)}{g'(t)}\in V$ si $a<t<a+\delta$; entonces, para $a<x<a+\delta$, también $a<c_x<a+\delta$ y $\frac{f(x)}{g(x)}\in V$.

*Caso (b), con $L$ real.* Dado $\varepsilon>0$, se toma $\delta$ tal que $\left|\frac{f'(t)}{g'(t)}-L\right|<\varepsilon$ para $a<t<a+\delta$, y se fija $y=a+\delta$. Para $a<x<y$, Cauchy en $[x,y]$ da $c$ entre ellos con $\dfrac{f(x)-f(y)}{g(x)-g(y)}=\dfrac{f'(c)}{g'(c)}$, un número a menos de $\varepsilon$ de $L$. Para $x$ cerca de $a$ se tiene $g(x)\ne0$ y $g(x)\ne g(y)$, y se puede escribir

$$
\frac{f(x)}{g(x)}=\frac{f(x)-f(y)}{g(x)-g(y)}\left(1-\frac{g(y)}{g(x)}\right)+\frac{f(y)}{g(x)}.
$$

Cuando $x\to a^+$, $|g(x)|\to\infty$ con $y$ fijo, así que el paréntesis tiende a $1$ y el último sumando a $0$. Por eso, para $x$ suficientemente cerca de $a$, $\frac{f(x)}{g(x)}$ queda a menos de $2\varepsilon$ de $L$. Como $\varepsilon$ es arbitrario, el límite es $L$. Con $L=\pm\infty$ el argumento es el mismo con cotas $\frac{f'}{g'}>K$ en lugar de entornos.

*Hacia el infinito.* Con $x=1/u$, el límite $x\to+\infty$ pasa a $u\to0^+$, y $\dfrac{d}{du}f(1/u)=-\dfrac{f'(1/u)}{u^2}$: el factor $-1/u^2$ aparece arriba y abajo y se cancela.

∎

Fíjate en lo que pide el caso (b): solo que el denominador crezca sin cota. Es la forma $\tfrac{\infty}{\infty}$, aunque el numerador ni siquiera necesita tender a infinito.

**Ejemplo 5.12** (cuatro límites). **(1)** $\lim_{x\to0}\dfrac{1-\cos x}{x^2}$ es $\tfrac00$; las derivadas dan $\dfrac{\operatorname{sen}x}{2x}$, otra vez $\tfrac00$; una vez más, $\dfrac{\cos x}{2}\to\dfrac12$. Se puede aplicar la regla varias veces mientras la forma siga indeterminada.

**(2)** $\lim_{x\to+\infty}\dfrac{x^3}{e^x}$ es $\tfrac{\infty}{\infty}$. Tres aplicaciones dan $\dfrac{6}{e^x}\to0$. Lo mismo con cualquier potencia: la exponencial le gana a todo polinomio.

**(3)** $\lim_{x\to0^+}x\ln x$ es $0\cdot(-\infty)$. Se escribe como $\dfrac{\ln x}{1/x}$, de la forma $\tfrac{\infty}{\infty}$: las derivadas dan $\dfrac{1/x}{-1/x^2}=-x\to0$.

**(4)** $\lim_{x\to+\infty}\bigl(1+\tfrac1x\bigr)^x$ es $1^\infty$. Su logaritmo es $x\ln\bigl(1+\tfrac1x\bigr)=\dfrac{\ln(1+1/x)}{1/x}$, de la forma $\tfrac00$; con $u=1/x$ es $\dfrac{\ln(1+u)}{u}\to\dfrac{1}{1+u}\big|_{u=0}=1$. Entonces el límite es $e^1=e$, el número del [capítulo 8 de Funciones](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html).

Las formas $0\cdot\infty$, $\infty-\infty$, $1^\infty$, $0^0$ e $\infty^0$ no son cocientes, pero se convierten en uno: un producto se escribe como cociente dividiendo por el inverso de un factor, una resta se lleva a común denominador, y una potencia $u^v$ se escribe $e^{v\ln u}$ para estudiar el exponente.

*Diagrama: **Las siete formas indeterminadas y cómo llevarlas a un cociente.** Una tabla con cuatro columnas: la forma, el truco, un ejemplo y su límite. $\tfrac00$ y $\tfrac\infty\infty$ van directo a la regla; $0\cdot\infty$ pasa a cociente dividiendo por el inverso; $\infty-\infty$, a común denominador; $1^\infty$, $0^0$ e $\infty^0$, con $e^{v\ln u}$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-8))

> **Laboratorio interactivo: L'Hôpital en vivo: los cocientes f/g y f′/g′ se acercan al mismo valor**
>
> Elige un límite y acerca $x$ al punto con el deslizador de la distancia $h$, que baja de $1$ a $0{,}001$. La curva azul es $f/g$ y la rosa es $f'/g'$; la línea de puntos es el límite $L$. El punto vertical marca el $x$ actual. La lectura da los dos cocientes y su distancia a $L$ para que veas que llegan al mismo valor, aunque por caminos distintos.
>
> Baja h con el deslizador (de 1 a 0,001): el punto x = a + h se acerca al punto a y los dos cocientes se acercan a L.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-lab-2

## Cuándo L'Hôpital no sirve o engaña

La regla tiene hipótesis, y saltarse cualquiera de ellas da respuestas falsas con aspecto de correctas.

**Primera trampa: el límite no es indeterminado.** $\lim_{x\to0}\dfrac{\cos x}{x+1}=\dfrac11=1$ por sustitución directa. Si alguien deriva arriba y abajo, obtiene $\dfrac{-\operatorname{sen}x}{1}\to0$: falso. La regla solo vale para $\tfrac00$ y $\tfrac{\infty}{\infty}$.

**Segunda trampa: el límite de $f'/g'$ no existe.** La regla dice «si existe el límite de $f'/g'$, entonces…». Si no existe, no dice nada, y en particular no dice que el de $f/g$ no exista. El ejemplo clásico es

$$
\lim_{x\to+\infty}\frac{x+\operatorname{sen}x}{x}=\lim_{x\to+\infty}\left(1+\frac{\operatorname{sen}x}{x}\right)=1,
$$

porque $|\operatorname{sen}x/x|\le1/x\to0$. Pero $\dfrac{f'}{g'}=1+\cos x$ oscila entre $0$ y $2$ para siempre. Otro, en un punto: $\dfrac{x^2\operatorname{sen}(1/x)}{\operatorname{sen}x}\to0$ cuando $x\to0$, porque es $\dfrac{x}{\operatorname{sen}x}\cdot x\operatorname{sen}(1/x)$, y el segundo factor está acotado por $|x|$. En cambio, el cociente de derivadas es $\dfrac{2x\operatorname{sen}(1/x)-\cos(1/x)}{\cos x}$, que no tiene límite.

> **Laboratorio interactivo: L'Hôpital que no decide: aplica la regla a (x + sen x)/x y mira que f′/g′ oscila sin límite mientras f/g llega a 1**
>
> Elige uno de los dos ejemplos y mueve el deslizador para alejar $x$ hacia el infinito (o acercarlo a $0$ en el segundo). La curva azul es $f/g$, que se asienta en su límite; la rosa es $f'/g'$, que sigue oscilando con la misma amplitud. La lectura da los dos valores en el $x$ actual y el rango que $f'/g'$ recorrió en la última ventana.
>
> Mueve el deslizador: en el primer ejemplo x se aleja hacia el infinito; en el segundo, x se acerca a 0 por la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-lab-5

**Tercera trampa: la regla da vueltas.** Para $\lim_{x\to+\infty}\dfrac{\sqrt{x^2+1}}{x}$, las derivadas dan $\dfrac{x/\sqrt{x^2+1}}{1}=\dfrac{x}{\sqrt{x^2+1}}$, que es el inverso del original; otra aplicación devuelve el original. La regla no avanza. Dividiendo por $x$ sale en una línea: $\sqrt{1+1/x^2}\to1$.

**Cuarta trampa: usarla para demostrar lo que ella misma usa.** Calcular $\lim_{x\to0}\dfrac{\operatorname{sen}x}{x}=\lim\dfrac{\cos x}{1}=1$ es un círculo vicioso: para saber que la derivada de $\operatorname{sen}x$ es $\cos x$, el [cap. 4](https://aaramirez.github.io/mate-calculo/04-derivada.html) necesitó justamente ese límite, que el [cap. 2](https://aaramirez.github.io/mate-calculo/02-limites.html) obtuvo con una comparación de áreas. Como cuenta rápida sirve; como demostración, no.

*Diagrama: **Antes de derivar, cuatro preguntas.** Un diagrama de flujo que se lee de izquierda a derecha: ¿es $\tfrac00$ o $\tfrac\infty\infty$? Si no, ¿se lleva a cociente con la tabla de formas? Si no es ninguna forma indeterminada, se sustituye. Después, ¿$g'$ no se anula cerca del punto? ¿Existe el límite de $f'/g'$? Si sí, ese es el límite; si alguna falla, la regla no decide y hay que buscar otro camino: factorizar, acotar, Taylor. Abajo, la advertencia de los ciclos y la del círculo vicioso.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-9))

Hay una lección más general: la regla es una herramienta, no un método universal. A menudo factorizar, simplificar o acotar es más corto, y el polinomio de Taylor del [cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html) resuelve de una vez límites que pedirían tres derivadas. Los sistemas de cálculo simbólico tampoco usan L'Hôpital: `sympy.limit` aplica el algoritmo de Gruntz, que compara órdenes de crecimiento de las funciones.

### Práctica (en la terminal): Con SymPy: el límite de f/g existe y el de f′/g′ no

Vas a comparar los dos límites de la segunda trampa con `sympy.limit` y una tabla de valores. Usa la carpeta `calculo` de la práctica anterior, con su entorno activado.

1. Guarda este programa como `lhopital.py`.

```
"""El limite de f/g y el de f'/g' no siempre coinciden.

Uso: python lhopital.py
"""
import sympy as sp

x = sp.symbols("x", real=True)
f = x + sp.sin(x)
g = x

print("lim f/g    =", sp.limit(f / g, x, sp.oo))
print("lim f'/g'  =", sp.limit(sp.diff(f, x) / sp.diff(g, x), x, sp.oo))
for t in [10, 100, 1000, 10000]:
    print(f"x = {t:>5}:  f/g = {float((f / g).subs(x, t)):.5f}   f'/g' = {float((sp.diff(f, x)).subs(x, t)):.5f}")
```

2. Córrelo:

```
# Windows
python lhopital.py

# macOS y Linux
python3 lhopital.py
```

En esta máquina, la salida fue:

```
lim f/g    = 1
lim f'/g'  = AccumBounds(0, 2)
x =    10:  f/g = 0.94560   f'/g' = 0.16093
x =   100:  f/g = 0.99494   f'/g' = 1.86232
x =  1000:  f/g = 1.00083   f'/g' = 1.56238
x = 10000:  f/g = 0.99997   f'/g' = 0.04784
```

**Qué observar:** SymPy no devuelve un número para $f'/g'$ sino `AccumBounds(0, 2)`, un intervalo: su forma de decir que los valores se siguen acumulando entre $0$ y $2$ sin asentarse. En la tabla, $f/g$ se pega a $1$ mientras $f'/g'$ salta sin orden. Por eso la regla, que exige que exista el límite de $f'/g'$, no se puede usar aquí, aunque el límite de $f/g$ exista.

*Diagrama: **De dónde vienen y dónde viven.** Una línea de tiempo: en 1691 Rolle prueba su teorema para polinomios; en 1694 Johann Bernoulli le envía a L'Hôpital la regla del cociente; en 1696 L'Hôpital la publica en el primer libro de texto de cálculo; en 1823 Cauchy da la forma y la demostración modernas del valor medio. Abajo, dónde se usan hoy: el radar de tramo, las aplicaciones de rutas con GPS, los límites de SymPy y las cotas de error de los métodos numéricos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#05-diagrama-10))

La regla lleva el nombre del marqués de L'Hôpital, que la publicó en 1696 en *Analyse des infiniment petits*, el primer libro de texto de cálculo diferencial, pero la había descubierto Johann Bernoulli, su profesor, que se la envió en una carta de 1694: L'Hôpital le pagaba una pensión a cambio de sus descubrimientos. El teorema de Rolle es de 1691 y solo para polinomios, y la forma moderna del valor medio, con su demostración, es de Cauchy, de 1823.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Comprueba que $f(x)=x^2-4x+3$ cumple las hipótesis de Rolle en $[1,3]$ y halla el $c$ que el teorema promete.

**Pista.** Evalúa $f(1)$ y $f(3)$, y resuelve $f'(c)=0$.

**Solución.** Es un polinomio, así que es continua y derivable en todas partes, y $f(1)=0=f(3)$. $f'(c)=2c-4=0$ da $c=2\in(1,3)$.

**Ejercicio 5.2** ★☆☆. Halla los $c$ del teorema del valor medio para $f(x)=x^3$ en $[0,2]$ y para $f(x)=1/x$ en $[1,4]$.

**Pista.** La pendiente de la cuerda es $\frac{f(b)-f(a)}{b-a}$; iguálala a $f'(c)$ y quédate con las soluciones dentro de $(a,b)$.

**Solución.** Para $x^3$: la pendiente es $8/2=4$ y $3c^2=4$ da $c=2/\sqrt3\approx1{,}155$ (la raíz negativa queda fuera). Para $1/x$: la pendiente es $\frac{1/4-1}{3}=-\frac14$ y $-1/c^2=-1/4$ da $c=2$.

**Ejercicio 5.3** ★☆☆. Calcula con la regla de L'Hôpital $\lim_{x\to0}\dfrac{e^x-1-x}{x^2}$ y $\lim_{x\to1}\dfrac{\ln x}{x-1}$.

**Pista.** Comprueba antes de cada aplicación que la forma sigue siendo $\tfrac00$.

**Solución.** El primero es $\tfrac00$; las derivadas dan $\frac{e^x-1}{2x}$, otra vez $\tfrac00$, y luego $\frac{e^x}{2}\to\frac12$. El segundo: $\frac{1/x}{1}\to1$.

**Ejercicio 5.4** ★★☆. Un carro recorre un tramo de 30 km entre dos cámaras en 14 minutos. El límite es de 110 km/h. Demuestra que en algún instante iba a más de 110 km/h, y di qué hipótesis sobre su posición usaste.

**Pista.** Calcula la velocidad media en km/h y aplica el [Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm) a la posición.

**Solución.** La media es $30/(14/60)\approx128{,}6$ km/h. Si la posición $s(t)$ es continua y derivable (el carro no se teletransporta y tiene velocidad en cada instante), hay un instante $c$ con $s'(c)\approx128{,}6>110$.

**Ejercicio 5.5** ★★☆. Demuestra que $|\arctan x-\arctan y|\le|x-y|$ para todo $x,y$, y que $e^x\ge1+x$ para todo $x$.

**Pista.** Para la primera, acota la derivada de $\arctan$. Para la segunda, aplica el valor medio a $e^t$ entre $0$ y $x$, separando $x>0$ y $x<0$.

**Solución.** $\frac{d}{dx}\arctan x=\frac1{1+x^2}\le1$, y la desigualdad [(5.3)](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#eq:c05-acotada) da la primera. Para la segunda: $e^x-1=e^c\,x$ con $c$ entre $0$ y $x$. Si $x>0$, $e^c>1$ y $e^x-1>x$. Si $x<0$, $e^c<1$ y, como $x<0$, $e^cx>x$, otra vez $e^x-1>x$. En $x=0$ hay igualdad.

**Ejercicio 5.6** ★★☆. Calcula $\lim_{x\to0^+}x^x$ y $\lim_{x\to0}\left(\dfrac1x-\dfrac1{\operatorname{sen}x}\right)$.

**Pista.** Para el primero escribe $x^x=e^{x\ln x}$. Para el segundo, lleva a común denominador.

**Solución.** $x\ln x\to0$ (ejemplo de la sección), así que $x^x\to e^0=1$. El segundo es $\frac{\operatorname{sen}x-x}{x\operatorname{sen}x}$, de la forma $\tfrac00$; las derivadas dan $\frac{\cos x-1}{\operatorname{sen}x+x\cos x}$, otra vez $\tfrac00$, y una vez más $\frac{-\operatorname{sen}x}{2\cos x-x\operatorname{sen}x}\to\frac02=0$.

**Ejercicio 5.7** ★★☆. Demuestra que $x^3+3x+1=0$ tiene exactamente una raíz real.

**Pista.** Bolzano para que exista; Rolle (o el signo de la derivada) para que sea única.

**Solución.** $p(x)=x^3+3x+1$ vale $-3$ en $-1$ y $1$ en $0$, así que tiene una raíz en $(-1,0)$. Como $p'(x)=3x^2+3>0$, $p$ es estrictamente creciente ([Corolario 5.7](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-creciente)) y no puede anularse dos veces.

**Ejercicio 5.8** ★★★. Sea $f$ dos veces derivable en $\mathbb{R}$ con tres ceros distintos. Demuestra que $f''$ tiene al menos un cero.

**Pista.** Aplica Rolle entre ceros consecutivos de $f$, y después a $f'$.

**Solución.** Sean $r<s<t$ los ceros. Rolle en $[r,s]$ y en $[s,t]$ da $c_1\in(r,s)$ y $c_2\in(s,t)$ con $f'(c_1)=f'(c_2)=0$, y $c_1<c_2$. Rolle aplicado a $f'$ en $[c_1,c_2]$ da $d$ con $f''(d)=0$.

**Ejercicio 5.9** ★★★. Sea $f$ derivable en $\mathbb{R}$ con $f'(x)=f(x)$ para todo $x$ y $f(0)=1$. Demuestra que $f(x)=e^x$.

**Pista.** Estudia $g(x)=f(x)\,e^{-x}$.

**Solución.** $g'(x)=f'(x)e^{-x}-f(x)e^{-x}=0$, así que $g$ es constante en $\mathbb{R}$ ([Corolario 5.5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-constante)): $g(x)=g(0)=1$, es decir, $f(x)=e^x$. Es la primera ecuación diferencial del curso; el tema completo está en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

## Con la IA

### Prompt para la IA: Revisa mi uso de L'Hôpital

```
Voy a resolver cinco límites con la regla de L'Hôpital y te mostraré cada paso. No me des la respuesta: dime en qué paso la forma ya no era indeterminada, en cuál el límite de f′/g′ no existía o en cuál habría sido más corto factorizar. Empieza proponiéndome uno donde la regla dé vueltas.
```

### Prompt para la IA: Desigualdades con el valor medio

```
Dame tres desigualdades que se demuestren con el teorema del valor medio, del estilo de |sen x − sen y| ≤ |x − y|. Para cada una, espera mi demostración, dime qué función y qué intervalo convenía elegir y señala si me faltó verificar alguna hipótesis.
```

## La idea clave

Lo que vale en promedio sobre un intervalo se cumple exactamente en algún punto de él. Rolle lo dice para una curva que vuelve a su altura: tiene una tangente horizontal. Lagrange lo inclina: alguna tangente es paralela a la cuerda, y por eso, si la media del viaje fue de 80 km/h, el velocímetro marcó 80 en algún instante. De ahí salen las consecuencias que usa todo el cálculo: derivada nula en un intervalo es función constante, derivada positiva es función creciente y derivada acotada es variación acotada. Cauchy lo hace para dos funciones a la vez, y con él se demuestra la regla de L'Hôpital, que vale solo para formas indeterminadas y solo cuando el límite de las derivadas existe.

## Pruébate

### Pruébate

- **¿Qué tres hipótesis pide el teorema de Rolle?**
  Respuesta: Continuidad en $[a,b]$, derivabilidad en $(a,b)$ y $f(a)=f(b)$.
- **¿Por qué la velocidad de Sofía tuvo que valer 80 km/h en algún instante?**
  Respuesta: Porque su velocidad media fue $320/4=80$ y el teorema del valor medio da un $c$ con $s'(c)=80$; de hecho hay dos, $t\approx0{,}845$ y $t\approx3{,}155$ h.
- **¿Una función con derivada nula en todo su dominio es constante?**
  Respuesta: Solo si el dominio es un intervalo; en un dominio con huecos puede tomar un valor en cada pedazo.
- **¿Qué tiene Cauchy que no tiene aplicar Lagrange a $f$ y a $g$ por separado?**
  Respuesta: Da un mismo $c$ para las dos funciones.
- **¿Se puede usar L'Hôpital en $\lim_{x\to0}\frac{\cos x}{x+1}$?**
  Respuesta: No: no es indeterminado, y sustituyendo da $1$.
- **Si $\lim f'/g'$ no existe, ¿puede existir $\lim f/g$?**
  Respuesta: Sí, como en $\frac{x+\operatorname{sen}x}{x}$ cuando $x\to\infty$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Darboux sobre los valores que puede tomar una derivada, aunque no sea continua?
   Pista: busca «Darboux theorem derivative intermediate value property».
2. ¿Qué es el teorema de Stolz-Cesàro y por qué se le llama «L'Hôpital para sucesiones»?
   Pista: busca «Stolz–Cesàro theorem».
3. ¿Cómo funciona el algoritmo de Gruntz que usa SymPy para calcular límites?
   Pista: busca «Gruntz algorithm limits thesis».
4. ¿Qué es una función de Lipschitz y por qué la desigualdad del valor medio la produce?
   Pista: busca «Lipschitz continuity mean value theorem».
5. ¿Cómo se generaliza el teorema del valor medio a funciones de varias variables, y por qué falla para curvas en el plano con valores vectoriales?
   Pista: busca «mean value theorem vector-valued functions counterexample».

## Para saber más

### Para saber más

- [The Mean Value Theorem](https://tutorial.math.lamar.edu/Classes/CalcI/MeanValueTheorem.aspx) · Rolle y Lagrange con ejemplos resueltos, en inglés
- [L'Hospital's Rule and Indeterminate Forms](https://tutorial.math.lamar.edu/Classes/CalcI/LHospitalsRule.aspx) · la regla y las siete formas indeterminadas, en inglés
- [Mean value theorem](https://en.wikipedia.org/wiki/Mean_value_theorem) · historia, la versión de Cauchy y generalizaciones, en inglés
- [L'Hôpital's rule](https://en.wikipedia.org/wiki/L%27H%C3%B4pital%27s_rule) · la demostración general y la historia de Bernoulli y L'Hôpital, en inglés
- [Michel Rolle en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Rolle/) · su vida y su teorema de 1691, en inglés
- [SymPy: solveset](https://docs.sympy.org/latest/modules/solvers/solveset.html) · la función de la práctica para resolver ecuaciones en un intervalo, en inglés
