# Teoría de la medida

> Teoría de la medida visual e interactiva: medir conjuntos, la integral de Lebesgue y los teoremas de convergencia, con laboratorios, ejemplos y ejercicios resueltos.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/medida/

---

# Límites de sucesiones de conjuntos

*Antes de medir hay que saber qué significa que una sucesión de conjuntos se acerque a otro. La idea es sencilla: mirar cada punto y preguntar si entra y sale, o si se queda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.

## La idea: ¿por qué hace falta un límite de conjuntos?

Toda la teoría de la medida gira alrededor de una pregunta: si tengo conjuntos $A_1, A_2, A_3, \dots$ que se parecen cada vez más a un conjunto $A$, ¿la medida de $A_n$ se parece cada vez más a la medida de $A$? Por ejemplo, la probabilidad de «la moneda sale cara alguna vez en los primeros $n$ lanzamientos» crece con $n$. ¿A qué se acerca? A la probabilidad de «sale cara alguna vez». Para hablar de eso necesitamos decir con precisión qué es **el límite de una sucesión de conjuntos**.

Con números sabemos qué hacer: $x_n \to x$ si $x_n$ termina tan cerca de $x$ como queramos. Con conjuntos no hay una «distancia» evidente, pero hay una idea más simple que funciona siempre: **mirar un punto a la vez**.

> **Imagínalo así.** Piensa en cada conjunto $A_n$ como la lista de luces encendidas en la noche $n$ de una ciudad. Una casa puede quedar **encendida para siempre** a partir de cierta noche, **apagarse para siempre**, o **parpadear**: encenderse y apagarse sin fin. El límite inferior junta las casas que terminan encendidas para siempre. El límite superior junta las casas que se encienden infinitas noches, aunque también se apaguen infinitas veces.

Esa es toda la idea del capítulo. El resto es escribirla con cuidado y aprender a calcularla.

> **Laboratorio interactivo: Entra y sale: los límites de una sucesión de conjuntos**
>
> Cada fila es un conjunto $A_n$ de la recta, de $n=1$ (arriba) hacia abajo. Mueve el punto $x$ y mira su historia: un 1 cuando está en $A_n$ y un 0 cuando no. Abajo están el límite inferior y el superior de la sucesión completa.
>
> Se usa en la página: https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#01-lab-1

## Primero, los números: límite superior e inferior

Una sucesión de números puede no tener límite: $(-1)^n$ salta entre $-1$ y $1$ para siempre. Aun así, hay dos números que describen hacia dónde va «en el largo plazo»: el mayor y el menor de los valores a los que regresa una y otra vez.

Para encontrarlos, miramos **colas** de la sucesión: lo que queda después de borrar los primeros términos. Si borro los primeros $n-1$, me queda la cola $x_n, x_{n+1}, x_{n+2}, \dots$ y puedo calcular su techo y su piso:

$$
a_n = \sup_{k\ge n} x_k \qquad\qquad b_n = \inf_{k\ge n} x_k
$$

Al borrar más términos, el techo solo puede bajar y el piso solo puede subir: $a_n$ es decreciente y $b_n$ es creciente. Las sucesiones monótonas siempre tienen límite (quizás $\pm\infty$), así que estos límites existen siempre.

**Definición 1.1** (límite superior e inferior de números). Sea $(x_n)_{n\ge1}$ una sucesión de números reales. Su **límite superior** (*limit superior*, $\limsup$) y su **límite inferior** (*limit inferior*, $\liminf$) son

$$
\limsup_{n\to\infty} x_n = \inf_{n\ge1}\ \sup_{k\ge n} x_k, \qquad
\liminf_{n\to\infty} x_n = \sup_{n\ge1}\ \inf_{k\ge n} x_k .
$$

Pueden valer $+\infty$ o $-\infty$. Se usan también las notaciones $\overline{\lim}\,x_n$ y $\underline{\lim}\,x_n$.

**Ejemplo 1.2**. Para $x_n=(-1)^n\left(1+\tfrac1n\right)$ los términos son $-2,\ 1.5,\ -1.33,\ 1.25,\ -1.2,\dots$ Cada cola contiene términos positivos que se acercan a $1$ desde arriba, así que $a_n = \sup_{k\ge n}x_k$ es el primer término positivo de la cola: $a_n \downarrow 1$. Del mismo modo $b_n\uparrow -1$. Entonces $\limsup x_n = 1$ y $\liminf x_n=-1$: la sucesión regresa una y otra vez cerca de $1$ y cerca de $-1$, y a ningún otro lugar.

> **Laboratorio interactivo: Las envolventes de una sucesión**
>
> Elige una sucesión y mueve «desde $n$». La franja sombreada es la cola que queda; las líneas son su techo $a_n=\sup_{k\ge n}x_k$ y su piso $b_n=\inf_{k\ge n}x_k$. Al correr la cola, el techo baja y el piso sube hasta el límite superior y el inferior.
>
> Se usa en la página: https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#01-lab-2

**Proposición 1.3**. Sea $(x_n)$ una sucesión real. Entonces $\liminf x_n \le \limsup x_n$, y $(x_n)$ tiene límite $L$ (finito o infinito) si y solo si $\liminf x_n=\limsup x_n=L$.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#prop-limsup-converge).** **Idea:** el piso de una cola nunca supera su techo, y una sucesión converge justo cuando el piso y el techo se juntan.

Para cada $n$, $b_n=\inf_{k\ge n}x_k\le x_n\le \sup_{k\ge n}x_k=a_n$. Si $m\le n$, entonces $b_m\le b_n\le a_n$, y si $m\ge n$, $b_m\le a_m\le a_n$. Así, todo $b_m$ es menor o igual que todo $a_n$, y tomando supremo en $m$ e ínfimo en $n$ queda $\liminf x_n\le\limsup x_n$.

Si los dos valen $L$ finito, como $b_n\le x_n\le a_n$ y $a_n\to L$, $b_n\to L$, el teorema del sándwich da $x_n\to L$. Recíprocamente, si $x_n\to L$, dado $\varepsilon>0$ hay un $N$ con $L-\varepsilon<x_k<L+\varepsilon$ para todo $k\ge N$; entonces $L-\varepsilon\le b_N\le a_N\le L+\varepsilon$, y como $\varepsilon$ es arbitrario, $\liminf x_n=\limsup x_n=L$. Los casos $L=\pm\infty$ se prueban igual, cambiando el intervalo por una semirrecta.

∎

**Observación 1.4**. Una manera práctica de leer el límite superior: $L=\limsup x_n$ (finito) si y solo si para todo $\varepsilon>0$

- a partir de cierto $n$, todos los términos cumplen $x_n<L+\varepsilon$ (el techo termina por debajo de $L+\varepsilon$), y
- hay infinitos términos con $x_n>L-\varepsilon$ (la sucesión regresa una y otra vez cerca de $L$).

## Sucesiones de conjuntos

Ahora los términos son conjuntos $A_1,A_2,\dots$, todos dentro de un conjunto grande $\Omega$ (el «universo»: la recta, el plano o el conjunto de resultados de un experimento). El caso más fácil es cuando los conjuntos solo crecen o solo decrecen.

**Definición 1.5** (sucesión monótona). Una sucesión de conjuntos $(A_n)$ es **creciente** si $A_n\subseteq A_{n+1}$ para todo $n$, y **decreciente** si $A_n\supseteq A_{n+1}$ para todo $n$. Su límite es

$$
\lim_{n} A_n=\bigcup_{n\ge1}A_n \ \text{ si crece} \qquad\qquad \lim_n A_n=\bigcap_{n\ge1}A_n \ \text{ si decrece},
$$

y se escribe $A_n\uparrow A$ o $A_n\downarrow A$.

**Ejemplo 1.6**. $A_n=\left[-3+\tfrac3n,\ 3-\tfrac3n\right]$ crece: $A_1=\{0\}$, $A_2=[-1.5,1.5]$, $A_3=[-2,2]$… Su límite es la unión, $(-3,3)$. Todos los $A_n$ son cerrados, pero el límite es abierto: los extremos $\pm3$ nunca entran.

**Ejemplo 1.7**. $A_n=\left(-1,\ \tfrac1n\right)$ decrece y su límite es $\bigcap_n(-1,1/n)=(-1,0]$. El $0$ está en todos los $A_n$ porque $0<1/n$; un $x>0$ queda fuera en cuanto $1/n\le x$.

Cuando la sucesión no es monótona, la fabricamos monótona, igual que con los números: la intersección de una cola es el «piso» y la unión de una cola es el «techo».

$$
B_n=\bigcap_{k\ge n}A_k \ \ (\text{crece}) \qquad\qquad C_n=\bigcup_{k\ge n}A_k \ \ (\text{decrece})
$$

**Definición 1.8** (límite superior e inferior de conjuntos). Para una sucesión de conjuntos $(A_n)$,

$$
\liminf_{n\to\infty} A_n=\bigcup_{n\ge1}\ \bigcap_{k\ge n}A_k, \qquad
\limsup_{n\to\infty} A_n=\bigcap_{n\ge1}\ \bigcup_{k\ge n}A_k .
$$

Si los dos coinciden, la sucesión **tiene límite** y $\lim A_n$ es ese conjunto común.

La fórmula se lee mejor punto a punto, que es lo que hace el primer laboratorio.

**Teorema 1.9** (lectura punto a punto). Sea $(A_n)$ una sucesión de subconjuntos de $\Omega$ y $x\in\Omega$.

1. $x\in\limsup A_n$ si y solo si $x$ pertenece a **infinitos** $A_n$.
2. $x\in\liminf A_n$ si y solo si $x$ pertenece a **todos los $A_n$ a partir de cierto $n$**.

En particular $\liminf A_n\subseteq\limsup A_n$.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#teo-puntos).** **Idea:** traducir cada símbolo. Una intersección $\bigcap_n$ es «para todo $n$» y una unión $\bigcup_k$ es «existe $k$».

1. $x\in\bigcap_{n}\bigcup_{k\ge n}A_k$ dice: para todo $n$ existe $k\ge n$ con $x\in A_k$. Es decir, por lejos que miremos siempre hay otro $A_k$ que contiene a $x$: $x$ está en infinitos $A_k$. Y si $x$ está en infinitos, para cualquier $n$ alguno de ellos tiene índice $k\ge n$.
2. $x\in\bigcup_n\bigcap_{k\ge n}A_k$ dice: existe $n$ tal que para todo $k\ge n$, $x\in A_k$. Eso es exactamente «está en todos a partir de $n$».

Si $x$ está en todos los $A_k$ a partir de $n$, está en infinitos, así que $\liminf A_n\subseteq\limsup A_n$.

∎

**Observación 1.10**. En probabilidad, $\limsup A_n$ se lee «ocurre $A_n$ infinitas veces» (en inglés *infinitely often*, abreviado i.o.) y $\liminf A_n$ se lee «a partir de cierto momento, ocurre siempre». Los dos eventos aparecen en el lema de Borel–Cantelli del capítulo 3.

## La función indicadora: conjuntos que se vuelven números

Hay una manera de convertir cualquier pregunta sobre conjuntos en una pregunta sobre números: escribir un 1 donde el punto está y un 0 donde no está. Es la historia de 1 y 0 que muestra el primer laboratorio.

**Definición 1.11** (función indicadora). La **función indicadora** (*indicator function*, también llamada función característica) de $A\subseteq\Omega$ es

$$
\mathbf 1_A(x)=\begin{cases}1 & \text{si } x\in A\\ 0 & \text{si } x\notin A.\end{cases}
$$

También se escribe $\chi_A$ o $\mathbb I_A$.

Las operaciones con conjuntos se vuelven cuentas. Compruébalo en el laboratorio antes de leer las fórmulas:

> **Laboratorio interactivo: Conjuntos que se vuelven números**
>
> Mueve los extremos de $A$ y de $B$ dentro de $\Omega=[0,10]$ y elige una operación. Las tres gráficas son las indicadoras de $A$, de $B$ y del resultado; abajo está la cuenta que da la indicadora del resultado a partir de las otras dos.
>
> Se usa en la página: https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#01-lab-3

$$
\mathbf 1_{A\cap B}=\mathbf 1_A\,\mathbf 1_B=\min(\mathbf 1_A,\mathbf 1_B),\qquad
\mathbf 1_{A\cup B}=\max(\mathbf 1_A,\mathbf 1_B)=\mathbf 1_A+\mathbf 1_B-\mathbf 1_A\mathbf 1_B,\qquad
\mathbf 1_{A^c}=1-\mathbf 1_A .
$$

**Proposición 1.12**. Para toda sucesión de conjuntos $(A_n)$ y todo $x\in\Omega$,

$$
\mathbf 1_{\limsup A_n}(x)=\limsup_{n\to\infty}\mathbf 1_{A_n}(x), \qquad \mathbf 1_{\liminf A_n}(x)=\liminf_{n\to\infty}\mathbf 1_{A_n}(x).
$$

En consecuencia, $A_n\to A$ si y solo si $\mathbf 1_{A_n}(x)\to\mathbf 1_A(x)$ para cada $x$.

**Demostración · [Proposición 1.12](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#prop-indicadora-lim).** **Idea:** una sucesión de ceros y unos tiene límite superior 1 exactamente cuando tiene infinitos unos.

La sucesión $\mathbf 1_{A_n}(x)$ solo toma los valores 0 y 1. Su límite superior es 1 si hay infinitos unos y 0 si no; por el [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#teo-puntos), hay infinitos unos si y solo si $x\in\limsup A_n$. Su límite inferior es 1 si a partir de cierto $n$ todos son unos, y 0 si hay infinitos ceros; de nuevo por el [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#teo-puntos), eso es $x\in\liminf A_n$. La última afirmación sale de la [Proposición 1.3](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#prop-limsup-converge): $\mathbf 1_{A_n}(x)$ converge si y solo si su límite inferior y superior coinciden.

∎

## Ejemplos resueltos

**Ejemplo 1.13**. **Dos conjuntos que se turnan.** Sea $A_n=[0,2]$ si $n$ es impar y $A_n=[1,3]$ si $n$ es par.

- Un $x\in[1,2]$ está en todos los $A_n$: está en el límite inferior.
- Un $x\in[0,1)$ está en los impares y no en los pares: aparece infinitas veces, pero también falta infinitas veces. Lo mismo para $x\in(2,3]$.
- Un $x$ fuera de $[0,3]$ no está en ninguno.

Por el [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#teo-puntos), $\liminf A_n=[1,2]$ y $\limsup A_n=[0,3]$. La sucesión no tiene límite.

**Ejemplo 1.14**. **Múltiplos.** Sea $A_n=\{\dots,-2n,-n,0,n,2n,\dots\}$, los enteros múltiplos de $n$. El $0$ está en todos. Un entero $m\neq0$ es múltiplo de $n$ solo si $n\le|m|$, así que está en finitos $A_n$. Por lo tanto $\liminf A_n=\limsup A_n=\{0\}$: la sucesión tiene límite, $\{0\}$, aunque no es monótona.

**Ejemplo 1.15**. **Un borde que parpadea.** Sea $A_n=\left[0,\ 1+\tfrac{(-1)^n}{n}\right]$: los pares van un poco más allá de 1 y los impares se quedan un poco antes.

- Si $0\le x<1$, a partir de cierto $n$ se cumple $1-\frac1n> x$, y entonces $x$ está en todos los $A_n$.
- El punto $x=1$ está en los pares y falta en los impares.
- Si $x>1$, está solo en los pares con $\frac1n\ge x-1$, que son finitos.

Así $\liminf A_n=[0,1)$ y $\limsup A_n=[0,1]$. Todo se decide en un único punto, el $1$.

**Ejemplo 1.16**. **El barrido.** Parte $[0,1]$ en mitades, después en cuartos, después en octavos, y recorre los pedazos de izquierda a derecha: $A_1=[0,1]$, $A_2=[0,\tfrac12]$, $A_3=[\tfrac12,1]$, $A_4=[0,\tfrac14]$, … Cada pedazo es más chico que el anterior, pero cada $x\in[0,1]$ cae en un pedazo de cada pasada, y cae fuera de los demás. Por lo tanto $\limsup A_n=[0,1]$ y $\liminf A_n=\varnothing$. Volveremos a este ejemplo en el capítulo 8: es la sucesión que converge «en medida» pero no en ningún punto.

### Práctica (en el navegador): Envolventes en Desmos

Abre la [calculadora gráfica de Desmos](https://www.desmos.com/calculator), gratuita y sin registro, y escribe estas líneas, una por renglón:

```
n=[1...60]
x(k)=(-1)^k(1+1/k)
(n,x(n))
```

Agrega después la cola desde un $m$ que puedas mover con un deslizador:

```
m=1
(n,max(x([m...80]))){n>=m}
(n,min(x([m...80]))){n>=m}
```

Mueve el deslizador de $m$ de 1 a 50 y cambia la definición de `x(k)` por `sin(k)` o por `mod(k,3)`.

**Qué observar:** al aumentar $m$, el máximo de la cola nunca sube y el mínimo nunca baja. Con $(-1)^k(1+1/k)$ se acercan a $1$ y a $-1$. Con $\sin(k)$ se quedan cerca de $1$ y de $-1$ aunque la sucesión no se repite nunca.

## En la práctica

> **En la práctica.** **Eventos que se repiten.** Si $A_n$ es «el precio de una acción cierra por encima de 100 el día $n$», entonces $\limsup A_n$ es «cierra por encima de 100 infinitos días» y $\liminf A_n$ es «a partir de algún día, cierra siempre por encima de 100». Los modelos de riesgo preguntan justo eso: si una pérdida grande ocurrirá una y otra vez o terminará por desaparecer. En aprendizaje automático, la convergencia de un algoritmo estocástico se suele demostrar probando que el evento «el error supera $\varepsilon$» ocurre solo finitas veces, es decir, que tiene probabilidad cero el $\limsup$ de esos eventos.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula $\limsup$ y $\liminf$ de $x_n=\dfrac{(-1)^n n}{n+1}$.

**Pista.** Separa los términos pares de los impares y calcula el límite de cada grupo.

**Solución.** Los pares son $\frac{n}{n+1}\to1$ y los impares $-\frac{n}{n+1}\to-1$. Toda cola contiene términos de los dos grupos, así que $\limsup x_n=1$ y $\liminf x_n=-1$.

**Ejercicio 1.2** ★☆☆. Sea $A_n=\left[\tfrac1n,\ 2+\tfrac1n\right]$. ¿Es monótona? Calcula $\liminf A_n$ y $\limsup A_n$.

**Pista.** No es creciente ni decreciente. Usa la lectura punto a punto: ¿qué pasa con $x=0$, con $x=2$ y con $x=1$?

**Solución.** No es monótona: el extremo izquierdo baja (crece el conjunto por la izquierda) y el derecho también baja (decrece por la derecha). Un $x\in(0,2]$ cumple $\frac1n\le x\le 2+\frac1n$ a partir de cierto $n$, así que está en todos desde ahí. El $0$ no está en ninguno. Un $x\in(2,3]$ está solo mientras $\frac1n\ge x-2$, finitas veces. Resultado: $\liminf A_n=\limsup A_n=(0,2]$, y la sucesión tiene límite.

**Ejercicio 1.3** ★★☆. Demuestra las leyes de De Morgan para límites: $\left(\limsup A_n\right)^c=\liminf A_n^c$ y $\left(\liminf A_n\right)^c=\limsup A_n^c$.

**Pista.** Usa la lectura punto a punto: «no estar en infinitos $A_n$» es lo mismo que «estar en $A_n^c$ a partir de cierto $n$».

**Solución.** $x\notin\limsup A_n$ si y solo si $x$ está solo en finitos $A_n$, si y solo si existe $N$ con $x\notin A_n$ para todo $n\ge N$, si y solo si $x\in A_n^c$ para todo $n\ge N$, que es $x\in\liminf A_n^c$. La segunda igualdad sale de aplicar la primera a la sucesión $A_n^c$ y tomar complementos.

**Ejercicio 1.4** ★★☆. Sean $A$ y $B$ dos conjuntos y $A_n=A$ si $n$ es par, $A_n=B$ si $n$ es impar. Calcula $\liminf A_n$ y $\limsup A_n$ en términos de $A$ y $B$. ¿Cuándo tiene límite la sucesión?

**Pista.** Un punto está en todos a partir de cierto $n$ solo si está en los dos conjuntos.

**Solución.** $\liminf A_n=A\cap B$ y $\limsup A_n=A\cup B$. La sucesión tiene límite si y solo si $A\cap B=A\cup B$, es decir, si $A=B$. El [Ejemplo 1.13](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html#ej-alternan) es el caso $A=[1,3]$, $B=[0,2]$.

**Ejercicio 1.5** ★★☆. Demuestra que $\limsup(A_n\cup B_n)=\limsup A_n\cup\limsup B_n$. ¿Vale lo mismo con $\liminf$? Da una prueba o un contraejemplo.

**Pista.** Para la unión: si un punto está en infinitos $A_n\cup B_n$, ¿puede estar solo en finitos $A_n$ y en finitos $B_n$? Para el contraejemplo con $\liminf$, prueba con conjuntos que se turnan.

**Solución.** Si $x$ está en infinitos $A_n\cup B_n$, cada uno de esos índices pone a $x$ en $A_n$ o en $B_n$, así que uno de los dos grupos de índices es infinito: $x\in\limsup A_n\cup\limsup B_n$. La otra inclusión es inmediata. Con $\liminf$ solo vale $\liminf A_n\cup\liminf B_n\subseteq\liminf(A_n\cup B_n)$: si $A_n=[0,1]$ en los pares y $\varnothing$ en los impares, y $B_n$ al revés, entonces $A_n\cup B_n=[0,1]$ siempre, pero $\liminf A_n=\liminf B_n=\varnothing$.

**Ejercicio 1.6** ★★★. Sea $(x_n)$ una sucesión real y $A_n=(-\infty,x_n]$. Demuestra que $(-\infty,\liminf x_n)\subseteq\liminf A_n\subseteq(-\infty,\liminf x_n]$ y encuentra un ejemplo donde la primera inclusión es estricta y otro donde la segunda es estricta.

**Pista.** $t\in A_n$ si y solo si $t\le x_n$. Usa la definición de $\liminf x_n$ como supremo de los pisos de las colas.

**Solución.** Llama $L=\liminf x_n$. Si $t<L$, como $b_n=\inf_{k\ge n}x_k\uparrow L$, existe $n$ con $b_n>t$, y entonces $t<x_k$ para todo $k\ge n$: $t\in\liminf A_n$. Si $t\in\liminf A_n$, existe $n$ con $t\le x_k$ para todo $k\ge n$, así que $t\le b_n\le L$. Con $x_n=1/n$, $L=0$ y $0\le x_n$ siempre, así que $0\in\liminf A_n$: la primera inclusión es estricta. Con $x_n=-1/n$, $L=0$ pero $0>x_n$ para todo $n$, así que $0\notin\liminf A_n$: la segunda es estricta.

## Con la IA

### Prompt para la IA: Otro ejemplo, paso a paso

```
Dame una sucesión de subconjuntos de la recta real que no sea monótona y cuyo límite superior e inferior sean distintos. Antes de darme la respuesta, pídeme que yo calcule los dos límites usando la lectura punto a punto (un punto está en el límite superior si pertenece a infinitos conjuntos, y en el inferior si pertenece a todos a partir de cierto índice). Después corrige mi respuesta.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir una demostración de que el complemento del límite superior de una sucesión de conjuntos es el límite inferior de los complementos. Revísala línea por línea: señala cualquier paso que no esté justificado, pero no me des la demostración completa hasta que yo lo pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué problema quería resolver Henri Lebesgue en su tesis de 1902 y por qué la integral de Riemann no le alcanzaba?
   Pista: busca «Intégrale, longueur, aire».
2. ¿Qué es la recta real extendida $\overline{\mathbb R}=[-\infty,+\infty]$ y qué operaciones con $\infty$ están permitidas en teoría de la medida?
   Pista: fíjate en $0\cdot\infty$.
3. ¿Qué son los límites de Kuratowski de una sucesión de conjuntos en un espacio métrico y en qué se diferencian de los de este capítulo?
4. ¿Qué significa que un conjunto sea numerable y por qué el conjunto de los números racionales lo es?

## Pruébate

### Pruébate

- **Si $x_n\to 5$, ¿cuánto valen $\limsup x_n$ y $\liminf x_n$?**
  Respuesta: Los dos valen 5: una sucesión converge justo cuando su límite superior e inferior coinciden.
- **¿Puede ser $\limsup A_n=\varnothing$ si todos los $A_n$ son no vacíos?**
  Respuesta: Sí. Con $A_n=[n,n+1]$ cada punto está en a lo sumo dos conjuntos, así que ninguno está en infinitos.
- **Para una sucesión creciente, ¿qué relación hay entre $\liminf A_n$, $\limsup A_n$ y $\bigcup A_n$?**
  Respuesta: Son iguales: un punto que entra en algún $A_n$ ya no sale.
- **¿Qué valores puede tomar $\limsup_n \mathbf 1_{A_n}(x)$?**
  Respuesta: Solo 0 o 1, según $x$ esté en finitos o en infinitos $A_n$.
- **En el barrido de $[0,1]$, ¿por qué el límite inferior es vacío?**
  Respuesta: Porque en cada pasada el pedazo que contiene a $x$ es uno solo, y los demás pedazos de esa pasada no lo contienen: $x$ falta infinitas veces.

---

# σ-álgebras: qué conjuntos se pueden medir

*No se puede medir todo. Antes de medir hay que elegir qué conjuntos se miden, y esa elección tiene reglas: si sé medir un conjunto sé medir su complemento, y si sé medir una sucesión de conjuntos sé medir su unión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/02-sigma-algebras.html.

## La idea: no se puede medir todo

Queremos una regla que le asigne a cada subconjunto de $[0,1]$ su «longitud». Le pedimos tres cosas razonables:

1. que un intervalo $(a,b]$ mida $b-a$;
2. que si partimos un conjunto en una sucesión de pedazos disjuntos, la longitud del todo sea la suma de las longitudes de los pedazos;
3. que mover un conjunto (trasladarlo, dando la vuelta al llegar a 1) no cambie su longitud.

Parece poco pedir, y sin embargo es imposible hacerlo **para todos** los subconjuntos de $[0,1]$: en el capítulo 4 construiremos un conjunto raro, el conjunto de Vitali, al que ninguna regla con esas tres propiedades le puede dar una longitud. La salida no es renunciar a medir, sino **elegir de antemano qué conjuntos vamos a medir**, y medir solo esos. Los llamaremos conjuntos medibles.

¿Qué familia elegir? No cualquiera sirve. Si sé la longitud de $A$, quiero saber la de «no $A$»; si sé la de $A$ y la de $B$, quiero saber la de «$A$ o $B$». Y como todo el capítulo 1 trató de límites, quiero algo más: si sé medir $A_1, A_2, A_3,\dots$, quiero medir «alguno de ellos», que es la unión $\bigcup_n A_n$. Por ejemplo, el conjunto de los racionales de $[0,1]$ es una unión de una sucesión de puntos, y cada punto tiene longitud cero; para decir que los racionales miden cero, la familia tiene que contener esa unión.

> **Imagínalo así.** Piensa en un instrumento que responde preguntas de sí o no sobre el resultado de un experimento: «¿cayó en $A$?». Si el instrumento puede responder «¿cayó en $A$?», también puede responder «¿no cayó en $A$?»: basta invertir la respuesta. Si responde «¿cayó en $A$?» y «¿cayó en $B$?», también responde «¿cayó en $A$ o en $B$?». Una σ-álgebra es la lista completa de preguntas que el instrumento sabe responder, y las reglas dicen que esa lista no tiene huecos.

*Diagrama: Las tres reglas de una σ-álgebra. La tercera, con infinitos conjuntos, es la que necesitan los límites del capítulo 1 y la que distingue a una σ-álgebra de un álgebra.* ([ver el diagrama](https://aaramirez.github.io/medida/02-sigma-algebras.html#02-cerraduras))

¿Por qué uniones de una **sucesión** y no de cualquier familia? Porque todo conjunto es la unión de sus puntos. Si la familia contuviera los puntos y fuera cerrada bajo uniones de cualquier tamaño, contendría todos los subconjuntos, y volveríamos al problema de Vitali. Las uniones numerables son justo lo que necesitan los límites, y nada más.

> **Laboratorio interactivo: Si sé medir estos, ¿qué más sé medir?**
>
> Toca las casillas para decidir qué puntos de $\Omega=\{1,\dots,8\}$ están en cada conjunto $G_1$, $G_2$, $G_3$: son los conjuntos que «sé medir». La fila «átomo» agrupa los puntos que ningún $G_i$ separa. Arma también un conjunto de prueba $T$ en la última fila y mira si quedó dentro de lo que se puede medir.
>
> Se usa en la página: https://aaramirez.github.io/medida/02-sigma-algebras.html#02-lab-1

Juega un rato con el laboratorio antes de seguir. Vas a notar dos cosas que el capítulo demuestra después: lo que se puede medir son exactamente las uniones de átomos, y su número es siempre una potencia de 2.

## Familias de conjuntos

Desde aquí trabajamos dentro de un conjunto fijo $\Omega$, el universo. Una **familia de conjuntos** (*family of sets*, también colección o clase) es un conjunto cuyos elementos son subconjuntos de $\Omega$. La familia de **todos** los subconjuntos se llama **partes de $\Omega$** (*power set*) y se escribe $\mathcal P(\Omega)$. Una familia $\mathcal C$ es entonces un subconjunto de $\mathcal P(\Omega)$; usamos letras caligráficas, $\mathcal C$, $\mathcal F$, $\mathcal A$, para no confundir familias con conjuntos.

Si $\Omega=\{1,2,3\}$, entonces

$$
\mathcal P(\Omega)=\{\varnothing,\{1\},\{2\},\{3\},\{1,2\},\{1,3\},\{2,3\},\Omega\}
$$

tiene $2^3=8$ elementos. En general, si $\Omega$ tiene $n$ puntos, $\mathcal P(\Omega)$ tiene $2^n$: cada subconjunto se arma decidiendo, punto por punto, si entra o no.

Diremos que una familia es **cerrada bajo** (*closed under*) una operación cuando aplicar la operación a conjuntos de la familia da otra vez un conjunto de la familia. Todas las definiciones del capítulo son listas de operaciones bajo las que una familia es cerrada.

### Semianillos: los intervalos $(a,b]$

Empecemos por los conjuntos más simples cuya longitud conocemos: los intervalos. Elegimos los semiabiertos $(a,b]$ porque encajan sin dejar huecos ni repetir puntos: $(0,1]\cup(1,2]=(0,2]$, y los dos pedazos no comparten nada.

**Definición 2.1** (semianillo). Una familia $\mathcal S\subseteq\mathcal P(\Omega)$ es un **semianillo** (*semiring*) si

1. $\varnothing\in\mathcal S$;
2. si $A,B\in\mathcal S$, entonces $A\cap B\in\mathcal S$;
3. si $A,B\in\mathcal S$, la diferencia $A\setminus B$ es una unión finita de conjuntos de $\mathcal S$ disjuntos dos a dos: $A\setminus B=C_1\cup\dots\cup C_m$ con $C_i\in\mathcal S$ y $C_i\cap C_j=\varnothing$ si $i\neq j$.

**Ejemplo 2.2** (los intervalos semiabiertos). Sea $\mathcal I=\{(a,b]: a,b\in\mathbb R,\ a\le b\}$, donde $(a,a]=\varnothing$. Es un semianillo de $\Omega=\mathbb R$:

- $\varnothing=(0,0]\in\mathcal I$.
- $(a,b]\cap(c,d]=(\max(a,c),\ \min(b,d)]$, que es otro intervalo semiabierto (vacío si $\max(a,c)\ge\min(b,d)$).
- Si $c<d$, quitar $(c,d]$ es quedarse con lo que está a la izquierda de $c$ o a la derecha de $d$:

$$
(a,b]\setminus(c,d]=\big(a,\ \min(b,c)\big]\ \cup\ \big(\max(a,d),\ b\big],\tag{2.1}
$$

dos intervalos semiabiertos (alguno puede ser vacío) que no se tocan, porque el primero está en $(-\infty,c]$ y el segundo en $(d,\infty)$. Si $c\ge d$, $(c,d]$ es vacío y la diferencia es $(a,b]$ mismo.

Por ejemplo, $(0,10]\setminus(3,5]=(0,3]\cup(5,10]$.

**Ejemplo 2.3** (contraejemplo: los intervalos abiertos). Los intervalos abiertos $(a,b)$ no forman un semianillo: $(0,3)\setminus(1,2)=(0,1]\cup[2,3)$, y este conjunto no es una unión finita disjunta de intervalos abiertos, porque una unión de abiertos es abierta y $(0,1]\cup[2,3)$ contiene a $1$ sin contener ningún intervalo abierto alrededor de él. Con los cerrados $[a,b]$ pasa lo mismo: $[0,3]\setminus[1,2]=[0,1)\cup(2,3]$ no es cerrado.

El semianillo es la familia mínima con la que se empieza a medir: sabemos la longitud de cada $(a,b]$, y la regla de las diferencias permite calcular la longitud de lo que sobra. En el capítulo 4, la medida de Lebesgue se construye a partir de este semianillo.

### Álgebras

Un semianillo no tiene complementos: el complemento de $(0,1]$ en $\mathbb R$ es $(-\infty,0]\cup(1,\infty)$, que no es un intervalo acotado. El primer paso es exigir complementos y uniones finitas.

**Definición 2.4** (álgebra). Una familia $\mathcal A\subseteq\mathcal P(\Omega)$ es un **álgebra** (*algebra*, también *field of sets*) si

1. $\Omega\in\mathcal A$;
2. si $A\in\mathcal A$, entonces $A^c\in\mathcal A$;
3. si $A,B\in\mathcal A$, entonces $A\cup B\in\mathcal A$.

Las tres reglas traen gratis las demás operaciones finitas.

**Proposición 2.5**. Si $\mathcal A$ es un álgebra y $A,B,A_1,\dots,A_n\in\mathcal A$, entonces $\varnothing$, $A\cap B$, $A\setminus B$, $A\,\triangle\,B$, $A_1\cup\dots\cup A_n$ y $A_1\cap\dots\cap A_n$ están en $\mathcal A$. En particular, toda álgebra es un semianillo.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-algebra-ops).** **Idea:** con complementos y uniones se escribe todo lo demás, gracias a De Morgan.

$\varnothing=\Omega^c$. Por De Morgan, $A\cap B=(A^c\cup B^c)^c$, que se obtiene con dos complementos, una unión y otro complemento. Luego $A\setminus B=A\cap B^c$ y $A\,\triangle\,B=(A\setminus B)\cup(B\setminus A)$. Las uniones e intersecciones de $n$ conjuntos salen por inducción: $A_1\cup\dots\cup A_n=(A_1\cup\dots\cup A_{n-1})\cup A_n$. Como $A\setminus B$ está en $\mathcal A$, es una unión disjunta de un solo conjunto de $\mathcal A$, y $\mathcal A$ cumple la definición de semianillo.

∎

**Ejemplo 2.6** (finitos y cofinitos). Sea $\Omega$ cualquier conjunto y $\mathcal A=\{A\subseteq\Omega: A \text{ es finito o } A^c \text{ es finito}\}$. Es un álgebra. $\Omega$ está, porque su complemento $\varnothing$ es finito. La regla del complemento es simétrica. Para la unión: si $A$ y $B$ son finitos, $A\cup B$ es finito; si uno de los dos, digamos $A$, tiene complemento finito, entonces $(A\cup B)^c\subseteq A^c$ es finito.

**Ejemplo 2.7** (contraejemplo: uniones de intervalos acotados). La familia de las uniones finitas de intervalos acotados $(a,b]$ es cerrada bajo uniones, intersecciones y diferencias, pero no es un álgebra: no contiene a $\Omega=\mathbb R$, que no es acotado. Agregar solo las semirrectas $(a,\infty)$ no alcanza, porque el complemento de $(0,1]$ es $(-\infty,0]\cup(1,\infty)$, y el pedazo $(-\infty,0]$ sigue faltando. Hay que agregar las dos semirrectas, como en la proposición siguiente.

Para pasar del semianillo de los intervalos a un álgebra, permitimos extremos infinitos: $\overline{\mathcal I}=\{(a,b]: -\infty\le a\le b\le+\infty\}$, con la convención de que $(a,+\infty]$ quiere decir $(a,+\infty)$. Así entran las semirrectas $(-\infty,b]$ y $(a,\infty)$ y la recta entera $\mathbb R=(-\infty,+\infty)$. La fórmula [(2.1)](https://aaramirez.github.io/medida/02-sigma-algebras.html#eq:diferencia-intervalos) sigue valiendo, de modo que $\overline{\mathcal I}$ es un semianillo que contiene a $\Omega$.

**Proposición 2.8** (el álgebra de un semianillo). Sea $\mathcal S$ un semianillo con $\Omega\in\mathcal S$. La familia $\mathcal A$ de las uniones finitas disjuntas de conjuntos de $\mathcal S$ es un álgebra. En particular, las uniones finitas disjuntas de intervalos $(a,b]$ con $-\infty\le a\le b\le+\infty$ forman un álgebra de $\mathbb R$, que llamaremos $\mathcal A_0$.

**Demostración · [Proposición 2.8](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-algebra-semianillo).** **Idea:** primero intersecciones (se reparten como un producto), después complementos (cada pedazo tiene un complemento que se parte en pocos pedazos) y al final uniones, por De Morgan.

*Intersecciones.* Si $A=\bigcup_i S_i$ y $B=\bigcup_j T_j$ son uniones finitas disjuntas, entonces $A\cap B=\bigcup_{i,j}(S_i\cap T_j)$. Cada $S_i\cap T_j$ está en $\mathcal S$ y estos pedazos son disjuntos, porque los $S_i$ lo son entre sí y los $T_j$ también. Así $A\cap B\in\mathcal A$, y por inducción $\mathcal A$ es cerrada bajo intersecciones finitas.

*Complementos.* Para $S\in\mathcal S$, $S^c=\Omega\setminus S$ es, por la regla 3 del semianillo, una unión finita disjunta de conjuntos de $\mathcal S$: $S^c\in\mathcal A$. Si $A=S_1\cup\dots\cup S_n$, entonces $A^c=S_1^c\cap\dots\cap S_n^c$ es una intersección finita de elementos de $\mathcal A$, y está en $\mathcal A$.

*Uniones.* $A\cup B=(A^c\cap B^c)^c$. Además $\Omega\in\mathcal S\subseteq\mathcal A$. Para los intervalos basta aplicar esto a $\mathcal S=\overline{\mathcal I}$.

∎

El laboratorio siguiente es esta proposición en acción: por mucho que combines intervalos semiabiertos, el resultado vuelve a ser una unión finita de intervalos semiabiertos. Cambia el tipo a «abiertos» para ver por qué los abiertos no sirven.

> **Laboratorio interactivo: El álgebra de los intervalos $(a,b]$**
>
> $A$ es la unión de dos intervalos y $B$ es un intervalo. Mueve los extremos y elige una operación: el lab escribe el resultado como unión disjunta de intervalos y avisa si algún pedazo deja de ser del tipo elegido. El dibujo muestra la parte de la recta entre $-1{,}5$ y $11{,}5$; una flecha indica que el conjunto sigue hasta $\pm\infty$.
>
> Se usa en la página: https://aaramirez.github.io/medida/02-sigma-algebras.html#02-lab-2

### σ-álgebras

Un álgebra todavía no basta para los límites. En $\mathcal A_0$ están los intervalos $\left(-\tfrac1n,0\right]$, y su intersección es el punto $\{0\}$, que no es una unión finita de intervalos semiabiertos no degenerados. Agregamos la regla de las sucesiones.

**Definición 2.9** (σ-álgebra). Una familia $\mathcal F\subseteq\mathcal P(\Omega)$ es una **σ-álgebra** (*σ-algebra*, también *σ-field* o σ-campo) si

1. $\Omega\in\mathcal F$;
2. si $A\in\mathcal F$, entonces $A^c\in\mathcal F$;
3. si $A_1,A_2,\dots\in\mathcal F$, entonces $\bigcup_{n=1}^{\infty}A_n\in\mathcal F$.

El par $(\Omega,\mathcal F)$ se llama **espacio medible** (*measurable space*) y los elementos de $\mathcal F$, **conjuntos medibles** (*measurable sets*). En probabilidad se les dice **eventos** (*events*).

En análisis, la letra σ indica «numerable»: viene del alemán *Summe* (suma), porque las uniones se pensaban como sumas de conjuntos. La regla 3 habla de una sucesión infinita, pero incluye las uniones finitas: $A\cup B=A\cup B\cup\varnothing\cup\varnothing\cup\cdots$.

**Proposición 2.10**. Si $\mathcal F$ es una σ-álgebra, entonces es un álgebra y, para toda sucesión $(A_n)$ en $\mathcal F$, también están en $\mathcal F$ la intersección $\bigcap_{n=1}^{\infty}A_n$, el límite superior $\limsup A_n$, el límite inferior $\liminf A_n$ y el límite $\lim A_n$ cuando existe (en particular el de toda sucesión monótona).

**Demostración · [Proposición 2.10](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-sigma-ops).** **Idea:** De Morgan convierte uniones numerables en intersecciones numerables, y los límites de conjuntos son uniones de intersecciones.

$\varnothing=\Omega^c\in\mathcal F$, y $A\cup B=A\cup B\cup\varnothing\cup\cdots\in\mathcal F$, así que $\mathcal F$ es un álgebra. Por De Morgan, $\bigcap_n A_n=\left(\bigcup_n A_n^c\right)^c\in\mathcal F$. Por la [Definición 1.8](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-conj), $\limsup A_n=\bigcap_{n}C_n$ con $C_n=\bigcup_{k\ge n}A_k\in\mathcal F$, y $\liminf A_n=\bigcup_n B_n$ con $B_n=\bigcap_{k\ge n}A_k\in\mathcal F$. Cuando el límite existe es igual a cualquiera de los dos. Para una sucesión monótona, la [Definición 1.5](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-monotona) da el límite como una unión o una intersección de los $A_n$.

∎

**Ejemplo 2.11** (contraejemplo: un álgebra que no es σ-álgebra). En $\Omega=\mathbb N$, el álgebra de los finitos y cofinitos del [Ejemplo 2.6](https://aaramirez.github.io/medida/02-sigma-algebras.html#ej-finitos-cofinitos) no es una σ-álgebra: los conjuntos $\{2\},\{4\},\{6\},\dots$ son finitos, pero su unión, los pares, es infinita y su complemento, los impares, también. Del mismo modo, $\mathcal A_0$ no es σ-álgebra: $(0,1)=\bigcup_n\left(0,1-\tfrac1n\right]$ es una unión numerable de intervalos de $\mathcal A_0$, pero no está en $\mathcal A_0$, porque toda unión finita de intervalos $(a_i,b_i]$ con extremos derechos finitos contiene a su punto más a la derecha, $\max_i b_i$, y $(0,1)$ no tiene punto más a la derecha.

Si $\Omega$ es finito, las sucesiones de subconjuntos de $\Omega$ solo pueden tomar finitos valores distintos, así que toda unión numerable es en realidad una unión finita: **en un $\Omega$ finito, álgebra y σ-álgebra son lo mismo**. La diferencia aparece con infinitos puntos.

*Diagrama: Cada familia es un caso particular de la anterior: toda σ-álgebra es un álgebra y toda álgebra es un semianillo. Los ejemplos muestran que las inclusiones son estrictas.* ([ver el diagrama](https://aaramirez.github.io/medida/02-sigma-algebras.html#02-familias))

| Familia | Reglas | Ejemplo en $\mathbb R$ |
|---|---|---|
| Semianillo | $\varnothing$; intersecciones; diferencias en pocos pedazos | intervalos $(a,b]$ |
| Álgebra | $\Omega$; complementos; uniones finitas | uniones finitas de $(a,b]$ |
| σ-álgebra | $\Omega$; complementos; uniones numerables | borelianos $\mathcal B(\mathbb R)$ |

## La σ-álgebra generada

Casi nunca se describe una σ-álgebra elemento por elemento: se dice qué conjuntos queremos medir, por ejemplo los intervalos, y se toma la σ-álgebra más chica que los contiene. Para que «la más chica» tenga sentido necesitamos un resultado.

**Proposición 2.12**. Sea $\{\mathcal F_i: i\in I\}$ una familia cualquiera (finita, numerable o no numerable) de σ-álgebras de $\Omega$. Entonces su intersección $\bigcap_{i\in I}\mathcal F_i=\{A\subseteq\Omega: A\in\mathcal F_i \text{ para todo } i\}$ es una σ-álgebra.

**Demostración · [Proposición 2.12](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-interseccion-sigma).** **Idea:** cada regla se cumple en cada $\mathcal F_i$, así que se cumple en lo que tienen en común.

$\Omega$ está en todas las $\mathcal F_i$, luego en la intersección. Si $A$ está en todas, $A^c$ está en todas, porque cada una es cerrada bajo complementos. Si cada $A_n$ está en todas, para cada $i$ la unión $\bigcup_n A_n$ está en $\mathcal F_i$, luego en la intersección.

∎

La unión de dos σ-álgebras, en cambio, puede no serlo. En $\Omega=\{1,2,3\}$, $\mathcal F_1=\{\varnothing,\{1\},\{2,3\},\Omega\}$ y $\mathcal F_2=\{\varnothing,\{2\},\{1,3\},\Omega\}$ son σ-álgebras, pero $\mathcal F_1\cup\mathcal F_2$ contiene $\{1\}$ y $\{2\}$ y no contiene $\{1,2\}$.

**Definición 2.13** (σ-álgebra generada). Sea $\mathcal C\subseteq\mathcal P(\Omega)$ una familia cualquiera. La **σ-álgebra generada** (*generated σ-algebra*) por $\mathcal C$ es

$$
\sigma(\mathcal C)=\bigcap\big\{\mathcal F:\ \mathcal F \text{ es σ-álgebra y } \mathcal C\subseteq\mathcal F\big\},
$$

la intersección de todas las σ-álgebras de $\Omega$ que contienen a $\mathcal C$.

La intersección no es vacía porque $\mathcal P(\Omega)$ siempre está en la lista, y por la [Proposición 2.12](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-interseccion-sigma) el resultado es una σ-álgebra. A los conjuntos de $\mathcal C$ se les llama **generadores** (*generators*).

**Proposición 2.14**. Sean $\mathcal C$ y $\mathcal D$ familias de subconjuntos de $\Omega$.

1. $\mathcal C\subseteq\sigma(\mathcal C)$, y $\sigma(\mathcal C)$ es la σ-álgebra más chica con esa propiedad: si $\mathcal F$ es una σ-álgebra y $\mathcal C\subseteq\mathcal F$, entonces $\sigma(\mathcal C)\subseteq\mathcal F$.
2. Si $\mathcal C\subseteq\mathcal D$, entonces $\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$.
3. Si $\mathcal C\subseteq\sigma(\mathcal D)$ y $\mathcal D\subseteq\sigma(\mathcal C)$, entonces $\sigma(\mathcal C)=\sigma(\mathcal D)$.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada).** **Idea:** todo sale de que $\sigma(\mathcal C)$ es la intersección de todas las σ-álgebras que contienen a $\mathcal C$.

1. Cada $\mathcal F$ de la lista contiene a $\mathcal C$, luego la intersección también. Si $\mathcal F$ es una σ-álgebra con $\mathcal C\subseteq\mathcal F$, es una de las que se intersecan, y la intersección está contenida en cada una.
2. $\sigma(\mathcal D)$ es una σ-álgebra que contiene a $\mathcal D$, luego a $\mathcal C$. Por el punto 1, $\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$.
3. Por el punto 1, $\mathcal C\subseteq\sigma(\mathcal D)$ da $\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$, y la otra hipótesis da la otra inclusión.

∎

**Observación 2.15**. El punto 1 es la herramienta que más se usa en el libro, a veces llamada **principio de los buenos conjuntos** (*good sets principle*). Para probar que todos los conjuntos de $\sigma(\mathcal C)$ tienen cierta propiedad, se llama «buenos» a los que la tienen, se prueba que los buenos forman una σ-álgebra y que los generadores son buenos. Entonces $\sigma(\mathcal C)$ está contenida en los buenos, sin haber descrito nunca un elemento de $\sigma(\mathcal C)$.

El caso más simple: $\sigma(\{A\})=\{\varnothing,A,A^c,\Omega\}$. Esta familia es una σ-álgebra (compruébalo) que contiene a $A$, y toda σ-álgebra que contiene a $A$ contiene también a $A^c$, $\Omega$ y $\varnothing$.

### Particiones y átomos

Cuando los generadores parten $\Omega$ en pedazos, la σ-álgebra generada se describe completa.

**Teorema 2.16** (σ-álgebra de una partición). Sea $\{P_1,\dots,P_k\}$ una **partición** (*partition*) de $\Omega$: conjuntos no vacíos, disjuntos dos a dos, cuya unión es $\Omega$. Entonces

$$
\sigma(\{P_1,\dots,P_k\})=\big\{P_J:\ J\subseteq\{1,\dots,k\}\big\},
$$

donde $P_J=\bigcup_{i\in J}P_i$ es la unión de los pedazos con índice en $J$ (y $P_\varnothing=\varnothing$), y esta σ-álgebra tiene exactamente $2^k$ elementos. Los $P_i$ se llaman los **átomos** (*atoms*) de la σ-álgebra.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-particion).** **Idea:** las uniones de pedazos ya son cerradas bajo todas las operaciones, y cada una se arma eligiendo qué pedazos entran.

Llama $\mathcal U$ a la familia de la derecha. Es una σ-álgebra: $\Omega=P_{\{1,\dots,k\}}$; como los pedazos son disjuntos y cubren $\Omega$, el complemento de $P_J$ es $P_{J^c}$; y una unión de una sucesión $P_{J_1},P_{J_2},\dots$ es $P_J$ con $J=\bigcup_n J_n$. Además cada $P_i=P_{\{i\}}$ está en $\mathcal U$, así que $\sigma(\{P_1,\dots,P_k\})\subseteq\mathcal U$ por la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada). Recíprocamente, cada $P_J$ es una unión finita de generadores, luego está en $\sigma(\{P_1,\dots,P_k\})$.

Para contar: si $J\neq J'$, hay un $i$ en uno solo de los dos, y como $P_i\neq\varnothing$ y es disjunto de los demás, sus puntos están en uno solo de $P_J$, $P_{J'}$. Así $J\mapsto P_J$ es biyectiva y hay tantos conjuntos como subconjuntos de $\{1,\dots,k\}$: $2^k$.

∎

Si los generadores no forman una partición, se fabrica una: se agrupan los puntos que ningún generador separa. Es lo que hace la fila «átomo» del primer laboratorio.

**Proposición 2.17** (átomos de una familia finita). Sea $\mathcal C=\{C_1,\dots,C_m\}$ una familia finita de subconjuntos de $\Omega$. Para cada punto $x$, su **firma** es la lista de respuestas «¿$x\in C_1$?, …, ¿$x\in C_m$?». Los puntos con la misma firma forman un átomo:

$$
P=C_1^{\varepsilon_1}\cap C_2^{\varepsilon_2}\cap\dots\cap C_m^{\varepsilon_m},\qquad C^{1}=C,\ \ C^{0}=C^c .
$$

Los átomos no vacíos forman una partición de $\Omega$ y $\sigma(\mathcal C)$ es la σ-álgebra de esa partición. En particular, $\sigma(\mathcal C)$ tiene $2^k$ elementos, donde $k\le 2^m$ es el número de átomos no vacíos.

**Demostración · [Proposición 2.17](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-atomos-generadores).** **Idea:** cada átomo se fabrica con los generadores, y cada generador es una unión de átomos.

Cada punto tiene una sola firma, así que está en exactamente un átomo: los átomos no vacíos son disjuntos y cubren $\Omega$. Cada átomo es una intersección finita de generadores y de sus complementos, que están en $\sigma(\mathcal C)$; luego la σ-álgebra de la partición está contenida en $\sigma(\mathcal C)$. Recíprocamente, $C_j$ es la unión de los átomos con $\varepsilon_j=1$, así que cada generador está en la σ-álgebra de la partición, y por la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada) $\sigma(\mathcal C)$ también. Las dos son iguales, y el [Teorema 2.16](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-particion) da el número de elementos.

∎

Vuelve al primer laboratorio con esta proposición en mente: un conjunto $T$ está en $\sigma(\mathcal C)$ si y solo si no parte ningún átomo, es decir, si es una unión de átomos.

### Práctica (en el navegador): Generar una σ-álgebra con Python

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro. Borra el ejemplo, pega este programa y presiona «Run»:

```
omega = frozenset(range(1, 7))
gen = [frozenset({1, 2}), frozenset({2, 3, 4})]

F = {frozenset(), omega} | set(gen)
while True:
    nuevos = {omega - A for A in F} | {A | B for A in F for B in F}
    if nuevos.issubset(F):
        break
    F.update(nuevos)

print(len(F), "conjuntos")
for A in sorted(F, key=lambda A: (len(A), sorted(A))):
    print(sorted(A))
```

El programa agrega complementos y uniones hasta que ya no aparece nada nuevo. Después cambia la lista `gen`: agrega `frozenset({5})`, o deja un solo generador.

**Qué observar:** con los dos generadores salen 16 conjuntos, porque los átomos son $\{1\}$, $\{2\}$, $\{3,4\}$ y $\{5,6\}$. Al agregar $\{5\}$ salen 32. El número es siempre una potencia de 2, y los conjuntos más chicos de la lista (sin contar $\varnothing$) son los átomos.

## La σ-álgebra de Borel

En la recta real, la σ-álgebra que usaremos para medir longitudes es la generada por los abiertos. Un conjunto $U\subseteq\mathbb R$ es **abierto** (*open set*) si cada punto de $U$ tiene un intervalo $(x-\varepsilon,x+\varepsilon)$ alrededor contenido en $U$; un conjunto es **cerrado** (*closed set*) si su complemento es abierto.

**Definición 2.18** (σ-álgebra de Borel). La **σ-álgebra de Borel** (*Borel σ-algebra*) de $\mathbb R$ es la generada por los abiertos:

$$
\mathcal B(\mathbb R)=\sigma(\mathcal O),\qquad \mathcal O=\text{los abiertos de }\mathbb R.
$$

Sus elementos se llaman **borelianos** (*Borel sets*). La misma definición sirve en $\mathbb R^d$ o en cualquier espacio donde haya abiertos.

Los borelianos incluyen todo lo que uno puede describir con operaciones numerables a partir de intervalos:

- los abiertos y los cerrados (complementos de abiertos);
- cada punto: $\{x\}=\bigcap_n\left(x-\tfrac1n,x+\tfrac1n\right)$;
- todo conjunto numerable, como $\mathbb Q$, que es una unión numerable de puntos, y su complemento, los irracionales;
- los conjuntos **$G_\delta$** (*$G_\delta$ sets*), intersecciones numerables de abiertos, y los **$F_\sigma$** (*$F_\sigma$ sets*), uniones numerables de cerrados. Las letras vienen del alemán *Gebiet* (región) y *Durchschnitt* (intersección), y del francés *fermé* (cerrado) y *somme* (suma).

Un mismo conjunto puede tener muchas familias de generadores, y elegir bien cuál usar ahorra trabajo.

**Teorema 2.19** (generadores de los borelianos). Cada una de estas familias genera $\mathcal B(\mathbb R)$:

1. los cerrados;
2. los intervalos abiertos $(a,b)$;
3. los intervalos semiabiertos $(a,b]$;
4. las semirrectas $(-\infty,b]$, con $b\in\mathbb R$;
5. las semirrectas $(-\infty,q]$, con $q\in\mathbb Q$.

**Demostración · [Teorema 2.19](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-generadores-borel).** **Idea:** por el punto 3 de la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada), basta mostrar que los generadores de cada familia se fabrican con los de la otra mediante operaciones numerables. Lo hacemos en cadena, para volver al principio.

Escribimos $\mathcal O$ para los abiertos. Los cerrados son los complementos de los abiertos, y viceversa, así que generan lo mismo. Para el resto probamos

$$
\sigma(\mathcal O)\subseteq\sigma\{(a,b)\}\subseteq\sigma\{(a,b]\}\subseteq\sigma\{(-\infty,b]\}\subseteq\sigma\{(-\infty,q]: q\in\mathbb Q\}\subseteq\sigma(\mathcal O).
$$

- *Un abierto es una unión numerable de intervalos abiertos.* Sea $U$ abierto. Para cada $x\in U$ hay un $\varepsilon>0$ con $(x-\varepsilon,x+\varepsilon)\subseteq U$, y hay racionales $p,q$ con $x-\varepsilon<p<x<q<x+\varepsilon$. Entonces $U$ es la unión de todos los intervalos $(p,q)$ con $p,q\in\mathbb Q$ contenidos en $U$, y solo hay una cantidad numerable de pares de racionales. Así $\mathcal O\subseteq\sigma\{(a,b)\}$.
- $(a,b)=\bigcup_n\left(a,\ b-\tfrac1n\right]$.
- $(a,b]=(-\infty,b]\setminus(-\infty,a]$.
- Si $q_n$ son racionales que decrecen hacia $b$, entonces $(-\infty,b]=\bigcap_n(-\infty,q_n]$.
- $(-\infty,q]$ es cerrado, y los cerrados están en $\sigma(\mathcal O)$.

Cada paso, junto con la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada), da la inclusión correspondiente.

∎

**Observación 2.20**. El punto 5 dice que una familia **numerable** de conjuntos basta para generar todos los borelianos. Por eso la probabilidad de cualquier boreliano queda determinada por los números $P(X\le q)$, $q\in\mathbb Q$: es lo que hace la función de distribución de la estadística. Lo probaremos al final del capítulo con el teorema π-λ.

¿Es todo subconjunto de $\mathbb R$ un boreliano? No, pero los ejemplos no se pueden escribir con una fórmula: el conjunto de Vitali del capítulo 4 no es boreliano, y hay argumentos de cardinalidad que muestran que los borelianos son «pocos» comparados con $\mathcal P(\mathbb R)$.

## La σ-álgebra como información

Hay otra manera de leer una σ-álgebra, que es la que usa la probabilidad: **una σ-álgebra es lo que se sabe**. Un evento está en la σ-álgebra si, con la información disponible, puedo responder «¿ocurrió?».

Lanza una moneda tres veces. El universo tiene ocho resultados,

$$
\begin{aligned}\Omega=\{&CCC,\ CCS,\ CSC,\ CSS,\\ &SCC,\ SCS,\ SSC,\ SSS\},\end{aligned}
$$

donde C es cara y S es sello. Antes de lanzar no sé nada, y lo único que puedo responder es «¿ocurrió algo?» (sí, $\Omega$) o «¿no ocurrió nada?» (no, $\varnothing$). Después del primer lanzamiento sé si empezó en C o en S, y los átomos son $\{CCC,CCS,CSC,CSS\}$ y $\{SCC,SCS,SSC,SSS\}$. Después del segundo, los átomos son los cuatro grupos que comparten los dos primeros resultados. Después del tercero, cada resultado es un átomo y lo sé todo.

Llamamos $\mathcal F_k$ a la σ-álgebra cuyos átomos son los grupos de resultados que coinciden en los primeros $k$ lanzamientos. Por el [Teorema 2.16](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-particion), $\mathcal F_k$ tiene $2^{2^k}$ eventos: $2$, $4$, $16$ y $256$ para $k=0,1,2,3$. Y un evento $A$ «se sabe en el momento $k$» exactamente cuando $A\in\mathcal F_k$, es decir, cuando $A$ es una unión de átomos de $\mathcal F_k$.

- «El primer lanzamiento es cara» está en $\mathcal F_1$: con un lanzamiento visto ya sé si ocurrió.
- «Salen al menos dos caras» no está en $\mathcal F_2$: si vi C y después S, todavía puede ocurrir (CSC) o no (CSS). Está en $\mathcal F_3$.
- «Salen al menos dos caras» tampoco está en $\mathcal F_1$, pero el evento «salen al menos dos caras **en los dos primeros**» sí está en $\mathcal F_2$.

> **Laboratorio interactivo: Lo que se sabe después de $k$ lanzamientos**
>
> Elige un evento $A$ y mueve el deslizador de lanzamientos vistos. Cada caja es un átomo de $\mathcal F_k$; en azul, los resultados donde ocurre $A$. Una caja mezclada (punteada) tiene resultados donde $A$ ocurre y donde no: mientras haya una, $A$ todavía no se sabe. Lanza las monedas para jugar con un resultado real.
>
> Se usa en la página: https://aaramirez.github.io/medida/02-sigma-algebras.html#02-lab-3

Al pasar de $k$ a $k+1$ cada átomo se parte en dos, y todo evento que ya se sabía se sigue sabiendo: $\mathcal F_0\subseteq\mathcal F_1\subseteq\mathcal F_2\subseteq\mathcal F_3$. La información solo crece.

**Definición 2.21** (filtración). Una **filtración** (*filtration*) en $(\Omega,\mathcal F)$ es una sucesión creciente de σ-álgebras contenidas en $\mathcal F$:

$$
\mathcal F_0\subseteq\mathcal F_1\subseteq\mathcal F_2\subseteq\dots\subseteq\mathcal F .
$$

Se lee $\mathcal F_n$ como «la información disponible en el momento $n$».

La información también puede venir de una cantidad calculada, sin ver todo. Si $X$ es una función de $\Omega$ que toma finitos valores $x_1,\dots,x_m$, la **σ-álgebra generada por $X$** (*σ-algebra generated by X*) es

$$
\sigma(X)=\sigma\big(\{X=x_j\}:\ j=1,\dots,m\big),
$$

la información de quien solo conoce el valor de $X$. Sus átomos son los conjuntos $\{X=x_j\}$ no vacíos. En el capítulo 5 la definición se extiende a funciones con cualquier cantidad de valores.

**Ejemplo 2.22** (saber cuántas caras, sin saber cuáles). Sea $S_2$ el número de caras en los dos primeros lanzamientos. Sus átomos son $\{S_2=0\}$ (empieza con SS), $\{S_2=1\}$ (empieza con CS o con SC) y $\{S_2=2\}$ (empieza con CC), así que $\sigma(S_2)$ tiene $2^3=8$ eventos. Todos están en $\mathcal F_2$, que tiene 16, pero no al revés: «el primer lanzamiento es cara» está en $\mathcal F_2$ y no en $\sigma(S_2)$, porque saber que hubo una cara no dice si fue la primera o la segunda. Contar las caras es menos información que ver la sucesión.

### Práctica (en el navegador): Contar lo que se sabe

En el mismo compilador de Programiz (https://www.programiz.com/python-programming/online-compiler/), pega este programa y córrelo:

```
from itertools import product

n = 3
omega = list(product("CS", repeat=n))
A = {w for w in omega if w.count("C") >= 2}

for k in range(n + 1):
    atomos = {}
    for w in omega:
        atomos.setdefault(w[:k], set()).add(w)
    se_sabe = all(at.issubset(A) or at.isdisjoint(A) for at in atomos.values())
    print("k =", k, ":", len(atomos), "átomos,", 2 ** len(atomos), "eventos. ¿Se sabe A?", se_sabe)
```

Después cambia el evento: `A = {w for w in omega if w[0] == "C"}` (el primero es cara) y luego `A = {w for w in omega if w[0] == w[-1]}` (el primero y el último coinciden). Prueba también con `n = 4`.

**Qué observar:** el número de átomos se duplica con cada lanzamiento y el de eventos se eleva al cuadrado ($2,4,16,256$). «Al menos dos caras» solo se sabe al final; «el primero es cara» se sabe desde $k=1$; «el primero y el último coinciden» solo se sabe cuando se ve el último.

## Sistemas π y λ: el teorema de Dynkin

### El problema

En el capítulo 3 definiremos las probabilidades, y una pregunta aparecerá enseguida: si dos probabilidades $P$ y $Q$ coinciden en los generadores de una σ-álgebra, ¿coinciden en toda la σ-álgebra? Sería muy cómodo: bastaría comprobar que dos distribuciones dan la misma probabilidad a los intervalos para saber que son iguales.

La respuesta, en general, es **no**. En $\Omega=\{1,2,3,4\}$, sea $P$ la probabilidad que le da $\tfrac14$ a cada punto y $Q$ la que le da $\tfrac12$ a $1$ y a $4$ y nada a $2$ ni a $3$. Las dos le dan $\tfrac12$ a $\{1,2\}$ y $\tfrac12$ a $\{1,3\}$. Pero estos dos conjuntos separan todos los puntos, así que generan $\mathcal P(\Omega)$, y en $\{1\}=\{1,2\}\cap\{1,3\}$ las probabilidades difieren: $P(\{1\})=\tfrac14$ y $Q(\{1\})=\tfrac12$.

Lo que falló es que los generadores no eran cerrados bajo intersecciones. La familia de los conjuntos donde $P$ y $Q$ coinciden sí es cerrada bajo complementos y bajo uniones disjuntas, porque las probabilidades se restan y se suman, pero no hay ninguna razón para que sea cerrada bajo intersecciones. Esto lleva a dos tipos de familias.

**Definición 2.23** (π-sistema). Una familia $\mathcal P\subseteq\mathcal P(\Omega)$ no vacía es un **π-sistema** (*π-system*) si es cerrada bajo intersecciones: $A,B\in\mathcal P\implies A\cap B\in\mathcal P$.

La π es de «producto», porque en la indicadora una intersección es un producto: $\mathbf 1_{A\cap B}=\mathbf 1_A\mathbf 1_B$ ([Definición 1.11](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-indicadora)). Las semirrectas $(-\infty,b]$ forman un π-sistema, porque $(-\infty,a]\cap(-\infty,b]=(-\infty,\min(a,b)]$; los intervalos $(a,b]$ también. En cambio $\{\{1,2\},\{1,3\}\}$ no lo es.

**Definición 2.24** (λ-sistema). Una familia $\mathcal L\subseteq\mathcal P(\Omega)$ es un **λ-sistema** (*λ-system*, también **sistema de Dynkin**, *Dynkin system*) si

1. $\Omega\in\mathcal L$;
2. si $A,B\in\mathcal L$ y $A\subseteq B$, entonces $B\setminus A\in\mathcal L$;
3. si $A_1\subseteq A_2\subseteq\cdots$ están en $\mathcal L$, entonces $\bigcup_n A_n\in\mathcal L$.

La regla 1 pide $\Omega$, no $\varnothing$: con $\Omega$ y la regla 2 sale $\varnothing=\Omega\setminus\Omega$ y salen los complementos, $A^c=\Omega\setminus A$. Si en lugar de $\Omega$ se pidiera solo $\varnothing$, la familia $\{\varnothing\}$ cumpliría las tres reglas y no serviría para nada.

Toda σ-álgebra es un λ-sistema. El recíproco es falso: en $\Omega=\{1,2,3,4\}$,

$$
\mathcal L=\{\varnothing,\Omega,\{1,2\},\{3,4\},\{1,3\},\{2,4\}\}
$$

es un λ-sistema (compruébalo en el laboratorio de abajo) y no es una σ-álgebra, porque $\{1,2\}\cup\{1,3\}=\{1,2,3\}$ no está. Es exactamente la familia de conjuntos donde coinciden las probabilidades $P$ y $Q$ del ejemplo de arriba. Lo que le falta es ser π-sistema.

**Lema 2.25**. Una familia que es a la vez π-sistema y λ-sistema es una σ-álgebra.

**Demostración · [Lema 2.25](https://aaramirez.github.io/medida/02-sigma-algebras.html#lema-pi-lambda).** **Idea:** con intersecciones y complementos salen las uniones finitas, y una unión numerable es una unión creciente de uniones finitas.

Sea $\mathcal G$ π-sistema y λ-sistema. Contiene a $\Omega$, y si $A\in\mathcal G$, entonces $A^c=\Omega\setminus A\in\mathcal G$ por la regla 2 con $A\subseteq\Omega$. Para dos conjuntos, $A\cup B=(A^c\cap B^c)^c\in\mathcal G$, y por inducción las uniones finitas están en $\mathcal G$. Si $A_1,A_2,\dots\in\mathcal G$, los conjuntos $B_n=A_1\cup\dots\cup A_n$ están en $\mathcal G$ y crecen, así que $\bigcup_n A_n=\bigcup_n B_n\in\mathcal G$ por la regla 3.

∎

**Teorema 2.26** (teorema π-λ de Dynkin). Sea $\mathcal P$ un π-sistema y $\mathcal L$ un λ-sistema, con $\mathcal P\subseteq\mathcal L$. Entonces $\sigma(\mathcal P)\subseteq\mathcal L$.

Antes de la prueba, una palabra sobre la estrategia. Como pasa con las σ-álgebras, la intersección de λ-sistemas es un λ-sistema (la prueba es la misma de la [Proposición 2.12](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-interseccion-sigma)), así que existe el **λ-sistema generado** $\ell(\mathcal P)$: la intersección de todos los λ-sistemas que contienen a $\mathcal P$. Es el más chico, y en particular $\ell(\mathcal P)\subseteq\mathcal L$. Si logramos ver que $\ell(\mathcal P)$ es también un π-sistema, el [Lema 2.25](https://aaramirez.github.io/medida/02-sigma-algebras.html#lema-pi-lambda) dice que es una σ-álgebra que contiene a $\mathcal P$, y entonces $\sigma(\mathcal P)\subseteq\ell(\mathcal P)\subseteq\mathcal L$.

**Demostración · [Teorema 2.26](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-pi-lambda).** **Idea:** probar que el λ-sistema generado por $\mathcal P$ es cerrado bajo intersecciones, en dos pasadas: primero intersecando con un elemento de $\mathcal P$ y después con uno cualquiera. En cada pasada, los conjuntos «buenos» forman un λ-sistema que contiene a $\mathcal P$.

Sea $\ell=\ell(\mathcal P)$. Para un conjunto $D$, llamamos buenos para $D$ a los conjuntos $B$ con $B\cap D\in\ell$:

$$
\mathcal G_D=\{B\subseteq\Omega:\ B\cap D\in\ell\}.
$$

*Si $D\in\ell$, entonces $\mathcal G_D$ es un λ-sistema.* $\Omega\cap D=D\in\ell$. Si $A\subseteq B$ están en $\mathcal G_D$, entonces $(B\setminus A)\cap D=(B\cap D)\setminus(A\cap D)$, con $A\cap D\subseteq B\cap D$ ambos en $\ell$, y por la regla 2 de $\ell$ esa diferencia está en $\ell$. Si $A_n\uparrow$ en $\mathcal G_D$, entonces $\left(\bigcup_nA_n\right)\cap D=\bigcup_n(A_n\cap D)$ es una unión creciente de conjuntos de $\ell$, que está en $\ell$.

*Primera pasada.* Sea $D\in\mathcal P$. Como $\mathcal P$ es π-sistema, para todo $B\in\mathcal P$ se tiene $B\cap D\in\mathcal P\subseteq\ell$: es decir, $\mathcal P\subseteq\mathcal G_D$. Como $\mathcal G_D$ es un λ-sistema y $\ell$ es el más chico que contiene a $\mathcal P$, queda $\ell\subseteq\mathcal G_D$. En palabras: si $B\in\ell$ y $D\in\mathcal P$, entonces $B\cap D\in\ell$.

*Segunda pasada.* Sea ahora $D\in\ell$ cualquiera. La primera pasada dice que $B\cap D\in\ell$ para todo $B\in\mathcal P$, o sea $\mathcal P\subseteq\mathcal G_D$. Otra vez $\mathcal G_D$ es un λ-sistema, así que $\ell\subseteq\mathcal G_D$: si $B,D\in\ell$, entonces $B\cap D\in\ell$.

Así $\ell$ es un π-sistema y un λ-sistema, por el [Lema 2.25](https://aaramirez.github.io/medida/02-sigma-algebras.html#lema-pi-lambda) es una σ-álgebra, contiene a $\mathcal P$ y está contenido en $\mathcal L$. Por la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada), $\sigma(\mathcal P)\subseteq\ell\subseteq\mathcal L$.

∎

El laboratorio muestra la diferencia entre $\ell(\mathcal C)$ y $\sigma(\mathcal C)$: cuando los generadores no son un π-sistema, el λ-sistema generado puede quedarse corto.

> **Laboratorio interactivo: ¿Qué tipo de familia es?**
>
> Arma una familia $\mathcal C$ de subconjuntos de $\Omega=\{1,2,3,4\}$ tocando los conjuntos. El lab revisa cada regla y, cuando una falla, te muestra el conjunto que falta. Con los generadores $\{1,2\}$ y $\{1,3\}$, completa primero al λ-sistema y después a la σ-álgebra, y compara.
>
> Toca un conjunto para meterlo en la familia 𝒞 o sacarlo.
>
> Se usa en la página: https://aaramirez.github.io/medida/02-sigma-algebras.html#02-lab-4

La consecuencia que usaremos una y otra vez es el principio de unicidad. Lo enunciamos para funciones de conjuntos con las propiedades que, en el capítulo 3, probaremos para toda probabilidad.

**Corolario 2.27** (unicidad). Sea $\mathcal P$ un π-sistema y sean $P$ y $Q$ dos funciones definidas en $\sigma(\mathcal P)$, con valores en $[0,1]$, tales que $P(\Omega)=Q(\Omega)=1$, $P(B\setminus A)=P(B)-P(A)$ si $A\subseteq B$ (y lo mismo para $Q$), y $P(A_n)\to P\left(\bigcup_nA_n\right)$ para toda sucesión creciente $A_n$ (y lo mismo para $Q$). Si $P=Q$ en $\mathcal P$, entonces $P=Q$ en todo $\sigma(\mathcal P)$.

**Demostración · [Corolario 2.27](https://aaramirez.github.io/medida/02-sigma-algebras.html#cor-unicidad).** **Idea:** los conjuntos donde $P$ y $Q$ coinciden forman un λ-sistema, y el teorema π-λ hace el resto.

Sea $\mathcal L=\{A\in\sigma(\mathcal P): P(A)=Q(A)\}$. Contiene a $\Omega$. Si $A\subseteq B$ están en $\mathcal L$, entonces $P(B\setminus A)=P(B)-P(A)=Q(B)-Q(A)=Q(B\setminus A)$. Si $A_n\uparrow$ en $\mathcal L$, $P\left(\bigcup A_n\right)=\lim P(A_n)=\lim Q(A_n)=Q\left(\bigcup A_n\right)$. Así $\mathcal L$ es un λ-sistema que contiene al π-sistema $\mathcal P$, y por el [Teorema 2.26](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-pi-lambda), $\sigma(\mathcal P)\subseteq\mathcal L$.

∎

Con las semirrectas $(-\infty,q]$, que son un π-sistema y generan los borelianos ([Teorema 2.19](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-generadores-borel)), el corolario dice que **dos distribuciones de probabilidad en $\mathbb R$ con la misma función de distribución $F(x)=P\big((-\infty,x]\big)$ son iguales**. El ejemplo de $P$ y $Q$ en $\{1,2,3,4\}$ muestra que la hipótesis de π-sistema no se puede quitar.

## Ejemplos resueltos

**Ejemplo 2.28** (la más chica y la más grande). En cualquier $\Omega$, la **σ-álgebra trivial** (*trivial σ-algebra*) $\{\varnothing,\Omega\}$ es la más chica: toda σ-álgebra la contiene. Es la información de quien no sabe nada. La más grande es $\mathcal P(\Omega)$: es la información de quien lo sabe todo. Si $\Omega$ es finito o numerable, $\mathcal P(\Omega)$ es la elección natural, porque cada punto puede tener su propia probabilidad. En $\mathbb R$ es demasiado grande para la longitud: es lo que dice el problema de Vitali.

**Ejemplo 2.29** (generada por un conjunto). En $\Omega=\{1,\dots,6\}$ (un dado), sea $A=\{6\}$, «sale seis». Entonces $\sigma(\{A\})=\{\varnothing,\{6\},\{1,2,3,4,5\},\Omega\}$: los átomos son «sale seis» y «no sale seis». Es la información de alguien a quien solo le dicen si ganó la apuesta al seis.

**Ejemplo 2.30** (dos generadores en un dado). En el mismo dado, sean $C_1=\{1,2\}$ («sale 1 o 2») y $C_2=\{2,4,6\}$ («sale par»). Las firmas dan cuatro átomos:

- en $C_1$ y en $C_2$: $\{2\}$;
- en $C_1$ y no en $C_2$: $\{1\}$;
- no en $C_1$ y en $C_2$: $\{4,6\}$;
- en ninguno: $\{3,5\}$.

Por la [Proposición 2.17](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-atomos-generadores), $\sigma(\{C_1,C_2\})$ tiene $2^4=16$ conjuntos, todas las uniones de esos cuatro átomos. Por ejemplo $\{1,3,5\}=\{1\}\cup\{3,5\}$ está (es «sale impar», el complemento de $C_2$), y $\{4\}$ no está, porque parte el átomo $\{4,6\}$: ninguna de las dos preguntas distingue el 4 del 6.

**Ejemplo 2.31** (una partición en tres pedazos). Si un cliente se clasifica como «bajo», «medio» o «alto» riesgo, $\Omega$ queda partido en tres pedazos $P_1,P_2,P_3$ y la σ-álgebra de esa clasificación tiene $2^3=8$ eventos: $\varnothing$, cada pedazo, cada unión de dos («no es alto» $=P_1\cup P_2$, etc.) y $\Omega$. «Riesgo medio o alto» es un evento; «riesgo medio, con ingresos mayores que la mediana» no lo es, porque esa clasificación no dice nada de los ingresos.

**Ejemplo 2.32** (numerables y conumerables). En $\Omega=\mathbb R$, sea $\mathcal F$ la familia de los conjuntos **numerables** (*countable*: finitos o que se pueden poner en sucesión) y de los **conumerables** (*co-countable*: con complemento numerable).

- $\mathcal F$ es una σ-álgebra. $\mathbb R$ es conumerable. La regla del complemento es simétrica. Si $A_1,A_2,\dots\in\mathcal F$ son todos numerables, su unión es numerable, porque una unión numerable de conjuntos numerables es numerable; si alguno, $A_k$, es conumerable, entonces $\left(\bigcup_nA_n\right)^c\subseteq A_k^c$ es numerable.
- $\mathcal F=\sigma(\{\{x\}: x\in\mathbb R\})$. Cada punto está en $\mathcal F$, así que $\sigma(\text{puntos})\subseteq\mathcal F$. Recíprocamente, un conjunto numerable es una unión numerable de puntos, y uno conumerable es el complemento de uno numerable: los dos están en $\sigma(\text{puntos})$.
- $(0,1)\notin\mathcal F$: no es numerable, y su complemento tampoco. Como todo conjunto numerable o conumerable es boreliano, $\mathcal F\subsetneq\mathcal B(\mathbb R)$.

Moraleja: los puntos generan muy poco. Para medir longitudes necesitamos generadores con «grosor», como los intervalos.

## En la práctica

> **En la práctica.** **Filtraciones en finanzas.** En un modelo de mercado, $\Omega$ son todas las trayectorias posibles de los precios y $\mathcal F_t$ es la información disponible al cierre del día $t$: los precios hasta ese día. Una estrategia de inversión es legítima solo si la decisión del día $t$ es un evento de $\mathcal F_t$; a esa propiedad se le dice **adaptada** (*adapted*). Una estrategia que «compra si mañana sube» no es adaptada, y un modelo que la permitiera produciría ganancias imposibles. La valoración de opciones y la teoría de martingalas, que aparecen más adelante en la maestría, se escriben con filtraciones.
>
> **Fuga de información en datos e IA.** En aprendizaje automático, la **fuga de datos** (*data leakage*) y el **sesgo de anticipación** (*look-ahead bias*) en las pruebas históricas son el mismo error: usar para predecir en el momento $t$ una variable que no está en $\mathcal F_t$, como un indicador calculado con datos del mes siguiente. El modelo parece excelente en la prueba y falla en producción. Pensar «¿esta variable está en la σ-álgebra de lo que sé al momento de decidir?» es la manera precisa de evitarlo. Del mismo modo, cuando un modelo usa solo las variables $X$, todo lo que puede predecir está limitado por $\sigma(X)$: dos clientes en el mismo átomo de $\sigma(X)$ reciben la misma predicción.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Sea $\Omega=\{a,b,c,d\}$. Decide si cada familia es una σ-álgebra y, si no lo es, encuentra la σ-álgebra más chica que la contiene: (a) $\{\varnothing,\{a\},\{b,c,d\},\Omega\}$; (b) $\{\varnothing,\{a\},\{b\},\Omega\}$; (c) $\{\varnothing,\{a,b\},\{c,d\}\}$.

**Pista.** Revisa complementos y uniones. Para completar, busca los átomos.

**Solución.** (a) Sí: es $\sigma(\{\{a\}\})$. (b) No: falta $\{a\}\cup\{b\}=\{a,b\}$ y faltan los complementos. Los átomos son $\{a\}$, $\{b\}$ y $\{c,d\}$, así que la σ-álgebra generada tiene $2^3=8$ conjuntos: $\varnothing$, $\{a\}$, $\{b\}$, $\{c,d\}$, $\{a,b\}$, $\{a,c,d\}$, $\{b,c,d\}$ y $\Omega$. (c) No: falta $\Omega=\{a,b\}\cup\{c,d\}$. Basta agregarlo: $\{\varnothing,\{a,b\},\{c,d\},\Omega\}$ es la σ-álgebra de la partición $\{\{a,b\},\{c,d\}\}$.

**Ejercicio 2.2** ★☆☆. En $\Omega=\{1,2,3,4\}$, ¿cuántos elementos tiene $\sigma(\{\{1,2\},\{2,3\}\})$? ¿Y $\sigma(\{\{1,2\},\{3,4\}\})$?

**Pista.** Calcula las firmas de los cuatro puntos.

**Solución.** Para $\{1,2\}$ y $\{2,3\}$ las firmas son: $1\mapsto(1,0)$, $2\mapsto(1,1)$, $3\mapsto(0,1)$, $4\mapsto(0,0)$. Cuatro átomos de un punto: la σ-álgebra es $\mathcal P(\Omega)$, con 16 elementos. Para $\{1,2\}$ y $\{3,4\}$: $1,2\mapsto(1,0)$ y $3,4\mapsto(0,1)$, dos átomos y $2^2=4$ elementos. Dos generadores pueden dar todo o casi nada, según cómo se crucen.

**Ejercicio 2.3** ★☆☆. Con $n$ lanzamientos de una moneda, ¿cuántos eventos tiene $\mathcal F_k$, la información después de $k$ lanzamientos? ¿En qué $\mathcal F_k$ está, por primera vez, el evento «el lanzamiento 2 y el 4 coinciden» cuando $n=5$?

**Pista.** Cuenta los átomos: cada uno corresponde a una manera de ver los primeros $k$ resultados.

**Solución.** $\mathcal F_k$ tiene $2^k$ átomos, uno por cada sucesión posible de los primeros $k$ resultados, así que tiene $2^{2^k}$ eventos, sin importar $n$. El evento «el 2 y el 4 coinciden» depende de los lanzamientos 2 y 4, así que está en $\mathcal F_4$. No está en $\mathcal F_3$: el átomo que empieza con CCC contiene resultados donde el cuarto es C y otros donde es S.

**Ejercicio 2.4** ★★☆. Sea $E\subseteq\Omega$ y $\mathcal F$ una σ-álgebra de $\Omega$. Demuestra que la **traza** (*trace σ-algebra*) $\mathcal F_E=\{A\cap E: A\in\mathcal F\}$ es una σ-álgebra de $E$ (como universo). Si $E\in\mathcal F$, ¿qué relación hay entre $\mathcal F_E$ y $\mathcal F$?

**Pista.** El complemento dentro de $E$ de $A\cap E$ es $E\setminus(A\cap E)=A^c\cap E$.

**Solución.** $E=\Omega\cap E\in\mathcal F_E$. El complemento en $E$ de $A\cap E$ es $A^c\cap E\in\mathcal F_E$, porque $A^c\in\mathcal F$. Y $\bigcup_n(A_n\cap E)=\left(\bigcup_nA_n\right)\cap E\in\mathcal F_E$. Si $E\in\mathcal F$, cada $A\cap E$ está en $\mathcal F$, así que $\mathcal F_E=\{B\in\mathcal F: B\subseteq E\}$. Así se definen los borelianos de un intervalo: $\mathcal B([0,1])=\mathcal B(\mathbb R)_{[0,1]}$.

**Ejercicio 2.5** ★★☆. Demuestra que $\mathcal B(\mathbb R)$ también está generada por las semirrectas abiertas $(a,\infty)$, $a\in\mathbb R$, y por los intervalos cerrados $[a,b]$.

**Pista.** Usa el [Teorema 2.19](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-generadores-borel) y fabrica $(-\infty,b]$ con semirrectas $(a,\infty)$, y $(a,b)$ con intervalos cerrados.

**Solución.** $(-\infty,b]=(b,\infty)^c$, así que las semirrectas $(-\infty,b]$ están en $\sigma\{(a,\infty)\}$; y cada $(a,\infty)$ es abierto, luego boreliano. Por la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html#prop-generada) las dos familias generan lo mismo. Para los cerrados: $(a,b)=\bigcup_n\left[a+\tfrac1n,\ b-\tfrac1n\right]$ (los términos con $a+\tfrac1n>b-\tfrac1n$ son vacíos), así que los intervalos abiertos están en $\sigma\{[a,b]\}$; y cada $[a,b]$ es cerrado, luego boreliano.

**Ejercicio 2.6** ★★☆. Sea $f:\Omega\to\Omega'$ una función y $\mathcal G$ una σ-álgebra de $\Omega'$. Demuestra que $f^{-1}(\mathcal G)=\{f^{-1}(B): B\in\mathcal G\}$ es una σ-álgebra de $\Omega$, donde $f^{-1}(B)=\{x\in\Omega: f(x)\in B\}$.

**Pista.** La preimagen respeta todas las operaciones: $f^{-1}(B^c)=f^{-1}(B)^c$ y $f^{-1}\left(\bigcup B_n\right)=\bigcup f^{-1}(B_n)$.

**Solución.** $\Omega=f^{-1}(\Omega')$. $x\in f^{-1}(B^c)$ si y solo si $f(x)\notin B$, si y solo si $x\notin f^{-1}(B)$: $f^{-1}(B^c)=f^{-1}(B)^c$. Y $f(x)\in\bigcup_nB_n$ si y solo si $f(x)\in B_n$ para algún $n$: $f^{-1}\left(\bigcup_nB_n\right)=\bigcup_nf^{-1}(B_n)$. Las tres reglas pasan de $\mathcal G$ a $f^{-1}(\mathcal G)$. Esta es la σ-álgebra generada por $f$, y es la base de las funciones medibles del capítulo 5.

**Ejercicio 2.7** ★★☆. Sea $\Omega=\mathbb N$ y $\mathcal F_n=\sigma(\{\{1\},\{2\},\dots,\{n\}\})$. Describe $\mathcal F_n$, comprueba que $\mathcal F_1\subseteq\mathcal F_2\subseteq\cdots$ y demuestra que $\bigcup_n\mathcal F_n$ es un álgebra pero no una σ-álgebra.

**Pista.** Los átomos de $\mathcal F_n$ son $\{1\},\dots,\{n\}$ y el resto, $\{n+1,n+2,\dots\}$. Para la última parte, piensa en los pares.

**Solución.** $\mathcal F_n$ está formada por los conjuntos $A$ tales que $A\subseteq\{1,\dots,n\}$ o $A^c\subseteq\{1,\dots,n\}$; tiene $2^{n+1}$ elementos. Crece porque los generadores de $\mathcal F_n$ están entre los de $\mathcal F_{n+1}$. La unión es un álgebra: dos conjuntos de la unión están en un mismo $\mathcal F_m$ (el mayor de los dos índices), y ahí se puede tomar complemento y unión. Pero los conjuntos $\{2\},\{4\},\{6\},\dots$ están en la unión y los pares no están en ningún $\mathcal F_n$, porque ni ellos ni los impares caben en un $\{1,\dots,n\}$. Una unión creciente de σ-álgebras no tiene por qué ser σ-álgebra.

**Ejercicio 2.8** ★★★. Demuestra que una familia $\mathcal L$ es un λ-sistema si y solo si (i) $\Omega\in\mathcal L$, (ii) $A\in\mathcal L\implies A^c\in\mathcal L$ y (iii) la unión de toda sucesión de conjuntos de $\mathcal L$ **disjuntos dos a dos** está en $\mathcal L$.

**Pista.** Para ir de la definición a (iii), las uniones parciales de conjuntos disjuntos crecen, y $A\cup B=(A^c\setminus B)^c$ si $A\cap B=\varnothing$. Para volver, escribe $B\setminus A=(A\cup B^c)^c$ y una unión creciente como unión disjunta de los «anillos» $A_n\setminus A_{n-1}$.

**Solución.** Si $\mathcal L$ es λ-sistema: $A^c=\Omega\setminus A$. Si $A,B\in\mathcal L$ son disjuntos, $B\subseteq A^c$, así que $A^c\setminus B\in\mathcal L$ y $A\cup B=(A^c\setminus B)^c\in\mathcal L$; por inducción, las uniones finitas disjuntas están en $\mathcal L$, y una unión disjunta numerable es la unión creciente de sus uniones parciales. Recíprocamente, supón (i), (ii), (iii). Si $A\subseteq B$, entonces $A$ y $B^c$ son disjuntos, $A\cup B^c\in\mathcal L$ y $B\setminus A=(A\cup B^c)^c\in\mathcal L$. Si $A_n\uparrow$, con $A_0=\varnothing$ los conjuntos $A_n\setminus A_{n-1}$ están en $\mathcal L$ (por lo anterior), son disjuntos y su unión es $\bigcup_nA_n$.

**Ejercicio 2.9** ★★★. En $\Omega=\{1,2,3,4\}$, demuestra que $\mathcal L=\{\varnothing,\Omega,\{1,2\},\{3,4\},\{1,3\},\{2,4\}\}$ es un λ-sistema y que $\ell(\{\{1,2\},\{1,3\}\})=\mathcal L$, mientras que $\sigma(\{\{1,2\},\{1,3\}\})=\mathcal P(\Omega)$. ¿Qué hipótesis del teorema π-λ falla?

**Pista.** Usa la caracterización del [Ejercicio 2.8](https://aaramirez.github.io/medida/02-sigma-algebras.html#ejr-2-8): revisa complementos y uniones de conjuntos disjuntos.

**Solución.** Los complementos se emparejan: $\{1,2\}^c=\{3,4\}$, $\{1,3\}^c=\{2,4\}$, $\varnothing^c=\Omega$. Las parejas disjuntas de conjuntos no vacíos son $\{1,2\},\{3,4\}$ y $\{1,3\},\{2,4\}$, con unión $\Omega$. Por el ejercicio anterior, $\mathcal L$ es λ-sistema. Todo λ-sistema que contenga $\{1,2\}$ y $\{1,3\}$ contiene $\Omega$, $\varnothing$ y sus complementos, es decir, a $\mathcal L$, y $\mathcal L$ ya es un λ-sistema: $\ell=\mathcal L$. En cambio los dos generadores separan los cuatro puntos, así que la σ-álgebra generada es $\mathcal P(\Omega)$. Falla que los generadores sean un π-sistema: $\{1,2\}\cap\{1,3\}=\{1\}$ no está entre ellos.

**Ejercicio 2.10** ★★★. Demuestra que toda σ-álgebra $\mathcal F$ finita es la σ-álgebra de una partición, y concluye que el número de elementos de una σ-álgebra finita es siempre una potencia de 2.

**Pista.** Para cada $x\in\Omega$ toma $P_x=\bigcap\{A\in\mathcal F: x\in A\}$, que es una intersección finita.

**Solución.** Como $\mathcal F$ es finita, $P_x$ es una intersección finita de conjuntos de $\mathcal F$, así que $P_x\in\mathcal F$, y es el conjunto más chico de $\mathcal F$ que contiene a $x$. Dos de estos conjuntos son iguales o disjuntos: si $y\in P_x$, entonces $P_y\subseteq P_x$; y si $x\notin P_y$, el conjunto $P_x\setminus P_y\in\mathcal F$ contiene a $x$ y es más chico que $P_x$ (le falta $y$), contradicción; así que $x\in P_y$ y $P_x=P_y$. Si $P_x\cap P_z\ni y$, entonces $P_x=P_y=P_z$. Los distintos $P_x$ forman entonces una partición finita $\{P_1,\dots,P_k\}$, cada $A\in\mathcal F$ es la unión de los $P_x$ con $x\in A$, y por el [Teorema 2.16](https://aaramirez.github.io/medida/02-sigma-algebras.html#teo-particion) $\mathcal F$ es la σ-álgebra de la partición y tiene $2^k$ elementos.

## Con la IA

### Prompt para la IA: Átomos con un ejemplo nuevo

```
Dame un conjunto finito de 6 a 10 elementos con un significado concreto (clientes, días de la semana, resultados de un juego) y dos o tres subconjuntos generadores. Pídeme que encuentre los átomos de la σ-álgebra generada, cuántos elementos tiene y si cierto conjunto que tú elijas está en ella. No me des la respuesta hasta que yo conteste; después corrígeme explicando con las «firmas» de cada punto.
```

### Prompt para la IA: Revisa mi demostración del teorema π-λ

```
Voy a escribir mi demostración del teorema π-λ de Dynkin (si un π-sistema está contenido en un λ-sistema, la σ-álgebra que genera también lo está). Un λ-sistema contiene a Ω, es cerrado bajo diferencias B∖A con A⊆B y bajo uniones crecientes. Revisa línea por línea, señala cada paso que no esté justificado y dime en qué lugar exacto uso que la familia de partida es cerrada bajo intersecciones. No me des una demostración completa hasta que yo la pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una σ-álgebra con infinitos elementos tiene siempre una cantidad no numerable de elementos?
   Pista: busca una sucesión de conjuntos disjuntos no vacíos dentro de ella.
2. ¿Cuántos borelianos hay (qué cardinalidad tiene $\mathcal B(\mathbb R)$) y por qué eso prueba que existen subconjuntos de $\mathbb R$ que no son borelianos?
   Pista: busca «jerarquía de Borel».
3. ¿Qué error cometió Lebesgue en 1905 sobre las proyecciones de los borelianos del plano, y qué son los conjuntos analíticos que estudió Suslin a partir de ese error?
4. ¿Qué dice el teorema de la clase monótona y en qué se parece y en qué se diferencia del teorema π-λ?
   Pista: una clase monótona es cerrada bajo límites de sucesiones crecientes y decrecientes.
5. ¿Qué es la σ-álgebra de la cola (*tail σ-algebra*) de una sucesión de lanzamientos y qué dice la ley 0-1 de Kolmogórov sobre sus eventos?

## Pruébate

### Pruébate

- **¿Es $\{\varnothing,\Omega\}$ una σ-álgebra? ¿Y $\{\varnothing\}$?**
  Respuesta: La primera sí, la trivial. La segunda no, porque le falta $\Omega$ (salvo que $\Omega$ sea vacío).
- **Si $\mathcal F$ es una σ-álgebra y $A,B\in\mathcal F$, ¿está $A\setminus B$?**
  Respuesta: Sí: $A\setminus B=A\cap B^c$, una intersección de dos conjuntos de $\mathcal F$.
- **Una σ-álgebra de un conjunto finito tiene 12 elementos. ¿Es posible?**
  Respuesta: No: una σ-álgebra finita es la de una partición y tiene $2^k$ elementos, y 12 no es potencia de 2.
- **¿Por qué el punto $\{0\}$ es un boreliano?**
  Respuesta: Porque es la intersección numerable de los abiertos $(-\tfrac1n,\tfrac1n)$, y la σ-álgebra de Borel es cerrada bajo intersecciones numerables.
- **Después de dos lanzamientos de una moneda, ¿se sabe el evento «sale al menos una cara en los tres lanzamientos»?**
  Respuesta: No siempre: si se vio SS, todavía depende del tercero. El evento no está en $\mathcal F_2$.
- **¿Qué le falta a un λ-sistema para ser σ-álgebra?**
  Respuesta: Ser cerrado bajo intersecciones (π-sistema). Con eso, el lema de este capítulo lo convierte en σ-álgebra.

---

# Medidas

*Longitud, área, masa, probabilidad y número de elementos parecen cosas distintas, pero obedecen las mismas cuatro reglas. Una medida es cualquier forma de asignar tamaño que las cumple, y de esas cuatro reglas sale todo lo demás.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/03-medidas.html.

## La idea: ¿qué le pedimos a una forma de medir?

Piensa en todas las maneras de decir «cuánto» que usas sin pensarlo: la longitud de un tramo de carretera, el área de un terreno, la masa de una carga, el número de clientes de una cartera, la probabilidad de que llueva mañana, el dinero que hay en varias cuentas. Son cantidades muy distintas, pero si las miras con cuidado todas cumplen las mismas reglas:

1. **Nunca dan un tamaño negativo.** Un terreno puede tener área cero, pero no área $-3$.
2. **El conjunto vacío mide cero.** Si no hay nada, no hay longitud, ni masa, ni probabilidad.
3. **Si partes algo en pedazos que no se enciman, el todo mide la suma de los pedazos.** El área de una finca es la suma de las áreas de sus parcelas; la probabilidad de sacar un número par con un dado es la de sacar 2, más la de sacar 4, más la de sacar 6.
4. **La regla 3 sigue valiendo con infinitos pedazos, siempre que se puedan numerar**: primer pedazo, segundo, tercero…

> **Imagínalo así.** Imagina la oficina de catastro de un municipio. Cada terreno tiene un área registrada, y cuando un terreno se divide en parcelas que no se enciman, el área del terreno es la suma de las áreas de las parcelas. Si un terreno se vende por pedazos a una lista interminable de compradores (el primero se lleva la mitad, el segundo la mitad de lo que queda, y así), la suma de todas las áreas vendidas sigue siendo el área del terreno. Una **medida** es un catastro que respeta esas reglas para todos los conjuntos que acepta registrar.

Las reglas 1 a 3 son tan naturales que casi no se notan. La 4 es la que hace funcionar toda la teoría: es la que permite pasar al límite, que es lo que Riemann no podía hacer bien. Con ella, por ejemplo, la longitud de $[0,1)$ es la suma de las longitudes de $[0,\tfrac12)$, $[\tfrac12,\tfrac34)$, $[\tfrac34,\tfrac78)$, …, es decir $\tfrac12+\tfrac14+\tfrac18+\dots=1$. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Cortar en pedazos**
>
> Elige una manera de cortar $[0,1)$ y mueve $n$, el número de pedazos. Arriba se pintan los pedazos en su lugar (donde dos se enciman, el color se ve más oscuro); abajo se comparan la suma de sus longitudes con la longitud de lo que cubren entre todos.
>
> Se usa en la página: https://aaramirez.github.io/medida/03-medidas.html#03-lab-1

¿Por qué «numerables» y no «cualquier cantidad»? Porque con cualquier cantidad la regla se contradice sola. Un punto tiene longitud cero, y $[0,1]$ es la unión de sus puntos, que no se enciman. Si la regla 4 valiera para **todas** las uniones, la longitud de $[0,1]$ sería una suma de ceros, que da cero. Los puntos de $[0,1]$ no se pueden numerar (en el capítulo 4 lo veremos con más cuidado), y por eso la regla 4 no se aplica a ellos. Con pedazos numerables, en cambio, todo funciona.

Falta una pregunta: ¿a qué conjuntos les asignamos tamaño? En el capítulo 2 vimos que no conviene medirlos todos, y que la familia de conjuntos medibles debe ser una **σ-álgebra**: contiene a $\Omega$ y es cerrada bajo complementos y bajo uniones numerables. Esa es justo la estructura que la regla 4 necesita: si los pedazos se pueden medir, su unión también.

## Definiciones

Una **función de conjuntos** (*set function*) es una regla que a cada conjunto de una familia le asigna un número. Aquí los números serán no negativos y podrán valer $+\infty$: el tamaño de toda la recta es infinito, y queremos poder decirlo. Escribimos $[0,\infty]$ para los números entre $0$ y $+\infty$, incluido $+\infty$, con la convención natural $a+\infty=\infty$ para todo $a\in[0,\infty]$. Una ventaja de no admitir negativos: una suma de términos en $[0,\infty]$ siempre tiene sentido (vale un número o vale $\infty$), y no depende del orden de los términos.

**Definición 3.1** (función de conjuntos finitamente aditiva). Sea $\mathcal C$ una familia de subconjuntos de $\Omega$ con $\varnothing\in\mathcal C$. Una función $\mu:\mathcal C\to[0,\infty]$ es **finitamente aditiva** (*finitely additive*) si $\mu(\varnothing)=0$ y, para todo par $A,B\in\mathcal C$ disjuntos con $A\cup B\in\mathcal C$,

$$
\mu(A\cup B)=\mu(A)+\mu(B).
$$

Por inducción, la igualdad vale para cualquier número finito de conjuntos disjuntos cuya unión (y uniones parciales) estén en $\mathcal C$.

**Ejemplo 3.2**. Sea $\mathcal C$ la familia de las uniones finitas de intervalos $(a,b]$ dentro de $(0,1]$, junto con $\varnothing$. Toda unión así se puede escribir con intervalos disjuntos, y su **longitud** es la suma de las longitudes de esos intervalos. Por ejemplo, $\mu\big((0,\tfrac14]\cup(\tfrac12,1]\big)=\tfrac14+\tfrac12=\tfrac34$. Si dos uniones así son disjuntas, la longitud de su unión es la suma: es una función finitamente aditiva.

**Ejemplo 3.3**. **Contraejemplo.** En los subconjuntos finitos de $\mathbb N$, sea $\mu(A)=(\#A)^2$, el cuadrado del número de elementos. Vale $\mu(\varnothing)=0$, pero $\mu(\{1\})=\mu(\{2\})=1$ y $\mu(\{1,2\})=4\neq1+1$. Medir «el cuadrado del tamaño» no es aditivo: al juntar dos pedazos, el total crece más que la suma.

**Definición 3.4** (espacio medible). Un **espacio medible** (*measurable space*) es un par $(\Omega,\mathcal F)$ donde $\Omega$ es un conjunto y $\mathcal F$ es una σ-álgebra de subconjuntos de $\Omega$. Los elementos de $\mathcal F$ se llaman **conjuntos medibles** (*measurable sets*).

**Ejemplo 3.5**. $(\Omega,\mathcal P(\Omega))$, con todos los subconjuntos, es siempre un espacio medible, y es el que se usa cuando $\Omega$ es finito o numerable. $(\mathbb R,\mathcal B(\mathbb R))$, la recta con los borelianos del capítulo 2, es el espacio medible de la recta.

**Contraejemplo.** La familia de los intervalos de $\mathbb R$ no da un espacio medible: $(0,1)\cup(2,3)$ es una unión de dos intervalos que no es un intervalo.

**Definición 3.6** (medida). Sea $(\Omega,\mathcal F)$ un espacio medible. Una **medida** (*measure*) es una función $\mu:\mathcal F\to[0,\infty]$ tal que

1. $\mu(\varnothing)=0$, y
2. es **σ-aditiva** (*countably additive*): para toda sucesión $A_1,A_2,\dots$ de conjuntos de $\mathcal F$ disjuntos dos a dos,

$$
\mu\Big(\bigcup_{n\ge1}A_n\Big)=\sum_{n\ge1}\mu(A_n).\tag{3.1}
$$

La unión del lado izquierdo está en $\mathcal F$ porque $\mathcal F$ es una σ-álgebra, y la serie del lado derecho tiene sentido porque sus términos están en $[0,\infty]$. La no negatividad (regla 1) está en que los valores son de $[0,\infty]$.

**Proposición 3.7**. Toda medida es finitamente aditiva: si $A_1,\dots,A_n\in\mathcal F$ son disjuntos, $\mu(A_1\cup\dots\cup A_n)=\mu(A_1)+\dots+\mu(A_n)$.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/medida/03-medidas.html#prop-sigma-implica-finita).** **Idea:** completar la lista finita con infinitos vacíos, que no agregan nada.

Pon $A_k=\varnothing$ para $k>n$. La sucesión $A_1,A_2,\dots$ sigue siendo disjunta y su unión es $A_1\cup\dots\cup A_n$. Por la σ-aditividad, $\mu(A_1\cup\dots\cup A_n)=\sum_{k\ge1}\mu(A_k)=\mu(A_1)+\dots+\mu(A_n)+0+0+\dots$, porque $\mu(\varnothing)=0$.

∎

**Ejemplo 3.8**. **Contraejemplo: aditiva, pero no σ-aditiva.** En $(\mathbb N,\mathcal P(\mathbb N))$ sea $\mu(A)=0$ si $A$ es finito y $\mu(A)=\infty$ si $A$ es infinito. Es finitamente aditiva: la unión de dos conjuntos disjuntos es infinita justo cuando alguno de los dos lo es, y entonces los dos lados valen $\infty$; si no, los dos valen $0$. Pero $\mathbb N=\{1\}\cup\{2\}\cup\{3\}\cup\dots$, unión de pedazos disjuntos de medida $0$, y $\mu(\mathbb N)=\infty\neq 0+0+\dots$ La regla 4 falla: no es una medida.

**Definición 3.9** (espacio de medida). Un **espacio de medida** (*measure space*) es una terna $(\Omega,\mathcal F,\mu)$ donde $(\Omega,\mathcal F)$ es un espacio medible y $\mu$ es una medida sobre él. El número $\mu(A)$ se llama la medida de $A$.

Un mismo espacio medible admite muchas medidas distintas, igual que un mismo terreno se puede medir por área, por valor comercial o por número de árboles. En los ejemplos de la sección siguiente aparecen varias sobre el mismo $\Omega$.

**Definición 3.10** (medida finita y medida de probabilidad). Una medida $\mu$ sobre $(\Omega,\mathcal F)$ es **finita** (*finite measure*) si $\mu(\Omega)<\infty$. Es una **medida de probabilidad** (*probability measure*) si $\mu(\Omega)=1$; en ese caso se suele escribir $P$ en lugar de $\mu$, la terna $(\Omega,\mathcal F,P)$ se llama **espacio de probabilidad** (*probability space*), los conjuntos de $\mathcal F$ se llaman **eventos** (*events*) y $P(A)$ es la probabilidad de $A$.

Si $\mu$ es finita, todos los conjuntos tienen medida finita, porque (lo probaremos en la [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia)) $\mu(A)\le\mu(\Omega)$. Y si además $0<\mu(\Omega)<\infty$, dividir entre $\mu(\Omega)$ la convierte en una probabilidad: $P(A)=\mu(A)/\mu(\Omega)$ es «la fracción del total» que ocupa $A$.

**Ejemplo 3.11**. En $\Omega=\{1,\dots,6\}$, la medida que cuenta elementos, $\mu(A)=\#A$, es finita con $\mu(\Omega)=6$, y $P(A)=\#A/6$ es la probabilidad de un dado justo.

**Contraejemplo.** La misma medida que cuenta, pero en $\Omega=\mathbb N$, no es finita: $\mu(\mathbb N)=\infty$. Y no hay manera de convertirla en probabilidad dividiendo entre una constante.

Muchas medidas importantes no son finitas (la longitud de toda la recta es infinita), pero se pueden partir en pedazos de medida finita. Eso basta para casi todos los teoremas del libro.

**Definición 3.12** (medida σ-finita). Una medida $\mu$ sobre $(\Omega,\mathcal F)$ es **σ-finita** (*σ-finite*) si existen $\Omega_1,\Omega_2,\dots\in\mathcal F$ con

$$
\Omega=\bigcup_{n\ge1}\Omega_n \qquad\text{y}\qquad \mu(\Omega_n)<\infty \ \text{ para todo } n.
$$

Los $\Omega_n$ se pueden elegir disjuntos, o bien crecientes ([Ejercicio 3.8](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-8)).

**Ejemplo 3.13**. La medida que cuenta en $\mathbb N$ es σ-finita: $\mathbb N=\bigcup_n\{n\}$ y cada $\{n\}$ mide $1$. La longitud en la recta (adelanto del capítulo 4) es σ-finita: $\mathbb R=\bigcup_n[-n,n]$ y $[-n,n]$ mide $2n$. Toda medida finita es σ-finita: basta $\Omega_1=\Omega$.

**Contraejemplo.** La medida que cuenta en $(\mathbb R,\mathcal P(\mathbb R))$ no es σ-finita. Un conjunto de medida finita tiene finitos elementos, y una unión numerable de conjuntos finitos es numerable. Como $\mathbb R$ no es numerable, no es unión numerable de conjuntos de medida finita.

## Ejemplos fundamentales

Antes de demostrar nada, conviene tener a mano unas cuantas medidas concretas. Todas viven en el espacio medible $(\Omega,\mathcal P(\Omega))$, y todas salen de **repartir peso entre puntos**.

**Ejemplo 3.14** (medida de conteo). La **medida de conteo** (*counting measure*) en un conjunto $\Omega$ es

$$
\mu(A)=\begin{cases}\#A & \text{si } A \text{ es finito,}\\ \infty & \text{si } A \text{ es infinito.}\end{cases}
$$

Es σ-aditiva: si los $A_n$ son disjuntos, cada elemento de la unión está en un solo $A_n$, así que contar la unión es contar cada pedazo y sumar. Si algún pedazo es infinito, o si hay infinitos pedazos no vacíos, la unión es infinita y la suma también vale $\infty$. Es finita si $\Omega$ es finito y σ-finita si $\Omega$ es numerable.

**Ejemplo 3.15** (medida de Dirac). Fija un punto $x_0\in\Omega$. La **medida de Dirac** (*Dirac measure*, también llamada masa puntual) en $x_0$ es

$$
\delta_{x_0}(A)=\begin{cases}1 & \text{si } x_0\in A,\\ 0 & \text{si } x_0\notin A,\end{cases}
$$

es decir, $\delta_{x_0}(A)=\mathbf 1_A(x_0)$, con la indicadora de la [Definición 1.11](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-indicadora). Toda la masa está en un solo punto: un conjunto pesa $1$ si contiene a $x_0$ y $0$ si no. Es σ-aditiva porque, si los $A_n$ son disjuntos, $x_0$ está a lo sumo en uno de ellos: si está en $A_k$, los dos lados de [(3.1)](https://aaramirez.github.io/medida/03-medidas.html#eq:sigma-aditiva) valen $1$; si no está en ninguno, los dos valen $0$. Es una probabilidad: la de un experimento cuyo resultado es seguro.

**Ejemplo 3.16** (medida discreta). Sean $x_1,x_2,\dots$ puntos distintos de $\Omega$ y $p_1,p_2,\dots$ números en $[0,\infty)$, los **pesos**. La **medida discreta** (*discrete measure*) con esos pesos es

$$
\mu(A)=\sum_{i:\ x_i\in A}p_i=\sum_{i\ge1}p_i\,\delta_{x_i}(A).
$$

Para ver que es σ-aditiva, toma $A_n$ disjuntos. Cada punto $x_i$ que está en la unión está en un solo $A_n$, así que la suma de los pesos de la unión se puede agrupar por pedazos: $\mu(\bigcup_n A_n)=\sum_n\sum_{x_i\in A_n}p_i=\sum_n\mu(A_n)$. Reagrupar así está permitido porque todos los términos son no negativos. La medida es finita si y solo si $\sum_i p_i<\infty$, y es una probabilidad si $\sum_i p_i=1$.

La medida de conteo en $\mathbb N$ es el caso $x_i=i$, $p_i=1$, y la de Dirac es el caso de un solo punto con peso $1$.

**Ejemplo 3.17** (probabilidad de un dado). Para un dado justo, $\Omega=\{1,2,3,4,5,6\}$ y $P$ es la medida discreta con $p_i=\tfrac16$ en cada cara. La probabilidad de «sale par» es $P(\{2,4,6\})=\tfrac36=\tfrac12$. Para un dado cargado con $p_6=\tfrac14$ y las otras cinco caras con $\tfrac{3}{20}$ cada una (la suma es $\tfrac34+\tfrac14=1$), queda $P(\text{par})=\tfrac{3}{20}+\tfrac{3}{20}+\tfrac14=\tfrac{11}{20}$. El espacio medible es el mismo; lo que cambia es la medida.

**Ejemplo 3.18** (longitud, un adelanto). En la recta, la medida que todos conocemos es la **longitud**: $\ell\big((a,b]\big)=b-a$. Por ahora solo sabemos medir intervalos, y los intervalos no forman una σ-álgebra, así que $\ell$ todavía **no** es una medida en el sentido de la [Definición 3.6](https://aaramirez.github.io/medida/03-medidas.html#def-medida). En el capítulo 4 se extiende a todos los borelianos y se obtiene la **medida de Lebesgue**. Ya se ve que no será finita, porque $\ell\big((-n,n]\big)=2n$ crece sin límite, pero sí σ-finita.

Las medidas discretas son el mejor lugar para ganar intuición: cada punto tiene un peso, y medir un conjunto es sumar los pesos de sus puntos. Cambia los pesos y los conjuntos en el laboratorio y mira qué se mantiene.

> **Laboratorio interactivo: Constructor de medidas discretas**
>
> Elige una medida (o ajusta los pesos tú: toca un punto del dibujo o elige su número y mueve el deslizador). Con los botones de abajo decides qué puntos están en $A$ y cuáles en $B$. Las dos barras del final comparan $\mu(A)+\mu(B)$ con $\mu(A\cup B)+\mu(A\cap B)$.
>
> Se usa en la página: https://aaramirez.github.io/medida/03-medidas.html#03-lab-2

## Propiedades de toda medida

Todo lo que sigue sale de las dos condiciones de la [Definición 3.6](https://aaramirez.github.io/medida/03-medidas.html#def-medida). Casi todas las demostraciones usan el mismo truco: **partir en pedazos disjuntos** y aplicar la aditividad.

**Proposición 3.19** (monotonía y diferencia). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida y $A\subseteq B$ conjuntos de $\mathcal F$. Entonces

1. $\mu(B)=\mu(A)+\mu(B\setminus A)$;
2. $\mu(A)\le\mu(B)$ (**monotonía**, *monotonicity*);
3. si $\mu(A)<\infty$, entonces $\mu(B\setminus A)=\mu(B)-\mu(A)$.

**Demostración · [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia).** **Idea:** $B$ es la unión disjunta de $A$ y de lo que le falta a $A$ para llegar a $B$.

Como $A\subseteq B$, se tiene $B=A\cup(B\setminus A)$ con $A$ y $B\setminus A$ disjuntos, y los dos están en $\mathcal F$. Por la aditividad finita ([Proposición 3.7](https://aaramirez.github.io/medida/03-medidas.html#prop-sigma-implica-finita)), $\mu(B)=\mu(A)+\mu(B\setminus A)$, que es el punto 1. Como $\mu(B\setminus A)\ge0$, queda $\mu(B)\ge\mu(A)$. Si $\mu(A)<\infty$, se puede restar $\mu(A)$ en los dos lados del punto 1, lo que da el punto 3.

∎

La condición $\mu(A)<\infty$ del punto 3 no es un detalle. Con la medida de conteo en $\mathbb N$, $A$ los pares y $B=\mathbb N$, se tiene $\mu(B)=\mu(A)=\infty$, pero $\mu(B\setminus A)=\infty$ (los impares), no «$\infty-\infty$», que no tiene sentido. En $[0,\infty]$ se suma sin problema, pero restar exige cuidado.

El siguiente lema es la herramienta de todo el capítulo: cualquier sucesión de conjuntos se puede cambiar por una de pedazos disjuntos con la misma unión.

**Lema 3.20** (volver disjunta una sucesión). Sean $A_1,A_2,\dots\in\mathcal F$ y

$$
B_1=A_1,\qquad B_n=A_n\setminus(A_1\cup\dots\cup A_{n-1})\quad(n\ge2).
$$

Entonces los $B_n$ están en $\mathcal F$, son disjuntos dos a dos, $B_n\subseteq A_n$, y $B_1\cup\dots\cup B_n=A_1\cup\dots\cup A_n$ para todo $n$. En particular $\bigcup_n B_n=\bigcup_n A_n$.

**Demostración · [Lema 3.20](https://aaramirez.github.io/medida/03-medidas.html#lema-disjuntar).** **Idea:** $B_n$ es la parte de $A_n$ que es «nueva», la que no habían cubierto los conjuntos anteriores.

Cada $B_n$ se obtiene de los $A_k$ con uniones finitas y diferencias, así que está en $\mathcal F$, y es claro que $B_n\subseteq A_n$. Si $m<n$, $B_m\subseteq A_m$ y $B_n$ no tiene puntos de $A_m$, así que $B_m\cap B_n=\varnothing$. Para las uniones: si $x\in A_1\cup\dots\cup A_n$, sea $k$ el primer índice con $x\in A_k$; entonces $x\in B_k$. La otra inclusión sale de $B_k\subseteq A_k$.

∎

**Proposición 3.21** (subaditividad numerable). Para toda sucesión $A_1,A_2,\dots\in\mathcal F$ (no necesariamente disjunta),

$$
\mu\Big(\bigcup_{n\ge1}A_n\Big)\le\sum_{n\ge1}\mu(A_n).
$$

En particular, $\mu(A\cup B)\le\mu(A)+\mu(B)$.

**Demostración · [Proposición 3.21](https://aaramirez.github.io/medida/03-medidas.html#prop-subaditividad).** **Idea:** al volver disjuntos los conjuntos, cada pedazo se achica, pero la unión no cambia.

Con los $B_n$ del [Lema 3.20](https://aaramirez.github.io/medida/03-medidas.html#lema-disjuntar), la σ-aditividad y la monotonía dan

$$
\mu\Big(\bigcup_n A_n\Big)=\mu\Big(\bigcup_n B_n\Big)=\sum_n\mu(B_n)\le\sum_n\mu(A_n).
$$

Para dos conjuntos, toma $A_1=A$, $A_2=B$ y $A_n=\varnothing$ para $n\ge3$.

∎

La subaditividad es la versión honesta de la regla 3 cuando los pedazos se enciman: la suma cuenta dos veces lo que está en dos pedazos, así que puede pasarse del total, pero nunca quedarse corta. Es lo que mostraba el barrido en el primer laboratorio.

**Proposición 3.22** (inclusión-exclusión). Para $A,B\in\mathcal F$,

$$
\mu(A\cup B)+\mu(A\cap B)=\mu(A)+\mu(B).
$$

Si además $\mu(A\cap B)<\infty$, entonces $\mu(A\cup B)=\mu(A)+\mu(B)-\mu(A\cap B)$. Para tres conjuntos de medida finita,

$$
\mu(A\cup B\cup C)=\mu(A)+\mu(B)+\mu(C)-\mu(A\cap B)-\mu(A\cap C)-\mu(B\cap C)+\mu(A\cap B\cap C).\tag{3.2}
$$

**Demostración · [Proposición 3.22](https://aaramirez.github.io/medida/03-medidas.html#prop-inclusion-exclusion).** **Idea:** partir $A\cup B$ en tres pedazos disjuntos y contar cuántas veces aparece cada uno en cada lado.

Los conjuntos $A\setminus B$, $A\cap B$ y $B\setminus A$ son disjuntos y su unión es $A\cup B$. Además $A=(A\setminus B)\cup(A\cap B)$ y $B=(B\setminus A)\cup(A\cap B)$, también uniones disjuntas. Llamando $x=\mu(A\setminus B)$, $y=\mu(A\cap B)$, $z=\mu(B\setminus A)$:

$$
\mu(A\cup B)+\mu(A\cap B)=(x+y+z)+y=(x+y)+(z+y)=\mu(A)+\mu(B).
$$

Si $y<\infty$, se resta $y$ de los dos lados. Para tres conjuntos, aplica la fórmula de dos a $A\cup B$ y $C$:

$$
\mu(A\cup B\cup C)=\mu(A\cup B)+\mu(C)-\mu\big((A\cap C)\cup(B\cap C)\big),
$$

y aplica otra vez la fórmula de dos a $\mu(A\cup B)$ y a $\mu\big((A\cap C)\cup(B\cap C)\big)=\mu(A\cap C)+\mu(B\cap C)-\mu(A\cap B\cap C)$. Al juntar los términos queda [(3.2)](https://aaramirez.github.io/medida/03-medidas.html#eq:inclusion-exclusion-3). Todas las restas son válidas porque las medidas son finitas.

∎

La regla para tres conjuntos se lee así: sumar los tres cuenta dos veces cada zona compartida por dos conjuntos, y tres veces la zona común a los tres; restar las intersecciones de a dos corrige las zonas dobles pero deja la triple en cero veces; sumarla de nuevo la deja en una vez. La misma idea, con signos alternados, vale para $n$ conjuntos.

## Continuidad: la medida respeta los límites

Esta es la sección que conecta con el capítulo 1. Si una sucesión de conjuntos se acerca a un conjunto, ¿su medida se acerca a la medida del límite? Para sucesiones monótonas la respuesta es sí, con una sola precaución.

**Teorema 3.23** (continuidad de la medida). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida y $A_n\in\mathcal F$.

1. **Por abajo.** Si $A_n\uparrow A$ (creciente, con $A=\bigcup_nA_n$), entonces $\mu(A_n)\uparrow\mu(A)$.
2. **Por arriba.** Si $A_n\downarrow A$ (decreciente, con $A=\bigcap_nA_n$) y $\mu(A_1)<\infty$, entonces $\mu(A_n)\downarrow\mu(A)$.

**Demostración · [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html#teo-continuidad-medida).** **Idea:** una sucesión creciente es una pila de anillos disjuntos, y la medida de la pila es la serie de las medidas de los anillos; la decreciente se reduce a la creciente mirando lo que se le va quitando a $A_1$.

1. Pon $A_0=\varnothing$ y $R_k=A_k\setminus A_{k-1}$, los «anillos» que se agregan en cada paso. Son disjuntos, $A_n=R_1\cup\dots\cup R_n$ y $A=\bigcup_k R_k$. Por la σ-aditividad,

$$
\mu(A)=\sum_{k\ge1}\mu(R_k)=\lim_{n\to\infty}\sum_{k=1}^n\mu(R_k)=\lim_{n\to\infty}\mu(A_n),
$$

donde la última igualdad es la aditividad finita. La sucesión $\mu(A_n)$ es creciente por la monotonía. (Este argumento vale aunque alguna medida sea infinita.)

2. Los conjuntos $C_n=A_1\setminus A_n$ crecen y su unión es $A_1\setminus A$, porque un punto de $A_1$ queda fuera de algún $A_n$ si y solo si no está en $A$. Por el punto 1, $\mu(C_n)\uparrow\mu(A_1\setminus A)$. Como $\mu(A_1)<\infty$, todas las medidas son finitas y la [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia) permite restar: $\mu(C_n)=\mu(A_1)-\mu(A_n)$ y $\mu(A_1\setminus A)=\mu(A_1)-\mu(A)$. Entonces $\mu(A_1)-\mu(A_n)\to\mu(A_1)-\mu(A)$, es decir, $\mu(A_n)\to\mu(A)$.

∎

**Ejemplo 3.24** (por qué hace falta la medida finita). Sea $A_n=[n,\infty)$ en la recta, con la longitud. La sucesión decrece y $\bigcap_nA_n=\varnothing$: ningún número es mayor que todos los naturales. Pero cada $A_n$ contiene a $[n,n+k]$ para todo $k$, así que $\ell(A_n)=\infty$ para todo $n$, y

$$
\lim_{n\to\infty}\ell(A_n)=\infty\neq0=\ell\Big(\bigcap_nA_n\Big).
$$

La medida «se escapa al infinito» sin dejar nada en el límite. Lo mismo pasa sin salir de los ejemplos discretos: con la medida de conteo en $\mathbb N$ y $A_n=\{n,n+1,n+2,\dots\}$, cada $A_n$ mide $\infty$ y la intersección es vacía. El punto 2 del teorema falla porque $\mu(A_1)=\infty$; basta con que algún $A_k$ tenga medida finita ([Ejercicio 3.6](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-6)).

> **Laboratorio interactivo: Continuidad de la medida**
>
> Elige una sucesión de intervalos y mueve $n$. Arriba está $A_n$ (los anteriores en tono claro) y, punteado, el límite. Abajo, los puntos son $\mu(A_1),\dots,\mu(A_{40})$ y la línea es la medida del límite. En el último caso los puntos se quedan en $\infty$ y la línea en $0$.
>
> Se usa en la página: https://aaramirez.github.io/medida/03-medidas.html#03-lab-3

**Ejemplo 3.25**. Volvamos a la pregunta con la que empezó el capítulo 1. Lanza una moneda justa sin parar y sea $A_n$ el evento «sale cara alguna vez en los primeros $n$ lanzamientos». Su complemento es «salen $n$ sellos seguidos», de probabilidad $2^{-n}$, así que $P(A_n)=1-2^{-n}$. Los $A_n$ crecen y su unión es $A$, «sale cara alguna vez». Por la continuidad por abajo, $P(A)=\lim_n(1-2^{-n})=1$. Su complemento, «nunca sale cara», es un evento posible (la sucesión de puros sellos existe) pero de probabilidad cero.

Para sucesiones que no son monótonas, el capítulo 1 enseñó a fabricar sucesiones monótonas: el piso $\bigcap_{k\ge n}A_k$ crece hacia $\liminf A_n$ y el techo $\bigcup_{k\ge n}A_k$ decrece hacia $\limsup A_n$ ([Definición 1.8](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-conj)). Con eso, la continuidad da desigualdades que se parecen a las de los números.

**Proposición 3.26** (medida de los límites de conjuntos). Para toda sucesión $A_n\in\mathcal F$,

$$
\mu\Big(\liminf_{n\to\infty}A_n\Big)\le\liminf_{n\to\infty}\mu(A_n).
$$

Si además $\mu\big(\bigcup_{k\ge1}A_k\big)<\infty$ (por ejemplo, si $\mu$ es finita), entonces

$$
\limsup_{n\to\infty}\mu(A_n)\le\mu\Big(\limsup_{n\to\infty}A_n\Big),
$$

y en particular, si $A_n$ tiene límite $A$, entonces $\mu(A_n)\to\mu(A)$.

**Demostración · [Proposición 3.26](https://aaramirez.github.io/medida/03-medidas.html#prop-medida-limites).** **Idea:** cada $A_n$ está entre su piso y su techo; la medida del piso sube hasta la del límite inferior y la del techo baja hasta la del límite superior.

Sean $B_n=\bigcap_{k\ge n}A_k$ y $C_n=\bigcup_{k\ge n}A_k$. Entonces $B_n\subseteq A_n\subseteq C_n$, $B_n\uparrow\liminf A_n$ y $C_n\downarrow\limsup A_n$. Por la monotonía, $\mu(B_n)\le\mu(A_n)$. Por la continuidad por abajo, $\mu(B_n)\to\mu(\liminf A_n)$, y tomando límite inferior en la desigualdad queda la primera afirmación. Para la segunda, $\mu(A_n)\le\mu(C_n)$ y $\mu(C_1)<\infty$ por hipótesis, así que la continuidad por arriba da $\mu(C_n)\to\mu(\limsup A_n)$; tomando límite superior queda la desigualdad. Si $\liminf A_n=\limsup A_n=A$, juntando las dos,

$$
\mu(A)\le\liminf\mu(A_n)\le\limsup\mu(A_n)\le\mu(A),
$$

y por la [Proposición 1.3](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#prop-limsup-converge) $\mu(A_n)\to\mu(A)$.

∎

Sin la hipótesis de medida finita, la segunda desigualdad falla: con la longitud y $A_n=[n,n+1]$, cada $A_n$ mide $1$ pero $\limsup A_n=\varnothing$ (cada punto está en a lo sumo dos de ellos), así que $\limsup\mu(A_n)=1>0$.

La continuidad por abajo no es un accidente: es otra forma de decir «σ-aditiva». Una función finitamente aditiva que además es continua por abajo ya es una medida. Este es el criterio que usaremos en el capítulo 4 para comprobar que la longitud se extiende a una medida.

**Proposición 3.27** (σ-aditividad y continuidad). Sea $\mu:\mathcal F\to[0,\infty]$ finitamente aditiva en una σ-álgebra $\mathcal F$. Entonces $\mu$ es una medida si y solo si es continua por abajo: $A_n\uparrow A$ implica $\mu(A_n)\to\mu(A)$.

**Demostración · [Proposición 3.27](https://aaramirez.github.io/medida/03-medidas.html#prop-caract-sigma).** **Idea:** una serie es el límite de sus sumas parciales, y las uniones parciales de una sucesión disjunta crecen hacia la unión total.

Si $\mu$ es una medida, es continua por abajo por el [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html#teo-continuidad-medida). Recíprocamente, sean $A_1,A_2,\dots$ disjuntos y $E_n=A_1\cup\dots\cup A_n$. Los $E_n$ crecen hacia $\bigcup_kA_k$. Por la aditividad finita, $\mu(E_n)=\sum_{k=1}^n\mu(A_k)$, y por la continuidad,

$$
\mu\Big(\bigcup_kA_k\Big)=\lim_{n\to\infty}\mu(E_n)=\lim_{n\to\infty}\sum_{k=1}^n\mu(A_k)=\sum_{k\ge1}\mu(A_k).
$$

∎

## El lema de Borel–Cantelli

¿Cuántas veces ocurre una sucesión de eventos cada vez más raros? Si $A_n$ es «el día $n$ el sistema falla» y las probabilidades bajan, uno espera que los fallos terminen por desaparecer. El lema de Borel–Cantelli dice exactamente cuándo: si la suma de las probabilidades es finita, casi todos los puntos están solo en finitos $A_n$. Recuerda que, por el [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#teo-puntos), $\limsup A_n$ es el conjunto de los puntos que están en **infinitos** $A_n$.

**Lema 3.28** (primer lema de Borel–Cantelli). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida y $A_n\in\mathcal F$. Si

$$
\sum_{n\ge1}\mu(A_n)<\infty,
$$

entonces $\mu\big(\limsup_n A_n\big)=0$: el conjunto de los puntos que están en infinitos $A_n$ tiene medida cero.

**Demostración · [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html#lema-borel-cantelli).** **Idea:** el límite superior está dentro de cada cola $\bigcup_{k\ge n}A_k$, y la medida de la cola está acotada por el resto de una serie convergente, que tiende a cero.

Para cada $n$, $\limsup A_k=\bigcap_m\bigcup_{k\ge m}A_k\subseteq\bigcup_{k\ge n}A_k$. Por la monotonía y la subaditividad ([Proposición 3.21](https://aaramirez.github.io/medida/03-medidas.html#prop-subaditividad)),

$$
\mu\Big(\limsup_k A_k\Big)\le\mu\Big(\bigcup_{k\ge n}A_k\Big)\le\sum_{k\ge n}\mu(A_k).
$$

El lado derecho es la cola de una serie convergente, así que tiende a $0$ cuando $n\to\infty$. El lado izquierdo no depende de $n$, así que vale $0$.

∎

El lema no pide que la medida sea finita ni que los eventos sean independientes: solo pide que «el presupuesto total» $\sum\mu(A_n)$ sea finito. Si los eventos $A_n=$ «la pérdida del día $n$ supera el umbral» tienen probabilidades $P(A_n)=1/n^2$, como $\sum 1/n^2<\infty$, con probabilidad uno solo hay finitos días con pérdidas por encima del umbral.

**Observación 3.29** (el recíproco necesita más). Si $\sum\mu(A_n)=\infty$, no se puede concluir nada sin más hipótesis. En $[0,1]$ con la longitud, los $A_n=(0,\tfrac1n)$ cumplen $\sum\tfrac1n=\infty$, pero decrecen hacia $\varnothing$, así que $\limsup A_n=\varnothing$. El **segundo lema de Borel–Cantelli** dice que, si $P$ es una probabilidad, los eventos son **independientes** (*independent*) y $\sum P(A_n)=\infty$, entonces $P(\limsup A_n)=1$: ocurren infinitos con probabilidad uno. La independencia se define y se usa más adelante en el libro; el laboratorio muestra los dos lemas a la vez.

> **Laboratorio interactivo: Borel–Cantelli por simulación**
>
> Cada fila es una trayectoria: una sucesión de eventos independientes con $P(A_n)=1/n^p$, y cada marca es un $n$ en el que el evento ocurrió (el eje es logarítmico). Mueve $p$ y simula de nuevo. Abajo, el número promedio de eventos ocurridos hasta $n$ en 400 trayectorias, junto con la suma $\sum_{k\le n}1/k^p$.
>
> Se usa en la página: https://aaramirez.github.io/medida/03-medidas.html#03-lab-4

## Medidas que coinciden: unicidad

Para saber si dos medidas son iguales, ¿hay que compararlas en todos los conjuntos medibles? No: basta compararlas en una familia pequeña que genere la σ-álgebra, siempre que esa familia sea cerrada bajo intersecciones. Es el resultado que permite decir, por ejemplo, que la distribución de una variable aleatoria queda determinada por su función de distribución.

Recuerda del capítulo 2 dos tipos de familias. Un **π-sistema** (*π-system*) es una familia $\mathcal P$ de subconjuntos de $\Omega$ cerrada bajo intersecciones finitas: si $A,B\in\mathcal P$, entonces $A\cap B\in\mathcal P$. Los intervalos $(-\infty,x]$ forman un π-sistema, y también los intervalos $(a,b]$. Un **λ-sistema** (*λ-system*, o sistema de Dynkin) es una familia $\mathcal D$ que contiene a $\Omega$, que contiene a $B\setminus A$ cuando $A,B\in\mathcal D$ y $A\subseteq B$, y que contiene a la unión de toda sucesión creciente de elementos suyos. El **teorema π-λ** de Dynkin, del capítulo 2, dice: si un λ-sistema contiene a un π-sistema $\mathcal P$, contiene a toda la σ-álgebra $\sigma(\mathcal P)$ que $\mathcal P$ genera.

**Teorema 3.30** (unicidad de medidas). Sea $\mathcal P$ un π-sistema en $\Omega$ y sean $\mu,\nu$ dos medidas en $(\Omega,\sigma(\mathcal P))$ que coinciden en $\mathcal P$. Si se cumple una de estas dos condiciones:

1. $\mu$ y $\nu$ son finitas y $\mu(\Omega)=\nu(\Omega)$, o
2. hay conjuntos $\Omega_n\in\mathcal P$ con $\Omega_n\uparrow\Omega$ y $\mu(\Omega_n)=\nu(\Omega_n)<\infty$,

entonces $\mu=\nu$ en toda la σ-álgebra $\sigma(\mathcal P)$.

**Demostración · [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html#teo-unicidad-medidas).** **Idea:** la familia de los conjuntos donde las dos medidas coinciden es un λ-sistema; como contiene al π-sistema, el teorema π-λ la obliga a contener toda la σ-álgebra.

**Caso 1.** Sea $\mathcal D=\{A\in\sigma(\mathcal P):\mu(A)=\nu(A)\}$. Veamos que es un λ-sistema. Contiene a $\Omega$ por hipótesis. Si $A\subseteq B$ están en $\mathcal D$, como las medidas son finitas, la [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia) da $\mu(B\setminus A)=\mu(B)-\mu(A)=\nu(B)-\nu(A)=\nu(B\setminus A)$. Si $A_n\in\mathcal D$ crecen hacia $A$, la continuidad por abajo da $\mu(A)=\lim\mu(A_n)=\lim\nu(A_n)=\nu(A)$. Como $\mathcal P\subseteq\mathcal D$, el teorema π-λ del capítulo 2 da $\sigma(\mathcal P)\subseteq\mathcal D$.

**Caso 2.** Para cada $n$, define $\mu_n(A)=\mu(A\cap\Omega_n)$ y $\nu_n(A)=\nu(A\cap\Omega_n)$. Son medidas finitas en $\sigma(\mathcal P)$ ([Ejercicio 3.5](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-5)) con $\mu_n(\Omega)=\nu_n(\Omega)$. Coinciden en $\mathcal P$, porque si $A\in\mathcal P$, entonces $A\cap\Omega_n\in\mathcal P$. Por el caso 1, $\mu_n=\nu_n$ en $\sigma(\mathcal P)$. Para $A\in\sigma(\mathcal P)$, $A\cap\Omega_n\uparrow A$, y la continuidad por abajo da $\mu(A)=\lim\mu_n(A)=\lim\nu_n(A)=\nu(A)$.

∎

Las dos hipótesis hacen falta. Si $\Omega=\{1,2\}$ y $\mathcal P=\{\{1\}\}$, entonces $\delta_1$ y $\delta_1+\delta_2$ coinciden en $\mathcal P$ y son finitas, pero no en $\Omega$: falta $\mu(\Omega)=\nu(\Omega)$. Y en la recta, la medida de conteo de los racionales y el doble de ella valen $\infty$ en todo intervalo $(a,b]$ con $a<b$, pero al punto $\{0\}$ le dan $1$ y $2$: falta la finitud. El [Ejercicio 3.10](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-10) muestra que tampoco se puede quitar «π-sistema».

**Corolario 3.31** (la función de distribución determina la probabilidad). Si $P$ y $Q$ son medidas de probabilidad en $(\mathbb R,\mathcal B(\mathbb R))$ con $P\big((-\infty,x]\big)=Q\big((-\infty,x]\big)$ para todo $x\in\mathbb R$, entonces $P=Q$.

**Demostración · [Corolario 3.31](https://aaramirez.github.io/medida/03-medidas.html#cor-funcion-distribucion).** **Idea:** las semirrectas $(-\infty,x]$ forman un π-sistema que genera los borelianos.

La familia $\mathcal P=\{(-\infty,x]:x\in\mathbb R\}$ es un π-sistema, porque $(-\infty,x]\cap(-\infty,y]=(-\infty,\min(x,y)]$, y en el capítulo 2 vimos que genera $\mathcal B(\mathbb R)$. $P$ y $Q$ coinciden en $\mathcal P$ y $P(\mathbb R)=Q(\mathbb R)=1$. Por el caso 1 del [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html#teo-unicidad-medidas), $P=Q$.

∎

## Conjuntos de medida cero y «casi en todas partes»

En el ejemplo de la moneda, «nunca sale cara» es posible pero tiene probabilidad cero. Para la medida, los conjuntos de medida cero son invisibles: se pueden agregar o quitar sin cambiar ninguna medida. Eso lleva a una de las expresiones más usadas del libro.

**Definición 3.32** (conjunto nulo). En un espacio de medida $(\Omega,\mathcal F,\mu)$, un **conjunto nulo** (*null set*, o conjunto de medida cero) es un $N\in\mathcal F$ con $\mu(N)=0$.

**Ejemplo 3.33**. Con $\delta_{x_0}$, todo conjunto que no contiene a $x_0$ es nulo. Con la medida de conteo, el único conjunto nulo es $\varnothing$. Con una medida discreta, un conjunto es nulo si y solo si todos los puntos $x_i$ que contiene tienen peso $p_i=0$. Con la longitud (adelanto del capítulo 4), cada punto es nulo, y por la subaditividad también lo es cualquier conjunto numerable, como $\mathbb Q$: $\ell(\mathbb Q)\le\sum_{q}\ell(\{q\})=0$.

**Contraejemplo.** Que un conjunto «se vea chico» no lo hace nulo: depende de la medida. Con $\delta_0$, el punto $\{0\}$ mide $1$ y toda la recta salvo el $0$ mide $0$.

Por la subaditividad, **una unión numerable de conjuntos nulos es nula**: $\mu(\bigcup N_k)\le\sum\mu(N_k)=0$. Esta propiedad, pequeña, se usa todo el tiempo.

**Definición 3.34** (casi en todas partes). Una propiedad de los puntos de $\Omega$ vale **casi en todas partes** (*almost everywhere*, abreviado c.t.p. en español y a.e. en inglés), o **μ-casi en todas partes**, si el conjunto de los puntos donde falla está contenido en un conjunto nulo. Cuando $\mu$ es una probabilidad se dice **casi seguramente** (*almost surely*, c.s. o a.s.).

**Ejemplo 3.35**. Con la longitud en $[0,1]$, la indicadora $\mathbf 1_{\mathbb Q}$ vale $0$ casi en todas partes: falla solo en los racionales, que forman un conjunto nulo. Con la moneda, «sale cara alguna vez» ocurre casi seguramente. Y el [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html#lema-borel-cantelli) se puede leer así: si $\sum\mu(A_n)<\infty$, casi todo punto está solo en finitos $A_n$.

**Contraejemplo.** Con la medida de conteo, «casi en todas partes» quiere decir «en todas partes», porque el único conjunto nulo es el vacío.

La definición dice «contenido en un conjunto nulo» y no «es un conjunto nulo» por una razón: el conjunto donde falla la propiedad puede no estar en $\mathcal F$. Un subconjunto de un conjunto nulo no tiene por qué ser medible, y eso molesta. Las medidas en las que no pasa tienen nombre.

**Definición 3.36** (medida completa). Un espacio de medida $(\Omega,\mathcal F,\mu)$ es **completo** (*complete*), y se dice que $\mu$ es una medida completa, si todo subconjunto de un conjunto nulo está en $\mathcal F$ (y entonces, por la monotonía, también es nulo).

**Ejemplo 3.37**. Todo espacio con $\mathcal F=\mathcal P(\Omega)$ es completo, porque todos los subconjuntos están en $\mathcal F$.

**Contraejemplo.** Sea $\Omega=\{1,2,3\}$, $\mathcal F=\{\varnothing,\{1\},\{2,3\},\Omega\}$ y $\mu=\delta_1$. El conjunto $\{2,3\}$ es nulo, pero $\{2\}\subseteq\{2,3\}$ no está en $\mathcal F$: el espacio no es completo.

**Observación 3.38**. Todo espacio de medida se puede **completar** (*completion*): se agregan a $\mathcal F$ todos los conjuntos de la forma $A\cup M$, con $A\in\mathcal F$ y $M$ subconjunto de un conjunto nulo, y se define $\bar\mu(A\cup M)=\mu(A)$. Se obtiene una σ-álgebra más grande y una medida completa que extiende a $\mu$. En el capítulo 4, la medida de Lebesgue resultará ser la completación de la longitud en los borelianos.

## Ejemplos resueltos

**Ejemplo 3.39**. **Dos dados.** Se lanzan dos dados justos: $\Omega=\{1,\dots,6\}^2$, con 36 resultados de probabilidad $\tfrac1{36}$ cada uno. Sea $A$ «la suma es 7» y $B$ «salen dobles». ¿Cuánto vale $P(A\cup B)$?

1. $A$ tiene seis resultados: $(1,6)$, $(2,5)$, $(3,4)$, $(4,3)$, $(5,2)$ y $(6,1)$. Así que $P(A)=\tfrac6{36}$.
2. $B$ tiene seis resultados, de $(1,1)$ a $(6,6)$, así que $P(B)=\tfrac6{36}$.
3. Una suma de 7 nunca es doble (sería $3{,}5+3{,}5$), así que $A\cap B=\varnothing$.
4. Por la inclusión-exclusión, $P(A\cup B)=\tfrac6{36}+\tfrac6{36}-0=\tfrac13$.

Si en cambio $B$ es «algún dado sale 6», entonces $P(B)=\tfrac{11}{36}$, $A\cap B=\{(1,6),(6,1)\}$ y $P(A\cup B)=\tfrac{6+11-2}{36}=\tfrac{15}{36}$.

**Ejemplo 3.40**. **Contar con tres conjuntos.** ¿Cuántos números del 1 al 100 son divisibles por 2, por 3 o por 5? Usa la medida de conteo en $\{1,\dots,100\}$ y llama $D_k$ a los múltiplos de $k$. El número de múltiplos de $k$ hasta 100 es la parte entera de $100/k$, y un número es múltiplo de dos primos distintos si y solo si es múltiplo de su producto. Por [(3.2)](https://aaramirez.github.io/medida/03-medidas.html#eq:inclusion-exclusion-3),

$$
\#(D_2\cup D_3\cup D_5)=50+33+20-16-10-6+3=74.
$$

Los 26 restantes son el $1$ y los números cuyos factores primos son todos mayores que 5, como $7$, $49$ o $91$.

**Ejemplo 3.41**. **Esperar el primer éxito.** Una campaña llama a clientes hasta lograr la primera venta; cada llamada vende con probabilidad $q\in(0,1)$, independientemente de las demás. La probabilidad de que la primera venta sea en la llamada $k$ es $p_k=(1-q)^{k-1}q$. Esto define una medida discreta en $\mathbb N$:

1. Es una probabilidad: $\sum_{k\ge1}(1-q)^{k-1}q=q\cdot\frac{1}{1-(1-q)}=1$.
2. La probabilidad de que la primera venta caiga en una llamada par es, por la σ-aditividad, $\sum_{j\ge1}p_{2j}=q(1-q)\sum_{j\ge0}(1-q)^{2j}=\frac{q(1-q)}{1-(1-q)^2}=\frac{1-q}{2-q}$.
3. Con $q=\tfrac12$ da $\tfrac13$: aunque haya tantos pares como impares, los impares pesan más porque la llamada 1 se lleva la mitad de la probabilidad.

El paso 2 suma infinitos pedazos disjuntos, $\{2\},\{4\},\{6\},\dots$: es la regla 4 en acción.

**Ejemplo 3.42**. **Errores que dejan de ocurrir.** Un algoritmo hace una estimación cada día, y el evento $E_n$ «el error del día $n$ supera $0{,}01$» tiene probabilidad a lo sumo $\tfrac{5}{n^{3/2}}$. Como $\sum_n 5n^{-3/2}<\infty$ (es una serie $p$ con $p=\tfrac32>1$), el [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html#lema-borel-cantelli) da $P(\limsup E_n)=0$. En palabras: casi seguramente, a partir de algún día (que depende de la trayectoria) el error se queda por debajo de $0{,}01$ para siempre. Si la cota fuera $\tfrac5n$, la serie divergería y el lema no diría nada.

### Práctica (en el navegador): Series que convergen y colas que se apagan

Abre la calculadora gráfica gratuita de Desmos (https://www.desmos.com/calculator), que no pide registro, y pega estas líneas, una por renglón. La primera crea un deslizador para $p$:

```
p=2
S(n)=\sum_{k=1}^{n}k^{-p}
n=[1...200]
(n,S(n))
T(m)=\sum_{k=m}^{2000}k^{-p}
(n,T(n))
```

Los puntos $(n,S(n))$ son las sumas parciales de $\sum 1/k^p$ y los puntos $(n,T(n))$ son las colas, que en la demostración del lema de Borel–Cantelli acotan $P(\limsup A_k)$. Mueve $p$ entre $0{,}5$ y $3$.

**Qué observar:** con $p>1$, las sumas parciales se aplanan y las colas bajan hacia $0$: la cota $\sum_{k\ge n}P(A_k)$ se puede hacer tan chica como se quiera. Con $p=1$ o menos, las sumas parciales siguen subiendo sin techo y las colas no se acercan a $0$ (y crecerían si se sumara más allá de 2000): la cota del lema no sirve.

## En la práctica

> **En la práctica.** **Probabilidad.** Toda la probabilidad moderna parte de la [Definición 3.10](https://aaramirez.github.io/medida/03-medidas.html#def-medida-finita): un modelo probabilístico es un espacio de medida con masa total 1. Las reglas que se aprenden en un primer curso, como $P(A^c)=1-P(A)$ o $P(A\cup B)=P(A)+P(B)-P(A\cap B)$, son la [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia) y la [Proposición 3.22](https://aaramirez.github.io/medida/03-medidas.html#prop-inclusion-exclusion) con $\mu(\Omega)=1$.
>
> **Riesgo.** Un banco que estima la probabilidad de que fallen a la vez varios deudores usa inclusión-exclusión, y cuando no conoce las probabilidades conjuntas usa la cota de la unión, $P(A_1\cup\dots\cup A_n)\le\sum P(A_i)$, que es la subaditividad. Es la cota más conservadora posible: no supone nada sobre la dependencia entre los eventos. El lema de Borel–Cantelli es la herramienta para probar que pérdidas extremas cada vez menos probables dejan de ocurrir.
>
> **Seguros.** La masa total de siniestros de una cartera se reparte entre pólizas, regiones o meses que no se enciman; que el total sea la suma de las partes, también con infinitos períodos, es la σ-aditividad. Una medida discreta con pesos $p_k$ en los montos posibles de un siniestro es un modelo de severidad.
>
> **Datos e IA.** Un conjunto de datos $x_1,\dots,x_n$ es una medida: la **medida empírica** (*empirical measure*) $\frac1n\sum_{i=1}^n\delta_{x_i}$, una medida discreta con peso $\frac1n$ en cada observación. La fracción de datos que cae en un conjunto $A$ es su medida. Entrenar un modelo es, en buena parte, acercar la medida que el modelo genera a esa medida empírica.

## Ejercicios

**Ejercicio 3.1** ★☆☆. En $\Omega=\{a,b,c\}$ con $\mathcal F=\mathcal P(\Omega)$, decide cuáles de estas funciones son medidas: (a) $\mu(A)=\#A$ si $\#A\le1$ y $\mu(A)=5$ si $\#A\ge2$; (b) $\mu(A)=\mathbf 1_A(b)+2\cdot\mathbf 1_A(c)$; (c) $\mu(A)=1$ para todo $A$.

**Pista.** En un conjunto finito, ser medida es lo mismo que ser finitamente aditiva y valer cero en el vacío. Prueba con $A=\{a\}$ y $B=\{b\}$.

**Solución.** (a) No: $\mu(\{a\})+\mu(\{b\})=2$ pero $\mu(\{a,b\})=5$. (b) Sí: es $\delta_b+2\delta_c$, la medida discreta con peso $1$ en $b$, $2$ en $c$ y $0$ en $a$. (c) No: $\mu(\varnothing)=1\neq0$.

**Ejercicio 3.2** ★☆☆. En $\mathbb N$ sea $\mu=\delta_1+2\delta_2+3\delta_3$. Calcula $\mu(\{1,2\})$, $\mu(\text{pares})$, $\mu(\text{primos})$ y $\mu(\mathbb N)$. ¿Es finita? ¿Es σ-finita? ¿Qué conjuntos son nulos?

**Pista.** Suma los pesos de los puntos del conjunto que tienen peso: solo $1$, $2$ y $3$ lo tienen.

**Solución.** $\mu(\{1,2\})=1+2=3$, $\mu(\text{pares})=2$ (solo el $2$ tiene peso), $\mu(\text{primos})=2+3=5$ (el $1$ no es primo) y $\mu(\mathbb N)=6$. Es finita, y por lo tanto σ-finita. Un conjunto es nulo si y solo si no contiene a $1$, ni a $2$, ni a $3$.

**Ejercicio 3.3** ★☆☆. Si $P(A)=0{,}6$, $P(B)=0{,}5$ y $P(A\cap B)=0{,}3$, calcula $P(A\cup B)$, $P(A\setminus B)$ y la probabilidad de que no ocurra ninguno de los dos.

**Pista.** Usa la inclusión-exclusión, la [Proposición 3.19](https://aaramirez.github.io/medida/03-medidas.html#prop-monotonia) con $A\cap B\subseteq A$, y el complemento de $A\cup B$.

**Solución.** $P(A\cup B)=0{,}6+0{,}5-0{,}3=0{,}8$. $P(A\setminus B)=P(A)-P(A\cap B)=0{,}3$. «Ninguno» es $(A\cup B)^c$, de probabilidad $1-0{,}8=0{,}2$.

**Ejercicio 3.4** ★★☆. Sean $\mu,\nu,\mu_1,\mu_2,\dots$ medidas en $(\Omega,\mathcal F)$ y $c\ge0$. Demuestra que $\mu+\nu$, $c\,\mu$ y $\sum_{n\ge1}\mu_n$ son medidas. Deduce de nuevo que las medidas discretas lo son.

**Pista.** Para la suma infinita necesitas intercambiar dos sumas, $\sum_k\sum_n=\sum_n\sum_k$. Con términos no negativos eso siempre se puede: las dos dan el supremo de las sumas finitas.

**Solución.** Las tres valen $0$ en $\varnothing$. Si los $A_k$ son disjuntos, $(\mu+\nu)(\bigcup A_k)=\sum_k\mu(A_k)+\sum_k\nu(A_k)=\sum_k(\mu+\nu)(A_k)$, y $c\mu(\bigcup A_k)=c\sum_k\mu(A_k)=\sum_k c\mu(A_k)$ (con $0\cdot\infty=0$ si $c=0$). Para la suma infinita, $\sum_n\mu_n(\bigcup_kA_k)=\sum_n\sum_k\mu_n(A_k)=\sum_k\sum_n\mu_n(A_k)$, y el intercambio es válido porque los términos son no negativos. Una medida discreta es $\sum_i p_i\delta_{x_i}$, suma de múltiplos de medidas de Dirac.

**Ejercicio 3.5** ★★☆. Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida y $B\in\mathcal F$. Demuestra que $\mu_B(A)=\mu(A\cap B)$ es una medida en $(\Omega,\mathcal F)$, la **restricción** de $\mu$ a $B$. Si $P$ es una probabilidad y $P(B)>0$, deduce que $P(A\mid B)=P(A\cap B)/P(B)$ es una probabilidad.

**Pista.** Si los $A_n$ son disjuntos, los $A_n\cap B$ también, y $(\bigcup A_n)\cap B=\bigcup(A_n\cap B)$.

**Solución.** $\mu_B(\varnothing)=\mu(\varnothing)=0$. Si los $A_n$ son disjuntos, los $A_n\cap B$ también, y $\mu_B(\bigcup A_n)=\mu(\bigcup(A_n\cap B))=\sum\mu(A_n\cap B)=\sum\mu_B(A_n)$. Para la probabilidad condicional, $P(\cdot\mid B)=\frac1{P(B)}P_B$ es un múltiplo de una medida ([Ejercicio 3.4](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-4)) y vale $P(\Omega\cap B)/P(B)=1$ en $\Omega$.

**Ejercicio 3.6** ★★☆. Demuestra que la continuidad por arriba sigue valiendo si, en lugar de $\mu(A_1)<\infty$, se pide que $\mu(A_k)<\infty$ para **algún** $k$. Luego da un ejemplo, distinto de los del capítulo, de $A_n\downarrow\varnothing$ con $\mu(A_n)=\infty$ para todo $n$.

**Pista.** Una sucesión decreciente que empieza en $A_k$ tiene la misma intersección que la que empieza en $A_1$. Para el ejemplo, prueba con la medida de conteo en los enteros $\mathbb Z$.

**Solución.** La sucesión $A_k,A_{k+1},\dots$ decrece, su primer término tiene medida finita y su intersección es la misma $A$, porque quitar los primeros términos de una sucesión decreciente no cambia la intersección. El teorema aplicado a ella da $\mu(A_n)\to\mu(A)$. Ejemplo: medida de conteo en $\mathbb Z$ y $A_n=\{\dots,-n-1,-n\}$, los enteros menores o iguales que $-n$; cada uno es infinito y la intersección es vacía. (Con la longitud en $(0,1)$ no sirve: todo subconjunto mide a lo sumo $1$.)

**Ejercicio 3.7** ★★☆. Demuestra la **desigualdad de Bonferroni** $P(A\cap B)\ge P(A)+P(B)-1$ y, más en general, $P(A_1\cap\dots\cap A_n)\ge1-\sum_{i=1}^nP(A_i^c)$. Si cada uno de 20 controles de un sistema funciona con probabilidad $0{,}995$, ¿qué puedes asegurar sobre la probabilidad de que funcionen todos, sin saber nada de su dependencia?

**Pista.** Pasa al complemento con De Morgan: $(A_1\cap\dots\cap A_n)^c=A_1^c\cup\dots\cup A_n^c$, y usa la subaditividad.

**Solución.** $P(\bigcap A_i)=1-P(\bigcup A_i^c)\ge1-\sum P(A_i^c)$ por la subaditividad. Con $n=2$: $1-(1-P(A))-(1-P(B))=P(A)+P(B)-1$. Con 20 controles, $\sum P(A_i^c)=20\cdot0{,}005=0{,}1$, así que todos funcionan con probabilidad al menos $0{,}9$, sea cual sea la dependencia entre ellos.

**Ejercicio 3.8** ★★★. Sea $\mu$ σ-finita, con $\Omega=\bigcup_n\Omega_n$ y $\mu(\Omega_n)<\infty$. Demuestra que se puede elegir otra sucesión $\Omega'_n$ con la misma propiedad que sea (a) creciente, y otra que sea (b) disjunta. Deduce que, si $\mu$ es σ-finita y no es la medida cero, existe una medida de probabilidad $P$ con los mismos conjuntos nulos que $\mu$.

**Pista.** (a) Uniones parciales. (b) El [Lema 3.20](https://aaramirez.github.io/medida/03-medidas.html#lema-disjuntar). Para la probabilidad, reparte pesos $2^{-n}$ entre los pedazos disjuntos: $P(A)=\sum_n 2^{-n}\,\mu(A\cap\Omega'_n)/\mu(\Omega'_n)$, cuidando los pedazos de medida cero.

**Solución.** (a) $\Omega'_n=\Omega_1\cup\dots\cup\Omega_n$ crece, cubre $\Omega$ y $\mu(\Omega'_n)\le\sum_{k\le n}\mu(\Omega_k)<\infty$. (b) Los $B_n$ del [Lema 3.20](https://aaramirez.github.io/medida/03-medidas.html#lema-disjuntar) son disjuntos, cubren $\Omega$ y $\mu(B_n)\le\mu(\Omega_n)<\infty$. Para la probabilidad, de los $B_n$ disjuntos quita los de medida cero (no son todos, porque $\mu\neq0$) y renumera los demás como $C_1,C_2,\dots$. Elige pesos $c_n>0$ con $\sum_nc_n=1$: $c_n=2^{-n}$ si hay infinitos $C_n$, y $c_n=1/K$ si hay $K$. Define $P(A)=\sum_n c_n\,\mu(A\cap C_n)/\mu(C_n)$. Es una medida por el [Ejercicio 3.4](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-4) y el [Ejercicio 3.5](https://aaramirez.github.io/medida/03-medidas.html#ejr-3-5), y $P(\Omega)=\sum c_n=1$. Si $\mu(A)=0$, todos los términos son $0$; si $P(A)=0$, entonces $\mu(A\cap C_n)=0$ para todo $n$, y como $A$ está cubierto por los $C_n$ y por los $B_n$ nulos que quitamos, $\mu(A)=0$ por la subaditividad.

**Ejercicio 3.9** ★★★. Sean $f_n:\Omega\to\mathbb R$ funciones tales que, para cada $\varepsilon>0$ y cada $n$, el conjunto $A_n(\varepsilon)=\{x:|f_n(x)|>\varepsilon\}$ está en $\mathcal F$ y $\sum_n\mu\big(A_n(\varepsilon)\big)<\infty$. Demuestra que $f_n(x)\to0$ para $\mu$-casi todo $x$.

**Pista.** Para cada $m$, aplica Borel–Cantelli con $\varepsilon=1/m$. El conjunto donde $f_n(x)$ no tiende a $0$ es la unión sobre $m$ de los $\limsup_nA_n(1/m)$.

**Solución.** Si $f_n(x)\not\to0$, existe $m$ con $|f_n(x)|>1/m$ para infinitos $n$, es decir, $x\in\limsup_nA_n(1/m)$. Así, el conjunto donde falla la convergencia está contenido en $N=\bigcup_{m\ge1}\limsup_nA_n(1/m)$. Por el [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html#lema-borel-cantelli), cada $\limsup_nA_n(1/m)$ es nulo, y una unión numerable de nulos es nula. Luego $f_n\to0$ casi en todas partes. Es el esquema con el que se prueba la convergencia casi segura de muchos estimadores.

**Ejercicio 3.10** ★★★. En $\Omega=\{1,2,3,4\}$ sea $\mathcal C=\{\{1,2\},\{2,3\}\}$. Comprueba que $\sigma(\mathcal C)=\mathcal P(\Omega)$ y encuentra dos probabilidades distintas en $\mathcal P(\Omega)$ que coinciden en $\mathcal C$. ¿Qué hipótesis del [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html#teo-unicidad-medidas) falla?

**Pista.** Con $\{1,2\}$ y $\{2,3\}$ se fabrican $\{2\}$, $\{1\}$, $\{3\}$ y $\{4\}$. Para las probabilidades, compara la uniforme con una que no le dé peso al $2$.

**Solución.** $\{1,2\}\cap\{2,3\}=\{2\}$, $\{1,2\}\setminus\{2\}=\{1\}$, $\{2,3\}\setminus\{2\}=\{3\}$ y $\{4\}$ es el complemento de $\{1,2,3\}$; con los cuatro puntos se obtiene todo $\mathcal P(\Omega)$. La uniforme $P=\tfrac14(\delta_1+\delta_2+\delta_3+\delta_4)$ y $Q=\tfrac12(\delta_1+\delta_3)$ dan $\tfrac12$ a $\{1,2\}$ y a $\{2,3\}$, pero $P(\{2\})=\tfrac14\neq0=Q(\{2\})$. Falla que $\mathcal C$ sea un π-sistema: $\{1,2\}\cap\{2,3\}=\{2\}\notin\mathcal C$. Si se agrega $\{2\}$, el teorema obliga a que coincidan en todo.

## Con la IA

### Prompt para la IA: ¿Es o no es una medida?

```
Dame cinco funciones de conjuntos sobre un conjunto pequeño o sobre los naturales (algunas medidas y otras no) sin decirme cuáles son. Para cada una, yo diré si es una medida y por qué, comprobando que vale cero en el vacío, que no es negativa y que es σ-aditiva. Después corrige mis respuestas y, para las que no son medidas, muéstrame el contraejemplo más simple.
```

### Prompt para la IA: Revisa mi demostración de la continuidad

```
Voy a escribir la demostración de que, si una sucesión de conjuntos decrece y el primero tiene medida finita, la medida de la intersección es el límite de las medidas. Revísala línea por línea: dime en qué paso se usa que la medida del primero es finita y qué pasaría sin esa hipótesis. No me des la demostración completa a menos que te la pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la densidad natural de un conjunto de números naturales (por ejemplo, la de los pares o la de los primos) y por qué no es una medida en $\mathcal P(\mathbb N)$?
   Pista: busca «natural density» y piensa en los conjuntos de un solo punto.
2. ¿Por qué Bruno de Finetti defendía una probabilidad solo finitamente aditiva, y qué argumentos daba Kolmogorov a favor de la σ-aditividad?
3. ¿Qué dice la ley 0-1 de Kolmogorov y qué relación tiene con el segundo lema de Borel–Cantelli?
   Pista: busca «evento de cola».
4. ¿Qué es una medida con signo y qué afirma la descomposición de Hahn?
   Pista: piensa en ganancias y pérdidas como una «masa» que puede ser negativa.
5. ¿Qué es una medida de Haar y por qué la longitud en la recta es un ejemplo?
   Pista: busca la palabra «invariante».

## Pruébate

### Pruébate

- **¿Cuáles son las dos condiciones que definen una medida?**
  Respuesta: Que el vacío mida cero y que sea σ-aditiva: la medida de una unión numerable de conjuntos disjuntos es la suma de las medidas. La no negatividad está en que los valores son de $[0,\infty]$.
- **Si $A\subseteq B$ y $\mu(B)=5$, ¿qué puedes decir de $\mu(A)$?**
  Respuesta: Que $\mu(A)\le5$, por la monotonía, y que $\mu(B\setminus A)=5-\mu(A)$.
- **¿Por qué la continuidad por arriba falla con $A_n=[n,\infty)$?**
  Respuesta: Porque cada $A_n$ tiene longitud infinita, mientras que su intersección es vacía. El teorema pide que algún $A_n$ tenga medida finita.
- **Si $P(A_n)=1/n$, ¿el primer lema de Borel–Cantelli asegura que ocurren solo finitos $A_n$?**
  Respuesta: No: $\sum1/n=\infty$, así que el lema no dice nada. Que ocurran infinitos o finitos depende de cómo se relacionan los eventos.
- **¿Qué medida tiene un conjunto numerable bajo la longitud? ¿Y bajo la medida de conteo?**
  Respuesta: Bajo la longitud, cero (es unión numerable de puntos, cada uno de longitud cero). Bajo la de conteo, su número de elementos, que es infinito si el conjunto es infinito.
- **¿Por qué bastan las semirrectas $(-\infty,x]$ para identificar una probabilidad en la recta?**
  Respuesta: Porque forman un π-sistema que genera los borelianos, y dos probabilidades que coinciden en un π-sistema coinciden en la σ-álgebra que genera.

---

# La medida de Lebesgue

*Un intervalo mide lo que va de un extremo al otro. ¿Y los racionales, el conjunto de Cantor o una nube de puntos sin ningún intervalo dentro? La respuesta de Lebesgue: taparlos con intervalos y quedarse con la cobertura más barata.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.

## La idea: medir conjuntos raros tapándolos con intervalos

Todo el mundo sabe medir un intervalo: $[2,5]$ mide $3$. Una unión de intervalos separados también es fácil: se suman los largos. Pero en teoría de la medida aparecen conjuntos mucho más raros, y hay que decidir cuánto miden:

- los números racionales de $[0,1]$, que están en todas partes pero son «pocos»;
- los irracionales de $[0,1]$, que también están en todas partes;
- el conjunto de Cantor, que queda de $[0,1]$ al quitar tercios centrales para siempre;
- el conjunto de los números de $[0,1]$ cuya expansión decimal no tiene ningún 7.

Ninguno contiene un intervalo, así que no podemos «sumar largos de pedazos». La idea de Lebesgue fue mirar desde afuera: **tapar** el conjunto con intervalos, sumar los largos de los intervalos que usamos y buscar la manera más barata de taparlo.

> **Imagínalo así.** Imagina una regla de un metro con algunas marcas de tinta. Tienes que tapar todas las marcas con pedazos de cinta adhesiva y te cobran por centímetro de cinta. Puedes usar tantos pedazos como quieras, incluso infinitos, siempre que se puedan numerar: primero, segundo, tercero… La «medida» de las marcas es la cuenta más barata posible. Si las marcas son un tramo continuo de 30 cm, no hay truco: pagas al menos 30 cm. Si son puntos sueltos, por muchos que sean, puedes pagar casi nada usando pedazos cada vez más cortos.

El truco está en los pedazos «cada vez más cortos». Los racionales de $[0,1]$ se pueden poner en una lista $q_1,q_2,q_3,\dots$ (ordenados por denominador: $0,1,\tfrac12,\tfrac13,\tfrac23,\tfrac14,\dots$). Tapa $q_1$ con un intervalo de largo $\varepsilon/2$, $q_2$ con uno de largo $\varepsilon/4$, $q_3$ con uno de largo $\varepsilon/8$… La cuenta total es

$$
\frac{\varepsilon}{2}+\frac{\varepsilon}{4}+\frac{\varepsilon}{8}+\cdots=\varepsilon ,
$$

y $\varepsilon$ puede ser tan chico como quieras. Los racionales de $[0,1]$, que están en todas partes, se tapan con tan poca cinta como queramos: van a medir cero.

> **Laboratorio interactivo: Tapar los racionales con casi nada de cinta**
>
> Elige el presupuesto $\varepsilon$ y cuántos racionales de la lista quieres tapar. Cada racional $q_n$ se tapa con un intervalo de largo $\varepsilon/2^n$. Arriba están todos encimados sobre la recta, en el medio los primeros uno por fila y abajo la barra del presupuesto: mira cómo la suma se acerca a $\varepsilon$ sin alcanzarlo nunca.
>
> Se usa en la página: https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#04-lab-1

Fíjate en una cosa del laboratorio: con $\varepsilon$ grande, los intervalos tapan buena parte de $[0,1]$, incluidos muchos irracionales. No importa. Lo que medimos es lo que **pagamos**, y lo pagado nunca pasa de $\varepsilon$.

**Observación 4.1**. **¿Por qué no basta con un número finito de intervalos?** Es lo que hacía el **contenido de Jordan** (*Jordan content*), la manera de medir que va con la integral de Riemann. Con finitos intervalos los racionales de $[0,1]$ son imposibles de tapar barato: una unión finita de intervalos cerrados que contiene a todos los racionales de $[0,1]$ contiene también a sus puntos límite, que son todo $[0,1]$, y entonces sus largos suman al menos $1$. Permitir una lista infinita de intervalos es el paso que separa a Lebesgue de Jordan.

## La medida exterior

Escribimos $\ell(I)=b-a$ para el **largo** (*length*) de un intervalo acotado $I$ de extremos $a\le b$, sea abierto, cerrado o semiabierto. Un intervalo con $a=b$ es un punto o el vacío, y mide $0$.

**Definición 4.2** (medida exterior de Lebesgue). Un **cubrimiento** (*cover*) de $A\subseteq\mathbb R$ es una sucesión de intervalos abiertos acotados $I_1,I_2,\dots$ con $A\subseteq\bigcup_{n\ge1}I_n$. La **medida exterior de Lebesgue** (*Lebesgue outer measure*) de $A$ es la cuenta más barata entre todos los cubrimientos:

$$
\lambda^*(A)=\inf\Big\{\sum_{n\ge1}\ell(I_n)\Big\},\tag{4.1}
$$

donde el ínfimo se toma sobre todos los cubrimientos $(I_n)$ de $A$.

Está definida para **todo** subconjunto de la recta y vale un número de $[0,\infty]$.

Tres comentarios para leer bien la definición:

- Siempre hay cubrimientos: los intervalos $(-n,n)$ tapan toda la recta. Algunas sumas pueden valer $\infty$, y entonces $\lambda^*(A)=\infty$ si todas las sumas son infinitas.
- El ínfimo no tiene por qué alcanzarse: hay conjuntos que se pueden tapar con cuentas tan cercanas a $\lambda^*(A)$ como queramos, pero con ninguna exactamente igual.
- Da lo mismo usar intervalos abiertos, cerrados o semiabiertos: un intervalo cualquiera $I_n$ se agranda a uno abierto que lo contiene y mide $\ell(I_n)+\varepsilon/2^n$, lo que encarece la cuenta en a lo sumo $\varepsilon$.

**Ejemplo 4.3**. **Un punto mide cero.** El intervalo $(x-\varepsilon/2,\ x+\varepsilon/2)$ tapa $\{x\}$ y mide $\varepsilon$, así que $\lambda^*(\{x\})\le\varepsilon$ para todo $\varepsilon>0$. Como la medida exterior no es negativa, $\lambda^*(\{x\})=0$.

**Ejemplo 4.4**. **Contraejemplo: el ínfimo no se alcanza.** El conjunto $\{0\}$ mide $0$, pero ningún cubrimiento por intervalos abiertos suma $0$: el intervalo que contiene al $0$ tiene largo positivo. La medida exterior es un ínfimo, no un mínimo. Por eso todas las demostraciones de este capítulo dicen «toma un cubrimiento que cueste a lo sumo $\lambda^*(A)+\varepsilon$».

### Propiedades de la medida exterior

**Proposición 4.5** (propiedades de la medida exterior). La medida exterior de Lebesgue cumple:

1. $\lambda^*(\varnothing)=0$.
2. **Monotonía:** si $A\subseteq B$, entonces $\lambda^*(A)\le\lambda^*(B)$.
3. **Subaditividad numerable** (*countable subadditivity*): para toda sucesión $A_1,A_2,\dots$ de subconjuntos de $\mathbb R$, $\lambda^*\big(\bigcup_{n\ge1}A_n\big)\le\sum_{n\ge1}\lambda^*(A_n)$.
4. **Invariancia por traslación** (*translation invariance*): para todo $t\in\mathbb R$, $\lambda^*(A+t)=\lambda^*(A)$, donde $A+t=\{a+t: a\in A\}$.

**Demostración · [Proposición 4.5](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-exterior).** **Idea:** cada propiedad se lee en los cubrimientos. Más conjunto exige más cinta; una unión se tapa juntando las cintas de cada pedazo; y una traslación mueve la cinta sin cambiar su largo.

**1.** $\varnothing$ está tapado por $(0,\varepsilon)$, que mide $\varepsilon$; como $\varepsilon$ es arbitrario, $\lambda^*(\varnothing)=0$.

**2.** Todo cubrimiento de $B$ es también un cubrimiento de $A$. El ínfimo de $A$ se toma sobre una familia de sumas más grande, así que es menor o igual.

**3.** Si algún $\lambda^*(A_n)=\infty$ no hay nada que probar. Si no, fija $\varepsilon>0$. Para cada $n$, como $\lambda^*(A_n)$ es un ínfimo, hay un cubrimiento $(I_{n,k})_{k\ge1}$ de $A_n$ con

$$
\sum_{k\ge1}\ell(I_{n,k})\le\lambda^*(A_n)+\frac{\varepsilon}{2^n}.
$$

Todos los intervalos $I_{n,k}$ juntos (con $n$ y $k$ recorriendo los naturales) forman una familia numerable que tapa $\bigcup_n A_n$; se pueden poner en una sola lista recorriendo las diagonales $n+k=2,3,4,\dots$ Como la suma de términos no negativos no depende del orden,

$$
\lambda^*\Big(\bigcup_nA_n\Big)\le\sum_{n\ge1}\sum_{k\ge1}\ell(I_{n,k})\le\sum_{n\ge1}\Big(\lambda^*(A_n)+\frac{\varepsilon}{2^n}\Big)=\sum_{n\ge1}\lambda^*(A_n)+\varepsilon .
$$

Como $\varepsilon$ es arbitrario, queda la desigualdad.

**4.** $(I_n)$ tapa $A$ si y solo si $(I_n+t)$ tapa $A+t$, y $\ell(I_n+t)=\ell(I_n)$. Los dos ínfimos se toman sobre las mismas sumas.

∎

**Observación 4.6**. La subaditividad numerable incluye la finita: con $A_3=A_4=\dots=\varnothing$ queda $\lambda^*(A_1\cup A_2)\le\lambda^*(A_1)+\lambda^*(A_2)$. Lo que **no** dice es que haya igualdad cuando los conjuntos son disjuntos. Veremos al final del capítulo que, para algunos conjuntos muy raros, la igualdad falla.

### La medida exterior de un intervalo es su largo

Este es el resultado que justifica todo: la medida exterior, que se definió con un ínfimo complicado, devuelve el largo de siempre en los intervalos. Una mitad es fácil (un intervalo se tapa a sí mismo). La otra mitad dice que **no hay manera de tapar $[a,b]$ con menos de $b-a$ de cinta**, y necesita una herramienta del análisis.

**Teorema 4.7** (la medida exterior de un intervalo). Si $I$ es un intervalo acotado de extremos $a\le b$, entonces $\lambda^*(I)=b-a$. Si $I$ no es acotado, $\lambda^*(I)=\infty$.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo).** **Idea:** primero para $[a,b]$. Gracias al teorema de Heine–Borel basta mirar cubrimientos finitos, y en un cubrimiento finito se puede elegir una cadena de intervalos que va de $a$ a $b$, cada uno encimado con el siguiente; los largos de la cadena ya suman más de $b-a$.

**El intervalo cerrado $[a,b]$, desigualdad $\le$.** Para cada $\varepsilon>0$, el solo intervalo $(a-\varepsilon,\,b+\varepsilon)$ tapa $[a,b]$ y mide $b-a+2\varepsilon$. Entonces $\lambda^*([a,b])\le b-a+2\varepsilon$ para todo $\varepsilon$, y $\lambda^*([a,b])\le b-a$.

**El intervalo cerrado $[a,b]$, desigualdad $\ge$.** Hay que probar que todo cubrimiento $(I_n)$ de $[a,b]$ cumple $\sum_n\ell(I_n)\ge b-a$.

1. *Basta un número finito.* El **teorema de Heine–Borel** (*Heine–Borel theorem*) dice que si un intervalo cerrado y acotado está tapado por una familia de intervalos abiertos, ya lo tapan finitos de ellos. Como la suma de todos los largos es mayor o igual que la suma de unos cuantos, basta probar que $\sum_{n\le N}\ell(I_n)>b-a$ para una familia finita $I_1,\dots,I_N$ que tapa $[a,b]$.
2. *La cadena.* Algún $I_n$ contiene al punto $a$: llámalo $J_1=(a_1,b_1)$, con $a_1<a<b_1$. Si $b_1>b$, ya terminamos. Si no, $b_1\in[a,b]$ está tapado por otro intervalo de la familia, $J_2=(a_2,b_2)$, con $a_2<b_1<b_2$. Seguimos así: mientras $b_k\le b$, tomamos un $J_{k+1}=(a_{k+1},b_{k+1})$ de la familia que contenga a $b_k$. Los extremos derechos crecen, $b_1<b_2<\cdots$, y el punto $b_k$ no está en ningún intervalo anterior de la cadena (todos terminan en $b_k$ o antes, y son abiertos); por eso cada $J_{k+1}$ es un intervalo nuevo de la familia. Como la familia es finita, en algún paso $m\le N$ se llega a $b_m>b$.
3. *La cuenta.* Cada intervalo de la cadena empieza antes de que termine el anterior: $a_{k+1}<b_k$. Entonces

$$
\sum_{k=1}^{m}(b_k-a_k)=(b_m-a_1)+\sum_{k=1}^{m-1}(b_k-a_{k+1})>b_m-a_1>b-a ,
$$

porque cada término de la última suma es positivo, $b_m>b$ y $a_1<a$. Los intervalos de la cadena son algunos de $I_1,\dots,I_N$, así que $\sum_{n\le N}\ell(I_n)>b-a$.

**Cualquier intervalo acotado.** Si $I$ tiene extremos $a<b$ y $0<\delta<(b-a)/2$, entonces $[a+\delta,\,b-\delta]\subseteq I\subseteq[a,b]$. Por la monotonía y lo anterior, $b-a-2\delta\le\lambda^*(I)\le b-a$, y como $\delta$ es arbitrario, $\lambda^*(I)=b-a$. Si $a=b$, $I$ es un punto o el vacío y mide $0$.

**Intervalos no acotados.** Un intervalo no acotado contiene intervalos $[c,c+n]$ para todo $n$ (o $[c-n,c]$), así que su medida exterior es mayor que cualquier $n$.

∎

El paso 1 es el corazón de la prueba y el lugar donde se usa que $[a,b]$ es cerrado y acotado. Sin Heine–Borel el argumento no arranca: no se puede «encadenar» una lista infinita de intervalos, porque podrían acumularse sin llegar nunca a $b$.

> **Laboratorio interactivo: Para tapar [0, 1] hace falta al menos 1 de cinta**
>
> Cada fila es un intervalo abierto de una cobertura de $[0,1]$ hecha al azar. Encoge los intervalos hasta que la suma de sus largos baje de 1 y mira la fila de abajo: siempre aparece un hueco. Con la cadena marcada ves los intervalos $J_1,J_2,\dots$ que elige la demostración del [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo).
>
> Se usa en la página: https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#04-lab-2

## Los conjuntos numerables miden cero

Un conjunto es **numerable** (*countable*) si es finito o si sus elementos se pueden poner en una lista $x_1,x_2,x_3,\dots$ Los naturales, los enteros y los racionales son numerables; en el capítulo 1 dejamos como pregunta por qué los racionales lo son.

**Proposición 4.8** (los numerables miden cero). Si $A\subseteq\mathbb R$ es numerable, entonces $\lambda^*(A)=0$. En particular, $\lambda^*(\mathbb Q)=0$.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-numerable).** **Idea:** es el truco del laboratorio: el punto $n$ de la lista se tapa con un intervalo de largo $\varepsilon/2^n$.

Sea $x_1,x_2,\dots$ una lista de los elementos de $A$ (si $A$ es finito, la lista se completa repitiendo un elemento). Dado $\varepsilon>0$, el intervalo $I_n=\big(x_n-\varepsilon/2^{n+1},\ x_n+\varepsilon/2^{n+1}\big)$ contiene a $x_n$ y mide $\varepsilon/2^n$. Los $I_n$ tapan $A$, así que

$$
\lambda^*(A)\le\sum_{n=1}^{\infty}\frac{\varepsilon}{2^n}=\varepsilon .
$$

Como $\varepsilon>0$ es arbitrario, $\lambda^*(A)=0$. También sale de la subaditividad: $\lambda^*(A)\le\sum_n\lambda^*(\{x_n\})=0$ por el [Ejemplo 4.3](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#ej-punto).

∎

Un conjunto con medida exterior cero se llama **conjunto nulo** o **de medida cero** (*null set*). La proposición tiene dos consecuencias que sorprenden la primera vez.

**Corolario 4.9** (los irracionales llenan [0,1]). Los irracionales de $[0,1]$ tienen medida exterior $1$, y el intervalo $[0,1]$ no es numerable.

**Demostración · [Corolario 4.9](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#cor-irracionales).** **Idea:** quitar los racionales es quitar «nada» de medida.

Llama $Q=\mathbb Q\cap[0,1]$ e $I=[0,1]\setminus\mathbb Q$. Por la subaditividad y la monotonía, $1=\lambda^*([0,1])\le\lambda^*(Q)+\lambda^*(I)=\lambda^*(I)\le\lambda^*([0,1])=1$. Si $[0,1]$ fuera numerable, la [Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-numerable) diría que mide $0$, y mide $1$ por el [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo).

∎

Es una demostración de que los reales no son numerables que no usa el argumento de la diagonal de Cantor: usa la medida.

**Ejemplo 4.10**. **Un abierto que está en todas partes y casi no mide nada.** Sea $q_1,q_2,\dots$ una lista de todos los racionales y $\varepsilon=0{,}01$. El conjunto

$$
U=\bigcup_{n\ge1}\Big(q_n-\frac{\varepsilon}{2^{n+1}},\ q_n+\frac{\varepsilon}{2^{n+1}}\Big)
$$

es abierto (unión de abiertos) y **denso** (*dense*): todo intervalo, por chico que sea, contiene un racional y por lo tanto un pedazo de $U$. Aun así $\lambda^*(U)\le 0{,}01$. Su complemento $[0,1]\setminus U$ mide al menos $0{,}99$ y no contiene ningún intervalo. La intuición «denso es grande» no sirve para medir.

## Los conjuntos medibles: el criterio de Carathéodory

La medida exterior se puede calcular para cualquier conjunto, pero tiene un defecto: no siempre es aditiva. Puede haber conjuntos disjuntos $A$ y $B$ con $\lambda^*(A\cup B)<\lambda^*(A)+\lambda^*(B)$ (al final del capítulo construimos uno). Una medida, como vimos en el capítulo 3, tiene que ser aditiva. La salida es quedarse solo con los conjuntos que se portan bien.

¿Qué significa «portarse bien»? Carathéodory propuso esta prueba: un conjunto $E$ es bueno si **corta limpio** a cualquier otro conjunto.

> **Imagínalo así.** Piensa en $E$ como un cuchillo. Tomas cualquier pedazo de masa $A$, lo cortas con el cuchillo en la parte que cae dentro de $E$ y la que cae fuera, y pesas las dos partes. Un buen cuchillo no desperdicia nada: las dos partes pesan exactamente lo que pesaba el pedazo entero, sea cual sea el pedazo. Un cuchillo malo hace trampa: en algunos cortes, las dos partes juntas pesan más que el pedazo entero.

**Definición 4.11** (conjunto medible según Carathéodory). Un conjunto $E\subseteq\mathbb R$ es **medible Lebesgue** (*Lebesgue measurable*) o **medible según Carathéodory** (*Carathéodory measurable*) si para **todo** conjunto $A\subseteq\mathbb R$

$$
\lambda^*(A)=\lambda^*(A\cap E)+\lambda^*(A\cap E^c).\tag{4.2}
$$

El conjunto $A$ se llama **conjunto de prueba** (*test set*). La familia de los conjuntos medibles Lebesgue se escribe $\mathcal L$.

Tres observaciones ahorran trabajo cada vez que se usa la definición:

- **Solo hay que probar una desigualdad.** Como $A=(A\cap E)\cup(A\cap E^c)$, la subaditividad da siempre $\lambda^*(A)\le\lambda^*(A\cap E)+\lambda^*(A\cap E^c)$. Para ver que $E$ es medible basta probar $\ge$, y solo para los $A$ con $\lambda^*(A)<\infty$ (si $\lambda^*(A)=\infty$, la desigualdad $\ge$ es obvia).
- **Es simétrica:** $E$ es medible si y solo si $E^c$ lo es, porque la condición no cambia al intercambiar $E$ y $E^c$.
- **No pide que $A$ sea medible:** el conjunto de prueba es cualquiera. Esa exigencia tan fuerte es la que después da la aditividad numerable.

**Proposición 4.12** (los nulos son medibles). Si $\lambda^*(N)=0$, entonces $N$ es medible Lebesgue. En particular, todo conjunto numerable es medible.

**Demostración · [Proposición 4.12](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-nulos-medibles).** **Idea:** al cortar con $N$, la parte de adentro no pesa nada.

Sea $A$ cualquiera. Por la monotonía, $\lambda^*(A\cap N)\le\lambda^*(N)=0$ y $\lambda^*(A\cap N^c)\le\lambda^*(A)$. Sumando, $\lambda^*(A\cap N)+\lambda^*(A\cap N^c)\le\lambda^*(A)$, que es la desigualdad que faltaba.

∎

**Ejemplo 4.13**. **Un intervalo corta limpio a otro.** Con $E=(0,\infty)$ y $A=[-2,3]$: $A\cap E=(0,3]$ mide $3$, $A\cap E^c=[-2,0]$ mide $2$ y $A$ mide $5$. La igualdad [(4.2)](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#eq:caratheodory) se cumple para este $A$. Para que $E$ sea medible hay que comprobarla para **todos** los $A$, incluidos los más raros; lo hacemos en el [Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-borel).

### El teorema de Carathéodory

**Teorema 4.14** (Carathéodory). La familia $\mathcal L$ de los conjuntos medibles Lebesgue es una σ-álgebra, y la medida exterior restringida a ella es una medida: si $E_1,E_2,\dots\in\mathcal L$ son disjuntos dos a dos,

$$
\lambda^*\Big(\bigcup_{n\ge1}E_n\Big)=\sum_{n=1}^{\infty}\lambda^*(E_n).
$$

Además, esta medida es **completa** (*complete*): todo subconjunto de un conjunto medible de medida cero es medible.

La demostración es un ejercicio de paciencia con la condición [(4.2)](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#eq:caratheodory). Conviene leer primero la idea y dejar los pasos para una segunda lectura.

**Demostración · [Teorema 4.14](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-caratheodory).** **Idea:** la condición de Carathéodory se puede aplicar varias veces seguidas, cortando el conjunto de prueba primero con $E_1$, después con $E_2$, y así. Eso da la aditividad finita «dentro de cualquier $A$». Pasando al límite, la desigualdad sobrevive porque solo hace falta probar $\ge$.

**Paso 1: vacío y complementos.** $\varnothing$ es medible (es nulo) y la definición es simétrica en $E$ y $E^c$.

**Paso 2: uniones de dos.** Sean $E_1,E_2\in\mathcal L$ y $A$ cualquiera. Cortamos $A$ con $E_1$ y después la parte $A\cap E_1^c$ con $E_2$:

$$
\lambda^*(A)=\lambda^*(A\cap E_1)+\lambda^*(A\cap E_1^c\cap E_2)+\lambda^*(A\cap E_1^c\cap E_2^c).
$$

Los dos primeros conjuntos se unen en $A\cap(E_1\cup E_2)$ y el tercero es $A\cap(E_1\cup E_2)^c$. Por la subaditividad, $\lambda^*(A)\ge\lambda^*(A\cap(E_1\cup E_2))+\lambda^*(A\cap(E_1\cup E_2)^c)$, así que $E_1\cup E_2\in\mathcal L$. Por inducción, $\mathcal L$ es cerrada bajo uniones finitas, y con el paso 1 también bajo intersecciones y diferencias finitas: es un álgebra.

**Paso 3: aditividad dentro de cualquier $A$.** Si $E_1,\dots,E_n\in\mathcal L$ son disjuntos y $F_n=E_1\cup\dots\cup E_n$, entonces para todo $A$

$$
\lambda^*(A\cap F_n)=\sum_{i=1}^{n}\lambda^*(A\cap E_i).
$$

Para $n=1$ es obvio. Si vale para $n-1$, usamos la condición de $E_n$ con el conjunto de prueba $A\cap F_n$: como los $E_i$ son disjuntos, $A\cap F_n\cap E_n=A\cap E_n$ y $A\cap F_n\cap E_n^c=A\cap F_{n-1}$. Queda $\lambda^*(A\cap F_n)=\lambda^*(A\cap E_n)+\lambda^*(A\cap F_{n-1})$, y se aplica la hipótesis de inducción.

**Paso 4: uniones numerables disjuntas.** Sean $E_1,E_2,\dots\in\mathcal L$ disjuntos, $E=\bigcup_iE_i$ y $F_n$ como antes. Como $F_n\in\mathcal L$ y $E^c\subseteq F_n^c$, para todo $A$

$$
\lambda^*(A)=\lambda^*(A\cap F_n)+\lambda^*(A\cap F_n^c)\ge\sum_{i=1}^{n}\lambda^*(A\cap E_i)+\lambda^*(A\cap E^c).
$$

Esto vale para todo $n$; haciendo $n\to\infty$ y usando la subaditividad en el último paso,

$$
\lambda^*(A)\ge\sum_{i=1}^{\infty}\lambda^*(A\cap E_i)+\lambda^*(A\cap E^c)\ge\lambda^*(A\cap E)+\lambda^*(A\cap E^c).
$$

Entonces $E\in\mathcal L$. Si además tomamos $A=E$, la primera desigualdad da $\lambda^*(E)\ge\sum_i\lambda^*(E_i)$, y la subaditividad da la contraria: es la aditividad numerable.

**Paso 5: uniones numerables cualesquiera.** Si $E_1,E_2,\dots\in\mathcal L$ no son disjuntos, los conjuntos $G_1=E_1$ y $G_n=E_n\setminus(E_1\cup\dots\cup E_{n-1})$ están en $\mathcal L$ por el paso 2, son disjuntos y tienen la misma unión. Por el paso 4, $\bigcup_nE_n\in\mathcal L$. Así $\mathcal L$ es una σ-álgebra.

**Paso 6: completitud.** Si $N\subseteq M$ y $\lambda^*(M)=0$, entonces $\lambda^*(N)=0$ y $N\in\mathcal L$ por la [Proposición 4.12](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-nulos-medibles).

∎

**Observación 4.15**. La demostración solo usó tres propiedades de $\lambda^*$: vale $0$ en el vacío, es monótona y es numerablemente subaditiva. Una función de $\mathcal P(X)$ en $[0,\infty]$ con esas tres propiedades se llama **medida exterior** (*outer measure*) en cualquier conjunto $X$, y el teorema de Carathéodory vale igual para todas: los conjuntos que cortan limpio forman una σ-álgebra y en ella la medida exterior es una medida. Lo usaremos otra vez al final del capítulo, para construir las medidas de Lebesgue–Stieltjes.

**Definición 4.16** (medida de Lebesgue). La **σ-álgebra de Lebesgue** (*Lebesgue σ-algebra*) es la familia $\mathcal L$ de los conjuntos medibles Lebesgue. La **medida de Lebesgue** (*Lebesgue measure*) es la restricción de la medida exterior a ella:

$$
\lambda(E)=\lambda^*(E)\qquad\text{para } E\in\mathcal L .
$$

**Corolario 4.17** (la medida de Lebesgue no cambia al trasladar). Si $E\in\mathcal L$ y $t\in\mathbb R$, entonces $E+t\in\mathcal L$ y $\lambda(E+t)=\lambda(E)$.

**Demostración · [Corolario 4.17](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#cor-traslacion).** **Idea:** trasladar el cuchillo y la masa juntos no cambia ningún peso.

Sea $A$ cualquiera. Como $A\cap(E+t)=\big((A-t)\cap E\big)+t$ y $A\cap(E+t)^c=\big((A-t)\cap E^c\big)+t$, la invariancia de $\lambda^*$ ([Proposición 4.5](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-exterior)) y la condición de $E$ con el conjunto de prueba $A-t$ dan

$$
\begin{aligned}
\lambda^*(A\cap(E+t))+\lambda^*(A\cap(E+t)^c)&=\lambda^*((A-t)\cap E)+\lambda^*((A-t)\cap E^c)\\
&=\lambda^*(A-t)=\lambda^*(A).
\end{aligned}
$$

La igualdad de las medidas es la invariancia de $\lambda^*$.

∎

### Los borelianos son medibles

En el capítulo 2 vimos que la σ-álgebra de Borel $\mathcal B(\mathbb R)$ es la más chica que contiene a los intervalos, y que también la generan las semirrectas $(a,\infty)$. Para ver que todo boreliano es medible basta, entonces, ver que las semirrectas lo son: $\mathcal L$ es una σ-álgebra que las contiene, así que contiene a la σ-álgebra que generan.

**Teorema 4.18** (los borelianos son medibles). Toda semirrecta $(a,\infty)$ es medible Lebesgue. En consecuencia $\mathcal B(\mathbb R)\subseteq\mathcal L$: los intervalos, los abiertos, los cerrados, los compactos y todos los borelianos son medibles, y $\lambda(I)=\ell(I)$ para todo intervalo acotado $I$.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-borel).** **Idea:** un cubrimiento barato de $A$ se parte en dos al cortar cada intervalo en el punto $a$; los dos pedazos tapan $A\cap E$ y $A\cap E^c$, y sus largos suman exactamente lo mismo que antes.

Sea $E=(a,\infty)$ y $A$ con $\lambda^*(A)<\infty$. Dado $\varepsilon>0$, toma un cubrimiento $(I_n)$ de $A$ con $\sum_n\ell(I_n)\le\lambda^*(A)+\varepsilon$. Corta cada intervalo en $a$:

$$
I_n'=I_n\cap(a,\infty),\qquad I_n''=I_n\cap(-\infty,a].
$$

Son intervalos (quizás vacíos) y $\ell(I_n)=\ell(I_n')+\ell(I_n'')$. Los $I_n'$ tapan $A\cap E$ y los $I_n''$ tapan $A\cap E^c$. No son todos abiertos, pero por el [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo) $\lambda^*(I_n')=\ell(I_n')$, y la subaditividad da

$$
\lambda^*(A\cap E)+\lambda^*(A\cap E^c)\le\sum_n\ell(I_n')+\sum_n\ell(I_n'')=\sum_n\ell(I_n)\le\lambda^*(A)+\varepsilon .
$$

Como $\varepsilon$ es arbitrario, $E$ cumple la condición de Carathéodory. El resto sale del argumento de la σ-álgebra generada que vimos arriba, y $\lambda(I)=\lambda^*(I)=\ell(I)$ por el [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo).

∎

**Observación 4.19**. Hay conjuntos medibles Lebesgue que no son borelianos. Un argumento de tamaño lo muestra: el conjunto de Cantor de la sección siguiente mide cero y tiene tantos puntos como la recta, así que **todos** sus subconjuntos son medibles (por la completitud) y hay $2^{\mathfrak c}$ de ellos; en cambio hay solo $\mathfrak c$ borelianos, donde $\mathfrak c$ es el cardinal de $\mathbb R$. Pero la diferencia es pequeña en un sentido preciso: el [Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-regularidad) muestra que todo medible Lebesgue es un boreliano al que se le quita un conjunto de medida cero.

## Regularidad: aproximar por abiertos y por compactos

Los conjuntos medibles pueden ser muy raros, pero se dejan **encerrar** entre conjuntos sencillos: por fuera, un abierto apenas más grande; por dentro, un compacto apenas más chico. A esto se le llama **regularidad** (*regularity*). Es lo que permite, en la práctica, cambiar un conjunto medible cualquiera por una unión de intervalos con un error tan chico como se quiera.

**Proposición 4.20** (medida exterior por abiertos). Para todo $A\subseteq\mathbb R$,

$$
\lambda^*(A)=\inf_{O\supseteq A,\ O\text{ abierto}}\lambda(O).
$$

**Demostración · [Proposición 4.20](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-reg-exterior).** **Idea:** la cinta de un cubrimiento ya es un abierto.

Si $A\subseteq O$, la monotonía da $\lambda^*(A)\le\lambda(O)$. Para la otra desigualdad podemos suponer $\lambda^*(A)<\infty$. Dado $\varepsilon>0$, toma un cubrimiento $(I_n)$ de $A$ por intervalos abiertos con $\sum_n\ell(I_n)\le\lambda^*(A)+\varepsilon$. Entonces $O=\bigcup_nI_n$ es abierto, contiene a $A$ y $\lambda(O)\le\sum_n\lambda(I_n)=\sum_n\ell(I_n)\le\lambda^*(A)+\varepsilon$.

∎

**Teorema 4.21** (regularidad de la medida de Lebesgue). Sea $E\in\mathcal L$ y $\varepsilon>0$.

1. Existe un abierto $O\supseteq E$ con $\lambda(O\setminus E)<\varepsilon$.
2. Existe un cerrado $F\subseteq E$ con $\lambda(E\setminus F)<\varepsilon$.
3. $\lambda(E)=\inf\{\lambda(O): O\supseteq E \text{ abierto}\}=\sup\{\lambda(K): K\subseteq E\text{ compacto}\}$.
4. Existen un conjunto $G$, intersección numerable de abiertos, y un conjunto $H$, unión numerable de cerrados, con $H\subseteq E\subseteq G$ y $\lambda(G\setminus H)=0$.

Una intersección numerable de abiertos se llama **conjunto $G_\delta$** y una unión numerable de cerrados, **conjunto $F_\sigma$**; los dos son borelianos.

**Demostración · [Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-regularidad).** **Idea:** si $E$ tiene medida finita, el abierto de la [Proposición 4.20](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-reg-exterior) ya sirve, porque la medida de $O\setminus E$ es la resta de las medidas. Si no, se parte la recta en pedazos de largo $1$ y se reparte el error $\varepsilon$. Lo de adentro sale de aplicar lo de afuera al complemento.

**1.** Si $\lambda(E)<\infty$, la [Proposición 4.20](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-reg-exterior) da un abierto $O\supseteq E$ con $\lambda(O)<\lambda(E)+\varepsilon$. Como $E$ es medible y de medida finita, $\lambda(O\setminus E)=\lambda(O)-\lambda(E)<\varepsilon$. En general, los conjuntos $E_k=E\cap[k,k+1)$, con $k\in\mathbb Z$, tienen medida finita: hay abiertos $O_k\supseteq E_k$ con $\lambda(O_k\setminus E_k)<\varepsilon/2^{|k|+2}$. Su unión $O$ es abierta, contiene a $E$, y $O\setminus E\subseteq\bigcup_k(O_k\setminus E_k)$, así que

$$
\lambda(O\setminus E)\le\sum_{k\in\mathbb Z}\frac{\varepsilon}{2^{|k|+2}}=\frac{3\varepsilon}{4}<\varepsilon .
$$

**2.** Aplica el punto 1 a $E^c$, que también es medible: hay un abierto $O\supseteq E^c$ con $\lambda(O\setminus E^c)<\varepsilon$. El conjunto $F=O^c$ es cerrado, está dentro de $E$, y $E\setminus F=E\cap O=O\setminus E^c$.

**3.** La igualdad con los abiertos es la [Proposición 4.20](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-reg-exterior). Para los compactos, toma $F$ como en el punto 2 y $K_n=F\cap[-n,n]$, que son compactos y crecen hacia $F$. Por la continuidad de las medidas en sucesiones crecientes (capítulo 3), $\lambda(K_n)\to\lambda(F)$, y $\lambda(F)\ge\lambda(E)-\varepsilon$ (si $\lambda(E)=\infty$, también $\lambda(F)=\infty$).

**4.** Con $\varepsilon=1/n$, el punto 1 da abiertos $O_n$ y el punto 2 cerrados $F_n$. Sean $G=\bigcap_nO_n$ y $H=\bigcup_nF_n$. Para todo $n$, $\lambda(G\setminus E)\le\lambda(O_n\setminus E)<1/n$ y $\lambda(E\setminus H)\le\lambda(E\setminus F_n)<1/n$. Las dos diferencias miden $0$, y $G\setminus H=(G\setminus E)\cup(E\setminus H)$.

∎

El punto 4 dice que un medible Lebesgue es un boreliano, $H$, más un conjunto de medida cero, $E\setminus H$. La recíproca está en los ejercicios: un conjunto que se deja encerrar en abiertos con error tan chico como se quiera es medible.

## El conjunto de Cantor: no numerable y de medida cero

Ya sabemos que los conjuntos numerables miden cero. ¿Al revés también? ¿Todo conjunto de medida cero es numerable? No, y el contraejemplo más famoso de la matemática es este.

**Definición 4.22** (conjunto de Cantor). Sea $C_0=[0,1]$. Para obtener $C_1$ quita el tercio central abierto $\big(\tfrac13,\tfrac23\big)$:

$$
C_1=\Big[0,\tfrac13\Big]\cup\Big[\tfrac23,1\Big].
$$

En general, $C_n$ es una unión de $2^n$ intervalos cerrados de largo $3^{-n}$, y $C_{n+1}$ se obtiene quitando el tercio central abierto de cada uno de ellos. El **conjunto de Cantor** (*Cantor set*) es lo que queda al final:

$$
C=\bigcap_{n\ge0}C_n .
$$

Es la intersección de una sucesión decreciente, el límite $C_n\downarrow C$ de la [Definición 1.5](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-monotona). ¿Queda algo? Sí: los extremos de los intervalos ($0$, $1$, $\tfrac13$, $\tfrac23$, $\tfrac19$, …) nunca se quitan. Pero quedan muchos más puntos que esos.

> **Laboratorio interactivo: Construye el conjunto de Cantor (y uno gordo)**
>
> Mueve los pasos $n$: cada fila es un $C_k$ y en rojo está lo que se quita en el último paso. La gráfica de abajo muestra el largo que queda en cada paso. Cambia después a «fracción fija» o a «Cantor gordo» y busca cuándo el límite tiene medida positiva.
>
> Se usa en la página: https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#04-lab-3

Para describir los puntos de $C$ sirve la **expansión ternaria** (*ternary expansion*), la escritura en base 3: $x=0.d_1d_2d_3\ldots_{(3)}$ significa $x=\sum_n d_n3^{-n}$ con dígitos $d_n\in\{0,1,2\}$. El primer dígito dice en qué tercio de $[0,1]$ cae $x$: $d_1=0$ en el izquierdo, $d_1=1$ en el central, $d_1=2$ en el derecho. El segundo dígito dice en qué tercio del tercio, y así. Quitar los tercios centrales es quitar los números cuyo dígito tiene que ser $1$. Algunos números tienen dos expansiones, como $\tfrac13=0.1000\ldots_{(3)}=0.0222\ldots_{(3)}$; basta con que **alguna** evite el $1$. El resultado: **$x$ está en $C$ si y solo si $x$ tiene una expansión ternaria con todos sus dígitos en $\{0,2\}$.**

**Ejemplo 4.23**. **$\tfrac14$ está en el conjunto de Cantor, aunque no es un extremo.** Multiplica por 3 y quédate con la parte entera, una y otra vez: $\tfrac14\cdot3=0{,}75$ (dígito $0$), $0{,}75\cdot3=2{,}25$ (dígito $2$), $0{,}25\cdot3=0{,}75$ (dígito $0$)… Así $\tfrac14=0.020202\ldots_{(3)}$, sin ningún $1$: está en $C$. Pero no es extremo de ningún intervalo de ningún $C_n$, porque los extremos tienen expansiones que terminan en ceros o en doses. En cambio $\tfrac12=0.1111\ldots_{(3)}$ cae en el primer tercio que se quita.

**Teorema 4.24** (el conjunto de Cantor). El conjunto de Cantor $C$ es compacto, no contiene ningún intervalo, tiene medida cero y no es numerable.

**Demostración · [Teorema 4.24](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-cantor).** **Idea:** en el paso $n$ queda una cinta de largo $(2/3)^n$, que se va a cero. Pero los puntos que quedan son tantos como las sucesiones de ceros y doses, y esas sucesiones se pueden traducir a todos los números de $[0,1]$ escritos en binario.

*Compacto.* Cada $C_n$ es cerrado (unión finita de cerrados) y $C$ es una intersección de cerrados, así que es cerrado; además está dentro de $[0,1]$.

*Medida cero.* $C\subseteq C_n$ y $C_n$ es unión disjunta de $2^n$ intervalos de largo $3^{-n}$, así que $\lambda(C)\le\lambda(C_n)=2^n\cdot3^{-n}=(2/3)^n$ para todo $n$. Como $(2/3)^n\to0$, $\lambda(C)=0$. Otra forma de verlo: lo que se quita suma

$$
\frac13+2\cdot\frac19+4\cdot\frac1{27}+\cdots=\sum_{n\ge1}\frac{2^{n-1}}{3^n}=\frac13\cdot\frac{1}{1-2/3}=1 .
$$

*Sin intervalos.* Un intervalo dentro de $C$ estaría dentro de un solo pedazo de cada $C_n$ (los pedazos están separados), así que su largo sería a lo sumo $3^{-n}$ para todo $n$: es un punto.

*No numerable.* A cada $x=0.d_1d_2\ldots_{(3)}\in C$ con dígitos en $\{0,2\}$ le asociamos el número

$$
\varphi(x)=0.\tfrac{d_1}{2}\tfrac{d_2}{2}\tfrac{d_3}{2}\ldots_{(2)}=\sum_{n\ge1}\frac{d_n/2}{2^n},
$$

que se escribe en binario cambiando cada $2$ por un $1$. Todo $y\in[0,1]$ tiene una expansión binaria $0.b_1b_2\ldots_{(2)}$, y el punto $x=\sum_n 2b_n3^{-n}$ está en $C$ y cumple $\varphi(x)=y$. Así, $\varphi$ lleva $C$ **sobre** todo $[0,1]$. Si $C$ fuera numerable, su imagen $[0,1]$ también lo sería, y el [Corolario 4.9](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#cor-irracionales) dice que no lo es.

∎

**Observación 4.25**. La función $\varphi$ se extiende a todo $[0,1]$ haciéndola constante en cada tercio quitado. Esa extensión, la **función de Cantor** (*Cantor function*) o «escalera del diablo» (*devil's staircase*), es continua, creciente, va de $0$ a $1$ y tiene derivada $0$ fuera de un conjunto de medida cero. La estudiaremos en el capítulo 9: es el ejemplo que muestra que una función puede crecer sin que su derivada «se entere».

### Cantor gordos: sin intervalos, pero con medida positiva

El conjunto de Cantor mide cero porque se quita mucho: en cada paso, un tercio de lo que queda. ¿Y si se quita cada vez menos?

**Ejemplo 4.26** (Cantor gordo). Fija $\alpha\in(0,1]$. En el paso $n$, quita de cada uno de los $2^{n-1}$ pedazos un intervalo abierto central de largo $\alpha/4^n$. Lo quitado suma

$$
\sum_{n\ge1}2^{n-1}\cdot\frac{\alpha}{4^n}=\frac{\alpha}{2}\sum_{n\ge1}\frac1{2^n}=\frac{\alpha}{2},
$$

así que lo que queda, un **Cantor gordo** (*fat Cantor set*, o conjunto de Smith–Volterra–Cantor), mide $1-\alpha/2\ge\tfrac12$. Igual que el de Cantor, es compacto y no contiene ningún intervalo, porque después de $n$ pasos cada pedazo mide menos de $2^{-n}$. Con $\alpha=1$ queda un conjunto de medida $\tfrac12$ sin un solo intervalo adentro.

El Cantor gordo es el contraejemplo a otra intuición: «si un conjunto tiene medida positiva, contiene algún intervalo». Falso. Lo que sí es cierto, por la regularidad, es que contiene un compacto de medida positiva. En el laboratorio de Cantor, el modo «fracción fija» quita una proporción $r$ constante de cada pedazo y siempre termina en medida cero, porque $(1-r)^n\to0$; el modo «Cantor gordo» quita tramos que se achican más rápido que los pedazos, y la medida se estaciona en $1-\alpha/2$.

### Práctica (en el navegador): Cuánto queda de cada Cantor, en Desmos

Abre la calculadora gráfica de Desmos (https://www.desmos.com/calculator), que es gratuita y no pide registro, y escribe estas líneas, una por renglón. La primera crea la lista de pasos y las otras dibujan el largo que queda en el Cantor clásico, en el de fracción fija $r$ y en el gordo de parámetro $a$ (Desmos crea un deslizador para $r$ y para $a$):

```
n=[0...300]
(n,(2/3)^n)
r=0.1
(n,(1-r)^n)
a=1
(n,1-a/2*(1-2^(-n)))
```

Mueve $r$ hasta $0{,}01$ y $a$ entre $0$ y $1$. Aleja la vista (con la rueda del ratón o con el botón «−») hasta ver los pasos de $0$ a $300$.

**Qué observar:** con fracción fija, por chica que sea $r$, los puntos terminan en el $0$: solo tardan más. Con el Cantor gordo los puntos se estacionan a la altura $1-a/2$ y nunca bajan de $\tfrac12$. La diferencia es cuánto se quita en total: una serie que diverge en el primer caso y una que converge en el segundo.

## Un conjunto que no se puede medir

¿Hacía falta todo el aparato de Carathéodory? ¿No serán medibles todos los conjuntos? La respuesta es no, y la dio Giuseppe Vitali en 1905. Su construcción usa el **axioma de elección** (*axiom of choice*): si tienes una familia de conjuntos no vacíos, puedes formar un conjunto que tenga exactamente un elemento de cada uno, aunque no haya una regla para elegirlos.

La idea es partir la recta en «familias» de puntos que se diferencian en un racional, elegir un representante de cada familia y mostrar que el conjunto de representantes no puede tener ninguna medida: ni cero, ni positiva.

**Teorema 4.27** (Vitali). Con el axioma de elección, existe un conjunto $V\subseteq[0,1]$ que no es medible Lebesgue. Más aún, no existe ninguna medida $\mu$ definida en **todos** los subconjuntos de $\mathbb R$ que sea invariante por traslación y tenga $\mu([0,1])=1$.

**Demostración · [Teorema 4.27](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-vitali).** **Idea:** con representantes de las clases «$x-y$ es racional», sus trasladados por los racionales de $[-1,1]$ son infinitos conjuntos disjuntos, todos de la misma medida, que juntos contienen a $[0,1]$ y caben en $[-1,2]$. Si cada uno midiera $0$, la suma sería $0<1$; si midiera algo positivo, sería $\infty>3$.

*Las clases.* Decimos que $x\sim y$ si $x-y\in\mathbb Q$. Es una relación de equivalencia, y cada clase $x+\mathbb Q$ corta a $[0,1]$ (hay racionales $q$ con $x+q\in[0,1]$). Por el axioma de elección hay un conjunto $V\subseteq[0,1]$ con **exactamente un** punto de cada clase. Es el **conjunto de Vitali** (*Vitali set*).

*Los trasladados.* Sea $r_1,r_2,\dots$ una lista de los racionales de $[-1,1]$ y $V_n=V+r_n$.

- *Son disjuntos.* Si $x\in V_n\cap V_m$, entonces $x=v+r_n=v'+r_m$ con $v,v'\in V$, y $v-v'=r_m-r_n\in\mathbb Q$. Así $v\sim v'$; como $V$ tiene un solo punto de cada clase, $v=v'$, y entonces $r_n=r_m$, es decir, $n=m$.
- *Contienen a $[0,1]$.* Si $x\in[0,1]$, su clase tiene un representante $v\in V\subseteq[0,1]$, y $x-v$ es un racional de $[-1,1]$, digamos $r_n$. Entonces $x=v+r_n\in V_n$.
- *Caben en $[-1,2]$*, porque $V\subseteq[0,1]$ y $r_n\in[-1,1]$.

*La contradicción.* Supón que $V$ es medible. Por el [Corolario 4.17](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#cor-traslacion), cada $V_n$ es medible y $\lambda(V_n)=\lambda(V)$. Por la aditividad numerable y la monotonía,

$$
1=\lambda([0,1])\le\lambda\Big(\bigcup_nV_n\Big)=\sum_{n=1}^{\infty}\lambda(V)\le\lambda([-1,2])=3 .
$$

Si $\lambda(V)=0$, la suma vale $0<1$; si $\lambda(V)>0$, vale $\infty>3$. Las dos son imposibles, así que $V$ no es medible. El mismo argumento, con $\mu$ en lugar de $\lambda$, prueba la segunda afirmación: solo usa la aditividad numerable, la invariancia por traslación y que $[0,1]$ mide $1$.

∎

**Observación 4.28**. Como $V$ no es medible, hay un conjunto de prueba $A$ con $\lambda^*(A)<\lambda^*(A\cap V)+\lambda^*(A\cap V^c)$: el cuchillo $V$ «crea» masa al cortar. Ahí falla la aditividad de la medida exterior que anunciamos al principio. La moraleja del teorema es que no se pueden tener a la vez las cuatro cosas: medir **todos** los conjuntos, aditividad numerable, invariancia por traslación y $[0,1]$ con medida $1$. Lebesgue renuncia a la primera, y se queda con la σ-álgebra $\mathcal L$, que contiene todo lo que aparece en la práctica.

## La medida de Lebesgue es la única

Hay muchas medidas en la recta, pero solo una que mide los intervalos por su largo. Para probarlo usamos el principio de unicidad del capítulo 2, el que sale del teorema π-λ de Dynkin, en una versión para medidas que son finitas en cada intervalo. Lo enunciamos sin demostración: se reduce al caso de las probabilidades mirando cada intervalo $(-n,n]$ por separado.

**Lema 4.29** (unicidad de medidas). Sean $\mu$ y $\nu$ dos medidas en $\mathcal B(\mathbb R)$ que coinciden en todos los intervalos $(a,b]$ y que son finitas en ellos. Entonces $\mu(B)=\nu(B)$ para todo boreliano $B$.

Lo esencial del lema es que los intervalos $(a,b]$ forman una familia cerrada bajo intersecciones (la intersección de dos de ellos es otro, o el vacío) que genera $\mathcal B(\mathbb R)$, y que la recta es una unión creciente de intervalos $(-n,n]$ de medida finita.

**Teorema 4.30** (unicidad de la medida de Lebesgue). La medida de Lebesgue es la única medida $\mu$ en $\mathcal B(\mathbb R)$ con $\mu((a,b])=b-a$ para todos $a<b$.

**Demostración · [Teorema 4.30](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-unicidad).** **Idea:** dos medidas que coinciden en los intervalos coinciden en todo lo que se construye con ellos.

Por el [Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-borel), $\lambda((a,b])=b-a$. Si $\mu$ es otra medida con la misma propiedad, coincide con $\lambda$ en los intervalos $(a,b]$, que tienen medida finita, y el [Lema 4.29](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#lema-unicidad) da $\mu=\lambda$ en $\mathcal B(\mathbb R)$.

∎

**Corolario 4.31** (las medidas invariantes son múltiplos de λ). Si $\mu$ es una medida en $\mathcal B(\mathbb R)$ invariante por traslación y $c=\mu((0,1])<\infty$, entonces $\mu=c\,\lambda$.

**Demostración · [Corolario 4.31](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#cor-invariante).** **Idea:** la invariancia obliga a que intervalos del mismo largo pesen lo mismo; con eso se calcula el peso de los intervalos de extremos racionales, y los demás salen por límites.

El intervalo $(0,1]$ es la unión disjunta de los $n$ trasladados $\big(\tfrac kn,\tfrac{k+1}n\big]$, $k=0,\dots,n-1$, de $\big(0,\tfrac1n\big]$. Por la invariancia todos miden lo mismo, así que $\mu\big((0,\tfrac1n]\big)=c/n$, y un intervalo $\big(\tfrac pn,\tfrac qn\big]$ es unión de $q-p$ de esos trasladados: mide $c\,\tfrac{q-p}{n}$. Así $\mu((a,b])=c(b-a)$ si $a$ y $b$ son racionales. Para $a<s$ reales con $s$ racional, toma racionales $r_k\downarrow a$; los intervalos $(r_k,s]$ crecen hacia $(a,s]$, y la continuidad por abajo da $\mu((a,s])=c(s-a)$. Para $b$ real, toma racionales $s_k\downarrow b$: los intervalos $(a,s_k]$ decrecen hacia $(a,b]$ y tienen medida finita, y la continuidad por arriba da $\mu((a,b])=c(b-a)$. Si $c>0$, la medida $\mu/c$ cumple la hipótesis del [Teorema 4.30](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-unicidad) y $\mu=c\lambda$. Si $c=0$, $\mu$ coincide en los intervalos con la medida nula, y el [Lema 4.29](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#lema-unicidad) da $\mu=0$.

∎

## Medidas de Lebesgue–Stieltjes: otras maneras de pesar la recta

La medida de Lebesgue reparte la masa de manera **uniforme**: cada intervalo pesa su largo. Pero en probabilidad y en finanzas la masa se reparte de otras formas: más concentrada en algunas zonas, o con **masas puntuales** en algunos puntos, como la probabilidad de que una pérdida sea exactamente $0$. La herramienta que describe todos esos repartos es una función creciente.

> **Imagínalo así.** Camina por la recta de izquierda a derecha con un contador que suma toda la masa que vas dejando atrás. $F(x)$ es la lectura del contador al llegar a $x$. Entre $a$ y $b$ el contador avanza $F(b)-F(a)$: esa es la masa del tramo. Donde la masa está esparcida, el contador sube suavemente; donde hay un grano de masa concentrada en un punto, el contador da un salto.

**Definición 4.32** (función de distribución). Una **función de distribución** (*distribution function*, también llamada función de Stieltjes) es una función $F:\mathbb R\to\mathbb R$ creciente (si $x\le y$, $F(x)\le F(y)$) y **continua por la derecha** (*right-continuous*): $F(x)=\lim_{t\downarrow x}F(t)$ en todo punto. Su límite por la izquierda en $x$ se escribe

$$
F(x^-)=\lim_{t\uparrow x}F(t),
$$

que existe porque $F$ es creciente. La diferencia $F(x)-F(x^-)\ge0$ es el **salto** (*jump*) de $F$ en $x$.

**Ejemplo 4.33**. **Tres funciones de distribución.**

- $F(x)=x$: crece de manera uniforme, sin saltos.
- $F(x)=\lfloor x\rfloor$, la parte entera: es constante entre enteros y salta $1$ en cada entero. Es continua por la derecha porque $\lfloor n\rfloor=n$ toma el valor de arriba del salto.
- La función de una moneda: $F(x)=0$ si $x<0$, $F(x)=\tfrac12$ si $0\le x<1$ y $F(x)=1$ si $x\ge1$. Salta $\tfrac12$ en $0$ y en $1$.

**Ejemplo 4.34**. **Contraejemplo: por qué se pide la continuidad por la derecha.** Sea $G(x)=0$ si $x\le0$ y $G(x)=1$ si $x>0$: es creciente pero toma el valor de abajo del salto. Si una medida cumpliera $\mu((a,b])=G(b)-G(a)$, tendríamos $\mu((-1,0])=G(0)-G(-1)=0$. Pero $(-1,0]=\bigcap_n\big(-1,\tfrac1n\big]$ y cada uno de esos intervalos mide $G(\tfrac1n)-G(-1)=1$, así que la continuidad por arriba de las medidas obliga a $\mu((-1,0])=1$. Las dos cuentas chocan: con $G$ no hay medida posible. La continuidad por la derecha es justo lo que hace compatibles a $F$ y a la continuidad de la medida.

**Teorema 4.35** (medida de Lebesgue–Stieltjes). Para cada función de distribución $F$ existe una única medida $\mu_F$ en $\mathcal B(\mathbb R)$ tal que, para todos $a<b$,

$$
\mu_F((a,b])=F(b)-F(a).\tag{4.3}
$$

Se llama la **medida de Lebesgue–Stieltjes** (*Lebesgue–Stieltjes measure*) de $F$. Con $F(x)=x$ es la medida de Lebesgue.

**Demostración · [Teorema 4.35](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-stieltjes).** **Idea:** se repite la construcción de este capítulo cambiando el largo $b-a$ por el «largo según $F$», $F(b)-F(a)$. Todo funciona igual, y el único lugar donde hace falta trabajar es la versión del [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo); ahí es donde se usa la continuidad por la derecha.

**1.** *Medida exterior.* Para $A\subseteq\mathbb R$ se define $\mu_F^*(A)=\inf\sum_n\big(F(b_n)-F(a_n)\big)$, sobre todas las sucesiones de intervalos $(a_n,b_n]$ que tapan $A$. Las demostraciones de la [Proposición 4.5](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-exterior) (salvo la invariancia por traslación) se copian palabra por palabra: $\mu_F^*$ es una medida exterior.

**2.** *Carathéodory.* Por la observación que sigue al [Teorema 4.14](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-caratheodory), los conjuntos que cortan limpio forman una σ-álgebra $\mathcal L_F$ y $\mu_F^*$ es una medida en ella.

**3.** *Las semirrectas cortan limpio.* Se repite la demostración del [Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-borel). Ahora es más fácil: al cortar $(u,v]$ en el punto $a$ quedan $(u,a]$ y $(a,v]$, del mismo tipo, y $F(v)-F(u)=\big(F(a)-F(u)\big)+\big(F(v)-F(a)\big)$ sin ningún error. Así $\mathcal B(\mathbb R)\subseteq\mathcal L_F$.

**4.** *El largo según $F$ de un intervalo.* Hay que ver que $\mu_F^*((a,b])=F(b)-F(a)$. La desigualdad $\le$ es obvia. Para $\ge$, toma un cubrimiento $(a_n,b_n]$ de $(a,b]$ y $\varepsilon>0$. Por la continuidad por la derecha hay $\delta>0$ con $F(a+\delta)<F(a)+\varepsilon$, y hay $\delta_n>0$ con $F(b_n+\delta_n)<F(b_n)+\varepsilon/2^n$. Los intervalos abiertos $(a_n,\ b_n+\delta_n)$ tapan el compacto $[a+\delta,b]$; por Heine–Borel ya lo tapan finitos, y la cadena de la demostración del [Teorema 4.7](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-intervalo), con $F$ en lugar de la identidad, da

$$
F(b)-F(a+\delta)\le\sum_n\big(F(b_n+\delta_n)-F(a_n)\big)\le\sum_n\big(F(b_n)-F(a_n)\big)+\varepsilon .
$$

Con la elección de $\delta$, $F(b)-F(a)\le\sum_n\big(F(b_n)-F(a_n)\big)+2\varepsilon$.

**5.** *Unicidad.* $\mu_F$ es finita en cada $(a,b]$, así que el [Lema 4.29](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#lema-unicidad) da la unicidad.

∎

### Los saltos son masas puntuales

**Proposición 4.36** (los saltos de F son las masas puntuales). Para todo $x\in\mathbb R$, $\mu_F(\{x\})=F(x)-F(x^-)$. En consecuencia, para $a<b$:

| Intervalo | $\mu_F$ |
|---|---|
| $(a,b]$ | $F(b)-F(a)$ |
| $[a,b]$ | $F(b)-F(a^-)$ |
| $(a,b)$ | $F(b^-)-F(a)$ |
| $[a,b)$ | $F(b^-)-F(a^-)$ |

**Demostración · [Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-atomos).** **Idea:** un punto es el límite de intervalos $(x-\tfrac1n,x]$ cada vez más cortos, y la continuidad de la medida convierte ese límite en el límite de $F$ por la izquierda.

Los intervalos $(x-\tfrac1n,\,x]$ decrecen hacia $\{x\}$ y tienen medida finita. Por la continuidad por arriba de las medidas (capítulo 3),

$$
\mu_F(\{x\})=\lim_{n\to\infty}\Big(F(x)-F\big(x-\tfrac1n\big)\Big)=F(x)-F(x^-).
$$

La tabla sale de sumar o restar los puntos extremos: por ejemplo, $[a,b]=\{a\}\cup(a,b]$ da $\mu_F([a,b])=F(a)-F(a^-)+F(b)-F(a)=F(b)-F(a^-)$, y $(a,b)=(a,b]\setminus\{b\}$ da $F(b)-F(a)-\big(F(b)-F(b^-)\big)=F(b^-)-F(a)$.

∎

Un punto con $\mu_F(\{x\})>0$ se llama **átomo** o **masa puntual** (*atom*, *point mass*). Si $F$ es continua no hay átomos y los cuatro tipos de intervalo miden lo mismo. Si $F$ salta en $x$, abrir o cerrar el intervalo en $x$ cambia la medida en el tamaño del salto.

**Ejemplo 4.37**. **Tres medidas conocidas.**

- Con $F(x)=\lfloor x\rfloor$, cada entero es un átomo de masa $1$ y entre enteros no hay masa: $\mu_F(B)$ es el número de enteros que hay en $B$. Es la **medida de conteo** (*counting measure*) sobre $\mathbb Z$.
- Con $F=\mathbf 1_{[0,\infty)}$ (la indicadora de la [Definición 1.11](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-indicadora)), toda la masa es un átomo de peso $1$ en el $0$: $\mu_F(B)=1$ si $0\in B$ y $0$ si no. Es la **medida de Dirac** (*Dirac measure*) $\delta_0$.
- Con la función de la moneda del [Ejemplo 4.33](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#ej-distribuciones), $\mu_F=\tfrac12\delta_0+\tfrac12\delta_1$: probabilidad $\tfrac12$ en cada resultado.

> **Laboratorio interactivo: La medida de un intervalo es el salto de F**
>
> Elige una función de distribución (o ármala con un salto y una parte continua) y mueve $a$ y $b$. Arriba, la franja roja es $\mu_F$ del intervalo: el salto vertical de $F$ entre $a$ y $b$. Abajo está dónde vive la masa: el área azul es la parte continua y las barras son las masas puntuales. Pon $a$ o $b$ justo en un salto y cambia el tipo de intervalo.
>
> Se usa en la página: https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#04-lab-4

Toda medida razonable de la recta viene de una función de distribución. Así, elegir una medida en $\mathbb R$ y elegir una función creciente y continua por la derecha son la misma decisión.

**Proposición 4.38** (toda medida finita en intervalos es de Stieltjes). Sea $\mu$ una medida en $\mathcal B(\mathbb R)$ que es finita en todo intervalo acotado. La función

$$
F(x)=\begin{cases}\mu((0,x]) & \text{si } x\ge0,\\ -\mu((x,0]) & \text{si } x<0\end{cases}
$$

es una función de distribución y $\mu=\mu_F$.

**Demostración · [Proposición 4.38](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-toda-medida).** **Idea:** $F$ es el contador de masa puesto en cero en el origen; la medida de cada intervalo es lo que avanza el contador.

Si $0\le a<b$, $F(b)-F(a)=\mu((0,b])-\mu((0,a])=\mu((a,b])$. Si $a<0\le b$, $F(b)-F(a)=\mu((0,b])+\mu((a,0])=\mu((a,b])$. Si $a<b<0$, $F(b)-F(a)=\mu((a,0])-\mu((b,0])=\mu((a,b])$. En los tres casos $F(b)-F(a)=\mu((a,b])\ge0$, así que $F$ es creciente. Es continua por la derecha: para $x\ge0$, los intervalos $(0,x+\tfrac1n]$ decrecen a $(0,x]$, y para $x<0$, los intervalos $(x+\tfrac1n,0]$ crecen a $(x,0]$; la continuidad de las medidas hace el resto. Como $\mu$ y $\mu_F$ coinciden en los intervalos $(a,b]$, el [Lema 4.29](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#lema-unicidad) da $\mu=\mu_F$.

∎

**Observación 4.39**. En probabilidad, si $X$ es una variable aleatoria, su **función de distribución acumulada** (*cumulative distribution function*, CDF) $F_X(x)=P(X\le x)$ es una función de distribución con $F_X(-\infty)=0$ y $F_X(+\infty)=1$, y $\mu_{F_X}$ es la **ley** o **distribución** (*law*, *distribution*) de $X$: $P(a<X\le b)=F_X(b)-F_X(a)$ y $P(X=x)=F_X(x)-F_X(x^-)$. Por eso los libros de probabilidad definen la CDF con «$\le$»: así queda continua por la derecha.

### Práctica (en el navegador): Una distribución con un salto, en Desmos

En una red neuronal, la función ReLU cambia los números negativos por $0$. Si la entrada $Z$ es normal estándar, la salida $\max(Z,0)$ vale exactamente $0$ con probabilidad $\tfrac12$: su función de distribución tiene un salto. Abre Desmos (https://www.desmos.com/calculator) y escribe, una por renglón:

```
F(x)={x<0:0,0.5+0.5erf(x/sqrt(2))}
(0,F(0))
a=-1
b=1
F(b)-F(a)
```

Desmos crea deslizadores para $a$ y $b$. Muévelos y compara el valor de la última línea con el salto vertical de la gráfica entre $a$ y $b$.

**Qué observar:** la gráfica salta de $0$ a $0{,}5$ en el origen, y el punto $(0,F(0))$ queda arriba del salto (continuidad por la derecha). Con $a=-1$ y $b=1$ el intervalo $(a,b]$ contiene al $0$ y la medida es $0{,}841$; con $a=0$ el $0$ queda fuera y la medida baja a $0{,}341$. La diferencia, $0{,}5$, es el átomo en el $0$.

## Ejemplos resueltos

**Ejemplo 4.40**. **Los números sin ningún 7.** Sea $S$ el conjunto de los $x\in[0,1]$ con una expansión decimal sin el dígito $7$. Sea $S_n$ el conjunto de los $x\in[0,1]$ cuyos primeros $n$ dígitos no son $7$. Hay $9^n$ maneras de elegir esos dígitos, y cada elección da un intervalo de largo $10^{-n}$, así que $\lambda(S_n)\le 9^n\cdot10^{-n}=(0{,}9)^n$. Como $S\subseteq S_n$ para todo $n$, $\lambda(S)\le(0{,}9)^n\to0$: $S$ mide cero. (Los números con dos expansiones decimales, como $0{,}7=0{,}6999\ldots$, son numerables y no cambian nada.) Elegido al azar en $[0,1]$, un número tiene un 7 en algún lugar de su expansión con probabilidad $1$. El mismo argumento, en base 3 y con el dígito 1, es la medida cero del conjunto de Cantor.

**Ejemplo 4.41**. **Un conjunto no acotado de medida finita.** $E=\bigcup_{n\ge1}\big[n,\ n+2^{-n}\big]$ tiene puntos tan grandes como se quiera, pero los intervalos son disjuntos y la aditividad numerable da $\lambda(E)=\sum_n2^{-n}=1$. Ser no acotado y tener medida infinita son cosas distintas.

**Ejemplo 4.42**. **La pérdida de un crédito.** Un banco presta y modela la pérdida $L$ (en miles de dólares) así: con probabilidad $0{,}6$ el cliente paga y la pérdida es $0$; si no paga, la pérdida tiene densidad exponencial. Su función de distribución es

$$
F(x)=\begin{cases}0 & x<0,\\ 0{,}6+0{,}4\,(1-e^{-x}) & x\ge0 .\end{cases}
$$

- $P(L=0)=\mu_F(\{0\})=F(0)-F(0^-)=0{,}6-0=0{,}6$: el átomo.
- $P(0<L\le1)=\mu_F((0,1])=F(1)-F(0)=0{,}4(1-e^{-1})\approx0{,}253$.
- $P(0\le L\le1)=\mu_F([0,1])=F(1)-F(0^-)\approx0{,}853$: la suma de las dos anteriores.
- $P(L>2)=1-F(2)=0{,}4\,e^{-2}\approx0{,}054$.

Confundir $(0,1]$ con $[0,1]$ cambia la respuesta en $0{,}6$. Es el modo «mixta» del laboratorio de Stieltjes.

## En la práctica

> **En la práctica.** **Funciones de distribución en riesgo.** En riesgo de crédito y en seguros, la pérdida de una cartera casi nunca es continua: tiene un átomo en el $0$ (nadie deja de pagar, no hay siniestros) y una parte continua para el resto. Modelarla con una función de distribución $F$, sin exigir una densidad, permite tratar las dos partes con las mismas fórmulas: $P(a<L\le b)=F(b)-F(a)$. El **valor en riesgo** (*Value at Risk*, VaR) al 99 % es el menor $x$ con $F(x)\ge0{,}99$; con saltos o tramos planos en $F$ no hay una inversa común, y la definición con «el menor $x$» es justo la que funciona gracias a la continuidad por la derecha.
>
> **Datos.** La función de distribución empírica de una muestra $x_1,\dots,x_n$ es una escalera que salta $1/n$ en cada dato. Su medida de Lebesgue–Stieltjes pone masa $1/n$ en cada observación: es la «distribución empírica» que usan el bootstrap y las pruebas de Kolmogórov–Smirnov.
>
> **Inteligencia artificial.** Las salidas de una capa ReLU, los modelos con exceso de ceros (*zero-inflated*) para conteos y las variables censuradas tienen átomos. Una densidad no las describe, pero una medida de Lebesgue–Stieltjes sí. Y la medida de Lebesgue misma es la que está detrás de toda densidad: decir que $X$ tiene densidad $f$ es decir que $P(X\in B)$ se obtiene integrando $f$ sobre $B$ con respecto a $\lambda$, que es lo que construiremos en el capítulo 6.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Sea $A=\{1,\tfrac12,\tfrac13,\tfrac14,\dots\}$. Calcula $\lambda^*(A)$ y $\lambda([0,1]\setminus A)$.

**Pista.** $A$ es numerable. Para el complemento, usa que $A$ es medible y la aditividad.

**Solución.** $A$ es numerable, así que $\lambda^*(A)=0$ por la [Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-numerable), y es medible por la [Proposición 4.12](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-nulos-medibles). Como $[0,1]$ es la unión disjunta de $A$ y $[0,1]\setminus A$, $1=\lambda(A)+\lambda([0,1]\setminus A)=\lambda([0,1]\setminus A)$.

**Ejercicio 4.2** ★☆☆. Sea $F(x)=0$ si $x<0$, $F(x)=x/4$ si $0\le x<1$, $F(x)=\tfrac12$ si $1\le x<2$ y $F(x)=1$ si $x\ge2$. Calcula $\mu_F(\{1\})$, $\mu_F(\{2\})$, $\mu_F((0,1))$, $\mu_F([0,2])$ y $\mu_F(\mathbb R)$.

**Pista.** Primero calcula los límites por la izquierda $F(1^-)$ y $F(2^-)$, y después usa la tabla de la [Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-atomos).

**Solución.** $F(1^-)=\tfrac14$ y $F(2^-)=\tfrac12$. Entonces $\mu_F(\{1\})=\tfrac12-\tfrac14=\tfrac14$, $\mu_F(\{2\})=1-\tfrac12=\tfrac12$, $\mu_F((0,1))=F(1^-)-F(0)=\tfrac14$, $\mu_F([0,2])=F(2)-F(0^-)=1-0=1$ y $\mu_F(\mathbb R)=\lim_{x\to\infty}F(x)-\lim_{x\to-\infty}F(x)=1$. La masa total se reparte en $\tfrac14$ esparcido en $(0,1)$, un átomo de $\tfrac14$ en el $1$ y uno de $\tfrac12$ en el $2$.

**Ejercicio 4.3** ★☆☆. Demuestra que si $c\neq0$ y $cA=\{ca: a\in A\}$, entonces $\lambda^*(cA)=|c|\,\lambda^*(A)$.

**Pista.** Si $(I_n)$ tapa $A$, ¿qué familia tapa $cA$ y cuánto miden sus intervalos? Usa el mismo argumento con $1/c$ para la otra desigualdad.

**Solución.** Si $(I_n)$ es un cubrimiento de $A$ por intervalos abiertos, $(cI_n)$ es un cubrimiento de $cA$ por intervalos abiertos con $\ell(cI_n)=|c|\,\ell(I_n)$. Tomando ínfimos, $\lambda^*(cA)\le|c|\lambda^*(A)$. Aplicando esto a $cA$ y al factor $1/c$, $\lambda^*(A)=\lambda^*\big(\tfrac1c(cA)\big)\le\tfrac1{|c|}\lambda^*(cA)$. Las dos desigualdades dan la igualdad.

**Ejercicio 4.4** ★★☆. Demuestra que si $\lambda^*(N)=0$, entonces $\lambda^*(A\cup N)=\lambda^*(A)$ y $\lambda^*(A\setminus N)=\lambda^*(A)$ para todo $A\subseteq\mathbb R$.

**Pista.** Usa la monotonía para una desigualdad y la subaditividad para la otra. Para la diferencia, escribe $A\subseteq(A\setminus N)\cup N$.

**Solución.** Por la monotonía, $\lambda^*(A)\le\lambda^*(A\cup N)$, y por la subaditividad, $\lambda^*(A\cup N)\le\lambda^*(A)+\lambda^*(N)=\lambda^*(A)$. Para la diferencia: $\lambda^*(A\setminus N)\le\lambda^*(A)$ por la monotonía, y como $A\subseteq(A\setminus N)\cup N$, $\lambda^*(A)\le\lambda^*(A\setminus N)+0$. Agregar o quitar un conjunto nulo no cambia la medida exterior de nada.

**Ejercicio 4.5** ★★☆. Escribe $\tfrac34$ y $\tfrac1{10}$ en base 3 y decide si están en el conjunto de Cantor. Comprueba después que los $2^n$ intervalos de $C_n$ tienen extremos de la forma $k/3^n$.

**Pista.** Multiplica por 3 y quédate con la parte entera, como en el [Ejemplo 4.23](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#ej-cantor-cuarto). Para $\tfrac1{10}$, el patrón se repite cada cuatro dígitos.

**Solución.** $\tfrac34\cdot3=2{,}25$ (dígito 2), $0{,}25\cdot3=0{,}75$ (dígito 0), $0{,}75\cdot3=2{,}25$ (dígito 2)… Así $\tfrac34=0.2020\ldots_{(3)}$ y está en $C$; es el simétrico de $\tfrac14$ respecto de $\tfrac12$. Para $\tfrac1{10}$: $0{,}3\to0$, $0{,}9\to0$, $2{,}7\to2$, $2{,}1\to2$, y vuelve a $0{,}1$: $\tfrac1{10}=0.00220022\ldots_{(3)}$, sin unos, así que también está en $C$. Los extremos: $C_0$ tiene extremos $0$ y $1$; si un pedazo de $C_n$ es $[k/3^n,(k+1)/3^n]$, sus dos pedazos en $C_{n+1}$ son $[3k/3^{n+1},(3k+1)/3^{n+1}]$ y $[(3k+2)/3^{n+1},(3k+3)/3^{n+1}]$. Por inducción, todos los extremos son de la forma $k/3^n$.

**Ejercicio 4.6** ★★☆. Demuestra la recíproca del punto 1 del [Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-regularidad): si $E\subseteq\mathbb R$ cumple que para todo $\varepsilon>0$ hay un abierto $O\supseteq E$ con $\lambda^*(O\setminus E)<\varepsilon$, entonces $E$ es medible Lebesgue.

**Pista.** Toma abiertos $O_n$ con error menor que $1/n$ y su intersección $G$. ¿Cuánto mide $G\setminus E$?

**Solución.** Sean $O_n\supseteq E$ abiertos con $\lambda^*(O_n\setminus E)<1/n$ y $G=\bigcap_nO_n$, que es boreliano y por lo tanto medible ([Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#teo-borel)). Como $G\setminus E\subseteq O_n\setminus E$, $\lambda^*(G\setminus E)<1/n$ para todo $n$, así que $N=G\setminus E$ es nulo y medible ([Proposición 4.12](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-nulos-medibles)). Entonces $E=G\setminus N$ es diferencia de dos medibles, y es medible porque $\mathcal L$ es una σ-álgebra.

**Ejercicio 4.7** ★★☆. Demuestra que una función de distribución $F$ tiene a lo sumo una cantidad numerable de saltos. Concluye que toda medida $\mu_F$ tiene a lo sumo una cantidad numerable de átomos.

**Pista.** En el intervalo $(-n,n]$, ¿cuántos saltos de tamaño mayor que $1/k$ puede haber? Piensa en cuánto sube $F$ en total.

**Solución.** Fija $n$ y $k$. Si en $(-n,n]$ hubiera $m$ saltos de tamaño mayor que $1/k$, como esos átomos son disjuntos y están dentro de $(-n,n]$, se tendría $m/k<\mu_F((-n,n])=F(n)-F(-n)$. Así $m<k\,(F(n)-F(-n))$: son finitos. El conjunto de todos los saltos es la unión, sobre $n$ y $k$ naturales, de esos conjuntos finitos, y una unión numerable de conjuntos finitos es numerable. Por la [Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#prop-atomos), los átomos de $\mu_F$ son exactamente los saltos de $F$.

**Ejercicio 4.8** ★★★. En el Cantor gordo del [Ejemplo 4.26](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html#ej-cantor-gordo), demuestra que el tramo de largo $\alpha/4^n$ siempre cabe en el pedazo del que se quita, y que después de $n$ pasos cada pedazo mide menos de $2^{-n}$. Concluye que el conjunto límite no contiene ningún intervalo.

**Pista.** Después de $n-1$ pasos hay $2^{n-1}$ pedazos del mismo largo y lo quitado suma $\tfrac{\alpha}{2}(1-2^{-(n-1)})$. Divide lo que queda entre el número de pedazos.

**Solución.** Por simetría, todos los pedazos de un mismo paso tienen el mismo largo. Después de $n-1$ pasos queda $1-\tfrac\alpha2\big(1-2^{-(n-1)}\big)\ge1-\tfrac\alpha2\ge\tfrac12$, repartido en $2^{n-1}$ pedazos, así que cada uno mide al menos $\tfrac12\cdot2^{-(n-1)}=2^{-n}$, más que $\alpha/4^n$: el tramo cabe. Al quitarlo, el pedazo se parte en dos mitades iguales, cada una de largo menor que la mitad del pedazo, y por inducción (empezando por el largo $1$ de $C_0$) cada pedazo del paso $n$ mide menos de $2^{-n}$. Un intervalo dentro del conjunto límite estaría dentro de un solo pedazo de cada paso, así que su largo sería menor que $2^{-n}$ para todo $n$: es un punto.

**Ejercicio 4.9** ★★★. Demuestra que todo conjunto medible $E$ con $\lambda(E)>0$ contiene un subconjunto no medible.

**Pista.** Usa el conjunto de Vitali $V\subseteq[0,1]$ y todos sus trasladados $V+q$ con $q\in\mathbb Q$, que tapan la recta sin encimarse. Prueba primero que todo subconjunto **medible** de un $V+q$ mide cero, repitiendo el argumento de Vitali.

**Solución.** Sea $V$ el conjunto de Vitali. Los trasladados $V+q$, con $q\in\mathbb Q$, son disjuntos y su unión es $\mathbb R$ (todo real es un representante más un racional). *Afirmación:* si $M\subseteq V+q$ es medible, entonces $\lambda(M)=0$. En efecto, $M-q\subseteq V\subseteq[0,1]$ es medible, y sus trasladados $(M-q)+r_n$ por los racionales de $[-1,1]$ son disjuntos (están dentro de los $V+r_n$, que lo son), todos miden $\lambda(M)$ y caben en $[-1,2]$; si $\lambda(M)>0$, su unión mediría $\infty>3$. Ahora, si todos los conjuntos $E\cap(V+q)$ fueran medibles, medirían $0$ por la afirmación, y como $E$ es su unión numerable y disjunta, $\lambda(E)=0$, contra la hipótesis. Entonces algún $E\cap(V+q)$ es un subconjunto no medible de $E$.

## Con la IA

### Prompt para la IA: Calcula conmigo una medida

```
Dame un subconjunto de $[0,1]$ definido por una condición sobre sus dígitos (en base 2, 3 o 10), parecido a «los números sin ningún 7 en su expansión decimal». Pídeme que calcule su medida de Lebesgue y que explique si es numerable. No me des la respuesta hasta que yo proponga la mía; después corrígela paso a paso y señala si confundí «medida cero» con «numerable».
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración de que la medida exterior de Lebesgue de un intervalo cerrado [a, b] es b − a, usando el teorema de Heine–Borel y una cadena de intervalos encimados. Revísala línea por línea: dime si uso bien que el intervalo es compacto, si la cadena realmente termina y si la cuenta final es correcta. No me des tu versión de la demostración hasta que yo te la pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la paradoja de Banach–Tarski y por qué no contradice la existencia de la medida de Lebesgue en el espacio?
   Pista: busca qué tipo de piezas usa la descomposición.
2. ¿Es imprescindible el axioma de elección para construir un conjunto no medible?
   Pista: busca el modelo de Solovay (1970).
3. ¿Qué es la dimensión de Hausdorff y por qué la del conjunto de Cantor es $\log 2/\log 3\approx0{,}63$?
4. ¿Qué dice el criterio de Lebesgue sobre qué funciones acotadas son integrables según Riemann?
   Pista: tiene que ver con el conjunto donde la función es discontinua.
5. ¿Cómo se construye explícitamente un conjunto medible Lebesgue que no sea boreliano?
   Pista: busca ejemplos que usan la función de Cantor.

## Pruébate

### Pruébate

- **¿Cuánto mide el conjunto de los irracionales de $[0,1]$?**
  Respuesta: $1$: los racionales son numerables y miden $0$, y quitarlos no cambia la medida.
- **¿Todo conjunto de medida cero es numerable?**
  Respuesta: No. El conjunto de Cantor mide cero y tiene tantos puntos como $[0,1]$.
- **¿Todo conjunto de medida positiva contiene un intervalo?**
  Respuesta: No. Un Cantor gordo mide $1-\alpha/2>0$ y no contiene ningún intervalo; los irracionales de $[0,1]$ tampoco.
- **¿Por qué la medida exterior usa listas infinitas de intervalos y no finitas?**
  Respuesta: Con finitos intervalos, los racionales de $[0,1]$ medirían $1$, igual que todo $[0,1]$; con listas infinitas miden $0$.
- **Si $F$ es continua, ¿cuánto mide $\mu_F(\{x\})$?**
  Respuesta: $0$, porque $\mu_F(\{x\})=F(x)-F(x^-)$ es el salto de $F$ en $x$.
- **¿Qué cuatro propiedades no puede tener a la vez una «longitud» según el teorema de Vitali?**
  Respuesta: Estar definida en todos los subconjuntos, ser numerablemente aditiva, ser invariante por traslación y darle $1$ a $[0,1]$.

---

# Funciones medibles

*Para integrar a la manera de Lebesgue hay que poder preguntar «¿cuánto mide el conjunto donde f es mayor que a?». Las funciones que permiten hacer esa pregunta, para todo nivel a, son las funciones medibles.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/05-funciones-medibles.html.

## La idea: ¿qué funciones puede «ver» una medida?

En los capítulos 3 y 4 aprendimos a medir conjuntos. Ahora queremos medir funciones: calcular el área bajo una gráfica, el promedio de una cantidad aleatoria, la pérdida esperada de una cartera. La integral de Riemann corta el **eje horizontal** en pedazos y suma «ancho por altura». La integral de Lebesgue, que construiremos en el capítulo 6, hace lo contrario: corta el **eje vertical** en niveles y, para cada nivel, pregunta cuánto mide el conjunto de puntos donde la función está por encima de ese nivel.

Esa pregunta solo tiene sentido si el conjunto $\{x: f(x)>a\}$ es uno de los que sabemos medir. Si para algún nivel $a$ ese conjunto fuera tan raro como el conjunto de Vitali del capítulo 4, no habría respuesta. Las **funciones medibles** son justamente las funciones para las que la pregunta «¿cuánto mide el conjunto donde $f>a$?» tiene respuesta para todo nivel $a$.

> **Imagínalo así.** Piensa en $f$ como el perfil de un terreno: $f(x)$ es la altura en el punto $x$. Un mapa topográfico dibuja las **curvas de nivel** (*level curves*): las líneas de igual altura. Si el agua sube hasta la altura $a$, la zona inundada es $\{f<a\}$ y la zona seca es $\{f>a\}$. Un cartógrafo quiere saber cuánta superficie queda seca para cada altura del agua. Una función medible es un terreno donde esa pregunta siempre tiene respuesta, por quebrado que sea el terreno.

Mueve el nivel en el laboratorio y mira cómo cambia el conjunto pintado sobre el eje horizontal. La gráfica de abajo junta todas las respuestas: para cada nivel $a$, cuánto mide la zona seca.

> **Laboratorio interactivo: Curvas de nivel: el conjunto donde f supera el nivel a**
>
> Elige un terreno y mueve el nivel $a$. Arriba, la recta punteada es el nivel y el conjunto elegido queda pintado sobre el eje $x$. Abajo, la curva da la medida de ese conjunto para cada nivel; el punto rojo es el nivel actual. Compara $\{f>a\}$ con $\{f\ge a\}$ en la meseta, con $a=2$.
>
> Se usa en la página: https://aaramirez.github.io/medida/05-funciones-medibles.html#05-lab-1

Tres cosas para notar antes de las definiciones:

- El conjunto $\{f>a\}$ vive en el **eje horizontal** (el dominio), aunque el nivel $a$ se elija en el **eje vertical**. La medibilidad es una propiedad de cómo la función lleva conjuntos del eje vertical de regreso al horizontal.
- En los terrenos del laboratorio, $\{f>a\}$ siempre es una unión de intervalos. Eso pasa con cualquier función continua y es la razón por la que las continuas son medibles.
- La medida de la zona seca baja cuando el agua sube. En la meseta, la curva de abajo salta: la meseta entera aparece o desaparece de golpe. Esa curva será, en probabilidad, la cola de una distribución.

## Funciones medibles

### La preimagen respeta todo

La herramienta central del capítulo es la **preimagen** (*preimage* o *inverse image*). Si $f:\Omega\to E$ es una función y $B\subseteq E$, la preimagen de $B$ es el conjunto de puntos que $f$ manda dentro de $B$:

$$
f^{-1}(B)=\{x\in\Omega:\ f(x)\in B\}.
$$

No hace falta que $f$ tenga inversa: $f^{-1}(B)$ tiene sentido para cualquier función, y puede ser vacío o enorme. Para funciones con valores reales escribimos $\{f>a\}$ en lugar de $f^{-1}\big((a,\infty)\big)$, $\{f=a\}$ en lugar de $f^{-1}(\{a\})$, y así con las demás.

**Proposición 5.1** (la preimagen respeta las operaciones). Sea $f:\Omega\to E$ y sean $B$ y $B_1,B_2,\dots$ subconjuntos de $E$. Entonces

$$
f^{-1}(E)=\Omega,\qquad f^{-1}(B^c)=f^{-1}(B)^c,
$$

$$
f^{-1}\Big(\bigcup_n B_n\Big)=\bigcup_n f^{-1}(B_n),\qquad f^{-1}\Big(\bigcap_n B_n\Big)=\bigcap_n f^{-1}(B_n).
$$

**Demostración · [Proposición 5.1](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-preimagen).** **Idea:** cada igualdad dice lo mismo, leído desde el punto $x$ o desde el punto $f(x)$.

$x\in f^{-1}(B^c)$ si y solo si $f(x)\notin B$, si y solo si $x\notin f^{-1}(B)$. Del mismo modo, $f(x)\in\bigcup_nB_n$ si y solo si $f(x)\in B_n$ para algún $n$, si y solo si $x\in f^{-1}(B_n)$ para algún $n$. La intersección es igual, cambiando «algún» por «todo». Y todo $f(x)$ está en $E$.

∎

La imagen directa no se porta tan bien: en general $f(A\cap B)\neq f(A)\cap f(B)$ (piensa en $f(x)=x^2$, $A=[-1,0]$ y $B=[0,1]$). Por eso la medibilidad se define con preimágenes.

*Diagrama: La función va de la salida a la llegada, pero la medibilidad se comprueba de regreso: se toma un conjunto $B$ de la llegada, por ejemplo una semirrecta $(a,\infty)$, y se pregunta si su preimagen es uno de los conjuntos medibles de la salida.* ([ver el diagrama](https://aaramirez.github.io/medida/05-funciones-medibles.html#05-preimagen))

### La definición

**Definición 5.2** (función medible). Sean $(\Omega,\mathcal F)$ y $(E,\mathcal G)$ dos espacios medibles. Una función $f:\Omega\to E$ es **medible** (*measurable*), o $\mathcal F/\mathcal G$-medible, si

$$
f^{-1}(B)\in\mathcal F\qquad\text{para todo } B\in\mathcal G .
$$

Cuando $E=\mathbb R$ se toma siempre $\mathcal G=\mathcal B(\mathbb R)$, y se dice simplemente que $f$ es $\mathcal F$-medible.

En palabras: todo conjunto que sabemos medir en la llegada regresa a un conjunto que sabemos medir en la salida. Con la notación del capítulo 2, la condición es $f^{-1}(\mathcal G)\subseteq\mathcal F$.

**Ejemplo 5.3** (indicadoras y constantes)

- Una constante $f\equiv c$ es medible para cualquier $\mathcal F$: la preimagen de $B$ es $\Omega$ si $c\in B$ y $\varnothing$ si no.
- La indicadora $\mathbf 1_A$ ([Definición 1.11](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-indicadora)) toma solo los valores 0 y 1, así que la preimagen de un boreliano $B$ es $\varnothing$, $A$, $A^c$ u $\Omega$, según $B$ contenga al 1, al 0, a los dos o a ninguno. Por lo tanto **$\mathbf 1_A$ es medible si y solo si $A\in\mathcal F$**.

**Ejemplo 5.4** (contraejemplo: una función que la σ-álgebra no ve). Sea $\Omega=\{1,2,3,4\}$ con $\mathcal F=\{\varnothing,\{1,2\},\{3,4\},\Omega\}$ y $f(\omega)=\omega$. El conjunto $\{f>3{,}5\}=\{4\}$ no está en $\mathcal F$, así que $f$ no es medible. En cambio $g=\mathbf 1_{\{3,4\}}$ sí lo es. La lectura del capítulo 2: $\mathcal F$ es la información «¿el resultado es chico o grande?», y una función es medible respecto de $\mathcal F$ cuando su valor se puede conocer con esa información. $g$ solo pregunta «¿es grande?»; $f$ pide distinguir el 3 del 4, que $\mathcal F$ no sabe hacer. En un espacio finito, $f$ es $\mathcal F$-medible si y solo si es constante en cada átomo de $\mathcal F$.

### Basta mirar los generadores

Comprobar $f^{-1}(B)\in\mathcal F$ para **todos** los borelianos es imposible a mano: no sabemos describir un boreliano cualquiera. El principio de los buenos conjuntos del capítulo 2 resuelve el problema.

**Teorema 5.5** (basta con los generadores). Sean $(\Omega,\mathcal F)$ y $(E,\mathcal G)$ espacios medibles, con $\mathcal G=\sigma(\mathcal C)$. Una función $f:\Omega\to E$ es medible si y solo si $f^{-1}(C)\in\mathcal F$ para todo $C\in\mathcal C$.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-medible-generadores).** **Idea:** los conjuntos «buenos», los que tienen preimagen medible, forman una σ-álgebra; si contiene a los generadores, contiene a todo $\sigma(\mathcal C)$.

Si $f$ es medible, en particular las preimágenes de los $C\in\mathcal C\subseteq\mathcal G$ están en $\mathcal F$. Recíprocamente, sea

$$
\mathcal D=\{B\subseteq E:\ f^{-1}(B)\in\mathcal F\}.
$$

Por la [Proposición 5.1](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-preimagen), $\mathcal D$ es una σ-álgebra: $f^{-1}(E)=\Omega\in\mathcal F$; si $f^{-1}(B)\in\mathcal F$, entonces $f^{-1}(B^c)=f^{-1}(B)^c\in\mathcal F$; y si $f^{-1}(B_n)\in\mathcal F$ para todo $n$, entonces $f^{-1}(\bigcup B_n)=\bigcup f^{-1}(B_n)\in\mathcal F$. Por hipótesis $\mathcal C\subseteq\mathcal D$, y por la [Proposición 2.14](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-generada), $\mathcal G=\sigma(\mathcal C)\subseteq\mathcal D$. Eso es decir que $f$ es medible.

∎

Como las semirrectas generan los borelianos ([Teorema 2.19](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-generadores-borel)), para funciones con valores reales queda un criterio que se usa en todo el libro.

**Corolario 5.6** (el criterio de las semirrectas). Sea $(\Omega,\mathcal F)$ un espacio medible y $f:\Omega\to\mathbb R$. Son equivalentes:

1. $f$ es $\mathcal F$-medible;
2. $\{f>a\}\in\mathcal F$ para todo $a\in\mathbb R$;
3. $\{f\ge a\}\in\mathcal F$ para todo $a\in\mathbb R$;
4. $\{f<a\}\in\mathcal F$ para todo $a\in\mathbb R$;
5. $\{f\le a\}\in\mathcal F$ para todo $a\in\mathbb R$;
6. $\{f>q\}\in\mathcal F$ para todo racional $q$.

**Demostración · [Corolario 5.6](https://aaramirez.github.io/medida/05-funciones-medibles.html#cor-criterio-semirrectas).** **Idea:** cada tipo de semirrecta se fabrica con el otro usando complementos y operaciones numerables, y las preimágenes copian esas operaciones.

La 1 implica todas las demás, porque las semirrectas son borelianos. Las semirrectas $(-\infty,b]$ generan $\mathcal B(\mathbb R)$ ([Teorema 2.19](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-generadores-borel)), así que por el [Teorema 5.5](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-medible-generadores) la 5 implica la 1. Falta ver que las condiciones 2 a 6 son equivalentes entre sí:

- $\{f\le a\}=\{f>a\}^c$, así que la 2 y la 5 son equivalentes; lo mismo la 3 y la 4, porque $\{f<a\}=\{f\ge a\}^c$.
- $\{f\ge a\}=\bigcap_{n\ge1}\{f>a-\tfrac1n\}$, así que la 2 implica la 3.
- $\{f>a\}=\bigcup_{n\ge1}\{f\ge a+\tfrac1n\}$, así que la 3 implica la 2.
- La 2 implica la 6 de inmediato. Para el recíproco, $\{f>a\}=\bigcup_{q\in\mathbb Q,\ q>a}\{f>q\}$: si $f(x)>a$, hay un racional $q$ con $a<q<f(x)$. Es una unión numerable.

∎

**Ejemplo 5.7** (el cuadrado de una función medible). Si $f$ es $\mathcal F$-medible, $f^2$ también lo es. Para $a<0$, $\{f^2>a\}=\Omega$. Para $a\ge0$,

$$
\{f^2>a\}=\{f>\sqrt a\}\cup\{f<-\sqrt a\},
$$

unión de dos conjuntos de $\mathcal F$. Hay que contar las dos ramas: olvidar la negativa es un error frecuente.

### Funciones de Borel y funciones de Lebesgue

En la recta hay dos σ-álgebras naturales en la salida: los borelianos $\mathcal B(\mathbb R)$ y los medibles Lebesgue $\mathcal L$ del capítulo 4. Cada una da un tipo de función medible.

**Definición 5.8** (funciones de Borel y de Lebesgue). Sea $f:\mathbb R\to\mathbb R$.

- $f$ es **medible Borel**, o **función de Borel** (*Borel measurable function*), si $f^{-1}(B)\in\mathcal B(\mathbb R)$ para todo $B\in\mathcal B(\mathbb R)$.
- $f$ es **medible Lebesgue** (*Lebesgue measurable function*) si $f^{-1}(B)\in\mathcal L$ para todo $B\in\mathcal B(\mathbb R)$.

La definición es la misma para funciones definidas en un intervalo o en un boreliano de $\mathbb R$.

Como $\mathcal B(\mathbb R)\subseteq\mathcal L$ ([Teorema 4.18](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-borel)), toda función de Borel es medible Lebesgue. Fíjate en la asimetría: en la **llegada** se usan siempre los borelianos, aunque en la salida se use $\mathcal L$. Más abajo veremos por qué.

**Proposición 5.9** (las continuas son de Borel). Toda función continua $f:\mathbb R\to\mathbb R$ es medible Borel. Más en general, si $f$ es continua en un abierto $U$, entonces $f^{-1}(V)$ es un boreliano para todo abierto $V$.

**Demostración · [Proposición 5.9](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-continua-borel).** **Idea:** la continuidad dice que la preimagen de un abierto es abierta, y los abiertos son borelianos.

Por la definición de continuidad con abiertos, $f^{-1}\big((a,\infty)\big)$ es un abierto de $\mathbb R$, y todo abierto es un boreliano ([Definición 2.18](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-borel)). Por el [Corolario 5.6](https://aaramirez.github.io/medida/05-funciones-medibles.html#cor-criterio-semirrectas), $f$ es medible Borel. En el caso de un abierto $U$, la preimagen de un abierto $V$ es un abierto relativo de $U$, que es abierto en $\mathbb R$ porque $U$ lo es.

∎

**Ejemplo 5.10** (funciones de Borel que no son continuas)

- $f=\mathbf 1_{\mathbb Q}$, la función de Dirichlet, no es continua en ningún punto, pero $\mathbb Q$ es un boreliano (numerable), así que es de Borel.
- La parte entera $\lfloor x\rfloor$ tiene saltos en los enteros, pero $\{\lfloor x\rfloor>a\}=[\lfloor a\rfloor+1,\infty)$, un boreliano. Lo mismo pasa con cualquier función monótona (ejercicio).

**Ejemplo 5.11** (contraejemplo: una función que no es medible Lebesgue). Sea $V\subseteq[0,1]$ el conjunto de Vitali ([Teorema 4.27](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-vitali)). La función $f=\mathbf 1_V-\mathbf 1_{V^c}$ vale $1$ en $V$ y $-1$ fuera. El conjunto $\{f>0\}=V$ no está en $\mathcal L$, así que $f$ no es medible Lebesgue. Sin embargo, $|f|\equiv1$ y $f^2\equiv1$ son constantes, y por lo tanto medibles: que $|f|$ sea medible no obliga a $f$ a serlo.

## Operaciones que preservan la medibilidad

Casi todo lo que se hace con funciones (sumar, multiplicar, tomar valor absoluto, componer con una función continua) produce funciones medibles a partir de funciones medibles. Primero la composición.

**Proposición 5.12** (composición). Sean $f:(\Omega,\mathcal F)\to(E,\mathcal G)$ y $g:(E,\mathcal G)\to(H,\mathcal K)$ medibles. Entonces $g\circ f$ es $\mathcal F/\mathcal K$-medible. En particular, si $f$ es $\mathcal F$-medible con valores reales y $g:\mathbb R\to\mathbb R$ es de Borel (por ejemplo, continua), entonces $g\circ f$ es $\mathcal F$-medible.

**Demostración · [Proposición 5.12](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-composicion).** **Idea:** la preimagen de una composición es la composición de preimágenes, en el orden contrario.

Para $B\in\mathcal K$, $(g\circ f)^{-1}(B)=f^{-1}\big(g^{-1}(B)\big)$. Como $g$ es medible, $g^{-1}(B)\in\mathcal G$, y como $f$ es medible, $f^{-1}(g^{-1}(B))\in\mathcal F$.

∎

Así, si $f$ es medible también lo son $|f|$, $e^{f}$, $\sin f$, $f^3$, $\max(f-K,0)$ y cualquier otra fórmula que aplique una función continua a $f$.

**Observación 5.13** (cuidado: Lebesgue compuesta con Lebesgue). La proposición pide que la función de **afuera**, $g$, sea medible respecto de la σ-álgebra que se usa en la llegada de $f$. Por eso las funciones medibles Lebesgue usan borelianos en la llegada: «Borel después de Lebesgue» es medible Lebesgue, pero «Lebesgue después de continua» puede no serlo.

Un ejemplo, que usa la **función de Cantor** (*Cantor function*) $c:[0,1]\to[0,1]$ (la «escalera del diablo» del capítulo 9: continua, creciente y constante en cada intervalo que se quita para construir el conjunto de Cantor $C$). La función $\psi(x)=x+c(x)$ es continua y estrictamente creciente de $[0,1]$ sobre $[0,2]$, con inversa continua. En cada intervalo quitado, $c$ es constante y $\psi$ es una traslación, así que $\psi$ lleva el complemento de $C$ a un conjunto de medida $1$; como $\psi([0,1])=[0,2]$, el conjunto $\psi(C)$ también mide $1$. Todo conjunto de medida positiva contiene un subconjunto no medible (se prueba como el [Teorema 4.27](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-vitali)); sea $W\subseteq\psi(C)$ uno de ellos y $A=\psi^{-1}(W)\subseteq C$.

- $A$ está dentro de $C$, que mide cero, así que $A\in\mathcal L$ por la completitud. Por lo tanto $g=\mathbf 1_A$ es medible Lebesgue.
- $h=\psi^{-1}:[0,2]\to[0,1]$ es continua.
- $g\circ h=\mathbf 1_{\psi(A)}=\mathbf 1_W$, que **no** es medible Lebesgue.

De paso, $A$ es medible Lebesgue y no es boreliano: si lo fuera, $W=\psi(A)=h^{-1}(A)$ sería boreliano, porque $h$ es continua.

**Teorema 5.14** (operaciones con funciones medibles). Sean $f,g:\Omega\to\mathbb R$ funciones $\mathcal F$-medibles y $c\in\mathbb R$. Entonces son $\mathcal F$-medibles:

1. $f+g$ y $cf$;
2. $fg$;
3. $f\vee g=\max(f,g)$ y $f\wedge g=\min(f,g)$;
4. la **parte positiva** $f^+=\max(f,0)$, la **parte negativa** $f^-=\max(-f,0)$ (*positive part*, *negative part*) y $|f|=f^++f^-$;
5. $1/f$ en el conjunto $\{f\neq0\}$ (por ejemplo, la función que vale $1/f$ donde $f\neq0$ y $0$ donde $f=0$).

**Demostración · [Teorema 5.14](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-operaciones-medibles).** **Idea:** escribir cada conjunto $\{\,\cdot>a\}$ con conjuntos $\{f>q\}$ y $\{g>r\}$ mediante operaciones numerables; los racionales hacen que las uniones sean numerables.

1. Si $f(x)+g(x)>a$, entonces $f(x)>a-g(x)$, y hay un racional $q$ entre los dos: $f(x)>q>a-g(x)$, es decir, $f(x)>q$ y $g(x)>a-q$. El recíproco es inmediato. Por lo tanto

$$
\{f+g>a\}=\bigcup_{q\in\mathbb Q}\big(\{f>q\}\cap\{g>a-q\}\big)\in\mathcal F.
$$

Para $cf$: si $c>0$, $\{cf>a\}=\{f>a/c\}$; si $c<0$, $\{cf>a\}=\{f<a/c\}$ (dividir por un negativo invierte la desigualdad); si $c=0$, $cf$ es constante. 2. Por el [Ejemplo 5.7](https://aaramirez.github.io/medida/05-funciones-medibles.html#ej-cuadrado), los cuadrados de medibles son medibles, y $fg=\tfrac14\big[(f+g)^2-(f-g)^2\big]$ se arma con sumas, múltiplos y cuadrados. 3. $\max(f,g)>a$ si y solo si $f>a$ o $g>a$: $\{f\vee g>a\}=\{f>a\}\cup\{g>a\}$. Del mismo modo $\{f\wedge g>a\}=\{f>a\}\cap\{g>a\}$. 4. Sale de 1 y 3, con $g\equiv0$ y con $-f$. 5. La función $r(t)=1/t$ para $t\ne0$, con $r(0)=0$, es de Borel: para cada $a$, $\{r>a\}$ es un intervalo o una unión de dos intervalos (por ejemplo, $\{r>-1\}=(-\infty,-1)\cup[0,\infty)$). La función del enunciado es $r\circ f$, medible por la [Proposición 5.12](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-composicion).

∎

**Observación 5.15**. La parte positiva y la negativa son las dos funciones **no negativas** con $f=f^+-f^-$ y $|f|=f^++f^-$. En el capítulo 6 la integral se define primero para funciones no negativas y después se extiende con $\int f=\int f^+-\int f^-$; por eso importa que $f^+$ y $f^-$ sean medibles.

## Valores infinitos y límites

### La recta extendida

Un supremo de funciones puede valer $+\infty$: el supremo de $f_n(x)=nx$ en $x>0$ es infinito. Para no tener que excluir esos casos, se permiten funciones con valores en la **recta real extendida** (*extended real line*) $\overline{\mathbb R}=[-\infty,+\infty]$.

**Definición 5.16** (funciones medibles con valores en la recta extendida). Una función $f:\Omega\to\overline{\mathbb R}$ es **$\mathcal F$-medible** si $\{f>a\}\in\mathcal F$ para todo $a\in\mathbb R$.

Esta definición equivale a pedir que $f^{-1}(B)\in\mathcal F$ para todo boreliano $B\subseteq\mathbb R$ y que $\{f=+\infty\}$ y $\{f=-\infty\}$ estén en $\mathcal F$. Por ejemplo,

$$
\{f=+\infty\}=\bigcap_{n\ge1}\{f>n\},\qquad \{f=-\infty\}=\bigcap_{n\ge1}\{f\le -n\}=\bigcap_{n\ge1}\{f>-n\}^c .
$$

**Ejemplo 5.17**. La función $f(x)=1/x^2$ para $x\neq0$, con $f(0)=+\infty$, es de Borel como función con valores en $\overline{\mathbb R}$: $\{f>a\}=\mathbb R$ si $a<0$, y $\{f>a\}=\big(-\tfrac1{\sqrt a},\tfrac1{\sqrt a}\big)$ si $a>0$ (el $0$ está incluido porque $f(0)=+\infty$). Para $a=0$ es $\mathbb R$.

Contraejemplo de una operación que no siempre tiene sentido: si $f=+\infty$ y $g=-\infty$ en el mismo punto, $f+g$ no está definida. Con valores infinitos, una suma de medibles es medible **donde está definida**; la convención $0\cdot(\pm\infty)=0$, que se usa en el capítulo 6, hace que el producto esté definido siempre.

### Supremos, ínfimos y límites

Aquí aparece la gran ventaja de las funciones medibles sobre las continuas: un límite de funciones continuas puede no ser continuo, pero un límite de funciones medibles siempre es medible. Todo se reduce a la lectura «para todo / existe» del capítulo 1. Los límites se toman punto a punto: es la **convergencia puntual** (*pointwise convergence*), $f_n(x)\to f(x)$ para cada $x$ por separado.

**Teorema 5.18** (límites de funciones medibles). Sea $(f_n)$ una sucesión de funciones $\mathcal F$-medibles con valores en $\overline{\mathbb R}$. Entonces son $\mathcal F$-medibles

$$
\sup_{n} f_n,\qquad \inf_n f_n,\qquad \limsup_{n\to\infty} f_n,\qquad \liminf_{n\to\infty} f_n ,
$$

calculadas punto a punto. El conjunto donde $(f_n(x))$ converge en $\overline{\mathbb R}$ está en $\mathcal F$, y si $f_n(x)\to f(x)$ para todo $x$, entonces $f$ es $\mathcal F$-medible.

**Demostración · [Teorema 5.18](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-limites-medibles).** **Idea:** «el supremo supera $a$» es «alguna supera $a$», una unión numerable; el límite superior es un ínfimo de supremos.

El supremo de los números $f_n(x)$ es mayor que $a$ si y solo si algún $f_n(x)$ es mayor que $a$. Por lo tanto

$$
\Big\{\sup_n f_n>a\Big\}=\bigcup_{n\ge1}\{f_n>a\}\in\mathcal F .
$$

Para el ínfimo, $\inf_n f_n=-\sup_n(-f_n)$, y $-f_n$ es medible porque $\{-f_n>a\}=\{f_n<-a\}$. Como $\limsup f_n=\inf_{n}\sup_{k\ge n}f_k$ ([Definición 1.1](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-num)), es un ínfimo de supremos de medibles; lo mismo $\liminf f_n=\sup_n\inf_{k\ge n}f_k$.

Llama $\overline f=\limsup f_n$ y $\underline f=\liminf f_n$. La sucesión converge en $x$ exactamente cuando $\underline f(x)=\overline f(x)$ ([Proposición 1.3](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#prop-limsup-converge)). El complemento es $\{\underline f<\overline f\}=\bigcup_{q\in\mathbb Q}\big(\{\underline f<q\}\cap\{\overline f>q\}\big)$, una unión numerable de conjuntos de $\mathcal F$. Si $f_n\to f$ en todo punto, $f=\overline f$, que es medible.

∎

**Ejemplo 5.19** (un límite de continuas que no es continuo). En $[0,1]$, $f_n(x)=x^n$ es continua y converge a $f=\mathbf 1_{\{1\}}$: vale $0$ si $x<1$ y $1$ si $x=1$. El límite no es continuo, pero sí es de Borel, como garantiza el teorema.

**Ejemplo 5.20** (la derivada es de Borel). Si $F:\mathbb R\to\mathbb R$ es derivable, $F'(x)=\lim_{n\to\infty} n\big[F(x+\tfrac1n)-F(x)\big]$. Cada función de la derecha es continua, así que $F'$ es de Borel aunque no sea continua (como en $F(x)=x^2\sin(1/x)$, con $F(0)=0$).

**Ejemplo 5.21** (contraejemplo: supremos de familias no numerables). El teorema necesita una **sucesión**. Si $V$ es el conjunto de Vitali, cada $\mathbf 1_{\{t\}}$ es de Borel, pero $\sup_{t\in V}\mathbf 1_{\{t\}}=\mathbf 1_V$ no es medible Lebesgue. La unión $\bigcup_{t\in V}\{t\}$ no es numerable, y la σ-álgebra no está obligada a contenerla.

> **Laboratorio interactivo: Máximo, mínimo, lím sup y lím inf punto a punto**
>
> Elige una sucesión de funciones y anima $N$. La banda sombreada está entre el techo $\sup_{k\ge N}f_k$ y el piso $\inf_{k\ge N}f_k$ de la cola, calculados en cada $x$; al crecer $N$ se cierran sobre el lím sup y el lím inf (punteados). Cambia a «de las primeras» para ver el máximo y el mínimo de $f_1,\dots,f_N$, que se abren hacia $\sup_k f_k$ e $\inf_k f_k$.
>
> Se usa en la página: https://aaramirez.github.io/medida/05-funciones-medibles.html#05-lab-3

## Funciones simples

Las funciones medibles más sencillas son las que toman pocos valores. Con ellas empieza la integral del capítulo 6, y con ellas aproximaremos todas las demás.

**Definición 5.22** (función simple). Una **función simple** (*simple function*) en $(\Omega,\mathcal F)$ es una función $s:\Omega\to\mathbb R$ medible que toma una cantidad finita de valores. Equivalentemente, es una función de la forma

$$
s=\sum_{k=1}^{m}c_k\,\mathbf 1_{A_k},\qquad c_k\in\mathbb R,\ A_k\in\mathcal F .
$$

Las dos versiones coinciden: una suma así toma a lo sumo $2^m$ valores y es medible por el [Teorema 5.14](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-operaciones-medibles); y si $s$ es medible con valores $c_1,\dots,c_m$, se escribe como en la fórmula con $A_k=\{s=c_k\}$. Esa manera particular de escribirla tiene nombre.

**Proposición 5.23** (forma canónica). Toda función simple $s$ se escribe de una sola manera como

$$
s=\sum_{k=1}^{m}c_k\,\mathbf 1_{A_k}\tag{5.1}
$$

con valores $c_1,\dots,c_m$ distintos entre sí y conjuntos $A_1,\dots,A_m\in\mathcal F$ no vacíos que forman una partición de $\Omega$. Es la **forma canónica** (*canonical form*) de $s$, y en ella $A_k=\{s=c_k\}$.

**Demostración · [Proposición 5.23](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-forma-canonica).** **Idea:** agrupar los puntos según el valor que toma $s$.

Sean $c_1,\dots,c_m$ los valores distintos de $s$ y $A_k=\{s=c_k\}=s^{-1}(\{c_k\})$, que está en $\mathcal F$ porque $s$ es medible. Cada punto toma exactamente un valor, así que los $A_k$ son disjuntos y cubren $\Omega$, y en $A_k$ las dos funciones de [(5.1)](https://aaramirez.github.io/medida/05-funciones-medibles.html#eq:simple-canonica) valen $c_k$. Si hubiera otra escritura con valores distintos $d_j$ y una partición $(B_j)$ de conjuntos no vacíos, el conjunto de valores de $s$ sería $\{d_j\}$, así que los $d_j$ son los $c_k$ en otro orden, y $B_j=\{s=d_j\}$ es el $A_k$ correspondiente.

∎

**Ejemplo 5.24** (pasar a la forma canónica). Sea $s=\mathbf 1_{[0,2]}+2\cdot\mathbf 1_{[1,3]}$ en $\mathbb R$. Los conjuntos se pisan en $[1,2]$, donde $s=1+2=3$. Mirando cada tramo:

$$
s=1\cdot\mathbf 1_{[0,1)}+3\cdot\mathbf 1_{[1,2]}+2\cdot\mathbf 1_{(2,3]}+0\cdot\mathbf 1_{(-\infty,0)\cup(3,\infty)} .
$$

Los valores distintos son $0,1,2,3$, y los conjuntos forman una partición de $\mathbb R$.

**Ejemplo 5.25** (simple no es lo mismo que escalonada). Una **función escalonada** (*step function*) es una combinación de indicadoras de **intervalos**, como las que usa la integral de Riemann. Toda escalonada es simple, pero no al revés: $\mathbf 1_{\mathbb Q\cap[0,1]}$ es simple (dos valores, y $\mathbb Q$ es un boreliano) y no es escalonada; ni siquiera es integrable Riemann. En cambio, $f(x)=x$ en $[0,1]$ es medible pero no es simple: toma infinitos valores.

### Aproximar por funciones simples: cortar el eje vertical

El resultado más importante del capítulo dice que toda función medible no negativa es el límite de una escalera creciente de funciones simples. La construcción es explícita: en el paso $n$ se corta el eje vertical en escalones de altura $2^{-n}$ hasta la altura $n$, y en cada punto se redondea $f(x)$ hacia abajo al escalón más cercano.

$$
\varphi_n=\min\big(n,\ 2^{-n}\lfloor 2^n f\rfloor\big)\tag{5.2}
$$

Escrita como suma de indicadoras,

$$
\varphi_n=\sum_{k=0}^{n2^n-1}\frac{k}{2^n}\,\mathbf 1_{A_{n,k}}+n\,\mathbf 1_{\{f\ge n\}},
$$

donde

$$
A_{n,k}=\Big\{\frac{k}{2^n}\le f<\frac{k+1}{2^n}\Big\},\qquad k=0,1,\dots,n2^n-1.
$$

Aquí $\lfloor t\rfloor$ es la **parte entera** (*floor*) de $t$, el mayor entero que no supera a $t$. Los conjuntos $A_{n,k}$ son preimágenes de intervalos semiabiertos, así que cada $\varphi_n$ es simple.

> **Laboratorio interactivo: Aproximación por funciones simples: la escalera diádica**
>
> Mueve el paso $n$ y mira la escalera $\varphi_n$ bajo la curva. Las marcas del eje vertical son los niveles $k/2^n$; la franja roja es uno de esos escalones y su preimagen, pintada sobre el eje $x$, es el conjunto $A_{n,k}$, que puede tener varios pedazos. Prueba la función que oscila y el pico no acotado, y compara con Riemann.
>
> Se usa en la página: https://aaramirez.github.io/medida/05-funciones-medibles.html#05-lab-2

**Teorema 5.26** (aproximación por funciones simples). Sea $f:\Omega\to[0,+\infty]$ una función $\mathcal F$-medible. Las funciones simples $\varphi_n$ de [(5.2)](https://aaramirez.github.io/medida/05-funciones-medibles.html#eq:diadica) cumplen:

1. $0\le\varphi_1\le\varphi_2\le\cdots\le f$;
2. $\varphi_n(x)\to f(x)$ para todo $x\in\Omega$, también donde $f(x)=+\infty$;
3. en todo conjunto donde $f$ es acotada, la convergencia es uniforme: si $f\le M$ en $E$ y $n>M$, entonces $0\le f-\varphi_n\le 2^{-n}$ en $E$.

En resumen, existe una sucesión de funciones simples no negativas con $\varphi_n\uparrow f$.

**Demostración · [Teorema 5.26](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-aprox-simples).** **Idea:** redondear hacia abajo nunca se pasa de $f$; afinar la cuadrícula de $2^{-n}$ a $2^{-n-1}$ solo puede subir el redondeo; y el error es a lo sumo el alto de un escalón.

*Son simples.* $\varphi_n$ toma los valores $k/2^n$ con $0\le k\le n2^n$, y cada conjunto $\{\varphi_n=k/2^n\}$ es $A_{n,k}$ o $\{f\ge n\}$, preimágenes de borelianos por $f$.

*Están debajo de $f$.* Si $x\in A_{n,k}$, entonces $\varphi_n(x)=k/2^n\le f(x)$. Si $f(x)\ge n$, $\varphi_n(x)=n\le f(x)$.

*Crecen.* Sea $x\in A_{n,k}$, es decir, $\frac{2k}{2^{n+1}}\le f(x)<\frac{2k+2}{2^{n+1}}$. Entonces $x$ está en $A_{n+1,2k}$ o en $A_{n+1,2k+1}$ (no llega al tope $n+1$, porque $f(x)<\frac{k+1}{2^n}\le n$), así que $\varphi_{n+1}(x)$ vale $\frac{2k}{2^{n+1}}$ o $\frac{2k+1}{2^{n+1}}$, y en los dos casos es mayor o igual que $\frac{k}{2^n}=\varphi_n(x)$. Si $f(x)\ge n$, entonces $2^{n+1}f(x)\ge n2^{n+1}$, y $\varphi_{n+1}(x)=\min\big(n+1,\lfloor 2^{n+1}f(x)\rfloor/2^{n+1}\big)\ge n=\varphi_n(x)$.

*Convergen.* Si $f(x)=+\infty$, $\varphi_n(x)=n\to+\infty$. Si $f(x)<\infty$, para todo $n>f(x)$ el punto $x$ está en algún $A_{n,k}$, y entonces $0\le f(x)-\varphi_n(x)<2^{-n}$. Si $f\le M$ en $E$, la misma cota vale a la vez para todos los $x\in E$ en cuanto $n>M$: la convergencia es uniforme en $E$.

∎

**Corolario 5.27** (funciones con signo). Si $f:\Omega\to\mathbb R$ es $\mathcal F$-medible, existe una sucesión de funciones simples $s_n$ con $|s_n|\le|f|$ y $s_n(x)\to f(x)$ para todo $x$. Si $f$ es acotada, la convergencia es uniforme.

**Demostración · [Corolario 5.27](https://aaramirez.github.io/medida/05-funciones-medibles.html#cor-aprox-general).** **Idea:** aproximar por separado la parte positiva y la negativa.

Aplica el teorema a $f^+$ y a $f^-$, que son medibles y no negativas, y obtén $\varphi_n\uparrow f^+$ y $\psi_n\uparrow f^-$. Sea $s_n=\varphi_n-\psi_n$. En cada punto una de las dos partes es cero, así que una de las dos aproximaciones también lo es, y $|s_n|=\varphi_n+\psi_n\le f^++f^-=|f|$. Además $s_n\to f^+-f^-=f$. Si $|f|\le M$, las dos convergencias son uniformes por el punto 3 del teorema.

∎

**Ejemplo 5.28** (la escalera de f(x) = x). En $[0,1]$, con $f(x)=x$ y $n=2$, los escalones miden $\tfrac14$ y el tope $2$ no se alcanza:

$$
\varphi_2=0\cdot\mathbf 1_{[0,\frac14)}+\tfrac14\,\mathbf 1_{[\frac14,\frac12)}+\tfrac12\,\mathbf 1_{[\frac12,\frac34)}+\tfrac34\,\mathbf 1_{[\frac34,1)}+1\cdot\mathbf 1_{\{1\}} .
$$

El área bajo la escalera es $\tfrac14\big(0+\tfrac14+\tfrac12+\tfrac34\big)=\tfrac38$, y el área bajo $f$ es $\tfrac12$. En general, el área bajo $\varphi_n$ es $\tfrac12-2^{-n-1}$, que crece hacia $\tfrac12$ (ejercicio).

**Observación 5.29**. ¿Por qué cortar el eje vertical y no el horizontal? Porque la cuadrícula vertical $\{k/2^n\}$ es la misma para cualquier función, por mal que se porte en el eje horizontal. La función que oscila en el segundo laboratorio cambia de valor sin parar cerca de $0$; Riemann necesita pedazos horizontales cada vez más finos para seguirla, y la escalera de Lebesgue no: el conjunto $A_{n,k}$ simplemente queda partido en muchos pedazos, y eso no le importa a la medida. Lebesgue lo explicaba con un comerciante que cuenta el dinero del día: en lugar de sumar las monedas en el orden en que llegaron (Riemann), las agrupa por valor y multiplica cada valor por la cantidad de monedas.

## Igualdad casi en todas partes

En un espacio de medida, lo que pasa en un conjunto nulo no se ve. Dos funciones que difieren solo en un conjunto de medida cero tendrán la misma integral (capítulo 6). Recuerda que una propiedad vale **casi en todas partes** si falla solo dentro de un conjunto nulo ([Definición 3.34](https://aaramirez.github.io/medida/03-medidas.html.html#def-ctp)).

**Definición 5.30** (funciones iguales casi en todas partes). En un espacio de medida $(\Omega,\mathcal F,\mu)$, dos funciones $f$ y $g$ son **iguales casi en todas partes**, y se escribe $f=g$ c.t.p. o $f=g$ $\mu$-c.t.p., si existe $N\in\mathcal F$ con $\mu(N)=0$ y $f(x)=g(x)$ para todo $x\notin N$.

**Ejemplo 5.31**. Con la medida de Lebesgue, $\mathbf 1_{\mathbb Q}=0$ c.t.p., porque $\mathbb Q$ es numerable y mide cero ([Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-numerable)). La función $g(x)=x^2$ si $x\notin\mathbb Q$ y $g(x)=7$ si $x\in\mathbb Q$ es igual a $x^2$ c.t.p. Contraejemplo: $\mathbf 1_{[0,1]}$ y $\mathbf 1_{(0,1)}$ son iguales c.t.p., pero $\mathbf 1_{[0,1]}$ y $\mathbf 1_{[0,2]}$ no, porque difieren en $(1,2]$, que mide $1$.

**Proposición 5.32** (cambiar una función en un conjunto nulo). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida **completo** ([Definición 3.36](https://aaramirez.github.io/medida/03-medidas.html.html#def-completa)). Si $f$ es $\mathcal F$-medible y $g=f$ c.t.p., entonces $g$ es $\mathcal F$-medible. En particular, esto vale para funciones medibles Lebesgue.

**Demostración · [Proposición 5.32](https://aaramirez.github.io/medida/05-funciones-medibles.html#prop-ctp-medible).** **Idea:** fuera del conjunto nulo, $g$ es $f$; dentro, cualquier cosa es medible por la completitud.

Sea $N\in\mathcal F$ nulo con $f=g$ fuera de $N$. Para cada $a$,

$$
\{g>a\}=\big(\{f>a\}\cap N^c\big)\cup\big(\{g>a\}\cap N\big).
$$

El primer conjunto está en $\mathcal F$. El segundo es un subconjunto de $N$, que mide cero; como el espacio es completo, también está en $\mathcal F$. La medida de Lebesgue es completa (capítulo 4), así que el resultado vale para $\mathcal L$.

∎

**Ejemplo 5.33** (contraejemplo: sin completitud falla). Con los borelianos y la medida de Lebesgue restringida a ellos, el espacio no es completo. El conjunto $A\subseteq C$ de la observación sobre la composición no es boreliano, y $\mathbf 1_A=0$ c.t.p. porque $A$ está dentro del conjunto de Cantor, que mide cero. La función $0$ es de Borel, y $\mathbf 1_A$, que es igual a ella c.t.p., no lo es.

## Egorov y Lusin: casi uniforme y casi continua

Dos teoremas dicen que las funciones medibles se portan «casi» tan bien como las continuas. Los enunciamos aquí con su idea; la convergencia casi uniforme se estudia en el capítulo 8, junto con las otras formas de convergencia.

El primero es sobre sucesiones. En el tercer laboratorio, la «joroba que huye» $f_n(x)=nx\,e^{1-nx}$ converge a $0$ en cada punto de $[0,1]$, pero su máximo vale $1$ para todo $n$: la convergencia no es **uniforme** (*uniform convergence*). Sin embargo, si quitamos un intervalito $[0,\delta)$, en el resto sí lo es. Eso pasa siempre.

**Teorema 5.34** (Egorov). Sea $(\Omega,\mathcal F,\mu)$ un espacio de medida con $\mu(\Omega)<\infty$, y sean $f_n,f$ funciones medibles con valores reales tales que $f_n\to f$ c.t.p. Para todo $\varepsilon>0$ existe $E\in\mathcal F$ con $\mu(\Omega\setminus E)<\varepsilon$ tal que $f_n\to f$ uniformemente en $E$.

**Demostración · [Teorema 5.34](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-egorov-adelanto).** **Idea:** para cada precisión $1/m$, los puntos «todavía malos después de $n$» forman conjuntos que decrecen hacia un conjunto nulo; con medida finita, su medida tiende a cero, y se quita un pedazo chico para cada $m$.

Para $m,n\ge1$ sea $B_{m,n}=\bigcup_{k\ge n}\{|f_k-f|\ge\tfrac1m\}$, que es medible. Al crecer $n$, $B_{m,n}$ decrece, y un punto que está en todos los $B_{m,n}$ es un punto donde $f_k(x)$ se aleja de $f(x)$ al menos $\tfrac1m$ infinitas veces: no converge. Por lo tanto $\mu\big(\bigcap_nB_{m,n}\big)=0$, y como $\mu(\Omega)<\infty$, la continuidad por arriba ([Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida)) da $\mu(B_{m,n})\to0$. Elige $n_m$ con $\mu(B_{m,n_m})<\varepsilon/2^m$ y sea $E=\Omega\setminus\bigcup_mB_{m,n_m}$. Entonces $\mu(\Omega\setminus E)<\varepsilon$, y en $E$ se cumple $|f_k-f|<\tfrac1m$ para todo $k\ge n_m$, con el mismo $n_m$ para todos los puntos: eso es convergencia uniforme. El capítulo 8 vuelve sobre este teorema.

∎

**Ejemplo 5.35** (contraejemplo: sin medida finita falla). En $\mathbb R$ con la medida de Lebesgue, $f_n=\mathbf 1_{[n,n+1]}$ converge a $0$ en todo punto. Si $\lambda(\mathbb R\setminus E)<1$, el conjunto $E$ tiene puntos en cada $[n,n+1]$, así que $\sup_E f_n=1$ para todo $n$: no hay convergencia uniforme en ningún $E$ así. La masa no desaparece, se va al infinito.

El segundo teorema compara funciones medibles con funciones continuas.

**Teorema 5.36** (Lusin). Sea $f:[a,b]\to\mathbb R$ medible Lebesgue. Para todo $\varepsilon>0$ existe un compacto $K\subseteq[a,b]$ con $\lambda([a,b]\setminus K)<\varepsilon$ tal que la restricción $f|_K$ es continua.

**Demostración · [Teorema 5.36](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-lusin-adelanto).** **Idea:** para una indicadora $\mathbf 1_A$, la regularidad de la medida de Lebesgue da compactos $K_1\subseteq A$ y $K_2\subseteq A^c$ que dejan fuera muy poca medida; en $K_1\cup K_2$, dos compactos disjuntos, la indicadora es continua. Lo mismo se hace con los finitos conjuntos de una función simple. Para una $f$ cualquiera, se aproxima por funciones simples (corolario anterior), se aplica Egorov para tener convergencia uniforme fuera de un conjunto chico, y se usa que un límite uniforme de funciones continuas es continuo.

Para la indicadora: por el [Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-regularidad) hay cerrados $K_1\subseteq A$ y $K_2\subseteq[a,b]\setminus A$ con $\lambda(A\setminus K_1)<\varepsilon/2$ y $\lambda(([a,b]\setminus A)\setminus K_2)<\varepsilon/2$; son compactos porque están dentro de $[a,b]$. En $K=K_1\cup K_2$, la indicadora vale $1$ en $K_1$ y $0$ en $K_2$, y cada punto de $K_1$ tiene un entorno que no toca a $K_2$ (están a distancia positiva), así que $\mathbf 1_A|_K$ es continua. Los demás pasos siguen el esquema de la idea.

∎

**Ejemplo 5.37** (Lusin con la función de Dirichlet). $\mathbf 1_{\mathbb Q}$ no es continua en ningún punto de $[0,1]$. Tapa los racionales de $[0,1]$ con intervalos abiertos de largo total menor que $\varepsilon$ (como en la [Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-numerable)) y sea $K$ lo que queda de $[0,1]$: es un compacto con $\lambda([0,1]\setminus K)<\varepsilon$, sin racionales, y en él la función vale siempre $0$. La **restricción** a $K$ es continua, aunque la función original no sea continua en ningún punto de $K$. Lusin habla de la restricción, no de la función.

## Ejemplos resueltos

**Ejemplo 5.38** (medible respecto de la información). Se lanzan dos monedas: $\Omega=\{CC,CS,SC,SS\}$. La información de la primera moneda es $\mathcal F_1=\{\varnothing,\{CC,CS\},\{SC,SS\},\Omega\}$. Sea $Y=1$ si la primera es cara y $0$ si no, y sea $X$ el número de caras.

- $\{Y>\tfrac12\}=\{CC,CS\}\in\mathcal F_1$, y para los demás niveles el conjunto es $\varnothing$ u $\Omega$: $Y$ es $\mathcal F_1$-medible.
- $\{X>1{,}5\}=\{CC\}\notin\mathcal F_1$: $X$ no es $\mathcal F_1$-medible. Con solo mirar la primera moneda no se sabe cuántas caras salieron.

Con toda la información, $\mathcal P(\Omega)$, las dos son medibles. Medible respecto de $\mathcal F$ quiere decir «se puede calcular con lo que $\mathcal F$ sabe».

**Ejemplo 5.39** (la escalera de x² en un punto). Sea $f(x)=x^2$ en $[0,2]$ y $x=1{,}3$, de modo que $f(x)=1{,}69$. Con [(5.2)](https://aaramirez.github.io/medida/05-funciones-medibles.html#eq:diadica):

- $n=1$: el tope es $1$ y $f(x)\ge1$, así que $\varphi_1(x)=1$.
- $n=2$: $\lfloor 4\cdot1{,}69\rfloor/4=\lfloor 6{,}76\rfloor/4=1{,}5$, por debajo del tope $2$: $\varphi_2(x)=1{,}5$.
- $n=3$: $\lfloor 8\cdot1{,}69\rfloor/8=13/8=1{,}625$.
- $n=4$: $\lfloor 16\cdot1{,}69\rfloor/16=27/16=1{,}6875$.

Los valores suben y el error $1{,}69-\varphi_n(x)$ es menor que $2^{-n}$ desde $n=2$, cuando el tope $n$ ya supera a $f(x)$.

**Ejemplo 5.40** (una función monótona con infinitos saltos). Sea $f(x)=\sum_{q_k<x}2^{-k}$, donde $q_1,q_2,\dots$ es una lista de los racionales. Es creciente y salta en cada racional, así que es discontinua en un conjunto denso. Aun así, para cada $a$ el conjunto $\{f>a\}$ es una semirrecta (porque $f$ crece: si $f(x)>a$ e $y>x$, entonces $f(y)>a$), y las semirrectas son borelianos. $f$ es de Borel.

### Práctica (en el navegador): La escalera diádica en Desmos

Desmos es una calculadora gráfica gratuita que no pide registro. Ábrela en https://www.desmos.com/calculator y escribe estas líneas, una por renglón. Desmos ofrece un deslizador para `n` y otro para `a`: ajusta el de `n` para que vaya de 1 a 8 con paso 1.

```
f(x)=1.5+sin(3x)
n=1
d=2^n
g(x)=min(n,floor(d*f(x))/d)
a=2
0<y<0.15{f(x)>a}
```

La última línea pinta sobre el eje $x$ el conjunto $\{f>a\}$. Mueve `n` de 1 a 8, después mueve `a`, y por último cambia `f(x)` por `4x^2` o por `1/x`.

**Qué observar:** la gráfica de `g` es una escalera que siempre queda debajo de `f` y que sube al aumentar `n`; donde `f` supera el tope `n`, la escalera se queda plana a la altura `n`. Al mover `a`, la franja del eje $x$ se parte en pedazos que crecen o se achican: es la preimagen de $(a,\infty)$.

## En la práctica

> **En la práctica.** **Una variable aleatoria es una función medible.** En un espacio de probabilidad $(\Omega,\mathcal F,P)$, una **variable aleatoria** (*random variable*) es una función $X:\Omega\to\mathbb R$ que es $\mathcal F$-medible. La exigencia no es un tecnicismo: para escribir $P(X>a)$ o la función de distribución $F_X(a)=P(X\le a)$, los conjuntos $\{X>a\}$ y $\{X\le a\}$ tienen que estar en $\mathcal F$. Las operaciones de este capítulo dicen que $X+Y$, $XY$, $\max(X,Y)$, el pago de una opción $\max(S_T-K,0)$ o el promedio $\tfrac1n\sum X_i$ son variables aleatorias, y el teorema de los límites dice que el límite de un promedio, cuando existe, también lo es. La **σ-álgebra generada** $\sigma(X)=\{X^{-1}(B): B\in\mathcal B(\mathbb R)\}$ es la información que da conocer $X$.
>
> **Histogramas y cuantización.** Un **histograma** (*histogram*) con cajas $[k h,(k+1)h)$ cuenta, para cada caja, la medida de su preimagen $X^{-1}([kh,(k+1)h))$: es la misma cuenta que la escalera diádica. La **cuantización** (*quantization*) de una señal o de los pesos de una red neuronal a $b$ bits reemplaza cada valor por uno de $2^b$ niveles fijos; es una función simple construida cortando el eje vertical, y el error máximo es el alto de un escalón (la mitad, si se redondea al más cercano en vez de truncar). Cuando un modelo se cuantiza a 8 bits para ejecutarse en un teléfono, está usando el teorema de aproximación con una cuadrícula fija.

### Práctica (en el navegador): Cuantizar y contar preimágenes con Python

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro. Borra el ejemplo, pega este programa y presiona «Run».

```
import math, random

def f(x):
    return 1.5 + math.sin(3 * x)

def phi(v, n):
    return min(n, math.floor(v * 2**n) / 2**n)

xs = [(i + 0.5) / 10000 for i in range(10000)]
print("n  valores  error_max  area_escalera")
for n in range(1, 9):
    vals = [phi(f(x), n) for x in xs]
    err = max(f(x) - v for x, v in zip(xs, vals))
    print(n, len(set(vals)), round(err, 5), round(sum(vals) / len(xs), 5))
print("area bajo f:", round(1.5 + (1 - math.cos(3)) / 3, 5))

random.seed(7)
X = [random.gauss(0, 1) for _ in range(20000)]
h = 0.5
for k in range(-6, 6):
    caja = sum(1 for v in X if k * h <= v < (k + 1) * h) / len(X)
    print(f"[{k*h:5.1f},{(k+1)*h:5.1f})  {caja:.4f}  " + "#" * round(caja * 200))
```

**Qué observar:** en la primera tabla, desde `n = 3` (cuando el tope `n` ya supera el valor más alto de `f`, que es 2,5) el error máximo baja a la mitad cada vez que `n` sube en uno, y el área bajo la escalera crece hacia el área bajo `f`, que es $2{,}16333$. En el histograma, cada número es la proporción de muestras que caen en la caja, es decir, la medida empírica de la preimagen de ese intervalo; las dos cajas que rodean al $0$ tienen cerca de $0{,}19$ cada una, como predice la distribución normal.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Sea $f$ una función $\mathcal F$-medible con valores reales. Demuestra que $\{f=a\}\in\mathcal F$ para todo $a\in\mathbb R$ y que $\{a<f\le b\}\in\mathcal F$. ¿El recíproco vale? Es decir, si $\{f=a\}\in\mathcal F$ para todo $a$, ¿es $f$ medible?

**Pista.** Escribe los conjuntos con semirrectas. Para el recíproco, piensa en una función inyectiva en $[0,1]$ con un conjunto no medible escondido.

**Solución.** $\{f=a\}=\{f\ge a\}\cap\{f\le a\}$ y $\{a<f\le b\}=\{f>a\}\cap\{f\le b\}$, intersecciones de conjuntos de $\mathcal F$. El recíproco es falso: sea $V\subseteq[0,1]$ el conjunto de Vitali y $f(x)=x$ si $x\in V$, $f(x)=-x$ si $x\notin V$, en $[0,1]$. Cada $\{f=a\}$ tiene a lo sumo un punto, así que es medible, pero $\{f>0\}=V\setminus\{0\}$ no es medible Lebesgue.

**Ejercicio 5.2** ★☆☆. Sea $\Omega=\{a,b,c,d\}$ con $\mathcal F=\sigma(\{\{a,b\}\})=\{\varnothing,\{a,b\},\{c,d\},\Omega\}$. Describe todas las funciones $f:\Omega\to\mathbb R$ que son $\mathcal F$-medibles. ¿Es medible $f=\mathbf 1_{\{a\}}$?

**Pista.** Una función es medible si cada conjunto $\{f=c\}$ es unión de átomos.

**Solución.** $f$ es $\mathcal F$-medible si y solo si $f(a)=f(b)$ y $f(c)=f(d)$. Si $f(a)\neq f(b)$, el conjunto $\{f=f(a)\}$ contiene a $a$ y no a $b$, y ningún conjunto de $\mathcal F$ hace eso; si $f(a)=f(b)$ y $f(c)=f(d)$, toda preimagen es una unión de $\{a,b\}$ y $\{c,d\}$. Por lo tanto $\mathbf 1_{\{a\}}$ no es medible: $\{a\}\notin\mathcal F$.

**Ejercicio 5.3** ★☆☆. Escribe en forma canónica la función simple $s=2\cdot\mathbf 1_{[0,3]}-\mathbf 1_{[1,2]}+\mathbf 1_{(2,4]}$ en $\mathbb R$ y calcula $\lambda(\{s\ge2\})$.

**Pista.** Marca en la recta los puntos $0,1,2,3,4$ y calcula $s$ en cada tramo y en cada extremo.

**Solución.** Tramo por tramo: en $[0,1)$ vale $2$; en $[1,2]$ vale $2-1=1$; en $(2,3]$ vale $2+1=3$; en $(3,4]$ vale $1$; fuera de $[0,4]$ vale $0$. La forma canónica es

$$
s=0\cdot\mathbf 1_{(-\infty,0)\cup(4,\infty)}+1\cdot\mathbf 1_{[1,2]\cup(3,4]}+2\cdot\mathbf 1_{[0,1)}+3\cdot\mathbf 1_{(2,3]} .
$$

$\{s\ge2\}=[0,1)\cup(2,3]$, que mide $2$.

**Ejercicio 5.4** ★★☆. Demuestra que toda función monótona $f:\mathbb R\to\mathbb R$ es de Borel.

**Pista.** Si $f$ es creciente y $f(x)>a$, ¿qué pasa con los $y>x$? ¿Qué forma tiene entonces $\{f>a\}$?

**Solución.** Supón $f$ creciente (si es decreciente, $-f$ es creciente y $f=-(-f)$). Si $x\in\{f>a\}$ e $y>x$, entonces $f(y)\ge f(x)>a$, así que $y\in\{f>a\}$. Un conjunto con esa propiedad es vacío, toda la recta o una semirrecta $(c,\infty)$ o $[c,\infty)$ con $c=\inf\{f>a\}$. En todos los casos es un boreliano, y el [Corolario 5.6](https://aaramirez.github.io/medida/05-funciones-medibles.html#cor-criterio-semirrectas) concluye.

**Ejercicio 5.5** ★★☆. Demuestra que $f$ es $\mathcal F$-medible si y solo si $f^+$ y $f^-$ lo son. Después muestra con un ejemplo que $|f|$ medible no implica $f$ medible.

**Pista.** Una dirección es el [Teorema 5.14](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-operaciones-medibles). Para la otra, $f=f^+-f^-$. Para el ejemplo, mira el [Ejemplo 5.11](https://aaramirez.github.io/medida/05-funciones-medibles.html#ej-no-lebesgue).

**Solución.** Si $f$ es medible, $f^+=\max(f,0)$ y $f^-=\max(-f,0)$ lo son por el teorema de las operaciones. Si $f^+$ y $f^-$ son medibles, $f=f^+-f^-$ es una diferencia de medibles con valores reales, y es medible. Para el ejemplo, $f=\mathbf 1_V-\mathbf 1_{V^c}$ con $V$ el conjunto de Vitali: $|f|\equiv1$ es medible, pero $\{f>0\}=V$ no lo es. Aquí $f^+=\mathbf 1_V$, que no es medible, de acuerdo con la primera parte.

**Ejercicio 5.6** ★★☆. Para $f(x)=x$ en $[0,1]$, calcula el área bajo la escalera $\varphi_n$ de [(5.2)](https://aaramirez.github.io/medida/05-funciones-medibles.html#eq:diadica), es decir, $\sum_k \tfrac{k}{2^n}\,\lambda(A_{n,k})$, y el error máximo $\sup_{x\in[0,1]}\big(f(x)-\varphi_n(x)\big)$. ¿Se alcanza ese supremo?

**Pista.** Para $n\ge1$ el tope $n$ no corta nada, salvo en el punto $x=1$. Los $A_{n,k}$ son los intervalos $[k/2^n,(k+1)/2^n)$.

**Solución.** Para $n\ge1$, $A_{n,k}=[k2^{-n},(k+1)2^{-n})$ con $0\le k\le 2^n-1$, más el punto $\{1\}$, donde $\varphi_n=1$ y que mide cero. El área es

$$
\sum_{k=0}^{2^n-1}\frac{k}{2^n}\cdot\frac1{2^n}=\frac{1}{4^n}\cdot\frac{(2^n-1)2^n}{2}=\frac12-\frac{1}{2^{n+1}},
$$

que crece hacia $\tfrac12$. En cada $A_{n,k}$, $f-\varphi_n=x-k2^{-n}$ recorre $[0,2^{-n})$: el supremo es $2^{-n}$ y no se alcanza.

**Ejercicio 5.7** ★★☆. Sea $(f_n)$ una sucesión de funciones $\mathcal F$-medibles con valores reales. Demuestra que el conjunto donde $(f_n(x))$ converge a un número **real** es

$$
\bigcap_{m\ge1}\ \bigcup_{N\ge1}\ \bigcap_{j,k\ge N}\Big\{|f_j-f_k|<\tfrac1m\Big\},
$$

y concluye que está en $\mathcal F$.

**Pista.** En $\mathbb R$, una sucesión converge si y solo si es de Cauchy. Traduce «para todo $m$, existe $N$, para todos $j,k\ge N$» en intersecciones y uniones.

**Solución.** $(f_n(x))$ converge en $\mathbb R$ si y solo si es de Cauchy: para todo $m$ existe $N$ tal que para todos $j,k\ge N$, $|f_j(x)-f_k(x)|<\tfrac1m$. «Para todo» es una intersección y «existe» es una unión, lo que da la fórmula. Cada $|f_j-f_k|$ es medible por el [Teorema 5.14](https://aaramirez.github.io/medida/05-funciones-medibles.html#teo-operaciones-medibles), así que cada $\{|f_j-f_k|<\tfrac1m\}$ está en $\mathcal F$, y las operaciones son todas numerables.

**Ejercicio 5.8** ★★★. Sea $f_n(x)=x^n$ en $[0,1]$ con la medida de Lebesgue. Para $\varepsilon\in(0,1)$, encuentra explícitamente un conjunto $E$ con $\lambda([0,1]\setminus E)\le\varepsilon$ donde $f_n\to\mathbf 1_{\{1\}}$ uniformemente. ¿Se puede tomar $\varepsilon=0$?

**Pista.** El problema está cerca de $x=1$. En $[0,1-\varepsilon]$, ¿cuánto vale $\sup x^n$?

**Solución.** Toma $E=[0,1-\varepsilon]$. Ahí el límite es $0$ y $\sup_{x\in E}|x^n-0|=(1-\varepsilon)^n\to0$: la convergencia es uniforme, y $\lambda([0,1]\setminus E)=\varepsilon$. No se puede tomar $\varepsilon=0$: si $\lambda([0,1]\setminus E)=0$, el conjunto $E$ es denso cerca de $1$, y para cada $n$ hay puntos $x\in E\cap(0,1)$ con $x^n>\tfrac12$, así que $\sup_{E}|f_n-\mathbf 1_{\{1\}}|\ge\tfrac12$. Egorov da convergencia uniforme fuera de un conjunto **chico**, no fuera de un conjunto **nulo**.

**Ejercicio 5.9** ★★★. Sea $s=\sum_{k=1}^m c_k\mathbf 1_{A_k}$ y $t=\sum_{j=1}^p d_j\mathbf 1_{B_j}$ dos funciones simples en forma canónica. Demuestra que $s+t$, $st$ y $\max(s,t)$ son simples, describiendo una partición de $\Omega$ donde las tres son constantes. ¿Cuántos valores distintos pueden tomar, como máximo?

**Pista.** Mira los conjuntos $A_k\cap B_j$.

**Solución.** Los conjuntos $A_k\cap B_j$, para $1\le k\le m$ y $1\le j\le p$, están en $\mathcal F$, son disjuntos y cubren $\Omega$ (algunos pueden ser vacíos). En $A_k\cap B_j$, $s+t=c_k+d_j$, $st=c_kd_j$ y $\max(s,t)=\max(c_k,d_j)$. Así

$$
s+t=\sum_{k,j}(c_k+d_j)\,\mathbf 1_{A_k\cap B_j},
$$

y lo mismo con las otras dos: son simples. Cada una toma a lo sumo $mp$ valores distintos.

## Con la IA

### Prompt para la IA: ¿Es medible? Practícalo conmigo

```
Dame cinco funciones de la recta en la recta, de dificultad creciente (continuas, con saltos, definidas con racionales, una con valores infinitos y una definida a partir de un conjunto no medible). Para cada una pídeme que diga si es medible Borel, medible Lebesgue o ninguna de las dos, y que lo justifique describiendo el conjunto {f > a}. No me des la respuesta hasta que yo conteste, y después corrige mi justificación.
```

### Prompt para la IA: Revisa mi construcción diádica

```
Voy a escribir la demostración de que la sucesión φ_n(x) = mín(n, ⌊2ⁿ f(x)⌋ / 2ⁿ) es creciente y converge a f para toda f medible no negativa, incluso cuando f vale infinito. Revisa cada paso, sobre todo el caso en que f(x) supera el tope n, y señala cualquier desigualdad mal justificada sin darme la demostración completa.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el lema de Doob–Dynkin sobre una variable $Y$ que es medible respecto de $\sigma(X)$, y por qué se usa para definir la esperanza condicional?
   Pista: la respuesta tiene la forma $Y=h(X)$.
2. ¿Por qué todo conjunto de medida de Lebesgue positiva contiene un subconjunto no medible? La observación sobre la composición lo usa sin probarlo.
3. ¿Qué dice el criterio de Lebesgue para que una función acotada sea integrable Riemann, y qué tiene que ver con los conjuntos de medida cero?
4. ¿Cómo se cuantizan a 8 bits (int8) los pesos de una red neuronal, y por qué se usan una escala y un «punto cero» en lugar de la cuadrícula fija $k/2^n$?
5. ¿Qué es una función medible entre espacios topológicos generales y qué es una función de Baire?
   Pista: busca las clases de Baire de las funciones.

## Pruébate

### Pruébate

- **¿Qué hay que comprobar, como mínimo, para saber que $f:\Omega\to\mathbb R$ es $\mathcal F$-medible?**
  Respuesta: Que $\{f>a\}\in\mathcal F$ para todo $a$ real (o para todo racional), o cualquiera de las variantes con $\ge$, $<$ o $\le$.
- **¿Es medible un límite puntual de funciones continuas? ¿Es continuo?**
  Respuesta: Siempre es medible (de Borel), pero puede no ser continuo: $x^n$ en $[0,1]$ converge a $\mathbf 1_{\{1\}}$.
- **¿Cuántos valores puede tomar la función $\varphi_3$ de la construcción diádica?**
  Respuesta: A lo sumo $3\cdot2^3+1=25$: los múltiplos de $1/8$ entre $0$ y $3$.
- **¿Por qué el supremo de una familia no numerable de funciones medibles puede no ser medible?**
  Respuesta: Porque $\{\sup_t f_t>a\}=\bigcup_t\{f_t>a\}$ es una unión no numerable, y la σ-álgebra solo garantiza uniones numerables.
- **Si $g=f$ c.t.p. y $f$ es medible Lebesgue, ¿es $g$ medible Lebesgue? ¿Y si cambio Lebesgue por Borel?**
  Respuesta: Con Lebesgue sí, por la completitud. Con Borel no siempre: $\mathbf 1_A$ con $A$ un subconjunto no boreliano del conjunto de Cantor es igual a $0$ c.t.p. y no es de Borel.
- **¿En qué se diferencia una función simple de una función escalonada?**
  Respuesta: La escalonada usa indicadoras de intervalos; la simple, de conjuntos medibles cualesquiera. $\mathbf 1_{\mathbb Q}$ es simple y no es escalonada.

---

# La integral de Lebesgue

*Riemann corta el eje horizontal en pedacitos y suma columnas. Lebesgue corta el eje vertical: agrupa los puntos donde la función vale lo mismo y pregunta cuánto miden. Con ese cambio de mirada se integra con cualquier medida, se calculan esperanzas y se integran funciones que Riemann no puede.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.

## La idea: cortar el eje vertical

Ya sabes integrar con Riemann: partes el intervalo $[a,b]$ en pedacitos, levantas sobre cada pedacito una columna tan alta como la función y sumas las áreas. Funciona muy bien con funciones continuas, pero tiene dos limitaciones:

- **Necesita un intervalo.** Las columnas tienen «ancho», así que la integral solo tiene sentido en la recta (o en rectángulos del plano). ¿Cómo integras con respecto a una probabilidad en un espacio de resultados abstracto, o con la medida de conteo?
- **Necesita que la función no salte demasiado.** La indicadora de los racionales $\mathbf 1_{\mathbb Q}$ en $[0,1]$ vale $1$ en un conjunto que mide cero (capítulo 4). Uno esperaría que su integral fuera $0$, pero Riemann no puede calcularla: en cada columna hay racionales y también irracionales, y la altura de la columna queda indecisa.

La propuesta de Henri Lebesgue (1902) fue **cortar el otro eje**. En lugar de partir el dominio en pedacitos, parte los valores: para cada altura $y$ mira el conjunto de puntos donde la función vale al menos $y$, mídelo con la medida que tengas y suma.

> **Imagínalo así.** Un cajero tiene que contar el dinero de una bolsa de monedas. Puede hacerlo **a la Riemann**: saca las monedas una por una, en el orden en que salen, y va sumando: $25 + 5 + 10 + 25 + 1 + \dots$ O puede hacerlo **a la Lebesgue**: primero separa las monedas por denominación, cuenta cuántas hay de cada una y multiplica: «hay $12$ de $25$, $30$ de $10$, $7$ de $5$…». El resultado es el mismo, pero el segundo método no depende del orden en que salieron las monedas y funciona aunque las monedas estén revueltas de la peor manera. Lebesgue explicaba su integral con una comparación parecida.

En el lenguaje de la analogía, las «denominaciones» son los valores de la función y «cuántas monedas hay de cada una» es la medida del conjunto donde la función toma ese valor. Para la indicadora de los racionales la cuenta es inmediata: hay un solo valor distinto de cero, el $1$, y el conjunto donde se toma mide $0$. La integral es $1\cdot0=0$, sin discusión.

> **Laboratorio interactivo: Riemann contra Lebesgue: la misma función, dos maneras de rebanar**
>
> Elige una función y la finura $n$. Arriba, Riemann parte $[0,4]$ en $n$ columnas y usa la altura mínima de cada una. Abajo, Lebesgue parte las alturas en $n$ capas de grosor $\Delta$: cada capa cubre el conjunto donde $f\ge k\Delta$, sea cual sea su forma. Mueve «nivel k» para ver uno de esos conjuntos marcado en verde sobre el eje y cuánto mide.
>
> Se usa en la página: https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#06-lab-1

Fíjate en la función que «oscila cada vez más rápido». Con pocas columnas, Riemann cae en los valles y pierde mucho. A Lebesgue no le importa dónde están los valles: solo pregunta cuánto mide el conjunto donde la función supera cada altura.

El plan del capítulo es una escalera de tres escalones. Primero se integran las funciones más simples, las que toman finitos valores, donde la idea del cajero es literal. Después, las funciones no negativas, como el mejor resultado que se obtiene aproximando por debajo con funciones simples. Por último, las funciones con signo, restando la parte negativa a la positiva.

*Diagrama: Los tres escalones de la integral de Lebesgue. Cada escalón se define con el anterior: las simples con la medida, las no negativas como supremo de simples y las integrables como diferencia de dos no negativas.* ([ver el diagrama](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#06-escalera))

En todo el capítulo, $(\Omega,\mathcal F,\mu)$ es un espacio de medida ([Definición 3.9](https://aaramirez.github.io/medida/03-medidas.html.html#def-espacio-medida)), «medible» quiere decir $\mathcal F$-medible y usamos la convención $0\cdot\infty=0$: un conjunto de medida infinita donde la función vale $0$ no aporta nada.

## Primer escalón: funciones simples

Del capítulo 5 tomamos la definición: una **función simple** (*simple function*) es una función medible que toma un número finito de valores. Si $\varphi\ge0$ es simple y sus valores distintos son $a_1,\dots,a_k$, los conjuntos $A_i=\{\varphi=a_i\}$ son medibles, disjuntos, cubren $\Omega$ y

$$
\varphi=\sum_{i=1}^k a_i\,\mathbf 1_{A_i}.\tag{6.1}
$$

Esa es la **representación canónica** (*canonical representation*) de $\varphi$: la que usa cada valor una sola vez.

**Definición 6.1** (integral de una función simple no negativa). Si $\varphi\ge0$ es simple con representación canónica [(6.1)](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#eq:canonica), su **integral** (*integral*) con respecto a $\mu$ es

$$
\int\varphi\,d\mu=\sum_{i=1}^k a_i\,\mu(A_i)\in[0,\infty].
$$

Para $E\in\mathcal F$ se define $\displaystyle\int_E\varphi\,d\mu=\int\varphi\,\mathbf 1_E\,d\mu$.

Es la cuenta del cajero: cada valor por la medida del conjunto donde se toma. La suma siempre tiene sentido porque todos los términos son $\ge0$ (puede valer $+\infty$).

**Ejemplo 6.2**. **Una escalera en la recta.** Con la medida de Lebesgue $\lambda$, sea $\varphi=2\cdot\mathbf 1_{[0,1)}+5\cdot\mathbf 1_{[1,3)}+2\cdot\mathbf 1_{[4,6]}$. Su representación canónica junta los dos tramos donde vale $2$: $\varphi=2\cdot\mathbf 1_{[0,1)\cup[4,6]}+5\cdot\mathbf 1_{[1,3)}+0\cdot\mathbf 1_{\text{resto}}$. Entonces $\int\varphi\,d\lambda=2\cdot3+5\cdot2+0\cdot\infty=16$: el área bajo la escalera, como en Riemann. El resto de la recta mide $\infty$, pero aporta $0\cdot\infty=0$.

**Ejemplo 6.3**. **Lo que Riemann no puede hacer.** $\mathbf 1_{\mathbb Q\cap[0,1]}$ es simple (valores $0$ y $1$), y $\int\mathbf 1_{\mathbb Q\cap[0,1]}\,d\lambda=1\cdot\lambda(\mathbb Q\cap[0,1])=0$ por la [Proposición 4.8](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-numerable). Para Riemann, esta función no es integrable (lo veremos al final del capítulo).

**Contraejemplo.** $f(x)=x$ en $[0,1]$ no es simple: toma infinitos valores, así que la definición todavía no se le aplica. Para ella hace falta el segundo escalón.

Que la integral use la representación canónica es cómodo para definirla, pero en la práctica las funciones simples aparecen escritas de otras formas. El siguiente lema dice que cualquier escritura con conjuntos disjuntos da lo mismo.

**Lema 6.4** (la integral no depende de la escritura). Si $\varphi=\sum_{j=1}^m b_j\,\mathbf 1_{B_j}$ con $b_j\ge0$ y $B_1,\dots,B_m\in\mathcal F$ disjuntos, entonces $\int\varphi\,d\mu=\sum_{j=1}^m b_j\,\mu(B_j)$.

**Demostración · [Lema 6.4](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-int-bien-definida).** **Idea:** agrupar los $B_j$ que tienen el mismo valor; juntos forman uno de los conjuntos canónicos.

Sean $a_1,\dots,a_k$ los valores de $\varphi$ y $A_i=\{\varphi=a_i\}$. Si $a_i>0$, un punto está en $A_i$ exactamente cuando está en algún $B_j$ con $b_j=a_i$ (fuera de todos los $B_j$ la función vale $0$). Como los $B_j$ son disjuntos, la aditividad da $\mu(A_i)=\sum_{j:\,b_j=a_i}\mu(B_j)$. Entonces

$$
\sum_{i:\,a_i>0}a_i\,\mu(A_i)=\sum_{i:\,a_i>0}\ \sum_{j:\,b_j=a_i}b_j\,\mu(B_j)=\sum_{j:\,b_j>0}b_j\,\mu(B_j).
$$

Los términos con valor $0$ no aportan nada en ninguno de los dos lados, por la convención $0\cdot\infty=0$.

∎

**Proposición 6.5** (propiedades de la integral de simples). Sean $\varphi,\psi\ge0$ simples y $c\ge0$.

1. **Homogénea:** $\int c\varphi\,d\mu=c\int\varphi\,d\mu$.
2. **Aditiva:** $\int(\varphi+\psi)\,d\mu=\int\varphi\,d\mu+\int\psi\,d\mu$.
3. **Monótona:** si $\varphi\le\psi$, entonces $\int\varphi\,d\mu\le\int\psi\,d\mu$.
4. **Es una medida en el conjunto:** $\nu(E)=\int_E\varphi\,d\mu$ es una medida en $\mathcal F$.

En particular, para cualesquiera $E_1,\dots,E_m\in\mathcal F$ (no necesariamente disjuntos) y $c_j\ge0$, $\int\sum_j c_j\mathbf 1_{E_j}\,d\mu=\sum_j c_j\,\mu(E_j)$.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple).** **Idea:** con dos funciones simples se usa la «rejilla» común $A_i\cap B_j$, donde las dos son constantes, y el [Lema 6.4](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-int-bien-definida) permite calcular con ella.

Sean $\varphi=\sum_i a_i\mathbf 1_{A_i}$ y $\psi=\sum_j b_j\mathbf 1_{B_j}$ canónicas. Los conjuntos $C_{ij}=A_i\cap B_j$ son disjuntos, cubren $\Omega$, y en $C_{ij}$ se tiene $\varphi=a_i$ y $\psi=b_j$.

1. $c\varphi=\sum_i (ca_i)\mathbf 1_{A_i}$ con los $A_i$ disjuntos; por el lema, $\int c\varphi\,d\mu=\sum_i ca_i\,\mu(A_i)$.
2. $\varphi+\psi=\sum_{i,j}(a_i+b_j)\mathbf 1_{C_{ij}}$, con conjuntos disjuntos. Por el lema y por la aditividad de $\mu$ ($A_i$ es la unión disjunta de los $C_{ij}$ sobre $j$, y $B_j$ la de los $C_{ij}$ sobre $i$):

$$
\int(\varphi+\psi)\,d\mu=\sum_{i,j}a_i\,\mu(C_{ij})+\sum_{i,j}b_j\,\mu(C_{ij})=\sum_ia_i\,\mu(A_i)+\sum_jb_j\,\mu(B_j).
$$

3. Si $C_{ij}\neq\varnothing$, tomando un punto de $C_{ij}$ se ve que $a_i\le b_j$. Así $\sum_{i,j}a_i\,\mu(C_{ij})\le\sum_{i,j}b_j\,\mu(C_{ij})$ (los $C_{ij}$ vacíos miden $0$), y por el lema eso es $\int\varphi\le\int\psi$.
4. $\varphi\mathbf 1_E=\sum_ia_i\mathbf 1_{A_i\cap E}$, así que $\nu(E)=\sum_ia_i\,\mu(A_i\cap E)$. Cada $E\mapsto\mu(A_i\cap E)$ es una medida, y una suma finita de medidas multiplicadas por constantes $\ge0$ es una medida: $\nu(\varnothing)=0$ y, si $E=\bigcup_nE_n$ disjunta, $\nu(E)=\sum_ia_i\sum_n\mu(A_i\cap E_n)=\sum_n\nu(E_n)$, intercambiando sumas de términos no negativos.

La última afirmación sale de 1 y 2, porque $\int\mathbf 1_{E}\,d\mu=\mu(E)$.

∎

**Ejemplo 6.6**. **Conjuntos encimados.** $\varphi=2\cdot\mathbf 1_{[0,3]}+\mathbf 1_{[1,5]}$ vale $2$ en $[0,1)$, $3$ en $[1,3]$ y $1$ en $(3,5]$. Por la definición, $\int\varphi\,d\lambda=2\cdot1+3\cdot2+1\cdot2=10$. Por la proposición, directamente: $2\cdot\lambda([0,3])+1\cdot\lambda([1,5])=6+4=10$.

## Segundo escalón: funciones medibles no negativas

Ahora $f:\Omega\to[0,\infty]$ es medible, y puede valer $+\infty$ en algunos puntos. La idea es aproximarla por debajo con funciones simples y quedarse con lo mejor que se logre.

**Definición 6.7** (integral de una función no negativa). Si $f:\Omega\to[0,\infty]$ es medible, su **integral de Lebesgue** (*Lebesgue integral*) es

$$
\int f\,d\mu=\sup_{0\le\varphi\le f}\ \int\varphi\,d\mu ,
$$

donde el supremo se toma sobre las funciones **simples** $\varphi$ con $0\le\varphi\le f$. Puede valer $+\infty$.

Para $E\in\mathcal F$, $\displaystyle\int_E f\,d\mu=\int f\,\mathbf 1_E\,d\mu$. Otras notaciones: $\int_\Omega f\,d\mu$, $\int f(x)\,\mu(dx)$ y, con la medida de Lebesgue, $\int f\,d\lambda$ o $\int f(x)\,dx$.

Si $f$ ya es simple, las dos definiciones coinciden: toda simple $\varphi\le f$ cumple $\int\varphi\le\int f$ por la monotonía de la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple), y $\varphi=f$ alcanza el supremo.

**Ejemplo 6.8**. **La integral de $f(x)=x$ en $[0,1]$, cortando el eje vertical.** Con $\mu=\lambda$ en $[0,1]$, la función simple $\varphi_n=2^{-n}\lfloor 2^nx\rfloor$ redondea $x$ hacia abajo al múltiplo de $2^{-n}$ más cercano: vale $k/2^n$ en $[k/2^n,(k+1)/2^n)$. Entonces

$$
\int\varphi_n\,d\lambda=\sum_{k=0}^{2^n-1}\frac{k}{4^n}=\frac12-\frac1{2^{n+1}},
$$

que tiende a $\frac12$ (cada término es el valor $k/2^n$ por el largo $1/2^n$ del tramo). Así $\int x\,d\lambda\ge\frac12$. Por arriba, la simple $u_n=2^{-n}\big(\lfloor 2^nx\rfloor+1\big)$ redondea hacia arriba y cumple $u_n\ge x$, con $\int u_n\,d\lambda=\frac12+\frac1{2^{n+1}}$. Toda simple $\varphi\le x$ cumple $\varphi\le u_n$, y la monotonía de la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple) da $\int\varphi\le\frac12+\frac1{2^{n+1}}$ para todo $n$. Entonces $\int_{[0,1]}x\,d\lambda=\tfrac12$, como se esperaba.

**Ejemplo 6.9**. **Contraejemplo: integral infinita sin valores infinitos.** $f\equiv1$ en $\mathbb R$ con $\lambda$: las simples $\mathbf 1_{[-n,n]}\le f$ tienen integral $2n$, así que $\int f\,d\lambda=\infty$. La integral de una función acotada puede ser infinita si el espacio tiene medida infinita. Al revés, $f=\infty\cdot\mathbf 1_{\{0\}}$ vale $\infty$ en un punto y su integral es $0$: toda simple $\varphi\le f$ vive en $\{0\}$, que mide cero.

### Calcular la integral con una sucesión

El supremo sobre todas las simples es una buena definición, pero para calcular conviene una **sola** sucesión. El capítulo 5 da una: si $f\ge0$ es medible, las funciones

$$
\varphi_n=\min\!\big(n,\ 2^{-n}\lfloor 2^n f\rfloor\big)\tag{6.2}
$$

son simples, $0\le\varphi_1\le\varphi_2\le\cdots$ y $\varphi_n(x)\uparrow f(x)$ en cada punto. El lema que sigue dice que sus integrales suben hasta $\int f\,d\mu$. Es la versión para funciones simples del teorema de convergencia monótona, que el capítulo 7 extiende a cualquier sucesión creciente de funciones medibles.

**Lema 6.10** (aproximar por debajo basta). Sean $0\le\varphi_1\le\varphi_2\le\cdots$ simples y $\psi\ge0$ simple con $\psi\le\lim_n\varphi_n$. Entonces $\lim_n\int\varphi_n\,d\mu\ge\int\psi\,d\mu$. En consecuencia, si $\varphi_n\uparrow f$ en cada punto,

$$
\int f\,d\mu=\lim_{n\to\infty}\int\varphi_n\,d\mu .
$$

**Demostración · [Lema 6.10](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-aprox-creciente).** **Idea:** no se puede pedir que $\varphi_n$ alcance a $\psi$, pero sí que supere a $t\psi$ con $t<1$ en un conjunto $E_n$ que crece hasta todo $\Omega$; la continuidad de la medida $E\mapsto\int_E\psi$ hace el resto.

Fija $t\in(0,1)$ y sea $E_n=\{\varphi_n\ge t\psi\}$, que es medible. Como $\varphi_n$ crece, $E_n\subseteq E_{n+1}$. Además $\bigcup_nE_n=\Omega$: si $\psi(x)=0$, $x\in E_1$; si $\psi(x)>0$, entonces $t\psi(x)<\psi(x)\le\lim_n\varphi_n(x)$, y algún $\varphi_n(x)$ supera a $t\psi(x)$. Por la monotonía de la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple), como $\varphi_n\ge\varphi_n\mathbf 1_{E_n}\ge t\psi\,\mathbf 1_{E_n}$,

$$
\int\varphi_n\,d\mu\ \ge\ t\int_{E_n}\psi\,d\mu .
$$

La función $E\mapsto\int_E\psi\,d\mu$ es una medida (parte 4 de la proposición), y la continuidad por abajo del [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida) da $\int_{E_n}\psi\,d\mu\uparrow\int_\Omega\psi\,d\mu$. Entonces $\lim_n\int\varphi_n\ge t\int\psi$ para todo $t<1$, y haciendo $t\uparrow1$ queda $\lim_n\int\varphi_n\ge\int\psi$. (El límite de la izquierda existe porque la sucesión de integrales es creciente.)

Para la consecuencia: cada $\varphi_n\le f$, así que $\lim_n\int\varphi_n\le\int f$. Y para cualquier simple $\psi\le f=\lim_n\varphi_n$, la primera parte da $\lim_n\int\varphi_n\ge\int\psi$; tomando el supremo en $\psi$, $\lim_n\int\varphi_n\ge\int f$.

∎

> **Laboratorio interactivo: La integral como supremo de funciones simples**
>
> Elige una función $f\ge0$ y sube el paso $n$. La escalera azul es $\varphi_n=\min(n,2^{-n}\lfloor2^nf\rfloor)$: redondea $f$ hacia abajo a múltiplos de $2^{-n}$ y la corta en el techo $n$. Abajo, las barras son $\int\varphi_1,\dots,\int\varphi_8$ y la línea verde es $\int f$. Prueba $1/\sqrt x$, que no está acotada, y $e^{-x}$, que vive en un dominio de medida infinita.
>
> Se usa en la página: https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#06-lab-2

**Proposición 6.11** (propiedades de la integral de no negativas). Sean $f,g:\Omega\to[0,\infty]$ medibles, $c\ge0$ y $A,E\in\mathcal F$.

1. **Monótona:** si $f\le g$, entonces $\int f\,d\mu\le\int g\,d\mu$. En particular $\int_A f\,d\mu\le\int_E f\,d\mu$ si $A\subseteq E$.
2. **Lineal con coeficientes no negativos:** $\int(cf+g)\,d\mu=c\int f\,d\mu+\int g\,d\mu$.
3. **Aditiva en el dominio:** si $A\cap E=\varnothing$, $\int_{A\cup E}f\,d\mu=\int_A f\,d\mu+\int_E f\,d\mu$.
4. **Los nulos no cuentan:** si $\mu(A)=0$, entonces $\int_A f\,d\mu=0$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-positiva).** **Idea:** la monotonía sale directo del supremo; la linealidad, de aproximar $f$ y $g$ a la vez con la sucesión [(6.2)](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#eq:dyadica) y usar el [Lema 6.10](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-aprox-creciente).

1. Si $f\le g$, toda simple $\varphi\le f$ también cumple $\varphi\le g$: el supremo de la [Definición 6.7](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#def-int-positiva) para $g$ se toma sobre un conjunto más grande. Para la segunda parte, $f\mathbf 1_A\le f\mathbf 1_E$.
2. Sean $\varphi_n\uparrow f$ y $\psi_n\uparrow g$ simples como en [(6.2)](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#eq:dyadica). Entonces $c\varphi_n+\psi_n$ son simples, crecen y tienden a $cf+g$ (con $c\cdot\infty=\infty$ si $c>0$). Por el lema y por la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple),

$$
\int(cf+g)\,d\mu=\lim_n\int(c\varphi_n+\psi_n)\,d\mu=c\lim_n\int\varphi_n\,d\mu+\lim_n\int\psi_n\,d\mu=c\int f\,d\mu+\int g\,d\mu .
$$

3. $f\mathbf 1_{A\cup E}=f\mathbf 1_A+f\mathbf 1_E$; aplica 2.
4. Si $\varphi\le f\mathbf 1_A$ es simple, $\varphi$ vale $0$ fuera de $A$, así que cada valor $a_i>0$ se toma dentro de $A$ y $\mu(\{\varphi=a_i\})\le\mu(A)=0$. Toda simple debajo de $f\mathbf 1_A$ tiene integral $0$.

∎

**Observación 6.12**. La parte 2 da la **suma por capas** (*layer cake*) que usa el primer laboratorio. Si $\varphi=\Delta\lfloor f/\Delta\rfloor$, entonces $\varphi=\Delta\sum_{k\ge1}\mathbf 1_{\{f\ge k\Delta\}}$ y, cuando $f$ es acotada, la suma tiene finitos términos:

$$
\int\varphi\,d\mu=\Delta\sum_{k\ge1}\mu(f\ge k\Delta).
$$

Al hacer $\Delta\to0$ aparece la fórmula $\int f\,d\mu=\int_0^\infty\mu(f>t)\,dt$, que se demuestra con el teorema de Fubini–Tonelli del capítulo 10. Es la versión exacta del cajero: sumar, altura por altura, cuánto mide el conjunto donde la función supera esa altura.

## Integral cero, casi en todas partes y la desigualdad de Markov

La integral no ve los conjuntos de medida cero. Esta sección lo hace preciso y, de paso, da la herramienta más usada en probabilidad para acotar colas.

**Teorema 6.13** (desigualdad de Markov). Si $f:\Omega\to[0,\infty]$ es medible y $t>0$,

$$
\mu\big(\{f\ge t\}\big)\le\frac1t\int f\,d\mu .
$$

**Demostración · [Teorema 6.13](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-markov).** **Idea:** la función simple $t\,\mathbf 1_{\{f\ge t\}}$ queda debajo de $f$: donde $f\ge t$ vale $t$, y en el resto vale $0$.

Como $t\,\mathbf 1_{\{f\ge t\}}\le f$ en todo punto, la monotonía da $t\,\mu(\{f\ge t\})=\int t\,\mathbf 1_{\{f\ge t\}}\,d\mu\le\int f\,d\mu$. Divide entre $t$.

∎

La **desigualdad de Markov** (*Markov's inequality*; algunos libros la llaman desigualdad de Chebyshev) dice algo muy intuitivo: si el total es pequeño, no puede haber mucho terreno donde la función es grande. Si el ingreso promedio de una población es $1000$, a lo sumo la mitad gana $2000$ o más.

**Corolario 6.14** (desigualdad de Chebyshev). Sea $P$ una probabilidad y $X$ una función medible con $\int|X|\,dP<\infty$, media $m=\int X\,dP$ y varianza $\operatorname{Var}(X)=\int(X-m)^2\,dP$. Para todo $t>0$,

$$
P\big(|X-m|\ge t\big)\le\frac{\operatorname{Var}(X)}{t^2}.
$$

**Demostración · [Corolario 6.14](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#cor-chebyshev).** **Idea:** es Markov aplicada a $(X-m)^2$ con el umbral $t^2$.

$\{|X-m|\ge t\}=\{(X-m)^2\ge t^2\}$, y por el [Teorema 6.13](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-markov) su probabilidad es a lo sumo $\frac1{t^2}\int(X-m)^2\,dP$.

∎

La **desigualdad de Chebyshev** (*Chebyshev's inequality*) usa solo la media y la varianza. Con $t=k\sigma$, donde $\sigma=\sqrt{\operatorname{Var}(X)}$ es la desviación estándar, queda $P(|X-m|\ge k\sigma)\le1/k^2$: cualquiera que sea la distribución, a lo sumo un $25\,\%$ de la probabilidad está a dos desviaciones o más de la media.

> **Laboratorio interactivo: Markov y Chebyshev: una cota que solo conoce la media**
>
> Elige una distribución y una desigualdad, y mueve el umbral $t$. Arriba, la cola está marcada en rojo; abajo, la curva roja es la probabilidad real de la cola y la verde punteada es la cota, las dos como función de $t$. Busca la distribución y el umbral donde la cota se vuelve igualdad.
>
> Se usa en la página: https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#06-lab-3

El laboratorio muestra las dos caras de estas desigualdades: son **ciertas para toda distribución**, y por eso suelen ser **flojas** para una distribución concreta. Con «dos valores» y $t=4$ la desigualdad de Markov es una igualdad: no se puede mejorar sin saber algo más que la media.

**Proposición 6.15** (integral cero y casi en todas partes). Sean $f,g:\Omega\to[0,\infty]$ medibles.

1. $\int f\,d\mu=0$ si y solo si $f=0$ casi en todas partes.
2. Si $\int f\,d\mu<\infty$, entonces $f<\infty$ casi en todas partes.
3. Si $f=g$ casi en todas partes, entonces $\int f\,d\mu=\int g\,d\mu$.

**Demostración · [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero).** **Idea:** Markov convierte «integral pequeña» en «medida pequeña del conjunto donde la función es grande»; la parte 4 de la [Proposición 6.11](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-positiva) dice que lo que pasa en un nulo no cambia la integral.

1. Si $\int f=0$, por Markov $\mu(f\ge\tfrac1n)\le n\cdot0=0$ para todo $n$. Como $\{f>0\}=\bigcup_n\{f\ge\tfrac1n\}$, la subaditividad ([Proposición 3.21](https://aaramirez.github.io/medida/03-medidas.html.html#prop-subaditividad)) da $\mu(f>0)=0$. Recíprocamente, si $N=\{f>0\}$ es nulo, $f=f\mathbf 1_N$ y $\int f=\int_Nf=0$.
2. $\{f=\infty\}\subseteq\{f\ge n\}$ para todo $n$, así que $\mu(f=\infty)\le\frac1n\int f\to0$.
3. Sea $N\in\mathcal F$ nulo con $f=g$ fuera de $N$. Por la aditividad en el dominio, $\int f=\int_{N^c}f+\int_Nf=\int_{N^c}f$, y lo mismo para $g$. Como $f\mathbf 1_{N^c}=g\mathbf 1_{N^c}$, las dos integrales coinciden.

∎

**Ejemplo 6.16**. **Una función que vale $0$ casi siempre.** Sea $f(x)=x^2$ si $x\in\mathbb Q$ y $f(x)=0$ si no. No es continua en ningún punto salvo el $0$, pero $f=0$ salvo en $\mathbb Q$, que es nulo. Por la [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero), $\int_{\mathbb R}f\,d\lambda=0$. Contraejemplo de la parte 1 sin la hipótesis «casi en todas partes»: $f=\mathbf 1_{\mathbb Q}$ tiene integral $0$ y **no** es la función cero; solo lo es casi en todas partes.

## Tercer escalón: funciones integrables

Para una función con signo, se separa lo que está por encima del eje de lo que está por debajo. La **parte positiva** (*positive part*) y la **parte negativa** (*negative part*) de $f:\Omega\to\overline{\mathbb R}$ son

$$
\begin{gathered}f^+=\max(f,0),\\ f^-=\max(-f,0).\end{gathered}
$$

Las dos son medibles, no negativas, y $f=f^+-f^-$, $|f|=f^++f^-$. En cada punto, una de las dos vale $0$.

**Definición 6.17** (función integrable). Una función medible $f:\Omega\to\overline{\mathbb R}$ es **integrable** (*integrable*), o **integrable según Lebesgue**, si $\int f^+\,d\mu<\infty$ y $\int f^-\,d\mu<\infty$. Su integral es

$$
\int f\,d\mu=\int f^+\,d\mu-\int f^-\,d\mu .
$$

El conjunto de las funciones integrables con valores reales se denota $L^1(\Omega,\mathcal F,\mu)$, o simplemente $L^1(\mu)$.

Como $|f|=f^++f^-$ y la integral de no negativas es aditiva, $\int|f|=\int f^++\int f^-$. Así, **$f$ es integrable si y solo si $\int|f|\,d\mu<\infty$**. Esta es una diferencia de fondo con la integral impropia de Riemann: Lebesgue exige convergencia **absoluta**.

**Ejemplo 6.18**. **Ejemplo.** $f(x)=\dfrac{\cos x}{1+x^2}$ en $\mathbb R$: como $|f|\le\dfrac1{1+x^2}$ y $\int_{\mathbb R}\dfrac{dx}{1+x^2}=\pi$ (una integral impropia de una función no negativa; más abajo vemos por qué coincide con la de Lebesgue), $f$ es integrable.

**Contraejemplo.** $f(x)=\dfrac{1}{x}$ en $[1,\infty)$ no es integrable: en cada $[k,k+1)$ vale al menos $\frac1{k+1}$, así que la simple $\sum_{k=1}^{N}\frac1{k+1}\mathbf 1_{[k,k+1)}\le f$ tiene integral $\frac12+\cdots+\frac1{N+1}$, que crece sin límite.

**Observación 6.19**. Si solo una de las dos integrales $\int f^+$, $\int f^-$ es finita, la diferencia todavía tiene sentido (vale $+\infty$ o $-\infty$) y se dice que **la integral de $f$ existe**. Por ejemplo, $\int_{\mathbb R}x^2\,d\lambda=+\infty$ existe. Si las dos son infinitas, como para $f=\mathbf 1_{[0,\infty)}-\mathbf 1_{(-\infty,0)}$, la integral **no está definida**: $\infty-\infty$ no tiene sentido.

Una función integrable puede valer $\pm\infty$, pero solo en un nulo (parte 2 de la [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero), aplicada a $|f|$). Cambiarla en ese nulo no cambia ninguna integral (parte 3), así que siempre podemos suponer que una función integrable toma valores reales. Con eso, $f+g$ está definida para $f,g\in L^1(\mu)$.

**Teorema 6.20** (linealidad y monotonía). Sean $f,g\in L^1(\mu)$ y $a,b\in\mathbb R$.

1. $af+bg\in L^1(\mu)$ y $\displaystyle\int(af+bg)\,d\mu=a\int f\,d\mu+b\int g\,d\mu$.
2. Si $f\le g$ casi en todas partes, entonces $\int f\,d\mu\le\int g\,d\mu$.
3. $\displaystyle\left|\int f\,d\mu\right|\le\int|f|\,d\mu$.

**Demostración · [Teorema 6.20](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-int-lineal).** **Idea:** reescribir cada igualdad con signo como una igualdad entre sumas de funciones no negativas, donde ya sabemos que la integral es aditiva, y despejar (todo es finito).

1. *Integrable:* $|af+bg|\le|a||f|+|b||g|$, y por monotonía y linealidad para no negativas, $\int|af+bg|\le|a|\int|f|+|b|\int|g|<\infty$.

*Múltiplos:* si $a\ge0$, $(af)^+=af^+$ y $(af)^-=af^-$; si $a<0$, $(af)^+=|a|f^-$ y $(af)^-=|a|f^+$. En los dos casos, la [Proposición 6.11](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-positiva) da $\int af=a\int f$.

*Suma:* sea $h=f+g$. De $h^+-h^-=f^+-f^-+g^+-g^-$ sale

$$
h^++f^-+g^-=h^-+f^++g^+ ,
$$

una igualdad entre sumas de funciones no negativas. Integrando con la aditividad, $\int h^++\int f^-+\int g^-=\int h^-+\int f^++\int g^+$. Todos los términos son finitos, así que se puede despejar: $\int h^+-\int h^-=\left(\int f^+-\int f^-\right)+\left(\int g^+-\int g^-\right)$, que es $\int h=\int f+\int g$. 2. $g-f\ge0$ casi en todas partes; cambiándola en un nulo es $\ge0$ en todas partes, así que $\int(g-f)\ge0$ y, por 1, $\int g-\int f\ge0$. 3. $-|f|\le f\le|f|$, y por 2, $-\int|f|\le\int f\le\int|f|$.

∎

**Proposición 6.21** (las simples integrables aproximan a toda integrable). Si $f\in L^1(\mu)$ y $\varepsilon>0$, existe una función simple $\varphi$ (con signo) que vale $0$ fuera de un conjunto de medida finita y cumple $\displaystyle\int|f-\varphi|\,d\mu<\varepsilon$.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-aprox-simples).** **Idea:** la definición por supremo da, para $f^+$ y para $f^-$, una simple por debajo que pierde menos de $\varepsilon/2$.

Como $\int f^+<\infty$, por la [Definición 6.7](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#def-int-positiva) hay una simple $0\le\varphi_1\le f^+$ con $\int f^+-\int\varphi_1<\varepsilon/2$. Como $f^+=\varphi_1+(f^+-\varphi_1)$ con los dos sumandos no negativos, $\int(f^+-\varphi_1)=\int f^+-\int\varphi_1<\varepsilon/2$. Del mismo modo hay $0\le\varphi_2\le f^-$ con $\int(f^--\varphi_2)<\varepsilon/2$. Sea $\varphi=\varphi_1-\varphi_2$. Entonces $|f-\varphi|\le(f^+-\varphi_1)+(f^--\varphi_2)$ y $\int|f-\varphi|<\varepsilon$. Cada valor $a>0$ de $\varphi_1$ se toma en un conjunto de medida $\le\int\varphi_1/a<\infty$ (por Markov), y lo mismo para $\varphi_2$: $\varphi$ vale $0$ fuera de un conjunto de medida finita.

∎

## Integrar con otras medidas

La definición no usa nada de la recta: sirve igual con cualquier medida. Tres casos muestran que sumas, evaluaciones y esperanzas son integrales.

**Proposición 6.22** (integral con Dirac, con medidas discretas y con conteo). 1. **Dirac** ([Ejemplo 3.15](https://aaramirez.github.io/medida/03-medidas.html.html#ej-dirac)): para toda $f:\Omega\to[0,\infty]$ medible, $\int f\,d\delta_{x_0}=f(x_0)$.
2. **Conteo en $\mathbb N$** ([Ejemplo 3.14](https://aaramirez.github.io/medida/03-medidas.html.html#ej-conteo)): si $\mu$ es la medida de conteo en $\mathcal P(\mathbb N)$ y $f:\mathbb N\to[0,\infty]$, entonces $\int f\,d\mu=\sum_{n=1}^\infty f(n)$.
3. **Medida discreta** ([Ejemplo 3.16](https://aaramirez.github.io/medida/03-medidas.html.html#ej-discreta)): si $\mu=\sum_ip_i\,\delta_{x_i}$ y los puntos $\{x_i\}$ son medibles, $\int f\,d\mu=\sum_ip_i\,f(x_i)$ para $f\ge0$.

Para funciones con signo: $f$ es integrable con respecto al conteo si y solo si la serie $\sum f(n)$ **converge absolutamente**, y entonces $\int f\,d\mu=\sum f(n)$.

**Demostración · [Proposición 6.22](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-dirac-conteo).** **Idea:** comprobarlo en las simples, donde es una cuenta, y pasar a $f$ con el [Lema 6.10](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-aprox-creciente).

1. Si $\varphi=\sum_ia_i\mathbf 1_{A_i}$ es canónica, $\int\varphi\,d\delta_{x_0}=\sum_ia_i\,\delta_{x_0}(A_i)$, y el único $A_i$ que contiene a $x_0$ es el de $a_i=\varphi(x_0)$: la integral es $\varphi(x_0)$. Con $\varphi_n\uparrow f$ como en [(6.2)](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#eq:dyadica), $\int f\,d\delta_{x_0}=\lim_n\varphi_n(x_0)=f(x_0)$.
2. Las funciones $\varphi_N=\min(f,N)\,\mathbf 1_{\{1,\dots,N\}}$ son simples, crecen con $N$ y tienden a $f$. Su integral es $\sum_{n\le N}\min(f(n),N)$. Esta cantidad crece con $N$, nunca supera $\sum_nf(n)$ y, para cada $M$ fijo, es al menos $\sum_{n\le M}\min(f(n),N)\to\sum_{n\le M}f(n)$. Su límite es entonces $\sum_nf(n)$, y el lema da el resultado.
3. Igual que 2, con pesos: en las simples, $\int\varphi\,d\mu=\sum_ia_i\sum_{j:\,x_j\in A_i}p_j=\sum_jp_j\,\varphi(x_j)$, reordenando una suma de términos no negativos.

Para funciones con signo, $\int|f|\,d\mu=\sum|f(n)|$, y $\int f=\sum f^+(n)-\sum f^-(n)=\sum f(n)$ cuando las dos series convergen.

∎

**Ejemplo 6.23**. **Contraejemplo: una serie convergente que no es integrable.** $\sum_n\frac{(-1)^{n+1}}{n}=1-\tfrac12+\tfrac13-\cdots$ converge (a $\ln2$), pero $\sum\frac1n=\infty$. Con la medida de conteo, $f(n)=\frac{(-1)^{n+1}}{n}$ **no** es integrable: $\int f^+=\int f^-=\infty$. No es un capricho. La serie alternante se puede reordenar para que sume cualquier número (teorema de reordenamiento de Riemann), y una integral no puede depender del orden en que se cuentan los puntos: el cajero de Lebesgue no tiene orden.

### La integral de Lebesgue–Stieltjes y la esperanza

En el capítulo 4, a cada función de distribución $F$ le asociamos su medida de Lebesgue–Stieltjes $\mu_F$ ([Teorema 4.35](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-stieltjes)). La **integral de Lebesgue–Stieltjes** (*Lebesgue–Stieltjes integral*) de $g$ con respecto a $F$ es simplemente

$$
\int g\,dF=\int g\,d\mu_F .
$$

No hace falta ninguna teoría nueva. Con $F(x)=x$ es la integral de Lebesgue; con $F=\lfloor x\rfloor$ es la suma $\sum_{k\in\mathbb Z}g(k)$ (para $g\ge0$), porque $\mu_F$ es el conteo en los enteros; y donde $F$ salta, aporta el salto por el valor de $g$ ([Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-atomos)).

En probabilidad, un espacio $(\Omega,\mathcal F,P)$ con $P(\Omega)=1$, una **variable aleatoria** (*random variable*) es una función medible $X:\Omega\to\mathbb R$, y su **esperanza** (*expected value*, también llamada valor esperado o media) es su integral:

$$
\mathbb E[X]=\int_\Omega X\,dP ,
$$

definida cuando $X\ge0$ o cuando $X\in L^1(P)$. La **distribución** (*law*) de $X$ es la medida $\mu_X(B)=P(X\in B)$ en $\mathcal B(\mathbb R)$, y por el [Corolario 3.31](https://aaramirez.github.io/medida/03-medidas.html.html#cor-funcion-distribucion) es la medida de Stieltjes de $F_X(x)=P(X\le x)$.

**Teorema 6.24** (la esperanza se calcula con la distribución). Si $X$ es una variable aleatoria y $g:\mathbb R\to[0,\infty]$ es medible Borel,

$$
\begin{aligned}\mathbb E[g(X)]&=\int_\Omega g(X)\,dP\\&=\int_{\mathbb R}g\,d\mu_X=\int_{\mathbb R}g\,dF_X .\end{aligned}
$$

Lo mismo vale para $g$ con signo cuando $g(X)\in L^1(P)$.

**Demostración · [Teorema 6.24](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-cambio-variable).** **Idea:** subir la misma escalera de tres escalones: indicadoras, simples, no negativas y con signo.

Si $g=\mathbf 1_B$, entonces $g(X)=\mathbf 1_{\{X\in B\}}$ y los dos lados valen $P(X\in B)=\mu_X(B)$. Si $g$ es simple no negativa, los dos lados son lineales en $g$ (por la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple)). Si $g\ge0$ es medible, toma $g_n\uparrow g$ simples como en [(6.2)](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#eq:dyadica); entonces $g_n(X)$ son simples y crecen hacia $g(X)$, y el [Lema 6.10](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-aprox-creciente), aplicado a los dos lados, da la igualdad. Para $g$ con signo, aplica lo anterior a $g^+$ y a $g^-$ y resta.

∎

La fórmula del [Teorema 6.24](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-cambio-variable) unifica lo que en un curso básico de probabilidad son tres fórmulas distintas. Si $X$ es discreta con $P(X=x_i)=p_i$, entonces $\mu_X=\sum p_i\delta_{x_i}$ y la parte 3 de la [Proposición 6.22](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-dirac-conteo) da $\mathbb E[g(X)]=\sum_ip_i\,g(x_i)$. Si $X$ tiene densidad $p$, $\mathbb E[g(X)]=\int g(x)p(x)\,dx$ (que $\mu_X(B)=\int_Bp\,d\lambda$ implique esto se prueba con el teorema de convergencia monótona del capítulo 7). Y si $X$ es **mixta**, se suman las dos partes sin ninguna fórmula especial.

**Ejemplo 6.25**. **La pérdida esperada de un crédito.** En el capítulo 4 modelamos la pérdida $L$ de un crédito (en miles de dólares) con un átomo de masa $0{,}6$ en el $0$ (el cliente paga) y una densidad $0{,}4\,e^{-x}$ en $(0,\infty)$. Su distribución es $\mu_L=0{,}6\,\delta_0+\nu$, donde $\nu$ tiene densidad $0{,}4e^{-x}$. Por la linealidad en la medida (la integral con respecto a una suma de medidas es la suma de las integrales, otra vez por la escalera),

$$
\begin{aligned}\mathbb E[L]&=0{,}6\cdot0+0{,}4\int_0^\infty xe^{-x}\,dx\\&=0{,}4\cdot1=0{,}4 .\end{aligned}
$$

El banco espera perder $400$ dólares por crédito. Ni la fórmula «discreta» ni la «continua» sirven solas; la integral de Lebesgue–Stieltjes no necesita elegir.

## Lebesgue y Riemann: cuándo coinciden

La integral de Lebesgue no reemplaza a la de Riemann sino que la **extiende**: donde Riemann funciona, dan lo mismo. Recordemos el lenguaje de Riemann. Para una partición $P:\ a=x_0<x_1<\cdots<x_m=b$ y $f$ acotada en $[a,b]$, sean $m_i=\inf_{[x_{i-1},x_i]}f$ y $M_i=\sup_{[x_{i-1},x_i]}f$. Las sumas inferior y superior son

$$
\begin{gathered}s(f,P)=\sum_{i=1}^m m_i\,(x_i-x_{i-1}),\\ S(f,P)=\sum_{i=1}^m M_i\,(x_i-x_{i-1}),\end{gathered}
$$

y $f$ es **Riemann integrable** (*Riemann integrable*) si para todo $\varepsilon>0$ hay una partición con $S(f,P)-s(f,P)<\varepsilon$. Su integral de Riemann, que escribiremos $\mathcal R\!\int_a^bf$, es el único número entre todas las sumas inferiores y todas las superiores.

**Teorema 6.26** (Riemann integrable implica Lebesgue integrable). Si $f:[a,b]\to\mathbb R$ es Riemann integrable, entonces $f$ es medible Lebesgue, es integrable con respecto a $\lambda$ en $[a,b]$ y

$$
\int_{[a,b]}f\,d\lambda=\mathcal R\!\int_a^bf .
$$

**Demostración · [Teorema 6.26](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-riemann-lebesgue).** **Idea:** las sumas inferiores y superiores son integrales de Lebesgue de funciones escalera que encierran a $f$. Si la distancia entre las sumas va a $0$, las escaleras se juntan casi en todas partes y atrapan a $f$.

Como $f$ es Riemann integrable, para cada $k$ hay una partición con $S-s<1/k$; tomando refinamientos comunes, obtenemos particiones $P_1\subseteq P_2\subseteq\cdots$ (cada una refina la anterior) con $S(f,P_k)-s(f,P_k)\to0$. Para $P_k:\ a=x_0<\cdots<x_m=b$, define en $(a,b]$ las funciones escalera

$$
\ell_k=\sum_im_i\,\mathbf 1_{(x_{i-1},x_i]},\qquad u_k=\sum_iM_i\,\mathbf 1_{(x_{i-1},x_i]} .
$$

Son simples, $\ell_k\le f\le u_k$, e $\int\ell_k\,d\lambda=s(f,P_k)$, $\int u_k\,d\lambda=S(f,P_k)$ (el punto $a$ mide cero y no importa). Al refinar, el ínfimo en un subintervalo solo puede subir y el supremo solo puede bajar: $\ell_k\le\ell_{k+1}$ y $u_{k+1}\le u_k$.

Sean $\ell=\lim_k\ell_k$ y $u=\lim_ku_k$: son medibles Borel (límites de funciones medibles, capítulo 5) y $\ell\le f\le u$. Como $0\le u-\ell\le u_k-\ell_k$ para todo $k$,

$$
0\le\int(u-\ell)\,d\lambda\le S(f,P_k)-s(f,P_k)\longrightarrow0 ,
$$

así que $\int(u-\ell)=0$ y, por la [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero), $u=\ell$ casi en todas partes. Entonces $f=\ell$ fuera de un nulo $N$. La medida de Lebesgue es completa ([Definición 3.36](https://aaramirez.github.io/medida/03-medidas.html.html#def-completa), capítulo 4): todo subconjunto de $N$ es medible, y por eso $\{f>t\}=(\{\ell>t\}\setminus N)\cup(\{f>t\}\cap N)$ es medible para todo $t$. Así $f$ es medible Lebesgue, acotada en un conjunto de medida finita (luego integrable) e $\int f=\int\ell$. Por último, $\ell_k\le\ell\le u_k$ da $s(f,P_k)\le\int\ell\,d\lambda\le S(f,P_k)$ para todo $k$, y los dos extremos tienden a $\mathcal R\!\int_a^bf$.

∎

La demostración deja ver algo más fino. Para un $x$ que no es punto de ninguna partición (los puntos de las particiones forman un conjunto numerable, que es nulo), $u(x)-\ell(x)$ es la **oscilación** (*oscillation*) de $f$ en $x$: cuánto varía $f$ en intervalos cada vez más chicos alrededor de $x$. La oscilación es $0$ justo cuando $f$ es continua en $x$. Eso lleva a la caracterización completa de las funciones Riemann integrables.

**Teorema 6.27** (criterio de Lebesgue). Una función $f:[a,b]\to\mathbb R$ es Riemann integrable si y solo si es acotada y el conjunto de sus puntos de discontinuidad tiene medida de Lebesgue cero.

**Demostración · [Teorema 6.27](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-criterio-lebesgue).** **Idea:** con la notación de la prueba anterior, «Riemann integrable» equivale a $\int(u-\ell)\,d\lambda=0$, y fuera de un nulo $u-\ell$ es la oscilación de $f$. Así, Riemann integrable equivale a «la oscilación es $0$ casi en todas partes», es decir, a «$f$ es continua casi en todas partes».

*Esquema.* Sean $Z$ el conjunto (numerable) de puntos de todas las particiones y $D$ el de discontinuidades de $f$. Elige particiones encajadas con norma (el largo del subintervalo más grande) que tiende a $0$. Entonces, para $x\notin Z$, $u(x)-\ell(x)$ es la oscilación de $f$ en $x$, así que $D\setminus Z=\{u\neq\ell\}\setminus Z$.

- ($\Rightarrow$) Si $f$ es Riemann integrable, la prueba del [Teorema 6.26](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-riemann-lebesgue) da $u=\ell$ casi en todas partes, así que $D\subseteq\{u\ne\ell\}\cup Z$ es nulo. (Las funciones Riemann integrables son acotadas por definición.)
- ($\Leftarrow$) Si $D$ es nulo, entonces $u=\ell$ casi en todas partes e $\int(u-\ell)=0$. Las funciones $u_k-\ell_k$ decrecen hacia $u-\ell$ y están acotadas por $2\sup|f|$ en un intervalo de medida finita; el teorema de convergencia dominada del capítulo 7 da $S(f,P_k)-s(f,P_k)=\int(u_k-\ell_k)\to\int(u-\ell)=0$, que es la integrabilidad de Riemann.

∎

**Ejemplo 6.28**. **Lebesgue sí, Riemann no: la indicadora de los racionales.** En $[0,1]$, todo subintervalo contiene racionales e irracionales, así que para **toda** partición $m_i=0$ y $M_i=1$: $s(\mathbf 1_{\mathbb Q},P)=0$ y $S(\mathbf 1_{\mathbb Q},P)=1$. La diferencia nunca baja de $1$: no es Riemann integrable. En cambio, $\int\mathbf 1_{\mathbb Q\cap[0,1]}\,d\lambda=0$. El criterio de Lebesgue lo explica: $\mathbf 1_{\mathbb Q}$ es discontinua en **todos** los puntos, y $[0,1]$ no mide cero.

**Ejemplo 6.29**. **Contraejemplo de la intuición: discontinua en infinitos puntos y Riemann integrable.** La **función de Thomae** (*Thomae's function*) vale $\frac1q$ en cada racional $\frac pq$ escrito en forma irreducible (con $q\ge1$) y $0$ en los irracionales. Es continua en cada irracional (cerca de un irracional, los racionales tienen denominadores grandes) y discontinua en cada racional. Sus discontinuidades son los racionales, un conjunto nulo: por el criterio, es Riemann integrable, y su integral es $0$ porque vale $0$ casi en todas partes.

> **Laboratorio interactivo: Sumas de Riemann que no se deciden**
>
> Elige la función y el tipo de puntos de muestra, y sube el número de subintervalos $n$. Los rectángulos rojos son la suma de Riemann con esos puntos; los punteados, la suma superior. Con $\mathbf 1_{\mathbb Q}$, la suma vale $1$ o $0$ según elijas racionales o irracionales, por grande que sea $n$. Con la función de Thomae, la suma superior baja a $0$.
>
> Se usa en la página: https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#06-lab-4

### Práctica (en el navegador): Riemann contra Lebesgue en Python

Abre el compilador de Python de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro, borra el ejemplo y pega este programa. Calcula, para la onda del primer laboratorio, la suma inferior de Riemann con $n$ columnas y la suma por capas de Lebesgue con $n$ capas, midiendo cada conjunto $\{f\ge k\Delta\}$ con una malla fina:

```
import math
f = lambda x: 1.5 + math.sin(2*x) + 0.4*math.sin(7*x)
a, b, N = 0.0, 4.0, 20000
xs = [a + (i + 0.5) * (b - a) / N for i in range(N)]
ys = [f(x) for x in xs]
exacto = sum(ys) * (b - a) / N
alto = max(ys)
print("valor aproximado:", round(exacto, 4))
for n in [2, 4, 8, 16, 32, 64]:
    ancho = (b - a) / n
    riemann = sum(min(f(a + i*ancho + j*ancho/50) for j in range(51)) for i in range(n)) * ancho
    d = alto / n
    lebesgue = sum(d * sum(1 for y in ys if y >= k*d) * (b - a) / N for k in range(1, n + 1))
    print(n, "Riemann:", round(riemann, 4), "Lebesgue:", round(lebesgue, 4))
```

Cambia después la primera línea por `f = lambda x: 1.2 + 0.9*math.sin(1.6*x*x)` y vuelve a correrlo.

**Qué observar:** las dos sumas se acercan al valor $6{,}6849$ por debajo. Con la onda, la suma por capas va adelante: con $8$ cortes da $5{,}98$ contra $4{,}74$ de Riemann, porque cada capa pierde a lo sumo $\Delta$ de altura en cada punto, mientras que una columna ancha pierde todo lo que la función sube dentro de ella. Con la función que oscila cada vez más rápido la diferencia crece: el valor es $5{,}1826$ y, con $64$ cortes, a Riemann todavía le faltan $0{,}46$ y a Lebesgue solo $0{,}07$.

### Integrales impropias

La integral de Riemann en intervalos no acotados es un límite: $\int_a^\infty f=\lim_{b\to\infty}\mathcal R\!\int_a^bf$. Si $f\ge0$ es continua, ese límite coincide con $\int_{[a,\infty)}f\,d\lambda$ (finito o infinito); es una consecuencia del teorema de convergencia monótona del capítulo 7, aplicado a $f\mathbf 1_{[a,b_n]}\uparrow f$. Para funciones no negativas, entonces, no hay diferencia. La diferencia aparece cuando la función cambia de signo y la integral impropia converge **gracias a cancelaciones**.

**Ejemplo 6.30**. **Una integral impropia que no es de Lebesgue.** La integral impropia $\int_0^\infty\frac{\sin x}{x}\,dx$ converge: vale $\frac\pi2$. Pero $f(x)=\frac{\sin x}{x}$ **no** es integrable según Lebesgue en $[0,\infty)$, porque $\int|f|\,d\lambda=\infty$. En cada intervalo $[k\pi,(k+1)\pi]$ con $k\ge1$ se tiene $x\le(k+1)\pi$, así que, por el [Teorema 6.26](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-riemann-lebesgue) y la monotonía,

$$
\begin{aligned}\int_{[k\pi,(k+1)\pi]}\frac{|\sin x|}{x}\,d\lambda&\ge\frac1{(k+1)\pi}\int_{k\pi}^{(k+1)\pi}|\sin x|\,dx\\&=\frac{2}{(k+1)\pi}.\end{aligned}
$$

Sumando de $k=1$ a $N$ y usando la aditividad en el dominio, $\int_{[0,\infty)}|f|\,d\lambda\ge\frac2\pi\left(\frac12+\frac13+\cdots+\frac1{N+1}\right)\to\infty$. Las áreas positivas y negativas son, cada una, infinitas. La integral impropia las cancela en un orden fijo (de izquierda a derecha); Lebesgue no acepta resultados que dependan del orden, igual que con la serie armónica alternante.

### Práctica (en el navegador): La cancelación de $\sin x/x$, en Python

En el mismo compilador de Programiz (https://www.programiz.com/python-programming/online-compiler/), pega este programa. Aproxima $\int_0^b\frac{\sin x}{x}\,dx$ y $\int_0^b\frac{|\sin x|}{x}\,dx$ con la regla del punto medio para valores de $b$ cada vez más grandes:

```
import math
def integral(g, a, b, n=200000):
    h = (b - a) / n
    return sum(g(a + (i + 0.5) * h) for i in range(n)) * h
f = lambda x: math.sin(x) / x
print("pi/2 =", round(math.pi / 2, 4))
for b in [10, 100, 1000, 5000]:
    con_signo = integral(f, 0, b)
    absoluta = integral(lambda x: abs(f(x)), 0, b)
    print(b, round(con_signo, 4), round(absoluta, 4))
```

**Qué observar:** la columna con signo se estaciona en $1{,}5708=\pi/2$. La columna con valor absoluto no se detiene: pasa de $5{,}51$ con $b=1000$ a $6{,}54$ con $b=5000$, y cada vez que $b$ se multiplica por $5$ sube cerca de $1{,}02\approx\frac2\pi\ln5$. Crece como un logaritmo, despacio pero sin límite.

## Ejemplos resueltos

**Ejemplo 6.31**. **$\int_0^\infty e^{-x}\,dx$ por capas.** El conjunto donde $e^{-x}\ge y$ es $[0,-\ln y]$ para $0<y\le1$ y es vacío para $y>1$, así que mide $-\ln y$. La suma por capas con $\Delta=1/n$ es $\frac1n\sum_{k=1}^{n}(-\ln\tfrac kn)=-\frac1n\ln\frac{n!}{n^n}$, que por la fórmula de Stirling tiende a $1$. Coincide con la integral impropia $\int_0^\infty e^{-x}\,dx=1$, como debe ser para una función no negativa.

**Ejemplo 6.32**. **Una esperanza discreta.** Lanzas una moneda hasta que sale cara; $X$ es el número de lanzamientos. $P(X=n)=2^{-n}$ y $\mu_X=\sum_n2^{-n}\delta_n$. Por la [Proposición 6.22](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-dirac-conteo), $\mathbb E[X]=\sum_nn\,2^{-n}=2$. Y la desigualdad de Markov da $P(X\ge10)\le\frac2{10}$, mientras que la verdad es $P(X\ge10)=2^{-9}\approx0{,}002$: la cota es cierta pero muy floja, como en el laboratorio.

**Ejemplo 6.33**. **Una esperanza que no existe.** La distribución de Cauchy tiene densidad $p(x)=\frac1{\pi(1+x^2)}$. Para $X$ con esa distribución, $\mathbb E[X^+]=\int_0^\infty\frac{x}{\pi(1+x^2)}\,dx=\lim_{b\to\infty}\frac{\ln(1+b^2)}{2\pi}=\infty$, y por simetría $\mathbb E[X^-]=\infty$. La esperanza de $X$ **no está definida**, aunque la densidad sea simétrica alrededor de $0$ y $\lim_{b\to\infty}\int_{-b}^bxp(x)\,dx=0$. Por eso el promedio de muestras de Cauchy no se estabiliza nunca.

## En la práctica

> **En la práctica.** **Una sola fórmula para todas las esperanzas.** En finanzas, la pérdida de un crédito, el pago de una opción o el rendimiento de una cartera son variables aleatorias, y su precio o su riesgo es una esperanza $\mathbb E[g(X)]=\int g\,dF_X$. Con la integral de Lebesgue–Stieltjes no importa si la distribución es discreta, continua o mixta, como en la pérdida de un crédito: es la misma integral.
>
> **El riesgo empírico es una integral.** En aprendizaje automático, el error de un modelo en los datos $x_1,\dots,x_n$ es $\frac1n\sum_i\ell(x_i)$: la integral de la pérdida $\ell$ con respecto a la **medida empírica** (*empirical measure*) $\frac1n\sum_i\delta_{x_i}$. El error que de verdad importa es la integral de $\ell$ con respecto a la distribución de los datos. Toda la teoría de la generalización compara esas dos integrales.
>
> **Markov y Chebyshev como garantías.** Cuando no se conoce la distribución, Markov y Chebyshev dan garantías que valen para todas. Un banco que solo sabe la pérdida media puede acotar la probabilidad de una pérdida grande, y un algoritmo aleatorio se analiza acotando la probabilidad de que el error supere un umbral. Las cotas más finas de concentración (Hoeffding, Chernoff) son Markov aplicada a funciones bien elegidas, como $e^{sX}$.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Con la medida de Lebesgue, calcula $\int\varphi\,d\lambda$ para $\varphi=3\cdot\mathbf 1_{[0,2]}+\mathbf 1_{[1,4]}+2\cdot\mathbf 1_{\mathbb Q}$. Hazlo de dos maneras: con la representación canónica y con la [Proposición 6.5](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-simple).

**Pista.** Los racionales miden cero, así que el último término no aporta nada. Para la representación canónica, separa $[0,1)$, $[1,2]$ y $(2,4]$, y cuida los racionales de cada tramo.

**Solución.** Con la proposición: $3\cdot2+1\cdot3+2\cdot0=9$. Con la representación canónica, fuera de $\mathbb Q$ la función vale $3$ en $[0,1)$, $4$ en $[1,2]$ y $1$ en $(2,4]$; en los racionales de esos tramos vale $2$ más. Los conjuntos con racionales miden cero, así que $\int\varphi\,d\lambda=3\cdot1+4\cdot1+1\cdot2=9$.

**Ejercicio 6.2** ★☆☆. Sea $\mu=0{,}2\,\delta_1+0{,}5\,\delta_2+0{,}3\,\delta_5$ en $\mathbb R$. Calcula $\int x^2\,d\mu$ y $\int\mathbf 1_{[2,\infty)}\,d\mu$. ¿Qué representan si $\mu$ es la distribución de una variable aleatoria $X$?

**Pista.** Usa la parte 3 de la [Proposición 6.22](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-dirac-conteo): con una medida discreta, integrar es evaluar en los átomos y ponderar.

**Solución.** $\int x^2\,d\mu=0{,}2\cdot1+0{,}5\cdot4+0{,}3\cdot25=9{,}7$ y $\int\mathbf 1_{[2,\infty)}\,d\mu=0{,}5+0{,}3=0{,}8$. Son $\mathbb E[X^2]$ y $P(X\ge2)$: la probabilidad de un evento es la esperanza de su indicadora.

**Ejercicio 6.3** ★★☆. Demuestra que $f(x)=x^{-p}$ es integrable en $[1,\infty)$ con respecto a $\lambda$ si y solo si $p>1$. Usa solo funciones simples, el [Lema 6.10](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#lema-aprox-creciente) y la monotonía.

**Pista.** En $[k,k+1)$, $f$ está entre $(k+1)^{-p}$ y $k^{-p}$. Las escaleras $\sum_{k=1}^N c_k\mathbf 1_{[k,k+1)}$ son simples y crecen con $N$.

**Solución.** Sea $g_N=\sum_{k=1}^Nk^{-p}\mathbf 1_{[k,k+1)}$. Las $g_N$ son simples, crecen y tienden a $g=\sum_{k\ge1}k^{-p}\mathbf 1_{[k,k+1)}\ge f$. Por el lema, $\int g=\lim_N\sum_{k\le N}k^{-p}=\sum_kk^{-p}$, finita si $p>1$, y entonces $\int f\le\int g<\infty$. Si $p\le1$, $f(x)\ge x^{-1}\ge\frac1{k+1}$ en $[k,k+1)$; la simple $\sum_{k=1}^N\frac1{k+1}\mathbf 1_{[k,k+1)}\le f$ tiene integral $\sum_{k=2}^{N+1}\frac1k\to\infty$, y por monotonía $\int f=\infty$.

**Ejercicio 6.4** ★★☆. El rendimiento diario de una cartera tiene media $0{,}05\,\%$ y desviación estándar $1{,}2\,\%$, y no sabes nada más de su distribución.

1. Acota la probabilidad de que el rendimiento se aleje de la media en $4\,\%$ o más.
2. Una pérdida $Y\ge0$ tiene media $2$ millones. Acota $P(Y\ge20)$. ¿Puedes mejorar la cota si además sabes que $\operatorname{Var}(Y)=4$?

**Pista.** Para 1 usa Chebyshev con $t=4$ (en puntos porcentuales). Para 2 usa Markov, y después Chebyshev con $t=18$.

**Solución**

1. $P(|X-0{,}05|\ge4)\le\frac{1{,}2^2}{4^2}=\frac{1{,}44}{16}=0{,}09$.
2. Markov: $P(Y\ge20)\le\frac2{20}=0{,}1$. Con la varianza, $\{Y\ge20\}\subseteq\{|Y-2|\ge18\}$, y Chebyshev da $P(Y\ge20)\le\frac4{18^2}\approx0{,}012$: conocer la varianza mejora la cota unas ocho veces.

**Ejercicio 6.5** ★★☆. Sea $f\in L^1(\mu)$ tal que $\int_Af\,d\mu\ge0$ para todo $A\in\mathcal F$. Demuestra que $f\ge0$ casi en todas partes. Deduce que si $\int_Af=\int_Ag$ para todo $A\in\mathcal F$, con $f,g\in L^1(\mu)$, entonces $f=g$ casi en todas partes.

**Pista.** Toma $A=\{f<0\}$. ¿Cuánto vale $\int_Af$ en términos de $f^-$?

**Solución.** Con $A=\{f<0\}$, $f\mathbf 1_A=-f^-$, así que $0\le\int_Af=-\int f^-$. Entonces $\int f^-=0$, y por la [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero), $f^-=0$ casi en todas partes: $f\ge0$ casi en todas partes. Para la segunda parte, aplica lo anterior a $f-g$ y a $g-f$, usando la linealidad del [Teorema 6.20](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#teo-int-lineal).

**Ejercicio 6.6** ★★☆. Sea $f\in L^1(\mu)$. Demuestra que $\left|\int f\,d\mu\right|=\int|f|\,d\mu$ si y solo si $f\ge0$ casi en todas partes o $f\le0$ casi en todas partes.

**Pista.** Escribe $a=\int f^+$ y $b=\int f^-$, dos números $\ge0$. ¿Cuándo es $|a-b|=a+b$?

**Solución.** Con $a=\int f^+$ y $b=\int f^-$, la igualdad es $|a-b|=a+b$, que para $a,b\ge0$ vale si y solo si $a=0$ o $b=0$. Por la [Proposición 6.15](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-int-cero), $a=0$ equivale a $f^+=0$ casi en todas partes ($f\le0$ c.t.p.) y $b=0$ equivale a $f\ge0$ c.t.p.

**Ejercicio 6.7** ★★☆. Sea $\mu$ la medida de conteo en $\mathbb N$. ¿Es integrable $f(n)=\frac{(-1)^n}{n^2}$? ¿Y $g(n)=\frac{(-1)^n}{\sqrt n}$? Explica la relación entre «integrable con respecto al conteo» y el teorema de reordenamiento de series.

**Pista.** Integrable con respecto al conteo es lo mismo que absolutamente convergente.

**Solución.** $\sum\frac1{n^2}<\infty$, así que $f$ es integrable e $\int f\,d\mu=\sum\frac{(-1)^n}{n^2}=-\frac{\pi^2}{12}$. En cambio $\sum\frac1{\sqrt n}=\infty$: $g$ no es integrable, aunque la serie alternante $\sum\frac{(-1)^n}{\sqrt n}$ converge. Las series absolutamente convergentes son justo las que suman lo mismo en cualquier orden, y la integral de Lebesgue no puede depender de un orden de los puntos; por eso solo acepta esas series.

**Ejercicio 6.8** ★★☆. Sea $f$ la función de Thomae en $[0,1]$. Sin usar el criterio de Lebesgue, demuestra que para cada $\varepsilon>0$ hay una partición con $S(f,P)<\varepsilon$. Concluye que $\mathcal R\!\int_0^1f=0=\int f\,d\lambda$.

**Pista.** Solo hay finitos racionales $\frac pq$ en $[0,1]$ con $\frac1q\ge\varepsilon/2$. Enciérralos en intervalos muy cortos.

**Solución.** Sea $K$ el conjunto finito de puntos de $[0,1]$ donde $f\ge\varepsilon/2$ (racionales con $q\le2/\varepsilon$), con $|K|=r$. Elige una partición en la que los subintervalos que tocan algún punto de $K$ tengan largo total a lo sumo $\frac\varepsilon2$ (basta rodear cada punto con subintervalos de largo menor que $\frac{\varepsilon}{4r}$). En esos subintervalos $M_i\le1$, así que aportan a lo sumo $\frac\varepsilon2$; en los demás, $M_i<\frac\varepsilon2$, y como su largo total no pasa de $1$, aportan menos que $\frac\varepsilon2$. Así $S(f,P)<\varepsilon$, y como $s(f,P)=0$ siempre, $f$ es Riemann integrable con integral $0$. Con Lebesgue: $f=0$ fuera de $\mathbb Q$, que es nulo, así que $\int f\,d\lambda=0$.

**Ejercicio 6.9** ★★★. Sea $L$ la pérdida del crédito del [Ejemplo 6.25](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#ej-esperanza-credito). Calcula $\mathbb E[\min(L,1)]$ (la pérdida esperada cuando un seguro paga todo lo que pasa de $1$) y $P(L\ge3)$. Compara $P(L\ge3)$ con la cota de Markov.

**Pista.** $\min(L,1)$ vale $0$ en el átomo. En la parte continua, parte la integral en $(0,1]$ y $(1,\infty)$.

**Solución.** $\mathbb E[\min(L,1)]=0{,}6\cdot0+\int_0^1x\cdot0{,}4e^{-x}\,dx+\int_1^\infty1\cdot0{,}4e^{-x}\,dx=0{,}4(1-2e^{-1})+0{,}4e^{-1}=0{,}4(1-e^{-1})\approx0{,}253$. Además $P(L\ge3)=\int_3^\infty0{,}4e^{-x}\,dx=0{,}4e^{-3}\approx0{,}020$, y Markov da $\frac{0{,}4}{3}\approx0{,}133$, unas siete veces más.

**Ejercicio 6.10** ★★★. Demuestra la **continuidad absoluta de la integral**: si $f\in L^1(\mu)$, para cada $\varepsilon>0$ existe $\delta>0$ tal que $\mu(A)<\delta$ implica $\int_A|f|\,d\mu<\varepsilon$.

**Pista.** Usa la [Proposición 6.21](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#prop-aprox-simples) con $|f|$: una simple acotada por $M$ que pierde menos de $\varepsilon/2$. En un conjunto chico, la simple aporta a lo sumo $M\mu(A)$.

**Solución.** Por la [Definición 6.7](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html#def-int-positiva) hay una simple $0\le\varphi\le|f|$ con $\int(|f|-\varphi)<\frac\varepsilon2$. Sea $M>0$ una cota de $\varphi$ (toma finitos valores) y $\delta=\frac{\varepsilon}{2M}$. Si $\mu(A)<\delta$,

$$
\int_A|f|=\int_A(|f|-\varphi)+\int_A\varphi\le\int(|f|-\varphi)+M\mu(A)<\frac\varepsilon2+\frac\varepsilon2 .
$$

## Con la IA

### Prompt para la IA: Calcula conmigo por capas

```
Dame una función no negativa en la recta, distinta de x², de e^(−x) y de sen x, cuyos conjuntos «f(x) ≥ y» se puedan describir con fórmulas. Pídeme primero que describa esos conjuntos para cada altura y y que calcule su longitud; después pídeme la suma por capas con capas de grosor 1/n y su límite cuando n crece. Corrige cada paso y al final compara mi resultado con la integral de Riemann de la misma función.
```

### Prompt para la IA: ¿Integrable o no?

```
Voy a decidir si varias funciones son integrables según Lebesgue: sen(x)/x en [0, ∞), 1/√x en (0, 1], la indicadora de los racionales en toda la recta, (−1)ⁿ/n con la medida de conteo en los naturales y x·sen(1/x) en (0, 1]. Para cada una te daré mi respuesta y mi argumento. No me des la respuesta antes; dime solo si mi argumento tiene un hueco y en qué paso.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la integral de Henstock–Kurzweil (o integral de calibre) y por qué integra $\sin x/x$ en $[0,\infty)$ y todas las derivadas, cosa que Lebesgue no hace?
   Pista: busca «gauge integral».
2. ¿Por qué las funciones continuas con soporte compacto son densas en $L^1(\lambda)$? ¿Qué papel juega la regularidad de la medida de Lebesgue?
   Pista: empieza por aproximar la indicadora de un conjunto medible de medida finita.
3. ¿Qué es la integral de Daniell y cómo construye la integral sin construir antes una medida?
4. ¿Qué es la integral estocástica de Itô y por qué no se puede definir como una integral de Lebesgue–Stieltjes trayectoria por trayectoria?
   Pista: fíjate en la variación de las trayectorias del movimiento browniano.
5. ¿Qué dicen exactamente las desigualdades de Hoeffding y de Chernoff, y qué hipótesis piden sobre las variables (independencia, acotación) que Markov y Chebyshev no piden?

## Pruébate

### Pruébate

- **¿Cuánto vale $\int\mathbf 1_A\,d\mu$?**
  Respuesta: $\mu(A)$: la integral de una indicadora es la medida del conjunto.
- **Si $\int f\,d\mu=0$ y $f\ge0$, ¿tiene que ser $f$ la función cero?**
  Respuesta: No: solo es cero casi en todas partes. Por ejemplo, $\mathbf 1_{\mathbb Q}$ con la medida de Lebesgue.
- **¿Por qué $\sin x/x$ no es integrable según Lebesgue en $[0,\infty)$ si su integral impropia converge?**
  Respuesta: Porque $\int|\sin x|/x\,dx=\infty$: Lebesgue exige convergencia absoluta, y la impropia converge solo por cancelaciones en un orden fijo.
- **¿Cuánto vale $\int f\,d\delta_3$?**
  Respuesta: $f(3)$: integrar con una Dirac es evaluar.
- **Si $X\ge0$ y $\mathbb E[X]=5$, ¿qué puedes decir de $P(X\ge50)$?**
  Respuesta: Que es a lo sumo $0{,}1$, por la desigualdad de Markov.
- **¿Toda función Riemann integrable en $[a,b]$ es Lebesgue integrable? ¿Y al revés?**
  Respuesta: Sí, y las integrales coinciden. Al revés no: $\mathbf 1_{\mathbb Q}$ es Lebesgue integrable y no es Riemann integrable.

---

# Teoremas de convergencia

*Si las funciones se acercan a una función límite, ¿sus áreas se acercan al área del límite? No siempre: el área se puede escapar por arriba, hacia el infinito o aplanándose. Tres teoremas dicen cuándo no se escapa, y con ellos se puede pasar el límite, la suma infinita y la derivada dentro de la integral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.

## La idea: ¿el límite entra a la integral?

En el capítulo 6 aprendimos a integrar funciones medibles. Ahora viene la pregunta que hace a la integral de Lebesgue tan útil: si una sucesión de funciones $f_n$ se acerca a una función $f$, ¿se acercan también sus integrales?

$$
\lim_{n}\int f_n\,d\mu\ \overset{?}{=}\ \int \lim_{n} f_n\,d\mu
$$

Esta pregunta aparece cada vez que calculamos algo como límite de cosas más simples. Por ejemplo, la integral como límite de funciones simples, el valor esperado de una variable aleatoria aproximada por simulaciones o la derivada de una integral, que también es un límite (de cocientes). La respuesta es «muchas veces sí, pero no siempre». Lo interesante es entender **por qué** puede fallar.

> **Imagínalo así.** Piensa en la gráfica de $f_n$ como un montón de arena con un kilo de arena encima: la integral es la cantidad de arena. Cada noche el viento cambia la forma del montón. En cada punto $x$, la altura de la arena se estabiliza, y la forma límite es $f$. ¿Queda todo el kilo en el montón final? No necesariamente. La arena se puede perder de tres maneras:
>
> - **por arriba**: se apila en una torre cada vez más alta y delgada que, al final, ocupa un solo punto;
> - **hacia el infinito**: el montón entero se va caminando hacia la derecha y ningún punto fijo lo ve pasar para siempre;
> - **esparciéndose**: se extiende en una capa cada vez más fina sobre un terreno cada vez más grande, tan fina que en el límite su altura es cero en todas partes.
>
> En los tres casos cada punto termina viendo altura cero, pero en cada noche hay un kilo de arena. Los teoremas de este capítulo dicen qué hay que pedir para que la arena no se escape.

> **Laboratorio interactivo: La masa que se escapa**
>
> Elige una sucesión y mueve $n$. La zona sombreada es $f_n$ y su área es $\int f_n$. La línea verde es el límite punto a punto, $f=\lim f_n$, y la punteada es la **mayorante** más pequeña, $\sup_k f_k$: la menor función que queda por encima de todas las $f_k$. Abajo, cada punto es el área $\int f_k$; la línea es el área del límite. En las tres primeras sucesiones la mayorante tiene área infinita y la masa se escapa. En la última, la mayorante tiene área finita y las áreas sí llegan al área del límite.
>
> Se usa en la página: https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#07-lab-1

### Los tres contraejemplos clásicos

Escribimos ahora los tres montones de arena con fórmulas. En los tres la medida es la de Lebesgue $\lambda$ en $\mathbb R$, cada $f_n$ es una función simple no negativa con $\int f_n\,d\lambda=1$ y el límite punto a punto es la función cero.

**Ejemplo 7.1** (la masa se escapa por arriba). Sea $f_n=n\,\mathbf 1_{(0,1/n)}$: un rectángulo de base $1/n$ y altura $n$. Su integral es $n\cdot\frac1n=1$ para todo $n$. Para cada $x$, $f_n(x)\to0$: si $x\le0$, $f_n(x)=0$ siempre; si $x>0$, en cuanto $1/n\le x$ el punto queda fuera del rectángulo y $f_n(x)=0$ desde ahí. Entonces

$$
\lim_n\int f_n=1\ \ne\ 0=\int\lim_n f_n .
$$

El punto $0$ no está en ningún rectángulo, porque el intervalo es abierto. Si usáramos $[0,1/n]$, el límite valdría $+\infty$ en $0$ y $0$ en los demás puntos, y su integral seguiría siendo $0$: cambiar una función en un punto no cambia su integral.

**Ejemplo 7.2** (la masa se escapa hacia el infinito). Sea $f_n=\mathbf 1_{[n,n+1]}$: un cuadrado de lado $1$ que avanza hacia la derecha. Su integral es $1$. Para cada $x$ fijo, en cuanto $n>x$ el cuadrado ya pasó y $f_n(x)=0$. Otra vez $\lim\int f_n=1$ y $\int\lim f_n=0$.

**Ejemplo 7.3** (la masa se esparce). Sea $f_n=\frac1n\,\mathbf 1_{[0,n]}$: un rectángulo de altura $1/n$ y base $n$. Su integral es $1$. Ahora la convergencia es **uniforme** (*uniform convergence*, la distancia máxima entre $f_n$ y el límite tiende a cero): $\sup_x|f_n(x)-0|=\frac1n\to0$. Aun así, $\lim\int f_n=1\ne0=\int\lim f_n$.

Este ejemplo sorprende a quien viene de la integral de Riemann, porque allí se aprende que la convergencia uniforme permite cambiar el límite y la integral. Eso es cierto en un intervalo **acotado** $[a,b]$, donde $\left|\int_a^b f_n-\int_a^b f\right|\le (b-a)\sup|f_n-f|$. En una región de medida infinita, la convergencia uniforme no alcanza.

Fíjate en algo que comparten los tres: en todos, el área del límite es **menor** que el límite de las áreas. Para funciones no negativas la masa solo se puede perder, nunca aparecer de la nada. Esa observación se convierte en el lema de Fatou, más abajo.

## Lo que usamos del capítulo 6 y algunas definiciones

Trabajamos en un espacio de medida $(\Omega,\mathcal F,\mu)$ [Definición 3.9](https://aaramirez.github.io/medida/03-medidas.html.html#def-espacio-medida). Del capítulo 5 usamos que el supremo, el ínfimo, el límite superior, el límite inferior y el límite de una sucesión de funciones medibles son medibles, y que toda función medible $f\ge0$ es el límite de una sucesión creciente de funciones simples $0\le s_1\le s_2\le\cdots$. Del capítulo 6 usamos:

- para una función simple $s=\sum_{i=1}^m a_i\mathbf 1_{A_i}\ge0$, $\int s\,d\mu=\sum_i a_i\,\mu(A_i)$, y esta integral es lineal: $\int(as+bt)\,d\mu=a\int s\,d\mu+b\int t\,d\mu$ para $a,b\ge0$;
- para $f\ge0$ medible, $\int f\,d\mu=\sup\left\{\int s\,d\mu:\ s \text{ simple},\ 0\le s\le f\right\}$, un número en $[0,\infty]$;
- la **monotonía**: si $0\le f\le g$, entonces $\int f\,d\mu\le\int g\,d\mu$;
- $\int_A f\,d\mu=\int f\,\mathbf 1_A\,d\mu$; $f$ es **integrable** si $\int|f|\,d\mu<\infty$, y entonces $\int f\,d\mu=\int f^+\,d\mu-\int f^-\,d\mu$, que es lineal y cumple $\left|\int f\,d\mu\right|\le\int|f|\,d\mu$;
- si $\mu(N)=0$, entonces $\int_N f\,d\mu=0$. Por eso, si $f=g$ casi en todas partes [Definición 3.34](https://aaramirez.github.io/medida/03-medidas.html.html#def-ctp), las dos tienen la misma integral.

**Definición 7.4** (sucesión creciente de funciones). Una sucesión de funciones $f_n:\Omega\to[0,\infty]$ es **creciente** si $f_1(x)\le f_2(x)\le\cdots$ para todo $x\in\Omega$. Su límite $f(x)=\lim_n f_n(x)=\sup_n f_n(x)$ existe siempre (puede valer $+\infty$) y se escribe $f_n\uparrow f$.

**Ejemplo 7.5**. Las **truncaciones** (*truncations*) $f_n=\min(f,n)$ de una función $f\ge0$ crecen hacia $f$: en cada punto, cortar el valor en $n$ y después en $n+1$ solo puede subirlo. Por ejemplo, $f_n(x)=\min\!\left(\frac1{\sqrt x},n\right)$ en $(0,1]$ sube hasta $\frac1{\sqrt x}$. También crecen las funciones con un dominio que se agranda: $f_n=e^{-x}\mathbf 1_{[0,n]}\uparrow e^{-x}\mathbf 1_{[0,\infty)}$.

**Contraejemplo.** La sucesión $\mathbf 1_{[n,n+1]}$ del [Ejemplo 7.2](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#ej7-derecha) no es creciente: en $x=1{,}5$ vale $1$ cuando $n=1$ y $0$ después. Tampoco lo es $n\mathbf 1_{(0,1/n)}$: en $x=0{,}4$ vale $1$, $2$ y luego $0$.

**Definición 7.6** (mayorante integrable). Una sucesión de funciones medibles $f_n$ está **dominada** (*dominated*) si existe una función integrable $g\ge0$, llamada **mayorante integrable** (*integrable majorant* o *dominating function*), tal que $|f_n(x)|\le g(x)$ para todo $n$ y casi todo $x$.

La mayorante es un techo **fijo**: no depende de $n$. Si existe una, también es mayorante la más pequeña posible, $\sup_n|f_n|$, y tiene integral menor o igual. Por eso, para saber si una sucesión está dominada basta calcular $\int\sup_n|f_n|\,d\mu$ y ver si es finita.

**Ejemplo 7.7**. Sea $f_n(x)=\left(1+\frac{x^2}{n}\right)^{-n}$ en $\mathbb R$. Por el binomio, $\left(1+\frac{x^2}{n}\right)^n\ge1+n\cdot\frac{x^2}{n}=1+x^2$, así que

$$
0\le f_n(x)\le\frac1{1+x^2}=g(x),
$$

y $\int_{\mathbb R}g\,d\lambda=\pi<\infty$. La sucesión está dominada. Es la cuarta opción del laboratorio: ahí sí se cumple $\int f_n\to\int e^{-x^2}\,dx=\sqrt\pi$.

**Contraejemplo.** Ninguno de los tres contraejemplos clásicos está dominado. Para el pico, si $0<x<1$, $\sup_n n\mathbf 1_{(0,1/n)}(x)$ es el mayor $n$ con $n<1/x$, que es mayor que $\frac1x-1$, y $\int_0^1\left(\frac1x-1\right)dx=\infty$. Para el cuadrado que camina, $\sup_n\mathbf 1_{[n,n+1]}=\mathbf 1_{[1,\infty)}$, con integral infinita. El caso del rectángulo que se aplana se resuelve en el ejercicio 7.3.

## El teorema de convergencia monótona

El primer teorema dice que, si la arena **solo se agrega** (la sucesión crece), no se puede perder nada. Es el pilar de todo el capítulo.

**Teorema 7.8** (convergencia monótona, Beppo Levi). Sea $(f_n)$ una sucesión creciente de funciones medibles $f_n:\Omega\to[0,\infty]$ y sea $f=\lim_n f_n$. Entonces $f$ es medible y

$$
\lim_{n\to\infty}\int f_n\,d\mu=\int f\,d\mu .
$$

Los dos lados pueden valer $+\infty$.

En inglés se llama *monotone convergence theorem* (MCT). Beppo Levi lo publicó en 1906.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-monotona).** **Idea:** la desigualdad «$\le$» es gratis, por la monotonía. Para «$\ge$» tomamos una función simple $s$ por debajo de $f$ y vemos que las $f_n$ terminan por encima de casi toda $s$; la continuidad de la medida hace el resto.

$f$ es medible porque es el supremo de funciones medibles. Como $f_n\le f_{n+1}\le f$, la monotonía da $\int f_n\le\int f_{n+1}\le\int f$. La sucesión de números $\int f_n\,d\mu$ es creciente, así que tiene un límite $L\in[0,\infty]$, y $L\le\int f\,d\mu$.

Falta ver que $L\ge\int f\,d\mu$. Por la definición de la integral, basta probar que $L\ge\int s\,d\mu$ para toda función simple $s=\sum_{i=1}^m a_i\mathbf 1_{A_i}$ con $0\le s\le f$, donde los $A_i$ son disjuntos y $a_i\ge0$. Fijamos un número $c$ con $0<c<1$ y definimos

$$
E_n=\{x\in\Omega:\ f_n(x)\ge c\,s(x)\}.
$$

- Cada $E_n$ es medible, porque $f_n-cs$ es medible (donde $f_n=\infty$, $x$ está en $E_n$).
- Los $E_n$ crecen, porque $f_n\le f_{n+1}$.
- Su unión es $\Omega$. Si $s(x)=0$, entonces $x\in E_1$. Si $s(x)>0$, entonces $f(x)\ge s(x)>c\,s(x)$, y como $f_n(x)\uparrow f(x)$, desde algún $n$ se cumple $f_n(x)\ge c\,s(x)$. **Aquí se usa que $c<1$**: con $c=1$, $f_n(x)$ podría acercarse a $s(x)=f(x)$ sin alcanzarlo nunca.

Ahora, como $f_n\ge f_n\mathbf 1_{E_n}\ge c\,s\,\mathbf 1_{E_n}$, la monotonía da

$$
\begin{aligned}\int f_n\,d\mu&\ge c\int s\,\mathbf 1_{E_n}\,d\mu\\&=c\sum_{i=1}^m a_i\,\mu(A_i\cap E_n).\end{aligned}
$$

Cuando $n\to\infty$, $A_i\cap E_n\uparrow A_i$, y por la continuidad de la medida [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida), $\mu(A_i\cap E_n)\to\mu(A_i)$. Así que $L\ge c\sum_i a_i\mu(A_i)=c\int s\,d\mu$. Como esto vale para todo $c<1$, haciendo $c\to1$ queda $L\ge\int s\,d\mu$. Tomando el supremo sobre $s$, $L\ge\int f\,d\mu$.

∎

Es el mismo argumento que el capítulo 6 usó para sucesiones de funciones simples; lo nuevo es que ahora las $f_n$ son medibles cualesquiera. La demostración no pide que las $f_n$ sean integrables ni que $\int f$ sea finita. Si alguna $\int f_n$ vale $\infty$, las siguientes también, y el teorema dice $\infty=\infty$.

> **Laboratorio interactivo: Convergencia monótona: el área sube hasta el límite**
>
> Elige una sucesión creciente $f_n\uparrow f$ y mueve $n$. Arriba ves $f_n$ sombreada, la anterior $f_{n-1}$ en gris y el límite $f$ en verde. Abajo, cada barra es el área $\int f_k$: las barras nunca bajan y se acercan al área de $f$. En las dos últimas opciones $\int f=\infty$ y las barras crecen sin techo, como dice el teorema.
>
> Se usa en la página: https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#07-lab-2

**Ejemplo 7.9**. Calculemos $\int_{(0,1]}x^{-1/2}\,d\lambda$ con truncaciones. La función $f_n=\min(x^{-1/2},n)$ vale $n$ en $(0,1/n^2]$ y $x^{-1/2}$ en $(1/n^2,1]$. Es continua y acotada en $[0,1]$, así que su integral de Lebesgue coincide con la de Riemann (capítulo 6). El tramo constante aporta $n\cdot\frac1{n^2}=\frac1n$:

$$
\begin{aligned}\int f_n\,d\lambda&=\frac1n+\int_{1/n^2}^1x^{-1/2}\,dx\\&=\frac1n+2-\frac2n=2-\frac1n .\end{aligned}
$$

Como $f_n\uparrow x^{-1/2}$, el teorema de convergencia monótona da $\int_{(0,1]}x^{-1/2}\,d\lambda=\lim(2-\frac1n)=2$. Es el mismo valor que la integral impropia de Riemann, pero aquí no hubo que definir nada nuevo: la función no acotada se integra igual que las demás.

Con $x^{-1}$ el mismo cálculo da $\int\min(x^{-1},n)\,d\lambda=1+\ln n\to\infty$, así que $\int_{(0,1]}x^{-1}\,d\lambda=\infty$.

**Ejemplo 7.10**. **Si la sucesión decrece, el teorema puede fallar.** Sea $f_n=\mathbf 1_{[n,\infty)}$. Es decreciente, y $f_n\downarrow0$ porque cada $x$ queda fuera en cuanto $n>x$. Pero $\int f_n\,d\lambda=\lambda([n,\infty))=\infty$ para todo $n$: $\lim\int f_n=\infty\ne0=\int\lim f_n$. Para sucesiones decrecientes hace falta que alguna $\int f_n$ sea finita (ejercicio 7.4).

### Consecuencias: linealidad y series

El teorema de convergencia monótona traslada a todas las funciones no negativas lo que ya sabíamos de las funciones simples. La linealidad ya apareció en el capítulo 6, probada con la sucesión diádica; ahora sale con **cualquier** sucesión de simples que suba hasta $f$, y en una línea.

**Corolario 7.11** (linealidad para funciones no negativas). Si $f,g:\Omega\to[0,\infty]$ son medibles y $a,b\ge0$, entonces $\displaystyle\int(af+bg)\,d\mu=a\int f\,d\mu+b\int g\,d\mu$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-linealidad).** **Idea:** la igualdad vale para funciones simples; se aproxima por debajo y se pasa al límite con convergencia monótona.

Por el capítulo 5 hay funciones simples $0\le s_k\uparrow f$ y $0\le t_k\uparrow g$. Entonces $as_k+bt_k$ es simple, crece y tiende a $af+bg$. Por la linealidad para funciones simples, $\int(as_k+bt_k)\,d\mu=a\int s_k\,d\mu+b\int t_k\,d\mu$. Aplicando el [Teorema 7.8](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-monotona) a las tres sucesiones, el lado izquierdo tiende a $\int(af+bg)\,d\mu$ y el derecho a $a\int f\,d\mu+b\int g\,d\mu$.

∎

**Corolario 7.12** (series de funciones no negativas). Si $f_n:\Omega\to[0,\infty]$ son medibles, entonces

$$
\int\sum_{n=1}^\infty f_n\,d\mu=\sum_{n=1}^\infty\int f_n\,d\mu .
$$

**Demostración · [Corolario 7.12](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-series).** **Idea:** una serie de términos no negativos es el límite de sus sumas parciales, que crecen.

Las sumas parciales $S_N=\sum_{n=1}^Nf_n$ crecen hacia $\sum_{n=1}^\infty f_n$. Por el [Corolario 7.11](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-linealidad), $\int S_N\,d\mu=\sum_{n=1}^N\int f_n\,d\mu$. Por el [Teorema 7.8](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-monotona), el lado izquierdo tiende a $\int\sum f_n\,d\mu$ y el derecho a $\sum\int f_n\,d\mu$.

∎

Para series, la integral de Riemann exige convergencia uniforme y cuentas de restos. Con la de Lebesgue, si los términos son no negativos, **la suma y la integral se intercambian siempre**, sin ninguna condición.

**Ejemplo 7.13** (una integral que vale π²/6). Calculemos $\displaystyle\int_0^\infty\frac{x}{e^x-1}\,dx$. Para $x>0$, la serie geométrica da $\frac1{e^x-1}=\frac{e^{-x}}{1-e^{-x}}=\sum_{k\ge1}e^{-kx}$, así que

$$
\frac{x}{e^x-1}=\sum_{k=1}^\infty x\,e^{-kx},
$$

con todos los términos mayores o iguales que cero. Integrando por partes, $\int_0^\infty x e^{-kx}\,dx=\frac1{k^2}$. Esa cuenta usa la integral de Riemann en $[0,b]$, que coincide con la de Lebesgue, y la hace llegar a $[0,\infty)$ la convergencia monótona, con $x e^{-kx}\mathbf 1_{[0,b]}\uparrow xe^{-kx}\mathbf 1_{[0,\infty)}$ cuando $b\uparrow\infty$. Por el [Corolario 7.12](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-series),

$$
\int_0^\infty\frac{x}{e^x-1}\,dx=\sum_{k=1}^\infty\frac1{k^2}=\frac{\pi^2}{6} .
$$

Es decir, alrededor de $1{,}6449$.

### Una medida hecha con una integral

Si $f\ge0$ es una densidad, «el área bajo $f$ sobre $A$» es una manera de medir el conjunto $A$. El teorema de convergencia monótona garantiza que esa manera de medir es una medida de verdad.

**Definición 7.14** (medida con densidad). Sea $f:\Omega\to[0,\infty]$ medible. La **medida con densidad** $f$ (*measure with density*) respecto de $\mu$ es

$$
\nu(A)=\int_A f\,d\mu=\int f\,\mathbf 1_A\,d\mu
$$

para cada $A\in\mathcal F$. Se escribe $d\nu=f\,d\mu$ y se dice que $f$ es la densidad de $\nu$.

**Ejemplo 7.15**. Con $f(x)=\frac1{\sqrt{2\pi}}e^{-x^2/2}$ y $\mu=\lambda$, la medida $\nu(A)=\int_Af\,d\lambda$ es la ley normal estándar: $\nu(A)$ es la probabilidad de que una variable normal caiga en $A$. Con $f=\mathbf 1_{[0,1]}$ se obtiene la ley uniforme en $[0,1]$.

**Contraejemplo.** La medida de Dirac $\delta_0$ [Ejemplo 3.15](https://aaramirez.github.io/medida/03-medidas.html.html#ej-dirac) no tiene densidad respecto de $\lambda$. Si existiera una $f$ con $\delta_0(A)=\int_Af\,d\lambda$, entonces con $A=\{0\}$ tendríamos $1=\delta_0(\{0\})=\int_{\{0\}}f\,d\lambda=0$, porque $\{0\}$ tiene medida de Lebesgue cero.

**Proposición 7.16**. La función $\nu$ de la [Definición 7.14](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#def7-densidad) es una medida en $(\Omega,\mathcal F)$. Además, si $\mu(A)=0$, entonces $\nu(A)=0$.

**Demostración · [Proposición 7.16](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#prop7-densidad).** **Idea:** la indicadora de una unión disjunta es la suma de las indicadoras, y la integral de una suma no negativa es la suma de las integrales.

$\nu(A)\ge0$ porque $f\mathbf 1_A\ge0$, y $\nu(\varnothing)=\int0\,d\mu=0$. Si $A_1,A_2,\dots$ son disjuntos y $A=\bigcup_kA_k$, cada punto de $A$ está en un solo $A_k$, así que $\mathbf 1_A=\sum_k\mathbf 1_{A_k}$ y $f\mathbf 1_A=\sum_kf\mathbf 1_{A_k}$. Por el [Corolario 7.12](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-series),

$$
\begin{aligned}\nu(A)&=\int\sum_kf\mathbf 1_{A_k}\,d\mu\\&=\sum_k\int f\mathbf 1_{A_k}\,d\mu=\sum_k\nu(A_k),\end{aligned}
$$

que es la σ-aditividad [(3.1)](https://aaramirez.github.io/medida/03-medidas.html.html#eq:sigma-aditiva). Por último, si $\mu(A)=0$, la integral sobre un conjunto nulo vale cero, así que $\nu(A)=0$.

∎

La última propiedad, «lo que $\mu$ no ve, $\nu$ tampoco lo ve», tiene nombre: $\nu$ es **absolutamente continua** (*absolutely continuous*) respecto de $\mu$. El teorema de Radon–Nikodym, en el capítulo 9, dice que, en espacios σ-finitos, esa propiedad caracteriza a las medidas con densidad: si $\nu$ no ve lo que $\mu$ no ve, entonces $\nu$ tiene una densidad.

## El lema de Fatou: la masa solo se puede perder

¿Qué podemos decir si la sucesión no es monótona, como en los tres contraejemplos? En los tres la masa se perdía y nunca aparecía. El lema de Fatou dice que eso pasa siempre con funciones no negativas: el área del límite nunca supera el límite de las áreas. Como $\lim\int f_n$ puede no existir, se usa el límite inferior.

**Lema 7.17** (Fatou). Si $f_n:\Omega\to[0,\infty]$ son medibles, entonces

$$
\int\liminf_{n\to\infty} f_n\ \le\ \liminf_{n\to\infty}\int f_n ,
$$

donde las dos integrales son respecto de $\mu$.

En inglés, *Fatou's lemma*. Pierre Fatou lo probó en 1906.

**Demostración · [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou).** **Idea:** el «piso» de las colas, $g_n=\inf_{k\ge n}f_k$, crece hacia $\liminf f_n$, así que convergencia monótona se aplica a él. Y el piso queda por debajo de cada $f_k$ de su cola.

Sea $g_n=\inf_{k\ge n}f_k$. Cada $g_n$ es medible y no negativa, la sucesión $(g_n)$ es creciente (al quitar términos, el ínfimo sube) y, por la definición de límite inferior [Definición 1.1](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-num), $g_n\uparrow\liminf_k f_k$. Por el [Teorema 7.8](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-monotona),

$$
\int\liminf_k f_k\,d\mu=\lim_{n\to\infty}\int g_n\,d\mu .
$$

Por otro lado, $g_n\le f_k$ para todo $k\ge n$, así que $\int g_n\,d\mu\le\int f_k\,d\mu$ para todo $k\ge n$, y por lo tanto $\int g_n\,d\mu\le\inf_{k\ge n}\int f_k\,d\mu$. Tomando límite cuando $n\to\infty$, el lado derecho tiende a $\liminf_k\int f_k\,d\mu$. Juntando las dos cosas, sale la desigualdad del [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou).

∎

### La desigualdad puede ser estricta

Los tres contraejemplos clásicos ya muestran una desigualdad estricta: $0<1$. Un ejemplo todavía más simple no necesita nada que se escape. Basta con que la sucesión **no se decida** entre dos formas.

**Ejemplo 7.18** (dos formas que se turnan). Sea $f_n=\mathbf 1_{[0,1]}$ si $n$ es par y $f_n=\mathbf 1_{[1,2]}$ si $n$ es impar. Cada $\int f_n\,d\lambda=1$, así que $\liminf\int f_n=1$. En cada punto, el límite inferior de una sucesión que alterna entre dos valores es el menor de los dos: $\liminf f_n=\min(\mathbf 1_{[0,1]},\mathbf 1_{[1,2]})=\mathbf 1_{\{1\}}$, cuya integral es $0$. Entonces $\int\liminf f_n=0$, mientras que $\liminf\int f_n=1$: la desigualdad es estricta.

La pérdida sale de que el piso punto a punto elige, en cada $x$, la forma que **ahí** es más baja. En general, si $f_n$ alterna entre $u$ y $v$, el lema dice $\int\min(u,v)\le\min\left(\int u,\int v\right)$, y la diferencia es el área en la que «cada forma pierde» frente a la otra.

> **Laboratorio interactivo: Fatou con dos formas que se turnan**
>
> La sucesión alterna: $f_n=u$ si $n$ es impar y $f_n=v$ si $n$ es par. Mueve el centro y la altura de cada forma, y el ancho común. La zona verde es $\liminf f_n=\min(u,v)$. La lectura compara $\int\liminf f_n$ con $\liminf\int f_n=\min\left(\int u,\int v\right)$. Busca una posición en la que la diferencia sea cero: pasa solo cuando una forma queda entera debajo de la otra.
>
> Se usa en la página: https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#07-lab-3

### Fatou necesita funciones no negativas

**Ejemplo 7.19**. Con $f_n=-n\,\mathbf 1_{(0,1/n)}$ (el pico, pero hacia abajo), $\liminf f_n=0$ y $\int f_n\,d\lambda=-1$. La desigualdad de Fatou diría $0\le-1$, que es falso. Aquí la masa negativa se escapa y el área del límite queda **por encima**. Lo que falla es que ninguna función integrable queda por debajo de todas las $f_n$.

Lo que se necesita, en realidad, es un piso integrable. El corolario siguiente lo dice, junto con su versión al revés.

**Corolario 7.20** (Fatou con un piso o con un techo integrable). Sea $h$ una función integrable y sean $f_n$ medibles.

1. Si $f_n\ge-h$ para todo $n$, entonces $\int\liminf f_n\,d\mu\le\liminf\int f_n\,d\mu$.
2. Si $f_n\le h$ para todo $n$, entonces $\limsup\int f_n\,d\mu\le\int\limsup f_n\,d\mu$ (**Fatou al revés**, *reverse Fatou lemma*).

**Demostración · [Corolario 7.20](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-fatou-cota).** **Idea:** sumarle $h$ a la sucesión la vuelve no negativa, y como $\int h$ es finita se puede restar al final.

1. Las funciones $f_n+h\ge0$ cumplen el [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou), y $\liminf(f_n+h)=\liminf f_n+h$. Como $h$ es integrable, $\int(f_n+h)=\int f_n+\int h$ con $\int h$ finito (la integral de $f_n$ existe porque $f_n^-\le h$). Así, $\int\liminf f_n+\int h\le\liminf\int f_n+\int h$, y restamos el número finito $\int h$.
2. Se aplica la parte 1 a $-f_n\ge-h$, usando que $\liminf(-x_n)=-\limsup x_n$.

∎

## El teorema de convergencia dominada

Ahora juntamos las dos versiones de Fatou. Si la sucesión tiene a la vez un piso y un techo integrables, es decir, $|f_n|\le g$, el área no se puede perder ni ganar. Es el teorema más usado de la teoría de la integración.

**Teorema 7.21** (convergencia dominada, Lebesgue). Sean $f_n$ y $f$ funciones medibles de $\Omega$ en $\mathbb R$ tales que $f_n(x)\to f(x)$ para todo $x$. Si existe una función integrable $g:\Omega\to[0,\infty)$ con $|f_n|\le g$ para todo $n$, entonces $f$ es integrable,

$$
\begin{gathered}\lim_{n\to\infty}\int|f_n-f|\,d\mu=0,\\ \lim_{n\to\infty}\int f_n\,d\mu=\int f\,d\mu .\end{gathered}
$$

En inglés, *dominated convergence theorem* (DCT). Se debe a Henri Lebesgue.

**Demostración · [Teorema 7.21](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-dominada).** **Idea:** la función $2g-|f_n-f|$ es no negativa y tiende a $2g$. Fatou dice que su área no puede «ganar» en el límite, y eso obliga a que $\int|f_n-f|$ tienda a cero.

Haciendo $n\to\infty$ en $|f_n|\le g$ queda $|f|\le g$, así que $f$ es integrable. Además $|f_n-f|\le|f_n|+|f|\le2g$, y las funciones $h_n=2g-|f_n-f|$ son medibles, no negativas, y tienden a $2g$ en cada punto. Por el [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou),

$$
\begin{aligned}\int2g\,d\mu&=\int\liminf h_n\,d\mu\le\liminf\int h_n\,d\mu\\&=\int2g\,d\mu-\limsup\int|f_n-f|\,d\mu .\end{aligned}
$$

En la igualdad de la derecha usamos que $\int h_n=\int2g-\int|f_n-f|$, que vale porque $\int2g$ es finito, y que $\liminf(a-x_n)=a-\limsup x_n$. Como $\int2g\,d\mu$ es un número finito, se puede restar de los dos lados: $\limsup\int|f_n-f|\,d\mu\le0$. Una sucesión de números no negativos con $\limsup\le0$ tiende a $0$. Por último,

$$
\begin{aligned}\left|\int f_n\,d\mu-\int f\,d\mu\right|&=\left|\int(f_n-f)\,d\mu\right|\\&\le\int|f_n-f|\,d\mu\to0 .\end{aligned}
$$

∎

*Diagrama: Cómo se apoyan los teoremas del capítulo. Convergencia monótona es el cimiento. Fatou la usa sobre el piso de las colas, y convergencia dominada usa Fatou dos veces, por arriba y por abajo. De convergencia dominada salen los corolarios que se usan en la práctica.* ([ver el diagrama](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#07-cadena))

Vuelve al primer laboratorio y elige la sucesión dominada: el teorema garantiza que los puntos del área llegan a la línea. En las otras tres, la mayorante mínima tiene área infinita y el teorema no se aplica. Por eso pueden fallar.

### Versiones casi en todas partes

Lo que pasa en un conjunto de medida cero no afecta a ninguna integral. Por eso todas las hipótesis anteriores bastan **casi en todas partes**.

**Corolario 7.22** (versiones c.t.p.). 1. **Monótona:** si $f_n\ge0$ son medibles, $f_n\le f_{n+1}$ c.t.p. para cada $n$, y $f_n\to f$ c.t.p. con $f$ medible, entonces $\int f_n\,d\mu\to\int f\,d\mu$.
2. **Fatou:** si $f_n\ge0$ c.t.p., vale la desigualdad del [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou).
3. **Dominada:** si $f$ y las $f_n$ son medibles, $f_n\to f$ c.t.p., y $|f_n|\le g$ c.t.p. para cada $n$ con $g$ integrable, entonces $f$ es integrable, $\int|f_n-f|\,d\mu\to0$ y $\int f_n\,d\mu\to\int f\,d\mu$.

**Demostración · [Corolario 7.22](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-ctp).** **Idea:** se juntan todos los conjuntos malos en un solo conjunto nulo, se borran (se pone la función igual a cero ahí) y se aplica el teorema en todas partes.

Hacemos el caso de convergencia dominada; los otros son iguales. Para cada $n$, sea $N_n$ el conjunto nulo donde falla $|f_n|\le g$. Sea $N_0$ el conjunto nulo donde $f_n$ no tiende a $f$ y $N_\infty=\{g=\infty\}$, que es nulo porque $g$ es integrable. La unión numerable $N=N_0\cup N_\infty\cup\bigcup_nN_n$ es nula, por la subaditividad. Las funciones $\tilde f_n=f_n\mathbf 1_{N^c}$, $\tilde f=f\mathbf 1_{N^c}$ y $\tilde g=g\mathbf 1_{N^c}$ cumplen las hipótesis del [Teorema 7.21](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-dominada) en todo punto, y tienen las mismas integrales que $f_n$, $f$ y $g$, porque solo cambian en $N$.

∎

En un espacio que no es completo [Definición 3.36](https://aaramirez.github.io/medida/03-medidas.html.html#def-completa), el límite c.t.p. de funciones medibles podría no ser medible. Por eso el enunciado pide que $f$ sea medible. En $(\mathbb R,\mathcal L,\lambda)$ esa hipótesis sobra.

### Convergencia acotada en medidas finitas

Cuando la medida total es finita, una constante es integrable, así que basta con que las funciones estén **acotadas**.

**Corolario 7.23** (convergencia acotada). Si $\mu(\Omega)<\infty$, las $f_n$ son medibles, $f_n\to f$ c.t.p. y existe una constante $M$ con $|f_n|\le M$ c.t.p. para todo $n$, entonces $\int f_n\,d\mu\to\int f\,d\mu$.

**Demostración · [Corolario 7.23](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-acotada).** **Idea:** en una medida finita, la constante $M$ es una mayorante integrable.

La función constante $g=M$ es integrable porque $\int M\,d\mu=M\mu(\Omega)<\infty$. Se aplica el [Corolario 7.22](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-ctp), parte 3.

∎

En inglés es el *bounded convergence theorem*. El [Ejemplo 7.3](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#ej7-aplana) muestra que la hipótesis $\mu(\Omega)<\infty$ hace falta: allí $|f_n|\le1$, la convergencia es incluso uniforme, y aun así falla, porque $\lambda(\mathbb R)=\infty$.

**Ejemplo 7.24**. Con $\mu=\lambda$ en $[0,1]$, sea $f_n(x)=x^n$. Si $x<1$, $x^n\to0$; en $x=1$, $f_n(1)=1$. El límite es $0$ c.t.p., porque $\{1\}$ es nulo. Como $|f_n|\le1$ y $\lambda([0,1])=1$, la convergencia acotada da $\int_0^1x^n\,dx\to0$. Las cuentas lo confirman: $\int_0^1x^n\,dx=\frac1{n+1}$. Con la integral de Riemann habría que razonar aparte, porque la convergencia no es uniforme cerca de $1$.

## Corolarios: integrales que dependen de un parámetro

Muchas funciones importantes se definen como integrales que dependen de un número $t$: la función Gamma $\Gamma(t)=\int_0^\infty x^{t-1}e^{-x}\,dx$, la transformada de Laplace $\int_0^\infty e^{-tx}f(x)\,dx$, el valor esperado $\mathbb E[\varphi(t,X)]$. Queremos saber cuándo $F(t)=\int f(t,x)\,d\mu(x)$ es continua y cuándo se puede derivar «metiendo la derivada adentro». Las dos preguntas son preguntas de límites, y la respuesta es convergencia dominada.

En lo que sigue, $T\subseteq\mathbb R$ es un intervalo y $f:T\times\Omega\to\mathbb R$ es una función tal que $x\mapsto f(t,x)$ es medible para cada $t\in T$.

**Teorema 7.25** (continuidad bajo la integral). Supón que

1. para cada $x$, la función $t\mapsto f(t,x)$ es continua en $t_0\in T$, y
2. existe una función integrable $g$ con $|f(t,x)|\le g(x)$ para todo $t\in T$ y todo $x$.

Entonces $F(t)=\int f(t,x)\,d\mu(x)$ está definida en $T$ y es continua en $t_0$.

**Demostración · [Teorema 7.25](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-continuidad).** **Idea:** la continuidad se comprueba con sucesiones, y para cada sucesión $t_n\to t_0$ la mayorante $g$ sirve para todas las funciones $f(t_n,\cdot)$.

Por la hipótesis 2, cada $f(t,\cdot)$ es integrable y $F(t)$ está definida. Sea $t_n\in T$ con $t_n\to t_0$. Las funciones $f_n(x)=f(t_n,x)$ son medibles, tienden a $f(t_0,x)$ en cada $x$ por la hipótesis 1, y cumplen $|f_n|\le g$. Por el [Teorema 7.21](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-dominada), $F(t_n)=\int f_n\,d\mu\to\int f(t_0,x)\,d\mu=F(t_0)$. Como esto vale para toda sucesión $t_n\to t_0$, $F$ es continua en $t_0$.

∎

**Teorema 7.26** (derivar bajo el signo integral). Sea $T=(a,b)$. Supón que

1. $f(t,\cdot)$ es integrable para cada $t\in T$;
2. para cada $x$, la función $t\mapsto f(t,x)$ es derivable en $T$, con derivada $\partial_tf(t,x)$;
3. existe una función integrable $g$ con $|\partial_tf(t,x)|\le g(x)$ para todo $t\in T$ y todo $x$.

Entonces $F(t)=\int f(t,x)\,d\mu(x)$ es derivable en $T$ y

$$
F'(t)=\int\partial_tf(t,x)\,d\mu(x) .
$$

En inglés es la *Leibniz integral rule*, o *differentiation under the integral sign*.

**Demostración · [Teorema 7.26](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-derivar).** **Idea:** la derivada es el límite de cocientes incrementales. El teorema del valor medio dice que cada cociente es una derivada en algún punto intermedio, así que $g$ también lo domina.

Fijamos $t\in T$ y una sucesión $h_n\ne0$ con $h_n\to0$ y $t+h_n\in T$. Definimos

$$
q_n(x)=\frac{f(t+h_n,x)-f(t,x)}{h_n} .
$$

Cada $q_n$ es medible y $q_n(x)\to\partial_tf(t,x)$ para cada $x$, por la hipótesis 2. En particular, $\partial_tf(t,\cdot)$ es medible, por ser un límite de funciones medibles. Por el teorema del valor medio, para cada $x$ hay un $\xi$ entre $t$ y $t+h_n$ con $q_n(x)=\partial_tf(\xi,x)$, así que $|q_n(x)|\le g(x)$ por la hipótesis 3. El [Teorema 7.21](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-dominada) da

$$
\begin{aligned}\frac{F(t+h_n)-F(t)}{h_n}&=\int q_n\,d\mu\\&\longrightarrow\int\partial_tf(t,x)\,d\mu(x) .\end{aligned}
$$

Como esto vale para toda sucesión $h_n\to0$, $F$ es derivable en $t$ y su derivada es la integral de la derivada.

∎

**Observación 7.27**. En la demostración solo se usó que los cocientes $q_n$ estén dominados por una $g$ integrable y converjan c.t.p. Por eso el teorema vale también si $t\mapsto f(t,x)$ es lipschitziana con constante $g(x)$ integrable y derivable en $t$ para casi todo $x$. Esa versión es la que se usa con funciones como $\max(0,t-x)$, que tienen una esquina.

**Ejemplo 7.28** (la integral de Gauss y sus momentos). Sea $F(t)=\int_{\mathbb R}e^{-tx^2}\,dx$ para $t>0$. El cambio de variable $u=\sqrt t\,x$ y la integral de Gauss $\int e^{-u^2}du=\sqrt\pi$ dan $F(t)=\sqrt{\pi/t}$. La derivada respecto de $t$ es $\partial_t e^{-tx^2}=-x^2e^{-tx^2}$.

Para dominarla, fijamos $a>0$ y trabajamos en $T=(a,\infty)$. Ahí $|\partial_tf(t,x)|=x^2e^{-tx^2}\le x^2e^{-ax^2}=g(x)$, que es integrable. El [Teorema 7.26](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-derivar) da

$$
\begin{aligned}-\int_{\mathbb R}x^2e^{-tx^2}\,dx&=F'(t)\\&=-\frac{\sqrt\pi}{2}\,t^{-3/2}.\end{aligned}
$$

Con $t=\frac12$ queda $\int x^2e^{-x^2/2}dx=\sqrt{2\pi}$: dividiendo por $\sqrt{2\pi}$, **la varianza de la normal estándar es 1**, sin integrar por partes. La mayorante depende de $a$, y su área $\frac{\sqrt\pi}2a^{-3/2}$ explota cuando $a\to0$. Por eso el argumento sirve en cada $(a,\infty)$, pero no cerca de $t=0$, donde $F$ tampoco está definida.

> **Laboratorio interactivo: Derivar bajo la integral**
>
> Arriba está $F(t)$. La recta punteada es la secante, con pendiente $\frac{F(t+h)-F(t)}{h}$, y la continua tiene la pendiente $\int\partial_tf(t,x)\,dx$. Abajo están el integrando y su derivada en $t$, junto con una mayorante. Mueve $t$ y achica $h$. Con la integral de Gauss, las dos pendientes coinciden. Cambia al contraejemplo y lleva $t$ a $0$: el área de la derivada se escapa hacia la derecha, no hay mayorante, y las dos pendientes dejan de coincidir.
>
> Se usa en la página: https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#07-lab-4

**Ejemplo 7.29** (cuando no se puede derivar adentro). Sea $f(t,x)=t^3e^{-t^2x}$ para $x>0$ y $t\in\mathbb R$. Si $t\ne0$, $F(t)=\int_0^\infty t^3e^{-t^2x}\,dx=t^3\cdot\frac1{t^2}=t$, y $F(0)=0$. Así, $F(t)=t$ para todo $t$ y $F'(0)=1$. Pero

$$
\partial_tf(t,x)=\left(3t^2-2t^4x\right)e^{-t^2x},
$$

así que $\partial_tf(0,x)=0$ para todo $x$ y $\int\partial_tf(0,x)\,dx=0\ne1=F'(0)$. ¿Qué falla? Para $t\ne0$, $\int_0^\infty\partial_tf(t,x)\,dx=3-2=1$, y esa unidad de área se concentra en una zona de ancho $1/t^2$: cuando $t\to0$ se va hacia la derecha y se aplana, como en dos de los contraejemplos clásicos. Ninguna función integrable queda por encima de todas las $|\partial_tf(t,\cdot)|$ con $t$ cerca de $0$.

## Integrabilidad uniforme y el teorema de Vitali

Convergencia dominada pide un techo integrable **fijo**, y a veces no lo hay aunque el intercambio funcione. ¿Cuál es la condición exacta? En medidas finitas la respuesta es la integrabilidad uniforme: que ninguna $f_n$ esconda mucha área en la zona donde es muy alta.

**Definición 7.30** (integrabilidad uniforme). Una familia de funciones integrables $(f_i)_{i\in I}$ es **uniformemente integrable** (*uniformly integrable*, abreviado u.i.) si

$$
\lim_{M\to\infty}\ \sup_{i\in I}\int_{\{|f_i|>M\}}|f_i|\,d\mu=0 .
$$

Es decir: el área que cualquiera de las funciones tiene por encima de la altura $M$ se puede hacer tan pequeña como se quiera **con el mismo $M$ para todas**.

**Ejemplo 7.31**. Una familia dominada, $|f_i|\le g$ con $g$ integrable, es uniformemente integrable. Donde $|f_i|>M$ también $g>M$, así que $\int_{\{|f_i|>M\}}|f_i|\le\int_{\{g>M\}}g$, y esta última tiende a $0$ cuando $M\to\infty$ por convergencia dominada: $g\mathbf 1_{\{g>M\}}\to0$ c.t.p. (porque $g<\infty$ c.t.p.) y está dominada por $g$.

**Contraejemplo.** El pico $f_n=n\mathbf 1_{(0,1/n)}$ no es uniformemente integrable. Para cualquier $M$, si $n>M$ toda el área del pico está por encima de $M$: $\int_{\{f_n>M\}}f_n=1$. El supremo vale $1$ para todo $M$ y no tiende a cero.

**Teorema 7.32** (convergencia de Vitali). Sea $\mu(\Omega)<\infty$ y sean $f_n$ integrables con $f_n\to f$ c.t.p., donde $f$ es medible. Entonces son equivalentes:

1. $(f_n)$ es uniformemente integrable;
2. $f$ es integrable y $\int|f_n-f|\,d\mu\to0$.

En particular, si $(f_n)$ es uniformemente integrable, $\int f_n\,d\mu\to\int f\,d\mu$.

**Demostración · [Teorema 7.32](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-vitali-ui).** **Idea:** se corta cada función a la altura $M$. La parte de abajo está acotada, y en una medida finita la convergencia acotada la controla. La parte de arriba tiene poca área para todas las $f_n$ a la vez, gracias a la integrabilidad uniforme.

Probamos que 1 implica 2; el recíproco se deja para investigar. Sea $\varphi_M(y)=\max(-M,\min(y,M))$, el corte a la altura $M$. Como $|y-\varphi_M(y)|\le|y|\mathbf 1_{\{|y|>M\}}$, la desigualdad triangular da

$$
\begin{aligned}|f_n-f|\le{}&|\varphi_M(f_n)-\varphi_M(f)|\\&+|f_n|\mathbf 1_{\{|f_n|>M\}}+|f|\mathbf 1_{\{|f|>M\}} .\end{aligned}
$$

- La integrabilidad uniforme da un $M_0$ con $\int_{\{|f_n|>M_0\}}|f_n|\le1$ para todo $n$, así que $\int|f_n|\le M_0\mu(\Omega)+1$. Por el [Lema 7.17](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#lema7-fatou) aplicado a $|f_n|$, $\int|f|\le\liminf\int|f_n|<\infty$: $f$ es integrable.
- Dado $\varepsilon>0$, elegimos $M$ tal que el segundo término tenga integral menor que $\varepsilon$ para todo $n$ (integrabilidad uniforme) y el tercero también (convergencia dominada aplicada a $|f|\mathbf 1_{\{|f|>M\}}$, como en el [Ejemplo 7.31](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#ej7-ui)).
- El primer término está acotado por $2M$ y tiende a $0$ c.t.p., porque $\varphi_M$ es continua. Como $\mu(\Omega)<\infty$, el [Corolario 7.23](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-acotada) hace que su integral tienda a $0$.

Entonces $\limsup\int|f_n-f|\,d\mu\le2\varepsilon$ para todo $\varepsilon>0$.

∎

**Observación 7.33**. La hipótesis $\mu(\Omega)<\infty$ no se puede quitar. El rectángulo que se aplana, $\frac1n\mathbf 1_{[0,n]}$, es uniformemente integrable (si $M\ge1$, el conjunto $\{f_n>M\}$ es vacío), pero sus áreas no tienden a cero. En medida infinita hay que agregar una condición que impida que la masa se vaya hacia el infinito o se esparza. En probabilidad, donde $\mu(\Omega)=1$, el teorema de Vitali es la forma más general de pasar el límite dentro del valor esperado.

## Ejemplos resueltos

**Ejemplo 7.34**. **Un límite clásico.** Calculemos $\displaystyle\lim_{n\to\infty}\int_0^n\left(1-\frac xn\right)^n dx$. Sea $f_n(x)=\left(1-\frac xn\right)^n\mathbf 1_{[0,n]}(x)$. Para cada $x\ge0$, $f_n(x)\to e^{-x}$, porque $(1-x/n)^n\to e^{-x}$ y $x\le n$ desde algún $n$. Para dominar usamos $1-u\le e^{-u}$, que da $0\le f_n(x)\le(e^{-x/n})^n=e^{-x}$, integrable en $[0,\infty)$. Por convergencia dominada, el límite vale $\int_0^\infty e^{-x}dx=1$. También se puede usar convergencia monótona, porque la sucesión crece (ejercicio 7.2).

**Ejemplo 7.35**. **Una función acotada en medida infinita.** Calculemos $\displaystyle\lim_{n\to\infty}\int_0^\infty\frac{n\sin(x/n)}{x(1+x^2)}\,dx$. Para cada $x>0$, $n\sin(x/n)\to x$, así que el integrando tiende a $\frac1{1+x^2}$. Como $|\sin u|\le|u|$, $\left|\frac{n\sin(x/n)}{x(1+x^2)}\right|\le\frac1{1+x^2}$, que es integrable. Por convergencia dominada, el límite es $\int_0^\infty\frac{dx}{1+x^2}=\frac\pi2$.

**Ejemplo 7.36**. **Funciona, pero no por dominación.** Sea $f_n=\frac{n}{\ln n}\mathbf 1_{(0,1/n)}$ para $n\ge2$. Su integral es $\frac1{\ln n}\to0$, igual que la del límite, $0$: el intercambio funciona. Pero la mayorante mínima vale aproximadamente $\frac{1}{x\ln(1/x)}$ cerca de $0$, y $\int_0^{1/2}\frac{dx}{x\ln(1/x)}=\infty$. No hay mayorante integrable. El teorema de Vitali sí explica el ejemplo: en $[0,1]$, $\int_{\{f_n>M\}}f_n$ es $\frac1{\ln n}$ o $0$, y en cuanto $M$ es grande solo entran los $n$ con $\frac{n}{\ln n}>M$, que tienen $\frac1{\ln n}$ pequeño. La familia es uniformemente integrable.

### Práctica (en el navegador): Un pico en Desmos

Abre la calculadora gráfica gratuita de Desmos (https://www.desmos.com/calculator), que no pide registro, y escribe estas líneas, una por renglón. Cuando Desmos lo ofrezca, acepta el deslizador para $n$:

```
f(x)=n^2xe^{-nx}\{x>0\}
g(x)=nxe^{-nx}\{x>0\}
\int_{0}^{50}f(x)dx
\int_{0}^{50}g(x)dx
```

Cambia el rango del deslizador de $n$ a $1\le n\le50$ y muévelo despacio. Después agrega la línea `h(x)=1/(ex)\{0<x<3\}` para comparar.

**Qué observar:** las dos sucesiones tienden a $0$ en cada $x>0$. El área de $f$ vale $1$ para todo $n$: su pico, de altura $n/e$ en $x=1/n$, recorre la curva $h(x)=\frac1{ex}$, que tiene área infinita cerca de $0$. Ninguna función integrable queda por encima de todas las $f_n$, y la masa se escapa por arriba. El área de $g$ es $1/n$ y sí tiende a $0$: cada $g_n$ queda debajo de $1/e$ en $(0,1]$ y debajo de $xe^{-x}$ para $x\ge1$, una mayorante integrable. Ahí se aplica convergencia dominada.

## En la práctica

> **En la práctica.** **Valor esperado de un límite.** En probabilidad, $\mathbb E[X]=\int X\,dP$, y los tres teoremas se leen así: si $X_n\uparrow X$ con $X_n\ge0$, entonces $\mathbb E[X_n]\uparrow\mathbb E[X]$; si $X_n\to X$ casi seguramente y $|X_n|\le Y$ con $\mathbb E[Y]<\infty$, entonces $\mathbb E[X_n]\to\mathbb E[X]$. El contraejemplo del pico es una **lotería**: con $U$ uniforme en $(0,1)$, el premio $X_n=n\,\mathbf 1_{\{U<1/n\}}$ vale $n$ con probabilidad $1/n$. Casi seguramente $X_n\to0$, porque al final nunca ganas, pero $\mathbb E[X_n]=1$ siempre: la ganancia esperada vive en un evento cada vez más raro y más grande.
>
> **Finanzas: el precio de una opción y sus sensibilidades.** Una opción de compra (*call option*) paga $(S_T-K)^+$ en la fecha $T$, donde $S_T=S_0e^{Z}$ es el precio del activo y $K$ el precio de ejercicio. Su precio es un valor esperado, $C(S_0)=e^{-rT}\,\mathbb E\big[(S_0e^Z-K)^+\big]$. La **delta** (*delta*, la sensibilidad del precio al precio del activo), $\partial C/\partial S_0$, se calcula metiendo la derivada dentro del valor esperado: $\Delta=e^{-rT}\mathbb E\big[e^Z\mathbf 1_{\{S_0e^Z>K\}}\big]$. Es legítimo por la observación después del teorema de derivación: $S_0\mapsto(S_0e^Z-K)^+$ es lipschitziana con constante $e^Z$, y $\mathbb E[e^Z]<\infty$. En cambio, para una **opción digital** (*digital option*), que paga $\mathbf 1_{\{S_T>K\}}$, la derivada dentro del valor esperado es $0$ casi seguramente, pero el precio sí cambia con $S_0$. Es el contraejemplo de la derivada sin mayorante, y la razón por la que los bancos usan otros métodos (razón de verosimilitud, suavizado) para calcular esas sensibilidades por simulación.
>
> **Aprendizaje automático: el gradiente de la pérdida esperada.** Entrenar un modelo es minimizar una **pérdida esperada** (*expected loss*) $L(\theta)=\mathbb E[\ell(\theta,Z)]$ sobre los datos $Z$. El **descenso de gradiente estocástico** (*stochastic gradient descent*, SGD) usa el gradiente de un ejemplo, $\nabla_\theta\ell(\theta,Z)$, como estimación sin sesgo de $\nabla L(\theta)$. Eso supone que $\nabla_\theta\mathbb E[\ell]=\mathbb E[\nabla_\theta\ell]$: derivar bajo el signo integral. Con pérdidas suaves o lipschitzianas (cuadrática, logística, redes con ReLU), la mayorante existe en cada región acotada de parámetros. Con la pérdida 0-1 (acierto o error), el gradiente es $0$ casi en todas partes y no dice nada, aunque la pérdida esperada sí cambie. Es la misma falla que la de la opción digital. Por eso se entrena con pérdidas sustitutas suaves.

### Práctica (en el navegador): La lotería contra una variable dominada, por simulación

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro. Borra lo que trae, pega este programa y pulsa «Run»:

```
import random
random.seed(7)
N = 200000
U = [random.random() for _ in range(N)]
print("    n   E[loteria]  P(gana)   E[dominada]")
for n in [1, 10, 100, 1000, 10000]:
    loteria = sum(n for u in U if u < 1 / n) / N
    gana = sum(1 for u in U if u < 1 / n) / N
    dominada = sum(u ** (1 / n) for u in U) / N
    print(f"{n:5d}  {loteria:10.4f}  {gana:8.5f}  {dominada:10.4f}")
```

El programa simula $N$ valores de una uniforme $U$. Para cada $n$, promedia la lotería $X_n=n\mathbf 1_{\{U<1/n\}}$ y la variable $Y_n=U^{1/n}$, que cumple $0\le Y_n\le1$ y tiende a $1$.

**Qué observar:** el promedio de la lotería se queda cerca de $1$ aunque la probabilidad de ganar se va a cero. Con $n=10000$ el promedio sale de muy pocos ganadores y salta mucho: es la masa que se escapa por arriba. El promedio de $Y_n$ se acerca a $\mathbb E[1]=1$ sin sobresaltos, porque la constante $1$ es una mayorante integrable. Su valor exacto es $\frac{n}{n+1}$.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Sea $f_n(x)=n\,x\,e^{-nx^2}$ en $[0,1]$ con la medida de Lebesgue. Calcula $\lim_n f_n(x)$ para cada $x$, calcula $\int_0^1f_n\,dx$ y decide si el límite entra a la integral. ¿Puede haber una mayorante integrable?

**Pista.** La primitiva de $nxe^{-nx^2}$ es $-\frac12e^{-nx^2}$. Si hubiera mayorante, ¿qué diría convergencia dominada?

**Solución.** En $x=0$, $f_n(0)=0$. Si $x>0$, $e^{-nx^2}$ decae más rápido que $n$ crece, así que $f_n(x)\to0$. Por otro lado, $\int_0^1nxe^{-nx^2}dx=\frac12\left(1-e^{-n}\right)\to\frac12\ne0$. El límite no entra. Si hubiera una mayorante integrable, convergencia dominada daría $\int f_n\to0$, así que no la hay. La masa se escapa por arriba: el máximo de $f_n$ está en $x=\frac1{\sqrt{2n}}$ y vale $\sqrt{n/(2e)}\to\infty$.

**Ejercicio 7.2** ★☆☆. Demuestra que $f_n(x)=\left(1-\frac xn\right)^n\mathbf 1_{[0,n]}(x)$ es creciente en $n$ para cada $x\ge0$, y usa convergencia monótona para calcular $\lim_n\int_0^n\left(1-\frac xn\right)^ndx$.

**Pista.** Para $0\le x\le n$, compara $\ln f_n(x)=n\ln\left(1-\frac xn\right)$ con $\ln f_{n+1}(x)$. La función $u\mapsto\frac{\ln(1-xu)}{u}$ es decreciente en $u$. También sirve la desigualdad entre la media aritmética y la geométrica, aplicada a los $n+1$ números $1,\ 1-\frac xn,\dots,1-\frac xn$.

**Solución.** Con la desigualdad entre medias aplicada al número $1$ y a $n$ copias de $1-\frac xn$: $\left(1\cdot(1-\frac xn)^n\right)^{1/(n+1)}\le\frac{1+n(1-\frac xn)}{n+1}=1-\frac{x}{n+1}$. Elevando a la $n+1$, $f_n(x)\le f_{n+1}(x)$ si $0\le x\le n$. Si $n<x\le n+1$, $f_n(x)=0\le f_{n+1}(x)$, y si $x>n+1$ las dos valen $0$. Como $f_n\uparrow e^{-x}\mathbf 1_{[0,\infty)}$, convergencia monótona da $\lim\int f_n=\int_0^\infty e^{-x}dx=1$.

**Ejercicio 7.3** ★★☆. Para $f_n=\frac1n\mathbf 1_{[0,n]}$, calcula la mayorante mínima $G(x)=\sup_n f_n(x)$ y su integral. Explica con ese cálculo por qué no se puede aplicar convergencia dominada.

**Pista.** Si $k-1<x\le k$ con $k\ge1$ entero, ¿qué $f_n$ son distintas de cero en $x$, y cuál es la más alta?

**Solución.** Si $k-1<x\le k$, $f_n(x)\ne0$ solo cuando $n\ge k$, y entonces vale $\frac1n\le\frac1k$; el máximo es $\frac1k$, con $n=k$. En $x=0$, $G(0)=1$, y para $x<0$, $G=0$. Entonces $G=\sum_{k\ge1}\frac1k\mathbf 1_{(k-1,k]}$ c.t.p., y por el [Corolario 7.12](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-series), $\int G\,d\lambda=\sum_k\frac1k=\infty$, la serie armónica. Como toda mayorante queda por encima de $G$, ninguna es integrable.

**Ejercicio 7.4** ★★☆. **Convergencia monótona decreciente.** Sean $f_n\ge0$ medibles con $f_1\ge f_2\ge\cdots$, $f_n\to f$, y $\int f_1\,d\mu<\infty$. Demuestra que $\int f_n\,d\mu\to\int f\,d\mu$. Muestra con un ejemplo que la hipótesis $\int f_1<\infty$ es necesaria.

**Pista.** Aplica convergencia monótona a $f_1-f_n$, que crece. O usa convergencia dominada con $g=f_1$.

**Solución.** Como $\int f_1<\infty$, $f_1<\infty$ c.t.p., y las funciones $f_1-f_n\ge0$ (definidas c.t.p.) crecen hacia $f_1-f$. Por convergencia monótona (versión c.t.p.), $\int(f_1-f_n)\to\int(f_1-f)$, es decir, $\int f_1-\int f_n\to\int f_1-\int f$. Restamos el número finito $\int f_1$. También sale directo de convergencia dominada con mayorante $f_1$. Sin la hipótesis falla: $f_n=\mathbf 1_{[n,\infty)}\downarrow0$, pero $\int f_n=\infty$ para todo $n$ ([Ejemplo 7.10](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#ej7-decreciente-falla)).

**Ejercicio 7.5** ★★☆. Sea $\nu$ la medida con densidad $f\ge0$ respecto de $\mu$. Demuestra que, para toda $g\ge0$ medible, $\displaystyle\int g\,d\nu=\int g\,f\,d\mu$.

**Pista.** Empieza con $g=\mathbf 1_A$, sigue con funciones simples (linealidad) y termina con convergencia monótona.

**Solución.** Si $g=\mathbf 1_A$: $\int\mathbf 1_A\,d\nu=\nu(A)=\int\mathbf 1_Af\,d\mu$, por la definición. Si $g=\sum a_i\mathbf 1_{A_i}$ es simple, con $a_i\ge0$, las dos integrales son lineales en $g$ ([Corolario 7.11](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-linealidad)), así que la igualdad sigue valiendo. Para $g\ge0$ medible, tomamos simples $s_k\uparrow g$. Entonces $s_kf\uparrow gf$, y la convergencia monótona aplicada en los dos lados (una vez con $\nu$ y otra con $\mu$) da $\int g\,d\nu=\lim\int s_k\,d\nu=\lim\int s_kf\,d\mu=\int gf\,d\mu$.

**Ejercicio 7.6** ★★☆. Parte de $\int_0^\infty e^{-tx}\,dx=\frac1t$ para $t>0$. Deriva $n$ veces bajo el signo integral para demostrar que $\int_0^\infty x^ne^{-tx}\,dx=\frac{n!}{t^{n+1}}$. Justifica cada derivación y deduce que $\int_0^\infty x^ne^{-x}dx=n!$.

**Pista.** En $T=(a,\infty)$ con $a>0$, la derivada $k$-ésima respecto de $t$ es $(-1)^kx^ke^{-tx}$, y queda dominada por $x^ke^{-ax}$.

**Solución.** Por inducción, supón que $F_k(t)=\int_0^\infty x^ke^{-tx}dx=\frac{k!}{t^{k+1}}$ en $(0,\infty)$; el caso $k=0$ es el dato. Fija $a>0$. En $T=(a,\infty)$, $|\partial_t(x^ke^{-tx})|=x^{k+1}e^{-tx}\le x^{k+1}e^{-ax}$, integrable en $[0,\infty)$ (decae más rápido que cualquier potencia). Por el [Teorema 7.26](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#teo7-derivar), $F_k'(t)=-\int_0^\infty x^{k+1}e^{-tx}dx=-F_{k+1}(t)$. Derivando $\frac{k!}{t^{k+1}}$ queda $-\frac{(k+1)!}{t^{k+2}}$, así que $F_{k+1}(t)=\frac{(k+1)!}{t^{k+2}}$ en cada $(a,\infty)$, y entonces en todo $(0,\infty)$. Con $t=1$ sale $\int_0^\infty x^ne^{-x}dx=n!=\Gamma(n+1)$.

**Ejercicio 7.7** ★★☆. **El sueño del estudiante de segundo año.** Acepta que $\int_0^1(-x\ln x)^n\,dx=\frac{n!}{(n+1)^{n+1}}$ para $n\ge0$. Usa la serie de la exponencial para demostrar que

$$
\int_0^1x^{-x}\,dx=\sum_{k=1}^\infty\frac1{k^k}
$$

(es decir, $1+\frac14+\frac1{27}+\cdots$) y justifica el intercambio de la suma y la integral.

**Pista.** $x^{-x}=e^{-x\ln x}$, y en $(0,1)$ el número $-x\ln x$ es positivo.

**Solución.** Para $0<x<1$, $x^{-x}=e^{-x\ln x}=\sum_{n\ge0}\frac{(-x\ln x)^n}{n!}$. Como $-x\ln x>0$ en $(0,1)$, todos los términos son no negativos, y el [Corolario 7.12](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html#cor7-series) permite intercambiar sin más condiciones:

$$
\begin{aligned}\int_0^1x^{-x}dx&=\sum_{n\ge0}\frac1{n!}\int_0^1(-x\ln x)^ndx\\&=\sum_{n\ge0}\frac1{(n+1)^{n+1}}=\sum_{k\ge1}\frac1{k^k}\approx1{,}2913 .\end{aligned}
$$

**Ejercicio 7.8** ★★★. **Lema de Scheffé.** Sean $f_n,f\ge0$ integrables con $f_n\to f$ c.t.p. y $\int f_n\,d\mu\to\int f\,d\mu$. Demuestra que $\int|f_n-f|\,d\mu\to0$. Interpreta el resultado para densidades de probabilidad.

**Pista.** Usa $|a-b|=2(b-a)^+-(b-a)$ y aplica convergencia dominada a $(f-f_n)^+$, que queda debajo de $f$.

**Solución.** Se cumple $0\le(f-f_n)^+\le f$, que es integrable, y $(f-f_n)^+\to0$ c.t.p. Por convergencia dominada, $\int(f-f_n)^+\to0$. Como $|f_n-f|=2(f-f_n)^+-(f-f_n)$,

$$
\begin{aligned}\int|f_n-f|&=2\int(f-f_n)^+-\left(\int f-\int f_n\right)\\&\to0-0=0 .\end{aligned}
$$

Para densidades de probabilidad, $\int f_n=\int f=1$ siempre. Basta entonces que las densidades converjan punto a punto para que las probabilidades converjan uniformemente: $\sup_A|\int_Af_n-\int_Af|\le\int|f_n-f|\to0$.

**Ejercicio 7.9** ★★★. Sea $(\Omega,\mathcal F,P)$ un espacio de probabilidad y $(X_n)$ variables aleatorias con $\sup_n\mathbb E[X_n^2]\le C<\infty$. Demuestra que $(X_n)$ es uniformemente integrable. Deduce que, si además $X_n\to X$ casi seguramente, $\mathbb E[X_n]\to\mathbb E[X]$. Aplícalo a la lotería $X_n=n\mathbf 1_{\{U<1/n\}}$: ¿qué pasa con $\mathbb E[X_n^2]$?

**Pista.** En el conjunto $\{|X_n|>M\}$ se cumple $|X_n|\le\frac{X_n^2}{M}$.

**Solución.** En $\{|X_n|>M\}$, $|X_n|=\frac{|X_n|^2}{|X_n|}\le\frac{X_n^2}{M}$. Entonces $\int_{\{|X_n|>M\}}|X_n|\,dP\le\frac1M\mathbb E[X_n^2]\le\frac CM$, que tiende a $0$ cuando $M\to\infty$, uniformemente en $n$. Como $P(\Omega)=1<\infty$, el teorema de Vitali da $\mathbb E|X_n-X|\to0$, y en particular $\mathbb E[X_n]\to\mathbb E[X]$. Para la lotería, $\mathbb E[X_n^2]=n^2\cdot\frac1n=n\to\infty$: la cota falla, como tenía que pasar, porque ahí $\mathbb E[X_n]=1\not\to0$.

## Con la IA

### Prompt para la IA: ¿Puedo meter el límite?

```
Te voy a dar sucesiones de funciones f_n en la recta, una por una. Para cada una, antes de responder, pídeme que diga si el límite de las integrales es la integral del límite y que justifique con convergencia monótona, convergencia dominada (dando una mayorante explícita), Fatou o un contraejemplo. Después corrige mi respuesta, y si dije «no hay mayorante», pídeme que calcule el supremo de |f_n| sobre n y su integral. Empieza con f_n(x) = n / (1 + n² x²).
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración del teorema de convergencia dominada a partir del lema de Fatou. Revísala línea por línea. Señala en qué paso uso que la mayorante es integrable, en cuál uso que su integral es finita para poder restarla, y si me falta justificar que el límite es medible o integrable. No me des la demostración completa hasta que yo lo pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «truco de la reparametrización» (*reparameterization trick*) de los autocodificadores variacionales y por qué permite derivar bajo el valor esperado cuando la distribución depende del parámetro?
   Pista: compara $\nabla_\theta\mathbb E_{Z\sim q_\theta}[\ell(Z)]$ con $\nabla_\theta\mathbb E_{\varepsilon}[\ell(g_\theta(\varepsilon))]$.
2. ¿Por qué $\int_0^\infty\frac{\sin x}{x}\,dx$ existe como integral impropia de Riemann pero la función no es integrable en el sentido de Lebesgue?
   Pista: calcula $\int_0^\infty\left|\frac{\sin x}{x}\right|dx$ por tramos de largo $\pi$.
3. ¿Qué es la condición de **tensión** (*tightness*) de una familia de medidas o de funciones, y cómo completa el teorema de Vitali en espacios de medida infinita?
4. ¿Qué es el método de la **razón de verosimilitud** (*likelihood ratio method*) para estimar sensibilidades de opciones por simulación, y por qué funciona con la opción digital?
5. ¿Qué dice el teorema de Egorov sobre la convergencia casi en todas partes en un espacio de medida finita, y cómo da otra demostración del teorema de convergencia acotada?
6. ¿Por qué en un espacio de medida finita la convergencia en $L^1$ implica la integrabilidad uniforme (el recíproco del teorema de Vitali)?
   Pista: usa que una sola función integrable tiene la propiedad de la definición y separa los primeros términos de la cola.

## Pruébate

### Pruébate

- **Si $f_n\ge0$ y $f_n\to0$ en todo punto, ¿qué puedes decir de $\liminf\int f_n$?**
  Respuesta: Nada que la obligue a ser $0$, salvo que es mayor o igual que $0$: Fatou da $0=\int\lim f_n\le\liminf\int f_n$. Los tres contraejemplos clásicos tienen $\int f_n=1$.
- **¿Por qué la convergencia uniforme en $\mathbb R$ no basta para intercambiar límite e integral?**
  Respuesta: Porque $\mathbb R$ tiene medida infinita: $\frac1n\mathbf 1_{[0,n]}\to0$ uniformemente, pero su integral vale siempre $1$. La convergencia uniforme basta en un conjunto de medida finita.
- **¿Qué hipótesis de convergencia dominada falla en el pico $n\mathbf 1_{(0,1/n)}$?**
  Respuesta: La mayorante integrable: la menor función por encima de todas las $f_n$ se comporta como $1/x$ cerca de $0$ y tiene integral infinita.
- **¿Por qué la función $A\mapsto\int_Af\,d\mu$ es σ-aditiva?**
  Respuesta: Porque la indicadora de una unión disjunta es la suma de las indicadoras, y por convergencia monótona la integral de una serie de funciones no negativas es la serie de las integrales.
- **¿Puede ser estricta la desigualdad de Fatou si $f_n$ converge en todo punto?**
  Respuesta: Sí: en el pico, $f_n\to0$ en todo punto y $\int\lim f_n=0<1=\liminf\int f_n$.
- **Para derivar $\int f(t,x)\,dx$ bajo el signo integral, ¿qué función hay que dominar?**
  Respuesta: La derivada $\partial_tf(t,x)$, con una sola $g(x)$ integrable que sirva para todos los $t$ del intervalo.

---

# Convergencia y espacios Lp

*Una sucesión de funciones puede acercarse a su límite de muchas maneras: en cada punto, en todos a la vez, salvo en un conjunto pequeño o en promedio. Este capítulo ordena esas maneras, muestra cuál implica cuál y construye los espacios Lp, donde la distancia entre funciones se vuelve geometría.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/08-espacios-lp.html.

## La idea: ¿qué significa que una función se acerque a otra?

Con números no hay dudas: $x_n\to x$ si la distancia $|x_n-x|$ termina tan chica como queramos. Con funciones la pregunta se complica, porque una función tiene muchos valores a la vez. Si $f_n$ es la predicción de un modelo entrenado con $n$ datos y $f$ es la función verdadera, ¿qué queremos decir con «$f_n$ se acerca a $f$»? ¿Que acierta en cada punto? ¿Que el peor error es chico? ¿Que el error es grande solo en un conjunto pequeño? ¿Que el error promedio baja? Cada respuesta es una manera distinta de converger, y no son equivalentes.

> **Imagínalo así.** Piensa en una canción $f$ y en versiones comprimidas $f_1,f_2,\dots$ cada vez mejores. Cinco oyentes las juzgan de cinco maneras. La **perfeccionista** escucha cada instante por separado y exige que, en ese instante, la versión termine sonando igual que el original (punto a punto). El **auditor estricto** mide el peor error de toda la canción y exige que baje a cero (uniforme). La **pragmática** acepta que fallen unos instantes aislados que no ocupan tiempo (casi en todas partes). El **productor** mide cuántos segundos en total suena mal y exige que ese tiempo se achique (en medida). La **ingeniera** mide la energía del error, el promedio de su cuadrado, y exige que baje (en $L^2$). Una versión puede convencer a unos oyentes y no a otros.

El ejemplo más famoso es la «máquina de escribir»: un bloque de altura 1 que recorre $[0,1]$ de izquierda a derecha, cada pasada con un bloque de la mitad del ancho. Es el barrido del [Ejemplo 1.16](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#ej-barrido), ahora visto como funciones $f_n=\mathbf 1_{A_n}$. Juégalo antes de seguir.

> **Laboratorio interactivo: La máquina de escribir**
>
> Mueve $n$ (o pulsa «Recorrer») y mira el bloque $f_n$ barrer $[0,1]$. Elige un punto $x$: su sucesión $f_1(x),f_2(x),\dots$ de ceros y unos nunca se estabiliza. Pero la medida del bloque y su norma $\|f_n\|_p$ bajan a 0. Marca la subsucesión para ver que los bloques que empiezan en 0 sí convergen a 0 en casi todo punto.
>
> Se usa en la página: https://aaramirez.github.io/medida/08-espacios-lp.html#08-lab-1

Lo que el laboratorio muestra es el corazón del capítulo: la máquina de escribir converge a $0$ «en medida» y «en promedio», pero no converge en **ningún** punto. En lo que sigue damos nombre a cada manera de converger, dibujamos el mapa de qué implica qué, y después construimos los espacios donde «en promedio» se vuelve una distancia: los espacios $L^p$.

## Cinco maneras de converger

En todo el capítulo, $(\Omega,\mathcal F,\mu)$ es un espacio de medida [Definición 3.9](https://aaramirez.github.io/medida/03-medidas.html.html#def-espacio-medida) y $f_n, f:\Omega\to\mathbb R$ son funciones medibles (las del capítulo 5). Si alguna toma los valores $\pm\infty$ en un conjunto nulo, se la cambia por $0$ allí; eso no altera ninguna de las convergencias que siguen, salvo la uniforme.

**Definición 8.1** (convergencia puntual y casi en todas partes). La sucesión $(f_n)$ **converge puntualmente** (*pointwise convergence*) a $f$ si $f_n(x)\to f(x)$ para todo $x\in\Omega$, y **converge casi en todas partes** (*almost everywhere convergence*, c.t.p.) si el conjunto

$$
\{x\in\Omega:\ f_n(x)\not\to f(x)\}
$$

es nulo [Definición 3.34](https://aaramirez.github.io/medida/03-medidas.html.html#def-ctp). Se escribe $f_n\to f$ c.t.p. En probabilidad se dice **casi seguramente** (*almost surely*).

**Ejemplo 8.2**. En $[0,1]$ con la medida de Lebesgue, $f_n(x)=x^n$ tiende a $0$ si $0\le x<1$ y a $1$ si $x=1$. El límite puntual es $\mathbf 1_{\{1\}}$, que vale $0$ salvo en un punto. Por eso $x^n\to0$ c.t.p.: falla solo en $\{1\}$, que tiene medida cero.

**Contraejemplo.** La máquina de escribir no converge c.t.p. a ninguna función: cada $x\in[0,1]$ cae en un bloque de cada pasada, así que $f_n(x)=1$ infinitas veces y $f_n(x)=0$ infinitas veces (es el [Ejemplo 1.16](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#ej-barrido) leído con indicadoras, [Proposición 1.12](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#prop-indicadora-lim)).

**Definición 8.3** (convergencia uniforme). La sucesión $(f_n)$ **converge uniformemente** (*uniform convergence*) a $f$ si el peor error tiende a cero:

$$
\sup_{x\in\Omega}|f_n(x)-f(x)|\xrightarrow[n\to\infty]{}0 .
$$

**Ejemplo 8.4**. En $[0,1]$, $f_n(x)=x/n$ converge uniformemente a $0$: $\sup_{x\in[0,1]}|x/n|=1/n\to0$. Un mismo $n$ sirve para todos los puntos a la vez.

**Contraejemplo.** $x^n$ no converge uniformemente a $0$ en $[0,1)$, aunque converge en cada punto: para cada $n$ hay puntos $x<1$ con $x^n>\tfrac12$ (basta $x>2^{-1/n}$), así que $\sup_{[0,1)}x^n=1$. Los puntos cercanos a $1$ «tardan cada vez más».

La convergencia uniforme no ve medidas: un solo punto malo la arruina. La siguiente definición permite quitar un conjunto tan chico como queramos.

**Definición 8.5** (convergencia casi uniforme). La sucesión $(f_n)$ **converge casi uniformemente** (*almost uniform convergence*, c.u.) a $f$ si para todo $\delta>0$ existe $A\in\mathcal F$ con $\mu(A)<\delta$ tal que $f_n\to f$ uniformemente en $\Omega\setminus A$.

Cuidado con el nombre: «casi uniforme» **no** es «uniforme fuera de un conjunto nulo». El conjunto que se quita tiene medida chica, no cero, y cambia con $\delta$.

**Ejemplo 8.6**. $x^n\to0$ casi uniformemente en $[0,1]$. Dado $\delta\in(0,1)$, quita $A=(1-\delta,1]$, de medida $\delta$. En lo que queda, $\sup_{[0,1-\delta]}x^n=(1-\delta)^n\to0$. En cambio, no hay un conjunto **nulo** fuera del cual la convergencia sea uniforme (lo pide el ejercicio 8.9).

**Contraejemplo.** En $\mathbb R$, $f_n=\mathbf 1_{[n,n+1]}$ converge a $0$ en todo punto, pero no casi uniformemente: si $\mu(A)<1$, el conjunto $A$ no cubre ningún intervalo $[n,n+1]$ completo, así que $\sup_{\mathbb R\setminus A}f_n=1$ para todo $n$.

**Definición 8.7** (convergencia en medida). La sucesión $(f_n)$ **converge en medida** (*convergence in measure*) a $f$, y se escribe $f_n\xrightarrow{\mu}f$, si para todo $\varepsilon>0$

$$
\mu\big(\{x:\ |f_n(x)-f(x)|>\varepsilon\}\big)\xrightarrow[n\to\infty]{}0 .
$$

Cuando $\mu$ es una probabilidad se dice **convergencia en probabilidad** (*convergence in probability*).

La definición no pregunta **dónde** está el error grande, solo **cuánto mide** el conjunto donde está. Usar $>\varepsilon$ o $\ge\varepsilon$ da la misma definición, porque $\{|g|\ge\varepsilon\}\subseteq\{|g|>\varepsilon/2\}$.

**Ejemplo 8.8**. La máquina de escribir converge a $0$ en medida. Si $n=2^j+i$ con $0\le i<2^j$, el bloque $f_n$ mide $2^{-j}$, así que para $0<\varepsilon<1$

$$
\mu(\{|f_n|>\varepsilon\})=2^{-j}\to0 ,
$$

y para $\varepsilon\ge1$ el conjunto es vacío. No importa que el bloque esté en otro lugar en cada paso: lo único que cuenta es que se achica.

**Contraejemplo.** $\mathbf 1_{[n,n+1]}$ no converge a $0$ en medida en $\mathbb R$: para $\varepsilon<1$, $\lambda(\{\mathbf 1_{[n,n+1]}>\varepsilon\})=1$ para todo $n$. El bloque no se achica, se va.

**Definición 8.9** (convergencia en media de orden p). Sea $1\le p<\infty$. La sucesión $(f_n)$ **converge en media de orden $p$**, o **en $L^p$** (*convergence in $L^p$*, *convergence in mean*), a $f$ si

$$
\int|f_n-f|^p\,d\mu\xrightarrow[n\to\infty]{}0 .
$$

Para $p=1$ se dice **en media** y para $p=2$, **en media cuadrática** (*mean square convergence*).

**Ejemplo 8.10**. La máquina de escribir converge a $0$ en todo $L^p$: $\int|f_n|^p\,d\lambda=\lambda(\text{bloque})=2^{-j}\to0$.

**Contraejemplo.** En $[0,1]$, $g_n=n\,\mathbf 1_{(0,1/n)}$ converge a $0$ en todo punto y en medida ($\lambda(\{g_n>\varepsilon\})=1/n$), pero $\int|g_n|\,d\lambda=n\cdot\tfrac1n=1$ para todo $n$: no converge en $L^1$. Es un pico cada vez más alto y más angosto que conserva su área.

> **Laboratorio interactivo: El mapa de las convergencias**
>
> Elige una sucesión de la galería y mueve $n$. La gráfica de arriba muestra $f_n$ (el límite es $f=0$) y sombrea el conjunto donde $|f_n-f|>\varepsilon$. La de abajo sigue tres números en función de $n$: el peor error $\sup|f_n-f|$, la medida $\mu(|f_n-f|>\varepsilon)$ y la norma $\|f_n-f\|_p$. La lectura marca qué convergencias cumple y por qué.
>
> Se usa en la página: https://aaramirez.github.io/medida/08-espacios-lp.html#08-lab-3

## El mapa: qué implica qué

Estas son las flechas que valen siempre, en cualquier espacio de medida.

**Proposición 8.11**. 1. Si $f_n\to f$ uniformemente, entonces $f_n\to f$ casi uniformemente.
2. Si $f_n\to f$ casi uniformemente, entonces $f_n\to f$ c.t.p. y $f_n\xrightarrow{\mu}f$.

**Demostración · [Proposición 8.11](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-unif-cu-ctp).** **Idea:** quitar un conjunto chico no estorba a la convergencia uniforme; y si para cada tamaño hay un conjunto malo, los puntos que están en todos los conjuntos malos forman un nulo.

1. Basta tomar $A=\varnothing$ para todo $\delta$.
2. Para cada $k$ elige $A_k$ con $\mu(A_k)<1/k$ y $f_n\to f$ uniformemente fuera de $A_k$. Sea $A=\bigcap_kA_k$: como $A\subseteq A_k$, $\mu(A)<1/k$ para todo $k$, y $\mu(A)=0$. Si $x\notin A$, existe $k$ con $x\notin A_k$, y allí la convergencia es uniforme, en particular $f_n(x)\to f(x)$. Así $f_n\to f$ c.t.p.

Para la convergencia en medida, fija $\varepsilon>0$ y $\delta>0$. Elige $A$ con $\mu(A)<\delta$ y convergencia uniforme fuera de $A$: existe $N$ tal que $|f_n-f|\le\varepsilon$ en $\Omega\setminus A$ para $n\ge N$. Entonces $\{|f_n-f|>\varepsilon\}\subseteq A$ y $\mu(\{|f_n-f|>\varepsilon\})<\delta$ para $n\ge N$.

∎

La flecha de $L^p$ hacia la medida sale de la desigualdad de Markov del capítulo 6, aplicada a $|g|^p$. Conviene tenerla a mano en esta forma.

**Proposición 8.12** (desigualdad de Markov–Chebyshev). Si $g$ es medible, $\varepsilon>0$ y $1\le p<\infty$,

$$
\mu\big(\{|g|>\varepsilon\}\big)\le\frac1{\varepsilon^p}\int|g|^p\,d\mu .
$$

En consecuencia, si $f_n\to f$ en $L^p$, entonces $f_n\xrightarrow{\mu}f$.

**Demostración · [Proposición 8.12](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-markov-lp).** **Idea:** donde $|g|>\varepsilon$, la función $|g|^p$ vale al menos $\varepsilon^p$; el resto solo suma.

Para todo $x$ se cumple $\varepsilon^p\,\mathbf 1_{\{|g|>\varepsilon\}}(x)\le|g(x)|^p$: si $|g(x)|>\varepsilon$, el lado izquierdo es $\varepsilon^p<|g(x)|^p$, y si no, es $0$. Integrando (la integral es monótona, capítulo 6) queda $\varepsilon^p\mu(\{|g|>\varepsilon\})\le\int|g|^p\,d\mu$. Con $g=f_n-f$, el lado derecho tiende a $0$ y por lo tanto el izquierdo también.

∎

Las demás flechas necesitan hipótesis. Las dibujamos todas en un solo mapa:

*Diagrama: Las flechas llenas valen siempre. Las discontinuas necesitan una hipótesis: medida finita (Egorov) o una cota integrable (convergencia dominada). Las punteadas dan solo una subsucesión (Riesz). Toda flecha que no aparece es falsa en general: la tabla de abajo da un contraejemplo para cada una.* ([ver el diagrama](https://aaramirez.github.io/medida/08-espacios-lp.html#08-implicaciones))

| Afirmación falsa en general | Contraejemplo | Qué pasa |
|---|---|---|
| c.t.p. ⇒ uniforme | $x^n$ en $[0,1]$ | el peor error es siempre 1, cerca de $x=1$ |
| c.t.p. ⇒ en medida (si $\mu(\Omega)=\infty$) | $\mathbf 1_{[n,n+1]}$ en $\mathbb R$ | el bloque no se achica, se escapa |
| c.t.p. ⇒ casi uniforme (si $\mu(\Omega)=\infty$) | $\mathbf 1_{[n,n+1]}$ en $\mathbb R$ | ningún conjunto chico cubre al bloque |
| en medida ⇒ c.t.p. | máquina de escribir | no converge en ningún punto |
| $L^p$ ⇒ c.t.p. | máquina de escribir | ídem, aunque $\int\lvert f_n\rvert^p\to0$ |
| en medida ⇒ $L^p$ | $n\,\mathbf 1_{(0,1/n)}$ en $[0,1]$ | el pico conserva su área |
| c.t.p. ⇒ $L^p$ | $n\,\mathbf 1_{(0,1/n)}$ en $[0,1]$ | ídem: no hay cota integrable |
| uniforme ⇒ $L^1$ (si $\mu(\Omega)=\infty$) | $\tfrac1n\mathbf 1_{[0,n]}$ en $\mathbb R$ | el error es chico pero muy extendido |
| $L^p$ ⇒ $L^q$ | $\sqrt n\,\mathbf 1_{(0,1/n)}$ en $[0,1]$ | converge en $L^1$ y no en $L^2$ |

**Ejemplo 8.13**. **Dos sucesiones con sorpresa.** Para $h_n=\tfrac1n\mathbf 1_{[0,n]}$ en $\mathbb R$: el peor error es $1/n\to0$, así que converge uniformemente (y por lo tanto casi uniformemente, c.t.p. y en medida). Pero

$$
\int|h_n|^p\,d\lambda=\frac{n}{n^p}=n^{1-p},
$$

que vale $1$ si $p=1$ y tiende a $0$ si $p>1$: converge en $L^2$ y no en $L^1$. Para $k_n=\sqrt n\,\mathbf 1_{(0,1/n)}$ en $[0,1]$ ocurre al revés: $\int|k_n|^p=n^{p/2-1}$ tiende a $0$ si $p<2$ y vale $1$ si $p=2$. Convergencia en un $L^p$ no dice nada, en general, sobre otro $L^q$.

## Dos teoremas que reparan las flechas

En medida finita, la convergencia c.t.p. está a un paso de la uniforme.

**Teorema 8.14** (Egorov). Si $\mu(\Omega)<\infty$ y $f_n\to f$ c.t.p., con $f_n$ y $f$ medibles y finitas c.t.p., entonces $f_n\to f$ casi uniformemente.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-egorov).** **Idea:** para cada precisión $1/m$, el conjunto de los puntos que todavía no alcanzan esa precisión después del paso $n$ decrece a un nulo; con medida finita, su medida tiende a cero. Se quita un poco para cada $m$, con tamaños que suman menos que $\delta$.

Sea $N$ el conjunto nulo donde algo falla (algún $f_n$ o $f$ es infinita, o $f_n(x)\not\to f(x)$). Para $m,n\ge1$ define

$$
B_n^m=\bigcup_{k\ge n}\Big\{x\notin N:\ |f_k(x)-f(x)|\ge\tfrac1m\Big\}.
$$

Para $m$ fijo, $B_n^m$ decrece en $n$. Su intersección es vacía: si $x\notin N$, $f_k(x)\to f(x)$, así que $|f_k(x)-f(x)|<1/m$ para todo $k$ desde cierto $n$, y $x\notin B_n^m$. Como $\mu(B_1^m)\le\mu(\Omega)<\infty$, la continuidad por arriba [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida) da $\mu(B_n^m)\to0$ cuando $n\to\infty$.

Dado $\delta>0$, elige para cada $m$ un índice $n_m$ con $\mu(B_{n_m}^m)<\delta\,2^{-m}$, y sea $A=N\cup\bigcup_mB_{n_m}^m$. Por subaditividad [Proposición 3.21](https://aaramirez.github.io/medida/03-medidas.html.html#prop-subaditividad), $\mu(A)<\sum_m\delta\,2^{-m}=\delta$. Si $x\notin A$, entonces $x\notin B_{n_m}^m$ para cada $m$, es decir, $|f_k(x)-f(x)|<1/m$ para todo $k\ge n_m$. El índice $n_m$ no depende de $x$: la convergencia es uniforme en $\Omega\setminus A$.

∎

**Corolario 8.15**. Si $\mu(\Omega)<\infty$ y $f_n\to f$ c.t.p., entonces $f_n\xrightarrow{\mu}f$.

**Demostración · [Corolario 8.15](https://aaramirez.github.io/medida/08-espacios-lp.html#cor-ctp-medida).** **Idea:** Egorov lleva de c.t.p. a casi uniforme, y casi uniforme da convergencia en medida.

Por el [Teorema 8.14](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-egorov), $f_n\to f$ casi uniformemente, y por la [Proposición 8.11](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-unif-cu-ctp), en medida.

∎

La hipótesis de medida finita es indispensable: $\mathbf 1_{[n,n+1]}$ converge c.t.p. en $\mathbb R$ y no converge ni casi uniformemente ni en medida. En la otra dirección, la máquina de escribir muestra que la convergencia en medida no da convergencia c.t.p. Pero el laboratorio sugiere un arreglo: los bloques que empiezan en $0$, $f_1,f_2,f_4,f_8,\dots$, son $\mathbf 1_{[0,2^{-j}]}$, y convergen a $0$ en todo $x>0$.

**Teorema 8.16** (Riesz). Si $f_n\xrightarrow{\mu}f$, existe una subsucesión $(f_{n_k})$ con $f_{n_k}\to f$ c.t.p.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-subsucesion).** **Idea:** se eligen índices tan avanzados que la medida del conjunto malo sea sumable; Borel–Cantelli dice entonces que casi todo punto cae solo en finitos conjuntos malos.

Por la definición de convergencia en medida, para cada $k$ existe un índice a partir del cual $\mu(\{|f_n-f|>2^{-k}\})<2^{-k}$. Elige así $n_1<n_2<\cdots$ y llama $E_k=\{|f_{n_k}-f|>2^{-k}\}$. Como $\sum_k\mu(E_k)<\sum_k2^{-k}=1<\infty$, el primer lema de Borel–Cantelli [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html.html#lema-borel-cantelli) da $\mu(\limsup_kE_k)=0$. Si $x\notin\limsup_kE_k$, por el [Teorema 1.9](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#teo-puntos) $x$ está solo en finitos $E_k$: existe $K$ con $|f_{n_k}(x)-f(x)|\le2^{-k}$ para todo $k\ge K$, y entonces $f_{n_k}(x)\to f(x)$.

∎

**Observación 8.17**. Juntando el [Teorema 8.16](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-subsucesion) con la [Proposición 8.12](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-markov-lp): si $f_n\to f$ en $L^p$, alguna subsucesión converge c.t.p. Es lo que hacen los bloques $\mathbf 1_{[0,2^{-j}]}$ de la máquina de escribir.

La última flecha del mapa, de c.t.p. a $L^p$, es el teorema de convergencia dominada del capítulo 7 escrito en este lenguaje.

**Proposición 8.18**. Sea $1\le p<\infty$. Si $f_n\to f$ c.t.p. y existe $g$ con $\int g^p\,d\mu<\infty$ y $|f_n|\le g$ c.t.p. para todo $n$, entonces $f_n\to f$ en $L^p$.

**Demostración · [Proposición 8.18](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-dominada-lp).** **Idea:** la cota $g$ impide que la masa se escape en picos (como $n\mathbf 1_{(0,1/n)}$) o hacia el infinito (como $\mathbf 1_{[n,n+1]}$).

Pasando al límite en $|f_n|\le g$ se tiene $|f|\le g$ c.t.p. Entonces $|f_n-f|^p\le(2g)^p=2^pg^p$, que es integrable, y $|f_n-f|^p\to0$ c.t.p. El teorema de convergencia dominada del capítulo 7 da $\int|f_n-f|^p\,d\mu\to0$.

∎

## Los espacios $L^p$

La convergencia en media dice que $\int|f_n-f|^p\to0$. Eso pide a gritos una **distancia** entre funciones: $d(f,g)=\left(\int|f-g|^p\right)^{1/p}$. Con una distancia llegan la geometría (bolas, triángulos, ángulos) y las herramientas del análisis (sucesiones de Cauchy, completitud). Esta sección construye ese espacio y prueba que todo funciona.

**Definición 8.19** (norma p y espacio Lp). Sea $1\le p<\infty$. Para $f$ medible, su **norma $p$** (*$p$-norm*) es

$$
\|f\|_p=\left(\int|f|^p\,d\mu\right)^{1/p}\in[0,\infty].
$$

El **espacio $L^p(\mu)$** (o $L^p(\Omega,\mathcal F,\mu)$) es el conjunto de las funciones medibles con $\|f\|_p<\infty$, **identificando dos funciones que son iguales c.t.p.** Cada elemento de $L^p$ es, en rigor, una clase de equivalencia de funciones; se trabaja con un representante cualquiera. $L^1(\mu)$ son las funciones integrables del capítulo 6.

¿Por qué las clases? Porque $\mathbf 1_{\mathbb Q}$ no es la función cero pero $\|\mathbf 1_{\mathbb Q}\|_p=\lambda(\mathbb Q)^{1/p}=0$. Una norma de verdad exige que solo el cero tenga norma cero. Al identificar funciones iguales c.t.p., $\|f\|_p=0$ si y solo si $f=0$ c.t.p., que es lo mismo que decir que $f$ **es** el cero de $L^p$. La integral no distingue funciones que difieren en un nulo, así que no se pierde nada.

**Ejemplo 8.20**. **¿Qué potencias están en $L^p$?** Sea $f(x)=x^{-a}$ con $a>0$.

- En $(0,1)$: $\int_0^1x^{-ap}\,dx<\infty$ si y solo si $ap<1$. Así $x^{-1/2}\in L^1(0,1)$ pero $x^{-1/2}\notin L^2(0,1)$: su cuadrado es $1/x$.
- En $(1,\infty)$: $\int_1^\infty x^{-ap}\,dx<\infty$ si y solo si $ap>1$. Así $1/x\in L^2(1,\infty)$ pero $1/x\notin L^1(1,\infty)$.

Subir $p$ agranda los valores mayores que 1 (los picos) y achica los menores que 1 (las colas): un exponente grande es exigente cerca de $0$, donde la función es grande, y generoso cerca de $\infty$, donde es chica.

**Contraejemplo.** $1/x$ no está en ningún $L^p(0,1)$ con $p\ge1$: $\int_0^1x^{-p}\,dx=\infty$.

Para probar que $\|\cdot\|_p$ es una norma falta lo difícil: la desigualdad triangular. El camino pasa por dos desigualdades clásicas. Primero, los exponentes que van juntos.

**Definición 8.21** (exponentes conjugados). Dos números $p,q\in(1,\infty)$ son **exponentes conjugados** (*conjugate exponents*) si

$$
\frac1p+\frac1q=1,
$$

es decir, $q=\frac{p}{p-1}$. Por convención, $1$ y $\infty$ también son conjugados. Ejemplos: $(2,2)$, $(3,\tfrac32)$, $(4,\tfrac43)$. Dos identidades útiles: $(p-1)q=p$ y $p/q=p-1$.

**Lema 8.22** (desigualdad de Young). Si $a,b\ge0$ y $p,q$ son conjugados en $(1,\infty)$,

$$
ab\le\frac{a^p}{p}+\frac{b^q}{q},\tag{8.1}
$$

con igualdad si y solo si $a^p=b^q$.

**Demostración · [Lema 8.22](https://aaramirez.github.io/medida/08-espacios-lp.html#lema-young).** **Idea:** el logaritmo es cóncavo: el logaritmo de un promedio supera al promedio de los logaritmos.

Si $a=0$ o $b=0$ no hay nada que probar. Si no, como $\tfrac1p+\tfrac1q=1$ y $\log$ es estrictamente cóncava,

$$
\log\Big(\frac1p\,a^p+\frac1q\,b^q\Big)\ \ge\ \frac1p\log a^p+\frac1q\log b^q=\log a+\log b=\log(ab),
$$

con igualdad si y solo si $a^p=b^q$. Como $\log$ es creciente, eso es la desigualdad. Hay también una prueba con áreas: $ab$ es el área de un rectángulo que queda cubierto por la región bajo $y=x^{p-1}$ entre $0$ y $a$ (área $a^p/p$) y la región a la izquierda de esa curva entre $0$ y $b$ (área $b^q/q$).

∎

**Teorema 8.23** (desigualdad de Hölder). Sean $p,q$ conjugados con $1\le p\le\infty$. Si $f\in L^p$ y $g\in L^q$, entonces $fg\in L^1$ y

$$
\int|fg|\,d\mu\le\|f\|_p\,\|g\|_q .
$$

Si $1<p<\infty$ y $\|f\|_p,\|g\|_q>0$, hay igualdad si y solo si $|f|^p/\|f\|_p^p=|g|^q/\|g\|_q^q$ c.t.p. (Para $p=\infty$ o $q=\infty$, $\|\cdot\|_\infty$ se define más abajo.)

**Demostración · [Teorema 8.23](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-holder).** **Idea:** se normalizan las dos funciones para que tengan norma 1, se aplica Young punto a punto y se integra.

Si $\|f\|_p=0$, entonces $f=0$ c.t.p., $fg=0$ c.t.p. y los dos lados valen $0$; lo mismo si $\|g\|_q=0$. Si no, sean $F=|f|/\|f\|_p$ y $G=|g|/\|g\|_q$, que cumplen $\int F^p=\int G^q=1$. Por el [Lema 8.22](https://aaramirez.github.io/medida/08-espacios-lp.html#lema-young), en cada punto

$$
F\,G\le\frac{F^p}{p}+\frac{G^q}{q}.
$$

Integrando, $\int FG\le\frac1p+\frac1q=1$, que es $\int|fg|\le\|f\|_p\|g\|_q$ después de multiplicar por $\|f\|_p\|g\|_q$. Hay igualdad si y solo si la desigualdad puntual es igualdad c.t.p. (una función no negativa con integral cero es cero c.t.p.), es decir, $F^p=G^q$ c.t.p.

El caso $p=1$, $q=\infty$ es más simple: $|g|\le\|g\|_\infty$ c.t.p., así que $\int|fg|\le\|g\|_\infty\int|f|$.

∎

Para $p=q=2$, Hölder es la **desigualdad de Cauchy–Schwarz** (*Cauchy–Schwarz inequality*): $\int|fg|\le\|f\|_2\|g\|_2$. La volveremos a ver en $L^2$.

> **Laboratorio interactivo: Hölder a la vista**
>
> Elige $f$ y $g$ en $[0,1]$ y mueve $p$ (su conjugado $q$ se ajusta solo). El área sombreada es $\int|fg|$; la lectura la compara con $\|f\|_p\|g\|_q$. El cociente nunca pasa de 1. Elige «$g=f^{p-1}$» para ver el caso de igualdad.
>
> Se usa en la página: https://aaramirez.github.io/medida/08-espacios-lp.html#08-lab-4

**Teorema 8.24** (desigualdad de Minkowski). Si $1\le p\le\infty$ y $f,g\in L^p$, entonces $f+g\in L^p$ y

$$
\|f+g\|_p\le\|f\|_p+\|g\|_p .
$$

**Demostración · [Teorema 8.24](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-minkowski).** **Idea:** se parte $|f+g|^p$ en $|f|\,|f+g|^{p-1}+|g|\,|f+g|^{p-1}$ y se aplica Hölder a cada pedazo; el factor $|f+g|^{p-1}$ está en $L^q$ justo porque $(p-1)q=p$.

Para $p=1$ es la desigualdad triangular $|f+g|\le|f|+|g|$ integrada. Para $p=\infty$ se deja como parte del ejercicio 8.5. Sea $1<p<\infty$. Primero, $f+g\in L^p$: como $|f+g|\le2\max(|f|,|g|)$,

$$
|f+g|^p\le2^p\max(|f|^p,|g|^p)\le2^p\big(|f|^p+|g|^p\big),
$$

que es integrable. Si $\|f+g\|_p=0$ no hay nada que probar. Si no, como $|f+g|\le|f|+|g|$,

$$
\int|f+g|^p\le\int|f|\,|f+g|^{p-1}+\int|g|\,|f+g|^{p-1}.
$$

Sea $q$ el conjugado de $p$. Como $(p-1)q=p$, se tiene $\big\||f+g|^{p-1}\big\|_q=\left(\int|f+g|^p\right)^{1/q}=\|f+g\|_p^{p/q}$. Hölder en cada sumando da

$$
\|f+g\|_p^p\le\big(\|f\|_p+\|g\|_p\big)\,\|f+g\|_p^{p/q}.
$$

Dividiendo entre $\|f+g\|_p^{p/q}$ (finito y positivo) y usando $p-p/q=1$ queda $\|f+g\|_p\le\|f\|_p+\|g\|_p$.

∎

**Corolario 8.25**. Para $1\le p<\infty$, $L^p(\mu)$ es un espacio vectorial y $\|\cdot\|_p$ es una **norma** (*norm*) en él:

1. $\|f\|_p\ge0$, y $\|f\|_p=0$ si y solo si $f=0$ en $L^p$ (es decir, c.t.p.);
2. $\|cf\|_p=|c|\,\|f\|_p$ para todo $c\in\mathbb R$;
3. $\|f+g\|_p\le\|f\|_p+\|g\|_p$.

Por lo tanto $d(f,g)=\|f-g\|_p$ es una distancia en $L^p$, y la convergencia en media de orden $p$ es la convergencia en esa distancia.

**Demostración · [Corolario 8.25](https://aaramirez.github.io/medida/08-espacios-lp.html#cor-lp-normado).** **Idea:** las dos primeras propiedades salen de la definición; la tercera es Minkowski.

La propiedad 1 es la observación sobre las clases: $\int|f|^p=0$ si y solo si $|f|^p=0$ c.t.p. La 2 es $\int|cf|^p=|c|^p\int|f|^p$. La 3 es el [Teorema 8.24](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-minkowski), que también da que $L^p$ es cerrado bajo sumas; con la 2, es cerrado bajo múltiplos, así que es un espacio vectorial.

∎

### Completitud: el teorema de Riesz–Fischer

Una **sucesión de Cauchy** (*Cauchy sequence*) en $L^p$ es una $(f_n)$ con $\|f_n-f_m\|_p\to0$ cuando $n,m\to\infty$: sus términos se amontonan. Un espacio normado es **completo** (*complete*) si toda sucesión de Cauchy converge a un elemento del espacio, y un espacio normado completo se llama **espacio de Banach** (*Banach space*). Los racionales no son completos (las aproximaciones decimales de $\sqrt2$ se amontonan sin límite racional), y las funciones continuas en $[0,1]$ con la norma $\|\cdot\|_1$ tampoco: hay continuas que se acercan en media a un escalón. La integral de Lebesgue repara eso.

**Teorema 8.26** (Riesz–Fischer). Para $1\le p<\infty$, $L^p(\mu)$ es completo: toda sucesión de Cauchy en $L^p$ converge en $L^p$ a algún $f\in L^p$. Además, una subsucesión converge a $f$ c.t.p. En particular, $L^p(\mu)$ es un espacio de Banach.

**Demostración · [Teorema 8.26](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-fischer).** **Idea:** se toma una subsucesión que se mueve tan poco que la suma de sus saltos tiene norma finita. Esa suma controla todo: converge c.t.p., define el límite $f$, y Fatou muestra que la sucesión completa se acerca a $f$ en norma.

Sea $(f_n)$ de Cauchy. Elige $n_1<n_2<\cdots$ con $\|f_{n_{k+1}}-f_{n_k}\|_p<2^{-k}$. Define

$$
g_K=|f_{n_1}|+\sum_{k=1}^{K}|f_{n_{k+1}}-f_{n_k}|,\qquad g=\lim_{K\to\infty}g_K=|f_{n_1}|+\sum_{k=1}^{\infty}|f_{n_{k+1}}-f_{n_k}| .
$$

Por Minkowski, $\|g_K\|_p\le\|f_{n_1}\|_p+\sum_k2^{-k}\le\|f_{n_1}\|_p+1$. Como $g_K^p\uparrow g^p$, el teorema de convergencia monótona del capítulo 7 da $\int g^p\le(\|f_{n_1}\|_p+1)^p<\infty$. Así $g<\infty$ c.t.p.

Donde $g(x)<\infty$, la serie $f_{n_1}(x)+\sum_k\big(f_{n_{k+1}}(x)-f_{n_k}(x)\big)$ converge absolutamente. Su suma parcial hasta $K$ es $f_{n_{K+1}}(x)$, así que $f_{n_k}(x)$ tiene límite; llámalo $f(x)$, y pon $f=0$ donde $g=\infty$. Entonces $f_{n_k}\to f$ c.t.p., y como $|f_{n_k}|\le g$, también $|f|\le g$ y $f\in L^p$.

Falta la convergencia en norma de toda la sucesión. Dado $\varepsilon>0$, sea $N$ con $\|f_n-f_m\|_p<\varepsilon$ para $n,m\ge N$. Fija $n\ge N$. Como $|f_n-f_{n_k}|^p\to|f_n-f|^p$ c.t.p., el lema de Fatou del capítulo 7 da

$$
\int|f_n-f|^p\le\liminf_{k\to\infty}\int|f_n-f_{n_k}|^p\le\varepsilon^p ,
$$

porque $n_k\ge N$ para $k$ grande. Así $\|f_n-f\|_p\le\varepsilon$ para todo $n\ge N$.

∎

### $L^\infty$ y el supremo esencial

El caso $p=\infty$ corresponde al «peor error», pero medido sin hacer caso a los conjuntos nulos.

**Definición 8.27** (supremo esencial y L∞). El **supremo esencial** (*essential supremum*) de una función medible $f$ es

$$
\|f\|_\infty=\operatorname*{ess\,sup}|f|=\inf A_f,
$$

donde $A_f=\{M\ge0:\ \mu(\{|f|>M\})=0\}$ es el conjunto de las **cotas esenciales** de $|f|$, con $\inf\varnothing=\infty$. El espacio $L^\infty(\mu)$ son las funciones **esencialmente acotadas** ($\|f\|_\infty<\infty$), identificando las que son iguales c.t.p.

El ínfimo se alcanza: $\{|f|>\|f\|_\infty\}=\bigcup_k\{|f|>\|f\|_\infty+\tfrac1k\}$ es unión numerable de nulos, así que $|f|\le\|f\|_\infty$ c.t.p. (con «$\le$», no «$<$»: para $f=1$ vale la igualdad en todo punto).

**Ejemplo 8.28**. En $[0,1]$, sea $f(x)=x$ salvo $f(\tfrac12)=100$ y $f=50$ en los racionales mayores que $\tfrac34$. El supremo es $100$, pero el supremo esencial es $1$: los valores grandes viven en un conjunto numerable, que es nulo. Para $L^\infty$, $f$ es lo mismo que $x$.

**Contraejemplo.** $f(x)=|\log x|$ en $(0,1]$ no está en $L^\infty$: $\lambda(\{|\log x|>M\})=\lambda((0,e^{-M}))=e^{-M}>0$ para todo $M$. Sin embargo $f\in L^p(0,1)$ para todo $p<\infty$ (ejercicio 8.3). Estar en todos los $L^p$ no basta para estar en $L^\infty$.

Con $L^\infty$, Minkowski y Hölder valen también para $p=\infty$, $\|\cdot\|_\infty$ es una norma y $L^\infty$ es completo. Converger en $L^\infty$ es converger **uniformemente fuera de un conjunto nulo** (ejercicio 8.5), que es más fuerte que converger c.t.p.: $x^n$ converge a $0$ c.t.p. en $[0,1]$, pero $\|x^n\|_\infty=1$ para todo $n$.

### Cuándo un $L^p$ cabe en otro

**Proposición 8.29**. Si $\mu(\Omega)<\infty$ y $1\le p<q\le\infty$, entonces $L^q(\mu)\subseteq L^p(\mu)$ y

$$
\|f\|_p\le\mu(\Omega)^{\frac1p-\frac1q}\,\|f\|_q .
$$

En particular, en un espacio de probabilidad, $\|f\|_p\le\|f\|_q$: la norma crece con el exponente.

**Demostración · [Proposición 8.29](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-inclusion-lp).** **Idea:** Hölder aplicado a $|f|^p$ por la función constante $1$, que está en todos los $L^r$ porque la medida es finita.

Si $q=\infty$, $\int|f|^p\le\|f\|_\infty^p\,\mu(\Omega)$. Si $q<\infty$, sea $r=q/p>1$ y $r'$ su conjugado, $\tfrac1{r'}=1-\tfrac pq$. Hölder con $|f|^p\in L^r$ y $1\in L^{r'}$ da

$$
\int|f|^p\cdot1\le\Big(\int|f|^{q}\Big)^{p/q}\mu(\Omega)^{1-p/q}.
$$

Elevando a $1/p$ queda $\|f\|_p\le\|f\|_q\,\mu(\Omega)^{1/p-1/q}$.

∎

En $\mathbb R$ con la medida de Lebesgue no hay inclusión en ningún sentido: por el [Ejemplo 8.20](https://aaramirez.github.io/medida/08-espacios-lp.html#ej-potencias-lp), $x^{-1/2}\mathbf 1_{(0,1)}$ está en $L^1$ y no en $L^2$ (un pico), y $x^{-1}\mathbf 1_{(1,\infty)}$ está en $L^2$ y no en $L^1$ (una cola). Con medida finita no hay colas que preocupen, y por eso solo los picos cuentan. Con la medida de conteo en $\mathbb N$ (los espacios de sucesiones $\ell^p$, *little ell p*) pasa lo contrario: no hay picos, solo colas, y $\ell^p\subseteq\ell^q$ si $p<q$.

> **Laboratorio interactivo: Bolas unitarias de Lp**
>
> Con dos puntos, una función es un vector $(a,b)$ y su norma $p$ es $\big(\mu_1|a|^p+\mu_2|b|^p\big)^{1/p}$. Mueve $p$ de 1 a $\infty$ y mira la bola $\{\|x\|_p\le1\}$: un rombo, un círculo, un cuadrado. Cambia la medida (conteo o probabilidad) y mueve el punto: la lectura compara sus normas $1$, $2$, $p$ e $\infty$.
>
> Se usa en la página: https://aaramirez.github.io/medida/08-espacios-lp.html#08-lab-2

## $L^2$: la geometría de Euclides para funciones

Entre todos los $L^p$, uno es especial: en $L^2$ hay **ángulos**. La norma viene de un producto, igual que en el plano $\|v\|=\sqrt{v\cdot v}$.

**Definición 8.30** (producto interno de L2). Para $f,g\in L^2(\mu)$, su **producto interno** (*inner product*) es

$$
\langle f,g\rangle=\int fg\,d\mu ,\tag{8.2}
$$

que está bien definido porque $|fg|$ es integrable por Hölder con $p=q=2$. Cumple $\langle f,g\rangle=\langle g,f\rangle$, es lineal en cada argumento y $\langle f,f\rangle=\|f\|_2^2$. Dos funciones son **ortogonales** (*orthogonal*) si $\langle f,g\rangle=0$.

**Ejemplo 8.31**. En $L^2[0,2\pi]$, $\langle\sin,\cos\rangle=\int_0^{2\pi}\sin x\cos x\,dx=0$: seno y coseno son ortogonales. En un espacio de probabilidad, si $X,Y$ tienen media cero, $\langle X,Y\rangle=E[XY]$ es la covarianza, y «ortogonal» es «no correlacionadas».

**Contraejemplo.** En $L^1$ no hay producto interno que dé su norma: toda norma que viene de un producto cumple la **ley del paralelogramo** $\|f+g\|^2+\|f-g\|^2=2\|f\|^2+2\|g\|^2$, y $\|\cdot\|_1$ no la cumple (ejercicio 8.6).

**Proposición 8.32** (Cauchy–Schwarz). Para $f,g\in L^2$, $|\langle f,g\rangle|\le\|f\|_2\,\|g\|_2$.

**Demostración · [Proposición 8.32](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-cauchy-schwarz).** **Idea:** una parábola que nunca es negativa tiene discriminante no positivo.

Ya sale de Hölder, pero hay una prueba que solo usa el producto. Para todo $t\in\mathbb R$,

$$
0\le\|f+tg\|_2^2=\|f\|_2^2+2t\langle f,g\rangle+t^2\|g\|_2^2 .
$$

Si $\|g\|_2=0$, entonces $g=0$ c.t.p. y los dos lados valen $0$. Si no, el lado derecho es una parábola en $t$ que nunca baja de $0$, así que su discriminante cumple $4\langle f,g\rangle^2-4\|f\|_2^2\|g\|_2^2\le0$.

∎

Gracias a Cauchy–Schwarz, $\cos\theta=\dfrac{\langle f,g\rangle}{\|f\|_2\|g\|_2}$ está entre $-1$ y $1$ y define un ángulo entre funciones. Si $f\perp g$, vale el **teorema de Pitágoras**: $\|f+g\|_2^2=\|f\|_2^2+\|g\|_2^2$.

**Definición 8.33** (espacio de Hilbert). Un **espacio de Hilbert** (*Hilbert space*) es un espacio vectorial con producto interno que es completo para la norma $\|v\|=\sqrt{\langle v,v\rangle}$. Por el [Teorema 8.26](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-fischer), $L^2(\mu)$ es un espacio de Hilbert. También lo son $\mathbb R^n$ con el producto punto y $\ell^2$, las sucesiones con $\sum x_i^2<\infty$.

La propiedad que hace útil a un espacio de Hilbert es que siempre se puede «bajar la perpendicular».

**Teorema 8.34** (proyección ortogonal). Sea $M$ un subespacio cerrado de $L^2(\mu)$ y $f\in L^2(\mu)$. Existe un único $h\in M$ que minimiza la distancia a $f$:

$$
\|f-h\|_2=\min_{k\in M}\|f-k\|_2 ,
$$

y $h$ es el único elemento de $M$ con $f-h\perp M$, es decir, $\langle f-h,k\rangle=0$ para todo $k\in M$. Se llama la **proyección ortogonal** (*orthogonal projection*) de $f$ sobre $M$.

**Demostración · [Teorema 8.34](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-proyeccion).** **Idea:** una sucesión que se acerca a la distancia mínima es de Cauchy por la ley del paralelogramo; la completitud da el límite. Si $f-h$ no fuera perpendicular a $M$, moverse un poco en $M$ acortaría la distancia.

Sea $d=\inf_{k\in M}\|f-k\|_2$ y $h_n\in M$ con $\|f-h_n\|_2\to d$. La ley del paralelogramo aplicada a $f-h_n$ y $f-h_m$ da

$$
\|h_n-h_m\|_2^2=2\|f-h_n\|_2^2+2\|f-h_m\|_2^2-4\Big\|f-\tfrac{h_n+h_m}2\Big\|_2^2\le2\|f-h_n\|_2^2+2\|f-h_m\|_2^2-4d^2,
$$

porque $\tfrac{h_n+h_m}2\in M$. El lado derecho tiende a $0$: $(h_n)$ es de Cauchy. Por el [Teorema 8.26](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-fischer) converge a algún $h$, que está en $M$ porque $M$ es cerrado, y $\|f-h\|_2=d$.

Para la perpendicular, sea $k\in M$ y $\varphi(t)=\|f-h-tk\|_2^2=d^2-2t\langle f-h,k\rangle+t^2\|k\|_2^2$. Como $h+tk\in M$, $\varphi(t)\ge d^2=\varphi(0)$: la parábola tiene su mínimo en $t=0$, así que $\varphi'(0)=-2\langle f-h,k\rangle=0$. Por último, si $h,h'\in M$ cumplen los dos la perpendicular, $h-h'\in M$ y $\|h-h'\|_2^2=\langle(f-h')-(f-h),h-h'\rangle=0$, así que $h=h'$ en $L^2$.

∎

### La esperanza condicional es una proyección

En un espacio de probabilidad $(\Omega,\mathcal F,P)$, sea $\mathcal G\subseteq\mathcal F$ una σ-álgebra más chica [Definición 2.9](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-sigma-algebra): la información disponible (por ejemplo, la de una filtración [Definición 2.21](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-filtracion) en un instante). Las variables $\mathcal G$-medibles de $L^2$ forman un subespacio $L^2(\mathcal G)$, y es cerrado: es el $L^2$ de la restricción de $P$ a $\mathcal G$, completo por Riesz–Fischer.

**Teorema 8.35** (esperanza condicional en L2). Para $X\in L^2(P)$, la **esperanza condicional** (*conditional expectation*) $E[X\mid\mathcal G]$ es la proyección ortogonal de $X$ sobre $L^2(\mathcal G)$. Es la variable $\mathcal G$-medible que mejor predice a $X$ en media cuadrática, y se caracteriza por

$$
\int_BE[X\mid\mathcal G]\,dP=\int_BX\,dP
$$

para todo $B\in\mathcal G$.

**Demostración · [Teorema 8.35](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-esperanza-condicional).** **Idea:** es el [Teorema 8.34](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-proyeccion) con $M=L^2(\mathcal G)$; la perpendicular contra las indicadoras de $\mathcal G$ es la igualdad de integrales.

El [Teorema 8.34](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-proyeccion) da un único $Y\in L^2(\mathcal G)$ con $E[(X-Y)^2]$ mínimo y $\langle X-Y,Z\rangle=0$ para toda $Z\in L^2(\mathcal G)$. Tomando $Z=\mathbf 1_B$ con $B\in\mathcal G$ queda $\int_B(X-Y)\,dP=0$, que es la fórmula. Recíprocamente, si la fórmula vale para todo $B\in\mathcal G$, por linealidad vale $\langle X-Y,Z\rangle=0$ para las simples $\mathcal G$-medibles, y por la densidad de las simples (que probamos enseguida) para toda $Z\in L^2(\mathcal G)$. La definición se extiende a $X$ solo integrable, pero eso es tema de un curso de probabilidad.

∎

**Ejemplo 8.36**. **Información en forma de partición.** Sea $\mathcal G$ generada por una partición $B_1,\dots,B_k$ de $\Omega$ con $P(B_i)>0$ [Teorema 2.16](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-particion). Una variable $\mathcal G$-medible es constante en cada $B_i$: $Y=\sum_ic_i\mathbf 1_{B_i}$. La perpendicular contra $\mathbf 1_{B_i}$ pide $c_iP(B_i)=\int_{B_i}X\,dP$, así que

$$
E[X\mid\mathcal G]=\sum_{i=1}^{k}\frac{E[X\,\mathbf 1_{B_i}]}{P(B_i)}\,\mathbf 1_{B_i}:
$$

en cada pedazo, el promedio de $X$ en ese pedazo. Con un dado justo, $X$ el resultado y $\mathcal G$ la información «salió par o impar», $E[X\mid\mathcal G]$ vale $4$ si salió par y $3$ si salió impar.

### Densidad: funciones sencillas bastan

Un subconjunto $D$ de $L^p$ es **denso** (*dense*) si todo $f\in L^p$ es límite en $L^p$ de elementos de $D$. Muchas pruebas se hacen primero para funciones sencillas y se pasan al límite.

**Proposición 8.37**. Si $1\le p<\infty$, las funciones simples $\varphi$ con $\mu(\{\varphi\ne0\})<\infty$ son densas en $L^p(\mu)$.

**Demostración · [Proposición 8.37](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-simples-densas).** **Idea:** las simples que suben hacia $f$ (capítulo 5) quedan por debajo de $|f|$, así que la convergencia dominada se encarga del resto.

Sea primero $f\ge0$ en $L^p$. Por el capítulo 5 hay simples $0\le\varphi_n\uparrow f$. Cada $\varphi_n$ cumple $\varphi_n^p\le f^p$, así que está en $L^p$; y si $c>0$ es su menor valor no nulo, $c^p\mu(\{\varphi_n\ne0\})\le\int\varphi_n^p<\infty$. Además $|f-\varphi_n|^p\le f^p$, integrable, y $|f-\varphi_n|^p\to0$ en todo punto: la convergencia dominada del capítulo 7 da $\|f-\varphi_n\|_p\to0$. Para $f$ cualquiera se aproxima por separado $f^+$ y $f^-$ y se usa Minkowski.

∎

**Teorema 8.38** (densidad de las continuas con soporte compacto). Si $1\le p<\infty$, las funciones continuas $\varphi:\mathbb R\to\mathbb R$ con **soporte compacto** (*compact support*: nulas fuera de un intervalo acotado) son densas en $L^p(\mathbb R,\lambda)$. No son densas en $L^\infty(\mathbb R,\lambda)$.

**Demostración · [Teorema 8.38](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-continuas-densas).** **Idea:** por la proposición anterior y Minkowski basta aproximar una indicadora $\mathbf 1_A$ con $\lambda(A)<\infty$. La regularidad pone a $A$ entre un compacto y un abierto casi iguales, y entre los dos cabe una rampa continua.

Sea $\varepsilon>0$. Por el [Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-regularidad) hay un compacto $K$ y un abierto $O$ con $K\subseteq A\subseteq O$ y $\lambda(O\setminus K)<\varepsilon$; cortando $O$ con un intervalo abierto acotado que contenga a $K$, se puede suponer $O$ acotado. La función

$$
\varphi(x)=\frac{d(x,O^c)}{d(x,O^c)+d(x,K)}
$$

($d$ es la distancia a un conjunto) es continua, vale $1$ en $K$, $0$ fuera de $O$ y está entre $0$ y $1$. Entonces $|\mathbf 1_A-\varphi|\le\mathbf 1_{O\setminus K}$ y $\|\mathbf 1_A-\varphi\|_p^p\le\lambda(O\setminus K)<\varepsilon$.

En $L^\infty$ falla. Sea $\varphi$ continua y $s=\|\mathbf 1_{[0,1]}-\varphi\|_\infty$. Entonces $|1-\varphi|\le s$ c.t.p. en $[0,1]$; el conjunto donde vale es denso en $[0,1]$ (su complemento es nulo y no contiene intervalos) y la desigualdad pasa al límite por continuidad, así que $|1-\varphi(1)|\le s$. Del mismo modo $|\varphi|\le s$ c.t.p. en $(1,2]$ da $|\varphi(1)|\le s$. Por lo tanto $1\le|1-\varphi(1)|+|\varphi(1)|\le2s$: toda continua está a distancia al menos $\tfrac12$ de $\mathbf 1_{[0,1]}$ en $L^\infty$.

∎

## Ejemplos resueltos

**Ejemplo 8.39**. **La mejor constante depende de la norma.** Dados los datos $1,2,2,3,4,7,15$ con la probabilidad uniforme (cada dato pesa $1/7$), ¿qué constante $c$ está más cerca de los datos?

- En $L^2$: $\|X-c\|_2^2=E[(X-c)^2]$ se minimiza en $c=E[X]=34/7\approx4{,}86$, la **media**. Es la proyección sobre las constantes: $X-E[X]$ es ortogonal a $\mathbf 1$.
- En $L^1$: $E|X-c|$ se minimiza en la **mediana**, $c=3$.
- En $L^\infty$: $\max|X-c|$ se minimiza en el **punto medio del rango**, $c=(1+15)/2=8$.

El dato atípico $15$ arrastra a la media y más todavía al punto medio; la mediana no se entera. Elegir una norma es elegir qué errores importan.

**Ejemplo 8.40**. **Normas de un escalón.** Sea $f=2\cdot\mathbf 1_{[0,1]}-\mathbf 1_{(1,4]}$ en $\mathbb R$. Entonces $\|f\|_1=2\cdot1+1\cdot3=5$, $\|f\|_2=\sqrt{4\cdot1+1\cdot3}=\sqrt7\approx2{,}65$ y $\|f\|_\infty=2$. Para una simple $\sum_ic_i\mathbf 1_{A_i}$ con $A_i$ disjuntos, $\|f\|_p^p=\sum_i|c_i|^p\mu(A_i)$.

**Ejemplo 8.41**. **Egorov en acción.** Para $x^n$ en $[0,1]$ y $\delta=0{,}01$: fuera de $A=(0{,}99,1]$, el peor error es $0{,}99^n$, que baja de $0{,}001$ desde $n=688$. Si se exige $\delta=0{,}001$, hay que esperar hasta $n=6905$. El conjunto que se quita y el ritmo de la convergencia uniforme se negocian entre sí.

### Práctica (en el navegador): Bolas unitarias en Desmos

Abre la calculadora gráfica de Desmos (https://www.desmos.com/calculator), gratuita y sin registro, y escribe estas líneas, una por renglón:

```
|x|^p + |y|^p = 1
p=1
|x| + |y| = 1
x^2+y^2=1
max(|x|, |y|) = 1
```

Desmos crea un deslizador para $p$. Ponle límites de 1 a 20 y muévelo despacio.

**Qué observar:** con $p=1$ la curva coincide con el rombo, con $p=2$ con el círculo, y al crecer $p$ se acerca al cuadrado de $\max(|x|,|y|)=1$, la bola de $\|\cdot\|_\infty$. Las bolas crecen con $p$: para la medida de conteo, $\|v\|_p$ **baja** al subir $p$. Con $p<1$ (prueba $p=0{,}5$) la «bola» deja de ser convexa: por eso $\|\cdot\|_p$ no es una norma si $p<1$.

## En la práctica

> **En la práctica.** **El error cuadrático medio es una norma.** Si $\hat\theta$ estima un parámetro $\theta$, su **error cuadrático medio** (*mean squared error*, ECM o MSE) es $E[(\hat\theta-\theta)^2]=\|\hat\theta-\theta\|_2^2$ en $L^2(P)$. La descomposición «sesgo al cuadrado más varianza» es el teorema de Pitágoras: $\hat\theta-\theta=(\hat\theta-E\hat\theta)+(E\hat\theta-\theta)$, y el primer sumando tiene media cero, así que es ortogonal a la constante $E\hat\theta-\theta$.
>
> **La regresión es una proyección.** Mínimos cuadrados busca, entre las combinaciones $\beta_0+\beta_1x_1+\dots+\beta_kx_k$, la más cercana a $y$ en norma 2: es la proyección ortogonal sobre el subespacio que generan las columnas, y las «ecuaciones normales» son la condición $y-\hat y\perp M$ del [Teorema 8.34](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-proyeccion). En el límite de infinitos datos, el mejor predictor de $Y$ dado $X$ en media cuadrática es $E[Y\mid X]$, la esperanza condicional.
>
> **Convergencia de estimadores.** Un estimador es **consistente** (*consistent*) si $\hat\theta_n\to\theta$ en probabilidad (en medida, con $\mu=P$), y **fuertemente consistente** si converge casi seguramente (c.t.p.). La ley débil de los grandes números es una afirmación en probabilidad; la ley fuerte, casi segura. Como $P(\Omega)=1$, Egorov dice que la segunda implica la primera, y Riesz da una subsucesión casi segura a partir de la primera. La desigualdad de Chebyshev (la [Proposición 8.12](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-markov-lp) con $p=2$) es la manera usual de pasar del ECM a la consistencia.
>
> **Regularización en IA.** Penalizar los pesos de un modelo con $\|w\|_1$ (*lasso*) o con $\|w\|_2^2$ (*ridge*) es pedirles que vivan en una bola $\ell^1$ o $\ell^2$. Las esquinas del rombo $\ell^1$ (míralas en el laboratorio de las bolas) caen sobre los ejes, y por eso el lasso tiende a dejar pesos exactamente en cero. En finanzas, Cauchy–Schwarz es la razón de que una correlación esté entre $-1$ y $1$: $|\mathrm{Cov}(X,Y)|\le\sigma_X\sigma_Y$.

### Práctica (en el navegador): Normas y estimadores en Python

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), gratuito y sin registro, pega este programa y ejecútalo:

```
import random

random.seed(1)
datos = [1, 2, 2, 3, 4, 7, 15]

def error(c, p):
    if p == "inf":
        return max(abs(x - c) for x in datos)
    return sum(abs(x - c) ** p for x in datos) / len(datos)

candidatos = [i / 100 for i in range(0, 1601)]
for p in [1, 2, "inf"]:
    mejor = min(candidatos, key=lambda c: error(c, p))
    print("p =", p, " mejor constante c =", mejor)

print("media =", sum(datos) / len(datos), " mediana =", sorted(datos)[3])

for n in [10, 100, 1000]:
    reps = 2000
    errores = [sum(random.random() for _ in range(n)) / n - 0.5 for _ in range(reps)]
    prob = sum(abs(e) > 0.05 for e in errores) / reps
    ecm = sum(e * e for e in errores) / reps
    print("n =", n, " P(|error| > 0.05) =", round(prob, 3))
    print("     ECM =", round(ecm, 6), " 1/(12n) =", round(1 / (12 * n), 6))
```

**Qué observar:** la primera parte encuentra $c=3$ (la mediana) para $p=1$, $c\approx4{,}86$ (la media) para $p=2$ y $c=8$ (el punto medio) para $p=\infty$, como en el ejemplo resuelto. La segunda muestra las dos convergencias a la vez: el ECM, que es $\|\bar X_n-\tfrac12\|_2^2$, sigue de cerca a $\tfrac1{12n}$ y tiende a $0$ (convergencia en $L^2$), y la probabilidad de un error mayor que $0{,}05$ también se va a $0$ (convergencia en probabilidad), como asegura la desigualdad de Chebyshev.

## Ejercicios

**Ejercicio 8.1** ★☆☆. En $[0,1]$ con la medida de Lebesgue, sea $f_n=n^2\,\mathbf 1_{(0,1/n)}$. ¿Converge a $0$ en todo punto? ¿Uniformemente? ¿Casi uniformemente? ¿En medida? ¿En $L^1$?

**Pista.** Para cada $x>0$ fijo, ¿qué pasa cuando $1/n<x$? Calcula $\lambda(\{f_n>\varepsilon\})$ y $\int f_n$.

**Solución.** En $x=0$ siempre vale $0$, y si $x>0$, $f_n(x)=0$ en cuanto $1/n\le x$: converge a $0$ en todo punto. No uniformemente, porque $\sup f_n=n^2$. Sí casi uniformemente: fuera de $(0,\delta)$, $f_n=0$ para $n\ge1/\delta$ (también sale de Egorov). En medida sí: $\lambda(\{f_n>\varepsilon\})=1/n\to0$. En $L^1$ no: $\int f_n=n^2\cdot\tfrac1n=n\to\infty$.

**Ejercicio 8.2** ★☆☆. Calcula $\|f\|_1$, $\|f\|_2$ y $\|f\|_\infty$ para $f=3\cdot\mathbf 1_{[0,2]}+\mathbf 1_{\mathbb Q}-2\cdot\mathbf 1_{[5,6]}$ en $\mathbb R$.

**Pista.** $\mathbf 1_{\mathbb Q}$ es cero en $L^p$. Después usa $\|\sum c_i\mathbf 1_{A_i}\|_p^p=\sum|c_i|^p\lambda(A_i)$ con los $A_i$ disjuntos.

**Solución.** Como $\lambda(\mathbb Q)=0$, $f=3\cdot\mathbf 1_{[0,2]}-2\cdot\mathbf 1_{[5,6]}$ en $L^p$. Entonces $\|f\|_1=3\cdot2+2\cdot1=8$, $\|f\|_2=\sqrt{9\cdot2+4\cdot1}=\sqrt{22}\approx4{,}69$ y $\|f\|_\infty=3$ (el valor $4$ en los racionales de $[0,2]$ no cuenta, porque vive en un nulo).

**Ejercicio 8.3** ★☆☆. ¿Para qué $p\ge1$ está $x^{-1/3}$ en $L^p(0,1)$? ¿Y en $L^p(1,\infty)$? Demuestra además que $|\log x|\in L^p(0,1)$ para todo $1\le p<\infty$.

**Pista.** Usa el [Ejemplo 8.20](https://aaramirez.github.io/medida/08-espacios-lp.html#ej-potencias-lp) con $a=1/3$. Para el logaritmo, compara $|\log x|$ con $x^{-a}$ para un $a$ pequeño.

**Solución.** En $(0,1)$ hace falta $p/3<1$: $p<3$. En $(1,\infty)$ hace falta $p/3>1$: $p>3$. No hay ningún $p$ que sirva en todo $(0,\infty)$. Para el logaritmo: $x^a|\log x|\to0$ cuando $x\to0^+$ para todo $a>0$, así que $|\log x|\le Cx^{-a}$ en $(0,1)$. Dado $p$, toma $a=1/(2p)$: $|\log x|^p\le C^px^{-1/2}$, integrable en $(0,1)$.

**Ejercicio 8.4** ★★☆. Demuestra que el límite en medida es único c.t.p.: si $f_n\xrightarrow{\mu}f$ y $f_n\xrightarrow{\mu}g$, entonces $f=g$ c.t.p. Demuestra también que si $f_n\xrightarrow{\mu}f$ y $g_n\xrightarrow{\mu}g$, entonces $f_n+g_n\xrightarrow{\mu}f+g$.

**Pista.** $\{|f-g|>\varepsilon\}\subseteq\{|f_n-f|>\varepsilon/2\}\cup\{|f_n-g|>\varepsilon/2\}$ por la desigualdad triangular.

**Solución.** Por la inclusión de la pista y la subaditividad, $\mu(\{|f-g|>\varepsilon\})\le\mu(\{|f_n-f|>\tfrac\varepsilon2\})+\mu(\{|f_n-g|>\tfrac\varepsilon2\})\to0$. El lado izquierdo no depende de $n$, así que vale $0$ para todo $\varepsilon$. Como $\{f\ne g\}=\bigcup_k\{|f-g|>1/k\}$, es nulo. Para la suma: $\{|(f_n+g_n)-(f+g)|>\varepsilon\}\subseteq\{|f_n-f|>\tfrac\varepsilon2\}\cup\{|g_n-g|>\tfrac\varepsilon2\}$, y las dos medidas tienden a $0$.

**Ejercicio 8.5** ★★☆. Demuestra que $\|f_n-f\|_\infty\to0$ si y solo si existe un conjunto nulo $N$ tal que $f_n\to f$ uniformemente en $\Omega\setminus N$. Deduce que $\|f+g\|_\infty\le\|f\|_\infty+\|g\|_\infty$.

**Pista.** Para la ida, usa que $|g|\le\|g\|_\infty$ c.t.p. con $g=f_n-f$ para cada $n$, y junta los numerables nulos que aparecen.

**Solución.** Si $\|f_n-f\|_\infty\to0$, sea $N_n=\{|f_n-f|>\|f_n-f\|_\infty\}$, nulo, y $N=\bigcup_nN_n$, nulo. Fuera de $N$, $\sup|f_n-f|\le\|f_n-f\|_\infty\to0$. Recíprocamente, si $\sup_{\Omega\setminus N}|f_n-f|=s_n\to0$, entonces $\mu(\{|f_n-f|>s_n\})\le\mu(N)=0$ y $\|f_n-f\|_\infty\le s_n$. Para Minkowski: fuera del nulo $\{|f|>\|f\|_\infty\}\cup\{|g|>\|g\|_\infty\}$ se tiene $|f+g|\le\|f\|_\infty+\|g\|_\infty$, así que ese número es una cota esencial de $f+g$.

**Ejercicio 8.6** ★★☆. Sean $f=\mathbf 1_{[0,1]}$ y $g=\mathbf 1_{[1,2]}$ en $\mathbb R$. Comprueba que la ley del paralelogramo falla en $L^1$ y vale en $L^2$. ¿Qué concluyes sobre $L^1$?

**Pista.** $f+g$ y $f-g$ difieren de $\mathbf 1_{[0,2]}$ y de $\mathbf 1_{[0,1]}-\mathbf 1_{[1,2]}$ solo en el punto $1$.

**Solución.** En $L^1$: $\|f\|_1=\|g\|_1=1$ y $\|f+g\|_1=\|f-g\|_1=2$, así que $\|f+g\|_1^2+\|f-g\|_1^2=8\ne4=2\|f\|_1^2+2\|g\|_1^2$. En $L^2$: $\|f\|_2=\|g\|_2=1$ y $\|f\pm g\|_2=\sqrt2$, y queda $2+2=4=2+2$. Como toda norma que viene de un producto interno cumple la ley del paralelogramo, ningún producto interno da la norma de $L^1$: $L^1$ es de Banach pero no de Hilbert.

**Ejercicio 8.7** ★★☆. En un espacio de probabilidad, demuestra que $E|X|\le\sqrt{E[X^2]}$, que $\mathrm{Var}(X)=E[X^2]-(EX)^2\ge0$ y que, si $X_n\to X$ en $L^2$, entonces $E[X_n]\to E[X]$.

**Pista.** Es Cauchy–Schwarz (o la [Proposición 8.29](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-inclusion-lp)) con la función constante $1$, que tiene norma $1$ porque $P(\Omega)=1$.

**Solución.** Por Cauchy–Schwarz, $E|X|=\langle|X|,1\rangle\le\|X\|_2\|1\|_2=\sqrt{E[X^2]}$. Elevando al cuadrado, $(EX)^2\le(E|X|)^2\le E[X^2]$, que es $\mathrm{Var}(X)\ge0$. Por último, $|E[X_n]-E[X]|\le E|X_n-X|\le\|X_n-X\|_2\to0$.

**Ejercicio 8.8** ★★★. Sea $\mu(\Omega)<\infty$ y $f\in L^\infty$. Demuestra que $\lim_{p\to\infty}\|f\|_p=\|f\|_\infty$. Por eso se escribe $\|\cdot\|_\infty$.

**Pista.** Una cota superior sale de $\int|f|^p\le\|f\|_\infty^p\,\mu(\Omega)$. Para la inferior, dado $M<\|f\|_\infty$, el conjunto $\{|f|>M\}$ tiene medida positiva.

**Solución.** Por arriba: $\|f\|_p\le\|f\|_\infty\,\mu(\Omega)^{1/p}\to\|f\|_\infty$, porque $c^{1/p}\to1$ para todo $c>0$ (si $\mu(\Omega)=0$ todo vale $0$). Por abajo: si $0\le M<\|f\|_\infty$, el conjunto $E=\{|f|>M\}$ tiene $\mu(E)>0$ por la definición de supremo esencial, y $\|f\|_p\ge\left(\int_EM^p\right)^{1/p}=M\mu(E)^{1/p}\to M$. Así $\liminf_p\|f\|_p\ge M$ para todo $M<\|f\|_\infty$, y $\limsup_p\|f\|_p\le\|f\|_\infty$: el límite existe y vale $\|f\|_\infty$.

**Ejercicio 8.9** ★★☆. Demuestra que no existe un conjunto nulo $N\subseteq[0,1]$ tal que $x^n\to0$ uniformemente en $[0,1]\setminus N$. ¿Contradice esto el teorema de Egorov?

**Pista.** Un conjunto nulo no contiene ningún intervalo, así que $[0,1]\setminus N$ tiene puntos tan cerca de $1$ como quieras.

**Solución.** Si $N$ es nulo, para cada $n$ el intervalo $(2^{-1/n},1)$ tiene medida positiva y no cabe en $N$: hay un $x\notin N$ con $x^n>\tfrac12$. Así $\sup_{[0,1]\setminus N}x^n\ge\tfrac12$ para todo $n$. No contradice a Egorov, que solo promete convergencia uniforme fuera de conjuntos de medida **chica**, no nula. Equivalentemente, por el ejercicio 8.5, $x^n$ no converge a $0$ en $L^\infty$: $\|x^n\|_\infty=1$.

**Ejercicio 8.10** ★★★. **Convergencia dominada en medida.** Sea $f_n\xrightarrow{\mu}f$ y $|f_n|\le g$ c.t.p. con $g\in L^1$. Demuestra que $\int|f_n-f|\,d\mu\to0$.

**Pista.** Una sucesión de números $a_n$ tiende a $0$ si y solo si toda subsucesión tiene a su vez una subsucesión que tiende a $0$. Combina el teorema de Riesz con la [Proposición 8.18](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-dominada-lp).

**Solución.** Sea $a_n=\int|f_n-f|$. Dada una subsucesión $(f_{n_j})$, también converge a $f$ en medida, y por el [Teorema 8.16](https://aaramirez.github.io/medida/08-espacios-lp.html#teo-riesz-subsucesion) tiene una subsucesión $(f_{n_{j_k}})$ que converge a $f$ c.t.p. Como $|f_{n_{j_k}}|\le g$, la [Proposición 8.18](https://aaramirez.github.io/medida/08-espacios-lp.html#prop-dominada-lp) con $p=1$ da $a_{n_{j_k}}\to0$. Si $a_n\not\to0$, habría $\eta>0$ y una subsucesión con $a_{n_j}\ge\eta$ para todo $j$, y ninguna sub-subsucesión podría tender a $0$: contradicción. Así $a_n\to0$.

## Con la IA

### Prompt para la IA: ¿Qué convergencias cumple?

```
Dame una sucesión de funciones en el intervalo [0,1] o en la recta real con la medida de Lebesgue, sin decirme cómo se comporta. Pídeme que decida si converge uniformemente, casi uniformemente, casi en todas partes, en medida y en L1 (en media), justificando cada respuesta con un cálculo o un contraejemplo. Después corrige mis respuestas y, si me equivoqué, muéstrame qué número (el supremo, la medida del conjunto donde el error supera épsilon o la integral) delata el error.
```

### Prompt para la IA: Revisa mi demostración de Minkowski

```
Voy a escribir una demostración de la desigualdad de Minkowski en Lp, con p entre 1 e infinito, a partir de la desigualdad de Hölder. Revísala paso a paso: dime si justifiqué que f+g está en Lp, si usé bien el exponente conjugado y si cuidé el caso en que la norma de f+g es cero. No me des la demostración completa hasta que yo lo pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la convergencia débil en $L^2$ y por qué $\sin(nx)$ converge débilmente a $0$ en $L^2[0,2\pi]$ sin converger en norma?
   Pista: busca «lema de Riemann–Lebesgue».
2. ¿Qué dice el teorema de representación de Riesz sobre el dual de $L^p$, y por qué el dual de $L^\infty$ es más grande que $L^1$?
3. ¿Qué es la integrabilidad uniforme y qué afirma el teorema de convergencia de Vitali?
   Pista: compáralo con el ejemplo $n\,\mathbf 1_{(0,1/n)}$.
4. ¿Qué son los espacios de Sobolev, como $H^1$, y por qué se usan para resolver ecuaciones diferenciales?
   Pista: piensa en funciones que están en $L^2$ junto con su derivada.
5. ¿Qué son la convergencia en distribución y el teorema central del límite, y dónde quedan en el mapa de este capítulo?

## Pruébate

### Pruébate

- **¿La máquina de escribir converge a $0$ en medida? ¿Y en algún punto?**
  Respuesta: En medida sí: el bloque mide $2^{-j}\to0$. En ningún punto: cada $x$ cae en un bloque de cada pasada, así que $f_n(x)$ vale 1 infinitas veces.
- **¿Qué hipótesis necesita Egorov y qué ejemplo muestra que no sobra?**
  Respuesta: Medida finita. En $\mathbb R$, $\mathbf 1_{[n,n+1]}$ converge en todo punto pero no casi uniformemente ni en medida.
- **¿Por qué $n\,\mathbf 1_{(0,1/n)}$ no converge a $0$ en $L^1$ si converge en todo punto?**
  Respuesta: Porque su integral vale siempre 1: el pico se angosta pero crece, y no hay una función integrable que lo domine.
- **¿Por qué los elementos de $L^p$ son clases de funciones y no funciones?**
  Respuesta: Para que $\|\cdot\|_p$ sea una norma: funciones iguales c.t.p. tienen la misma integral, y solo así $\|f\|_p=0$ obliga a que $f$ sea el cero.
- **Si $\mu(\Omega)=1$, ¿qué es más grande, $\|f\|_1$ o $\|f\|_2$?**
  Respuesta: $\|f\|_1\le\|f\|_2$, por Hölder (o Cauchy–Schwarz) con la constante 1. En medida finita, la norma crece con $p$.
- **¿Qué tiene $L^2$ que no tienen los demás $L^p$?**
  Respuesta: Un producto interno: ángulos, ortogonalidad, Pitágoras y proyecciones. Con él, la regresión y la esperanza condicional son proyecciones ortogonales.

---

# Derivar e integrar con Lebesgue

*En el cálculo, derivar e integrar se deshacen una a la otra. Con la integral de Lebesgue eso sigue siendo cierto, pero no para todas las funciones: hay una escalera que sube de 0 a 1 con derivada cero casi en todas partes. Este capítulo explica qué funciones sí cumplen el teorema fundamental, y lleva la misma idea a las medidas con el teorema de Radon–Nikodym.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/09-derivar-e-integrar.html.

## La idea: ¿derivar e integrar se siguen deshaciendo?

El resultado más útil del cálculo es el **teorema fundamental del cálculo** (*fundamental theorem of calculus*). Tiene dos mitades, y cada una dice que una operación deshace a la otra:

1. **Integrar y después derivar** devuelve la función: si $f$ es continua y $F(x)=\int_a^x f(t)\,dt$, entonces $F'(x)=f(x)$.
2. **Derivar y después integrar** devuelve el cambio total: si $F$ tiene derivada continua, $\int_a^b F'(t)\,dt=F(b)-F(a)$.

Con la integral de Lebesgue podemos integrar muchas más funciones que con la de Riemann: funciones sin ninguna continuidad, no acotadas, definidas solo casi en todas partes. La pregunta del capítulo es si las dos mitades sobreviven a ese cambio. La respuesta corta: la primera sí, casi en todas partes; la segunda **no siempre**, y entender cuándo falla es entender la diferencia entre «crecer» y «crecer de manera absolutamente continua».

> **Imagínalo así.** Piensa en un auto con dos instrumentos: el **odómetro**, que marca la distancia recorrida $F(t)$, y el **velocímetro**, que marca la velocidad $F'(t)$. El teorema fundamental dice que el odómetro es la integral del velocímetro: si sumas las velocidades de cada instante, obtienes la distancia. Ahora imagina un auto fantasma que recorre 1 km en una hora, sin saltos (el odómetro nunca brinca), y cuyo velocímetro marca $0$ en todos los instantes salvo en un conjunto de instantes que, en total, dura cero segundos. La integral del velocímetro es $0$, pero el auto avanzó 1 km. Ese auto existe: su odómetro es la **escalera del diablo**.

En el capítulo 4 construimos el conjunto de Cantor y anunciamos esa escalera. Aquí la miramos de cerca. Antes de cualquier definición, juega con ella.

> **Laboratorio interactivo: La escalera del diablo**
>
> Mueve el número de pasos $n$. Arriba está la escalera aproximada $\varphi_n$: horizontal en los tercios quitados y con pendiente $(3/2)^n$ en lo que queda. Abajo está su derivada: columnas cada vez más altas y más delgadas. Mueve también el punto $x$ para ver su escritura en base 3 y el valor de la escalera.
>
> Se usa en la página: https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-lab-1

Fíjate en tres números del laboratorio. La parte plana mide $1-(2/3)^n$, que se acerca a $1$. El área bajo la derivada vale siempre $1$, que es lo que sube la escalera. Y la altura de las columnas, $(3/2)^n$, se va a infinito sobre un conjunto que se encoge a medida cero. En el límite, la derivada vale $0$ casi en todas partes y su integral es $0$, pero la escalera sigue subiendo de $0$ a $1$. La segunda mitad del teorema fundamental falla.

## La escalera del diablo

Construimos la escalera como límite de funciones fáciles. Empezamos con $\varphi_0(x)=x$ en $[0,1]$ y, para pasar de $\varphi_n$ a $\varphi_{n+1}$, encogemos dos copias de $\varphi_n$ a la mitad de altura y a un tercio de ancho, y las unimos con un escalón plano:

$$
\varphi_{n+1}(x)=\begin{cases}\tfrac12\,\varphi_n(3x) & 0\le x\le\tfrac13,\\[2pt] \tfrac12 & \tfrac13<x<\tfrac23,\\[2pt] \tfrac12+\tfrac12\,\varphi_n(3x-2) & \tfrac23\le x\le1.\end{cases}\tag{9.1}
$$

Cada $\varphi_n$ es continua y creciente, vale $0$ en $0$ y $1$ en $1$, es constante en cada tercio quitado en los primeros $n$ pasos de la construcción de Cantor, y es lineal con pendiente $(3/2)^n$ en cada uno de los $2^n$ intervalos de $C_n$ (en cada paso la altura se divide entre $2$ y el ancho entre $3$).

**Definición 9.1** (función de Cantor). La **función de Cantor** (*Cantor function*), también llamada **escalera del diablo** (*devil's staircase*), es el límite $\varphi(x)=\lim_{n\to\infty}\varphi_n(x)$ de las funciones de la ecuación [(9.1)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:recursion-cantor), para $x\in[0,1]$.

**Ejemplo 9.2**. **Algunos valores.** En el tercio central $\big(\tfrac13,\tfrac23\big)$ todas las $\varphi_n$ con $n\ge1$ valen $\tfrac12$, así que $\varphi=\tfrac12$ ahí. En $\big(\tfrac19,\tfrac29\big)$ vale $\tfrac14$ y en $\big(\tfrac79,\tfrac89\big)$ vale $\tfrac34$. Para un punto del conjunto de Cantor hay una receta: si $x=0.d_1d_2d_3\ldots_{(3)}$ con dígitos $d_k\in\{0,2\}$, entonces $\varphi(x)=0.\tfrac{d_1}2\tfrac{d_2}2\tfrac{d_3}2\ldots_{(2)}$, es decir, se cambia cada $2$ por un $1$ y se lee en binario. Por ejemplo, $\tfrac14=0.020202\ldots_{(3)}$, así que $\varphi\big(\tfrac14\big)=0.010101\ldots_{(2)}=\tfrac13$. Es la función $\varphi$ que en el capítulo 4 usamos para probar que $C$ no es numerable.

Un contraejemplo para no confundirse: la función de distribución de un dado también sube de $0$ a $1$ con derivada $0$ casi en todas partes, pero sube **a saltos**. La escalera del diablo no salta nunca: es continua.

**Proposición 9.3** (propiedades de la escalera). La función de Cantor $\varphi:[0,1]\to[0,1]$ cumple:

1. $\varphi_n\to\varphi$ uniformemente, y $\varphi$ es continua y creciente, con $\varphi(0)=0$ y $\varphi(1)=1$.
2. $\varphi$ es constante en cada intervalo quitado en la construcción de Cantor. Por lo tanto $\varphi'(x)=0$ para todo $x\in[0,1]\setminus C$, un conjunto de medida $1$.
3. $\int_0^1\varphi'\,d\lambda=0\neq1=\varphi(1)-\varphi(0)$.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-cantor-funcion).** **Idea:** cada paso de la recursión cambia la función a lo sumo la mitad de lo que la cambió el paso anterior, así que los cambios forman una serie geométrica y la sucesión converge uniformemente.

1. Sea $d_n=\sup_x|\varphi_{n+1}(x)-\varphi_n(x)|$. Para $n=0$, la diferencia $\varphi_1(x)-x$ es mayor en $x=\tfrac13$ y en $x=\tfrac23$, donde vale $\pm\tfrac16$; así $d_0=\tfrac16$. Para $n\ge1$, en el tercio central las dos funciones valen $\tfrac12$, y en el tercio izquierdo $\varphi_{n+1}(x)-\varphi_n(x)=\tfrac12\big(\varphi_n(3x)-\varphi_{n-1}(3x)\big)$ (igual en el derecho). Por lo tanto $d_n=\tfrac12d_{n-1}$ y $d_n=\tfrac16\,2^{-n}$. Para $m>n$, $\sup|\varphi_m-\varphi_n|\le\sum_{k\ge n}d_k=\tfrac13\,2^{-n}\to0$: la sucesión es uniformemente de Cauchy y converge uniformemente. Un límite uniforme de funciones continuas es continuo, y las desigualdades $\varphi_n(x)\le\varphi_n(y)$ para $x\le y$, $\varphi_n(0)=0$ y $\varphi_n(1)=1$ pasan al límite.
2. Si $(\alpha,\beta)$ es un intervalo quitado en el paso $k$, todas las $\varphi_n$ con $n\ge k$ valen la misma constante en él, y $\varphi$ también. Una función constante en un intervalo abierto tiene derivada $0$ en cada punto de él. El complemento de $C$ es la unión de esos intervalos y mide $1-\lambda(C)=1$ por el [Teorema 4.24](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-cantor).
3. $\varphi'=0$ salvo en $C$, que mide cero, así que su integral es $0$.

∎

La escalera también define una medida. Si la extendemos con $\varphi=0$ a la izquierda de $0$ y $\varphi=1$ a la derecha de $1$, es una función de distribución, y el [Teorema 4.35](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-stieltjes) le asocia una medida $\mu_\varphi$, la **medida de Cantor** (*Cantor measure*). No tiene átomos, porque $\varphi$ no salta ([Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-atomos)); y sin embargo pone toda su masa en $C$, que tiene longitud cero, porque $\mu_\varphi([0,1]\setminus C)$ es la suma de los cambios de $\varphi$ en los tercios quitados, que son todos cero. Es una probabilidad que no tiene densidad ni átomos. Volveremos a ella al final del capítulo.

## Funciones monótonas: derivables casi en todas partes

La escalera es monótona y tiene derivada en casi todo punto. ¿Es casualidad? No: Lebesgue probó en 1904 que **toda** función monótona es derivable casi en todas partes. Para enunciarlo con cuidado, necesitamos poder hablar de las pendientes de una función que quizá no es derivable.

La derivada es el límite de los cocientes $\frac{f(x+h)-f(x)}{h}$ cuando $h\to0$. Ese límite puede no existir, pero sus límites superior e inferior (capítulo 1) existen siempre, por la derecha y por la izquierda.

**Definición 9.4** (derivadas de Dini). Sea $f$ definida cerca de $x$ y sean, para $h>0$, los cocientes por la derecha y por la izquierda

$$
\begin{aligned}
Q^+_h&=\frac{f(x+h)-f(x)}{h},\\
Q^-_h&=\frac{f(x)-f(x-h)}{h}.
\end{aligned}
$$

Las cuatro **derivadas de Dini** (*Dini derivatives*) de $f$ en $x$ son

$$
\begin{aligned}
D^+f(x)&=\limsup_{h\to0^+}Q^+_h,\\
D_+f(x)&=\liminf_{h\to0^+}Q^+_h,\\
D^-f(x)&=\limsup_{h\to0^+}Q^-_h,\\
D_-f(x)&=\liminf_{h\to0^+}Q^-_h.
\end{aligned}
$$

Siempre existen, con valores en $[-\infty,\infty]$, y cumplen $D_+f\le D^+f$ y $D_-f\le D^-f$. La función $f$ es **derivable** en $x$ si las cuatro son iguales y finitas; su valor común es $f'(x)$.

**Ejemplo 9.5**. **$|x|$ en $0$.** Por la derecha el cociente es $\frac{|h|-0}{h}=1$ y por la izquierda es $\frac{0-|{-h}|}{h}=-1$. Así $D^+=D_+=1$ y $D^-=D_-=-1$: las derivadas laterales existen, pero no coinciden.

**Ejemplo 9.6**. **Contraejemplo: $f(x)=x\sin(1/x)$, con $f(0)=0$, en $0$.** El cociente por la derecha es $\frac{h\sin(1/h)}{h}=\sin(1/h)$, que oscila entre $-1$ y $1$ sin parar; por la izquierda es $\frac{0-(-h)\sin(-1/h)}{h}=-\sin(1/h)$. Las cuatro derivadas de Dini son $D^+=D^-=1$ y $D_+=D_-=-1$: ni siquiera hay derivadas laterales. Y con $\sqrt x$ en $0$ las dos derivadas de Dini por la derecha valen $+\infty$: hay límite, pero no es finito, y la función no es derivable.

**Teorema 9.7** (teorema de Lebesgue sobre funciones monótonas). Sea $f:[a,b]\to\mathbb R$ creciente. Entonces $f$ es derivable en casi todo punto de $[a,b]$, su derivada $f'$ (definida c.t.p.) es medible, no negativa e integrable, y

$$
\int_a^b f'\,d\lambda\ \le\ f(b)-f(a).\tag{9.2}
$$

La escalera muestra que la desigualdad puede ser estricta: $\int_0^1\varphi'=0<1$. La demostración que damos usa un lema geométrico de Frigyes Riesz.

**Lema 9.8** (lema del sol naciente). Sea $g:[a,b]\to\mathbb R$ continua y sea

$$
U=\big\{x\in(a,b):\ g(y)>g(x)\ \text{para algún } y\in(x,b]\big\}.
$$

Entonces $U$ es abierto, es una unión numerable de intervalos abiertos disjuntos $(c_k,d_k)$, y en cada uno de ellos $g(c_k)\le g(d_k)$.

El nombre viene de esta imagen: el sol sale por la derecha, a ras del horizonte, y alumbra la gráfica de $g$ de lado. Un punto $x$ queda **en la sombra** si a su derecha hay un punto más alto. El conjunto $U$ es la sombra, y el lema dice que la sombra está hecha de tramos que terminan, por la derecha, en un punto al menos tan alto como donde empiezan.

*Diagrama: El sol alumbra desde la derecha. Los tramos en sombra, marcados abajo, son los puntos que tienen algo más alto a su derecha. En cada tramo $(c_k,d_k)$ el extremo derecho está al menos tan alto como el izquierdo.* ([ver el diagrama](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-sol-naciente))

**Demostración · [Lema 9.8](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-sol-naciente).** **Idea:** si $x$ está en la sombra y el tramo terminara más bajo que $x$, el punto más alto entre $x$ y el final del tramo también estaría en la sombra, y su sombra la tendría que proyectar algo todavía más alto.

*Abierto.* Si $g(y)>g(x)$ con $y>x$, por la continuidad de $g$ también $g(y)>g(x')$ para todo $x'$ cerca de $x$. Así un entorno de $x$ está en $U$. Todo abierto de la recta es unión numerable de intervalos abiertos disjuntos, sus componentes.

*El extremo derecho no es más bajo.* Sea $(c,d)$ una componente. Si $d<b$, el punto $d$ no está en $U$ (es un borde de la componente), así que $g(y)\le g(d)$ para todo $y\in(d,b]$; si $d=b$, esa afirmación es vacía. Supongamos que algún $x\in(c,d)$ tiene $g(x)>g(d)$. Sea $M$ el máximo de $g$ en $[x,d]$ y sea $s$ el mayor punto de $[x,d]$ donde $g(s)=M$. Como $M\ge g(x)>g(d)$, $s\neq d$, y entonces $s\in(c,d)\subseteq U$: existe $y>s$ con $g(y)>M$. Si $y\le d$, eso contradice que $M$ es el máximo en $[x,d]$; si $y>d$, $g(y)\le g(d)<M$, otra contradicción. Por lo tanto $g(x)\le g(d)$ para todo $x\in(c,d)$, y haciendo $x\to c$, por continuidad, $g(c)\le g(d)$.

∎

Hay una versión con el sol por la izquierda, que se obtiene aplicando el lema a $x\mapsto g(-x)$: el conjunto de los $x$ que tienen a su **izquierda** un punto más alto es una unión de intervalos $(c_k,d_k)$ con $g(c_k)\ge g(d_k)$.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-lebesgue-monotonas).** **Idea:** si en muchos puntos la pendiente fuera mayor que $M$, la función tendría que subir más de lo que sube en total. El lema del sol naciente convierte «pendiente grande en cada punto» en «subida grande en una familia de tramos disjuntos». Hacemos la prueba para $f$ continua, que es el caso que usaremos en todo el capítulo.

**Paso 1: $D^+f<\infty$ c.t.p.** Fija $M>0$ y sea $E_M=\{x\in(a,b): D^+f(x)>M\}$. Si $x\in E_M$, hay $y>x$ con $f(y)-f(x)>M(y-x)$, es decir, $g(y)>g(x)$ para $g(t)=f(t)-Mt$. Así $E_M$ está en la sombra de $g$, que es una unión de intervalos disjuntos $(c_k,d_k)$ con $g(c_k)\le g(d_k)$, o sea $M(d_k-c_k)\le f(d_k)-f(c_k)$. Como $f$ es creciente y los intervalos son disjuntos, las subidas suman a lo sumo la subida total:

$$
\begin{aligned}\lambda^*(E_M)&\le\sum_k(d_k-c_k)\\&\le\frac1M\sum_k\big(f(d_k)-f(c_k)\big)\le\frac{f(b)-f(a)}{M}.\end{aligned}
$$

El conjunto donde $D^+f=\infty$ está dentro de todos los $E_M$, así que mide cero.

**Paso 2: $D^+f\le D_-f$ c.t.p.** Fija racionales $0<r<R$ y sea $E=\{x\in(a,b): D_-f(x)<r<R<D^+f(x)\}$. (Si $r\le0$ el conjunto es vacío, porque $D_-f\ge0$ para $f$ creciente.) Probamos primero una afirmación: *para todo intervalo $(\alpha,\beta)\subseteq(a,b)$, el conjunto $E\cap(\alpha,\beta)$ está cubierto por intervalos abiertos disjuntos dentro de $(\alpha,\beta)$ de largo total a lo sumo $\frac rR(\beta-\alpha)$.*

Sea $g_1(t)=f(t)-rt$ en $[\alpha,\beta]$. Si $x\in E\cap(\alpha,\beta)$, como $D_-f(x)<r$ hay $y<x$, tan cerca como queramos, con $f(x)-f(y)<r(x-y)$, es decir $g_1(y)>g_1(x)$. Por el lema con el sol por la izquierda, $x$ está en un intervalo $(c_j,d_j)$ con $g_1(c_j)\ge g_1(d_j)$, o sea $f(d_j)-f(c_j)\le r(d_j-c_j)$. Dentro de cada $(c_j,d_j)$ usamos $g_2(t)=f(t)-Rt$: si $x\in E\cap(c_j,d_j)$, como $D^+f(x)>R$ hay $y\in(x,d_j]$ con $g_2(y)>g_2(x)$, y el lema da intervalos disjuntos $(c_{jk},d_{jk})\subseteq(c_j,d_j)$ que cubren esos puntos, con $R(d_{jk}-c_{jk})\le f(d_{jk})-f(c_{jk})$. Sumando,

$$
\begin{aligned}\sum_k(d_{jk}-c_{jk})&\le\frac1R\big(f(d_j)-f(c_j)\big)\\&\le\frac rR(d_j-c_j),\end{aligned}
$$

y sumando en $j$ queda la afirmación. Ahora la aplicamos a $(a,b)$, después a cada uno de los intervalos que obtuvimos, y así $n$ veces: $E$ queda cubierto por intervalos de largo total a lo sumo $(r/R)^n(b-a)$, que tiende a $0$. Así $\lambda^*(E)=0$. El conjunto donde $D_-f<D^+f$ es la unión de estos $E$ sobre todos los pares de racionales, una unión numerable de conjuntos de medida cero.

**Paso 3: las cuatro derivadas coinciden.** La función $\tilde f(x)=-f(-x)$ en $[-b,-a]$ también es creciente y continua, y una cuenta directa da $D^+\tilde f(x)=D^-f(-x)$ y $D_-\tilde f(x)=D_+f(-x)$. El paso 2 aplicado a $\tilde f$ dice que $D^-f\le D_+f$ c.t.p. Juntando todo, casi en todas partes

$$
D^+f\le D_-f\le D^-f\le D_+f\le D^+f,
$$

así que las cuatro son iguales, y por el paso 1 son finitas: $f$ es derivable c.t.p.

**Paso 4: la integral.** Extiende $f$ con $f(x)=f(b)$ para $x>b$ y sea $g_n(x)=n\big(f(x+\tfrac1n)-f(x)\big)$. Cada $g_n$ es medible y no negativa, y $g_n\to f'$ c.t.p., así que $f'$ es medible y no negativa. Por el lema de Fatou (capítulo 7),

$$
\begin{aligned}\int_a^bf'&\le\liminf_{n}\int_a^bg_n\\&=\liminf_n\Big(n\int_b^{b+1/n}f-n\int_a^{a+1/n}f\Big)\le f(b)-f(a),\end{aligned}
$$

porque la primera integral vale $f(b)$ y la segunda es al menos $f(a)$. En particular $f'$ es integrable.

∎

**Observación 9.9**. Si $f$ tiene saltos, el lema del sol naciente necesita una versión que admita saltos (Riesz la dio en 1932), o se usa otra herramienta, el **lema de recubrimiento de Vitali** (*Vitali covering lemma*). La conclusión es la misma, y no damos ese detalle. En este capítulo todas las funciones monótonas a las que aplicaremos el teorema serán continuas.

## Funciones de variación acotada

Las funciones monótonas son derivables c.t.p. ¿Qué otras funciones heredan esa propiedad? Una diferencia de crecientes, $f=g-h$, es derivable donde lo sean $g$ y $h$, o sea c.t.p. La pregunta es cómo reconocer, mirando solo a $f$, si se puede escribir así. La respuesta es medir **cuánto sube y baja en total**.

> **Imagínalo así.** Un excursionista sale de un refugio y vuelve al mismo refugio. El desnivel neto es cero, pero sus piernas saben cuánto subió y cuánto bajó en total. La variación total es ese «desnivel acumulado». Una ruta de variación acotada es una que se puede caminar con piernas finitas, aunque tenga muchas subidas y bajadas.

Para una **partición** (*partition*) $P$: $a=x_0<x_1<\dots<x_n=b$ de $[a,b]$, sumamos los cambios en valor absoluto:

$$
V(f,P)=\sum_{i=1}^n|f(x_i)-f(x_{i-1})| .
$$

Si agregamos un punto a la partición, por la desigualdad triangular la suma no baja. Refinar solo puede revelar más subidas y bajadas.

**Definición 9.10** (variación total y variación acotada). La **variación total** (*total variation*) de $f$ en $[a,b]$ es

$$
V_a^b(f)=\sup_P V(f,P),\tag{9.3}
$$

el supremo sobre todas las particiones de $[a,b]$. La función es **de variación acotada** (*bounded variation*, abreviado BV) si $V_a^b(f)<\infty$.

**Ejemplo 9.11**. Si $f$ es creciente, toda suma $V(f,P)$ es telescópica y vale $f(b)-f(a)$: la variación total es la subida total. Si $f$ es **de Lipschitz** (*Lipschitz function*) con constante $L$, es decir $|f(x)-f(y)|\le L|x-y|$, entonces $V(f,P)\le L\sum(x_i-x_{i-1})=L(b-a)$. Toda función con derivada acotada es de Lipschitz, por el teorema del valor medio. Por ejemplo, $\sin x$ en $[0,2\pi]$ sube $1$, baja $2$ y sube $1$: $V_0^{2\pi}(\sin)=4$.

**Ejemplo 9.12**. **Contraejemplo: $f(x)=x\sin(1/x)$, con $f(0)=0$, no es de variación acotada en $[0,1]$**, aunque es continua. En los puntos $t_k=\frac{1}{\pi/2+k\pi}$ vale $\sin(1/t_k)=(-1)^k$, así que $f(t_k)=(-1)^kt_k$. Con la partición $0<t_N<t_{N-1}<\dots<t_0<1$,

$$
\begin{aligned}V(f,P)&\ge\sum_{k=0}^{N-1}|f(t_k)-f(t_{k+1})|=\sum_{k=0}^{N-1}(t_k+t_{k+1})\\&\ge\sum_{k=0}^{N-1}\frac1{\pi/2+k\pi}\\&\ge\frac1\pi\sum_{k=1}^{N}\frac1k ,\end{aligned}
$$

y la serie armónica diverge. La función oscila con amplitud que baja como $x$, demasiado despacio. En cambio, $x^2\sin(1/x)$ sí es de variación acotada: su derivada $2x\sin(1/x)-\cos(1/x)$ (y $0$ en el origen) está acotada por $3$.

> **Laboratorio interactivo: Variación total: ¿converge o explota?**
>
> Elige una función y mueve el número de puntos de la partición. La poligonal une los puntos $(x_i,f(x_i))$ y su largo vertical es la suma $V(f,P)$. Abajo, mira cómo cambia la suma al refinar, o la descomposición de Jordan: la subida acumulada, la bajada acumulada y su diferencia.
>
> Se usa en la página: https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-lab-2

**Proposición 9.13** (propiedades de la variación). Sea $f:[a,b]\to\mathbb R$.

1. **Aditividad.** Si $a<c<b$, $V_a^b(f)=V_a^c(f)+V_c^b(f)$.
2. Para todo $x\in[a,b]$, $|f(x)-f(a)|\le V_a^x(f)$. En particular, toda función de variación acotada es acotada.
3. $V_a^b(f+g)\le V_a^b(f)+V_a^b(g)$ y $V_a^b(cf)=|c|\,V_a^b(f)$.

**Demostración · [Proposición 9.13](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-variacion).** **Idea:** agregar el punto $c$ a una partición no baja la suma y la parte en dos sumas, una de cada lado.

1. Dada una partición $P$ de $[a,b]$, agregarle $c$ no baja la suma, y la nueva suma es $V(f,P_1)+V(f,P_2)$ con $P_1$ partición de $[a,c]$ y $P_2$ de $[c,b]$; así $V(f,P)\le V_a^c+V_c^b$. Al revés, juntar una partición de cada lado da una de $[a,b]$, así que $V(f,P_1)+V(f,P_2)\le V_a^b$; tomando supremos, $V_a^c+V_c^b\le V_a^b$.
2. La partición $a<x$ (con un solo intervalo) da $|f(x)-f(a)|\le V_a^x\le V_a^b$, y entonces $|f(x)|\le|f(a)|+V_a^b$.
3. Para cada partición, $|\Delta(f+g)|\le|\Delta f|+|\Delta g|$ en cada intervalo; sumando y tomando supremos sale la desigualdad. La segunda es inmediata.

∎

El resultado central de esta sección dice que la variación acotada es exactamente lo que buscábamos.

**Teorema 9.14** (descomposición de Jordan). Una función $f:[a,b]\to\mathbb R$ es de variación acotada si y solo si es la diferencia de dos funciones crecientes. Más aún, si $V(x)=V_a^x(f)$ (con $V(a)=0$), las funciones

$$
\begin{aligned}P(x)&=\tfrac12\big(V(x)+f(x)-f(a)\big),\\ N(x)&=\tfrac12\big(V(x)-f(x)+f(a)\big)\end{aligned}
$$

son crecientes y cumplen $f(x)=f(a)+P(x)-N(x)$ y $V(x)=P(x)+N(x)$.

$P$ es la **variación positiva** (*positive variation*), lo que $f$ ha subido en total hasta $x$, y $N$ es la **variación negativa** (*negative variation*), lo que ha bajado. Es la contabilidad del excursionista: desnivel neto igual a subida acumulada menos bajada acumulada.

**Demostración · [Teorema 9.14](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-jordan).** **Idea:** entre $x$ e $y$ la variación total crece al menos lo que cambia $f$, para arriba o para abajo; por eso sumarle o restarle $f$ deja algo creciente.

Si $f$ es de variación acotada y $x<y$, por la aditividad y la parte 2 de la [Proposición 9.13](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-variacion), $V(y)-V(x)=V_x^y(f)\ge|f(y)-f(x)|$. Entonces

$$
\begin{aligned}2\big(P(y)-P(x)\big)&=V_x^y(f)+\big(f(y)-f(x)\big)\ge0,\\ 2\big(N(y)-N(x)\big)&=V_x^y(f)-\big(f(y)-f(x)\big)\ge0 .\end{aligned}
$$

Las identidades $P-N=f-f(a)$ y $P+N=V$ salen de sumar y restar. Recíprocamente, si $f=g-h$ con $g$ y $h$ crecientes, por la parte 3 de la [Proposición 9.13](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-variacion), $V_a^b(f)\le V_a^b(g)+V_a^b(h)=\big(g(b)-g(a)\big)+\big(h(b)-h(a)\big)<\infty$.

∎

**Corolario 9.15**. Si $f$ es de variación acotada en $[a,b]$, entonces es derivable c.t.p., $f'$ es integrable y

$$
\int_a^b|f'|\,d\lambda\le V_a^b(f).
$$

**Demostración · [Corolario 9.15](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#cor-va-derivable).** **Idea:** la derivada de $f$ es la de la subida menos la de la bajada, y cada una se controla con el teorema de Lebesgue.

Por el [Teorema 9.14](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-jordan), $f=f(a)+P-N$ con $P$ y $N$ crecientes. Por el [Teorema 9.7](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-lebesgue-monotonas), $P$ y $N$ son derivables c.t.p., y donde lo son las dos, $f'=P'-N'$ y $|f'|\le P'+N'$. Integrando y usando [(9.2)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:lebesgue-desigualdad) para $P$ y $N$, $\int_a^b|f'|\le P(b)+N(b)=V(b)=V_a^b(f)$.

∎

**Observación 9.16**. Las funciones de variación acotada heredan otras propiedades de las crecientes: tienen límites laterales en todo punto y a lo sumo una cantidad numerable de discontinuidades, todas de salto, como las funciones de distribución del capítulo 4. Una función continua puede no ser de variación acotada (el [Ejemplo 9.12](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#ej-va-xsin)), y una de variación acotada puede no ser continua (un escalón).

## La integral indefinida: la primera mitad del teorema fundamental

Ahora tomamos una función integrable cualquiera, $f\in L^1([a,b])$, y su **integral indefinida** (*indefinite integral*)

$$
F(x)=\int_a^x f\,d\lambda=\int_{[a,x]}f\,d\lambda,\qquad x\in[a,b].
$$

**Proposición 9.17**. Si $f$ es integrable en $[a,b]$, su integral indefinida $F$ es continua y de variación acotada, con $V_a^b(F)\le\int_a^b|f|\,d\lambda$.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integral-indefinida).** **Idea:** lo que cambia $F$ entre dos puntos está controlado por la integral de $|f|$ entre ellos.

Para $x<y$, $|F(y)-F(x)|=\big|\int_x^yf\big|\le\int_x^y|f|$. Sumando sobre una partición, $V(F,P)\le\int_a^b|f|$. Para la continuidad: si $y_n\to x$, las funciones $|f|\,\mathbf 1_{[x,y_n]}$ (o $[y_n,x]$) tienden a $0$ c.t.p. y están dominadas por $|f|$, así que su integral tiende a $0$ por el teorema de convergencia dominada del capítulo 7.

∎

Por el [Corolario 9.15](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#cor-va-derivable), $F$ es derivable c.t.p. Falta ver que su derivada es $f$. Para eso usamos un lema que dice que una función queda determinada, casi en todas partes, por sus integrales sobre intervalos.

**Lema 9.18**. Si $f$ es integrable en $[a,b]$ y $\int_a^xf\,d\lambda=0$ para todo $x\in[a,b]$, entonces $f=0$ c.t.p.

**Demostración · [Lema 9.18](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-integral-cero).** **Idea:** la familia de conjuntos donde la integral de $f$ es cero contiene a los intervalos y es un λ-sistema; el teorema π-λ del capítulo 2 la extiende a todos los borelianos.

Restando, $\int_{(x,y]}f=0$ para todos $a\le x<y\le b$. Sea $\mathcal D$ la familia de los borelianos $B\subseteq[a,b]$ con $\int_Bf=0$. Contiene a $[a,b]$; si $B\in\mathcal D$, $\int_{[a,b]\setminus B}f=\int_{[a,b]}f-\int_Bf=0$; y si $B_1,B_2,\dots\in\mathcal D$ son disjuntos, $\int_{\bigcup B_n}f=\sum_n\int_{B_n}f=0$ por convergencia dominada (las sumas parciales $f\,\mathbf 1_{B_1\cup\dots\cup B_n}$ están dominadas por $|f|$). Así $\mathcal D$ es un λ-sistema que contiene al π-sistema de los intervalos $(x,y]$ y a $\{a\}$, y por el [Teorema 2.26](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-pi-lambda) contiene a todos los borelianos de $[a,b]$. Todo medible Lebesgue difiere de un boreliano en un conjunto de medida cero ([Teorema 4.21](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-regularidad)), así que $\int_Af=0$ para todo $A$ medible. Con $A=\{f>0\}$ queda $\int_{\{f>0\}}f=0$, y como el integrando es positivo en $A$, $\lambda(A)=0$. Lo mismo con $\{f<0\}$.

∎

**Teorema 9.19** (teorema de diferenciación de Lebesgue). Si $f$ es integrable en $[a,b]$ y $F(x)=\int_a^xf\,d\lambda$, entonces $F'(x)=f(x)$ para casi todo $x\in[a,b]$.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-diferenciacion-lebesgue).** **Idea:** si $f$ es acotada, los cocientes de $F$ están acotados y la convergencia dominada permite pasar al límite bajo la integral; el lema anterior hace el resto. Para $f$ no acotada, se corta $f$ a una altura $n$ y se usa la desigualdad del teorema de Lebesgue para cerrar el argumento.

**Caso 1: $|f|\le M$.** Entonces $|F(y)-F(x)|\le M|y-x|$: $F$ es de Lipschitz, de variación acotada, y su función de variación también es de Lipschitz, así que es derivable c.t.p. por el [Corolario 9.15](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#cor-va-derivable) y $|F'|\le M$. Extiende $f$ con $0$ a la derecha de $b$ (así $F(x)=F(b)$ para $x>b$) y sea $g_n(x)=n\big(F(x+\tfrac1n)-F(x)\big)$. Entonces $|g_n|\le M$ y $g_n\to F'$ c.t.p. Para $c\in[a,b]$, por convergencia dominada,

$$
\begin{aligned}\int_a^cF'&=\lim_n\int_a^cg_n=\lim_n\Big(n\int_c^{c+1/n}F-n\int_a^{a+1/n}F\Big)\\&=F(c)-F(a)=\int_a^cf,\end{aligned}
$$

donde el límite se calcula con la continuidad de $F$. Así $\int_a^c(F'-f)=0$ para todo $c$, y el [Lema 9.18](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-integral-cero) da $F'=f$ c.t.p.

**Caso 2: $f\ge0$.** Sea $f_n=\min(f,n)$. Escribimos $F=F_n+G_n$ con $F_n(x)=\int_a^xf_n$ y $G_n(x)=\int_a^x(f-f_n)$. La función $G_n$ es creciente y continua, así que $G_n'\ge0$ c.t.p.; por el caso 1, $F_n'=f_n$ c.t.p. Como $F$ es creciente y continua, es derivable c.t.p. y $F'=F_n'+G_n'\ge f_n$ c.t.p., para cada $n$. Haciendo $n\to\infty$, $F'\ge f$ c.t.p. Entonces, usando [(9.2)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:lebesgue-desigualdad) para $F$,

$$
\int_a^bf=F(b)-F(a)\ \ge\ \int_a^bF'\ \ge\ \int_a^bf .
$$

Así $\int_a^b(F'-f)=0$ con $F'-f\ge0$ c.t.p., y por lo tanto $F'=f$ c.t.p.

**Caso general.** $f=f^+-f^-$, y se aplica el caso 2 a cada parte.

∎

Hay una versión más fuerte, que dice que casi todo punto es un buen representante de los valores de $f$ a su alrededor.

**Definición 9.20** (punto de Lebesgue). Sea $f$ integrable en $[a,b]$. Un punto $x\in(a,b)$ con $f(x)$ finito es un **punto de Lebesgue** (*Lebesgue point*) de $f$ si

$$
\frac1{2h}\int_{x-h}^{x+h}|f(t)-f(x)|\,dt\ \xrightarrow[h\to0^+]{}\ 0 .
$$

**Ejemplo 9.21**. **Ejemplo y contraejemplo.** Si $f$ es continua en $x$, el integrando de la definición es pequeño cerca de $x$ y $x$ es punto de Lebesgue. Con el escalón $f=\mathbf 1_{[0,\infty)}$, el punto $x=0$ no lo es: en $[-h,0)$ el integrando vale $|0-1|=1$ y en $[0,h]$ vale $0$, así que el promedio es $\tfrac12$ para todo $h$. Los promedios de $f$ mismo, $\frac1{2h}\int_{-h}^hf=\tfrac12$, tampoco se acercan a $f(0)=1$.

**Corolario 9.22** (casi todo punto es de Lebesgue). Si $f$ es integrable en $[a,b]$, casi todo punto de $[a,b]$ es un punto de Lebesgue de $f$. En cada punto de Lebesgue, $\frac1{2h}\int_{x-h}^{x+h}f\to f(x)$ y $F'(x)=f(x)$.

**Demostración · [Corolario 9.22](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#cor-puntos-lebesgue).** **Idea:** el teorema de diferenciación aplicado a $|f-q|$, para cada racional $q$, da el resultado para los valores racionales; los demás valores se aproximan con racionales.

Para cada $q\in\mathbb Q$, la función $|f-q|$ es integrable y, por el [Teorema 9.19](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-diferenciacion-lebesgue) (aplicado con incrementos a los dos lados), $\frac1{2h}\int_{x-h}^{x+h}|f(t)-q|\,dt\to|f(x)-q|$ para $x$ fuera de un conjunto $Z_q$ de medida cero. Sea $Z$ la unión de los $Z_q$ y de los puntos donde $f$ es infinita: mide cero. Si $x\notin Z$ y $q$ es un racional, por la desigualdad triangular

$$
\begin{aligned}\frac1{2h}\int_{x-h}^{x+h}|f(t)-f(x)|\,dt&\le\frac1{2h}\int_{x-h}^{x+h}|f(t)-q|\,dt+|q-f(x)|\\&\xrightarrow[h\to0]{}\ 2|f(x)-q| ,\end{aligned}
$$

y como $q$ puede estar tan cerca de $f(x)$ como queramos, el límite es $0$. La segunda afirmación sale de $\big|\frac1{2h}\int_{x-h}^{x+h}f-f(x)\big|\le\frac1{2h}\int_{x-h}^{x+h}|f-f(x)|$, y la tercera de $\big|\frac{F(x+h)-F(x)}h-f(x)\big|\le\frac1h\int_x^{x+h}|f-f(x)|\le\frac2{2h}\int_{x-h}^{x+h}|f-f(x)|$.

∎

> **Laboratorio interactivo: Promedios que se encogen: los puntos de Lebesgue**
>
> Elige una función y un punto $x$, y achica la ventana $h$. Arriba está el promedio de $f$ en $[x-h,x+h]$ como una franja horizontal. Abajo están, en escala logarítmica de $h$, el promedio de $f$ y el promedio de $|f-f(x)|$: en un punto de Lebesgue el segundo se va a cero.
>
> Se usa en la página: https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-lab-4

En el punto $0$ de $\sin(1/x)$ (con $f(0)=0$), el laboratorio muestra una sutileza: el promedio de $f$ es exactamente $0=f(0)$ para todo $h$, porque la función es impar, pero el promedio de $|f-f(0)|=|\sin(1/x)|$ se queda cerca de $2/\pi$. Que los promedios converjan a $f(x)$ no basta para ser punto de Lebesgue.

## Continuidad absoluta: la segunda mitad del teorema fundamental

Ya sabemos que una integral indefinida es continua, de variación acotada y tiene a $f$ por derivada. La escalera del diablo también es continua y de variación acotada, pero no es la integral de su derivada. ¿Qué propiedad tiene una integral indefinida que la escalera no tiene? La respuesta: la escalera concentra toda su subida en conjuntos de longitud total tan chica como queramos. Una integral no puede hacer eso.

**Definición 9.23** (continuidad absoluta). Una función $f:[a,b]\to\mathbb R$ es **absolutamente continua** (*absolutely continuous*, abreviado AC) si para todo $\varepsilon>0$ existe $\delta>0$ tal que, para toda familia finita de intervalos disjuntos $(a_1,b_1),\dots,(a_n,b_n)$ dentro de $[a,b]$,

$$
\sum_{i=1}^n(b_i-a_i)<\delta\ \Rightarrow\ \sum_{i=1}^n|f(b_i)-f(a_i)|<\varepsilon .
$$

Con un solo intervalo, la definición es la continuidad uniforme. La continuidad absoluta pide más: que muchos intervalos chicos, **juntos**, no puedan producir un cambio grande.

**Ejemplo 9.24**. Toda función de Lipschitz con constante $L$ es absolutamente continua: basta $\delta=\varepsilon/L$. La función $\sqrt x$ en $[0,1]$ no es de Lipschitz (su pendiente explota en $0$), pero sí es absolutamente continua: es la integral indefinida de $\frac1{2\sqrt t}$, que es integrable, y la [Proposición 9.27](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integral-ac) de abajo dice que toda integral indefinida es absolutamente continua.

**Ejemplo 9.25**. **Contraejemplo: la escalera del diablo es continua pero no absolutamente continua.** Toma $\varepsilon=\tfrac12$ y cualquier $\delta>0$. Elige $n$ con $(2/3)^n<\delta$. Los $2^n$ intervalos de $C_n$ son disjuntos (salvo extremos, que no afectan) y su largo total es $(2/3)^n<\delta$, pero $\varphi$ sube $2^{-n}$ en cada uno: la suma de sus cambios es $2^n\cdot2^{-n}=1>\varepsilon$. Toda la subida ocurre dentro de un conjunto tan corto como queramos.

**Proposición 9.26**. Si $f$ es absolutamente continua en $[a,b]$, entonces es uniformemente continua y de variación acotada, y su función de variación $V(x)=V_a^x(f)$ es continua. En consecuencia, las funciones $P$ y $N$ de su descomposición de Jordan son crecientes y continuas.

**Demostración · [Proposición 9.26](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-ac-va).** **Idea:** una partición de un intervalo corto es una familia de intervalos disjuntos de largo total corto.

Toma el $\delta$ de la definición para $\varepsilon=1$. Si $0<y-x<\delta$, toda partición de $[x,y]$ es una familia de intervalos disjuntos de largo total menor que $\delta$, así que $V_x^y(f)\le1$. Partiendo $[a,b]$ en $m$ pedazos de largo menor que $\delta$, la aditividad da $V_a^b(f)\le m$. El mismo argumento con un $\varepsilon$ cualquiera da $V(y)-V(x)=V_x^y(f)\le\varepsilon$ cuando $0<y-x<\delta$: $V$ es (uniformemente) continua, y por lo tanto $P$ y $N$ también.

∎

**Proposición 9.27**. Si $f$ es integrable en $[a,b]$, su integral indefinida $F(x)=\int_a^xf\,d\lambda$ es absolutamente continua.

**Demostración · [Proposición 9.27](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integral-ac).** **Idea:** la integral de $|f|$ sobre un conjunto pequeño es pequeña. Donde $|f|$ es grande hay poco conjunto, y donde es chica la integral es chica.

Primero, la **continuidad absoluta de la integral**: para todo $\varepsilon>0$ hay $\delta>0$ tal que $\lambda(A)<\delta$ implica $\int_A|f|<\varepsilon$. En efecto, $|f|\,\mathbf 1_{\{|f|>M\}}\to0$ c.t.p. cuando $M\to\infty$, dominada por $|f|$, así que existe $M$ con $\int_{\{|f|>M\}}|f|<\varepsilon/2$. Con $\delta=\varepsilon/(2M)$,

$$
\begin{aligned}\int_A|f|&\le\int_{A\cap\{|f|\le M\}}|f|+\int_{\{|f|>M\}}|f|\\&<M\,\lambda(A)+\frac\varepsilon2<\varepsilon .\end{aligned}
$$

Ahora, si $(a_i,b_i)$ son disjuntos con $\sum(b_i-a_i)<\delta$ y $A$ es su unión, $\lambda(A)<\delta$ y $\sum_i|F(b_i)-F(a_i)|\le\sum_i\int_{a_i}^{b_i}|f|=\int_A|f|<\varepsilon$.

∎

El paso que falta es el recíproco, y su corazón es este lema: una función absolutamente continua con derivada nula no puede subir.

**Lema 9.28**. Si $f$ es absolutamente continua en $[a,b]$ y $f'=0$ c.t.p., entonces $f$ es constante.

**Demostración · [Lema 9.28](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-ac-derivada-cero).** **Idea:** donde $f'=0$, la función $g(t)=\varepsilon t-f(t)$ tiene pendiente positiva, así que esos puntos están en la sombra de $g$. La sombra cubre casi todo $[a,b]$, y en cada tramo de sombra $g$ no baja. Lo que queda fuera de unos pocos tramos es corto, y ahí la continuidad absoluta impide que $g$ baje mucho.

Fija $\varepsilon>0$ y $\eta>0$, y sea $g(t)=\varepsilon t-f(t)$, que es absolutamente continua. En cada $x\in(a,b)$ con $f'(x)=0$ se tiene $g'(x)=\varepsilon>0$, así que hay $y>x$ con $g(y)>g(x)$: $x$ está en el conjunto $U$ del [Lema 9.8](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-sol-naciente) para $g$. Como $f'=0$ c.t.p., $\lambda(U)=b-a$. Sea $\delta$ el de la continuidad absoluta de $g$ para $\eta$. Las componentes $(c_k,d_k)$ de $U$ suman $b-a$, así que podemos elegir una cantidad finita, ordenadas de izquierda a derecha, $(c_1,d_1),\dots,(c_m,d_m)$, con largo total mayor que $(b-a)-\delta$. Los huecos $[a,c_1],[d_1,c_2],\dots,[d_m,b]$ son intervalos disjuntos de largo total menor que $\delta$. Entonces

$$
\begin{aligned}g(b)-g(a)&=\sum_{k=1}^m\big(g(d_k)-g(c_k)\big)\\&\quad+\sum_{\text{huecos}}\big(g(\text{fin})-g(\text{inicio})\big)\ \ge\ 0-\eta ,\end{aligned}
$$

porque cada término de la primera suma es $\ge0$ por el lema y la segunda suma es, en valor absoluto, menor que $\eta$. Así $f(b)-f(a)\le\varepsilon(b-a)+\eta$, y como $\varepsilon$ y $\eta$ son arbitrarios, $f(b)\le f(a)$. Aplicando lo mismo a $-f$, $f(b)\ge f(a)$. Y como todo esto vale en cualquier $[a,x]$, $f(x)=f(a)$ para todo $x$.

∎

**Teorema 9.29** (teorema fundamental del cálculo de Lebesgue). Para $F:[a,b]\to\mathbb R$ son equivalentes:

1. $F$ es absolutamente continua;
2. $F$ es una integral indefinida: existe $f$ integrable con $F(x)=F(a)+\int_a^xf\,d\lambda$ para todo $x$;
3. $F$ es derivable c.t.p., $F'$ es integrable y, para todo $x\in[a,b]$,

$$
F(x)=F(a)+\int_a^xF'\,d\lambda .\tag{9.4}
$$

**Demostración · [Teorema 9.29](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-fundamental-lebesgue).** **Idea:** a una función absolutamente continua le restamos la integral de su derivada. Lo que queda es absolutamente continuo y tiene derivada cero, así que es constante.

$2\Rightarrow1$ es la [Proposición 9.27](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integral-ac), y $3\Rightarrow2$ es inmediato con $f=F'$. Falta $1\Rightarrow3$. Si $F$ es absolutamente continua, por la [Proposición 9.26](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-ac-va) es de variación acotada con partes de Jordan continuas, así que por el [Corolario 9.15](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#cor-va-derivable) es derivable c.t.p. y $F'$ es integrable. Sea $G(x)=\int_a^xF'$. Por la [Proposición 9.27](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integral-ac) $G$ es absolutamente continua, y por el [Teorema 9.19](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-diferenciacion-lebesgue) $G'=F'$ c.t.p. La diferencia $H=F-G$ es absolutamente continua (una diferencia de funciones AC lo es) y $H'=0$ c.t.p., así que por el [Lema 9.28](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-ac-derivada-cero) es constante: $H(x)=H(a)=F(a)$. Eso es [(9.4)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:fundamental-lebesgue).

∎

Las dos mitades del teorema fundamental quedan así, en la versión de Lebesgue:

- **Integrar y derivar.** Riemann: si $f$ es continua, $F'=f$ en todo punto. Lebesgue: si $f$ es integrable, $F'=f$ c.t.p.
- **Derivar e integrar.** Riemann: si $F$ tiene derivada continua, $\int_a^bF'=F(b)-F(a)$. Lebesgue: $\int_a^xF'=F(x)-F(a)$ para todo $x$ si y solo si $F$ es absolutamente continua.

*Diagrama: Cada familia contiene a la siguiente, y en cada anillo hay un ejemplo que no pasa al anillo de adentro. La escalera del diablo vive entre las funciones continuas de variación acotada y las absolutamente continuas: ahí falla el teorema fundamental.* ([ver el diagrama](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-clases))

**Definición 9.30** (función singular). Una función $f$ de variación acotada en $[a,b]$ es **singular** (*singular function*) si $f'=0$ c.t.p. y $f$ no es constante.

La escalera del diablo es singular, y también lo es cualquier escalón. Un contraejemplo: $x^2$ no es singular, porque su derivada es $2x$. Por el [Lema 9.28](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#lema-ac-derivada-cero), una función singular nunca es absolutamente continua. Y toda función creciente se parte en tres pedazos: $F=F_{ac}+F_{s}+F_{d}$, donde $F_{ac}(x)=\int_a^xF'$ es absolutamente continua, $F_{d}$ es la suma de los saltos y $F_{s}$ es continua y singular. El primero tiene densidad, el último sube a saltos y el del medio es una «escalera del diablo». En la sección siguiente veremos que esto es un caso particular de un teorema sobre medidas.

## Medidas absolutamente continuas y el teorema de Radon–Nikodym

Una función creciente y continua por la derecha $F$ es lo mismo que una medida $\mu_F$ en la recta ([Teorema 4.35](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-stieltjes)), con $\mu_F((x,y])=F(y)-F(x)$. Traduzcamos lo que aprendimos:

- Si $F$ es absolutamente continua, $\mu_F((x,y])=\int_x^yF'\,d\lambda$, y entonces (por el [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas)) $\mu_F(A)=\int_AF'\,d\lambda$ para todo boreliano: **$\mu_F$ tiene densidad $F'$ respecto de $\lambda$**.
- Si $F=\varphi$ es la escalera, $\mu_\varphi$ pone toda su masa en $C$, que tiene longitud cero: **$\mu_\varphi$ vive donde $\lambda$ no ve nada**.

Estas dos situaciones tienen nombre, y tienen sentido para dos medidas cualesquiera en un mismo espacio medible $(\Omega,\mathcal F)$.

**Definición 9.31** (medida absolutamente continua). Sean $\mu$ y $\nu$ medidas en $(\Omega,\mathcal F)$. La medida $\nu$ es **absolutamente continua respecto de $\mu$** (*absolutely continuous with respect to $\mu$*), y se escribe $\nu\ll\mu$, si para todo $A\in\mathcal F$

$$
\mu(A)=0\ \Longrightarrow\ \nu(A)=0 .
$$

**Ejemplo 9.32**. Si $f\ge0$ es medible y $\nu(A)=\int_Af\,d\mu$, entonces $\nu$ es una medida (por convergencia monótona) y $\nu\ll\mu$, porque la integral sobre un conjunto de medida cero vale cero. Toda variable aleatoria con densidad da un ejemplo: la normal estándar es $\nu(A)=\int_A\frac{e^{-x^2/2}}{\sqrt{2\pi}}\,dx$, y $\nu\ll\lambda$.

**Contraejemplo.** La medida de Dirac $\delta_0$ no es absolutamente continua respecto de $\lambda$: $\lambda(\{0\})=0$ pero $\delta_0(\{0\})=1$. Tampoco lo es la medida de Cantor: $\lambda(C)=0$ y $\mu_\varphi(C)=1$.

**Definición 9.33** (medidas mutuamente singulares). Las medidas $\mu$ y $\nu$ son **mutuamente singulares** (*mutually singular*), y se escribe $\nu\perp\mu$, si existe $B\in\mathcal F$ con $\mu(B)=0$ y $\nu(B^c)=0$: viven en conjuntos disjuntos.

**Ejemplo 9.34**. $\delta_0\perp\lambda$ con $B=\{0\}$, y $\mu_\varphi\perp\lambda$ con $B=C$. Una medida discreta con átomos en los racionales es singular respecto de $\lambda$, con $B=\mathbb Q$. **Contraejemplo:** la uniforme en $[0,1]$ y la uniforme en $[0,2]$ no son mutuamente singulares; de hecho la primera es absolutamente continua respecto de la segunda, con densidad $2\cdot\mathbf 1_{[0,1]}$.

El nombre «absolutamente continua» parece no tener que ver con la definición de funciones, pero cuando $\nu$ es finita son la misma idea.

**Proposición 9.35**. Si $\nu$ es finita y $\nu\ll\mu$, para todo $\varepsilon>0$ existe $\delta>0$ tal que $\mu(A)<\delta$ implica $\nu(A)<\varepsilon$.

**Demostración · [Proposición 9.35](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-ac-epsilon-delta).** **Idea:** si no fuera así, habría conjuntos de $\mu$-medida cada vez más chica con $\nu$-medida grande; el lema de Borel–Cantelli los junta en un conjunto de $\mu$-medida cero que $\nu$ sí ve.

Supón que para algún $\varepsilon>0$ no hay tal $\delta$. Entonces para cada $n$ hay $A_n$ con $\mu(A_n)<2^{-n}$ y $\nu(A_n)\ge\varepsilon$. Sea $A=\limsup A_n$. Como $\sum\mu(A_n)<\infty$, el [Lema 3.28](https://aaramirez.github.io/medida/03-medidas.html.html#lema-borel-cantelli) da $\mu(A)=0$. Pero los conjuntos $\bigcup_{k\ge n}A_k$ decrecen hacia $A$, tienen $\nu$-medida al menos $\varepsilon$ y $\nu$ es finita, así que por el [Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida) $\nu(A)\ge\varepsilon$. Eso contradice $\nu\ll\mu$.

∎

Sin la hipótesis de que $\nu$ sea finita la proposición falla (ejercicio). Ahora el teorema principal: toda medida absolutamente continua tiene densidad.

> **Imagínalo así.** Dos mapas del mismo país: uno colorea cada región según su área ($\mu$) y otro según su población ($\nu$). Si toda región sin área tiene población cero ($\nu\ll\mu$), entonces existe una **densidad de población**, personas por kilómetro cuadrado, que integrada sobre cualquier región da su población. El teorema de Radon–Nikodym dice que esa densidad siempre existe.

**Teorema 9.36** (teorema de Radon–Nikodym). Sean $\mu$ y $\nu$ medidas σ-finitas en $(\Omega,\mathcal F)$ con $\nu\ll\mu$. Entonces existe una función medible $f:\Omega\to[0,\infty)$ tal que, para todo $A\in\mathcal F$,

$$
\nu(A)=\int_Af\,d\mu .\tag{9.5}
$$

La función $f$ es única salvo en un conjunto de $\mu$-medida cero. Se llama **derivada de Radon–Nikodym** (*Radon–Nikodym derivative*) de $\nu$ respecto de $\mu$ y se escribe $f=\dfrac{d\nu}{d\mu}$.

La notación es la de una derivada a propósito. Si $\Omega$ es finito y $\mu(\{\omega\})>0$ para cada punto, la derivada es simplemente un cociente: $\frac{d\nu}{d\mu}(\omega)=\frac{\nu(\{\omega\})}{\mu(\{\omega\})}$. En la recta, con $\nu=\mu_F$ y $F$ absolutamente continua, es $\frac{d\mu_F}{d\lambda}=F'$, la derivada de siempre: $\frac{\mu_F((x,x+h])}{\lambda((x,x+h])}\to F'(x)$. En general es el «cociente infinitesimal» $\frac{\nu(\text{pedacito})}{\mu(\text{pedacito})}$. Y cuando $\nu$ no es absolutamente continua, la parte que sobra es singular:

**Teorema 9.37** (descomposición de Lebesgue). Sean $\mu$ y $\nu$ medidas σ-finitas en $(\Omega,\mathcal F)$. Existen medidas únicas $\nu_a$ y $\nu_s$ tales que

$$
\nu=\nu_a+\nu_s,
$$

con $\nu_a\ll\mu$ y $\nu_s\perp\mu$.

Además $\nu_a$ tiene densidad respecto de $\mu$: $\nu_a(A)=\int_Af\,d\mu$ para alguna $f\ge0$ medible.

**Demostración · [Teorema 9.37](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-descomposicion-lebesgue).** **Idea (von Neumann):** la integral respecto de $\nu$ es una funcional lineal acotada en el espacio de Hilbert $L^2(\mu+\nu)$, así que es un producto interno con una función $h$. Esa $h$ vale entre $0$ y $1$; donde vale $1$ está la parte singular, y donde vale menos que $1$ la densidad es $h/(1-h)$.

*Reducción.* Si $\mu$ y $\nu$ son σ-finitas, $\Omega$ se parte en conjuntos disjuntos $\Omega_n$ donde las dos son finitas; basta hacer la prueba en cada $\Omega_n$ y sumar. Suponemos entonces $\mu$ y $\nu$ finitas, y sea $\rho=\mu+\nu$.

*Paso 1: una función $h$.* Para $g\in L^2(\rho)$, sea $L(g)=\int g\,d\nu$. Por la desigualdad de Cauchy–Schwarz, $|L(g)|\le\int|g|\,d\rho\le\rho(\Omega)^{1/2}\|g\|_{L^2(\rho)}$, así que $L$ es una funcional lineal acotada en el **espacio de Hilbert** (*Hilbert space*) $L^2(\rho)$ (capítulo 8). El teorema de representación de Riesz da $h\in L^2(\rho)$ con

$$
\int g\,d\nu=\int gh\,d\rho ,
$$

para toda $g\in L^2(\rho)$.

Con $g=\mathbf 1_A$: $\nu(A)=\int_Ah\,d\rho$, que está entre $0$ y $\rho(A)$. Si $A=\{h<0\}$, la integral es $\ge0$ con integrando negativo, así que $\rho(A)=0$; si $A=\{h>1\}$, $\int_A(h-1)\,d\rho=\nu(A)-\rho(A)=-\mu(A)\le0$ con integrando positivo, y otra vez $\rho(A)=0$. Cambiando $h$ en un conjunto de $\rho$-medida cero, $0\le h\le1$.

*Paso 2: separar.* Como $\rho=\mu+\nu$, la igualdad se reescribe

$$
\int g\,(1-h)\,d\nu=\int g\,h\,d\mu ,
$$

para $g$ acotada, y por convergencia monótona para toda $g\ge0$ medible. Sea $B=\{h=1\}$. Con $g=\mathbf 1_B$, el lado izquierdo es $0$ y el derecho es $\mu(B)$: $\mu(B)=0$. Define $\nu_s(A)=\nu(A\cap B)$ y $\nu_a(A)=\nu(A\cap B^c)$. Como $\mu(B)=0$ y $\nu_s(B^c)=0$, $\nu_s\perp\mu$.

*Paso 3: la densidad.* Con $g=\mathbf 1_{A\cap B^c}(1+h+\dots+h^n)$,

$$
\begin{aligned}&\int_{A\cap B^c}\big(1-h^{n+1}\big)\,d\nu\\&\qquad=\int_{A\cap B^c}\big(h+h^2+\dots+h^{n+1}\big)\,d\mu .\end{aligned}
$$

En $B^c$ es $0\le h<1$, así que $1-h^{n+1}\uparrow1$ y $h+\dots+h^{n+1}\uparrow\frac h{1-h}$. Por convergencia monótona en los dos lados, $\nu_a(A)=\int_Af\,d\mu$ con $f=\frac h{1-h}$ en $B^c$ y $f=0$ en $B$. En particular $\nu_a\ll\mu$.

*Unicidad.* Si también $\nu=\nu_a'+\nu_s'$, con $\nu_s'$ concentrada en un $B'$ de $\mu$-medida cero, sea $N=B\cup B'$, que tiene $\mu(N)=0$. Las partes absolutamente continuas no ven a $N$ y las singulares no ven a $N^c$. Entonces, para todo $A$, $\nu_s(A)=\nu(A\cap N)=\nu_s'(A)$ y $\nu_a(A)=\nu(A\setminus N)=\nu_a'(A)$.

∎

**Demostración · [Teorema 9.36](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-radon-nikodym).** **Idea:** si $\nu\ll\mu$, la parte singular de la descomposición de Lebesgue no tiene dónde vivir.

En la prueba anterior, $\nu_s$ vive en $B$, que tiene $\mu(B)=0$. Si $\nu\ll\mu$, $\nu(B)=0$, así que $\nu_s=0$ y $\nu=\nu_a=f\,d\mu$. Para la unicidad, supón $\nu$ finita (el caso σ-finito se hace por pedazos). Si $f$ y $\tilde f$ cumplen [(9.5)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:radon-nikodym), las dos son integrables y $\int_A(f-\tilde f)\,d\mu=0$ para todo $A$. Con $A=\{f>\tilde f\}$ el integrando es positivo, así que $\mu(A)=0$; lo mismo con $\{f<\tilde f\}$.

∎

**Ejemplo 9.38**. **La salida de una ReLU.** Si $Z$ es normal estándar e $Y=\max(Z,0)$, la ley de $Y$ es $\nu=\nu_a+\nu_s$ con $\nu_s=\tfrac12\delta_0$ (la mitad de las veces sale exactamente $0$) y $\nu_a(A)=\int_{A\cap(0,\infty)}\frac{e^{-y^2/2}}{\sqrt{2\pi}}\,dy$. La parte absolutamente continua tiene densidad, pero no integra $1$: integra $\tfrac12$. En el capítulo 4 vimos esta misma ley como una función de distribución con un salto.

Una vez que tenemos la densidad, integrar respecto de $\nu$ es integrar respecto de $\mu$ con un peso:

**Proposición 9.39** (integrar contra una densidad). Si $\nu(A)=\int_Af\,d\mu$ con $f\ge0$, entonces para toda $g\ge0$ medible

$$
\int g\,d\nu=\int g\,f\,d\mu ,\tag{9.6}
$$

y lo mismo para toda $g$ integrable respecto de $\nu$.

**Demostración · [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad).** **Idea:** la receta de siempre para probar algo de la integral: indicadoras, simples, no negativas y después todas.

Para $g=\mathbf 1_A$, [(9.6)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:integrar-densidad) es la definición de $\nu$. Por linealidad vale para funciones simples no negativas. Si $g\ge0$, hay simples $s_n\uparrow g$ (capítulo 5), y $s_nf\uparrow gf$; el teorema de convergencia monótona en los dos lados da la igualdad. Para $g$ integrable se aplica a $g^+$ y $g^-$ y se resta.

∎

**Ejemplo 9.40**. **Dos normales.** Sean $\mu=N(0,1)$ y $\nu=N(m,1)$, con densidades $p(x)=\frac{e^{-x^2/2}}{\sqrt{2\pi}}$ y $q(x)=p(x-m)$ respecto de $\lambda$. Como $p>0$ en todas partes, $\nu\ll\mu$ y, por la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad), $\nu(A)=\int_Aq\,d\lambda=\int_A\frac qp\,p\,d\lambda=\int_A\frac qp\,d\mu$. Así

$$
\begin{aligned}\frac{d\nu}{d\mu}(x)&=\frac{q(x)}{p(x)}\\&=\exp\Big(-\frac{(x-m)^2}2+\frac{x^2}2\Big)\\&=e^{mx-m^2/2} .\end{aligned}
$$

Es una exponencial: crece donde $\nu$ pone más masa que $\mu$. La relación es simétrica: $\mu\ll\nu$ también, con $\frac{d\mu}{d\nu}=e^{-mx+m^2/2}=1\big/\frac{d\nu}{d\mu}$.

> **Laboratorio interactivo: Radon–Nikodym: la densidad de una medida respecto de otra**
>
> Elige dos medidas $\mu$ y $\nu$ y mueve sus parámetros. Arriba están las dos: densidades como curvas y átomos como flechas. Abajo está la densidad $d\nu_a/d\mu$. La lectura dice si $\nu\ll\mu$, cuánto mide la parte singular y qué tan variables serían los pesos si usaras $\mu$ para simular $\nu$.
>
> Se usa en la página: https://aaramirez.github.io/medida/09-derivar-e-integrar.html#09-lab-3

**Observación 9.41**. La escalera del diablo, vista con estos ojos: la medida de Cantor $\mu_\varphi$ es **totalmente singular** respecto de $\lambda$, así que su descomposición de Lebesgue es $\nu_a=0$, $\nu_s=\mu_\varphi$. Su «derivada de Radon–Nikodym» respecto de $\lambda$ es $0$, que es justo $\varphi'$ c.t.p. La descomposición de una función creciente en parte absolutamente continua, saltos y parte singular continua, de la sección anterior, es la descomposición de Lebesgue de $\mu_F$ respecto de $\lambda$, con la parte singular partida a su vez en átomos y parte singular sin átomos.

## Cambio de variables en la integral

La fórmula de sustitución del cálculo, $\int_{g(a)}^{g(b)}f(y)\,dy=\int_a^bf(g(t))\,g'(t)\,dt$, también es una afirmación sobre derivar e integrar: el factor $g'(t)$ dice cuánto estira $g$ el eje cerca de $t$. Con lo que tenemos, la probamos para la integral de Lebesgue en dos pasos.

**Proposición 9.42** (integral respecto de la medida imagen). Sea $T:(\Omega,\mathcal F,\mu)\to(\Omega',\mathcal G)$ medible, y sea $\nu(B)=\mu(T^{-1}(B))$ la **medida imagen** (*pushforward measure*), que se escribe $\mu\circ T^{-1}$. Para toda $g:\Omega'\to[0,\infty]$ medible,

$$
\int_{\Omega'}g\,d\nu=\int_\Omega g\circ T\,d\mu ,
$$

y lo mismo para toda $g$ integrable respecto de $\nu$.

**Demostración · [Proposición 9.42](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-medida-imagen).** **Idea:** para una indicadora es la definición de $\nu$; el resto es la receta de siempre.

$\nu$ es una medida porque la preimagen respeta uniones disjuntas. Para $g=\mathbf 1_B$, $g\circ T=\mathbf 1_{T^{-1}(B)}$ y los dos lados valen $\nu(B)$. Por linealidad sale para simples, por convergencia monótona para $g\ge0$, y restando para $g$ integrable.

∎

En probabilidad esto es conocido: si $X$ es una variable aleatoria, su ley es $P\circ X^{-1}$, y la proposición dice que $E[g(X)]=\int g\,dP_X$.

**Teorema 9.43** (cambio de variables). Sea $g:[a,b]\to\mathbb R$ creciente y absolutamente continua, y sea $f$ boreliana e integrable en $[g(a),g(b)]$. Entonces $(f\circ g)\,g'$ es integrable en $[a,b]$ y

$$
\int_{g(a)}^{g(b)}f(y)\,dy=\int_a^bf(g(t))\,g'(t)\,dt .
$$

**Demostración · [Teorema 9.43](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-cambio-variables).** **Idea:** la medida $\mu_g=g'\,d\lambda$ en $[a,b]$, llevada por $g$ al eje de llegada, es la longitud. Entonces el lado izquierdo es una integral respecto de una medida imagen, y la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad) convierte $d\mu_g$ en $g'\,dt$.

Sea $\mu_g(A)=\int_Ag'\,d\lambda$ para $A\subseteq[a,b]$ boreliano. Por el [Teorema 9.29](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-fundamental-lebesgue), $\mu_g((s,t])=g(t)-g(s)$. Sea $\nu=\mu_g\circ g^{-1}$, una medida en $[g(a),g(b)]$. Si $g(a)\le c<d\le g(b)$, como $g$ es continua y creciente, $g^{-1}((c,d])=(s,t]$ con $s$ el mayor punto donde $g=c$ y $t$ el mayor donde $g=d$, así que $\nu((c,d])=g(t)-g(s)=d-c$. También $\nu(\{g(a)\})=0$. Las medidas $\nu$ y $\lambda$ son finitas, coinciden en el π-sistema de los intervalos $(c,d]$ y tienen la misma masa total $g(b)-g(a)$, así que por el [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas) coinciden en los borelianos. Para $f\ge0$ boreliana, por la [Proposición 9.42](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-medida-imagen) y la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad),

$$
\begin{aligned}\int_{g(a)}^{g(b)}f\,d\lambda&=\int f\,d\nu=\int_a^bf\circ g\,d\mu_g\\&=\int_a^bf(g(t))\,g'(t)\,dt .\end{aligned}
$$

Para $f$ integrable se aplica a $f^+$ y $f^-$; las dos integrales son finitas, lo que da la integrabilidad de $(f\circ g)g'$.

∎

**Ejemplo 9.44**. Con $g(t)=\sqrt t$ en $[0,1]$, que es absolutamente continua aunque su derivada $\frac1{2\sqrt t}$ no está acotada, la fórmula da $\int_0^1f(y)\,dy=\int_0^1\frac{f(\sqrt t)}{2\sqrt t}\,dt$ para toda $f$ integrable. Con $f(y)=y$: el lado izquierdo es $\tfrac12$ y el derecho es $\int_0^1\tfrac12\,dt=\tfrac12$.

**Contraejemplo.** Con $g=\varphi$, la escalera del diablo, y $f\equiv1$: el lado izquierdo es $\int_0^11\,dy=1$ y el derecho es $\int_0^1\varphi'(t)\,dt=0$. La fórmula falla porque $\varphi$ no es absolutamente continua: la medida que hay que usar no es $\varphi'\,dt$ sino $\mu_\varphi$, que es singular.

**Observación 9.45**. Pedimos $f$ boreliana para que $f\circ g$ sea medible: con $f$ solo medible Lebesgue, $f\circ g$ puede no serlo (el capítulo 5 construye un ejemplo con la escalera del diablo). La fórmula del cambio de variables también vale para $g$ absolutamente continua no monótona, si $f$ es boreliana y acotada; no lo probamos aquí.

## Ejemplos resueltos

**Ejemplo 9.46**. **Una descomposición de Jordan explícita.** Sea $f(x)=x^2$ en $[-1,2]$. Baja de $1$ a $0$ en $[-1,0]$ y sube de $0$ a $4$ en $[0,2]$, así que $V_{-1}^2(f)=1+4=5$. La variación hasta $x$ es $V(x)=1-x^2$ si $x\le0$ y $V(x)=1+x^2$ si $x\ge0$. Entonces $P(x)=\tfrac12\big(V(x)+x^2-1\big)$ vale $0$ para $x\le0$ y $x^2$ para $x\ge0$, y $N(x)=\tfrac12\big(V(x)-x^2+1\big)$ vale $1-x^2$ para $x\le0$ y $1$ para $x\ge0$. Se comprueba $f=1+P-N$: es la subida acumulada menos la bajada acumulada, más el valor inicial.

**Ejemplo 9.47**. **Un teorema fundamental que Riemann no puede.** Sea $F(x)=\sqrt{|x|}$ en $[-1,1]$. No es derivable en $0$ y su derivada $F'(x)=\frac{\operatorname{sgn}(x)}{2\sqrt{|x|}}$ no está acotada, así que la integral de Riemann de $F'$ ni siquiera existe (es impropia). Pero $F'$ es integrable Lebesgue ($\int_{-1}^1|F'|=2$), y $F$ es una integral indefinida, $F(x)=1+\int_{-1}^xF'\,d\lambda$, así que es absolutamente continua y el [Teorema 9.29](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-fundamental-lebesgue) da directamente $\int_{-1}^1F'\,d\lambda=F(1)-F(-1)=0$.

**Ejemplo 9.48**. **Radon–Nikodym con la medida de conteo.** En $\Omega=\{1,2,3,\dots\}$ sea $\mu$ la medida de conteo y $\nu$ la ley geométrica, $\nu(\{k\})=2^{-k}$. Como $\mu(A)=0$ solo si $A=\varnothing$, toda medida es absolutamente continua respecto de $\mu$, y $\frac{d\nu}{d\mu}(k)=2^{-k}$: la función de probabilidad. Al revés, $\mu\ll\nu$ también (los dos solo tienen al vacío como conjunto de medida cero), con $\frac{d\mu}{d\nu}(k)=2^k$. Aquí $\mu$ no es finita, pero sí σ-finita, y el teorema se aplica.

## En la práctica

> **En la práctica.** **Probabilidad: una densidad es una derivada de Radon–Nikodym.** Decir que una variable aleatoria $X$ «tiene densidad» es decir que su ley $P_X$ es absolutamente continua respecto de $\lambda$, y la densidad es $\frac{dP_X}{d\lambda}$. La función de probabilidad de una variable discreta es la derivada de su ley respecto de la medida de conteo. Una variable mixta, como la salida de una ReLU o el monto de un siniestro que vale $0$ con probabilidad positiva, no tiene densidad respecto de $\lambda$, pero sí respecto de $\lambda+\delta_0$. Y el cambio de variables da la fórmula para la densidad de $Y=g(X)$: si $g$ es creciente con inversa absolutamente continua, $p_Y(y)=p_X(g^{-1}(y))\,(g^{-1})'(y)$.
>
> **Finanzas: cambiar de medida.** Para valorar un derivado financiero se usa una **medida neutral al riesgo** (*risk-neutral measure*) $Q$, equivalente a la medida real $P$ ($Q\ll P$ y $P\ll Q$). El precio es $E_Q[\text{pago descontado}]=E_P[Z\cdot\text{pago descontado}]$, con $Z=\frac{dQ}{dP}$. En un modelo de un período en el que una acción de 100 sube a 120 o baja a 90, con tasa cero, la probabilidad neutral de subir es $q=\frac{100-90}{120-90}=\tfrac13$. Si la probabilidad real es $p=0{,}6$, la derivada vale $Z=\frac{1/3}{0{,}6}\approx0{,}56$ si sube y $Z=\frac{2/3}{0{,}4}\approx1{,}67$ si baja, y su promedio bajo $P$ es $1$. En tiempo continuo, el teorema de Girsanov da la derivada de Radon–Nikodym que hace este cambio para el movimiento browniano.
>
> **Estadística: la razón de verosimilitud.** Para decidir entre dos modelos $P_0$ y $P_1$ de los datos, la prueba más potente (lema de Neyman–Pearson) rechaza $P_0$ cuando la **razón de verosimilitud** (*likelihood ratio*) $\frac{dP_1}{dP_0}$ es grande. La «función de verosimilitud» que se maximiza para estimar un parámetro es una derivada de Radon–Nikodym respecto de una medida fija ($\lambda$ o la de conteo).
>
> **Inteligencia artificial: muestreo por importancia.** Para estimar $E_p[h(X)]$ cuando simular de $p$ es caro o los eventos importantes son raros, se simula de otra distribución $q$ y se pondera: $E_p[h]=E_q\big[h\,\frac{dp}{dq}\big]$. Es el **muestreo por importancia** (*importance sampling*), y se usa en aprendizaje por refuerzo fuera de política (*off-policy*) y en la estimación de eventos raros. Solo funciona si $p\ll q$: si $q$ no pone masa donde $p$ sí, la parte singular se pierde y el estimador queda sesgado. La divergencia de Kullback–Leibler, usada para entrenar modelos generativos, es $\int\log\frac{dP}{dQ}\,dP$, y vale $\infty$ cuando $P$ no es absolutamente continua respecto de $Q$.

### Práctica (en el navegador): Muestreo por importancia en Python

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro, borra el código de ejemplo y pega este programa. Estima $P(Z>4)$ para $Z$ normal estándar de dos maneras: simulando de $P=N(0,1)$, y simulando de $Q=N(4,1)$ y multiplicando por la derivada de Radon–Nikodym $\frac{dP}{dQ}(x)=e^{-4x+8}$.

```
import math
import random

random.seed(1)
N = 100000
u = 4.0

ingenuo = 0.0
for _ in range(N):
    if random.gauss(0, 1) > u:
        ingenuo += 1 / N

pond = 0.0
for _ in range(N):
    x = random.gauss(u, 1)
    if x > u:
        pond += math.exp(-u*x + u*u/2) / N

exacto = math.erfc(u / 2**0.5) / 2
print("exacto:     ", exacto)
print("ingenuo:    ", ingenuo)
print("importancia:", pond)
```

Cambia después `u = 4.0` por `u = 2.0` y por `u = 5.0`, y cambia la semilla `random.seed(1)` por otros números.

**Qué observar:** el valor exacto es de unas 3 en cien mil. El método ingenuo ve solo unos pocos casos (o ninguno) y su estimación salta mucho al cambiar la semilla; el muestreo por importancia acierta las primeras cifras con las mismas cien mil muestras. Con `u = 5.0` el ingenuo suele dar exactamente $0$, mientras que el ponderado sigue cerca de $2{,}9\times10^{-7}$.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Calcula $V_0^{2\pi}(\cos)$ y escribe la descomposición de Jordan de $\cos$ en $[0,2\pi]$: las funciones $P$ y $N$ explícitas.

**Pista.** El coseno baja de $1$ a $-1$ en $[0,\pi]$ y sube de $-1$ a $1$ en $[\pi,2\pi]$.

**Solución.** $V_0^{2\pi}(\cos)=2+2=4$. En $[0,\pi]$ la función solo baja: $V(x)=1-\cos x$, $P(x)=\tfrac12(V+\cos x-1)=0$ y $N(x)=\tfrac12(V-\cos x+1)=1-\cos x$. En $[\pi,2\pi]$ solo sube: $V(x)=2+(\cos x+1)=3+\cos x$, $P(x)=\tfrac12(3+\cos x+\cos x-1)=1+\cos x$ y $N(x)=\tfrac12(3+\cos x-\cos x+1)=2$. Se comprueba $\cos x=1+P(x)-N(x)$ en los dos tramos.

**Ejercicio 9.2** ★☆☆. Usa la recursión [(9.1)](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#eq:recursion-cantor) para probar que $\varphi(1-x)=1-\varphi(x)$, y deduce que $\int_0^1\varphi\,d\lambda=\tfrac12$.

**Pista.** Prueba la simetría para cada $\varphi_n$ por inducción y pasa al límite. Después cambia la variable $x\mapsto1-x$ en la integral.

**Solución.** Para $\varphi_0(x)=x$ es cierto. Si vale para $\varphi_n$ y $x\in[0,\tfrac13]$, entonces $1-x\in[\tfrac23,1]$ y $\varphi_{n+1}(1-x)=\tfrac12+\tfrac12\varphi_n(1-3x)=\tfrac12+\tfrac12\big(1-\varphi_n(3x)\big)=1-\varphi_{n+1}(x)$; en el tercio central las dos partes valen $\tfrac12$. Pasando al límite, $\varphi(1-x)=1-\varphi(x)$. Como $\lambda$ no cambia con la reflexión $x\mapsto1-x$, $I=\int_0^1\varphi(x)\,dx=\int_0^1\varphi(1-x)\,dx=\int_0^1(1-\varphi)=1-I$, así que $I=\tfrac12$.

**Ejercicio 9.3** ★★☆. Sea $F$ absolutamente continua en $[a,b]$ con $|F'|\le M$ c.t.p. Demuestra que $F$ es de Lipschitz con constante $M$. ¿Sigue siendo cierto si $F$ es solo continua y de variación acotada?

**Pista.** Usa el [Teorema 9.29](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-fundamental-lebesgue). Para la segunda pregunta, piensa en la escalera del diablo.

**Solución.** Por el teorema fundamental, $|F(y)-F(x)|=\big|\int_x^yF'\big|\le\int_x^y|F'|\le M|y-x|$. Si $F$ es solo continua y de variación acotada, no: la escalera tiene $\varphi'=0$ c.t.p. (así que $M=0$ sirve como cota), pero no es constante, y menos aún de Lipschitz con constante $0$.

**Ejercicio 9.4** ★★☆. Demuestra que la escalera del diablo no es derivable con derivada finita en ningún punto del conjunto de Cantor.

**Pista.** Si $x\in C$, para cada $n$ está en un intervalo $[s_n,t_n]$ de $C_n$, de largo $3^{-n}$, en el que $\varphi$ sube $2^{-n}$. Usa que si $\frac{a+c}{b+d}=K$ con todos positivos, entonces $\frac ab\ge K$ o $\frac cd\ge K$.

**Solución.** Sea $x\in C$ y $[s_n,t_n]$ el intervalo de $C_n$ que lo contiene. Las subidas $\varphi(t_n)-\varphi(x)$ y $\varphi(x)-\varphi(s_n)$ suman $2^{-n}$, y los largos $t_n-x$ y $x-s_n$ suman $3^{-n}$. Por la pista (si uno de los largos es cero, el otro cociente es el total), al menos uno de los cocientes $\frac{\varphi(t_n)-\varphi(x)}{t_n-x}$ o $\frac{\varphi(x)-\varphi(s_n)}{x-s_n}$ es al menos $(3/2)^n$. Hay entonces incrementos $h_n\to0$ (a un lado o al otro, con infinitos del mismo lado) con cocientes que tienden a $\infty$: $D^+\varphi(x)=\infty$ o $D^-\varphi(x)=\infty$. Si $\varphi$ fuera derivable en $x$ con derivada finita, todas las derivadas de Dini serían finitas.

**Ejercicio 9.5** ★★☆. Sean $\mu=\mathrm{Exp}(1)$ y $\nu=\mathrm{Exp}(2)$ las leyes exponenciales en $[0,\infty)$, con densidades $e^{-x}$ y $2e^{-2x}$. Calcula $\frac{d\nu}{d\mu}$ y $\frac{d\mu}{d\nu}$. Después, sea $\kappa$ la uniforme en $[0,1]$: ¿Es $\kappa\ll\mu$? ¿Es $\mu\ll\kappa$? Calcula la descomposición de Lebesgue de $\mu$ respecto de $\kappa$.

**Pista.** Usa la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad) como en el [Ejemplo 9.40](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#ej-rn-normales). Para la uniforme, fíjate en el conjunto $(1,\infty)$.

**Solución.** $\frac{d\nu}{d\mu}(x)=\frac{2e^{-2x}}{e^{-x}}=2e^{-x}$ y $\frac{d\mu}{d\nu}(x)=\tfrac12e^{x}$. La uniforme cumple $\kappa\ll\mu$ porque $\mu$ tiene densidad positiva en $[0,1]$: $\frac{d\kappa}{d\mu}=e^x\mathbf 1_{[0,1]}$. Pero $\mu\not\ll\kappa$: $\kappa((1,\infty))=0$ y $\mu((1,\infty))=e^{-1}$. La descomposición es $\mu_a(A)=\mu(A\cap[0,1])$, con $\frac{d\mu_a}{d\kappa}=e^{-x}\mathbf 1_{[0,1]}$, y $\mu_s(A)=\mu(A\cap(1,\infty))$, que vive en $(1,\infty)$, donde $\kappa$ no pone masa.

**Ejercicio 9.6** ★★☆. Sea $\mu=\lambda$ en $(0,1)$ y $\nu(A)=\int_A\frac1x\,dx$. Prueba que $\nu\ll\mu$ pero que no existe un $\delta$ que sirva para $\varepsilon=1$ en la [Proposición 9.35](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-ac-epsilon-delta). ¿Qué hipótesis falla?

**Pista.** Mira los intervalos $(t/e,\,t)$ con $t$ chico.

**Solución.** $\nu\ll\mu$ porque $\nu$ tiene densidad. Pero para $0<t<1$ el intervalo $(t/e,\,t)$ tiene $\lambda((t/e,t))<t$ y $\nu((t/e,t))=\int_{t/e}^t\frac{dx}x=\ln e=1$. Por chico que sea $\delta$, con $t<\delta$ hay un conjunto de medida menor que $\delta$ y $\nu$-medida $1$, que no es menor que $\varepsilon=1$. Falla la hipótesis de que $\nu$ sea finita: $\nu((0,1))=\infty$.

**Ejercicio 9.7** ★★☆. La variable $X$ es normal estándar y $Y=e^X$. Usa el [Teorema 9.43](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-cambio-variables) para encontrar la densidad de $Y$ (la ley lognormal).

**Pista.** $P(Y\le y)=P(X\le\ln y)$. Escribe esa probabilidad como una integral en $x$ y cambia la variable $x=\ln t$, con $g(t)=\ln t$ creciente y absolutamente continua en cada $[\varepsilon,y]$.

**Solución.** Para $y>0$, $P(Y\le y)=\int_{-\infty}^{\ln y}p(x)\,dx$, con $p$ la densidad normal. En cada $[\varepsilon,y]$ con $g(t)=\ln t$, $g'(t)=1/t$, la fórmula da $\int_{\ln\varepsilon}^{\ln y}p(x)\,dx=\int_\varepsilon^yp(\ln t)\frac1t\,dt$, y haciendo $\varepsilon\to0$ por convergencia monótona, $P(Y\le y)=\int_0^y\frac{1}{t\sqrt{2\pi}}e^{-(\ln t)^2/2}\,dt$. La densidad es $p_Y(y)=\frac{1}{y\sqrt{2\pi}}e^{-(\ln y)^2/2}$ para $y>0$, y $0$ para $y\le0$.

**Ejercicio 9.8** ★★★. Sea $\rho\ll\nu\ll\mu$, con las tres medidas σ-finitas. Demuestra la **regla de la cadena**: $\frac{d\rho}{d\mu}=\frac{d\rho}{d\nu}\cdot\frac{d\nu}{d\mu}$ c.t.p. respecto de $\mu$. Deduce que si $\nu\ll\mu$ y $\mu\ll\nu$, entonces $\frac{d\mu}{d\nu}=1\big/\frac{d\nu}{d\mu}$.

**Pista.** Usa la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad) con $g=\mathbf 1_A\frac{d\rho}{d\nu}$ y la unicidad del [Teorema 9.36](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#teo-radon-nikodym). Para la segunda parte, toma $\rho=\mu$.

**Solución.** Para todo $A$, $\rho(A)=\int_A\frac{d\rho}{d\nu}\,d\nu=\int\mathbf 1_A\frac{d\rho}{d\nu}\,d\nu=\int_A\frac{d\rho}{d\nu}\frac{d\nu}{d\mu}\,d\mu$, por la [Proposición 9.39](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#prop-integrar-densidad) aplicada a $\nu=\frac{d\nu}{d\mu}\,d\mu$ con $g=\mathbf 1_A\frac{d\rho}{d\nu}\ge0$. Por la unicidad de la derivada de Radon–Nikodym, $\frac{d\rho}{d\mu}=\frac{d\rho}{d\nu}\frac{d\nu}{d\mu}$ $\mu$-c.t.p. Con $\rho=\mu$: $1=\frac{d\mu}{d\mu}=\frac{d\mu}{d\nu}\frac{d\nu}{d\mu}$ $\mu$-c.t.p. (y también $\nu$-c.t.p., porque los conjuntos de medida cero son los mismos).

**Ejercicio 9.9** ★★★. Sea $f_a(x)=x^a\sin(1/x)$ en $(0,1]$, con $f_a(0)=0$ y $a>0$. Demuestra que $f_a$ es de variación acotada en $[0,1]$ si y solo si $a>1$.

**Pista.** Para $a\le1$ imita el [Ejemplo 9.12](https://aaramirez.github.io/medida/09-derivar-e-integrar.html#ej-va-xsin) con los mismos puntos $t_k$. Para $a>1$, en cada $[\varepsilon,1]$ la función tiene derivada continua; acota $|f_a'|$ por una función integrable en $(0,1]$ y usa el teorema fundamental.

**Solución.** Si $a\le1$, en los puntos $t_k=\frac1{\pi/2+k\pi}$ se tiene $|f_a(t_k)-f_a(t_{k+1})|=t_k^a+t_{k+1}^a\ge t_k^a\ge t_k$ (porque $t_k<1$), y la suma diverge como la armónica. Si $a>1$, $f_a'(x)=ax^{a-1}\sin(1/x)-x^{a-2}\cos(1/x)$ y $|f_a'(x)|\le a+x^{a-2}$, que es integrable en $(0,1]$ porque $a-2>-1$. En cada $[\varepsilon,1]$, $f_a$ tiene derivada acotada, así que es absolutamente continua y, por el teorema fundamental, $|f_a(y)-f_a(x)|\le\int_x^y|f_a'|$; sumando, $V_\varepsilon^1(f_a)\le\int_0^1(a+x^{a-2})\,dx=a+\frac1{a-1}$. Dada una partición $0=x_0<x_1<\dots<x_n=1$, su suma es $|f_a(x_1)-f_a(0)|$ más la suma de una partición de $[x_1,1]$, así que es a lo sumo $x_1^a+a+\frac1{a-1}\le1+a+\frac1{a-1}$. Por lo tanto $V_0^1(f_a)<\infty$.

**Ejercicio 9.10** ★★★. Sea $F(x)=\tfrac13\big(x+\varphi(x)+\mathbf 1_{[1/2,\,1]}(x)\big)$ en $[0,1]$, donde $\varphi$ es la escalera del diablo. Identifica las tres partes de la medida $\mu_F$ respecto de $\lambda$: la absolutamente continua (con su densidad), la parte de saltos y la singular continua. Calcula la masa de cada una.

**Pista.** Cada sumando de $F$ es una función creciente que da una medida, y la medida de una suma de funciones es la suma de las medidas. Usa la [Proposición 4.36](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-atomos) para el salto.

**Solución.** $\mu_F=\tfrac13\lambda|_{[0,1]}+\tfrac13\mu_\varphi+\tfrac13\delta_{1/2}$. La parte absolutamente continua es $\tfrac13\lambda$ en $[0,1]$, con densidad $\frac{d\mu_{F,a}}{d\lambda}=\tfrac13\mathbf 1_{[0,1]}=F'$ c.t.p., y masa $\tfrac13$. La de saltos es $\tfrac13\delta_{1/2}$, el salto de $F$ en $\tfrac12$, con masa $\tfrac13$. La singular continua es $\tfrac13\mu_\varphi$, que vive en el conjunto de Cantor, no tiene átomos y tiene masa $\tfrac13$. La parte singular de la descomposición de Lebesgue es la suma de las dos últimas, que vive en $C\cup\{\tfrac12\}$, un conjunto de medida cero.

## Con la IA

### Prompt para la IA: Explícame la escalera del diablo con otra analogía

```
Explícame por qué la función de Cantor sube de 0 a 1 aunque su derivada es 0 casi en todas partes, con una analogía distinta a la del auto y el odómetro. Después pregúntame en qué parte del razonamiento falla «si la derivada es cero, la función es constante», y no me des la respuesta hasta que yo conteste. Termina explicando qué le agrega la continuidad absoluta a la continuidad uniforme.
```

### Prompt para la IA: Practica con derivadas de Radon–Nikodym

```
Dame cuatro pares de distribuciones de probabilidad (por ejemplo, una normal y una t de Student, una uniforme y una exponencial, una Poisson y una binomial, una con un átomo y otra continua). Para cada par, pídeme que diga si una es absolutamente continua respecto de la otra, que calcule la derivada de Radon–Nikodym cuando exista y que identifique la parte singular cuando no. Corrige cada respuesta antes de pasar a la siguiente.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de representación de Riesz en un espacio de Hilbert y cómo se demuestra?
   Pista: la clave es la proyección ortogonal sobre un subespacio cerrado.
2. ¿Qué afirma el teorema de Girsanov y por qué permite pasar de la medida real a la neutral al riesgo en el modelo de Black–Scholes?
3. ¿Existe una función continua y **estrictamente** creciente cuya derivada sea cero casi en todas partes?
   Pista: busca la función «signo de interrogación» de Minkowski o las funciones de Riesz–Nagy.
4. ¿Cómo se generaliza el teorema de diferenciación de Lebesgue a $\mathbb R^n$, y qué papel juega la función maximal de Hardy–Littlewood?
5. ¿Qué es la propiedad (N) de Luzin y qué dice el teorema de Banach–Zarecki sobre las funciones absolutamente continuas?
6. ¿Qué es una martingala y por qué las derivadas de Radon–Nikodym $\frac{dQ}{dP}$ restringidas a la información disponible en cada fecha forman una martingala?
   Pista: busca «proceso de densidad» o «density process».

## Pruébate

### Pruébate

- **¿Qué parte del teorema fundamental del cálculo falla para la escalera del diablo?**
  Respuesta: La segunda: $\int_0^1\varphi'=0$, pero $\varphi(1)-\varphi(0)=1$. Es continua y creciente, pero no absolutamente continua.
- **¿Toda función continua es de variación acotada?**
  Respuesta: No. $x\sin(1/x)$ es continua en $[0,1]$ pero sus subidas y bajadas suman infinito, como la serie armónica.
- **Si $f$ es integrable en $[a,b]$, ¿dónde vale $F'=f$?**
  Respuesta: En casi todo punto, por el teorema de diferenciación de Lebesgue; en particular, en todos los puntos de Lebesgue de $f$.
- **¿Qué condición hace que exista la derivada de Radon–Nikodym $d\nu/d\mu$?**
  Respuesta: Que $\nu\ll\mu$ (los conjuntos de $\mu$-medida cero tienen $\nu$-medida cero), con las dos medidas σ-finitas.
- **¿La medida de Dirac en $0$ tiene densidad respecto de la medida de Lebesgue?**
  Respuesta: No: $\lambda(\{0\})=0$ y $\delta_0(\{0\})=1$, así que $\delta_0$ no es absolutamente continua. Es totalmente singular respecto de $\lambda$.
- **En muestreo por importancia, ¿qué pasa si la distribución de propuesta $q$ no pone masa donde la objetivo $p$ sí?**
  Respuesta: Falla $p\ll q$, la parte singular de $p$ se pierde y el estimador queda sesgado.

---

# Medida producto y el teorema de Fubini

*El área de una región es la suma de las longitudes de sus cortes. Esa idea, que viene de Cavalieri, construye la medida en el plano y explica cuándo se puede cambiar el orden de una integral doble… y cuándo no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/10-medida-producto.html.

## La idea: un área es una pila de cortes

¿Cómo se calcula el área de un disco sin una fórmula a mano? Se corta en tiras verticales muy finas. La tira que pasa por $x$ mide $2\sqrt{1-x^2}$ de alto, y si se suman los altos de todas las tiras (multiplicados por su ancho) aparece el área:

$$
\text{área del disco}=\int_{-1}^{1}2\sqrt{1-x^2}\,dx=\pi .
$$

Se puede cortar también en tiras horizontales, y el resultado es el mismo. Esa es la idea de este capítulo: **para medir en el plano, se mide cada corte con la medida de la recta y después se integran las medidas de los cortes**. Para integrar una función de dos variables se hace lo mismo: se integra en $y$ con $x$ fijo y después en $x$.

Detrás hay una pregunta delicada: **¿da siempre lo mismo cortar en vertical que en horizontal?** Con un disco, sí. Pero vamos a ver una función en el cuadrado $[0,1]^2$ cuyas dos **integrales iteradas** (*iterated integrals*, integrar primero en una variable y después en la otra) dan $\frac\pi4$ y $-\frac\pi4$, y una tabla infinita de números cuya suma por filas da $0$ y por columnas da $1$. Los teoremas de Tonelli y de Fubini dicen exactamente cuándo el orden no importa.

> **Imagínalo así.** Piensa en una caja de billetes ordenada en filas y columnas. Para saber cuánto dinero hay, puedes sumar cada fila y luego los totales de las filas, o sumar cada columna y luego los totales de las columnas. Si todos los billetes son positivos, las dos cuentas dan lo mismo: es el teorema de Tonelli. Si además hay deudas (números negativos), las cuentas coinciden solo cuando el dinero que se mueve en total, sin importar el signo, es finito: es el teorema de Fubini. Con infinitas filas y deudas que se cancelan «a lo lejos», cada orden puede dejar un saldo distinto.

> **Laboratorio interactivo: Medir una región por sus cortes**
>
> Elige una región y mueve el corte. La barra resaltada es la sección por ese punto y abajo está la gráfica de su longitud. Sube el número de tiras para ver cómo la suma de las tiras se acerca al área. Después cambia a cortes horizontales: la gráfica de las longitudes cambia, pero el área que encierra es la misma.
>
> Se usa en la página: https://aaramirez.github.io/medida/10-medida-producto.html#10-lab-1

En este capítulo $(\Omega,\mathcal F,\mu)$ y $(\Omega',\mathcal G,\nu)$ son dos espacios de medida, y el plano se reemplaza por el **producto cartesiano** (*Cartesian product*) $\Omega\times\Omega'=\{(x,y):x\in\Omega,\ y\in\Omega'\}$. Usaremos las herramientas de los capítulos anteriores: la σ-álgebra generada ([Definición 2.13](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-sigma-generada)), el teorema π-λ ([Teorema 2.26](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-pi-lambda)), la unicidad de medidas ([Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas)), las funciones medibles y su aproximación por funciones simples (capítulo 5), la integral (capítulo 6) y el teorema de convergencia monótona (capítulo 7).

## Rectángulos medibles y la σ-álgebra producto

Lo primero es decidir qué subconjuntos del producto vamos a medir. Los más sencillos son los «rectángulos» cuyos lados se pueden medir.

**Definición 10.1** (rectángulo medible). Un **rectángulo medible** (*measurable rectangle*) de $\Omega\times\Omega'$ es un conjunto de la forma $F\times G$ con $F\in\mathcal F$ y $G\in\mathcal G$. La familia de todos ellos se escribe

$$
\mathcal F\times\mathcal G=\{F\times G:\ F\in\mathcal F,\ G\in\mathcal G\}.
$$

**Ejemplo 10.2**. En el plano, con $\mathcal F=\mathcal G=\mathcal B(\mathbb R)$, el cuadrado $[0,1]\times[0,1]$ es un rectángulo medible, y también lo son $[0,1]\times\mathbb Q$ (una «peineta» de rectas horizontales) y $\big([0,1]\cup[2,3]\big)\times(0,5)$, que se ve como dos rectángulos separados. Los lados no tienen que ser intervalos: basta con que sean borelianos.

**Contraejemplo.** La unión $\big([0,1]\times[0,1]\big)\cup\big([1,2]\times[0,2]\big)$, un escalón, no es un rectángulo: si fuera $F\times G$, contendría $(0{,}5;\,1{,}5)$, porque $0{,}5\in F$ y $1{,}5\in G$, y ese punto no está en la unión. Tampoco el disco es un rectángulo. Los rectángulos no forman una σ-álgebra: hay que generarla.

**Proposición 10.3** (los rectángulos forman un π-sistema). $\mathcal F\times\mathcal G$ es un π-sistema ([Definición 2.23](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-pi-sistema)): $(F_1\times G_1)\cap(F_2\times G_2)=(F_1\cap F_2)\times(G_1\cap G_2)$. Además, el complemento de un rectángulo es la unión disjunta de dos rectángulos:

$$
(F\times G)^c=(F^c\times\Omega')\ \cup\ (F\times G^c).
$$

**Demostración · [Proposición 10.3](https://aaramirez.github.io/medida/10-medida-producto.html#prop-rectangulos-pi).** **Idea:** un punto está en un producto cuando cada coordenada está en su lado.

$(x,y)$ está en los dos rectángulos si y solo si $x\in F_1$, $y\in G_1$, $x\in F_2$ y $y\in G_2$, es decir, si $x\in F_1\cap F_2$ y $y\in G_1\cap G_2$. Como $\mathcal F$ y $\mathcal G$ son cerradas bajo intersecciones, el resultado es otro rectángulo medible. Para el complemento: $(x,y)\notin F\times G$ si y solo si $x\notin F$ (primer pedazo) o bien $x\in F$ y $y\notin G$ (segundo pedazo); los dos casos no se tocan.

∎

**Definición 10.4** (σ-álgebra producto). La **σ-álgebra producto** (*product σ-algebra*) de $\mathcal F$ y $\mathcal G$ es la σ-álgebra generada por los rectángulos medibles:

$$
\mathcal F\otimes\mathcal G=\sigma(\mathcal F\times\mathcal G).
$$

Se lee «$\mathcal F$ producto tensorial $\mathcal G$», o simplemente «$\mathcal F$ por $\mathcal G$».

**Ejemplo 10.5**. El escalón del ejemplo anterior es una unión de dos rectángulos, así que está en $\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$. La diagonal $D=\{(x,x):x\in\mathbb R\}$ también, aunque no tiene nada de rectangular: su complemento es la unión numerable de los cuadrados $(p,q)\times(q,r)$ y $(q,r)\times(p,q)$ con $p<q<r$ racionales, porque si $x\neq y$ hay un racional $q$ entre los dos.

**Contraejemplo.** Si $F\notin\mathcal F$ y $G\neq\varnothing$, el conjunto $F\times G$ **no** está en $\mathcal F\otimes\mathcal G$ (lo probaremos con las secciones, en el [Ejercicio 10.3](https://aaramirez.github.io/medida/10-medida-producto.html#ejr-10-3)). Por ejemplo, si $V$ es el conjunto de Vitali del capítulo 4, $V\times[0,1]\notin\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$.

El caso que más importa es el plano. Ahí hay dos maneras naturales de elegir los conjuntos medibles: generar con los abiertos del plano o generar con los rectángulos. Coinciden.

**Proposición 10.6** (los borelianos del plano). $\mathcal B(\mathbb R^2)=\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$, y en general $\mathcal B(\mathbb R^{n})=\mathcal B(\mathbb R^{n-1})\otimes\mathcal B(\mathbb R)$.

**Demostración · [Proposición 10.6](https://aaramirez.github.io/medida/10-medida-producto.html#prop-borel-plano).** **Idea:** todo abierto del plano es una unión numerable de rectángulos abiertos con vértices racionales, y todo rectángulo de borelianos se obtiene de los abiertos con operaciones numerables.

Sea $U\subseteq\mathbb R^2$ abierto. Para cada $(x,y)\in U$ hay una bola alrededor contenida en $U$, y dentro de esa bola hay un cuadrado $(a,b)\times(c,d)$ con $a,b,c,d$ racionales que contiene a $(x,y)$. Así $U$ es la unión de los cuadrados racionales contenidos en él, que son una cantidad numerable. Cada uno es un rectángulo medible, de modo que $U\in\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$ y, por ser una σ-álgebra, $\mathcal B(\mathbb R^2)\subseteq\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$.

Para la otra inclusión, sea $\mathcal A=\{F\subseteq\mathbb R: F\times\mathbb R\in\mathcal B(\mathbb R^2)\}$. Es una σ-álgebra (los complementos y las uniones pasan a través del producto con $\mathbb R$) y contiene a los abiertos, porque $U\times\mathbb R$ es abierto en el plano. Por lo tanto $\mathcal B(\mathbb R)\subseteq\mathcal A$. Lo mismo vale para $\mathbb R\times G$, y entonces $F\times G=(F\times\mathbb R)\cap(\mathbb R\times G)\in\mathcal B(\mathbb R^2)$ para todos los borelianos $F,G$. Como $\mathcal B(\mathbb R^2)$ contiene a los generadores, contiene a $\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$. La prueba para $\mathbb R^n=\mathbb R^{n-1}\times\mathbb R$ es la misma.

∎

### Secciones: cortar un conjunto y una función

**Definición 10.7** (secciones). Sea $E\subseteq\Omega\times\Omega'$. La **sección** (*section*, también *slice*) de $E$ en $x\in\Omega$ y la sección en $y\in\Omega'$ son

$$
E_x=\{y\in\Omega':(x,y)\in E\}\subseteq\Omega', \qquad E^y=\{x\in\Omega:(x,y)\in E\}\subseteq\Omega .
$$

Para una función $f:\Omega\times\Omega'\to\overline{\mathbb R}$, las secciones son las funciones de una variable que se obtienen al congelar la otra: $f_x(y)=f(x,y)$ y $f^y(x)=f(x,y)$.

$E_x$ es el corte vertical del laboratorio y $E^y$ el horizontal.

**Ejemplo 10.8**. Para el disco $E=\{x^2+y^2\le1\}$, la sección vertical es $E_x=[-\sqrt{1-x^2},\sqrt{1-x^2}]$ si $|x|\le1$ y $E_x=\varnothing$ si $|x|>1$. Para un rectángulo, $(F\times G)_x=G$ si $x\in F$ y $=\varnothing$ si $x\notin F$. Para la función $f(x,y)=xy^2$, la sección $f_2$ es la parábola $y\mapsto2y^2$. Con la indicadora: $(\mathbf 1_E)_x=\mathbf 1_{E_x}$.

**Contraejemplo.** Que todas las secciones sean medibles no basta para que $E$ esté en $\mathcal F\otimes\mathcal G$. La gráfica de una función inyectiva $g:\mathbb R\to\mathbb R$ corta a cada recta vertical y a cada recta horizontal en a lo sumo un punto, así que todas sus secciones son medibles; sin embargo, si $g$ no es boreliana (hay funciones así, construidas con el axioma de elección), su gráfica no es un boreliano del plano. Las secciones dan una condición necesaria, no suficiente.

**Proposición 10.9** (las secciones de un medible son medibles). Si $E\in\mathcal F\otimes\mathcal G$, entonces $E_x\in\mathcal G$ para todo $x\in\Omega$ y $E^y\in\mathcal F$ para todo $y\in\Omega'$. Si $f$ es $\mathcal F\otimes\mathcal G$-medible, entonces cada $f_x$ es $\mathcal G$-medible y cada $f^y$ es $\mathcal F$-medible.

**Demostración · [Proposición 10.9](https://aaramirez.github.io/medida/10-medida-producto.html#prop-secciones-medibles).** **Idea:** el principio de los «buenos conjuntos» del capítulo 2. Los conjuntos con secciones medibles forman una σ-álgebra que contiene a los rectángulos.

Fija $x$ y sea $\mathcal C=\{E\in\mathcal F\otimes\mathcal G: E_x\in\mathcal G\}$. Los rectángulos están en $\mathcal C$, porque $(F\times G)_x$ es $G$ o $\varnothing$. Cortar respeta las operaciones: $(E^c)_x=(E_x)^c$ y $\big(\bigcup_n E_n\big)_x=\bigcup_n(E_n)_x$. Por lo tanto $\mathcal C$ es una σ-álgebra que contiene a $\mathcal F\times\mathcal G$, así que contiene a $\sigma(\mathcal F\times\mathcal G)=\mathcal F\otimes\mathcal G$. Lo mismo para $E^y$.

Para funciones: si $B$ es un boreliano, $(f_x)^{-1}(B)=\{y: f(x,y)\in B\}=\big(f^{-1}(B)\big)_x$, que es la sección de un conjunto de $\mathcal F\otimes\mathcal G$ y, por lo anterior, está en $\mathcal G$.

∎

## La medida producto

Queremos una medida $\pi$ en $\mathcal F\otimes\mathcal G$ que mida los rectángulos como «base por altura»:

$$
\pi(F\times G)=\mu(F)\,\nu(G),\tag{10.1}
$$

con la convención $0\cdot\infty=0$ (un segmento de recta infinito tiene área cero). La receta de Cavalieri sugiere cómo medir cualquier $E$: medir cada sección con $\nu$ e integrar en $x$, es decir, $\pi(E)=\int\nu(E_x)\,d\mu(x)$. Para que eso tenga sentido, $x\mapsto\nu(E_x)$ tiene que ser medible, y para que no dependa de la dirección del corte, debe dar lo mismo que $\int\mu(E^y)\,d\nu(y)$. Las dos cosas son ciertas **si las medidas son σ-finitas** ([Definición 3.12](https://aaramirez.github.io/medida/03-medidas.html.html#def-sigma-finita)).

**Lema 10.10** (medir por secciones). Sean $\mu$ y $\nu$ σ-finitas y $E\in\mathcal F\otimes\mathcal G$. Entonces la función $x\mapsto\nu(E_x)$ es $\mathcal F$-medible, la función $y\mapsto\mu(E^y)$ es $\mathcal G$-medible, y

$$
\begin{aligned}
&\int_\Omega \nu(E_x)\,d\mu(x)\\
&\qquad=\int_{\Omega'}\mu(E^y)\,d\nu(y).
\end{aligned}\tag{10.2}
$$

**Demostración · [Lema 10.10](https://aaramirez.github.io/medida/10-medida-producto.html#lema-medida-secciones).** **Idea:** la igualdad es evidente para un rectángulo; los conjuntos que la cumplen forman un λ-sistema, y el teorema π-λ la lleva a toda la σ-álgebra. La σ-finitud hace falta para restar.

*Primer paso: $\mu$ y $\nu$ finitas.* Sea $\mathcal D$ la familia de los $E\in\mathcal F\otimes\mathcal G$ que cumplen las tres afirmaciones del lema.

- **Rectángulos.** $\nu\big((F\times G)_x\big)=\nu(G)\,\mathbf 1_F(x)$ es una función simple de $x$, con integral $\mu(F)\nu(G)$. Del otro lado, $\mu\big((F\times G)^y\big)=\mu(F)\mathbf 1_G(y)$, con integral $\nu(G)\mu(F)$. En particular $\Omega\times\Omega'\in\mathcal D$.
- **Diferencias.** Si $E\subseteq E'$ están en $\mathcal D$, entonces $(E'\setminus E)_x=E'_x\setminus E_x$ y, como $\nu$ es finita, $\nu\big((E'\setminus E)_x\big)=\nu(E'_x)-\nu(E_x)$: es una diferencia de funciones medibles finitas, luego medible, y su integral es la diferencia de las integrales (todas finitas). Lo mismo del otro lado, así que $E'\setminus E\in\mathcal D$.
- **Uniones crecientes.** Si $E_n\uparrow E$ con $E_n\in\mathcal D$, entonces $(E_n)_x\uparrow E_x$ y, por la continuidad por abajo ([Teorema 3.23](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida)), $\nu\big((E_n)_x\big)\uparrow\nu(E_x)$. Un límite de funciones medibles es medible (capítulo 5), y el teorema de convergencia monótona del capítulo 7 permite pasar al límite en las dos integrales de [(10.2)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:cavalieri).

Así $\mathcal D$ es un λ-sistema ([Definición 2.24](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-lambda-sistema)) que contiene al π-sistema $\mathcal F\times\mathcal G$ ([Proposición 10.3](https://aaramirez.github.io/medida/10-medida-producto.html#prop-rectangulos-pi)). Por el teorema π-λ ([Teorema 2.26](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-pi-lambda)), $\mathcal D\supseteq\mathcal F\otimes\mathcal G$.

*Segundo paso: σ-finitas.* Toma $\Omega_n\uparrow\Omega$ y $\Omega'_n\uparrow\Omega'$ con $\mu(\Omega_n)<\infty$ y $\nu(\Omega'_n)<\infty$. Las medidas $\mu_n(A)=\mu(A\cap\Omega_n)$ y $\nu_n(B)=\nu(B\cap\Omega'_n)$ son finitas, y el primer paso da que $x\mapsto\nu(E_x\cap\Omega'_n)$ es medible y

$$
\int_{\Omega_n}\nu(E_x\cap\Omega'_n)\,d\mu(x)=\int_{\Omega'_n}\mu(E^y\cap\Omega_n)\,d\nu(y).
$$

Al crecer $n$, el integrando de la izquierda, $\mathbf 1_{\Omega_n}(x)\,\nu(E_x\cap\Omega'_n)$, crece hasta $\nu(E_x)$, y lo mismo del otro lado. La medibilidad pasa al límite y la convergencia monótona da [(10.2)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:cavalieri).

∎

**Teorema 10.11** (la medida producto). Sean $\mu$ y $\nu$ σ-finitas. Existe una única medida $\pi$ en $\mathcal F\otimes\mathcal G$ que cumple [(10.1)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:base-por-altura) para todo rectángulo medible. Se llama **medida producto** (*product measure*), se escribe $\pi=\mu\otimes\nu$, es σ-finita y para todo $E\in\mathcal F\otimes\mathcal G$

$$
(\mu\otimes\nu)(E)=\int_\Omega \nu(E_x)\,d\mu(x)=\int_{\Omega'}\mu(E^y)\,d\nu(y).
$$

**Demostración · [Teorema 10.11](https://aaramirez.github.io/medida/10-medida-producto.html#teo-medida-producto).** **Idea:** definir $\pi$ con la receta de Cavalieri, comprobar que es una medida con la convergencia monótona y obtener la unicidad del teorema de unicidad de medidas.

*Existencia.* Define $\pi(E)=\int\nu(E_x)\,d\mu(x)$, que tiene sentido por el [Lema 10.10](https://aaramirez.github.io/medida/10-medida-producto.html#lema-medida-secciones) y coincide con la integral de $\mu(E^y)$. Es claro que $\pi(\varnothing)=0$. Si $E_1,E_2,\dots$ son disjuntos y $E=\bigcup_kE_k$, sus secciones $(E_k)_x$ son disjuntas y su unión es $E_x$, así que $\nu(E_x)=\sum_k\nu\big((E_k)_x\big)$. La integral de una serie de funciones no negativas es la serie de las integrales (es la convergencia monótona aplicada a las sumas parciales, capítulo 7), y entonces $\pi(E)=\sum_k\pi(E_k)$. Para un rectángulo, $\pi(F\times G)=\int\nu(G)\mathbf 1_F\,d\mu=\mu(F)\nu(G)$.

*σ-finitud y unicidad.* Con $\Omega_n,\Omega'_n$ como antes, los rectángulos $\Omega_n\times\Omega'_n$ crecen hasta $\Omega\times\Omega'$ y tienen medida $\mu(\Omega_n)\nu(\Omega'_n)<\infty$, así que $\pi$ es σ-finita. Si $\rho$ es otra medida que cumple [(10.1)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:base-por-altura), coincide con $\pi$ en el π-sistema $\mathcal F\times\mathcal G$, que genera $\mathcal F\otimes\mathcal G$ y contiene a esos $\Omega_n\times\Omega'_n$. La segunda condición del [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas) da $\rho=\pi$.

∎

**Ejemplo 10.12**. **Dos dados.** Si $\mu=\nu$ es la probabilidad uniforme en $\{1,\dots,6\}$, la medida producto da a cada pareja $(i,j)$ el peso $\frac16\cdot\frac16=\frac1{36}$: es el modelo de dos dados lanzados por separado. La probabilidad de «la suma es 7» se calcula por secciones: para cada primer dado $i$ hay exactamente un $j$ que funciona, así que $\sum_i\frac16\cdot\frac16=\frac16$.

**Conteo por conteo.** Si $\mu$ y $\nu$ son la medida de conteo en $\mathbb N$ ([Ejemplo 3.14](https://aaramirez.github.io/medida/03-medidas.html.html#ej-conteo)), $\mu\otimes\nu$ es la medida de conteo en $\mathbb N^2$: $\nu(E_x)$ cuenta los puntos de $E$ en la columna $x$, y sumar sobre las columnas cuenta todos los puntos.

**Contraejemplo.** Sin σ-finitud la receta falla. Sea $\mu=\lambda$ en $[0,1]$ y $\nu$ la medida de conteo en $[0,1]$, que no es σ-finita, porque $[0,1]$ no es unión numerable de conjuntos finitos. Para la diagonal $D=\{(x,x)\}$:

$$
\int_0^1\nu(D_x)\,d\lambda(x)=\int_0^1 1\,dx=1, \qquad \int\lambda(D^y)\,d\nu(y)=\int 0\,d\nu=0 .
$$

Cortar en vertical y en horizontal da áreas distintas. Volveremos a este ejemplo con Tonelli.

## Los teoremas de Tonelli y de Fubini

Ya sabemos medir conjuntos por secciones. Integrar una función es «medir el volumen bajo su gráfica», así que el paso a funciones sigue la escalera de siempre: indicadoras, simples, no negativas e integrables.

**Teorema 10.13** (Tonelli). Sean $(\Omega,\mathcal F,\mu)$ y $(\Omega',\mathcal G,\nu)$ σ-finitos y $f:\Omega\times\Omega'\to[0,\infty]$ una función $\mathcal F\otimes\mathcal G$-medible. Entonces:

1. las funciones $x\mapsto\int f_x\,d\nu$ y $y\mapsto\int f^y\,d\mu$ son medibles (con valores en $[0,\infty]$);
2. se cumple

$$
\begin{aligned}
\int f\,d(\mu\otimes\nu)&=\int_\Omega\Big(\int_{\Omega'}f_x\,d\nu\Big)\,d\mu\\
&=\int_{\Omega'}\Big(\int_\Omega f^y\,d\mu\Big)\,d\nu .
\end{aligned}
$$

Las tres cantidades pueden valer $+\infty$, y entonces valen $+\infty$ las tres.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/medida/10-medida-producto.html#teo-tonelli).** **Idea:** subir la escalera. Para una indicadora es el [Teorema 10.11](https://aaramirez.github.io/medida/10-medida-producto.html#teo-medida-producto); la linealidad lo da para las simples; la convergencia monótona lo lleva a todas las no negativas.

*Indicadoras.* Si $f=\mathbf 1_E$ con $E\in\mathcal F\otimes\mathcal G$, entonces $\int f_x\,d\nu=\int\mathbf 1_{E_x}\,d\nu=\nu(E_x)$, que es medible por el [Lema 10.10](https://aaramirez.github.io/medida/10-medida-producto.html#lema-medida-secciones), y la igualdad del punto 2 dice $(\mu\otimes\nu)(E)=\int\nu(E_x)\,d\mu=\int\mu(E^y)\,d\nu$, que es el [Teorema 10.11](https://aaramirez.github.io/medida/10-medida-producto.html#teo-medida-producto).

*Simples no negativas.* Si $f=\sum_{k=1}^m a_k\mathbf 1_{E_k}$ con $a_k\ge0$, entonces $\int f_x\,d\nu=\sum_k a_k\,\nu\big((E_k)_x\big)$ es una combinación de funciones medibles, y las tres integrales de la igualdad del punto 2 son lineales (capítulo 6), así que la igualdad vale sumando la de cada indicadora.

*No negativas.* Toda $f\ge0$ medible es límite de una sucesión creciente de funciones simples $0\le s_n\uparrow f$ (capítulo 5). Para cada $x$, las secciones también crecen: $(s_n)_x\uparrow f_x$. Por la convergencia monótona en $\Omega'$, $\int(s_n)_x\,d\nu\uparrow\int f_x\,d\nu$; un límite de funciones medibles es medible, lo que prueba el punto 1. Aplicando otra vez la convergencia monótona, ahora en $\Omega$ y en $\Omega\times\Omega'$,

$$
\int f\,d(\mu\otimes\nu)=\lim_n\int s_n\,d(\mu\otimes\nu)=\lim_n\int\!\!\left(\int(s_n)_x\,d\nu\right)d\mu=\int\!\!\left(\int f_x\,d\nu\right)d\mu .
$$

El otro orden es igual.

∎

Tonelli no pide nada a la función salvo ser medible y no negativa: **con funciones no negativas, el orden de integración nunca importa**. Con signo, hay que pedir integrabilidad.

**Teorema 10.14** (Fubini). Sean $\mu,\nu$ σ-finitas y $f\in L^1(\mu\otimes\nu)$, es decir, $f$ es $\mathcal F\otimes\mathcal G$-medible y $\int|f|\,d(\mu\otimes\nu)<\infty$. Entonces:

1. para $\mu$-casi todo $x$, la sección $f_x$ es $\nu$-integrable, y para $\nu$-casi todo $y$, $f^y$ es $\mu$-integrable;
2. la función $I(x)=\int f_x\,d\nu$, definida c.t.p. (y puesta igual a $0$ donde no lo está), es $\mu$-integrable, y lo mismo $J(y)=\int f^y\,d\mu$;
3. vale la igualdad

$$
\begin{aligned}
\int f\,d(\mu\otimes\nu)&=\int_\Omega\Big(\int_{\Omega'}f_x\,d\nu\Big)\,d\mu\\
&=\int_{\Omega'}\Big(\int_\Omega f^y\,d\mu\Big)\,d\nu .
\end{aligned}
$$

**Demostración · [Teorema 10.14](https://aaramirez.github.io/medida/10-medida-producto.html#teo-fubini).** **Idea:** aplicar Tonelli tres veces: a $|f|$ para ver que casi todas las secciones son integrables, y a la parte positiva y a la negativa para restar.

Por Tonelli aplicado a $|f|$, $\int\big(\int|f_x|\,d\nu\big)d\mu=\int|f|\,d(\mu\otimes\nu)<\infty$. Una función no negativa con integral finita es finita c.t.p. (capítulo 6), así que el conjunto $N=\{x:\int|f_x|\,d\nu=\infty\}$, que es medible por el punto 1 de Tonelli, tiene $\mu(N)=0$. Esto prueba el punto 1.

Escribe $f=f^+-f^-$, con $f^\pm\ge0$ medibles y $f^\pm\le|f|$. Para $x\notin N$, $\int f_x\,d\nu=\int(f^+)_x\,d\nu-\int(f^-)_x\,d\nu$ es una diferencia de números finitos, y por Tonelli las dos son funciones medibles de $x$. Entonces $I=\mathbf 1_{N^c}\big(\int(f^+)_x\,d\nu-\int(f^-)_x\,d\nu\big)$ es medible, con $|I(x)|\le\int|f_x|\,d\nu$, luego integrable. Finalmente, como $N$ es nulo,

$$
\int I\,d\mu=\int\!\!\left(\int(f^+)_x\,d\nu\right)d\mu-\int\!\!\left(\int(f^-)_x\,d\nu\right)d\mu=\int f^+\,d(\mu\otimes\nu)-\int f^-\,d(\mu\otimes\nu)=\int f\,d(\mu\otimes\nu),
$$

donde en el segundo paso se usó Tonelli con $f^+$ y con $f^-$. El otro orden es igual.

∎

En la práctica se usan los dos teoremas juntos, en forma de receta.

**Corolario 10.15** (Fubini–Tonelli, la receta). Sean $\mu,\nu$ σ-finitas y $f$ medible en $\mathcal F\otimes\mathcal G$. Si **una** de las integrales iteradas de $|f|$ es finita,

$$
\int\!\!\left(\int|f(x,y)|\,d\nu(y)\right)d\mu(x)<\infty,
$$

entonces $f$ es integrable y sus dos integrales iteradas coinciden con la integral doble.

**Demostración · [Corolario 10.15](https://aaramirez.github.io/medida/10-medida-producto.html#cor-fubini-tonelli).** **Idea:** con $|f|$ el orden no importa (Tonelli), y la integral doble finita es la hipótesis de Fubini.

Por Tonelli aplicado a $|f|\ge0$, la integral iterada finita es igual a $\int|f|\,d(\mu\otimes\nu)$, que entonces es finita: $f\in L^1(\mu\otimes\nu)$, y el [Teorema 10.14](https://aaramirez.github.io/medida/10-medida-producto.html#teo-fubini) da la igualdad.

∎

**Ejemplo 10.16**. **Cambiar el orden para poder integrar.** La integral $\displaystyle\int_0^1\!\!\int_x^1 e^{y^2}\,dy\,dx$ no se puede hacer en ese orden, porque $e^{y^2}$ no tiene primitiva elemental. La región es el triángulo $T=\{0\le x\le y\le1\}$. Como el integrando es positivo, Tonelli permite cortar en horizontal: para cada $y$, $x$ va de $0$ a $y$, y

$$
\int_0^1\!\!\int_0^y e^{y^2}\,dx\,dy=\int_0^1 y\,e^{y^2}\,dy=\left[\tfrac12e^{y^2}\right]_0^1=\frac{e-1}2 .
$$

**Observación 10.17**. En $\mathbb R^2$ se suele integrar respecto de la medida de Lebesgue completa, cuya σ-álgebra es más grande que $\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$ (lo veremos abajo). Tonelli y Fubini siguen valiendo para funciones medibles respecto de la completación, con un cambio: las secciones $f_x$ son medibles **para casi todo** $x$, no para todos. La prueba compara $f$ con una función boreliana igual a ella c.t.p.

## Cuando el orden importa: tres contraejemplos

Cada hipótesis de los teoremas está ahí por una razón. Los tres ejemplos que siguen rompen una cada uno.

**Ejemplo 10.18** (una tabla infinita sin integrabilidad). Sea $a_{mn}$ la tabla con $1$ en la diagonal, $-1$ justo a la derecha de la diagonal y $0$ en el resto:

$$
(a_{mn})=\begin{pmatrix}1&-1&0&0&\cdots\\0&1&-1&0&\cdots\\0&0&1&-1&\cdots\\ \vdots&&&\ddots&\ddots\end{pmatrix}.
$$

Cada fila suma $1-1=0$, así que $\sum_m\sum_n a_{mn}=0$. La primera columna suma $1$ y las demás suman $-1+1=0$, así que $\sum_n\sum_m a_{mn}=1$.

Una suma doble es una integral respecto de la medida de conteo en $\mathbb N^2$, que es el producto de dos medidas de conteo σ-finitas. Falla la integrabilidad: $\sum_{m,n}|a_{mn}|=\infty$. Fíjate además en que toda esquina finita $N\times N$ suma $1$ (hay $N$ unos y $N-1$ menos unos): al sumar las filas completas primero, el último $-1$ de cada esquina se escapa hacia el infinito.

> **Laboratorio interactivo: La tabla que cambia de saldo**
>
> Cambia el tamaño de la esquina visible, el orden de la suma y la fila o columna resaltada. La esquina finita suma lo mismo por filas que por columnas, pero las filas completas (infinitas) suman cero y las columnas completas no: la gráfica muestra las sumas acumuladas en los dos órdenes. Elige los valores absolutos para ver por qué no se puede usar Fubini.
>
> Se usa en la página: https://aaramirez.github.io/medida/10-medida-producto.html#10-lab-3

**Ejemplo 10.19** (una función que cambia el orden en el cuadrado). Sea $f(x,y)=\dfrac{x^2-y^2}{(x^2+y^2)^2}$ en $(0,1]^2$. Como $\dfrac{\partial}{\partial y}\,\dfrac{y}{x^2+y^2}=\dfrac{x^2-y^2}{(x^2+y^2)^2}$, para cada $x>0$

$$
\int_0^1 f(x,y)\,dy=\left[\frac{y}{x^2+y^2}\right]_{y=0}^{y=1}=\frac1{1+x^2},
$$

y entonces

$$
\int_0^1\!\!\int_0^1 f\,dy\,dx=\int_0^1\frac{dx}{1+x^2}=\frac\pi4 .
$$

Pero $f(y,x)=-f(x,y)$: al intercambiar los papeles de $x$ y $y$ cambia el signo, así que la otra integral iterada vale $-\frac\pi4$.

¿Qué hipótesis falla? Las medidas son finitas y $f$ es continua (luego boreliana), así que tiene que fallar la integrabilidad. En coordenadas polares, $|f|=\dfrac{|\cos2\theta|}{r^2}$, y la integral de $|f|$ sobre el cuarto de disco de radio $1$ es

$$
\int_0^{\pi/2}\!\!\int_0^1\frac{|\cos2\theta|}{r^2}\,r\,dr\,d\theta=\underbrace{\int_0^{\pi/2}|\cos 2\theta|\,d\theta}_{=1}\cdot\int_0^1\frac{dr}{r}=\infty .
$$

La función tiene una montaña positiva y un pozo negativo, cada uno de volumen infinito, pegados al origen. Cada orden de integración «cancela» los infinitos de una manera distinta.

> **Laboratorio interactivo: El orden importa**
>
> El mapa de calor muestra $f(x,y)=\frac{x^2-y^2}{(x^2+y^2)^2}$ en $[0,1]^2$: azul donde es positiva y rojo donde es negativa. Mueve el corte $x$ y mira la sección $f_x$ abajo: su área con signo es siempre $\frac1{1+x^2}>0$. Cambia a cortes horizontales y el área de cada sección se vuelve negativa. Achica el radio $r$ de la zona excluida para ver crecer sin límite la integral de $|f|$.
>
> Se usa en la página: https://aaramirez.github.io/medida/10-medida-producto.html#10-lab-2

**Ejemplo 10.20** (sin σ-finitud, Tonelli falla). Volvamos a $\mu=\lambda$ en $[0,1]$, $\nu$ la medida de conteo en $[0,1]$ y la diagonal $D$, que es un cerrado del plano y por lo tanto está en $\mathcal B\otimes\mathcal B$ ([Proposición 10.6](https://aaramirez.github.io/medida/10-medida-producto.html#prop-borel-plano)). La función $f=\mathbf 1_D$ es medible, no negativa y acotada, pero

$$
\begin{aligned}
\int_0^1\left(\int\mathbf 1_D(x,y)\,d\nu(y)\right)dx&=\int_0^1 1\,dx=1,\\
\int\left(\int_0^1\mathbf 1_D(x,y)\,dx\right)d\nu(y)&=\int 0\,d\nu=0 .
\end{aligned}
$$

Todo lo demás está en regla; lo único que falla es que $\nu$ no es σ-finita. Sin esa hipótesis ni siquiera hay una única medida producto: las dos recetas de Cavalieri definen medidas distintas que coinciden en los rectángulos.

**Observación 10.21**. Los tres ejemplos enseñan la misma lección desde ángulos distintos. Con signo, el problema es que la integral doble de $|f|$ es infinita: hay infinitos positivos y negativos que se cancelan de manera distinta según el orden. Sin σ-finitud, el problema es otro: la medida de conteo de un conjunto no numerable es «demasiado grande» para que las secciones se puedan promediar de forma coherente.

## La medida de Lebesgue en $\mathbb R^n$

Con la medida producto ya podemos medir áreas y volúmenes.

**Definición 10.22** (medida de Lebesgue en ℝⁿ). La **medida de Lebesgue en $\mathbb R^n$** (*Lebesgue measure on $\mathbb R^n$*) en los borelianos es el producto $\lambda_n=\lambda\otimes\cdots\otimes\lambda$ ($n$ veces), construido paso a paso como $\lambda_n=\lambda_{n-1}\otimes\lambda$ en $\mathcal B(\mathbb R^n)=\mathcal B(\mathbb R^{n-1})\otimes\mathcal B(\mathbb R)$. Es la única medida en $\mathcal B(\mathbb R^n)$ que da a cada caja su volumen:

$$
\lambda_n\big((a_1,b_1]\times\cdots\times(a_n,b_n]\big)=(b_1-a_1)\cdots(b_n-a_n).
$$

Su completación ([Observación 3.38](https://aaramirez.github.io/medida/03-medidas.html.html#obs-completacion)) también se llama medida de Lebesgue, y sus conjuntos son los **medibles Lebesgue** de $\mathbb R^n$, $\mathcal L_n$.

La unicidad sale como en la recta: las cajas forman un π-sistema que genera $\mathcal B(\mathbb R^n)$ y las cajas $(-k,k]^n$ crecen hasta todo el espacio con medida finita, así que el [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas) se aplica.

**Ejemplo 10.23**. El área del disco unidad es $\lambda_2(\{x^2+y^2\le1\})=\int_{-1}^1\lambda(E_x)\,dx=\int_{-1}^1 2\sqrt{1-x^2}\,dx=\pi$. El volumen de la bola unidad de $\mathbb R^3$ sale cortando en planos horizontales: el corte a la altura $z$ es un disco de radio $\sqrt{1-z^2}$, de área $\pi(1-z^2)$, y $\int_{-1}^1\pi(1-z^2)\,dz=\frac{4\pi}3$.

**Contraejemplo.** Una recta del plano, un segmento o la gráfica de una función continua tienen área cero (sus secciones verticales son un punto: [Ejercicio 10.7](https://aaramirez.github.io/medida/10-medida-producto.html#ejr-10-7)). Lo mismo un conjunto numerable de puntos. En cambio $[0,1]\times\mathbb Q$ no es numerable y también tiene área cero: cada sección vertical es $\mathbb Q$, de longitud cero.

**Observación 10.24** (el producto de completas no es completo). $\mathcal L\otimes\mathcal L$ es más chica que $\mathcal L_2$. Sea $V\subseteq\mathbb R$ el conjunto de Vitali ([Teorema 4.27](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-vitali)). El conjunto $\{0\}\times V$ está dentro del segmento $\{0\}\times\mathbb R$, que tiene área cero, así que es medible Lebesgue en el plano (con área cero). Pero no está en $\mathcal L\otimes\mathcal L$: su sección en $x=0$ es $V$, que no es medible, y eso contradiría la [Proposición 10.9](https://aaramirez.github.io/medida/10-medida-producto.html#prop-secciones-medibles). Por eso la medida de Lebesgue del plano se define como la **completación** del producto, y por eso la [Observación 10.17](https://aaramirez.github.io/medida/10-medida-producto.html#obs-fubini-completo) habla de «casi todo $x$».

### Traslaciones y transformaciones lineales

**Proposición 10.25** (invariancia por traslaciones). Para todo $E\in\mathcal B(\mathbb R^n)$ y todo $t\in\mathbb R^n$, $\lambda_n(E+t)=\lambda_n(E)$. Lo mismo vale en $\mathcal L_n$.

**Demostración · [Proposición 10.25](https://aaramirez.github.io/medida/10-medida-producto.html#prop-traslacion-rn).** **Idea:** trasladar una caja da otra caja con los mismos lados, y dos medidas que coinciden en las cajas son iguales.

La traslación $x\mapsto x+t$ es un homeomorfismo, así que manda borelianos en borelianos, y $\rho(E)=\lambda_n(E+t)$ es una medida en $\mathcal B(\mathbb R^n)$. Si $E$ es una caja, $E+t$ es una caja con los mismos lados, luego $\rho(E)=\lambda_n(E)$. Por la unicidad, $\rho=\lambda_n$. Como la traslación manda conjuntos nulos en conjuntos nulos, la igualdad pasa a la completación.

∎

La invariancia por traslaciones casi caracteriza a la medida de Lebesgue: cualquier otra medida invariante y finita en los acotados es un múltiplo de ella.

**Lema 10.26** (las medidas invariantes son múltiplos de λₙ). Sea $\rho$ una medida en $\mathcal B(\mathbb R^n)$ invariante por traslaciones y con $c=\rho([0,1)^n)<\infty$. Entonces $\rho=c\,\lambda_n$.

**Demostración · [Lema 10.26](https://aaramirez.github.io/medida/10-medida-producto.html#lema-invariante-traslacion).** **Idea:** el cubo unidad se parte en $m^n$ cubitos iguales, que por la invariancia pesan lo mismo; con cubitos se arma cualquier caja de vértices racionales.

Para $m\ge1$, el cubo $[0,1)^n$ es la unión disjunta de los $m^n$ trasladados de $Q_m=[0,\frac1m)^n$ por los vectores $\frac1m k$ con $k\in\{0,\dots,m-1\}^n$. Todos tienen la misma $\rho$-medida, así que $\rho(Q_m)=c/m^n=c\,\lambda_n(Q_m)$. Una caja $[a_1,b_1)\times\cdots\times[a_n,b_n)$ con extremos racionales se escribe, tomando un denominador común $m$, como unión disjunta finita de trasladados de $Q_m$, y entonces $\rho$ y $c\lambda_n$ coinciden en ella. Esas cajas forman un π-sistema que genera $\mathcal B(\mathbb R^n)$ (por el mismo argumento de la [Proposición 10.6](https://aaramirez.github.io/medida/10-medida-producto.html#prop-borel-plano)), y $[-k,k)^n$ crece hasta $\mathbb R^n$ con medida finita. El [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas) da $\rho=c\lambda_n$.

∎

**Teorema 10.27** (transformaciones lineales y determinante). Sea $T:\mathbb R^n\to\mathbb R^n$ lineal. Para todo $E\in\mathcal B(\mathbb R^n)$, el conjunto $T(E)$ es medible Lebesgue y

$$
\lambda_n\big(T(E)\big)=|\det T|\;\lambda_n(E).
$$

**Demostración · [Teorema 10.27](https://aaramirez.github.io/medida/10-medida-producto.html#teo-lineal-det).** **Idea:** si $T$ es invertible, $E\mapsto\lambda_n(T(E))$ es una medida invariante por traslaciones, así que es un múltiplo $c(T)\lambda_n$. El factor se multiplica al componer, como el determinante, y basta calcularlo en las tres matrices elementales de la eliminación de Gauss.

*$T$ invertible.* $T$ es un homeomorfismo y manda borelianos en borelianos. Como es biyectiva, conserva las uniones disjuntas, de modo que $\rho(E)=\lambda_n(T(E))$ es una medida en $\mathcal B(\mathbb R^n)$. Es invariante por traslaciones, porque $T(E+t)=T(E)+Tt$ y $\lambda_n$ lo es ([Proposición 10.25](https://aaramirez.github.io/medida/10-medida-producto.html#prop-traslacion-rn)), y $T([0,1)^n)$ es acotado, de medida finita. Por el [Lema 10.26](https://aaramirez.github.io/medida/10-medida-producto.html#lema-invariante-traslacion), $\lambda_n(T(E))=c(T)\,\lambda_n(E)$ con $c(T)=\lambda_n(T([0,1)^n))$. Aplicando esto dos veces, $c(ST)=c(S)\,c(T)$.

Ahora calculamos $c$ en las matrices elementales:

1. **Escalar una coordenada** por $d\neq0$: $T([0,1)^n)$ es una caja con un lado de longitud $|d|$ y los demás de longitud $1$, así que $c(T)=|d|=|\det T|$.
2. **Intercambiar dos coordenadas**: manda el cubo unidad en sí mismo, así que $c(T)=1=|\det T|$.
3. **Cizalla** (*shear*) $(x_1,x_2,\dots)\mapsto(x_1+s\,x_2,\ x_2,\dots)$: por Tonelli, cortamos $T([0,1)^n)$ fijando $x_2,\dots,x_n$ en $[0,1)$. Cada sección en la dirección $x_1$ es el intervalo $[s x_2,\ 1+s x_2)$, de longitud $1$, y al integrar queda $c(T)=1=|\det T|$. Es el principio de Cavalieri: deslizar las capas de una pila de monedas no cambia su volumen.

Toda matriz invertible es un producto de matrices elementales (es lo que hace la eliminación de Gauss), y tanto $c$ como $|\det|$ se multiplican al componer. Luego $c(T)=|\det T|$.

*$T$ no invertible.* Su imagen es un subespacio de dimensión menor que $n$, contenido en un hiperplano $H=\{x:a\cdot x=0\}$ con $a\neq0$. Si $a_i\neq0$, al fijar las demás coordenadas la sección de $H$ en la dirección $x_i$ es un solo punto, y Tonelli da $\lambda_n(H)=0$. Así $T(E)\subseteq H$ es un subconjunto de un conjunto nulo: es medible Lebesgue con medida $0=|\det T|\,\lambda_n(E)$. (Aquí hace falta la completación: la imagen de un boreliano por una función lineal no invertible puede no ser boreliana.)

∎

**Ejemplo 10.28**. La elipse $\{x^2/a^2+y^2/b^2\le1\}$ es la imagen del disco unidad por $T(x,y)=(ax,by)$, con $\det T=ab$. Su área es $\pi ab$. Una rotación tiene determinante $1$: girar no cambia el área. El paralelogramo generado por los vectores $(2,1)$ y $(1,3)$ es la imagen del cuadrado unidad por la matriz con esas columnas, y su área es $|2\cdot3-1\cdot1|=5$.

> **Laboratorio interactivo: Una matriz que estira el plano**
>
> Mueve las cuatro entradas de la matriz $T$. El cuadrado unidad se convierte en un paralelogramo y el disco en una elipse; el área de los dos se multiplica por el mismo factor $|\det T|$. Prueba una cizalla ($b\neq0$, $c=0$, $a=d=1$), una rotación y una matriz con determinante cero.
>
> Se usa en la página: https://aaramirez.github.io/medida/10-medida-producto.html#10-lab-4

### Coordenadas polares y la integral gaussiana

El cambio a **coordenadas polares** (*polar coordinates*) es otro ejemplo de cómo cambia el área al deformar el plano, ahora con una transformación que no es lineal.

**Proposición 10.29** (coordenadas polares). Para toda $f:\mathbb R^2\to[0,\infty]$ boreliana,

$$
\begin{aligned}
&\int_{\mathbb R^2} f\,d\lambda_2\\
&\qquad=\int_0^{2\pi}\!\!\int_0^\infty f(r\cos\theta,\ r\sin\theta)\;r\,dr\,d\theta .
\end{aligned}
$$

Lo mismo vale para $f\in L^1(\lambda_2)$.

**Demostración · [Proposición 10.29](https://aaramirez.github.io/medida/10-medida-producto.html#prop-polares).** **Idea:** un «rectángulo polar» $\{r_1<r\le r_2,\ \theta_1<\theta\le\theta_2\}$ es un trozo de corona, de área $\frac12(r_2^2-r_1^2)(\theta_2-\theta_1)=\int_{\theta_1}^{\theta_2}\!\int_{r_1}^{r_2}r\,dr\,d\theta$. El factor $r$ dice que un cuadradito de lados $dr$ y $d\theta$ se vuelve un trozo de corona de área $r\,dr\,d\theta$: lejos del origen, el mismo ángulo abarca más.

Con $f=\mathbf 1_E$, el lado izquierdo de la fórmula es $\lambda_2(E)$ y el derecho, $\rho(E)=\int_0^{2\pi}\!\int_0^\infty\mathbf 1_E(r\cos\theta,r\sin\theta)\,r\,dr\,d\theta$. Por Tonelli, $\rho$ es una medida en $\mathcal B(\mathbb R^2)$. Las dos coinciden en los trozos de corona: por la invariancia bajo rotaciones ([Teorema 10.27](https://aaramirez.github.io/medida/10-medida-producto.html#teo-lineal-det)), dos sectores del disco de radio $R$ con el mismo ángulo tienen la misma área, así que el sector de ángulo $\alpha$ tiene área $\frac{\alpha}{2\pi}\pi R^2=\frac12\alpha R^2$ (primero para $\alpha$ múltiplo racional de $2\pi$ y después por continuidad), y un trozo de corona es la diferencia de dos sectores. Los trozos de corona, junto con el origen (que es nulo para las dos medidas), forman un π-sistema que genera $\mathcal B(\mathbb R^2)$, y las coronas $\{r\le k\}$ crecen hasta el plano con medida finita. Por el [Teorema 3.30](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas), $\rho=\lambda_2$. Para una $f\ge0$ general se sube la escalera, como en Tonelli, y para $f$ integrable se separa $f=f^+-f^-$.

∎

**Ejemplo 10.30** (la integral de Gauss). La función $e^{-x^2}$ no tiene primitiva elemental, y sin embargo

$$
\int_{-\infty}^{\infty}e^{-x^2}\,dx=\sqrt\pi .\tag{10.3}
$$

Llama $I$ a esa integral. Por Tonelli (las funciones son positivas),

$$
I^2=\int_{\mathbb R}e^{-x^2}dx\int_{\mathbb R}e^{-y^2}dy=\int_{\mathbb R^2}e^{-(x^2+y^2)}\,d\lambda_2 .
$$

En polares, $x^2+y^2=r^2$, y por la [Proposición 10.29](https://aaramirez.github.io/medida/10-medida-producto.html#prop-polares)

$$
I^2=\int_0^{2\pi}\!\!\int_0^\infty e^{-r^2}\,r\,dr\,d\theta=2\pi\left[-\tfrac12e^{-r^2}\right]_0^\infty=\pi .
$$

Como $I>0$, $I=\sqrt\pi$. Con el cambio $x=t/\sqrt2$ sale que la densidad normal estándar $\frac1{\sqrt{2\pi}}e^{-t^2/2}$ integra $1$: es una densidad de probabilidad.

## Integrar por capas: la fórmula del pastel

Tonelli tiene una consecuencia sencilla y muy útil. El área bajo la gráfica de $f\ge0$ se puede cortar en vertical (la integral de siempre) o en horizontal: a la altura $t$, el corte horizontal es el conjunto $\{f>t\}$ donde la función supera esa altura. Integrar los cortes horizontales es integrar **por capas** (*layer cake representation*, en inglés «la representación del pastel de capas»), como se cortaría un pastel de varios pisos.

**Teorema 10.31** (integración por capas). Sea $(\Omega,\mathcal F,\mu)$ σ-finito y $f:\Omega\to[0,\infty]$ medible. Entonces

$$
\int_\Omega f\,d\mu=\int_0^\infty\mu(\{f>t\})\,dt .\tag{10.4}
$$

**Demostración · [Teorema 10.31](https://aaramirez.github.io/medida/10-medida-producto.html#teo-capas).** **Idea:** el número $f(\omega)$ es la longitud del intervalo $[0,f(\omega))$. Se escribe así, se integra en $\omega$ y Tonelli cambia el orden.

Sea $E=\{(\omega,t)\in\Omega\times[0,\infty): t<f(\omega)\}$, la región bajo la gráfica. Es medible en $\mathcal F\otimes\mathcal B$: $t<f(\omega)$ si y solo si hay un racional $q$ con $t<q<f(\omega)$, así que

$$
E=\bigcup_{q\in\mathbb Q,\ q>0}\{f>q\}\times[0,q),
$$

una unión numerable de rectángulos medibles. Su sección en $\omega$ es $E_\omega=[0,f(\omega))$, de longitud $f(\omega)$, y su sección en $t$ es $E^t=\{f>t\}$. Por Tonelli aplicado a $\mathbf 1_E$ con $\mu\otimes\lambda$,

$$
\int_\Omega f\,d\mu=\int_\Omega\lambda(E_\omega)\,d\mu(\omega)=\int_0^\infty\mu(E^t)\,dt=\int_0^\infty\mu(\{f>t\})\,dt.
$$

∎

**Observación 10.32**. La σ-finitud no hace falta aquí: si $\mu(\{f>t\})=\infty$ para algún $t>0$, los dos lados de [(10.4)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:capas) valen $\infty$; si no, la función vive en $\{f>0\}=\bigcup_n\{f>\frac1n\}$, que es σ-finito, y se aplica el teorema ahí. La función $t\mapsto\mu(f>t)$ es decreciente, así que es medible y además integrable según Riemann en cada $[a,b]$ donde es finita.

**Ejemplo 10.33**. **Tiempo de espera.** Sea $X$ el tiempo que tarda en llegar el próximo cliente, con $P(X>t)=e^{-at}$ para $t\ge0$ (la distribución exponencial). Por [(10.4)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:capas) con la probabilidad $P$,

$$
E[X]=\int_0^\infty P(X>t)\,dt=\int_0^\infty e^{-at}\,dt=\frac1a .
$$

No hizo falta la densidad: bastó saber cuánto tarda la «cola» $P(X>t)$ en apagarse.

**Contraejemplo.** Si $P(X>t)=\frac1{1+t}$ (una cola que se apaga muy despacio), entonces $E[X]=\int_0^\infty\frac{dt}{1+t}=\infty$: la variable es finita con probabilidad $1$, pero su esperanza es infinita.

> **Laboratorio interactivo: La fórmula del pastel**
>
> Elige una función y mueve la altura $t$. La capa horizontal es el conjunto $\{f>t\}$ y su longitud es un punto de la curva $t\mapsto\lambda(f>t)$, que se dibuja abajo. Sube el número de capas: la suma de las capas se acerca al área bajo $f$, la misma que da la integral cortando en vertical.
>
> Se usa en la página: https://aaramirez.github.io/medida/10-medida-producto.html#10-lab-5

## Ejemplos resueltos

**Ejemplo 10.34**. **Una integral doble en los dos órdenes.** Calcula $\displaystyle\iint_{[0,1]\times[0,2]}x\,y^2\,d\lambda_2$. La función es continua y acotada en un rectángulo de área finita, luego integrable, y Fubini permite cualquier orden:

$$
\int_0^1\!\!\int_0^2 xy^2\,dy\,dx=\int_0^1 x\cdot\frac83\,dx=\frac43, \qquad \int_0^2\!\!\int_0^1 xy^2\,dx\,dy=\int_0^2\frac{y^2}2\,dy=\frac43 .
$$

En general, si $f(x,y)=g(x)h(y)$ con $g,h$ integrables, $\iint f=\int g\cdot\int h$.

**Ejemplo 10.35**. **Intercambiar una suma y una integral.** ¿Cuánto vale $\displaystyle\int_0^1\frac{-\ln(1-x)}{x}\,dx$? Para $0<x<1$, $\frac{-\ln(1-x)}x=\sum_{k\ge1}\frac{x^{k-1}}k$, una serie de términos positivos. Una suma es una integral respecto de la medida de conteo en $\mathbb N$, que es σ-finita, y Tonelli permite intercambiar:

$$
\int_0^1\sum_{k\ge1}\frac{x^{k-1}}k\,dx=\sum_{k\ge1}\frac1k\int_0^1x^{k-1}\,dx=\sum_{k\ge1}\frac1{k^2}=\frac{\pi^2}6 .
$$

**Ejemplo 10.36**. **Una integral con un parámetro escondido.** Para $0<a<b$, la integral $\int_0^\infty\frac{e^{-ax}-e^{-bx}}x\,dx$ parece difícil, pero $\frac{e^{-ax}-e^{-bx}}x=\int_a^b e^{-tx}\,dt$. El integrando $e^{-tx}$ es positivo, así que por Tonelli

$$
\int_0^\infty\!\!\int_a^b e^{-tx}\,dt\,dx=\int_a^b\!\!\int_0^\infty e^{-tx}\,dx\,dt=\int_a^b\frac{dt}t=\ln\frac ba .
$$

### Práctica (en el navegador): El orden importa, con números

Abre el compilador de Python en línea de Programiz (https://www.programiz.com/python-programming/online-compiler/), que es gratuito y no pide registro. Borra lo que trae, pega este programa y pulsa «Run»:

```
import math, random

def f(x, y):
    return (x*x - y*y) / (x*x + y*y)**2

def integral(g, a, b, n):
    h = (b - a) / n
    return sum(g(a + (k + 0.5) * h) for k in range(n)) * h

def interior_dy(x):
    return integral(lambda y: f(x, y), 0, 1, 20000)

def interior_dx(y):
    return integral(lambda x: f(x, y), 0, 1, 20000)

print("dy dx:", integral(interior_dy, 0, 1, 200), " pi/4 =", math.pi / 4)
print("dx dy:", integral(interior_dx, 0, 1, 200), " -pi/4 =", -math.pi / 4)

N = 1000
a = lambda m, n: 1 if m == n else (-1 if n == m + 1 else 0)
filas = [sum(a(m, n) for n in range(1, N + 2)) for m in range(1, N + 1)]
columnas = [sum(a(m, n) for m in range(1, N + 1)) for n in range(1, N + 1)]
print("filas completas:", sum(filas), " columnas:", sum(columnas))

random.seed(1)
xs = [random.random() for _ in range(100000)]
ys = [random.random() ** 2 for _ in range(100000)]
exy = sum(x * y for x, y in zip(xs, ys)) / len(xs)
print("E[XY] =", round(exy, 4), " E[X]E[Y] =", round(sum(xs) / len(xs) * sum(ys) / len(ys), 4))
```

Después cambia `20000` por `200` en las integrales interiores y vuelve a correrlo.

**Qué observar:** las dos integrales iteradas salen cerca de $0{,}785$ y de $-0{,}785$: el mismo cuadrado, la misma función y dos resultados opuestos. Con $200$ puntos en la integral interior, las dos salen prácticamente $0$: ahora el programa suma $f$ en una cuadrícula simétrica de $200\times200$, que es una suma de Riemann de la integral doble, y la montaña positiva y el pozo negativo se cancelan punto a punto. Ninguno de los tres números es «el bueno», porque la integral doble no existe: $|f|$ no es integrable cerca del origen. En la tabla, cada fila suma $0$ y las columnas suman $1$. En la última línea, $E[XY]$ y $E[X]E[Y]$ coinciden hasta el tercer decimal: para variables independientes la ley conjunta es la medida producto y Fubini separa la integral.

## En la práctica

La medida producto es el lenguaje de la **independencia**. Dos variables aleatorias $X$ y $Y$ son independientes si $P(X\in A,\ Y\in B)=P(X\in A)\,P(Y\in B)$ para todos los borelianos $A,B$. Esa fórmula dice que la ley conjunta del vector $(X,Y)$ y la medida producto $P_X\otimes P_Y$ coinciden en los rectángulos y, por la unicidad del [Teorema 10.11](https://aaramirez.github.io/medida/10-medida-producto.html#teo-medida-producto), coinciden en todo $\mathcal B(\mathbb R^2)$:

$$
X,Y\ \text{independientes}\iff P_{(X,Y)}=P_X\otimes P_Y .
$$

De ahí salen, con Fubini, casi todas las cuentas con variables independientes:

- **Esperanza de un producto.** Si $X$ y $Y$ son independientes e integrables, $E[XY]=\iint xy\,dP_X(x)\,dP_Y(y)=\int x\,dP_X\int y\,dP_Y=E[X]\,E[Y]$. La integrabilidad de $xy$ respecto del producto sale de Tonelli aplicado a $|x||y|$.
- **Probabilidades conjuntas.** Si dos componentes fallan en tiempos exponenciales independientes $X$ y $Y$, con tasas $a$ y $b$, la probabilidad de que falle primero la primera es, cortando en $x$, $P(X<Y)=\int_0^\infty a e^{-ax}\,P(Y>x)\,dx=\int_0^\infty a e^{-(a+b)x}\,dx=\frac a{a+b}$.
- **Suma de variables.** La ley de $X+Y$ se obtiene midiendo con $P_X\otimes P_Y$ la región $\{x+y\le z\}$ por secciones: $P(X+Y\le z)=\int P(Y\le z-x)\,dP_X(x)$. Es la **convolución** (*convolution*) de las dos leyes.
- **Esperanza por la cola.** Por la fórmula del pastel, $E[X]=\int_0^\infty P(X>t)\,dt$ para $X\ge0$. Se usa para tiempos de espera y de vida, y en seguros: el pago esperado de una póliza con deducible $d$ es $E[(X-d)^+]=\int_d^\infty P(X>t)\,dt$, solo el área de la cola que pasa del deducible.

> **En la práctica.** **Del área bajo la curva a la pérdida esperada.** En aprendizaje automático, el **AUC** (*area under the ROC curve*, área bajo la curva ROC) de un clasificador es la probabilidad de que un caso positivo reciba más puntaje que uno negativo, elegidos de manera independiente: $P(S^+>S^-)$, una integral doble respecto de una medida producto que se calcula, igual que en este capítulo, por secciones. En finanzas, la pérdida esperada de una cartera más allá de un umbral se calcula integrando la cola $P(\text{pérdida}>t)$ por encima del umbral: es la fórmula del pastel. Y cada vez que un modelo intercambia una suma sobre los datos con una integral sobre los parámetros, o una esperanza con una suma infinita, está usando Tonelli o Fubini, y debe comprobar la integrabilidad.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Sea $T=\{(x,y):0\le y\le x\le1\}$. Calcula su área cortando en vertical y en horizontal, y después calcula $\iint_T xy\,d\lambda_2$ en los dos órdenes.

**Pista.** Corte vertical en $x$: $y\in[0,x]$. Corte horizontal en $y$: $x\in[y,1]$.

**Solución.** Área: $\int_0^1 x\,dx=\frac12$ y $\int_0^1(1-y)\,dy=\frac12$. Integral: $\int_0^1\!\int_0^x xy\,dy\,dx=\int_0^1\frac{x^3}2\,dx=\frac18$, y $\int_0^1\!\int_y^1 xy\,dx\,dy=\int_0^1 y\,\frac{1-y^2}2\,dy=\frac12\left(\frac12-\frac14\right)=\frac18$.

**Ejercicio 10.2** ★☆☆. Sean $\mu$ la medida de conteo en $\{1,\dots,m\}$ y $\nu$ la medida de conteo en $\{1,\dots,n\}$, con todas las partes como σ-álgebras. ¿Qué es $\mu\otimes\nu$? ¿Qué dice Tonelli para una tabla de números no negativos $a_{ij}$?

**Pista.** Mide primero un conjunto de un solo punto $\{(i,j)\}=\{i\}\times\{j\}$.

**Solución.** $(\mu\otimes\nu)(\{(i,j)\})=1\cdot1=1$, y por la aditividad $(\mu\otimes\nu)(E)$ es el número de elementos de $E$: la medida de conteo en el producto. Tonelli dice que $\sum_i\sum_j a_{ij}=\sum_j\sum_i a_{ij}$, que se puede sumar una tabla por filas o por columnas. En el caso finito vale también con signos, porque toda tabla finita es integrable.

**Ejercicio 10.3** ★★☆. Demuestra que si $F\times G\in\mathcal F\otimes\mathcal G$ y $G\neq\varnothing$, entonces $F\in\mathcal F$. Concluye que $V\times[0,1]$ no es boreliano en el plano si $V$ es el conjunto de Vitali.

**Pista.** Toma $y\in G$ y mira la sección horizontal $(F\times G)^y$.

**Solución.** Si $y\in G$, entonces $(F\times G)^y=\{x:(x,y)\in F\times G\}=F$. Por la [Proposición 10.9](https://aaramirez.github.io/medida/10-medida-producto.html#prop-secciones-medibles), esa sección está en $\mathcal F$. Si $V\times[0,1]$ fuera boreliano en el plano, estaría en $\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$ ([Proposición 10.6](https://aaramirez.github.io/medida/10-medida-producto.html#prop-borel-plano)) y $V$ sería boreliano, pero $V$ ni siquiera es medible Lebesgue ([Teorema 4.27](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-vitali)).

**Ejercicio 10.4** ★★☆. Calcula $\displaystyle\int_0^1\!\!\int_x^1\frac{\sin y}{y}\,dy\,dx$ cambiando el orden de integración. Justifica el cambio.

**Pista.** Dibuja la región: es el triángulo $0\le x\le y\le1$. ¿Es integrable la función ahí?

**Solución.** El integrando es continuo en $(0,1]$ y está acotado por $1$ (porque $|\sin y|\le y$), y la región tiene área $\frac12$, así que es integrable y vale Fubini. Cortando en horizontal, $x$ va de $0$ a $y$: $\int_0^1\frac{\sin y}y\cdot y\,dy=\int_0^1\sin y\,dy=1-\cos1\approx0{,}46$.

**Ejercicio 10.5** ★★☆. Sea $N$ una variable aleatoria con valores en $\{0,1,2,\dots\}$. Demuestra que $E[N]=\sum_{k\ge1}P(N\ge k)$ y úsalo para calcular la esperanza del número de lanzamientos de una moneda justa hasta la primera cara.

**Pista.** Aplica la fórmula del pastel: para $t\in(k-1,k]$, el evento $\{N>t\}$ es $\{N\ge k\}$. O escribe $N=\sum_{k\ge1}\mathbf 1_{\{N\ge k\}}$ y usa Tonelli con la medida de conteo.

**Solución.** $N(\omega)=\sum_{k\ge1}\mathbf 1_{\{N\ge k\}}(\omega)$, porque la suma cuenta los $k=1,\dots,N(\omega)$. Por Tonelli (una suma de funciones no negativas se integra término a término), $E[N]=\sum_{k\ge1}P(N\ge k)$. Si $N$ es el número de lanzamientos hasta la primera cara, $P(N\ge k)=2^{-(k-1)}$ (las $k-1$ primeras fueron sello), y $E[N]=\sum_{k\ge1}2^{-(k-1)}=2$.

**Ejercicio 10.6** ★★☆. Calcula el volumen del cono $\{(x,y,z):\ x^2+y^2\le(1-z)^2,\ 0\le z\le1\}$ y el del cilindro de radio $1$ y altura $1$ con secciones horizontales. ¿Qué fracción del cilindro ocupa el cono?

**Pista.** El corte a la altura $z$ es un disco: ¿de qué radio?

**Solución.** El corte del cono a la altura $z$ es un disco de radio $1-z$, con área $\pi(1-z)^2$, y el volumen es $\int_0^1\pi(1-z)^2\,dz=\frac\pi3$. El cilindro tiene cortes de área $\pi$ y volumen $\pi$. El cono ocupa un tercio del cilindro, el resultado que Arquímedes obtuvo comparando cortes.

**Ejercicio 10.7** ★★☆. Sea $g:\mathbb R\to\mathbb R$ medible. Demuestra que su gráfica $\Gamma=\{(x,g(x)):x\in\mathbb R\}$ está en $\mathcal B(\mathbb R)\otimes\mathcal B(\mathbb R)$ y tiene área cero.

**Pista.** $\Gamma$ es el conjunto donde se anula la función $(x,y)\mapsto y-g(x)$. Para el área, mira las secciones verticales.

**Solución.** Las funciones $(x,y)\mapsto g(x)$ y $(x,y)\mapsto y$ son medibles en el producto (la preimagen de un boreliano $B$ es $g^{-1}(B)\times\mathbb R$ y $\mathbb R\times B$, que son rectángulos medibles), así que su diferencia también lo es, y $\Gamma=\{y-g(x)=0\}$ está en $\mathcal B\otimes\mathcal B$. Cada sección vertical $\Gamma_x=\{g(x)\}$ es un punto, de longitud $0$, y por el [Teorema 10.11](https://aaramirez.github.io/medida/10-medida-producto.html#teo-medida-producto) $\lambda_2(\Gamma)=\int\lambda(\Gamma_x)\,dx=0$.

**Ejercicio 10.8** ★★★. Sea $f(x,y)=\dfrac{xy}{(x^2+y^2)^2}$ en $[-1,1]^2$ (con $f(0,0)=0$). Demuestra que las dos integrales iteradas existen y valen $0$, pero que $f$ no es integrable. ¿Contradice esto el teorema de Fubini?

**Pista.** Para $x\neq0$ fijo, $y\mapsto f(x,y)$ es impar. Para la integrabilidad, usa coordenadas polares en el cuarto de disco del primer cuadrante.

**Solución.** Para $x\neq0$, la sección $f_x$ es continua en $[-1,1]$ e impar, así que $\int_{-1}^1f(x,y)\,dy=0$; para $x=0$ la sección es nula. La integral iterada es $\int_{-1}^1 0\,dx=0$, y la otra igual por simetría. En polares, $|f|=\frac{|\cos\theta\sin\theta|}{r^2}$, y sobre el cuarto de disco $\int_0^{\pi/2}\!\int_0^1\frac{\cos\theta\sin\theta}{r^2}\,r\,dr\,d\theta=\frac12\int_0^1\frac{dr}r=\infty$, así que $f\notin L^1$. No hay contradicción: Fubini dice que la integrabilidad **implica** que las iteradas coinciden, no al revés. Que coincidan no prueba la integrabilidad.

**Ejercicio 10.9** ★★★. Sea $f\ge0$ medible en un espacio σ-finito y $p>0$. Demuestra que

$$
\int f^p\,d\mu=\int_0^\infty p\,t^{p-1}\,\mu(\{f>t\})\,dt .
$$

Úsalo para calcular $E[X^2]$ si $P(X>t)=e^{-t}$.

**Pista.** Escribe $f(\omega)^p=\int_0^{f(\omega)}p\,t^{p-1}\,dt$ y repite la prueba del [Teorema 10.31](https://aaramirez.github.io/medida/10-medida-producto.html#teo-capas), ahora con la función $p\,t^{p-1}\mathbf 1_E(\omega,t)$.

**Solución.** $f(\omega)^p=\int_0^\infty p\,t^{p-1}\mathbf 1_{\{t<f(\omega)\}}\,dt$. La función $(\omega,t)\mapsto p\,t^{p-1}\mathbf 1_E(\omega,t)$ es no negativa y medible en el producto (producto de una función medible de $t$ y de la indicadora del conjunto medible $E$ de la prueba del teorema). Por Tonelli, $\int f^p\,d\mu=\int_0^\infty p\,t^{p-1}\mu(E^t)\,dt$ con $E^t=\{f>t\}$. Para la exponencial: $E[X^2]=\int_0^\infty2t\,e^{-t}\,dt=2$.

**Ejercicio 10.10** ★★★. Usa la integral de Gauss para calcular el volumen de la bola unidad de $\mathbb R^3$ de otra manera: calcula $\int_{\mathbb R^3}e^{-|x|^2}\,d\lambda_3$ de dos formas, como producto de tres integrales y por capas ($\{e^{-|x|^2}>t\}$ es una bola), y despeja el volumen $V_3$.

**Pista.** $\{e^{-|x|^2}>t\}$ es la bola de radio $\sqrt{\ln(1/t)}$ para $0<t<1$, y por el [Teorema 10.27](https://aaramirez.github.io/medida/10-medida-producto.html#teo-lineal-det) su volumen es $V_3\,(\ln(1/t))^{3/2}$. Haz el cambio $t=e^{-s}$.

**Solución.** Por Tonelli y [(10.3)](https://aaramirez.github.io/medida/10-medida-producto.html#eq:gauss), $\int_{\mathbb R^3}e^{-|x|^2}=\left(\sqrt\pi\right)^3=\pi^{3/2}$. Por capas, $\int_0^1 V_3(\ln\tfrac1t)^{3/2}\,dt$; con $t=e^{-s}$, $dt=-e^{-s}ds$, queda $V_3\int_0^\infty s^{3/2}e^{-s}\,ds=V_3\,\Gamma(\tfrac52)=V_3\cdot\frac34\sqrt\pi$. Igualando, $V_3=\pi^{3/2}\cdot\frac4{3\sqrt\pi}=\frac{4\pi}3$. (Aquí $\Gamma(\tfrac52)=\frac32\cdot\frac12\sqrt\pi$ por la recursión $\Gamma(s+1)=s\Gamma(s)$ y $\Gamma(\tfrac12)=\sqrt\pi$, que es otra vez la integral de Gauss.)

## Con la IA

### Prompt para la IA: ¿Puedo cambiar el orden?

```
Te voy a dar integrales dobles e iteradas, una por una. Para cada una, antes de calcular nada, pregúntame si se puede cambiar el orden de integración y por qué: ¿la función es no negativa (Tonelli)?, ¿la integral de su valor absoluto es finita (Fubini)?, ¿las medidas son σ-finitas? Corrige mi justificación y solo después muéstrame el cálculo. Incluye al menos un caso donde el cambio de orden no está permitido.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir la demostración de la fórmula del pastel: la integral de una función no negativa es la integral, en t de 0 a infinito, de la medida del conjunto donde la función supera a t. Revísala paso a paso: comprueba que justifico la medibilidad del conjunto bajo la gráfica en la σ-álgebra producto y que uso bien el teorema de Tonelli. No me des la prueba completa hasta que te la pida.
```

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se define el producto de infinitas medidas de probabilidad, como el que modela una sucesión infinita de lanzamientos de una moneda?
   Pista: busca el teorema de extensión de Kolmogorov.
2. ¿Qué dice el teorema general de cambio de variables con el jacobiano y cómo se obtiene a partir del caso lineal?
   Pista: la idea es que una función diferenciable se parece localmente a su derivada.
3. ¿Qué es la medida de Haar y por qué todo grupo localmente compacto tiene una, única salvo un múltiplo?
4. ¿Qué es el conjunto de Sierpiński, que bajo la hipótesis del continuo tiene secciones medibles pero integrales iteradas distintas?
   Pista: usa un buen orden de los números reales.
5. ¿Por qué el volumen de la bola unidad de $\mathbb R^n$ tiende a $0$ cuando la dimensión crece, y qué tiene que ver con la «maldición de la dimensión» en aprendizaje automático?

## Pruébate

### Pruébate

- **¿Es la unión de dos rectángulos medibles un rectángulo medible? ¿Está en la σ-álgebra producto?**
  Respuesta: En general no es un rectángulo (piensa en un escalón), pero sí está en $\mathcal F\otimes\mathcal G$, que es cerrada bajo uniones.
- **Para aplicar Tonelli, ¿qué hay que comprobar de la función?**
  Respuesta: Solo que sea no negativa y medible en la σ-álgebra producto, y que las dos medidas sean σ-finitas. No hace falta que la integral sea finita.
- **Las dos integrales iteradas de una función existen y son iguales. ¿Es integrable la función?**
  Respuesta: No necesariamente: en el [Ejercicio 10.8](https://aaramirez.github.io/medida/10-medida-producto.html#ejr-10-8) las dos valen $0$ y la integral de $|f|$ es infinita.
- **¿Por qué en el ejemplo de la diagonal con la medida de conteo las dos integrales iteradas dan $1$ y $0$?**
  Respuesta: Porque la medida de conteo en $[0,1]$ no es σ-finita, y sin σ-finitud la receta de Cavalieri no da una única medida producto.
- **¿Cuánto vale el área de la imagen del cuadrado unidad por la matriz $\begin{pmatrix}3&1\\1&1\end{pmatrix}$?**
  Respuesta: $|\det|=|3-1|=2$.
- **Si $X\ge0$ tiene $P(X>t)=\frac1{(1+t)^2}$, ¿cuánto vale $E[X]$?**
  Respuesta: $\int_0^\infty\frac{dt}{(1+t)^2}=1$, por la fórmula del pastel.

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

---

# Índice de enunciados

*Todas las definiciones y los resultados del libro, por capítulo y con enlace.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/medida/enunciados.html.

### Capítulo 1

- [**Definición 1.1** límite superior e inferior de números](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-num)
- [**Proposición 1.3**](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#prop-limsup-converge)
- [**Definición 1.5** sucesión monótona](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-monotona)
- [**Definición 1.8** límite superior e inferior de conjuntos](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-limsup-conj)
- [**Teorema 1.9** lectura punto a punto](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#teo-puntos)
- [**Definición 1.11** función indicadora](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#def-indicadora)
- [**Proposición 1.12**](https://aaramirez.github.io/medida/01-limites-de-conjuntos.html.html#prop-indicadora-lim)

### Capítulo 2

- [**Definición 2.1** semianillo](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-semianillo)
- [**Definición 2.4** álgebra](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-algebra)
- [**Proposición 2.5**](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-algebra-ops)
- [**Proposición 2.8** el álgebra de un semianillo](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-algebra-semianillo)
- [**Definición 2.9** σ-álgebra](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-sigma-algebra)
- [**Proposición 2.10**](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-sigma-ops)
- [**Proposición 2.12**](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-interseccion-sigma)
- [**Definición 2.13** σ-álgebra generada](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-sigma-generada)
- [**Proposición 2.14**](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-generada)
- [**Teorema 2.16** σ-álgebra de una partición](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-particion)
- [**Proposición 2.17** átomos de una familia finita](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#prop-atomos-generadores)
- [**Definición 2.18** σ-álgebra de Borel](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-borel)
- [**Teorema 2.19** generadores de los borelianos](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-generadores-borel)
- [**Definición 2.21** filtración](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-filtracion)
- [**Definición 2.23** π-sistema](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-pi-sistema)
- [**Definición 2.24** λ-sistema](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#def-lambda-sistema)
- [**Lema 2.25**](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#lema-pi-lambda)
- [**Teorema 2.26** teorema π-λ de Dynkin](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#teo-pi-lambda)
- [**Corolario 2.27** unicidad](https://aaramirez.github.io/medida/02-sigma-algebras.html.html#cor-unicidad)

### Capítulo 3

- [**Definición 3.1** función de conjuntos finitamente aditiva](https://aaramirez.github.io/medida/03-medidas.html.html#def-funcion-aditiva)
- [**Definición 3.4** espacio medible](https://aaramirez.github.io/medida/03-medidas.html.html#def-espacio-medible)
- [**Definición 3.6** medida](https://aaramirez.github.io/medida/03-medidas.html.html#def-medida)
- [**Proposición 3.7**](https://aaramirez.github.io/medida/03-medidas.html.html#prop-sigma-implica-finita)
- [**Definición 3.9** espacio de medida](https://aaramirez.github.io/medida/03-medidas.html.html#def-espacio-medida)
- [**Definición 3.10** medida finita y medida de probabilidad](https://aaramirez.github.io/medida/03-medidas.html.html#def-medida-finita)
- [**Definición 3.12** medida σ-finita](https://aaramirez.github.io/medida/03-medidas.html.html#def-sigma-finita)
- [**Proposición 3.19** monotonía y diferencia](https://aaramirez.github.io/medida/03-medidas.html.html#prop-monotonia)
- [**Lema 3.20** volver disjunta una sucesión](https://aaramirez.github.io/medida/03-medidas.html.html#lema-disjuntar)
- [**Proposición 3.21** subaditividad numerable](https://aaramirez.github.io/medida/03-medidas.html.html#prop-subaditividad)
- [**Proposición 3.22** inclusión-exclusión](https://aaramirez.github.io/medida/03-medidas.html.html#prop-inclusion-exclusion)
- [**Teorema 3.23** continuidad de la medida](https://aaramirez.github.io/medida/03-medidas.html.html#teo-continuidad-medida)
- [**Proposición 3.26** medida de los límites de conjuntos](https://aaramirez.github.io/medida/03-medidas.html.html#prop-medida-limites)
- [**Proposición 3.27** σ-aditividad y continuidad](https://aaramirez.github.io/medida/03-medidas.html.html#prop-caract-sigma)
- [**Lema 3.28** primer lema de Borel–Cantelli](https://aaramirez.github.io/medida/03-medidas.html.html#lema-borel-cantelli)
- [**Teorema 3.30** unicidad de medidas](https://aaramirez.github.io/medida/03-medidas.html.html#teo-unicidad-medidas)
- [**Corolario 3.31** la función de distribución determina la probabilidad](https://aaramirez.github.io/medida/03-medidas.html.html#cor-funcion-distribucion)
- [**Definición 3.32** conjunto nulo](https://aaramirez.github.io/medida/03-medidas.html.html#def-conjunto-nulo)
- [**Definición 3.34** casi en todas partes](https://aaramirez.github.io/medida/03-medidas.html.html#def-ctp)
- [**Definición 3.36** medida completa](https://aaramirez.github.io/medida/03-medidas.html.html#def-completa)

### Capítulo 4

- [**Definición 4.2** medida exterior de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#def-medida-exterior)
- [**Proposición 4.5** propiedades de la medida exterior](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-exterior)
- [**Teorema 4.7** la medida exterior de un intervalo](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-intervalo)
- [**Proposición 4.8** los numerables miden cero](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-numerable)
- [**Corolario 4.9** los irracionales llenan [0,1]](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#cor-irracionales)
- [**Definición 4.11** conjunto medible según Carathéodory](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#def-caratheodory)
- [**Proposición 4.12** los nulos son medibles](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-nulos-medibles)
- [**Teorema 4.14** Carathéodory](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-caratheodory)
- [**Definición 4.16** medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#def-lebesgue)
- [**Corolario 4.17** la medida de Lebesgue no cambia al trasladar](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#cor-traslacion)
- [**Teorema 4.18** los borelianos son medibles](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-borel)
- [**Proposición 4.20** medida exterior por abiertos](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-reg-exterior)
- [**Teorema 4.21** regularidad de la medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-regularidad)
- [**Definición 4.22** conjunto de Cantor](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#def-cantor)
- [**Teorema 4.24** el conjunto de Cantor](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-cantor)
- [**Teorema 4.27** Vitali](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-vitali)
- [**Lema 4.29** unicidad de medidas](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#lema-unicidad)
- [**Teorema 4.30** unicidad de la medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-unicidad)
- [**Corolario 4.31** las medidas invariantes son múltiplos de λ](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#cor-invariante)
- [**Definición 4.32** función de distribución](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#def-distribucion)
- [**Teorema 4.35** medida de Lebesgue–Stieltjes](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#teo-stieltjes)
- [**Proposición 4.36** los saltos de F son las masas puntuales](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-atomos)
- [**Proposición 4.38** toda medida finita en intervalos es de Stieltjes](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html.html#prop-toda-medida)

### Capítulo 5

- [**Proposición 5.1** la preimagen respeta las operaciones](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#prop-preimagen)
- [**Definición 5.2** función medible](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#def-funcion-medible)
- [**Teorema 5.5** basta con los generadores](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-medible-generadores)
- [**Corolario 5.6** el criterio de las semirrectas](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#cor-criterio-semirrectas)
- [**Definición 5.8** funciones de Borel y de Lebesgue](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#def-borel-lebesgue-medible)
- [**Proposición 5.9** las continuas son de Borel](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#prop-continua-borel)
- [**Proposición 5.12** composición](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#prop-composicion)
- [**Teorema 5.14** operaciones con funciones medibles](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-operaciones-medibles)
- [**Definición 5.16** funciones medibles con valores en la recta extendida](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#def-medible-extendida)
- [**Teorema 5.18** límites de funciones medibles](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-limites-medibles)
- [**Definición 5.22** función simple](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#def-funcion-simple)
- [**Proposición 5.23** forma canónica](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#prop-forma-canonica)
- [**Teorema 5.26** aproximación por funciones simples](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-aprox-simples)
- [**Corolario 5.27** funciones con signo](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#cor-aprox-general)
- [**Definición 5.30** funciones iguales casi en todas partes](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#def-igual-ctp)
- [**Proposición 5.32** cambiar una función en un conjunto nulo](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#prop-ctp-medible)
- [**Teorema 5.34** Egorov](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-egorov-adelanto)
- [**Teorema 5.36** Lusin](https://aaramirez.github.io/medida/05-funciones-medibles.html.html#teo-lusin-adelanto)

### Capítulo 6

- [**Definición 6.1** integral de una función simple no negativa](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#def-int-simple)
- [**Lema 6.4** la integral no depende de la escritura](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#lema-int-bien-definida)
- [**Proposición 6.5** propiedades de la integral de simples](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#prop-int-simple)
- [**Definición 6.7** integral de una función no negativa](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#def-int-positiva)
- [**Lema 6.10** aproximar por debajo basta](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#lema-aprox-creciente)
- [**Proposición 6.11** propiedades de la integral de no negativas](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#prop-int-positiva)
- [**Teorema 6.13** desigualdad de Markov](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#teo-markov)
- [**Corolario 6.14** desigualdad de Chebyshev](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#cor-chebyshev)
- [**Proposición 6.15** integral cero y casi en todas partes](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#prop-int-cero)
- [**Definición 6.17** función integrable](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#def-integrable)
- [**Teorema 6.20** linealidad y monotonía](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#teo-int-lineal)
- [**Proposición 6.21** las simples integrables aproximan a toda integrable](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#prop-aprox-simples)
- [**Proposición 6.22** integral con Dirac, con medidas discretas y con conteo](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#prop-int-dirac-conteo)
- [**Teorema 6.24** la esperanza se calcula con la distribución](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#teo-cambio-variable)
- [**Teorema 6.26** Riemann integrable implica Lebesgue integrable](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#teo-riemann-lebesgue)
- [**Teorema 6.27** criterio de Lebesgue](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html.html#teo-criterio-lebesgue)

### Capítulo 7

- [**Definición 7.4** sucesión creciente de funciones](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#def7-creciente)
- [**Definición 7.6** mayorante integrable](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#def7-mayorante)
- [**Teorema 7.8** convergencia monótona, Beppo Levi](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#teo7-monotona)
- [**Corolario 7.11** linealidad para funciones no negativas](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#cor7-linealidad)
- [**Corolario 7.12** series de funciones no negativas](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#cor7-series)
- [**Definición 7.14** medida con densidad](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#def7-densidad)
- [**Proposición 7.16**](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#prop7-densidad)
- [**Lema 7.17** Fatou](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#lema7-fatou)
- [**Corolario 7.20** Fatou con un piso o con un techo integrable](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#cor7-fatou-cota)
- [**Teorema 7.21** convergencia dominada, Lebesgue](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#teo7-dominada)
- [**Corolario 7.22** versiones c.t.p.](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#cor7-ctp)
- [**Corolario 7.23** convergencia acotada](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#cor7-acotada)
- [**Teorema 7.25** continuidad bajo la integral](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#teo7-continuidad)
- [**Teorema 7.26** derivar bajo el signo integral](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#teo7-derivar)
- [**Definición 7.30** integrabilidad uniforme](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#def7-ui)
- [**Teorema 7.32** convergencia de Vitali](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html.html#teo7-vitali-ui)

### Capítulo 8

- [**Definición 8.1** convergencia puntual y casi en todas partes](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conv-ctp)
- [**Definición 8.3** convergencia uniforme](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conv-uniforme)
- [**Definición 8.5** convergencia casi uniforme](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conv-cu)
- [**Definición 8.7** convergencia en medida](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conv-medida)
- [**Definición 8.9** convergencia en media de orden p](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conv-lp)
- [**Proposición 8.11**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-unif-cu-ctp)
- [**Proposición 8.12** desigualdad de Markov–Chebyshev](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-markov-lp)
- [**Teorema 8.14** Egorov](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-egorov)
- [**Corolario 8.15**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#cor-ctp-medida)
- [**Teorema 8.16** Riesz](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-riesz-subsucesion)
- [**Proposición 8.18**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-dominada-lp)
- [**Definición 8.19** norma p y espacio Lp](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-norma-p)
- [**Definición 8.21** exponentes conjugados](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-conjugados)
- [**Lema 8.22** desigualdad de Young](https://aaramirez.github.io/medida/08-espacios-lp.html.html#lema-young)
- [**Teorema 8.23** desigualdad de Hölder](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-holder)
- [**Teorema 8.24** desigualdad de Minkowski](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-minkowski)
- [**Corolario 8.25**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#cor-lp-normado)
- [**Teorema 8.26** Riesz–Fischer](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-riesz-fischer)
- [**Definición 8.27** supremo esencial y L∞](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-sup-esencial)
- [**Proposición 8.29**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-inclusion-lp)
- [**Definición 8.30** producto interno de L2](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-producto-interno)
- [**Proposición 8.32** Cauchy–Schwarz](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-cauchy-schwarz)
- [**Definición 8.33** espacio de Hilbert](https://aaramirez.github.io/medida/08-espacios-lp.html.html#def-hilbert)
- [**Teorema 8.34** proyección ortogonal](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-proyeccion)
- [**Teorema 8.35** esperanza condicional en L2](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-esperanza-condicional)
- [**Proposición 8.37**](https://aaramirez.github.io/medida/08-espacios-lp.html.html#prop-simples-densas)
- [**Teorema 8.38** densidad de las continuas con soporte compacto](https://aaramirez.github.io/medida/08-espacios-lp.html.html#teo-continuas-densas)

### Capítulo 9

- [**Definición 9.1** función de Cantor](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-funcion-cantor)
- [**Proposición 9.3** propiedades de la escalera](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-cantor-funcion)
- [**Definición 9.4** derivadas de Dini](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-dini)
- [**Teorema 9.7** teorema de Lebesgue sobre funciones monótonas](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-lebesgue-monotonas)
- [**Lema 9.8** lema del sol naciente](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#lema-sol-naciente)
- [**Definición 9.10** variación total y variación acotada](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-variacion-acotada)
- [**Proposición 9.13** propiedades de la variación](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-variacion)
- [**Teorema 9.14** descomposición de Jordan](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-jordan)
- [**Corolario 9.15**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#cor-va-derivable)
- [**Proposición 9.17**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-integral-indefinida)
- [**Lema 9.18**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#lema-integral-cero)
- [**Teorema 9.19** teorema de diferenciación de Lebesgue](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-diferenciacion-lebesgue)
- [**Definición 9.20** punto de Lebesgue](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-punto-lebesgue)
- [**Corolario 9.22** casi todo punto es de Lebesgue](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#cor-puntos-lebesgue)
- [**Definición 9.23** continuidad absoluta](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-continuidad-absoluta)
- [**Proposición 9.26**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-ac-va)
- [**Proposición 9.27**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-integral-ac)
- [**Lema 9.28**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#lema-ac-derivada-cero)
- [**Teorema 9.29** teorema fundamental del cálculo de Lebesgue](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-fundamental-lebesgue)
- [**Definición 9.30** función singular](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-funcion-singular)
- [**Definición 9.31** medida absolutamente continua](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-medida-ac)
- [**Definición 9.33** medidas mutuamente singulares](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#def-medidas-singulares)
- [**Proposición 9.35**](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-ac-epsilon-delta)
- [**Teorema 9.36** teorema de Radon–Nikodym](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-radon-nikodym)
- [**Teorema 9.37** descomposición de Lebesgue](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-descomposicion-lebesgue)
- [**Proposición 9.39** integrar contra una densidad](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-integrar-densidad)
- [**Proposición 9.42** integral respecto de la medida imagen](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#prop-medida-imagen)
- [**Teorema 9.43** cambio de variables](https://aaramirez.github.io/medida/09-derivar-e-integrar.html.html#teo-cambio-variables)

### Capítulo 10

- [**Definición 10.1** rectángulo medible](https://aaramirez.github.io/medida/10-medida-producto.html.html#def-rectangulo-medible)
- [**Proposición 10.3** los rectángulos forman un π-sistema](https://aaramirez.github.io/medida/10-medida-producto.html.html#prop-rectangulos-pi)
- [**Definición 10.4** σ-álgebra producto](https://aaramirez.github.io/medida/10-medida-producto.html.html#def-sigma-producto)
- [**Proposición 10.6** los borelianos del plano](https://aaramirez.github.io/medida/10-medida-producto.html.html#prop-borel-plano)
- [**Definición 10.7** secciones](https://aaramirez.github.io/medida/10-medida-producto.html.html#def-seccion)
- [**Proposición 10.9** las secciones de un medible son medibles](https://aaramirez.github.io/medida/10-medida-producto.html.html#prop-secciones-medibles)
- [**Lema 10.10** medir por secciones](https://aaramirez.github.io/medida/10-medida-producto.html.html#lema-medida-secciones)
- [**Teorema 10.11** la medida producto](https://aaramirez.github.io/medida/10-medida-producto.html.html#teo-medida-producto)
- [**Teorema 10.13** Tonelli](https://aaramirez.github.io/medida/10-medida-producto.html.html#teo-tonelli)
- [**Teorema 10.14** Fubini](https://aaramirez.github.io/medida/10-medida-producto.html.html#teo-fubini)
- [**Corolario 10.15** Fubini–Tonelli, la receta](https://aaramirez.github.io/medida/10-medida-producto.html.html#cor-fubini-tonelli)
- [**Definición 10.22** medida de Lebesgue en ℝⁿ](https://aaramirez.github.io/medida/10-medida-producto.html.html#def-lebesgue-rn)
- [**Proposición 10.25** invariancia por traslaciones](https://aaramirez.github.io/medida/10-medida-producto.html.html#prop-traslacion-rn)
- [**Lema 10.26** las medidas invariantes son múltiplos de λₙ](https://aaramirez.github.io/medida/10-medida-producto.html.html#lema-invariante-traslacion)
- [**Teorema 10.27** transformaciones lineales y determinante](https://aaramirez.github.io/medida/10-medida-producto.html.html#teo-lineal-det)
- [**Proposición 10.29** coordenadas polares](https://aaramirez.github.io/medida/10-medida-producto.html.html#prop-polares)
- [**Teorema 10.31** integración por capas](https://aaramirez.github.io/medida/10-medida-producto.html.html#teo-capas)
