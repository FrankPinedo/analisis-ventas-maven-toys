# Perfilado y calidad de datos — Maven Toys

**Fuente:** [Maven Analytics – Mexico Toy Sales](https://mavenanalytics.io/data-playground/mexico-toy-sales) (licencia de dominio público)
**Herramienta:** Power Query (Power BI Desktop), perfilado sobre el conjunto de datos completo
**Período de ventas:** 01/01/2022 – 30/09/2023 (638 días)

\---

## 1\. Resumen de tablas

|Tabla|Tipo|Filas|Columnas|Clave|Granularidad|
|-|-|-:|-:|-|-|
|`sales`|Hechos|829,262|5|`Sale\_ID`|Una fila por transacción|
|`products`|Dimensión|35|5|`Product\_ID`|Una fila por producto|
|`stores`|Dimensión|50|5|`Store\_ID`|Una fila por tienda|
|`inventory`|Hechos (foto)|1,593|3|`Store\_ID` + `Product\_ID`|Stock actual por tienda y producto|
|`calendar`|Dimensión|638|1|`Date`|Un día por fila|

\---

## 2\. Hallazgos y correcciones

|#|Tabla|Problema|Impacto|Corrección aplicada|
|-|-|-|-|-|
|1|`products`|`Product\_Cost` y `Product\_Price` venían como **texto** con símbolo `$` (ej. `$9.99`)|Imposible calcular ingresos, costos o márgenes|Se quitó el `$` y se convirtió a **Divisa** usando configuración regional **en-US** (punto decimal), para evitar que `9.99` se lea como `999`|
|2|`stores`|Error tipográfico: **"Cuidad de Mexico"** en `Store\_City`|La ciudad aparecería duplicada y sus ventas divididas en los reportes|Reemplazo exacto (celda completa) por **"Ciudad de Mexico"**|
|3|`stores`|Ciudades ambiguas para geolocalización (ej. **La Paz** existe en México y Bolivia)|Ubicación incorrecta en visuales de mapa|Se agregó la columna `Store\_Country = "Mexico"` para categorizarla como País|
|4|`calendar`|Encabezados no promovidos y fecha como **texto** en formato **M/D/YYYY** (ej. `1/13/2022`)|Fechas con error o con día y mes invertidos sin aviso|Se promovieron encabezados y se convirtió a **Fecha** con configuración regional **en-US**|

\---

## 3\. Validaciones superadas ✅

**`sales`**

* 0 % errores y 0 % vacíos en todas las columnas.
* `Sale\_ID`: 829,262 valores distintos = 829,262 filas → **sin transacciones duplicadas**.
* `Date`: 638 fechas distintas = todos los días del período → **ventas registradas todos los días**.
* **Integridad referencial:** 50 `Store\_ID` distintos (= 50 tiendas) y 35 `Product\_ID` distintos (= 35 productos).

**`products`**

* 35 productos con ID y nombre únicos.
* Costo menor que precio en todos los productos.

**`stores`**

* 50 tiendas con ID único.
* `Store\_Open\_Date` sin errores.
* `Store\_Location`: 4 categorías.

**`inventory`**

* 0 % errores y 0 % vacíos.
* **Sin duplicados** en la clave compuesta `Store\_ID` + `Product\_ID`.

**`calendar`**

* 638 fechas únicas, sin huecos, con el mismo rango que `sales`.

\---

## 4\. Limitaciones del dataset

* **`inventory` no tiene fecha:** es una foto del stock actual, así que no permite analizar la evolución del inventario en el tiempo.
* **Cobertura incompleta del catálogo:** `inventory` tiene 1,593 registros de 1,750 combinaciones posibles (50 tiendas × 35 productos). **7 productos no se ofrecen en todas las tiendas.**
* **2023 está incompleto** (hasta el 30/09). Las comparaciones anuales deben hacerse sobre períodos equivalentes (enero–septiembre).

\---

## 5\. Preguntas de negocio que surgieron del perfilado

1. ¿Qué productos están **agotados** (`Stock\_On\_Hand = 0`) y en qué tiendas? ¿Son productos de alta venta (ventas perdidas)?
2. ¿Conviene **ampliar la distribución** de los 7 productos que no están en todas las tiendas?
3. Las ventas son casi siempre de 1 unidad. ¿Las compras de varias unidades se concentran en ciertos productos o tiendas?

