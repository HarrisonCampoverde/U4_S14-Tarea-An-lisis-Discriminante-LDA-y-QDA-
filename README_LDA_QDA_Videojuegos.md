# Comparación entre LDA y QDA con Video Game Sales

## Descripción

Este proyecto compara el desempeño de dos modelos de clasificación supervisada:

- **Linear Discriminant Analysis (LDA)**
- **Quadratic Discriminant Analysis (QDA)**

El objetivo es predecir la clasificación de contenido **ESRB** de videojuegos utilizando variables numéricas relacionadas con ventas, año de lanzamiento y evaluaciones de usuarios y críticos.

Las clases utilizadas son:

- `E`: Everyone
- `E10+`: Everyone 10 and older
- `T`: Teen
- `M`: Mature

## Objetivo general

Comparar LDA y QDA en un problema real de clasificación multiclase, analizando sus métricas, matrices de confusión, tiempos de entrenamiento y fronteras de decisión.

## Contenido del proyecto

El notebook incluye:

1. Carga del dataset.
2. Descripción del conjunto de datos.
3. Exploración de dimensiones, tipos de variables y valores faltantes.
4. Conversión y limpieza de `User_Score`.
5. Selección de las clases ESRB principales.
6. Estadísticas descriptivas.
7. Visualizaciones:
   - Distribución de clases.
   - Histograma de puntuaciones de críticos.
   - Diagrama de dispersión.
   - Mapa de correlaciones.
   - Boxplots.
8. Preparación de los datos.
9. Imputación de valores faltantes.
10. Estandarización.
11. División estratificada de entrenamiento y prueba.
12. Entrenamiento y evaluación de LDA.
13. Entrenamiento y evaluación de QDA.
14. Comparación de métricas.
15. Fronteras de decisión con dos variables.
16. Conclusiones.

## Dataset

El archivo original contiene:

- **16.719 observaciones**
- **16 columnas**

Después de conservar las categorías `E`, `E10+`, `T` y `M`, el conjunto utilizado contiene:

- **9.935 registros**
- **9 variables predictoras**

### Variables predictoras

- `Year_of_Release`
- `NA_Sales`
- `EU_Sales`
- `JP_Sales`
- `Other_Sales`
- `Critic_Score`
- `Critic_Count`
- `User_Score`
- `User_Count`

### Variable objetivo

- `Rating`

`Global_Sales` se excluye porque representa aproximadamente la suma de las ventas regionales y produciría redundancia.

## Distribución de clases

| Clase | Cantidad | Porcentaje |
|---|---:|---:|
| E | 3991 | 40.17 % |
| E10+ | 1420 | 14.29 % |
| T | 2961 | 29.80 % |
| M | 1563 | 15.73 % |

## Preparación de los datos

La preparación incluye:

- Conversión de `User_Score` a formato numérico.
- Transformación de valores como `tbd` en valores faltantes.
- Imputación mediante la mediana.
- Estandarización con `StandardScaler`.
- División de datos:
  - 80 % entrenamiento.
  - 20 % prueba.
- Estratificación para conservar la proporción de las clases.
- Uso de `Pipeline` para evitar fuga de información.

## Modelos

### LDA

Configuración principal:

```python
LinearDiscriminantAnalysis(
    solver="lsqr",
    shrinkage="auto",
    priors=None
)
```

LDA utiliza una matriz de covarianza compartida y produce fronteras de decisión lineales.

### QDA

Configuración principal:

```python
QuadraticDiscriminantAnalysis(
    priors=None,
    reg_param=0.20,
    store_covariance=True,
    tol=0.0001
)
```

QDA estima una matriz de covarianza diferente para cada clase y puede producir fronteras curvas.

## Resultados principales

| Modelo | Accuracy | Precisión macro | Recall macro | F1 macro | Errores |
|---|---:|---:|---:|---:|---:|
| LDA | 0.4716 | 0.4082 | 0.3607 | 0.3461 | 1050 |
| QDA | 0.3709 | 0.4706 | 0.3824 | 0.3511 | 1250 |

### Interpretación

- **LDA** obtuvo mayor accuracy y menor número de errores.
- **QDA** obtuvo una precisión macro y un F1 macro ligeramente superiores.
- Las variables disponibles describen principalmente ventas y recepción del videojuego, pero la clasificación ESRB depende del contenido.
- Por esta razón, ninguno de los modelos alcanza una separación perfecta entre clases.
- QDA ofrece mayor flexibilidad, pero también mayor riesgo de sobreajuste.

## Requisitos

Instalar las dependencias con:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

También puede usarse Google Colab, donde la mayoría de estas librerías ya se encuentran instaladas.

## Ejecución en Google Colab

1. Abra el archivo `LDA_QDA_Videojuegos_Colab(1).ipynb`.
2. Seleccione **Entorno de ejecución > Ejecutar todas**.
3. Cuando el notebook lo solicite, suba el archivo CSV del dataset.
4. Espere a que se ejecuten todas las celdas.
5. Revise las tablas, métricas, matrices de confusión y fronteras de decisión.

## Ejecución local

1. Clone o descargue el repositorio.
2. Instale las dependencias.
3. Coloque el dataset en la misma carpeta del notebook.
4. Ejecute:

```bash
jupyter notebook
```

5. Abra el archivo `LDA_QDA_Videojuegos_Colab(1).ipynb`.

## Estructura sugerida del repositorio

```text
Proyecto_LDA_QDA/
│
├── LDA_QDA_Videojuegos_Colab(1).ipynb
├── video_games_sales.csv
├── README.md
├── requirements.txt
└── informe/
    └── Informe_LDA_QDA.pdf
```

## Conclusiones

1. LDA es más estable y sencillo cuando las clases comparten estructuras de covarianza similares.
2. QDA puede modelar fronteras más complejas al estimar una covarianza por clase.
3. La imputación y estandarización fueron necesarias por la presencia de valores faltantes y escalas diferentes.
4. El accuracy no debe analizarse de forma aislada; también deben revisarse precisión, recall y F1 macro.
5. El contenido del videojuego sería una fuente de información más directa para predecir la clasificación ESRB.
6. Incorporar género, descripción textual y variables relacionadas con violencia o lenguaje podría mejorar los resultados.

## Autor

**Harrison Oliver Campoverde Cedeño**  
Universidad de Guayaquil  
Carrera de Ciencia de Datos e Inteligencia Artificial
