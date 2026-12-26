---
titulo: "La derivada y sus reglas"
curso: "Cálculo en una variable"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-calculo/04-derivada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La derivada y sus reglas

*El velocímetro del carro de Sofía marca 90 km/h a la hora de haber salido. ¿Qué significa ese número, si en un instante no se recorre ninguna distancia? La respuesta es un límite: la velocidad media en intervalos cada vez más cortos. Ese límite, la derivada, es a la vez la velocidad de un carro, la pendiente de la recta tangente a una curva y la tasa de cambio de cualquier cantidad que dependa de otra. Este capítulo lo define, muestra que derivar exige continuidad pero no al revés, demuestra las reglas de la suma, el producto, el cociente y la cadena, y deriva con ellas todas las funciones elementales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/04-derivada.html.

El material de Matemática está en proceso de curado: puede tener errores.

## De la secante a la tangente: la derivada como límite

Sofía lleva una hora de viaje. Su posición es $s(t)=60t^2-10t^3$ km, así que en $t=1$ está en el kilómetro $50$ y en $t=2$ en el $160$. En esa segunda hora recorrió $110$ km: su **velocidad media** fue de $110$ km/h. Pero el velocímetro, justo en $t=1$, no marcaba 110. ¿Qué marcaba?

> **Imagínalo así.** Piensa en una fotografía de un carro en la autopista. La foto no dice qué tan rápido iba: en un instante el carro no se mueve. Con dos fotos separadas un segundo sí se puede estimar: distancia entre las fotos dividida entre un segundo. Con dos fotos separadas una milésima de segundo, la estimación es mucho mejor. La velocidad «en un instante» es el valor al que se acercan esas estimaciones cuando el tiempo entre las fotos se achica sin llegar a cero.

Entre $t=1$ y $t=1+h$, la velocidad media es el cociente

$$
\frac{s(1+h)-s(1)}{h}=90+30h-10h^2 .
$$

Con $h=1$ da $110$; con $h=0{,}5$, $102{,}5$; con $h=0{,}1$, $92{,}9$; con $h=0{,}01$, $90{,}299$. Cuando $h\to0$ el cociente tiende a $90$: eso marcaba el velocímetro. La misma cuenta tiene una lectura geométrica: el cociente es la **pendiente de la recta secante** (*secant line*) que pasa por $(1,s(1))$ y $(1+h,s(1+h))$, y al achicar $h$ las secantes giran hasta una posición límite, la **recta tangente** (*tangent line*).

*Diagrama: **Las secantes se vuelven tangente.** Sobre la posición de Sofía, tres secantes salen del punto $P=(1,50)$ hacia $t=2$, $1{,}5$ y $1{,}25$, con pendientes $110$, $102{,}5$ y $96{,}875$. La recta roja es la tangente, de pendiente $90$. La tabla muestra el cociente acercándose a $90$ cuando $h\to0$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-1))

**Definición 4.1** (derivada en un punto). Sea $f$ definida en un intervalo abierto que contiene a $a$. La **derivada** de $f$ en $a$ (*derivative*) es

$$
f'(a)=\lim_{h\to0}\frac{f(a+h)-f(a)}{h},\tag{4.1}
$$

si ese límite existe y es un número real. Entonces se dice que $f$ es **derivable** (*differentiable*) en $a$, y la **recta tangente** a la gráfica en $(a,f(a))$ es $y=f(a)+f'(a)(x-a)$.

El cociente de [(4.1)](https://aaramirez.github.io/mate-calculo/04-derivada.html#eq:c04-derivada) se llama **cociente de diferencias** (*difference quotient*), y con $x=a+h$ se escribe también $\lim_{x\to a}\frac{f(x)-f(a)}{x-a}$. Es una indeterminación $0/0$ de las del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html): numerador y denominador tienden a cero, y la derivada es el número al que tiende su cociente.

*Diagrama: **Anatomía del cociente.** El triángulo entre $(a,f(a))$ y $(a+h,f(a+h))$ tiene catetos $h$ y $f(a+h)-f(a)$; su cociente es la pendiente de la secante, la tasa media de cambio. Cuando $h\to0$, el límite es la pendiente de la tangente. Abajo, las tres notaciones de la derivada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-2))

**Ejemplo 4.2** (la derivada de x²). Con $f(x)=x^2$: $\dfrac{(a+h)^2-a^2}{h}=\dfrac{2ah+h^2}{h}=2a+h\to2a$. Así $f'(a)=2a$: en $a=3$ la tangente tiene pendiente $6$ y es $y=9+6(x-3)$. Contraejemplo, para ver que el límite puede no existir: con $f(x)=|x|$ en $0$, el cociente es $|h|/h$, que vale $1$ si $h>0$ y $-1$ si $h<0$. No hay derivada en $0$.

Si $f$ es derivable en cada punto de un intervalo, $a\mapsto f'(a)$ es una nueva función, la **función derivada** $f'$. Hay tres notaciones en uso: $f'(x)$, la de Lagrange; $\dfrac{df}{dx}$, la de Leibniz, que recuerda el cociente $\Delta f/\Delta x$ del que salió; y $\dot s$, la de Newton, que se usa en física para derivadas respecto del tiempo. Las tres dicen lo mismo, y el capítulo usa la primera y la segunda.

> **Laboratorio interactivo: Acerca el segundo punto de la secante y mira cómo su pendiente se vuelve la de la tangente**
>
> Elige una función y el punto $a$, y achica $h$ con el deslizador (cada paso lo divide entre 2). La recta morada es la secante entre $a$ y $a+h$, y la roja punteada, la tangente. La lectura da el cociente, la derivada y su diferencia. Marca «por la izquierda» para usar $h$ negativo: con $|x|$ en $0$, los dos lados se acercan a valores distintos.
>
> Sube el deslizador de h paso a paso y mira cómo Q se acerca a P. Con |x| y a = 0, compara lo que pasa por la derecha y por la izquierda.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/04-derivada.html#04-lab-1

## Velocidad, aceleración y tasas de cambio

Para Sofía, la derivada de la posición es la velocidad, la lectura del velocímetro:

$$
v(t)=s'(t)=120t-30t^2\ \text{km/h}.
$$

