---
titulo: "Técnicas de integración"
curso: "Cálculo en una variable"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Técnicas de integración

*Derivar es mecánico: con las reglas del capítulo 4, cualquier fórmula se deriva sin pensar. Integrar no. La regla de Barrow convierte cada integral en una búsqueda de primitiva, y esa búsqueda no tiene receta única: hay que reconocer qué forma tiene el integrando y transformarlo en uno que ya se sabe hacer. Este capítulo reúne las transformaciones clásicas (sustitución, partes, identidades trigonométricas, fracciones simples y la sustitución universal), muestra cómo elegir entre ellas y termina con una sorpresa: hay funciones muy sencillas cuya primitiva existe, pero no se puede escribir con ninguna fórmula elemental.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) cambió el problema de calcular un área por el de encontrar una primitiva. Para $x^2$, $\cos x$ o $1/x$ basta leer al revés la tabla de derivadas. Pero $\int x\cos x\,dx$, $\int\frac{dx}{x^2-1}$ o $\int\sqrt{1-x^2}\,dx$ no están en ninguna tabla. Cada técnica de este capítulo es una manera de transformar una integral difícil en una de la tabla.

> **Imagínalo así.** Derivar es como mezclar pinturas: con la receta en la mano, cualquiera obtiene el color. Integrar es lo contrario: te dan el color y preguntan qué pinturas se mezclaron. No hay un procedimiento que funcione siempre; hay que reconocer los tonos. Un pintor con experiencia mira un verde y sospecha «azul y amarillo». Quien integra con experiencia mira $x\,e^x$ y sospecha «partes», y mira $2x\cos(x^2)$ y sospecha «sustitución».

*Diagrama: **Un árbol para elegir la técnica.** Se empieza preguntando si la integral está en la tabla. Si no: ¿aparece una función compuesta junto a la derivada de lo de adentro? Sustitución. ¿Un producto de dos tipos distintos, como polinomio por exponencial? Partes. ¿Potencias de seno y coseno? Identidades. ¿Una raíz de $a^2\pm x^2$? Sustitución trigonométrica. ¿Un cociente de polinomios? Fracciones simples. ¿Un cociente de senos y cosenos? $z=\tan(x/2)$. Si nada funciona, puede que la primitiva no sea elemental.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-1))

> **Laboratorio interactivo: Árbol de decisión: elige una técnica para cada integral y mira el paso siguiente o el callejón sin salida**
>
> Elige una de las doce integrales de la lista y prueba una técnica con los botones. Si la técnica sirve, el árbol de la gráfica enciende la rama que tomaste y la lectura muestra el primer paso, la integral transformada y el resultado. Si no sirve, la rama se marca en rosa y la lectura dice por qué esa técnica lleva a un callejón sin salida. El marcador cuenta cuántas integrales resolviste al primer intento.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-lab-1

## Sustitución o cambio de variable

La regla de la cadena dice que $\frac{d}{dx}F(g(x))=F'(g(x))\,g'(x)$. Leída al revés, dice que una integral con la forma «función compuesta por la derivada de lo de adentro» tiene primitiva inmediata. Es la técnica más usada, y la primera que se prueba.

**Teorema 10.1** (sustitución). Sea $g$ derivable en un intervalo $I$ y sea $F$ una primitiva de $f$ en un intervalo que contiene a $g(I)$. Entonces

$$
\int f\bigl(g(x)\bigr)\,g'(x)\,dx=F\bigl(g(x)\bigr)+C.\tag{10.1}
$$

**Demostración · [Teorema 10.1](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#c10-sustitucion).** Por la regla de la cadena del [capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html), $\frac{d}{dx}F(g(x))=f(g(x))\,g'(x)$: $F\circ g$ es una primitiva del integrando, y las demás difieren de ella en una constante.

∎

En la práctica se usa la notación de Leibniz: se nombra $u=g(x)$, se escribe $du=g'(x)\,dx$, se reemplaza todo y, si queda una integral solo en $u$, la sustitución funcionó. Al final se vuelve a $x$.

**Ejemplo 10.2** (cuatro sustituciones). **(a)** $\int2x\cos(x^2)\,dx$: con $u=x^2$, $du=2x\,dx$, queda $\int\cos u\,du=\operatorname{sen}(x^2)+C$. **(b)** $\int\frac{x}{1+x^2}\,dx$: con $u=1+x^2$, $du=2x\,dx$, queda $\frac12\int\frac{du}{u}=\frac12\ln(1+x^2)+C$. **(c)** $\int\tan x\,dx=\int\frac{\operatorname{sen}x}{\cos x}\,dx$: con $u=\cos x$, $du=-\operatorname{sen}x\,dx$, queda $-\int\frac{du}u=-\ln|\cos x|+C$. **(d)** $\int e^{3x-1}\,dx$: con $u=3x-1$, $du=3\,dx$, queda $\frac13e^{3x-1}+C$.

El caso (d) es una regla que conviene recordar: si $F$ es primitiva de $f$, entonces $\int f(ax+b)\,dx=\frac1aF(ax+b)+C$ para $a\ne0$. Un cambio lineal dentro solo agrega el factor $1/a$ afuera.

La sustitución falla cuando el factor $g'(x)$ no está y no se puede fabricar con una constante. En $\int x\,e^{x^2}\,dx$ el factor $x$ está (salvo un 2) y sale $\frac12e^{x^2}+C$. En $\int e^{x^2}\,dx$ no está, y ninguna sustitución lo arregla: es una de las integrales de la última sección.

*Diagrama: **La regla de la cadena, de ida y de vuelta.** Arriba, derivar: $\operatorname{sen}(x^2)$ pasa a $\cos(x^2)\cdot2x$, la derivada de afuera evaluada en lo de adentro, por la derivada de lo de adentro. Abajo, integrar por sustitución: en $\int\cos(x^2)\cdot2x\,dx$ se reconoce lo de adentro, $u=x^2$, y su derivada, $du=2x\,dx$, y la integral se vuelve $\int\cos u\,du$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-2))

## Integración por partes y fórmulas de reducción para senⁿ x y cosⁿ x

La regla del producto, $(uv)'=u'v+uv'$, leída al revés, da la segunda técnica. Sirve para productos de funciones de **tipos distintos**: un polinomio por una exponencial, un logaritmo por una potencia.

