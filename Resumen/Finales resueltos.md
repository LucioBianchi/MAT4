# Finales resueltos

## Ejercicio 1. Diferenciabilidad

**Enunciado.** Explicar qué significa que una función de dos variables sea diferenciable en un punto y dar ejemplos.

**Solución.**

**Geométricamente**, una función $f(x,y)$ es diferenciable en un punto si, cerca de ese punto, su gráfica puede aproximarse por un plano tangente. La condición que hace precisa esta idea es que **el error de la aproximación, dividido por la distancia al punto, tienda a cero**.

**Formalmente**, sea $f\colon D\subseteq\mathbb R^2\to\mathbb R$ y sea $p=(a,b)$ un punto interior de $D$. Decimos que $f$ es **diferenciable en $p$** si existen dos números $A$ y $B$ tales que

```math
\lim_{(h,k)\to(0,0)}
\frac{\left|f(a+h,b+k)-f(a,b)-Ah-Bk\right|}
{\sqrt{h^2+k^2}}=0.
```

Para leer la fórmula, pensá que pasás de $(a,b)$ a $(a+h,b+k)$. El **cambio real** de la función es $f(a+h,b+k)-f(a,b)$. La **aproximación lineal** de ese cambio es $Ah+Bk$. El numerador mide cuánto se equivoca esa aproximación y el denominador mide cuánto te desplazaste.

Cuando $f$ es diferenciable, los coeficientes son sus derivadas parciales en el punto, $A=f_x(a,b)$ y $B=f_y(a,b)$. Por eso el plano tangente tiene ecuación

```math
z=f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b).
```

### Ejemplo 1. Una función diferenciable

Sea $f(x,y)=x^2+y^2$. Veamos que es diferenciable en $(0,0)$. Allí $f(0,0)=0$ y, como $f_x=2x$ y $f_y=2y$, ambas parciales valen cero. Tomando $A=B=0$, el cociente de la definición queda

```math
\frac{|h^2+k^2|}{\sqrt{h^2+k^2}}
=\sqrt{h^2+k^2}\longrightarrow 0.
```

Por lo tanto, **$f$ es diferenciable en el origen** y su plano tangente allí es $z=0$. La cuenta se recuerda fácilmente. Si la distancia al origen es $r$, la altura es $r^2$, así que el error dividido por la distancia vale $r^2/r=r\to0$.

### Ejemplo 2. Una función continua que no es diferenciable

Sea $g(x,y)=\sqrt{x^2+y^2}$. Es continua en $(0,0)$ porque su valor es exactamente la distancia al origen, que tiende a cero. Para estudiar la diferenciabilidad, alcanza con mirar qué sucede sobre el eje $x$. Como $g(h,0)=\sqrt{h^2}=|h|$, la parcial respecto de $x$ exigiría que existiera

```math
g_x(0,0)=\lim_{h\to0}\frac{|h|}{h}.
```

Por la derecha el cociente vale $1$ y por la izquierda vale $-1$. Entonces esa parcial no existe. Como **toda función diferenciable tiene derivadas parciales en el punto**, concluimos que **$g$ no es diferenciable en el origen**. Geométricamente, su gráfica es un cono con una punta allí.