Se obtiene derivando término a término con las reglas de la sección 4, y se comprueba en un punto: $v(1)=90$, lo que dio la tabla. La velocidad vale $0$ al salir y al llegar, y llega a su máximo $v(2)=120$ km/h, el límite de la autopista. La derivada de la velocidad es la **aceleración** (*acceleration*), $a(t)=v'(t)=120-60t$ km/h²: positiva mientras Sofía acelera, negativa cuando frena, cero en $t=2$. Es la **segunda derivada** de la posición, $s''(t)$.

*Diagrama: **Tres instrumentos, una cadena de derivadas.** Arriba, la posición (el odómetro); en el medio, la velocidad (el velocímetro); abajo, la aceleración. La línea punteada en $t=2$ une tres hechos: la velocidad es máxima, la aceleración cambia de signo y la curva de la posición cambia de curvatura.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-3))

Las unidades cuentan la historia: si $s$ está en kilómetros y $t$ en horas, $s'$ está en km/h y $s''$ en km/h². En general, la derivada de $y=f(x)$ es la **tasa de cambio instantánea** (*instantaneous rate of change*) de $y$ respecto de $x$, y se mide en «unidades de $y$ por unidad de $x$». El mismo número aparece con otros nombres en otras disciplinas:

- En economía, si $C(q)$ es el costo de producir $q$ unidades, $C'(q)$ es el **costo marginal** (*marginal cost*): lo que cuesta, aproximadamente, una unidad más.
- En química, la **velocidad de reacción** es la derivada de la concentración respecto del tiempo.
- En biología, $P'(t)$ es la tasa de crecimiento de una población, y $P'(t)/P(t)$ la tasa relativa.
- En un mapa de alturas, la derivada de la altura respecto de la distancia recorrida es la pendiente del camino.

La derivada también da la mejor aproximación lineal: cerca de $a$, $f(a+h)\approx f(a)+f'(a)\,h$. Sofía en $t=1$: $s(1{,}1)\approx50+90\cdot0{,}1=59$ km, y el valor exacto es $59{,}29$. Esa aproximación es la puerta del [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html), y el [capítulo 6](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html) usará el signo de $f'$ y de $f''$ para leer la forma de una gráfica.

> **Laboratorio interactivo: La gráfica de f y la de f′ lado a lado: mueve un punto en una y mira dónde cae en la otra**
>
> Elige una función y arrastra el punto naranja sobre la gráfica de arriba (o usa el deslizador de $x$). Arriba se dibuja la tangente en ese punto; abajo, el punto $(x,f'(x))$ cae sobre la gráfica de la derivada, cuya altura es la pendiente de esa tangente. La lectura dice si $f$ crece, decrece o tiene la tangente horizontal ahí. Con «el viaje», arriba es el odómetro y abajo el velocímetro.
>
> Arrastra el punto naranja sobre la gráfica de la izquierda (o usa el deslizador). La altura del punto de la derecha es la pendiente de la tangente de la izquierda.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/04-derivada.html#04-lab-2

## Derivable implica continua, y el recíproco que falla: |x|

Para que exista la derivada, el numerador $f(a+h)-f(a)$ tiene que ir a cero, porque el denominador lo hace; si no, el cociente explotaría. Eso es justamente la continuidad del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html).

**Teorema 4.3** (derivable implica continua). Si $f$ es derivable en $a$, entonces $f$ es continua en $a$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-derivable-continua).** Para $h\ne0$, $f(a+h)-f(a)=\dfrac{f(a+h)-f(a)}{h}\cdot h$. Cuando $h\to0$ el primer factor tiende a $f'(a)$ y el segundo a $0$; por el álgebra de límites, el producto tiende a $f'(a)\cdot0=0$. Así $\lim_{h\to0}f(a+h)=f(a)$, que es la continuidad en $a$.

∎

El recíproco es falso, y $|x|$ es el ejemplo: es continua en $0$ y no es derivable ahí, porque la pendiente es $-1$ a la izquierda y $1$ a la derecha. La gráfica tiene una **esquina** (*corner*). Hay otras dos maneras de fallar sin dejar de ser continua: una **cúspide** (*cusp*), como $x^{2/3}$ en $0$, donde las pendientes laterales se van a $-\infty$ y a $+\infty$; y una **tangente vertical** (*vertical tangent*), como $\sqrt[3]{x}$ en $0$, donde el cociente $h^{1/3}/h=h^{-2/3}$ crece sin cota. Una función con un salto, como $\lfloor x\rfloor$, ni siquiera es continua, y por el teorema no puede ser derivable.

*Diagrama: **Cuatro maneras de no ser derivable.** Una esquina, $|x|$; una cúspide, $x^{2/3}$; una tangente vertical, $\sqrt[3]{x}$; y un salto, $\lfloor x\rfloor$. Las tres primeras son continuas en $0$: la continuidad no basta para tener tangente.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-4))

*Diagrama: **Dos conjuntos, uno dentro del otro.** Las funciones derivables en $a$ están dentro de las continuas en $a$, y estas dentro de todas. En la franja intermedia viven $|x|$ y $\sqrt[3]{x}$ en $0$; fuera, las funciones con salto.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-5))

Las esquinas pueden ser muchas. En 1872 Weierstrass presentó una función continua en todos los puntos y derivable en ninguno: una suma infinita de cosenos cada vez más rápidos y pequeños, con esquinas en todas partes, a todas las escalas. Hoy esas curvas sirven de modelo para trayectorias muy irregulares, como el movimiento browniano o el precio de una acción.

## Suma, producto y cociente, con su demostración

Calcular cada derivada con el límite sería tan agotador como calcular cada límite con ε y δ. Las reglas permiten derivar sin volver a la definición. Las dos primeras salen del álgebra de límites.

**Proposición 4.4** (constantes, suma y múltiplos). La derivada de una constante es $0$, $(x)'=1$, y si $f$ y $g$ son derivables en $x$ y $c$ es una constante, $(f+g)'=f'+g'$ y $(cf)'=cf'$.

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-lineal).** Para una constante el cociente es $0/h=0$; para $x$ es $h/h=1$. Además, $\dfrac{(f+g)(x+h)-(f+g)(x)}{h}=\dfrac{f(x+h)-f(x)}{h}+\dfrac{g(x+h)-g(x)}{h}$, y el límite de la suma es la suma de los límites. Con $cf$, la constante sale del límite.

