---
titulo: "Medida producto y el teorema de Fubini"
curso: "Teoría de la medida"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/medida/10-medida-producto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
