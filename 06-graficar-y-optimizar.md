---
titulo: "Graficar y optimizar con la derivada"
curso: "Cálculo en una variable"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Graficar y optimizar con la derivada

*La derivada no solo mide qué tan rápido cambia algo: su signo dice si la curva sube o baja, y el de la segunda derivada, hacia dónde se dobla. Con esas dos lecturas se dibuja una gráfica sin tabular cien puntos y se responden preguntas de todos los días: cuál es la lata que gasta menos aluminio, por dónde debe correr un salvavidas, en qué instante Sofía iba más rápido por la autopista. Este capítulo convierte los teoremas del valor medio en un método para dibujar y otro para optimizar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Crecimiento y decrecimiento con el signo de f′

Imagina que vas en el carro con los ojos vendados y solo puedes mirar el velocímetro. Si la aguja marca más de cero, avanzas; si marcara un número negativo (ir en reversa), retrocederías. Sin ver la carretera sabes en qué sentido se mueve el odómetro. La derivada es ese velocímetro de cualquier función: su signo dice si la gráfica sube o baja.

> **Imagínalo así.** Una gráfica es un camino de montaña visto de perfil y la derivada es la inclinación que marca un clinómetro en el tablero. No hace falta ver el paisaje entero: donde el clinómetro marca subida, el camino sube; donde marca bajada, baja; y donde marca cero, puede haber una cima, un valle o un descansillo. Este capítulo enseña a reconstruir el paisaje con las lecturas del tablero.

Una función $f$ es **creciente** (*increasing*) en un intervalo $I$ si $x<y$ en $I$ implica $f(x)\le f(y)$, y **estrictamente creciente** si implica $f(x)<f(y)$; **decreciente** y **estrictamente decreciente** se definen con las desigualdades al revés. El [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html) demostró, con el teorema del valor medio de Lagrange ([Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm)), la regla que usa todo este capítulo:

**Proposición 6.1** (el signo de f′ decide el sentido). Sea $f$ continua en un intervalo $I$ y derivable en su interior. Si $f'(x)>0$ en el interior de $I$, $f$ es estrictamente creciente en $I$; si $f'(x)<0$, estrictamente decreciente; si $f'(x)\ge0$, creciente; y si $f'(x)\le0$, decreciente.

La razón, en una línea: para $x<y$ en $I$ hay un $c$ entre ellos con $f(y)-f(x)=f'(c)\,(y-x)$, y el signo del producto es el de $f'(c)$. Es el [Corolario 5.7](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-creciente), que se cita aquí sin repetir la prueba.

Dos cuidados. Primero, la regla trabaja en **intervalos**: $f(x)=-1/x$ tiene $f'(x)=1/x^2>0$ en todo su dominio y sin embargo $f(-1)=1>f(1)=-1$; lo que pasa es que el dominio $\mathbb{R}\setminus\{0\}$ no es un intervalo, y en cada uno de sus dos pedazos sí es creciente. Segundo, la recíproca falla a medias: $x^3$ es estrictamente creciente y $f'(0)=0$. Una derivada positiva garantiza el crecimiento estricto, pero el crecimiento estricto no garantiza una derivada positiva en todas partes.

**Ejemplo 6.2** (dónde sube x³ − 3x). Para $f(x)=x^3-3x$, $f'(x)=3x^2-3=3(x+1)(x-1)$. Los factores cambian de signo en $-1$ y en $1$, así que $f'>0$ en $(-\infty,-1)$ y en $(1,\infty)$, y $f'<0$ en $(-1,1)$. Por la [Proposición 6.1](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-signo), $f$ sube, baja y vuelve a subir. Como $f$ es continua, se pueden incluir los extremos: es estrictamente creciente en $(-\infty,-1]$ y en $[1,\infty)$, y estrictamente decreciente en $[-1,1]$.

*Diagrama: **El signo de $f'$ dice si $f$ sube o baja.** Arriba, $f(x)=x^3-3x$ pintada en verde donde sube y en naranja donde baja. Abajo, alineada, su derivada $3x^2-3$: la zona verde está donde la parábola queda sobre el eje y la naranja donde queda debajo. Las líneas punteadas unen los ceros de $f'$ con el máximo y el mínimo de $f$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-1))

En el viaje de Sofía, $s(t)=60t^2-10t^3$ y $v(t)=s'(t)=120t-30t^2=30t(4-t)$, que es positiva en $(0,4)$. Por la proposición, la posición crece en todo $[0,4]$: Sofía nunca retrocede, y el odómetro avanza de $0$ a $320$ km sin volver atrás. Lo que el velocímetro no dice es dónde está el carro, solo hacia dónde va.

## Máximos y mínimos: criterio de la primera derivada

**Definición 6.3** (extremos locales y absolutos). Sea $f$ definida en un conjunto $D$ y $c\in D$. $f$ tiene un **máximo local** (*local maximum*) en $c$ si hay un $\delta>0$ con $f(x)\le f(c)$ para todo $x\in D$ con $|x-c|<\delta$; un **mínimo local** (*local minimum*) si $f(x)\ge f(c)$ para esos $x$. Es un **máximo absoluto** (*global maximum*) si $f(x)\le f(c)$ para todo $x\in D$, y análogo el mínimo absoluto. Los máximos y mínimos se llaman **extremos** (*extrema*).

Un pico de una cordillera es un máximo local; el más alto de todos es el absoluto. Un máximo absoluto es también local, pero no al revés.

**Definición 6.4** (punto crítico). Un **punto crítico** (*critical point*) de $f$ es un punto $c$ interior al dominio donde $f'(c)=0$ o $f'(c)$ no existe.

El teorema de Fermat del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html), [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat), dice que si $f$ tiene un extremo local en un punto interior $c$ y es derivable allí, entonces $f'(c)=0$. Por eso **los extremos locales interiores están entre los puntos críticos**. Pero un punto crítico es solo un candidato: $x^3$ tiene $f'(0)=0$ y en $0$ no hay ni máximo ni mínimo. Y $|x|$ tiene un mínimo en $0$ justo donde no hay derivada. Hace falta un criterio que decida.

*Diagrama: **Cuatro puntos críticos, cuatro desenlaces.** Un máximo (el signo de $f'$ pasa de $+$ a $-$), un mínimo (de $-$ a $+$), $x^3$ en el origen ($f'=0$ con signo $+$ a los dos lados: no hay extremo) y la esquina de $|x|$, donde $f'$ no existe y hay un mínimo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-3))

