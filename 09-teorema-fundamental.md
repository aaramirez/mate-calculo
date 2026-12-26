---
titulo: "El teorema fundamental del cálculo"
curso: "Cálculo en una variable"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El teorema fundamental del cálculo

*El velocímetro de un carro mide qué tan rápido cambia la posición; el odómetro suma lo recorrido. Parecen dos aparatos distintos, y durante siglos la derivada y la integral parecieron dos problemas distintos: el de la tangente y el del área. El teorema fundamental dice que son una sola idea vista desde los dos lados. Derivar la función área devuelve la altura de la curva, e integrar una tasa de cambio devuelve el cambio total. Con eso, calcular un área deja de ser un límite de sumas y pasa a ser una resta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html.

El material de Matemática está en proceso de curado: puede tener errores.

Sofía maneja de Valle Alto a Puerto Azul. Su carro tiene dos instrumentos en el tablero. El **velocímetro** marca la velocidad $v(t)$ en cada instante, y el [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html) mostró que es la derivada de la posición. El **odómetro** suma los kilómetros recorridos, y el [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html) mostró que esa suma es una integral: velocidad por tiempo, en pedacitos, y al límite. Este capítulo une las dos lecturas. Si el odómetro cuenta lo que el velocímetro marca, la rapidez con que avanza el odómetro tiene que ser la lectura del velocímetro.

> **Imagínalo así.** Piensa en un viaje grabado de dos maneras. En una grabación solo ves el velocímetro, segundo a segundo; en la otra, solo el odómetro. Con la primera puedes reconstruir la segunda: sumas velocidad por tiempo. Con la segunda puedes reconstruir la primera: restas dos lecturas seguidas del odómetro y divides por el tiempo. Cada grabación contiene a la otra. El teorema fundamental es la versión exacta de ese «sumar» y ese «restar y dividir».

*Diagrama: **Dos instrumentos, una idea.** A la izquierda, el velocímetro de Sofía marca $v(t)=120t-30t^2$ km/h; a la derecha, el odómetro marca $s(t)=60t^2-10t^3$ km. La flecha de arriba, «derivar», lleva del odómetro al velocímetro; la de abajo, «integrar desde 0», hace el camino de vuelta. Las dos flechas son inversas: eso es el teorema fundamental.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-1))

## La función área F(x) = ∫ₐˣ f

El [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html) calculó integrales con extremos fijos: un número para cada intervalo. Ahora se deja suelto el extremo derecho. Si $f$ es integrable en $[a,b]$, para cada $x$ de ese intervalo la integral de $a$ a $x$ es un número, y al mover $x$ ese número cambia: es una función de $x$.

**Definición 9.1** (función área). Sea $f$ integrable en $[a,b]$. La **función área** o **integral indefinida con origen en $a$** (*area function*, *accumulation function*) es

$$
F(x)=\int_a^x f(t)\,dt,\qquad a\le x\le b.\tag{9.1}
$$

Se usa la convención $\int_a^a f=0$ y $\int_x^a f=-\int_a^x f$.

La letra $t$ es una **variable muda** (*dummy variable*): recorre el intervalo $[a,x]$ y desaparece al integrar, como el índice de una suma. Se cambia de letra para no confundirla con el extremo $x$, que es la variable de $F$. Escribir $\int_a^x f(x)\,dx$ funciona pero confunde: la misma letra cumple dos papeles.

Dos ejemplos que se hacen con geometría. Con $f(t)=c$ constante, la región es un rectángulo y $F(x)=c\,(x-a)$: una recta de pendiente $c$. Con $f(t)=t$ y $a=0$, la región es un triángulo de base $x$ y altura $x$, y $F(x)=x^2/2$. Y el ejemplo del curso: el odómetro de Sofía, que arranca en cero, marca

$$
s(t)=\int_0^t v(\tau)\,d\tau .
$$

Que eso dé $60t^2-10t^3$ se verá en dos secciones, sin sumas de Riemann.

*Diagrama: **La función área, dibujada.** Arriba, la curva $f$ con la región entre $a$ y $x$ sombreada; abajo, la gráfica de $F$, con el punto $(x,F(x))$ a la altura del área sombreada. Donde $f$ es positiva, $F$ sube; donde $f$ es negativa, $F$ baja; donde $f$ cambia de signo, $F$ tiene un máximo o un mínimo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-2))

La función área hereda propiedades de la integral. Por la aditividad del [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html), $F(y)-F(x)=\int_x^y f$: la diferencia entre dos lecturas del odómetro es lo recorrido entre ellas. Por la monotonía, si $f\ge0$ entonces $F$ crece, y si $f\le0$, decrece. La propiedad más importante es que $F$ nunca salta, aunque $f$ sí lo haga.

**Proposición 9.2** (la función área es continua). Si $f$ es integrable en $[a,b]$ y $|f(t)|\le M$ en $[a,b]$, entonces $|F(y)-F(x)|\le M\,|y-x|$ para todo $x,y\in[a,b]$. En particular, $F$ es continua en $[a,b]$.

La idea: una franja de ancho $|y-x|$ bajo una curva de altura a lo más $M$ tiene área a lo más $M\,|y-x|$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-area-continua).** Sea $x<y$ (si $x=y$ no hay nada que probar, y si $y<x$ se intercambian). Por la aditividad, $F(y)-F(x)=\int_x^y f(t)\,dt$. Como $-M\le f(t)\le M$, la monotonía da $-M(y-x)\le\int_x^y f\le M(y-x)$, es decir, $|F(y)-F(x)|\le M(y-x)$. Dado $\varepsilon>0$, con $\delta=\varepsilon/M$ (o cualquier $\delta$ si $M=0$), $|y-x|<\delta$ implica $|F(y)-F(x)|<\varepsilon$: es la definición de continuidad del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html).

∎

Toda función integrable es acotada (la integral de Riemann solo se define para funciones acotadas), así que la proposición vale para cualquier $f$ integrable. Que $f$ tenga saltos no importa: un escalón $f(t)=1$ para $t<1$ y $f(t)=2$ para $t\ge1$, en $[0,2]$, da $F(x)=x$ para $x\le1$ y $F(x)=2x-1$ para $x>1$. Las dos rectas se unen en $(1,1)$: $F$ es continua, con una esquina donde $f$ salta.