**Teorema 10.3** (integración por partes). Si $u$ y $v$ son derivables en un intervalo y $u'v$ tiene primitiva, entonces

$$
\int u\,v'\,dx=u\,v-\int u'\,v\,dx,\tag{10.2}
$$

que con $du=u'\,dx$ y $dv=v'\,dx$ se escribe $\int u\,dv=uv-\int v\,du$.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#c10-partes).** Sea $H$ una primitiva de $u'v$. Entonces $(uv-H)'=u'v+uv'-u'v=uv'$, así que $uv-H$ es primitiva de $uv'$.

∎

La fórmula cambia una integral por otra. Funciona cuando la nueva, $\int v\,du$, es más fácil: hay que elegir como $u$ el factor que se simplifica al derivar, y como $dv$ el que se sabe integrar. Una regla práctica es **LIATE** (Logarítmicas, Inversas trigonométricas, Algebraicas, Trigonométricas, Exponenciales), propuesta por Herbert Kasube en 1983: se elige como $u$ la función que aparece primero en esa lista.

*Diagrama: **De la regla del producto a la integración por partes.** A la izquierda, $(uv)'=u'v+uv'$; al integrar los dos lados queda $uv=\int u'v+\int uv'$, y al despejar, la fórmula de partes. A la derecha, la lista LIATE como una escalera: arriba los logaritmos, que conviene derivar; abajo las exponenciales, que se integran sin esfuerzo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-3))

**Ejemplo 10.4** (cuatro integrales por partes). **(a)** $\int x\,e^x\,dx$: $u=x$, $dv=e^x\,dx$, así que $du=dx$, $v=e^x$, y queda $x\,e^x-\int e^x\,dx=(x-1)e^x+C$. **(b)** $\int\ln x\,dx$: $u=\ln x$, $dv=dx$, $v=x$, y queda $x\ln x-\int x\cdot\frac1x\,dx=x\ln x-x+C$. **(c)** $\int x^2\ln x\,dx$: $u=\ln x$, $dv=x^2\,dx$, $v=x^3/3$, y queda $\frac{x^3}3\ln x-\int\frac{x^2}{3}\,dx=\frac{x^3}{3}\ln x-\frac{x^3}9+C$. **(d)** $I=\int e^x\operatorname{sen}x\,dx$. Dos veces por partes, con $u$ trigonométrica: $I=e^x\operatorname{sen}x-\int e^x\cos x\,dx=e^x\operatorname{sen}x-e^x\cos x-I$. La integral reaparece y se despeja: $I=\tfrac12e^x(\operatorname{sen}x-\cos x)+C$.

> **Laboratorio interactivo: Integración por partes como área: deforma la curva (u, v) y mira el rectángulo u·v repartirse entre ∫u dv y ∫v du**
>
> La curva va del punto $(u(a),v(a))$ al punto $(u(b),v(b))$ en el plano $(u,v)$. Mueve los dos controles de forma para deformarla y los extremos para estirarla. El área bajo la curva, hasta el eje $u$ (en azul), es $\int v\,du$, y el área a su izquierda, hasta el eje $v$ (en verde), es $\int u\,dv$; juntas llenan la diferencia de rectángulos $u(b)v(b)-u(a)v(a)$. La lectura suma las dos áreas, calculadas numéricamente, y las compara con $\bigl[uv\bigr]_a^b$.
>
> Deforma la curva con «Forma 1» y «Forma 2»: las dos áreas cambian, pero su suma no.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-lab-3

Las potencias de seno y coseno se integran rebajando el exponente: una integración por partes convierte $\int\operatorname{sen}^nx\,dx$ en una con exponente $n-2$. Repetida, la cadena baja hasta $\int dx$ o $\int\operatorname{sen}x\,dx$.

**Proposición 10.5** (fórmulas de reducción). Para $n\ge2$, con $I_n=\int\operatorname{sen}^nx\,dx$ y $J_n=\int\cos^nx\,dx$:

$$
I_n=-\frac1n\operatorname{sen}^{n-1}x\cos x+\frac{n-1}{n}I_{n-2},\qquad J_n=\frac1n\cos^{n-1}x\operatorname{sen}x+\frac{n-1}{n}J_{n-2}.\tag{10.3}
$$

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#c10-reduccion).** Se escribe $\operatorname{sen}^nx=\operatorname{sen}^{n-1}x\cdot\operatorname{sen}x$ y se integra por partes con $u=\operatorname{sen}^{n-1}x$, $dv=\operatorname{sen}x\,dx$, de modo que $du=(n-1)\operatorname{sen}^{n-2}x\cos x\,dx$ y $v=-\cos x$:

$$
I_n=-\operatorname{sen}^{n-1}x\cos x+(n-1)\int\operatorname{sen}^{n-2}x\cos^2x\,dx.
$$

Con $\cos^2x=1-\operatorname{sen}^2x$, la última integral es $I_{n-2}-I_n$. Queda $I_n=-\operatorname{sen}^{n-1}x\cos x+(n-1)I_{n-2}-(n-1)I_n$, y pasando $(n-1)I_n$ al lado izquierdo, $n\,I_n=-\operatorname{sen}^{n-1}x\cos x+(n-1)I_{n-2}$. La de $J_n$ es igual, con $u=\cos^{n-1}x$ y $dv=\cos x\,dx$.

∎

**Ejemplo 10.6** (la cuarta potencia del seno). $I_4=-\frac14\operatorname{sen}^3x\cos x+\frac34I_2$ e $I_2=-\frac12\operatorname{sen}x\cos x+\frac12x$, así que

$$
\int\operatorname{sen}^4x\,dx=\frac{3x}8-\frac14\operatorname{sen}^3x\cos x-\frac38\operatorname{sen}x\cos x+C.
$$

En el intervalo $[0,\pi/2]$ el término de borde se anula ($\operatorname{sen}0=\cos\frac\pi2=0$) y la fórmula queda $W_n=\frac{n-1}{n}W_{n-2}$ para $W_n=\int_0^{\pi/2}\operatorname{sen}^nx\,dx$. Con $W_0=\frac\pi2$: $W_4=\frac34\cdot\frac12\cdot\frac\pi2=\frac{3\pi}{16}$. Son las **integrales de Wallis** (*Wallis integrals*).

