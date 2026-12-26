# Cálculo en una variable

> Límites, continuidad, derivada e integral de funciones de una variable real: teoremas del valor medio, Taylor, el teorema fundamental del cálculo, técnicas de integración, aplicaciones e integrales impropias.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-calculo/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Acercarse sin llegar

Aproximar, acotar errores y la idea de límite, que sostiene todo lo demás.

### 01. Inecuaciones, errores y aproximaciones

Resolver desigualdades, acotar errores y aproximar soluciones: el lenguaje del cálculo antes del primer límite.

- Por qué el cálculo empieza con desigualdades
- Inecuaciones con valor absoluto: distancias en la recta
- Resolver inecuaciones con la gráfica
- Aproximar una solución: tantear y acotar
- Error absoluto, error relativo y cifras significativas
- La desigualdad triangular, la herramienta de todo el curso

**Laboratorios**

- Mueve una banda horizontal sobre la gráfica y mira qué intervalo de x cumple la inecuación
- Acorta el intervalo que encierra la raíz de x³ − 2x − 5 y cuenta las cifras correctas en cada paso
- Predice el conjunto solución de |x − 3| < 2 marcándolo en la recta, y compruébalo con la distancia al 3 dibujada como un segmento
- Calculadora de errores: escribe un valor exacto y uno aproximado y mira, paso a paso, el error absoluto, el relativo y las cifras significativas
- Arrastra los puntos a y b en la recta y compara |a + b| con |a| + |b|: mira cuándo la desigualdad triangular se vuelve igualdad

**Prácticas**

- Resuelve en SymPy con `solve_univariate_inequality` tres inecuaciones del capítulo y grafícalas en GeoGebra. Qué observar: que el intervalo de SymPy coincide con la zona de la gráfica que queda por encima del eje

**La idea clave:** Acotar un error es decir cuán cerca estás sin saber exactamente dónde estás.

### 02. Límites: la definición ε-δ

De la idea intuitiva de acercarse a la definición precisa, y las reglas para calcular límites.

- La velocidad en un instante: el problema que pide un límite
- La idea intuitiva y la lectura en la gráfica
- La definición ε-δ, explicada como un desafío
- Límites laterales, límites infinitos y límites en el infinito
- Álgebra de límites y el teorema del sándwich
- Límites notables: sen x / x y (1 + 1/x)ˣ
- Indeterminaciones sencillas y cómo levantarlas

**Laboratorios**

- El juego ε-δ: elige un ε, mueve δ y mira si la gráfica queda dentro de la caja
- El sándwich: mueve las dos cotas de x² sen(1/x) y mira cómo atrapan el límite
- Desliza x hacia a por la izquierda y por la derecha en una función a trozos y mira si las dos flechas llegan al mismo valor
- Achica el ángulo en el círculo unitario y mira el seno, el arco y la tangente quedar encerrados hasta que sen x / x tiende a 1
- Predice si el límite da 0, infinito u otro número en diez indeterminaciones 0/0 e ∞/∞, y compruébalo factorizando paso a paso

**Prácticas**

- Calcula con `sympy.limit` los límites notables y diez indeterminaciones del capítulo, y compara con una tabla de valores en NumPy. Qué observar: dónde la tabla engaña por redondeo y el cálculo simbólico no

**La idea clave:** Un límite es una promesa: para cada tolerancia ε hay una cercanía δ que la cumple.

### 03. Continuidad y sus grandes teoremas

Funciones que no saltan, los tipos de discontinuidad y los teoremas de Bolzano y de los valores extremos.

- Continuidad en un punto y en un intervalo
- Tipos de discontinuidad: evitable, de salto e infinita
- Operaciones con funciones continuas
- Teorema de Bolzano y del valor intermedio
- El método de bisección: Bolzano convertido en algoritmo
- Teorema de los valores extremos de Weierstrass
- Por qué estos teoremas necesitan la completitud de ℝ (la demostración está en Análisis real)

**Laboratorios**

- Arrastra los extremos de un intervalo y mira cuándo Bolzano garantiza una raíz y cuándo no
- Bisección paso a paso: el intervalo se parte en dos y la raíz queda encerrada
- Repara la discontinuidad: elige el valor de f(a) con un control y mira desaparecer la evitable; en la de salto no lo logras
- Mueve una altura k entre f(a) y f(b) y mira marcarse todos los puntos c con f(c) = k
- Combina dos funciones continuas con suma, producto, cociente o composición y mira dónde aparece un hueco: solo donde el denominador se anula

**Prácticas**

- Programa la bisección en Python y compárala con `scipy.optimize.bisect` en cos x = x. Qué observar: que cada iteración gana casi una cifra binaria y cuántas hacen falta para diez decimales

**La idea clave:** Una función continua en un intervalo no puede saltarse ningún valor.

## Parte 2 · La derivada

La tasa de cambio instantánea, sus reglas, sus teoremas y lo que permite hacer con una curva.

### 04. La derivada y sus reglas

Pendiente de la tangente y velocidad instantánea, con las reglas de derivación demostradas.

- De la secante a la tangente: la derivada como límite
- Velocidad, aceleración y tasas de cambio
- Derivable implica continua, y el recíproco que falla: |x|
- Suma, producto y cociente, con su demostración
- La regla de la cadena
- Derivada de la inversa y de las funciones exponencial, logarítmica y trigonométricas
- Derivación implícita y tasas relacionadas

**Laboratorios**

- Acerca el segundo punto de la secante y mira cómo su pendiente se vuelve la de la tangente
- La gráfica de f y la de f′ lado a lado: mueve un punto en una y mira dónde cae en la otra
- Estira los lados de un rectángulo de lados f y g y mira las dos franjas f′g y fg′ que forman la regla del producto
- Engranajes de la regla de la cadena: cambia la velocidad de cada rueda y mira multiplicarse las tasas de cambio
- La escalera que resbala: desliza el pie por el suelo y mira, en vivo, la velocidad con que baja la punta por la pared

**Prácticas**

- Deriva con `sympy.diff` las funciones del capítulo y compara con la derivada numérica de NumPy (`numpy.gradient`). Qué observar: cómo el error de la derivada numérica crece si el paso es demasiado pequeño

**La idea clave:** La derivada es el límite de las pendientes de las secantes: la mejor recta que aproxima la curva en un punto.

### 05. Los teoremas del valor medio y la regla de L'Hôpital

Rolle, Lagrange y Cauchy: el puente entre lo que pasa en un punto y lo que pasa en un intervalo.

- Teorema de Rolle, con demostración
- Teorema del valor medio de Lagrange y su lectura en el viaje: en algún instante el velocímetro marcó la media
- Consecuencias: derivada nula implica constante, derivada positiva implica creciente
- Teorema del valor medio de Cauchy
- La regla de L'Hôpital y su demostración
- Cuándo L'Hôpital no sirve o engaña

**Laboratorios**

- Arrastra los extremos de un arco y mira dónde aparece la tangente paralela a la cuerda
- L'Hôpital en vivo: los cocientes f/g y f′/g′ se acercan al mismo valor
- Rolle paso a paso: la animación iguala las alturas de los extremos, busca el máximo en el interior y muestra que ahí la tangente es horizontal
- Mueve t por la curva (g(t), f(t)) y mira la tangente paralela a la cuerda: el valor medio de Cauchy hecho dibujo
- L'Hôpital que no decide: aplica la regla a (x + sen x)/x y mira que f′/g′ oscila sin límite mientras f/g llega a 1

**Prácticas**

- Con SymPy encuentra el punto c del teorema del valor medio para cinco funciones y dibújalo en GeoGebra. Qué observar: que puede haber más de un c y que el teorema solo asegura que existe uno

**La idea clave:** Lo que vale en promedio sobre un intervalo se cumple exactamente en algún punto de él.

### 06. Graficar y optimizar con la derivada

Crecimiento, extremos, convexidad y asíntotas para dibujar una curva y resolver problemas de máximos y mínimos.

- Crecimiento y decrecimiento con el signo de f′
- Máximos y mínimos: criterio de la primera derivada
- Convexidad, puntos de inflexión y criterio de la segunda derivada
- Asíntotas horizontales, verticales y oblicuas
- El trazado completo de una gráfica
- Problemas de optimización: la lata de menor material, la ruta más rápida
- Aplicaciones en biología, física, química y economía

**Laboratorios**

- Mueve los coeficientes de un polinomio y mira aparecer y desaparecer sus extremos y sus inflexiones
- La lata óptima: cambia el radio y mira el área de material con su mínimo marcado
- Arrastra un punto por la curva y mira llenarse la tabla de signos de f′ y f″, con flechas de crecimiento y arcos de convexidad
- Aléjate hacia el infinito y mira la distancia entre la curva y su asíntota oblicua y = mx + b tender a cero
- La ruta más rápida: mueve el punto donde el salvavidas entra al agua y mira el tiempo total con su mínimo marcado

**Prácticas**

- Resuelve un problema de optimización con SymPy (derivar, igualar a cero, clasificar) y verifícalo con `scipy.optimize.minimize_scalar`. Qué observar: que el método numérico encuentra el mismo punto pero no dice si es global

**La idea clave:** Los extremos de una función derivable están donde la derivada se anula o en el borde del dominio.

### 07. El teorema de Taylor y las aproximaciones

Aproximar una función con un polinomio y saber cuánto se equivoca.

- La recta tangente como primera aproximación
- El polinomio de Taylor de grado n
- La fórmula de Taylor con resto de Lagrange, con demostración
- Acotar el resto: calcular e, sen 0,1 y √1,1 con error garantizado
- Probar desigualdades con Taylor
- El método de Newton: la tangente que busca raíces
- La serie de Taylor completa está en Sucesiones y series; el análisis del error de Newton, en Análisis numérico

**Laboratorios**

- Sube el grado del polinomio de Taylor de sen x y mira hasta dónde lo copia
- Newton paso a paso: elige el punto de partida y mira las tangentes acercarse a la raíz, o escaparse
- Mueve el punto a de la recta tangente de √x y aproxima √1,1 desde 1, desde 1,21 y desde 2,25: mira cómo el error crece al alejarte y por qué 1 y 1,21 dan lo mismo
- Calculadora de la cota de Lagrange: elige x y el grado n para eˣ y mira, paso a paso, cuántos términos hacen falta para seis decimales
- Predice si cos x ≥ 1 − x²/2 para todo x y compruébalo con la gráfica de la diferencia y el signo del resto de Taylor

**Prácticas**

- Con `sympy.series` obtén los polinomios de Taylor de eˣ y ln(1 + x), y en NumPy grafica el error real contra la cota de Lagrange. Qué observar: que la cota siempre queda por encima del error, a veces muy por encima

**La idea clave:** Cerca de un punto, toda función suave es casi un polinomio, y el resto dice cuánto casi.

## Parte 3 · La integral

Sumar infinitas cantidades pequeñas y descubrir que integrar es derivar al revés.

### 08. La integral definida de Riemann

El área bajo una curva como límite de sumas de rectángulos.

- El odómetro: sumar velocidad por tiempo
- Particiones y sumas de Riemann
- Sumas superiores e inferiores
- La integral de Riemann y el área con signo
- Propiedades: linealidad, monotonía y aditividad
- El teorema del valor medio para integrales
- Qué funciones son integrables (la demostración está en Análisis real)

**Laboratorios**

- Refina la partición y mira cómo las sumas superior e inferior encierran el área
- Elige el punto de cada rectángulo (izquierda, derecha, medio) y compara qué tan rápido converge
- Sube y baja la función sobre el eje y mira las áreas positivas y negativas restarse en el total
- Sorteo con semilla: elige al azar el punto de cada rectángulo, repite 200 veces y mira las sumas de Riemann agruparse alrededor de la integral
- Mueve una altura horizontal hasta que el rectángulo tenga la misma área que la curva, y mira el punto c del valor medio donde la corta

**Prácticas**

- Calcula en NumPy sumas de Riemann de ∫₀¹ x² dx con n = 10, 100 y 1000, y compara con `sympy.integrate`. Qué observar: que el error baja como 1/n con la suma izquierda y mucho más rápido con el punto medio

**La idea clave:** La integral es el límite de sumas: cortar en pedazos, aproximar cada uno y refinar.

### 09. El teorema fundamental del cálculo

Derivar e integrar son operaciones inversas: la idea que une las dos mitades del cálculo.

- La función área F(x) = ∫ₐˣ f
- Primera parte: F′ = f, con demostración
- Segunda parte: la regla de Barrow
- Primitivas y la integral indefinida
- Cambio de variable e integración por partes en integrales definidas
- Newton, Leibniz y la disputa por el cálculo

**Laboratorios**

- Mueve x y mira crecer el área F(x) mientras su pendiente copia la altura de f
- El viaje en carro: dibuja la velocidad y mira la posición que resulta de integrarla
- Regla de Barrow paso a paso: elige f y los extremos, y mira la primitiva, la resta F(b) − F(a) y el área sombreada coincidir
- Sube y baja la constante C y mira la familia de primitivas: curvas paralelas con la misma pendiente en cada x
- Estira el eje con u = g(x) y mira el área de cada franja conservarse al multiplicar por g′(x): el cambio de variable a la vista

