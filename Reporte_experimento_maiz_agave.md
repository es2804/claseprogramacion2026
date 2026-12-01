# Reporte preliminar del experimento: frass, suelo y crecimiento de maíz y agave

**Archivo revisado:** `Experimentos_Maiz_Agave(1).xlsx`  
**Fecha:** 1 de diciembre de 2026

## Resumen ejecutivo

El Excel organiza un experimento para observar cómo se relacionan el frass —residuo de una mosca— y las mezclas de suelo con el crecimiento de maíz y agave. Se consideran frass húmedo, seco y autoclavado, diferentes porcentajes de aplicación y proporciones de suelo donante. También se registran etapas de desarrollo, altura y lecturas SPAD.

Los datos disponibles muestran crecimiento del maíz hasta la quinta ronda. En una comparación preliminar con 0% de suelo donante y 20% de frass, las plantas con frass seco y autoclavado tuvieron mayor altura media en M5 que las plantas con frass húmedo. Es un resultado inicial: por sí solo no demuestra que el suelo se haya vuelto más fértil. Faltan los resultados de cosecha, mediciones directas del suelo y datos de crecimiento del agave.

## 1. Propósito y conexión con programación

El proyecto busca estudiar si los residuos de una mosca pueden reutilizarse como frass para apoyar el crecimiento vegetal. La informática permite convertir las notas del experimento en datos ordenados, calcular promedios y variabilidad, comparar tratamientos y comunicar los resultados mediante gráficas.

El libro usa la etiqueta **“Frass MSN”**, pero no define la sigla. Por eso, este reporte conserva el nombre del archivo sin afirmar a qué especie de mosca corresponde.

## 2. Explicación de las hojas del Excel

| Hoja | Qué contiene y para qué sirve |
|---|---|
| **Agroecología** | Lista del equipo y datos de contacto. Este reporte no reproduce información personal. |
| **Meta** | Describe la medición de altura: enderezar manualmente la hoja más alta y medir desde el suelo hasta su punta. Incluye referencias científicas. |
| **01_Tratamientos** | Plan de tratamientos para maíz y agave. Registra tipo y porcentaje de frass, porcentaje de suelo donante, número de réplicas, masa por muestra, cantidades para preparar las mezclas y ubicación de las macetas. También genera identificadores de réplica. |
| **02_Suelos** | Calcula cantidades de suelo degradado y suelo de tratamiento para preparar mezclas. Por ejemplo, una mezcla planeada de 10 kg al 2.5% contiene 9.75 kg de suelo degradado y 0.25 kg de suelo de tratamiento. |
| **03_Maiz_Growth** | Registra emergencia y rondas de crecimiento: fechas, altura, hojas en collar, presencia de hongos, persona que midió y notas. |
| **04_Maiz_Development_SPAD** | Registra etapas de desarrollo y lecturas SPAD de las hojas. SPAD es una lectura instrumental relacionada con el verdor de la hoja. |
| **05_Maiz_Harvest** | Reserva campos para mediciones finales de hojas y raíces: área, longitud y masas frescas y secas. Los resultados de cosecha todavía no están registrados. |

### Cómo se preparan las mezclas

La hoja de tratamientos plantea cuatro condiciones: control sin frass, frass húmedo, frass seco y frass autoclavado. Cada tratamiento está planeado con seis réplicas de 100 g por muestra. Por ejemplo, una mezcla con 20% de frass corresponde a 20 g de frass y 80 g de suelo preparado por muestra. Si se usa suelo donante, la cantidad de suelo preparado se reparte entre suelo receptor y suelo donante según el porcentaje establecido.

## 3. Resultados preliminares del maíz

La hoja `03_Maiz_Growth` contiene **504 registros**. La altura media sube entre las rondas. El número de alturas disponibles cambia ligeramente, así que cada promedio se calcula con la cantidad válida indicada.

| Ronda | Alturas registradas | Altura media |
|---|---:|---:|
| M1 | 438 | 4.53 cm |
| M2 | 463 | 16.43 cm |
| M3 | 461 | 23.88 cm |
| M4 | 463 | 27.33 cm |
| M5 | 463 | 31.85 cm |
| M6 | 0 | Sin datos |

