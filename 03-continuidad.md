---
titulo: "Continuidad y sus grandes teoremas"
curso: "Cálculo en una variable"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-calculo/03-continuidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Continuidad y sus grandes teoremas

*El odómetro del carro de Sofía nunca salta: para pasar del kilómetro 100 al 200 tiene que marcar cada número que hay en medio. Esa propiedad tan obvia tiene nombre, continuidad, y tiene consecuencias que no son obvias: garantiza que una ecuación tiene solución sin resolverla, convierte esa garantía en un algoritmo que encuentra la raíz cifra por cifra y asegura que una función en un intervalo cerrado alcanza su máximo. Este capítulo define la continuidad con el límite del capítulo anterior, clasifica las maneras de romperla y demuestra los teoremas de Bolzano y del valor intermedio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/03-continuidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Continuidad en un punto y en un intervalo

Sofía sale de Valle Alto a las 0 horas y llega a Puerto Azul, a 320 km, a las 4. Su posición es $s(t)=60t^2-10t^3$. Nadie le pregunta si en algún momento estuvo en el kilómetro 160: es evidente que sí, porque el carro no se teletransporta. Lo que hace evidente la respuesta es que la posición cambia poco cuando el tiempo cambia poco. Eso es la continuidad.

> **Imagínalo así.** Piensa en dibujar una curva sin levantar el lápiz del papel. Si el trazo nunca se corta, para ir de una altura a otra el lápiz pasa por todas las alturas intermedias. Una función continua es la que se dibuja así, de un solo trazo. Un salto, un hueco o una subida infinita obligan a levantar el lápiz, y en ese punto la función deja de ser continua.

La imagen del lápiz sirve para empezar, pero no para demostrar nada: una curva puede oscilar infinitas veces y no hay lápiz que la dibuje. La definición precisa usa el límite del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html).

**Definición 3.1** (continuidad en un punto). Sea $f$ definida en un intervalo abierto que contiene a $a$. La función $f$ es **continua en $a$** (*continuous at a*) si

$$
\lim_{x\to a}f(x)=f(a).\tag{3.1}
$$

En lenguaje ε-δ: para cada $\varepsilon>0$ existe $\delta>0$ tal que $|x-a|<\delta$ implica $|f(x)-f(a)|<\varepsilon$.

La igualdad [(3.1)](https://aaramirez.github.io/mate-calculo/03-continuidad.html#eq:c03-continua) pide tres cosas a la vez: que $f(a)$ exista, que el límite exista y que los dos coincidan. Con respecto a la definición de límite hay una diferencia pequeña e importante: allí se pedía $0<|x-a|<\delta$, porque el valor en $a$ no importaba; aquí $x=a$ también cuenta, y la desigualdad se cumple sola porque $|f(a)-f(a)|=0$.

*Diagrama: **El desafío ε-δ en un punto.** La franja rosa de alto $2\varepsilon$ rodea la altura $f(a)$; la franja azul de ancho $2\delta$ rodea a $a$. La función es continua en $a$ si, para cualquier franja rosa que elija el retador, hay una franja azul tan angosta que el tramo de curva sobre ella (en verde) no se sale de la caja.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-1))

Ejemplo: $f(x)=3x+1$ es continua en todo $a$. Dado $\varepsilon$, se toma $\delta=\varepsilon/3$: si $|x-a|<\delta$, entonces $|f(x)-f(a)|=3|x-a|<\varepsilon$. Contraejemplo: la función que vale $x+1$ si $x\ne1$ y $3$ si $x=1$ tiene límite $2$ en $1$, pero $f(1)=3$. Con $\varepsilon=\tfrac12$, ningún $\delta$ sirve: el propio punto $x=1$ cae fuera de la franja.

*Diagrama: **Tres preguntas en orden.** Se pregunta primero si $f(a)$ existe, después si existe el límite y por último si los dos son iguales. Cada «no» lleva a un tipo de discontinuidad; tres «sí» seguidos dan una función continua en $a$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-2))

En los extremos de un intervalo cerrado solo se puede llegar por un lado, y la definición se adapta con los límites laterales.

**Definición 3.2** (continuidad lateral y en un intervalo). $f$ es **continua por la derecha** en $a$ si $\lim_{x\to a^+}f(x)=f(a)$, y **por la izquierda** si $\lim_{x\to a^-}f(x)=f(a)$. Una función es **continua en un intervalo abierto** $(a,b)$ si lo es en cada punto, y **continua en $[a,b]$** si además es continua por la derecha en $a$ y por la izquierda en $b$.

La raíz $\sqrt{x}$ es continua en $[0,\infty)$: en $0$ solo se le pide continuidad por la derecha, y $\sqrt{x}<\varepsilon$ cuando $0\le x<\varepsilon^2$. La **parte entera** (*floor function*) $\lfloor x\rfloor$ es continua por la derecha en cada entero, pero no por la izquierda: $\lfloor 1\rfloor=1$, y para $x$ un poco menor que $1$ vale $0$. Es continua en $[0,1)$ y no en $[0,1]$.

Continua en un punto no quiere decir «bonita cerca del punto». La función $x\,\operatorname{sen}(1/x)$, completada con el valor $0$ en $0$, oscila infinitas veces cerca del origen y aun así es continua en $0$, porque $|x\,\operatorname{sen}(1/x)|\le|x|$: basta $\delta=\varepsilon$.

## Tipos de discontinuidad: evitable, de salto e infinita

Si $f$ está definida cerca de $a$ y no es continua en $a$, se dice que tiene una **discontinuidad** (*discontinuity*) en $a$. Se clasifican según lo que hacen los límites laterales.

**Definición 3.3** (tipos de discontinuidad). Sea $f$ definida en un intervalo abierto alrededor de $a$, salvo quizá en $a$.