**Teorema 6.5** (criterio de la primera derivada). Sea $f$ continua en $c$ y derivable en $(c-\delta,c)\cup(c,c+\delta)$ para algún $\delta>0$.

1. Si $f'>0$ en $(c-\delta,c)$ y $f'<0$ en $(c,c+\delta)$, $f$ tiene un máximo local estricto en $c$.
2. Si $f'<0$ en $(c-\delta,c)$ y $f'>0$ en $(c,c+\delta)$, $f$ tiene un mínimo local estricto en $c$.
3. Si $f'$ tiene el mismo signo a los dos lados, $f$ no tiene extremo en $c$.

La idea: si la curva sube hasta $c$ y baja desde $c$, el punto $c$ es la cima.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-primera).** (1) $f$ es continua en $(c-\delta,c]$ y $f'>0$ en su interior, así que por la [Proposición 6.1](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-signo) es estrictamente creciente allí: $f(x)<f(c)$ para $x\in(c-\delta,c)$. Del mismo modo, $f$ es estrictamente decreciente en $[c,c+\delta)$, y $f(x)<f(c)$ para $x\in(c,c+\delta)$. Luego $f(c)$ es mayor que todos los valores cercanos. (2) es (1) aplicado a $-f$. (3) Si $f'>0$ a los dos lados, $f$ es estrictamente creciente en $(c-\delta,c]$ y en $[c,c+\delta)$, de modo que $f(x)<f(c)<f(y)$ para $x<c<y$ cercanos: $c$ no es ni máximo ni mínimo. El caso negativo es igual.

∎

El teorema no pide que $f'(c)$ exista: por eso sirve para la esquina de $|x|$ y para $x^{2/3}$, que tiene una cúspide en $0$.

El modo práctico de aplicarlo es la **tabla de signos** (*sign chart*): se marcan en la recta los puntos críticos y los puntos fuera del dominio, se averigua el signo de $f'$ en cada tramo (basta un valor de prueba, o el signo de cada factor) y se leen los cambios.

*Diagrama: **Tabla de signos de $f(x)=x^3-3x$.** Las columnas son los tramos y los puntos críticos $-1$ y $1$. Las dos primeras filas dan el signo de cada factor de $f'(x)=3(x+1)(x-1)$; la tercera, su producto; la cuarta resume la forma: sube hasta el máximo $f(-1)=2$, baja hasta el mínimo $f(1)=-2$ y vuelve a subir.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-2))

> **Laboratorio interactivo: Arrastra un punto por la curva y mira llenarse la tabla de signos de f′ y f″, con flechas de crecimiento y arcos de convexidad**
>
> Elige una función: $x^3-3x$, la posición de Sofía $s(t)$, $x^4-4x^3$ o $x\,e^{-x}$. Arrastra el punto naranja (o usa el deslizador): la recta verde es la tangente y cada tramo que visitas llena su columna de la tabla con el signo de $f'$, el de $f''$ y la forma (↗ o ↘, ∪ o ∩). Al detenerte sobre un punto marcado, la lectura dice si es máximo, mínimo o inflexión. Busca en $x^4-4x^3$ el punto donde $f'=0$ y no hay extremo.
>
> Arrastra el punto naranja por toda la curva: cada tramo que visitas llena su columna en la tabla, con el signo de f′, el de f″ y la forma.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-lab-3

Para los **extremos absolutos** en un intervalo cerrado se usa además el teorema de Weierstrass del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html): una función continua en $[a,b]$ alcanza un máximo y un mínimo.

**Proposición 6.6** (método del intervalo cerrado). Si $f$ es continua en $[a,b]$, sus extremos absolutos están entre los valores $f(a)$, $f(b)$ y $f(c)$, con $c$ punto crítico en $(a,b)$.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-cerrado).** Por Weierstrass, el máximo se alcanza en algún $c\in[a,b]$. O $c$ es un extremo del intervalo, o es interior; en ese caso es un máximo local, y si $f'(c)$ existe vale $0$ por [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat). Así que $c$ es $a$, $b$ o un punto crítico. Igual con el mínimo.

∎

**Ejemplo 6.7** (la mayor velocidad de Sofía). En $[0,4]$, $v(t)=120t-30t^2$ es continua y $v'(t)=a(t)=120-60t$ se anula solo en $t=2$. Los candidatos dan $v(0)=0$, $v(2)=120$ y $v(4)=0$: la velocidad máxima es $120$ km/h, a las dos horas, justo el límite de la autopista. La aceleración, en cambio, es una recta: sus extremos en $[0,4]$ están en los bordes, $a(0)=120$ y $a(4)=-120$ km/h². Ahí el método se apoya en los bordes y no en los puntos críticos.

## Convexidad, puntos de inflexión y criterio de la segunda derivada

Dos curvas pueden subir las dos y verse muy distintas: una cada vez más empinada, como una rampa de patinaje, y otra cada vez más plana, como una colina que se acaba. La diferencia está en cómo cambia la pendiente.

**Definición 6.8** (función convexa y cóncava). $f$ es **convexa** (*convex*) en un intervalo $I$ si para todo $x,y\in I$ y todo $t\in[0,1]$

$$
f\bigl(tx+(1-t)y\bigr)\le t\,f(x)+(1-t)\,f(y),\tag{6.1}
$$

es decir, si cada cuerda queda por encima de la gráfica. Es **cóncava** (*concave*) si $-f$ es convexa: cada cuerda queda por debajo.

Algunos textos dicen «cóncava hacia arriba» por convexa y «cóncava hacia abajo» por cóncava; aquí se usan las palabras cortas. La imagen que ayuda: una convexa es un valle que **sostiene agua** y una cóncava, una colina que la **derrama**.

*Diagrama: **Convexa y cóncava.** A la izquierda, un valle: la cuerda naranja entre dos puntos queda encima y la tangente verde queda debajo. A la derecha, una colina: todo al revés. Cada panel lleva la condición sobre $f''$ y sobre $f'$ que lo garantiza.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-4))

**Teorema 6.9** (convexidad con derivadas). Sea $f$ derivable en un intervalo abierto $I$.

