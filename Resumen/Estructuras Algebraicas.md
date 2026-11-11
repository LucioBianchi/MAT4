# Estructuras Algebraicas

## Morfismos de grupos

### Morfismo de grupos

Dados dos grupos (G1 , ∗) y (G2 , ⊗) se dirá que una función f : G1 → G2 es un morfismo de grupos si y sólo si “respeta” las operaciones, en la siguiente forma:

![Pasted image 20261108231040.png](<../Imágenes/Pasted image 20261108231040.png>)

- Un morfismo que es además inyectivo recibe el nombre de **monomorfismo**.
- Un morfismo sobreyectivo se denomina **epimorfismo**,
- Y si es biyectivo, **isomorfismo**
- Sean los grupos (G1 , ∗) y (G2 , ⊗) y f : G1 → G2 un morfimos entre ellos, **entonces f (e1 ) = e2** (siendo e1 y e2 los neutros respectivos a cada grupo

    ![Pasted image 20261108231152.png](<../Imágenes/Pasted image 20261108231152.png>)

- Sean los grupos (G1 , ∗) y (G2 , ⊗) y f : G1 → G2 un morfimos entre ellos.
    - Se denomina **núcleo del morfismo** f al conjunto N u(f ) = {a ∈ G1 : f (a) = e2 }
    - Se denomina **imagen del morfismo** f al conjunto Im(f ) = {b ∈ G2 : ∃a ∈ G1 , f (a) = b}
- Sean los grupos (G1 , ∗) y (G2 , ⊗). Si f : G1 → G2 un morfismo de grupos entonces es Nu(f ) e Im(f ) son **subgrupos de G1 y G2** respectivamente

## Estructuras Algebraicas

### Estructura Algebraica - definición

es un conjunto no vacı́o dotado con una o más operaciones. Estas operaciones están definidas en el producto cartesiano (pueden ser n-arias aunque aquı́ vamos a concentrarnos en operaciones unarias y binarias) y serán cerradas.
- **Dependiendo de las propiedades** que tengan estas operaciones la estructura recibirá un **nombre diferente**.
- Dado un conjunto no vacı́o A y una operación ∗ sobre A, si ∗ : A × A → A se llamará **operación binaria.**
    - ∗ es **conmutativa** si, para todo a y b en A, resulta 
        a ∗ b = b ∗ a
    -  ∗ es **asociativa** si, cualesquiera sean a, b y c en A, resulta 
        a ∗ (b ∗ c) = (a ∗ b) ∗ c
    - (A, ∗) tiene elemento **neutro** si existe en A un elemento e tal que para todo a en A valga que a ∗ e = e ∗ a = a.
    - (A, ∗) tiene un elemento neutro e, se dirá que un elemento a de A tiene **inverso** si existe a′ en A tal que a ∗ a′ = a′ ∗ a = e.

### Propiedades de las operaciones (binarias)

ver [p. 280](<../Teoría Merged.pdf#page=280>)

### Nombres de una estructura algebraica

- Se dirá que (A, ∗) tiene estructura de **grupoide** si la operación ∗ es una operación binaria.
- Se dirá que (A, ∗) tiene estructura de **semigrupo** si ∗ es asociativa. Si además ∗ es con mutativa se dirá un **semigrupo conmutativo.**
- Se dirá que (A, ∗) tiene estructura de **monoide** si ∗ es asociativa y existe en A elemento neutro para ∗ . Será** monoide conmutativo** si ∗ es además conmutativa.
- Se dirá que (A, ∗) tiene estructura de **grupo** si ∗ es asociativa, existe en A elemento neutro para ∗ y cada elemento de A tiene inverso. Si ∗ es además conmutativa se llamará **grupo conmutativo (o Abeliano)**
- Si tengo dos operaciones binarias, que en general se llaman suma y producto, la terna ordenada (A, +, .) tiene estructura de **anillo** si (A, +) es un grupo conmutativo, el producto es asociativo y se satisfacen

    ![Pasted image 20261108231738.png](<../Imágenes/Pasted image 20261108231738.png>)

    Si el producto es conmutativo la estructura se llama anillo conmutativo.

### Grupos

Es común usar una **notación especial** cuando trabajamos con grupos. En lugar ∗ se use simplemente ·

![Pasted image 20261108232831.png](<../Imágenes/Pasted image 20261108232831.png>)

![Pasted image 20261108232847.png](<../Imágenes/Pasted image 20261108232847.png>)

- Algunas **propiedades**:
    - El elemento neutro es único
    - Todo elemento tiene un único inverso
    - Valen las propiedades cancelativas

    ![Pasted image 20261108233135.png](<../Imágenes/Pasted image 20261108233135.png>)

    ![Pasted image 20261108233143.png](<../Imágenes/Pasted image 20261108233143.png>)

    - Si (G1 , ∗1 ), (G2 , ∗2 ), ......, (Gm , ∗m ) son grupos, entonces G = G1 ×G2 ×.....×Gm es un grupo con la operación ∗ definida por:

        ![Pasted image 20261108233202.png](<../Imágenes/Pasted image 20261108233202.png>)

Un grupo G se dice que es **cı́clico** si existe a ∈ G tal que para todo elemento b ∈ G existe un entero k tal que b = ak . En este caso decimos que a es un **generador** de G y escribimos G =< a >. **Todo grupo cı́clico es abeliano**

Sea G un grupo y a un elemento de G, diremos que a es de orden finito si existe un k natural tal que ak = e. En ese caso, definimos el **orden de a** por o(a) = mink ∈ N : ak = e

### Grupos cı́clicos finitos

Si G es un grupo cı́clico de orden m, entonces:

![Pasted image 20261108233314.png](<../Imágenes/Pasted image 20261108233314.png>)

### Subgrupos

Dado un grupo (G, ∗) y dado H ⊂ G, si (H, ∗) constituye en sı́ mismo un grupo se dice que es un subgrupo de G.
- Dado un grupo (G, ∗), un subconjunto H ⊂ G resultará un subgrupo de G si y sólo si:

    ![Pasted image 20261108233354.png](<../Imágenes/Pasted image 20261108233354.png>)

- Si (G, ∗), es un **grupo cı́clico** y (H, ∗) es un **subgrupo** de (G, ∗),**entonces** (H, ∗) es **cı́clico**.

## Aritmética modular

La **clase de congruencia** módulo m de un número x será el conjunto

![Pasted image 20261108233504.png](<../Imágenes/Pasted image 20261108233504.png>)

![Pasted image 20261108233527.png](<../Imágenes/Pasted image 20261108233527.png>)

Sea m ∈ N ,Zm = Zm = Z/ ≡m , el conjunto cociente, tiene **m clases de equivalencias.**

Operaciones en Zm:
- **Suma**:

    ![Pasted image 20261108233618.png](<../Imágenes/Pasted image 20261108233618.png>)

    - Asociatividad
    - Conmutatividad
    - Existencia del neutro
    - Todo elemento tiene opuesto
- **Producto**:

    ![Pasted image 20261108233651.png](<../Imágenes/Pasted image 20261108233651.png>)

    - Asociatividad
    - Conmutatividad
    - Existencia del neutro
    - El producto se distribuye en la suma
- **Tablas de operaciones:**

    ![Pasted image 20261108233748.png](<../Imágenes/Pasted image 20261108233748.png>)

    ![Pasted image 20261108233753.png](<../Imágenes/Pasted image 20261108233753.png>)

    ![Pasted image 20261108233759.png](<../Imágenes/Pasted image 20261108233759.png>)

### Elementos invertibles

    ![Pasted image 20261108233840.png](<../Imágenes/Pasted image 20261108233840.png>)

    ![Pasted image 20261108233847.png](<../Imágenes/Pasted image 20261108233847.png>)

    ![Pasted image 20261108233900.png](<../Imágenes/Pasted image 20261108233900.png>)

- Si m ∈ Z es primo, Zm es un cuerpo
- Dado a ∈ Zm , a es invertible si y sólo si a NO es divisor de 0

    ![Pasted image 20261108233939.png](<../Imágenes/Pasted image 20261108233939.png>)

    ![Pasted image 20261108233959.png](<../Imágenes/Pasted image 20261108233959.png>)

- **Teorema de Euler:**

    ![Pasted image 20261108234023.png](<../Imágenes/Pasted image 20261108234023.png>)
