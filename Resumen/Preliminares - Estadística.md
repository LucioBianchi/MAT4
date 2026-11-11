# Preliminares - Estadística

## Variable aleatoria

para un espacio muestral S de algún experimento, una variable aleatoria (v.a) es una función que asigna a cada elemento de S un número real. Es decir, si X es una v.a de S, X : S → R

Las variables aleatorias se **clasifican** según su rango (o imagen): variable aleatoria **discreta** o variable aleatoria **continua**

## Esperanza

La esperanza, valor esperado o valor medio de una variable aleatoria X se puede definir informalmente como el promedio ponderado de los valores del rango de la variable

![Pasted image 20261107120810.png](<../Imágenes/Pasted image 20261107120810.png>)

## Varianza

Mientras que la esperanza de una v.a. determina dónde está centrada la distribución de probabil idad, la varianza mide cuán dispersos o “alejados” están los valores de la variable con respecto
a su esperanza

![Pasted image 20261107120841.png](<../Imágenes/Pasted image 20261107120841.png>)

## Estadı́sticos y Estimación puntual

en los problemas de inferencia estadı́stica es poco práctico o imposible analizar la totalidad de las observaciones, es decir, toda la **población**. En ese caso el investigador debe
tomar una parte o subconjunto de la población denominada **muestra** -> muestra aleatoria

## Muestra aleatoria

Se dice que las variables aleatorias X1 , X2 , . . . , Xn forman una muestra aleatoria
1. Las Xi son variables aleatorias independientes.
2. Cada Xi tiene la misma distribución de probabilidad.

Un **estadı́stico** es cualquier cantidad cuyo valor puede ser calculado a partir de datos muestrales (función). Un estadı́stico es una variable
aleatoria.

Una **estimación puntual** de un parámetro θ es un número único que puede ser considerado como un valor sensible de θ. Se obtiene una estimación puntual
seleccionando un estadı́stico apropiado y calculando su valor con los datos muestrales dados. El estadı́stico seleccionado se llama estimador puntual de θ y se lo suele anotar θ̂.

- Media o promedio muestral

    ![Pasted image 20261107121205.png](<../Imágenes/Pasted image 20261107121205.png>)

- Varianza muestral

    ![Pasted image 20261107121214.png](<../Imágenes/Pasted image 20261107121214.png>)

- Desviación estandar muestral

    ![Pasted image 20261107121221.png](<../Imágenes/Pasted image 20261107121221.png>)

Un estimador puntual θ̂ es un **estimador insesgado** de θ si E(θ̂ )= θ con todo valor posible de θ. Si θ̂ no es insesgado, la diferencia E(θ̂) − θ se conoce como
el sesgo de θ̂.

## Intervalos de confianza

na variante a dar un solo número puntual es calcular un intervalo completo de los valores posibles del parámetro estudiado, un intervalo de confianza **(IC)**. Para construir el intervalo de confianza primero debe determinarse **un nivel de confianza**, es decir, el grado de confiabilidad
de que el verdadero valor del parámetro se encuentre en dicho intervalo. Por otro lado el **ancho** del intervalo da información sobre la precisión de la estimación de
intervalo

## Tests de Hipótesis

Una **hipótesis estadı́stica** es una aseveración sobre el valor de uno o varios parámetros de una población. Un ejemplo de una hipótesis es la pretensión de que µ = 1000 es el número de horas promedio de funcionamiento de las componentes electrónicas fabricadas en una empresa. En cualquier problema de prueba de hipótesis siempre existen dos hipótesis contradictorias
que se consideran
- La hipótesis **nula** denotada por H0 , es la pretensión que inicialmente se supone cierta. 
- La hipótesis **alternativa** denotada por Ha , es la aseveración contra dictoria a H0

Una **prueba de hipótesis** es el método de utilizar datos muestrales para decidir si la hipótesis nula debe ser rechazada. El pro cedimiento de prueba consta de:
1. Un **estadı́stico de prueba**, una función de los datos muestrales en la cual se basará la decisión.
2. Una **región de rechazo**, el conjunto de todos los valores del estadı́stico de prueba para los cuales H0 será rechazada

- Un **error de tipo I** consiste en rechazar la hipótesis nula cuando ésta es verdadera. 
- Un **error de tipo II** consiste en no rechazar la hipótesis nula cuando ésta es falsa.

Otras definiciones:
- Nivel de significación
- Prueba de nivel α.
