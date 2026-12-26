---
titulo: "Integrales impropias, la función gamma y la beta"
curso: "Cálculo en una variable"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integrales impropias, la función gamma y la beta

*Un carro que se queda sin gasolina rueda cada vez más despacio y su odómetro sigue sumando para siempre, pero el total no pasa de cierta cifra. Sumar durante un tiempo infinito, o sumar una función que se dispara en un punto, puede dar un número finito o puede no darlo. Este capítulo define esas integrales como límites, da criterios para decidir sin calcularlas y las usa para construir dos funciones que aparecen en toda la matemática aplicada: la gamma, que extiende el factorial a los números reales, y la beta, hecha de gammas. Al final, la condición que define a una densidad de probabilidad: área total igual a uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Primera especie: intervalos infinitos

La integral de los capítulos [8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html) y [9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) pide dos cosas: un intervalo $[a,b]$ acotado y una función acotada en él. Las sumas de Riemann necesitan las dos: con un intervalo infinito no se puede partir en un número finito de pedazos de ancho chico, y con una función que se dispara, un rectángulo puede tener altura tan grande como se quiera. Pero muchas preguntas naturales rompen una de las dos condiciones.

> **Imagínalo así.** Si cada día caminas la mitad de lo que te falta para llegar a la puerta, caminas todos los días, para siempre, y aun así nunca pasas de la puerta: infinitos pasos, distancia finita. Al revés, si cada día caminas un paso un poco más corto que el anterior pero no tanto, puedes terminar recorriendo cualquier distancia. Lo que decide no es que los pasos se achiquen, sino qué tan rápido lo hacen.

Un carro se queda sin gasolina a $120$ km/h y rueda libre; supón que su velocidad es $v(t)=120e^{-t}$ km/h. El odómetro nunca deja de avanzar, porque $v(t)>0$ siempre, pero en las primeras $R$ horas recorre

$$
\int_0^R120e^{-t}\,dt=120\bigl(1-e^{-R}\bigr)\ \text{km},
$$

que en $3$ horas son unos $114$ km y nunca llegan a $120$. Lo natural es decir que el recorrido total es el límite: $120$ km.

**Definición 12.1** (integral impropia de primera especie). Sea $f$ continua en $[a,\infty)$. La **integral impropia** (*improper integral*) de $f$ en $[a,\infty)$ es

$$
\int_a^\infty f(x)\,dx=\lim_{R\to\infty}\int_a^R f(x)\,dx,\tag{12.1}
$$

si el límite existe y es finito; entonces se dice que la integral **converge** (*converges*). Si no, **diverge** (*diverges*). Igual se define $\int_{-\infty}^bf=\lim_{R\to\infty}\int_{-R}^bf$. Y $\int_{-\infty}^{\infty}f$ converge si convergen $\int_{-\infty}^cf$ e $\int_c^\infty f$ para algún $c$, y vale la suma.

La elección de $c$ no importa: cambiar $c$ por $c'$ quita una integral propia $\int_c^{c'}f$ de un lado y la agrega al otro. Lo que sí importa es que los **dos** extremos se manejan por separado. Con $f(x)=x$, $\int_{-R}^{R}x\,dx=0$ para todo $R$, pero $\int_0^\infty x\,dx$ diverge, así que $\int_{-\infty}^\infty x\,dx$ diverge. Ese límite simétrico tiene nombre, **valor principal de Cauchy** (*Cauchy principal value*), y es otra cosa.

*Diagrama: **Dos maneras de ser impropia.** A la izquierda, el intervalo no termina: el área bajo $e^{-x}$ hasta $R$ es $1-e^{-R}$, y $R\to\infty$. A la derecha, la función no está acotada: el área bajo $1/\sqrt x$ desde $\varepsilon$ es $2-2\sqrt\varepsilon$, y $\varepsilon\to0^+$. En los dos casos, una integral propia y un límite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-1))

El ejemplo que sirve de vara de medir para todo el capítulo es la familia de potencias.

**Teorema 12.2** (la integral p en el infinito). $\displaystyle\int_1^\infty\frac{dx}{x^p}$ converge si y solo si $p>1$, y en ese caso vale $\dfrac{1}{p-1}$.

**Demostración · [Teorema 12.2](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-infinito).** Si $p\ne1$, $\int_1^Rx^{-p}\,dx=\dfrac{R^{1-p}-1}{1-p}$. Con $p>1$ el exponente $1-p$ es negativo, $R^{1-p}\to0$ y el límite es $\dfrac{-1}{1-p}=\dfrac1{p-1}$. Con $p<1$, $R^{1-p}\to\infty$ y la integral diverge. Con $p=1$, $\int_1^R\frac{dx}{x}=\ln R\to\infty$.

∎

Las curvas $1/x$ y $1/x^2$ se parecen a simple vista: las dos bajan hacia el eje. Pero hasta $R=10^6$ la primera acumula $13{,}8$ y sigue creciendo, y la segunda ya está en $0{,}999999$. **Que $f\to0$ no basta para converger**: tiene que hacerlo lo bastante rápido.

*Diagrama: **Casi iguales a la vista, opuestas en el infinito.** A la izquierda, $1/x$ y $1/x^2$ desde $x=1$. A la derecha, el área acumulada hasta $R=10$, $100$, $1000$ y $10^6$: $\ln R$ crece sin cota y $1-1/R$ se acerca a $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-2))

> **Laboratorio interactivo: Mueve el exponente p de ∫₁^∞ 1/xᵖ dx y mira el área acumulada estabilizarse o crecer sin fin**
>
> Mueve $p$ y el extremo $R$, que avanza en escala logarítmica hasta $10\,000$. A la izquierda está la curva $1/x^p$ con el área de $1$ a $R$ sombreada (si $R$ pasa de 12, la flecha avisa que sigue). A la derecha, la curva morada es $I(R)=\int_1^R x^{-p}\,dx$ en función de $R$, y si $p>1$ la línea verde marca su límite $1/(p-1)$. La lectura da $I(R)$, la primitiva y lo que falta para el límite.
>
> Fija R grande y mueve p a ambos lados de 1. Con p > 1 la curva de la derecha se aplana contra la línea verde; con p ≤ 1 sigue subiendo, aunque a veces muy despacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-lab-1

