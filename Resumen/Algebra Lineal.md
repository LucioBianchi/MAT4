# Álgebra Lineal

## Espacios Vectoriales

### Espacio vectorial - definición

Un Espacio Vectorial sobre el cuerpo K es una estructura algebraica (V,+,.) creada a partir de un conjunto no vacı́o V , una operación interna “+” llamada suma y una operación externa “.” llamada producto por escalar
- Estas operaciones son **cerradas** en V y además deben cumplirse **8 axiomas:**
- Para la operación “suma”(“+”):

    ![Pasted image 20261108225301.png](<../Imágenes/Pasted image 20261108225301.png>)

- Para la operación “producto por escalar” (“.”):

    ![Pasted image 20261108225315.png](<../Imágenes/Pasted image 20261108225315.png>)

### Subespacios Vectoriales

Un subespacio S de un espacio vectorial V es cualquier subconjunto (no vacı́o) S de V tal que él mismo es un espacio vectorial. Esto es, un subconjunto S de V que es cerrado bajo las operaciones de suma de vectores y multiplicación por un escalar. Sea V espacio vectorial, y sea S ⊂ V . Entonces S es un subespacio de V si y sólo si se satisfacen las **siguientes condiciones:**

![Pasted image 20261108225432.png](<../Imágenes/Pasted image 20261108225432.png>)

### Base de un espacio vectorial

La idea subyacente es la describir un conjunto infinito como lo es un espacio vectorial a través de un conjunto finito

### Conjunto Generador

Dado un conjunto de vectores S = {v1 , v2 , . . . , vr } del espacio vectorial V , se llama combinación lineal de los vectores de S, a los vectores v de la forma 
v = c1 v1 + c2 v2 + · · · + cr vr , donde los coeficientes c1 , c2 . . . , cr son escalares.
- Si S = {v1 , v2 , . . . , vr } son vectores del espacio vectorial V , entonces el conjunto de todas las combinaciones lineales de v1 , v2 , . . . , vr , denotado gen(S) = ⟨v1 , v2 , . . . , vr ⟩ es un **subespacio de V .**
- Al conjunto de todos los vectores que se obtienen como combinación lineal de los vectores de S se lo denomina el **espacio generado** por S
- Se dice que el conjunto S = {v1 , v2 , . . . , vr } es un **conjunto generador del espacio vectorial** V si y sólo si todo vector de V puede escribirse como combinación lineal de v1 , v2 , . . . , vr .

### Independencia Lineal

conjunto generador “más pequeño” -> ninguno de los vectores de S puede ser combinación lineal de los otros para ası́ asegurarme que no tengo elementos redundantes
- Los vectores v1 , v2 , . . . , vr de un espacio vectorial V se dicen **linealmente dependientes** si existen escalares c1 , c2 , . . . , cp no todos nulos tales que c1 v1 +c2 v2 +· · ·+cr vr = 0
- Los vectores v1 , v2 , . . . , vp de un espacio vectorial V se dicen **linealmente independientes** si la combinación c1 v1 + c2 v2 + · · · + cr vr = 0 implica que todos los ci son nulos.

### Base

Un conjunto de vectores v1 , v2 , . . . , vr forma una base del espacio vectorial
V , si y sólo si:

![Pasted image 20261108225826.png](<../Imágenes/Pasted image 20261108225826.png>)

- Si B = {v1 , ...., vn } es una base de un espacio vectorial V , todo conjunto M = {u1 ....um } de m > n vectores de V es linealmente dependiente
- Todas las bases de un espacio vectorial V (finitamente generado) tienen el mismo número de elementos.
- Si una base de un espacio vectorial V tiene n vectores, se dice que V tiene **dimensión** n.
- Si V es un espacio vectorial de “dimensión n” (n > 0) entonces

    ![Pasted image 20261108225930.png](<../Imágenes/Pasted image 20261108225930.png>)

## Transformaciones Lineales

### Transformación lineal - definición

Una transformación lineal es una aplicación de un espacio vectorial V en otro espacio vectorial W , y se la denota como L : V → W , si satisface:

![Pasted image 20261108225958.png](<../Imágenes/Pasted image 20261108225958.png>)

- La transformación **Identidad** ∀v ∈ V, I : V → V definida por I(v) = v.
- La transformación **Nula** ∀v ∈ V, N : V → V definida por N (v) = 0V.
- Dada una transformación lineal L : V → W , se cumplen las siguientes **propiedades**:

    ![Pasted image 20261108230046.png](<../Imágenes/Pasted image 20261108230046.png>)

### Imagen y Núcleo de una transformación lineal

Sea L : V → W una transformación lineal entre los espacios vectoriales V y W , se definen:
- El **Núcleo** de una transformación lineal L es el conjunto de vectores v ∈ V que son transformados o “enviados” al vector nulo 0w de W . Es decir,

    ![Pasted image 20261108230129.png](<../Imágenes/Pasted image 20261108230129.png>)

- La **Imagen** de la transformación lineal L es el conjunto de vectores w ∈ W que son imagen por L de elementos v ∈ V y se denota como Im(L) ó L(V ).

    ![Pasted image 20261108230136.png](<../Imágenes/Pasted image 20261108230136.png>)

- Si L : V → W es una transformación lineal entre los espacios vectoriales V y W , entonces:

    ![Pasted image 20261108230153.png](<../Imágenes/Pasted image 20261108230153.png>)

- Si L : V → W es una transformación lineal entre los espacios vectoriales V y **W de dimensión finita**, entonces:

    ![Pasted image 20261108230219.png](<../Imágenes/Pasted image 20261108230219.png>)

- Una transformación lineal **inyectiva** conserva la independencia lineal
- Una transformación lineal **sobreyectiva** cubre todo el codominio

### Representación matricial-Matriz asociada

ver [p. 272](<../Teoría Merged.pdf#page=272>) a [p. 274](<../Teoría Merged.pdf#page=274>)