1. Si $f'$ es creciente en $I$, la tangente en cada punto queda debajo de la gráfica: $f(x)\ge f(a)+f'(a)(x-a)$ para todo $a,x\in I$, y $f$ es convexa en $I$.
2. En particular, si $f''(x)\ge0$ en $I$, $f$ es convexa; si $f''(x)\le0$, es cóncava.

La idea: con la pendiente siempre creciendo, la curva se despega de su tangente hacia arriba.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-convexa-derivada).** (1) Sean $a\ne x$ en $I$. Por el valor medio ([Teorema 5.4](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-tvm)) hay un $\xi$ entre $a$ y $x$ con $f(x)-f(a)=f'(\xi)(x-a)$, así que

$$
f(x)-f(a)-f'(a)(x-a)=\bigl(f'(\xi)-f'(a)\bigr)(x-a).
$$

Si $x>a$, entonces $\xi>a$ y $f'(\xi)-f'(a)\ge0$; si $x<a$, los dos factores son $\le0$. En ambos casos el producto es $\ge0$: la tangente queda debajo. Ahora la cuerda: sean $x,y\in I$, $t\in[0,1]$ y $z=tx+(1-t)y$. La tangente en $z$ da $f(x)\ge f(z)+f'(z)(x-z)$ y $f(y)\ge f(z)+f'(z)(y-z)$. Se multiplica la primera por $t$, la segunda por $1-t$ y se suman:

$$
t\,f(x)+(1-t)\,f(y)\ge f(z)+f'(z)\bigl(tx+(1-t)y-z\bigr)=f(z),
$$

que es [(6.1)](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#eq:c06-convexa). (2) Si $f''\ge0$, la [Proposición 6.1](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-signo) aplicada a $f'$ dice que $f'$ es creciente, y se aplica (1). Para cóncava, se aplica a $-f$.

∎

También vale la recíproca: una función derivable y convexa tiene $f'$ creciente (la prueba compara pendientes de cuerdas y está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)). Con ella, la segunda derivada se lee como la «aceleración» de la curva.

**Definición 6.10** (punto de inflexión). Sea $f$ continua en $c$ y con recta tangente en $(c,f(c))$. El punto es un **punto de inflexión** (*inflection point*) si $f$ es convexa a un lado de $c$ y cóncava al otro, en un intervalo $(c-\delta,c+\delta)$.

**Proposición 6.11** (en una inflexión, f″ se anula). Si $f$ es derivable cerca de $c$, $(c,f(c))$ es un punto de inflexión y $f''(c)$ existe, entonces $f''(c)=0$. Y si $f''$ cambia de signo en $c$, $(c,f(c))$ es un punto de inflexión.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-inflexion-cero).** Si $f$ es convexa en $(c-\delta,c]$ y cóncava en $[c,c+\delta)$, por la recíproca citada $f'$ crece hasta $c$ y decrece después: $f'$ tiene un máximo local en $c$, y por [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat) aplicado a $f'$, $f''(c)=0$. La segunda parte es el [Teorema 6.9](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-convexa-derivada) a cada lado.

∎

La condición $f''(c)=0$ es necesaria, no suficiente: $x^4$ tiene $f''(0)=0$ y es convexa en todo $\mathbb{R}$. Lo que decide, otra vez, es el cambio de signo.

**Sofía, de nuevo.** La aceleración $a(t)=s''(t)=120-60t$ es positiva antes de $t=2$ y negativa después. Así, $s$ es convexa en $[0,2]$ (Sofía acelera y el odómetro gira cada vez más rápido), cóncava en $[2,4]$ (frena) y tiene una inflexión en $t=2$, con $s(2)=240-80=160$ km: la mitad exacta del viaje. El punto de inflexión de la posición es el máximo de la velocidad.

*Diagrama: **El viaje de Sofía en tres pisos.** Arriba, la posición $s(t)$ con forma de S; en medio, la velocidad $v(t)$ con su máximo de $120$ km/h; abajo, la aceleración $a(t)$, que cruza el cero. La línea naranja en $t=2$ une la inflexión de $s$, el máximo de $v$ y el cero de $a$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-5))

La segunda derivada también clasifica puntos críticos sin mirar los tramos.

**Teorema 6.12** (criterio de la segunda derivada). Sea $f$ derivable cerca de $c$, con $f'(c)=0$ y $f''(c)$ existente. Si $f''(c)>0$, $f$ tiene un mínimo local estricto en $c$; si $f''(c)<0$, un máximo local estricto. Si $f''(c)=0$, el criterio no decide.

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-segunda).** Por definición de derivada y porque $f'(c)=0$,

$$
f''(c)=\lim_{x\to c}\frac{f'(x)-f'(c)}{x-c}=\lim_{x\to c}\frac{f'(x)}{x-c}>0.
$$

Entonces el cociente es positivo para $x$ cerca de $c$, $x\ne c$: $f'(x)<0$ si $x<c$ y $f'(x)>0$ si $x>c$. Por el [Teorema 6.5](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-primera), hay un mínimo local estricto. El caso $f''(c)<0$ es el mismo con $-f$. Los ejemplos $x^4$ (mínimo), $-x^4$ (máximo) y $x^3$ (ninguno), todos con $f'(0)=f''(0)=0$, muestran que con $f''(c)=0$ cualquier cosa puede pasar.

∎

Con $v''(2)=-60<0$ se confirma que $t=2$ es un máximo de la velocidad de Sofía.

> **Laboratorio interactivo: Mueve los coeficientes de un polinomio y mira aparecer y desaparecer sus extremos y sus inflexiones**
>
> Elige un polinomio de ejemplo o mueve los coeficientes de $f(x)=ax^4+bx^3+cx^2+dx$. Los puntos naranjas son los máximos y mínimos locales (donde $f'$ cambia de signo) y los anillos morados, las inflexiones (donde $f''$ cambia de signo). Con la casilla ves $f'$ y $f''$. Empieza en $x^4-2x^2$ y baja $c$ hasta $0$: los dos mínimos y el máximo se funden en uno. Prueba también $x^3$, donde $f'$ se anula sin cambiar de signo.
>
> Mueve un coeficiente despacio y mira el momento en que dos extremos se juntan y desaparecen: en ese instante f′ toca el eje sin cruzarlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-lab-1

## Asíntotas horizontales, verticales y oblicuas

Una **asíntota** (*asymptote*) es una recta a la que la gráfica se pega cuando se va lejos: hacia arriba, hacia abajo o hacia los lados. Las de las funciones racionales se vieron sin límites en [Funciones](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html); aquí se definen con límites y sirven para cualquier función.

**Definición 6.13** (asíntotas)

- La recta $x=a$ es una **asíntota vertical** (*vertical asymptote*) de $f$ si $\lim_{x\to a^+}f(x)$ o $\lim_{x\to a^-}f(x)$ es $+\infty$ o $-\infty$.
- La recta $y=L$ es una **asíntota horizontal** (*horizontal asymptote*) hacia la derecha si $\lim_{x\to+\infty}f(x)=L$; hacia la izquierda, con $x\to-\infty$.
- La recta $y=mx+b$, con $m\ne0$, es una **asíntota oblicua** (*slant asymptote*) hacia la derecha si $\lim_{x\to+\infty}\bigl(f(x)-(mx+b)\bigr)=0$; hacia la izquierda, igual con $-\infty$.

*Diagrama: **Tres clases de asíntota.** Una vertical ($x=1$ para $1/(x-1)^2$), una horizontal ($y=2$ para $2x^2/(x^2+1)$) y dos oblicuas ($y=\pm x$ para $\sqrt{x^2+4}$), una por cada lado.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-6))

