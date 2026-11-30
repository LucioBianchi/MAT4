# Resumen Completo con Fórmulas - Reducido

[Relaciones](#relaciones-entre-conjuntos) · [Teoría de números](#teoría-de-números) · [Estructuras algebraicas](#estructuras-algebraicas-y-aritmética-modular) · [Álgebra lineal](#álgebra-lineal) · [Cálculo multivariable](#cálculo-multivariable) · [Regresión lineal](#regresión-lineal)

[Versión completa](<Resumen Completo de Fórmulas.md>)

## Relaciones entre conjuntos

- Una **relación binaria** $R\subseteq A\times B$ cumple $aRb\iff(a,b)\in R$. $`\mathrm{Dom}\,R=\{a\in A\mid\exists b\in B,\ aRb\}`$ y $`\mathrm{Im}\,R=\{b\in B\mid\exists a\in A,\ aRb\}`$. Si $A,B$ son finitos, la matriz de $R$ tiene $m_{ij}=1$ si $a_iRb_j$ y $0$ en otro caso. [p. 190](<../Teoría Merged.pdf#page=190>) · [p. 193](<../Teoría Merged.pdf#page=193>)
- **Inversa y composición.** $bR^{-1}a\iff aRb$. Si $S\subseteq B\times C$, entonces $a(S\circ R)c\iff\exists b\in B,\ aRb\land bSc$. [p. 191](<../Teoría Merged.pdf#page=191>) · [p. 192](<../Teoría Merged.pdf#page=192>)

### Propiedades, orden y equivalencia

| Propiedad de $R$ sobre $A$ | Qué verificar para todos los elementos involucrados |
| --- | --- |
| **Reflexiva** | $aRa$ |
| **Simétrica** | $aRb\Rightarrow bRa$ |
| **Antisimétrica** | $(aRb\land bRa)\Rightarrow a=b$ |
| **Transitiva** | $(aRb\land bRc)\Rightarrow aRc$ |

- **Cómo clasificar una relación.** Probá cada propiedad con elementos arbitrarios. Para refutarla, buscá un par diagonal ausente, un par sin su inverso, dos elementos distintos relacionados en ambos sentidos o una cadena $aRb,\ bRc$ sin $aRc$, según el caso. [p. 194](<../Teoría Merged.pdf#page=194>)
- **Preorden** = reflexiva y transitiva. **Orden parcial** = reflexiva, antisimétrica y transitiva. Es **total** si todo par es comparable, es decir, $aRb$ o $bRa$. En el **orden producto**, $x\le y$ si y solo si $x_i\le_i y_i$ para todo $i$. En el **lexicográfico** decide la primera coordenada distinta, y las tuplas iguales se relacionan. [p. 196](<../Teoría Merged.pdf#page=196>) · [p. 198](<../Teoría Merged.pdf#page=198>)
- **Hasse.** Para un orden finito, dibujá $a$ debajo de $b$ y uní el par cuando $a<b$ y no haya un $c$ con $a<c<b$. Las cadenas ascendentes recuperan las comparaciones estrictas. Un elemento **maximal** no tiene otro estrictamente por encima. El **máximo**, si existe, está por encima o es igual a todos. Mínimo y minimal se definen invirtiendo el orden. [p. 199](<../Teoría Merged.pdf#page=199>)
- **Cotas de $B\subseteq A$.** Una cota superior $u\in A$ satisface $b\le u$ para todo $b\in B$. El **supremo** es la menor de ellas. Una cota inferior satisface $u\le b$ y el **ínfimo** es la mayor. Un **reticulado** tiene supremo e ínfimo para cada par. [p. 200](<../Teoría Merged.pdf#page=200>)
- **Equivalencia** = reflexiva, simétrica y transitiva. La **clase** es $`[a]=\{x\in A\mid xRa\}`$ y el **cociente** es $`A/R=\{[a]\mid a\in A\}`$. $[a]=[b]\iff aRb$. Las clases forman una **partición** de $A$, es decir, bloques no vacíos y disjuntos que cubren $A$. Una partición induce la equivalencia «pertenecer al mismo bloque». [p. 201](<../Teoría Merged.pdf#page=201>) · [p. 203](<../Teoría Merged.pdf#page=203>)

## Teoría de números

### Enteros y divisibilidad

- **Enteros.** Suma y producto son asociativos y conmutativos, con neutros $0$ y $1$. $a-b=a+(-b)$ y $a(b+c)=ab+ac$. Sumar conserva el orden. Multiplicar por un positivo lo conserva y por un negativo lo invierte. [p. 213](<../Teoría Merged.pdf#page=213>)
- **Divisibilidad.** Para $a\ne0$, $a\mid b\iff b=ak$ con $k\in\mathbb Z$. Si $a\mid b$ y $a\mid c$, entonces $a\mid(ub+vc)$ para todo $u,v\in\mathbb Z$. Si $a\mid b$ y $b\mid c$, entonces $a\mid c$. Para demostrarlo, reemplazá los múltiplos por $ak$, $a\ell$, etc. [p. 215](<../Teoría Merged.pdf#page=215>)
- **División entera.** Para $b\ne0$ existen un único cociente y resto $q,r\in\mathbb Z$ con $a=bq+r$ y $0\le r<\lvert b\rvert$. Para convertir un natural a base $b\ge2$, dividí sucesivamente por $b$ y leé los restos del último al primero. Si los dígitos son $c_k\ldots c_0$, el número vale $\sum_{i=0}^k c_i b^i$. [p. 217](<../Teoría Merged.pdf#page=217>) · [p. 218](<../Teoría Merged.pdf#page=218>)
- **Primos.** Un entero $p$ con $\lvert p\rvert>1$ es primo si los únicos divisores positivos de $\lvert p\rvert$ son $1$ y $\lvert p\rvert$. Si tiene otro divisor positivo, es **compuesto**. Para $n>1$, probá divisibilidad por los primos hasta $\sqrt n$. En la **criba**, tachá los múltiplos de cada primo $p$ desde $p^2$ hasta el tope. El **teorema fundamental de la aritmética** da una factorización de $\lvert n\rvert>1$ en primos positivos, única salvo el orden. [p. 219](<../Teoría Merged.pdf#page=219>) · [p. 220](<../Teoría Merged.pdf#page=220>)
- **MCD y MCM.** Si $a,b$ no son ambos cero, $d=\mathrm{mcd}(a,b)>0$ divide a ambos y todo divisor común divide a $d$. Son **coprimos** si $d=1$. Para $a,b\ne0$, el $\mathrm{mcm}(a,b)$ es el menor múltiplo común positivo. Se cumple $d\mathrm{mcm}(a,b)=\lvert ab\rvert$. En la factorización usá exponentes mínimos para el MCD y máximos para el MCM. [p. 220](<../Teoría Merged.pdf#page=220>) · [p. 226](<../Teoría Merged.pdf#page=226>)
- **Euclides y Bézout.** Empezá con $(A,B)=(\lvert a\rvert,\lvert b\rvert)$ y reemplazalo por $(B,A\bmod B)$ mientras $B\ne0$. Al llegar a $B=0$, queda $d=A$. Sustituí los restos hacia atrás y ajustá los signos para obtener $au+bv=d$. La ecuación $ax+by=c$ tiene solución entera si y solo si $d\mid c$. Una solución es $(x_0,y_0)=(cu/d,cv/d)$ y todas se obtienen con $(x_0+(b/d)t,\ y_0-(a/d)t)$ para $t\in\mathbb Z$. [p. 222](<../Teoría Merged.pdf#page=222>) · [p. 224](<../Teoría Merged.pdf#page=224>)

### Racionales e irracionales

- $`\mathbb Q=\{a/b\mid a,b\in\mathbb Z,\ b\ne0\}`$. Se cumple $a/b=c/d\iff ad=bc$. Con $b,d>0$, $a/b<c/d\iff ad<bc$. [p. 228](<../Teoría Merged.pdf#page=228>)

```math
\frac ab\pm\frac cd=\frac{ad\pm bc}{bd},\qquad
\frac ab\cdot\frac cd=\frac{ac}{bd},\qquad
\frac{a/b}{c/d}=\frac{ad}{bc}\quad(c\ne0).
```

- Entre dos racionales $r<s$ está el racional $(r+s)/2$. Los **irracionales** son $\mathbb R\setminus\mathbb Q$. Si $x$ es irracional y $r$ racional, $x\pm r$ y $1/x$ son irracionales. Para $r\ne0$ también lo son $rx$, $x/r$ y $r/x$. Operar dos irracionales puede dar un racional, como $\sqrt2\cdot\sqrt2=2$. [p. 231](<../Teoría Merged.pdf#page=231>) · [p. 234](<../Teoría Merged.pdf#page=234>)

### Complejos

- **Forma binómica.** $z=a+bi$ con $i^2=-1$, $\mathrm{Re}\,z=a$, $\mathrm{Im}\,z=b$ y $\bar z=a-bi$. Igualdad, suma y resta se hacen por componentes. $\lvert z\rvert=\sqrt{a^2+b^2}$, $z\bar z=\lvert z\rvert^2$ e $i^k=i^{k\bmod 4}$. [p. 236](<../Teoría Merged.pdf#page=236>) · [p. 240](<../Teoría Merged.pdf#page=240>)

```math
(a+bi)(c+di)=(ac-bd)+(ad+bc)i,\qquad
z^{-1}=\frac{\bar z}{\lvert z\rvert^2},\qquad
\frac{z_1}{z_2}=\frac{z_1\overline{z_2}}{\lvert z_2\rvert^2}.
```

- **Forma polar y exponencial.** Para $z\ne0$, $z=r(\cos\theta+i\sin\theta)=re^{i\theta}$ con $r=\lvert z\rvert$ y $e^{i\theta}=\cos\theta+i\sin\theta$ (**fórmula de Euler**). Elegí $\theta$ según el cuadrante, con $\cos\theta=a/r$ y $\sin\theta=b/r$. Los argumentos difieren en múltiplos de $2\pi$. [p. 242](<../Teoría Merged.pdf#page=242>)

```math
\begin{aligned}
z_1z_2 &= r_1r_2 e^{i(\theta_1+\theta_2)}, &
\frac{z_1}{z_2} &= \frac{r_1}{r_2}e^{i(\theta_1-\theta_2)},\\
z^n &= r^n e^{in\theta}, &
w_k^n=z,\quad w_k &= r^{1/n}e^{i(\theta+2\pi k)/n},
\quad k=0,\ldots,n-1.
\end{aligned}
```

Las raíces usan $n\ge1$ entero. Para $z=0$, la única raíz $n$-ésima es $0$. En los inversos y cocientes se requiere denominador no nulo. [p. 244](<../Teoría Merged.pdf#page=244>) · [p. 246](<../Teoría Merged.pdf#page=246>)

## Estructuras algebraicas y aritmética modular

### Grupos, subgrupos y morfismos

- **Operación binaria.** $\ast\colon A\times A\to A$ expresa clausura. Es asociativa si $(a\ast b)\ast c=a\ast(b\ast c)$ y conmutativa si $a\ast b=b\ast a$. El neutro cumple $e\ast a=a\ast e=a$. El inverso satisface $a\ast a^{-1}=a^{-1}\ast a=e$. [p. 280](<../Teoría Merged.pdf#page=280>)
- **Clasificación.** Un **grupoide** tiene una operación binaria. Al agregar asociatividad es **semigrupo**, al agregar neutro es **monoide** y al exigir inverso para cada elemento es **grupo**. Un grupo conmutativo es **abeliano**. Para clasificar, verificá esas condiciones en ese orden. Si hay tabla, la fila y la columna del neutro reproducen los encabezados y el neutro localiza los inversos. [p. 281](<../Teoría Merged.pdf#page=281>)
- **Anillo y cuerpo.** En un anillo, $(A,+)$ es abeliano, el producto es asociativo y cumple $a(b+c)=ab+ac$ y $(a+b)c=ac+bc$. Un **anillo unitario** tiene neutro multiplicativo $1\ne0$. Un **dominio de integridad** es un anillo unitario y conmutativo donde $ab=0\Rightarrow a=0\lor b=0$. Un **cuerpo** es un anillo unitario y conmutativo donde cada elemento no nulo tiene inverso multiplicativo. [p. 281](<../Teoría Merged.pdf#page=281>) · [p. 293](<../Teoría Merged.pdf#page=293>)
- En un **grupo**, el neutro y los inversos son únicos. Valen las cancelaciones a izquierda y derecha, $(ab)^{-1}=b^{-1}a^{-1}$, $ax=b\iff x=a^{-1}b$ y $xa=b\iff x=ba^{-1}$. En un producto de grupos se opera por componentes. [p. 284](<../Teoría Merged.pdf#page=284>) · [p. 285](<../Teoría Merged.pdf#page=285>)
- **Potencias en un grupo.** $a^0=e$, $a^{-k}=(a^{-1})^k$, $a^ra^s=a^{r+s}$ y $(a^r)^s=a^{rs}$ para exponentes enteros. En notación aditiva, $a^k$ se escribe $ka$. [p. 284](<../Teoría Merged.pdf#page=284>)
- **Orden y grupo cíclico.** $o(a)$ es el menor entero $n>0$ con $a^n=e$, o infinito si tal entero no existe. $`\langle a\rangle=\{a^k\mid k\in\mathbb Z\}`$ y $G$ es cíclico si $G=\langle a\rangle$ para algún $a$. Si $o(a)=n$, entonces $`\langle a\rangle=\{e,a,\ldots,a^{n-1}\}`$, $a^k=e\iff n\mid k$ y $o(a^k)=n/\mathrm{mcd}(n,k)$. Todo grupo cíclico es abeliano y sus subgrupos son cíclicos. [p. 285](<../Teoría Merged.pdf#page=285>) · [p. 287](<../Teoría Merged.pdf#page=287>)

**Cómo demostrar que $H$ es un subgrupo de $G$.** Usá la operación de $G$.

1. Verificá $H\subseteq G$ y $e\in H$.
2. Tomá $a,b\in H$ arbitrarios y demostrá $a\ast b^{-1}\in H$. En notación aditiva, verificá $a-b\in H$.

Para refutarlo, exhibí un elemento de $H$ fuera de $G$, la ausencia de $e$ o un par que incumpla el paso 2. La asociatividad se hereda de $G$. [p. 286](<../Teoría Merged.pdf#page=286>) · [p. 287](<../Teoría Merged.pdf#page=287>)

- **Morfismo.** Para $f\colon(G,\ast)\to(H,\circ)$, verificá $f(a\ast b)=f(a)\circ f(b)$ para todo $a,b\in G$. Se deduce $f(e_G)=e_H$, $f(a^{-1})=f(a)^{-1}$ y $f(a^k)=f(a)^k$. [p. 275](<../Teoría Merged.pdf#page=275>) · [p. 276](<../Teoría Merged.pdf#page=276>)
- **Núcleo e imagen.** $`\ker f=\{a\in G\mid f(a)=e_H\}`$ y $`\mathrm{Im}\,f=\{f(a)\mid a\in G\}`$ son subgrupos de $G$ y $H$, respectivamente. Es **monomorfismo** (inyectivo) si $`\ker f=\{e_G\}`$, **epimorfismo** (sobreyectivo) si $\mathrm{Im}\,f=H$ e **isomorfismo** si cumple ambas condiciones. [p. 276](<../Teoría Merged.pdf#page=276>) · [p. 277](<../Teoría Merged.pdf#page=277>)

### Congruencias y aritmética modular

- **Congruencia.** Para $m\ge1$, $a\equiv b\pmod m\iff m\mid(a-b)$, o equivalentemente, ambos tienen el mismo resto. Es una equivalencia con clases $[0],\ldots,[m-1]$ en $\mathbb Z_m$. $[a]=a+m\mathbb Z$, $[a]+[b]=[a+b]$ y $[a][b]=[ab]$. En $(\mathbb Z_m,+)$, $o([a])=m/\mathrm{mcd}(a,m)$ y $[a]$ genera si ese orden es $m$. [p. 206](<../Teoría Merged.pdf#page=206>) · [p. 291](<../Teoría Merged.pdf#page=291>)
- **Inverso y divisores de cero.** Para $m\ge2$, $[a]$ es unidad si y solo si $\mathrm{mcd}(a,m)=1$. Si Bézout da $au+mv=1$, entonces $[a]^{-1}=[u]$. Una clase no nula es **divisor de cero** si algún $[b]\ne[0]$ cumple $[a][b]=[0]$. Para esa clase la condición equivale a $\mathrm{mcd}(a,m)>1$. $\mathbb Z_m$ es un cuerpo si y solo si $m$ es primo. [p. 293](<../Teoría Merged.pdf#page=293>)
- **Cómo resolver $ax\equiv b\pmod m$.** Hallá $d=\mathrm{mcd}(a,m)$ y $au+mv=d$. Si $d\nmid b$, es incompatible. Si $d\mid b$, vale $x\equiv u(b/d)\pmod{m/d}$. En módulo $m$ hay $d$ soluciones, separadas por $m/d$.
- **Cancelación modular.** $ca\equiv cb\pmod m$ equivale a $a\equiv b\pmod{m/\mathrm{mcd}(c,m)}$. El módulo se conserva si $c$ es coprimo con $m$.
- **Potencias.** Si $p$ es primo, $a^p\equiv a\pmod p$ para todo entero $a$ y $a^{p-1}\equiv1\pmod p$ si $p\nmid a$ (**Fermat**). Si $\mathrm{mcd}(a,m)=1$, $a^{\varphi(m)}\equiv1\pmod m$ (**Euler**). $\varphi(m)$ cuenta las unidades y vale $m\prod_{p\mid m}(1-1/p)$, con $p$ primo. Reducí la base módulo $m$ y, si es unidad, el exponente módulo $\varphi(m)$. [p. 294](<../Teoría Merged.pdf#page=294>)
- **Aplicaciones.** En **César**, $c\equiv x+k\pmod m$ y $x\equiv c-k\pmod m$. En **RSA**, con primos distintos $p,q$, $N=pq$ y $\varphi(N)=(p-1)(q-1)$. Elegí $1<e<\varphi(N)$ coprimo con $\varphi(N)$ y obtené $d>0$ tal que $ed\equiv1\pmod{\varphi(N)}$. Para $0\le M<N$, el cifrado es $C\equiv M^e\pmod N$ y el descifrado, $M\equiv C^d\pmod N$. [p. 295](<../Teoría Merged.pdf#page=295>) · [p. 297](<../Teoría Merged.pdf#page=297>)

## Álgebra lineal

### Espacios vectoriales, subespacios y bases

- **Espacio vectorial.** Sobre un cuerpo $K$, las operaciones son $V\times V\to V$ para la suma y $K\times V\to V$ para el producto por escalar. $(V,+)$ es un grupo abeliano. Además, $\alpha(u+v)=\alpha u+\alpha v$, $(\alpha+\beta)v=\alpha v+\beta v$, $(\alpha\beta)v=\alpha(\beta v)$ y $1v=v$. [p. 248](<../Teoría Merged.pdf#page=248>)
- **Cómo probar subespacio.** Verificá $S\subseteq V$ y $0_V\in S$. Después tomá $u,v\in S$ y $\alpha,\beta\in K$ arbitrarios y verificá que $\alpha u+\beta v$ satisface las condiciones de $S$. Para refutarlo, alcanza que falte $0_V$ o que una combinación quede fuera. Las soluciones de $Ax=0$ y los espacios generados son subespacios. [p. 250](<../Teoría Merged.pdf#page=250>) · [p. 254](<../Teoría Merged.pdf#page=254>)
- **Generadores e independencia.** $`\langle v_1,\ldots,v_r\rangle=\{\sum_i c_i v_i\mid c_i\in K\}`$ es el **espacio generado**. Generan $V$ si ese conjunto es $V$. Son **linealmente independientes** si $\sum_i c_i v_i=0$ implica $c_i=0$ para todo $i$. Una solución no trivial prueba dependencia. [p. 253](<../Teoría Merged.pdf#page=253>) · [p. 258](<../Teoría Merged.pdf#page=258>)
- **Base y dimensión.** Una base es generadora e independiente. Las coordenadas en ella son únicas. La dimensión es el número de vectores de una base. En dimensión $n$, un conjunto de $n$ vectores es base si es independiente o si genera $V$. Más de $n$ vectores son dependientes. [p. 260](<../Teoría Merged.pdf#page=260>) · [p. 262](<../Teoría Merged.pdf#page=262>)
- **Cómo hallar base y dimensión.** Si te dan generadores, ponelos como columnas, reducí y elegí las **columnas originales** de los pivotes. Si te dan ecuaciones homogéneas, resolvé y escribí la solución general como combinación de los vectores que multiplican a los parámetros libres. El número de vectores de la base obtenida es la dimensión.

### Transformaciones lineales

- **Linealidad.** $T\colon V\to W$ es lineal si $T(\alpha u+\beta v)=\alpha T(u)+\beta T(v)$ para todos $u,v\in V$ y $\alpha,\beta\in K$. La identidad $I(v)=v$, la transformación nula $N(v)=0_W$ y cualquier fórmula matricial $T(x)=Ax$ son lineales. Para refutar linealidad, sirve encontrar $T(0_V)\ne0_W$ o exhibir una combinación que $T$ no preserve. [p. 263](<../Teoría Merged.pdf#page=263>) · [p. 265](<../Teoría Merged.pdf#page=265>)
- **Matriz asociada.** Si $B=(v_1,\ldots,v_n)$ y $C$ son bases de $V$ y $W$, la columna $j$ de $[T]_{C\leftarrow B}$ es $[T(v_j)]_C$. Así, $[T(v)]_C=[T]_{C\leftarrow B}[v]_B$. Para armarla, aplicá $T$ a cada vector de $B$ y expresá el resultado en $C$. [p. 272](<../Teoría Merged.pdf#page=272>)
- **Núcleo e imagen.** $`\ker T=\{v\in V\mid T(v)=0_W\}`$ e $`\mathrm{Im}\,T=\{T(v)\mid v\in V\}`$ son subespacios. Para el núcleo resolvé $Ax=0$. Para la imagen generá con las columnas de $A$ y quedate con una base. Si $\dim V<\infty$, $\dim V=\dim\ker T+\dim\mathrm{Im}\,T$. [p. 266](<../Teoría Merged.pdf#page=266>) · [p. 268](<../Teoría Merged.pdf#page=268>)
- **Inyectiva** $`\iff\ker T=\{0_V\}`$. **Sobreyectiva** $\iff\mathrm{Im}\,T=W$. **Isomorfismo** si cumple ambas. Para una matriz de $m\times n$, se comprueba con rango $n$ para inyectividad y rango $m$ para sobreyectividad. Una inyectiva preserva independencia y una sobreyectiva envía generadores a generadores del codominio. [p. 270](<../Teoría Merged.pdf#page=270>)

## Cálculo multivariable

### Dominio, límites y continuidad

- Para $f\colon D\subseteq\mathbb R^2\to\mathbb R$, la **imagen** es $`\{f(x,y)\mid(x,y)\in D\}`$, la **gráfica** es $z=f(x,y)$ con $(x,y)\in D$ y la **curva de nivel** $c$ se obtiene de $f(x,y)=c$. En tres variables, $f(x,y,z)=c$ describe un conjunto de nivel en el espacio. Para hallar $D$, combiná las restricciones de cada expresión. Las raíces pares exigen radicando $\ge0$, los logaritmos argumento $>0$ y los denominadores valor $\ne0$. [p. 118](<../Teoría Merged.pdf#page=118>) · [p. 124](<../Teoría Merged.pdf#page=124>)
- **Límite.** Sea $P=(a,b)$ un punto de acumulación de $D$ y $r=\sqrt{(x-a)^2+(y-b)^2}$. Entonces $f(x,y)\to L$ al acercarse a $P$ si para cada $\varepsilon>0$ hay un $\delta>0$ tal que $0<r<\delta$ implica $\lvert f(x,y)-L\rvert<\varepsilon$ para todo $(x,y)\in D$. [p. 126](<../Teoría Merged.pdf#page=126>)

**Cómo probar continuidad o discontinuidad en $P=(a,b)$.**

1. Calculá $f(P)$ si está definida. En una función por tramos, tomá el valor de la rama que incluye $P$.
2. Para **probar el límite**, usá continuidad de las expresiones conocidas o buscá una cota $0\le\lvert f(x,y)-L\rvert\le g(r)$ con $g(r)\to0$ (**encaje**). En polares centradas en $P$, poné $x=a+r\cos\theta$, $y=b+r\sin\theta$ y buscá una cota válida para todo $\theta$.
3. Para **refutar el límite**, encontrá dos caminos del dominio con límites distintos o un camino donde el límite falle. Probá ejes trasladados, rectas $y-b=m(x-a)$ o curvas que igualen los órdenes de las potencias. La coincidencia entre los caminos que probaste da un candidato a $L$.
4. Hay **continuidad** si $f(P)$ existe y el límite es finito e igual a $f(P)$. Hay **discontinuidad** si falta alguna condición.

Por ejemplo, $xy/(x^2+y^2)$ vale $0$ sobre $y=0$ y $1/2$ sobre $y=x$ fuera del origen. Esos caminos descartan el límite en $(0,0)$. [p. 127](<../Teoría Merged.pdf#page=127>) · [p. 131](<../Teoría Merged.pdf#page=131>) · [p. 132](<../Teoría Merged.pdf#page=132>)

### Parciales, diferenciabilidad y plano tangente

**Derivadas parciales.** Fijá la otra variable. En un punto de empalme usá la definición. [p. 135](<../Teoría Merged.pdf#page=135>)

```math
f_x(a,b)=\lim_{h\to0}\frac{f(a+h,b)-f(a,b)}h,\qquad
f_y(a,b)=\lim_{k\to0}\frac{f(a,b+k)-f(a,b)}k.
```

**Cómo demostrar diferenciabilidad en un punto interior $P=(a,b)$.**

1. Si $f$ es discontinua en $P$ o falta una parcial allí, no es diferenciable.
2. Si ambas parciales existen cerca de $P$ y son continuas en $P$, $f$ es diferenciable. Si el criterio no decide, usá el paso 3.
3. Con las parciales en $P$, armá el resto $R(h,k)$. Hay diferenciabilidad si el cociente de abajo tiende a $0$. Para probarlo podés acotar su valor absoluto. Para refutarlo basta un camino donde el cociente no tienda a $0$.

```math
\begin{gathered}
R(h,k)=f(a+h,b+k)-f(a,b)-f_x(a,b)h-f_y(a,b)k,\\
\lim_{(h,k)\to(0,0)}\frac{R(h,k)}{\sqrt{h^2+k^2}}=0.
\end{gathered}
```

Por ejemplo, $f(x,y)=xy/\sqrt{x^2+y^2}$ fuera del origen y $f(0,0)=0$ es continua en el origen porque $\lvert f\rvert\le r/2$. Ambas parciales allí valen $0$. Sobre $h=k\ne0$, el cociente $R(h,k)/\sqrt{h^2+k^2}$ vale $1/2$, lo que descarta la diferenciabilidad. [p. 139](<../Teoría Merged.pdf#page=139>) · [p. 141](<../Teoría Merged.pdf#page=141>)

- **Linealización.** $L(x,y)=f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b)$. Si $f$ es diferenciable, el **plano tangente** es $z=L(x,y)$ y $f(x,y)\approx L(x,y)$ cerca de $P$. [p. 143](<../Teoría Merged.pdf#page=143>) · [p. 144](<../Teoría Merged.pdf#page=144>)

### Gradiente, derivada direccional y extremos

- **Gradiente.** $\nabla f(P)=(f_x(P),f_y(P))$. Para una dirección $v\ne0$, usá el unitario $u=v/\lVert v\rVert$. Entonces $D_u f(P)=\lim_{t\to0}[f(P+tu)-f(P)]/t$. Si $f$ es diferenciable, $D_u f(P)=\nabla f(P)\cdot u$. [p. 145](<../Teoría Merged.pdf#page=145>) · [p. 146](<../Teoría Merged.pdf#page=146>)
- **Máximo crecimiento y descenso.** Para $f$ diferenciable, si $\nabla f(P)\ne0$ las direcciones unitarias de mayor crecimiento y descenso son $\pm\nabla f(P)/\lVert\nabla f(P)\rVert$, con tasas $\pm\lVert\nabla f(P)\rVert$. Si $\nabla f(P)=0$, todas las direccionales valen cero. [p. 147](<../Teoría Merged.pdf#page=147>)

**Cómo clasificar puntos críticos.**

1. En el interior, resolvé $f_x=f_y=0$ (**estacionarios**) e incluí los puntos del dominio donde falta alguna parcial. Un extremo local interior pertenece a este conjunto de candidatos.
2. En un estacionario $P$, si las segundas parciales son continuas cerca de $P$, aplicá **Clairaut**, $f_{xy}=f_{yx}$, y calculá $\Delta=f_{xx}(P)f_{yy}(P)-f_{xy}(P)^2$, el determinante de la Hessiana.
3. Si $\Delta>0$, hay **mínimo local** con $f_{xx}(P)>0$ y **máximo local** con $f_{xx}(P)<0$. Si $\Delta<0$, hay **punto silla**. Si $\Delta=0$ o el criterio no aplica, estudiá el signo de $f(x,y)-f(P)$ cerca de $P$.

Para extremos **absolutos** en un dominio compacto con $f$ continua, analizá el interior y la frontera. Restringí $f$ a cada tramo de la frontera, incluí los vértices y compará los valores candidatos. [p. 148](<../Teoría Merged.pdf#page=148>) · [p. 150](<../Teoría Merged.pdf#page=150>)

**Descenso del gradiente.** Elegí $P_0$, paso $\eta>0$ y tolerancia $\varepsilon>0$. Iterá $P_{k+1}=P_k-\eta\nabla f(P_k)$ hasta que $\lvert f(P_{k+1})-f(P_k)\rvert<\varepsilon$. La convergencia depende del punto inicial y del tamaño de paso. [p. 153](<../Teoría Merged.pdf#page=153>)

## Regresión lineal

### Regresión simple y ajuste por mínimos cuadrados

**Modelo.** $Y_i=\beta_0+\beta_1 x_i+\varepsilon_i$, con errores independientes $\varepsilon_i\sim N(0,\sigma^2)$ para el modelo de inferencia. Así, $\mathbb E[Y_i\mid x_i]=\beta_0+\beta_1 x_i$ y $\mathrm{Var}(Y_i\mid x_i)=\sigma^2$. **Mínimos cuadrados** elige $b_0,b_1$ que minimizan $\sum_i(y_i-b_0-b_1x_i)^2$. [p. 162](<../Teoría Merged.pdf#page=162>) · [p. 166](<../Teoría Merged.pdf#page=166>)

**Cómo ajustar la recta.** Para $`u,v\in\{x,y\}`$, calculá $S_{uv}$, luego la pendiente y la ordenada, y finalmente los valores ajustados y residuos. Se necesita $S_{xx}>0$. [p. 168](<../Teoría Merged.pdf#page=168>)

```math
\begin{aligned}
S_{uv}&=\sum_i(u_i-\bar u)(v_i-\bar v)=\sum_i u_i v_i-n\bar u\bar v,\\
\hat\beta_1&=\frac{S_{xy}}{S_{xx}},\qquad \hat\beta_0=\bar y-\hat\beta_1\bar x,\\
\hat y_i&=\hat\beta_0+\hat\beta_1 x_i,\qquad \hat e_i=y_i-\hat y_i,\\
\sum_i\hat e_i&=0,\qquad \sum_i x_i\hat e_i=0.
\end{aligned}
```

**Varianza y calidad de ajuste.** Con intercepto, $\mathrm{STC}=\mathrm{SCR}+\mathrm{SCE}$. $R^2$ es la fracción de variabilidad explicada y se calcula si $\mathrm{STC}>0$. El $r$ de Pearson mide asociación lineal y su signo da el sentido. En regresión simple con intercepto, $R^2=r^2$ si $S_{xx},S_{yy}>0$. [p. 169](<../Teoría Merged.pdf#page=169>) · [p. 173](<../Teoría Merged.pdf#page=173>)

```math
\begin{aligned}
\mathrm{STC}&=\sum_i(y_i-\bar y)^2=S_{yy},\qquad \mathrm{SCR}=\sum_i(\hat y_i-\bar y)^2,\\
\mathrm{SCE}&=\sum_i\hat e_i^2=S_{yy}-\frac{S_{xy}^2}{S_{xx}},\qquad \hat\sigma^2=s^2=\frac{\mathrm{SCE}}{n-2},\\
R^2&=1-\frac{\mathrm{SCE}}{\mathrm{STC}},\qquad r=\frac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}.
\end{aligned}
```

### Inferencia en regresión simple

Los estimadores de $\beta_0,\beta_1$ y de la respuesta media son insesgados. Con $n>2$, usá $s=\sqrt{\mathrm{SCE}/(n-2)}$, $\nu=n-2$, $h_\ast=1/n+(x_\ast-\bar x)^2/S_{xx}$ y $\hat y_\ast=\hat\beta_0+\hat\beta_1x_\ast$. El intervalo bilateral se escribe $\text{centro}\pm t_{1-\alpha/2,\nu}\cdot\text{error estándar}$. [p. 174](<../Teoría Merged.pdf#page=174>) · [p. 179](<../Teoría Merged.pdf#page=179>) · [p. 180](<../Teoría Merged.pdf#page=180>)

| Cantidad | Centro | Error estándar |
| --- | --- | --- |
| Pendiente $\beta_1$ | $\hat\beta_1$ | $s/\sqrt{S_{xx}}$ |
| Ordenada $\beta_0$ | $\hat\beta_0$ | $s\sqrt{1/n+\bar x^2/S_{xx}}$ |
| Respuesta media en $x_\ast$ | $\hat y_\ast$ | $s\sqrt{h_\ast}$ |
| Predicción de una nueva $Y$ en $x_\ast$ | $\hat y_\ast$ | $s\sqrt{1+h_\ast}$ |

- **Varianzas.** En la tabla, reemplazá $s$ por $\sigma$ y elevá al cuadrado para recuperar la varianza del estimador o, en la última fila, del error de predicción.
- **Contraste de un coeficiente.** Para $H_0\colon\beta_j=b$, $T=(\hat\beta_j-b)/\mathrm{EE}(\hat\beta_j)\sim t_\nu$ bajo $H_0$, con $\mathrm{EE}$ tomado de la tabla. Rechazá en bilateral si $\lvert T\rvert>t_{1-\alpha/2,\nu}$, y en unilateral si $T>t_{1-\alpha,\nu}$ para $H_a\colon\beta_j>b$ o $T<-t_{1-\alpha,\nu}$ para $H_a\colon\beta_j<b$. [p. 176](<../Teoría Merged.pdf#page=176>) · [p. 177](<../Teoría Merged.pdf#page=177>)

### Regresión múltiple

**Cómo ajustar con $k$ predictores.** En $y=X\beta+\varepsilon$, armá $X$ con filas $(1,x_{i1},\ldots,x_{ik})$. Resolvé las ecuaciones normales $X^TX\hat\beta=X^Ty$. Con rango columna completo, $\hat\beta=(X^TX)^{-1}X^Ty$. Calculá $\hat y=X\hat\beta$ y los residuos para obtener $\mathrm{SCE}$ y $R^2$ con las mismas definiciones. [p. 184](<../Teoría Merged.pdf#page=184>) · [p. 186](<../Teoría Merged.pdf#page=186>)

Con $n>k+1$, la **varianza residual** y el **$R^2$ ajustado** por grados de libertad son

```math
\hat\sigma^2=\frac{\mathrm{SCE}}{n-k-1},\qquad
R^2_{\mathrm{aj}}=1-\frac{\mathrm{SCE}/(n-k-1)}{\mathrm{STC}/(n-1)}
=1-(1-R^2)\frac{n-1}{n-k-1}.
```

La **correlación múltiple** se calcula como $\sqrt{R^2}$. El apunte imprime $(n-k)/(n-k-1)$ como factor de ajuste y escribe $\sqrt{R^2_{\mathrm{aj}}}$ para la correlación múltiple. [p. 187](<../Teoría Merged.pdf#page=187>)
