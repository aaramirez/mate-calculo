---
titulo: "Límites: la definición ε-δ"
curso: "Cálculo en una variable"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-calculo/02-limites.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Límites: la definición ε-δ

*¿Qué marca el velocímetro en un instante, si la velocidad es distancia entre tiempo y en un instante no pasa tiempo? La respuesta es un límite: el valor al que se acercan las velocidades medias cuando el intervalo se achica. Este capítulo va de la idea intuitiva de acercarse a la definición precisa con ε y δ, contada como un desafío entre dos jugadores, y de ahí a las reglas para calcular: límites laterales e infinitos, el álgebra de límites, el teorema del sándwich, los dos límites notables y las indeterminaciones que se levantan con álgebra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/02-limites.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La velocidad en un instante: el problema que pide un límite

Sofía va de Valle Alto a Puerto Azul. A las $t$ horas de salir lleva recorridos

$$
s(t)=60t^2-10t^3 \text{ km},\qquad 0\le t\le4,\tag{2.1}
$$

y al cabo de las cuatro horas llega, con $s(4)=320$ km. ¿A qué velocidad iba justo a la hora de salir? La velocidad **media** entre dos instantes es fácil: distancia recorrida entre tiempo empleado. Entre $t=1$ y $t=1+h$ es

$$
\bar v(h)=\frac{s(1+h)-s(1)}{h}=\frac{(50+90h+30h^2-10h^3)-50}{h}=90+30h-10h^2,\tag{2.2}
$$

para todo $h\ne0$. La velocidad **en el instante** $t=1$ sería la de un intervalo de duración cero, y ahí la fórmula da $\tfrac00$: no dice nada.

> **Imagínalo así.** El velocímetro del carro no mide la velocidad en un instante: cuenta vueltas de la rueda durante un lapso muy corto y divide. Si el lapso fuera de un minuto, una frenada se notaría tarde; si fuera de un milisegundo, casi nada. La lectura «en el instante» es lo que se obtiene al pensar en lapsos cada vez más cortos. Ese «cada vez más cortos» es lo que el cálculo llama límite.

La tabla muestra qué pasa al achicar $h$ por los dos lados.

| $h$ | $\bar v(h)$ (km/h) |
|---|---|
| $1$ | $110$ |
| $0{,}5$ | $102{,}5$ |
| $0{,}1$ | $92{,}9$ |
| $0{,}01$ | $90{,}299$ |
| $0{,}001$ | $90{,}02999$ |
| $-0{,}001$ | $89{,}96999$ |
| $-0{,}01$ | $89{,}699$ |
| $-0{,}1$ | $86{,}9$ |

Las medias se apiñan alrededor de 90 km/h, por arriba y por abajo. Y la fórmula [(2.2)](https://aaramirez.github.io/mate-calculo/02-limites.html#eq:c02-media) dice por qué: $\bar v(h)$ difiere de 90 en $30h-10h^2$, que se hace tan chico como se quiera con $h$ chico. Se escribe

$$
\lim_{h\to0}\frac{s(1+h)-s(1)}{h}=90,
$$

y se dice que la velocidad de Sofía en $t=1$ es 90 km/h. Ese número es lo que marca el velocímetro, y el [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html) lo llama la **derivada** de $s$ en $t=1$.

*Diagrama: **De las secantes a la tangente.** La posición $s(t)=60t^2-10t^3$ entre $t=0$ y $t=2{,}5$, con el punto $(1,50)$ marcado. Tres rectas secantes desde ese punto hasta $t=2$, $t=1{,}5$ y $t=1{,}1$, con pendientes $110$, $102{,}5$ y $92{,}9$, cada vez más parecidas a la recta tangente de pendiente $90$, dibujada en verde.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-1))

*Diagrama: **Las velocidades medias se apiñan en 90.** Una gráfica de $\bar v(h)=90+30h-10h^2$ para $h$ entre $-1$ y $1$, con un hueco en $h=0$, donde la fórmula original no existe, y la altura 90 marcada con una línea punteada. Los valores de la tabla aparecen como puntos a los dos lados del hueco.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-2))

El problema tiene la forma que se repite en todo el curso: una cantidad que tiene sentido para cada $h\ne0$, pero no en $h=0$, y la pregunta de a qué valor se acerca. La tangente a una curva, el área bajo una curva, la suma de infinitos términos y el interés compuesto continuo son la misma pregunta con otra ropa.

## La idea intuitiva y la lectura en la gráfica

Decir que $f(x)$ **tiende** a $L$ cuando $x$ tiende a $a$, y escribir $\lim_{x\to a}f(x)=L$, es decir que $f(x)$ queda tan cerca de $L$ como se quiera siempre que $x$ esté suficientemente cerca de $a$, **sin ser igual a $a$**. Tres observaciones dan forma a la idea.

La primera: no importa lo que pase **en** $a$, solo cerca. La función

$$
g(x)=\frac{x^2-1}{x-1}
$$

no está definida en $x=1$, pero para $x\ne1$ vale $g(x)=x+1$. Su gráfica es la recta $y=x+1$ con un hueco en $(1,2)$, y $\lim_{x\to1}g(x)=2$.

La segunda: si se tapa el hueco con otro valor, el límite no cambia. Si $h(x)=x+1$ para $x\ne1$ y $h(1)=5$, el punto $(1,5)$ queda suelto arriba de la recta, y aun así $\lim_{x\to1}h(x)=2$. El límite habla de los vecinos, no del punto.

La tercera: el límite puede no existir. Si la gráfica **salta**, los valores a la izquierda de $a$ se acercan a un número y los de la derecha a otro, y no hay un único $L$.

*Diagrama: **Límite y valor son cosas distintas.** Tres gráficas cerca de $x=1$. A la izquierda, $g(x)=\tfrac{x^2-1}{x-1}$: la recta $y=x+1$ con un hueco en $(1,2)$; el límite es 2 y $g(1)$ no existe. En el centro, la misma recta con el hueco y un punto suelto en $(1,5)$: el límite es 2 y el valor es 5. A la derecha, una función que salta de la altura 1 a la altura 3 en $x=1$: no hay límite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-3))

Una tabla de valores sugiere el límite, pero puede engañar. Con $f(x)=\operatorname{sen}(\pi/x)$, la tabla en $x=0{,}1$, $0{,}01$ y $0{,}001$ da siempre $0$ (son múltiplos de $\pi$ dentro del seno), y la conclusión «el límite en 0 es 0» es falsa: en $x=\tfrac2{4k+1}$, que también se acercan a 0, la función vale $1$. La gráfica oscila cada vez más rápido entre $-1$ y $1$ y no se acerca a nada. Por eso hace falta una definición que no dependa de los puntos que uno elige mirar.

## La definición ε-δ, explicada como un desafío

La idea «tan cerca como se quiera» tiene dos partes: alguien fija qué tan cerca **quiere** estar de $L$, y la otra parte debe responder qué tan cerca de $a$ **basta** estar. La definición moderna lo plantea como un juego de dos jugadores.

> **Imagínalo así.** Una fábrica promete tornillos de 10 mm. El cliente exige una tolerancia: «quiero que se desvíen menos de $\varepsilon$». La fábrica responde con una tolerancia de su máquina: «si la máquina se ajusta a menos de $\delta$ del punto ideal, garantizo tu tolerancia». La promesa es seria si la fábrica puede responder a **cualquier** $\varepsilon$ que pida el cliente, por exigente que sea. Ese es el límite: para cada tolerancia en la salida hay una tolerancia en la entrada que la garantiza.

En el lenguaje del [capítulo 1](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html), «$f(x)$ a menos de $\varepsilon$ de $L$» es $|f(x)-L|<\varepsilon$, y «$x$ a menos de $\delta$ de $a$, sin ser $a$» es el entorno reducido $0<|x-a|<\delta$.

**Definición 2.1** (límite de una función). Sea $f$ definida en un entorno reducido de $a$. Se dice que $f$ **tiene límite** $L$ en $a$, y se escribe $\lim_{x\to a}f(x)=L$, si para todo $\varepsilon>0$ existe $\delta>0$ tal que

$$
0<|x-a|<\delta \implies |f(x)-L|<\varepsilon .\tag{2.3}
$$

En la gráfica, $\varepsilon$ dibuja una franja horizontal $L-\varepsilon<y<L+\varepsilon$ y $\delta$ una franja vertical $a-\delta<x<a+\delta$. La condición dice que, dentro de la franja vertical (salvo en la recta $x=a$), la curva no sale de la franja horizontal: la gráfica queda **dentro de la caja**.

*Diagrama: **La caja $\varepsilon$-$\delta$.** La gráfica de $f(x)=x^2$ cerca de $a=2$. Una franja horizontal naranja entre $4-\varepsilon$ y $4+\varepsilon$, y una franja vertical azul entre $2-\delta$ y $2+\delta$. Donde se cruzan está la caja: el tramo de la curva sobre la franja vertical queda dentro de ella. Rótulos para $\varepsilon$, $\delta$, $a$ y $L$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-4))

*Diagrama: **El juego del límite, paso a paso.** Dos jugadores, el retador y quien defiende el límite. ① El retador elige una tolerancia $\varepsilon>0$, tan chica como quiera. ② El defensor responde con un $\delta>0$. ③ El retador busca un $x$ con $0<|x-a|<\delta$ y $|f(x)-L|\ge\varepsilon$. Si lo encuentra, gana esa ronda; si no existe, gana el defensor. El límite vale $L$ si el defensor tiene una respuesta ganadora para **todo** $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-5))

> **Laboratorio interactivo: El juego ε-δ: elige un ε, mueve δ y mira si la gráfica queda dentro de la caja**
>
> Elige una función. El retador fija $\varepsilon$ (con el deslizador o con «Retador: nuevo ε», que lo achica); tú mueves $\delta$. Los tramos de la curva que salen de la caja se pintan de naranja. La lectura dice si ganaste la ronda y cuál es, más o menos, el mayor $\delta$ que sirve. En dos de las funciones el límite no existe: busca un $\varepsilon$ con el que el defensor siempre pierda.
>
> Las dos escalas son logarítmicas. La ventana se acerca sola a la caja: los rótulos de los bordes dan los valores.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/02-limites.html#02-lab-1

Demostrar un límite es dar la estrategia ganadora: una fórmula para $\delta$ en función de $\varepsilon$.

**Ejemplo 2.2** (una recta). $\lim_{x\to2}(3x+1)=7$. Dado $\varepsilon>0$, se busca $\delta$. Como $|(3x+1)-7|=|3x-6|=3|x-2|$, basta que $3|x-2|<\varepsilon$, es decir $|x-2|<\tfrac\varepsilon3$. Con $\delta=\tfrac\varepsilon3$: si $0<|x-2|<\delta$, entonces $|(3x+1)-7|=3|x-2|<3\delta=\varepsilon$. La pendiente 3 dice cuánto se amplifica el error de entrada.

**Ejemplo 2.3** (un cuadrado). $\lim_{x\to2}x^2=4$. Ahora $|x^2-4|=|x-2|\,|x+2|$, y el factor $|x+2|$ no es constante. El truco del [capítulo 1](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html) lo acota: si $|x-2|<1$, entonces $|x+2|<5$ y $|x^2-4|<5|x-2|$. Con $\delta=\min\!\big(1,\tfrac\varepsilon5\big)$, si $0<|x-2|<\delta$ valen a la vez $|x-2|<1$ y $|x-2|<\tfrac\varepsilon5$, así que $|x^2-4|<5\cdot\tfrac\varepsilon5=\varepsilon$.

Si $\varepsilon=0{,}1$, el ejemplo responde $\delta=0{,}02$: todo $x$ entre $1{,}98$ y $2{,}02$ tiene $x^2$ entre $3{,}9$ y $4{,}1$. Con $1{,}98^2=3{,}9204$ y $2{,}02^2=4{,}0804$ se comprueba, y se ve que $\delta=0{,}02$ es prudente: un $\delta$ algo mayor también serviría. La definición no pide el mejor $\delta$, solo uno.