*Diagrama: **La escalera de la reducción.** Dos cadenas: $I_5\to I_3\to I_1$, que termina en $\int\operatorname{sen}x\,dx=-\cos x$, e $I_4\to I_2\to I_0$, que termina en $\int dx=x$. Cada flecha multiplica por $\frac{n-1}{n}$ y deja un término de borde. En $[0,\pi/2]$ los bordes se anulan y solo quedan los factores: $W_4=\frac34\cdot\frac12\cdot\frac\pi2$ y $W_5=\frac45\cdot\frac23\cdot1$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-4))

> **Laboratorio interactivo: Fórmula de reducción paso a paso: baja el exponente de ∫ senⁿ x dx con cada clic y mira la cadena de integrales hasta una conocida**
>
> Elige el exponente $n$ entre 1 y 10 y si quieres la integral indefinida o la de Wallis entre $0$ y $\pi/2$. Cada clic en «Bajar el exponente» aplica la fórmula una vez: la escalera de la gráfica muestra el área de $\operatorname{sen}^kx$ en $[0,\pi/2]$ para cada $k$ visitado, y la lectura escribe la cadena con sus coeficientes. Al llegar a $I_0$ o $I_1$, la lectura arma la primitiva completa y su valor en $[0,\pi/2]$.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-lab-4

## Integrales trigonométricas y sustituciones trigonométricas

Un producto $\int\operatorname{sen}^mx\cos^nx\,dx$ se resuelve con la identidad $\operatorname{sen}^2x+\cos^2x=1$ y una sustitución, según la paridad de los exponentes.

- **Un exponente impar.** Se aparta un factor del impar y el resto se pasa a la otra función. En $\int\operatorname{sen}^3x\cos^2x\,dx=\int(1-\cos^2x)\cos^2x\operatorname{sen}x\,dx$, con $u=\cos x$ y $du=-\operatorname{sen}x\,dx$, queda $-\int(u^2-u^4)\,du=-\frac{\cos^3x}3+\frac{\cos^5x}5+C$.
- **Los dos pares.** Se bajan los exponentes con las fórmulas del ángulo doble, $\cos^2x=\frac{1+\cos2x}2$ y $\operatorname{sen}^2x=\frac{1-\cos2x}2$. Así, $\int\cos^2x\,dx=\frac x2+\frac{\operatorname{sen}2x}4+C$.

Con $\tan x$ y $\sec x=1/\cos x$ las ideas son parecidas, porque $(\tan x)'=\sec^2x$ y $1+\tan^2x=\sec^2x$. Una que conviene conocer es $\int\sec x\,dx=\ln|\sec x+\tan x|+C$, que se comprueba derivando.

La **sustitución trigonométrica** (*trigonometric substitution*) va en la dirección contraria: en lugar de quitar las funciones trigonométricas, las introduce. Una raíz $\sqrt{a^2-x^2}$ recuerda al teorema de Pitágoras: si $x$ es un cateto y $a$ la hipotenusa, la raíz es el otro cateto. Con $x=a\operatorname{sen}\theta$, la raíz se vuelve $a\cos\theta$ y desaparece.

| Raíz | Sustitución | Identidad que la quita |
|---|---|---|
| $\sqrt{a^2-x^2}$ | $x=a\operatorname{sen}\theta$, $\theta\in[-\frac\pi2,\frac\pi2]$ | $1-\operatorname{sen}^2\theta=\cos^2\theta$ |
| $\sqrt{a^2+x^2}$ | $x=a\tan\theta$, $\theta\in(-\frac\pi2,\frac\pi2)$ | $1+\tan^2\theta=\sec^2\theta$ |
| $\sqrt{x^2-a^2}$ | $x=a\sec\theta$, $\theta\in[0,\frac\pi2)$ si $x\ge a$ | $\sec^2\theta-1=\tan^2\theta$ |

El rango de $\theta$ se elige para que la sustitución sea invertible y la raíz quede con el signo correcto: en $[-\pi/2,\pi/2]$, $\cos\theta\ge0$, así que $\sqrt{\cos^2\theta}=\cos\theta$.

*Diagrama: **Tres triángulos, tres sustituciones.** En el primero, la hipotenusa es $a$, el cateto opuesto a $\theta$ es $x$ y el adyacente, $\sqrt{a^2-x^2}$: $x=a\operatorname{sen}\theta$. En el segundo, los catetos son $a$ y $x$ y la hipotenusa $\sqrt{a^2+x^2}$: $x=a\tan\theta$. En el tercero, la hipotenusa es $x$ y un cateto $a$: $x=a\sec\theta$. Al final, el triángulo sirve para volver de $\theta$ a $x$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-5))

**Ejemplo 10.7** (el área del círculo). $\int\sqrt{1-x^2}\,dx$ con $x=\operatorname{sen}\theta$, $dx=\cos\theta\,d\theta$, $\theta\in[-\pi/2,\pi/2]$:

$$
\int\cos^2\theta\,d\theta=\frac\theta2+\frac{\operatorname{sen}\theta\cos\theta}{2}+C=\frac{\operatorname{arcsen}x+x\sqrt{1-x^2}}{2}+C.
$$

Con Barrow, $\int_0^1\sqrt{1-x^2}\,dx=\frac{\pi/2}{2}=\frac\pi4$: un cuarto del área del círculo de radio 1, como debía ser.

**Ejemplo 10.8** (una sustitución con tangente). $\int\frac{dx}{(1+x^2)^{3/2}}$ con $x=\tan\theta$, $dx=\sec^2\theta\,d\theta$: como $(1+\tan^2\theta)^{3/2}=\sec^3\theta$, queda $\int\cos\theta\,d\theta=\operatorname{sen}\theta+C$. En el triángulo de catetos $1$ y $x$, $\operatorname{sen}\theta=\frac{x}{\sqrt{1+x^2}}$, y esa es la primitiva.

> **Laboratorio interactivo: Arrastra el ángulo θ en el triángulo rectángulo y mira cómo la sustitución x = sen θ convierte √(1 − x²) en cos θ**
>
> A la izquierda, un triángulo de hipotenusa 1 dentro del círculo unitario: arrastra el vértice o mueve $\theta$ entre $-\pi/2$ y $\pi/2$. El cateto opuesto mide $x=\operatorname{sen}\theta$ y el adyacente, $\sqrt{1-x^2}=\cos\theta$. A la derecha, la curva $\sqrt{1-x^2}$ con el área de $0$ a $x$ sombreada y su valor según la fórmula del ejemplo; las casillas muestran el sector circular y el triángulo que forman esa área. La lectura escribe la sustitución con los números del momento.
>
> Arrastra el vértice del triángulo sobre el círculo de la izquierda, o usa el deslizador. Con θ negativo, x es negativo y el área cambia de signo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-lab-5

