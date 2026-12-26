---
titulo: "El teorema de Taylor y las aproximaciones"
curso: "Cálculo en una variable"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-calculo/07-taylor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El teorema de Taylor y las aproximaciones

*Una calculadora no sabe qué es un seno ni una raíz: solo suma y multiplica. Para darte √1,1 o sen 0,1 cambia la función por un polinomio que se le parece cerca de un punto. Este capítulo construye esos polinomios copiando derivadas, demuestra la fórmula de Taylor con el resto de Lagrange, que dice cuánto se equivocan, y la usa para calcular con error garantizado, para probar desigualdades y para buscar raíces con el método de Newton.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/07-taylor.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La recta tangente como primera aproximación

¿Cuánto es $\sqrt{1{,}1}$? Sin calculadora, lo primero que se te ocurre es «un poco más que 1». El cálculo convierte ese «poco más» en un número y, lo que es más valioso, en un número con una garantía de cuánto puede equivocarse.

> **Imagínalo así.** Desde tu calle la Tierra parece plana. No lo es, pero a la escala de una cuadra la curvatura no se nota, y un plano de la ciudad dibujado sobre papel funciona perfectamente. Si caminas cien kilómetros, el papel empieza a mentir. La recta tangente es ese plano local de una curva: exacta en el punto de apoyo, buena cerca y cada vez peor lejos.

En el [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html) la derivada $f'(a)$ apareció como la pendiente de la recta que mejor se pega a la curva en $(a,f(a))$. Esa recta se puede usar como sustituto de la función.

**Definición 7.1** (linealización). Si $f$ es derivable en $a$, su **linealización** (*linearization*) en $a$ es la función

$$
L(x)=f(a)+f'(a)(x-a),\tag{7.1}
$$

cuya gráfica es la recta tangente en $(a,f(a))$. La aproximación $f(x)\approx L(x)$ para $x$ cerca de $a$ se llama **aproximación lineal** (*linear approximation*).

**Ejemplo 7.2** (√1,1 con una recta). Con $f(x)=\sqrt{x}$ y $a=1$: $f(1)=1$ y $f'(x)=\dfrac{1}{2\sqrt{x}}$, así que $f'(1)=\tfrac12$. Entonces $L(x)=1+\tfrac12(x-1)$ y

$$
\sqrt{1{,}1}\approx L(1{,}1)=1+\tfrac12\cdot0{,}1=1{,}05.
$$

El valor verdadero es $1{,}048809\ldots$: el error es $0{,}0012$. Contraejemplo de la idea de que «siempre sirve»: con la misma recta, $\sqrt3\approx L(3)=2$, cuando $\sqrt3=1{,}732\ldots$; el error ya es $0{,}27$.

*Diagrama: **La tangente de $\sqrt x$ en $a=1$.** A la izquierda, la curva (azul) y su tangente (naranja punteada); los segmentos rosas son el error en $x=1{,}1$; $1{,}5$; $2$ y $3$. A la derecha, los valores: el error crece como el cuadrado de la distancia $h=x-1$ y nunca supera $h^2/8$, una cota que la sección 3 justifica.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-1))

¿Qué tan buena es la recta? La definición de derivada da la primera respuesta.

**Proposición 7.3** (el error de la tangente es más chico que la distancia). Si $f$ es derivable en $a$, entonces

$$
\lim_{x\to a}\frac{f(x)-L(x)}{x-a}=0 .
$$

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-o-pequena).** $\dfrac{f(x)-L(x)}{x-a}=\dfrac{f(x)-f(a)}{x-a}-f'(a)$, y el primer cociente tiende a $f'(a)$ por la definición de derivada.

∎

El error $f(x)-L(x)$ no solo tiende a $0$: tiende a $0$ **más rápido que** $x-a$. Se escribe $f(x)-L(x)=o(x-a)$, con la **o pequeña de Landau** (*little-o notation*). Ninguna otra recta por $(a,f(a))$ lo logra: con pendiente $m\ne f'(a)$, el mismo cociente tiende a $f'(a)-m\ne0$.

El viaje de Sofía da un ejemplo con números de carretera. Su posición es $s(t)=60t^2-10t^3$ km, y a las 2 horas el **GPS** (*Global Positioning System*, sistema de posicionamiento global) sabe dos cosas: $s(2)=160$ km y $v(2)=s'(2)=120$ km/h. Si la señal se pierde, el GPS estima la posición con la tangente: $s(t)\approx160+120(t-2)$. A las $2{,}1$ h predice $172$ km; la posición real es $s(2{,}1)=171{,}99$ km. Diez metros de error en seis minutos. Esa estimación se llama **navegación por estima** (*dead reckoning*), y los receptores de GPS la usan para cubrir los segundos sin señal, por ejemplo dentro de un túnel.

*Diagrama: **Sofía a las 2 horas.** La posición $s(t)$ (azul) y su tangente en $t=2$ (naranja). Como $t=2$ es punto de inflexión ([capítulo 6](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html)), la tangente atraviesa la curva. A la derecha, la fórmula exacta de $s$ en potencias de $t-2$ y la tabla de errores: el error es exactamente $10(t-2)^3$ km.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-2))

> **Laboratorio interactivo: Mueve el punto a de la recta tangente de √x y aproxima √1,1 desde 1, desde 1,21 y desde 2,25: mira cómo el error crece al alejarte y por qué 1 y 1,21 dan lo mismo**
>
> Mueve el punto de apoyo $a$ o usa los botones $a=1$, $a=1{,}21$ y $a=2{,}25$. Arriba, la recta tangente (o el polinomio de grado 2, si marcas la casilla) y la línea rosa en $x=1{,}1$; abajo, el error de la aproximación de $\sqrt{1{,}1}$ según $a$, en escala logarítmica. La lectura da la aproximación, el error real y la cota de Lagrange. Fíjate en lo que pasa con $a=1$ y $a=1{,}21$.
>
> Mueve a lejos de 1,1 y mira cómo la recta se separa de la curva justo donde se mide. Compara a = 1 con a = 1,21: ¿cuál da mejor √1,1?
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/07-taylor.html#07-lab-3

## El polinomio de Taylor de grado n

La recta copia dos datos de la función en $a$: el valor y la pendiente. Una parábola puede copiar uno más, la **curvatura** que mide $f''(a)$; una cúbica, otro más. La idea de Taylor es copiar tantas derivadas como se quiera.