Antes de calcular límites conviene saber que la palabra «el» está justificada.

**Teorema 2.4** (unicidad del límite). Si $\lim_{x\to a}f(x)=L$ y $\lim_{x\to a}f(x)=M$, entonces $L=M$.

La idea: si $L\ne M$, dos franjas de ancho menor que la mitad de la distancia entre ellos no se tocan, y $f(x)$ no puede estar en las dos a la vez.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-unicidad).** Supón $L\ne M$ y toma $\varepsilon=\tfrac{|L-M|}2>0$. Hay $\delta_1$ con $|f(x)-L|<\varepsilon$ si $0<|x-a|<\delta_1$, y $\delta_2$ con $|f(x)-M|<\varepsilon$ si $0<|x-a|<\delta_2$. Para un $x$ con $0<|x-a|<\min(\delta_1,\delta_2)$, que existe porque $f$ está definida en un entorno reducido de $a$, la desigualdad triangular da $|L-M|\le|L-f(x)|+|f(x)-M|<2\varepsilon=|L-M|$, una contradicción.

∎

Un límite que no existe también se demuestra con el juego: hay que dar un $\varepsilon$ con el que el defensor **siempre** pierde.

**Ejemplo 2.5** (la función signo no tiene límite en 0). Sea $\operatorname{sg}(x)=1$ si $x>0$ y $\operatorname{sg}(x)=-1$ si $x<0$. Para cualquier candidato $L$, el retador elige $\varepsilon=1$. Sea cual sea $\delta$, los puntos $x=\tfrac\delta2$ y $x=-\tfrac\delta2$ están en el entorno reducido y dan $1$ y $-1$. Si los dos estuvieran a menos de 1 de $L$, por la desigualdad triangular $2=|1-(-1)|\le|1-L|+|L+1|<2$, imposible. Ningún $L$ sirve.

## Límites laterales, límites infinitos y límites en el infinito

La función signo no tiene límite en 0, pero tiene algo: por la derecha se acerca a $1$ y por la izquierda a $-1$. Los límites laterales miran un solo lado.

**Definición 2.6** (límites laterales). $\lim_{x\to a^+}f(x)=L$ (**límite por la derecha**, *right-hand limit*) si para todo $\varepsilon>0$ hay $\delta>0$ tal que $a<x<a+\delta\implies|f(x)-L|<\varepsilon$. El **límite por la izquierda** $\lim_{x\to a^-}f(x)$ se define igual con $a-\delta<x<a$.

**Proposición 2.7**. $\lim_{x\to a}f(x)=L$ si y solo si existen los dos límites laterales y los dos valen $L$.

**Demostración · [Proposición 2.7](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-lat-iguales).** Si el límite vale $L$, el mismo $\delta$ sirve para cada lado, porque $a<x<a+\delta$ y $a-\delta<x<a$ son partes de $0<|x-a|<\delta$. Recíprocamente, dado $\varepsilon$, sean $\delta_+$ y $\delta_-$ los de cada lado; con $\delta=\min(\delta_+,\delta_-)$, todo $x$ con $0<|x-a|<\delta$ está en uno de los dos lados y cumple $|f(x)-L|<\varepsilon$.

∎

Un ejemplo: $\tfrac{|x|}x$ es la función signo para $x\ne0$, con laterales $1$ y $-1$ en 0. Y no siempre hay laterales: $\operatorname{sen}(1/x)$ no tiene ni siquiera límite por la derecha en 0, porque oscila en cualquier intervalo $(0,\delta)$.

> **Laboratorio interactivo: Desliza x hacia a por la izquierda y por la derecha en una función a trozos y mira si las dos flechas llegan al mismo valor**
>
> Elige una función a trozos y achica la distancia $h$ al punto $a=1$ con el deslizador (va en escala logarítmica, de 1 a 0,001) o con «Acercar». Dos flechas recorren la curva desde $a-h$ y desde $a+h$, y la tabla anota $f(a-h)$ y $f(a+h)$. La lectura dice a qué valor se acerca cada lado y si el límite existe.
>
> La escala de h es logarítmica: de 1 a 0,001. La flecha naranja viene por la izquierda y la verde por la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/02-limites.html#02-lab-3

Si $f(x)$ crece sin cota cerca de $a$, no hay número $L$, pero el comportamiento es claro. La definición cambia la tolerancia $\varepsilon$ por una altura $M$ que hay que superar.

**Definición 2.8** (límites infinitos y en el infinito). $\lim_{x\to a}f(x)=+\infty$ si para todo $M>0$ hay $\delta>0$ con $0<|x-a|<\delta\implies f(x)>M$; con $f(x)<-M$ se define $-\infty$. Y $\lim_{x\to+\infty}f(x)=L$ si para todo $\varepsilon>0$ hay $N$ tal que $x>N\implies|f(x)-L|<\varepsilon$.

Por ejemplo, $\lim_{x\to0}\tfrac1{x^2}=+\infty$: dado $M$, con $\delta=\tfrac1{\sqrt M}$, si $0<|x|<\delta$ entonces $x^2<\tfrac1M$ y $\tfrac1{x^2}>M$. En cambio $\tfrac1x$ tiene $\lim_{x\to0^+}\tfrac1x=+\infty$ y $\lim_{x\to0^-}\tfrac1x=-\infty$: laterales infinitos de signos distintos. En el otro extremo, $\lim_{x\to+\infty}\tfrac1x=0$: dado $\varepsilon$, con $N=\tfrac1\varepsilon$, si $x>N$ entonces $0<\tfrac1x<\varepsilon$. Decir que el límite es $+\infty$ no dice que el límite exista como número: dice de qué manera no existe.

*Diagrama: **Tres maneras de irse lejos.** A la izquierda, $\tfrac1{x^2}$, que sube sin cota por los dos lados de $0$: límite $+\infty$, con una altura $M$ y su $\delta$ marcados. En el centro, $\tfrac1x$, que sube por la derecha y baja por la izquierda: laterales $+\infty$ y $-\infty$. A la derecha, $\tfrac1x$ para $x$ grande, que se pega al eje: límite $0$ en el infinito, con una franja $\varepsilon$ y el umbral $N$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-6))