**Prácticas**

- Construye en GeoGebra la función área de una f que tú dibujes y grafica su derivada. Qué observar: que la derivada del área reproduce f en cada punto

**La idea clave:** Integrar una tasa de cambio devuelve el cambio total.

### 10. Técnicas de integración

Los métodos para hallar primitivas: sustitución, partes, trigonométricas y fracciones simples.

- Sustitución o cambio de variable
- Integración por partes y fórmulas de reducción para senⁿ x y cosⁿ x
- Integrales trigonométricas y sustituciones trigonométricas
- Funciones racionales: descomposición en fracciones simples
- La sustitución universal z = tan(x/2)
- Algunas funciones irracionales
- Primitivas que no son elementales: e^(−x²) y sen x / x

**Laboratorios**

- Árbol de decisión: elige una técnica para cada integral y mira el paso siguiente o el callejón sin salida
- Descompón una fracción racional moviendo sus raíces y mira aparecer las fracciones simples
- Integración por partes como área: deforma la curva (u, v) y mira el rectángulo u·v repartirse entre ∫u dv y ∫v du
- Fórmula de reducción paso a paso: baja el exponente de ∫ senⁿ x dx con cada clic y mira la cadena de integrales hasta una conocida
- Arrastra el ángulo θ en el triángulo rectángulo y mira cómo la sustitución x = sen θ convierte √(1 − x²) en cos θ

**Prácticas**

- Resuelve a mano cinco integrales del capítulo y verifícalas con `sympy.integrate` y derivando el resultado. Qué observar: que SymPy puede dar una primitiva con otra forma que difiere de la tuya en una constante

**La idea clave:** Integrar es reconocer la forma: cada técnica transforma la integral en una que ya se sabe hacer.

## Parte 4 · Usar la integral

Medir áreas, volúmenes y longitudes, y extender la integral a intervalos infinitos.

### 11. Áreas, volúmenes, longitudes y centros de masa

La misma receta de cortar y sumar para calcular cantidades geométricas y físicas.

- Área entre curvas
- Volumen por secciones transversales: la pirámide
- Sólidos de revolución: discos, arandelas y cascarones
- Longitud de arco de y = f(x)
- Área de una superficie de revolución
- Centro de gravedad y trabajo
- Las ecuaciones diferenciales que se resuelven integrando están en Ecuaciones diferenciales ordinarias

**Laboratorios**

- Gira una región alrededor de un eje y mira el sólido con sus discos o cascarones
- Mueve el punto de apoyo de una lámina y mira dónde se equilibra
- Mueve dos curvas y mira sus puntos de corte y las franjas verticales de altura f − g que suman el área entre ellas
- La pirámide por rebanadas: desliza el corte horizontal y mira el área del cuadrado y el volumen que se acumula
- Sube el número de segmentos de la poligonal inscrita en la curva y mira su longitud acercarse a la integral de longitud de arco

**Prácticas**

- Calcula con SymPy el volumen de un sólido de revolución por discos y por cascarones, y dibújalo en GeoGebra 3D. Qué observar: que los dos métodos dan lo mismo aunque las integrales se vean distintas

**La idea clave:** Cortar, aproximar cada rebanada y sumar: la receta que convierte un problema geométrico en una integral.

### 12. Integrales impropias, la función gamma y la beta

Integrales en intervalos infinitos o de funciones no acotadas, cuándo convergen y las funciones especiales que definen.

- Primera especie: intervalos infinitos
- Segunda especie: funciones no acotadas, e integrales mixtas
- Criterios de comparación y de comparación por límite
- Convergencia absoluta y condicional
- La función gamma: el factorial de los números reales
- La función beta y su relación con gamma
- Funciones de densidad: el área total igual a uno (la probabilidad está en Probabilidad)

**Laboratorios**

- Mueve el exponente p de ∫₁^∞ 1/xᵖ dx y mira el área acumulada estabilizarse o crecer sin fin
- La gráfica de Γ(x) con los factoriales marcados: arrastra x y lee Γ(x + 1) = x Γ(x)
- Criterio de comparación: dibuja una cota encima de f y mira que si su área es finita la de f también; debajo de una divergente, al revés
- Lado a lado, ∫₀¹ 1/xᵖ dx y ∫₁^∞ 1/xᵖ dx: mueve p y mira que nunca convergen las dos a la vez
- Estira la campana con σ y mira el área total seguir valiendo uno mientras el área acumulada se acerca a 1

**Prácticas**

- Evalúa con `scipy.integrate.quad` y con `sympy.integrate` varias integrales impropias, y compara `scipy.special.gamma` con el factorial. Qué observar: qué avisa `quad` cuando la integral diverge y cómo Γ(1/2) da √π

**La idea clave:** Una integral impropia es un límite de integrales: converge solo si ese límite existe.

---

# Inecuaciones, errores y aproximaciones

*El cálculo casi nunca dice «es igual a»: dice «está a menos de», «queda entre», «se equivoca en menos de». Antes del primer límite hace falta soltura con ese idioma. Este capítulo enseña a resolver desigualdades con álgebra y con gráficas, a leer el valor absoluto como una distancia, a encerrar una raíz que no se puede despejar, a medir cuánto se equivoca una aproximación y a usar la desigualdad triangular, la herramienta que aparecerá en casi todas las demostraciones del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Por qué el cálculo empieza con desigualdades

Un taller que fabrica tornillos no promete que cada uno mida exactamente 10 mm: promete que mide entre 9,95 y 10,05 mm. Esa promesa, «10 mm con una tolerancia de 0,05», es una desigualdad, y es la única clase de promesa que se puede cumplir en el mundo real. El cálculo hace lo mismo con los números: en lugar de exigir igualdades imposibles, dice qué tan cerca se está.

> **Imagínalo así.** Piensa en la tolerancia de una pieza como un margen alrededor de un blanco. Al cliente no le importa dónde cae exactamente el tornillo dentro del margen; le importa que no se salga. La pregunta del cálculo es siempre de ese tipo: «¿puedo garantizar que me quedo dentro del margen?», y la respuesta se escribe con desigualdades.

El ejemplo que recorre el curso es un viaje. Sofía maneja de Valle Alto a Puerto Azul por una autopista; sale del reposo y llega en reposo cuatro horas después. Su velocidad, en km/h, a las $t$ horas de salir es

$$
v(t)=120t-30t^2,\qquad 0\le t\le 4.\tag{1.1}
$$

¿Durante qué parte del viaje iba a más de 100 km/h? No se pregunta por un instante, sino por todos los $t$ que cumplen $v(t)>100$. Eso es una **inecuación** (*inequality*): una desigualdad con una incógnita, cuya solución es un conjunto de números.

$$
120t-30t^2>100 \iff 30t^2-120t+100<0 \iff 3t^2-12t+10<0.
$$

La parábola $3t^2-12t+10$ abre hacia arriba y se anula en $t=2\pm\tfrac{\sqrt6}{3}$, así que es negativa justo entre sus dos raíces. Sofía iba a más de 100 km/h para $t\in(2-\tfrac{\sqrt6}{3},\,2+\tfrac{\sqrt6}{3})\approx(1{,}184;\ 2{,}816)$, es decir, durante $\tfrac{2\sqrt6}{3}\approx1{,}633$ horas, una hora y 38 minutos.

*Diagrama: **El viaje de Sofía por encima de 100 km/h.** La velocidad $v(t)=120t-30t^2$ entre $t=0$ y $t=4$ horas, con su máximo de 120 km/h en $t=2$. La recta horizontal $v=100$ corta la curva en $t\approx1{,}184$ y $t\approx2{,}816$; el tramo de la curva que queda por encima está resaltado, y el intervalo solución está marcado sobre el eje del tiempo.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-1))

Dos detalles de este cálculo se repiten en todo el curso. Primero, al pasar de $120t-30t^2>100$ a $30t^2-120t+100<0$ se multiplicó por $-1$ y **la desigualdad se dio vuelta**. Segundo, la respuesta no es un número sino un **intervalo** (*interval*). Para los dos hay notación fija.

**Definición 1.1** (intervalos). Para $a<b$ reales, el **intervalo abierto** $(a,b)$ es el conjunto de los $x$ con $a<x<b$; el **cerrado** $[a,b]$, el de los $x$ con $a\le x\le b$; y los semiabiertos $[a,b)$ y $(a,b]$ incluyen solo uno de los extremos. Con $\infty$ se escriben los no acotados: $(a,\infty)=\{x: x>a\}$ y $(-\infty,b]=\{x: x\le b\}$. El símbolo $\infty$ no es un número: nunca lleva corchete.

Un ejemplo: $[2,5)$ contiene al $2$ y al $4{,}999$, pero no al $5$. Un contraejemplo de una confusión frecuente: $(1,2)$ no es el par ordenado de la gráfica de una función, aunque se escriba igual; el contexto decide.

Las reglas para operar con desigualdades salen de los axiomas de orden de los reales, que se demuestran en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/temario.html). Aquí se usan.

**Proposición 1.2** (reglas del orden). Sean $a,b,c$ reales con $a<b$. Entonces $a+c<b+c$; si $c>0$, $ac<bc$; si $c<0$, $ac>bc$. Si además $0<a<b$, entonces $\tfrac1a>\tfrac1b$.

*Diagrama: **Multiplicar por un negativo da vuelta la recta.** Arriba, la recta con $a=1$ a la izquierda de $b=3$. En el medio, sumar $2$ traslada los dos puntos sin cambiar su orden. Abajo, multiplicar por $-1$ refleja la recta en el cero: $-3$ queda a la izquierda de $-1$, y la desigualdad se invierte. A la derecha, las cuatro reglas en una tabla.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-2))

La regla del recíproco se explica con el mismo dibujo: si $0<a<b$, dividir por el número positivo $ab$ da $\tfrac1b<\tfrac1a$. Con signos distintos falla: $-1<2$, pero $\tfrac1{-1}=-1<\tfrac12$, y el orden no se invierte.

## Inecuaciones con valor absoluto: distancias en la recta

El valor absoluto se usa en este curso para una sola cosa: medir distancias. Dos casas en una calle recta, una en el kilómetro 3 y otra en el 7, están a $|7-3|=4$ km, y también a $|3-7|=4$: la distancia no tiene dirección.

**Definición 1.3** (valor absoluto y distancia). El **valor absoluto** (*absolute value*) de $x$ es $|x|=x$ si $x\ge0$ y $|x|=-x$ si $x<0$. La **distancia** entre $x$ y $a$ en la recta es $|x-a|$.

De la definición salen tres propiedades que se usan sin pensar: $|x|\ge0$, con igualdad solo si $x=0$; $|xy|=|x|\,|y|$; y $-|x|\le x\le|x|$. Un ejemplo: $|-5|=5$ y $|{-2}\cdot3|=6=|-2|\,|3|$. Un contraejemplo: $|x+y|$ **no** es $|x|+|y|$ en general, pues $|3+(-3)|=0$ y $|3|+|-3|=6$; cuánto se separan es el tema de la última sección.

El valor absoluto convierte frases sobre cercanía en intervalos. «$x$ está a menos de $r$ del número $a$» se escribe $|x-a|<r$ y se lee en la recta como un intervalo centrado en $a$.

**Teorema 1.4** (distancia menor y mayor que r). Sea $r>0$. Entonces

$$
|x-a|<r \iff a-r<x<a+r,\tag{1.2}
$$

y $|x-a|>r$ si y solo si $x<a-r$ o $x>a+r$.

La idea: si $x-a$ es positivo, la condición es $x-a<r$; si es negativo, es $a-x<r$. Las dos juntas dicen que $x$ no se aleja de $a$ más de $r$ hacia ningún lado.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-abs-intervalo).** Como $|y|<r$ equivale a «$y<r$ y $-y<r$» (porque $|y|$ es $y$ o $-y$, y el mayor de los dos es $|y|$), se tiene $|y|<r\iff -r<y<r$. Con $y=x-a$: $-r<x-a<r$, y sumando $a$ a las tres partes, $a-r<x<a+r$. La segunda afirmación es la negación de la primera con las igualdades aparte: $|x-a|\ge r$ si y solo si $x\le a-r$ o $x\ge a+r$, y se quitan los casos $|x-a|=r$.

∎

*Diagrama: **El valor absoluto como distancia.** Arriba, la recta con el centro $a$ y el intervalo abierto $(a-r,a+r)$ en verde: son los puntos a menos de $r$ de $a$, con dos flechas de largo $r$. Abajo, los dos rayos $x<a-r$ y $x>a+r$ en naranja: los puntos a más de $r$. Debajo, dos casos con números: $|x-3|<2$ da $(1,5)$ y $|2x-1|\ge3$ da $(-\infty,-1]\cup[2,\infty)$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-3))

**Ejemplo 1.5** (dos inecuaciones con valor absoluto). $|x-3|<2$ dice «a menos de 2 del 3»: por [(1.2)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-banda), $1<x<5$, el intervalo $(1,5)$.

