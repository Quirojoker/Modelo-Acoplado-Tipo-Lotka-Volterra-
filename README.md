# Taller 06: Modelo Acoplado 2x2 Tipo Lotka-Volterra (Presa-Depredador)

Proyecto desarrollado en **Python** para el curso de **Modelamiento Matemático**, enfocado en el modelado, resolución numérica y análisis de sistemas dinámicos acoplados de dos especies mediante ecuaciones de tipo Lotka-Volterra.

## Fundamento del modelo

El sistema acoplado describe la evolución temporal de dos poblaciones interactuantes: presas ($x(t)$) y depredadores ($y(t)$), mediante un sistema de ecuaciones diferenciales ordinarias (EDO):

$$\frac{dx}{dt} = \alpha x - \beta x y$$

$$\frac{dy}{dt} = \delta x y - \gamma y$$

donde:
* $\alpha$: tasa intrínseca de crecimiento de las presas en ausencia de depredadores.
* $\beta$: tasa de depredación (encuentros efectivos que reducen a las presas).
* $\delta$: tasa de conversión de presas consumidas en crecimiento de depredadores.
* $\gamma$: tasa natural de mortalidad de los depredadores en ausencia de presas.

El análisis incluye puntos de equilibrio (trivial y de coexistencia), trayectorias temporales, retratos de fase y comportamiento oscilatorio o de estabilidad del sistema.

## Contenido del repositorio

* Cuaderno de Jupyter / scripts con la formulación del sistema acoplado, integración numérica, análisis de equilibrios, series de tiempo y plano de fase.
* `.gitignore`: Exclusión de archivos temporales, caché y entornos virtuales.

## Herramientas utilizadas

* **Python 3** y **Jupyter Notebook**
* **NumPy** y **SciPy** (cálculo numérico e integración de sistemas de EDOs)
* **Matplotlib** (visualización de series temporales y retratos de fase)