Estas son las asíntotas que el [capítulo 7 de Funciones](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html) describe sin límites: una recta $x=a$ es **asíntota vertical** si algún lateral en $a$ es infinito, y $y=L$ es **asíntota horizontal** si $f$ tiende a $L$ en $+\infty$ o en $-\infty$.

## Álgebra de límites y el teorema del sándwich

Demostrar cada límite con $\varepsilon$ y $\delta$ sería agotador. Las reglas de esta sección permiten armar límites complicados con piezas sencillas.

**Teorema 2.9** (álgebra de límites). Si $\lim_{x\to a}f(x)=L$ y $\lim_{x\to a}g(x)=M$, entonces

$$
\lim_{x\to a}\big(f+g\big)=L+M,\qquad \lim_{x\to a}\big(f\,g\big)=LM,\qquad \lim_{x\to a}\frac fg=\frac LM\ \text{ si } M\ne0,
$$

y $\lim_{x\to a}c\,f(x)=cL$ para toda constante $c$.

La idea de la suma es repartir la tolerancia en dos mitades, como en [la cuenta del capítulo 1](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html); la del producto, acotar un factor.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-algebra).** **Suma.** Dado $\varepsilon>0$, hay $\delta_1$ con $|f(x)-L|<\tfrac\varepsilon2$ y $\delta_2$ con $|g(x)-M|<\tfrac\varepsilon2$ en sus entornos reducidos. Con $\delta=\min(\delta_1,\delta_2)$, la desigualdad triangular da $|(f+g)(x)-(L+M)|\le|f(x)-L|+|g(x)-M|<\varepsilon$.

**Producto.** Se escribe $fg-LM=f\,(g-M)+M\,(f-L)$. Con $\varepsilon=1$ en la definición para $f$, hay un entorno donde $|f(x)-L|<1$, y ahí $|f(x)|<|L|+1$. Dado $\varepsilon>0$, se achica el entorno para que además $|g(x)-M|<\tfrac{\varepsilon}{2(|L|+1)}$ y $|f(x)-L|<\tfrac{\varepsilon}{2(|M|+1)}$. Entonces

$$
|f g-LM|\le|f|\,|g-M|+|M|\,|f-L|<(|L|+1)\tfrac{\varepsilon}{2(|L|+1)}+|M|\tfrac{\varepsilon}{2(|M|+1)}<\varepsilon .
$$

**Cociente.** Basta ver que $\tfrac1g\to\tfrac1M$ y usar el producto. Con $\varepsilon=\tfrac{|M|}2$ hay un entorno donde $|g(x)-M|<\tfrac{|M|}2$, y ahí $|g(x)|>\tfrac{|M|}2$ por la forma (ii) de la desigualdad triangular. Entonces $\big|\tfrac1g-\tfrac1M\big|=\tfrac{|M-g|}{|g|\,|M|}<\tfrac{2}{M^2}|g-M|$, y basta pedir $|g-M|<\tfrac{M^2}2\varepsilon$. El múltiplo $cf$ es el producto con la función constante $c$.

∎

Con $\lim_{x\to a}x=a$ (tómese $\delta=\varepsilon$) y las constantes, el teorema da todo polinomio: $\lim_{x\to a}p(x)=p(a)$. Y para un cociente de polinomios con denominador no nulo en $a$, el límite se obtiene **sustituyendo**: $\lim_{x\to2}\tfrac{x^2+1}{x-3}=\tfrac5{-1}=-5$. Que se pueda sustituir es lo que el [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html) llama continuidad. Un contraejemplo de la regla del cociente: con $M=0$ no se aplica, y $\tfrac{x^2-1}{x-1}$ en $x=1$ es justamente ese caso.

Cuando una función es difícil de tratar directamente, a veces se la puede **encerrar** entre dos más simples.

**Teorema 2.10** (teorema del sándwich). Si $g(x)\le f(x)\le h(x)$ para todo $x$ de un entorno reducido de $a$, y $\lim_{x\to a}g(x)=\lim_{x\to a}h(x)=L$, entonces $\lim_{x\to a}f(x)=L$.

La idea: si el pan de arriba y el de abajo llegan al mismo lugar, el relleno no tiene adónde escaparse.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-sandwich).** Dado $\varepsilon>0$, hay un $\delta$ (el menor de tres: el del entorno de la hipótesis y los de $g$ y $h$) tal que, si $0<|x-a|<\delta$, se cumplen $g(x)\le f(x)\le h(x)$, $L-\varepsilon<g(x)$ y $h(x)<L+\varepsilon$. Encadenando, $L-\varepsilon<g(x)\le f(x)\le h(x)<L+\varepsilon$, es decir $|f(x)-L|<\varepsilon$.

∎

**Ejemplo 2.11** (x² sen(1/x)). La función $f(x)=x^2\operatorname{sen}(1/x)$ oscila infinitas veces cerca de 0, y $\operatorname{sen}(1/x)$ no tiene límite. Pero $|\operatorname{sen}(1/x)|\le1$, así que $-x^2\le f(x)\le x^2$ para todo $x\ne0$. Como $\pm x^2\to0$, el sándwich da $\lim_{x\to0}x^2\operatorname{sen}(1/x)=0$. El factor $x^2$ aplasta la oscilación.

*Diagrama: **El sándwich de $x^2\operatorname{sen}(1/x)$.** Entre $x=-0{,}5$ y $0{,}5$, la parábola $y=x^2$ en verde arriba, $y=-x^2$ en verde abajo y, entre ellas, la curva $x^2\operatorname{sen}(1/x)$ en azul, que oscila cada vez más rápido y toca las dos cotas. Las tres pasan por el origen, el límite común.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-7))