- **Evitable** (*removable*): $\lim_{x\to a}f(x)=L$ existe, pero $f(a)$ no está definida o $f(a)\ne L$. Redefinir $f(a)=L$ la vuelve continua.
- **De salto** (*jump*): los dos límites laterales existen y son distintos. El **salto** es su diferencia.
- **Infinita** (*infinite*): al menos un límite lateral es $+\infty$ o $-\infty$.

Si algún límite lateral no existe ni es infinito, la discontinuidad se llama **esencial** u **oscilante** (*essential*).

*Diagrama: **Cuatro maneras de romper la continuidad.** Evitable: un hueco en la recta y el valor de $f(a)$ suelto más arriba. De salto: dos tramos que no se encuentran. Infinita: la curva sube sin cota a los dos lados de la asíntota. Oscilante: $\operatorname{sen}(1/x)$ va de $-1$ a $1$ cada vez más rápido y no se decide por ningún valor.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-3))

**Ejemplo 3.4** (un hueco que se tapa). La función $f(x)=\dfrac{x^2-1}{x-1}$ no está definida en $1$. Para $x\ne1$, $f(x)=x+1$, así que $\lim_{x\to1}f(x)=2$. La discontinuidad es evitable: la función $g(x)=x+1$ coincide con $f$ fuera de $1$ y es continua en todas partes. Es lo que hace una calculadora gráfica al dibujar $f$: traza la recta sin marcar el hueco, que mide cero píxeles.

**Ejemplo 3.5** (una tarifa por tramos). Una mensajería cobra $5$ por un paquete de hasta 1 kg y $8$ por uno de más de 1 kg y hasta 2 kg. El precio $P(w)$ en función del peso salta de $5$ a $8$ en $w=1$: $\lim_{w\to1^-}P=5$ y $\lim_{w\to1^+}P=8$. Es un salto de $3$, y ningún valor de $P(1)$ lo repara. Muchas tarifas, impuestos por tramos y la parte entera tienen discontinuidades de salto.

La función $1/(x-1)^2$ tiene en $1$ una discontinuidad infinita: los dos límites laterales son $+\infty$, y la recta $x=1$ es una **asíntota vertical** (*vertical asymptote*), la de las funciones racionales del [capítulo 7 de Funciones](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html). Y $\operatorname{sen}(1/x)$ en $0$ es el ejemplo clásico de discontinuidad esencial: en cualquier intervalo $(0,\delta)$ toma todos los valores de $[-1,1]$, así que ningún límite lateral existe.

> **Laboratorio interactivo: Repara la discontinuidad: elige el valor de f(a) con un control y mira desaparecer la evitable; en la de salto no lo logras**
>
> Elige el tipo de discontinuidad (evitable, de salto o infinita) y mueve el deslizador del valor $f(a)$: el punto naranja sube y baja sobre la recta $x=a$. La lectura da los dos límites laterales y dice si la función quedó continua. En la evitable hay un único valor que tapa el hueco; en la de salto, el punto puede quedar pegado a un tramo o al otro, nunca a los dos; en la infinita no hay altura que sirva.
>
> Arrastra el punto naranja hacia arriba o abajo, o usa el deslizador. La función queda continua en 1 solo si el punto tapa el hueco y los dos lados llegan al mismo lugar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-lab-3

## Operaciones con funciones continuas

Revisar la definición ε-δ cada vez sería agotador. Como en el capítulo 2, se demuestra una vez que las operaciones conservan la continuidad, y después se arman funciones complicadas con piezas simples.

**Teorema 3.6** (operaciones con funciones continuas). Si $f$ y $g$ son continuas en $a$ y $c$ es una constante, entonces $f+g$, $f-g$, $cf$ y $fg$ son continuas en $a$, y $f/g$ también, si $g(a)\ne0$.

La idea: cada afirmación es una regla del álgebra de límites con el valor en $a$ en lugar del límite.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-operaciones).** Por el álgebra de límites del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html), $\lim_{x\to a}(fg)(x)=\lim_{x\to a}f(x)\cdot\lim_{x\to a}g(x)$, y por continuidad esos límites son $f(a)$ y $g(a)$. Así $\lim_{x\to a}(fg)(x)=f(a)g(a)=(fg)(a)$. La suma, la resta y el producto por una constante son iguales. Para el cociente, la regla del límite de un cociente pide que el límite del denominador no sea cero, y eso es $g(a)\ne0$.

∎

**Corolario 3.7** (polinomios y racionales). Todo polinomio es continuo en $\mathbb{R}$, y toda función racional $p/q$ es continua en cada punto donde $q\ne0$.

**Demostración · [Corolario 3.7](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-polinomios).** Las constantes y la identidad $x$ son continuas (con $\delta=\varepsilon$ en el segundo caso). Un monomio $cx^n$ es un producto de $n$ identidades y una constante, y un polinomio es una suma de monomios: el [Teorema 3.6](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-operaciones) aplicado varias veces. Un cociente de polinomios es continuo donde el denominador no se anula, por la última parte del mismo teorema.

∎

Faltan las funciones que no salen de sumar y multiplicar. El seno es la primera.

**Proposición 3.8** (el seno y el coseno son continuos). Para todo $x$ y $a$, $|\operatorname{sen}x-\operatorname{sen}a|\le|x-a|$ y $|\cos x-\cos a|\le|x-a|$. En consecuencia, seno y coseno son continuos en $\mathbb{R}$.

**Demostración · [Proposición 3.8](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-seno).** Por la identidad de suma a producto del [capítulo 9 de Funciones](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html), $\operatorname{sen}x-\operatorname{sen}a=2\cos\frac{x+a}{2}\,\operatorname{sen}\frac{x-a}{2}$. Como $|\cos u|\le1$ y $|\operatorname{sen}u|\le|u|$ (la cuerda es más corta que el arco), queda $|\operatorname{sen}x-\operatorname{sen}a|\le2\cdot\frac{|x-a|}{2}=|x-a|$. Con $\cos x-\cos a=-2\operatorname{sen}\frac{x+a}{2}\operatorname{sen}\frac{x-a}{2}$ se obtiene lo mismo. Dado $\varepsilon$, sirve $\delta=\varepsilon$.