Para un polinomio en potencias de $x-a$, las derivadas en $a$ se leen en los coeficientes. Si $Q(x)=c_0+c_1(x-a)+c_2(x-a)^2+\dots+c_n(x-a)^n$, al derivar $k$ veces y evaluar en $a$, todos los términos mueren salvo el $k$-ésimo, que deja $k!\,c_k$. Así, $Q^{(k)}(a)=k!\,c_k$. Para que $Q$ copie las derivadas de $f$, basta elegir $c_k=f^{(k)}(a)/k!$.

**Definición 7.4** (polinomio de Taylor). Si $f$ tiene $n$ derivadas en $a$, su **polinomio de Taylor** (*Taylor polynomial*) de grado $n$ en $a$ es

$$
P_n(x)=\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(x-a)^k=f(a)+f'(a)(x-a)+\frac{f''(a)}{2!}(x-a)^2+\dots+\frac{f^{(n)}(a)}{n!}(x-a)^n .\tag{7.2}
$$

Con $a=0$ se llama **polinomio de Maclaurin** (*Maclaurin polynomial*). La diferencia $R_n(x)=f(x)-P_n(x)$ es el **resto** (*remainder*).

**Proposición 7.5** (Pₙ copia las derivadas, y es el único). $P_n^{(k)}(a)=f^{(k)}(a)$ para $k=0,1,\dots,n$, y $P_n$ es el único polinomio de grado a lo sumo $n$ con esa propiedad.

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-unico).** Por la cuenta anterior, un polinomio $Q$ de grado $\le n$ escrito en potencias de $x-a$ cumple $Q^{(k)}(a)=k!\,c_k$. Entonces $Q^{(k)}(a)=f^{(k)}(a)$ para todo $k\le n$ si y solo si $c_k=f^{(k)}(a)/k!$ para todo $k\le n$, es decir, si y solo si $Q=P_n$.

∎

Con $n=1$ se recupera la tangente: $P_1=L$. Lo nuevo empieza en $n=2$.

**Ejemplo 7.6** (la exponencial). Todas las derivadas de $e^x$ son $e^x$, y en $0$ valen $1$. Entonces

$$
P_n(x)=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\dots+\frac{x^n}{n!} .
$$

En $x=1$, $P_1=2$, $P_2=2{,}5$, $P_3=2{,}6667$ y $P_4=2{,}7083$, que se acercan a $e=2{,}71828\ldots$ La exponencial y el número $e$ están en el [capítulo 8 de Funciones](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html).

*Diagrama: **Los polinomios de Taylor de $e^x$ en $0$.** La curva $e^x$ (azul gruesa) y $P_0$ a $P_3$ (punteados). Todos pasan por $(0,1)$; cada grado se pega a la curva en un tramo más ancho. A la derecha, sus valores en $x=1$ comparados con $e$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-3))

**Ejemplo 7.7** (el seno y su ciclo de derivadas). Las derivadas de $\operatorname{sen}x$ dan la vuelta cada cuatro: $\operatorname{sen}$, $\cos$, $-\operatorname{sen}$, $-\cos$. En $0$ valen $0,1,0,-1$, y se repiten. Los términos pares desaparecen:

$$
P_5(x)=x-\frac{x^3}{3!}+\frac{x^5}{5!} .
$$

Como el coeficiente de $x^4$ es $0$, $P_3=P_4$ y $P_5=P_6$: el seno solo tiene potencias impares, porque es una función impar. El coseno, par, solo tiene pares: $1-\frac{x^2}{2!}+\frac{x^4}{4!}-\dots$ Las funciones trigonométricas están en el [capítulo 9 de Funciones](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html).

*Diagrama: **Los polinomios de Maclaurin que conviene reconocer.** Para cada función, sus primeras derivadas en $0$ y el polinomio que resulta de dividir cada una por $k!$. La fila de $\ln(1+x)$ alterna signos y divide por $k$, no por $k!$; la de $1/(1-x)$ es la suma geométrica.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-4))

**Ejemplo 7.8** (la posición de Sofía alrededor de las 2 h). Con $s(t)=60t^2-10t^3$ y $a=2$: $s(2)=160$, $s'(2)=v(2)=120$, $s''(2)=a(2)=0$ y $s'''(t)=-60$. Entonces

$$
P_3(t)=160+120(t-2)+0\cdot(t-2)^2-\frac{60}{3!}(t-2)^3=160+120(t-2)-10(t-2)^3 .
$$

Como $s$ es un polinomio de grado 3, $s^{(4)}=0$ y $P_3=s$: es la misma función escrita en potencias de $t-2$. El término cuadrático falta porque la aceleración se anula a las 2 h, y por eso la tangente es tan buena allí: su error es $10(t-2)^3$, de tercer orden.

Taylor generaliza la [Proposición 7.3](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-o-pequena): si $f$ tiene $n$ derivadas en $a$, el resto cumple $R_n(x)/(x-a)^n\to0$. Es la **forma de Peano** del resto (*Peano remainder*); se prueba aplicando la regla de L'Hôpital del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) $n-1$ veces al cociente. Dice que $P_n$ es buena cerca de $a$, pero no **cuánto** de buena: para eso hace falta la sección siguiente.

> **Laboratorio interactivo: Sube el grado del polinomio de Taylor de sen x y mira hasta dónde lo copia**
>
> Sube el grado $n$ con el deslizador o con los botones. La curva azul es $\operatorname{sen}x$ y la naranja su polinomio de Maclaurin $P_n$; la franja verde sobre el eje marca los $x$ donde el error es menor que $0{,}01$. Mueve el punto $x$ para leer el valor del seno, el del polinomio, el error real y la cota de Lagrange $|x|^{n+1}/(n+1)!$.
>
> Sube el grado y mira cómo se ensancha la franja verde: el polinomio copia al seno cada vez más lejos del 0, pero siempre termina por escaparse hacia arriba o hacia abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/07-taylor.html#07-lab-1

## La fórmula de Taylor con resto de Lagrange, con demostración

El teorema del valor medio del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) dice que $f(x)=f(a)+f'(c)(x-a)$ para algún $c$ entre $a$ y $x$: el «error» de aproximar $f(x)$ por la constante $f(a)$ es exactamente una derivada evaluada en un punto desconocido. Taylor dice lo mismo para todo grado.

**Teorema 7.9** (fórmula de Taylor con resto de Lagrange). Sea $f$ con $n+1$ derivadas en un intervalo abierto $I$ que contiene a $a$ y a $x$. Entonces existe $c$ entre $a$ y $x$ tal que

$$
f(x)=P_n(x)+\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1} .\tag{7.3}
$$

El último término es el **resto de Lagrange** (*Lagrange remainder*).