Las verticales se buscan donde el dominio tiene un hueco o un borde abierto: ceros del denominador, $\ln x$ en $x=0$. Las horizontales salen de un límite al infinito. Para las oblicuas hay una receta.

**Proposición 6.14** (cómo hallar m y b). La recta $y=mx+b$ es asíntota oblicua de $f$ hacia la derecha si y solo si

$$
m=\lim_{x\to+\infty}\frac{f(x)}{x}\qquad\text{y}\qquad b=\lim_{x\to+\infty}\bigl(f(x)-mx\bigr),\tag{6.2}
$$

con los dos límites finitos y $m\ne0$.

**Demostración · [Proposición 6.14](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-oblicua).** Si $d(x)=f(x)-mx-b\to0$, entonces $f(x)-mx=b+d(x)\to b$, y $\dfrac{f(x)}{x}=m+\dfrac{b+d(x)}{x}\to m$. Recíprocamente, si los dos límites valen $m$ y $b$, entonces $f(x)-(mx+b)=\bigl(f(x)-mx\bigr)-b\to0$.

∎

**Ejemplo 6.15** (la oblicua de (x² + 1)/(x − 1)). Con $f(x)=\dfrac{x^2+1}{x-1}$: $\dfrac{f(x)}{x}=\dfrac{x^2+1}{x^2-x}\to1$, y $f(x)-x=\dfrac{x+1}{x-1}\to1$. La asíntota es $y=x+1$, en los dos sentidos. La división da lo mismo de otro modo: $f(x)=x+1+\dfrac{2}{x-1}$, y el resto $\dfrac{2}{x-1}$ es la distancia vertical, positiva a la derecha (la curva va por encima) y negativa a la izquierda. Además $x=1$ es asíntota vertical.

Una gráfica **puede cruzar** su asíntota horizontal u oblicua, incluso infinitas veces: $x+\dfrac{\operatorname{sen}x}{x}$ cruza $y=x$ en cada múltiplo de $\pi$, y aun así la distancia tiende a $0$. Lo que no puede cruzar es una asíntota vertical en el punto donde explota. Una función no tiene más de una asíntota horizontal u oblicua por cada lado, porque el límite [(6.2)](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#eq:c06-myb) es único.

> **Laboratorio interactivo: Aléjate hacia el infinito y mira la distancia entre la curva y su asíntota oblicua y = mx + b tender a cero**
>
> Elige una función y lleva el deslizador hacia la derecha: arriba, una ventana de $6\times6$ unidades viaja sobre la asíntota (naranja) y muestra la curva (azul) cada vez más pegada; el segmento verde es la distancia $d(x)=f(x)-(mx+b)$. Abajo está $d$ contra $\log_{10}x$. La lectura calcula $f(x)/x$ y $f(x)-mx$, que se acercan a $m$ y a $b$. Con $x+\operatorname{sen}(x)/x$ la curva cruza su asíntota una y otra vez.
>
> El deslizador lleva una ventana de 6 × 6 por la asíntota hacia la derecha. Abajo, el eje horizontal va en escala logarítmica: cada marca multiplica x por 10.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-lab-4

## El trazado completo de una gráfica

Con todo lo anterior se dibuja una curva en orden, como quien arma un mueble con instrucciones. Cada paso aporta una pieza y el dibujo final no tiene sorpresas.

*Diagrama: **El trazado completo en ocho pasos.** Dominio y simetrías; cortes con los ejes; asíntotas; primera derivada (crecimiento y extremos); segunda derivada (convexidad e inflexiones); tabla de signos; valores en los puntos clave; dibujo y comprobación. Las cajas se recorren en zigzag.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-7))

**Ejemplo 6.16** (trazar x²/(x − 1)). Sea $f(x)=\dfrac{x^2}{x-1}$.

1. **Dominio**: $x\ne1$. No es par ni impar.
2. **Cortes**: $f(0)=0$ y $f(x)=0$ solo si $x=0$: corta los ejes solo en el origen.
3. **Asíntotas**: como $x^2=(x-1)(x+1)+1$, $f(x)=x+1+\dfrac1{x-1}$. Hay asíntota vertical $x=1$ ($f\to+\infty$ por la derecha, $-\infty$ por la izquierda) y oblicua $y=x+1$.
4. **Primera derivada**: $f'(x)=1-\dfrac1{(x-1)^2}=\dfrac{x(x-2)}{(x-1)^2}$. El denominador es positivo, así que el signo es el de $x(x-2)$: $f$ sube en $(-\infty,0)$, baja en $(0,1)$ y en $(1,2)$, y sube en $(2,\infty)$. Máximo local $f(0)=0$; mínimo local $f(2)=4$.
5. **Segunda derivada**: $f''(x)=\dfrac2{(x-1)^3}$: cóncava si $x<1$, convexa si $x>1$. No hay inflexión: el cambio ocurre en $x=1$, fuera del dominio.
6. y 7. La tabla resume: ↗∩ hasta $0$, ↘∩ hasta $1$, ↘∪ hasta $2$, ↗∪ después.
7. **Dibujo**: dos ramas, cada una abrazando sus asíntotas.

