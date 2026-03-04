# 📊 Predicción de Cancelación de Clientes (Churn Prediction)

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo predecir la cancelación de clientes (churn) utilizando técnicas de Machine Learning.  

Se desarrollaron y compararon múltiples modelos de clasificación para identificar qué clientes tienen mayor probabilidad de cancelar el servicio.

El análisis incluye:

- Exploración de datos (EDA)
- Visualización de patrones
- División entrenamiento/prueba
- Entrenamiento de múltiples modelos
- Evaluación con métricas avanzadas
- Análisis de importancia de variables
- Comparación crítica de desempeño

---

## 🎯 Objetivo de Negocio

Detectar clientes con alta probabilidad de cancelación para:

- Implementar estrategias de retención
- Reducir pérdida de ingresos
- Mejorar fidelización

En problemas de churn, el **Recall** es especialmente importante, ya que no detectar un cliente en riesgo puede generar pérdidas económicas.

---

## 🧠 Modelos Implementados

- Regresión Logística
- Random Forest
- KNN (K-Nearest Neighbors)
- SVM (Support Vector Machine)

---

## ⚙️ Metodología

### 1️⃣ Preprocesamiento
- Limpieza de datos
- Codificación de variables categóricas
- Escalado (StandardScaler para modelos sensibles a escala)
- División Train/Test (70/30 u 80/20)

---

### 2️⃣ Modelado

Se entrenaron múltiples modelos para comparar desempeño:

- Regresión Logística (con normalización)
- Random Forest (sin normalización)
- KNN (con normalización)
- SVM

---

### 3️⃣ Evaluación de Modelos

Se utilizaron las siguientes métricas:

- Accuracy
- Precision
- Recall
- F1-score
- Matriz de Confusión

---

## 📊 Resultados Principales

### 🔵 Regresión Logística

**Test Accuracy:** 95.67%  
**Precision:** 95.94%  
**Recall:** 98.06%  
**F1-score:** 96.99%

Matriz de Confusión: