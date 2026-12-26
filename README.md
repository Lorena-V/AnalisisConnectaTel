# AnalisisConnectaTel

Proyecto de Análisis Exploratorio de Datos (EDA) y segmentación de clientes desarrollado en Python. A partir de los conjuntos de datos users (4.000 registros) y usage (40.000 registros), este análisis busca evaluar si la estructura actual de planes (Básico y Premium) refleja adecuadamente el comportamiento real de consumo de los usuarios y detectar oportunidades de mejora comercial.

🎯 Objetivos del proyecto

- Diagnosticar y limpiar problemas de calidad de datos (nulos, valores sentinel, fechas fuera de rango e inconsistencias de formato).
- Analizar la distribución demográfica (edad) y los patrones de uso (llamadas y mensajes) entre los planes Básico y Premium.
- Identificar valores atípicos (outliers) que representen perfiles de consumo extremo.
- Proponer recomendaciones estratégicas basadas en evidencia para optimizar la oferta de planes.

⚠️ Calidad y limpieza de datos

churn_date: 3.534 valores nulos (88,35%), por lo que la columna fue descartada del análisis.
city: 469 valores nulos (11,73%), 96 registros con el valor sentinel "?" (2,4%) —reemplazados por pd.NA— e inconsistencias de formato (siglas como GDL/MTY vs. nombres completos como Bogotá/Medellín).
age: presencia de valores sentinel -999, imputados con la mediana (47 años).
reg_date: 40 registros (1%) con año fuera de rango (2026, considerando corte hasta 2024), marcados como NaN.
Dataset usage (40.000 registros)
date: 50 valores nulos (0,13%).
duration y length: 22.076 nulos (55,19%) y 17.896 nulos (44,74%), respectivamente. Mediante verificación MAR (Missing At Random) se confirmó que no faltan al azar, sino que dependen de la variable type: el 99,93% de los nulos en duration corresponden a mensajes (text) y el 99,93% de los nulos en length corresponden a llamadas (call).
Outliers en uso: tanto length (Q3 = 64 vs. máx = 1.490 caracteres) como duration (Q3 = 6,99 vs. máx = 120 minutos) presentan valores extremos que elevan las medias por encima del comportamiento típico.

🔍 Principales hallazgos

- Segmentación por edad:
La distribución de edad es simétrica, con una media de 48,1 años, mediana de 47 años y un rango de 18 a 79 años.
La mayor concentración total de usuarios (en ambos planes) se encuentra entre los 40 y 50 años.
Aunque el Plan Básico (64,88%) supera al Plan Premium (35,13%) en la mayoría de los tramos etarios, el plan Premium presenta una mayor proporción relativa de usuarios mayores de 70 años.
- Segmentación por nivel de uso:
  - Mensajes (cant_mensajes): tanto los usuarios de Básico como los de Premium se concentran principalmente entre los 3 y 8 mensajes, con una cola hacia usuarios intensivos de entre 15 y 17 mensajes.
  - Llamadas y longitud de mensajes: el comportamiento típico se sitúa en una mediana de 3,5 minutos por llamada (promedio: 5,2 min) y 50 caracteres por mensaje (promedio: 52,1), coexistiendo con un pequeño grupo de outliers de alto consumo.

Conclusión clave

- El plan actual no está diferenciando correctamente el comportamiento real de los clientes: los usuarios de Básico y Premium muestran patrones de consumo muy similares en mensajes, mientras que existe una oportunidad clara de captar mejor a los segmentos de alto consumo y a los mayores de 70 años que ya muestran preferencia por Premium.

💡 Recomendaciones

- Redefinir los planes según el consumo real: Ajustar los límites de mensajes y beneficios entre el plan Básico y el Premium para que reflejen mejor el comportamiento de los usuarios, e incorporar paquetes adicionales (add-ons) o un plan escalable enfocado en los segmentos de alto consumo.
- Crear beneficios dirigidos al segmento +70 en Premium: Diseñar una oferta de valor específica para los usuarios mayores de 70 años —como atención prioritaria o paquetes simplificados de voz y mensajes—, capitalizando su mayor preferencia por este plan.

🛠️ Tecnologías utilizadas

- Python 3
- Pandas & NumPy (limpieza, transformación y análisis exploratorio)
- Matplotlib / Seaborn (visualización de datos)
- Google Colab / Jupyter Notebook
