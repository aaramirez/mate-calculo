---
titulo: "Áreas, volúmenes, longitudes y centros de masa"
curso: "Cálculo en una variable"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Áreas, volúmenes, longitudes y centros de masa

*El odómetro del carro de Sofía suma velocidad por tiempo, tramo a tramo, y la integral es el límite de esa suma. La misma receta sirve para mucho más que distancias: para el área entre dos curvas, el volumen de una pirámide o de un jarrón, el largo de un cable colgado, la superficie de una esfera, el punto donde se equilibra una lámina y la energía que cuesta vaciar un tanque. Cortar la cantidad en pedazos, aproximar cada uno con algo que se sabe calcular y sumar: este capítulo convierte esa receta en fórmulas y demuestra por qué funcionan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Área entre curvas

En el [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html) el odómetro de Sofía sumaba velocidad por tiempo, y en el [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) esa suma se volvió una resta de primitivas. Ahora la pregunta cambia: ¿qué otras cantidades se pueden calcular con la misma idea? La respuesta es casi cualquiera que se pueda partir en pedazos pequeños, cada uno fácil de medir.

> **Imagínalo así.** Para saber cuánto pesa un salchichón no hace falta una balanza que lo acepte entero: se corta en rodajas finas, cada rodaja se pesa (o se estima como un cilindro chato) y los pesos se suman. Si las rodajas son muy finas, el error de tratar cada una como un cilindro perfecto se vuelve despreciable. Esa es la receta de todo el capítulo: cortar, aproximar cada pedazo y sumar.

*Diagrama: **La receta, aplicada seis veces.** Arriba, los tres pasos: cortar en pedazos de ancho $\Delta x$, aproximar cada pedazo con una fórmula y sumar refinando, hasta que la suma de Riemann se vuelve integral. Abajo, una fila por problema del capítulo: qué pedazo se usa, cuánto vale aproximadamente y la integral que resulta. Léela por filas al terminar cada sección.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-1))

El primer problema es el más directo. Si dos curvas $y=f(x)$ e $y=g(x)$ encierran una región, cada franja vertical de ancho $\Delta x$ es casi un rectángulo de alto $f(x)-g(x)$: arriba menos abajo.

**Definición 11.1** (área entre dos curvas). Sean $f$ y $g$ continuas en $[a,b]$ con $g(x)\le f(x)$ para todo $x$. El **área entre las curvas** (*area between curves*) es

$$
A=\int_a^b\bigl(f(x)-g(x)\bigr)\,dx.\tag{11.1}
$$

Si las curvas se cruzan, el área es $\int_a^b\lvert f(x)-g(x)\rvert\,dx$, que se calcula partiendo $[a,b]$ en los puntos de corte.

La definición es coherente con la del [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html): si $g=0$ y $f\ge0$, da el área bajo $f$. Y si las dos curvas suben la misma altura $c$, la diferencia $f-g$ no cambia, así que el área tampoco: se puede trasladar la figura sin miedo a que el eje $x$ estorbe.

**Ejemplo 11.2** (la recta y la parábola). Las curvas $y=x$ e $y=x^2$ se cortan donde $x=x^2$, es decir en $x=0$ y $x=1$. Entre esos puntos la recta queda arriba (en $x=\tfrac12$, $\tfrac12>\tfrac14$). Por la [(11.1)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-area),

$$
A=\int_0^1\bigl(x-x^2\bigr)\,dx=\frac12-\frac13=\frac16.
$$

*Diagrama: **Arriba menos abajo.** La región entre $y=x$ y $y=x^2$, con una franja de alto $f(x)-g(x)$ y ancho $\Delta x$ resaltada. A la derecha, los tres pasos: los cortes, el pedazo y la suma, que da $1/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-2))

> **Laboratorio interactivo: Mueve dos curvas y mira sus puntos de corte y las franjas verticales de altura f − g que suman el área entre ellas**
>
> Con los tres primeros deslizadores mueves la parábola $f(x)=c-x^2$ y la recta $g(x)=mx+k$. Los puntos naranjas son los cortes, que salen de resolver $c-x^2=mx+k$, y la región entre ellas se sombrea. El cuarto deslizador parte la región en $n$ franjas verdes, cada una con la altura $f-g$ de su punto medio. La lectura compara la suma de las franjas con el área exacta y avisa cuando las curvas no encierran nada.
>
> Mueve la parábola y la recta. Si no se cortan, no encierran ninguna región. Sube n: las franjas llenan el área y su suma se acerca a la integral.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-lab-3

El área con signo también tiene su lectura. Imagina que un autobús sale de Valle Alto junto con Sofía y mantiene $80$ km/h todo el viaje. Sofía arranca desde el reposo con $v(t)=120t-30t^2$, así que al principio se queda atrás; después la pasa y al final el autobús la alcanza. La distancia entre los dos en el instante $t$ es $d(t)=s(t)-80t$, y por el teorema fundamental del [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html),

$$
d(t)=\int_0^t\bigl(v(u)-80\bigr)\,du.
$$

**Ejemplo 11.3** (Sofía y el autobús). Las velocidades se igualan donde $120t-30t^2=80$, es decir en $a=2-\tfrac{2}{\sqrt3}\approx0{,}845$ y $b=2+\tfrac{2}{\sqrt3}\approx3{,}155$: los dos instantes del valor medio del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html). La diferencia factoriza: $d(t)=60t^2-10t^3-80t=-10t(t-2)(t-4)$. Hasta $t=a$ el autobús es más rápido y saca la mayor ventaja, $\lvert d(a)\rvert=\tfrac{160\sqrt3}{9}\approx30{,}8$ km. Entre $a$ y $b$ Sofía recupera el área de la franja verde, $61{,}6$ km: lo alcanza en $t=2$ y llega a ir $30{,}8$ km adelante. Desde $b$ el autobús recupera esos $30{,}8$ km y los dos llegan juntos a Puerto Azul. El área total entre las dos curvas de velocidad es $\tfrac{640\sqrt3}{9}\approx123{,}2$ km, pero el área con signo es $0$.

*Diagrama: **El área entre las velocidades es la distancia entre los dos.** A la izquierda, la velocidad de Sofía y la del autobús; las zonas naranjas son las horas en que el autobús va más rápido y la verde, las de Sofía. A la derecha, $d(t)=s(t)-80t$: cada zona de la izquierda es una bajada o una subida de la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-3))

