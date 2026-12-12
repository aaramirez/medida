---
titulo: "Notación"
curso: "Teoría de la medida"
posicion: "Apéndice a"
url: https://aaramirez.github.io/medida/notacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Notación

*Los símbolos del libro, cómo se leen en voz alta y dónde aparecen por primera vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/notacion.html.

## Conjuntos

| Símbolo | Se lee | Significa |
|---|---|---|
| $\Omega$ | omega | el conjunto universal: todos los puntos posibles |
| $A^c$ | complemento de A | los puntos de $\Omega$ que no están en $A$ |
| $A\setminus B$ | A menos B | los puntos de $A$ que no están en $B$ |
| $A\,\triangle\,B$ | diferencia simétrica | los puntos que están en uno solo de los dos |
| $\bigcup_{n\ge1}A_n$ | unión de los A n | los puntos que están en algún $A_n$ |
| $\bigcap_{n\ge1}A_n$ | intersección de los A n | los puntos que están en todos los $A_n$ |
| $A_n\uparrow A$ | A n crece a A | sucesión creciente con unión $A$ (capítulo 1) |
| $A_n\downarrow A$ | A n decrece a A | sucesión decreciente con intersección $A$ (capítulo 1) |
| $\mathcal P(\Omega)$ | partes de omega | la familia de todos los subconjuntos de $\Omega$ |

## Límites

| Símbolo | Se lee | Significa |
|---|---|---|
| $\sup_{k\ge n}x_k$ | supremo de la cola | la menor cota superior de $x_n,x_{n+1},\dots$ |
| $\limsup x_n$ | límite superior | el límite del techo de las colas (capítulo 1) |
| $\liminf x_n$ | límite inferior | el límite del piso de las colas (capítulo 1) |
| $\limsup A_n$ | límite superior de conjuntos | los puntos que están en infinitos $A_n$ |
| $\liminf A_n$ | límite inferior de conjuntos | los puntos que están en todos los $A_n$ desde cierto $n$ |
| $\overline{\mathbb R}$ | recta extendida | $\mathbb R\cup\{-\infty,+\infty\}$ |

## Funciones

| Símbolo | Se lee | Significa |
|---|---|---|
| $\mathbf 1_A$ | indicadora de A | vale 1 en $A$ y 0 fuera (capítulo 1) |

## σ-álgebras

| Símbolo | Se lee | Significa |
|---|---|---|
| $\mathcal F$ | efe caligráfica | una σ-álgebra (capítulo 2) |
| $(\Omega,\mathcal F)$ | espacio medible | el universo con su σ-álgebra |
| $\sigma(\mathcal C)$ | sigma de C | la σ-álgebra generada por la familia $\mathcal C$ |
| $\mathcal A_0$ | a cero | el álgebra de las uniones finitas disjuntas de intervalos $(a,b]$ |
| $\mathcal B(\mathbb R)$ | borelianos de R | la σ-álgebra generada por los abiertos |
| $\mathcal O$ | los abiertos | la familia de los abiertos de $\mathbb R$ |
| $G_\delta$, $F_\sigma$ | ge delta, efe sigma | intersección numerable de abiertos; unión numerable de cerrados |
| $(\mathcal F_n)$ | filtración | información que crece con el tiempo |
| $\sigma(X)$ | sigma de X | la información que da conocer $X$ |
| $\ell(\mathcal P)$ | ele de P | el λ-sistema generado por $\mathcal P$ |
| $\mathcal F_E$ | traza de F en E | $\{A\cap E: A\in\mathcal F\}$ |
| $f^{-1}(\mathcal G)$ | preimagen de G | $\{f^{-1}(B): B\in\mathcal G\}$ |

## Medidas