Una curiosidad que solo se ve con este cuidado: el máximo local ($0$) es **menor** que el mínimo local ($4$). Local quiere decir local.

*Diagrama: **$x^2/(x-1)$ trazada.** La curva azul con sus asíntotas naranjas ($x=1$ y $y=x+1$), el máximo local $(0,0)$ y el mínimo local $(2,4)$. A la derecha, lo que aportó cada paso del procedimiento.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-8))

Un graficador no reemplaza este trabajo: lo comprueba. La pantalla solo muestra una ventana, y una asíntota lejana o un mínimo muy plano pueden quedar fuera. El procedimiento dice qué buscar y dónde.

### Práctica (en el navegador): Comprueba un trazado en GeoGebra

Entra a la calculadora gráfica de GeoGebra (https://www.geogebra.org/calculator, gratuita y sin registro) y escribe `f(x) = x^2/(x-1)`. Después escribe `Asíntota(f)`, que lista las asíntotas, y `g(x) = Derivada(f)` y `h(x) = Derivada(f, 2)`. Pon el cursor sobre la curva cerca de $x=0$ y de $x=2$, y luego escribe `f(x) = x^3 - 3x`, `Extremo(f)` y `PuntoInflexión(f)`.

**Qué observar:** que GeoGebra da las mismas asíntotas $x=1$ y $y=x+1$ que el ejemplo, que $g$ cruza el eje en $0$ y en $2$ (los extremos de $f$) y que $h$ cambia de signo solo al saltar sobre $x=1$. En la cúbica, los extremos aparecen en $(-1,2)$ y $(1,-2)$ y la inflexión en el origen.

## Problemas de optimización: la lata de menor material, la ruta más rápida

**Optimizar** (*to optimize*) es encontrar el mejor valor de algo: el menor costo, el mayor volumen, el menor tiempo. El cálculo lo resuelve cuando lo que se optimiza depende de una sola variable a través de una función derivable. La mitad del trabajo está antes de derivar: traducir el enunciado a una función con su dominio.

*Diagrama: **La receta de optimización, con la lata al lado.** Dibujar y nombrar; escribir la fórmula de lo que se optimiza; usar la restricción para dejar una sola variable; fijar el dominio; derivar e igualar a cero; clasificar con los bordes o con el signo; responder con unidades; comprobar.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-9))

Cuando el dominio no es cerrado, el método del intervalo cerrado no se aplica directamente. Esta proposición lo sustituye en el caso más común.

**Proposición 6.17** (un solo punto crítico). Sea $f$ derivable en un intervalo abierto $I$ con un único punto crítico $c$. Si $c$ es un mínimo local, es el mínimo absoluto de $f$ en $I$; y lo mismo con máximo.

**Demostración · [Proposición 6.17](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-unico).** Supongamos que $c$ es un mínimo local y que hay un $d\in I$, digamos $d>c$, con $f(d)<f(c)$. En $[c,d]$, $f$ es continua y alcanza su máximo $M$ (Weierstrass), con $M\ge f(c)>f(d)$: el máximo no está en $d$. Si está en un punto interior distinto de $c$, ese punto es crítico por [Lema 5.1](https://aaramirez.github.io/mate-calculo/05-valor-medio.html#c05-fermat), y eso contradice la unicidad. Si está en $c$, cerca de $c$ y a su derecha vale a la vez $f(x)\ge f(c)$ (mínimo local) y $f(x)\le f(c)$: $f$ es constante en un tramo $[c,c+\varepsilon)$, cuyos puntos son todos críticos, otra contradicción. El caso $d<c$ es simétrico.

∎

**La lata de menor material.** Una lata cilíndrica debe contener $V=355$ cm³. ¿Qué radio $r$ y qué altura $h$ gastan menos aluminio? El material es el de dos tapas y una pared: $A=2\pi r^2+2\pi rh$. La restricción $\pi r^2h=V$ da $h=V/(\pi r^2)$, y entonces

$$
A(r)=2\pi r^2+\frac{2V}{r},\qquad r>0.\tag{6.3}
$$

Derivando, $A'(r)=4\pi r-\dfrac{2V}{r^2}=0$ da $r^3=\dfrac{V}{2\pi}$, el único punto crítico. Como $A''(r)=4\pi+\dfrac{4V}{r^3}>0$, es un mínimo local, y por la [Proposición 6.17](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-unico), el absoluto. Con $V=355$: $r\approx3{,}84$ cm, $h=V/(\pi r^2)\approx7{,}67$ cm y $A\approx277{,}5$ cm². Lo notable es que $h=\dfrac{V}{\pi r^2}=\dfrac{2\pi r^3}{\pi r^2}=2r$: **la lata óptima es tan alta como ancha**, cualquiera sea el volumen. Las tapas crecen con $r$ y la pared decrece; el óptimo es el equilibrio.

> **Laboratorio interactivo: La lata óptima: cambia el radio y mira el área de material con su mínimo marcado**
>
> Mueve el radio $r$ (o arrastra el punto naranja sobre la gráfica) y mira la lata dibujada a escala: tubo alto y fino con $r$ chico, disco plano con $r$ grande. La gráfica es $A(r)$ de [(6.3)](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#eq:c06-lata); las líneas punteadas son sus dos partes, tapas y pared. Elige otro volumen y comprueba que en el mínimo la altura sigue siendo igual al diámetro.
>
> Arrastra el punto naranja sobre la gráfica o mueve el deslizador. Busca el radio con menos material y mira la forma de la lata en ese momento.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-lab-2

*Diagrama: **Dos problemas clásicos.** A la izquierda, la lata con su radio y su altura, las fórmulas del material y el resultado $h=2r$. A la derecha, la playa vista desde arriba: el salvavidas en la arena, el bañista en el agua, el camino recto (gris) y el camino óptimo (naranja), que corre más por la arena y cumple la ley de Snell.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-diagrama-10))

**La ruta más rápida.** Un salvavidas está en la arena a $40$ m de la orilla; un bañista pide ayuda en el agua, a $30$ m de la orilla y $60$ m más a la derecha. El salvavidas corre a $6$ m/s y nada a $2$ m/s. ¿Dónde debe entrar al agua? Si entra en el punto $x$ de la orilla (medido desde el pie de su perpendicular),