A veces conviene cortar en la otra dirección. La región entre la parábola $x=y^2$ y la recta $y=x-2$ (que se cortan en $(1,-1)$ y $(4,2)$) tiene, vista con franjas verticales, un piso que cambia de fórmula en $x=1$. Con franjas horizontales, cada una va de $x=y^2$ a $x=y+2$ y basta una integral:

$$
A=\int_{-1}^{2}\bigl(y+2-y^2\bigr)\,dy=\frac{9}{2}.
$$

*Diagrama: **Franjas verticales u horizontales.** La misma región dibujada dos veces. A la izquierda, con franjas verticales, la frontera de abajo cambia en $x=1$ y hacen falta dos integrales. A la derecha, con franjas horizontales, cada franja va de la parábola a la recta y alcanza con una.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-4))

Integrar en $y$ es lo mismo que mirar la figura con el eje $y$ como si fuera el horizontal: se describe la región como $\{(x,y):\ h_1(y)\le x\le h_2(y),\ c\le y\le d\}$, con las curvas despejadas en $x$ (las inversas del [capítulo 4 de Funciones](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html)), y se integra «derecha menos izquierda».

## Volumen por secciones transversales: la pirámide

Con los volúmenes la receta es la misma, pero el pedazo es una **rebanada** (*slice*). Si se corta un sólido con planos perpendiculares a un eje y cada corte tiene área $A(x)$, una rebanada de grosor $\Delta x$ es casi un prisma de volumen $A(x)\,\Delta x$. Sumar y refinar da una integral.

**Definición 11.4** (volumen por secciones transversales). Sea un sólido comprendido entre los planos $x=a$ y $x=b$, cuya **sección transversal** (*cross section*) por el plano perpendicular al eje en $x$ tiene área $A(x)$, con $A$ continua. Su volumen es

$$
V=\int_a^b A(x)\,dx.\tag{11.2}
$$

La definición no pide que el sólido tenga una forma especial, solo que se conozca el área de sus cortes. De ahí sale un principio que Bonaventura Cavalieri publicó en 1635, antes de que existiera el cálculo.

**Corolario 11.5** (principio de Cavalieri). Si dos sólidos tienen, a cada altura, secciones de la misma área, tienen el mismo volumen.

**Demostración · [Corolario 11.5](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-cavalieri).** Si $A_1(x)=A_2(x)$ para todo $x\in[a,b]$, las dos integrales de la [(11.2)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-secciones) son la misma.

∎

Una pila de monedas recta y la misma pila empujada para que quede torcida tienen el mismo volumen: cada moneda sigue siendo la misma. La pirámide es el caso clásico.

**Teorema 11.6** (volumen de la pirámide). Una pirámide de base cuadrada de lado $L$ y altura $H$ tiene volumen $V=\tfrac13L^2H$. Más en general, una pirámide o un cono con base de área $B$ y altura $H$ tiene volumen $\tfrac13BH$.

La idea: cortar a la altura $y$ da un cuadrado más chico, cuyo lado se encoge en proporción a lo que falta para llegar a la punta.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-piramide).** Se pone la base en $y=0$ y la punta en $y=H$, y se corta con planos horizontales. El corte a altura $y$ es un cuadrado de lado $s(y)$. En la vista de frente, el triángulo de altura $H-y$ sobre el corte es semejante al de altura $H$ sobre la base, así que $s(y)/L=(H-y)/H$ y

$$
A(y)=s(y)^2=L^2\Bigl(1-\frac yH\Bigr)^2.
$$

Con la [(11.2)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-secciones) y la sustitución $u=1-y/H$, $du=-dy/H$:

$$
V=\int_0^H L^2\Bigl(1-\frac yH\Bigr)^2dy=L^2H\int_0^1u^2\,du=\frac{L^2H}{3}.
$$

Para una base cualquiera de área $B$, el corte a altura $y$ es la base reducida en la razón $1-y/H$, y las áreas se reducen en el cuadrado de la razón: $A(y)=B(1-y/H)^2$, y la misma cuenta da $\tfrac13BH$.

∎

*Diagrama: **La pirámide por rebanadas.** A la izquierda, la pirámide con el corte a altura $y$, un cuadrado de lado $s(y)$. A la derecha, la vista de frente: los triángulos semejantes dan $s(y)/L=(H-y)/H$. Abajo, la integral que da $L^2H/3$, un tercio del prisma con la misma base y altura.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-5))

Con $L=230$ m y $H=146$ m, medidas aproximadas de la Gran Pirámide de Guiza, sale $V\approx2{,}57$ millones de m³. Y un detalle que el laboratorio deja ver: como el área de los cortes baja rápido, la mitad inferior de la pirámide guarda $1-\bigl(\tfrac12\bigr)^3=\tfrac78$ del volumen.

> **Laboratorio interactivo: La pirámide por rebanadas: desliza el corte horizontal y mira el área del cuadrado y el volumen que se acumula**
>
> Elige la pirámide de ejemplo o la de Guiza. El primer deslizador sube el corte desde la base hasta la punta: a la izquierda el cuadrado azul se achica, y a la derecha la curva $A(y)$ muestra su área con el volumen acumulado $V(y)$ sombreado debajo. El segundo deslizador cambia el número $n$ de rebanadas, dibujadas como una escalera de prismas. La lectura da $s(y)$, $A(y)$, $V(y)$ y cuánto se pasa la escalera del volumen exacto.
>
> Desliza el corte desde la base hasta la punta: el cuadrado se achica y el volumen bajo él se acumula cada vez más despacio. Sube n para que la escalera de prismas se pegue a la pirámide.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-lab-4

## Sólidos de revolución: discos, arandelas y cascarones

Un torno de alfarero hace girar el barro; un jarrón, una copa o una lata son **sólidos de revolución** (*solids of revolution*): se obtienen al girar una región plana alrededor de un eje. Sus secciones perpendiculares al eje son círculos, así que su área se conoce, y la [(11.2)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-secciones) se vuelve una fórmula concreta.

**Proposición 11.7** (discos y arandelas). Sean $0\le g\le f$ continuas en $[a,b]$. Al girar alrededor del eje $x$ la región bajo $f$, se obtiene un sólido de volumen

$$
V=\pi\int_a^b f(x)^2\,dx \quad\text{(discos)},\tag{11.3}
$$

y al girar la región entre $g$ y $f$, uno de volumen $V=\pi\int_a^b\bigl(f(x)^2-g(x)^2\bigr)\,dx$ (arandelas).

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-discos).** El corte en $x$ es un círculo de radio $f(x)$, de área $A(x)=\pi f(x)^2$, o un círculo de radio $f(x)$ con un agujero de radio $g(x)$, de área $\pi f(x)^2-\pi g(x)^2$. Se aplica la [(11.2)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-secciones).