## Funciones racionales: descomposición en fracciones simples

Toda **función racional** (*rational function*), un cociente $P(x)/Q(x)$ de polinomios, tiene primitiva elemental, y hay un algoritmo para encontrarla. Es la única familia grande de la que se puede decir eso sin reservas. La idea: partir el cociente en sumas de **fracciones simples** (*partial fractions*), cada una con primitiva conocida.

**Paso 1: dividir.** Si $\operatorname{gr}P\ge\operatorname{gr}Q$, la división de polinomios da $P/Q=S+R/Q$ con $\operatorname{gr}R<\operatorname{gr}Q$. El polinomio $S$ se integra término a término. La división y la factorización están en los capítulos de [polinomios](https://aaramirez.github.io/mate-funciones/06-polinomios.html) y de [funciones racionales](https://aaramirez.github.io/mate-funciones/07-funciones-racionales.html) de Funciones.

**Paso 2: factorizar $Q$.** Todo polinomio real se escribe como producto de factores lineales $(x-r)$ y cuadráticos irreducibles $(x^2+px+q)$, con $p^2-4q<0$, posiblemente repetidos. Es una consecuencia del teorema fundamental del álgebra.

**Paso 3: descomponer.** Este teorema de álgebra se enuncia aquí sin demostración; la prueba usa la división de polinomios y la identidad de Bézout.

**Teorema 10.9** (descomposición en fracciones simples). Si $\operatorname{gr}R<\operatorname{gr}Q$, la fracción $R/Q$ es una suma de términos, uno por cada potencia de cada factor de $Q$: el factor $(x-r)^k$ aporta $\dfrac{A_1}{x-r}+\dfrac{A_2}{(x-r)^2}+\dots+\dfrac{A_k}{(x-r)^k}$, y el factor $(x^2+px+q)^k$ aporta $\dfrac{B_1x+C_1}{x^2+px+q}+\dots+\dfrac{B_kx+C_k}{(x^2+px+q)^k}$, con constantes reales únicas.

*Diagrama: **Qué aporta cada factor del denominador.** Cuatro filas: un factor lineal simple $(x-r)$ aporta $\frac{A}{x-r}$, cuya primitiva es $A\ln|x-r|$; uno repetido $(x-r)^k$ aporta términos hasta $\frac{A_k}{(x-r)^k}$, que dan potencias negativas; uno cuadrático irreducible aporta $\frac{Bx+C}{x^2+px+q}$, que da un logaritmo más un arcotangente; y uno cuadrático repetido, términos que se rebajan con una fórmula de reducción.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-6))

**Paso 4: integrar cada término.** Los dos primeros tipos son inmediatos. Para el cuadrático se completa el cuadrado, $x^2+px+q=(x+\frac p2)^2+\beta^2$, y se separa el numerador en un múltiplo de la derivada del denominador más una constante: lo primero da un logaritmo y lo segundo, un arcotangente.

Las constantes se hallan igualando numeradores. Con factores lineales distintos hay un atajo: el **método de cubrir** (*cover-up method*), que se atribuye a Oliver Heaviside. Para hallar el coeficiente de $\frac{A}{x-r}$, se tapa el factor $(x-r)$ en la fracción original y se evalúa lo que queda en $x=r$.

*Diagrama: **El método de cubrir, paso a paso.** Para $\frac{1}{(x-1)(x+1)}$: se tapa $(x-1)$ con el dedo y se evalúa lo que queda en $x=1$, $\frac{1}{1+1}=\frac12$; se tapa $(x+1)$ y se evalúa en $x=-1$, $\frac{1}{-1-1}=-\frac12$. Resultado: $\frac{1/2}{x-1}-\frac{1/2}{x+1}$. El método vale para factores lineales no repetidos; para los demás se igualan coeficientes.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-7))

**Ejemplo 10.10** (tres descomposiciones). **(a) Lineales distintos.** Por el método de cubrir, $\frac{1}{x^2-1}=\frac{1/2}{x-1}-\frac{1/2}{x+1}$, y $\int\frac{dx}{x^2-1}=\frac12\ln\left|\frac{x-1}{x+1}\right|+C$. **(b) Un factor repetido.** $\frac{1}{x^2(x-1)}=\frac{A}{x}+\frac{B}{x^2}+\frac{C}{x-1}$ da $1=Ax(x-1)+B(x-1)+Cx^2$. Con $x=0$, $B=-1$; con $x=1$, $C=1$; el coeficiente de $x^2$ da $A+C=0$, así que $A=-1$. Entonces $\int\frac{dx}{x^2(x-1)}=-\ln|x|+\frac1x+\ln|x-1|+C$. **(c) Un cuadrático.** $x^2+2x+5=(x+1)^2+4$ no tiene raíces reales. Como $2x+3=(2x+2)+1$,

$$
\int\frac{2x+3}{x^2+2x+5}\,dx=\ln(x^2+2x+5)+\frac12\arctan\frac{x+1}{2}+C.
$$

> **Laboratorio interactivo: Descompón una fracción racional moviendo sus raíces y mira aparecer las fracciones simples**
>
> La función es $\frac{x+c}{(x-r_1)(x-r_2)(x-r_3)}$. Mueve las tres raíces del denominador y el número $c$ del numerador. La curva gruesa es la función; las tres curvas finas son sus fracciones simples $\frac{A_i}{x-r_i}$, cada una con su asíntota vertical, y la casilla «sumar» dibuja su suma encima de la original. La lectura calcula cada $A_i$ por el método de cubrir y escribe la primitiva. Si dos raíces se juntan, la lectura avisa que aparece un factor repetido.
>
> Junta dos raíces y mira qué pasa con los coeficientes: el método de cubrir deja de funcionar cuando un factor se repite.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-lab-2

## La sustitución universal z = tan(x/2)

Cuando el integrando es un cociente de expresiones con $\operatorname{sen}x$ y $\cos x$, hay una sustitución que siempre lo convierte en una función racional, que el paso anterior sabe integrar. Por eso se llama **universal**; también **sustitución de Weierstrass** (*Weierstrass substitution*).