**Ejemplo 12.3** (toda la recta). $\displaystyle\int_{-\infty}^\infty\frac{dx}{1+x^2}$: con $c=0$, $\int_0^R\frac{dx}{1+x^2}=\arctan R\to\frac\pi2$, y por simetría el otro lado también vale $\frac\pi2$. La integral converge y vale $\pi$. La primitiva es el arcotangente del [capítulo 10 de Funciones](https://aaramirez.github.io/mate-funciones/10-trigonometricas-inversas.html), cuya asíntota horizontal $\pi/2$ hace todo el trabajo.

## Segunda especie: funciones no acotadas, e integrales mixtas

El otro problema aparece cuando la función se dispara dentro del intervalo o en un extremo. La receta es la misma: integrar donde todo está bien y tomar un límite.

**Definición 12.4** (integral impropia de segunda especie). Sea $f$ continua en $(a,b]$ y no acotada cerca de $a$. Se define

$$
\int_a^b f(x)\,dx=\lim_{\varepsilon\to0^+}\int_{a+\varepsilon}^b f(x)\,dx,\tag{12.2}
$$

si el límite existe y es finito, y análogamente si el problema está en $b$. Si $f$ no está acotada cerca de un punto interior $c$, la integral converge solo si convergen $\int_a^cf$ e $\int_c^bf$ por separado.

**Teorema 12.5** (la integral p cerca de cero). $\displaystyle\int_0^1\frac{dx}{x^p}$ converge si y solo si $p<1$, y en ese caso vale $\dfrac{1}{1-p}$.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-cero).** Para $p\ne1$, $\int_\varepsilon^1x^{-p}\,dx=\dfrac{1-\varepsilon^{1-p}}{1-p}$. Si $p<1$, $\varepsilon^{1-p}\to0$ y el límite es $\dfrac1{1-p}$. Si $p>1$, $\varepsilon^{1-p}=1/\varepsilon^{p-1}\to\infty$. Si $p=1$, $\int_\varepsilon^1\frac{dx}{x}=-\ln\varepsilon\to\infty$.

∎

Los dos teoremas tienen la frontera en el mismo lugar pero del lado contrario. Cerca de $0$, $1/x^p$ es más chica (y converge) cuando $p$ es chico; cerca del infinito, cuando $p$ es grande. Una consecuencia sale gratis.

**Corolario 12.6** (ningún p sirve en todo (0, ∞)). $\displaystyle\int_0^\infty\frac{dx}{x^p}$ diverge para todo $p$.

**Demostración · [Corolario 12.6](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-nunca).** Converger en $(0,1]$ pide $p<1$ y converger en $[1,\infty)$ pide $p>1$. Ningún $p$ cumple las dos, y la integral en $(0,\infty)$ converge solo si convergen los dos pedazos.

∎

*Diagrama: **La frontera está en $p=1$, pero de lados opuestos.** Una recta para $p$ con dos franjas: arriba, $\int_0^1dx/x^p$ converge a la izquierda de $1$; abajo, $\int_1^\infty dx/x^p$ converge a la derecha. En $p=1$ fallan las dos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-3))

> **Laboratorio interactivo: Lado a lado, ∫₀¹ 1/xᵖ dx y ∫₁^∞ 1/xᵖ dx: mueve p y mira que nunca convergen las dos a la vez**
>
> Mueve $p$ y el control $k$, que acerca a los dos problemas a la vez: $\varepsilon=10^{-k}$ en el panel de la izquierda y $R=10^k$ en el de la derecha. La lectura da las dos áreas, cuál converge y a qué, y por qué la integral en todo $(0,\infty)$ diverge.
>
> Sube k para acercarte a los dos problemas a la vez (ε hacia 0 a la izquierda, R hacia ∞ a la derecha). Para cada p, mira cuál de las dos áreas se estabiliza.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-lab-4

**Ejemplo 12.7** (el logaritmo cerca de cero). $\ln x$ no está acotada cerca de $0$. Por partes ([capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)), $\int_\varepsilon^1\ln x\,dx=\bigl[x\ln x-x\bigr]_\varepsilon^1=-1-\varepsilon\ln\varepsilon+\varepsilon$. Por L'Hôpital ([capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)), $\varepsilon\ln\varepsilon=\frac{\ln\varepsilon}{1/\varepsilon}\to0$, así que $\int_0^1\ln x\,dx=-1$: un área finita bajo una curva que baja sin fondo.

La segunda especie tiene una trampa que conviene ver una vez. La función $1/x^2$ es positiva en $[-1,1]$ salvo en $0$, donde no está definida. Si se aplica la regla de Barrow sin mirar, $\bigl[-1/x\bigr]_{-1}^{1}=-1-1=-2$: un área **negativa** para una función positiva. El error es que Barrow pide continuidad en todo el intervalo. Bien hecho, $\int_\varepsilon^1\frac{dx}{x^2}=\frac1\varepsilon-1\to\infty$, así que ya un lado diverge, y la integral también.

*Diagrama: **La trampa de Barrow.** A la izquierda, $1/x^2$ en $[-1,1]$, con un pico infinito en $0$. A la derecha, la cuenta mal hecha, que da $-2$, y la bien hecha: partir en $0$ y tomar límites, y un lado ya diverge.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-4))

Una integral **mixta** tiene problemas de las dos especies a la vez, y se parte en pedazos con uno solo cada uno. Por ejemplo, $\int_0^\infty\frac{e^{-x}}{\sqrt x}\,dx$ es no acotada en $0$ y tiene intervalo infinito: se parte en $1$. En $(0,1]$, $\frac{e^{-x}}{\sqrt x}\le\frac1{\sqrt x}$; en $[1,\infty)$, $\frac{e^{-x}}{\sqrt x}\le e^{-x}$. Los dos pedazos convergen, como se precisa en la sección siguiente, y la sección de la función gamma calcula el total: $\sqrt\pi$.

El [capítulo 11](https://aaramirez.github.io/mate-calculo/11-aplicaciones-de-la-integral.html) dejó otra pendiente: la longitud del semicírculo $y=\sqrt{1-x^2}$ lleva a $\int_{-1}^1\frac{dx}{\sqrt{1-x^2}}$, no acotada en los dos extremos. Con la primitiva $\arcsen x$, $\lim_{\varepsilon\to0^+}\bigl[\arcsen x\bigr]_{-1+\varepsilon}^{1-\varepsilon}=\frac\pi2-\bigl(-\frac\pi2\bigr)=\pi$: media circunferencia de radio $1$.

## Criterios de comparación y de comparación por límite

Casi nunca se conoce una primitiva: $e^{-x^2}$ no tiene una elemental ([capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)). Pero para saber si la integral converge no hace falta calcularla: basta compararla con otra que se conozca, como se compara un sueldo con un precio sin saber las cifras exactas.

**Teorema 12.8** (criterio de comparación). Sean $f$ y $g$ continuas en $[a,\infty)$ con $0\le f(x)\le g(x)$ para todo $x\ge a$.

1. Si $\int_a^\infty g$ converge, $\int_a^\infty f$ converge.
2. Si $\int_a^\infty f$ diverge, $\int_a^\infty g$ diverge.

La idea: el área acumulada de una función no negativa solo puede crecer; si una cota le impide pasar de cierto número, se estabiliza.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-comparacion).** Sea $F(R)=\int_a^Rf$. Como $f\ge0$, $F$ es creciente en $R$. Si $\int_a^\infty g=G$ converge, también $\int_a^Rg$ crece hacia $G$, de modo que $F(R)\le\int_a^Rg\le G$ para todo $R$: $F$ es creciente y acotada. Sea $S=\sup_{R\ge a}F(R)$, que existe por el axioma del supremo ([capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html)). Dado $\varepsilon>0$, hay un $R_0$ con $F(R_0)>S-\varepsilon$, y para $R\ge R_0$, $S-\varepsilon<F(R_0)\le F(R)\le S$. Así $F(R)\to S$ y la integral de $f$ converge. La parte 2 es la contrarrecíproca de la 1.

