# Modelado de Churn - Proyecto de Machine Learning

## 📋 Descripción del Proyecto

Este proyecto analiza la predicción de abandono de clientes (churn) utilizando técnicas de aprendizaje automático. El objetivo es identificar a los clientes que probablemente abandonen el servicio, permitiendo implementar estrategias proactivas de retención.

## 🗂️ Estructura del Proyecto

```
ProyectoM4_CarolinaPonce/
│
├── Data/
│   ├── Churn_Modelling.csv                    # Dataset original sin procesar
│   ├── Churn_Modelling_Clean.csv              # Dataset limpio
│   └── Churn_Modelling_Clean_Features.csv     # Dataset con ingeniería de características
│
├── Notebooks/
│   ├── 1_EDA_RegresionLogistica.ipynb         # Análisis Exploratorio y Regresión Logística
│   ├── 2_GradientBoosting_Optimizacion.ipynb  # Modelos Gradient Boosting y Optimización
│   ├── 3_AprendizajeNoSupervisado.ipynb       # Técnicas de Aprendizaje No Supervisado
│   └── 4_Extra_credits.ipynb                  # Análisis adicional
│
└── Documentacion/                              # Documentación del proyecto
```

## 📊 Dataset

El dataset contiene información de clientes de un banco, incluyendo:
- Datos demográficos (edad, género, geografía)
- Información de cuenta (saldo, antigüedad, número de productos)
- Comportamiento del cliente (tarjeta de crédito, membresía activa)
- Variable objetivo: Churn (si el cliente abandonó el banco)

## 🔍 Pipeline de Análisis

### 1. Análisis Exploratorio de Datos y Regresión Logística
- Limpieza y preprocesamiento de datos
- Exploración y visualización de características
- Modelo base usando Regresión Logística
- Métricas de rendimiento iniciales

### 2. Gradient Boosting y Optimización
- Métodos avanzados de ensamble (XGBoost, CatBoost, LightGBM)
- Ajuste de hiperparámetros
- Técnicas de optimización de modelos
- Comparación de rendimiento

### 3. Aprendizaje No Supervisado
- Análisis de clustering
- Descubrimiento de patrones
- Segmentación de clientes

### 4. Créditos Extras
- Experimentación adicional
- Técnicas avanzadas
- Refinamiento de modelos

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **Análisis de Datos**: Pandas, NumPy
- **Visualización**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-learn
- **Gradient Boosting**: XGBoost, CatBoost, LightGBM
- **Jupyter Notebook**: Entorno de desarrollo interactivo



## 📊 Resultados

Los hallazgos clave y las métricas de rendimiento de los modelos están documentados dentro de cada notebook. El proyecto explora múltiples enfoques de machine learning para identificar el modelo de predicción de churn más efectivo.