**Proposición 10.11** (las fórmulas de la sustitución universal). Para $x\in(-\pi,\pi)$, con $z=\tan\frac x2$:

$$
\operatorname{sen}x=\frac{2z}{1+z^2},\qquad\cos x=\frac{1-z^2}{1+z^2},\qquad dx=\frac{2\,dz}{1+z^2}.\tag{10.4}
$$

**Demostración · [Proposición 10.11](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#c10-universal).** Por el ángulo doble, $\operatorname{sen}x=2\operatorname{sen}\frac x2\cos\frac x2=2\tan\frac x2\cos^2\frac x2$ y $\cos x=\cos^2\frac x2-\operatorname{sen}^2\frac x2=\cos^2\frac x2\bigl(1-\tan^2\frac x2\bigr)$. Como $\cos^2\frac x2=\frac{1}{1+\tan^2(x/2)}=\frac1{1+z^2}$, salen las dos primeras. Para la tercera, $x=2\arctan z$ en $(-\pi,\pi)$, y $\frac{dx}{dz}=\frac{2}{1+z^2}$.

∎

*Diagrama: **La sustitución universal en el círculo.** Un punto $(\cos x,\operatorname{sen}x)$ del círculo unitario forma el ángulo $x$ en el centro. La recta que lo une con $(-1,0)$ forma el ángulo $x/2$ con el eje horizontal (ángulo inscrito), así que su pendiente es $z=\tan(x/2)$, y corta al eje vertical a la altura $z$. Cada $z$ real da un punto del círculo, salvo $(-1,0)$: por eso las coordenadas resultan fracciones de $z$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-8))

**Ejemplo 10.12** (dos integrales con z = tan(x/2)). **(a)** $\int\frac{dx}{1+\cos x}$: como $1+\cos x=\frac{2}{1+z^2}$, queda $\int\frac{1+z^2}{2}\cdot\frac{2\,dz}{1+z^2}=\int dz=\tan\frac x2+C$. **(b)** $\int\frac{dx}{2+\cos x}$: como $2+\cos x=\frac{3+z^2}{1+z^2}$, queda $\int\frac{2\,dz}{3+z^2}=\frac{2}{\sqrt3}\arctan\frac{z}{\sqrt3}+C=\frac{2}{\sqrt3}\arctan\frac{\tan(x/2)}{\sqrt3}+C$.

Hay una trampa en (b). La fórmula vale en $(-\pi,\pi)$, donde $\tan\frac x2$ es continua. Si se usa con Barrow en $[0,2\pi]$ sale $0-0=0$, absurdo para una función positiva; el valor correcto es $\frac{2\pi}{\sqrt3}\approx3{,}628$. En $x=\pi$ la primitiva salta, y una primitiva con un salto no es primitiva en todo el intervalo. Por eso SymPy devuelve esta integral con un término extra, $\frac{2\pi}{\sqrt3}\bigl\lfloor\frac{x-\pi}{2\pi}\bigr\rfloor$, que compensa los saltos y la hace continua en toda la recta.

La sustitución es universal pero rara vez es la más corta. Para $\int\operatorname{sen}x\cos x\,dx$ funciona, pero $u=\operatorname{sen}x$ resuelve lo mismo en una línea. Se usa cuando las identidades no alcanzan.

## Algunas funciones irracionales

Las raíces se quitan con una sustitución que las vuelve variables. Si el integrando es racional en $x$ y en $\sqrt[n]{ax+b}$, el cambio $t=\sqrt[n]{ax+b}$ deja una función racional en $t$.

**Ejemplo 10.13** (dos raíces que desaparecen). **(a)** $\int\frac{dx}{1+\sqrt x}$: con $t=\sqrt x$, $x=t^2$, $dx=2t\,dt$, queda $\int\frac{2t}{1+t}\,dt=\int\Bigl(2-\frac{2}{1+t}\Bigr)dt=2\sqrt x-2\ln(1+\sqrt x)+C$. **(b)** $\int x\sqrt{x+1}\,dx$: con $t=\sqrt{x+1}$, $x=t^2-1$, $dx=2t\,dt$, queda $\int(t^2-1)\,t\cdot2t\,dt=\frac25t^5-\frac23t^3+C=\frac25(x+1)^{5/2}-\frac23(x+1)^{3/2}+C$.

Con raíces de un polinomio de grado 2, $\sqrt{ax^2+bx+c}$, se completa el cuadrado y se llega a una de las tres formas de la sustitución trigonométrica. Por ejemplo, $\sqrt{x^2+2x+5}=\sqrt{(x+1)^2+4}$ pide $x+1=2\tan\theta$. Con grado 3 o más la historia cambia: $\int\sqrt{1+x^3}\,dx$ ya no tiene primitiva elemental.

Pafnuti Chebyshev resolvió en 1853 el caso de los **binomios diferenciales** (*binomial differentials*), $\int x^m(a+bx^n)^p\,dx$ con $m$, $n$ y $p$ racionales: la primitiva es elemental exactamente cuando $p$, $\frac{m+1}{n}$ o $\frac{m+1}{n}+p$ es un entero. Así, $\int x^3\sqrt{1+x^4}\,dx$ es elemental ($\frac{3+1}{4}=1$) y vale $\frac16(1+x^4)^{3/2}+C$, mientras $\int\sqrt{1+x^3}\,dx$ no ($p=\frac12$, $\frac13$ y $\frac56$ no son enteros). Es el primer anuncio de la sección siguiente: hay primitivas que existen pero no se pueden escribir.

### Práctica (en la terminal): Cinco primitivas a mano, verificadas con SymPy

Resuelve a mano, con las técnicas del capítulo, $\int x\cos x\,dx$ (partes), $\int\operatorname{sen}x\cos x\,dx$ (sustitución con $u=\cos x$), $\int\frac{dx}{x^2(x-1)}$ (fracciones simples), $\int\sqrt{1-x^2}\,dx$ (trigonométrica) e $\int x\sqrt{x+1}\,dx$ (irracional). Después compáralas con SymPy. Si ya tienes la carpeta `calculo` del [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html), entra y activa su entorno; si no, créala:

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

1. Guarda este programa como `tecnicas.py` dentro de `calculo`. Si tus primitivas tienen otra forma, cámbialas en la lista `casos`.