$|2x-1|\ge3$ pide primero sacar el factor: $|2x-1|=2\,|x-\tfrac12|$, así que la condición es $|x-\tfrac12|\ge\tfrac32$, «a una distancia de al menos $\tfrac32$ del punto $\tfrac12$». Eso da $x\le-1$ o $x\ge2$: la solución es $(-\infty,-1]\cup[2,\infty)$.

> **Laboratorio interactivo: Predice el conjunto solución de |x − 3| < 2 marcándolo en la recta, y compruébalo con la distancia al 3 dibujada como un segmento**
>
> Elige una inecuación y marca tu predicción: mueve los dos extremos con los deslizadores, elige si la solución está entre ellos o fuera de ellos y si los extremos entran. «Comprobar» pinta la solución verdadera sobre la tuya. Mueve el punto de prueba $x$: el segmento que lo une con el centro es la distancia, verde si cumple la inecuación y naranja si no.
>
> Los extremos se mueven de medio en medio. El segmento del punto de prueba mide la distancia que la inecuación compara con el radio.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-3

Una inecuación con $r\le0$ es una trampa frecuente: $|x-a|<0$ no tiene solución, porque una distancia nunca es negativa, y $|x-a|<r$ con $r$ negativo tampoco. El cálculo usa estos conjuntos con un nombre propio: el intervalo $(a-\delta,a+\delta)$ es el **entorno** (*neighborhood*) de radio $\delta$ de $a$, y el conjunto $0<|x-a|<\delta$, el mismo entorno sin su centro, es el **entorno reducido** (*punctured neighborhood*). Son las piezas de la definición de límite del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html). La teoría completa del valor absoluto está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/temario.html).

## Resolver inecuaciones con la gráfica

Una inecuación $f(x)>c$ tiene una lectura inmediata en la gráfica de $f$: son los $x$ donde la curva queda **por encima** de la recta horizontal $y=c$. Del mismo modo, $f(x)>g(x)$ son los $x$ donde la gráfica de $f$ queda encima de la de $g$; esta lectura se estudia con detalle en el [capítulo 11 de Funciones](https://aaramirez.github.io/mate-funciones/11-ecuaciones-con-graficas.html).

La gráfica da la forma de la respuesta; el álgebra da los extremos exactos. Las dos se apoyan en un hecho que el [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html) demuestra con el teorema de Bolzano: un polinomio, y un cociente de polinomios, **solo cambia de signo donde se anula el numerador o el denominador**. Entre esos puntos el signo es constante, y basta probarlo en un punto de cada tramo.

**Ejemplo 1.6** (una inecuación racional con tabla de signos). Resolver $\dfrac{x-1}{x+2}\le0$. Los puntos críticos son $x=1$ (anula el numerador) y $x=-2$ (anula el denominador). Parten la recta en tres tramos. En $x=-3$ el cociente vale $\tfrac{-4}{-1}=4>0$; en $x=0$ vale $-\tfrac12<0$; en $x=2$ vale $\tfrac14>0$. La solución es el tramo del medio más los puntos donde el cociente vale cero: $(-2,1]$. El $-2$ queda fuera, porque ahí el cociente no existe.

*Diagrama: **Tabla de signos de $(x-1)/(x+2)$.** Una fila para cada factor y una para el cociente, con los tramos $(-\infty,-2)$, $(-2,1)$ y $(1,\infty)$. El factor $x-1$ es $-,-,+$; el factor $x+2$ es $-,+,+$; el cociente es $+,-,+$, con una doble barra en $-2$ (no existe) y un cero en $1$. Abajo, la solución de $\le0$ pintada en la recta: $(-2,1]$, con el $-2$ hueco y el $1$ lleno.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-4))

Un error clásico es multiplicar los dos lados por $x+2$ para «quitar el denominador»: si $x+2<0$, la desigualdad se invierte, y quien no separa los casos pierde la mitad de la solución. La tabla de signos evita el problema porque no multiplica nada.

*Diagrama: **Leer $|2x-1|\ge3$ en la gráfica.** La gráfica en forma de V de $y=|2x-1|$, con su vértice en $(\tfrac12,0)$, y la recta horizontal $y=3$. La curva queda encima de la recta a la izquierda de $x=-1$ y a la derecha de $x=2$; esos dos tramos están resaltados y proyectados sobre el eje $x$ como dos rayos con los extremos llenos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-5))

> **Laboratorio interactivo: Mueve una banda horizontal sobre la gráfica y mira qué intervalo de x cumple la inecuación**
>
> Elige una función y el tipo de inecuación: $f(x)>c$, $f(x)<c$ o la banda $|f(x)-c|<r$, que pide que la curva quede entre dos rectas. Mueve la altura $c$ y el ancho $r$: los tramos de la curva que cumplen se pintan de verde y sus $x$ aparecen sobre el eje. La lectura escribe el conjunto solución con sus intervalos.
>
> El ancho r solo cuenta en el modo banda. Los extremos de cada intervalo se calculan acercándose al cruce con la recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-1

El modo banda del laboratorio ya es la pregunta del límite: dada una franja horizontal alrededor de una altura, ¿qué $x$ mandan la curva adentro? En el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html) la franja se achica y la pregunta se vuelve una definición.

### Práctica (en la terminal): Inecuaciones en SymPy y en GeoGebra

Vas a resolver con SymPy tres inecuaciones del capítulo y a dibujarlas en GeoGebra. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `calculo`: si ya la tienes, solo activa su entorno.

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

1. Guarda este programa como `inecuaciones.py` dentro de `calculo` y ejecútalo con `python inecuaciones.py`.

```
"""Tres inecuaciones del capítulo 1 resueltas con SymPy."""
from sympy import Abs, Symbol, solve_univariate_inequality, sqrt

x = Symbol("x", real=True)
t = Symbol("t", real=True)

casos = [
    ("(x - 1)/(x + 2) <= 0", (x - 1) / (x + 2) <= 0, x),
    ("|2x - 1| >= 3", Abs(2 * x - 1) >= 3, x),
    ("120t - 30t^2 > 100", 120 * t - 30 * t**2 > 100, t),
]
for texto, desigualdad, var in casos:
    sol = solve_univariate_inequality(desigualdad, var, relational=False)
    print(f"{texto:22} ->  {sol}")

ini, fin = 2 - sqrt(6) / 3, 2 + sqrt(6) / 3
print("Sofía a más de 100 km/h entre", ini.evalf(4), "y", fin.evalf(4), "horas")
print("Duración:", (fin - ini).evalf(4), "horas")
```

2. Abre la [calculadora gráfica de GeoGebra](https://www.geogebra.org/calculator) (gratuita y sin registro) y escribe, una por línea, `f(x) = (x - 1)/(x + 2)`, `g(x) = abs(2x - 1) - 3` y `h(x) = 120x - 30x^2 - 100`. Cada inecuación quedó escrita como «función comparada con cero».
3. Para cada función, mira en qué tramos la curva queda por encima o por debajo del eje $x$ y compáralos con lo que imprimió SymPy.

**Qué observar:** SymPy responde con intervalos: `Interval.Lopen(-2, 1)` es $(-2,1]$ (abierto a la izquierda), la segunda es una unión (`Union`) de dos rayos y la tercera, un `Interval.open` entre $2-\sqrt6/3$ y $2+\sqrt6/3$, es el tramo de Sofía, que dura `1.633` horas. En GeoGebra, el intervalo de SymPy coincide con la zona donde la curva queda del lado pedido del eje: por encima para $>$ y $\ge$, por debajo para $<$ y $\le$. En $x=-2$ la primera curva salta y no toca el eje: por eso el $-2$ queda fuera.

## Aproximar una solución: tantear y acotar

Muchas ecuaciones no se pueden despejar. La ecuación

$$
x^3-2x-5=0\tag{1.3}
$$

es la que usó Isaac Newton para presentar su método de aproximación (lo publicó John Wallis en 1685), y no hay una fórmula sencilla que dé su raíz. Pero se puede **acorralar**: encerrarla en un intervalo cada vez más chico.

Sea $f(x)=x^3-2x-5$. Como $f(2)=-1<0$ y $f(3)=16>0$, la curva pasa de estar bajo el eje a estar encima entre $2$ y $3$. Que en algún punto de ese intervalo valga exactamente cero lo garantiza el teorema de Bolzano, que se demuestra en el [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html); aquí se usa la idea. Para afinar, se **tantea** con décimas: $f(2{,}0)=-1$ y $f(2{,}1)=0{,}061$, así que la raíz está en $(2{,}0;\ 2{,}1)$. Con centésimas: $f(2{,}09)\approx-0{,}0507$ y $f(2{,}10)=0{,}061$, así que está en $(2{,}09;\ 2{,}10)$. Con milésimas: $f(2{,}094)\approx-0{,}0062$ y $f(2{,}095)\approx0{,}0050$.

*Diagrama: **Tantear y acotar, como algoritmo.** Un diagrama de flujo: empezar con un intervalo $[a,b]$ donde $f(a)$ y $f(b)$ tienen signos distintos; partirlo en diez pedazos iguales; evaluar $f$ en los puntos de corte; quedarse con el pedazo donde cambia el signo; preguntar si el ancho ya es menor que la tolerancia. Si no, volver a partir; si sí, entregar el punto medio y la cota de error, la mitad del ancho.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-6))

*Diagrama: **Cuatro acercamientos a la raíz de $x^3-2x-5$.** Cuatro paneles, cada uno una ventana diez veces más angosta que la anterior: $[2,3]$, $[2{,}0;\ 2{,}1]$, $[2{,}09;\ 2{,}10]$ y $[2{,}094;\ 2{,}095]$. En cada uno, la curva cruza el eje, el pedazo con cambio de signo está resaltado y la ventana siguiente se indica con un recuadro. Debajo, la cifra que se gana en cada paso: $2$, $2{,}0$, $2{,}09$, $2{,}094$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-7))

Cada intervalo es una **cota** (*bound*) de la raíz $r$: si $r\in(a,b)$ y se responde con el punto medio $m=\tfrac{a+b}2$, el error es a lo sumo la mitad del ancho,

$$
|r-m|\le\frac{b-a}{2}.\tag{1.4}
$$

Con $(2{,}094;\ 2{,}095)$ la respuesta $2{,}0945$ tiene un error de a lo sumo $0{,}0005$. Lo notable es que esto se sabe **sin conocer $r$**: la cota sale del ancho del intervalo. Esa es la diferencia entre aproximar y adivinar.

Partir en diez gana una cifra decimal por ronda, pero pide hasta nueve evaluaciones. Partir en dos, que es la **bisección** (*bisection*), pide una sola evaluación por ronda y gana una fracción de cifra: después de $n$ mitades el ancho es $\tfrac{b-a}{2^n}$, y como $2^{10}=1024\approx10^3$, diez mitades dan unas tres cifras. El [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html) la convierte en un algoritmo con su demostración; el [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html) presenta el método de Newton, que gana muchas cifras por paso.

> **Laboratorio interactivo: Acorta el intervalo que encierra la raíz de x³ − 2x − 5 y cuenta las cifras correctas en cada paso**
>
> Empieza en $[2,3]$. Cada clic en «Partir en dos» se queda con la mitad donde cambia el signo; «Partir en diez» se queda con la décima parte. La ventana se acerca sola al intervalo actual. La tabla anota, en cada paso, el intervalo, su ancho, las cifras que la cota garantiza y las cifras que son correctas de verdad.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-2

En el laboratorio se ve algo que conviene decir en voz alta: a veces el punto medio acierta más cifras de las que la cota garantiza, por suerte. La cota es una promesa pesimista y segura; la cifra correcta es un dato que solo se sabe si se conoce la respuesta.

## Error absoluto, error relativo y cifras significativas

Un error de 1 km en los 320 km del viaje de Sofía es poco; un error de 1 km en la distancia a la panadería de la esquina es enorme. El tamaño de un error solo tiene sentido comparado con el tamaño de lo que se mide.

**Definición 1.7** (error absoluto y relativo). Si $p^*$ es una aproximación de $p$, el **error absoluto** (*absolute error*) es $|p-p^*|$ y, si $p\ne0$, el **error relativo** (*relative error*) es $\dfrac{|p-p^*|}{|p|}$, que a menudo se da en porcentaje.

Un ejemplo: si el odómetro marca 321 km y Sofía recorrió 320, el error absoluto es 1 km y el relativo, $\tfrac1{320}\approx0{,}0031$, un $0{,}31\,\%$. Una cinta que mide $2{,}01$ m en una pared de 2 m tiene un error absoluto cien mil veces más chico, $0{,}01$ m, pero un relativo mayor, $0{,}5\,\%$. Un contraejemplo de que el relativo siempre sirve: si $p=0$, no está definido, y si $p$ es muy chico, cualquier error lo hace explotar; por eso cerca de cero se usa el absoluto.

*Diagrama: **El mismo error, dos tamaños.** Arriba, dos reglas: la de 320 km con la marca del odómetro 1 km más allá, y la de 2 m con la marca de la cinta 1 cm más allá. Abajo, dos barras de error relativo en una misma escala: $0{,}31\,\%$ y $0{,}5\,\%$. El error absoluto del viaje es cien mil veces mayor y, aun así, el relativo es menor.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-8))