> **Laboratorio interactivo: El sándwich: mueve las dos cotas de x² sen(1/x) y mira cómo atrapan el límite**
>
> Mueve el factor de la cota de arriba, $k\,x^2$, y el de la de abajo, $-m\,x^2$. Si alguno es menor que 1, la curva se escapa y sus fugas se pintan de naranja: ya no es un sándwich. Con el deslizador de acercamiento, mira la ventana encogerse alrededor del 0: las cotas válidas arrastran la curva hacia el límite.
>
> La escala vertical acompaña a la ventana: va de −w² a w², así que la forma se repite al acercar.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/02-limites.html#02-lab-2

## Límites notables: sen x / x y (1 + 1/x)ˣ

Dos límites aparecen tanto que conviene tenerlos demostrados. El primero es la base de las derivadas trigonométricas del [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html).

**Lema 2.12** (seno, arco y tangente). Para $0<x<\tfrac\pi2$ (en radianes), $\operatorname{sen}x<x<\tan x$.

**Demostración · [Lema 2.12](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-sen-x-tan).** En el círculo de radio 1 con centro $O$, sea $A=(1,0)$, $P=(\cos x,\operatorname{sen}x)$ y $T=(1,\tan x)$, el punto donde la recta $OP$ corta a la tangente vertical en $A$. El triángulo $OAP$ está dentro del sector circular $OAP$, que está dentro del triángulo $OAT$. Sus áreas son $\tfrac12\operatorname{sen}x$, $\tfrac12x$ (el área de un sector de ángulo $x$ en un círculo de radio 1) y $\tfrac12\tan x$. Comparando áreas, $\operatorname{sen}x<x<\tan x$.

∎

*Diagrama: **Tres áreas encajadas.** Un cuarto del círculo unitario con centro $O$, el punto $A=(1,0)$, el punto $P$ sobre el círculo a un ángulo $x$ y el punto $T$ sobre la recta vertical $x=1$. Sombreados de menor a mayor: el triángulo $OAP$ (área $\tfrac12\operatorname{sen}x$), el sector $OAP$ (área $\tfrac12x$) y el triángulo $OAT$ (área $\tfrac12\tan x$). El segmento vertical de $P$ al eje mide $\operatorname{sen}x$, el arco mide $x$ y el segmento $AT$ mide $\tan x$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-8))

**Teorema 2.13** (primer límite notable)

$$
\lim_{x\to0}\frac{\operatorname{sen}x}{x}=1 .\tag{2.4}
$$

La idea: dividir el lema por $\operatorname{sen}x$ deja $\tfrac{\operatorname{sen}x}x$ entre $\cos x$ y $1$, y $\cos x\to1$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-senx-x).** Para $0<x<\tfrac\pi2$, el [Lema 2.12](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-sen-x-tan) da $1<\tfrac{x}{\operatorname{sen}x}<\tfrac1{\cos x}$, y al invertir, $\cos x<\tfrac{\operatorname{sen}x}{x}<1$. Las dos expresiones son pares, así que la desigualdad vale también para $-\tfrac\pi2<x<0$. Falta $\lim_{x\to0}\cos x=1$: como $1-\cos x=2\operatorname{sen}^2\tfrac x2$ y, por el lema, $|\operatorname{sen}\tfrac x2|\le\tfrac{|x|}2$, se tiene $0\le1-\cos x\le\tfrac{x^2}2$, y el sándwich da $1-\cos x\to0$. Otro sándwich, con $\cos x$ y $1$, da [(2.4)](https://aaramirez.github.io/mate-calculo/02-limites.html#eq:c02-senx).

∎

> **Laboratorio interactivo: Achica el ángulo en el círculo unitario y mira el seno, el arco y la tangente quedar encerrados hasta que sen x / x tiende a 1**
>
> Mueve el ángulo $x$ (en radianes) desde 1,5 hasta 0,01. A la izquierda, el círculo con el seno en naranja, el arco en azul y la tangente en verde; se amplía solo cuando el ángulo es chico. A la derecha, la gráfica de $\tfrac{\operatorname{sen}x}x$ entre $\cos x$ y $1$, con el punto actual. La lectura da los tres largos y el cociente.
>
> La escala del ángulo es logarítmica, de 1,5 a 0,01. Con ángulos chicos el círculo se amplía cerca de A: el factor de aumento aparece arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/02-limites.html#02-lab-4

El límite depende de medir en radianes: en grados, $\tfrac{\operatorname{sen}x^\circ}{x}\to\tfrac\pi{180}$. Dos consecuencias se obtienen con el álgebra de límites:

$$
\lim_{x\to0}\frac{\operatorname{sen}3x}{x}=3\lim_{u\to0}\frac{\operatorname{sen}u}{u}=3,\qquad \lim_{x\to0}\frac{1-\cos x}{x^2}=\lim_{x\to0}\frac{\operatorname{sen}^2x}{x^2(1+\cos x)}=\frac12 .\tag{2.5}
$$

En la primera se cambió $u=3x$, que tiende a 0 cuando $x$ tiende a 0; en la segunda se multiplicó arriba y abajo por $1+\cos x$.

El segundo límite notable define un número.

**Teorema 2.14** (segundo límite notable). El límite

$$
\lim_{x\to+\infty}\left(1+\frac1x\right)^{x}\tag{2.6}
$$

existe; su valor es el **número $e$** $=2{,}718281828\ldots$

La demostración de que el límite existe usa que una sucesión creciente y acotada converge, una consecuencia de la completitud de los reales; está en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html), y el [capítulo 8 de Funciones](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html) presenta $e$ por primera vez. Aquí se lee en una tabla: con $x=1$, $10$, $100$, $1000$ y $10^6$, la expresión vale $2$, $2{,}5937$, $2{,}7048$, $2{,}7169$ y $2{,}7182805$. Se acerca despacio: con un millón el error todavía está en la sexta cifra.

*Diagrama: **$(1+1/x)^x$ sube hacia $e$.** La gráfica de $(1+1/x)^x$ para $x$ entre $0{,}5$ y $30$, creciente y cada vez más plana, con la asíntota horizontal $y=e\approx2{,}718$ punteada. Puntos marcados en $x=1$ (valor 2), $x=2$ ($2{,}25$), $x=5$ ($2{,}488$) y $x=20$ ($2{,}653$). Al costado, la lectura del interés compuesto: un capital al 100 % anual capitalizado $n$ veces al año rinde $(1+1/n)^n$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-9))

