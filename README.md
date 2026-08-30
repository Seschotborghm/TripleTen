# 📊 Proyecto sprint 7 - Análisis de ConnectaTel

## 🎯 Objetivo del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia.

A partir de información registrada hasta el año **2024**, se busca identificar patrones de uso de llamadas y mensajes, detectar comportamientos atípicos, analizar diferencias entre tipos de clientes y generar recomendaciones que permitan mejorar la oferta comercial y la experiencia de los usuarios.

## 📂 Datasets utilizados

Para realizar el análisis se utilizaron tres datasets:

- `plans.csv`: contiene información de los planes disponibles, como precio, minutos incluidos, GB incluidos y costos adicionales.
- `users_latam.csv`: contiene información de los clientes, incluyendo edad, ciudad, fecha de registro, plan contratado y churn.
- `usage.csv`: contiene el detalle del uso de los servicios, como llamadas, duración de llamadas y mensajes.

## 🔎 Etapas del análisis

El proyecto se desarrolló siguiendo las siguientes etapas:

1. **Carga y exploración de datos**
   - Revisión de filas y columnas.
   - Identificación de tipos de datos.
   - Exploración inicial de los datasets.

2. **Identificación de problemas de calidad**
   - Revisión de valores nulos.
   - Identificación de valores sentinel.
   - Detección de fechas fuera de rango.
   - Revisión de valores inconsistentes.

3. **Limpieza de datos**
   - Reemplazo de valores inválidos.
   - Tratamiento de valores faltantes.
   - Conversión y estandarización de fechas.

4. **Resumen estadístico**
   - Cálculo de estadísticas descriptivas.
   - Análisis de variables numéricas y categóricas.
   - Creación de métricas de uso por usuario.

5. **Visualización y detección de outliers**
   - Histogramas.
   - Boxplots.
   - Identificación de valores atípicos mediante el método IQR.

6. **Segmentación de clientes**
   - Segmentación por nivel de uso:
     - Bajo uso
     - Uso medio
     - Alto uso
   - Segmentación por edad:
     - Joven
     - Adulto
     - Adulto Mayor

7. **Análisis ejecutivo**
   - Interpretación de los principales patrones encontrados.
   - Identificación de segmentos relevantes.
   - Análisis de comportamientos extremos.
   - Elaboración de recomendaciones comerciales.

## ▶️ Cómo ejecutar el notebook

El proyecto puede ejecutarse utilizando **Jupyter Notebook** o **Google Colab**.

### Google Colab

1. Descarga el archivo `.ipynb` desde este repositorio.
2. Ingresa a Google Colab.
3. Selecciona `File → Open notebook → Upload`.
4. Carga el notebook del proyecto.
5. Carga los datasets:
   - `plans.csv`
   - `users_latam.csv`
   - `usage.csv`
6. Ajusta las rutas de los archivos si es necesario.
7. Ejecuta las celdas en orden desde el inicio.

## 🔄 Guía de reproducción

Para reproducir el análisis:

1. Tener disponibles las siguientes librerías:
   - `pandas`
   - `numpy`
   - `matplotlib`
   - `seaborn`

2. Cargar los tres datasets.

3. Ejecutar las celdas en el orden establecido.

4. Realizar primero las etapas de exploración y limpieza.

5. Continuar con las estadísticas descriptivas, visualizaciones, detección de outliers y segmentación.

6. Revisar finalmente las conclusiones y recomendaciones obtenidas.

## 🛠️ Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab
- GitHub

## 💡 Propósito del análisis

Los resultados del proyecto permiten:

- Identificar patrones de consumo de llamadas y mensajes.
- Detectar comportamientos atípicos.
- Analizar diferencias según edad y plan contratado.
- Identificar segmentos de clientes con diferentes niveles de uso.
- Proponer estrategias de retención.
- Detectar oportunidades para mejorar los planes ofrecidos por ConnectaTel.
