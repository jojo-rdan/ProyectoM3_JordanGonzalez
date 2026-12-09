# TechCore — Proyecto Integrador | Módulo 3

**DataVision Analytics / TechCore** · Limpieza, modelado relacional y dashboard de ventas con Power BI y Python.

## Entrega oficial

**[Carpeta de Google Drive — ProyectoM3_JordanGonzalez](https://drive.google.com/drive/folders/1yGRaKQVSzCc27aWMtEXH5Pr3ASsNjCd6)**

El PDF de la consigna solicita **entregar el enlace de Drive**. Dentro de esa carpeta está `ProyectoVentas_JordanGonzalez/`, con las carpetas `Avances/` y `Documentacion/`.

### Estructura de la entrega en Google Drive

```text
ProyectoM3_JordanGonzalez/                # Carpeta a compartir
└── ProyectoVentas_JordanGonzalez/
    ├── Avances/
    │   ├── Avance_1/
    │   │   ├── Avance_1_Limpieza_Transformacion.pbix
    │   │   ├── ventas.csv
    │   │   └── ventasTransformed.csv
    │   ├── Avance_2/
    │   │   ├── Avance_2_Modelo_Relacional.ipynb
    │   │   ├── modeloVentas.xlsx
    │   │   └── Diagrama_ER_TechCore.png       # Evidencia adicional
    │   └── Avance_3/
    │       └── Avance_3_Dashboard_PowerBI.pbix
    └── Documentacion/
        ├── README.pdf
        └── Conclusiones_Recomendaciones.pdf
```

También se conserva una copia ZIP en la carpeta principal para facilitar la descarga. **La entrega válida es la estructura de carpetas**, no solamente el ZIP.

## Archivos disponibles en GitHub

Este repositorio es respaldo del proyecto y contiene los entregables principales bajo `Avances/`:

| Avance | Archivo |
|---|---|
| 1 · Limpieza de datos | [PBIX de Power Query](Avances/Avance_1/Avance_1_Limpieza_Transformacion.pbix) |
| 2 · Python y modelo relacional | [Notebook](Avances/Avance_2/Avance_2_Modelo_Relacional.ipynb) · [Excel de siete tablas](Avances/Avance_2/modeloVentas.xlsx) · [Diagrama ER](Avances/Avance_2/Diagrama_ER_TechCore.png) |
| 3 · Dashboard de Power BI | [PBIX final](Avances/Avance_3/Avance_3_Dashboard_PowerBI.pbix) |

Los **CSV exigidos por la consigna están en Google Drive**. Los dos documentos PDF también están [en el repositorio](Documentacion/README.pdf) y [aquí](Documentacion/Conclusiones_Recomendaciones.pdf). La carpeta de Drive es la referencia completa para el docente.

## Objetivo y métodos

1. **Power Query:** importar `ventas.csv`, corregir tipos, nombres, nulos y duplicados, estandarizar marcas y ciudades; exportar `ventasTransformed.csv`.
2. **Python:** transformar las ventas limpias en siete tablas relacionadas: Facturas, DetalleFacturas, Productos, Clientes, Sucursales, Ciudades y Vendedores. Validar integridad y exportar `modeloVentas.xlsx`.
3. **Power BI:** crear indicadores DAX, mapa geográfico, marcas, evolución mensual, Top 10, filtros, jerarquías y roles RLS de demostración.

### Indicadores de referencia

| Indicador | Valor sin filtros |
|---|---:|
| Facturas | 30.000 |
| Unidades vendidas | 90.012 |
| Ventas netas | 456.491.670.000 |
| Ticket promedio aproximado | 15.216.389 |

La moneda no se especifica en el dataset. Los datos son sintéticos; no se declara margen real porque no existe costo de compra.

## Reproducción

- **Power BI Desktop:** abrir los `.pbix` y comprobar las medidas/segmentadores; si se actualizan fuentes locales, puede ser necesario cambiar rutas.
- **Python/Jupyter:** instalar `pip install -r requirements.txt`; el notebook genera la estructura a partir del CSV transformado.
- **RLS:** las reglas se pueden probar en Desktop mediante `Modelado → Ver como`. La asignación real de usuarios requeriría publicarlo y configurar los roles en el servicio.

**Documentación adicional del repositorio:** [Resumen técnico](Documentacion/Resumen_Proyecto.md) · [Guía de revisión](Documentacion/GUIA_ENTREGA.md).

*Entrega académica — diciembre de 2026.*