```
"""Verifica con SymPy cinco primitivas hechas a mano.

Uso: python tecnicas.py
"""
import sympy as sp

x = sp.symbols("x", positive=True)  # x > 0 evita valores absolutos en los logaritmos

# (nombre, integrando, tu primitiva hecha a mano)
casos = [
    ("partes",       x*sp.cos(x),        x*sp.sin(x) + sp.cos(x)),
    ("sustitución",  sp.sin(x)*sp.cos(x), -sp.cos(x)**2/2),
    ("fracciones",   1/(x**2*(x - 1)),   -sp.log(x) + 1/x + sp.log(x - 1)),
    ("trigonométrica", sp.sqrt(1 - x**2), (x*sp.sqrt(1 - x**2) + sp.asin(x))/2),
    ("irracional",   x*sp.sqrt(x + 1),   2*(x + 1)**sp.Rational(5, 2)/5 - 2*(x + 1)**sp.Rational(3, 2)/3),
]

for nombre, f, mia in casos:
    deriva_bien = sp.simplify(sp.diff(mia, x) - f) == 0
    de_sympy = sp.integrate(f, x)
    diferencia = sp.simplify(mia - de_sympy)
    print(f"{nombre}:")
    print("   SymPy da      ", de_sympy)
    print("   derivar la tuya devuelve f:", deriva_bien)
    print("   tuya - SymPy =", diferencia)

# Y una que no tiene primitiva elemental: el algoritmo de Risch lo demuestra
r = sp.integrate(sp.exp(-x**2), x, risch=True)
print("Risch con e^(-x^2):", r, "   no elemental:", type(r).__name__ == "NonElementaryIntegral")
print("Sin risch=True:    ", sp.integrate(sp.exp(-x**2), x))
```

2. Córrelo:

```
# Windows
python tecnicas.py

# macOS y Linux
python3 tecnicas.py
```

En esta máquina, la salida fue:

```
partes:
   SymPy da       x*sin(x) + cos(x)
   derivar la tuya devuelve f: True
   tuya - SymPy = 0
sustitución:
   SymPy da       sin(x)**2/2
   derivar la tuya devuelve f: True
   tuya - SymPy = -1/2
fracciones:
   SymPy da       -log(x) + log(x - 1) + 1/x
   derivar la tuya devuelve f: True
   tuya - SymPy = 0
trigonométrica:
   SymPy da       x*sqrt(1 - x**2)/2 + asin(x)/2
   derivar la tuya devuelve f: True
   tuya - SymPy = 0
irracional:
   SymPy da       2*x**2*sqrt(x + 1)/5 + 2*x*sqrt(x + 1)/15 - 4*sqrt(x + 1)/15
   derivar la tuya devuelve f: True
   tuya - SymPy = 0
Risch con e^(-x^2): Integral(exp(-x**2), x)    no elemental: True
Sin risch=True:     sqrt(pi)*erf(x)/2
```

**Qué observar:** las cinco primitivas derivan bien, pero en la sustitución SymPy da $\frac{\operatorname{sen}^2x}{2}$ y la tuya $-\frac{\cos^2x}{2}$: difieren en la constante $-\frac12$, porque $\operatorname{sen}^2x+\cos^2x=1$. Las dos son correctas. En la irracional, SymPy escribe otra forma que, simplificada, es la misma función. Derivar es la verificación que vale siempre. La última línea es la sección siguiente: con `risch=True` SymPy **demuestra** que $e^{-x^2}$ no tiene primitiva elemental, y sin esa opción la expresa con la función especial `erf`.

## Primitivas que no son elementales: e^(−x²) y sen x / x

Las **funciones elementales** (*elementary functions*) son las que se arman con polinomios, exponenciales, logaritmos, funciones trigonométricas y sus inversas, y raíces, usando sumas, productos, cocientes y composiciones. Su derivada siempre es elemental. Su primitiva, no siempre.

La función $e^{-x^2}$ es continua en toda la recta, así que el [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html) garantiza que tiene primitiva: $\int_0^xe^{-t^2}\,dt$. Lo que no existe es una fórmula elemental para ella. Joseph Liouville lo demostró en la década de 1830, con una teoría que muestra qué forma tendría que tener una primitiva elemental, si existiera, y prueba que en este caso no puede tenerla. Lo mismo pasa con $\frac{\operatorname{sen}x}{x}$, $\operatorname{sen}(x^2)$, $\frac1{\ln x}$, $\frac{e^x}{x}$ y $\sqrt{1-k^2\operatorname{sen}^2x}$ (con $0<k<1$). La demostración usa álgebra diferencial y no se hace en este curso.

Que no tengan fórmula no las vuelve inútiles: se les pone nombre y se estudian como funciones nuevas. Las dos del título son la **función error** (*error function*) y el **seno integral** (*sine integral*):

$$
\operatorname{erf}(x)=\frac{2}{\sqrt\pi}\int_0^xe^{-t^2}\,dt,\qquad\operatorname{Si}(x)=\int_0^x\frac{\operatorname{sen}t}{t}\,dt.\tag{10.5}
$$

(En $\operatorname{Si}$, el integrando vale $1$ en $t=0$, su límite del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html).) Por el teorema fundamental, $\operatorname{erf}'(x)=\frac{2}{\sqrt\pi}e^{-x^2}$ y $\operatorname{Si}'(x)=\frac{\operatorname{sen}x}{x}$. Sus valores se calculan con series o con integración numérica: $\operatorname{erf}(1)\approx0{,}8427$ y $\operatorname{Si}(\pi)\approx1{,}8519$. Cuando $x\to\infty$, $\operatorname{erf}(x)\to1$ y $\operatorname{Si}(x)\to\frac\pi2$; son integrales impropias del [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html). El factor $\frac2{\sqrt\pi}$ hace que $\operatorname{erf}$ tienda a $1$, y por eso la función error describe la campana de Gauss de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html).

*Diagrama: **Dos funciones sin primitiva elemental y sus primitivas.** A la izquierda, la campana $e^{-x^2}$ y su primitiva $\frac{\sqrt\pi}2\operatorname{erf}(x)$, una curva en forma de S que se acerca a $\pm\frac{\sqrt\pi}{2}\approx\pm0{,}886$. A la derecha, $\frac{\operatorname{sen}x}{x}$ y su primitiva $\operatorname{Si}(x)$, que sube hasta $\operatorname{Si}(\pi)\approx1{,}852$ y oscila alrededor de $\frac\pi2$. Las primitivas existen y se dibujan; lo que falta es una fórmula elemental.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-9))