Las **cifras significativas** (*significant figures*) dicen cuántos dígitos de una aproximación son de fiar. Se usa la definición de los textos de análisis numérico, como el de Burden y Faires:

**Definición 1.8** (cifras significativas). $p^*$ aproxima a $p\ne0$ con $t$ **cifras significativas** si $t$ es el mayor entero no negativo tal que

$$
\frac{|p-p^*|}{|p|}\le5\cdot10^{-t}.
$$

$p^*$ tiene $k$ **decimales correctos** si $|p-p^*|\le0{,}5\cdot10^{-k}$.

Con $\pi\approx3{,}14$: el error absoluto es $0{,}00159$ y el relativo $0{,}000507$. Como $0{,}000507\le0{,}005$ pero $0{,}000507>0{,}0005$, son 3 cifras significativas, y como $0{,}00159\le0{,}005$, 2 decimales correctos. Con $\pi\approx\tfrac{22}{7}=3{,}142857\ldots$ el relativo es $0{,}000402\le0{,}0005$: la definición le da 4 cifras significativas, aunque solo coincidan $3{,}14$. Las definiciones miden el tamaño del error, no cuántos dígitos se copian: $2{,}9999$ aproxima a $3$ con 5 cifras sin compartir ninguna.

> **Laboratorio interactivo: Calculadora de errores: escribe un valor exacto y uno aproximado y mira, paso a paso, el error absoluto, el relativo y las cifras significativas**
>
> Escribe el valor exacto (un número o una expresión como `pi`, `e`, `sqrt(2)` o `22/7`) y la aproximación. La calculadora muestra el error absoluto, el relativo y su porcentaje, y compara el relativo con la escalera $5\cdot10^{-t}$ para hallar las cifras significativas. La recta de arriba se acerca hasta que se ven los dos valores separados.
>
> Se aceptan números con coma o punto, + − * / ^, paréntesis, pi, e y sqrt(…).
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-4

Las computadoras viven de esto. Un número de **coma flotante** (*floating point*) de doble precisión, el tipo `float` de Python y el normal de NumPy, guarda 53 cifras binarias, unas 15 o 16 decimales: cada operación se redondea con un error relativo de a lo sumo $2^{-53}\approx1{,}1\cdot10^{-16}$, según la norma **IEEE 754** (del *Institute of Electrical and Electronics Engineers*, la asociación de ingenieros que la publica), la que siguen casi todos los procesadores. Por eso en Python `0.1 + 0.2` da `0.30000000000000004`: ni $0{,}1$ ni $0{,}2$ tienen una escritura binaria finita, y lo que se suma son sus aproximaciones. El error relativo es diminuto, pero comparar con `==` falla; se compara con una tolerancia, como hace `math.isclose`.

## La desigualdad triangular, la herramienta de todo el curso

Ir de una casa a otra pasando por una tercera nunca es más corto que ir directo. En la recta, esa obviedad se escribe con valores absolutos, y casi todas las demostraciones de los capítulos que siguen la usan al menos una vez.

**Teorema 1.9** (desigualdad triangular). Para todos los reales $a$ y $b$,

$$
|a+b|\le|a|+|b|,\tag{1.5}
$$

con igualdad si y solo si $a$ y $b$ no tienen signos opuestos, es decir, si $ab\ge0$.

La idea: sumar dos números del mismo signo acumula su tamaño; si tienen signos opuestos, uno descuenta al otro.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-triangular).** Por la propiedad $-|x|\le x\le|x|$, se tiene $-|a|\le a\le|a|$ y $-|b|\le b\le|b|$. Sumando, $-(|a|+|b|)\le a+b\le|a|+|b|$, que por el [Teorema 1.4](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-abs-intervalo) (con $\le$ en lugar de $<$, la misma cuenta) es $|a+b|\le|a|+|b|$. Para la igualdad: si $ab\ge0$, los dos son $\ge0$ o los dos $\le0$, y en ambos casos $|a+b|=|a|+|b|$ se comprueba directo. Si $ab<0$, digamos $a>0>b$, entonces $a+b<a=|a|$ y $-(a+b)<-b=|b|$, así que $|a+b|<\max(|a|,|b|)\le|a|+|b|$ y la desigualdad es estricta.

∎

*Diagrama: **Por qué se llama triangular.** A la izquierda, en la recta: dos flechas $a$ y $b$ del mismo sentido que se ponen una tras otra, con $|a+b|=|a|+|b|$; y dos de sentido opuesto, donde la segunda retrocede y $|a+b|<|a|+|b|$. A la derecha, en el plano: un triángulo con lados $\vec a$, $\vec b$ y $\vec a+\vec b$, donde un lado nunca es más largo que la suma de los otros dos.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-9))

Dos consecuencias se usan tanto como el teorema.

**Corolario 1.10** (formas de la desigualdad triangular). Para todos los reales $a$, $b$ y $c$: (i) $|a-c|\le|a-b|+|b-c|$, y (ii) $\big||a|-|b|\big|\le|a-b|$.

**Demostración · [Corolario 1.10](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#c01-triangular-cor).** (i) Se aplica [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular) a $a-c=(a-b)+(b-c)$. (ii) Por [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular), $|a|=|(a-b)+b|\le|a-b|+|b|$, así que $|a|-|b|\le|a-b|$. Cambiando los papeles, $|b|-|a|\le|b-a|=|a-b|$. Las dos juntas dicen que $|a|-|b|$ está entre $-|a-b|$ y $|a-b|$, que es (ii).

∎

La forma (i) es la del triángulo: la distancia de $a$ a $c$ no supera el rodeo por $b$. La forma (ii) dice que los números cercanos tienen valores absolutos cercanos.

> **Laboratorio interactivo: Arrastra los puntos a y b en la recta y compara |a + b| con |a| + |b|: mira cuándo la desigualdad triangular se vuelve igualdad**
>
> Arrastra $a$ y $b$ sobre la recta o usa los deslizadores. Debajo, las dos flechas se ponen una tras otra y se comparan dos barras: $|a+b|$ y $|a|+|b|$. La lectura dice cuánto se pierde en el rodeo y avisa cuándo hay igualdad. Con la casilla, compara también $\big||a|-|b|\big|$ con $|a-b|$.
>
> Arrastra los puntos a (azul) y b (naranja) sobre la recta de arriba, o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-lab-5

En el cálculo la desigualdad triangular trabaja de dos maneras. La primera es **repartir un error**: si $|x-a|<\tfrac\varepsilon2$ y $|y-b|<\tfrac\varepsilon2$, entonces

$$
|(x+y)-(a+b)|\le|x-a|+|y-b|<\tfrac\varepsilon2+\tfrac\varepsilon2=\varepsilon .\tag{1.6}
$$

Es el error de una suma: si cada sumando se aproxima con error menor que la mitad de la tolerancia, la suma queda dentro de la tolerancia. La regla del límite de una suma, en el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html), es exactamente esta cuenta.

La segunda es **acotar un factor**. Si $|x-2|<1$, entonces $|x+2|=|(x-2)+4|\le|x-2|+4<5$, y por eso

$$
|x^2-4|=|x-2|\,|x+2|<5\,|x-2|.\tag{1.7}
$$

La diferencia $|x^2-4|$, que es complicada, queda controlada por $|x-2|$, que es simple. Con esta cuenta se demuestra en el [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html) que $x^2$ se acerca a $4$ cuando $x$ se acerca a $2$.

*Diagrama: **Las desigualdades de este capítulo en el resto del curso.** En el centro, $|x-a|<\delta$ y la desigualdad triangular. Flechas hacia los capítulos que las usan: límites (la definición $\varepsilon$-$\delta$ y la suma de límites), continuidad (la bisección y su cota de error), derivada (el error de la recta tangente), Taylor (la cota del resto), integral (sumas superiores e inferiores que encierran el área) e impropias (la comparación con una cota).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#01-diagrama-10))

> **En la práctica.** **Tolerancias en el código.** Las desigualdades de este capítulo están en todo programa que calcula. `math.isclose(a, b, rel_tol=1e-9)` de Python y `numpy.allclose` comparan dos números con un error relativo y uno absoluto, porque `==` falla con coma flotante. Las pruebas automáticas hacen lo mismo con `pytest.approx`. Los métodos numéricos de SciPy, como `scipy.optimize.brentq`, que encierra una raíz como en este capítulo, se detienen cuando el intervalo es más chico que una tolerancia `xtol`. El GPS del carro de Sofía da su posición con un margen de error de algunos metros, y los planos de fabricación escriben las medidas como «nominal ± tolerancia».

## Ejercicios

**Ejercicio 1.1** ★☆☆. Resuelve $|x+2|<5$ y escribe la solución como intervalo. ¿Qué distancia describe?

**Pista.** $|x+2|=|x-(-2)|$ es la distancia de $x$ a $-2$.

**Solución.** Por [(1.2)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-banda) con $a=-2$ y $r=5$: $-7<x<3$, el intervalo $(-7,3)$. Son los puntos a menos de 5 del $-2$.

**Ejercicio 1.2** ★☆☆. Calcula el error absoluto, el relativo y las cifras significativas de la aproximación $\sqrt2\approx1{,}41$. Usa $\sqrt2=1{,}41421356\ldots$

**Pista.** Compara el relativo con $5\cdot10^{-2}$, $5\cdot10^{-3}$ y $5\cdot10^{-4}$.

**Solución.** Error absoluto: $0{,}00421$. Relativo: $\tfrac{0{,}00421}{1{,}414}\approx0{,}00298$. Como $0{,}00298\le0{,}005$ pero $>0{,}0005$, son 3 cifras significativas.

**Ejercicio 1.3** ★★☆. Resuelve (a) $x^2-5x+6\le0$ y (b) $\dfrac{x+1}{x-3}>0$.

**Pista.** Factoriza (a) y haz una tabla de signos en los dos casos.

**Solución.** (a) $x^2-5x+6=(x-2)(x-3)$, negativo entre las raíces y cero en ellas: $[2,3]$. (b) Los puntos críticos son $-1$ y $3$; el cociente es positivo en $(-\infty,-1)$ y en $(3,\infty)$ y negativo entre ellos. La solución es $(-\infty,-1)\cup(3,\infty)$.

**Ejercicio 1.4** ★★☆. ¿Durante qué parte del viaje iba Sofía a 90 km/h o más? ¿Cuánto tiempo fue?

**Pista.** Plantea $120t-30t^2\ge90$ y divide por $-30$ con cuidado.

**Solución.** $120t-30t^2\ge90\iff t^2-4t+3\le0\iff(t-1)(t-3)\le0\iff t\in[1,3]$. Fueron dos horas, de la primera a la tercera.

**Ejercicio 1.5** ★★☆. Resuelve $|x-1|+|x+1|<4$. Interpreta el resultado con distancias.

**Pista.** $|x-1|+|x+1|$ es la suma de las distancias de $x$ a $1$ y a $-1$. Separa los casos $x\le-1$, $-1<x<1$ y $x\ge1$.

**Solución.** Si $x\ge1$: $2x<4$, es decir $x<2$. Si $-1<x<1$: la suma vale $2<4$ siempre. Si $x\le-1$: $-2x<4$, es decir $x>-2$. La solución es $(-2,2)$: los puntos cuya distancia total a $-1$ y $1$ es menor que 4.

**Ejercicio 1.6** ★★☆. La ecuación $x^3+x-1=0$ tiene una raíz en $[0,1]$. Encuéntrala en un intervalo de ancho $0{,}01$ y da una aproximación con su cota de error.

**Pista.** Evalúa en $0{,}6$, $0{,}7$ y luego en $0{,}68$ y $0{,}69$.

**Solución.** $f(0{,}6)=-0{,}184$ y $f(0{,}7)=0{,}043$: la raíz está en $(0{,}6;\ 0{,}7)$. $f(0{,}68)\approx-0{,}0056$ y $f(0{,}69)\approx0{,}0185$: está en $(0{,}68;\ 0{,}69)$. La aproximación $0{,}685$ tiene un error de a lo sumo $0{,}005$ por [(1.4)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-cota-medio). (La raíz es $0{,}6823\ldots$)

**Ejercicio 1.7** ★★★. Demuestra que si $|x-3|<1$, entonces $|x^2-9|<7\,|x-3|$. Deduce que si $|x-3|<\min\!\big(1,\tfrac{\varepsilon}{7}\big)$, entonces $|x^2-9|<\varepsilon$.

**Pista.** Imita [(1.7)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-acotar-factor): escribe $x+3=(x-3)+6$.