$$
T(x)=\frac{\sqrt{x^2+40^2}}{6}+\frac{\sqrt{(60-x)^2+30^2}}{2},\qquad 0\le x\le60.
$$

El camino recto entra en $x\approx34{,}3$ y tarda $28{,}5$ s; correr hasta quedar frente al bañista ($x=60$) tarda $27{,}0$ s. Igualar $T'(x)=0$ da

$$
\frac{x}{6\sqrt{x^2+40^2}}=\frac{60-x}{2\sqrt{(60-x)^2+30^2}},\qquad\text{es decir}\qquad\frac{\operatorname{sen}\theta_1}{v_1}=\frac{\operatorname{sen}\theta_2}{v_2},
$$

donde $\theta_1$ y $\theta_2$ son los ángulos de cada tramo con la perpendicular a la orilla. La ecuación no se despeja a mano con comodidad; numéricamente, $x\approx51{,}8$ m y $T\approx26{,}5$ s. Es la misma ley con que la luz se dobla al pasar del aire al agua, la **ley de Snell** (*Snell's law*): la luz también «elige» el camino de menor tiempo, como lo enunció Fermat en el siglo XVII.

> **Laboratorio interactivo: La ruta más rápida: mueve el punto donde el salvavidas entra al agua y mira el tiempo total con su mínimo marcado**
>
> Arrastra el punto de entrada sobre la orilla (en el mapa) o sobre la curva $T(x)$. El camino naranja es el tuyo y el verde, el óptimo. La lectura compara tu tiempo con el mínimo y con la recta, y muestra $\operatorname{sen}\theta_1/v_1$ y $\operatorname{sen}\theta_2/v_2$, que se igualan en el mínimo. Cambia las velocidades: con las dos iguales, el mejor camino es la recta.
>
> Arrastra el punto de entrada sobre la orilla (arriba) o sobre la gráfica (abajo). Cambia las velocidades y mira cómo se mueve el mínimo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#06-lab-5

### Práctica (en la terminal): Optimizar con SymPy y comprobar con SciPy

Vas a resolver la lata con SymPy (derivar, igualar a cero, clasificar) y a verificarla con `scipy.optimize.minimize_scalar`, y a ver lo que el método numérico no dice. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno e instala lo que falta.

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

1. Guarda este programa como `optimizar.py` dentro de `calculo`.

```
"""La lata de menor material con SymPy, y la misma cuenta con SciPy.

Uso: python optimizar.py
"""
import sympy as sp
from scipy.optimize import minimize_scalar

# 1. Con SymPy: derivar, igualar a cero y clasificar
r = sp.symbols("r", positive=True)
V = 355  # cm3, una lata de refresco
A = 2 * sp.pi * r**2 + 2 * V / r  # área de material, con h = V/(pi r^2)
dA = sp.diff(A, r)
criticos = sp.solve(sp.Eq(dA, 0), r)
print("A'(r) =", sp.simplify(dA))
for c in criticos:
    segunda = sp.diff(A, r, 2).subs(r, c)
    h = V / (sp.pi * c**2)
    print(f"r = {float(c):.4f} cm   h = {float(h):.4f} cm   A = {float(A.subs(r, c)):.4f} cm^2   A'' = {float(segunda):.4f}")

# 2. Con SciPy: el mismo mínimo, por métodos numéricos
area = sp.lambdify(r, A)
res = minimize_scalar(area, bounds=(0.5, 20), method="bounded")
print(f"minimize_scalar: r = {res.x:.4f} cm   A = {res.fun:.4f} cm^2")

# 3. Lo que el método numérico no dice: f(x) = x^4 - 4x^2 + x tiene dos mínimos locales
f = lambda x: x**4 - 4 * x**2 + x
for inicio in ((-3, -2), (2, 3)):
    res = minimize_scalar(f, bracket=inicio)
    print(f"partiendo de {inicio}: x = {res.x:.4f}   f(x) = {res.fun:.4f}")
```

2. Córrelo:

```
# Windows
python optimizar.py

# macOS y Linux
python3 optimizar.py
```

En esta máquina, la salida fue:

```
A'(r) = 4*pi*r - 710/r**2
r = 3.8372 cm   h = 7.6744 cm   A = 277.5450 cm^2   A'' = 37.6991
minimize_scalar: r = 3.8372 cm   A = 277.5450 cm^2
partiendo de (-3, -2): x = -1.4730   f(x) = -5.4442
partiendo de (2, 3): x = 1.3470   f(x) = -2.6186
```

**Qué observar:** SymPy encuentra un único punto crítico, con $A''>0$, y $h$ sale exactamente el doble de $r$. `minimize_scalar` llega al mismo $r$ sin derivar nada, pero solo devuelve un número: no dice si es el mínimo absoluto. En la cuártica, según dónde empieza, se queda en el mínimo de la izquierda ($f\approx-5{,}44$, el absoluto) o en el de la derecha ($f\approx-2{,}62$, solo local), y en los dos casos informa éxito. La garantía de globalidad la da el análisis: la [Proposición 6.17](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-unico), la convexidad o el método del intervalo cerrado.

## Aplicaciones en biología, física, química y economía

La misma receta aparece con otros nombres en todas las ciencias. Cuatro ejemplos cortos, cada uno con su lectura de la derivada.

**Biología: la curva logística.** Una población que crece con alimento limitado sigue a menudo la **curva logística** (*logistic curve*) $P(t)=\dfrac{K}{1+Ae^{-kt}}$, con capacidad máxima $K$. Es creciente y tiene forma de S, como la posición de Sofía. Su inflexión está donde $P=K/2$: ahí la población crece más rápido, y desde ese momento cada nuevo individuo encuentra menos recursos. Saber dónde está la inflexión es saber cuándo una epidemia o una plaga deja de acelerar.

**Física: el principio de Fermat.** El salvavidas reproduce la refracción de la luz. En mecánica, la altura de un proyectil $y(t)=v_0t-\tfrac12gt^2$ es máxima donde $y'(t)=v_0-gt=0$, en $t=v_0/g$, y en circuitos, la potencia que entrega una batería de resistencia interna $r$ a una carga $R$ es máxima cuando $R=r$, el **teorema de máxima transferencia de potencia** (*maximum power transfer theorem*), que sale de derivar $P(R)=\dfrac{\varepsilon^2R}{(R+r)^2}$.

**Química: el intermedio de una reacción.** En dos reacciones en cadena $A\to B\to C$, con constantes $k_1\ne k_2$, la cantidad del intermedio es $B(t)=\dfrac{A_0k_1}{k_2-k_1}\bigl(e^{-k_1t}-e^{-k_2t}\bigr)$. Sube, llega a un máximo y decae. Igualar $B'(t)=0$ da $k_1e^{-k_1t}=k_2e^{-k_2t}$, o sea $t^*=\dfrac{\ln(k_1/k_2)}{k_1-k_2}$: el momento de detener la reacción si lo que se quiere es $B$.

**Economía: el margen.** Si $I(q)$ es el ingreso y $C(q)$ el costo de producir $q$ unidades, la ganancia $G=I-C$ es máxima donde $G'(q)=0$, es decir, donde el **ingreso marginal** (*marginal revenue*) $I'(q)$ iguala al **costo marginal** (*marginal cost*) $C'(q)$. Y el **costo medio** $C(q)/q$ es mínimo donde iguala al costo marginal: derivar $C(q)/q$ da $\dfrac{qC'(q)-C(q)}{q^2}=0$.