| Símbolo | Se lee | Significa |
|---|---|---|
| $\mu(A)$ | mu de A | la medida del conjunto $A$ |
| $(\Omega,\mathcal F,\mu)$ | espacio de medida | espacio medible con una medida |
| $(\Omega,\mathcal F,P)$ | espacio de probabilidad | espacio de medida con $P(\Omega)=1$ |
| $[0,\infty]$ | de cero a infinito | los valores de una medida, con $a+\infty=\infty$ |
| $\delta_{x}$ | delta de Dirac en x | la masa 1 en el punto $x$: $\delta_x(A)=\mathbf 1_A(x)$ |
| $\#A$ | número de elementos de A | la medida de conteo |
| $\sum_i p_i\delta_{x_i}$ | medida discreta | pesos $p_i$ en los puntos $x_i$ |
| $\mu_B(A)=\mu(A\cap B)$ | restricción a B | la medida que solo mira dentro de $B$ |
| $P(A\mid B)$ | probabilidad de A dado B | $P(A\cap B)/P(B)$ |
| c.t.p., c.s. | casi en todas partes, casi seguramente | salvo en un conjunto de medida cero (en inglés *a.e.*, *a.s.*) |
| $\bar\mu$ | completación de mu | la medida que además mide los subconjuntos de los nulos |

## La medida de Lebesgue

| Símbolo | Se lee | Significa |
|---|---|---|
| $\ell(I)$ | largo de I | $b-a$ para un intervalo de extremos $a\le b$ (capítulo 4) |
| $\lambda^*(A)$ | medida exterior de A | el ínfimo de lo que suman los cubrimientos de $A$ por intervalos |
| $\mathcal L$ | ele caligráfica | la σ-álgebra de los conjuntos medibles Lebesgue |
| $\lambda$ | lambda | la medida de Lebesgue |
| $A+t$ | A trasladado t | el conjunto $\{a+t: a\in A\}$ |
| $C$ | conjunto de Cantor | lo que queda de $[0,1]$ al quitar tercios centrales para siempre |
| $\mathfrak c$ | el continuo | el cardinal de $\mathbb R$ |
| $F(x^-)$ | F en x por la izquierda | el límite de $F(t)$ cuando $t$ sube hacia $x$ |
| $\mu_F$ | mu sub F | la medida de Lebesgue–Stieltjes de $F$ |
| $0.d_1d_2\ldots_{(3)}$ | expansión en base 3 | la escritura ternaria de un número |

## Funciones medibles

| Símbolo | Se lee | Significa |
|---|---|---|
| $f^{-1}(B)$ | preimagen de B | $\{x: f(x)\in B\}$ (capítulo 5) |
| $\{f>a\}$ | el conjunto donde f supera a | $f^{-1}((a,\infty))$ |
| $f^+$, $f^-$ | parte positiva, parte negativa | $\max(f,0)$ y $\max(-f,0)$, con $f=f^+-f^-$ |
| $f\vee g$, $f\wedge g$ | máximo, mínimo | $\max(f,g)$ y $\min(f,g)$ |
| $\lfloor t\rfloor$ | parte entera de t | el mayor entero que no supera a $t$ |
| $\varphi_n$ | escalera diádica | la aproximación simple de paso $n$ de una función medible |
| $f\vert_K$ | restricción de f a K | $f$ mirada solo en $K$ |
| $f_n\uparrow f$ | f n crece a f | sucesión creciente de funciones con límite $f$ |

## La integral

| Símbolo | Se lee | Significa |
|---|---|---|
| $\int f\,d\mu$ | integral de f respecto de mu | la integral de Lebesgue (capítulo 6) |
| $\int_E f\,d\mu$ | integral de f sobre E | $\int f\,\mathbf 1_E\,d\mu$ |
| $\int g\,dF$ | integral de g respecto de F | $\int g\,d\mu_F$ (Lebesgue–Stieltjes) |
| $\mathbb E[X]$ | esperanza de X | $\int X\,dP$ |
| $\mu_X$ | distribución de X | $B\mapsto P(X\in B)$ |
| $\operatorname{Var}(X)$ | varianza de X | $\mathbb E[(X-\mathbb E X)^2]$ |
| $s(f,P)$, $S(f,P)$ | sumas inferior y superior | las sumas de Riemann con ínfimos y supremos |
| $d\nu=f\,d\mu$ | nu tiene densidad f respecto de mu | $\nu(A)=\int_A f\,d\mu$ (capítulo 7) |
| $\partial_t f(t,x)$ | derivada parcial respecto de t | la derivada con $x$ fijo |
| u.i. | uniformemente integrable | ninguna función de la familia esconde masa en sus colas |