∎

También son continuas en su dominio la exponencial $e^x$, el logaritmo $\ln x$ en $(0,\infty)$ y las raíces $\sqrt[n]{x}$. Para la exponencial, el [capítulo 8 de Funciones](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html) ya mostró que $b^x$ cambia poco si $x$ cambia poco; el logaritmo y las raíces son inversas de funciones continuas y estrictamente crecientes, y una inversa así es continua (la demostración está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)).

La pieza que falta es la composición: si $x$ cambia poco, $g(x)$ cambia poco, y entonces $f(g(x))$ cambia poco.

**Teorema 3.9** (composición de continuas). Si $g$ es continua en $a$ y $f$ es continua en $g(a)$, entonces $f\circ g$ es continua en $a$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-composicion).** Sea $\varepsilon>0$. Por la continuidad de $f$ en $b=g(a)$, existe $\eta>0$ tal que $|u-b|<\eta$ implica $|f(u)-f(b)|<\varepsilon$. Por la continuidad de $g$ en $a$, aplicada con la tolerancia $\eta$, existe $\delta>0$ tal que $|x-a|<\delta$ implica $|g(x)-b|<\eta$. Juntando: si $|x-a|<\delta$, entonces $u=g(x)$ cumple $|u-b|<\eta$, y por tanto $|f(g(x))-f(g(a))|<\varepsilon$.

∎

Una consecuencia práctica: si $g$ es continua en $a$, el límite «entra» en $f$: $\lim_{x\to a}f(g(x))=f\bigl(\lim_{x\to a}g(x)\bigr)$. Por eso $\lim_{x\to0}\cos(\operatorname{sen}x)=\cos0=1$ se calcula sustituyendo.

*Diagrama: **De piezas continuas a funciones continuas.** A la izquierda, las piezas: constantes, la identidad, seno, coseno, exponencial, logaritmo y raíces. En el centro, las operaciones que conservan la continuidad. A la derecha, lo que sale: polinomios, racionales y combinaciones como $\operatorname{sen}(x^2)+e^x$. Las discontinuidades nuevas solo aparecen donde una operación deja de estar definida.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-4))

**Ejemplo 3.10** (dónde es continua). ¿Dónde es continua $h(x)=\dfrac{\ln(x+2)}{x^2-1}$? El numerador es continuo donde $x+2>0$, es decir en $(-2,\infty)$. El denominador es un polinomio, y se anula en $\pm1$. Entonces $h$ es continua en $(-2,-1)\cup(-1,1)\cup(1,\infty)$. Los dos puntos excluidos no son iguales. En $1$ el numerador vale $\ln3\ne0$ y el denominador tiende a $0$: la discontinuidad es infinita. En $-1$ el numerador también se anula, porque $\ln1=0$, y el cociente es una indeterminación $0/0$. Con una tabla de valores se ve que $h(x)$ se acerca a $-\tfrac12$ (en el [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html) se verá por qué: cerca de $-1$, $\ln(x+2)$ se parece a $x+1$), así que la discontinuidad en $-1$ es evitable.

> **Laboratorio interactivo: Combina dos funciones continuas con suma, producto, cociente o composición y mira dónde aparece un hueco: solo donde el denominador se anula**
>
> Elige $f$ y $g$ en las listas y la operación. Las dos primeras curvas, punteadas, son $f$ y $g$; la gruesa es el resultado. La lectura enumera los puntos de discontinuidad del resultado en la ventana y su tipo. Con suma, producto y composición la lista queda vacía; con el cociente, cada cero de $g$ aparece marcado con una línea roja vertical.
>
> Prueba f = x² − 1 con g = x − 1 y el cociente: el único problema está en x = 1 y es un hueco evitable. Cambia g a x + 2: el hueco se vuelve una asíntota.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-lab-5

## Teorema de Bolzano y del valor intermedio

Volvamos al viaje: $s(0)=0$ y $s(4)=320$. Que Sofía pasó por el kilómetro 160 es lo mismo que decir que la función $s(t)-160$, negativa en $0$ y positiva en $4$, se anula en algún instante. Ese es el contenido del primer gran teorema.

**Lema 3.11** (conservación del signo). Si $f$ es continua en $c$ y $f(c)>0$, existe $\delta>0$ tal que $f(x)>0$ para todo $x$ del dominio con $|x-c|<\delta$. Lo mismo con $f(c)<0$.

**Demostración · [Lema 3.11](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-signo).** Se aplica la definición con $\varepsilon=f(c)/2>0$: hay $\delta$ tal que $|x-c|<\delta$ implica $|f(x)-f(c)|<f(c)/2$, y en particular $f(x)>f(c)-f(c)/2=f(c)/2>0$. Para $f(c)<0$ se aplica lo anterior a $-f$.

∎

**Teorema 3.12** (Bolzano). Si $f$ es continua en $[a,b]$ y $f(a)$ y $f(b)$ tienen signos opuestos, existe $c\in(a,b)$ con $f(c)=0$.

La idea de la demostración es la del algoritmo de la sección siguiente: partir el intervalo por la mitad y quedarse con la mitad donde sigue habiendo cambio de signo. Los intervalos se encogen alrededor de un punto, y ese punto no puede tener $f$ positiva ni negativa.

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-bolzano).** Se supone $f(a)<0<f(b)$ (si no, se usa $-f$). Se construyen intervalos $[a_n,b_n]$ con $a_0=a$, $b_0=b$: si $m=(a_n+b_n)/2$ cumple $f(m)=0$, ya está; si $f(m)<0$, se toma $[a_{n+1},b_{n+1}]=[m,b_n]$, y si $f(m)>0$, $[a_n,m]$. Así, en todo paso, $f(a_n)<0<f(b_n)$, cada intervalo está dentro del anterior y $b_n-a_n=(b-a)/2^n$.

