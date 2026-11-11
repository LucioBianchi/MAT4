# Cálculo Multivariable

## Funciones de dos variables

Una función real f de **dos variables** es una regla que asigna a cada par ordenado de números reales (x, y) un único número real f (x, y).
El **dominio** de f (Dom(f )), que es el subconjunto de **R2**

Se llama **gráfica** de una función f de dos variables al conjunto de todos los puntos del espacio con coordenadas (x, y, z) tales que (x, y) ∈ Dom(f ) y z = f (x, y).

Se llama **curva de nivel k** de una función f de dos variables al conjunto de todos los puntos del dominio de la función con coordenadas (x, y) tales que f (x, y) = k, donde k es una constante que pertenece a la imagen de f.

![Pasted image 20261107141537.png](<../Imágenes/Pasted image 20261107141537.png>)

Se dice que una **función de dos variables f (x, y) tiene lı́mite L** (un número real fijo) cuando (x, y) tiende a (x0 , y0 ), si para todos los puntos (x, y) cercanos al punto (x0 , y0 ), los valores f (x, y) son arbitrariamente próximos al número L. El punto (x, y) podrá acercarse al punto (x0 , y0 ) desde muchas direcciones (infinitas).

![Pasted image 20261107141812.png](<../Imágenes/Pasted image 20261107141812.png>)

Para determinar si una función f (x, y) tiene o no lı́mite uno elige dos o tres caminos que nos lleven hacia el punto (x0 , y0 ), si resulta que los valores obtenidos para ese lı́mite son distintos según el camino elegido **entonces ese lı́mite NO existe**, y por tanto se tiene un criterio para determinar la no existencia del lı́mite.

## Existencia de un límite

- Revisar Teorema 1.9 del apunte [p. 127](<../Teoría Merged.pdf#page=127>)
- Revisar también las propiedades
- Teorema del Encaje

## Coordenadas Polares

relación entre las coordenadas polares y las coordenadas cartesianas. Pueden servirnos para calcular lı́mites.

![Pasted image 20261107142034.png](<../Imágenes/Pasted image 20261107142034.png>)

## Continuidad

La **continuidad** se generaliza a funciones de varias variables. Para funciones de dos variables, el concepto está basado en la noción intuitiva de una función cuya gráfica es una **superficie sin huecos ni rupturas**.

- Buscar definición 1.13 [p. 132](<../Teoría Merged.pdf#page=132>) para la definición formal

    ![Pasted image 20261107142155.png](<../Imágenes/Pasted image 20261107142155.png>)

- Teorema 1.14: es relevante para entender que otras funciones son continuas dado una (posible V/F). Mismo con Teorema 1.15 (función compuesta)

## Derivadas Parciales

Si F1 (x) = f (x, b) tiene derivada en a, entonces a esta derivada se la llama derivada parcial (a,b) de f con respecto a x en (a, b), y se denota como:

![Pasted image 20261107142527.png](<../Imágenes/Pasted image 20261107142527.png>)

Si f (x, y) es una función de dos variables, sus **derivadas parciales respecto de x y de y** son las funciones definidas por: (si los límites existen)

![Pasted image 20261107142559.png](<../Imágenes/Pasted image 20261107142559.png>)

## Diferenciabilidad para funciones de dos variables

![Pasted image 20261107142826.png](<../Imágenes/Pasted image 20261107142826.png>)

![Pasted image 20261107142837.png](<../Imágenes/Pasted image 20261107142837.png>)

Si f (x, y) **es diferenciable en (x0 , y0)**, entonces f **es continua** en (x0 , y0). En general resulta más útilizar la **contrarrecı́proca** de la afirmación anterior: si NO es continua entonces NO es diferenciable

## Condición suficiente para la diferenciabilidad

![Pasted image 20261107143004.png](<../Imágenes/Pasted image 20261107143004.png>)

**NO alcanza** con que existan las derivadas parciales de f en el punto dado para que sea diferenciable. El concepto de **diferenciabilidad** es “**más fuerte**” que el de **derivabilidad**.
- Revisar las propiedades 2.10 [p. 141](<../Teoría Merged.pdf#page=141>)

## Plano Tangente

![Pasted image 20261107143125.png](<../Imágenes/Pasted image 20261107143125.png>)

## Linealización

Se denomina linealización de f en el punto P0 = (x0 , y0 ), o también **polinomio de Taylor de primer orden alrededor de P0**, a la siguiente función de dos variables:

![Pasted image 20261107143212.png](<../Imágenes/Pasted image 20261107143212.png>)

Podemos usar la función linealización para calcular **la aproximación lineal** de f en P0

## Vector Gradiente

El vector gradiente de una función de dos variables f (x, y) es el vector cuyas componentes son las derivadas parciales de la función f , se lo indica ∇f 

![Pasted image 20261107143327.png](<../Imágenes/Pasted image 20261107143327.png>)

## Derivada Direccional

Sea f : U ⊂ R2 → R la derivada direccional de f en x en la dirección del vector unitario  ⃗v = (v1 , v2 ) está dada por:

![Pasted image 20261107143405.png](<../Imágenes/Pasted image 20261107143405.png>)

- Revisar Teorema 2.17 [p. 146](<../Teoría Merged.pdf#page=146>)

## Dirección de máximo crecimiento

revisar apunte y Teorema 2,19 [p. 147](<../Teoría Merged.pdf#page=147>)

## Extremos de funciones de dos variables

máximos y mínimos locales, además de punto crítico descriptos en [p. 148](<../Teoría Merged.pdf#page=148>) y [p. 149](<../Teoría Merged.pdf#page=149>). Todo **extremo local es un punto crı́tico** pero **no todo punto crı́tico es un extremo.**

## Otras deficiniones

- Teorema de Clairaut: [p. 150](<../Teoría Merged.pdf#page=150>)
- Criterio de las derivadas segundas: [p. 150](<../Teoría Merged.pdf#page=150>)

## Descenso del Gradiente

método numérico de optimización de funciones conocido como descenso del gradiente que nos permitira minimizar una función f (x) aproximando de forma iterativa lo mejor posible la solucion analitica verdadera

![Pasted image 20261107143944.png](<../Imágenes/Pasted image 20261107143944.png>)