> **Laboratorio interactivo: Mueve x y mira crecer el área F(x) mientras su pendiente copia la altura de f**
>
> Elige una función $f$ y mueve $x$ con el deslizador o arrastrando el punto naranja. Arriba, la región entre $a$ y $x$ se sombrea en azul donde $f>0$ y en rosa donde $f<0$. Abajo se dibuja $F(x)=\int_a^x f$ hasta donde llegaste, con su recta tangente en $x$. La lectura compara la pendiente de esa tangente, calculada con un cociente de diferencias muy pequeño, con la altura $f(x)$: son el mismo número.
>
> Arrastra sobre el panel de arriba para mover x, o usa el deslizador. Mira el signo de f y la pendiente de F a la vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-lab-1

## Primera parte: F′ = f, con demostración

¿Qué tan rápido crece el área cuando $x$ avanza un poco? Si $x$ pasa a $x+h$, el área nueva es una franja delgada de ancho $h$ y altura casi $f(x)$. Entonces $F(x+h)-F(x)\approx f(x)\,h$, y al dividir por $h$ queda casi $f(x)$. Cuanto más delgada la franja, mejor la aproximación. La demostración convierte ese «casi» en un límite, y la continuidad de $f$ es lo que lo hace funcionar.

**Teorema 9.3** (teorema fundamental del cálculo, primera parte). Sea $f$ integrable en $[a,b]$ y $F(x)=\int_a^x f(t)\,dt$. Si $f$ es continua en un punto $c\in(a,b)$, entonces $F$ es derivable en $c$ y

$$
F'(c)=f(c).\tag{9.2}
$$

En particular, si $f$ es continua en $[a,b]$, entonces $F'(x)=f(x)$ para todo $x\in(a,b)$, y en $a$ y en $b$ valen las derivadas laterales.

*Diagrama: **La franja de la demostración.** Entre $c$ y $c+h$, el área $F(c+h)-F(c)$ queda entre dos rectángulos de base $h$: uno de altura $m_h$, el mínimo de $f$ en la franja, y otro de altura $M_h$, el máximo. Al dividir por $h$, el cociente queda entre $m_h$ y $M_h$, y los dos tienden a $f(c)$ cuando $h\to0$ si $f$ es continua en $c$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-3))

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-tfc1).** Sea $h\ne0$ con $c+h\in[a,b]$. Por la aditividad, $F(c+h)-F(c)=\int_c^{c+h}f(t)\,dt$. Como $\int_c^{c+h}f(c)\,dt=f(c)\,h$ (la integral de una constante), se puede escribir

$$
\frac{F(c+h)-F(c)}{h}-f(c)=\frac1h\int_c^{c+h}\bigl(f(t)-f(c)\bigr)\,dt.
$$

Sea $\varepsilon>0$. Por la continuidad de $f$ en $c$ hay $\delta>0$ tal que $|t-c|<\delta$ implica $|f(t)-f(c)|<\varepsilon$. Si $0<|h|<\delta$, todo $t$ entre $c$ y $c+h$ cumple $|t-c|\le|h|<\delta$, así que el integrando está entre $-\varepsilon$ y $\varepsilon$. La monotonía da entonces $\bigl|\int_c^{c+h}(f(t)-f(c))\,dt\bigr|\le\varepsilon\,|h|$; si $h<0$ se aplica lo mismo a $\int_{c+h}^{c}$, que es la misma integral cambiada de signo. Al dividir por $|h|$:

$$
\left|\frac{F(c+h)-F(c)}{h}-f(c)\right|\le\varepsilon\quad\text{si }0<|h|<\delta.
$$

Esa es la definición de límite del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html): el cociente de diferencias tiende a $f(c)$, y $F'(c)=f(c)$. En los extremos $a$ y $b$ el mismo argumento vale con $h$ de un solo signo.

∎

La consecuencia teórica más fuerte es que las primitivas existen, aunque no siempre se puedan escribir con una fórmula.

**Corolario 9.4** (toda función continua tiene primitiva). Si $f$ es continua en un intervalo $I$ y $a\in I$, la función $F(x)=\int_a^x f(t)\,dt$ cumple $F'=f$ en todo $I$.

Por ejemplo, $E(x)=\int_0^x e^{-t^2}\,dt$ tiene derivada $E'(x)=e^{-x^2}$, y el [capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html) explica por qué esa $E$ no se puede escribir con funciones elementales. El teorema no necesita la fórmula: la función área es la primitiva.

El extremo superior puede ser a su vez una función de $x$. Entonces se combina el teorema con la regla de la cadena del [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html).

**Proposición 9.5** (extremos que se mueven). Sea $f$ continua en un intervalo $I$, $a\in I$, y sean $g$ y $h$ derivables con valores en $I$. Entonces

$$
\frac{d}{dx}\int_{h(x)}^{g(x)}f(t)\,dt=f\bigl(g(x)\bigr)\,g'(x)-f\bigl(h(x)\bigr)\,h'(x).\tag{9.3}
$$

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-limite-variable).** Sea $F(u)=\int_a^u f$. Por la aditividad, $\int_{h(x)}^{g(x)}f=F(g(x))-F(h(x))$. El [Teorema 9.3](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-tfc1) da $F'=f$, y la regla de la cadena da $\frac{d}{dx}F(g(x))=f(g(x))\,g'(x)$; lo mismo con $h$.

∎

**Ejemplo 9.6** (derivar sin integrar). Sea $H(x)=\int_0^{x^2}\cos t\,dt$. Por la [Proposición 9.5](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-limite-variable), $H'(x)=\cos(x^2)\cdot2x$. Comprobación: aquí sí hay primitiva, $H(x)=\operatorname{sen}(x^2)$, y su derivada es $2x\cos(x^2)$. Con $G(x)=\int_x^{3x}\frac{dt}{t}$ ($x>0$) sale $G'(x)=\frac{3}{3x}-\frac1x=0$: $G$ es constante. En efecto, $G(x)=\ln3x-\ln x=\ln3$.