**Solución.** $|x+3|=|(x-3)+6|\le|x-3|+6<7$, así que $|x^2-9|=|x-3|\,|x+3|<7\,|x-3|$. Si además $|x-3|<\tfrac\varepsilon7$, entonces $|x^2-9|<7\cdot\tfrac\varepsilon7=\varepsilon$. Este es el modelo de las demostraciones de límites del [capítulo 2](https://aaramirez.github.io/mate-calculo/02-limites.html).

**Ejercicio 1.8** ★★★. Demuestra que $|a_1+a_2+\dots+a_n|\le|a_1|+|a_2|+\dots+|a_n|$ para todo $n\ge1$.

**Pista.** Inducción: escribe $a_1+\dots+a_{n+1}=(a_1+\dots+a_n)+a_{n+1}$ y usa [(1.5)](https://aaramirez.github.io/mate-calculo/01-inecuaciones-y-aproximaciones.html#eq:c01-triangular).

**Solución.** Para $n=1$ es una igualdad. Si vale para $n$, entonces $|a_1+\dots+a_{n+1}|\le|a_1+\dots+a_n|+|a_{n+1}|\le|a_1|+\dots+|a_n|+|a_{n+1}|$, por la desigualdad triangular y luego la hipótesis. Así el error de una suma de $n$ aproximaciones no supera la suma de los errores.

**Ejercicio 1.9** ★★★. Con la bisección, empezando en un intervalo de ancho 1, ¿cuántas mitades hacen falta para que el punto medio tenga un error garantizado menor que $10^{-6}$?

**Pista.** Después de $n$ mitades el ancho es $2^{-n}$ y la cota del punto medio es la mitad del ancho.

**Solución.** Se pide $2^{-n}/2=2^{-(n+1)}<10^{-6}$, es decir $2^{n+1}>10^6$. Como $2^{19}=524\,288<10^6<1\,048\,576=2^{20}$, hace falta $n+1\ge20$: 19 mitades.

## Con la IA

### Prompt para la IA: Revisa mi tabla de signos

```
Te voy a dar una inecuación racional y mi tabla de signos, tramo por tramo. Revisa cada signo, dime si olvidé algún punto crítico (un cero del denominador cuenta) y si decidí bien qué extremos entran en la solución. No me des la respuesta completa: señala solo el primer error y espera mi corrección.
```

### Prompt para la IA: Practica con la desigualdad triangular

```
Dame cinco desigualdades del tipo «si $|x-a|<1$ entonces $|p(x)-p(a)|<C\,|x-a|$», con $p$ un polinomio de grado 2 o 3, para que yo encuentre una constante $C$ válida usando la desigualdad triangular. Cuando responda, comprueba mi $C$ y dime si se podía obtener una más chica.
```

## La idea clave

Acotar un error es decir cuán cerca estás sin saber exactamente dónde estás. Una inecuación se resuelve buscando dónde cambia el signo, y $|x-a|<r$ es el intervalo de los puntos a menos de $r$ de $a$. Una raíz que no se puede despejar se encierra en intervalos cada vez más chicos, y la mitad del ancho es una cota garantizada del error. El error relativo compara el error con el tamaño de lo que se mide, y la desigualdad triangular permite repartir una tolerancia entre varias partes: con ella empiezan los límites.

## Pruébate

### Pruébate

- **¿Por qué se invierte la desigualdad al multiplicar por $-1$?**
  Respuesta: Porque multiplicar por $-1$ refleja la recta en el cero: lo que estaba a la izquierda pasa a la derecha.
- **¿Qué conjunto es $|x-a|<r$, con $r>0$?**
  Respuesta: El intervalo abierto $(a-r,a+r)$: los puntos a menos de $r$ de $a$.
- **¿Por qué se excluye $-2$ en la solución de $\frac{x-1}{x+2}\le0$?**
  Respuesta: Porque ahí el denominador se anula y el cociente no existe.
- **Si la raíz está en $(2{,}094;\ 2{,}095)$, ¿qué error tiene $2{,}0945$?**
  Respuesta: A lo sumo $0{,}0005$, la mitad del ancho.
- **¿Cuándo conviene el error relativo y cuándo el absoluto?**
  Respuesta: El relativo, para comparar errores de cantidades de tamaños distintos; el absoluto, cerca de cero, donde el relativo no existe o explota.
- **¿Cuándo vale la igualdad $|a+b|=|a|+|b|$?**
  Respuesta: Cuando $a$ y $b$ no tienen signos opuestos ($ab\ge0$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo guarda la norma IEEE 754 un número de doble precisión en 64 bits, y qué son el signo, el exponente y la mantisa?
   Pista: busca «IEEE 754 double precision format».
2. ¿Qué es el épsilon de la máquina y por qué en Python vale `2.220446049250313e-16`?
   Pista: busca «machine epsilon» y `sys.float_info`.
3. ¿Qué es la desigualdad de las medias aritmética y geométrica, y cómo se demuestra con un cuadrado?
   Pista: busca «AM-GM inequality proof».
4. ¿Por qué el método de Newton converge tan rápido y qué quiere decir «convergencia cuadrática»?
   Pista: busca «Newton's method quadratic convergence».
5. ¿Qué es una norma en un espacio de vectores y por qué se le exige la desigualdad triangular?
   Pista: busca «norm vector space triangle inequality».

## Para saber más

### Para saber más

- [SymPy: resolver inecuaciones](https://docs.sympy.org/latest/modules/solvers/inequalities.html) · la documentación de solve_univariate_inequality, en inglés
- [Python: aritmética de coma flotante](https://docs.python.org/3/tutorial/floatingpoint.html) · por qué 0.1 + 0.2 no da 0.3, en inglés
- [GeoGebra, calculadora gráfica](https://www.geogebra.org/calculator) · para dibujar inecuaciones y mirar sus soluciones, gratuita
- [Triangle inequality](https://en.wikipedia.org/wiki/Triangle_inequality) · la desigualdad triangular en la recta, el plano y los espacios métricos, en inglés
- [Approximation error](https://en.wikipedia.org/wiki/Approximation_error) · error absoluto y relativo con ejemplos, en inglés
- [OpenStax, Calculus Volume 1](https://openstax.org/details/books/calculus-volume-1) · libro libre de cálculo con un repaso de desigualdades y valor absoluto, en inglés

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

---

# La integral definida de Riemann

*El velocímetro dice qué tan rápido vas; el odómetro dice cuánto llevas recorrido. Si la velocidad cambiara a saltos, bastaría multiplicar cada velocidad por su tiempo y sumar. Como cambia a cada instante, hay que cortar el viaje en pedazos cada vez más finos y mirar a qué número se acercan las sumas. Ese número es la integral de Riemann. Este capítulo la define con sumas superiores e inferiores, la interpreta como área con signo, demuestra sus propiedades y el teorema del valor medio, y dice qué funciones se dejan integrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-calculo/08-integral-definida.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El odómetro: sumar velocidad por tiempo

Si Sofía manejara siempre a 80 km/h, en 4 horas recorrería $80\cdot4=320$ km: distancia es velocidad por tiempo. Pero no maneja así. Sale de Valle Alto en reposo, acelera hasta 120 km/h a las 2 horas y frena hasta detenerse en Puerto Azul a las 4. Su velocidad es

$$
v(t)=120t-30t^2\quad\text{km/h},\qquad0\le t\le4,
$$

la derivada de su posición $s(t)=60t^2-10t^3$ ([capítulo 4](https://aaramirez.github.io/mate-calculo/04-derivada.html)). ¿Cuánto marca el odómetro al llegar, si solo se conoce $v$?

> **Imagínalo así.** Imagina que vas de copiloto, sin odómetro, y solo puedes mirar el velocímetro de vez en cuando. Cada hora anotas la velocidad y supones que se mantuvo igual toda esa hora: velocidad por una hora da kilómetros, y sumas. El resultado no es exacto, porque la aguja se movió entre dos miradas. Si miras cada media hora, cada minuto, cada segundo, la suposición se equivoca cada vez menos. La integral es lo que dirían tus anotaciones si pudieras mirar en todos los instantes.

Con miradas cada hora, al empezar cada hora el velocímetro marca $v(0)=0$, $v(1)=90$, $v(2)=120$ y $v(3)=90$. La estimación es

$$
0\cdot1+90\cdot1+120\cdot1+90\cdot1=300\ \text{km}.
$$

Cada media hora la cuenta da $315$ km; cada cuarto de hora, $318{,}75$ km. Las sumas se estabilizan cerca de $320$, la distancia real $s(4)-s(0)$. Cada sumando, velocidad por tiempo, es el área de un rectángulo bajo la gráfica de $v$: la suma de áreas se acerca al **área bajo la curva**.

*Diagrama: **El odómetro como suma.** La velocidad de Sofía (azul) con cuatro rectángulos de una hora; la altura de cada uno es lo que marcaba el velocímetro al empezar esa hora (puntos naranjas). A la derecha, la cuenta: $300$ km con lecturas cada hora, $315$ cada media hora, $318{,}75$ cada cuarto y $320$ en el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-1))

Un odómetro real también suma. El mecánico cuenta vueltas de la rueda (cada vuelta, un perímetro de llanta); el de un **GPS** (*Global Positioning System*, sistema de posicionamiento global) o el de una aplicación de entrenamiento suma, una vez por segundo, la velocidad medida por el tiempo transcurrido, o la distancia entre dos posiciones seguidas. Los dos son sumas de Riemann con una partición muy fina. El velocímetro lee la derivada; el odómetro, la integral.

## Particiones y sumas de Riemann

Para hablar de cualquier función y no solo de la velocidad de Sofía, hacen falta nombres para los cortes, los anchos y los puntos donde se mira.

**Definición 8.1** (partición y suma de Riemann). Sea $[a,b]$ un intervalo cerrado.

- Una **partición** (*partition*) de $[a,b]$ es un conjunto finito $P=\{x_0<x_1<\dots<x_n\}$ con $x_0=a$ y $x_n=b$. Corta $[a,b]$ en $n$ **subintervalos** $[x_{i-1},x_i]$ de ancho $\Delta x_i=x_i-x_{i-1}$.
- La **norma** (*mesh*) de $P$ es el ancho mayor, $\|P\|=\max_i\Delta x_i$.
- Una elección de **puntos de muestra** (*sample points* o *tags*) es una lista $T=(t_1,\dots,t_n)$ con $t_i\in[x_{i-1},x_i]$.
- Si $f$ está definida en $[a,b]$, la **suma de Riemann** (*Riemann sum*) es

$$
S(f,P,T)=\sum_{i=1}^{n}f(t_i)\,\Delta x_i .\tag{8.1}
$$

Si los cortes son iguales, la partición es **regular** (*uniform*): $\Delta x_i=(b-a)/n$ y $x_i=a+i\,(b-a)/n$. Tres elecciones de puntos tienen nombre propio: el **extremo izquierdo** $t_i=x_{i-1}$, el **derecho** $t_i=x_i$ y el **punto medio** $t_i=(x_{i-1}+x_i)/2$.

*Diagrama: **Las piezas de una suma de Riemann.** Arriba, cinco rectángulos de anchos distintos; la altura de cada uno es el valor de $f$ en su punto de muestra $t_i$ (naranja). Abajo, la partición sobre la recta: los cortes $x_0=a,\dots,x_5=b$, los puntos $t_i$ y el ancho mayor, que es la norma. A la derecha, las definiciones.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-2))

**Ejemplo 8.2** (x² en [0, 1] con cinco rectángulos). Con $f(x)=x^2$, $[0,1]$ y la partición regular de $n=5$ ($\Delta x=0{,}2$):

- izquierda: $0{,}2\,(0+0{,}04+0{,}16+0{,}36+0{,}64)=0{,}24$;
- derecha: $0{,}2\,(0{,}04+0{,}16+0{,}36+0{,}64+1)=0{,}44$;
- punto medio: $0{,}2\,(0{,}01+0{,}09+0{,}25+0{,}49+0{,}81)=0{,}33$.

El área verdadera, como se verá, es $1/3=0{,}3333\ldots$ Como $x^2$ crece, la izquierda subestima y la derecha sobrestima; el punto medio compensa en cada rectángulo lo que pierde de un lado con lo que gana del otro.

*Diagrama: **Izquierda, derecha y punto medio.** La misma parábola $x^2$ en $[0,1]$ con cinco rectángulos y tres elecciones de altura. Debajo de cada panel, la suma y su error respecto de $1/3$: $-0{,}093$, $+0{,}107$ y $-0{,}003$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-3))

La palabra viene de Bernhard Riemann, que en 1854 definió la integral de esta forma, sin pedirle a la función más que estar acotada, en su trabajo de habilitación sobre series trigonométricas (publicado en 1868). Antes, la integral era «el área» o «la operación inversa de derivar»; Riemann la volvió un límite de sumas, como la derivada es un límite de cocientes.

> **Laboratorio interactivo: Elige el punto de cada rectángulo (izquierda, derecha, medio) y compara qué tan rápido converge**
>
> Elige la función, el punto de muestra y el número de rectángulos $n$. Arriba, los rectángulos con sus puntos de muestra; abajo, el error de las tres reglas contra $n$, con los dos ejes en escala logarítmica, y una línea naranja en tu $n$. La lectura da la suma y el error de cada regla, y los productos «error × $n$» y «error × $n^2$»: el que se estabiliza dice a qué ritmo baja el error.
>
> Abajo, los dos ejes son logarítmicos: una recta de pendiente −1 es un error que baja como 1/n; una de pendiente −2, como 1/n². Multiplica n por 10 y mira cuántos ceros gana cada regla.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-2

### Práctica (en la terminal): Con NumPy y SymPy: sumas de Riemann de ∫₀¹ x² dx

Vas a calcular sumas de Riemann con $n=10$, $100$ y $1000$ rectángulos y a compararlas con el valor exacto que da `sympy.integrate` y con `scipy.integrate.quad`. Usa la carpeta `calculo` del curso; si todavía no la tienes, créala así:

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

1. Guarda este programa como `riemann.py` dentro de `calculo`.

```
"""Sumas de Riemann de la integral de x^2 entre 0 y 1, comparadas con SymPy y con quad.

Uso: python riemann.py
"""
import numpy as np
import sympy as sp
from scipy.integrate import quad

x = sp.symbols("x")
exacta = sp.integrate(x**2, (x, 0, 1))
print("SymPy:", exacta)
I = float(exacta)

f = lambda t: t**2
print(f"{'n':>6} {'izquierda':>12} {'err izq':>10} {'punto medio':>12} {'err medio':>10}")
for n in (10, 100, 1000):
    h = 1 / n
    xs = np.arange(n) * h          # extremos izquierdos
    izq = np.sum(f(xs)) * h
    med = np.sum(f(xs + h / 2)) * h
    print(f"{n:>6} {izq:>12.8f} {izq - I:>10.1e} {med:>12.8f} {med - I:>10.1e}")

valor, error = quad(f, 0, 1)
print(f"quad: {valor:.15f}  (error estimado {error:.1e})")

v = lambda t: 120 * t - 30 * t**2
print("Sofía, quad de v entre 0 y 4:", round(quad(v, 0, 4)[0], 10), "km")
```

2. Córrelo:

```
# Windows
python riemann.py

# macOS y Linux
python3 riemann.py
```

En esta máquina, la salida fue:

```
SymPy: 1/3
     n    izquierda    err izq  punto medio  err medio
    10   0.28500000   -4.8e-02   0.33250000   -8.3e-04
   100   0.32835000   -5.0e-03   0.33332500   -8.3e-06
  1000   0.33283350   -5.0e-04   0.33333325   -8.3e-08
quad: 0.333333333333333  (error estimado 3.7e-15)
Sofía, quad de v entre 0 y 4: 320.0 km
```

**Qué observar:** con la suma izquierda, multiplicar $n$ por 10 divide el error por 10: baja como $1/n$. Con el punto medio lo divide por 100: baja como $1/n^2$, y con $n=10$ ya es mejor que la izquierda con $n=1000$. `quad` da el valor con 15 cifras y además estima su propio error. La última línea confirma los 320 km de Sofía.

## Sumas superiores e inferiores

Una suma de Riemann depende de dónde se mire en cada trozo. Para no depender de esa elección, se toma en cada trozo la altura más alta posible y la más baja posible: las sumas que resultan encierran a todas las demás.

**Definición 8.3** (sumas inferior y superior). Sea $f$ **acotada** en $[a,b]$ y $P=\{x_0<\dots<x_n\}$ una partición. En cada subintervalo se toman

$$
m_i=\inf_{[x_{i-1},x_i]}f,\qquad M_i=\sup_{[x_{i-1},x_i]}f,
$$

y se definen la **suma inferior** $L(f,P)=\sum m_i\,\Delta x_i$ y la **suma superior** $U(f,P)=\sum M_i\,\Delta x_i$ (*lower and upper Darboux sums*, por Gaston Darboux, que las usó en 1875).

El ínfimo y el supremo existen porque $f$ está acotada; son el «más bajo» y el «más alto» de cada trozo aunque la función no los alcance (el supremo está en el [capítulo 7 de Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html)). Como $m_i\le f(t_i)\le M_i$ para cualquier punto de muestra,

$$
L(f,P)\le S(f,P,T)\le U(f,P)\quad\text{para toda elección }T .\tag{8.2}
$$

**Ejemplo 8.4** (lo que puede asegurar el copiloto). Con la velocidad de Sofía y la partición en horas: $v$ crece en $[0,2]$ y decrece en $[2,4]$, así que en $[0,1]$ el mínimo es $v(0)=0$ y el máximo $v(1)=90$; en $[1,2]$, $90$ y $120$; en $[2,3]$, $90$ y $120$; en $[3,4]$, $0$ y $90$. Entonces $L=180$ y $U=420$ km. Con lecturas cada hora, lo único **seguro** es que Sofía recorrió entre 180 y 420 km. Con cortes cada media hora, entre 255 y 375; con 100 cortes, entre $315{,}17$ y $324{,}77$.

*Diagrama: **Sumas inferior y superior para Sofía.** En cada hora, el rectángulo verde llega al valor más bajo de $v$ y el rosa al más alto. Los verdes suman $L=180$; los rosas, $U=420$. A la derecha, la tabla para $n=4$, $8$, $16$ y $100$: la diferencia $U-L$ se reduce a la mitad cada vez que $n$ se duplica, y las dos sumas encierran siempre el 320.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-4))

Agregar cortes nunca empeora el encierro.

**Lema 8.5** (refinar no empeora). Si $P\subseteq P'$ (se dice que $P'$ **refina** a $P$, *refinement*), entonces

$$
L(f,P)\le L(f,P')\le U(f,P')\le U(f,P).
$$

**Demostración · [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar).** Basta probarlo cuando $P'$ tiene un punto más, $y$, dentro de un subintervalo $[x_{i-1},x_i]$ de $P$; con más puntos se repite. Sean $m'=\inf_{[x_{i-1},y]}f$ y $m''=\inf_{[y,x_i]}f$. Cada uno es el ínfimo sobre un conjunto más chico que $[x_{i-1},x_i]$, así que $m'\ge m_i$ y $m''\ge m_i$. En $L(f,P')$ el término $m_i(x_i-x_{i-1})$ se reemplaza por

$$
m'(y-x_{i-1})+m''(x_i-y)\ge m_i(y-x_{i-1})+m_i(x_i-y)=m_i(x_i-x_{i-1}),
$$

y los demás términos no cambian: $L(f,P')\ge L(f,P)$. Con supremos, las desigualdades se invierten y $U(f,P')\le U(f,P)$. La del medio vale porque $m\le M$ en cada trozo.

∎

*Diagrama: **Refinar en un dibujo.** A la izquierda, un solo trozo con su rectángulo alto (rosa) y bajo (verde). A la derecha, el mismo trozo con un punto $y$ agregado: en la parte izquierda el mínimo es más alto que antes (la franja verde oscura es lo que gana $L$) y el máximo más bajo (la franja punteada es lo que pierde $U$).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-5))

