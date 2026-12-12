---
titulo: "Medidas"
curso: "Teoría de la medida"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/medida/03-medidas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
