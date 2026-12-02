# -telecom-analysis Sprint 7

Este repositorio análisis exploratorio de usuarios de una empresa de telefonía ConnectaTel en Colombia y México, para entender cómo usan las llamadas y los mensajes y qué segmentos existen según su plan, edad y uso.

- El dataset `plans` incluye el catálogo de planes sin valores faltantes, sentinels, outliers, ni problemas de calidad 

- El dataset `users_latam` incluye información de 4,000 clientes con valores faltantes en Churn_date y sentinels en City

- El dataset `usage` incluye 40,000 detalles de uso real de clientes con valores faltantes, outliers y problemas de calidad 


## 📂 Contenido del repositorio

- `notebooks/everpeak_analysis.ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](URL_DEL_NOTEBOOK_EN_GITHUB)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/everpeak_analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible
- Analizar comportamientos, distribuciones y outliers
- Generar insights para el equipo de Estrategia e Integración de EverPeak
