# 🧸 Maven Toys · Análisis de ventas e inventario

**Excel · Power Query · Power BI · DAX**

Análisis de **829,262 transacciones** de una cadena de 50 jugueterías en México (enero 2022 – septiembre 2023) para responder una pregunta de negocio concreta: **¿por qué la ganancia crece, pero el margen cae?**

![Dashboard](images/dashboard.png)

---

## 📌 Resumen ejecutivo

| Indicador | Valor |
|---|---|
| Ingresos totales | **$14.4 M** |
| Ganancia total | **$4.0 M** |
| Margen | **27.8 %** |
| Ganancia ene–sep 2023 vs. ene–sep 2022 | **+16.0 %** |
| Margen 2022 → ene–sep 2023 | **29.3 % → 26.2 %** (−3.1 pts) |

**Conclusión:** la empresa vende más, pero gana menos por cada dólar vendido. La causa es un **cambio en la mezcla de productos**: caen las ventas de productos de alto margen y se disparan las de margen bajo. Además, varios productos de alto margen están **agotados** en muchas tiendas.

---

## ❓ Preguntas de negocio

1. ¿Cómo evolucionan las ventas y la ganancia? ¿Hay estacionalidad?
2. ¿Qué categorías y productos generan más ganancia?
3. ¿Por qué el margen bajó en 2023 si la ganancia subió?
4. ¿Se están perdiendo ventas por falta de stock?

---

## 🗂️ Datos