∎

El producto no se deriva factor por factor: $(x\cdot x)'=2x$, mientras que $(x)'\cdot(x)'=1$. La razón se ve en un rectángulo de lados $f$ y $g$: si los dos lados crecen, el área gana dos franjas y una esquina.

*Diagrama: **La regla del producto como área.** El rectángulo $f\cdot g$ crece en una franja $\Delta f\cdot g$, otra $f\cdot\Delta g$ y una esquina $\Delta f\cdot\Delta g$. Al dividir por $\Delta x$ y llevar $\Delta x$ a cero, la esquina se apaga y quedan las dos franjas: $f'g+fg'$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-6))

**Teorema 4.5** (regla del producto). Si $f$ y $g$ son derivables en $x$, entonces $fg$ es derivable en $x$ y $(fg)'(x)=f'(x)\,g(x)+f(x)\,g'(x)$.

La idea: sumar y restar $f(x)g(x+h)$ en el numerador separa el cambio de $f$ del cambio de $g$, que son las dos franjas del dibujo.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-producto)**

$$
\frac{f(x+h)g(x+h)-f(x)g(x)}{h}=\frac{f(x+h)-f(x)}{h}\,g(x+h)+f(x)\,\frac{g(x+h)-g(x)}{h}.
$$

Cuando $h\to0$, el primer cociente tiende a $f'(x)$ y el segundo a $g'(x)$. Además $g(x+h)\to g(x)$, porque $g$ es derivable y por tanto continua ([Teorema 4.3](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-derivable-continua)): aquí se usa el teorema de la sección anterior. El álgebra de límites da $f'(x)g(x)+f(x)g'(x)$.

∎

**Proposición 4.6** (potencias naturales). Para todo natural $n\ge1$, $(x^n)'=nx^{n-1}$.

**Demostración · [Proposición 4.6](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-potencia).** Por inducción. Para $n=1$, $(x)'=1$. Si vale para $n$, la [Teorema 4.5](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-producto) da $(x^{n+1})'=(x^n\cdot x)'=nx^{n-1}\cdot x+x^n\cdot1=(n+1)x^n$.

∎

Con la suma y las potencias, todo polinomio se deriva término a término. Así sale la velocidad de Sofía: $(60t^2-10t^3)'=120t-30t^2$.

**Teorema 4.7** (regla del cociente). Si $f$ y $g$ son derivables en $x$ y $g(x)\ne0$, entonces

$$
\left(\frac fg\right)'(x)=\frac{f'(x)\,g(x)-f(x)\,g'(x)}{g(x)^2}.\tag{4.2}
$$

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-cociente).** Primero el caso $f=1$. Como $g$ es continua en $x$ y $g(x)\ne0$, $g(x+h)\ne0$ para $h$ pequeño (la conservación del signo del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)), y

$$
\frac{1}{h}\left(\frac1{g(x+h)}-\frac1{g(x)}\right)=-\frac{g(x+h)-g(x)}{h}\cdot\frac{1}{g(x+h)\,g(x)}\ \longrightarrow\ -\frac{g'(x)}{g(x)^2}.
$$

En general, $f/g=f\cdot(1/g)$, y la [Teorema 4.5](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-producto) da $\dfrac{f'}{g}-\dfrac{fg'}{g^2}=\dfrac{f'g-fg'}{g^2}$.

∎

Con el cociente, $(x^{-n})'=(1/x^n)'=-nx^{n-1}/x^{2n}=-nx^{-n-1}$: la regla de las potencias vale también para exponentes enteros negativos. Por ejemplo, $\left(\dfrac{x^2+1}{x-1}\right)'=\dfrac{2x(x-1)-(x^2+1)}{(x-1)^2}=\dfrac{x^2-2x-1}{(x-1)^2}$.

> **Laboratorio interactivo: Estira los lados de un rectángulo de lados f y g y mira las dos franjas f′g y fg′ que forman la regla del producto**
>
> Elige el par de funciones, el punto $x$ y el incremento $\Delta x$. El rectángulo azul tiene lados $f(x)$ y $g(x)$; al pasar a $x+\Delta x$ crecen las dos franjas y la esquina. La lectura compara el cambio real del área con $f'g\,\Delta x+fg'\,\Delta x$ y muestra cuánto pesa la esquina: al achicar $\Delta x$ la esquina se vuelve despreciable frente a las franjas.
>
> Achica Δx y mira la esquina naranja: se encoge mucho más rápido que las franjas. Por eso desaparece de la derivada.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/04-derivada.html#04-lab-3

## La regla de la cadena

Si Sofía gasta $0{,}08$ litros de combustible por kilómetro y avanza a $90$ km/h, gasta $0{,}08\cdot90=7{,}2$ litros por hora. Las tasas se multiplican: litros por kilómetro, por kilómetros por hora, da litros por hora. Cuando una cantidad depende de otra que a su vez depende de una tercera, la derivada de la composición es el producto de las derivadas.

*Diagrama: **Engranajes en cadena.** Si $u$ gira 3 veces por cada vuelta de $x$ y $y$ gira 2 veces por cada vuelta de $u$, $y$ gira 6 veces por cada vuelta de $x$. Abajo, el mismo esquema con $y=\operatorname{sen}(x^2)$: la derivada es $\cos(x^2)\cdot2x$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-7))

**Teorema 4.8** (regla de la cadena). Si $g$ es derivable en $x$ y $f$ es derivable en $g(x)$, entonces $f\circ g$ es derivable en $x$ y

$$
(f\circ g)'(x)=f'\bigl(g(x)\bigr)\cdot g'(x).\tag{4.3}
$$

En la notación de Leibniz, con $u=g(x)$ y $y=f(u)$: $\dfrac{dy}{dx}=\dfrac{dy}{du}\cdot\dfrac{du}{dx}$.