∎

Dos cosas hacen falta para usarlo. La desigualdad solo necesita valer **desde algún punto**: lo que pasa en un intervalo acotado es una integral propia y no cambia la convergencia. Y el criterio solo concluye en dos casos: una cota **convergente por encima**, o una **divergente por debajo**. Estar debajo de algo con área infinita, o encima de algo con área finita, no dice nada.

**Ejemplo 12.9** (una que converge y una que diverge). **$\int_1^\infty e^{-x^2}dx$ converge**: para $x\ge1$, $x^2\ge x$, así que $0\le e^{-x^2}\le e^{-x}$, y $\int_1^\infty e^{-x}dx=1/e$. (Su valor, $0{,}1394$, sale de la función de error, no de una primitiva elemental.)

**$\int_1^\infty\frac{dx}{x+\sqrt x}$ diverge**: para $x\ge1$, $\sqrt x\le x$, así que $\frac1{x+\sqrt x}\ge\frac1{2x}$, y $\int_1^\infty\frac{dx}{2x}$ diverge.

*Diagrama: **Comparar.** A la izquierda, $e^{-x^2}$ bajo la cota convergente $e^{-x}$. A la derecha, $1/(x+\sqrt x)$ sobre la cota divergente $1/(2x)$. En cada caso la cota decide.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-6))

Encontrar la desigualdad exacta puede ser incómodo. Muchas veces basta saber que dos funciones se parecen en el infinito.

**Teorema 12.10** (comparación por límite). Sean $f,g>0$ continuas en $[a,\infty)$ con $\displaystyle\lim_{x\to\infty}\frac{f(x)}{g(x)}=L$, $0<L<\infty$. Entonces $\int_a^\infty f$ e $\int_a^\infty g$ convergen las dos o divergen las dos.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-limite).** Con $\varepsilon=L/2$ en la definición de límite, hay un $M\ge a$ tal que $\frac L2<\frac{f(x)}{g(x)}<\frac{3L}2$ para $x\ge M$, es decir $\frac L2g(x)\le f(x)\le\frac{3L}2g(x)$. Si $\int g$ converge, la desigualdad de la derecha y el [Teorema 12.8](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-comparacion) dan que $\int_M^\infty f$ converge; si diverge, la de la izquierda da que $\int_M^\infty f$ diverge. El tramo $[a,M]$ es una integral propia.

∎

Así, $\int_1^\infty\frac{x+1}{x^3+2}\,dx$ converge, porque el cociente con $1/x^2$ tiende a $1$; y $\int_1^\infty\frac{dx}{\sqrt{x+1}}$ diverge, porque se parece a $1/\sqrt x$. Los mismos criterios valen para la segunda especie, comparando con $1/x^p$ cerca del punto problemático: $\int_0^1\frac{\cos x}{\sqrt x}\,dx$ converge porque $0\le\frac{\cos x}{\sqrt x}\le\frac1{\sqrt x}$.

> **Laboratorio interactivo: Criterio de comparación: dibuja una cota encima de f y mira que si su área es finita la de f también; debajo de una divergente, al revés**
>
> Elige $f$, el lado de la cota (encima o debajo) y la cota $g(x)=c/x^p$ con sus dos deslizadores. El tercer deslizador dice desde qué $x=a$ se pide la desigualdad. La zona entre las curvas se pinta de verde donde la desigualdad vale y de naranja donde falla. La lectura dice si la comparación es válida, si concluye algo y qué, y da el valor de $\int_1^\infty f$ para comprobar.
>
> Busca una cota que sirva: encima de f con p > 1 prueba que f converge; debajo con p ≤ 1 prueba que diverge. Las otras dos combinaciones son verdad pero no dicen nada.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-lab-3

## Convergencia absoluta y condicional

Los criterios anteriores piden $f\ge0$. Si $f$ cambia de signo, las áreas positivas y negativas pueden cancelarse, y aparece una distinción nueva.

**Definición 12.11** (convergencia absoluta y condicional). $\int_a^\infty f$ **converge absolutamente** (*converges absolutely*) si converge $\int_a^\infty\lvert f\rvert$. Si $\int_a^\infty f$ converge pero $\int_a^\infty\lvert f\rvert$ no, **converge condicionalmente** (*converges conditionally*).

**Teorema 12.12** (absoluta implica convergente). Si $\int_a^\infty\lvert f\rvert$ converge, $\int_a^\infty f$ converge y $\Bigl\lvert\int_a^\infty f\Bigr\rvert\le\int_a^\infty\lvert f\rvert$.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-abs-conv).** Como $-\lvert f\rvert\le f\le\lvert f\rvert$, se tiene $0\le f+\lvert f\rvert\le2\lvert f\rvert$. Por el [Teorema 12.8](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-comparacion), $\int_a^\infty(f+\lvert f\rvert)$ converge, y $f=(f+\lvert f\rvert)-\lvert f\rvert$ es diferencia de dos funciones con integral convergente. La desigualdad sale de $\bigl\lvert\int_a^Rf\bigr\rvert\le\int_a^R\lvert f\rvert$ al tomar el límite.

∎

Por ejemplo, $\int_1^\infty\frac{\operatorname{sen}x}{x^2}dx$ converge absolutamente, porque $\bigl\lvert\frac{\operatorname{sen}x}{x^2}\bigr\rvert\le\frac1{x^2}$. El ejemplo clásico del otro tipo es $\frac{\operatorname{sen}x}{x}$.

**Proposición 12.13** (sen x / x converge, pero no absolutamente). $\displaystyle\int_1^\infty\frac{\operatorname{sen}x}{x}\,dx$ converge, y $\displaystyle\int_1^\infty\frac{\lvert\operatorname{sen}x\rvert}{x}\,dx$ diverge.

