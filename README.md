# Precio internacional del aceite (índice FAO), análisis de serie de tiempo en R

Análisis del índice mensual de precios de los aceites vegetales de la FAO (2014–2016 = 100), entre enero de 2010 y agosto de 2026 (200 observaciones), con datos de la Base de Datos Estadísticos del Banco Central de Chile (serie `F019.PPBA.INP.46A.M`).

![Evolución del índice](graficos/aceite_serie.png)

## Qué hice

- **Validé los datos antes de usarlos.** El código revisa las hojas del Excel, comprueba los encabezados y verifica que haya un dato por mes sin huecos ni repetidos. Si algo falla, se detiene con un error y no sigue con datos corridos.
- **Verifiqué la unidad.** El promedio de 2014–2016 da exactamente 100, lo que confirma la base del índice.
- **Elegí la métrica adecuada para un índice.** La variación en 12 meses se mide en porcentaje y no en puntos, porque la diferencia en puntos depende del nivel de partida y del año base. El notebook lo demuestra con datos de la propia serie.
- **Construí tres gráficos en ggplot2:** la evolución con promedio móvil de 12 meses y los hitos marcados, un mapa de calor año × mes y la variación en 12 meses.
- **Comprobé la estacionalidad con números,** no solo a ojo: calculé el desvío promedio de cada mes respecto del promedio de su año.

## Resultados principales

| | |
|---|---|
| Último dato (ago 2026) | 196,9 puntos, el más alto desde junio de 2022 |
| Máximo | 251,8 puntos en marzo de 2022, tras la invasión rusa a Ucrania |
| Mínimo | 76,6 puntos en noviembre de 2018 |
| Tendencia actual | 29 meses seguidos de alza en 12 meses; +16,4% en agosto de 2026 |
| Estacionalidad | Débil: entre −2,9% (julio) y +3,0% (diciembre) respecto del promedio anual |

![Mapa de calor](graficos/aceite_mapa_calor.png)

![Variación en 12 meses](graficos/aceite_variacion12m.png)

## Cómo ejecutarlo

1. Abre `yanez_serie.ipynb` en Google Colab y cambia el entorno de ejecución a **R**.
2. Sube el archivo `EI_PROD_BAS_AL (Aceite).xlsx`, descargado de la Base de Datos Estadísticos del Banco Central de Chile.
3. Ejecuta todas las celdas.

**Herramientas:** R · tidyverse (dplyr, tidyr, ggplot2) · readxl · scales · Google Colab

---
Tomás Yáñez · Magíster en Economía Aplicada, Universidad del Desarrollo