**Corolario 8.6** (toda inferior está debajo de toda superior). Para dos particiones cualesquiera $P$ y $Q$ de $[a,b]$, $L(f,P)\le U(f,Q)$.

**Demostración · [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U).** $P\cup Q$ refina a las dos. Por el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar), $L(f,P)\le L(f,P\cup Q)\le U(f,P\cup Q)\le U(f,Q)$.

∎

> **Laboratorio interactivo: Refina la partición y mira cómo las sumas superior e inferior encierran el área**
>
> Elige la función y el número de trozos $n$, o duplica $n$ con el botón. Los rectángulos verdes llegan al valor más bajo de cada trozo y los rosas al más alto; la franja rosa que sobresale de los verdes es $U-L$. La lectura da $L$, $U$, el valor de la integral entre ellas y, si $n$ es par, cuánto subió $L$ y cuánto bajó $U$ respecto de la partición con la mitad de trozos.
>
> Duplica n varias veces y mira la franja rosa adelgazar: la suma inferior sube, la superior baja, y las dos aprietan el área.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-1

### Práctica (en el navegador): Sumas inferior y superior en GeoGebra

Vas a dibujar la velocidad de Sofía con sus sumas inferior y superior y un deslizador para refinar la partición. Abre la [calculadora gráfica de GeoGebra](https://www.geogebra.org/graphing) (gratuita, sin registro) y escribe cada línea en la barra de entrada:

```
v(x) = 120x - 30x^2
n = 4
L = LowerSum(v, 0, 4, n)
U = UpperSum(v, 0, 4, n)
M = RectangleSum(v, 0, 4, n, 0.5)
I = Integral(v, 0, 4)
```

1. La línea `n = 4` crea un deslizador; ajusta su rango de 1 a 100 con incremento 1.
2. Mueve $n$ y anota $L$, $U$ y $U-L$ para $n=4$, $8$, $16$ y $32$. Si tu GeoGebra está en español, también acepta `SumaInferior`, `SumaSuperior` y `SumaRectángulos`.

**Qué observar:** con $n=4$ GeoGebra da $L=180$ y $U=420$, como el ejemplo del texto. Al duplicar $n$, $U-L$ se reduce a la mitad, y $I=320$ queda siempre entre las dos. `M`, la suma con punto medio, está mucho más cerca de 320 que $L$ y $U$ con el mismo $n$.

## La integral de Riemann y el área con signo

Por el [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U), todas las sumas inferiores están a la izquierda de todas las superiores en la recta. Si entre ellas queda un solo número, ese número es la integral.

**Definición 8.7** (integral de Riemann). Sea $f$ acotada en $[a,b]$. La **integral inferior** es $\underline{\int}f=\sup_PL(f,P)$ y la **superior** es $\overline{\int}f=\inf_PU(f,P)$; por el [Corolario 8.6](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-L-menor-U), $\underline{\int}f\le\overline{\int}f$. Si son iguales, $f$ es **integrable Riemann** (*Riemann integrable*) en $[a,b]$, y ese valor común es su **integral definida** (*definite integral*):

$$
\int_a^bf(x)\,dx .
$$

La notación es de Leibniz: $\int$ es una S alargada, de *summa*, y $dx$ recuerda el ancho $\Delta x$ de los rectángulos. La letra $x$ es **muda** (*dummy variable*): $\int_0^1x^2\,dx=\int_0^1t^2\,dt$. Por convención, $\int_a^af=0$ y $\int_b^af=-\int_a^bf$.

Calcular un supremo de infinitas sumas no es práctico; el criterio siguiente lo evita.

**Teorema 8.8** (criterio de integrabilidad de Riemann). Una función acotada $f$ es integrable en $[a,b]$ si y solo si para cada $\varepsilon>0$ existe una partición $P$ con

$$
U(f,P)-L(f,P)<\varepsilon .
$$

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio).** ($\Leftarrow$) Para toda $P$, $L(f,P)\le\underline{\int}f\le\overline{\int}f\le U(f,P)$. Si $U-L<\varepsilon$ para alguna $P$, entonces $0\le\overline{\int}f-\underline{\int}f<\varepsilon$; como $\varepsilon$ es arbitrario, son iguales.

($\Rightarrow$) Sea $I$ la integral y $\varepsilon>0$. Por las definiciones de supremo e ínfimo hay particiones $P_1$ y $P_2$ con $L(f,P_1)>I-\varepsilon/2$ y $U(f,P_2)<I+\varepsilon/2$. Con $P=P_1\cup P_2$, el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar) da $U(f,P)-L(f,P)\le U(f,P_2)-L(f,P_1)<\varepsilon$.

∎

**Ejemplo 8.9** (∫₀ᵇ x² dx por la definición). Sea $b>0$ y la partición regular de $n$ trozos, $x_i=ib/n$. Como $x^2$ crece en $[0,b]$, $m_i=x_{i-1}^2$ y $M_i=x_i^2$. Con $\sum_{i=1}^ni^2=\frac{n(n+1)(2n+1)}{6}$:

$$
U=\sum_{i=1}^n\Bigl(\frac{ib}{n}\Bigr)^2\frac bn=\frac{b^3}{n^3}\cdot\frac{n(n+1)(2n+1)}{6},\qquad U-L=\frac bn\bigl(b^2-0\bigr)=\frac{b^3}{n}.
$$

$U-L\to0$, así que $x^2$ es integrable, y como $U\to\dfrac{b^3}{3}$ cuando $n\to\infty$,

$$
\int_0^bx^2\,dx=\frac{b^3}{3} .
$$

Con $b=1$ sale el $1/3$ del [Ejemplo 8.2](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2). Del mismo modo, con $\sum i=\frac{n(n+1)}{2}$, $\int_0^bx\,dx=\frac{b^2}{2}$, que es el área de un triángulo.

Con esto ya se puede calcular el odómetro de Sofía, adelantando la linealidad de la sección siguiente:

$$
\int_0^4(120t-30t^2)\,dt=120\cdot\frac{4^2}{2}-30\cdot\frac{4^3}{3}=960-640=320\ \text{km}.
$$

Es el número al que se acercaban las sumas. Que coincida con $s(4)-s(0)$ no es casualidad: lo explica el teorema fundamental del [capítulo 9](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html).

