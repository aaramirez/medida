---
titulo: "Funciones medibles"
curso: "Teoría de la medida"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/medida/05-funciones-medibles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
