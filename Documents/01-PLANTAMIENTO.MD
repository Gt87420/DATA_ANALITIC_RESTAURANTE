# Estudio de Caso: Analítica de Consumo y Rentabilidad Comercial en Restaurante

**Componente Curricular:** Proyecto de Analítica de Datos (CPAD010)  
**Integrantes:** Gabriel Torres, Cristhofer Gonzales, Miguel Arias
**Carrera:** Ingeniería en Sistemas de Información  
**Año Académico:** Quinto Año  
**Semestre:** Noveno  
**Modalidad:** Presencial / Por Encuentro  
**Versión del Documento:** 1.0  
**Fecha:** Abril 2026  

---

## Tabla de Contenidos

1. [Introducción y Contexto Empresarial](#1-introducción-y-contexto-empresarial)  
2. [Formulación del Problema Analítico](#2-formulación-del-problema-analítico)  
---

# 1. Introducción y Contexto Empresarial

## 1.1 Escenario

El restaurante **La Felicia**, ubicado en Managua, es un establecimiento gastronómico de tipo casual dining especializado en desayunos, almuerzos ejecutivos, repostería artesanal y bebidas frías y calientes. Durante los últimos años, el negocio ha experimentado un crecimiento sostenido en su volumen de ventas y en la diversidad de su oferta comercial, incorporando nuevas categorías de productos y estrategias promocionales orientadas a incrementar su competitividad en el mercado local.

Como parte de su operación diaria, el restaurante registra información relacionada con transacciones de venta, categorías de productos, promociones aplicadas, métodos de pago y comportamiento general de compra de sus clientes. Sin embargo, esta información permanece distribuida en sistemas transaccionales y registros operativos aislados, limitando su aprovechamiento estratégico.

La administración ha identificado la necesidad de comprender con mayor profundidad **cómo evolucionan las ventas por categoría de producto a lo largo del tiempo**, **qué segmentos de clientes presentan mayor respuesta a promociones comerciales**, y **qué perfiles de consumo generan mayor rentabilidad para el negocio**. Actualmente, estas decisiones se toman principalmente con base en experiencia operativa, sin evidencia analítica sólida que permita validar patrones de comportamiento del mercado.

En este contexto, surge la oportunidad de implementar un sistema de analítica de datos que integre información comercial, temporal y demográfica para generar conocimiento estratégico orientado a la optimización de promociones, segmentación de clientes y maximización de la rentabilidad comercial.

---

## 1.2 Justificación (Tema 1: Analítica de datos en el contexto empresarial)

| Elemento | Descripción |
|----------|-------------|
| **Importancia Empresarial** | La comprensión del comportamiento del consumidor permite diseñar estrategias comerciales más rentables y sostenibles |
| **Toma de Decisiones** | La analítica transforma registros operativos en información estratégica para promociones, segmentación y planificación comercial |
| **Beneficios Esperados** | Optimización de promociones, identificación de segmentos rentables, mejor planificación comercial y aumento de ingresos |
| **Desafíos** | Integración de datos dispersos, estructuración analítica de la información y construcción de indicadores estratégicos |

> **Nota Ética:** Este proyecto promueve el uso responsable de la información comercial, la transparencia en el análisis de datos y la toma de decisiones basada en evidencia, respetando principios de ética profesional, responsabilidad institucional y sostenibilidad empresarial.

---

## 1.3 Casos de Éxito Referenciales

- **Cadena gastronómica FreshBite (México):** Incrementó en un 28% la efectividad de sus promociones segmentadas mediante analítica de comportamiento de compra.  

- **Grupo Food Analytics (Colombia):** Identificó segmentos de clientes de alto valor económico, aumentando en un 19% la rentabilidad promedio por cliente mediante estrategias de personalización comercial.  

- **Restaurante Urban Café (Costa Rica):** Utilizó análisis temporal de ventas para optimizar inventario y reducir desperdicio operativo en un 22%, mejorando su margen neto anual.  

---

# 2. Formulación del Problema Analítico

## 2.1 Problema Central

El restaurante **La Felicia** no cuenta actualmente con un modelo de datos analítico que integre información comercial, temporal y demográfica del comportamiento de sus clientes. Los datos existentes se encuentran distribuidos en sistemas operativos transaccionales (OLTP), lo que dificulta:

1. Identificar tendencias de consumo por categoría de producto a lo largo del tiempo.  
2. Analizar la efectividad real de promociones dirigidas a segmentos específicos de clientes.  
3. Determinar qué perfiles de clientes generan mayor rentabilidad comercial para orientar estrategias de fidelización y crecimiento.  

---

## 2.2 Objetivo del Proyecto

> **Objetivo General:** Diseñar e implementar un **Almacén de Datos Analítico (Data Warehouse)** basado en un esquema dimensional que permita analizar patrones de consumo, validar hipótesis comerciales estratégicas y generar dashboards para apoyar la toma de decisiones en el restaurante.