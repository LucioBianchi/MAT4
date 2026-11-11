# Regresión Lineal

Existen distintos tipos de regresión como la simple, múltiple y la logı́stica (utilizadas según la naturaleza de las variables en cuestión) **enfocaremos** inicialmente nuestro estudio en la **regresión lineal simple** y luego en la **regresión lineal múltiple**

## Regresión Lineal Simple

Para  cuenta de la diferencia entre el valor observado y el dato esperado, se creó una cantidad llamada término de **error aleatorio o desviación aleatoria** ei . De esta forma conseguimos la denominada **ecuación de modelo:**
- Existen parámetros β0 , β1 y σ 2 de tal suerte que con cualquier valor fijo de la variable independiente x, la variable dependiente está relacionada con x por medio de la ecuación de modelo

    ![Pasted image 20261107153347.png](<../Imágenes/Pasted image 20261107153347.png>)

- La cantidad e en la ecuación de modelo es una variable aleatoria, que se supone está normalmente distribuida con E(e) = 0 y V (e) = σ 2

## Método de mı́nimos cuadrado

identificar cuál recta quedaba más cerca de los datos, por lo que utilizamos una noción de distancia entre cada punto y la recta estimada. Tal es ası́ que el método de mı́nimos cuadrados determina que la recta de mejor ajuste es aquella tal que las distancias verticales de los puntos observados hasta la recta sean las mı́nimas posibles
- Para ver la definición buscar [p. 165](<../Teoría Merged.pdf#page=165>)

![Pasted image 20261107153747.png](<../Imágenes/Pasted image 20261107153747.png>)

![Pasted image 20261107153838.png](<../Imágenes/Pasted image 20261107153838.png>)

![Pasted image 20261107153844.png](<../Imágenes/Pasted image 20261107153844.png>)

## Estimación de σ2

El parámetro σ2 determina la cantidad de variabilidad en el modelo de regresión. Un valorgrande de σ2 conducirá a (xi , yi ) observados que están bastante dispersos en torno a la lı́nea de regresión verdadera.

Las desviaciones verticales entre los valores observados y valores ajustados recibirán el nombre de **residuos:**

![Pasted image 20261107153957.png](<../Imágenes/Pasted image 20261107153957.png>)

La **suma de cuadrados de error** o residuales denotada por **SCE**, es:

![Pasted image 20261107154012.png](<../Imágenes/Pasted image 20261107154012.png>)

Luego, el **estimador insesgado de σ2** es:

![Pasted image 20261107154045.png](<../Imágenes/Pasted image 20261107154045.png>)

Otra forma de calcular SCE (más sencilla):

![Pasted image 20261107154111.png](<../Imágenes/Pasted image 20261107154111.png>)

## Coeficiente de determinación

nos indicará cúan bien se ajustó la recta a los datos **observados**. Tomaremos las siguientes 3 cantidades:
- Suma total de cuadrados

    ![Pasted image 20261107154219.png](<../Imágenes/Pasted image 20261107154219.png>)

- Suma de cuadrados de error

    ![Pasted image 20261107154229.png](<../Imágenes/Pasted image 20261107154229.png>)

- Suma de cuadrados debido a la regresión

    ![Pasted image 20261107154235.png](<../Imágenes/Pasted image 20261107154235.png>)

El coeficiente de determinación, **denotado por R2** , está dado por:

![Pasted image 20261107154308.png](<../Imágenes/Pasted image 20261107154308.png>)

## Coeficiente de correlación lineal

El coeficiente de correlación es la medida que podemos usar para describir qué tan fuerte es la relación lineal entre dos variables x e y.

![Pasted image 20261107154359.png](<../Imágenes/Pasted image 20261107154359.png>)

El signo de **r indica la dirección de la relación entre las dos variables** x e y.

## Inferencias estadı́sticas

propiedades sobre los estimadores β̂0 y β̂1:
- Revisar propiedades y teoremas de [p. 174](<../Teoría Merged.pdf#page=174>)
- Intervalos de confianza y test de hipótesis para β1 y β2 en [p. 175](<../Teoría Merged.pdf#page=175>) a [p. 180](<../Teoría Merged.pdf#page=180>)

![Pasted image 20261107154647.png](<../Imágenes/Pasted image 20261107154647.png>)

![Pasted image 20261107154702.png](<../Imágenes/Pasted image 20261107154702.png>)

## Regresión Lineal Múltiple

La utilización de más de una variable independiente para estimar la variable dependiente intentando, de esta manera, **aumentar la precisión de la estimación** se conoce como análisis de
regresión múltiple.

![Pasted image 20261107154759.png](<../Imágenes/Pasted image 20261107154759.png>)

Los coeficientes β0 , . . . , βk se estimarán de manera similar que la regresión lineal simple, por el método de mı́nimos cuadrados buscando minimizar una función de error:

![Pasted image 20261107154829.png](<../Imágenes/Pasted image 20261107154829.png>)

Por desarollo ver [p. 185](<../Teoría Merged.pdf#page=185>) tenemos el siguiente **sistema matricial escrito de la forma:**

![Pasted image 20261107154846.png](<../Imágenes/Pasted image 20261107154846.png>)

## Varianza y Coeficiente de Determinación

![Pasted image 20261107154937.png](<../Imágenes/Pasted image 20261107154937.png>)

## Estimación de la varianza

![Pasted image 20261107154949.png](<../Imágenes/Pasted image 20261107154949.png>)

## Coeficiente de Determinación Ajustado

![Pasted image 20261107155013.png](<../Imágenes/Pasted image 20261107155013.png>)