La expresión tiene una lectura financiera, la que Jakob Bernoulli estudió en 1683: un peso prestado al 100 % anual, con el interés capitalizado $n$ veces al año, se convierte en $(1+\tfrac1n)^n$ pesos. Capitalizar más seguido rinde más, pero no sin tope: el tope es $e$. La forma $1^\infty$ es engañosa: la base tiende a 1 y el exponente a infinito, y el resultado no es 1.

## Indeterminaciones sencillas y cómo levantarlas

El álgebra de límites falla en unos pocos casos: cuando aparece $\tfrac00$, $\tfrac\infty\infty$, $\infty-\infty$, $0\cdot\infty$ o $1^\infty$. Se llaman **indeterminaciones** (*indeterminate forms*) porque la forma sola no decide el resultado: $\tfrac{x}{x}$, $\tfrac{x^2}{x}$ y $\tfrac{x}{x^2}$ son todas $\tfrac00$ en 0 y sus límites son $1$, $0$ y no existe. Para levantarlas se transforma la expresión en otra igual para $x\ne a$ cuyo límite sí se pueda calcular.

**Factorizar.** Si numerador y denominador se anulan en $a$, los dos tienen el factor $x-a$ y se puede simplificar:

$$
\lim_{x\to2}\frac{x^2-4}{x-2}=\lim_{x\to2}\frac{(x-2)(x+2)}{x-2}=\lim_{x\to2}(x+2)=4 .
$$

Simplificar es legítimo porque el límite no mira $x=2$, donde la simplificación no valdría.

**Racionalizar.** Con raíces, se multiplica por el conjugado:

$$
\lim_{x\to4}\frac{\sqrt x-2}{x-4}=\lim_{x\to4}\frac{(\sqrt x-2)(\sqrt x+2)}{(x-4)(\sqrt x+2)}=\lim_{x\to4}\frac1{\sqrt x+2}=\frac14 .
$$

**Dividir por la mayor potencia.** Con $\tfrac\infty\infty$ en el infinito, se divide arriba y abajo por la mayor potencia del denominador:

$$
\lim_{x\to\infty}\frac{3x^2+1}{x^2-5}=\lim_{x\to\infty}\frac{3+1/x^2}{1-5/x^2}=\frac{3}{1}=3 .
$$

Si el grado de arriba es menor, el límite es 0; si es mayor, es infinito.

