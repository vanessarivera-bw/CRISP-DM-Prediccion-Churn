<div align="center">

# 📡 Predicción de Fuga de Clientes (*Churn*) con CRISP-DM

**Modelado predictivo de clasificación binaria sobre el dataset *Telco Customer Churn* (IBM) para identificar clientes en riesgo de cancelación y priorizar estrategias de retención.**

![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-CRISP--DM-0969da?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-IBM%20Telco%20%7C%207%2C043%20Clientes-20beff?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Lenguaje-R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Mejor Modelo](https://img.shields.io/badge/Mejor%20Modelo-Regresión%20Logística%20(AUC%200.839)-8250df?style=for-the-badge)

</div>

---

## 📌 Descripción del Proyecto

Retener a un cliente resulta significativamente más rentable que adquirir uno nuevo. Este proyecto aplica las seis fases de la metodología **CRISP-DM (*Cross-Industry Standard Process for Data Mining*)** sobre el conjunto de datos **Telco Customer Churn** (IBM, vía Kaggle) para construir y evaluar modelos de clasificación binaria capaces de predecir si un cliente cancelará su servicio (`Churn = Yes`).

### ❓ Pregunta de Investigación

> **¿Es posible predecir si un cliente cancelará su servicio (*churn*) a partir de sus datos demográficos, su tipo de contrato, los servicios que tiene contratados y su información de facturación?**

### 🎯 Objetivo General

Construir, comparar y evaluar modelos de clasificación (**Regresión Logística** y **Random Forest**) para predecir la fuga de clientes e identificar las variables con mayor peso en la decisión de cancelación.

---

## 🔄 Flujo Metodológico (CRISP-DM)

```mermaid
flowchart LR
    A["1. Comprensión del Negocio<br/>Reducir pérdida de ingresos<br/>mediante retención focalizada"] --> B["2. Comprensión de Datos<br/>7,043 clientes × 21 variables<br/>EDA y auditoría de calidad"]
    B --> C["3. Preparación<br/>7,032 registros · 18 predictoras<br/>Split estratificado 80/20"]
    C --> D["4. Modelado<br/>Regresión Logística vs.<br/>Random Forest (500 árboles)"]
    D --> E["5. Evaluación<br/>Test (n = 1,407)<br/>Ganador: Logística (AUC 0.839)"]
    E --> F["6. Despliegue<br/>Sistema mensual de alerta<br/>y priorización de retención"]
```

---

## 🗂️ Comprensión y Preparación de los Datos

### Perfil del Dataset y Variables
* **Fuente:** *Telco Customer Churn* (IBM Cognos Analytics / Kaggle) — **7,043 registros** y **21 variables**.
* **Variable objetivo:** `Churn` (binaria: **26.6% `Yes`** / **73.4% `No`**).
* **Variables excluidas:**
  * `customerID`: identificador único sin valor predictivo.
  * `TotalCharges`: colineal con `tenure × MonthlyCharges` y con **11 valores vacíos** (todos en clientes nuevos con `tenure = 0`).

| Grupo | Variables principales | Tipo | Función |
| :--- | :--- | :--- | :--- |
| **Objetivo** | `Churn` (`Yes` / `No`) | Categórica binaria | Objetivo |
| **Facturación** | `tenure` (meses), `MonthlyCharges` (USD) | Numérica | Predictora |
| **Contractuales** | `Contract`, `PaymentMethod`, `PaperlessBilling` | Categórica | Predictora |
| **Servicios** | `InternetService`, `OnlineSecurity`, `TechSupport`, etc. *(10 variables)* | Categórica | Predictora |
| **Demográficas** | `gender`, `SeniorCitizen`, `Partner`, `Dependents` | Categórica / Numérica | Predictora |

### Preprocesamiento
1. **Limpieza:** Eliminación de los 11 registros sin facturación acumulada (`n = 7,032` registros finales; 0 duplicados y sin valores fuera de rango).
2. **Codificación y escalado:** Conversión de variables categóricas a `factor` en R; creación de variables *dummy* (`0/1`) y estandarización de variables numéricas para la Regresión Logística.
3. **Partición estratificada:** División **80% entrenamiento / 20% prueba** (`1,407` clientes en prueba) preservando la proporción real de *churn* (`26.6%`).

---

## 🔍 Hallazgos del Análisis Exploratorio (EDA)

* **Antigüedad (`tenure`):** Correlación de **`-0.354`** con *churn*. Quienes cancelan llevan en promedio **18.0 meses**, frente a **37.7 meses** de quienes permanecen.
* **Cargo mensual (`MonthlyCharges`):** Correlación de **`0.193`**. Quienes cancelan pagan en promedio **$74.4 USD/mes**, frente a **$61.3 USD/mes** de los clientes retenidos.
* **Tipo de contrato (`Contract`):** Tasa de cancelación de **42.7%** en contratos mensuales, **11.3%** en contratos a 1 año y solo **2.8%** en contratos a 2 años.
* **Método de pago (`PaymentMethod`):** **45.3%** de *churn* en clientes con cheque electrónico, frente a **15.3%–19.2%** en el resto de los métodos.
* **Tipo de internet (`InternetService`):** **41.9%** de *churn* en fibra óptica, **19.0%** en DSL y **7.4%** sin servicio de internet.

---

## 🤖 Modelado y Evaluación

Se compararon dos algoritmos sobre el conjunto de prueba (**1,407 clientes**), contrastándolos contra un modelo base (*baseline* que predice siempre `No`: **73.4% Accuracy** y **0.500 AUC-ROC**):

| Métrica | Baseline (`No`) | Random Forest *(500 árboles)* | Regresión Logística *(Ganador)* |
| :--- | :---: | :---: | :---: |
| **Exactitud (Accuracy)** | 73.4% | 77.3% | **80.0%** |
| **Precisión (Precision)** | — | 59.0% | **65.0%** |
| **Sensibilidad (Recall)** | 0.0% | 48.1% | **54.0%** |
| **F1-score** | — | 53.0% | **59.0%** |
| **AUC-ROC** | 0.500 | 0.808 | **0.839** |

### ¿Por qué Regresión Logística como modelo principal?
* **Superioridad consistente:** Superó a Random Forest en las **cinco métricas** evaluadas, indicando que las relaciones principales entre las predictoras y el *churn* son mayoritariamente directas.
* **Interpretabilidad de negocio:** Sus coeficientes permiten cuantificar con claridad cómo cada factor aumenta o reduce la probabilidad de fuga.
* **Rol complementario de Random Forest:** Se conserva para evaluar la **importancia relativa de variables**, confirmando que `tenure` (**24.4%**), `MonthlyCharges` (**22.6%**), `PaymentMethod` (**6.8%**) y `Contract` (**6.2%**) lideran la predicción.

---



## 🚀 Propuesta de Despliegue y Siguientes Pasos

* **Sistema de alerta mensual:** Calcular cada mes la probabilidad de *churn* de los clientes activos con la Regresión Logística para entregar al equipo de retención una lista priorizada de mayor riesgo junto con sus factores detonantes.
* **Uso estratégico del *Recall* (54%):** Dado que un falso negativo implica perder un cliente, el sistema debe operar como herramienta de **priorización de campañas** (descuentos, migración a contratos anuales) y optimizarse ajustando el **umbral de decisión** según el presupuesto de retención.
* **Mantenimiento:** Reentrenar periódicamente el modelo con datos recientes para evitar degradación (*data drift*).

---

## 📚 Referencias

* **IBM. (s. f.).** *CRISP-DM Help Overview*. IBM SPSS Modeler Documentation. [https://www.ibm.com/docs/en/spss-modeler/saas?topic=dm-crisp-help-overview](https://www.ibm.com/docs/en/spss-modeler/saas?topic=dm-crisp-help-overview)
* **IBM Cognos Analytics. (s. f.).** *Telco Customer Churn* [Conjunto de datos]. Kaggle. [https://www.kaggle.com/datasets/blastchar/telco-customer-churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## 👥 Autoras y Créditos Académicos

* **Vanessa Guadalupe Méndez Lara** — *Autora*
* **Vanessa Lizeth Rivera Baez** — *Autora*
* **Asesoría académica:** Lorena López Lozada
* **Institución:** Universidad Veracruzana — Facultad de Estadística e Informática (Región Xalapa)
* **Programa:** Licenciatura en Ingeniería en Ciencia de Datos · *Metodología de la Investigación* (Septiembre de 2026)