La idea parece una simplificación de fracciones, $\frac{\Delta y}{\Delta x}=\frac{\Delta y}{\Delta u}\cdot\frac{\Delta u}{\Delta x}$, pero tiene una trampa: $\Delta u=g(x+h)-g(x)$ puede valer $0$ para valores de $h$ arbitrariamente pequeños (con $g$ constante, por ejemplo), y no se puede dividir entre él. La demostración esquiva el problema con una función auxiliar que es el cociente cuando se puede dividir y la derivada cuando no.

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-cadena).** Sea $b=g(x)$. Se define $\varphi(k)=\dfrac{f(b+k)-f(b)}{k}$ si $k\ne0$ y $\varphi(0)=f'(b)$. Como $f$ es derivable en $b$, $\varphi$ es continua en $0$, y para **todo** $k$, incluido $k=0$,

$$
f(b+k)-f(b)=\varphi(k)\,k.
$$

Se toma $k=g(x+h)-g(x)$, de modo que $b+k=g(x+h)$:

$$
\frac{f(g(x+h))-f(g(x))}{h}=\varphi\bigl(g(x+h)-g(x)\bigr)\cdot\frac{g(x+h)-g(x)}{h}.
$$

Cuando $h\to0$, $g(x+h)-g(x)\to0$ porque $g$ es continua en $x$, y como $\varphi$ es continua en $0$, el primer factor tiende a $\varphi(0)=f'(g(x))$ (la composición de continuas del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)). El segundo factor tiende a $g'(x)$.

∎

**Ejemplo 4.9** (tres cadenas). **(a)** $(x^2+1)^{10}$: con $u=x^2+1$, la derivada es $10u^9\cdot2x=20x(x^2+1)^9$, sin desarrollar el binomio. **(b)** $\sqrt{1+x^2}$: $\dfrac{1}{2\sqrt{u}}\cdot2x=\dfrac{x}{\sqrt{1+x^2}}$ (la derivada de $\sqrt u$ sale en la sección siguiente). **(c)** Una cadena de tres eslabones: $\operatorname{sen}^2(3x)=\bigl(\operatorname{sen}(3x)\bigr)^2$ tiene derivada $2\operatorname{sen}(3x)\cdot\cos(3x)\cdot3$.

> **Laboratorio interactivo: Engranajes de la regla de la cadena: cambia la velocidad de cada rueda y mira multiplicarse las tasas de cambio**
>
> Mueve las dos razones de giro, $du/dx$ y $dy/du$ (un valor negativo invierte el sentido), y gira la rueda $x$ con el deslizador o con «Girar». Los contadores muestran cuántas vueltas dio cada rueda. La lectura verifica que las vueltas de $y$ son siempre el producto $\frac{dy}{du}\cdot\frac{du}{dx}$ por las de $x$, y traduce el ejemplo a una función: $y=f(g(x))$ con $g(x)=k_1x$ y $f(u)=k_2u$.
>
> Gira la rueda x con el deslizador o con «Girar». Pon una razón negativa y la rueda siguiente gira al revés; pon 0 y se detiene, y con ella todo lo que sigue.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/04-derivada.html#04-lab-4

> **En la práctica.** **La regla de la cadena entrena las redes neuronales.** Una red neuronal es una composición de muchas funciones simples, capa tras capa, y entrenarla es ajustar sus parámetros para bajar un error. Para eso hace falta la derivada del error respecto de cada parámetro, y la regla de la cadena la da como un producto de derivadas locales. La **diferenciación automática** (*automatic differentiation*) de PyTorch (`torch.autograd`) y de JAX (`jax.grad`) registra cada operación que hace el programa y aplica [(4.3)](https://aaramirez.github.io/mate-calculo/04-derivada.html#eq:c04-cadena) de la salida hacia la entrada: es la **retropropagación** (*backpropagation*). No es derivación simbólica como la de SymPy ni aproximación por diferencias como la de NumPy: es la regla de la cadena ejecutada número a número, exacta salvo el redondeo.

## Derivada de la inversa y de las funciones exponencial, logarítmica y trigonométricas

Faltan las funciones que no son polinomios ni cocientes. Las trigonométricas salen de los límites notables del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html): $\lim_{h\to0}\frac{\operatorname{sen}h}{h}=1$ y, de ahí, $\lim_{h\to0}\frac{\cos h-1}{h}=0$, porque $\frac{\cos h-1}{h}=-\frac{\operatorname{sen}h}{h}\cdot\frac{\operatorname{sen}h}{\cos h+1}\to-1\cdot\frac02=0$.

**Proposición 4.10** (derivadas del seno y el coseno). $(\operatorname{sen}x)'=\cos x$ y $(\cos x)'=-\operatorname{sen}x$.

**Demostración · [Proposición 4.10](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-seno).** Por la fórmula del seno de una suma,

$$
\frac{\operatorname{sen}(x+h)-\operatorname{sen}x}{h}=\operatorname{sen}x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\operatorname{sen}h}{h}\ \longrightarrow\ \operatorname{sen}x\cdot0+\cos x\cdot1 .
$$

Para el coseno, $\cos x=\operatorname{sen}(x+\pi/2)$ y la regla de la cadena dan $\cos(x+\pi/2)=-\operatorname{sen}x$.

∎

*Diagrama: **La pendiente del seno dibuja el coseno.** Arriba, $\operatorname{sen}x$ con sus tangentes en nueve puntos; abajo, la pendiente de cada tangente como altura. Los puntos caen sobre $\cos x$: pendiente $1$ en $0$, cero en las cimas y los valles, $-1$ en $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-8))

Con el cociente salen las demás: $(\tan x)'=\left(\dfrac{\operatorname{sen}x}{\cos x}\right)'=\dfrac{\cos^2x+\operatorname{sen}^2x}{\cos^2x}=\dfrac{1}{\cos^2x}$. Las fórmulas valen con $x$ en radianes; en grados aparecería un factor $\pi/180$, y esa es la razón de que el cálculo use radianes.

Para la exponencial, el [capítulo 8 de Funciones](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html) adelantó que $e$ es la base cuya curva sale de $(0,1)$ con pendiente 1. Aquí eso se demuestra.

