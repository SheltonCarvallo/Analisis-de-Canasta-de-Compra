# Análisis de Canasta de Compra — E-commerce de Bebidas (Ecuador)

Análisis de co-ocurrencia de productos sobre datos reales de un e-commerce de bebidas alcohólicas en Ecuador. El objetivo es identificar qué productos se compran juntos con mayor frecuencia y diseñar combos promocionales que aumenten el **Ticket Promedio (AOV)**.

## Técnica utilizada

En lugar de depender directamente del algoritmo Apriori, construyo una **matriz de co-ocurrencia** mediante multiplicación matricial:

```python
co_ocurrencia = matriz_ventas.T @ matriz_ventas
```

Esto produce una matriz donde `[i, j]` indica cuántas facturas contienen ambos productos `i` y `j`, sin necesidad de librerías especializadas.

## Dataset

Los archivos de datos **no están incluidos en el repositorio** por su tamaño (~113 MB en total).

| Archivo | Registros | Descripción |
|---------|-----------|-------------|
| `ventas.csv` | ~1.8M | Líneas de venta (SKU, cantidad, precio, descuento) |
| `facturas.csv` | ~371K | Cabeceras de facturas |
| `Clients.csv` | ~60K | Clientes (ciudad, tipo) |
| `products.csv` | 151 | Catálogo de productos |

## Estructura del notebook

| Sección | Contenido |
|---------|-----------|
| 1 | Carga y preparación de datos |
| 2 | EDA: top productos y distribución de pedidos |
| 3 | Ticket Promedio (AOV baseline) |
| 4 | Selección del producto ancla |
| 5 | Construcción de la matriz Orden × Producto |
| 6 | Cálculo de la matriz de co-ocurrencia |
| 7 | Visualización con heatmaps |
| 8 | Análisis profundo del producto ancla (SKU 41108238) |
| 9 | Propuesta de combos con proyección de AOV |
| 10 | Conclusiones |

## Resultados principales

- **Producto ancla:** Cerveza Club Premium Platino Lata Pack 6 x 355 ml (SKU 41108238)
- **Top asociación:** Combo 1 Sixpack Corona + Club Clásica — 107,302 co-ocurrencias
- **Combo 1** (Club Platino + Corona Combo, 10% desc.): proyecta +1.06% en AOV
- **Combo 2** (Club Platino + Club Clásica Botella, 20% desc.): proyecta +1.88% en AOV

![EDA](slides/EDA.png)
![Propuesta combos](slides/Combos.png)

## Slides de presentación

En la carpeta `slides/` se incluyen dos presentaciones HTML con los hallazgos del análisis:

| Archivo | Contenido |
|---------|-----------|
| `EDA_Insights.html` | Resumen visual del análisis exploratorio |
| `Slide_Combos.html` | Propuesta de combos y proyección de impacto en AOV |

> Para visualizarlos: descarga el archivo y ábrelo en tu navegador.