La idea de la demostración: se inventa una función que se anula en $a$ con sus primeras $n$ derivadas y además en $x$; el teorema de Rolle, aplicado $n+1$ veces, encuentra un punto donde se anula su derivada $n+1$, y esa ecuación es la fórmula.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-lagrange).** Si $x=a$ no hay nada que probar. Sea $x\ne a$; para fijar ideas, $x>a$ (el otro caso es igual). Se elige el número $M$ que cumple

$$
f(x)=P_n(x)+M(x-a)^{n+1},
$$

lo cual es posible porque $(x-a)^{n+1}\ne0$. Se define, para $t\in I$,

$$
g(t)=f(t)-P_n(t)-M(t-a)^{n+1}.
$$

Por la [Proposición 7.5](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-unico), $f^{(k)}(a)=P_n^{(k)}(a)$ para $k\le n$, y las derivadas de $(t-a)^{n+1}$ de orden $\le n$ se anulan en $a$. Entonces

$$
g(a)=g'(a)=\dots=g^{(n)}(a)=0,
$$

y por la elección de $M$, también $g(x)=0$.

*Paso 1.* $g$ es derivable en $I$ y $g(a)=g(x)=0$. Por el teorema de Rolle hay $c_1\in(a,x)$ con $g'(c_1)=0$.

*Paso 2.* $g'(a)=g'(c_1)=0$; Rolle aplicado a $g'$ en $[a,c_1]$ da $c_2\in(a,c_1)$ con $g''(c_2)=0$.

Siguiendo así, después de $n+1$ pasos se obtiene $c=c_{n+1}\in(a,c_n)\subset(a,x)$ con $g^{(n+1)}(c)=0$. Cada uso de Rolle es legítimo: $g^{(k)}$ es derivable en $I$ para $k\le n$, porque $f$ tiene $n+1$ derivadas.

Falta calcular $g^{(n+1)}$. El polinomio $P_n$ tiene grado $\le n$, así que $P_n^{(n+1)}=0$; y la derivada $n+1$ de $(t-a)^{n+1}$ es la constante $(n+1)!$. Entonces

$$
0=g^{(n+1)}(c)=f^{(n+1)}(c)-(n+1)!\,M,
$$

de donde $M=\dfrac{f^{(n+1)}(c)}{(n+1)!}$, que es la fórmula del teorema.

∎

*Diagrama: **La demostración en un dibujo.** Arriba, la función auxiliar $g$ y sus ceros en $a$. Cada fila aplica Rolle a una derivada más de $g$ en un intervalo más corto: de $[a,x]$ a $[a,c_1]$, de ahí a $[a,c_2]$… hasta el punto $c$. Abajo, la cuenta final que despeja $M$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-5))

Con $n=0$ el teorema es exactamente el del valor medio. El número $c$ depende de $x$ y casi nunca se conoce; lo que sí se suele conocer es una cota de $f^{(n+1)}$, y eso basta.

**Corolario 7.10** (cota del resto). Si $|f^{(n+1)}(t)|\le M$ para todo $t$ entre $a$ y $x$, entonces

$$
|f(x)-P_n(x)|\le\frac{M\,|x-a|^{n+1}}{(n+1)!} .\tag{7.4}
$$

Dos fuerzas pelean en la cota: $|x-a|^{n+1}$, que crece con $n$ si $|x-a|>1$, y $(n+1)!$, que crece más rápido que cualquier potencia. Cerca de $a$ el factorial gana muy pronto; lejos, tarda. En el [Ejemplo 7.2](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-ej-raiz), $|f''(t)|=\frac14t^{-3/2}\le\frac14$ para $t\ge1$, así que $|\sqrt{x}-L(x)|\le\frac{h^2}{8}$ con $h=x-1$: es la cota de la figura 1. Hay otras formas del resto; la **forma integral** (*integral form*), $R_n(x)=\frac1{n!}\int_a^x f^{(n+1)}(t)(x-t)^n\,dt$, se obtiene con el teorema fundamental del [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html).

## Acotar el resto: calcular e, sen 0,1 y √1,1 con error garantizado

Una aproximación sin cota de error es una opinión. Con el resto de Lagrange se convierte en un intervalo que **seguro** contiene al valor verdadero.

**Ejemplo 7.11** (el número e con seis decimales). Con $f(x)=e^x$, $a=0$ y $x=1$, el resto es $\dfrac{e^c}{(n+1)!}$ con $0<c<1$. No se puede usar $e^c<e$ para acotar, porque $e$ es lo que se está calculando; pero $e<3$ (lo prueba el [Ejercicio 7.9](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-ejr-9) con el mismo resto), así que $0<R_n<\dfrac{3}{(n+1)!}$.

Con $n=9$: $P_9(1)=2{,}7182815\ldots$ y $R_9<3/10!\approx8{,}3\cdot10^{-7}$. El error es menor que una millonésima, pero eso **no** garantiza seis decimales correctos: el intervalo $(2{,}7182815;\ 2{,}7182824)$ no decide si el sexto decimal es $1$ o $2$. Con $n=10$: $P_{10}(1)=2{,}71828180\ldots$ y $R_{10}<3/11!\approx7{,}5\cdot10^{-8}$. Ahora $e\in(2{,}7182818;\ 2{,}7182819)$ y $e=2{,}718281\ldots$ con seis decimales garantizados.

*Diagrama: **Error real y cota para $e$.** Para cada grado $n$, la barra azul es el error real $e-P_n(1)$ y la naranja, la cota $3/(n+1)!$, en escala logarítmica. La cota siempre queda encima, a un factor de 2 a 3. La línea verde es $0{,}5\cdot10^{-6}$: la cota la cruza en $n=10$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-6))

**Ejemplo 7.12** (sen 0,1). Con $\operatorname{sen}$, $a=0$ y $x=0{,}1$: como $P_3=P_4$, se puede usar el resto de orden 4, que es más chico: $R_4=\dfrac{\cos c}{5!}x^5$. Como $|\cos c|\le1$,

$$
|R_4|\le\frac{0{,}1^5}{120}\approx8{,}3\cdot10^{-8} .
$$

$P_3(0{,}1)=0{,}1-\dfrac{0{,}001}{6}=0{,}0998333\ldots$ Además, $\cos c>0$ para $c\in(0;\,0{,}1)$, así que el resto es **positivo**: $\operatorname{sen}0{,}1\in(0{,}09983333;\ 0{,}09983342)$. El valor verdadero es $0{,}0998334166\ldots$