¿Cómo sabe una computadora si una primitiva es elemental? En 1969 Robert Risch publicó un **algoritmo de decisión** (*decision procedure*): para una función elemental, encuentra una primitiva elemental o demuestra que no existe. El algoritmo completo es muy difícil de programar, y los **sistemas de álgebra computacional** (*computer algebra systems*, CAS) como SymPy, Mathematica o Maple implementan partes de él, combinadas con tablas, patrones como los de este capítulo y la reescritura con funciones especiales.

*Diagrama: **Cómo integra un sistema de álgebra computacional.** Primero prueba lo rápido: polinomios, la tabla y patrones de sustitución y partes. Si falla, aplica algoritmos: el de fracciones simples para racionales y el de Risch para elementales. Risch termina con una primitiva elemental o con una prueba de que no hay ninguna. En ese caso el sistema busca una función especial ($\operatorname{erf}$, $\operatorname{Si}$, funciones de Meijer G). Si tampoco, devuelve la integral sin resolver, y queda la integración numérica.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html#10-diagrama-10))

> **En la práctica.** **Integrales sin fórmula en la carretera y en los datos.** Las autopistas no pasan de una recta a una curva circular de golpe: entre las dos ponen una **clotoide** o espiral de Euler (*clothoid*), una curva cuya curvatura crece en proporción a la distancia recorrida, para que el volante gire de manera gradual. Sus coordenadas son las **integrales de Fresnel** $\int_0^s\cos(t^2)\,dt$ y $\int_0^s\operatorname{sen}(t^2)\,dt$, que no son elementales; los programas de diseño vial las calculan numéricamente. La función $\operatorname{erf}$ está en cada biblioteca de cálculo (`math.erf` en Python, `scipy.special.erf`, la función `FUN.ERROR` de Excel en español) porque da las probabilidades de la distribución normal, y `scipy.special.sici` calcula el seno integral, que aparece en el procesamiento de señales.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula por sustitución: $\int x^2(x^3+1)^5\,dx$ y $\int\frac{\cos x}{1+\operatorname{sen}x}\,dx$.

**Pista.** $u=x^3+1$ en la primera; $u=1+\operatorname{sen}x$ en la segunda.

**Solución.** $\frac13\int u^5\,du=\frac{(x^3+1)^6}{18}+C$. $\int\frac{du}{u}=\ln|1+\operatorname{sen}x|+C$.

**Ejercicio 10.2** ★☆☆. Calcula por partes: $\int x\,e^{-x}\,dx$ y $\int\arctan x\,dx$.

**Pista.** En la segunda, $u=\arctan x$ y $dv=dx$; la integral que queda se hace por sustitución.

**Solución.** $\int x\,e^{-x}\,dx=-x\,e^{-x}-e^{-x}+C=-(x+1)e^{-x}+C$. $\int\arctan x\,dx=x\arctan x-\int\frac{x}{1+x^2}\,dx=x\arctan x-\frac12\ln(1+x^2)+C$.

**Ejercicio 10.3** ★☆☆. Descompón en fracciones simples e integra: $\int\frac{x+5}{(x-1)(x+2)}\,dx$.

**Pista.** Método de cubrir en $x=1$ y en $x=-2$.

**Solución.** $A=\frac{1+5}{1+2}=2$ y $B=\frac{-2+5}{-2-1}=-1$. La integral es $2\ln|x-1|-\ln|x+2|+C$.

**Ejercicio 10.4** ★★☆. Calcula $\int\cos^3x\,dx$ y $\int_0^{\pi/2}\cos^5x\,dx$.

**Pista.** Exponente impar: $\cos^3x=(1-\operatorname{sen}^2x)\cos x$. Para la segunda, la fórmula de Wallis vale igual con coseno.

**Solución.** Con $u=\operatorname{sen}x$: $\int\cos^3x\,dx=\operatorname{sen}x-\frac{\operatorname{sen}^3x}3+C$. Con la reducción en $[0,\pi/2]$: $\frac45\cdot\frac23\cdot1=\frac{8}{15}$.

**Ejercicio 10.5** ★★☆. Calcula $\int\frac{dx}{x^2\sqrt{4-x^2}}$ con una sustitución trigonométrica.

**Pista.** $x=2\operatorname{sen}\theta$. Queda $\frac14\int\csc^2\theta\,d\theta$, con $\csc\theta=1/\operatorname{sen}\theta$ y primitiva $-\cot\theta$.

**Solución.** $dx=2\cos\theta\,d\theta$ y $x^2\sqrt{4-x^2}=4\operatorname{sen}^2\theta\cdot2\cos\theta$, así que la integral es $\frac14\int\frac{d\theta}{\operatorname{sen}^2\theta}=-\frac14\cot\theta+C$. En el triángulo de hipotenusa $2$ y cateto opuesto $x$, $\cot\theta=\frac{\sqrt{4-x^2}}{x}$: el resultado es $-\frac{\sqrt{4-x^2}}{4x}+C$.

**Ejercicio 10.6** ★★☆. Calcula $\int\frac{dx}{x^2+4x+13}$ y $\int\frac{x^3}{x^2+1}\,dx$.

**Pista.** En la primera, completa el cuadrado. En la segunda, divide primero.

**Solución.** $x^2+4x+13=(x+2)^2+9$, así que $\int=\frac13\arctan\frac{x+2}{3}+C$. Y $\frac{x^3}{x^2+1}=x-\frac{x}{x^2+1}$, de modo que $\int=\frac{x^2}2-\frac12\ln(x^2+1)+C$.

**Ejercicio 10.7** ★★☆. Calcula $\int\frac{dx}{1+\operatorname{sen}x}$ con la sustitución universal.

**Pista.** $1+\operatorname{sen}x=\frac{(1+z)^2}{1+z^2}$.

**Solución.** $\int\frac{1+z^2}{(1+z)^2}\cdot\frac{2\,dz}{1+z^2}=\int\frac{2\,dz}{(1+z)^2}=-\frac{2}{1+z}+C=-\frac{2}{1+\tan(x/2)}+C$, en cada intervalo donde $\tan(x/2)\ne-1$.