Por el **principio de los intervalos encajados** (*nested interval property*), una consecuencia del axioma del supremo ([capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html)), hay un punto $c$ que está en todos los $[a_n,b_n]$. Por ejemplo, $c=\sup\{a_n\}$.

Si fuera $f(c)>0$, por el [Lema 3.11](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-signo) habría $\delta$ con $f>0$ en $(c-\delta,c+\delta)\cap[a,b]$. Pero cuando $(b-a)/2^n<\delta$, el punto $a_n$ está a menos de $\delta$ de $c$ y $f(a_n)<0$: contradicción. Si fuera $f(c)<0$, el mismo argumento con $b_n$ contradice $f(b_n)>0$. Entonces $f(c)=0$, y como $f(a)\ne0\ne f(b)$, $c\in(a,b)$.

∎

*Diagrama: **Bolzano y sus límites.** A la izquierda, el caso del teorema: continua y con cambio de signo, hay un $c$ con $f(c)=0$. En el centro, una función con un salto pasa de negativa a positiva sin tocar el cero: sin continuidad no hay garantía. A la derecha, $f(a)$ y $f(b)$ positivos y aun así dos raíces: el teorema da una condición suficiente, no necesaria.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-5))

> **Laboratorio interactivo: Arrastra los extremos de un intervalo y mira cuándo Bolzano garantiza una raíz y cuándo no**
>
> Elige una función y mueve los extremos $a$ y $b$ con los deslizadores. Los puntos naranjas son $f(a)$ y $f(b)$; el intervalo se sombrea en verde si el teorema garantiza una raíz y en gris si no. La lectura da los signos, dice si la función es continua en $[a,b]$ y cuenta las raíces que de verdad hay: así se ve que «el teorema no garantiza» no es lo mismo que «no hay». La función $1/x$ muestra el caso del salto.
>
> Mueve a y b. Prueba con x² − 1 en [−2, 2]: no hay cambio de signo y aun así hay dos raíces. Con 1/x en [−1, 1] hay cambio de signo y ninguna raíz.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-lab-1

Bolzano habla del valor $0$, pero cualquier altura sirve: basta restarla.

**Corolario 3.13** (teorema del valor intermedio). Si $f$ es continua en $[a,b]$ y $k$ es un número entre $f(a)$ y $f(b)$, existe $c\in[a,b]$ con $f(c)=k$.

**Demostración · [Corolario 3.13](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-valor-intermedio).** Si $k=f(a)$ o $k=f(b)$, sirve un extremo. Si no, $g(x)=f(x)-k$ es continua en $[a,b]$ y $g(a)$, $g(b)$ tienen signos opuestos, porque $k$ está estrictamente entre $f(a)$ y $f(b)$. Por el [Teorema 3.12](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-bolzano) hay $c$ con $g(c)=0$, es decir $f(c)=k$.

∎

**Ejemplo 3.14** (el kilómetro 160 y el 100). $s(t)=60t^2-10t^3$ es un polinomio, continuo en $[0,4]$, con $s(0)=0$ y $s(4)=320$. Por el [Corolario 3.13](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-valor-intermedio), para cada $k\in[0,320]$ hay un instante en que el odómetro marcó $k$. Para $k=160$ el instante se encuentra a mano: $s(2)=240-80=160$. Para $k=100$, el teorema dice que existe un $t$ en $(1,2)$, porque $s(1)=50$ y $s(2)=160$, pero no dice cuál: la ecuación $10t^3-60t^2+100=0$ no tiene una raíz fácil. La bisección de la sección siguiente da $t\approx1{,}489$ h.

*Diagrama: **El valor intermedio en el viaje.** La posición $s(t)$ sube de $0$ a $320$ km sin saltos. La recta horizontal en $160$ km corta la curva en $t=2$, y la de $100$ km en $t\approx1{,}489$. El teorema asegura los cruces; el cálculo o un algoritmo los ubica.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-6))

Lo mismo vale para el velocímetro: $v(t)=120t-30t^2$ es continua, $v(0)=0$ y $v(2)=120$, así que en algún instante de la primera mitad del viaje Sofía iba exactamente a $100$ km/h (fue en $t=2-\sqrt{2/3}\approx1{,}18$ h).

> **Laboratorio interactivo: Mueve una altura k entre f(a) y f(b) y mira marcarse todos los puntos c con f(c) = k**
>
> Elige una función en $[a,b]$ y mueve la recta horizontal $y=k$ con el deslizador. Los puntos verdes son todos los $c$ con $f(c)=k$ en el intervalo. La lectura dice si $k$ está entre $f(a)$ y $f(b)$ (el teorema garantiza al menos un $c$) y cuántos hay. Fuera de ese rango también puede haber puntos: el teorema calla, no prohíbe.
>
> Mueve k. Mientras la recta naranja esté dentro de la franja entre f(a) y f(b), el teorema garantiza al menos un corte. Fuera de la franja puede haber cortes igual: el teorema no los promete, pero tampoco los prohíbe.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-lab-4

## El método de bisección: Bolzano convertido en algoritmo

La demostración de Bolzano construye la raíz: parte el intervalo, mira el signo en el medio y se queda con la mitad buena. Si se detiene después de unos pasos, en lugar de seguir para siempre, es un algoritmo, el **método de bisección** (*bisection method*).

*Diagrama: **La bisección.** Se parte de un intervalo con cambio de signo, se evalúa $f$ en el punto medio y se reemplaza el extremo que tiene el mismo signo que $f(m)$. Se repite hasta que el intervalo es más corto que el doble de la tolerancia, o hasta que $f(m)=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-7))

¿Cuánto se equivoca? Lo dice el ancho del intervalo.

**Proposición 3.15** (error de la bisección). Si $f$ es continua en $[a,b]$ con $f(a)f(b)<0$ y $m_n$ es el punto medio del intervalo $[a_n,b_n]$ tras $n$ pasos, hay una raíz $c$ con $|c-m_n|\le\dfrac{b-a}{2^{n+1}}$. En particular, para garantizar un error menor o igual que $\tau$ bastan

