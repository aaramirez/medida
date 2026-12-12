---
titulo: "La medida de Lebesgue"
curso: "Teoría de la medida"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/medida/04-medida-de-lebesgue.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
