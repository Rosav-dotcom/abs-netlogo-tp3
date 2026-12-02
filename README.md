# Trabajo Práctico N° 3 — Simulación Basada en Agentes (ABS)

**Universidad Católica Boliviana "San Pablo"** · Facultad de Ingeniería · Ingeniería de Sistemas
**Autora:** Dayana

Repositorio con los siete modelos del TP N° 3, implementados en **NetLogo** y, cuando el enunciado lo pide, analizados con **Python** (`pandas` + `matplotlib`) a partir de experimentos de **BehaviorSpace**.

## Contenido

| N° | Ejercicio | Modelo NetLogo | Análisis en Python | Datos (BehaviorSpace) |
|----|-----------|----------------|--------------------|-----------------------|
| 1 | Segregación espacial (Schelling) | `Schelling.nlogox` | `schelling_analisis.py` | `schelling_resultados.csv` |
| 2 | Flujo de tráfico (Nagel-Schreckenberg) | `nagel-schreckengerg.nlogox` | `trafico_analisis.py` | `trafico_resultados.csv` |
| 3 | Incendio forestal (percolación) | `Incendio.nlogox` | `incendio_analisis.py` | `incendio_resultados.csv`, `incendio_cortafuegos.csv` |
| 4 | Hormigas y estigmergia | `hormigas.nlogox` | `hormigas_analisis.py` | `hormigas_resultados.csv` |
| 5 | Difusión de una innovación (ODD) | `difusion.nlogox` | — | — |
| 6 | Tragedia de los comunes: pesca (ODD) | `pesca.nlogox` | — | — |
| 7 | Flocking (Boids) | `boids.nlogox` | `boids_analisis.py` | `boids_resultados.csv` |

## Estructura del repositorio

```
modelado-trabajopractico/
├── README.md
├── Ejercicio1-SCHELLING/
│   ├── Schelling.nlogox
│   ├── schelling_analisis.py
│   ├── schelling_resultados.csv
│   ├── captura_netlogo1.png
│   ├── grafica1_similitud.png
│   ├── grafica2_ticks.png
│   └── analisis_resultados1.png
├── Ejercicio2-TRAFICO/
│   ├── nagel-schreckengerg.nlogox
│   ├── trafico_analisis.py
│   ├── trafico_resultados.csv
│   ├── captura_netlogo2.png
│   ├── grafica1_velocidad.png
│   ├── grafica2_flujo.png
│   └── analisis_resultados2.png
├── Ejercicio3-INCENDIO/
│   ├── Incendio.nlogox
│   ├── incendio_analisis.py
│   ├── incendio_resultados.csv
│   ├── incendio_cortafuegos.csv
│   ├── captura_netlogo3_incendio.png
│   ├── captura_netlogo3_cortafuegos.png
│   ├── grafica1_quemado.png
│   ├── grafica2_atraviesa.png
│   └── analisis_resultados3.png
├── Ejercicio4-HORMIGAS/
│   ├── hormigas.nlogox
│   ├── hormigas_analisis.py
│   ├── hormigas_resultados.csv
│   ├── captura_netlogo4_hormigas.png
│   ├── grafica1_comida.png
│   ├── grafica2_fuentes.png
│   └── analisis_resultados4.png
├── Ejercicio5-DIFUSION/
│   ├── difusion.nlogox
│   ├── captura_netlogo5_difusion.png
│   └── captura_resultados5.png
├── Ejercicio6-PESCA/
│   ├── pesca.nlogox
│   ├── Informe Pesca.pdf
│   ├── captura_resultados6_1.png
│   ├── captura_resultados6_2.png
│   ├── captura_resultados6_3.png
│   └── captura_resulltados6_4.png
└── Ejercicio7-BOIDS/
    ├── boids.nlogox
    ├── boids_analisis.py
    ├── boids_resultados.csv
    ├── captura_netlogo7.png
    ├── grafica1_polarizacion.png
    ├── grafica2_vecinos.png
    └── analisis_resultados7.png
```

## Descripción de cada ejercicio