La idea: por partes, la oscilación del seno se convierte en un $1/x^2$, que es absolutamente convergente; con el valor absoluto, cada lóbulo aporta tanto como un término de la serie armónica.

**Demostración · [Proposición 12.13](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-seno).** *Converge.* Por partes con $u=1/x$ y $dv=\operatorname{sen}x\,dx$:

$$
\int_1^R\frac{\operatorname{sen}x}{x}\,dx=\Bigl[-\frac{\cos x}{x}\Bigr]_1^R-\int_1^R\frac{\cos x}{x^2}\,dx.
$$

El corchete vale $\cos1-\frac{\cos R}{R}\to\cos1$, y $\int_1^\infty\frac{\cos x}{x^2}$ converge absolutamente porque $\bigl\lvert\frac{\cos x}{x^2}\bigr\rvert\le\frac1{x^2}$. El límite existe.

*No converge absolutamente.* En $[k\pi,(k+1)\pi]$, con $k\ge1$, se tiene $\frac1x\ge\frac1{(k+1)\pi}$ y $\int_{k\pi}^{(k+1)\pi}\lvert\operatorname{sen}x\rvert\,dx=2$, así que ese tramo aporta al menos $\frac{2}{(k+1)\pi}$. Hasta $(n+1)\pi$ el área es al menos $\frac2\pi\sum_{k=1}^n\frac1{k+1}$, y como $\frac1{k+1}\ge\int_{k+1}^{k+2}\frac{dx}{x}$, esa suma es al menos $\int_2^{n+2}\frac{dx}{x}=\ln\frac{n+2}{2}\to\infty$.

∎

*Diagrama: **Lóbulos que se cancelan.** Arriba, $\operatorname{sen}x/x$ con sus lóbulos positivos (verdes) y negativos (naranjas), cada vez más bajos. Abajo, el área acumulada hasta $R$: oscila alrededor de $\pi/2$ y se acerca a ese valor, mientras la del valor absoluto (punteada) crece sin cota.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-7))

El valor exacto, $\int_0^\infty\frac{\operatorname{sen}x}{x}dx=\frac\pi2$ (la **integral de Dirichlet**, *Dirichlet integral*), pide técnicas de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html) o de [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). En $(0,1]$ no hay problema: $\frac{\operatorname{sen}x}{x}\to1$ y la función se extiende con continuidad. La misma distinción, con sumas en vez de integrales, separa las series absoluta y condicionalmente convergentes de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html).

*Diagrama: **Cómo decidir si una integral impropia converge.** Primero se ubican los puntos problemáticos y se parte. Para cada pedazo: si hay primitiva, se calcula el límite; si no y $f\ge0$, se compara con $1/x^p$ o $e^{-x}$; si $f$ cambia de signo, se estudia $\lvert f\rvert$ y, si eso falla, se prueba por partes.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-5))

> **En la práctica.** **Cómo integra `quad` hasta el infinito.** La función `scipy.integrate.quad` llama a QUADPACK, una biblioteca de Fortran publicada en 1983 y todavía en uso. Cuando un extremo es infinito, transforma el intervalo en $(0,1]$ con un cambio de variable, y luego aplica una regla de cuadratura que evita evaluar en los extremos y parte el intervalo donde el error estimado es grande. No decide si la integral converge: si diverge, devuelve un número sin sentido y un aviso de que se le acabaron las subdivisiones. Para integrales oscilantes en $[a,\infty)$, como la de $\operatorname{sen}x/x$, tiene modos especiales (los pesos `sin` y `cos`) que integran lóbulo por lóbulo. Los métodos y sus errores están en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): Integrales impropias con quad y SymPy, y la gamma frente al factorial

Vas a evaluar cuatro integrales impropias con `scipy.integrate.quad` y con `sympy.integrate`, una de ellas divergente, y a comparar `scipy.special.gamma` con el factorial. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `impropias.py` dentro de `calculo`.

```
"""Integrales impropias con quad y con SymPy, y la función gamma.

Uso: python impropias.py
"""
import math
import warnings

import numpy as np
import sympy as sp
from scipy import integrate, special

x = sp.symbols("x", positive=True)
casos = [
    ("1/x^2 en [1, oo)", lambda t: 1 / t**2, 1, np.inf, 1 / x**2, (x, 1, sp.oo)),
    ("e^(-x) en [0, oo)", lambda t: np.exp(-t), 0, np.inf, sp.exp(-x), (x, 0, sp.oo)),
    ("1/sqrt(x) en (0, 1]", lambda t: 1 / np.sqrt(t), 0, 1, 1 / sp.sqrt(x), (x, 0, 1)),
    ("1/x en [1, oo)", lambda t: 1 / t, 1, np.inf, 1 / x, (x, 1, sp.oo)),
]
for nombre, f, a, b, expr, lim in casos:
    with warnings.catch_warnings(record=True) as avisos:
        warnings.simplefilter("always")
        valor, err = integrate.quad(f, a, b)
    simbolico = sp.integrate(expr, lim)
    print(f"{nombre:20s} quad = {valor:.6f}  (error estimado {err:.1e})   SymPy = {simbolico}")
    for av in avisos:
        print("    aviso de quad:", str(av.message).strip().splitlines()[0])
print()
for n in range(1, 7):
    print(f"Gamma({n}) = {special.gamma(n):5.1f}   {n - 1}! = {math.factorial(n - 1)}")
print(f"Gamma(1/2) = {special.gamma(0.5):.10f}   raiz de pi = {math.sqrt(math.pi):.10f}")
print("SymPy: gamma(1/2) =", sp.gamma(sp.Rational(1, 2)))
```

2. Córrelo:

```
# Windows
python impropias.py

# macOS y Linux
python3 impropias.py
```

En esta máquina, la salida fue:

```
1/x^2 en [1, oo)     quad = 1.000000  (error estimado 1.1e-14)   SymPy = 1
e^(-x) en [0, oo)    quad = 1.000000  (error estimado 5.8e-11)   SymPy = 1
1/sqrt(x) en (0, 1]  quad = 2.000000  (error estimado 5.8e-15)   SymPy = 2
1/x en [1, oo)       quad = 40.996013  (error estimado 8.2e+00)   SymPy = oo
    aviso de quad: The maximum number of subdivisions (50) has been achieved.

Gamma(1) =   1.0   0! = 1
Gamma(2) =   1.0   1! = 1
Gamma(3) =   2.0   2! = 2
Gamma(4) =   6.0   3! = 6
Gamma(5) =  24.0   4! = 24
Gamma(6) = 120.0   5! = 120
Gamma(1/2) = 1.7724538509   raiz de pi = 1.7724538509
SymPy: gamma(1/2) = sqrt(pi)
```