¿Y si $f$ no es continua? El escalón de la sección anterior da un $F$ con esquina en $x=1$: la pendiente es $1$ por la izquierda y $2$ por la derecha, así que $F'(1)$ no existe. El teorema pide continuidad en el punto, y donde falta puede fallar. Puede fallar, no tiene por qué: si a una función continua se le cambia el valor en un solo punto, ninguna integral cambia, $F$ es la misma y sigue siendo derivable ahí, pero $F'(c)$ ya no coincide con el $f(c)$ cambiado.

*Diagrama: **Cuándo $F'=f$ y cuándo no.** A la izquierda, una $f$ continua y su $F$, suave, con la tangente de pendiente $f(x)$. A la derecha, el escalón que salta de $1$ a $2$ en $x=1$ y su $F$, que tiene una esquina: las pendientes laterales son $1$ y $2$. $F$ es continua en los dos casos; derivable con $F'=f$, solo donde $f$ es continua.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-4))

En el viaje de Sofía la velocidad es continua, así que el odómetro $s(t)=\int_0^t v$ cumple $s'(t)=v(t)$ en cada instante: el odómetro avanza exactamente al ritmo que marca el velocímetro. Eso es la primera parte, dicha con el tablero del carro.

## Segunda parte: la regla de Barrow

La primera parte dice que integrar y después derivar deja la función como estaba. La segunda dice lo contrario: derivar y después integrar también. Su consecuencia práctica es enorme. Para calcular $\int_a^b f$ ya no hace falta ninguna suma de Riemann: basta encontrar una función cuya derivada sea $f$.

**Definición 9.7** (primitiva). Sea $f$ definida en un intervalo $I$. Una **primitiva** o **antiderivada** de $f$ (*antiderivative*) es una función $G$ derivable en $I$ con $G'(x)=f(x)$ para todo $x\in I$.

Por ejemplo, $x^3/3$ es primitiva de $x^2$, y $x^3/3+7$ también. En cambio, $x^3$ no lo es: su derivada es $3x^2$.

**Teorema 9.8** (regla de Barrow, o segunda parte del teorema fundamental). Sea $f$ integrable en $[a,b]$ y sea $G$ continua en $[a,b]$, derivable en $(a,b)$, con $G'=f$ en $(a,b)$. Entonces

$$
\int_a^b f(x)\,dx=G(b)-G(a).\tag{9.4}
$$

Se escribe $G(b)-G(a)=\bigl[G(x)\bigr]_a^b$. La idea de la demostración: en cada pedazo de una partición, el teorema del valor medio cambia el salto de $G$ por la pendiente $f$ en algún punto por el ancho del pedazo. La suma de los saltos es $G(b)-G(a)$, y la suma de «pendiente por ancho» es una suma de Riemann.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-barrow).** Sea $P=\{x_0<x_1<\dots<x_n\}$ una partición de $[a,b]$. La suma de los saltos de $G$ es telescópica:

$$
G(b)-G(a)=\sum_{i=1}^n\bigl(G(x_i)-G(x_{i-1})\bigr).
$$

En cada $[x_{i-1},x_i]$, $G$ es continua en el cerrado y derivable en el abierto, así que el teorema del valor medio de Lagrange del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) da un $\xi_i\in(x_{i-1},x_i)$ con $G(x_i)-G(x_{i-1})=G'(\xi_i)(x_i-x_{i-1})=f(\xi_i)\,\Delta x_i$. Por tanto,

$$
G(b)-G(a)=\sum_{i=1}^n f(\xi_i)\,\Delta x_i .
$$

Como $m_i\le f(\xi_i)\le M_i$ (el ínfimo y el supremo de $f$ en el pedazo), esa suma está entre $L(f,P)$ y $U(f,P)$. Así, $L(f,P)\le G(b)-G(a)\le U(f,P)$ para **toda** partición $P$. Como $f$ es integrable, el único número que queda entre todas las sumas inferiores y todas las superiores es $\int_a^b f$. Luego $G(b)-G(a)=\int_a^b f$.

∎

Si $f$ es continua hay otro camino, más corto: por la primera parte, $F(x)=\int_a^x f$ es primitiva, y dos primitivas en un intervalo difieren en una constante (la [Proposición 9.10](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-primitivas-difieren) de la sección siguiente). Entonces $G=F+C$ y $G(b)-G(a)=F(b)-F(a)=\int_a^b f$. La demostración de arriba es mejor porque no pide que $f$ sea continua: le basta que sea integrable y que tenga una primitiva.

*Diagrama: **La regla de Barrow como receta.** Primero se revisa que $f$ sea integrable en $[a,b]$ (acotada, sin asíntotas dentro). Luego se busca una primitiva $G$ y se comprueba derivándola. Después se evalúan $G(b)$ y $G(a)$ y se restan. Si $f$ no es acotada en $[a,b]$, la flecha lleva a las integrales impropias del capítulo 12.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-5))

**Ejemplo 9.9** (tres integrales en una línea). El [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html) necesitó sumas y una fórmula para $\sum i^2$ para obtener $\int_0^1x^2\,dx=\tfrac13$. Con Barrow: $\bigl[x^3/3\bigr]_0^1=\tfrac13-0$. Otras dos: $\int_0^\pi\operatorname{sen}x\,dx=\bigl[-\cos x\bigr]_0^\pi=1-(-1)=2$, y $\int_1^e\frac{dx}{x}=\bigl[\ln x\bigr]_1^e=1$.

En el viaje, $G(t)=60t^2-10t^3$ tiene derivada $120t-30t^2=v(t)$, así que

$$
\int_0^4 v(t)\,dt=G(4)-G(0)=960-640=320\ \text{km}.
$$

La primera mitad del tiempo, $\int_0^2v=240-80=160$ km, y la segunda, $320-160=160$ km: la curva de velocidad es simétrica respecto de $t=2$. Entre la primera y la tercera hora, $\int_1^3v=G(3)-G(1)=270-50=220$ km. La velocidad media es $\frac14\int_0^4v=80$ km/h, el valor medio de la integral del [capítulo 8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html).