**Proposición 4.11** (la exponencial es su propia derivada). $\lim_{h\to0}\dfrac{e^h-1}{h}=1$, y en consecuencia $(e^x)'=e^x$.

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-exp).** Sea $u=e^h-1$, de modo que $h=\ln(1+u)$ y $u\to0$ cuando $h\to0$ (por la continuidad de la exponencial). Entonces

$$
\frac{e^h-1}{h}=\frac{u}{\ln(1+u)}=\frac{1}{\ln\bigl((1+u)^{1/u}\bigr)}\ \longrightarrow\ \frac{1}{\ln e}=1,
$$

usando el límite notable $(1+u)^{1/u}\to e$ del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html) y la continuidad del logaritmo. Así, $\dfrac{e^{x+h}-e^x}{h}=e^x\cdot\dfrac{e^h-1}{h}\to e^x$.

∎

El logaritmo es la inversa de la exponencial, y para inversas hay una regla general que se ve en un espejo: al reflejar la gráfica en $y=x$, el triángulo de la pendiente intercambia sus catetos, y la pendiente se invierte.

*Diagrama: **El espejo invierte la pendiente.** La tangente a $e^x$ en $(1,e)$ tiene pendiente $e$; su reflejo, la tangente a $\ln x$ en $(e,1)$, tiene pendiente $1/e$. A la derecha, la regla de la inversa y tres de sus consecuencias.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-9))

**Teorema 4.12** (derivada de la inversa). Sea $f$ continua y estrictamente monótona en un intervalo abierto, derivable en $x_0$ con $f'(x_0)\ne0$, y sea $y_0=f(x_0)$. Entonces la inversa $f^{-1}$ es derivable en $y_0$ y