**Qué observar:** con $1/x$, `quad` no dice «diverge»: devuelve $40{,}99$, un número inventado, con un error estimado enorme ($8{,}2$) y el aviso de que llegó al máximo de subdivisiones; SymPy, que calcula el límite, responde `oo`. Un número de `quad` sin mirar su aviso puede engañar. Abajo, $\Gamma(n)=(n-1)!$ en cada fila y $\Gamma(1/2)$ coincide con $\sqrt\pi$ en las diez cifras.

## La función gamma: el factorial de los números reales

El factorial $n!=1\cdot2\cdots n$ solo tiene sentido para naturales. ¿Hay una función suave que pase por todos esos valores y responda cuánto vale «$2{,}5!$»? Daniel Bernoulli y Leonhard Euler encontraron fórmulas para ella entre 1729 y 1730, en cartas a Christian Goldbach; la forma integral de abajo viene de la de Euler, y la notación $\Gamma$ es de Adrien-Marie Legendre.

**Definición 12.14** (función gamma). Para $x>0$, la **función gamma** (*gamma function*) es

$$
\Gamma(x)=\int_0^\infty t^{x-1}e^{-t}\,dt.\tag{12.3}
$$

Es una integral impropia en el infinito, y si $x<1$ también en $0$, donde $t^{x-1}$ se dispara. Lo primero es ver que tiene sentido.

**Proposición 12.15** (gamma está bien definida). La integral de la [(12.3)](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#eq:c12-gamma) converge para todo $x>0$.

**Demostración · [Proposición 12.15](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-gamma-conv).** Se parte en $1$. En $(0,1]$, $0<t^{x-1}e^{-t}\le t^{x-1}=1/t^{1-x}$ con $1-x<1$, que converge por el [Teorema 12.5](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-cero). En $[1,\infty)$, $t^{x-1}e^{-t/2}\to0$ cuando $t\to\infty$ (la exponencial gana a cualquier potencia), así que está acotada por alguna constante $C$ y $t^{x-1}e^{-t}\le C\,e^{-t/2}$, cuya integral converge. Se aplica el [Teorema 12.8](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-comparacion) a cada pedazo.

∎

**Teorema 12.16** (la ecuación funcional de gamma). Para todo $x>0$, $\Gamma(x+1)=x\,\Gamma(x)$. Como $\Gamma(1)=1$, para todo natural $n$ se tiene $\Gamma(n+1)=n!$.

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-recurrencia).** Por partes con $u=t^x$, $dv=e^{-t}dt$, en $[\varepsilon,R]$:

$$
\int_\varepsilon^Rt^xe^{-t}\,dt=\Bigl[-t^xe^{-t}\Bigr]_\varepsilon^R+x\int_\varepsilon^Rt^{x-1}e^{-t}\,dt.
$$

El corchete vale $\varepsilon^xe^{-\varepsilon}-R^xe^{-R}$, que tiende a $0$ cuando $\varepsilon\to0^+$ (porque $x>0$) y $R\to\infty$. Queda $\Gamma(x+1)=x\,\Gamma(x)$. Además $\Gamma(1)=\int_0^\infty e^{-t}dt=1$, y por inducción $\Gamma(n+1)=n\,\Gamma(n)=n\,(n-1)!=n!$.

∎

Así $\Gamma(1)=0!=1$ explica por qué conviene que $0!$ valga $1$. La ecuación funcional también sirve hacia atrás: $\Gamma(x)=\frac{\Gamma(x+1)}{x}$ define $\Gamma$ en $(-1,0)$, después en $(-2,-1)$, y así, salvo en $0,-1,-2,\dots$, donde se divide entre cero y la función tiene **polos** (*poles*). Esa extensión ya no es la integral, que diverge para $x\le0$.

**Proposición 12.17** (gamma de un medio). $\Gamma\bigl(\tfrac12\bigr)=\sqrt\pi$.

La prueba usa un resultado que se enuncia aquí y se demuestra en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html), con coordenadas polares: la **integral de Gauss** (*Gaussian integral*), $\int_{-\infty}^\infty e^{-u^2}du=\sqrt\pi$. Su convergencia ya está probada: es el ejemplo de comparación con $e^{-x}$ más la simetría.

**Demostración · [Proposición 12.17](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-gamma-medio).** En $\Gamma\bigl(\tfrac12\bigr)=\int_0^\infty t^{-1/2}e^{-t}dt$ se sustituye $t=u^2$, $dt=2u\,du$, con $u$ de $0$ a $\infty$:

$$
\Gamma\bigl(\tfrac12\bigr)=\int_0^\infty\frac{e^{-u^2}}{u}\,2u\,du=2\int_0^\infty e^{-u^2}du=\int_{-\infty}^\infty e^{-u^2}du=\sqrt\pi,
$$

por la paridad de $e^{-u^2}$ y la integral de Gauss.

∎

Con la ecuación funcional, $\Gamma\bigl(\tfrac32\bigr)=\tfrac12\sqrt\pi\approx0{,}886$, $\Gamma\bigl(\tfrac52\bigr)=\tfrac34\sqrt\pi\approx1{,}329$, y hacia atrás $\Gamma\bigl(-\tfrac12\bigr)=-2\sqrt\pi$. Así se responde la pregunta inicial: «$1{,}5!$» es $\Gamma(2{,}5)\approx1{,}329$.

*Diagrama: **La función gamma.** Para $x>0$, una curva en forma de U que pasa por los factoriales $(n+1,n!)$, en naranja, con mínimo cerca de $x\approx1{,}46$, donde vale unos $0{,}886$, y $\Gamma(1/2)=\sqrt\pi$ en verde. Para $x<0$, ramas entre los enteros separadas por asíntotas verticales.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-8))

*Diagrama: **La escalera de gamma.** Arriba, desde $\Gamma(1)=1$, cada paso multiplica por el número de donde sale y aparecen los factoriales. Abajo, desde $\Gamma(1/2)=\sqrt\pi$, los valores en los semienteros. Al pie, la función beta escrita con gammas.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-9))

> **Laboratorio interactivo: La gráfica de Γ(x) con los factoriales marcados: arrastra x y lee Γ(x + 1) = x Γ(x)**
>
> Arrastra sobre la gráfica o mueve el deslizador. El punto azul está en $(x,\Gamma(x))$ y el verde en $(x+1,\Gamma(x+1))$; la lectura multiplica $x\cdot\Gamma(x)$ y muestra que da la altura del verde. Con los botones vas a $x=1/2$ o al entero más cercano, donde aparece el factorial. En $0$ y los enteros negativos la lectura explica el polo.
>
> Arrastra sobre la gráfica o usa el deslizador. El punto verde siempre está en x + 1 y su altura es x veces la del azul. Prueba x entera, x = 1/2 y un x negativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-lab-2