### 1. Segregación espacial (Schelling)
Cuadrícula 2D con 80 % de celdas ocupadas y dos grupos iguales (A y B). Cada agente evalúa sus 8 vecinos (vecindario de Moore) y, si la proporción de vecinos de su grupo es menor que `umbral_similitud`, se muda a una celda vacía al azar.
**Experimento:** `umbral_similitud` de 10 % a 80 % (pasos de 10), 30 réplicas por nivel, parada al llegar a 100 % de felices o a 500 ticks.
**Gráficas:** umbral vs. similitud real promedio (con la recta y = x) y umbral vs. ticks de convergencia.

### 2. Flujo de tráfico (Nagel-Schreckenberg)
Autopista circular de 100 celdas con las reglas de aceleración, frenado por distancia, aleatoriedad y movimiento.
**Experimento:** `num_coches` de 10 a 90 (pasos de 10), `p_frenado` = 0.0 y 0.3, `velocidad_maxima` = 5, 30 réplicas, 300 ticks.
**Gráficas:** diagrama fundamental del tráfico (densidad vs. velocidad promedio y densidad vs. flujo vehicular).

### 3. Incendio forestal (percolación)
Modelo solo con *patches* (verde = árbol, rojo = en llamas, negro = ceniza). Cada patch en llamas intenta incendiar a sus 4 vecinos ortogonales con `probabilidad_propagacion`. Incluye un *switch* de cortafuegos (filas de patches que nunca se queman).
**Análisis:** barrido de `probabilidad_propagacion` para ubicar el umbral crítico, con y sin cortafuegos.

### 4. Hormigas y estigmergia
Mundo de 51 × 51 con un nido en el centro y dos fuentes de comida (A cercana, B lejana). Las hormigas depositan feromona al volver y la siguen al explorar; la feromona se evapora con `tasa_evaporacion`.
**Experimento:** 100 hormigas, `tasa_evaporacion` ∈ {0.01, 0.05, 0.10, 0.20, 0.35, 0.50}, 30 réplicas, 1000 ticks.
**Gráficas:** evaporación vs. comida recolectada y % de explotación de la fuente A vs. B.

### 5. Difusión de una innovación tecnológica (ODD)
200 personas en el espacio; adoptan la innovación por influencia de vecinos en radio 3 (`umbral-influencia`) o por publicidad (`probabilidad-publicidad`). Se observa la curva de adopción en forma de "S".

### 6. Tragedia de los comunes: pesca sostenible (ODD)
50 pescadores codiciosos extraen biomasa de un mar que se regenera con crecimiento logístico. Se comparan escenarios de pesca moderada y sobrepesca. El análisis de este ejercicio está en `Informe Pesca.pdf`.

### 7. Flocking (Boids)
100 agentes con reglas de separación, alineación y cohesión en un mundo de 51 × 51 con *wrapping*.
**Experimento:** `peso_separacion` = 1.5, `peso_cohesion` = 1.0, `peso_alineacion` ∈ {0.0, 0.3, 0.6, 1.0, 1.5, 2.5}, 30 réplicas, 500 ticks.
**Gráficas:** peso de alineación vs. polarización y vs. vecinos promedio.

## Cómo reproducir los resultados

**Requisitos**
- [NetLogo 7](https://ccl.northwestern.edu/netlogo/) (los modelos están en formato `.nlogox`)
- Python 3.9 o superior con `pandas` y `matplotlib`:

```bash
pip install pandas matplotlib
```

**Pasos**
1. Abrir el modelo `.nlogox` del ejercicio en NetLogo.
2. Ejecutar `setup` y luego `go` para ver la simulación (las capturas están en cada carpeta).
3. Para repetir el experimento: *Tools > BehaviorSpace*, configurar los parámetros indicados arriba y exportar en formato **Table** (`.csv`).
4. Ejecutar el análisis **desde la carpeta del ejercicio**, porque los scripts leen el `.csv` por ruta relativa:

```bash
cd Ejercicio1-SCHELLING
python schelling_analisis.py
```

Cada script calcula media y desviación estándar por nivel del parámetro, guarda las gráficas en `.png` e imprime en consola las respuestas numéricas a las preguntas del enunciado.

## Notas
- Los experimentos son estocásticos, por lo que los valores exactos pueden variar levemente entre ejecuciones.
- Los archivos `.csv` de BehaviorSpace tienen 6 líneas de cabecera; los scripts las omiten con `skiprows=6`.