*Diagrama: **El viaje de Sofía en dos gráficas.** Arriba, la velocidad $v(t)=120t-30t^2$, con máximo de $120$ km/h en $t=2$, y el área bajo ella entre $0$ y $t=3$ sombreada. Abajo, la posición $s(t)=60t^2-10t^3$, que en $t=3$ vale $270$ km: la misma cifra que el área. La línea de puntos marca la llegada, $s(4)=320$ km.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-6))

> **Laboratorio interactivo: El viaje en carro: dibuja la velocidad y mira la posición que resulta de integrarla**
>
> Arrastra con el dedo o el ratón sobre el panel de arriba para dibujar la velocidad, entre $0$ y $130$ km/h, durante las cuatro horas del viaje; el botón «Sofía» carga $v(t)=120t-30t^2$. Abajo aparece la posición $s(t)=\int_0^t v$, calculada con la regla del trapecio sobre lo que dibujaste. Mueve el instante $t$ para leer la velocidad, el kilometraje y la velocidad media hasta ese momento; la lectura avisa si el viaje llega o no a Puerto Azul, a 320 km.
>
> Arrastra sobre el panel de arriba para dibujar la velocidad: donde pasas el dedo, la curva toma esa altura. La posición de abajo se recalcula sola.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-lab-2

Una advertencia: Barrow pide que $f$ sea integrable en todo $[a,b]$. Con $\int_{-1}^1\frac{dx}{x^2}$, la primitiva $-1/x$ daría $-1-1=-2$, un número negativo para el área bajo una curva positiva. El error está en el uso: $1/x^2$ no es acotada cerca de $0$, no es integrable en $[-1,1]$, y $-1/x$ no es primitiva en todo el intervalo (no está definida en $0$). Esas integrales son las impropias del [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

> **Laboratorio interactivo: Regla de Barrow paso a paso: elige f y los extremos, y mira la primitiva, la resta F(b) − F(a) y el área sombreada coincidir**
>
> Elige una función y mueve los extremos $a$ y $b$. El botón «Paso siguiente» recorre la receta: primero el área sombreada (con signo), luego la primitiva $G$ dibujada en el panel de abajo, después los valores $G(a)$ y $G(b)$ marcados como dos alturas, y por último la resta, que aparece como un segmento vertical. La lectura compara $G(b)-G(a)$ con una suma de Riemann de 2000 rectángulos.
>
> Con a mayor que b la integral cambia de signo: prueba los dos órdenes.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-lab-3

> **En la práctica.** **El odómetro y la navegación integran.** El odómetro de un carro cuenta vueltas de la rueda: suma pedacitos de distancia, como una suma de Riemann. Un receptor **GPS** (*Global Positioning System*, sistema de posicionamiento global) mide posición y velocidad; cuando pierde la señal en un túnel, la **navegación por estima** (*dead reckoning*) sigue integrando la velocidad para estimar dónde está el carro. Los sensores de un celular hacen lo mismo con la aceleración: integrarla una vez da la velocidad y dos veces, la posición, y el error de cada paso se acumula. Los motores de física de los videojuegos y de la animación por computadora actualizan, cuadro a cuadro, posición más velocidad por tiempo: el teorema fundamental en pasos de un sesentavo de segundo. Cómo hacerlo con poco error es tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Primitivas y la integral indefinida

Una primitiva nunca viene sola: si $G'=f$, también $(G+7)'=f$. La pregunta es si hay otras, además de sumar constantes. En un intervalo, no.

**Proposición 9.10** (dos primitivas difieren en una constante). Si $G$ y $H$ son primitivas de $f$ en un intervalo $I$, existe una constante $C$ con $H(x)=G(x)+C$ para todo $x\in I$.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-primitivas-difieren).** La función $D=H-G$ es derivable en $I$ con $D'=f-f=0$. Por la consecuencia del teorema del valor medio del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html), una función con derivada nula en un intervalo es constante: si $x<y$ están en $I$, $D(y)-D(x)=D'(\xi)(y-x)=0$.

∎

Que el dominio sea un intervalo importa. La función $1/x$, en $\mathbb{R}\setminus\{0\}$, tiene la primitiva $\ln|x|$, pero también la que vale $\ln|x|+1$ para $x>0$ y $\ln|x|-5$ para $x<0$: hay una constante libre en cada pedazo del dominio.

**Definición 9.11** (integral indefinida). La **integral indefinida** de $f$ (*indefinite integral*) es la familia de todas sus primitivas en un intervalo. Se escribe

$$
\int f(x)\,dx=G(x)+C,
$$

donde $G$ es una primitiva cualquiera y $C$ es la **constante de integración** (*constant of integration*), que recorre los reales.

No hay que confundir los dos símbolos. $\int_a^b f$ es un **número**, un límite de sumas. $\int f$ es una **familia de funciones**. El teorema fundamental es justamente el puente: con una primitiva de la familia se calcula el número.

*Diagrama: **Un número y una familia.** A la izquierda, $\int_a^b f$ con $f(x)=x+\frac12$, $a=0{,}5$ y $b=1{,}5$: el área sombreada, un solo número, $1{,}5$. A la derecha, $\int f=G(x)+C$ con $G(x)=\frac{x^2}2+\frac x2$: una familia de curvas paralelas. En cualquiera de ellas, la diferencia de alturas entre $a$ y $b$ (los segmentos naranjas) vale $1{,}5$: la constante se cancela al restar.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-7))

> **Laboratorio interactivo: Sube y baja la constante C y mira la familia de primitivas: curvas paralelas con la misma pendiente en cada x**
>
> Elige una función $f$ y mueve $C$: la curva gruesa es $G(x)+C$, y las demás son la familia con $C$ entero entre $-3$ y $3$. Mueve $x$ y mira las tangentes de todas las curvas en ese $x$: son paralelas, con pendiente $f(x)$. Activa «Fijar un punto» y arrastra el punto $(x_0,y_0)$: la lectura dice qué valor de $C$ hace pasar la curva por él.
>
> Con «Fijar un punto» activado, arrastra el punto rosa en la gráfica (o usa x₀ e y₀): la curva gruesa se mueve para pasar por él.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-lab-4

