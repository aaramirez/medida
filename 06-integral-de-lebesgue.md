---
titulo: "La integral de Lebesgue"
curso: "Teoría de la medida"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/medida/06-integral-de-lebesgue.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
