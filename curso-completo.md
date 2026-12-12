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
- Mueve el punto a de la recta tangente de √x y aproxima √1,1 desde 1 y desde 1,21: mira cómo el error crece al alejarte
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
