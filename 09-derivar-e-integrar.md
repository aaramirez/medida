---
titulo: "Derivar e integrar con Lebesgue"
curso: "Teoría de la medida"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/medida/09-derivar-e-integrar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