$$
n\ \ge\ \log_2\frac{b-a}{\tau}-1 \text{ pasos.}\tag{3.2}
$$

**Demostración · [Proposición 3.15](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-error-biseccion).** Por la construcción de la demostración de [Teorema 3.12](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-bolzano), hay una raíz $c$ en $[a_n,b_n]$, cuyo ancho es $(b-a)/2^n$. Un punto de un intervalo dista de su punto medio a lo sumo la mitad del ancho: $|c-m_n|\le(b-a)/2^{n+1}$. Pedir $(b-a)/2^{n+1}\le\tau$ es pedir $2^{n+1}\ge(b-a)/\tau$, y tomando $\log_2$ sale [(3.2)](https://aaramirez.github.io/mate-calculo/03-continuidad.html#eq:c03-pasos).

∎

Cada paso parte el error a la mitad: gana una **cifra binaria** (*bit*) de la raíz. Como $2^{10}=1024\approx10^3$, diez pasos ganan unas tres cifras decimales, y $3{,}3$ pasos, una.

**Ejemplo 3.16** (cos x = x). La ecuación $\cos x=x$ no se puede despejar. Con $f(x)=\cos x-x$: $f(0)=1>0$ y $f(1)=\cos1-1\approx-0{,}46<0$, así que hay una raíz en $(0,1)$. Los primeros pasos: $f(0{,}5)\approx0{,}378>0$, la raíz está en $[0{,}5;1]$; $f(0{,}75)\approx-0{,}018<0$, en $[0{,}5;0{,}75]$; $f(0{,}625)\approx0{,}186>0$, en $[0{,}625;0{,}75]$. Para diez decimales ($\tau=0{,}5\cdot10^{-10}$), [(3.2)](https://aaramirez.github.io/mate-calculo/03-continuidad.html#eq:c03-pasos) pide $n\ge\log_2(2\cdot10^{10})-1\approx33{,}2$: 34 pasos. La raíz es $0{,}7390851332\ldots$, el llamado **número de Dottie** (*Dottie number*).

*Diagrama: **Intervalos encajados.** Las barras son los intervalos de los primeros seis pasos de la bisección para $\cos x-x$ en $[0,1]$. Cada una mide la mitad que la anterior y todas contienen a la raíz, la línea de puntos. Los puntos morados son los puntos medios que se probaron.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-8))

> **Laboratorio interactivo: Bisección paso a paso: el intervalo se parte en dos y la raíz queda encerrada**
>
> Elige la ecuación y pulsa «Un paso»: el laboratorio evalúa $f$ en el punto medio, pinta su signo y descarta la mitad equivocada. La gráfica de arriba se acerca al intervalo vigente y las barras de abajo guardan la historia. La lectura da $a$, $b$, el punto medio, la cota de error $(b-a)/2^{n+1}$ y cuántas cifras decimales ya son seguras. «Diez pasos» avanza de golpe.
>
> Cada paso evalúa f en el punto medio m y se queda con la mitad donde f cambia de signo. La gráfica de arriba se acerca al intervalo vigente; las barras de abajo están en la escala del intervalo inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-lab-2

La bisección es lenta (otros métodos, como el de Newton del [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html), duplican las cifras correctas en cada paso), pero tiene dos virtudes que los rápidos no tienen: **nunca falla** si hay cambio de signo y continuidad, y **sabe cuánto le falta**, porque la cota de error es exacta y no depende de $f$. Por eso las bibliotecas de cálculo numérico la usan como red de seguridad: el método de Brent, que es el que usa `scipy.optimize.brentq`, combina pasos rápidos con pasos de bisección cuando los rápidos se portan mal.

### Práctica (en la terminal): Bisección en Python contra `scipy.optimize.bisect`

Vas a programar la bisección, resolver $\cos x=x$ con diez decimales y comparar con la de SciPy. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `calculo`, con su entorno virtual: si ya la tienes, solo actívala.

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

1. Guarda este programa como `biseccion.py` dentro de `calculo`.

```
"""Bisección propia contra scipy.optimize.bisect en cos x = x.

Uso: python biseccion.py
"""
import math
from scipy.optimize import bisect

def f(x):
    return math.cos(x) - x

def biseccion(f, a, b, tol):
    """Devuelve la aproximación y la lista de intervalos [a, b] de cada paso."""
    if f(a) * f(b) > 0:
        raise ValueError("f(a) y f(b) tienen el mismo signo: Bolzano no garantiza raíz")
    pasos = []
    while (b - a) / 2 > tol:
        m = (a + b) / 2
        if f(a) * f(m) <= 0:
            b = m
        else:
            a = m
        pasos.append((a, b))
    return (a + b) / 2, pasos

raiz, pasos = biseccion(f, 0.0, 1.0, 0.5e-10)
referencia = bisect(f, 0.0, 1.0, xtol=1e-15)

print(" n   ancho del intervalo   error real")
for n, (a, b) in enumerate(pasos, start=1):
    if n <= 5 or n % 10 == 0 or n == len(pasos):
        error = abs((a + b) / 2 - referencia)
        print(f"{n:2d}   {b - a:.3e}           {error:.3e}")

print(f"pasos hechos: {len(pasos)}")
print(f"pasos que predice la cota: {math.ceil(math.log2(1.0 / (2 * 0.5e-10)))}")
print(f"mi bisección:   {raiz:.12f}")
print(f"scipy.bisect:   {referencia:.12f}")
```

2. Córrelo:

```
# Windows
python biseccion.py

# macOS y Linux
python3 biseccion.py
```

En esta máquina, la salida fue:

```
 n   ancho del intervalo   error real
 1   5.000e-01           1.091e-02
 2   2.500e-01           1.141e-01
 3   1.250e-01           5.159e-02
 4   6.250e-02           2.034e-02
 5   3.125e-02           4.710e-03
10   9.766e-04           3.156e-04
20   9.537e-07           4.126e-07
30   9.313e-10           4.380e-10
34   5.821e-11           1.417e-12
pasos hechos: 34
pasos que predice la cota: 34
mi bisección:   0.739085133217
scipy.bisect:   0.739085133215
```

