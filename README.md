# Movie Review Classification 

✅ Project Description
Film Junky Union, a community focused on classic movie enthusiasts, aims to automate the detection of negative reviews within its platform.
This project consists of building a machine learning model capable of classifying movie reviews as positive or negative, using Natural Language Processing (NLP) techniques on IMDb data.
The target metric was to achieve a minimum F1-score of 0.85, ensuring a good balance between precision and recall in detecting negative reviews.

✅ Objective
Build and evaluate classification models that can:
- Automatically identify negative reviews
- Maintain a good balance between false positives and false negatives
- Generalize well to unseen data
- Meet the minimum performance threshold (F1 ≥ 0.85)

✅ Methodology
- Data Preparation
- Load dataset (imdb_reviews.tsv)
- Review data structure and types
- Basic text cleaning (if applicable)
- Split into training and test sets (ds_part)
- Exploratory Data Analysis
- Analyze class distribution (positive vs negative)
- Identify potential class imbalance
- Review general length and content of reviews
- Text Preprocessing
- Text normalization (lowercase, character cleaning)
- Tokenization
- Vectorization (TF-IDF or similar)

✅ Modeling
Multiple classification models were trained to compare performance:
- Logistic Regression
- Gradient boosting-based models
- Additional models (depending on implementation)

Key configurations:
- Text vector representation
- Evaluation using an independent test set
- Main metric: F1-score

Additionally:
- Comparative evaluation between models
- Testing with manually created reviews
- Analysis of prediction differences

✅ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

✅ Results
The required threshold of F1 ≥ 0.85 was successfully achieved on the test set.
Models showed differences in their ability to detect negative reviews, especially in ambiguous texts.
Text preprocessing and vectorization were found to have a direct impact on model performance.
Testing with custom reviews helped identify strengths and weaknesses in more realistic scenarios.


# Clasificación de Reseñas de Películas

✅ Descripción del proyecto
Film Junky Union, una comunidad enfocada en los amantes del cine clásico, busca automatizar la detección de reseñas negativas dentro de su plataforma.
Este proyecto consiste en construir un modelo de machine learning capaz de clasificar reseñas de películas como positivas o negativas, utilizando procesamiento de lenguaje natural (NLP) sobre datos de IMDB.
La métrica objetivo fue alcanzar un F1-score mínimo de 0.85, asegurando un buen equilibrio entre precisión y recall en la detección de críticas negativas.

✅ Objetivo
Construir y evaluar modelos de clasificación que permitan:
- Identificar automáticamente reseñas negativas.
- Mantener un buen balance entre falsos positivos y falsos negativos.
- Generalizar correctamente en datos no vistos.
- Cumplir con el umbral mínimo de desempeño (F1 ≥ 0.85).

✅ Metodología:
- Preparación de datos
- Carga del dataset (imdb_reviews.tsv)
- Revisión de estructura y tipos de datos
- Limpieza básica de texto (si aplica)
- Separación de conjunto de entrenamiento y prueba (ds_part)
- Análisis exploratorio
- Revisión de distribución de clases (positivas vs negativas)
- Identificación de posible desbalance
- Análisis general de longitud y contenido de reseñas
- Preprocesamiento de texto
- Normalización de texto (minúsculas, limpieza de caracteres)
- Tokenización
- Vectorización (TF-IDF o similar)

✅ Modelado
Se entrenaron múltiples modelos de clasificación para comparar desempeño:
- Regresión Logística
- Modelos basados en potenciación del gradiente
- Otros modelos adicionales (según implementación)

Configuraciones clave:
- Representación vectorial de texto
- Evaluación con conjunto de prueba independiente
- Métrica principal: F1-score

Adicionalmente:
- Evaluación comparativa entre modelos
- Pruebas con reseñas creadas manualmente
- Análisis de diferencias en predicciones

✅ Tecnologías utilizadas
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

✅ Resultados
Se logró alcanzar el umbral requerido de F1 ≥ 0.85 en el conjunto de prueba.
Los modelos mostraron diferencias en su capacidad para detectar reseñas negativas, especialmente en textos ambiguos.
Se observó que el preprocesamiento y la vectorización tienen un impacto directo en el desempeño del modelo.
Las pruebas con reseñas personalizadas permitieron identificar fortalezas y debilidades en escenarios más realistas.
