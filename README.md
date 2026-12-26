# Proyecto: Análisis de Segmentación y Consumo en ConnectaTel

Análisis exploratorio de datos (EDA) y segmentación de usuarios en Python para **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia. El proyecto evalúa cómo los clientes utilizan realmente los servicios móviles (llamadas y mensajes), detecta comportamientos atípicos y analiza si los planes actuales diferencian adecuadamente el perfil de consumo.

---

## 🎯 Objetivo del Proyecto

Comprender el comportamiento real de uso de los clientes para identificar patrones de consumo, detectar valores atípicos y evaluar qué segmentos muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

### Preguntas de negocio
- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?

---

## 📂 Estructura del Repositorio

```text
├── data/
│   ├── plans.csv
│   ├── usage.csv
│   └── users_latam.csv
├── notebooks/
│   └── analisis_segmentacion.ipynb
└── README.md
```

---

## 📊 Datasets Utilizados

El planteamiento del proyecto contempla tres fuentes de datos:
- **`plans.csv`**: Planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
- **`users_latam.csv` / `users.csv`** (4.000 registros): Información demográfica y de plan de los clientes (edad, ciudad, fecha de registro, plan contratado, fecha de baja).
- **`usage.csv`** (40.000 registros): Detalle del uso real de servicios: llamadas (`duration`) y mensajes (`length`).

> **Nota:** En este repositorio, el notebook carga directamente `data/users.csv` y `data/usage.csv` mediante sus URLs **Raw** de GitHub.

---

## 🔎 Etapas del Análisis

### 1. Exploración y Limpieza de Datos
- **`users` (4.000 registros):**
  - `churn_date`: 3.534 valores nulos (**88,35%**); columna ignorada para el análisis.
  - `city`: 469 valores nulos (**11,73%**) y 96 registros con el valor sentinel `"?"` (**2,4%**), además de inconsistencias de formato (siglas como GDL/MTY vs. nombres completos como Bogotá/Medellín). El sentinel `"?"` se reemplazó por `pd.NA`.
  - `age`: Valores sentinels `-999` reemplazados por la mediana (**47 años**).
  - `reg_date`: 40 registros (**1%**) con año fuera de rango (`2026`, considerando el corte de datos hasta 2024), marcados como `NaN`.
- **`usage` (40.000 registros):**
  - `date`: 50 valores nulos (**0,13%**).
  - `duration` y `length`: 22.076 (**55,19%**) y 17.896 (**44,74%**) valores nulos, respectivamente. La verificación MAR confirmó que dependen del tipo de registro (`type`): el **99,93%** de los nulos en `duration` corresponden a mensajes (`text`) y el **99,93%** de los nulos en `length` corresponden a llamadas (`call`).
  - **Outliers:** `length` presenta un salto entre Q3 (64) y el valor máximo (1.490 caracteres); `duration` alcanza un máximo de 120 minutos frente a un Q3 de 6,99 minutos.

### 2. Segmentación por Edad
- Distribución simétrica y sin sesgos visibles (media: **48,1 años**, mediana: **47 años**, rango: **18 a 79 años**).
- La mayor concentración total de clientes (Básico y Premium) se encuentra entre los **40 y 50 años**.
- El **Plan Básico (64,88%)** supera al **Plan Premium (35,13%)** en la mayoría de los tramos; sin embargo, dentro de Premium existe una **mayor proporción relativa de usuarios mayores de 70 años**.

### 3. Segmentación por Nivel de Uso
- **Mensajes (`cant_mensajes`):** Tanto en Básico como en Premium se concentran entre **3 y 8 mensajes**, con sesgo a la derecha hacia usuarios intensivos (**15 a 17 mensajes**).
- **Llamadas (`duration` y `length`):** Comportamiento típico de **3,5 minutos por llamada** (mediana; promedio 5,2 min) y **50 caracteres por mensaje** (mediana; promedio 52,1), con extremos de hasta **120 minutos** y **1.490 caracteres**.

---

## 💡 Hallazgos y Recomendaciones

El plan actual no está diferenciando correctamente el comportamiento real de los clientes: los usuarios de Básico y Premium muestran patrones de consumo muy similares en mensajes, mientras que existe una oportunidad clara de captar mejor a los segmentos de alto consumo y a los mayores de 70 años que ya muestran preferencia por Premium.

1. **Redefinir los planes según el consumo real:** Ajustar los límites de mensajes y beneficios entre el plan Básico y el Premium para que reflejen mejor el comportamiento de los usuarios, e incorporar paquetes adicionales (*add-ons*) o un plan escalable enfocado en los segmentos de alto consumo.
2. **Crear beneficios dirigidos al segmento +70 en Premium:** Diseñar una oferta de valor específica para los usuarios mayores de 70 años —como atención prioritaria o paquetes simplificados de voz y mensajes—, capitalizando su mayor preferencia por este plan.

---

## 🛠️ Herramientas Utilizadas

- Jupyter Notebook / Google Colab
- Python: `pandas`, `numpy`, `seaborn`, `matplotlib`

---

## 🚀 Cómo Ejecutar el Notebook y Reproducir el Análisis

### Opción 1: Abrir en Google Colab (Recomendado)
1. Ingresa a la carpeta `notebooks/` y abre `analisis_segmentacion.ipynb`.
2. Haz clic en el botón **"Open in Colab"** en la parte superior del notebook (o súbelo manualmente desde [Google Colab](https://colab.research.google.com/)).
3. El notebook lee los datos directamente desde las URLs **Raw** de GitHub, por lo que no necesitas descargar ni subir archivos manualmente.
4. Ejecuta **Entorno de ejecución → Ejecutar todas**.

```python
import pandas as pd

url_plans = "[https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/plans.csv](https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/plans.csv)"
url_users = "[https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/users_latam.csv](https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/users_latam.csv)"
url_usage = "[https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/usage.csv](https://raw.githubusercontent.com/Lorena-V/AnalisisConnectaTel/main/data/usage.csv)"

plans = pd.read_csv(url_plans)
users = pd.read_csv(url_users)
usage = pd.read_csv(url_usage)
```

### Opción 2: Ejecutar en Local
1. Clona el repositorio:
   ```bash
   git clone [https://github.com/Lorena-V/AnalisisConnectaTel.git](https://github.com/Lorena-V/AnalisisConnectaTel.git)
   cd AnalisisConnectaTel
   ```
2. Instala las dependencias necesarias:
   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```
3. Abre el notebook:
   ```bash
   jupyter notebook notebooks/analisis_segmentacion.ipynb
   ```
4. Ejecuta todas las celdas en orden.