**Qué observar:** el ancho se divide exactamente por 2 en cada paso, y en 10 pasos baja unas mil veces (tres cifras decimales); hacen falta 34 pasos para diez decimales, justo los que predice [(3.2)](https://aaramirez.github.io/mate-calculo/03-continuidad.html#eq:c03-pasos). El error real no siempre baja: en el paso 1 el punto medio cayó cerca de la raíz por suerte y en el 2 se alejó; lo que baja siempre es la **cota**. Las dos bisecciones coinciden en diez decimales; difieren después porque SciPy usó una tolerancia más fina.

## Teorema de los valores extremos de Weierstrass

La velocidad de Sofía, $v(t)=120t-30t^2$, es continua en $[0,4]$. ¿Tuvo una velocidad máxima? La pregunta parece tonta, pero no lo es: la función $x$ en $[0,1)$ se acerca a $1$ sin alcanzarlo nunca, y $1/x$ en $(0,1]$ ni siquiera está acotada. Con un intervalo cerrado y una función continua, eso no pasa.

**Teorema 3.17** (valores extremos de Weierstrass). Si $f$ es continua en un intervalo cerrado y acotado $[a,b]$, entonces $f$ está acotada en $[a,b]$ y alcanza un valor máximo y un valor mínimo: existen $x_m,x_M\in[a,b]$ con $f(x_m)\le f(x)\le f(x_M)$ para todo $x\in[a,b]$.

La idea de la demostración: si $f$ no estuviera acotada, habría puntos $x_n$ con $|f(x_n)|>n$; dentro de $[a,b]$ esos puntos se acumulan alrededor de algún $c$ del intervalo (el **teorema de Bolzano-Weierstrass**, *Bolzano–Weierstrass theorem*: toda sucesión acotada tiene una subsucesión convergente), y la continuidad en $c$ impide que $f$ sea enorme cerca de $c$. Con la función ya acotada, sea $M$ el supremo de sus valores; si nunca se alcanzara, $1/(M-f)$ sería continua y no acotada, contra lo anterior. Las sucesiones y Bolzano-Weierstrass son de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html); la demostración completa está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

*Diagrama: **Cada hipótesis importa.** A la izquierda, la velocidad de Sofía en $[0,4]$: máximo $120$ en $t=2$ y mínimo $0$ en los extremos. Después, tres fallas: $1/x$ en $(0,1]$ no está acotada (falta cerrar en $0$); $x$ en $[0,1)$ no alcanza el $1$ (falta cerrar en $1$); y una función con un salto en $[0,1]$ tampoco lo alcanza (falta continuidad).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-9))

El teorema dice que el máximo existe, no dónde está. Para la velocidad de Sofía, el máximo es $v(2)=120$ km/h, el límite de la autopista, y los mínimos son los extremos, $v(0)=v(4)=0$; encontrarlos sin dibujar la gráfica es tarea de la derivada (el [capítulo 6](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html) lo hace con todo detalle). Lo que Weierstrass aporta es la certeza de que buscar tiene sentido.

Juntos, los dos teoremas dicen algo muy visual sobre la imagen de un intervalo cerrado.

**Corolario 3.18** (la imagen de [a, b]). Si $f$ es continua en $[a,b]$, su imagen $f([a,b])$ es un intervalo cerrado $[m,M]$, donde $m$ y $M$ son el mínimo y el máximo de $f$.

**Demostración · [Corolario 3.18](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-imagen).** Por el [Teorema 3.17](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-weierstrass) existen $m=f(x_m)$ y $M=f(x_M)$, y la imagen está dentro de $[m,M]$. Si $k\in[m,M]$, el [Corolario 3.13](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-valor-intermedio) aplicado a $f$ en el intervalo entre $x_m$ y $x_M$ da un $c$ con $f(c)=k$. Así la imagen es todo $[m,M]$.

∎

> **En la práctica.** **Buscar por mitades, en todas partes.** `git bisect`, la herramienta de Git para encontrar el cambio que introdujo un error, aplica la misma idea a una lista de versiones: marca una versión buena y una mala, prueba la del medio y descarta la mitad que no contiene el cambio, así que entre mil versiones lo encuentra en unas diez pruebas. Las funciones `bisect` y `brentq` de SciPy, el comando `Raíz` de GeoGebra con un intervalo y la función «Buscar objetivo» de una hoja de cálculo resuelven ecuaciones con métodos que se apoyan en el cambio de signo. Y el teorema de Weierstrass está detrás de cada optimizador numérico que busca el mínimo de un costo en un rango de parámetros cerrado: le asegura que ese mínimo existe antes de salir a buscarlo.

## Por qué estos teoremas necesitan la completitud de ℝ (la demostración está en Análisis real)

En la demostración de Bolzano todo fue cálculo salvo un paso: «hay un punto $c$ que está en todos los intervalos». Ese paso no es gratis. En los racionales es falso.

**Ejemplo 3.19** (Bolzano falla en ℚ). Sea $f(x)=x^2-2$, considerada solo en los racionales de $[1,2]$. Es continua (es un polinomio), $f(1)=-1<0$ y $f(2)=2>0$. Pero no hay ningún racional $c$ con $c^2=2$, porque $\sqrt2$ es irracional ([capítulo 5 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/05-irracionales.html)). La bisección produce intervalos de extremos racionales cada vez más chicos, pero el punto al que se encogen no es racional: en la recta de los racionales hay un hueco justo donde la curva cruza el eje.

Weierstrass también falla en $\mathbb{Q}$: la función $g(x)=-(x^2-2)^2$ en los racionales de $[1,2]$ es continua, sus valores se acercan a $0$ tanto como se quiera, y nunca llegan, porque $g(x)=0$ pide $x=\sqrt2$. Y $1/(x^2-2)$ es continua en los racionales de $[1,2]$ (el denominador nunca se anula en $\mathbb{Q}$) y no está acotada.