**Ejemplo 6.18** (la producción que da más ganancia). Una fábrica vende a $40$ por unidad y su costo es $C(q)=100+4q+0{,}05q^2$. La ganancia es $G(q)=40q-C(q)=36q-0{,}05q^2-100$, con $G'(q)=36-0{,}1q=0$ en $q=360$ y $G''=-0{,}1<0$: máximo. La ganancia es $G(360)=6380$. Allí el costo marginal $C'(360)=4+36=40$ es justo el precio.

> **En la práctica.** **Optimizar es el oficio de las computadoras.** Entrenar un modelo de aprendizaje automático es minimizar una función de error con millones de variables. Las bibliotecas como PyTorch o JAX calculan la derivada sola, con **diferenciación automática** (*automatic differentiation*), y el **descenso por gradiente** (*gradient descent*) da pasos en el sentido en que la función baja: el criterio de la primera derivada convertido en algoritmo. La convexidad es la propiedad más buscada, porque en una función convexa todo mínimo local es global; cuando no la hay, como en la cuártica de la práctica, el algoritmo puede quedarse en un valle que no es el más hondo. Los mismos métodos viven en `scipy.optimize`, en el Solver de las hojas de cálculo y en los programas que calculan rutas de reparto. Las versiones con varias variables, con el gradiente y la matriz hessiana, están en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

## Ejercicios

**Ejercicio 6.1** ★☆☆. Halla los intervalos de crecimiento y los extremos locales de $f(x)=2x^3-3x^2-12x+1$.

**Pista.** Factoriza $f'(x)=6x^2-6x-12$ y haz la tabla de signos.

**Solución.** $f'(x)=6(x-2)(x+1)$. Crece en $(-\infty,-1]$ y en $[2,\infty)$ y decrece en $[-1,2]$. Máximo local $f(-1)=8$ y mínimo local $f(2)=-19$.

**Ejercicio 6.2** ★☆☆. Estudia la convexidad de $f(x)=x^4-6x^2$ y halla sus puntos de inflexión.

**Pista.** $f''(x)=12x^2-12$.

**Solución.** $f''(x)=12(x-1)(x+1)$: convexa en $(-\infty,-1]$ y en $[1,\infty)$, cóncava en $[-1,1]$. Inflexiones en $(-1,-5)$ y $(1,-5)$.

**Ejercicio 6.3** ★☆☆. Halla las asíntotas de $f(x)=\dfrac{3x^2-1}{x^2-4}$.

**Pista.** Mira dónde se anula el denominador y el límite al infinito.

**Solución.** Verticales $x=2$ y $x=-2$ (el numerador no se anula allí), y horizontal $y=3$ en los dos sentidos. No hay oblicuas.

**Ejercicio 6.4** ★★☆. Halla las asíntotas oblicuas de $f(x)=\dfrac{x^3}{x^2+1}$ y de $g(x)=\sqrt{x^2+2x}$ hacia los dos lados.

**Pista.** Para $f$, divide. Para $g$ hacia $-\infty$, recuerda que $\sqrt{x^2}=|x|=-x$ si $x<0$.

**Solución.** $f(x)=x-\dfrac{x}{x^2+1}$, así que $y=x$ en los dos sentidos. Para $g$: $g(x)/x\to1$ y $g(x)-x=\dfrac{2x}{\sqrt{x^2+2x}+x}\to1$ hacia $+\infty$: $y=x+1$. Hacia $-\infty$, $g(x)/x\to-1$ y $g(x)+x\to-1$: $y=-x-1$.

**Ejercicio 6.5** ★★☆. De una lámina cuadrada de $30$ cm de lado se cortan cuatro cuadrados iguales en las esquinas y se doblan los bordes para hacer una caja sin tapa. ¿Qué lado deben tener los cuadrados para que el volumen sea máximo?

**Pista.** Con lado $x$, $V(x)=x(30-2x)^2$ en $[0,15]$.

**Solución.** $V'(x)=(30-2x)(30-6x)$ se anula en $x=5$ y $x=15$. En el intervalo cerrado $[0,15]$, $V(0)=V(15)=0$ y $V(5)=5\cdot400=2000$ cm³: el máximo está en $x=5$ cm.

**Ejercicio 6.6** ★★☆. Halla los puntos de la parábola $y=x^2$ más cercanos al punto $(0,2)$.

**Pista.** Minimiza el cuadrado de la distancia, $D(x)=x^2+(x^2-2)^2$: tiene los mismos mínimos y es más fácil de derivar.

**Solución.** $D(x)=x^4-3x^2+4$ y $D'(x)=2x(2x^2-3)$, con ceros en $0$ y $\pm\sqrt{3/2}$. $D(0)=4$ y $D(\pm\sqrt{3/2})=7/4$. Los puntos más cercanos son $(\pm\sqrt{3/2},\,3/2)$, a distancia $\sqrt7/2\approx1{,}32$. El origen es un máximo local de $D$.

**Ejercicio 6.7** ★★☆. En el viaje de Sofía, ¿en qué instante de $[0,4]$ frena con más fuerza? ¿Y en qué instante la velocidad es exactamente la mitad de la máxima?

