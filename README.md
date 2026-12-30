# 📊 Análisis de Clientes y Comportamiento de Uso — ConnectaTel

[![Open Base Notebook In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/addath/ConnectaTel/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb) **Análisis Base (Sprint 7)**  
[![Open Churn Notebook In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/addath/ConnectaTel/blob/main/02_Analisis_Profundo_Churn_ConnectaTel.ipynb) **Análisis Profundo de Churn (Nuevo)**

## 🎯 Objetivo del proyecto

Evaluar el comportamiento de consumo, la calidad de los datos, la segmentación de clientes y las dinámicas de cancelación (*churn*) de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta **2024**. El análisis permite construir perfiles estadísticos de uso, detectar anomalías y *outliers*, cuantificar la pérdida de ingresos recurrentes (MRR) por segmento y generar recomendaciones comerciales accionables para retención y mejora de planes.

---

## 📁 Estructura del repositorio

```text
ConnectaTel/
├── datasets/
│   ├── plans.csv                                  # Catálogo de planes y tarifas (2 filas, 8 columnas)
│   ├── users.csv                                  # Información demográfica y contractual (4,000 filas, 8 columnas)
│   └── usage.csv                                  # Registro de llamadas y mensajes, ene–jun 2024 (40,000 filas, 6 columnas)
├── S7_Version_Estudiante_Project_ConnectaTel.ipynb # Notebook base: limpieza, EDA, outliers, segmentación e insights
├── 02_Analisis_Profundo_Churn_ConnectaTel.ipynb    # Notebook avanzado: auditoría de churn_date, MRR, geografía, edad, uso, evolución temporal y pruebas estadísticas
└── README.md                                      # Documentación del proyecto y guía de reproducción
```

---

## 🗂️ Datasets utilizados

| Archivo | Filas | Columnas | Descripción |
| --- | ---: | ---: | --- |
| [`datasets/plans.csv`](datasets/plans.csv) | 2 | 8 | Planes actuales (`Basico` US$12/mes y `Premium` US$25/mes), cuotas incluidas (minutos, mensajes, GB) y costos por excedente. |
| [`datasets/users.csv`](datasets/users.csv) | 4,000 | 8 | Identificador (`user_id`), nombre, edad (`age`), ciudad (`city`), fecha de registro (`reg_date`), plan contratado (`plan`) y fecha de baja (`churn_date`). |
| [`datasets/usage.csv`](datasets/usage.csv) | 40,000 | 6 | Eventos de uso de **enero a junio de 2024** (`type`: `call` o `text`), fecha (`date`), duración de llamadas en minutos (`duration`) y longitud de mensajes (`length`). |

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
   - Anulación de `30` duraciones exactas de `120.0` min (`16` en mensajes y `14` en llamadas), conservando las filas.
   - Documentación de `10,078` usos (`25.2%`, `1,262` clientes) con fecha anterior al registro. Se conservan; la causa no está confirmada.
4. **Agregación y estadísticas por usuario (Paso 4):** Construcción de `user_profile` agregando `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada` por `user_id` y combinando con `users` (`left join` para conservar los 4,000 clientes).
5. **Visualización de distribuciones y detección de outliers (Paso 5):**
   - Histogramas por plan (`Basico` vs `Premium`) para `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
   - Boxplots y cálculo de límites superiores con el método **IQR** (`Q3 + 1.5 × IQR`) con justificación de negocio para conservar los *outliers* legítimos.
6. **Segmentación de clientes (Paso 6):**
   - **Por nivel de uso (`grupo_uso`):** `Bajo uso` (19.48%), `Uso medio` (73.58%) y `Alto uso` (6.95%).
   - **Por edad (`grupo_edad`):** `Joven` (19.00%), `Adulto` (50.45%) y `Adulto Mayor` (30.55%).
   - Visualización con gráficos de conteo anotados.
   - Comparación de las cifras clave con y sin los registros problemáticos.
7. **Análisis ejecutivo y recomendaciones (Paso 7):** Síntesis para *stakeholders* con hallazgos clave sobre paridad de consumo entre planes, riesgo de *churn* en el segmento de Alto uso (`14.03%`) y oportunidades de rediseño comercial.

---

## 🔍 Hallazgos principales

### Análisis base ([`S7_Version_Estudiante_Project_ConnectaTel.ipynb`](S7_Version_Estudiante_Project_ConnectaTel.ipynb))
- **Distribución de planes:** `64.88%` en plan `Basico` (`2,595` usuarios) y `35.12%` en plan `Premium` (`1,405` usuarios), con una tasa global de *churn* de `11.65%` (`466` clientes).
- **Consumo casi idéntico entre planes:** El uso promedio de mensajes (`~5.5`), llamadas (`~4.5`) y minutos (`~22.4` min) no difiere significativamente entre `Basico` y `Premium`, y está muy por debajo de las cuotas incluidas.
- **Oportunidad de *upselling*:** El `66.55%` (`185` usuarios) del segmento **Alto uso** sigue en el plan `Basico`.

### Análisis profundo de Churn ([`02_Analisis_Profundo_Churn_ConnectaTel.ipynb`](02_Analisis_Profundo_Churn_ConnectaTel.ipynb))
- **Auditoría y recuperación de `churn_date`:** Las `466` fechas de baja estaban codificadas como marcas Unix en nanosegundos con notación científica europea (`1,71832E+18`), recuperándose el 100% entre **junio y diciembre de 2024** (mientras `usage.csv` cubre **enero–junio 2024**). También se detectaron `46` casos con `churn_date < reg_date` y `31` usuarios (`50` eventos) con uso en junio posterior a su fecha de baja.
- **Asimetría financiera (MRR perdido):** Aunque las tasas de churn son similares entre `Premium` (`11.96%`) y `Basico` (`11.48%`), **`Premium` concentra el `54.01%` del MRR perdido** (`US$4,200/mes` de un total de `US$7,776/mes` o `US$93,312/año` en ARR). Es casi su mismo peso en el ingreso total (`53.01%`): se debe a su precio, no a que cancele más.
- **Foco geográfico:** **CDMX** lidera el churn con **`14.38%`** (`US$1,741/mes` perdidos, `22.4%` del total) frente a **GDL (`8.67%`)**, una brecha de `+5.71 pp` (`p = 0.0048` nominal), de forma consistente tanto en `Basico` (`14.35%`) como en `Premium` (`14.45%`).
- **Pista por edad, sin confirmar:** Al desagregar por décadas, el churn más alto está en **`40–49` (`13.69%`)** y **`50–59` (`14.46%`)** —con **`14.06%`** consolidado en `40–59` años (`US$3,074/mes` perdidos)— frente al mínimo de **`30–39` (`9.35%`)**. El valor `p = 0.0239` no se sostiene al corregir por las 9 pruebas realizadas (`p ≈ 0.22`).
- **Señal no concluyente `Plan × Uso`:** **`Premium + Alto uso`** tiene la tasa más alta observada (**`17.20%`**), pero son solo `16` bajas entre `93` clientes (IC 95%: `10.88%`–`26.13%`). La diferencia con el resto (`11.52%`) no es estadísticamente significativa (Fisher `p = 0.10`). Conviene vigilarlo con más datos.
- **Evolución temporal y antigüedad:** Ritmo promedio de **`1.75%` mensual** en H2 2024 (`58`–`78` bajas/mes), transversal a las cohortes `2022–2024` y con una antigüedad mediana al cancelar de **`16.3` meses** (`494.5` días).
- **Validación estadística (Señal vs. Ruido):** El consumo de voz y SMS en H1 2024 no predice por sí solo el churn de H2 2024 (`p > 0.43`), evidenciando la necesidad de incorporar **consumo de datos (GB)**, **facturación/excedentes** y **soporte/NPS** para futuros modelos predictivos.

---

## ▶️ Cómo ejecutar los notebooks

### Opción 1: Abrir directamente en Google Colab (recomendado)

Haz clic en cualquiera de los botones **Open in Colab** al inicio de este README. Ambos notebooks cargan automáticamente los archivos CSV desde `datasets/` en local o desde este repositorio en GitHub si se ejecutan en Colab sin clonar.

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
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. Inicia Jupyter Notebook o JupyterLab y ejecuta los notebooks:
   ```bash
   jupyter notebook
   ```