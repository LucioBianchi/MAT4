# Preliminares - Sistemas de Ecuaciones

Ax = b
A siendo la matriz de los coeficientes
x siendo la matriz de las incógnitas
b siendo la matriz del término independiente

A|b es la matriz ampliada: A + b en la última columna

Podemos resolver un sistema de ecuaciones
llevándolo a su forma matricial y realizando operaciones elementale

El sistema: e1(A).x = e1(b) tiene las mismas soluciones que A.x=b, es decir, son sistemas equivalentes.

El método de aplicar operaciones elementales a la matriz ampliada (𝐴|𝑏), hasta llegar a (𝐴𝑅 |𝑏∗ ) se conoce con el nombre de **Método de Gauss – Jordan**:
    1) Llevamos el sistema 𝑨𝑿 = 𝒃 a su forma matricial, escribiendo la matriz ampliada (𝐴|𝑏)
    2) Hacemos operaciones elementales por filas en la matriz hasta llegar a (𝐴𝑅 |𝑏∗ ) .
    3) A partir de la última matriz recuperamos las ecuaciones haciendo el producto : 𝐴𝑅 . 𝑋 = 𝑏 ∗
    4) A partir de las nuevas ecuaciones tenemos un sistema equivalente con el original y encontramos la o las soluciones o concluimos que no las tiene

## Teorema (Rouché, Frobenius)

permite establecer comparando el rango de la matriz de coeficientes con el de la matriz ampliada si el sistema es compatible o  ncompatible.

## Sistemas homogéneos de ecuaciones lineales

Un sistema de ecuaciones lineales es homogéneo si todos los términos
independientes son ceros. Su notación matricial es 𝐴𝑋 = 𝑂 donde O indica una matriz columna nula. **Todo sistema homogéneo es compatible**: la solución trivial es aquella en la que se reemplazan todas las incógnitas por ceros

## Determinante de una matriz

El determinante de una matriz es un número real que se asigna SOLO A MATRICES
CUADRADAS.

Propiedad 1) det(A) = det (AT)
Propiedad 2) 𝐝𝐞𝐭(𝑭𝒊 (𝒄)(𝑨)) = 𝒄. 𝐝𝐞𝐭(𝑨)
Propiedad 3) Si una fila (respectivamente una columna) de A tiene todos sus coeficientes iguales a 0 entonces det(A) = 0.
Propiedad 4) Sean 𝐴 y 𝐵 matrices de ℝ𝑛𝑥𝑛 entonces det( A.B)  det A.det B
Propiedad 5) Para la matriz identidad 𝐼𝑛 , det(𝐼𝑛 ) = 1, cualquiera sea n.
Propiedad 6) 𝐝𝐞𝐭((𝑭𝒊 ← 𝑭𝒊 + 𝒄𝑭𝒌 )(𝑨)) = 𝐝𝐞𝐭(𝑨)
Propiedad 7) 𝐝𝐞𝐭((𝑭𝒊 ↔ 𝑭𝒌 )(𝑨)) = −𝐝𝐞𝐭(𝑨)
Propiedad 8) Condición necesaria y suficiente para la existencia de la inversa: Sea 𝐴 ∈ ℝ𝑛𝑥𝑛 , A tiene inversa si y sólo si det(𝐴) ≠ 0.
Propiedad 9) Si la matriz 𝐴 tiene inversa entonces det(𝐴−1 ) = det(𝐴)
Propiedad 10) Dado un sistema de n ecuaciones con n incógnitas 𝐴𝑋 = 𝑏, tiene solución única si y sólo si 𝐴 tiene inversa.
