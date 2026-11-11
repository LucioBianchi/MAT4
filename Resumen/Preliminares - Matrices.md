# Preliminares - Matrices

## Tipos de matrices

- Matriz nula
- Matriz diagonal
- Matriz identidad
- Matriz triangular superior o inferior
- Matriz escalonada y reducida por filas

## Igualdad

## Suma

- Asociativa: A + (B + C) = (A + B) + C
- Existencia de elemento nuevo: A + 0mxn = A
- Existencia de opuesto: -A
- Conmutatividad

La suma es un Grupo Conmutativo

## Producto por un escalar

## Producto de matrices

- Dadas dos matrices 𝐴 ∈ ℝ𝑚𝑥𝑛 y 𝐵 ∈ ℝ𝑛𝑥𝑡
- Deben coincidir el número de columnas de la primer matriz con el número de filas de la segunda
- Asociativo
- Existrencia de elemento netruo -> Matriz identidad (si es cuadrada). Si no es cuadrada tiene neutro a la derecha y neutro a la izquierda
- Distributiva
- NO se cumple conmutativa
- La existencia de inversa NO ES una propiedad general de las matrices:
    - Si una matriz no es cuadrada no posee inversa.
    - Algunas cuadradas tienen inversa y otras no

## Matriz inversa

- Sea 𝐴 ∈ ℝ𝑛𝑥𝑛 , 𝐴 tiene inversa (se dice también que es invertible o no singular) si existe una matriz 𝐵 ∈ ℝ𝑛𝑥𝑛 tal que: 𝐴. 𝐵 = 𝐼 y 𝐵. 𝐴 =
- esta matriz se nota 𝑨−𝟏 .

## Transposición de matrices

- Intercambia las filas por las columnas de una misma matriz
- Operación unaria
- Si A es mxn, su traspuesta AT es nxm y si llamamos 𝑎 ∗ 𝑖𝑗 a sus elementos, éstos son:
  1 ) ( A T)T = A
  2) ( A + B )T= A T + B T
  3) Sea 𝑘 ∈ ℝ entonces (k. A )T = k. A T
  4) Si 𝐴 𝑦 𝐵 ∈ ℝ𝑛𝑥𝑛 , entonces ( A . B )T = B T. A T

## Matriz escalonada y reducida por filas

- Debe cumplir: 
     - El primer número distinto de cero de cada fila es 1, ese coeficiente se llama coeficiente principal.
    - Si el número de ceros que precede al primer coeficiente no nulo va aumentando en las filas sucesivas.
    - En el resto de la columna donde hay coeficiente principal los elementos son 0.
    - si hay filas de 0 están al final.
- Existen 3 tipos de operaciones elementales sobre las filas de una matriz que permiten llevar cualquier matriz 𝐴 ∈ ℝ𝑚𝑥𝑛 a una matriz equivalente reducida y escalonada por filas:

    ![Pasted image 20261031164205.png](<../Imágenes/Pasted image 20261031164205.png>)

- A𝑹 que es la matriz escalonada y reducida por filas equivalente con 𝑨, esto se escribe 𝑨 ≈𝒇 𝑨𝑹 o simplemente 𝑨 ≈ 𝑨𝑹

## Rango de una matriz

- Se llama rango de una matriz A, indicado con r ( A) , al número de filas no nulas de la escalonada y reducida por filas 𝐴𝑅 equivalente con A.

## Cálculo de la inversa de una matriz

El procedimiento que seguiremos es: dada una matriz 𝐴 ∈ ℝ𝑛𝑥𝑛 , construimos un cuadro con la matriz dada y la matriz Identidad a la derecha, luego realizaremos operaciones elementales para hallar la escalonada y reducida por filas, 𝐴𝑅 , equivalente con A. Las operaciones elementales se hacen sobre 𝐴 y sobre la identidad, como si fuera una matriz de nx2n. Si al llegar a 𝐴𝑅 nos quedó la Identidad entonces la matriz identidad que transformamos es la inversa de 𝐴; de lo contrario, no tiene **inversa**.
