# pronostico-demanda

Pronóstico de ventas de 5 productos (A a E) para los meses de junio, julio y agosto de 2025. Se usan 53 meses de historia, de enero 2021 a mayo 2025.

La idea fue comprobar con datos qué modelo funciona mejor para cada producto.

## Estructura

```
Codigos/     notebooks y funciones.py
Datos/       un Excel por producto (no se sube al repositorio)
```

## Cómo correr

1. Crear el entorno e instalar las librerías:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

2. Poner los 5 archivos `ventas_SKU_P{A..E}_hasta_mayo.xlsx` en la carpeta `Datos/`.
3. Abrir Jupyter desde la carpeta `Codigos/` (los notebooks leen los datos con la ruta `../Datos`).
4. Correr los notebooks en orden, con Restart and Run All.

## Notebooks

| Notebook | Qué hace |
|---|---|
| `01_preparacion_y_EDA` | Carga los datos y los explora: tendencia, estacionalidad, saltos y relación entre productos. |
| `02_baselines_validacion` | Define la validación walk-forward (21 cortes mensuales, horizontes de 1 a 3 meses) y prueba los modelos simples: Naive, Seasonal Naive, media y medias móviles. |
| `03_suavizado_exponencial` | Prueba SES, Holt y Holt-Winters. |
| `04_test` | Evalúa los modelos elegidos en los meses de test. |
| `05_pronostico` | Pronóstico final de junio a agosto 2025, con rango del 80% y un escenario ajustado para D. |

`funciones.py` tiene la carga de datos, los modelos, el walk-forward y las métricas (MAE, MASE y sesgo).

## Resultado

Unidades por mes. Entre paréntesis, el rango del 80%.

| SKU | Modelo            | Junio           | Julio           | Agosto |
|-----|-------------------|-----------------|-----------------|--------|
| A   | Seasonal Naive    | 25 (8 a 40)     | 50 (33 a 69)    | 55 (38 a 74) |
| B   | Media de 3 meses  | 52 (29 a 99)    | 52 (33 a 92)    | 52 (31 a 86) |
| C   | Media             | 23 (14 a 37)    | 23 (14 a 38)    | 23 (14 a 37) |
| D   | Media             | 78 (26 a 131)   | 78 (25 a 131)   | 78 (23 a 131) |
| E   | Holt-Winters      | 135 (106 a 180) | 171 (141 a 241) | 178 (143 a 271) |

Para D hay un escenario ajustado de unas 55 unidades por mes (media de los últimos 6 meses), porque en 2025 vendió menos que su media histórica.

## Cómo se evaluó

- Walk-forward: en cada mes de corte se entrena solo con lo anterior y se pronostican los 3 meses siguientes.
- Métrica principal: MASE, que compara el error con el de un Naive. También se mira el sesgo.
- Los meses de test se usaron una sola vez, después de congelar la elección de modelos.
- Los modelos más complejos (Holt, Holt-Winters amortiguado, ensambles) no mejoraron de forma sostenida a los simples, salvo Holt-Winters en E.

## Límites

- Son pocos datos: 53 meses por producto, 4 años y medio de historia.
- D y E son los más inciertos.
