# 📊 Análisis de Clientes y Comportamiento de Uso — ConnectaTel

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/addath/ConnectaTel/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb)

## 🎯 Objetivo del proyecto

Evaluar el comportamiento de consumo, la calidad de los datos y la segmentación de clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta **2024**. El análisis permite construir perfiles estadísticos de uso, detectar anomalías y *outliers*, y generar recomendaciones comerciales accionables para retención y mejora de planes.

---

## 📁 Estructura del repositorio

```text
ConnectaTel/
├── datasets/
│   ├── plans.csv                                  # Catálogo de planes y tarifas (2 filas, 8 columnas)
│   ├── users.csv                                  # Información demográfica y contractual (4,000 filas, 8 columnas)
│   └── usage.csv                                  # Registro de llamadas y mensajes 2024 (40,000 filas, 6 columnas)
├── S7_Version_Estudiante_Project_ConnectaTel.ipynb # Notebook completo con código, gráficos e insights
└── README.md                                      # Documentación del proyecto y guía de reproducción
```

---

## 🗂️ Datasets utilizados

| Archivo | Filas | Columnas | Descripción |
| --- | ---: | ---: | --- |
| [`datasets/plans.csv`](datasets/plans.csv) | 2 | 8 | Planes actuales (`Basico` US$12/mes y `Premium` US$25/mes), cuotas incluidas (minutos, mensajes, GB) y costos por excedente. |
| [`datasets/users.csv`](datasets/users.csv) | 4,000 | 8 | Identificador (`user_id`), nombre, edad (`age`), ciudad (`city`), fecha de registro (`reg_date`), plan contratado (`plan`) y fecha de baja (`churn_date`). |
| [`datasets/usage.csv`](datasets/usage.csv) | 40,000 | 6 | Eventos de uso de 2024 (`type`: `call` o `text`), fecha (`date`), duración de llamadas en minutos (`duration`) y longitud de mensajes (`length`). |

---

## 🧩 Etapas del análisis realizadas

1. **Carga y exploración inicial (Paso 1):** Carga de los tres datasets, inspección de dimensiones (`.shape`), tipos de datos (`.info()`) y vista preliminar (`.head()`).
2. **Identificación de problemas de calidad de datos (Paso 2):**
   - Conteo y proporción de valores nulos (`city`, `churn_date`, `date`, `duration`, `length`).
   - Detección de valores *sentinel* (`age = -999` en 55 filas / 1.38%; `city = "?"` en 96 filas / 2.40%).
   - Validación de fechas y detección de fechas futuras imposibles (`reg_date` en `2026` en 40 filas / 1.00%).
3. **Limpieza básica de datos (Paso 3):**
   - Imputación de `-999` en `age` con la mediana de edades válidas (`48.0` años).
   - Estandarización de `"?"` en `city` como `pd.NA` (total: 565 nulos / 14.13%).
   - Marcado de fechas futuras (`2026`) en `reg_date` como `pd.NaT`.
   - Verificación **MAR (*Missing At Random*)** en `usage['duration']` y `usage['length']` respecto a `type`, confirmando que deben conservarse nulos.
4. **Agregación y estadísticas por usuario (Paso 4):** Construcción de `user_profile` agregando `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada` por `user_id` y combinando con `users` (`left join` para conservar los 4,000 clientes).
5. **Visualización de distribuciones y detección de outliers (Paso 5):**
   - Histogramas por plan (`Basico` vs `Premium`) para `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
   - Boxplots y cálculo de límites superiores con el método **IQR** (`Q3 + 1.5 × IQR`) con justificación de negocio para conservar los *outliers* legítimos y auditar registros de `120.0` min.
6. **Segmentación de clientes (Paso 6):**
   - **Por nivel de uso (`grupo_uso`):** `Bajo uso` (19.48%), `Uso medio` (73.58%) y `Alto uso` (6.95%).
   - **Por edad (`grupo_edad`):** `Joven` (19.00%), `Adulto` (50.45%) y `Adulto Mayor` (30.55%).
   - Visualización con gráficos de conteo anotados.
7. **Análisis ejecutivo y recomendaciones (Paso 7):** Síntesis para *stakeholders* con hallazgos clave sobre paridad de consumo entre planes, riesgo de *churn* en el segmento de Alto uso (`14.03%`) y oportunidades de rediseño comercial.

---

## 🔍 Hallazgos principales

- **Distribución de planes:** `64.88%` en plan `Basico` (`2,595` usuarios) y `35.12%` en plan `Premium` (`1,405` usuarios), con una tasa global de *churn* de `11.65%` (`466` clientes).
- **Consumo casi idéntico entre planes:** El uso promedio de mensajes (`~5.5`), llamadas (`~4.5`) y minutos (`~23.3` min) no difiere significativamente entre `Basico` y `Premium`, y está muy por debajo de las cuotas incluidas.
- **Oportunidad prioritaria:** El `66.55%` (`185` usuarios) del segmento **Alto uso** sigue en el plan `Basico` y registra la mayor tasa de cancelación (`14.03%`), siendo el foco principal para campañas de retención y *upselling*.

---

## ▶️ Cómo ejecutar el notebook

### Opción 1: Abrir directamente en Google Colab (recomendado)

Haz clic en el botón **Open in Colab** al inicio de este README (o abre [`S7_Version_Estudiante_Project_ConnectaTel.ipynb`](S7_Version_Estudiante_Project_ConnectaTel.ipynb) en Colab). El notebook carga automáticamente los archivos CSV desde `datasets/` en local o desde este repositorio en GitHub si se ejecuta en Colab sin clonar.

### Opción 2: Reproducción local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/addath/ConnectaTel.git
   cd ConnectaTel
   ```
2. Crea y activa un entorno virtual e instala las dependencias:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # En Windows: .venv\Scripts\activate
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Inicia Jupyter Notebook o JupyterLab y ejecuta todas las celdas:
   ```bash
   jupyter notebook S7_Version_Estudiante_Project_ConnectaTel.ipynb
   ```