*Diagrama: **El hueco en la recta racional.** A la izquierda, $x^2-2$ dibujada solo en puntos racionales: pasa de negativa a positiva y no toca el eje, porque el cruce está en $\sqrt2$. A la derecha, la cadena que tapa el hueco: el axioma del supremo da los intervalos encajados, de donde salen Bolzano y el valor intermedio; Bolzano-Weierstrass da el teorema de los valores extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/03-continuidad.html#03-diagrama-10))

La propiedad que tienen los reales y no los racionales es la **completitud** (*completeness*): todo conjunto no vacío y acotado superiormente tiene supremo. De ella salen el principio de los intervalos encajados y el teorema de Bolzano-Weierstrass, y de esos dos, los teoremas de este capítulo. El axioma está en el [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html); la cadena completa de demostraciones, desde el axioma hasta los teoremas, está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). Aquí basta con saber dónde se apoya cada cosa: la continuidad aporta que $f$ no salta y la completitud, que la recta no tiene agujeros por donde la curva pueda pasar sin tocarla.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Di si cada función es continua en el punto indicado y, si no, de qué tipo es la discontinuidad: **(a)** $\dfrac{x^2-4}{x-2}$ en $2$; **(b)** $\lfloor x\rfloor$ en $3$; **(c)** $\dfrac{1}{x+1}$ en $-1$; **(d)** $|x|$ en $0$.

**Pista.** Calcula los límites laterales en cada caso y compáralos con el valor de la función.

**Solución.** (a) No está definida en $2$ y el límite es $4$: evitable. (b) Límite por la izquierda $2$, por la derecha $3$: de salto (es continua por la derecha). (c) Los laterales son $-\infty$ y $+\infty$: infinita. (d) Continua: $\lim_{x\to0}|x|=0=|0|$.

**Ejercicio 3.2** ★☆☆. Halla el valor de $k$ que hace continua en $\mathbb{R}$ la función $f(x)=kx+1$ si $x<2$, y $f(x)=x^2-k$ si $x\ge2$.

**Pista.** Los dos tramos son polinomios; solo hay que pegar los límites laterales en $x=2$.

**Solución.** Por la izquierda el límite es $2k+1$ y por la derecha $4-k=f(2)$. Igualando, $2k+1=4-k$, así que $k=1$.

**Ejercicio 3.3** ★☆☆. Usa el teorema de Bolzano para mostrar que $x^3-2x-5=0$ tiene una raíz en $[2,3]$, y da con la [Proposición 3.15](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-error-biseccion) cuántos pasos de bisección garantizan seis decimales.

**Pista.** Evalúa en $2$ y en $3$. Para seis decimales, $\tau=0{,}5\cdot10^{-6}$.

**Solución.** $f(2)=-1<0$ y $f(3)=16>0$, y $f$ es un polinomio. Con $b-a=1$, $n\ge\log_2(2\cdot10^6)-1\approx19{,}9$: 20 pasos. La raíz es $2{,}0945514\ldots$

**Ejercicio 3.4** ★★☆. Demuestra con la definición ε-δ que $f(x)=x^2$ es continua en $a=3$.

**Pista.** $|x^2-9|=|x-3|\,|x+3|$. Si de entrada pides $\delta\le1$, entonces $|x+3|\le7$.

**Solución.** Dado $\varepsilon>0$, sea $\delta=\min\{1,\varepsilon/7\}$. Si $|x-3|<\delta$, entonces $|x-3|<1$, de donde $2<x<4$ y $|x+3|<7$. Así $|x^2-9|=|x-3|\,|x+3|<\frac{\varepsilon}{7}\cdot7=\varepsilon$.

**Ejercicio 3.5** ★★☆. Muestra que la ecuación $e^{-x}=x$ tiene exactamente una solución real.

**Pista.** Para la existencia, Bolzano con $g(x)=e^{-x}-x$ en $[0,1]$. Para la unicidad, mira si $g$ es creciente o decreciente.

**Solución.** $g$ es continua, $g(0)=1>0$ y $g(1)=e^{-1}-1<0$: hay una raíz en $(0,1)$. Como $e^{-x}$ es decreciente y $-x$ también, $g$ es estrictamente decreciente y no puede anularse dos veces. La solución es $x\approx0{,}5671$.

**Ejercicio 3.6** ★★☆. Un excursionista sube a una montaña entre las 7 y las 19 horas de un sábado y baja por el mismo sendero entre las 7 y las 19 horas del domingo. Demuestra que hay una hora del día en que estuvo en el mismo punto del sendero los dos días.

**Pista.** Llama $s(t)$ y $b(t)$ a la distancia recorrida desde el pie en cada día y aplica Bolzano a su diferencia.

**Solución.** Sea $L$ la longitud del sendero. $s(7)=0$, $s(19)=L$, $b(7)=L$, $b(19)=0$, y las dos son continuas. $d(t)=s(t)-b(t)$ cumple $d(7)=-L<0$ y $d(19)=L>0$, así que hay $t$ con $d(t)=0$: a esa hora estaba en el mismo punto.

**Ejercicio 3.7** ★★☆. Para cada caso, da una función que cumpla lo pedido o explica por qué no existe: **(a)** continua en $(0,1)$ y sin máximo; **(b)** continua en $[0,1]$ y sin máximo; **(c)** definida en $[0,1]$, acotada y sin máximo.

**Pista.** Revisa qué hipótesis de Weierstrass se rompe en cada caso.

**Solución.** (a) $f(x)=x$: se acerca a $1$ sin alcanzarlo. (b) No existe: es exactamente el [Teorema 3.17](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-weierstrass). (c) $f(x)=x$ en $[0,1)$ y $f(1)=0$: está acotada, su supremo es $1$ y no lo alcanza, porque no es continua en $1$.

