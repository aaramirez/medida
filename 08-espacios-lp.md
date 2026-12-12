---
titulo: "Convergencia y espacios Lp"
curso: "Teoría de la medida"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/medida/08-espacios-lp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
