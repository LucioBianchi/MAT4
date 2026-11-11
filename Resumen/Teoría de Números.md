# Teoría de Números

## Números enteros

- naturales, cero y los enteros negativos
- El conjunto de los enteros se designa por Z.

### Operaciones con números enteros

### Suma

- Propiedad asociativa
- Propiedad conmutativa
- Elemento neutro: 0
- Ley de Monotonı́a de la suma: Dados tres números enteros a, b y c,vale que si a ≤ b entonces a + c ≤ b + c.
### Resta

la resta de dos enteros a − b se realiza sumando el opuesto del entero que quiero restar,
es decir: a + (−b)
Multiplicación:
- Propiedad asociativa
- Propiedad conmutativa
- Elemento neutro: 1
- Ley de Monotonı́a del producto: Dados números enteros a, b,vale que si a ≤ b entonces a.c ≤ b.c si c es positivo y a.c ≥ b.c si c es un número negativo .
### Propiedad distributiva

a(b + c) = ab + ac

### Divisibilidad en Z

a = b.c -> propiedades básicas:
    • a|a
    • 1|a
    • a|0
    • a|b entonces a| − b, −a|b y −a| − b
    • a|b entonces a|bc
    • a|b y b|c entonces a|c
    • a|b y a|c entonces a|b + c

### Algoritmo de la División

Dados a, b ∈ Z con b != 0, existen y son únicos c (cociente) y r (resto) enteros tales que:

![Pasted image 20261107173225.png](<../Imágenes/Pasted image 20261107173225.png>)

### Enteros Primos

Un número entero p ̸= 1 se dice primo si sus únicos divisores son los triviales (ésto es el propio número, su opuesto, 1 y −1). Caso contrario se dice que el número es **compuesto**

### Criba de Eratóstenes

