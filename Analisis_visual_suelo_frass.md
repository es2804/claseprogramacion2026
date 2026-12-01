# ¿Qué muestran los datos sobre el suelo y el frass?

**Libro revisado:** `Experimentos_Maiz_Agave(1).xlsx`  
**Alcance:** plan de mezclas y resultados registrados para maíz hasta la quinta ronda.

## Hallazgo principal

El Excel **no contiene mediciones directas de fertilidad del suelo** (por ejemplo, pH, nitrógeno, fósforo, potasio o materia orgánica). La hoja `02_Suelos` calcula cantidades para preparar las mezclas; no mide cómo cambió el suelo después del experimento. Por eso, las gráficas de respuesta muestran crecimiento de maíz como indicador de la planta, no como prueba directa de que el suelo se volvió más fértil.

## Gráficas

### 1. Recetas planeadas de suelo y frass

![Composición planeada de las mezclas](grafica_composicion_suelo.png)

La hoja combina suelo receptor, suelo donante y frass. El porcentaje de suelo donante se aplica a la fracción de suelo ya descontado el frass. La gráfica explica el diseño de la mezcla por cada muestra de 100 g; no presenta mediciones de suelo posteriores.

### 2. Altura del maíz en M5 por tratamiento

![Altura M5 por mezcla](grafica_respuesta_m5_matriz.png)

Cada celda muestra altura media y número de mediciones M5 válidas. Las celdas grises sin texto son combinaciones que no aparecen en el diseño. “Sin M5” indica que sí se planeó el tratamiento pero no hay alturas válidas para esa combinación.

### 3. Evolución de altura en el grupo de frass al 20%

![Trayectoria del maíz](grafica_trayectoria_20frass.png)

Compara el control (0% frass) con frass húmedo, seco y autoclavado al 20%, todos con 0% de suelo donante. Las barras muestran desviación estándar y varían los números de plantas disponibles por ronda.

## Lo que noté en el Excel

- En el control sin frass, la media M5 va de **19.15 a 23.38 cm** entre los porcentajes de suelo donante incluidos. No aparece una tendencia clara de aumento conforme sube el porcentaje. Esto no prueba que los suelos sean iguales; solo describe la altura que se registró.
- Para **0% de suelo donante y 20% de frass**, las medias M5 fueron: húmedo **26.43 cm**, seco **51.73 cm** y autoclavado **51.92 cm**, con seis mediciones válidas por grupo. La trayectoria muestra que la diferencia entre frass seco/autoclavado y húmedo se amplía en rondas posteriores.
- Se planearon tratamientos con **100% de frass**, pero solo hay **1 altura M5 válida de 18 plantas**; esa lectura es 4 cm y las otras 17 están vacías. No se puede evaluar ese porcentaje con esos datos.
- En total faltan **41 alturas M5 de 504 registros**. En la hoja SPAD hay 459 promedios válidos de hoja 2; la hoja 3 no tiene lecturas. La hoja de cosecha todavía no tiene mediciones de biomasa o raíces.
- El archivo contiene tratamientos para maíz y agave, pero solo una hoja de crecimiento, `03_Maiz_Growth`. Además, los identificadores de maceta se repiten entre los bloques de ambas especies. No hay datos suficientes aquí para comparar el crecimiento del agave por separado.
- La hoja `02_Suelos` es una receta de preparación (incluye el cálculo de 8.916 kg y el redondeo a 10 kg); no es un análisis químico o físico del suelo.

## Lectura e interpretación

Los datos actuales sugieren que **la forma del frass podría estar asociada con diferencias de crecimiento**, en particular en la comparación de 20% de frass y 0% de suelo donante. Eso merece seguimiento, pero es un resultado preliminar con seis plantas por grupo. La altura puede responder a nutrientes, agua, textura, manejo u otros factores; por sí sola no identifica qué cambió en el suelo.

Para poder afirmar que aumentó la fertilidad, hace falta completar las mediciones de cosecha y registrar propiedades del suelo antes y después, de acuerdo con el protocolo. También hay que separar claramente los identificadores de maíz y agave y agregar/localizar la hoja de crecimiento del agave.

## Archivos generados

- `Analisis_visual_suelo_frass.html`: panel autónomo con las gráficas incrustadas.
- `Analisis_visual_suelo_frass.R`: código para volver a generar las gráficas en R.
- PNG de cada gráfica: `grafica_composicion_suelo.png`, `grafica_respuesta_m5_matriz.png` y `grafica_trayectoria_20frass.png`.

### Uso del código en R

R está instalado, pero `readxl`, `dplyr`, `tidyr` y `ggplot2` no están disponibles en este entorno. En RStudio, una vez que haya acceso a CRAN, se pueden instalar con:

```r
install.packages(c("readxl", "dplyr", "tidyr", "ggplot2"))
```

Después, abre `Analisis_visual_suelo_frass.R` desde la carpeta del Excel y ejecútalo.
