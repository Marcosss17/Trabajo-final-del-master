# Desarrollo de un modelo de Expected Goals (xG) mediante Machine Learning

## Descripción

Este proyecto consiste en el desarrollo de un modelo de Expected Goals (xG) mediante técnicas de Machine Learning, utilizando datos reales de eventos futbolísticos procedentes de los datos abiertos de StatsBomb.

El objetivo principal es construir modelos capaces de estimar la probabilidad de que un disparo termine en gol, teniendo en cuenta diferentes características relacionadas con la acción, como la posición del disparo, la distancia a portería, el ángulo de tiro y otras variables categóricas.

El proyecto ha sido desarrollado como Trabajo Final de Máster (TFM).

---

## Objetivo

El objetivo principal del proyecto es construir un modelo capaz de predecir la probabilidad de gol de un disparo utilizando datos reales de fútbol.

Para ello se realiza un proceso completo de análisis de datos y Machine Learning:

* Obtención de datos abiertos de StatsBomb.
* Selección de eventos de tipo `shot`.
* Limpieza y transformación de los datos.
* Análisis exploratorio de los disparos y goles.
* Creación de nuevas variables.
* Entrenamiento de diferentes modelos.
* Evaluación y comparación de resultados.
* Generación de predicciones de Expected Goals (xG).

---

## Dataset

Los datos utilizados proceden de StatsBomb Open Data.

El análisis se centra principalmente en los eventos relacionados con disparos (`shots`), utilizando información sobre:

* Posición del disparo.
* Resultado del disparo.
* Equipo.
* Jugador.
* Distancia a portería.
* Ángulo de tiro.
* Diferentes características categóricas relacionadas con la acción.

A partir de estos datos se construye la variable objetivo que indica si un disparo terminó en gol.

---

## Análisis Exploratorio de Datos

Se realiza un análisis exploratorio para estudiar diferentes aspectos de los disparos:

* Distribución de goles.
* Posición de los disparos.
* Densidad de tiros.
* Distancia de los disparos.
* Análisis por equipos.
* Análisis por jugadores.
* Creación y análisis de zonas del campo.
* Mapas de tiros.
* Mapas de goles.

También se analiza la relación entre diferentes variables y la probabilidad de marcar gol.

---

## Feature Engineering

Durante el desarrollo del proyecto se generan y transforman diferentes variables para mejorar la capacidad predictiva de los modelos.

Entre ellas destacan:

* Variable objetivo `goal`.
* Distancia del disparo a portería.
* Ángulo de tiro.
* Zonas del campo.
* Transformación de variables categóricas en variables numéricas.

Estas variables permiten representar de una forma más precisa las características de cada ocasión de gol.

---

## Modelos desarrollados

Durante el proyecto se entrenan y comparan diferentes modelos de Machine Learning.

### Regresión Logística

Se desarrolla un modelo base mediante Logistic Regression para estimar la probabilidad de gol.

Posteriormente se analiza su rendimiento utilizando diferentes métricas.

### Modelo mejorado

Se construye una versión mejorada incorporando nuevas variables, como:

* Distancia.
* Ángulo de tiro.
* Variables categóricas transformadas.

También se realiza un análisis de los coeficientes obtenidos.

### Random Forest

Se implementa un modelo basado en Random Forest Classifier para comparar su rendimiento con los modelos basados en regresión logística.

---

## Evaluación de modelos

Los modelos se evalúan utilizando diferentes técnicas y métricas:

* ROC AUC Score.
* Curvas ROC.
* Precision-Recall Curve.
* Average Precision Score.
* Matriz de confusión.
* Curvas de calibración.
* Comparación entre modelos.

Esto permite analizar tanto la capacidad predictiva como la calibración de las probabilidades generadas.

---

## Análisis de Expected Goals

Una vez entrenados los modelos, se generan predicciones de Expected Goals (xG) para analizar diferentes aspectos del rendimiento ofensivo.

Entre los análisis realizados se encuentran:

* Relación entre xG y distancia de tiro.
* Cálculo de goles esperados.
* Importancia de las variables.
* xG acumulado por equipo.
* Comparación entre goles reales y goles esperados.
* Identificación de overperformance y underperformance de equipos.
* Análisis individual por jugador.
* Curvas de rendimiento de los modelos.

---

## Tecnologías utilizadas

El proyecto ha sido desarrollado en Python utilizando las siguientes librerías:

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Requests
* Scikit-learn

### Machine Learning

* Logistic Regression
* Random Forest Classifier
* Train/Test Split
* ROC AUC Score
* Calibration Curves
* Precision-Recall Curves
* Average Precision Score
* Confusion Matrix

---

## Estructura del proyecto

```text
Trabajo-final-del-master/
│
├── notebooks/
│   └── TFM_Marcos_Aguilar.ipynb
│
├── docs/
│   └── Memoria_TFM.pdf
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

---

## ▶Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/Marcoss17/Trabajo-final-del-master.git
cd Trabajo-final-del-master
```

### 2. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar el notebook

El proyecto puede ejecutarse mediante Jupyter Notebook:

```bash
jupyter notebook
```

Posteriormente, abrir:

```text
notebooks/TFM_Marcos_Aguilar.ipynb
```

El notebook también puede visualizarse y ejecutarse utilizando Google Colab.

---

## Documentación

La memoria completa del Trabajo Final de Máster se encuentra disponible en la carpeta:

```text
docs/
```

---

## Trabajo Final de Máster

Proyecto desarrollado como parte del Trabajo Final de Máster, centrado en la aplicación de técnicas de análisis de datos y Machine Learning al ámbito del fútbol.

El proyecto aborda un flujo completo de Data Science:

```text
Obtención de datos
        ↓
Limpieza y preparación
        ↓
Análisis exploratorio
        ↓
Feature Engineering
        ↓
Entrenamiento de modelos
        ↓
Evaluación
        ↓
Comparación de modelos
        ↓
Predicción de Expected Goals
        ↓
Análisis de rendimiento
```

---

## Autor

Marcos Aguilar

Trabajo Final de Máster · Análisis de Datos y Machine Learning aplicado al fútbol.