∎

Una franja vertical de la región, al girar alrededor del eje $x$, barre un **disco** (*disk*), una moneda delgada de radio $f(x)$; si la franja no toca el eje, barre una **arandela** (*washer*). Por eso se llaman así.

**Ejemplo 11.8** (el volumen de la esfera). La esfera de radio $r$ se obtiene al girar el semicírculo $y=\sqrt{r^2-x^2}$, $-r\le x\le r$, alrededor del eje $x$. Por la [(11.3)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-discos),

$$
V=\pi\int_{-r}^{r}\bigl(r^2-x^2\bigr)\,dx=\pi\Bigl(2r^3-\frac{2r^3}{3}\Bigr)=\frac43\pi r^3.
$$

Y la región entre $y=x$ e $y=x^2$, girada alrededor del eje $x$, da arandelas: $V=\pi\int_0^1\bigl(x^2-x^4\bigr)\,dx=\tfrac{2\pi}{15}$.

¿Y si la misma región gira alrededor del eje $y$? Las franjas verticales ya no barren discos sino tubos de pared delgada: **cascarones cilíndricos** (*cylindrical shells*). Un cascarón de radio interior $x$, grosor $\Delta x$ y alto $h$ tiene volumen

$$
\pi(x+\Delta x)^2h-\pi x^2h=2\pi x\,h\,\Delta x+\pi h\,(\Delta x)^2,
$$

y el último término es despreciable frente al primero cuando $\Delta x$ es chico. Desenrollado, el cascarón es casi una lámina de largo $2\pi x$, alto $h$ y grosor $\Delta x$.

*Diagrama: **Disco, arandela y cascarón.** Las tres piezas, con sus medidas y su volumen. En el disco y la arandela la franja es perpendicular al eje de giro; en el cascarón, paralela.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-6))

**Proposición 11.9** (cascarones). Sea $f\ge0$ continua en $[a,b]$, con $0\le a<b$. El sólido que se obtiene al girar la región bajo $f$ alrededor del eje $y$ tiene volumen

$$
V=2\pi\int_a^b x\,f(x)\,dx.\tag{11.4}
$$

La [(11.4)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-cascarones) se lee como «circunferencia por alto por grosor», sumado. Que dé lo mismo que cortar en rebanadas horizontales no es evidente, y conviene demostrarlo, al menos en el caso más común.

**Teorema 11.10** (discos y cascarones dan lo mismo). Sea $f$ derivable con $f'$ continua y estrictamente creciente en $[0,b]$, con $f(0)=0$. Al girar alrededor del eje $y$ la región bajo $f$, el volumen calculado con arandelas horizontales es igual al de la [(11.4)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-cascarones).

La idea: las arandelas piden la inversa de $f$; un cambio de variable la elimina y una integración por partes deja la fórmula de los cascarones.

**Demostración · [Teorema 11.10](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-mismo-volumen).** Sea $c=f(b)$. El corte a altura $y\in[0,c]$ es una arandela de radio exterior $b$ e interior $f^{-1}(y)$, así que

$$
V=\pi\int_0^c\Bigl(b^2-\bigl(f^{-1}(y)\bigr)^2\Bigr)dy=\pi b^2c-\pi\int_0^c\bigl(f^{-1}(y)\bigr)^2dy.
$$

En la última integral se sustituye $y=f(x)$, $dy=f'(x)\,dx$ ([capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)), con $x$ de $0$ a $b$, y luego se integra por partes con $u=x^2$, $dv=f'(x)\,dx$:

$$
\int_0^c\bigl(f^{-1}(y)\bigr)^2dy=\int_0^b x^2f'(x)\,dx=\Bigl[x^2f(x)\Bigr]_0^b-\int_0^b2x\,f(x)\,dx=b^2c-2\int_0^b x\,f(x)\,dx.
$$

Al reemplazar, $\pi b^2c$ se cancela y queda $V=2\pi\int_0^b x\,f(x)\,dx$.

∎

Por ejemplo, la región bajo $y=\sqrt x$ en $[0,4]$, girada alrededor del eje $y$, da con cascarones $2\pi\int_0^4x^{3/2}\,dx=\tfrac{128\pi}{5}$, y con arandelas $\pi\int_0^2\bigl(16-y^4\bigr)\,dy=\tfrac{128\pi}{5}$. Alrededor del eje $x$, en cambio, da discos y $8\pi$: otro sólido.

*Diagrama: **¿Discos, arandelas o cascarones?** Un árbol de decisión: se dibuja la región, el eje y una franja; si la franja es perpendicular al eje, discos (si toca el eje) o arandelas (si no); si es paralela, cascarones. Abajo, el consejo para elegir la dirección de la franja.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-7))

> **Laboratorio interactivo: Gira una región alrededor de un eje y mira el sólido con sus discos o cascarones**
>
> Elige una región y el eje de giro. A la izquierda está la región partida en $n$ franjas verticales, y la línea naranja es el eje. A la derecha, el sólido armado con las piezas que esas franjas barren: discos apilados si el eje es el $x$, cascarones encajados si es el $y$. La lectura compara la suma de las $n$ piezas con la integral, en número y en múltiplos de $\pi$.
>
> Cambia el eje y mira qué pieza da cada franja vertical: si el eje es perpendicular a la franja, la franja gira y hace un disco; si es paralelo, hace un cascarón. Sube n y compara la suma de las piezas con la integral.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-lab-1

### Práctica (en la terminal): Discos, cascarones y arandelas con SymPy, y el sólido en GeoGebra 3D

Vas a calcular con SymPy el volumen del sólido de la región bajo $y=\sqrt x$, $0\le x\le4$, por los tres métodos, y a ver los dos sólidos en GeoGebra. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `volumen.py` dentro de `calculo`.

```
"""Volumen de un sólido de revolución por discos, cascarones y arandelas.

Uso: python volumen.py
"""
import sympy as sp

x, y = sp.symbols("x y", nonnegative=True)
f = sp.sqrt(x)  # la región: bajo y = √x, con 0 ≤ x ≤ 4

# Alrededor del eje x, con franjas verticales: discos
discos_x = sp.pi * sp.integrate(f**2, (x, 0, 4))
# Alrededor del eje y, con franjas verticales: cascarones
cascarones_y = 2 * sp.pi * sp.integrate(x * f, (x, 0, 4))
# El mismo sólido con franjas horizontales: arandelas de radio 4 por fuera y x = y² por dentro
arandelas_y = sp.pi * sp.integrate(4**2 - (y**2) ** 2, (y, 0, 2))

print("eje x, discos:    ", discos_x, "=", round(float(discos_x), 4))
print("eje y, cascarones:", cascarones_y, "=", round(float(cascarones_y), 4))
print("eje y, arandelas: ", arandelas_y, "=", round(float(arandelas_y), 4))
print("cascarones y arandelas coinciden:", sp.simplify(cascarones_y - arandelas_y) == 0)
```