La definición con $L$ y $U$ y la de límite de sumas de Riemann son la misma. Por la desigualdad [(8.2)](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#eq:c08-encierro), si $U(f,P)-L(f,P)<\varepsilon$, **toda** suma de Riemann sobre esa partición está a menos de $\varepsilon$ de la integral. Más todavía: si $f$ es integrable, para cada $\varepsilon$ hay un $\delta$ tal que toda suma con $\|P\|<\delta$, con cualquier elección de puntos, dista menos de $\varepsilon$ de la integral; la demostración de esa equivalencia está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

> **Laboratorio interactivo: Sorteo con semilla: elige al azar el punto de cada rectángulo, repite 200 veces y mira las sumas de Riemann agruparse alrededor de la integral**
>
> Elige la función, el número de rectángulos $n$ y una semilla, y sortea: en cada uno de los 200 sorteos, el punto de cada rectángulo se elige al azar dentro de su trozo. Arriba, la última suma sorteada; abajo, el histograma de las 200, con la integral en verde y $L$ y $U$ en rosa. El generador pseudoaleatorio está escrito en el laboratorio: la misma semilla repite los mismos sorteos. La lectura da la media, la desviación estándar, la menor y la mayor suma.
>
> Cada sorteo usa un generador pseudoaleatorio con semilla: la misma semilla repite los mismos 200 sorteos. Sube n y mira el histograma encogerse alrededor de la integral.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-4

**El área con signo.** Si $f\ge0$, la integral es el área de la región bajo la gráfica: de hecho, es la **definición** de esa área para regiones curvas. Si $f\le0$, cada $m_i$ y $M_i$ es negativo y la integral es **menos** el área. En general la integral suma con signo: lo que queda sobre el eje cuenta a favor y lo que queda debajo, en contra.

**Ejemplo 8.10** (lo de abajo resta). Con $f(x)=x^2-1$ en $[0,2]$: por la linealidad de la sección siguiente y el [Ejemplo 8.9](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2-exacta), $\int_0^2(x^2-1)\,dx=\frac83-2=\frac23$. La región está bajo el eje en $[0,1]$, con área $\frac23$, y sobre el eje en $[1,2]$, con área $\frac43$: la integral es $\frac43-\frac23$. El área geométrica total, $\int_0^2|x^2-1|\,dx$, es $2$.

*Diagrama: **Área con signo.** La parábola $x^2-1$ en $[0,2]$: la parte rosa, bajo el eje, aporta $-2/3$; la verde, sobre el eje, $+4/3$. A la derecha, la integral ($2/3$), el área sin signo ($2$) y la lectura en un viaje: con velocidad negativa el carro retrocede, la integral de $v$ es el desplazamiento neto y la de $|v|$ es lo que marca el odómetro.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-6))

> **Laboratorio interactivo: Sube y baja la función sobre el eje y mira las áreas positivas y negativas restarse en el total**
>
> Elige una forma y súbela o bájala con el deslizador $c$ o arrastrando el lienzo. Las regiones sobre el eje se pintan de verde y las de debajo, de rosa. La lectura da cada área, la integral (la resta) y el área geométrica total. Busca un $c$ que haga la integral igual a cero.
>
> Busca el c que hace la integral igual a cero: las dos áreas se cancelan aunque la región tenga área geométrica. También puedes arrastrar la curva hacia arriba o abajo en el lienzo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-3

## Propiedades: linealidad, monotonía y aditividad

Tres propiedades hacen de la integral una herramienta de cálculo. Todas se ven en un dibujo, y todas se demuestran con las sumas.

**Teorema 8.11** (linealidad). Si $f$ y $g$ son integrables en $[a,b]$ y $\alpha$ es un número real, entonces $f+g$ y $\alpha f$ son integrables y

$$
\int_a^b(f+g)=\int_a^bf+\int_a^bg,\qquad\int_a^b\alpha f=\alpha\int_a^bf .
$$

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-lineal).** *Suma.* En cada trozo, $\inf f+\inf g\le\inf(f+g)$ y $\sup(f+g)\le\sup f+\sup g$, porque el ínfimo de una suma no puede ser menor que la suma de los ínfimos. Entonces, para toda $P$,

$$
L(f,P)+L(g,P)\le L(f+g,P)\le U(f+g,P)\le U(f,P)+U(g,P).
$$

Dado $\varepsilon$, el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio) da $P_1$ y $P_2$ con $U-L<\varepsilon/2$ para $f$ y para $g$; con $P=P_1\cup P_2$ siguen valiendo por el [Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar), y la cadena muestra que $U(f+g,P)-L(f+g,P)<\varepsilon$: $f+g$ es integrable. Además $\int(f+g)$ y $\int f+\int g$ están los dos entre $L(f,P)+L(g,P)$ y $U(f,P)+U(g,P)$, que distan menos de $\varepsilon$; como $\varepsilon$ es arbitrario, son iguales.

*Múltiplo.* Si $\alpha\ge0$, $L(\alpha f,P)=\alpha L(f,P)$ y $U(\alpha f,P)=\alpha U(f,P)$. Si $\alpha<0$, multiplicar por $\alpha$ cambia ínfimos por supremos: $L(\alpha f,P)=\alpha U(f,P)$ y $U(\alpha f,P)=\alpha L(f,P)$. En los dos casos el criterio y el paso al límite dan el resultado.

∎

**Teorema 8.12** (monotonía). Si $f$ y $g$ son integrables en $[a,b]$ y $f(x)\le g(x)$ para todo $x$, entonces $\int_a^bf\le\int_a^bg$. En particular, si $m\le f\le M$ en $[a,b]$,

$$
m(b-a)\le\int_a^bf\le M(b-a).\tag{8.3}
$$

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonia).** $g-f\ge0$, así que toda suma inferior de $g-f$ es $\ge0$ y su integral también. Por la linealidad, $\int g-\int f=\int(g-f)\ge0$. Las cotas son el caso $f$ contra las constantes $m$ y $M$, cuya integral es $m(b-a)$ y $M(b-a)$ (todas sus sumas valen eso).

∎

**Teorema 8.13** (aditividad respecto del intervalo). Si $a<c<b$, $f$ es integrable en $[a,b]$ si y solo si lo es en $[a,c]$ y en $[c,b]$, y entonces

$$
\int_a^bf=\int_a^cf+\int_c^bf .
$$

Con la convención $\int_b^af=-\int_a^bf$, la fórmula vale para $a$, $b$ y $c$ en cualquier orden.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-aditiva).** Para particiones que contienen a $c$, una partición $P$ de $[a,b]$ es la unión de una $P_1$ de $[a,c]$ y una $P_2$ de $[c,b]$, y $L(f,P)=L(f,P_1)+L(f,P_2)$, lo mismo con $U$. Agregar $c$ a una partición no empeora nada ([Lema 8.5](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-refinar)), así que se puede suponer siempre que $c\in P$. Entonces $U(f,P)-L(f,P)$ es la suma de las dos diferencias, y es chica si y solo si las dos son chicas: eso da la equivalencia por el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio). La igualdad sale de que $\int_a^bf$ y $\int_a^cf+\int_c^bf$ están entre $L(f,P_1)+L(f,P_2)$ y $U(f,P_1)+U(f,P_2)$ para toda $P$.

∎

*Diagrama: **Las tres propiedades a la vista.** Linealidad: el área bajo $f$ (azul) apilada con la de $g$ (morado) es el área bajo $f+g$. Monotonía: si $f$ queda debajo de $g$, su área es menor. Aditividad: el área de $a$ a $c$ se parte en $b$ en dos piezas que se suman.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-7))

Dos consecuencias útiles: si $f$ es integrable, $|f|$ también lo es y $\bigl|\int_a^bf\bigr|\le\int_a^b|f|$ (la integral con signo nunca supera al área total; la demostración de que $|f|$ es integrable está en Análisis real). Y el producto de dos integrables es integrable, aunque $\int fg$ **no** es $\int f\cdot\int g$: $\int_0^1x\cdot x\,dx=\frac13$, mientras que $\bigl(\int_0^1x\,dx\bigr)^2=\frac14$.

## El teorema del valor medio para integrales

El promedio de $n$ números es su suma dividida por $n$. Para una función, el «promedio de infinitos valores» se define con la integral.

**Definición 8.14** (valor medio de una función). Si $f$ es integrable en $[a,b]$, su **valor medio** (*average value*) en $[a,b]$ es

$$
\bar f=\frac{1}{b-a}\int_a^bf(x)\,dx .
$$

Con una partición regular, $\frac1{b-a}S(f,P,T)=\frac1n\sum f(t_i)$ es el promedio de $n$ lecturas; el valor medio es su límite. La velocidad media de Sofía es $\bar v=\frac{320}{4}=80$ km/h: la altura del rectángulo de base 4 h con el mismo área que la curva.

**Teorema 8.15** (valor medio para integrales). Si $f$ es continua en $[a,b]$, existe $c\in[a,b]$ con

$$
\int_a^bf(x)\,dx=f(c)\,(b-a) .
$$

La idea: el promedio de una función continua está entre su mínimo y su máximo, y una función continua no se salta ningún valor intermedio.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-tvm).** Por el teorema de Weierstrass ([capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html)), $f$ alcanza un mínimo $m=f(x_m)$ y un máximo $M=f(x_M)$ en $[a,b]$. Las cotas [(8.3)](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#eq:c08-cotas) dan $m\le\bar f\le M$. Por el teorema del valor intermedio, aplicado a $f$ entre $x_m$ y $x_M$, existe $c$ entre ellos con $f(c)=\bar f$. Multiplicando por $b-a$ sale la fórmula. (La integrabilidad de $f$ continua se enuncia en la sección siguiente.)

∎

**Ejemplo 8.16** (cuándo marcó el velocímetro la media). Para Sofía hay que resolver $v(c)=80$: $120c-30c^2=80$, o sea $3c^2-12c+8=0$, y

$$
c=2\pm\frac{2}{\sqrt3}\approx0{,}845\ \text{h}\quad\text{y}\quad3{,}155\ \text{h}.
$$

Son los mismos instantes del [capítulo 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html), donde el teorema del valor medio de Lagrange pedía $s'(c)=\frac{s(4)-s(0)}{4}$. No es coincidencia: como $s'=v$ y $\int_0^4v=s(4)-s(0)$, las dos ecuaciones son la misma.

*Diagrama: **El valor medio de la velocidad.** El área bajo $v$ (azul) y el rectángulo de altura $80$ (naranja) miden lo mismo, 320. Lo que la curva tiene de más sobre la recta llena lo que le falta en los bordes. La recta corta la curva en $c\approx0{,}845$ y $c\approx3{,}155$ (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-8))

Sin continuidad el teorema falla: la función que vale $0$ en $[0,1)$ y $1$ en $[1,2]$ tiene valor medio $\frac12$, y nunca vale $\frac12$ (ejercicio).

> **Laboratorio interactivo: Mueve una altura horizontal hasta que el rectángulo tenga la misma área que la curva, y mira el punto c del valor medio donde la corta**
>
> Elige la función y mueve la altura $h$ con el deslizador o arrastrando la recta naranja en el lienzo. La lectura compara el área del rectángulo con la de la curva y dice si sobra o falta. Cuando coinciden, se marcan en verde los puntos $c$ donde $f(c)=h$. El botón pone la altura exacta, que es el valor medio.
>
> Mueve h, o arrastra la recta naranja en el lienzo, hasta que las dos áreas coincidan. Lo que la curva tiene de más sobre la recta debe llenar lo que le falta debajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-lab-5

## Qué funciones son integrables (la demostración está en Análisis real)

Las funciones de este capítulo, polinomios, senos, exponenciales, se dejaron integrar sin problemas. ¿Siempre es así? No, pero casi todas las que aparecen en la práctica sí.

**Teorema 8.17** (las monótonas son integrables). Si $f$ es monótona en $[a,b]$, es integrable.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonas).** Sea $f$ creciente (si decrece, se usa $-f$ y la linealidad). Es acotada: $f(a)\le f\le f(b)$. En la partición regular de $n$ trozos, $m_i=f(x_{i-1})$ y $M_i=f(x_i)$, así que

$$
U(f,P)-L(f,P)=\frac{b-a}{n}\sum_{i=1}^n\bigl(f(x_i)-f(x_{i-1})\bigr)=\frac{b-a}{n}\bigl(f(b)-f(a)\bigr),
$$

porque la suma es **telescópica**: cada término cancela parte del siguiente. Eso es menor que cualquier $\varepsilon$ con $n$ grande, y el [Teorema 8.8](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-criterio) concluye.

∎

La cuenta explica la tabla de Sofía: en cada mitad del viaje $v$ es monótona y $U-L$ es proporcional a $1/n$; al duplicar $n$, la diferencia se reduce a la mitad.

**Teorema 8.18** (las continuas son integrables). Si $f$ es continua en $[a,b]$, es integrable. También lo es si es acotada y tiene una cantidad finita de discontinuidades.

La demostración necesita que $f$ sea **uniformemente continua** (*uniformly continuous*) en $[a,b]$: que un mismo $\delta$ sirva en todo el intervalo para que $f$ varíe menos que $\varepsilon$. Con eso, si $\|P\|<\delta$, cada $M_i-m_i<\varepsilon$ y $U-L<\varepsilon(b-a)$. Que una continua en un intervalo cerrado sea uniformemente continua usa la completitud de $\mathbb{R}$, igual que los teoremas del [capítulo 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html); está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

No toda función acotada es integrable.

**Ejemplo 8.19** (la función de Dirichlet). Sea $D(x)=1$ si $x$ es racional y $D(x)=0$ si es irracional, en $[0,1]$. Todo subintervalo, por chico que sea, contiene racionales e irracionales. Entonces $M_i=1$ y $m_i=0$ en todos los trozos de cualquier partición: $U(D,P)=1$ y $L(D,P)=0$ siempre. La integral superior es $1$, la inferior es $0$, y $D$ no es integrable Riemann.