**Ejercicio 3.8** ★★★. Sea $f\colon[0,1]\to[0,1]$ continua. Demuestra que tiene un **punto fijo** (*fixed point*): un $c$ con $f(c)=c$.

**Pista.** Aplica Bolzano a $g(x)=f(x)-x$. Cuidado con los casos en que $g$ se anula en un extremo.

**Solución.** $g$ es continua. Como $0\le f(x)\le1$, $g(0)=f(0)\ge0$ y $g(1)=f(1)-1\le0$. Si alguna es cero, ese extremo es el punto fijo. Si no, $g(0)>0>g(1)$ y Bolzano da $c$ con $g(c)=0$. Es el caso de dimensión uno del teorema de Brouwer.

**Ejercicio 3.9** ★★★. Demuestra que si $f$ es continua en $a$ y $f(a)\ne0$, entonces $1/f$ está definida en un intervalo alrededor de $a$ y es continua en $a$. Señala qué resultado del capítulo garantiza que el denominador no se anula cerca de $a$.

**Pista.** Usa el [Lema 3.11](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-signo) y después el cociente del [Teorema 3.6](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-operaciones).

**Solución.** Por el [Lema 3.11](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-signo) (aplicado a $f$ o a $-f$), hay $\delta$ tal que $f(x)$ tiene el signo de $f(a)$, y por tanto $f(x)\ne0$, si $|x-a|<\delta$. Ahí $1/f$ está definida, y es continua en $a$ por el [Teorema 3.6](https://aaramirez.github.io/mate-calculo/03-continuidad.html#c03-operaciones) con numerador constante $1$.

## Con la IA

### Prompt para la IA: Clasifica mis discontinuidades

```
Dame ocho funciones, algunas a trozos, cada una con un punto sospechoso. Para cada una, yo diré si es continua ahí y, si no, si la discontinuidad es evitable, de salto, infinita o esencial, con los límites laterales calculados. No me des la respuesta antes: corrige la mía y, si me equivoco, muéstrame qué límite calculé mal.
```

### Prompt para la IA: Revisa mi demostración de Bolzano

```
Voy a escribir con mis palabras la demostración del teorema de Bolzano por bisección. Señala cada paso que no esté justificado, en especial dónde uso la completitud de los reales y dónde uso la continuidad, y dime qué pasaría si trabajara solo con números racionales.
```

## La idea clave

Una función es continua en $a$ cuando su límite en $a$ es su valor: cambia poco si la variable cambia poco. Las operaciones y la composición conservan la continuidad, así que polinomios, racionales, trigonométricas, exponenciales y sus combinaciones lo son en su dominio. Las discontinuidades se clasifican por sus límites laterales: evitables, de salto, infinitas o esenciales. En un intervalo cerrado, la continuidad y la completitud de los reales dan dos garantías: no se salta ningún valor (Bolzano y el valor intermedio, que la bisección convierte en algoritmo) y se alcanzan el máximo y el mínimo (Weierstrass). Una función continua en un intervalo no puede saltarse ningún valor.

## Pruébate

### Pruébate

- **¿Qué tres condiciones pide la continuidad en $a$?**
  Respuesta: Que $f(a)$ exista, que exista $\lim_{x\to a}f(x)$ y que los dos sean iguales.
- **¿Qué diferencia hay entre una discontinuidad evitable y una de salto?**
  Respuesta: En la evitable el límite existe y basta redefinir $f(a)$; en la de salto los límites laterales existen y son distintos, y no hay arreglo.
- **¿Es continua $\tan x$?**
  Respuesta: Sí, en su dominio: es el cociente $\operatorname{sen}x/\cos x$, continuo donde $\cos x\ne0$. En $\pi/2$ tiene una discontinuidad infinita.
- **¿Qué garantiza Bolzano y qué no?**
  Respuesta: Garantiza una raíz en $(a,b)$ si $f$ es continua y cambia de signo; no dice cuántas hay ni dónde, y no dice nada si no hay cambio de signo.
- **¿Cuántos pasos de bisección en $[0,1]$ dan tres decimales seguros?**
  Respuesta: Con $\tau=0{,}0005$, $n\ge\log_2 2000-1\approx9{,}97$: 10 pasos.
- **¿Por qué $1/x$ en $(0,1]$ no contradice a Weierstrass?**
  Respuesta: Porque el intervalo no es cerrado: falta el $0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la función de Thomae y cómo puede ser continua en todos los irracionales y discontinua en todos los racionales?
   Pista: busca «Thomae's function continuity».
2. ¿Qué hace el método de Brent que usa `scipy.optimize.brentq` y por qué suele necesitar menos pasos que la bisección?
   Pista: busca «Brent's method root finding inverse quadratic interpolation».
3. ¿Puede una función tener la propiedad del valor intermedio sin ser continua?
   Pista: busca «Darboux function» y «Conway base 13 function».
4. ¿Por qué en todo momento hay dos puntos opuestos del ecuador con la misma temperatura?
   Pista: busca «Borsuk–Ulam theorem antipodal temperature».
5. ¿Qué es la continuidad uniforme y por qué una función continua en $[a,b]$ la tiene?
   Pista: busca «uniform continuity Heine–Cantor theorem».

## Para saber más

### Para saber más

- [Continuity (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/Continuity.aspx) · definición, tipos de discontinuidad y el teorema del valor intermedio con ejemplos, en inglés
- [Intermediate value theorem](https://en.wikipedia.org/wiki/Intermediate_value_theorem) · enunciado, demostraciones e historia, en inglés
- [Bisection method](https://en.wikipedia.org/wiki/Bisection_method) · el algoritmo, su error y su relación con otros métodos, en inglés
- [scipy.optimize.bisect](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.bisect.html) · la función de la práctica, en inglés
- [git bisect](https://git-scm.com/docs/git-bisect) · la bisección aplicada a encontrar el cambio que introdujo un error, en inglés
- [Bernard Bolzano en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Bolzano/) · su vida y su demostración de 1817, en inglés
