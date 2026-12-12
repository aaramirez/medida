---
titulo: "Teoremas de convergencia"
curso: "Teoría de la medida"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
