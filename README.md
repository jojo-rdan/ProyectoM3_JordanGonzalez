# TechCore | Proyecto Integrador — Data Science, Módulo 3

**Limpieza, modelado relacional y análisis comercial en Power BI.** Proyecto académico de DataVision Analytics para una cadena minorista ficticia de computadores y accesorios.

## Estado y entregables

| Avance | Trabajo | Archivo principal |
|---|---|---|
| **1. Limpieza** | Power Query: tipos, nulos, duplicados y normalización | [Avance_1_Limpieza_Transformacion.pbix](Avance_1/Avance_1_Limpieza_Transformacion.pbix) |
| **2. Modelo relacional** | Python, 7 tablas, validación de PK/FK y diagrama ER | [Avance_2_Modelo_Relacional.ipynb](Avance_2/Avance_2_Modelo_Relacional.ipynb) · [modeloVentas.xlsx](Avance_2/modeloVentas.xlsx) |
| **3. Dashboard** | DAX, visualizaciones, segmentadores, jerarquías y RLS simulado | [Avance_3_Dashboard_Interactivo.pbix](Avance_3/Avance_3_Dashboard_Interactivo.pbix) |

> **Estado de publicación:** este README y la documentación ya están en GitHub; los archivos binarios **.pbix/.xlsx/.png** y el notebook deben incorporarse desde el paquete de entrega. Hasta que estén cargados, algunos vínculos anteriores no funcionarán.

## Modelo de datos

Siete tablas: **Facturas**, **DetalleFacturas**, **Productos**, **Clientes**, **Sucursales**, **Ciudades** y **Vendedores**.

Relaciones uno-a-muchos (1:*), con dirección de filtro única:

- Ciudades → Sucursales → Facturas → DetalleFacturas.
- Clientes → Facturas; Vendedores → Facturas; Productos → DetalleFacturas.

El diagrama detallado está en [Diagrama_ER_TechCore.png](Avance_2/Diagrama_ER_TechCore.png).

## Resultados principales (sin filtros)

| Indicador | Valor |
|---|---:|
| Facturas únicas | 30.000 |
| Líneas de detalle | 60.059 |
| Productos del catálogo | 40 |
| Clientes identificados | 17.453 |
| Unidades vendidas | 90.012 |
| Ventas netas | 456.491.670.000 |
| Ticket promedio | 15.216.389 |

Las cifras representan **datos sintéticos**; la moneda no está especificada en el origen. Los descuentos se distribuyeron proporcionalmente entre líneas para evitar doble conteo. El dataset **no contiene costos de compra**, por lo que no se presenta un margen de utilidad real.

## Dashboard y análisis

El PBIX final incluye cuatro tarjetas KPI, evolución mensual de ventas, ventas por marca, mapa por ciudad, Top 10 de productos y cinco segmentadores (ciudad, marca, fecha, método de pago y rango de edad). Se configuraron jerarquías de fecha y ubicación y se preparó RLS de demostración con perfiles gerenciales. Los roles solo restringen usuarios reales cuando se publican y asignan en un entorno Power BI autorizado.

**Hallazgos de referencia:** Lenovo destaca por facturación entre marcas; HP Spectre x360 figura entre los productos con mayor volumen; se venden cerca de **3 unidades por factura**. Los resultados cambian con los filtros y el RLS.

## Estructura de la entrega

```text
ProyectoM3_JordanGonzalez/
├── Avance_1/
│   └── Avance_1_Limpieza_Transformacion.pbix
├── Avance_2/
│   ├── Avance_2_Modelo_Relacional.ipynb
│   ├── modeloVentas.xlsx
│   └── Diagrama_ER_TechCore.png
├── Avance_3/
│   └── Avance_3_Dashboard_Interactivo.pbix
├── Documentacion/
│   ├── Resumen_Proyecto.md
│   └── GUIA_ENTREGA.md
├── .gitignore
├── requirements.txt
└── README.md
```

## Cómo abrirlo

1. **Avance #1:** abrir el PBIX con Power BI Desktop para inspeccionar los pasos de Power Query.
2. **Avance #2:** abrir el notebook con Jupyter y, si se desea regenerar, proporcionar localmente el CSV limpio `ventasTransformed.csv` en `Datos/Avance_2/`. La ejecución genera `modeloVentas.xlsx`.
3. **Avance #3:** abrir el PBIX final con Power BI Desktop. Las visualizaciones ya se apoyan en el modelo importado; **no es necesario actualizar fuentes** para ver los datos guardados. Si se actualizan, habrá que corregir en Power BI las rutas locales a Excel/CSV.

Para recrear el entorno de Python: `python -m pip install -r requirements.txt`.

**Documentación:** [Resumen técnico](Documentacion/Resumen_Proyecto.md) · [Guía de entrega](Documentacion/GUIA_ENTREGA.md).

---
*Proyecto Integrador — Módulo 3 · Diciembre de 2026.*