# -telecom-analysis Sprint 7

Este repositorio análisis exploratorio de usuarios de una empresa de telefonía ConnectaTel en Colombia y México, para entender cómo usan las llamadas y los mensajes y qué segmentos existen según su plan, edad y uso.

- El dataset `plans` incluye el catálogo de planes sin valores faltantes, sentinels, outliers, ni problemas de calidad 

- El dataset `users_latam` incluye información de 4,000 clientes con valores faltantes en Churn_date y sentinels en City

- El dataset `usage` incluye 40,000 detalles de uso real de clientes con valores faltantes, outliers y problemas de calidad 


## 📂 Contenido del repositorio

- `notebooks/S7_Version_Estudiante_Project_ConnectaTel.ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://github.com/carolina-espinosa/-telecom-analysis/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb)]

O:

1. Abre el archivo `S7_Version_Estudiante_Project_ConnectaTel.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/S7_Version_Estudiante_Project_ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Limpiar y unir las tablas de usuarios y uso.
- Identificar patrones de consumo y valores atípicos.
- Segmentar a los usuarios.
- Generar insights/recomendaciones para mejorar la propuesta comercial y elevar la calidad de la experiencia del cliente.

## 📓 Proceso
1. **Limpieza:** tratamiento de valores faltantes (`NaN`, `'?'`, `-999`) y de fechas inválidas.
2. **Agregación:** tabla `usage_agg` con mensajes, llamadas y minutos por usuario.
3. **Unión:** `merge` de `users` con `usage_agg` en `user_profile`.
4. **Análisis exploratorio:** histogramas y boxplots, y detección de outliers con el método IQR.
5. **Segmentación:** columnas `grupo_uso` (Bajo, Medio, Alto) y `grupo_edad`.

## 🚩 Hallazgos principales
- La distribución del plan según la edad es equilibrado, pero primando el plan básico sobre el premium
- La distribución de mensajes, llamadas y minutos es **sesgada a la derecha**: la mayoría de los usuarios hace un uso medio, y un grupo pequeño concentra un uso intenso.
- El grupo de **uso medio** es el más grande (al rededor de 3,000 usuarios).
- Los adultos de 30 a 59 años son la mayor población de usuarios.
- Los adultos mayores son la segunda población mas grande de usuarios

## ✔ Recomendaciones
- Ajustar los planes al consumo real de la mayoría de los usuarios.
- Incentivar a los usuarios de uso bajo a que hagan un mayor uso de los servicios con ofertas o beneficios

## 🪓 Herramientas
Python, pandas, NumPy, seaborn, matplotlib, Jupyter Notebook.

## Autora
[Carolina Espinosa] 
