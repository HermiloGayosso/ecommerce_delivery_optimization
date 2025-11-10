# Requerimientos de Negocio - Optimización de Entregas en CDMX

**Proyecto:** Reducción de Devoluciones y Mejora de Eficiencia Logística  
**Stakeholder:** Gerente de Operaciones Logísticas - Ana Torres  
**Fecha:** 10 de abril de 2025  
**Analista:** Hermilo Gayosso  
**Alcance:** Ciudad de México (16 alcaldías) + Zona Metropolitana

---

## 1. Problema de Negocio
- **28%** de los pedidos se devuelven por **retraso > 2 días hábiles**  
- **15%** adicional por **entregas fallidas** (no había nadie, dirección incorrecta)  
- Costo promedio por devolución: **$250 MXN**  
- Costo por intento fallido: **$180 MXN**  
- **Impacto anual estimado:** **+$18.4M MXN** en pérdidas logísticas  
- **Saturación en horarios pico (18:00–21:00)** y alcaldías como Iztapalapa, Gustavo A. Madero

---

## 2. Objetivo SMART
> **Reducir el % de devoluciones por retraso de 28% a <8% y las entregas fallidas de 15% a <5% en 4 meses, aumentando el OTD a >90%**

---

## 3. KPIs Clave (Tablero de 3 hojas)

### Hoja 1: Operaciones Diarias
| KPI | Fórmula | Meta |
|-----|--------|------|
| **On-Time Delivery (OTD)** | Pedidos entregados ≤ fecha prometida / Total | >90% |
| **First Attempt Success Rate (FASR)** | Entregas exitosas en 1er intento / Total | >95% |
| **Tasa de Devolución por Retraso** | Devoluciones con retraso >2 días / Total | <8% |
| **Tasa de Entregas Fallidas** | Intentos fallidos / Total intentos | <5% |
| **Lead Time Promedio (horas)** | AVG(actual_delivery - pickup_time) | <36 horas |

### Hoja 2: Eficiencia por Alcaldía
| KPI | Fórmula | Meta |
|-----|--------|------|
| **Índice de Saturación por Alcaldía** | Pedidos / Capacidad de repartidores (por hora) | <1.2 |
| **Costo Logístico por Pedido** | Costo total (combustible + personal + intentos) / Pedidos | <$120 MXN |
| **Tasa de Reprogramación** | Pedidos reprogramados / Total | <10% |

### Hoja 3: Predicción y Capacidad
| KPI | Fórmula | Meta |
|-----|--------|------|
| **Precisión de Predicción de Demanda** | 1 - (ABS(real - predicho) / real) | >85% |
| **Utilización de Flota** | Horas activas / Horas disponibles | 75–85% |
| **Tasa de Rotación de Repartidores** | Repartidores que dejan el turno / Total | <12% mensual |

---

## 4. Fuentes de Datos (Múltiples orígenes)

| Fuente | Tipo | Frecuencia | Campos clave |
|-------|------|-----------|-------------|
| **Sistema ERP (SAP)** | CSV / API | Diario | `order_id`, `customer_id`, `pickup_time`, `weight_kg`, `volume_m3`, `promised_date` |
| **GPS Repartidores (Wialon)** | JSON vía API | Cada 5 min | `driver_id`, `lat`, `lng`, `timestamp`, `status` |
| **NYC Taxi (simula tráfico CDMX)** | Parquet público | Histórico | `pickup_datetime`, `dropoff_datetime`, `PULocationID` |
| **Catastro CDMX (alcaldías)** | Shapefile / CSV | Estático | `alcaldia`, `poligono`, `densidad_poblacional` |
| **Clima (OpenWeather)** | API | Horaria | `temp`, `precipitation`, `wind_speed` |
| **Encuestas NPS Post-Entrega** | Google Forms | Diario | `order_id`, `nps_score`, `reason` |

---

## 5. Reglas de Negocio (Complejas)

| Regla | Descripción |
|------|------------|
| **Promesa de Entrega** | `pickup_time + estimated_hours` (horas, no días) |
| **estimated_hours** | Base: 24h + buffer por alcaldía + tráfico + clima + peso + volumen |
| **Buffer por Alcaldía** | Coyoacán: +6h, Iztapalapa: +12h, Cuajimalpa: +18h, etc. |
| **Tráfico (NYC Taxi simulado)** | Si viajes en zona > promedio +30% → +4h |
| **Clima** | Lluvia > 5mm/h → +3h; Temp > 35°C → +2h |
| **Peso >15kg o Volumen >3m³** | Requiere 2 repartidores → +8h |
| **Horario Nocturno (22:00–06:00)** | No se entregan pedidos >5kg → reprogramar |
| **Intentos Máximos** | 3 intentos → después: devolución automática |
| **Dirección Incompleta** | faltan calle/num/ext → intento fallido automático |
| **Zona Restringida** | Algunas colonias de Iztapalapa: solo 09:00–17:00 |

---

## 6. Mapeo de Zonas (NYC → CDMX)
> **Durante el ETL, transformaremos zonas de NYC a alcaldías de CDMX**

| NYC Zone | → | Alcaldía CDMX | Buffer Base |
|---------|---|--------------|-------------|
| Manhattan | → | Cuauhtémoc, Miguel Hidalgo | +6h |
| Brooklyn | → | Iztapalapa, Gustavo A. Madero | +12h |
| Queens | → | Álvaro Obregón, Tlalpan | +10h |
| Bronx | → | Venustiano Carranza, Azcapotzalco | +8h |
| Staten Island | → | Xochimilco, Tláhuac | +18h |

---

## 7. Preguntas Clave (PO Mode - Análisis Profundo)

1. ¿Cuáles son las **alcaldías con mayor tasa de intentos fallidos**?  
2. ¿Existe **correlación entre clima, tráfico y retrasos**?  
3. ¿Qué **horarios y alcaldías saturan la capacidad** de repartidores?  
4. ¿Cómo impacta el **peso/volumen en la tasa de reprogramación**?  
5. ¿Podemos **predecir demanda por alcaldía y hora** con >85% precisión?  
6. ¿Qué **rutas óptimas** se pueden sugerir con datos GPS?  
7. ¿Cómo influye el **NPS en la recompra** por alcaldía?  
8. ¿Qué **incentivos reducen la rotación de repartidores** en zonas críticas?

---

## 8. Acciones Propuestas (Roadmap)

| Fase | Acción | Herramienta |
|------|-------|------------|
| 1 | ETL multi-fuente + mapeo NYC→CDMX | Python, Airflow, BigQuery |
| 2 | Modelo de predicción de demanda | Prophet / Linear Regression |
| 3 | Dashboard interactivo 3 hojas | Power BI / Tableau |
| 4 | Alertas automáticas (retrasos, saturación) | Power BI + Power Automate |
| 5 | Simulación de escenarios (qué pasaría si...) | Python + Streamlit |

---

**Pipeline Futuro (Complejo):**  
`API SAP → S3 → Spark → BigQuery → dbt → Power BI → Alertas`

---

**Próximos pasos técnicos:**  
- [ ] Generar 200,000 pedidos simulados (CDMX)  
- [ ] Integrar datos de tráfico (NYC Taxi)  
- [ ] Mapear zonas en ETL  
- [ ] Validar con Great Expectations  
- [ ] Modelado estrella en BigQuery  