Cada fórmula de derivación del [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html), leída al revés, da una primitiva. Con eso se arma la tabla básica, válida en cada intervalo donde la función está definida:

| Función $f(x)$ | Primitiva $\int f(x)\,dx$ |
|---|---|
| $x^r$, con $r\ne-1$ | $\dfrac{x^{r+1}}{r+1}+C$ |
| $\dfrac1x$ | $\ln\lvert x\rvert+C$ |
| $e^x$ | $e^x+C$ |
| $b^x$, con $b>0$, $b\ne1$ | $\dfrac{b^x}{\ln b}+C$ |
| $\operatorname{sen}x$ | $-\cos x+C$ |
| $\cos x$ | $\operatorname{sen}x+C$ |
| $\dfrac1{\cos^2x}$ | $\tan x+C$ |
| $\dfrac1{1+x^2}$ | $\arctan x+C$ |
| $\dfrac1{\sqrt{1-x^2}}$ | $\operatorname{arcsen}x+C$ |

Cada fila se comprueba derivando la columna derecha. La de $\ln|x|$ vale para $x<0$ porque $\frac{d}{dx}\ln(-x)=\frac{-1}{-x}=\frac1x$. Las inversas trigonométricas están en el [capítulo 10 de Funciones](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html). Además, como la derivada es lineal, la integral indefinida también lo es: $\int(\alpha f+\beta g)=\alpha\int f+\beta\int g$.

La constante se fija con un dato. Si se sabe que $s'(t)=v(t)$ y que $s(0)=s_0$, entonces $s(t)=s_0+\int_0^t v$. Es lo que distingue el odómetro del **mojón kilométrico** (los postes que marcan la distancia en la carretera): si Sofía entra a la autopista en el kilómetro 15, su posición en la carretera es $15+60t^2-10t^3$, mientras su odómetro de viaje marca $60t^2-10t^3$. La misma velocidad da dos posiciones que difieren en una constante. Resolver $y'=f$ con un valor inicial es la primera **ecuación diferencial** (*differential equation*) del curso; las demás están en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

### Práctica (en el navegador): La función área en GeoGebra

Entra a la calculadora gráfica de GeoGebra (https://www.geogebra.org/calculator, gratuita y sin registro). Marca cuatro puntos escribiendo `A = (0, 1)`, `B = (1, 3)`, `C = (2, -1)` y `D = (3, 2)`, y define la curva que pasa por ellos con `f = FitPoly({A, B, C, D}, 3)`: es tu $f$, y la cambias arrastrando los puntos. Escribe `b = 1`: aparece un deslizador. Escribe `Integral(f, 0, b)` para sombrear el área entre $0$ y $b$, y `P = (b, Integral(f, 0, b))`; con clic derecho sobre $P$ activa «Mostrar rastro» y mueve el deslizador. Después escribe `F(x) = Integral(f)` y `Derivative(F)`.

**Qué observar:** el rastro de $P$ dibuja la función área, y cae sobre la curva $F$ porque la primitiva de un polinomio que da GeoGebra no tiene término constante, así que vale $0$ en $x=0$. Donde $f$ es negativa el área baja. La curva `Derivative(F)` queda encima de $f$ en cada punto, aunque arrastres $A$, $B$, $C$ o $D$: derivar el área reproduce $f$.

## Cambio de variable e integración por partes en integrales definidas

Cada regla de derivación da, con Barrow, una regla de integración. La regla de la cadena da el cambio de variable, y la regla del producto, la integración por partes. El [capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html) las usa para hallar primitivas; aquí van en su forma con extremos, que tiene un detalle propio: los extremos también cambian.

**Teorema 9.12** (cambio de variable en la integral definida). Sea $g$ con derivada continua en $[a,b]$, y sea $f$ continua en un intervalo que contiene a $g([a,b])$. Entonces

$$
\int_a^b f\bigl(g(x)\bigr)\,g'(x)\,dx=\int_{g(a)}^{g(b)}f(u)\,du.\tag{9.5}
$$

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-cambio-variable).** Por el [Corolario 9.4](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-existe-primitiva), $f$ tiene una primitiva $F$. Por la regla de la cadena, $(F\circ g)'(x)=f(g(x))\,g'(x)$, que es continua y por tanto integrable. Aplicando Barrow a los dos lados: el izquierdo vale $F(g(b))-F(g(a))$ y el derecho, $F(g(b))-F(g(a))$.

∎

La notación de Leibniz lo vuelve mecánico: con $u=g(x)$ se escribe $du=g'(x)\,dx$, y cuando $x$ va de $a$ a $b$, $u$ va de $g(a)$ a $g(b)$.

**Ejemplo 9.13** (cambiar también los extremos). En $\int_0^{\pi/2}\operatorname{sen}^2x\,\cos x\,dx$, con $u=\operatorname{sen}x$ queda $du=\cos x\,dx$; $x=0$ da $u=0$ y $x=\pi/2$ da $u=1$. La integral es $\int_0^1u^2\,du=\tfrac13$, sin volver a $x$. Otro: $\int_0^1 2x\,e^{x^2}\,dx=\int_0^1e^u\,du=e-1$, con $u=x^2$.

*Diagrama: **El cambio de variable como un cambio de regla.** Arriba, el eje $x$ con el intervalo $[a,b]$ partido en franjas de ancho $dx$; abajo, el eje $u$ con $[g(a),g(b)]$. Cada franja de ancho $dx$ va a parar a una de ancho $du\approx g'(x)\,dx$: donde $g'$ es grande, la franja se estira. El factor $g'(x)$ del integrando compensa ese estiramiento.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-8))