**Ejemplo 7.13** (√1,1 con la curvatura). Con $f(x)=\sqrt x$ y $a=1$: $f''(x)=-\tfrac14x^{-3/2}$ y $f'''(x)=\tfrac38x^{-5/2}$. Entonces $P_2(x)=1+\tfrac12h-\tfrac18h^2$ con $h=x-1$, y $P_2(1{,}1)=1+0{,}05-0{,}00125=1{,}04875$. El resto es $\dfrac{f'''(c)}{3!}h^3$ con $1<c<1{,}1$, positivo, y $f'''(c)<\tfrac38$:

$$
0<R_2<\frac{3/8}{6}\cdot0{,}1^3=6{,}25\cdot10^{-5} .
$$

Así, $\sqrt{1{,}1}\in(1{,}04875;\ 1{,}0488125)$. El valor verdadero, $1{,}0488088\ldots$, está adentro, y el error real, $5{,}9\cdot10^{-5}$, está muy cerca de la cota.

El patrón de los tres ejemplos: (1) elegir $a$ cerca de $x$ y donde las derivadas se calculen fácil; (2) acotar $|f^{(n+1)}|$ entre $a$ y $x$ sin usar lo que se busca; (3) subir $n$ hasta que la cota sea menor que la tolerancia; (4) si se conoce el signo del resto, el intervalo se reduce a la mitad.

> **Laboratorio interactivo: Calculadora de la cota de Lagrange: elige x y el grado n para eˣ y mira, paso a paso, cuántos términos hacen falta para seis decimales**
>
> Elige el punto $x$ y el grado $n$, o agrega términos de a uno. Los pasos numerados arman la cota: la forma del resto, la cota de $e^c$ (con $e<3$ si $x>0$, con $1$ si $x\le0$), el cociente $|x|^{n+1}/(n+1)!$ y el resultado. Las barras comparan, para cada grado, el error real (azul) y la cota (naranja) contra el umbral de seis decimales, $0{,}5\cdot10^{-6}$ (verde). El botón salta al menor $n$ que lo garantiza.
>
> Cada barra naranja es una cota que se puede calcular sin conocer eˣ. Mira en qué grado la naranja cruza la línea verde: desde ahí los seis decimales están garantizados. Prueba x negativos y x = 5.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/07-taylor.html#07-lab-4

### Práctica (en la terminal): Con SymPy y NumPy: el error real contra la cota de Lagrange

Vas a pedirle a SymPy los polinomios de Taylor de $e^x$ y de $\ln(1+x)$ y a comparar, en muchos puntos, el error real con la cota de Lagrange. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `taylor_error.py` dentro de `calculo`.

```
"""Polinomios de Taylor de e^x y ln(1 + x): error real contra la cota de Lagrange.

Uso: python taylor_error.py   (guarda taylor_error.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

x = sp.symbols("x")
n = 5
P_exp = sp.series(sp.exp(x), x, 0, n + 1).removeO()
P_log = sp.series(sp.log(1 + x), x, 0, n + 1).removeO()
print("P5 de e^x      :", P_exp)
print("P5 de ln(1 + x):", P_log)

p_exp = sp.lambdify(x, P_exp, "numpy")
p_log = sp.lambdify(x, P_log, "numpy")

# Cotas de Lagrange con n = 5 (derivada sexta acotada en el intervalo)
def cota_exp(t):  # |e^c| < 3^max(t, 0) y |t|^6 / 6!
    return 3.0 ** np.maximum(t, 0) * np.abs(t) ** (n + 1) / 720

def cota_log(t):  # |f^(6)(c)| = 5!/(1 + c)^6 <= 5! si c >= 0
    return t ** (n + 1) / (n + 1)

t1 = np.linspace(-1, 1, 201)
t2 = np.linspace(0.01, 0.9, 200)
err_exp = np.abs(np.exp(t1) - p_exp(t1))
err_log = np.abs(np.log1p(t2) - p_log(t2))

for t in (0.1, 0.5, 0.9):
    e1 = abs(np.exp(t) - p_exp(t))
    e2 = abs(np.log1p(t) - p_log(t))
    print(f"x = {t}:  e^x error {e1:.2e}  cota {cota_exp(t):.2e}   |   ln(1+x) error {e2:.2e}  cota {cota_log(t):.2e}")

margen = 1e-15  # el redondeo de la máquina ronda 1e-16 cerca de x = 0
print("la cota queda por encima en todo el intervalo:",
      bool(np.all(cota_exp(t1) + margen >= err_exp)), bool(np.all(cota_log(t2) + margen >= err_log)))

fig, (izq, der) = plt.subplots(1, 2, figsize=(10, 4))
izq.semilogy(t1, err_exp + 1e-18, label="error real")
izq.semilogy(t1, cota_exp(t1) + 1e-18, "--", label="cota de Lagrange")
izq.set_title("e^x con P5, x en [-1, 1]")
der.semilogy(t2, err_log, label="error real")
der.semilogy(t2, cota_log(t2), "--", label="cota de Lagrange")
der.set_title("ln(1 + x) con P5, x en [0, 0.9]")
for eje in (izq, der):
    eje.set_xlabel("x")
    eje.legend()
    eje.grid(True)
fig.tight_layout()
fig.savefig("taylor_error.png", dpi=120)
print("listo: taylor_error.png")
```

2. Córrelo y abre `taylor_error.png`:

```
# Windows
python taylor_error.py

# macOS y Linux
python3 taylor_error.py
```

En esta máquina, la salida fue:

```
P5 de e^x      : x**5/120 + x**4/24 + x**3/6 + x**2/2 + x + 1
P5 de ln(1 + x): x**5/5 - x**4/4 + x**3/3 - x**2/2 + x
x = 0.1:  e^x error 1.41e-09  cota 1.55e-09   |   ln(1+x) error 1.54e-07  cota 1.67e-07
x = 0.5:  e^x error 2.34e-05  cota 3.76e-05   |   ln(1+x) error 1.83e-03  cota 2.60e-03
x = 0.9:  e^x error 8.45e-04  cota 1.98e-03   |   ln(1+x) error 5.02e-02  cota 8.86e-02
la cota queda por encima en todo el intervalo: True True
listo: taylor_error.png
```

**Qué observar:** la cota siempre queda por encima del error, como promete el [Corolario 7.10](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-cota). Cerca de $0$ casi lo toca y hacia los bordes se separa: en $x=0{,}9$ la cota de $e^x$ es más del doble del error, porque $3^{0{,}9}$ sobrestima $e^c$. Sin el `margen`, la comparación falla en algunos $x$ junto a $0$: allí el error real es tan pequeño que lo que se mide es el redondeo de la computadora, no el resto de Taylor.

> **En la práctica.** **Cómo calcula una calculadora.** Las bibliotecas matemáticas de los lenguajes (la `libm` de C, que usa Python por debajo) no guardan tablas de senos: reducen primero el argumento a un intervalo pequeño (por ejemplo, $\operatorname{sen}x$ con $|x|\le\pi/4$, usando la periodicidad y las identidades) y allí evalúan un polinomio. El polinomio suele no ser exactamente el de Taylor, sino uno ajustado para repartir el error en todo el intervalo, pero la idea es la misma: cerca de un punto, una función suave es casi un polinomio, y el resto dice cuántos términos hacen falta para la precisión de la máquina.

## Probar desigualdades con Taylor

Si se conoce el **signo** del resto, la fórmula de Taylor se vuelve una desigualdad. Es una de las técnicas más usadas en análisis: se escribe la función como su polinomio más un resto y se mira de qué lado queda.

**Proposición 7.14** (la exponencial queda sobre su tangente). Para todo $x$ real, $e^x\ge1+x$, con igualdad solo en $x=0$.

**Demostración · [Proposición 7.14](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-exp-recta).** Con $n=1$ y $a=0$, $e^x=1+x+\dfrac{e^c}{2}x^2$ con $c$ entre $0$ y $x$. El resto es $\ge0$ porque $e^c>0$ y $x^2\ge0$, y es $0$ solo si $x=0$.

∎

**Proposición 7.15** (el coseno sobre su parábola). Para todo $x$ real, $\cos x\ge1-\dfrac{x^2}{2}$.

La idea: el resto de orden 2 es $\dfrac{\operatorname{sen}c}{6}x^3$, que es positivo mientras $c$ esté en $(0,\pi)$; para $x$ grande la parábola ya está tan abajo que no hace falta Taylor.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-cos).** Las dos funciones son pares, así que basta $x\ge0$. En $x=0$ hay igualdad. Si $0<x\le\pi$: la fórmula de Taylor con $n=2$ y $a=0$ (recuerda que $\cos'''=\operatorname{sen}$) da

