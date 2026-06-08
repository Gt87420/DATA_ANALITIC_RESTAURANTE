# Hipótesis Analíticas - Proyecto de Analítica de Datos (CPAD010)

**Componente Curricular:** Proyecto de Analítica de Datos  
**Integrantes:** Gabriel Torres, Cristhofer Gonzales, Miguel Arias  
**Código:** CPAD010  
**Carrera:** Ingeniería en Sistemas de Información  
**Semestre:** Noveno | **Año:** Quinto  
**Caso de Estudio:** Analítica de Consumo y Comportamiento Comercial en Restaurante

---

# Tabla de Contenidos

1. [Hipótesis del Proyecto](#hipótesis-del-proyecto)
2. [Tabla Resumen de Hipótesis](#tabla-resumen-de-hipótesis)
3. [Explicación Detallada de Hipótesis](#explicación-detallada-de-hipótesis)
4. [Conclusión](#conclusión)

---

# Hipótesis del Proyecto

Con base en el problema analítico planteado, se formulan las siguientes hipótesis orientadas a identificar patrones de consumo, evaluar el impacto de las promociones comerciales y segmentar a los clientes según su comportamiento de compra dentro del restaurante.

## H1: Variación Temporal de la Demanda por Categoría

> **Las ventas de determinadas categorías de productos presentan variaciones significativas según el período mensual, evidenciando patrones estacionales de consumo dentro del restaurante.**

### Motivo

Esta hipótesis busca determinar si existen meses en los que ciertas categorías de productos experimentan incrementos o disminuciones significativas en sus ventas. La identificación de estos patrones permitirá optimizar la planificación comercial, la gestión de inventarios y las estrategias de abastecimiento, reduciendo desperdicios y mejorando la disponibilidad de productos durante los períodos de mayor demanda.

---

## H2: Impacto del Tipo de Promoción en las Ventas

> **Algunos tipos de promociones generan mayores incrementos en el volumen de ventas que otros dentro de una misma categoría de productos.**

### Motivo

Las promociones representan una de las principales herramientas para incentivar el consumo. Sin embargo, no todas producen el mismo efecto sobre las ventas. Analizar el impacto de cada tipo de promoción permitirá identificar cuáles son más efectivas para aumentar el volumen de ventas y atraer clientes, facilitando la toma de decisiones sobre futuras estrategias comerciales.

---

## H3: Identificación de Segmentos de Clientes con Diferentes Niveles de Fidelidad y Valor Comercial

> **Existen segmentos de clientes con diferentes niveles de fidelidad y valor comercial, identificables mediante patrones de frecuencia de compra, recencia y gasto promedio.**

### Motivo

Los clientes presentan comportamientos de consumo distintos. Identificar segmentos con características similares permitirá comprender mejor sus hábitos de compra y diseñar estrategias de fidelización más efectivas. Este análisis facilitará la personalización de promociones y acciones comerciales orientadas a fortalecer la relación con los clientes más valiosos para el restaurante.

---

# Tabla Resumen de Hipótesis

| ID | Hipótesis | Dimensión Analizada | KPI Asociado | Enfoque Analítico |
|----|-----------|--------------------|-------------|------------------|
| **H1** | Variación temporal de la demanda por categoría | Temporal + Categoría | Volumen mensual de ventas por categoría / Crecimiento mensual | Series Temporales / Estacionalidad |
| **H2** | Impacto del tipo de promoción en las ventas | Promoción + Producto | Incremento de ventas por promoción / Número de transacciones | Correlación / Comparación |
| **H3** | Segmentación de clientes según fidelidad y valor comercial | Cliente + Consumo | Frecuencia de compra / Ticket promedio / Recencia | Segmentación RFM / Clustering |

---

# Explicación Detallada de Hipótesis

## H1: Variación Temporal de la Demanda por Categoría

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `mes_venta` | INT | Mes en que ocurre la transacción |
| **Dependiente** | `volumen_ventas` | DECIMAL | Total de ventas registradas |
| **Control** | `categoria_producto` | VARCHAR | Categoría del producto vendido |
| **Control** | `promocion_activa` | BOOLEAN | Existencia de promoción durante el período |

### Estrategia de Validación

- Agrupar ventas por categoría y mes.
- Comparar variaciones intermensuales.
- Identificar tendencias de crecimiento o disminución.
- Detectar patrones estacionales recurrentes.

### Criterios de Aceptación

- Existencia de diferencias significativas entre períodos.
- Patrones de comportamiento repetitivos a lo largo del tiempo.
- Categorías con comportamientos estacionales claramente identificables.

---

## H2: Impacto del Tipo de Promoción en las Ventas

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `tipo_promocion` | VARCHAR | Tipo de promoción aplicada |
| **Dependiente** | `volumen_ventas` | DECIMAL | Cantidad de ventas generadas |
| **Control** | `categoria_producto` | VARCHAR | Categoría del producto promocionado |
| **Control** | `periodo_promocion` | DATE | Fecha de vigencia de la promoción |

### Estrategia de Validación

- Comparar ventas obtenidas por cada tipo de promoción.
- Analizar el incremento de ventas antes y durante la promoción.
- Evaluar diferencias entre promociones aplicadas a una misma categoría.
- Identificar promociones con mayor capacidad de atracción de clientes.

### Criterios de Aceptación

- Diferencias significativas entre tipos de promociones.
- Incrementos medibles en el volumen de ventas.
- Evidencia de promociones más efectivas que otras.

---

## H3: Identificación de Segmentos de Clientes con Diferentes Niveles de Fidelidad y Valor Comercial

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `segmento_cliente` | VARCHAR | Grupo de clientes identificado |
| **Dependiente** | `valor_comercial` | DECIMAL | Valor económico generado por el cliente |
| **Control** | `frecuencia_compra` | INT | Número de compras realizadas |
| **Control** | `ticket_promedio` | DECIMAL | Gasto promedio por compra |
| **Control** | `recencia_compra` | INT | Tiempo transcurrido desde la última compra |

### Estrategia de Validación

- Aplicar segmentación RFM (Recencia, Frecuencia y Valor Monetario).
- Identificar grupos de clientes con comportamientos similares.
- Comparar niveles de fidelidad entre segmentos.
- Analizar diferencias en frecuencia de compra y gasto promedio.

### Criterios de Aceptación

- Existencia de segmentos claramente diferenciados.
- Patrones de fidelidad identificables.
- Diferencias significativas en frecuencia y gasto entre segmentos.

---

# Conclusión

Las hipótesis propuestas permiten analizar el comportamiento comercial del restaurante desde tres perspectivas complementarias: temporalidad del consumo, efectividad de las promociones y segmentación de clientes. Su validación contribuirá a transformar los datos operativos en información estratégica para apoyar la toma de decisiones, optimizar campañas promocionales, mejorar la gestión comercial y fortalecer la fidelización de clientes.