- **Fuente:** [Maven Analytics – Mexico Toy Sales](https://mavenanalytics.io/data-playground/mexico-toy-sales) (dominio público)
- **Tablas:** `sales` (829K filas), `products` (35), `stores` (50), `inventory` (1,593) y `calendar` (638 días)

> Los archivos CSV originales no se incluyen en el repositorio por su tamaño; se descargan desde el enlace anterior.

---

## 🔧 Proceso

### 1. Perfilado y limpieza de datos (Power Query)
Antes de analizar, perfilé las 5 tablas sobre el conjunto de datos completo. Detalle en [`docs/perfilado.md`](docs/perfilado.md).

| # | Problema encontrado | Corrección |
|---|---|---|
| 1 | Precios y costos como **texto** con `$` | Se quitó el símbolo y se convirtió a moneda con configuración regional `en-US`, para evitar que `9.99` se leyera como `999` |
| 2 | Error tipográfico **"Cuidad de Mexico"** | Reemplazo exacto por "Ciudad de Mexico" |
| 3 | Ciudades ambiguas en mapas (ej. *La Paz*) | Nueva columna `Store_Country` con categoría **País** |
| 4 | Fechas de `calendar` como texto en formato **M/D/YYYY** | Conversión a fecha con configuración regional `en-US` |

Validaciones superadas: sin duplicados en `Sale_ID` ni en la clave compuesta de `inventory`, e integridad referencial completa entre hechos y dimensiones.

### 2. Modelo de datos
Modelo en **constelación**: dos tablas de hechos (`sales` e `inventory`) que comparten las dimensiones `products` y `stores`, sin relación directa entre hechos. Relaciones 1:* con filtro en una sola dirección, `calendar` marcada como tabla de fechas y claves foráneas ocultas.

![Modelo](images/modelo.png)

### 3. Medidas DAX
Todas las medidas viven en una tabla dedicada `_Medidas`.

```DAX
Ingresos = SUMX ( sales, sales[Units] * RELATED ( products[Product_Price] ) )

Ganancia = [Ingresos] - [Costo]

Margen % = DIVIDE ( [Ganancia], [Ingresos] )

Ganancia AA =
IF ( HASONEVALUE ( calendar[Año] ),
     CALCULATE ( [Ganancia], SAMEPERIODLASTYEAR ( calendar[Date] ) ) )

% Ingresos =
DIVIDE ( [Ingresos], CALCULATE ( [Ingresos], ALL ( products[Product_Category] ) ) )
```

- `SAMEPERIODLASTYEAR` compara **ene–sep 2023 contra ene–sep 2022**, evitando el sesgo de un año incompleto.
- `HASONEVALUE` evita mostrar variaciones engañosas en las filas de total.
- Las categorías se comparan por **participación (%)**, no por montos, porque 2023 solo tiene 9 meses.

---

## 💡 Hallazgos

**1. La ganancia crece de forma sostenida.** Entre enero y septiembre de 2023 fue **16 % mayor** que en el mismo período de 2022, y sube en noviembre–diciembre (temporada navideña).

**2. Las ventas se desplazaron de Electronics a Art & Crafts.**

| Categoría | % ingresos 2022 | % ingresos 2023 |
|---|---:|---:|
| Electronics (margen ~47 %) | 19 % | **12 %** 📉 |
| Art & Crafts (margen ~27 %) | 12 % | **26 %** 📈 |

**3. La mezcla de productos explica la caída del margen.** Como cada producto tiene precio y costo fijos, el margen total solo puede bajar si cambia **qué** se vende:
- **Magic Sand** (margen **12.5 %**) pasó de $100K en 2022 a **$869K** en solo 9 meses de 2023.
- **Colorbuds**, el producto más rentable (margen **53.4 %**), cayó de $1.13M a $437K.

**4. La caída de Colorbuds es de demanda, no de inventario.** Colorbuds no está agotado en ninguna tienda, así que la hipótesis de falta de stock **se descarta** para este producto.

**5. Hay productos de alto margen agotados.** Hay 77 combinaciones tienda-producto sin stock, entre ellas:

| Producto | Margen | Tiendas sin stock |
|---|---:|---:|
| Playfoam | 63.7 % | **13** |
| Etch A Sketch | 47.6 % | **7** |
| Action Figure | 37.5 % | **5** |

---

## ✅ Recomendaciones

1. **Reponer con prioridad los productos de alto margen agotados**, empezando por Playfoam (13 tiendas). Cada venta perdida de estos productos es ganancia que se deja de capturar.
2. **Investigar la caída de demanda de Colorbuds** (precio, competencia, promoción): es el producto que más margen aporta por unidad.
3. **Revisar el precio o el costo de Magic Sand.** Por su volumen actual, una mejora pequeña de margen tiene un gran impacto en la ganancia total.

---

## ⚠️ Limitaciones

- `inventory` es una **foto del stock actual**, sin fecha: no permite saber si un producto estuvo agotado en el pasado.
- 2023 está **incompleto** (hasta septiembre); por eso las comparaciones anuales se hacen sobre el mismo período.
- No hay datos de **promociones, precios históricos ni competencia**, que ayudarían a explicar los cambios de demanda.

---

## 📁 Estructura del repositorio

```
analisis-ventas-maven-toys/
├── dashboard/
│   └── maven_toys.pbix        # Informe de Power BI
├── data/
│   ├── raw/                   # CSV originales (no incluidos)
│   └── processed/
├── docs/
│   ├── perfilado.md           # Perfilado y calidad de datos
│   ├── data_dictionary.csv    # Diccionario de datos
│   └── tema_portafolio_frank.json
├── images/                    # Capturas del dashboard y del modelo
└── README.md
```

## ▶️ Cómo reproducirlo

1. Descarga el dataset desde [Maven Analytics](https://mavenanalytics.io/data-playground/mexico-toy-sales) y coloca los CSV en `data/raw/`.
2. Abre `dashboard/maven_toys.pbix` con Power BI Desktop.
3. Si cambias la ubicación del repositorio, actualiza la ruta en **Transformar datos → Configuración de origen de datos**.

---

## 👤 Autor

**Jhors Frank Pinedo Cabañas** · Estudiante de Ingeniería de Sistemas · Análisis de datos

[LinkedIn](https://www.linkedin.com/in/jhors-pinedo) · [Kaggle](https://www.kaggle.com/jhorsfrank) · [GitHub](https://github.com/FrankPinedo)
