# Detección Automática de Crisis Epilépticas a partir de Electroencefalogramas (EEG)

![Reconocimiento](https://img.shields.io/badge/%F0%9F%8F%86%20Reconocimiento-2%C2%BA%20puesto%20Premio_Estímulo_al_Trabajo_Académico_Banco_Santander%202025-grey?style=flat&labelColor=grey&color=a8641b)

**Trabajo Práctico Final de la materia Aprendizaje de Máquina.**

## Descripción

El trabajo aborda la detección automática de crisis epilépticas a partir de segmentos de electroencefalogramas (EEG) mediante técnicas de Aprendizaje Supervisado. Se utilizó un dataset de 11.500 ejemplos con 178 características por registro, transformando el problema multiclase en una clasificación binaria (crisis vs. no crisis). Debido al desbalance de clases, se prioriza la métrica Recall para minimizar falsos negativos, dado que no detectar una crisis es el error más crítico. 

Se entrenaron y compararon modelos de Regresión Logística, K-Nearest Neighbors y Support Vector Machine (lineal y no lineal). El SVM con kernel RBF obtuvo el mejor desempeño, alcanzando aproximadamente 98% de accuracy y alto recall en la clase positiva. Finalmente, se concluye que este modelo es el más adecuado para una detección rápida y confiable en contextos clínicos.

## Tareas realizadas
- Identificación de problemática y objetivos del proyecto.
- Obtención, exploración y pre-procesamiento de fuentes datos.
- Selección, entrenamiento, evaluación y ajuste de algoritmos de Machine Learning adecuados al problema.
- Reflexión sobre decisiones tomadas en cada etapa.
- Determinación del modelo más apropiado para la solución.
  