2. Córrelo:

```
# Windows
python volumen.py

# macOS y Linux
python3 volumen.py
```

En esta máquina, la salida fue:

```
eje x, discos:     8*pi = 25.1327
eje y, cascarones: 128*pi/5 = 80.4248
eje y, arandelas:  128*pi/5 = 80.4248
cascarones y arandelas coinciden: True
```

3. Abre la calculadora 3D de GeoGebra (https://www.geogebra.org/3d, gratuita y sin registro) y escribe, una por línea, `c = Curve(t, sqrt(t), 0, t, 0, 4)`, `Surface(c, 2pi, xAxis)` y `Surface(c, 2pi, yAxis)`. La primera línea dibuja el arco de $y=\sqrt x$ en el plano $xy$, y `Surface` lo gira una vuelta completa alrededor de la recta indicada. Oculta una de las dos superficies con el círculo de su fila y gira la vista con el ratón.

**Qué observar:** cascarones y arandelas dan el mismo $\tfrac{128\pi}{5}$ aunque las integrales no se parecen, como dice el [Teorema 11.10](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-mismo-volumen). GeoGebra dibuja solo la superficie que barre la curva: alrededor del eje $x$, un **paraboloide** (*paraboloid*) acostado, la cáscara del sólido de $8\pi$; alrededor del eje $y$, una copa, el hueco que se le quita a un cilindro de radio 4 y alto 2 para obtener el sólido de $\tfrac{128\pi}{5}$. Son sólidos distintos, y por eso los volúmenes no coinciden.

## Longitud de arco de y = f(x)

¿Cuánto mide un cable que cuelga entre dos postes, o una curva de la autopista? Para un segmento basta Pitágoras. Para una curva, la receta pide inscribirle una **poligonal** (*polygonal path*): unir con segmentos puntos de la curva. Cada segmento, por ser una cuerda, es más corto que el arco que corta, así que la poligonal se queda corta, pero cada vez menos al refinar.

Sea $P=\{x_0<\dots<x_n\}$ una partición de $[a,b]$ y $P_i=(x_i,f(x_i))$. La longitud de la poligonal es

$$
\ell(P)=\sum_{i=1}^n\sqrt{(\Delta x_i)^2+(\Delta y_i)^2},\qquad \Delta y_i=f(x_i)-f(x_{i-1}).
$$

Al agregar un punto a la partición, un segmento se reemplaza por dos que pasan por un punto intermedio, y por la desigualdad triangular del [capítulo 1](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html) eso no acorta: **refinar nunca disminuye $\ell(P)$**.

**Definición 11.11** (longitud de arco). La **longitud de arco** (*arc length*) de la gráfica de $f$ sobre $[a,b]$ es $L=\sup_P\ell(P)$, el supremo sobre todas las particiones. Si es finito, la curva es **rectificable** (*rectifiable*).

**Teorema 11.12** (fórmula de la longitud de arco). Si $f$ tiene derivada continua en $[a,b]$, su gráfica es rectificable y

$$
L=\int_a^b\sqrt{1+f'(x)^2}\,dx.\tag{11.5}
$$

La idea: el teorema del valor medio convierte cada segmento en un rectángulo de una suma de Riemann.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-arco).** Sea $h(x)=\sqrt{1+f'(x)^2}$, continua y por lo tanto integrable. En cada $[x_{i-1},x_i]$ el teorema del valor medio del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) da un $c_i$ con $\Delta y_i=f'(c_i)\,\Delta x_i$, así que

$$
\ell(P)=\sum_{i=1}^n\sqrt{1+f'(c_i)^2}\,\Delta x_i=\sum_{i=1}^n h(c_i)\,\Delta x_i,
$$

una suma de Riemann de $h$. Por eso $L(h,P)\le\ell(P)\le U(h,P)$, con las sumas inferior y superior del [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html).

*$L\ge\int h$.* Como $\ell(P)\ge L(h,P)$ para toda $P$ y el supremo de las sumas inferiores es $\int_a^bh$, se tiene $\sup_P\ell(P)\ge\int_a^bh$.

*$L\le\int h$.* Sea $P$ una partición y $Q$ cualquier refinamiento de $P$. Refinar no acorta la poligonal, así que $\ell(P)\le\ell(Q)\le U(h,Q)$. Las sumas superiores de los refinamientos de $P$ tienen ínfimo $\int_a^bh$ (dada cualquier partición, su refinamiento común con $P$ tiene una suma superior menor o igual), de modo que $\ell(P)\le\int_a^bh$ para toda $P$.

∎

*Diagrama: **La poligonal y el valor medio.** A la izquierda, una curva con una poligonal inscrita de cinco segmentos. A la derecha, un segmento ampliado: los catetos $\Delta x_i$ y $\Delta y_i$, y la tangente verde en $c_i$, paralela a la cuerda, que convierte la hipotenusa en $\sqrt{1+f'(c_i)^2}\,\Delta x_i$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-8))

**Ejemplo 11.13** (dos curvas con longitud exacta). Para $y=x^{3/2}$ en $[0,4]$, $f'(x)=\tfrac32\sqrt x$ y $1+f'^2=1+\tfrac94x$. Con $u=1+\tfrac94x$:

$$
L=\int_0^4\sqrt{1+\tfrac94x}\,dx=\frac{8}{27}\Bigl[u^{3/2}\Bigr]_1^{10}=\frac{8}{27}\bigl(10\sqrt{10}-1\bigr)\approx9{,}073.
$$

La **catenaria** (*catenary*) $y=\cosh x$, la forma de un cable colgado, cumple $1+\operatorname{senh}^2x=\cosh^2x$, así que en $[-1,1]$ mide $\int_{-1}^1\cosh x\,dx=2\operatorname{senh}1\approx2{,}350$.

Son excepciones. La raíz $\sqrt{1+f'^2}$ casi nunca tiene primitiva elemental: la longitud de $y=\operatorname{sen}x$ en $[0,\pi]$, o el perímetro de una elipse, se calculan numéricamente. Y en el semicírculo $y=\sqrt{1-x^2}$ la derivada no está acotada en $\pm1$, así que la [(11.5)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-arco) da una integral impropia: su valor, $\pi$, es tema del [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

> **Laboratorio interactivo: Sube el número de segmentos de la poligonal inscrita en la curva y mira su longitud acercarse a la integral de longitud de arco**
>
> Elige una curva y sube el número $n$ de segmentos de la poligonal naranja, con vértices equiespaciados en $x$. A la derecha, cada punto gris es la longitud $\ell_n$ de una poligonal de $1$ a $64$ segmentos, el naranja es la tuya y la línea verde es la integral de la [(11.5)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-arco). La lectura da cuánto falta, siempre positivo.
>
> Cada segmento es una cuerda, y una cuerda nunca es más larga que el arco que corta: la poligonal siempre queda por debajo de la longitud de la curva y sube al refinar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-lab-5

### Práctica (en la terminal): La longitud de una curva con quad y con poligonales en NumPy

Vas a calcular la longitud de $y=x^{3/2}$ en $[0,4]$ con `scipy.integrate.quad` y a compararla con poligonales cada vez más finas. Usa la carpeta `calculo` y su entorno de la práctica anterior.

1. Guarda este programa como `longitud.py`:

```
"""Longitud de arco de y = x^(3/2) en [0, 4]: la integral con quad y la poligonal con NumPy.

Uso: python longitud.py
"""
import numpy as np
from scipy.integrate import quad

f = lambda x: x**1.5
df = lambda x: 1.5 * np.sqrt(x)

L, err = quad(lambda x: np.sqrt(1 + df(x) ** 2), 0, 4)
print(f"integral con quad: {L:.10f}   (error estimado {err:.1e})")
print(f"valor exacto:      {(80 * np.sqrt(10) - 8) / 27:.10f}")
for n in (1, 4, 16, 64, 256):
    xs = np.linspace(0, 4, n + 1)
    Ln = np.sum(np.hypot(np.diff(xs), np.diff(f(xs))))
    print(f"n = {n:3d}   poligonal = {Ln:.10f}   falta {L - Ln:.2e}")
```

2. Córrelo con `python longitud.py` (en macOS y Linux, `python3 longitud.py`). En esta máquina, la salida fue:

```
integral con quad: 9.0734152894   (error estimado 2.6e-08)
valor exacto:      9.0734152894
n =   1   poligonal = 8.9442719100   falta 1.29e-01
n =   4   poligonal = 9.0453104946   falta 2.81e-02
n =  16   poligonal = 9.0696987333   falta 3.72e-03
n =  64   poligonal = 9.0730531538   falta 3.62e-04
n = 256   poligonal = 9.0733846483   falta 3.06e-05
```

**Qué observar:** `quad` acierta las diez cifras de $\tfrac{80\sqrt{10}-8}{27}$ con unas pocas decenas de evaluaciones, y la poligonal siempre se queda corta. Cada vez que $n$ se multiplica por 4, lo que falta se divide por algo más de 10: la poligonal converge, pero mucho más despacio que `quad`.

> **En la práctica.** **El GPS mide poligonales.** El GPS (*Global Positioning System*, sistema de posicionamiento global) da posiciones sueltas. Una aplicación de mapas o de deporte guarda la posición cada pocos segundos y calcula la distancia recorrida sumando los segmentos entre puntos sucesivos: una poligonal inscrita en el camino real. Por eso, en una ruta con muchas curvas, la distancia del GPS suele quedar algo por debajo de la del odómetro, que integra la velocidad de las ruedas. Registrar más puntos acerca las dos cifras, a costa de batería y de ruido en cada posición. El odómetro y el GPS hacen las dos lecturas del viaje de Sofía: uno integra $v(t)$ y el otro mide una curva con cuerdas.

## Área de una superficie de revolución

Al girar la gráfica de $f\ge0$ alrededor del eje $x$ se obtiene una superficie, como la de un jarrón sin tapa. Cada segmento de la poligonal, al girar, barre una banda con forma de **tronco de cono** (*frustum*), y esas bandas se pueden medir.

**Proposición 11.14** (área lateral del tronco de cono). Un tronco de cono con radios $r_1$ y $r_2$ en sus bordes y **generatriz** (*slant height*) de largo $\ell$ tiene área lateral $2\pi\,\dfrac{r_1+r_2}{2}\,\ell$.

**Demostración · [Proposición 11.14](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-tronco).** Un cono de radio $r$ y generatriz $g$, cortado a lo largo de una generatriz y desenrollado, es un sector circular de radio $g$ y arco $2\pi r$; su área es la fracción $\tfrac{2\pi r}{2\pi g}$ del círculo, $\tfrac{2\pi r}{2\pi g}\,\pi g^2=\pi rg$. El tronco es un cono de generatriz $g_2$ menos otro de generatriz $g_1=g_2-\ell$, con $r_1/g_1=r_2/g_2$ por semejanza. Su área es $\pi r_2g_2-\pi r_1g_1$, y como $r_2g_1=r_1g_2$, se puede escribir $\pi r_2g_2-\pi r_1g_1+\pi r_2g_1-\pi r_1g_2=\pi(r_1+r_2)(g_2-g_1)=\pi(r_1+r_2)\ell$.

∎

*Diagrama: **Bandas de tronco de cono.** A la izquierda, un segmento de la curva gira y barre una banda de radios $r_1$ y $r_2$ y ancho $\ell$. A la derecha, la banda desenrollada: un trozo de corona circular. Abajo, la suma de las bandas, que en el límite es la integral del área de la superficie.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-9))

En la banda del tramo $[x_{i-1},x_i]$, el radio medio está entre los valores de $f$ en los extremos y $\ell\approx\sqrt{1+f'(c_i)^2}\,\Delta x_i$, como en la longitud de arco. La suma tiende a una integral (el detalle técnico, que dos puntos distintos de cada tramo no cambian el límite, es de [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)), y así se define:

**Definición 11.15** (área de una superficie de revolución). Si $f\ge0$ tiene derivada continua en $[a,b]$, el área de la superficie que barre su gráfica al girar alrededor del eje $x$ es

$$
S=2\pi\int_a^b f(x)\sqrt{1+f'(x)^2}\,dx.\tag{11.6}
$$

**Ejemplo 11.16** (la superficie de la esfera). Con $f(x)=\sqrt{r^2-x^2}$, $f'(x)=-x/\sqrt{r^2-x^2}$ y $f\sqrt{1+f'^2}=\sqrt{r^2-x^2}\cdot\dfrac{r}{\sqrt{r^2-x^2}}=r$. Entonces $S=2\pi\int_{-r}^{r}r\,dx=4\pi r^2$, el resultado de Arquímedes. Para el paraboloide de $y=\sqrt x$ en $[0,4]$, $f\sqrt{1+f'^2}=\sqrt{x+\tfrac14}$ y $S=\tfrac{\pi}{6}\bigl(17\sqrt{17}-1\bigr)\approx36{,}18$.

Una advertencia que el [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html) vuelve precisa: volumen y superficie no van de la mano. Hay sólidos con volumen finito y superficie infinita.

## Centro de gravedad y trabajo

Un sube y baja se equilibra si los dos niños pesan lo mismo y se sientan a la misma distancia del apoyo, o si el más pesado se sienta más cerca: lo que cuenta es el **momento** (*moment*), peso por distancia. Con masas $m_i$ en las posiciones $x_i$ de una barra, el punto de equilibrio es el **centro de masa** (*center of mass*) $\bar x=\sum m_ix_i/\sum m_i$, el promedio de las posiciones pesado por las masas.

**Definición 11.17** (centroide de una lámina). Sea una lámina plana homogénea con la forma de la región entre $g\le f$ sobre $[a,b]$, de área $A$. Su **centroide** (*centroid*) es el punto $(\bar x,\bar y)$ con

$$
\bar x=\frac1A\int_a^b x\bigl(f(x)-g(x)\bigr)\,dx,\qquad \bar y=\frac1A\int_a^b\frac{f(x)^2-g(x)^2}{2}\,dx.\tag{11.7}
$$

Las fórmulas salen de la receta. Cada franja vertical tiene masa proporcional a su área, $(f-g)\,\Delta x$, y su propio centro está en $x$ horizontalmente y en el punto medio $\tfrac{f+g}{2}$ verticalmente; el momento respecto del eje $x$ es $\tfrac{f+g}{2}(f-g)\,\Delta x=\tfrac{f^2-g^2}{2}\,\Delta x$. Sumar y dividir entre la masa total da la [(11.7)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-centroide).

**Ejemplo 11.18** (la lámina bajo la parábola). Bajo $y=x^2$ en $[0,1]$: $A=\tfrac13$, $\int_0^1x\cdot x^2\,dx=\tfrac14$ y $\int_0^1\tfrac{x^4}{2}\,dx=\tfrac1{10}$. Entonces $\bar x=\tfrac{1/4}{1/3}=\tfrac34$ y $\bar y=\tfrac{1/10}{1/3}=\tfrac3{10}$. La lámina se equilibra sobre un apoyo en $x=\tfrac34$: más a la derecha que el medio, porque allí está casi toda la masa.

> **Laboratorio interactivo: Mueve el punto de apoyo de una lámina y mira dónde se equilibra**
>
> Elige la forma de la lámina y mueve el apoyo $p$ con el deslizador o arrastrando sobre el dibujo. La lámina se inclina hacia el lado con más momento: el que manda es $M(p)=\int(x-p)f(x)\,dx$, y la flecha naranja marca el sentido. Cuando $M(p)=0$ queda horizontal, y ese $p$ es $\bar x$. La casilla muestra el centroide completo, con $\bar y$.
>
> Mueve el apoyo con el deslizador, o arrastra sobre la lámina, hasta que quede horizontal. El giro depende del momento M(p) = ∫ (x − p) f(x) dx: masa por distancia, sumada franja a franja.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-lab-2

El centroide da un atajo para los volúmenes de revolución que descubrió Pappus de Alejandría en el siglo IV.

**Teorema 11.19** (teorema de Pappus). Si una región plana de área $A$ gira alrededor de una recta de su plano que no la corta, el volumen del sólido es $V=2\pi\,d\,A$, donde $d$ es la distancia del centroide a la recta: el área por el camino que recorre el centroide.

**Demostración · [Teorema 11.19](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-pappus).** Se toma como eje de giro el eje $x$ y la región entre $0\le g\le f$ sobre $[a,b]$. Por las arandelas de la [Proposición 11.7](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-discos) y la [(11.7)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-centroide),

$$
V=\pi\int_a^b\bigl(f^2-g^2\bigr)\,dx=2\pi\int_a^b\frac{f^2-g^2}{2}\,dx=2\pi\,\bar y\,A,
$$

y $\bar y=d$ es la distancia del centroide al eje.

∎

El **toro** (*torus*), la forma de una dona, se obtiene girando un círculo de radio $r$ cuyo centro está a distancia $R>r$ del eje: $V=2\pi R\cdot\pi r^2=2\pi^2Rr^2$. Y al revés: girar un semicírculo de radio $r$ alrededor de su diámetro da la esfera, así que $\tfrac43\pi r^3=2\pi\,\bar y\,\tfrac{\pi r^2}{2}$ y el centroide del semicírculo está a $\bar y=\tfrac{4r}{3\pi}$ del diámetro.

El **trabajo** (*work*) de una fuerza constante $F$ a lo largo de una distancia $d$ es $W=F\,d$, y se mide en **julios** (*joules*, J), newton por metro. Si la fuerza cambia con la posición, en cada tramo corto es casi constante y la receta da $W=\int_a^bF(x)\,dx$.

**Ejemplo 11.20** (un resorte y un tanque). **El resorte.** La ley de Hooke dice que estirar un resorte $x$ metros pide una fuerza $F(x)=kx$. Con $k=200$ N/m, estirarlo de $0{,}1$ a $0{,}3$ m cuesta $W=\int_{0{,}1}^{0{,}3}200x\,dx=100\,(0{,}09-0{,}01)=8$ J.

**El tanque.** Un tanque cilíndrico de 1 m de radio y 3 m de alto está lleno de agua ($\rho=1000$ kg/m³) y se bombea por arriba. La capa a altura $y$ y de grosor $dy$ pesa $\rho g\pi\cdot1^2\,dy$ (con $g=9{,}8$ m/s²) y debe subir $3-y$ metros, así que

$$
W=\int_0^3\rho g\pi(3-y)\,dy=\rho g\pi\cdot\frac92\approx138\,500\ \text{J}.
$$

Aquí la fuerza es la misma en cada capa y lo que cambia es la distancia: la receta corta lo que conviene cortar.

*Diagrama: **Centro de masa y trabajo.** A la izquierda, la lámina bajo $y=x^2$ apoyada en $\bar x=3/4$, con su centroide $(3/4,\,3/10)$. A la derecha, el tanque cortado en capas: cada capa pesa lo mismo y sube $3-y$ metros.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#11-diagrama-10))

El trabajo también cierra el viaje de Sofía. Si su carro tiene masa $m$, la fuerza neta es $F=m\,a=m\,\frac{dv}{dt}$ y el trabajo hasta el instante $T$ es $\int F\,ds=\int_0^Tm\,\frac{dv}{dt}\,v\,dt$. El cambio de variable $u=v(t)$ lo convierte en $\int_0^{v(T)}m\,u\,du=\tfrac12m\,v(T)^2$: la **energía cinética** (*kinetic energy*). Con $m=1500$ kg y $v=120$ km/h $\approx33{,}3$ m/s, unos $833\,000$ J, sin contar el roce ni el aire.

## Las ecuaciones diferenciales que se resuelven integrando están en Ecuaciones diferenciales ordinarias

Una **ecuación diferencial** (*differential equation*) pide una función a partir de una relación con sus derivadas. La más simple, $y'=f(x)$, se resuelve integrando: sus soluciones son $y=F+C$, con $F$ una primitiva de $f$, y un dato $y(x_0)=y_0$ fija la constante, $y(x)=y_0+\int_{x_0}^xf(t)\,dt$.

**Ejemplo 11.21** (del acelerómetro a la posición). Si un acelerómetro registra $a(t)=120-60t$ km/h² y se sabe que Sofía sale del reposo desde el kilómetro $0$, dos integraciones dan su viaje: $v(t)=0+\int_0^t(120-60u)\,du=120t-30t^2$ y $s(t)=0+\int_0^tv(u)\,du=60t^2-10t^3$. Cada integración pide un dato inicial: sin $v(0)=0$ y $s(0)=0$ habría infinitas soluciones, todas con la misma aceleración.

Así reconstruyen la trayectoria los sistemas de **navegación inercial** (*inertial navigation*) de aviones y celulares cuando no hay señal de GPS, con un problema práctico: cualquier error en $a(t)$ se integra dos veces y crece con el tiempo. Las ecuaciones donde la derivada depende de la propia función, como $y'=ky$ (crecimiento exponencial) o el enfriamiento de un café, también se resuelven a veces integrando después de separar variables; eso, la existencia de soluciones y los métodos para las que no se resuelven así están en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html), y las integrales de áreas y volúmenes en el plano y el espacio, con integrales dobles y triples, en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

> **En la práctica.** **Volúmenes por cortes, todos los días.** Una tomografía computarizada entrega imágenes de cortes del cuerpo separados unos milímetros; el volumen de un órgano o de un tumor se estima sumando el área de cada corte por la separación, que es la [(11.2)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-secciones) con una suma de Riemann. Los programas que preparan una pieza para una impresora 3D (los *slicers*) hacen lo mismo al revés: cortan el modelo en capas de décimas de milímetro y calculan el material de cada una. Y los programas de **CAD** (*Computer-Aided Design*, diseño asistido por computadora) dan volúmenes, centroides y momentos de inercia de cualquier pieza con integrales numéricas de este tipo.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Halla el área entre $y=x^2$ e $y=2x$.

**Pista.** Primero los cortes; después mira cuál está arriba en un punto intermedio.

**Solución.** $x^2=2x$ da $x=0$ y $x=2$, y en $x=1$ la recta está arriba ($2>1$). $A=\int_0^2(2x-x^2)\,dx=4-\tfrac83=\tfrac43$.

**Ejercicio 11.2** ★☆☆. Deduce el volumen del cono de radio $r$ y altura $h$ girando la recta $y=\tfrac rhx$, $0\le x\le h$, alrededor del eje $x$.

**Pista.** Usa la [(11.3)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-discos).

**Solución.** $V=\pi\int_0^h\tfrac{r^2}{h^2}x^2\,dx=\pi\tfrac{r^2}{h^2}\cdot\tfrac{h^3}{3}=\tfrac13\pi r^2h$, que coincide con el [Teorema 11.6](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#c11-piramide) para una base de área $\pi r^2$.

**Ejercicio 11.3** ★★☆. La región bajo $y=x^2$ en $[0,1]$ gira alrededor del eje $y$. Calcula el volumen con cascarones y con arandelas, y comprueba que coinciden.

**Pista.** Con arandelas, el corte a altura $y$ tiene radio exterior $1$ e interior $\sqrt y$.

**Solución.** Cascarones: $2\pi\int_0^1x\cdot x^2\,dx=\tfrac{\pi}{2}$. Arandelas: $\pi\int_0^1(1-y)\,dy=\tfrac{\pi}{2}$.

**Ejercicio 11.4** ★★☆. Halla la longitud de $y=\tfrac{x^2}{2}-\tfrac{\ln x}{4}$ en $[1,e]$.

**Pista.** Calcula $1+f'(x)^2$ y busca un cuadrado perfecto.

**Solución.** $f'(x)=x-\tfrac1{4x}$, así que $1+f'^2=x^2+\tfrac12+\tfrac1{16x^2}=\bigl(x+\tfrac1{4x}\bigr)^2$. Entonces $L=\int_1^e\bigl(x+\tfrac1{4x}\bigr)dx=\tfrac{e^2-1}{2}+\tfrac14=\tfrac{2e^2-1}{4}\approx3{,}445$.

**Ejercicio 11.5** ★★☆. Halla el centroide de la lámina bajo $y=4-x^2$ en $[0,2]$.

**Pista.** $A=\tfrac{16}{3}$. Para $\bar y$, desarrolla $(4-x^2)^2$.

**Solución.** $\int_0^2x(4-x^2)\,dx=8-4=4$, así que $\bar x=\tfrac{4}{16/3}=\tfrac34$. $\int_0^2\tfrac{(4-x^2)^2}{2}\,dx=\tfrac12\bigl(32-\tfrac{64}{3}+\tfrac{32}{5}\bigr)=\tfrac{128}{15}$, y $\bar y=\tfrac{128/15}{16/3}=\tfrac85$.

**Ejercicio 11.6** ★★★. Sean $f(x)=c-x^2$ y $g(x)=mx+k$ con $\Delta=m^2-4(k-c)>0$. Demuestra que el área entre ellas es $\Delta^{3/2}/6$, la fórmula que usa el laboratorio de la primera sección.

**Pista.** Si $x_1<x_2$ son los cortes, $f(x)-g(x)=-(x-x_1)(x-x_2)$. Sustituye $x=x_1+t(x_2-x_1)$.

**Solución.** $A=\int_{x_1}^{x_2}(x-x_1)(x_2-x)\,dx$. Con $x=x_1+t\,d$, $d=x_2-x_1$, queda $d^3\int_0^1t(1-t)\,dt=\tfrac{d^3}{6}$. Y $d=\sqrt\Delta$, porque los cortes son las raíces de $x^2+mx+(k-c)=0$, cuya diferencia es la raíz del discriminante.

**Ejercicio 11.7** ★☆☆. Un resorte necesita $10$ N para estirarse $5$ cm. ¿Cuánto trabajo cuesta estirarlo de $5$ a $15$ cm?

**Pista.** Halla $k$ con $F=kx$ en metros.

**Solución.** $k=10/0{,}05=200$ N/m y $W=\int_{0{,}05}^{0{,}15}200x\,dx=100\,(0{,}0225-0{,}0025)=2$ J.

**Ejercicio 11.8** ★★★. Calcula el volumen del toro de radios $R>r$ con arandelas horizontales y comprueba el resultado de Pappus.

**Pista.** Gira el círculo $(x-R)^2+y^2\le r^2$ alrededor del eje $y$: a la altura $y$ la arandela tiene radios $R\pm\sqrt{r^2-y^2}$.

**Solución.** $V=\pi\int_{-r}^{r}\Bigl[\bigl(R+\sqrt{r^2-y^2}\bigr)^2-\bigl(R-\sqrt{r^2-y^2}\bigr)^2\Bigr]dy=4\pi R\int_{-r}^{r}\sqrt{r^2-y^2}\,dy=4\pi R\cdot\tfrac{\pi r^2}{2}=2\pi^2Rr^2$. La última integral es el área de un semicírculo.

**Ejercicio 11.9** ★★★. Demuestra que el área de la esfera de radio $r$ comprendida entre dos planos paralelos que la cortan, separados por una distancia $d$, es $2\pi rd$: no depende de dónde estén los planos.

**Pista.** En la [(11.6)](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html#eq:c11-superficie) con $f(x)=\sqrt{r^2-x^2}$, el integrando es constante.

**Solución.** Con planos en $x=a$ y $x=b=a+d$, $-r\le a<b\le r$, el ejemplo de la esfera da $f\sqrt{1+f'^2}=r$, así que $S=2\pi\int_a^br\,dx=2\pi r(b-a)=2\pi rd$. Por eso un casquete fino cerca del polo y una franja ancha en el ecuador tienen la misma área si los separa la misma distancia.

## Con la IA

### Prompt para la IA: ¿Discos o cascarones?

```
Dame cinco regiones planas con un eje de giro cada una. Para cada una, pídeme que diga qué método usaría y que plantee la integral sin resolverla. Corrige mi planteo, dime si el otro método habría sido más fácil y por qué.
```

### Prompt para la IA: Revisar mi centroide

```
Voy a calcular el centroide de una lámina y te mostraré mis pasos. No me des el resultado: revisa que el área, los dos momentos y los límites de integración estén bien, y dime si el punto que obtengo es razonable mirando la forma de la región.
```

## La idea clave

Cortar, aproximar cada rebanada y sumar: la receta que convierte un problema geométrico en una integral. Área entre curvas, volúmenes por secciones, discos, arandelas y cascarones, longitud de arco, superficies, centroides y trabajo salen todos de elegir bien el pedazo, aproximarlo con algo conocido (un rectángulo, un prisma, un cilindro, un segmento, un tronco de cono) y reconocer en la suma una suma de Riemann. El valor medio, la desigualdad triangular y las técnicas de integración se encargan de que el límite sea exacto.

## Pruébate

### Pruébate

- **¿Qué integral da el área entre $f$ y $g$ si se cruzan dentro de $[a,b]$?**
  Respuesta: $\int_a^b\lvert f-g\rvert\,dx$, partiendo el intervalo en los puntos de corte.
- **¿Qué dice el principio de Cavalieri?**
  Respuesta: Que dos sólidos con secciones de igual área a cada altura tienen el mismo volumen.
- **¿Qué pieza barre una franja paralela al eje de giro?**
  Respuesta: Un cascarón cilíndrico, de volumen aproximado $2\pi\cdot\text{radio}\cdot\text{alto}\cdot\Delta x$.
- **¿Por qué una poligonal inscrita nunca es más larga que la curva?**
  Respuesta: Porque cada segmento es una cuerda, más corta que su arco, y refinar la partición nunca la acorta (desigualdad triangular).
- **¿Dónde se equilibra la lámina bajo $y=x^2$ en $[0,1]$?**
  Respuesta: En $\bar x=3/4$.
- **¿Qué volumen tiene un toro de radios $R=3$ y $r=1$?**
  Respuesta: $2\pi^2\cdot3\cdot1=6\pi^2\approx59{,}2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calculó Arquímedes el volumen de la esfera con una balanza imaginaria, en *El método*?
   Pista: busca «Archimedes The Method sphere volume balance».
2. ¿Por qué el perímetro de una elipse no tiene fórmula elemental y qué es una integral elíptica?
   Pista: busca «ellipse perimeter elliptic integral Ramanujan approximation».
3. ¿Qué es la paradoja de la escalera y por qué una escalera de escalones cada vez más finos no se acerca en longitud a la diagonal?
   Pista: busca «staircase paradox arc length».
4. ¿Qué dice el segundo teorema de Pappus, el de las superficies?
   Pista: busca «Pappus centroid theorem surface area».
5. ¿Qué es un momento de inercia y por qué importa para que un carro tome una curva?
   Pista: busca «moment of inertia integral definition».

## Para saber más

### Para saber más

- [Area between curves](https://tutorial.math.lamar.edu/Classes/CalcI/AreaBetweenCurves.aspx) · ejemplos con franjas verticales y horizontales, en inglés
- [Volumes of solids of revolution / method of rings](https://tutorial.math.lamar.edu/Classes/CalcI/VolumeWithRings.aspx) · discos y arandelas, en inglés
- [Volumes of solids of revolution / method of cylinders](https://tutorial.math.lamar.edu/Classes/CalcI/VolumeWithCylinder.aspx) · cascarones, en inglés
- [Arc length](https://tutorial.math.lamar.edu/Classes/CalcII/ArcLength.aspx) · la fórmula y sus ejemplos, en inglés
- [Pappus's centroid theorem](https://en.wikipedia.org/wiki/Pappus%27s_centroid_theorem) · los dos teoremas de Pappus, en inglés
- [Surface command](https://geogebra.github.io/docs/manual/en/commands/Surface/) · el comando de GeoGebra de la práctica, en inglés
