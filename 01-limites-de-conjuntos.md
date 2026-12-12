---
titulo: "Límites de sucesiones de conjuntos"
curso: "Teoría de la medida"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/medida/01-limites-de-conjuntos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