$$
(f^{-1})'(y_0)=\frac{1}{f'(x_0)}=\frac{1}{f'\bigl(f^{-1}(y_0)\bigr)}.
$$

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-inversa).** La inversa de una función continua y estrictamente monótona en un intervalo es continua (la composición e inversa están en el [capítulo 4 de Funciones](https://aaramirez.github.io/mate-funciones/04-composicion-e-inversa.html); la continuidad de la inversa, en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)). Para $y\ne y_0$, sea $x=f^{-1}(y)$; como $f^{-1}$ es inyectiva, $x\ne x_0$, y

$$
\frac{f^{-1}(y)-f^{-1}(y_0)}{y-y_0}=\frac{x-x_0}{f(x)-f(x_0)}=\frac{1}{\dfrac{f(x)-f(x_0)}{x-x_0}}.
$$

Cuando $y\to y_0$, la continuidad de $f^{-1}$ da $x\to x_0$, el cociente de abajo tiende a $f'(x_0)\ne0$ y el total, a $1/f'(x_0)$.

∎

**Corolario 4.13** (logaritmo, potencias y trigonométricas inversas). **(a)** $(\ln x)'=\dfrac1x$ para $x>0$. **(b)** $(a^x)'=a^x\ln a$ para $a>0$. **(c)** $(x^r)'=rx^{r-1}$ para $x>0$ y $r$ real. **(d)** $(\operatorname{arcsen} x)'=\dfrac{1}{\sqrt{1-x^2}}$ y $(\arctan x)'=\dfrac{1}{1+x^2}$.

**Demostración · [Corolario 4.13](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-elementales).** (a) Con $f(x)=e^x$ e $y=e^x$: $(\ln y)'=1/e^x=1/y$. (b) $a^x=e^{x\ln a}$ y la regla de la cadena. (c) $x^r=e^{r\ln x}$, así que $(x^r)'=e^{r\ln x}\cdot\dfrac rx=x^r\cdot\dfrac rx=rx^{r-1}$. (d) Si $y=\operatorname{sen}x$ con $x\in(-\pi/2,\pi/2)$, $(\operatorname{arcsen} y)'=\dfrac1{\cos x}=\dfrac{1}{\sqrt{1-y^2}}$, porque ahí $\cos x>0$. Si $y=\tan x$, $(\arctan y)'=\cos^2x=\dfrac{1}{1+\tan^2x}=\dfrac{1}{1+y^2}$.

∎

Las trigonométricas inversas están en el [capítulo 10 de Funciones](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html). La tabla resume lo que el capítulo demostró; con ella y las cuatro reglas se deriva cualquier función elemental.

| $f(x)$ | $f'(x)$ | de dónde sale |
|---|---|---|
| $x^r$ | $rx^{r-1}$ | producto, cociente y [Corolario 4.13](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-elementales) |
| $e^x$ | $e^x$ | [Proposición 4.11](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-exp) |
| $a^x$ | $a^x\ln a$ | cadena |
| $\ln x$ | $1/x$ | inversa de $e^x$ |
| $\operatorname{sen}x$, $\cos x$ | $\cos x$, $-\operatorname{sen}x$ | [Proposición 4.10](https://aaramirez.github.io/mate-calculo/04-derivada.html#c04-seno) |
| $\tan x$ | $1/\cos^2x$ | cociente |
| $\operatorname{arcsen} x$, $\arctan x$ | $1/\sqrt{1-x^2}$, $1/(1+x^2)$ | inversa |

### Práctica (en la terminal): Derivadas con SymPy y con NumPy, y el paso que se vuelve demasiado pequeño

Vas a derivar funciones del capítulo con `sympy.diff` y a comparar con la derivada numérica de `numpy.gradient`, que usa el cociente centrado $\frac{f(x+h)-f(x-h)}{2h}$, para pasos $h$ cada vez más pequeños. Usa la carpeta `calculo` y su entorno; si no la tienes, créala con los comandos de la práctica del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html).

```
# Windows
cd $HOME\calculo
.venv\Scripts\activate

# macOS y Linux
cd ~/calculo
source .venv/bin/activate
```

1. Guarda este programa como `derivadas.py` dentro de `calculo`.

```
"""Derivada simbólica (SymPy) contra derivada numérica (numpy.gradient).

Uso: python derivadas.py
"""
import numpy as np
import sympy as sp

x = sp.symbols("x")
funciones = {
    "60x^2 - 10x^3": 60 * x**2 - 10 * x**3,
    "sen(x^2)": sp.sin(x**2),
    "x e^x": x * sp.exp(x),
    "ln(x)/x": sp.log(x) / x,
    "arctan(x)": sp.atan(x),
}

print("Derivadas exactas con sympy.diff:")
for nombre, f in funciones.items():
    print(f"  ({nombre})' = {sp.simplify(sp.diff(f, x))}")

# La derivada numérica en x = 1 con pasos h cada vez más pequeños
f = funciones["sen(x^2)"]
exacta = float(sp.diff(f, x).subs(x, 1))
f_num = sp.lambdify(x, f, "numpy")
print(f"\nsen(x^2) en x = 1: derivada exacta = {exacta:.12f}")
print("      h        numpy.gradient      error")
for k in range(1, 14):
    h = 10.0**(-k)
    malla = np.array([1 - h, 1, 1 + h])
    aprox = np.gradient(f_num(malla), h)[1]  # diferencia centrada en el punto del medio
    print(f"  1e-{k:02d}   {aprox:.12f}   {abs(aprox - exacta):.1e}")
```

2. Córrelo:

```
# Windows
python derivadas.py

# macOS y Linux
python3 derivadas.py
```

En esta máquina, la salida fue:

```
Derivadas exactas con sympy.diff:
  (60x^2 - 10x^3)' = 30*x*(4 - x)
  (sen(x^2))' = 2*x*cos(x**2)
  (x e^x)' = (x + 1)*exp(x)
  (ln(x)/x)' = (1 - log(x))/x**2
  (arctan(x))' = 1/(x**2 + 1)

sen(x^2) en x = 1: derivada exacta = 1.080604611736
      h        numpy.gradient      error
  1e-01   1.056644135916   2.4e-02
  1e-02   1.080364284490   2.4e-04
  1e-03   1.080602208392   2.4e-06
  1e-04   1.080604587702   2.4e-08
  1e-05   1.080604611498   2.4e-10
  1e-06   1.080604611736   7.7e-14
  1e-07   1.080604611903   1.7e-10
  1e-08   1.080604611348   3.9e-10
  1e-09   1.080604661308   5.0e-08
  1e-10   1.080604494774   1.2e-07
  1e-11   1.080602274328   2.3e-06
  1e-12   1.080635581019   3.1e-05
  1e-13   1.080802114473   2.0e-04
```

**Qué observar:** SymPy devuelve las derivadas exactas que da la tabla (la de Sofía, factorizada, es $30x(4-x)=120x-30x^2$). En la derivada numérica, al dividir $h$ entre 10 el error se divide entre 100 mientras $h\ge10^{-5}$: el cociente centrado se equivoca como $h^2$. Desde $h\approx10^{-6}$ el error **crece** otra vez: $f(x+h)$ y $f(x-h)$ son casi iguales y su resta pierde las cifras que la computadora guarda (unas 16), y esa pérdida se divide entre un $h$ diminuto. Un paso demasiado pequeño es peor que uno moderado.

## Derivación implícita y tasas relacionadas

La circunferencia $x^2+y^2=25$ no es la gráfica de una función, pero cerca de $(3,4)$ es la gráfica de la rama $y=\sqrt{25-x^2}$, y tiene tangente. No hace falta despejar para hallarla: basta derivar los dos lados de la ecuación pensando que $y$ es una función de $x$, y usar la regla de la cadena en cada término que contiene a $y$. Es la **derivación implícita** (*implicit differentiation*).

**Ejemplo 4.14** (la tangente a una circunferencia). Derivando $x^2+y^2=25$ respecto de $x$: $2x+2y\,y'=0$, así que $y'=-\dfrac{x}{y}$ donde $y\ne0$. En $(3,4)$ la pendiente es $-\tfrac34$, y la tangente es $y=4-\tfrac34(x-3)$. Se comprueba con la rama despejada: $\bigl(\sqrt{25-x^2}\bigr)'=\dfrac{-x}{\sqrt{25-x^2}}$, que en $3$ vale $-3/4$. La tangente es perpendicular al radio, de pendiente $4/3$, como dice la geometría.

**Ejemplo 4.15** (una curva que no se despeja). La curva $x^3+y^3=6xy$ (el **folium de Descartes**, *folium of Descartes*) pasa por $(3,3)$, y despejar $y$ sería resolver una cúbica. Derivando: $3x^2+3y^2y'=6y+6xy'$, de donde $y'=\dfrac{2y-x^2}{y^2-2x}$. En $(3,3)$, $y'=\dfrac{6-9}{9-6}=-1$.

Cuando las dos variables dependen del tiempo, derivar implícitamente respecto de $t$ relaciona sus velocidades. Son las **tasas relacionadas** (*related rates*): se conoce la rapidez con que cambia una cantidad y se pide la de otra, ligada a la primera por una ecuación.

**Ejemplo 4.16** (la escalera que resbala). Una escalera de $5$ m está apoyada en una pared. Su pie resbala alejándose a $0{,}5$ m/s. ¿Con qué rapidez baja la punta cuando el pie está a $3$ m de la pared? Si $x(t)$ es la distancia del pie a la pared y $y(t)$ la altura de la punta, en todo instante $x^2+y^2=25$. Derivando respecto de $t$: $2x\,\dfrac{dx}{dt}+2y\,\dfrac{dy}{dt}=0$, así que

$$
\frac{dy}{dt}=-\frac{x}{y}\,\frac{dx}{dt}.\tag{4.4}
$$

Con $x=3$, $y=4$ y $dx/dt=0{,}5$: $dy/dt=-0{,}375$ m/s. La punta baja a $37{,}5$ cm/s mientras el pie avanza a $50$.

*Diagrama: **La escalera que resbala.** El pie a $3$ m de la pared se aleja a $0{,}5$ m/s; la punta, a $4$ m del suelo, baja. A la derecha, los cuatro pasos de toda tasa relacionada: escribir la relación, derivar respecto del tiempo, despejar y sustituir los valores del instante.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/04-derivada.html#04-diagrama-10))

La fórmula [(4.4)](https://aaramirez.github.io/mate-calculo/04-derivada.html#eq:c04-escalera) guarda una sorpresa: cuando la punta llega cerca del suelo, $y\to0$ y la velocidad de bajada crece sin cota. Con el pie a $4{,}8$ m, la punta está a $1{,}4$ m y baja a $1{,}71$ m/s. El modelo deja de describir la realidad antes de eso, porque la escalera se despega de la pared, pero muestra qué dice la derivada: un pequeño movimiento del pie produce un movimiento grande de la punta cuando la escalera está casi acostada.

> **Laboratorio interactivo: La escalera que resbala: desliza el pie por el suelo y mira, en vivo, la velocidad con que baja la punta por la pared**
>
> Mueve la longitud de la escalera, la posición del pie y su velocidad, o pulsa «Animar» para que el pie se deslice solo. Las flechas son las velocidades del pie y de la punta, a escala. La gráfica de abajo muestra la rapidez de la punta según la posición del pie, con el instante actual marcado. La lectura aplica [(4.4)](https://aaramirez.github.io/mate-calculo/04-derivada.html#eq:c04-escalera) con los valores del momento.
>
> Mueve el pie despacio hacia la derecha y mira la flecha de la punta: al principio es más corta que la del pie y al final, mucho más larga.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/04-derivada.html#04-lab-5

El método de cuatro pasos sirve para cualquier problema de este tipo: un globo que se infla (el volumen $V=\frac43\pi r^3$ liga la tasa de aire que entra con la del radio), un tanque cónico que se llena, la sombra de una persona que camina bajo un farol, o la distancia entre Sofía y una cámara de velocidad situada a un lado de la autopista.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Calcula con la definición [(4.1)](https://aaramirez.github.io/mate-calculo/04-derivada.html#eq:c04-derivada) la derivada de $f(x)=3x^2-x$ en $a=2$, y escribe la recta tangente ahí.

**Pista.** Desarrolla $f(2+h)-f(2)$ y simplifica la $h$ antes de tomar el límite.

**Solución.** $f(2+h)-f(2)=3(4+4h+h^2)-(2+h)-10=11h+3h^2$. El cociente es $11+3h\to11$. Como $f(2)=10$, la tangente es $y=10+11(x-2)$.

**Ejercicio 4.2** ★☆☆. Deriva: **(a)** $x^5-4x^3+\dfrac2x$; **(b)** $x^2e^x$; **(c)** $\dfrac{\operatorname{sen}x}{x}$; **(d)** $\ln(x^2+1)$.

**Pista.** (b) producto, (c) cociente, (d) cadena con $u=x^2+1$.

**Solución.** (a) $5x^4-12x^2-\dfrac{2}{x^2}$. (b) $2xe^x+x^2e^x=xe^x(x+2)$. (c) $\dfrac{x\cos x-\operatorname{sen}x}{x^2}$. (d) $\dfrac{2x}{x^2+1}$.

**Ejercicio 4.3** ★☆☆. Para el viaje de Sofía, calcula la velocidad y la aceleración en $t=0{,}5$, $t=2$ y $t=3{,}5$, y di en cuáles acelera y en cuáles frena.

**Pista.** $v(t)=120t-30t^2$ y $a(t)=120-60t$.

**Solución.** $v(0{,}5)=52{,}5$ km/h y $a(0{,}5)=90$ km/h²: acelera. $v(2)=120$ y $a(2)=0$: velocidad máxima. $v(3{,}5)=52{,}5$ y $a(3{,}5)=-90$: frena. Las velocidades en $0{,}5$ y $3{,}5$ son iguales por la simetría de $v$ alrededor de $t=2$.

**Ejercicio 4.4** ★★☆. Deriva con la regla de la cadena: **(a)** $e^{-x^2}$; **(b)** $\cos^3(2x)$; **(c)** $\sqrt{\operatorname{sen}x}$ donde $\operatorname{sen}x>0$; **(d)** $\arctan(e^x)$.

**Pista.** Identifica la función de afuera y la de adentro; en (b) hay tres eslabones.

**Solución.** (a) $-2xe^{-x^2}$. (b) $3\cos^2(2x)\cdot(-\operatorname{sen}(2x))\cdot2=-6\cos^2(2x)\operatorname{sen}(2x)$. (c) $\dfrac{\cos x}{2\sqrt{\operatorname{sen}x}}$. (d) $\dfrac{e^x}{1+e^{2x}}$.

**Ejercicio 4.5** ★★☆. Muestra que $f(x)=x|x|$ es derivable en $0$ y calcula $f'(0)$. ¿Es derivable $g(x)=|x|$ en $0$? Explica la diferencia.

**Pista.** Calcula el cociente $f(h)/h$ con la definición.

**Solución.** $\dfrac{f(h)-f(0)}{h}=\dfrac{h|h|}{h}=|h|\to0$, así que $f'(0)=0$. En cambio $|h|/h$ vale $\pm1$ y no tiene límite. El factor $x$ «aplana» la esquina: $x|x|$ vale $x^2$ a la derecha y $-x^2$ a la izquierda, dos parábolas con tangente horizontal en $0$.

**Ejercicio 4.6** ★★☆. Halla la pendiente de la tangente a la elipse $\dfrac{x^2}{4}+y^2=1$ en el punto $\bigl(1,\tfrac{\sqrt3}{2}\bigr)$.

**Pista.** Deriva implícitamente: $\dfrac{x}{2}+2y\,y'=0$.

**Solución.** $y'=-\dfrac{x}{4y}$. En el punto, $y'=-\dfrac{1}{4\cdot\sqrt3/2}=-\dfrac{1}{2\sqrt3}\approx-0{,}289$.

**Ejercicio 4.7** ★★☆. Un globo esférico se infla a razón de $100$ cm³/s. ¿Con qué rapidez crece el radio cuando mide $10$ cm?

**Pista.** $V=\frac43\pi r^3$; deriva respecto de $t$.

**Solución.** $\dfrac{dV}{dt}=4\pi r^2\dfrac{dr}{dt}$, así que $\dfrac{dr}{dt}=\dfrac{100}{4\pi\cdot100}=\dfrac{1}{4\pi}\approx0{,}080$ cm/s.

**Ejercicio 4.8** ★★★. Una cámara de velocidad está a $0{,}5$ km de la autopista, frente al kilómetro $160$. Cuando Sofía pasa por el kilómetro $160$, ¿con qué rapidez cambia su distancia a la cámara? ¿Y $6$ minutos antes, en $t=1{,}9$?

**Pista.** Si $x=s(t)-160$, la distancia es $D=\sqrt{x^2+0{,}25}$, y $\dfrac{dD}{dt}=\dfrac{x}{D}\,\dfrac{dx}{dt}$.

**Solución.** En $t=2$, $x=0$ y $dD/dt=0$: en ese instante Sofía no se acerca ni se aleja de la cámara, aunque vaya a $120$ km/h. En $t=1{,}9$: $s(1{,}9)=216{,}6-68{,}59=148{,}01$, $x=-11{,}99$, $D\approx12{,}0$, y $v(1{,}9)=119{,}7$; así $dD/dt\approx\frac{-11{,}99}{12{,}0}\cdot119{,}7\approx-119{,}6$ km/h: se acerca casi a su propia velocidad.

**Ejercicio 4.9** ★★★. Sea $f(x)=x^2\operatorname{sen}(1/x)$ si $x\ne0$ y $f(0)=0$. Muestra que $f$ es derivable en $0$ con $f'(0)=0$, pero que $f'$ no es continua en $0$.

**Pista.** Para $f'(0)$ usa la definición y la cota $|\operatorname{sen}|\le1$. Para $x\ne0$, deriva con las reglas y mira qué hace $f'(x)$ cerca de $0$.

**Solución.** $\left|\dfrac{f(h)}{h}\right|=|h\operatorname{sen}(1/h)|\le|h|\to0$, así que $f'(0)=0$. Para $x\ne0$, $f'(x)=2x\operatorname{sen}(1/x)-\cos(1/x)$. El primer término tiende a $0$, pero $\cos(1/x)$ oscila entre $-1$ y $1$, así que $f'(x)$ no tiene límite en $0$. La derivada existe en todas partes y no es continua.

## Con la IA

### Prompt para la IA: Entrena la regla de la cadena

```
Dame diez funciones para derivar, de menos a más difíciles, que combinen producto, cociente y cadena con funciones exponenciales, logarítmicas y trigonométricas. Espera mi respuesta en cada una; si me equivoco, no me des la solución: dime en qué eslabón de la cadena me perdí y pídeme que lo intente de nuevo.
```

### Prompt para la IA: Plantea tasas relacionadas conmigo

```
Propón un problema de tasas relacionadas con una situación cotidiana. Pídeme primero la ecuación que liga las variables, después su derivada respecto del tiempo y por último el valor numérico. Revisa cada paso antes de pasar al siguiente y explícame cualquier error de unidades.
```

## La idea clave

La derivada $f'(a)$ es el límite de las pendientes de las secantes: la pendiente de la tangente, la velocidad que marca el velocímetro, la tasa de cambio instantánea de cualquier cantidad. Derivable implica continua, pero una curva continua puede tener esquinas, cúspides o tangentes verticales. Las reglas de la suma, el producto, el cociente y la cadena, todas demostradas con límites, junto con las derivadas del seno, de la exponencial y la regla de la inversa, permiten derivar cualquier función elemental, y la derivación implícita extiende el método a curvas que no se despejan y a cantidades que cambian juntas. La derivada es el límite de las pendientes de las secantes: la mejor recta que aproxima la curva en un punto.

## Pruébate

### Pruébate

- **¿Qué es geométricamente el cociente $\frac{f(a+h)-f(a)}{h}$?**
  Respuesta: La pendiente de la secante entre $(a,f(a))$ y $(a+h,f(a+h))$: la tasa media de cambio.
- **¿Qué marca el velocímetro de Sofía en $t=1$?**
  Respuesta: $s'(1)=90$ km/h.
- **¿Una función continua es siempre derivable?**
  Respuesta: No: $|x|$ es continua en $0$ y no es derivable ahí. Al revés sí: derivable implica continua.
- **¿Por qué $(fg)'\ne f'g'$?**
  Respuesta: Porque el área de un rectángulo crece en dos franjas, $f'g$ y $fg'$; el producto de las derivadas no aparece.
- **¿Cuál es la derivada de $e^{3x}$?**
  Respuesta: $3e^{3x}$, por la regla de la cadena.
- **Si la escalera de 5 m tiene el pie a 4 m y se aleja a 1 m/s, ¿a qué velocidad baja la punta?**
  Respuesta: $dy/dt=-(4/3)\cdot1\approx-1{,}33$ m/s.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo es la función de Weierstrass, continua en todas partes y derivable en ninguna, y por qué se la consideró un «monstruo»?
   Pista: busca «Weierstrass function nowhere differentiable».
2. ¿Qué diferencia hay entre el modo directo y el modo inverso de la diferenciación automática, y por qué las redes neuronales usan el inverso?
   Pista: busca «forward mode vs reverse mode automatic differentiation».
3. ¿Qué es la derivada con paso complejo y por qué evita el problema del paso demasiado pequeño?
   Pista: busca «complex step differentiation».
4. ¿Cómo llegaron Newton y Leibniz a la derivada por caminos distintos, y qué fueron las «fluxiones»?
   Pista: busca «Newton fluxions Leibniz differentials history».
5. ¿Qué dice el teorema de Darboux sobre los valores que puede tomar una derivada, aunque no sea continua?
   Pista: busca «Darboux theorem derivative intermediate value».

## Para saber más

### Para saber más

- [The definition of the derivative (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/DefnOfDerivative.aspx) · la definición con ejemplos resueltos, en inglés
- [Chain rule (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/ChainRule.aspx) · la regla de la cadena con muchos ejemplos, en inglés
- [Essence of calculus (3Blue1Brown)](https://www.3blue1brown.com/topics/calculus) · videos con la intuición geométrica de la derivada y sus reglas, en inglés
- [SymPy: derivatives](https://docs.sympy.org/latest/tutorials/intro-tutorial/calculus.html) · diff y el cálculo simbólico de la práctica, en inglés
- [numpy.gradient](https://numpy.org/doc/stable/reference/generated/numpy.gradient.html) · la derivada numérica de la práctica, en inglés
- [Automatic differentiation in PyTorch](https://docs.pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html) · la regla de la cadena ejecutada por una biblioteca de aprendizaje automático, en inglés
