# 🛒 Análisis del Comportamiento de Compra y Recompra de Clientes – Instacart

## 📌 Descripción del Proyecto
Este proyecto analiza el comportamiento de compra y recompra de los clientes utilizando el dataset **Instacart Market Basket Analysis**.  
El objetivo es construir un flujo de análisis **end-to-end**, desde el procesamiento de datos (ETL) hasta la visualización de insights de negocio mediante Power BI.

El proyecto aplica **modelado dimensional (modelo estrella)** para optimizar el análisis y la performance en herramientas de BI.

---

## 🧰 Herramientas y Tecnologías
- **Python (pandas)** – Proceso ETL y preparación de datos  
- **Power BI** – Modelado y visualización  
- **Archivos CSV** – Datos fuente (Kaggle)


## 🏗️ Estructura del Proyecto
├── data-raw/ # Datos originales (raw)
├── data-processed/ # Datos limpios y transformados
├── src/ # Scripts de ETL en Python
│ ├── scripts de inspección
│ ├── construcción de dimensiones
│ └── construcción de tabla de hechos
├── MAPA_MODELO.md # Documentación del modelo de datos
└── README.md


---

## 🔄 Proceso ETL (Python – pandas)

El proceso ETL incluye:

### Extract
- Lectura de archivos CSV originales desde la carpeta `data-raw`.

### Transform
- Inspección y validación de datos.
- Limpieza de columnas y textos.
- Eliminación de duplicados.
- Validación de llaves primarias y foráneas.
- Construcción de tablas dimensionales:
  - `dim_orders`
  - `dim_products`
  - `dim_aisles`
  - `dim_departments`
- Construcción de una **tabla de hechos agregada** (`fact_order_product_summary`) a nivel de pedido para mejorar el rendimiento en BI.

### Load
- Exportación de tablas finales a la carpeta `data-processed`.
- Carga del modelo en Power BI.

---

## ⭐ Modelo de Datos
El modelo final sigue un **esquema estrella**, compuesto por:
- Una tabla de hechos central
- Varias tablas de dimensiones
- Relaciones uno a muchos (1:*)

Este diseño facilita el análisis y mejora la eficiencia de las visualizaciones.

---

## 📊 Dashboard en Power BI
El dashboard responde preguntas clave de negocio como:
- ¿En qué días y horas se concentran los pedidos?
- ¿Cuál es el comportamiento de recompra de los clientes?
- ¿Cómo varía la recompra según el tamaño del pedido?
- ¿Cuál es el volumen de pedidos de primera vez vs recurrentes?

### KPIs Principales
- Total de pedidos  
- Promedio de productos por pedido  
- Ratio promedio de recompra  

---

## 🚧 Estado del Proyecto
Este proyecto representa una **fase de aprendizaje y consolidación** en procesos ETL y modelado dimensional utilizando pandas.

Posibles mejoras futuras:
- Incorporación de más validaciones de calidad de datos
- Nuevas tablas de hechos a nivel producto
- Automatización del pipeline ETL
- Migración a SQL para cargas incrementales

---

## 📚 Dataset
- Fuente: Kaggle – *Instacart Market Basket Analysis*
---

## 📌 Notas
Este repositorio documenta un flujo de trabajo real de análisis de datos y refleja el proceso de aprendizaje en la construcción de soluciones BI escalables.