es un método algorı́tmico para encontrar y /o enumerar los primos (positivos) menores que un natural fijo dado.
- Ver la [p. 219](<../Teoría Merged.pdf#page=219>) con la explicación

### Teorema Fundamental de la Aritmética

todo número entero distinto de 0, 1, −1 es producto finito de números primos y esa fac torización es única salvo el orden.

### Máximo Común Divisor (MCD)

Dados a, b ∈ Z no simultáneamente nulos, existe un único entero d > 0 que satisface:

![Pasted image 20261107175055.png](<../Imágenes/Pasted image 20261107175055.png>)

Este entero d es el denominado **máximo común divisor** entre a y b y se lo denota (a, b) ó m.c.d(a, b)

### Algoritmo de Euclides

método antiguo y eficiente para calcular el mcd.
- Ver la [p. 222](<../Teoría Merged.pdf#page=222>) con la explicación

### Identidad de Bézout

Dados a, b ∈ Z y d su m.c.d, existen enteros m y n tales que **d = ma + nb**

Si (a, b) = 1 se dice que **a y b son coprimos**

Sea d el máximo común divisor entre los enteros a y b, entonces existen A y B números enteros tales que a:

![Pasted image 20261107175307.png](<../Imágenes/Pasted image 20261107175307.png>)

### Mı́nimo Común Múltiplo

Dados a, b ∈ Z, existe un único entero m que satisface:

![Pasted image 20261107175334.png](<../Imágenes/Pasted image 20261107175334.png>)

Este entero m se denomina **mı́nimo común múltiplo** entre a y b y se lo denota [a, b] ó mcm[a, b]

## Números Reales

### Números Racionales

Un número racional es todo número que puede representarse como el cociente de dos números entero. Estrictamente, un número racional es el conjunto de todas las fracciones equivalentes a
una dada

### Artimética de los Números Racionales

- Equivalencia entre fracciones:

    ![Pasted image 20261107175828.png](<../Imágenes/Pasted image 20261107175828.png>)

- Orden de los números racionales:

![Pasted image 20261107175844.png](<../Imágenes/Pasted image 20261107175844.png>)

- Operaciones entre Números Racionales
    - **Suma**:

        ![Pasted image 20261107175854.png](<../Imágenes/Pasted image 20261107175854.png>)

        Concluimos que la suma **es cerrada, asociativa y conmutativa.**
        El elemento neutro es el 0
    - **Resta**: El inverso aditivo u opuesto existe y está dado por:

        ![Pasted image 20261107180001.png](<../Imágenes/Pasted image 20261107180001.png>)

    - **Multiplicación**:

        ![Pasted image 20261107180013.png](<../Imágenes/Pasted image 20261107180013.png>)

        La multiplicación de racionales **es cerrada, asociativa y conmutativa.**
        El elemento neutro es el 1
    - **División**:

        ![Pasted image 20261107180109.png](<../Imágenes/Pasted image 20261107180109.png>)

        Se define la división o cociente de dos racionales r entre s distinto de 0, al productode r por el inverso de s

### Densidad de los racionales

para cualquier par de números racionales existe otro número racional situado entre ellos

### Números Irracionales

Un número irracional es un número que no puede ser expresado
como cociente de dos enteros, es decir que no puede ser una fracción m
n donde m y n sean enteros

### Propiedades de los iraccionales

- La suma y la diferencia de un número racional y de un número irracional es un número irracional
- El producto de un racional diferente de cero por un irracional es un número irracional
- El cociente entre un racional no nulo y un irracional, es un número irracional
- El inverso de un número irracional es número irracional
- La suma y el producto de irracionales no son operaciones cerradas.

### Números Complejos - Forma binómica

Dado un número complejo z = a + ib, se definen la parte real y la parte imaginaria de z como (a y b ∈ R ):

![Pasted image 20261108222651.png](<../Imágenes/Pasted image 20261108222651.png>)

- Dos números complejos son iguales si lo son las partes reales e imaginarias espectivamente.

Operaciones con números complejos:
- **Suma**: se suma parte real con real e imaginaria con imaginaria. Es cerrada, asociativa y conmutativa. El neutro es 0 = 0 + i0
- Dado un número complejo z = a + ib se define el **opuesto** de z y se lo denota como −z al **complejo −z = −a − ib.**
- **Resta**: z1 = a1 +ib1 y z2 = a2 +ib2. Es decir, no es más que sumarle a z1 el opuesto de z2.
- **Producto**: Dados dos números complejos z1 = a1 + ib1 y z2 = a2 + ib2 , se define el producto de estos dos números como:

    ![Pasted image 20261108223006.png](<../Imágenes/Pasted image 20261108223006.png>)

    - Es cerrado, asociativo y conmutativo. El netruo es 1 = 1 + i0
- **Inverso:** Dado el número complejo z = a + ib ̸= 0 + i0, se define el inverso de z y se lo denota como z −1 al siguiente número:

    ![Pasted image 20261108223114.png](<../Imágenes/Pasted image 20261108223114.png>)

- **Cociente**: Dados dos números complejos:

    ![Pasted image 20261108223223.png](<../Imágenes/Pasted image 20261108223223.png>)

    ![Pasted image 20261108223133.png](<../Imágenes/Pasted image 20261108223133.png>)

-  **Potencia**: siendo m = 4q + r; 0 ≤ r < 4:

     ![Pasted image 20261108223251.png](<../Imágenes/Pasted image 20261108223251.png>)

- **Representación en par ordenado**: Un número complejo z serı́a un par ordenado (a, b) donde a es la parte real y b la parte imaginaria de mi complejo.
    - **Módulo y Argumento**: De la representación en el plano complejo de un número z se puede ver que hay asociado a cada número complejo un número real que es su distancia al origen y llamaremos módulo del complejo y al que denotaremos como |z|, y un ángulo θ, que es el que forma el segmento de recta |z| con el eje real positivo, al que llamaremos argumento de z

        ![Pasted image 20261108223449.png](<../Imágenes/Pasted image 20261108223449.png>)

        ![Pasted image 20261108223454.png](<../Imágenes/Pasted image 20261108223454.png>)

- **Forma Trigonométrica:**

    ![Pasted image 20261108223528.png](<../Imágenes/Pasted image 20261108223528.png>)

- **Forma Exponencial:** usando la fórmula de Euler

    ![Pasted image 20261108223545.png](<../Imágenes/Pasted image 20261108223545.png>)

    ![Pasted image 20261108223554.png](<../Imágenes/Pasted image 20261108223554.png>)

- **Forma Polar:**

    ![Pasted image 20261108223603.png](<../Imágenes/Pasted image 20261108223603.png>)

### Operaciones en forma exponencial

- Producto y cociente de complejos en forma exponencial: ver [p. 244](<../Teoría Merged.pdf#page=244>)
- Potencias de un número Complejo: ver [p. 245](<../Teoría Merged.pdf#page=245>)
- Raı́ces n-ésimas de un complejo: ver [p. 246](<../Teoría Merged.pdf#page=246>)
