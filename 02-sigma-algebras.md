---
titulo: "σ-álgebras: qué conjuntos se pueden medir"
curso: "Teoría de la medida"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/medida/02-sigma-algebras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