Para $n$ grande, los factoriales se aproximan con la **fórmula de Stirling** (*Stirling's formula*), $n!\approx\sqrt{2\pi n}\,(n/e)^n$: con $n=10$ da $3\,598\,696$ frente a $10!=3\,628\,800$, un $0{,}8$ % menos, y el error relativo baja al crecer $n$. En la computadora, `math.gamma` y `scipy.special.gamma` calculan $\Gamma$, y `math.lgamma` su logaritmo, que permite manejar $\ln(1000!)$ sin desbordar.

## La función beta y su relación con gamma

Otra integral impropia con dos parámetros aparece en probabilidad, en estadística bayesiana y en muchas integrales trigonométricas.

**Definición 12.18** (función beta). Para $x,y>0$, la **función beta** (*beta function*) es

$$
B(x,y)=\int_0^1t^{x-1}(1-t)^{y-1}\,dt.\tag{12.4}
$$

Es impropia en $0$ si $x<1$ y en $1$ si $y<1$. Cerca de $0$, el integrando se comporta como $t^{x-1}$, porque $(1-t)^{y-1}\to1$; por comparación por límite con la [Teorema 12.5](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-cero), converge si $1-x<1$, es decir $x>0$. Cerca de $1$ pasa lo mismo con $y$. El cambio $t\mapsto1-t$ muestra que $B(x,y)=B(y,x)$.

**Proposición 12.19** (forma trigonométrica). $B(x,y)=2\displaystyle\int_0^{\pi/2}\operatorname{sen}^{2x-1}\theta\,\cos^{2y-1}\theta\,d\theta$.

**Demostración · [Proposición 12.19](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-beta-trig).** Con $t=\operatorname{sen}^2\theta$, $dt=2\operatorname{sen}\theta\cos\theta\,d\theta$ y $1-t=\cos^2\theta$, con $\theta$ de $0$ a $\pi/2$: $t^{x-1}(1-t)^{y-1}dt=\operatorname{sen}^{2x-2}\theta\cos^{2y-2}\theta\cdot2\operatorname{sen}\theta\cos\theta\,d\theta$.

∎

El resultado central une las dos funciones. Su demostración escribe $\Gamma(x)\Gamma(y)$ como una integral doble y cambia de variables, así que se enuncia aquí y se demuestra en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

**Teorema 12.20** (beta y gamma). Para $x,y>0$, $\displaystyle B(x,y)=\frac{\Gamma(x)\,\Gamma(y)}{\Gamma(x+y)}$.

**Ejemplo 12.21** (tres integrales sin primitivas). **Un polinomio.** $\int_0^1t(1-t)^2dt=B(2,3)=\frac{\Gamma(2)\Gamma(3)}{\Gamma(5)}=\frac{1\cdot2}{24}=\frac1{12}$, y desarrollando: $\frac12-\frac23+\frac14=\frac1{12}$.

**Medio círculo.** $\int_0^1\sqrt{t(1-t)}\,dt=B\bigl(\tfrac32,\tfrac32\bigr)=\frac{(\sqrt\pi/2)^2}{\Gamma(3)}=\frac\pi8$: es el área bajo una semicircunferencia de radio $\tfrac12$.

**Una potencia del seno.** Por la [Proposición 12.19](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-beta-trig) con $2x-1=4$ y $2y-1=0$: $\int_0^{\pi/2}\operatorname{sen}^4\theta\,d\theta=\tfrac12B\bigl(\tfrac52,\tfrac12\bigr)=\frac12\cdot\frac{\tfrac34\sqrt\pi\cdot\sqrt\pi}{\Gamma(3)}=\frac{3\pi}{16}$, lo mismo que da la fórmula de reducción del [capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html), sin aplicarla dos veces.

## Funciones de densidad: el área total igual a uno (la probabilidad está en Probabilidad)

En [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html), una cantidad que puede tomar cualquier valor real (la estatura de una persona, el tiempo hasta la próxima llamada) se describe con una **densidad** (*probability density function*): la probabilidad de caer en $[a,b]$ es el área $\int_a^bf$. Para que eso tenga sentido, el área total tiene que ser exactamente $1$, y casi siempre esa área es una integral impropia.

**Definición 12.22** (función de densidad). Una **función de densidad** es una $f:\mathbb R\to[0,\infty)$, integrable en cada intervalo acotado, con $\displaystyle\int_{-\infty}^\infty f(x)\,dx=1$. Su **media** (*mean*) es $\int_{-\infty}^\infty x\,f(x)\,dx$, cuando esa integral converge absolutamente.

**Ejemplo 12.23** (tres densidades). **Exponencial.** $f(x)=\lambda e^{-\lambda x}$ para $x\ge0$ y $0$ para $x<0$, con $\lambda>0$. Su área es $\int_0^\infty\lambda e^{-\lambda x}dx=1$, y su media, con $u=\lambda x$, es $\frac1\lambda\int_0^\infty ue^{-u}du=\frac{\Gamma(2)}{\lambda}=\frac1\lambda$. Modela tiempos de espera, como la duración de una llamada.

**Normal.** $f(x)=\dfrac{1}{\sigma\sqrt{2\pi}}e^{-x^2/(2\sigma^2)}$, la campana de media $0$ y desviación $\sigma>0$. Con $u=x/(\sigma\sqrt2)$, su área es $\frac1{\sqrt\pi}\int_{-\infty}^\infty e^{-u^2}du=1$ por la integral de Gauss. Cuanto mayor es $\sigma$, más baja y ancha, y el área sigue siendo $1$. Entre $-\sigma$ y $\sigma$ queda el $68{,}27$ % del área; entre $-2\sigma$ y $2\sigma$, el $95{,}45$ %.

**Cauchy.** $f(x)=\dfrac{1}{\pi(1+x^2)}$ es una densidad: por el ejemplo de toda la recta, su área es $\pi/\pi=1$. Pero $\int_0^\infty\frac{x}{\pi(1+x^2)}dx$ diverge por comparación por límite con $\frac1{\pi x}$, así que **no tiene media**: sus colas, que caen como $1/x^2$, son demasiado gruesas.

*Diagrama: **Densidades: área total igual a uno.** A la izquierda, tres normales con $\sigma=0{,}5$, $1$ y $2$. A la derecha, la exponencial con $\lambda=1$ y las colas de la normal y de la de Cauchy: la de Cauchy cae tan despacio que $\int x\,f(x)\,dx$ diverge.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-diagrama-10))