> **Laboratorio interactivo: Estira el eje con u = g(x) y mira el área de cada franja conservarse al multiplicar por g′(x): el cambio de variable a la vista**
>
> Elige el cambio $u=g(x)$ y el número de franjas. Arriba está la integral en $x$, $\int_a^b f(g(x))\,g'(x)\,dx$, con sus franjas; abajo, la integral en $u$, $\int_{g(a)}^{g(b)}f(u)\,du$, con las franjas correspondientes. Toca una franja para resaltarla en los dos paneles: la lectura compara su ancho, su altura y su área arriba y abajo. Los totales coinciden.
>
> Toca una franja en cualquiera de los dos paneles para resaltarla, o usa el deslizador.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-lab-5

**Teorema 9.14** (integración por partes en la integral definida). Si $u$ y $v$ tienen derivada continua en $[a,b]$, entonces

$$
\int_a^b u(x)\,v'(x)\,dx=\bigl[u(x)\,v(x)\bigr]_a^b-\int_a^b u'(x)\,v(x)\,dx.\tag{9.6}
$$

**Demostración · [Teorema 9.14](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-partes).** Por la regla del producto, $(uv)'=u'v+uv'$, que es continua. Barrow da $\int_a^b(uv)'=\bigl[uv\bigr]_a^b$, y la linealidad separa el lado izquierdo en $\int_a^bu'v+\int_a^buv'$. Se despeja $\int_a^buv'$.

∎

**Ejemplo 9.15** (dos integrales que valen 1). $\int_0^1x\,e^x\,dx$: con $u=x$ y $v'=e^x$, $\bigl[x\,e^x\bigr]_0^1-\int_0^1e^x\,dx=e-(e-1)=1$. Y $\int_1^e\ln x\,dx$: con $u=\ln x$ y $v'=1$, $v=x$, queda $\bigl[x\ln x\bigr]_1^e-\int_1^e1\,dx=e-(e-1)=1$.

### Práctica (en la terminal): El teorema fundamental con SymPy y SciPy

Vas a integrar la velocidad de Sofía, derivar la función área, comparar Barrow con la integral numérica y derivar dos integrales con extremo variable. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `fundamental.py` dentro de `calculo`.

```
"""El teorema fundamental con SymPy y SciPy: el viaje de Sofía.

Uso: python fundamental.py
"""
import sympy as sp
from scipy.integrate import quad

t, x = sp.symbols("t x")
v = 120*t - 30*t**2  # velocidad de Sofía, en km/h

# 1. La función área de v desde 0: la posición
s = sp.integrate(v, (t, 0, x))
print("s(x) =", sp.expand(s))
print("s(4) =", s.subs(x, 4), "km")

# 2. Primera parte: derivar la función área devuelve v
print("s'(x) =", sp.diff(s, x))

# 3. Regla de Barrow contra la integral numérica de QUADPACK
G = sp.integrate(v, t)  # una primitiva, sin constante
barrow = G.subs(t, 4) - G.subs(t, 0)
numerica, error = quad(lambda u: 120*u - 30*u**2, 0, 4)
print("Barrow:", barrow, "  quad:", numerica, "  error estimado:", error)

# 4. Límite superior variable: H(x) = integral de cos t entre 0 y x^2
H = sp.Integral(sp.cos(t), (t, 0, x**2))
print("H'(x) =", sp.diff(H, x))

# 5. Sin primitiva elemental, el teorema igual da la derivada
E = sp.Integral(sp.exp(-t**2), (t, 0, x))
print("E(x) =", E.doit(), "   E'(x) =", sp.diff(E, x))
```

2. Córrelo:

```
# Windows
python fundamental.py

# macOS y Linux
python3 fundamental.py
```

En esta máquina, la salida fue:

```
s(x) = -10*x**3 + 60*x**2
s(4) = 320 km
s'(x) = -30*x**2 + 120*x
Barrow: 320   quad: 320.0   error estimado: 3.552713678800501e-12
H'(x) = 2*x*cos(x**2)
E(x) = sqrt(pi)*erf(x)/2    E'(x) = exp(-x**2)
```

**Qué observar:** la función área de la velocidad es la posición $60x^2-10x^3$, y derivarla devuelve la velocidad (primera parte). Barrow da el entero exacto $320$, mientras `quad` (la biblioteca **QUADPACK**, escrita en Fortran en los años ochenta) da `320.0` con una estimación de su propio error. SymPy deriva $H$ sin calcular la integral, con la regla de la [Proposición 9.5](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-limite-variable), y deriva $E$ aunque su primitiva solo se escriba con la función especial `erf`.

## Newton, Leibniz y la disputa por el cálculo

El problema del área es antiguo: Arquímedes, en el siglo III a. C., encerró el área de un segmento de parábola entre polígonos, con un método que anticipa las sumas superiores e inferiores. El de la tangente tomó forma en el siglo XVII, con Fermat y Descartes. Que los dos problemas fueran inversos lo vieron varios a mediados de ese siglo. James Gregory publicó en 1668 una versión geométrica, e Isaac Barrow, profesor en Cambridge, la incluyó en sus *Lectiones geometricae* de 1670. De él toma su nombre la regla en los textos en español. Pero en esas obras el resultado era un teorema de geometría entre muchos, no un método de cálculo.

Isaac Newton, alumno y sucesor de Barrow en Cambridge, desarrolló entre 1665 y 1666, con la universidad cerrada por la peste, su **método de las fluxiones** (*method of fluxions*): una cantidad que fluye en el tiempo es un **fluente** y su velocidad, la **fluxión**, que escribía con un punto, $\dot x$. Encontrar el fluente a partir de la fluxión era el problema inverso, y Newton lo resolvía con series. Circuló sus resultados en manuscritos, como *De analysi* (1669), pero publicó tarde: el tratado de las fluxiones, escrito en 1671, salió en 1736, después de su muerte. Sus *Principia* (1687) usan sobre todo argumentos geométricos.

Gottfried Wilhelm Leibniz llegó al cálculo por su cuenta en París, entre 1672 y 1676. En un manuscrito de octubre de 1675 introdujo el signo $\int$, una **s larga** de *summa*, para la suma de infinitos rectángulos de ancho infinitesimal, y poco después la $d$ de diferencia. Publicó el cálculo diferencial en 1684, en la revista *Acta Eruditorum*, y el integral en 1686. Su notación hacía visible el teorema fundamental: $\int$ y $d$ se cancelan, como una suma y una diferencia.