**Ejercicio 10.8** ★★★. Demuestra la fórmula de reducción $\int x^ne^x\,dx=x^ne^x-n\int x^{n-1}e^x\,dx$ y úsala para calcular $\int_0^1x^3e^x\,dx$.

**Pista.** Partes con $u=x^n$. En $[0,1]$, llama $K_n=\int_0^1x^ne^x\,dx$; entonces $K_n=e-nK_{n-1}$ y $K_0=e-1$.

**Solución.** Con $u=x^n$ y $dv=e^x\,dx$ sale la fórmula. $K_0=e-1$, $K_1=e-K_0=1$, $K_2=e-2$, $K_3=e-3(e-2)=6-2e\approx0{,}563$.

**Ejercicio 10.9** ★★★. Usa el teorema de Chebyshev para decidir si son elementales $\int\sqrt{1+x^2}\,dx$, $\int x\sqrt[3]{1+x^3}\,dx$ y $\int\frac{dx}{\sqrt{1+x^4}}$.

**Pista.** Escribe cada una como $\int x^m(a+bx^n)^p\,dx$ y prueba los tres números $p$, $\frac{m+1}{n}$ y $\frac{m+1}{n}+p$.

**Solución.** $\sqrt{1+x^2}$: $m=0$, $n=2$, $p=\frac12$; $\frac{m+1}n+p=1$ es entero: elemental (es $\frac12\bigl(x\sqrt{1+x^2}+\operatorname{arcsenh}x\bigr)$). $x\sqrt[3]{1+x^3}$: $m=1$, $n=3$, $p=\frac13$; los tres números son $\frac13$, $\frac23$ y $1$: elemental. $\frac{1}{\sqrt{1+x^4}}$: $m=0$, $n=4$, $p=-\frac12$; los números son $-\frac12$, $\frac14$ y $-\frac14$: no es elemental (es una integral elíptica).

## Con la IA

### Prompt para la IA: Elegir la técnica

```
Dame diez integrales indefinidas mezcladas, sin decirme la técnica. Para cada una te diré qué técnica usaría y el primer paso. No me resuelvas nada: dime si la elección es buena, si hay una más corta, y espera a que termine antes de mostrar la solución.
```

### Prompt para la IA: Revisar mis fracciones simples

```
Voy a descomponer en fracciones simples tres funciones racionales que elijas, con un factor repetido y un cuadrático irreducible entre ellas. Revisa mis constantes sustituyendo valores de x, dime cuál está mal y por qué, y no me des la descomposición completa hasta que la corrija.
```

## La idea clave

Integrar es reconocer la forma: cada técnica transforma la integral en una que ya se sabe hacer. La sustitución deshace la regla de la cadena y la integración por partes, la del producto. Las identidades trigonométricas bajan exponentes; las sustituciones trigonométricas quitan raíces de $a^2\pm x^2$; las fracciones simples resuelven cualquier función racional, y la sustitución $z=\tan(x/2)$ lleva a ellas cualquier cociente de senos y cosenos. Derivar el resultado es la verificación que siempre vale. Y hay funciones continuas, como $e^{-x^2}$ y $\frac{\operatorname{sen}x}{x}$, cuya primitiva existe pero no es elemental: se les da nombre y se calculan.

## Pruébate

### Pruébate

- **¿Qué técnica conviene para $\int x^2e^{x^3}\,dx$?**
  Respuesta: Sustitución con $u=x^3$: el factor $x^2$ es, salvo un 3, la derivada de lo de adentro.
- **¿Cuál es la fórmula de integración por partes?**
  Respuesta: $\int u\,dv=uv-\int v\,du$.
- **¿Qué sustitución quita la raíz en $\sqrt{9-x^2}$?**
  Respuesta: $x=3\operatorname{sen}\theta$, que la convierte en $3\cos\theta$.
- **¿Qué términos aporta el factor $(x+2)^2$ en una descomposición en fracciones simples?**
  Respuesta: $\frac{A}{x+2}+\frac{B}{(x+2)^2}$.
- **Si tu primitiva y la de SymPy son distintas, ¿cómo sabes si las dos están bien?**
  Respuesta: Derivando las dos; o comprobando que su diferencia es constante.
- **¿Por qué $\int e^{-x^2}\,dx$ «no se puede hacer», si $e^{-x^2}$ es continua?**
  Respuesta: Su primitiva existe por el teorema fundamental, pero no es elemental: no se escribe con un número finito de funciones elementales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Liouville sobre la integración en términos finitos, y qué forma debe tener una primitiva elemental?
   Pista: busca «Liouville's theorem differential algebra elementary antiderivative».
2. ¿Qué es la integral elíptica y por qué se llama así, si no da el área de una elipse?
   Pista: busca «elliptic integral arc length of ellipse».
3. ¿Cómo se obtiene el producto de Wallis para $\pi$ a partir de las integrales $\int_0^{\pi/2}\operatorname{sen}^nx\,dx$?
   Pista: busca «Wallis product derivation integrals».
4. ¿Qué son las funciones G de Meijer y por qué las usan los sistemas de álgebra computacional para integrar?
   Pista: busca «Meijer G-function symbolic integration».
5. ¿Qué son las sustituciones de Euler para $\sqrt{ax^2+bx+c}$?
   Pista: busca «Euler substitution integration».

## Para saber más

### Para saber más

- [Integration techniques](https://tutorial.math.lamar.edu/Classes/CalcII/IntTechIntro.aspx) · las técnicas del capítulo con muchos ejemplos resueltos, en inglés
- [Partial fraction decomposition](https://en.wikipedia.org/wiki/Partial_fraction_decomposition) · el teorema, el método de cubrir y su historia, en inglés
- [Tangent half-angle substitution](https://en.wikipedia.org/wiki/Tangent_half-angle_substitution) · la sustitución universal y su geometría, en inglés
- [Risch algorithm](https://en.wikipedia.org/wiki/Risch_algorithm) · el algoritmo de decisión y sus implementaciones, en inglés
- [SymPy, Integrals](https://docs.sympy.org/latest/modules/integrals/integrals.html) · la documentación de integrate y sus estrategias, en inglés
- [Error function](https://en.wikipedia.org/wiki/Error_function) · la función error, sus propiedades y sus usos, en inglés