**Usar un límite notable.** $\tfrac{\operatorname{sen}3x}{x}$ y $\tfrac{1-\cos x}{x^2}$ se resolvieron en [(2.5)](https://aaramirez.github.io/mate-calculo/02-limites.html#eq:c02-consecuencias).

*Diagrama: **Árbol de decisión para una indeterminación.** Arriba, «sustituye $x=a$». Si da un número, ese es el límite. Si da $\tfrac{c}{0}$ con $c\ne0$, mira los laterales: es $\pm\infty$ o no existe. Si da $\tfrac00$: ¿hay polinomios? factoriza; ¿hay raíces? multiplica por el conjugado; ¿hay senos o cosenos? busca $\tfrac{\operatorname{sen}u}u$. Si da $\tfrac\infty\infty$ en el infinito, divide por la mayor potencia. Cada rama termina en «vuelve a sustituir».* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/02-limites.html#02-diagrama-10))

> **Laboratorio interactivo: Predice si el límite da 0, infinito u otro número en diez indeterminaciones 0/0 e ∞/∞, y compruébalo factorizando paso a paso**
>
> Elige una de las diez indeterminaciones y predice: ¿el límite es 0, infinito u otro número? «Comprobar» muestra la técnica, los pasos del álgebra y la gráfica cerca del punto, con el límite marcado. El marcador cuenta tus aciertos.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/02-limites.html#02-lab-5

### Práctica (en la terminal): Límites con SymPy y una tabla de NumPy que engaña

Vas a calcular con `sympy.limit` los límites notables y las diez indeterminaciones del laboratorio, y a compararlos con una tabla de valores en NumPy. Usa la carpeta `calculo` del [capítulo 1](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html); si no la tienes, créala y prepara su entorno así.

```
# Windows
mkdir $HOME\calculo
cd $HOME\calculo
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy

# macOS y Linux
mkdir -p ~/calculo
cd ~/calculo
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy
```

1. Guarda este programa como `limites.py` dentro de `calculo` y ejecútalo con `python limites.py`.

```
"""Límites del capítulo 2: SymPy (exacto) contra una tabla de NumPy (coma flotante)."""
import numpy as np
from sympy import cos, limit, oo, sin, sqrt, symbols

x = symbols("x")

casos = [
    ("(x^2-4)/(x-2)", (x**2 - 4) / (x - 2), 2),
    ("(x^3-1)/(x-1)", (x**3 - 1) / (x - 1), 1),
    ("(x^2-2x+1)/(x-1)", (x**2 - 2 * x + 1) / (x - 1), 1),
    ("x^2/x^4", x**2 / x**4, 0),
    ("(sqrt(x)-2)/(x-4)", (sqrt(x) - 2) / (x - 4), 4),
    ("(sqrt(1+x)-1)/x", (sqrt(1 + x) - 1) / x, 0),
    ("(3x^2+1)/(x^2-5)", (3 * x**2 + 1) / (x**2 - 5), oo),
    ("(2x+1)/(x^2+1)", (2 * x + 1) / (x**2 + 1), oo),
    ("x^3/(x^2+1)", x**3 / (x**2 + 1), oo),
    ("sen(3x)/x", sin(3 * x) / x, 0),
    ("sen(x)/x", sin(x) / x, 0),
    ("(1-cos x)/x^2", (1 - cos(x)) / x**2, 0),
    ("(1+1/x)^x", (1 + 1 / x) ** x, oo),
]
print("Límites exactos con SymPy")
for nombre, expr, a in casos:
    print(f"  {nombre:20} x -> {str(a):3}  {limit(expr, x, a)}")

print("\nTabla de (1 - cos x)/x^2 en coma flotante (el límite es 0.5)")
for h in [1e-1, 1e-3, 1e-5, 1e-7, 1e-8, 1e-9]:
    print(f"  x = {h:.0e}   {(1 - np.cos(h)) / h**2:.10f}")

print("\nTabla de (1 + 1/x)^x (el límite es e = 2.718281828...)")
for n in [1e2, 1e6, 1e12, 1e15, 1e16]:
    print(f"  x = {n:.0e}   {(1 + 1 / n) ** n:.10f}")
```

2. Compara la columna de SymPy con lo que predijiste en el laboratorio.

**Qué observar:** SymPy da los valores exactos (`4`, `3`, `0`, `oo`, `1/4`, `1/2`, `3`, `0`, `oo`, `3`, `1`, `1/2`, `E`). La tabla de $(1-\cos x)/x^2$ va bien hasta $x=10^{-5}$ y después se arruina: en $10^{-7}$ da `0.4996003611`, en $10^{-8}$ da `0.0000000000` y en $10^{-9}$ otra vez `0`, porque $\cos x$ queda tan cerca de 1 que la resta $1-\cos x$ pierde todas las cifras. La de $(1+1/x)^x$ se acerca a $e$ hasta $10^{6}$ (`2.7182804691`), pero en $10^{12}$ ya se pasó (`2.7185234960`), en $10^{15}$ da `3.0350352065` y en $10^{16}$ da `1.0000000000`: $1+10^{-16}$ ya es exactamente 1 en coma flotante. La tabla engaña por redondeo; el cálculo simbólico, no.

> **En la práctica.** **Límites en las computadoras.** `sympy.limit` no usa tablas: aplica el algoritmo de Gruntz (1996), que compara la velocidad con que crecen las partes de una expresión, y por eso da $\tfrac12$ donde la tabla de coma flotante da 0. Las calculadoras gráficas como Desmos y GeoGebra dibujan uniendo puntos muy juntos: un hueco como el de $\tfrac{x^2-1}{x-1}$ o una oscilación como la de $\operatorname{sen}(1/x)$ se ven bien o mal según la ventana. La diferenciación automática de PyTorch y JAX, que entrena redes neuronales, calcula derivadas sin pasar por el límite numérico, justamente para esquivar el redondeo de la práctica. Y el velocímetro de un carro moderno divide los pulsos del sensor de la rueda entre un lapso corto: una velocidad media que se toma por la instantánea.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Calcula $\lim_{x\to3}\dfrac{x^2-9}{x-3}$ y $\lim_{x\to\infty}\dfrac{5x^3-x}{2x^3+7}$.

**Pista.** Factoriza el primero; divide el segundo por $x^3$.

**Solución.** $\tfrac{(x-3)(x+3)}{x-3}=x+3\to6$. En el segundo, $\tfrac{5-1/x^2}{2+7/x^3}\to\tfrac52$.

**Ejercicio 2.2** ★☆☆. ¿Cuál fue la velocidad de Sofía en $t=2$? Calcula la velocidad media entre $2$ y $2+h$ y su límite.

**Pista.** $s(2)=160$. Desarrolla $s(2+h)=60(2+h)^2-10(2+h)^3$.

**Solución.** $s(2+h)=60(4+4h+h^2)-10(8+12h+6h^2+h^3)=160+120h-10h^3$, porque los términos en $h^2$ se cancelan. Así $\bar v(h)=120-10h^2\to120$ km/h, el máximo del viaje.

**Ejercicio 2.3** ★★☆. Demuestra con $\varepsilon$ y $\delta$ que $\lim_{x\to1}(5-2x)=3$.

**Pista.** $|(5-2x)-3|=2|x-1|$.

**Solución.** Dado $\varepsilon>0$, sea $\delta=\tfrac\varepsilon2$. Si $0<|x-1|<\delta$, entonces $|(5-2x)-3|=2|x-1|<2\delta=\varepsilon$.

**Ejercicio 2.4** ★★☆. Calcula los límites laterales de $f(x)=\dfrac{|x-2|}{x-2}$ en $x=2$. ¿Existe el límite?

**Pista.** Separa $x>2$ y $x<2$.

**Solución.** Si $x>2$, $f(x)=1$; si $x<2$, $f(x)=-1$. Los laterales son $1$ y $-1$, distintos, así que por la [Proposición 2.7](https://aaramirez.github.io/mate-calculo/02-limites.html#c02-lat-iguales) el límite no existe.

**Ejercicio 2.5** ★★☆. Calcula $\lim_{x\to0}\dfrac{\sqrt{x+9}-3}{x}$.

**Pista.** Multiplica por el conjugado $\sqrt{x+9}+3$.

**Solución.** $\tfrac{(x+9)-9}{x(\sqrt{x+9}+3)}=\tfrac1{\sqrt{x+9}+3}\to\tfrac16$.

**Ejercicio 2.6** ★★☆. Demuestra que $\lim_{x\to0}x\operatorname{sen}(1/x)=0$.

**Pista.** Encierra la función entre $-|x|$ y $|x|$.

**Solución.** Como $|\operatorname{sen}(1/x)|\le1$, se tiene $-|x|\le x\operatorname{sen}(1/x)\le|x|$ para $x\ne0$, y $\pm|x|\to0$. El sándwich da el resultado.

**Ejercicio 2.7** ★★★. Demuestra con $\varepsilon$ y $\delta$ que $\lim_{x\to3}x^2=9$.

**Pista.** Si $|x-3|<1$, entonces $|x+3|<7$. Toma $\delta=\min(1,\varepsilon/7)$.

**Solución.** Dado $\varepsilon>0$, sea $\delta=\min(1,\tfrac\varepsilon7)$. Si $0<|x-3|<\delta$, entonces $|x+3|\le|x-3|+6<7$ y $|x^2-9|=|x-3|\,|x+3|<7\cdot\tfrac\varepsilon7=\varepsilon$.

**Ejercicio 2.8** ★★★. Demuestra que $\lim_{x\to0}\operatorname{sen}(1/x)$ no existe.

**Pista.** Con $\varepsilon=\tfrac12$, busca en cualquier $(0,\delta)$ un punto donde el seno vale 1 y otro donde vale $-1$.

**Solución.** Para cualquier candidato $L$ toma $\varepsilon=\tfrac12$. Dado $\delta>0$, para $k$ grande los puntos $x_1=\tfrac{1}{\pi/2+2k\pi}$ y $x_2=\tfrac1{3\pi/2+2k\pi}$ están en $(0,\delta)$, con $\operatorname{sen}(1/x_1)=1$ y $\operatorname{sen}(1/x_2)=-1$. Si los dos estuvieran a menos de $\tfrac12$ de $L$, se tendría $2\le|1-L|+|L+1|<1$, absurdo.

**Ejercicio 2.9** ★★★. Demuestra que $\lim_{x\to0}\dfrac{\tan x}{x}=1$ y que $\lim_{x\to0}\dfrac{1-\cos x}{x}=0$.

**Pista.** $\tfrac{\tan x}{x}=\tfrac{\operatorname{sen}x}{x}\cdot\tfrac1{\cos x}$. Para el segundo, escribe $\tfrac{1-\cos x}{x}=x\cdot\tfrac{1-\cos x}{x^2}$.

**Solución.** Por el álgebra de límites, $\tfrac{\tan x}x\to1\cdot\tfrac11=1$, usando $\cos x\to1$. Y $\tfrac{1-\cos x}x=x\cdot\tfrac{1-\cos x}{x^2}\to0\cdot\tfrac12=0$ por [(2.5)](https://aaramirez.github.io/mate-calculo/02-limites.html#eq:c02-consecuencias).

## Con la IA

### Prompt para la IA: Juega el juego ε-δ conmigo

```
Elige una función sencilla, un punto $a$ y un límite $L$, y hazme de retador: dame un $\varepsilon$ y espera mi $\delta$. Comprueba si mi $\delta$ funciona y, si no, dame un $x$ que me haga perder. Después de tres rondas, pídeme una fórmula de $\delta$ en función de $\varepsilon$ y revisa mi demostración.
```

### Prompt para la IA: Revisa cómo levanto una indeterminación

```
Te voy a dar un límite $\tfrac00$ o $\tfrac\infty\infty$ y mis pasos para resolverlo. Revisa cada igualdad, dime si alguna simplificación solo vale para $x\ne a$ y si lo dije, y señala el primer paso equivocado sin darme el resultado.
```

## La idea clave

Un límite es una promesa: para cada tolerancia $\varepsilon$ hay una cercanía $\delta$ que la cumple. El límite mira a los vecinos de $a$, no a $a$, por eso existe aunque la función no esté definida ahí, y no existe si los dos lados llegan a valores distintos. Las reglas del álgebra de límites y el sándwich arman límites nuevos con piezas conocidas; $\tfrac{\operatorname{sen}x}x\to1$ y $(1+\tfrac1x)^x\to e$ son las dos piezas especiales. Una indeterminación no es un resultado, sino una señal de que hay que transformar la expresión.

## Pruébate

### Pruébate

- **¿Por qué la velocidad en un instante no se puede calcular como distancia entre tiempo?**
  Respuesta: Porque en un instante el tiempo transcurrido es cero y la fórmula da $\tfrac00$; hace falta el límite de las velocidades medias.
- **¿Importa el valor $f(a)$ para el límite en $a$?**
  Respuesta: No: la definición usa $0<|x-a|<\delta$ y nunca mira $x=a$.
- **¿Qué elige el retador y qué responde el defensor en el juego del límite?**
  Respuesta: El retador elige la tolerancia $\varepsilon$; el defensor responde con la cercanía $\delta$.
- **¿Cuándo existe el límite a partir de los laterales?**
  Respuesta: Cuando existen los dos límites laterales y son iguales.
- **¿Por qué $x^2\operatorname{sen}(1/x)\to0$ aunque $\operatorname{sen}(1/x)$ no tenga límite?**
  Respuesta: Porque queda entre $-x^2$ y $x^2$, que tienden a 0, y el sándwich obliga.
- **¿Por qué $\tfrac00$ no es un resultado?**
  Respuesta: Porque expresiones distintas con esa forma tienen límites distintos; hay que transformar la expresión para decidir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo definió Cauchy el límite en su *Cours d'analyse* de 1821 y qué le agregó Weierstrass?
   Pista: busca «Cauchy Cours d'analyse limit Weierstrass epsilon delta».
2. ¿Qué es un infinitésimo en el análisis no estándar de Abraham Robinson?
   Pista: busca «nonstandard analysis hyperreal numbers».
3. ¿Por qué el área de un sector circular de ángulo $x$ y radio 1 vale $\tfrac x2$, y por qué eso exige medir en radianes?
   Pista: busca «area of a circular sector radians».
4. ¿Qué es la cancelación catastrófica y cómo se reescribe $1-\cos x$ para evitarla?
   Pista: busca «catastrophic cancellation 1 - cos x».
5. ¿Qué es la función de Thomae y en qué puntos tiene límite?
   Pista: busca «Thomae function limit at every point».

## Para saber más

### Para saber más

- [SymPy: límites](https://docs.sympy.org/latest/tutorials/intro-tutorial/calculus.html) · el tutorial de cálculo con limit, diff e integrate, en inglés
- [OpenStax, la definición precisa de límite](https://openstax.org/books/calculus-volume-1/pages/2-5-the-precise-definition-of-a-limit) · el capítulo de Calculus Volume 1, libre, en inglés
- [Desmos, calculadora gráfica](https://www.desmos.com/calculator) · para mirar huecos, saltos y oscilaciones acercando la vista
- [Augustin-Louis Cauchy en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Cauchy/) · su vida y su Cours d'analyse, en inglés
- [Squeeze theorem](https://en.wikipedia.org/wiki/Squeeze_theorem) · el teorema del sándwich con ejemplos, en inglés
- [e (mathematical constant)](https://en.wikipedia.org/wiki/E_%28mathematical_constant%29) · la historia de e y el interés compuesto de Bernoulli, en inglés