*Diagrama: **Una línea de tiempo del teorema fundamental.** Los hitos van en orden y a la misma distancia, no a escala: Arquímedes (siglo III a. C.); Newton y las fluxiones (1665–1666); Gregory (1668) y Barrow (1670); Leibniz y el signo $\int$ (1675) y sus dos publicaciones (1684 y 1686); los *Principia* (1687); el informe de la Royal Society (1712); la publicación de las fluxiones (1736); y el rigor del siglo XIX, con Cauchy (1823) y Riemann (1854).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-9))

La disputa empezó como acusaciones entre seguidores. En 1699 Nicolas Fatio de Duillier insinuó que Leibniz había tomado ideas de Newton, y en 1708 John Keill lo acusó abiertamente de plagio. Leibniz pidió a la Royal Society de Londres que lo juzgara. En 1712 un comité de la Sociedad, cuyo presidente era el propio Newton, publicó un informe, el *Commercium epistolicum*, que daba la prioridad a Newton. Newton redactó buena parte de él. Leibniz murió en 1716 sin que el asunto se cerrara.

Hoy se acepta que los dos descubrieron el cálculo de forma independiente: Newton primero, Leibniz primero en publicar. La notación de Leibniz ganó: $\frac{dy}{dx}$, $\int f\,dx$ y la idea de que $dx$ se puede manipular como una cantidad. Los matemáticos británicos, fieles a los puntos de Newton, se quedaron atrás durante buena parte del siglo XVIII. Y ninguno de los dos tenía una definición precisa de límite ni de integral. Augustin-Louis Cauchy demostró el teorema fundamental para funciones continuas en 1823, con una integral definida como límite de sumas, y Bernhard Riemann dio en 1854 la definición de integral que usa este curso. Las pruebas completas de que toda función continua es integrable están en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

*Diagrama: **Dos notaciones para el mismo cálculo.** En la columna de Newton, la fluxión $\dot x$, el fluente y la segunda fluxión $\ddot x$; en la de Leibniz, $\frac{dx}{dt}$, $\int v\,dt$ y $\frac{d^2x}{dt^2}$. La tercera columna dice dónde vive cada una hoy: el punto de Newton en física y mecánica para derivadas respecto del tiempo; la $d$ y la $\int$ de Leibniz en todo lo demás.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#09-diagrama-10))

## Ejercicios

**Ejercicio 9.1** ★☆☆. Calcula con la regla de Barrow: $\int_1^4\sqrt x\,dx$, $\int_0^{\pi/2}\cos x\,dx$ y $\int_0^1\frac{dx}{1+x^2}$.

**Pista.** Primitivas de la tabla: $x^{3/2}/(3/2)$, $\operatorname{sen}x$ y $\arctan x$.

**Solución.** $\bigl[\tfrac23x^{3/2}\bigr]_1^4=\tfrac23(8-1)=\tfrac{14}3$. $\bigl[\operatorname{sen}x\bigr]_0^{\pi/2}=1$. $\bigl[\arctan x\bigr]_0^1=\tfrac\pi4$.

**Ejercicio 9.2** ★☆☆. Halla $F'(x)$ sin calcular la integral: $F(x)=\int_2^x\sqrt{1+t^3}\,dt$ y $G(x)=\int_x^5\frac{\operatorname{sen}t}{t}\,dt$ (con $x>0$).

**Pista.** Para $G$, cambia el orden de los extremos y el signo.

**Solución.** $F'(x)=\sqrt{1+x^3}$. $G(x)=-\int_5^x\frac{\operatorname{sen}t}{t}\,dt$, así que $G'(x)=-\frac{\operatorname{sen}x}{x}$.

**Ejercicio 9.3** ★☆☆. Sofía sale de Valle Alto con $v(t)=120t-30t^2$. ¿Cuántos kilómetros recorre entre la primera hora y media y la tercera hora? ¿Cuál fue su velocidad media en ese tramo?

**Pista.** Usa $s(t)=60t^2-10t^3$ y resta $s(3)-s(1{,}5)$.

**Solución.** $s(3)=270$ y $s(1{,}5)=135-33{,}75=101{,}25$, así que recorre $168{,}75$ km. En $1{,}5$ horas, la media es $112{,}5$ km/h.

**Ejercicio 9.4** ★★☆. Halla $\frac{d}{dx}\int_{x}^{x^2}e^{t^2}\,dt$.

**Pista.** [Proposición 9.5](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-limite-variable) con $g(x)=x^2$ y $h(x)=x$.

**Solución.** $e^{x^4}\cdot2x-e^{x^2}\cdot1=2x\,e^{x^4}-e^{x^2}$.

**Ejercicio 9.5** ★★☆. Calcula $\int_0^{2}x\sqrt{x^2+5}\,dx$ con un cambio de variable, cambiando los extremos.

**Pista.** $u=x^2+5$, $du=2x\,dx$; los extremos pasan a $5$ y $9$.

**Solución.** $\int_0^2x\sqrt{x^2+5}\,dx=\frac12\int_5^9\sqrt u\,du=\frac12\cdot\frac23\bigl[u^{3/2}\bigr]_5^9=\frac13\bigl(27-5\sqrt5\bigr)\approx5{,}273$.

**Ejercicio 9.6** ★★☆. Calcula $\int_0^\pi x\operatorname{sen}x\,dx$ por partes.

**Pista.** $u=x$, $v'=\operatorname{sen}x$, $v=-\cos x$.

**Solución.** $\bigl[-x\cos x\bigr]_0^\pi+\int_0^\pi\cos x\,dx=\pi+\bigl[\operatorname{sen}x\bigr]_0^\pi=\pi$.

**Ejercicio 9.7** ★★☆. ¿En qué $x\in[0,4]$ tiene $F(x)=\int_0^x(t^2-4t+3)\,dt$ un máximo local y en cuál un mínimo local? Contesta sin calcular $F$.