En `04_Maiz_Development_SPAD` hay 459 promedios válidos de SPAD para la hoja 2. Su media es 7.8 y el rango registrado va de 1.7 a 27.8. La hoja 3 todavía no tiene lecturas SPAD. Estos valores describen el registro, pero deben analizarse por tratamiento y etapa para valorar diferencias.

## 4. Comparación inicial de frass al 20%

Para una comparación más directa, se seleccionaron plantas con **0% de suelo donante y 20% de frass**. La medida comparada es la altura en la quinta ronda, M5.

| Forma del frass | Plantas con dato | Altura media M5 | Desviación estándar |
|---|---:|---:|---:|
| Húmedo | 6 | 26.43 cm | 2.62 cm |
| Seco | 6 | 51.73 cm | 5.26 cm |
| Autoclavado | 6 | 51.92 cm | 6.20 cm |

La prueba de Kruskal–Wallis realizada con SciPy comparó estos tres grupos: **H = 11.42, p = 0.0033**. En esta comparación específica, las alturas no parecen iguales entre las tres formas de frass. Las medias más altas se observaron con frass seco y autoclavado. Como hay seis plantas por grupo, el resultado es exploratorio y conviene confirmarlo con más mediciones.

**Interpretación:** la altura es una medida de crecimiento, pero no mide directamente la fertilidad del suelo. Además, el control corresponde a 0% de frass; no hay un control separado al 20%. Por eso, esta comparación no demuestra que agregar frass sea mejor que no agregarlo en esa misma dosis.

## 5. Calidad y límites de los datos

- El plan incluye maíz y agave, pero el archivo no contiene una hoja separada con mediciones de crecimiento del agave.
- Los identificadores de las macetas se repiten en los bloques de maíz y agave. Para evitar duplicar las observaciones, este análisis interpreta `03_Maiz_Growth` como el registro de maíz y usa el bloque de tratamientos de maíz.
- La hoja de cosecha aún no tiene mediciones de resultado, así que todavía no se pueden comparar raíces, área foliar ni biomasa final.
- Algunas rondas y lecturas SPAD tienen datos faltantes. Es útil anotar si faltó una medición porque estaba pendiente, la planta no estaba disponible o hubo algún daño.
- El PDF que explicaría el procedimiento completo no está en los archivos revisados. La hoja `Meta` solo incluye una descripción breve de la medición de altura y referencias.

## 6. Conclusiones y siguientes pasos

Hasta M5, los datos disponibles muestran crecimiento del maíz y una diferencia preliminar entre formas de frass al 20%, con suelo donante al 0%. En esta comparación, las plantas con frass seco y autoclavado fueron más altas que las plantas con frass húmedo. Todavía no se puede concluir que el suelo se haya vuelto más fértil ni que el mismo patrón ocurra en el agave.

Pasos recomendados:

1. Completar las rondas de crecimiento y las mediciones de cosecha.
2. Agregar o localizar los registros de crecimiento del agave.
3. Crear identificadores únicos que incluyan especie, tratamiento y réplica.
4. Si el protocolo lo contempla, registrar propiedades del suelo antes y después del experimento, como pH y nutrientes disponibles.
5. Analizar por separado especie, forma y porcentaje de frass y suelo donante, teniendo en cuenta las réplicas y los datos faltantes.
6. Compartir el PDF correcto para explicar el método completo.

## Gráfica

La gráfica combina la altura media del maíz por ronda y la comparación de M5 por forma y porcentaje de frass cuando el suelo donante es 0%. Las barras de error representan desviación estándar.

![Gráfica preliminar del crecimiento del maíz](analisis_preliminar_maiz.png)

## Nota técnica

Pandas, NumPy, SciPy y Plotly están disponibles en el entorno. `openpyxl` no se pudo instalar porque `pip` no logra resolver `pypi.org`. Para este análisis se extrajeron los datos del XML interno del archivo `.xlsx` y se trabajaron con pandas. El reporte omite los datos personales de la hoja del equipo.
