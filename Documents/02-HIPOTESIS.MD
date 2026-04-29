# Hipótesis Analíticas - Proyecto de Analítica de Datos (CPAD010)

**Componente Curricular:** Proyecto de Analítica de Datos  
**Integrantes:** Gabriel Torres, Cristhofer Gonzales, Miguel Arias
**Código:** CPAD010  
**Carrera:** Ingeniería en Sistemas de Información  
**Semestre:** Noveno | **Año:** Quinto  
**Caso de Estudio:** Analítica de Consumo y Rentabilidad Comercial en Restaurante  

---

# Tabla de Contenidos

1. [Hipótesis del Proyecto](#hipótesis-del-proyecto)  
2. [Tabla Resumen de Hipótesis](#tabla-resumen-de-hipótesis)  
3. [Explicación Detallada de Hipótesis](#explicación-detallada-de-hipótesis)  
4. [Conclusión](#conclusión)  

---

# Hipótesis del Proyecto

Con base en el problema analítico planteado, se formulan las siguientes hipótesis orientadas a identificar patrones de comportamiento comercial, evaluar la efectividad de estrategias promocionales y determinar oportunidades de crecimiento rentable dentro del restaurante.

## H1: Variación Temporal de la Demanda

> **La demanda de ciertas categorías de productos presenta variaciones significativas según el mes del año, generando patrones estacionales de consumo que impactan directamente en la planificación comercial, operativa y de inventario del restaurante.**

**Motivo:**  
Esta hipótesis busca identificar patrones de consumo a lo largo del tiempo, permitiendo anticipar temporadas de alta o baja demanda en categorías específicas del menú. Su validación facilitará la optimización de compras, la reducción de desperdicios, una mejor gestión de inventario y el diseño de estrategias comerciales alineadas con la estacionalidad del mercado.

---

## H2: Respuesta Segmentada a Promociones

> **Determinados segmentos de clientes presentan una mayor respuesta positiva ante tipos específicos de promociones comerciales, influyendo significativamente en la conversión de ventas, frecuencia de compra y ticket promedio.**

**Motivo:**  
No todos los clientes reaccionan de la misma manera ante las promociones. Analizar esta relación permitirá segmentar mejor el mercado, diseñar campañas promocionales personalizadas y enfocar recursos comerciales en estrategias con mayor probabilidad de éxito, mejorando la conversión de ventas y la fidelización del cliente.

---

## H3: Identificación de Segmentos de Alto Valor

> **Existen segmentos de clientes con mayor potencial de rentabilidad económica para el restaurante, caracterizados por una mayor frecuencia de compra, ticket promedio superior y preferencia por categorías de productos de mayor margen comercial, que actualmente no están siendo aprovechados estratégicamente.**

**Motivo:**  
El objetivo es identificar perfiles de clientes que generan mayor valor económico para el negocio. Esto permitirá orientar estrategias de fidelización, promociones exclusivas y decisiones comerciales enfocadas en segmentos con mayor retorno de inversión, incrementando la rentabilidad global del restaurante.

---

# Tabla Resumen de Hipótesis

| ID | Hipótesis | Dimensión Analizada | KPI Asociado | Enfoque Analítico |
|----|-----------|--------------------|-------------|------------------|
| **H1** | Variación temporal de la demanda por categoría | Temporal + Categoría | Crecimiento mensual por categoría / Volumen mensual de ventas | Series temporales / Estacionalidad |
| **H2** | Respuesta diferenciada a promociones por segmento | Cliente + Promoción | Tasa de conversión por promoción / Ticket promedio | Segmentación / Correlación |
| **H3** | Identificación de segmentos de alto valor comercial | Cliente + Consumo | Rentabilidad por segmento / Frecuencia de compra | Clustering / Segmentación RFM |

---

# Explicación Detallada de Hipótesis

## H1: Variación Temporal de la Demanda

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `mes_venta` | INT | Mes en que ocurre la transacción |
| **Dependiente** | `volumen_ventas` | DECIMAL | Total vendido por categoría |
| **Control** | `categoria_producto` | VARCHAR | Categoría del producto |
| **Control** | `promocion_activa` | BOOLEAN | Existencia de promoción en el período |

### Estrategia de Validación

- Comparación mensual de ventas por categoría  
- Análisis de tendencias históricas  
- Identificación de patrones estacionales  
- Comparación intermensual de crecimiento o decrecimiento  

### Criterios de Aceptación

- Variaciones significativas entre períodos  
- Tendencias recurrentes en categorías específicas  
- Patrones estacionales claramente identificables  

---

## H2: Respuesta Segmentada a Promociones

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `tipo_promocion` | VARCHAR | Tipo de promoción aplicada |
| **Dependiente** | `conversion_compra` | BOOLEAN | Compra realizada tras promoción |
| **Control** | `segmento_cliente` | VARCHAR | Perfil del cliente |
| **Control** | `monto_compra` | DECIMAL | Valor de compra generado |

### Estrategia de Validación

- Comparación de conversiones por tipo de promoción  
- Segmentación de clientes por comportamiento  
- Evaluación de ticket promedio por promoción  
- Medición del ROI promocional  

### Criterios de Aceptación

- Diferencias significativas entre segmentos  
- Incremento medible en conversión  
- Rentabilidad positiva de promociones específicas  

---

## H3: Identificación de Segmentos de Alto Valor

### Variables Involucradas

| Tipo de Variable | Nombre | Tipo de Dato | Descripción |
|---|---|---|---|
| **Independiente** | `segmento_cliente` | VARCHAR | Perfil comercial del cliente |
| **Dependiente** | `rentabilidad_segmento` | DECIMAL | Margen económico generado |
| **Control** | `frecuencia_compra` | INT | Número de compras por cliente |
| **Control** | `ticket_promedio` | DECIMAL | Gasto promedio por compra |

### Estrategia de Validación

- Segmentación RFM (Recencia, Frecuencia y Valor Monetario)  
- Clustering de perfiles de compra  
- Análisis de rentabilidad por segmento  
- Relación entre frecuencia de compra y ticket promedio  

### Criterios de Aceptación

- Segmentos claramente diferenciados  
- Existencia de grupos de alto valor comercial  
- Oportunidades estratégicas de fidelización detectadas  

---

# Conclusión

Las hipótesis formuladas orientan el proyecto hacia un análisis multidimensional del comportamiento comercial del restaurante, integrando variables temporales, promocionales y demográficas para transformar datos operativos en inteligencia de negocio. Su validación permitirá fundamentar decisiones estratégicas orientadas a la optimización comercial, mejora de la experiencia del cliente y aumento de la rentabilidad del negocio.