**Pista.** $F'(x)=x^2-4x+3=(x-1)(x-3)$. Mira dónde cambia de signo, como en el [capítulo 6](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html).

**Solución.** $F'$ es positiva en $[0,1)$, negativa en $(1,3)$ y positiva en $(3,4]$. Entonces $F$ tiene un máximo local en $x=1$ y un mínimo local en $x=3$: el área acumulada deja de crecer cuando la curva pasa por debajo del eje.

**Ejercicio 9.8** ★★★. Sea $f$ continua en $\mathbb{R}$ y $F(x)=\int_0^x(x-t)\,f(t)\,dt$. Demuestra que $F''(x)=f(x)$.

**Pista.** Saca $x$ fuera de la integral: $F(x)=x\int_0^xf(t)\,dt-\int_0^xt\,f(t)\,dt$. Deriva con la regla del producto y el [Teorema 9.3](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html#c09-tfc1).

**Solución.** $F'(x)=\int_0^xf(t)\,dt+x\,f(x)-x\,f(x)=\int_0^xf(t)\,dt$, y por la primera parte $F''(x)=f(x)$. Así, $F$ resuelve $y''=f$ con $y(0)=y'(0)=0$: con $f$ la aceleración de un carro que sale del reposo, $F$ es su posición.

**Ejercicio 9.9** ★★★. Sea $f$ continua en $[a,b]$ con $\int_a^xf=\int_x^bf$ para todo $x\in[a,b]$. Demuestra que $f=0$.

**Pista.** Escribe la condición como $2F(x)=F(b)$, con $F(x)=\int_a^xf$, y deriva.

**Solución.** $\int_x^bf=F(b)-F(x)$, así que la condición es $2F(x)=F(b)$ para todo $x$: $F$ es constante. Derivando, por la primera parte, $2f(x)=0$ en $(a,b)$, y por continuidad también en $a$ y $b$.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Voy a escribir con mis palabras la demostración de la primera parte del teorema fundamental del cálculo (F' = f cuando f es continua). No la reescribas: señala el paso donde uso la continuidad, dime si lo uso bien, y pregúntame qué pasaría en ese paso si f tuviera un salto en el punto.
```

### Prompt para la IA: Ejercicios de extremos variables

```
Dame cinco ejercicios de derivar integrales con extremos que dependen de x, del más fácil al más difícil, con al menos uno donde los dos extremos varían. Espera mi respuesta de cada uno, corrígela y, si me equivoco, muéstrame qué término de la regla de la cadena olvidé.
```

## La idea clave

Integrar una tasa de cambio devuelve el cambio total. La función área $F(x)=\int_a^xf$ es continua siempre, y donde $f$ es continua su derivada es $f$: el odómetro avanza al ritmo que marca el velocímetro. Al revés, si $G'=f$, entonces $\int_a^bf=G(b)-G(a)$: un límite de sumas se calcula con una resta. Las primitivas de $f$ en un intervalo forman una familia que difiere en constantes, y la regla de la cadena y la del producto, leídas al revés, dan el cambio de variable y la integración por partes.

## Pruébate

### Pruébate

- **¿Qué hipótesis pide la primera parte para asegurar $F'(c)=f(c)$?**
  Respuesta: Que $f$ sea integrable y continua en el punto $c$.
- **¿Es continua la función área de un escalón?**
  Respuesta: Sí: toda función área de una $f$ integrable es continua, aunque tenga esquinas donde $f$ salta.
- **¿Cuánto vale $\frac{d}{dx}\int_0^{x^3}\cos t\,dt$?**
  Respuesta: $3x^2\cos(x^3)$.
- **¿Por qué $\int_{-1}^1\frac{dx}{x^2}\ne-2$?**
  Respuesta: Porque $1/x^2$ no es acotada en $[-1,1]$ y $-1/x$ no es primitiva en todo el intervalo: Barrow no se aplica.
- **¿En qué difieren dos primitivas de $f$ en un intervalo?**
  Respuesta: En una constante.
- **Al cambiar la variable en una integral definida, ¿qué pasa con los extremos?**
  Respuesta: Se cambian también: $x=a$ y $x=b$ pasan a $u=g(a)$ y $u=g(b)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Toda función integrable tiene una primitiva? ¿Puede la función signo ser la derivada de alguna función?
   Pista: busca «Darboux theorem derivatives intermediate value property».
2. ¿Qué es la integral de Lebesgue y qué versión del teorema fundamental cumple?
   Pista: busca «Lebesgue differentiation theorem fundamental theorem of calculus».
3. ¿Cómo funciona el integrador que usa `scipy.integrate.quad` y qué es la cuadratura de Gauss-Kronrod?
   Pista: busca «QUADPACK QAGS Gauss-Kronrod».
4. ¿Qué tiene que ver el teorema fundamental con el teorema de Green y el de Stokes?
   Pista: busca «generalized Stokes theorem fundamental theorem of calculus».
5. ¿Cómo se acumula el error al integrar dos veces la aceleración que mide un celular?
   Pista: busca «accelerometer double integration drift».

## Para saber más

### Para saber más

- [Fundamental theorem of calculus](https://en.wikipedia.org/wiki/Fundamental_theorem_of_calculus) · enunciados, demostraciones e historia, en inglés
- [Computing Definite Integrals](https://tutorial.math.lamar.edu/Classes/CalcI/ComputingDefiniteIntegrals.aspx) · cómo se calcula una integral definida con primitivas, con ejemplos, en inglés
- [Leibniz–Newton calculus controversy](https://en.wikipedia.org/wiki/Leibniz%E2%80%93Newton_calculus_controversy) · la disputa, con sus fechas y documentos, en inglés
- [Isaac Barrow en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Barrow/) · el maestro de Newton y sus Lectiones geometricae, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · el integrador numérico de la práctica, en inglés
- [GeoGebra, comando Integral](https://geogebra.github.io/docs/manual/en/commands/Integral/) · la sintaxis que usa la práctica del navegador, en inglés