$$
\cos x=1-\frac{x^2}{2}+\frac{\operatorname{sen}c}{6}x^3,\qquad0<c<x\le\pi,
$$

y como $\operatorname{sen}c\ge0$ y $x^3>0$, el resto es $\ge0$. Si $x>\pi$: $1-\frac{x^2}{2}<1-\frac{\pi^2}{2}<-1\le\cos x$, porque $\pi^2>4$.

∎

*Diagrama: **$\cos x$ y su parábola de Taylor.** A la izquierda, $\cos x$ (azul) y $1-x^2/2$ (naranja): se tocan solo en $x=0$. A la derecha, la diferencia, sombreada en verde: nunca baja de $0$, y cerca del origen es tan plana como $x^4/24$ (punteada), el siguiente término de la serie.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-7))

No toda desigualdad que «se ve» en una figura cerca de $0$ es cierta en todo $\mathbb{R}$. El ejemplo de $\operatorname{sen}x$ lo muestra: $\operatorname{sen}x-\bigl(x-\tfrac{x^3}{6}\bigr)=\dfrac{\cos c}{120}x^5$, que es positivo para $x>0$ pequeño y negativo para $x<0$ pequeño. Por eso $\operatorname{sen}x\ge x-\frac{x^3}{6}$ vale para $x\ge0$ (ejercicio) y falla para todo $x<0$ cercano a $0$.

> **Laboratorio interactivo: Predice si cos x ≥ 1 − x²/2 para todo x y compruébalo con la gráfica de la diferencia y el signo del resto de Taylor**
>
> Elige una desigualdad y, antes de mirar, responde si vale para todo $x$. Entonces aparece abajo la diferencia entre la función y su polinomio, que es el resto de Taylor: verde donde es $\ge0$, rosa donde es negativa. Mueve $x$ para leer los valores. La lectura dice si acertaste y por qué, con el signo del resto. Además de $\cos x$ hay $e^x\ge1+x$, que también es cierta, y $\operatorname{sen}x\ge x-x^3/6$, que solo vale de un lado del $0$.
>
> Antes de mirar: ¿se cumple para todo x real?
>
> La gráfica de abajo es el resto de Taylor: la desigualdad vale justo donde el resto no es negativo. Mueve x por los dos lados del 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/07-taylor.html#07-lab-5

> **En la práctica.** **Aproximaciones que usa la física.** En un péndulo, $\operatorname{sen}\theta\approx\theta$ para ángulos chicos convierte una ecuación imposible de resolver a mano en una que sí se resuelve; el resto $\theta^3/6$ dice cuándo deja de valer (a $10°$ el error relativo es de medio por ciento). En relatividad, la energía cinética es $mc^2\bigl((1-v^2/c^2)^{-1/2}-1\bigr)$; el polinomio de Taylor de $(1-u)^{-1/2}$ es $1+\frac u2+\frac38u^2+\dots$, y el primer término da la fórmula de Newton, $\frac12mv^2$. El siguiente, $\frac38mv^4/c^2$, es la corrección relativista.

## El método de Newton: la tangente que busca raíces

Resolver $f(x)=0$ es difícil para casi cualquier $f$; resolver $L(x)=0$ con una recta es trivial. El método de Newton reemplaza la curva por su tangente, resuelve la recta y repite desde el punto nuevo.

Si $x_k$ es la aproximación actual, la tangente es $L(x)=f(x_k)+f'(x_k)(x-x_k)$, y se anula en

$$
x_{k+1}=x_k-\frac{f(x_k)}{f'(x_k)},\qquad\text{si }f'(x_k)\ne0 .\tag{7.5}
$$

Este es el **método de Newton** (*Newton's method*, también Newton-Raphson). Con la tangente de la sección 1: se apoya en el punto, sigue la recta hasta el eje y vuelve a la curva.

*Diagrama: **Newton para $x^2-2=0$ desde $x_0=3$.** Cada tangente naranja baja hasta el eje en el punto siguiente, y la línea de puntos vuelve a la curva. A la derecha, las iteraciones: el error pasa de $0{,}42$ a $0{,}048$, $0{,}00079$, $2{,}2\cdot10^{-7}$ y $1{,}7\cdot10^{-14}$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-8))

