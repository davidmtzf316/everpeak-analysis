# 📊 Análisis de Clientes – ConnectaTel

## 🎯 Objetivo del Proyecto
El objetivo de este proyecto es analizar el comportamiento de uso de los clientes de ConnectaTel para identificar patrones de consumo, segmentar usuarios y generar insights accionables que apoyen la toma de decisiones comerciales, como optimización de planes y estrategias de monetización.

---

## 📁 Datasets Utilizados

Se utilizaron los siguientes datasets:

- **users_latam.csv**
  - Información demográfica de los usuarios
  - Variables clave: `user_id`, `age`, `city`, `plan`, `reg_date`

- **usage.csv**
  - Registro de uso por usuario
  - Variables clave: `user_id`, `type` (call/text), `duration`, `length`, `date`

- **plans.csv**
  - Información de los planes disponibles
  - Variables como precios, beneficios y límites

---

## 🔎 Etapas del Análisis

1. **Exploración de Datos (EDA)**
   - Identificación de variables categóricas y numéricas
   - Revisión de distribuciones y calidad de datos

2. **Limpieza de Datos**
   - Reemplazo de valores sentinel (`-999`, `?`)
   - Corrección de fechas inválidas
   - Identificación de valores nulos estructurales (MAR)

3. **Feature Engineering**
   - Creación de métricas por usuario:
     - Cantidad de mensajes
     - Cantidad de llamadas
     - Minutos totales de llamada
   - Unión de datasets

4. **Análisis Estadístico**
   - Resumen estadístico de variables
   - Distribución por tipo de plan

5. **Visualización**
   - Histogramas por variable
   - Comparación por tipo de plan
   - Identificación de outliers (boxplots)

6. **Segmentación**
   - Segmentación por uso:
     - Bajo uso
     - Uso medio
     - Alto uso
   - Segmentación por edad:
     - Joven
     - Adulto
     - Adulto Mayor

7. **Insights Ejecutivos**
   - Identificación de segmentos valiosos
   - Detección de patrones de uso
   - Recomendaciones de negocio

---

## ▶️ Cómo Ejecutar el Notebook

### Opción 1: Google Colab (Recomendado)
1. Abre Google Colab: https://colab.research.google.com/
2. Sube el archivo `.ipynb`
3. Sube los datasets (`users_latam.csv`, `usage.csv`, `plans.csv`)
4. Ejecuta las celdas en orden

---

### Opción 2: Local (Jupyter Notebook)

1. Instala dependencias:
```
pip install pandas numpy matplotlib seaborn
```
2. Abre Jupyter Notebook:
``` jupyter notebook ```
3. Abre el archivo .ipynb y ejecuta las celdas

🔁 Guía de Reproducción

Para reproducir el análisis:

- Cargar los datasets en el entorno
- Ejecutar la limpieza de datos:
  - Reemplazo de valores inválidos
  - Conversión de fechas
  - Generar métricas agregadas por usuario
  - Unir datasets en user_profile
  - Ejecutar análisis estadístico y visualizaciones
  - Aplicar segmentación de clientes
  - Interpretar resultados y revisar insights