> **Laboratorio interactivo: Estira la campana con σ y mira el área total seguir valiendo uno mientras el área acumulada se acerca a 1**
>
> Mueve $\sigma$ para estirar la campana normal y $x$ para elegir hasta dónde se acumula el área. Arriba, la densidad con el área sombreada desde $-\infty$ hasta $x$; abajo, esa área acumulada en función de $x$, una curva en forma de S que se acerca a $1$ sin alcanzarlo. La lectura da la altura máxima, el área total calculada numéricamente y las fracciones del área entre $\pm\sigma$, $\pm2\sigma$ y $\pm3\sigma$, que no dependen de $\sigma$.
>
> Estira la campana: se vuelve más baja y más ancha, pero el área total sigue siendo 1. Mueve x hacia la derecha y mira el área acumulada acercarse a 1 sin pasarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#12-lab-5

### Práctica (en la terminal): Densidades con área uno y una que no tiene media

Con la carpeta `calculo` y su entorno de la práctica anterior, vas a comprobar con `quad` que cuatro densidades tienen área $1$ y que la de Cauchy no tiene media.

1. Guarda este programa como `densidades.py`:

```
"""Densidades: el área total es 1, y la de Cauchy no tiene media.

Uso: python densidades.py
"""
import numpy as np
from scipy import integrate

def normal(x, s=1.0):
    return np.exp(-x**2 / (2 * s * s)) / (s * np.sqrt(2 * np.pi))

def cauchy(x):
    return 1 / (np.pi * (1 + x * x))

densidades = [
    ("normal, sigma = 1", normal, -np.inf),
    ("normal, sigma = 3", lambda x: normal(x, 3.0), -np.inf),
    ("exponencial", lambda x: np.exp(-x), 0),
    ("Cauchy", cauchy, -np.inf),
]
for nombre, f, a in densidades:
    area = integrate.quad(f, a, np.inf)[0]
    print(f"{nombre:18s} area total = {area:.6f}")
print()
media_exp = integrate.quad(lambda x: x * np.exp(-x), 0, np.inf)[0]
print(f"media de la exponencial = {media_exp:.6f}")
for R in (10, 100, 1000, 10000, 100000):
    m = integrate.quad(lambda x: x * cauchy(x), 0, R, limit=200)[0]
    print(f"Cauchy: integral de x f(x) entre 0 y {R:6d} = {m:.4f}")
```

2. Córrelo con `python densidades.py` (en macOS y Linux, `python3 densidades.py`). En esta máquina, la salida fue:

```
normal, sigma = 1  area total = 1.000000
normal, sigma = 3  area total = 1.000000
exponencial        area total = 1.000000
Cauchy             area total = 1.000000

media de la exponencial = 1.000000
Cauchy: integral de x f(x) entre 0 y     10 = 0.7345
Cauchy: integral de x f(x) entre 0 y    100 = 1.4659
Cauchy: integral de x f(x) entre 0 y   1000 = 2.1988
Cauchy: integral de x f(x) entre 0 y  10000 = 2.9317
Cauchy: integral de x f(x) entre 0 y 100000 = 3.6647
```

**Qué observar:** las cuatro áreas son $1$ aunque las curvas sean muy distintas. La media de la exponencial con $\lambda=1$ es $1=\Gamma(2)$. En la de Cauchy, cada vez que $R$ se multiplica por $10$ la integral sube lo mismo, unos $0{,}733=\ln10/\pi$: crece como un logaritmo, sin cota, y por eso la media no existe.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula $\int_1^\infty\frac{dx}{x^3}$ e $\int_0^\infty x\,e^{-x^2}dx$.

**Pista.** En la segunda, sustituye $u=x^2$.

**Solución.** $\int_1^R x^{-3}dx=\tfrac12-\tfrac1{2R^2}\to\tfrac12$. Con $u=x^2$, $\int_0^R xe^{-x^2}dx=\tfrac12\bigl(1-e^{-R^2}\bigr)\to\tfrac12$.

**Ejercicio 12.2** ★☆☆. Decide si convergen $\int_0^1\frac{dx}{x^{2/3}}$ e $\int_0^1\frac{dx}{x^{3/2}}$, y calcula la que converja.

**Pista.** Usa el [Teorema 12.5](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-cero).

**Solución.** La primera tiene $p=\tfrac23<1$: converge a $\frac1{1-2/3}=3$. La segunda tiene $p=\tfrac32>1$: diverge.

**Ejercicio 12.3** ★★☆. Decide, sin calcularlas, si convergen: (a) $\int_1^\infty\frac{2+\operatorname{sen}x}{x^2}dx$; (b) $\int_1^\infty\frac{dx}{\sqrt{x+1}}$; (c) $\int_0^1\frac{dx}{x+x^2}$.

**Pista.** Acota el numerador en (a); compara por límite con $1/\sqrt x$ en (b) y con $1/x$ cerca de $0$ en (c).

**Solución.** (a) $0\le\frac{2+\operatorname{sen}x}{x^2}\le\frac3{x^2}$: converge. (b) $\frac{1/\sqrt{x+1}}{1/\sqrt x}\to1$ y $\int_1^\infty\frac{dx}{\sqrt x}$ diverge: diverge. (c) $\frac{1/(x+x^2)}{1/x}=\frac1{1+x}\to1$ cuando $x\to0^+$, y $\int_0^1\frac{dx}{x}$ diverge: diverge.

**Ejercicio 12.4** ★★☆. Calcula $\int_0^\infty x\,e^{-x}dx$ por partes y comprueba que es $\Gamma(2)$.

**Pista.** $u=x$, $dv=e^{-x}dx$, y $Re^{-R}\to0$.

**Solución.** $\int_0^Rxe^{-x}dx=\bigl[-xe^{-x}\bigr]_0^R+\int_0^Re^{-x}dx=-Re^{-R}+1-e^{-R}\to1$. Y $\Gamma(2)=1!=1$.

**Ejercicio 12.5** ★★☆. Calcula $\Gamma\bigl(\tfrac72\bigr)$ y $\Gamma\bigl(-\tfrac32\bigr)$ a partir de $\Gamma\bigl(\tfrac12\bigr)=\sqrt\pi$.

**Pista.** Sube con $\Gamma(x+1)=x\Gamma(x)$ y baja con $\Gamma(x)=\Gamma(x+1)/x$.

**Solución.** $\Gamma\bigl(\tfrac72\bigr)=\tfrac52\cdot\tfrac32\cdot\tfrac12\sqrt\pi=\tfrac{15}8\sqrt\pi\approx3{,}323$. $\Gamma\bigl(-\tfrac12\bigr)=\frac{\Gamma(1/2)}{-1/2}=-2\sqrt\pi$ y $\Gamma\bigl(-\tfrac32\bigr)=\frac{-2\sqrt\pi}{-3/2}=\tfrac43\sqrt\pi\approx2{,}363$.