**Pista.** La aceleración $a(t)=120-60t$ no tiene puntos críticos: mira los bordes. Para lo segundo, resuelve $120t-30t^2=60$.

**Solución.** $a$ es decreciente, así que su mínimo está en $t=4$: $a(4)=-120$ km/h², justo al llegar. La velocidad vale $60$ km/h cuando $t^2-4t+2=0$, en $t=2\pm\sqrt2$, es decir, $t\approx0{,}59$ h y $t\approx3{,}41$ h.

**Ejercicio 6.8** ★★★. Demuestra que $e^x\ge1+x$ para todo $x$ y que $\ln x\le x-1$ para todo $x>0$, con igualdad solo en un punto.

**Pista.** Ambas son la tangente de una función convexa o cóncava, en $x=0$ y en $x=1$.

**Solución.** $(e^x)''=e^x>0$, así que $e^x$ es convexa y por el [Teorema 6.9](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-convexa-derivada) queda sobre su tangente en $0$, que es $y=1+x$. Del mismo modo, $(\ln x)''=-1/x^2<0$: $\ln x$ es cóncava y queda bajo su tangente en $1$, $y=x-1$. La igualdad: si $e^x=1+x$ con $x\ne0$, por el valor medio habría un $\xi$ entre $0$ y $x$ con $e^\xi=1$, o sea $\xi=0$, imposible. Igual con el logaritmo.

**Ejercicio 6.9** ★★★. Sea $f$ dos veces derivable en un intervalo abierto $I$ con $f''>0$. Demuestra que $f$ tiene a lo sumo un punto crítico en $I$ y que, si lo tiene, es su mínimo absoluto.

**Pista.** $f'$ es estrictamente creciente.

**Solución.** Por la [Proposición 6.1](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html#c06-signo) aplicada a $f'$, $f'$ es estrictamente creciente, así que se anula a lo sumo una vez. Si $f'(c)=0$, entonces $f'<0$ a la izquierda de $c$ y $f'>0$ a la derecha: $f$ decrece hasta $c$ y crece después, de modo que $f(x)\ge f(c)$ en todo $I$.

## Con la IA

### Prompt para la IA: Revisa mi trazado

```
Voy a trazar la gráfica de una función siguiendo ocho pasos: dominio, cortes, asíntotas, signo de f′, signo de f″, tabla, puntos clave y dibujo. Dame una función racional o con exponenciales, espera mis resultados de cada paso y dime en cuál me equivoqué, sin darme la respuesta completa hasta que la corrija.
```

### Prompt para la IA: Plantea conmigo un problema de optimización

```
Propónme un problema de optimización de la vida diaria (envases, rutas, cercas, precios). No lo resuelvas: pregúntame primero qué variable elijo, cuál es la restricción y cuál es el dominio. Corrige mi planteamiento antes de que derive, y al final pídeme que justifique por qué mi respuesta es el óptimo absoluto.
```

## La idea clave

Los extremos de una función derivable están donde la derivada se anula o en el borde del dominio. El signo de $f'$ dice dónde la curva sube y dónde baja, y su cambio de signo decide si un punto crítico es máximo, mínimo o ninguno; el signo de $f''$ dice hacia dónde se dobla, y su cambio marca una inflexión. Con las asíntotas para lo lejano, esas dos lecturas dibujan cualquier gráfica. Optimizar es lo mismo con un modelo delante: una función de una variable, su dominio, sus puntos críticos y sus bordes.

## Pruébate

### Pruébate

- **¿Qué garantiza $f'>0$ en un intervalo?**
  Respuesta: Que $f$ es estrictamente creciente en él, por el teorema del valor medio.
- **¿Todo punto crítico es un extremo?**
  Respuesta: No: $x^3$ tiene $f'(0)=0$ y no tiene extremo en $0$.
- **¿Qué dice el criterio de la segunda derivada si $f'(c)=0$ y $f''(c)<0$?**
  Respuesta: Que $c$ es un máximo local estricto.
- **¿Por qué $x^4$ no tiene inflexión en $0$ aunque $f''(0)=0$?**
  Respuesta: Porque $f''=12x^2$ no cambia de signo: es convexa a los dos lados.
- **¿Puede una gráfica cruzar su asíntota oblicua?**
  Respuesta: Sí, incluso infinitas veces, como $x+\operatorname{sen}(x)/x$ con $y=x$.
- **¿Qué forma tiene la lata cilíndrica de menor material?**
  Respuesta: Su altura es igual a su diámetro, $h=2r$.
- **¿Dónde tiene Sofía su velocidad máxima?**
  Respuesta: En $t=2$ h, con $120$ km/h, que es la inflexión de su posición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué las latas de refresco reales son más altas que la lata óptima de este capítulo?
   Pista: busca «soda can optimal dimensions lid thickness».
2. ¿Qué es el método de Brent, el que usa `minimize_scalar` por omisión, y cómo combina la sección áurea con parábolas?
   Pista: busca «Brent's method minimization golden section».
3. ¿Qué es la programación lineal y por qué su óptimo está siempre en un vértice de la región?
   Pista: busca «linear programming simplex vertex optimum».
4. ¿Cómo se clasifica un punto crítico de una función de dos variables con la matriz hessiana?
   Pista: busca «second derivative test two variables Hessian».
5. ¿Qué es una función log-cóncava y por qué importa en estadística?
   Pista: busca «log-concave function maximum likelihood».

## Para saber más

### Para saber más

- [The shape of a graph, part I](https://tutorial.math.lamar.edu/Classes/CalcI/ShapeofGraphPtI.aspx) · crecimiento y criterio de la primera derivada, con ejemplos, en inglés
- [The shape of a graph, part II](https://tutorial.math.lamar.edu/Classes/CalcI/ShapeofGraphPtII.aspx) · convexidad, inflexiones y segunda derivada, en inglés
- [Optimization](https://tutorial.math.lamar.edu/Classes/CalcI/Optimization.aspx) · problemas de optimización resueltos paso a paso, en inglés
- [scipy.optimize.minimize_scalar](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize_scalar.html) · la función de la práctica y sus métodos, en inglés
- [Snell's law](https://en.wikipedia.org/wiki/Snell%27s_law) · la refracción y su deducción con el principio de Fermat, en inglés
- [GeoGebra, calculadora gráfica](https://www.geogebra.org/calculator) · para comprobar trazados, gratuita
