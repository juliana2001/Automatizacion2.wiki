
### Análisis preliminar del problema

El problema se trata de clasificación, ya que predice una categoría que vendría siendo qué tipo de tumor es.

El target de esta base de datos es la columna "Diagnosis", ya que la idea de esta es predecir si un tumor es benigno o maligno, a partir de las características como el radio, textura, perímetro, area, entre otras y así guardarlas en la columna de diagnosis. 

Protocolo:
Breast Cancer Wisconsin: Los creadores de esta base de datos fue W. Nick Street, O.L Mangasarin y demás colaboradores en la Universidad de Wisconsin, donde estos tomaron muestras de tumores con FNA, digitalizaron las imágenes microscópicas de las células, extrajeron mediciones cuantitativas de sus núcleos y luego las etiquetaron como benignas o malignas según diagnósticos medicos.

El protocolo para este estudio fue el siguiente:

1. Toma de muestras: Aspirado con aguja fina de masas mamarias.
2. Preparación: Montajes de portaobjetos, tinción para destacar núcleos celulares.
3. Digitalización: fotografía digital con microscopio con microscopio.
4. Features: Calculo de propiedades.
5. Etiquetado: Diagnóstico realizado por especialistas patológicos.

### Análisis exploratorio de datos (EDA)

Descripción de los HISTOGRAMAS:

*   id: No aporta nada al análisis, ya que la distribución es muy dispersa. Por esta razón, se debe eliminar.
*   Radius mean: La distribución es normal, los valores más grandes están asociadas a tumores malignos
*  Texture mean: Dispersa, indica variación en la textura de los tejidos celulares.
*   Perimeter mean: Centrado, Los valores altos se relacionan con maligno.
*   Area mean: Sesgada.
*   Smoothness mean: Centrada.
*   Compactness mean: Ligeramente sesgada.
*   Concavity mean:
*   Concave points mean
*   Symmetry mean
*   Fractal dimension mean
*   Radius se, texture se, perimeter se, area se: concentraciones con valores bajos
*   Smoothness se: valores pequeños concentrados
*   Compactness se, concavity se, concave points se: Sesgadas.
*   Symmetry se, fractal dimension se: sin mucha dispersion, rangos bajos
*   Radius worst, perimeter worst, area worst: valores altos
*   Texture worst: más dispersas que texture mean
*   Smoothness worst, compactness worst,concavity worst,concave points worst: valores más extremos que en smoothness mean
*   symmetry worst, fractal dimension worst: mayor dispersion que symmetry mean

Matriz de correlación: 
Esta revela que muchas de las variables de este dataset están my relacionadas entre sí, especialmente aquellas de medidas geométricas del tumor como radio, perímetro, area y las que describen irregularidades como compactness, concavity y concave points. Lo que sugiere redundancias en la información.

En el Grafico de conteo, muestra el balance entre las clases de benigno y maligno.

El boxplot muestra que radius mean tiende a tener valores más altos en tumores malignos.

### Procesamiento de datos

Desde scikit-lear, se implementó un pipeline (secuencia de etapas o procesos conectados donde la salida de uno es la entrada del siguiente, utilizada para procesar datos, automatizar flujos de trabajo o gestionar procesos como ventas, innovación o desarrollo de software) que incluye sandardScaler y un modelo de regresion logistica. 

En cuanto la división, 70% para el entrenamiento, 15% para validación y 15% para la prueba., ya que estas proporciones ofrecen un balance adecuado entre cantidad de datos para entrenar y el resto para validar y probar. 

### Entrenamiento de modelos

El mejor desempeño lo tuvo RandomForest ya que logra mejores métricas en validación y prueba, el accuracy, F1 y AUC son más altos, sin embargo, esta muestra un overfitting, en el entrenamiento este muestra un 1.0 en todas sus métricas, pero en validación y test, estas bajan un poco, pero sigue siendo muy alto.

El DNN muestra underfitting, lo cual no alcanza a aprender lo suficiente, incluso en el train.

El random forest seria la eleccion produccion, ya que tiene el mejor balance en validacion y test, distingue casi perfectamente entre clases y es mas estable entre kNN y DNN.

A pesar de que Random Forest presenta overfitting, sigue siendo el mejor tanto por desempeño en general como por mayor capacidad en la validación y en la prueba.

### Prueba con muestra artificial

Siguiendo este resultado, el primer parametro de "Prediciones" seria de muestra maligna que se clasifica como "1" y la segunda, seria muestra benigna que se clasifica como "0".

"Probabilidades" lo tomamos como: [[2.49681387e-10 1.00000000e+00] 100% maligno y [9.99996687e-01 3.31329896e-06]] 99.9% beningo.

Siguiendo este orden de ideas, el resultado tiene sentido. El modelo fue entrenado a partir de ejemplos donde los tumores con mayores tamaño y mayor irregularidad estan generalmente asociados a maligno.

Si se modifica una o mas variables, el efecto dependerá de que variables y la cantidad que se cambiarian. Al aumentar variables como tamaño e irregularidad, aumenta probabilidad de maligno. Al igual que si se reducen los parametros de otras variables, se producen el efecto cntrario y así sucesivamente. 

Muchos de los rasgos están relacionados, por esto cambiar las variables, tendrán efectos diferentes.

### Investigación

K-Fold cross validation
Es una técnica estadística utilizada en el aprendizaje automática que consístete en dividir un conjunto de datos en k subconjuntos diferentes, después estos subconjuntos se evalúan k veces, obteniendo así coeficientes de rendimientos de manera individual en cada interacción, para así obtener una ponderación del rendimiento general del modelo.

Las ventajas de esto es que aprovecha todo el dataset, ya que cada muestra se usa para entrenar y validar en algun momento. Resultados mas estables y represantitos que solo hace un split train, val y test. Además, permite comparar modelos de manera justa.

Leave One Out Cross Validation (LOOCV)
Este es un caso especial de K-Fold donde k=n (n es el número de muestras), se entrena todo el modelo la cantidad de veces que haya n y en cada interacción se deja una sola muestra para validad y todo las demás para entrenar.

Las ventajas de este es que usa maxima cantidad de datos para entrar en cada interacion, evaluacion mas precisa, ya que cada muestra se valida de forma independiente. Sien embargo, es computacionalmente costos y puede dar resultados sesgados si el dataset es muy grande.

En este caso, el dataset cuenta con 569 muestras, lo cual es un tamaño relativamente pequeño, por lo que K-Fold es totalmente aplicable y efeciente. El LOOCV tambien seria posible, porque 569 interaciones no son demasiados para un modelo como Random Forest, pero es mas pesado y no suele aportar demasiada diferencia frente a K-Fold.

Los beneficios frente al esquema de validacion tradicional (train/val/test) es:
* Mas robusto: No depende de una sola division aleatoria de los datos.
* Mejor uso de datos: Todas las muestras se usan para entrenar y para validar
* Menos sesgo: da una evaluacion mas justa del desempeño del modelo.
* Mejor comparacion entre modelos: las diferencias no se deden al azar en la division de datos.