## Convergencia y espacios Lp

| Símbolo | Se lee | Significa |
|---|---|---|
| $f_n\xrightarrow{\mu}f$ | f n converge a f en medida | $\mu(\lvert f_n-f\rvert>\varepsilon)\to0$ para todo $\varepsilon>0$ (capítulo 8) |
| c.u. | casi uniformemente | uniforme fuera de un conjunto de medida tan chica como se quiera |
| $\lVert f\rVert_p$ | norma p de f | $\left(\int\lvert f\rvert^p\,d\mu\right)^{1/p}$ |
| $L^p(\mu)$ | ele p de mu | clases, salvo igualdad c.t.p., de funciones con $\lVert f\rVert_p<\infty$ |
| $q=p/(p-1)$ | exponente conjugado de p | el que cumple $1/p+1/q=1$ |
| $\lVert f\rVert_\infty$ | supremo esencial de f | la menor cota de $\lvert f\rvert$ válida c.t.p. |
| $\ell^p$ | ele p minúscula | espacios de sucesiones (medida de conteo) |
| $\langle f,g\rangle$ | producto interno de f y g | $\int fg\,d\mu$ |
| $f\perp g$ | f ortogonal a g | $\langle f,g\rangle=0$ |
| $\mathbb E[X\mid\mathcal G]$ | esperanza condicional de X dado G | la proyección de $X$ sobre lo que se sabe con $\mathcal G$ |

## Derivar e integrar

| Símbolo | Se lee | Significa |
|---|---|---|
| $D^+f$, $D_+f$, $D^-f$, $D_-f$ | derivadas de Dini | límites superior e inferior de los cocientes por la derecha y por la izquierda (capítulo 9) |
| $V_a^b(f)$ | variación total de f entre a y b | el supremo de $\sum\lvert f(x_i)-f(x_{i-1})\rvert$ sobre las particiones |
| $P$, $N$ | variación positiva y negativa | la subida y la bajada acumuladas: $f=f(a)+P-N$ |
| $\varphi$, $\mu_\varphi$ | escalera del diablo, medida de Cantor | la función de Cantor y su medida de Lebesgue–Stieltjes |
| $\nu\ll\mu$ | nu absolutamente continua respecto de mu | $\mu(A)=0$ implica $\nu(A)=0$ |
| $\nu\perp\mu$ | nu y mu mutuamente singulares | viven en conjuntos disjuntos |
| $\frac{d\nu}{d\mu}$ | derivada de Radon–Nikodym | la densidad de $\nu$ respecto de $\mu$ |
| $\nu_a$, $\nu_s$ | parte absolutamente continua y parte singular | las dos piezas de la descomposición de Lebesgue |
| $\mu\circ T^{-1}$ | medida imagen | $B\mapsto\mu(T^{-1}(B))$ |

## Medida producto

| Símbolo | Se lee | Significa |
|---|---|---|
| $\mathcal F\otimes\mathcal G$ | sigma-álgebra producto | la generada por los rectángulos $F\times G$ (capítulo 10) |
| $\mu\otimes\nu$ | mu producto nu | la medida producto |
| $E_x$, $E^y$ | sección de E en x, en y | los cortes vertical y horizontal de un conjunto |
| $f_x$, $f^y$ | secciones de f | funciones de una variable con la otra fija |
| $\lambda_n$, $\mathcal L_n$ | lambda sub n, ele sub n | la medida de Lebesgue y los medibles de $\mathbb R^n$ |
| $\det T$ | determinante de T | el factor de área (o volumen) es $\lvert\det T\rvert$ |
