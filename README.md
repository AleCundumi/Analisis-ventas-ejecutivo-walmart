# Análisis Ejecutivo de Ventas Retail - Walmart (2012)

## Objetivo del Proyecto
Evaluar la eficiencia comercial y el nivel de contribución de los distintos departamentos de ventas de Walmart durante el año 2012. El análisis busca responder dos preguntas clave de negocio:
1. ¿Qué departamentos generaron el mayor rendimiento de ventas por metro cuadrado?
2. ¿Cuáles departamentos concentraron el mayor porcentaje de participación sobre las ventas totales?

---

## Herramientas y Metodología Aplicada
* **Herramientas:** Google Sheets / Microsoft Excel.
* **Proceso ETL y Calidad de Datos (QA):**
  * Unificación de tablas transaccionales (`raw_ventas`) con catálogos maestros de tiendas y departamentos (`raw_tiendas`, `raw_departamento`) para crear una base limpia (`clean_ventas`).
  * Auditoría de datos mediante funciones condicionales (`CONTAR.SI`, `CONTAR.BLANCO`), identificando registros sin departamento asignado (agrupados bajo la categoría *"Desconocido"*), valores nulos/negativos y control de duplicados.
* **Análisis y Visualización:**
  * Cálculo de KPIs clave: **Ventas por $m^2$** (`Ventas Totales / Tamaño de tienda`) y **Porcentaje de Participación**.
  * Construcción de Tablas Dinámicas (`Pivot`), formatos condicionales y un **Dashboard interactivo** con listas desplegables dinámicas por departamento.

---

## Dashboard Interactivo
![Dashboard Ventas Walmart](dashboard-walmart.png)

---

## Hallazgos Principales (Insights)
* **Liderazgo en eficiencia espacial:** El departamento de **Despensa y Básicos** lidera el rendimiento por espacio físico con un promedio de **$82.88 por metro cuadrado** (generando más de $10.47M en ventas), seguido por **Artículos del Hogar y Papel** ($62.40/$m^2$) y **Salud y Bienestar** ($55.03/$m^2$).
* **Alta concentración de ingresos (Principio de Pareto):** Existe una estructura desigual entre los 15 departamentos analizados. Solo **3 departamentos** (**Despensa y Básicos** con 15.23%, **Comida Fresca** con 10.66% y **Artículos del Hogar y Papel** con 10.54%) concentran el **36.43%** de las ventas totales de la compañía.
* **Oportunidad en calidad de datos:** La categoría *"Desconocido"* (registros sin departamento asignado en el origen) representa el **5.27%** de las ventas ($3.81M), superando a departamentos completos como Automotriz o Juguetes.

---

## Recomendaciones de Negocio
1. **Estrategia Comercial y Promocional:** Auditar y potenciar las campañas promocionales en **Despensa y Básicos** junto con el equipo de operaciones para maximizar su alta rotación y rentabilidad por metro cuadrado.
2. **Gestión de Inventario y Abastecimiento:** Priorizar la disponibilidad de stock y la asignación de recursos operativos en los 3 departamentos principales (Despensa, Comida Fresca y Hogar) para evitar quiebres de inventario que afecten más de un tercio de la facturación.
3. **Gobernanza de Datos:** Revisar con el equipo de sistemas la captura de datos en punto de venta para reducir los 6,435 registros que ingresan sin departamento asignado.