**Ejercicio 12.6** ★★☆. Calcula $\int_0^1t^2(1-t)^3dt$ con la función beta.

**Pista.** Es $B(3,4)$.

**Solución.** $B(3,4)=\frac{\Gamma(3)\Gamma(4)}{\Gamma(7)}=\frac{2\cdot6}{720}=\frac1{60}$.

**Ejercicio 12.7** ★★★. ¿Para qué valores de $p$ converge $\int_2^\infty\frac{dx}{x(\ln x)^p}$?

**Pista.** Sustituye $u=\ln x$.

**Solución.** Con $u=\ln x$, $du=dx/x$, la integral se vuelve $\int_{\ln2}^\infty\frac{du}{u^p}$, que converge si y solo si $p>1$ (el [Teorema 12.2](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html#c12-p-infinito), con el extremo $\ln2$ en vez de $1$). Con $p=1$ diverge, aunque muy despacio: como $\ln(\ln R)$.

**Ejercicio 12.8** ★★★. Usa la función gamma para calcular $\int_0^\infty x^2e^{-x^2}dx$.

**Pista.** Con $t=x^2$, la integral se escribe como $\tfrac12\int_0^\infty t^{1/2}e^{-t}dt$.

**Solución.** $t=x^2$, $dx=\frac{dt}{2\sqrt t}$: $\int_0^\infty x^2e^{-x^2}dx=\int_0^\infty t\,e^{-t}\frac{dt}{2\sqrt t}=\tfrac12\Gamma\bigl(\tfrac32\bigr)=\tfrac12\cdot\tfrac{\sqrt\pi}2=\tfrac{\sqrt\pi}4$.

**Ejercicio 12.9** ★★★. Para la densidad exponencial $f(x)=\lambda e^{-\lambda x}$, $x\ge0$, halla la **mediana** (*median*), el $m$ con $\int_0^mf=\tfrac12$, y compárala con la media $1/\lambda$.

**Pista.** $\int_0^m\lambda e^{-\lambda x}dx=1-e^{-\lambda m}$.

**Solución.** $1-e^{-\lambda m}=\tfrac12$ da $m=\frac{\ln2}{\lambda}\approx\frac{0{,}693}{\lambda}$, menor que la media $\frac1\lambda$: la cola larga hacia la derecha arrastra la media.

## Con la IA

### Prompt para la IA: ¿Converge o no?

```
Dame diez integrales impropias mezcladas, de primera y segunda especie, algunas mixtas. Para cada una, pídeme que diga si converge y con qué criterio y qué función de comparación. No me des la respuesta hasta que yo conteste, y después corrige mi razonamiento, no solo el resultado.
```

### Prompt para la IA: Gamma y beta en una integral

```
Voy a resolver integrales de la forma $\int_0^\infty x^ae^{-x^b}dx$ y $\int_0^{\pi/2}\operatorname{sen}^m\theta\cos^n\theta\,d\theta$ escribiéndolas con gamma o beta. Revisa mi sustitución y los parámetros, y verifica el número final con un cálculo independiente.
```

## La idea clave

Una integral impropia es un límite de integrales: converge solo si ese límite existe. Se integra donde todo está bien, en $[a,R]$ o en $[a+\varepsilon,b]$, y se deja que $R\to\infty$ o $\varepsilon\to0^+$. Las potencias $1/x^p$ son la vara de medir, con la frontera en $p=1$ de lados opuestos en $0$ y en el infinito, y los criterios de comparación permiten decidir sin calcular. Con integrales impropias se construyen la función gamma, que extiende el factorial, y la beta; y se define una densidad: una función no negativa con área total uno.

## Pruébate

### Pruébate

- **¿Basta que $f(x)\to0$ para que $\int_1^\infty f$ converja?**
  Respuesta: No: $1/x$ tiende a $0$ y su integral diverge.
- **¿Para qué $p$ converge $\int_1^\infty dx/x^p$? ¿Y $\int_0^1dx/x^p$?**
  Respuesta: La primera, para $p>1$; la segunda, para $p<1$.
- **Si $0\le f\le g$ e $\int g$ diverge, ¿qué se sabe de $\int f$?**
  Respuesta: Nada: una cota divergente por encima no concluye.
- **¿Qué significa que $\int_1^\infty\frac{\operatorname{sen}x}{x}dx$ converge condicionalmente?**
  Respuesta: Que la integral converge, pero la de $\lvert\operatorname{sen}x\rvert/x$ diverge.
- **¿Cuánto vale $\Gamma(5)$? ¿Y $\Gamma(1/2)$?**
  Respuesta: $\Gamma(5)=4!=24$ y $\Gamma(1/2)=\sqrt\pi$.
- **¿Por qué la densidad de Cauchy no tiene media?**
  Respuesta: Porque $\int x\,f(x)\,dx$ diverge: sus colas caen como $1/x^2$ y $x\cdot1/x^2=1/x$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra que $\int_{-\infty}^\infty e^{-x^2}dx=\sqrt\pi$ elevando la integral al cuadrado?
   Pista: busca «Gaussian integral polar coordinates proof».
2. ¿De dónde sale la fórmula de Stirling y qué tiene que ver con la función gamma?
   Pista: busca «Stirling formula derivation Laplace method gamma».
3. ¿Qué dice el teorema de Bohr y Mollerup sobre por qué $\Gamma$ es «la» extensión natural del factorial?
   Pista: busca «Bohr–Mollerup theorem log-convex».
4. ¿Puede converger $\int_1^\infty f$ si $f$ no tiende a $0$ cuando $x\to\infty$?
   Pista: piensa en picos cada vez más angostos en los enteros.
5. ¿Qué relación hay entre la función zeta de Riemann y la integral $\int_0^\infty\frac{x^{s-1}}{e^x-1}dx$?
   Pista: busca «Riemann zeta function integral representation gamma».

## Para saber más

### Para saber más

- [Improper integrals](https://tutorial.math.lamar.edu/Classes/CalcII/ImproperIntegrals.aspx) · definición y ejemplos de las dos especies, en inglés
- [Comparison test for improper integrals](https://tutorial.math.lamar.edu/Classes/CalcII/ImproperIntegralsCompTest.aspx) · el criterio de comparación con muchos ejemplos, en inglés
- [Gamma function](https://en.wikipedia.org/wiki/Gamma_function) · historia, propiedades y gráficas, en inglés
- [Beta function](https://en.wikipedia.org/wiki/Beta_function) · definición, relación con gamma y usos, en inglés
- [DLMF, capítulo 5: Gamma function](https://dlmf.nist.gov/5) · la referencia del NIST con todas las fórmulas, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la función de las prácticas, con sus opciones para intervalos infinitos, en inglés
