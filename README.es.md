# Análisis de Ventas y Rentabilidad de US Superstore

**Español** | [English](README.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

![Margen de ganancia y ganancia total por rango de descuento](images/discount_vs_margin.png)

Análisis exploratorio de **9,994 líneas de pedido** de un superstore minorista de EE. UU. (2014–2017): **$2.30M en ventas**, **$286.4K de ganancia** y un **margen de 12.47%**. El análisis muestra dónde se gana dinero — y cómo los descuentos agresivos en Furniture y en la región Central lo destruyen.

---

## Problema de negocio y KPIs

Las ventas crecieron cada año, pero la gerencia sospechaba que el crecimiento se estaba comprando con descuentos. El análisis monitorea:

| KPI | Por qué importa |
|---|---|
| Ventas, ganancia y margen de ganancia | ¿El crecimiento de ingresos se traduce en ganancia? |
| Margen por categoría / subcategoría | ¿Dónde se crea vs se destruye valor? |
| Rango de descuento vs margen | ¿Qué niveles de descuento pasan a ser pérdida? |
| Margen por región, estado y segmento | ¿Dónde enfocar precios y esfuerzo comercial? |

Dataset: **9,994 filas × 21 columnas**, cada fila es una línea de pedido; 5,009 pedidos y 793 clientes entre 2014-01-03 y 2017-12-30.

---

## Resultados principales

| Métrica | Valor |
|---|---:|
| Ventas totales | **$2,297,200.86** |
| Ganancia total | **$286,397.02** |
| Margen de ganancia global | **12.47%** |
| Pedidos / clientes | 5,009 / 793 |
| Descuento promedio | **15.62%** |
| Crecimiento de ventas 2014 → 2017 | +51.4% ($484K → $733K) |
| Crecimiento de ganancia 2014 → 2017 | **+88.6%** ($49.5K → $93.4K) |
| Participación de Q4 en ventas anuales | 38.22% |
| Estados con pérdidas | **10 de 49** |
| Líneas con >20% de descuento | **13.9% de las líneas**, **15.8% de las ventas**, **-$135.4K de ganancia** |

**El titular:** las líneas de pedido con **más de 20% de descuento perdieron $135.4K**, compensando **47.3%** de la ganancia total de la empresa. Las líneas sin descuento ganaron un margen de **29.5%**; las de más de 40% perdieron **-77.4%**.

---

## Hallazgos clave

### 1. Furniture vende más pero apenas gana

| Categoría | Ventas | Ganancia | Margen |
|---|---:|---:|---:|
| Technology | $836,154.03 | $145,454.95 | **17.40%** |
| Office Supplies | $719,047.03 | $122,490.80 | **17.04%** |
| Furniture | $741,999.80 | $18,451.27 | **2.49%** |

![Ventas, ganancia y margen por categoría](images/category_margins.png)

A nivel de subcategoría, **Tables** (ventas $206,965.53, descuento promedio 26%) perdió **-$17,725.48**, **Bookcases** -$3,472.56 y **Supplies** -$1,189.10.

![Descuento promedio vs margen de ganancia por subcategoría](images/subcategory_discount_margin.png)

### 2. Los descuentos por encima de 20% destruyen valor

| Rango de descuento | Líneas de pedido | Ventas | Ganancia | Margen |
|---|---:|---:|---:|---:|
| 0% | 4,798 | $1,087,908.47 | $320,987.60 | **29.51%** |
| 1–20% | 3,803 | $846,522.24 | $100,785.47 | 11.91% |
| **21–40%** | 460 | $234,137.90 | **-$35,817.47** | **-15.30%** |
| **>40%** | 933 | $128,632.25 | **-$99,558.59** | **-77.40%** |

### 3. La región Central descuenta más y gana menos

| Región | Ventas | Ganancia | Descuento prom. | Margen |
|---|---:|---:|---:|---:|
| West | $725,457.82 | $108,418.45 | 11% | **14.94%** |
| East | $678,781.24 | $91,522.78 | 15% | 13.48% |
| South | $391,721.90 | $46,749.43 | 15% | 11.93% |
| **Central** | $501,239.89 | $39,706.36 | **24%** | **7.92%** |

**Estados con pérdidas (10 de 49):** Texas -$25,729, Ohio -$16,971, Pennsylvania -$15,560, Illinois -$12,608, North Carolina -$7,491, Colorado -$6,528, Tennessee -$5,342, Arizona -$3,428, Florida -$3,399 y Oregon -$1,190. California ($76.4K) y New York ($74.0K) son los mayores contribuyentes a la ganancia.

### 4. Observaciones de segmento y envío

- **Home Office** tiene el mayor margen (14.03% sobre $429.7K de ventas), seguido de **Corporate** (13.03% sobre $706.1K) y **Consumer** (11.55% sobre $1.16M).
- **Q4 genera 38.22%** de las ventas anuales, así que inventario y personal deben tener su pico en el cuarto trimestre.
- Días promedio de pedido a envío: Same Day 0.04, First Class 2.18, Second Class 3.24, Standard Class 5.01 (máximo 7 días).

---

## Recomendaciones

1. **Poner una aprobación obligatoria para descuentos mayores a 20%.** Ese rango representa solo ~14% de las líneas de pedido pero elimina casi la mitad de la ganancia total. Probar topes de 15% y 20% con KPIs de ventas/retención.
2. **Revisar precios o condiciones de Tables y Bookcases** (y el descuento promedio de 24% de la región Central). Ya sea subir precios, reducir profundidad promocional o dejar de perseguir volumen con pérdida.
3. **Hacer una revisión de P&L por estado** para Texas, Ohio, Pennsylvania e Illinois: revisar descuentos, costos de envío y mezcla de productos antes de seguir vendiendo allí en las condiciones actuales.
4. **Desplazar la mezcla hacia Technology y Office Supplies** y hacia cuentas Corporate/Home Office, donde los márgenes son de 13–17%.
5. **Planificar la capacidad de Q4 con anticipación** y monitorear mensualmente el margen por rango de descuento, no solo las ventas.

---

## Limitaciones y siguientes pasos

- El dataset tiene **ventas por línea, cantidad, descuento y ganancia**, pero sin desglose de COGS, devoluciones, gasto en marketing ni costo de cumplimiento; la rentabilidad es la registrada en el archivo.
- Los descuentos son **observacionales**, no causales: descuentos altos pueden darse para ganar pedidos grandes o estratégicos. Se necesita una prueba de elasticidad antes de cambiar precios.
- Solo 4 años de datos y 793 clientes; los márgenes por segmento de cliente son descriptivos y pueden cambiar con la mezcla.
- **Siguientes pasos:** elasticidad/optimización de descuentos, LTV de clientes y retención por cohortes, P&L por estado incluyendo envíos, y un pronóstico simple de demanda para Q4.

---

## Estructura del repositorio

```text
US-Superstore-data/
├── Superstore.ipynb          # EDA y análisis de rentabilidad
├── US_Superstore_data.xls    # 9,994 filas × 21 columnas
├── requirements.txt
├── images/
│   ├── discount_vs_margin.png
│   ├── category_margins.png
│   └── subcategory_discount_margin.png
└── README.md
```

## Cómo ejecutar

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Abrir `Superstore.ipynb` desde la raíz del proyecto y ejecutar las celdas en orden. El notebook lee `US_Superstore_data.xls` desde la carpeta raíz (ya está incluido; `.xls` requiere `xlrd`).

## Stack

Python · pandas · NumPy · matplotlib · seaborn · xlrd · Jupyter Notebook

## Autor

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/)