**Ejemplo 7.16** (la raíz de 2 a la manera babilónica). Con $f(x)=x^2-2$, la fórmula [(7.5)](https://aaramirez.github.io/mate-calculo/07-taylor.html#eq:c07-newton) queda

$$
x_{k+1}=x_k-\frac{x_k^2-2}{2x_k}=\frac12\Bigl(x_k+\frac{2}{x_k}\Bigr),
$$

el promedio de $x_k$ y $2/x_k$. Es el **método babilónico** o de Herón (*Babylonian method*), mucho más antiguo que el cálculo. Desde $x_0=1$: $x_1=1{,}5$, $x_2=1{,}416666\ldots$, $x_3=1{,}41421568\ldots$, $x_4=1{,}41421356237469\ldots$ Las cifras correctas pasan de 1 a 3, a 6 y a 12: se duplican en cada paso.

Que las cifras se dupliquen tiene una explicación con Taylor. Si $r$ es la raíz y $e_k=x_k-r$, Taylor de grado 1 en $x_k$ da $0=f(r)=f(x_k)-f'(x_k)e_k+\frac{f''(\xi)}{2}e_k^2$, y despejando con la fórmula [(7.5)](https://aaramirez.github.io/mate-calculo/07-taylor.html#eq:c07-newton):

$$
e_{k+1}=\frac{f''(\xi)}{2f'(x_k)}\,e_k^2 .
$$

El error nuevo es proporcional al **cuadrado** del anterior: si $e_k\approx10^{-6}$, $e_{k+1}\approx10^{-12}$. Es la **convergencia cuadrática** (*quadratic convergence*). La cuenta supone que $f'$ no se anula cerca de la raíz y que $x_0$ ya está cerca; con hipótesis precisas, el teorema y su demostración están en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

*Diagrama: **Newton como algoritmo.** Con $x_0$, una tolerancia y un máximo de pasos: se evalúan $f$ y $f'$, se rechaza una tangente horizontal, se calcula el punto nuevo y se pregunta si se movió menos que la tolerancia (devuelve la raíz) o si se agotaron los pasos (avisa que no convergió). Si no, se repite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-9))

Newton es rápido cuando funciona, pero no siempre funciona.

- **Tangente horizontal o casi.** Si $f'(x_k)=0$, la fórmula no se puede aplicar; si es casi $0$, el paso siguiente salta lejos.
- **Ciclos.** Con $f(x)=x^3-2x+2$ y $x_0=0$, se obtiene $x_1=1$ y $x_2=0$: el método da vueltas para siempre sin acercarse a la raíz, $-1{,}769\ldots$
- **Divergencia.** Con $f(x)=\sqrt[3]{x}$, la fórmula da $x_{k+1}=-2x_k$: cada paso duplica la distancia a la raíz $0$. Con $\arctan x$ pasa desde $|x_0|$ mayor que $1{,}39$, más o menos.

*Diagrama: **Tres maneras de fallar.** El ciclo de $x^3-2x+2$ entre $0$ y $1$; la divergencia de $x^{1/3}$, que salta de $1$ a $-2$ y a $4$; y la tangente casi plana de $x^2-1$ en $x_0=0{,}05$, que manda el punto siguiente a $10{,}025$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/07-taylor.html#07-diagrama-10))

Por eso los programas combinan a Newton con métodos seguros como la bisección del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html): bisección para acercarse, Newton para terminar rápido. `scipy.optimize.newton` implementa Newton (y la secante si no le das $f'$); `scipy.optimize.brentq` combina bisección con interpolación y siempre converge si hay cambio de signo.

> **Laboratorio interactivo: Newton paso a paso: elige el punto de partida y mira las tangentes acercarse a la raíz, o escaparse**
>
> Elige una función y el punto de partida $x_0$ (con el deslizador o tocando el lienzo) y da pasos de a uno o de a cinco. Cada paso dibuja la tangente hasta el eje y la línea que vuelve a la curva; la raíz está en verde. La lectura lista los últimos $x_k$ con su error y avisa si el método convergió, entró en un ciclo, se alejó o encontró una tangente horizontal.
>
> También puedes tocar el lienzo para poner x₀ donde quieras. Prueba x³ − 2x + 2 desde x₀ = 0, x^(1/3) desde cualquier punto y arctan x desde 1,3 y desde 1,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/07-taylor.html#07-lab-2

### Práctica (en la terminal): Newton a mano y con SciPy

Vas a programar el método con la fórmula [(7.5)](https://aaramirez.github.io/mate-calculo/07-taylor.html#eq:c07-newton) y a compararlo con `scipy.optimize.newton`, en dos casos que convergen y en el ciclo de $x^3-2x+2$. Usa la carpeta `calculo` con su entorno activado.

1. Guarda este programa como `newton.py`.

```
"""El método de Newton a mano y con SciPy.

Uso: python newton.py
"""
import math
from scipy.optimize import newton

def mi_newton(f, df, x0, tol=1e-12, maximo=50):
    x = x0
    for k in range(maximo):
        d = df(x)
        if d == 0:
            raise ZeroDivisionError("tangente horizontal")
        x_nuevo = x - f(x) / d
        print(f"  paso {k + 1}: x = {x_nuevo:.15f}")
        if abs(x_nuevo - x) < tol:
            return x_nuevo
        x = x_nuevo
    raise RuntimeError("no convergió")

casos = [
    ("x^2 - 2", lambda x: x * x - 2, lambda x: 2 * x, 1.0),
    ("cos x - x", lambda x: math.cos(x) - x, lambda x: -math.sin(x) - 1, 1.0),
]
for nombre, f, df, x0 in casos:
    print(f"{nombre}, desde x0 = {x0}:")
    r = mi_newton(f, df, x0)
    s = newton(f, x0, fprime=df)
    print(f"  a mano: {r:.15f}   SciPy: {s:.15f}   diferencia: {abs(r - s):.1e}")

print("x^3 - 2x + 2 desde x0 = 0:")
try:
    newton(lambda x: x**3 - 2 * x + 2, 0.0, fprime=lambda x: 3 * x * x - 2, maxiter=20)
except RuntimeError as e:
    print("  SciPy avisa:", e)
```

2. Córrelo:

```
# Windows
python newton.py

# macOS y Linux
python3 newton.py
```

En esta máquina, la salida fue:

```
x^2 - 2, desde x0 = 1.0:
  paso 1: x = 1.500000000000000
  paso 2: x = 1.416666666666667
  paso 3: x = 1.414215686274510
  paso 4: x = 1.414213562374690
  paso 5: x = 1.414213562373095
  paso 6: x = 1.414213562373095
  a mano: 1.414213562373095   SciPy: 1.414213562373095   diferencia: 2.2e-16
cos x - x, desde x0 = 1.0:
  paso 1: x = 0.750363867840244
  paso 2: x = 0.739112890911362
  paso 3: x = 0.739085133385284
  paso 4: x = 0.739085133215161
  paso 5: x = 0.739085133215161
  a mano: 0.739085133215161   SciPy: 0.739085133215161   diferencia: 0.0e+00
x^3 - 2x + 2 desde x0 = 0:
  SciPy avisa: Failed to converge after 20 iterations, value is 0.0.
```

**Qué observar:** cuenta los decimales que coinciden entre un paso y el siguiente: 1, 3, 6, 12 y el máximo de la máquina; es la convergencia cuadrática. La diferencia de $2{,}2\cdot10^{-16}$ con SciPy es una unidad del último dígito de un número de máquina. En el tercer caso SciPy no inventa una raíz: avisa que no convergió después de 20 iteraciones y que quedó en $0$, el punto del ciclo.

## La serie de Taylor completa está en Sucesiones y series; el análisis del error de Newton, en Análisis numérico

Este capítulo usó polinomios de grado fijo. Dos preguntas quedan abiertas y tienen su curso propio.

**¿Qué pasa si $n\to\infty$?** Para $e^x$, el resto $e^c x^{n+1}/(n+1)!$ tiende a $0$ para todo $x$, y se puede escribir $e^x=\sum_{k\ge0}x^k/k!$, la **serie de Taylor** (*Taylor series*). Para $\ln(1+x)$ la serie solo converge si $-1<x\le1$. Y existen funciones con todas sus derivadas en $0$ iguales a $0$ que no son la función $0$, como $e^{-1/x^2}$ (completada con $0$ en $x=0$): todos sus polinomios de Taylor en $0$ son nulos y nunca se le acercan. Cuándo una serie converge, y a qué, se estudia en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html).

**¿Cuándo converge Newton y qué tan rápido?** La cuenta de la sección anterior es la semilla del teorema de convergencia local, que [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) demuestra junto con los métodos de la secante y de punto fijo.

Las derivadas que Taylor y Newton necesitan ya no se calculan a mano en la industria. Las bibliotecas de aprendizaje automático, como PyTorch y JAX, hacen **diferenciación automática** (*automatic differentiation*): aplican la regla de la cadena al programa que calcula $f$ y obtienen $f'$ exacta, sin fórmulas ni cocientes. JAX incluye además un módulo experimental, `jax.experimental.jet`, que propaga polinomios de Taylor de orden alto por un programa.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Escribe el polinomio de Taylor de grado 3 de $f(x)=e^{2x}$ en $a=0$ y el de $g(x)=\ln x$ en $a=1$.

**Pista.** Calcula las tres primeras derivadas y divide la $k$-ésima por $k!$.

**Solución.** $f^{(k)}(0)=2^k$, así que $P_3(x)=1+2x+2x^2+\tfrac43x^3$. Para $g$: $g(1)=0$, $g'(1)=1$, $g''(1)=-1$, $g'''(1)=2$, y $P_3(x)=(x-1)-\tfrac12(x-1)^2+\tfrac13(x-1)^3$.

**Ejercicio 7.2** ★☆☆. Usa la linealización de $\sqrt[3]{x}$ en $a=8$ para aproximar $\sqrt[3]{8{,}1}$.

**Pista.** $f'(x)=\tfrac13x^{-2/3}$ y $8^{2/3}=4$.

**Solución.** $f'(8)=\tfrac1{12}$ y $L(8{,}1)=2+\tfrac{0{,}1}{12}=2{,}008333\ldots$ El valor verdadero es $2{,}0082988\ldots$: el error es $3{,}4\cdot10^{-5}$.

**Ejercicio 7.3** ★☆☆. A las 2 h Sofía está en el km 160 y va a 120 km/h. Estima con la tangente su posición a las $1{,}9$ h y compara con $s(1{,}9)$.

**Pista.** $L(t)=160+120(t-2)$, y el error exacto es $10(t-2)^3$ en valor absoluto.

**Solución.** $L(1{,}9)=148$ km y $s(1{,}9)=148{,}01$ km. El error es $0{,}01$ km: diez metros, igual que a las $2{,}1$ h pero del otro lado, porque la tangente cruza la curva en la inflexión.

**Ejercicio 7.4** ★★☆. Acota el error de aproximar $\cos0{,}5$ con $P_4(x)=1-\frac{x^2}{2}+\frac{x^4}{24}$ y compara con el error real.

**Pista.** Como el término de grado 5 del coseno es $0$, $P_4=P_5$: usa el resto de orden 5, con $|\cos^{(6)}|\le1$.

**Solución.** $|R_5|\le\dfrac{0{,}5^6}{6!}=\dfrac{0{,}015625}{720}\approx2{,}17\cdot10^{-5}$. $P_4(0{,}5)=0{,}8776042$ y $\cos0{,}5=0{,}8775826$: el error real es $2{,}16\cdot10^{-5}$, casi igual a la cota.

**Ejercicio 7.5** ★★☆. ¿Cuántos términos del polinomio de Maclaurin de $e^x$ garantizan seis decimales de $\sqrt e=e^{0{,}5}$?

**Pista.** La cota es $3^{0{,}5}\cdot0{,}5^{n+1}/(n+1)!$; busca el menor $n$ con cota menor que $0{,}5\cdot10^{-6}$.

**Solución.** Con $n=6$ la cota es $2{,}7\cdot10^{-6}$; con $n=7$, $1{,}7\cdot10^{-7}$. Basta $n=7$, es decir, ocho términos.

**Ejercicio 7.6** ★★☆. Demuestra que $\ln(1+x)\le x$ para todo $x>-1$, y que $\operatorname{sen}x\ge x-\frac{x^3}{6}$ para todo $x\ge0$.

**Pista.** Para el logaritmo usa Taylor con $n=1$: la segunda derivada es $-1/(1+t)^2$. Para el seno, deriva $h(x)=\operatorname{sen}x-x+\frac{x^3}{6}$ y usa la [Proposición 7.15](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-cos).

**Solución.** $\ln(1+x)=x-\dfrac{x^2}{2(1+c)^2}\le x$, porque el resto es $\le0$. Para el seno, $h(0)=0$ y $h'(x)=\cos x-1+\frac{x^2}{2}\ge0$ por la [Proposición 7.15](https://aaramirez.github.io/mate-calculo/07-taylor.html#c07-cos); una función con derivada $\ge0$ es creciente ([capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)), así que $h(x)\ge h(0)=0$ para $x\ge0$.

**Ejercicio 7.7** ★★☆. Aplica tres pasos de Newton a $x^3-2=0$ desde $x_0=1$ y compara con $\sqrt[3]2$.

**Pista.** $x_{k+1}=x_k-\dfrac{x_k^3-2}{3x_k^2}$.

**Solución.** $x_1=1{,}333333$, $x_2=1{,}263889$, $x_3=1{,}259933$. Como $\sqrt[3]2=1{,}259921\ldots$, el error de $x_3$ es $1{,}2\cdot10^{-5}$, y $x_4=1{,}2599210500$ ya acierta nueve decimales.

**Ejercicio 7.8** ★★★. (a) Muestra que la tangente de $\sqrt t$ en $t=a$, evaluada en $t=x$, vale $\dfrac{a+x}{2\sqrt a}$, y que da lo mismo con $a$ que con $x^2/a$. (b) Explica con eso por qué $\sqrt{1{,}1}\approx1{,}05$ sale igual desde $a=1$ y desde $a=1{,}21$.

**Pista.** $\sqrt a+\dfrac{x-a}{2\sqrt a}=\dfrac{2a+x-a}{2\sqrt a}$. Para la segunda parte, reemplaza $a$ por $x^2/a$ y simplifica.

**Solución.** (a) La primera parte es la cuenta de la pista. Con $b=x^2/a$: $\dfrac{b+x}{2\sqrt b}=\dfrac{x^2/a+x}{2x/\sqrt a}=\dfrac{x(x+a)/a}{2x/\sqrt a}=\dfrac{x+a}{2\sqrt a}$. (b) Con $x=1{,}1$ y $a=1$, $x^2/a=1{,}21$: las dos tangentes cortan la vertical $t=1{,}1$ en el mismo punto, $\frac{2{,}1}{2}=1{,}05$. Por eso alejar el punto de apoyo no siempre empeora: $1{,}21$ está a $0{,}11$ de $1{,}1$, un poco más lejos que $1$, y da el mismo error.

**Ejercicio 7.9** ★★★. Usa $P_2(1)$ y el resto de Lagrange para probar que $2{,}5<e<3$ sin calculadora.

**Pista.** El resto $R_2=\dfrac{e^c}{3!}$ con $0<c<1$ es positivo y menor que $e/6$.

**Solución.** $P_2(1)=1+1+\tfrac12=2{,}5$ y $e=2{,}5+R_2$ con $0<R_2<\dfrac{e}{6}$. La primera desigualdad da $e>2{,}5$. La segunda da $e-2{,}5<\dfrac e6$, es decir $\dfrac{5e}{6}<2{,}5$, y así $e<3$.

## Con la IA

### Prompt para la IA: Revisar mi cota de error

```
Voy a aproximar un número con un polinomio de Taylor y a acotar el error con el resto de Lagrange. No me des la respuesta: revisa si acoté bien la derivada $n+1$ en el intervalo correcto, si usé el valor que estoy calculando dentro de la cota y si el número de decimales que afirmo está garantizado. Empieza con $\ln1{,}2$ usando $\ln(1+x)$ en $a=0$.
```

### Prompt para la IA: Newton en otros problemas

```
Propónme tres ecuaciones donde el método de Newton converja, una donde entre en un ciclo y una donde diverja. Para cada una pídeme que prediga qué pasará desde un $x_0$ dado antes de calcular, y corrige mis pasos uno por uno.
```

## La idea clave

Cerca de un punto, toda función suave es casi un polinomio, y el resto dice cuánto casi. El polinomio de Taylor copia el valor y las $n$ primeras derivadas en $a$; la fórmula de Lagrange, demostrada con $n+1$ aplicaciones de Rolle, escribe el error como $f^{(n+1)}(c)(x-a)^{n+1}/(n+1)!$. Acotar esa derivada convierte una aproximación en un intervalo seguro; conocer su signo convierte la fórmula en una desigualdad; y usar solo la tangente, una y otra vez, da el método de Newton, que duplica las cifras correctas en cada paso cuando arranca cerca de la raíz.

## Pruébate

### Pruébate

- **¿Qué copia de $f$ el polinomio de Taylor de grado $n$ en $a$?**
  Respuesta: El valor $f(a)$ y las derivadas $f'(a),\dots,f^{(n)}(a)$.
- **¿Qué teorema es la fórmula de Taylor con $n=0$?**
  Respuesta: El teorema del valor medio de Lagrange.
- **¿Por qué el polinomio de Maclaurin del seno no tiene potencias pares?**
  Respuesta: Porque las derivadas pares del seno en $0$ valen $0$; el seno es impar.
- **¿Una cota del error menor que $10^{-6}$ garantiza seis decimales correctos?**
  Respuesta: No siempre: el intervalo puede contener números que difieren en el sexto decimal; hace falta acotar por $0{,}5\cdot10^{-6}$ o mirar el intervalo.
- **¿Qué hace Newton con la tangente?**
  Respuesta: La sigue hasta el eje y usa ese corte como la aproximación siguiente: $x_{k+1}=x_k-f(x_k)/f'(x_k)$.
- **Nombra dos maneras en que Newton puede fallar.**
  Respuesta: Una tangente horizontal o casi, un ciclo como el de $x^3-2x+2$ desde $0$, o la divergencia de $\sqrt[3]{x}$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la aproximación minimax y el algoritmo de Remez, y por qué las bibliotecas matemáticas los prefieren al polinomio de Taylor?
   Pista: busca «minimax polynomial approximation Remez algorithm libm».
2. ¿Qué es la reducción de argumento y por qué calcular el seno de un número enorme, como $10^{22}$, es difícil?
   Pista: busca «argument reduction Payne Hanek».
3. ¿Cómo funcionaba el famoso cálculo rápido de $1/\sqrt x$ del videojuego Quake III y qué papel tiene un paso de Newton?
   Pista: busca «fast inverse square root Newton iteration».
4. ¿Qué son los fractales de Newton y por qué las cuencas de atracción en el plano complejo tienen bordes tan complicados?
   Pista: busca «Newton fractal basins of attraction».
5. ¿Qué es la aproximación de Padé y cuándo aproxima mejor que un polinomio de Taylor?
   Pista: busca «Padé approximant versus Taylor».

## Para saber más

### Para saber más

- [Taylor's theorem](https://en.wikipedia.org/wiki/Taylor%27s_theorem) · enunciados, formas del resto y demostraciones, en inglés
- [Taylor and Maclaurin Series (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/6-3-taylor-and-maclaurin-series) · polinomios de Taylor y el resto, con ejercicios, en inglés
- [Newton's Method (OpenStax Calculus 1)](https://openstax.org/books/calculus-volume-1/pages/4-9-newtons-method) · el método, ejemplos y fallas, en inglés
- [Newton's Method (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/NewtonsMethod.aspx) · ejemplos resueltos paso a paso, en inglés
- [scipy.optimize.newton](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.newton.html) · la función de la práctica, en inglés
- [Series expansions en SymPy](https://docs.sympy.org/latest/modules/series/series.html) · series y sus opciones, en inglés
