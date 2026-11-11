# Relaciones entre conjuntos

## Relación binaria

Dados dos conjuntos no vacı́os A y B, una relación binaria definida entre los mismos es
un subconjunto del **producto cartesiano A × B**, caracterizado por alguna propiedad común a sus
elementos

![Pasted image 20261107170532.png](<../Imágenes/Pasted image 20261107170532.png>)

## Dominio e Imagen de una Relación

- Se llama **dominio** de R al conjunto de elementos x de A tales que (x, y) ∈ R
- Se llama **imagen** de R al conjunto de elementos y de B tales que (x, y) ∈ R

## Relación Inversa

Sea R una relación de A en B. Se llama relación inversa de R al subconjunto de B × A
definido por:

![Pasted image 20261107170629.png](<../Imágenes/Pasted image 20261107170629.png>)

## Composición

Dadas las relaciones R en A × B y S en B × C se puede construir la relación composición

![Pasted image 20261107170643.png](<../Imágenes/Pasted image 20261107170643.png>)

## Propiedades

    • **Reflexividad**: R será reflexiva si para todo x ∈ A vale que xRx
    • **Simetrı́a**: R será simétrica si para todo x, y en A vale que xRy implica yRx
    • **Antisimetrı́a**: R será antisimétrica si para todo x, y en A vale que xRy e yRx implican que x = y
    • **Transitividad**: R será transitiva si para todo x, y, z en A vale que xRy e yRz implican que xRz

## Relaciones de Orden

- Una relación binaria R definida sobre un conjunto A es un **preorden** en A si es reflexiva y transitiva. 
- Y es una **relación de orden** (ó un orden sobre A) si es reflexiva, antisimétrica y transitiva.

Dado un conjunto ordenado (A, R) se dice que dos elementos a, b del conjunto son **comparables** si se verifica que aRb ó bRa, en caso contrario se dice que son **incomparables**.
Si todos los elementos de A son comparables dos a dos entonces se dice que A está **totalmente ordenado** y que R es un orden total en A. Si existen elementos incomparables se dirá que R es un **orden parcial** en A.

## Orden producto y producto lexicográfico

ver [p. 199](<../Teoría Merged.pdf#page=199>)

## Conjuntos Ordenados

Un conjunto A junto con un orden (parcial/total) R es un conjunto ordenado. (conjunto parcialmente/totalmente ordenado).

## Diagramas de Hasse

![Pasted image 20261107171019.png](<../Imágenes/Pasted image 20261107171019.png>)

## Relaciones de Equivalencia

Diremos que una relación R definida sobre un conjunto A reflexiva, simétrica y transitiva es una relación de equivalencia (ó que es un equivalencia en A)

## Clases de Equivalencia, Conjunto Cociente y Particiones

ver [p. 202](<../Teoría Merged.pdf#page=202>) a [p. 205](<../Teoría Merged.pdf#page=205>)

## Relación de Congruencia

Dados los enteros a, b y m, se dice que a es congruente con b módulo m y se escribe a ≡ b (mod m) (ó a ≡m b ó a ≡ b (m) ) si y sólo si m|a − b, es decir, existe k ∈ Z tal que a − b = k.m
- La **relación de congruencia** módulo m es una relación de **equivalencia**