*Diagrama: **Dirichlet no se deja integrar.** Los valores $1$ en los racionales (azul) y $0$ en los irracionales (naranja) se mezclan en todo el intervalo; un trozo cualquiera (rosa) contiene de los dos. Por eso, en toda partición, $U=1$ y $L=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-9))

La respuesta completa la dio Henri Lebesgue a comienzos del siglo XX: una función acotada en $[a,b]$ es integrable Riemann si y solo si el conjunto de sus puntos de discontinuidad tiene **medida cero** (*measure zero*), es decir, se puede cubrir con intervalos de longitud total tan chica como se quiera. Por eso es integrable la función de Thomae, que es discontinua en todos los racionales (un conjunto de medida cero), y no lo es la de Dirichlet, discontinua en todas partes. La integral de Lebesgue, que sí integra a Dirichlet (y le da $0$), está en el [capítulo 6 de Teoría de la medida](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html).

Hay otra frontera: la integral de Riemann pide funciones **acotadas** e intervalos **cerrados y acotados**. $\int_0^1\frac{dx}{\sqrt x}$ o $\int_1^\infty\frac{dx}{x^2}$ quedan afuera, y se tratan como límites de integrales en el [capítulo 12](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

*Diagrama: **Un mapa de las integrables.** Dentro de las funciones acotadas, las integrables Riemann (azul) son las que tienen discontinuidades de medida cero. Adentro, las que tienen finitas discontinuidades (verde), que contienen a las continuas, y las monótonas (morado), que pueden tener infinitos saltos. Fuera quedan Dirichlet, acotada pero no integrable, y $1/\sqrt x$ en $(0,1]$, no acotada.* ([ver el diagrama](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#08-diagrama-10))

> **En la práctica.** **Integrar con una computadora.** Casi ninguna integral de la ciencia y la ingeniería se calcula con fórmulas: se calcula con sumas bien elegidas. `numpy.trapezoid` suma trapecios en lugar de rectángulos, a partir de datos medidos. `scipy.integrate.quad` usa QUADPACK, una biblioteca de Fortran de 1983: evalúa la función en puntos de Gauss-Kronrod, estima el error y vuelve a partir los subintervalos donde el error es grande, una partición que se refina sola donde hace falta. En dimensiones altas, donde las particiones se vuelven imposibles, se usa **Monte Carlo** (*Monte Carlo integration*): promediar la función en puntos al azar, la misma idea del laboratorio de sorteos llevada al extremo.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Calcula $L(f,P)$ y $U(f,P)$ para $f(x)=x$ en $[0,2]$ con la partición regular de 4 trozos. ¿Qué número tiene que estar entre las dos?

**Pista.** $f$ crece: el mínimo de cada trozo está a la izquierda y el máximo a la derecha.

**Solución.** $\Delta x=0{,}5$. $L=0{,}5\,(0+0{,}5+1+1{,}5)=1{,}5$ y $U=0{,}5\,(0{,}5+1+1{,}5+2)=2{,}5$. La integral, $\int_0^2x\,dx=2$ (el área del triángulo), está entre las dos.

**Ejercicio 8.2** ★☆☆. Estima la distancia de Sofía con la suma de punto medio de 4 trozos de una hora. ¿Por cuánto se equivoca?

**Pista.** Evalúa $v$ en $0{,}5$; $1{,}5$; $2{,}5$ y $3{,}5$.

**Solución.** $v(0{,}5)=52{,}5$, $v(1{,}5)=112{,}5$, $v(2{,}5)=112{,}5$, $v(3{,}5)=52{,}5$. La suma es $330$ km: $10$ km de más. Como $v$ es cóncava, en cada hora el rectángulo del punto medio queda un poco por encima de la curva.

**Ejercicio 8.3** ★☆☆. Sabiendo que $\int_0^\pi\operatorname{sen}x\,dx=2$, calcula $\int_0^{2\pi}\operatorname{sen}x\,dx$ y el área geométrica entre $\operatorname{sen}x$ y el eje en $[0,2\pi]$.

**Pista.** En $[\pi,2\pi]$ el seno es la misma curva reflejada bajo el eje. Usa la aditividad.

**Solución.** $\int_\pi^{2\pi}\operatorname{sen}x\,dx=-2$, así que $\int_0^{2\pi}\operatorname{sen}x\,dx=2-2=0$. El área geométrica es $\int_0^{2\pi}|\operatorname{sen}x|\,dx=2+2=4$.

**Ejercicio 8.4** ★★☆. Calcula $\int_0^1x\,dx$ con la definición, usando la partición regular y la fórmula $\sum_{i=1}^ni=\frac{n(n+1)}2$.

**Pista.** Como $x$ crece, $U=\sum\frac in\cdot\frac1n$ y $U-L=\frac1n$.

**Solución.** $U=\dfrac1{n^2}\cdot\dfrac{n(n+1)}2=\dfrac{n+1}{2n}$ y $L=U-\frac1n=\dfrac{n-1}{2n}$. Las dos tienden a $\frac12$, que es la integral.

**Ejercicio 8.5** ★★☆. Si $\int_0^3f=5$, $\int_0^3g=-2$ e $\int_2^3f=1$, calcula $\int_0^3(2f-3g)$, $\int_0^2f$ e $\int_3^0g$.

**Pista.** Linealidad para la primera, aditividad para la segunda y la convención de orientación para la tercera.

**Solución.** $\int_0^3(2f-3g)=2\cdot5-3\cdot(-2)=16$. $\int_0^2f=\int_0^3f-\int_2^3f=4$. $\int_3^0g=-\int_0^3g=2$.

**Ejercicio 8.6** ★★☆. Usa la desigualdad $e^u\ge1+u$ del [capítulo 7](https://aaramirez.github.io/mate-calculo/07-taylor.html) y la monotonía para probar que $\frac23\le\int_0^1e^{-x^2}\,dx\le1$.

**Pista.** Con $u=-x^2$, $1-x^2\le e^{-x^2}$; y $e^{-x^2}\le1$ porque $-x^2\le0$.

**Solución.** $1-x^2\le e^{-x^2}\le1$ en $[0,1]$. Por la monotonía y el [Ejemplo 8.9](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-ej-x2-exacta), $1-\frac13\le\int_0^1e^{-x^2}dx\le1$. El valor real es $0{,}7468\ldots$ Esta función no tiene primitiva elemental ([capítulo 10](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)), pero la integral existe porque es continua.

**Ejercicio 8.7** ★★☆. Halla el valor medio de $f(x)=x^2$ en $[0,3]$ y el punto $c$ del teorema del valor medio.

**Pista.** $\int_0^3x^2\,dx=9$.

**Solución.** $\bar f=\frac93=3$, y $c^2=3$ da $c=\sqrt3\approx1{,}732$, que está en $[0,3]$.

**Ejercicio 8.8** ★★★. Demuestra que si $f$ es continua, $f\ge0$ en $[a,b]$ y $\int_a^bf=0$, entonces $f(x)=0$ para todo $x\in[a,b]$. Muestra con un ejemplo que sin continuidad es falso.

**Pista.** Si $f(x_0)>0$, la continuidad da un intervalo alrededor de $x_0$ donde $f>f(x_0)/2$. Usa la aditividad y la monotonía.

**Solución.** Supón $f(x_0)=2\eta>0$. Por la continuidad hay un intervalo $J\subseteq[a,b]$ de longitud $\ell>0$ que contiene a $x_0$ con $f>\eta$ en $J$. Partiendo $[a,b]$ en $J$ y el resto, la aditividad, la monotonía y $f\ge0$ dan $\int_a^bf\ge\int_Jf\ge\eta\,\ell>0$, una contradicción. Sin continuidad: la función que vale $1$ en $x=0$ y $0$ en el resto de $[0,1]$ es $\ge0$, no es nula, y su integral es $0$ (toda suma inferior es $0$ y la superior vale $\Delta x_1$, que se hace tan chica como se quiera).

**Ejercicio 8.9** ★★★. Sea $H(x)=0$ en $[0,1)$ y $H(x)=1$ en $[1,2]$. Prueba que $H$ es integrable con $\int_0^2H=1$ y que el teorema del valor medio para integrales falla.

**Pista.** $H$ es monótona. Para el valor medio, compara $\frac12$ con los valores que toma $H$.

**Solución.** $H$ es creciente, así que es integrable por el [Teorema 8.17](https://aaramirez.github.io/mate-calculo/08-integral-definida.html#c08-monotonas). Por la aditividad, $\int_0^2H=\int_0^1H+\int_1^2H=0+1=1$ (en $[0,1]$, $H$ difiere de $0$ en un solo punto, que no cambia la integral, como en el ejercicio anterior). El valor medio es $\frac12$, y $H$ solo toma los valores $0$ y $1$: no hay $c$ con $H(c)=\frac12$. El teorema necesita continuidad.

## Con la IA

### Prompt para la IA: Revisar mis sumas

```
Voy a calcular sumas superiores, inferiores y de Riemann a mano para varias funciones y particiones. No me des la respuesta: revisa si elegí bien el mínimo y el máximo de cada trozo (cuidado con las funciones que no son monótonas) y si mis sumas encierran el valor de la integral. Empieza con $f(x)=4-x^2$ en $[-1,2]$ y tres trozos iguales.
```

### Prompt para la IA: Integrales en la vida real

```
Dame cuatro situaciones de física, economía, medicina o datos donde una cantidad total se obtiene integrando una tasa (como el odómetro integra la velocidad). Para cada una, pídeme que diga qué es la función, qué es la variable, qué unidades tiene la integral y qué significaría que la función fuera negativa en algún tramo.
```

## La idea clave

La integral es el límite de sumas: cortar en pedazos, aproximar cada uno y refinar. En cada trozo de una partición, la suma inferior usa la altura más baja y la superior la más alta; refinar sube la una y baja la otra, y si entre todas ellas queda un único número, ese número es la integral de Riemann. Es un área con signo, lineal, monótona y aditiva respecto del intervalo, y para una función continua se alcanza como $f(c)(b-a)$ en algún punto $c$. Las continuas y las monótonas se dejan integrar; la función de Dirichlet no. El odómetro de Sofía, que suma velocidad por tiempo, marca $\int_0^4v=320$ km.

## Pruébate

### Pruébate

- **¿Qué es la norma de una partición?**
  Respuesta: El ancho del subintervalo más largo, $\|P\|=\max\Delta x_i$.
- **¿Por qué toda suma de Riemann está entre $L(f,P)$ y $U(f,P)$?**
  Respuesta: Porque en cada trozo $m_i\le f(t_i)\le M_i$ para cualquier punto de muestra.
- **¿Qué pasa con $L$ y con $U$ al agregar un punto a la partición?**
  Respuesta: $L$ sube o se queda igual y $U$ baja o se queda igual.
- **¿Cuánto vale $\int_0^{2\pi}\operatorname{sen}x\,dx$ y por qué no es un área?**
  Respuesta: $0$: la parte bajo el eje resta lo mismo que suma la de arriba.
- **¿Qué dice el teorema del valor medio para integrales sobre el viaje de Sofía?**
  Respuesta: Que en algún instante la velocidad fue exactamente la media, 80 km/h (a las 0,845 h y a las 3,155 h).
- **¿Es integrable toda función acotada en $[a,b]$?**
  Respuesta: No: la de Dirichlet tiene $L=0$ y $U=1$ en toda partición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la regla de Simpson y por qué su error baja como $1/n^4$?
   Pista: busca «Simpson's rule error term».
2. ¿Qué son las cuadraturas de Gauss y por qué con pocos puntos integran exactamente polinomios de grado alto?
   Pista: busca «Gaussian quadrature exact polynomial degree 2n − 1».
3. ¿Cómo funciona la función de Thomae, por qué es continua en los irracionales y cuánto vale su integral?
   Pista: busca «Thomae's function popcorn function integral».
4. ¿Por qué el error de la integración de Monte Carlo baja como $1/\sqrt n$ sin importar la dimensión?
   Pista: busca «Monte Carlo integration convergence rate dimension».
5. ¿Qué es la integral de Riemann-Stieltjes y para qué se usa en probabilidad?
   Pista: busca «Riemann–Stieltjes integral cumulative distribution function».

## Para saber más

### Para saber más

- [The Definite Integral (OpenStax Calculus 1)](https://openstax.org/books/calculus-volume-1/pages/5-2-the-definite-integral) · definición, área con signo y propiedades, en inglés
- [Riemann integral](https://en.wikipedia.org/wiki/Riemann_integral) · definiciones, criterio de Lebesgue y ejemplos, en inglés
- [Darboux integral](https://en.wikipedia.org/wiki/Darboux_integral) · las sumas superiores e inferiores y su equivalencia con Riemann, en inglés
- [Definition of the Definite Integral (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcI/DefnOfDefiniteIntegral.aspx) · ejemplos resueltos de sumas y propiedades, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la integración numérica de QUADPACK que usa la práctica, en inglés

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
