# Resumen del proyecto — TechCore

**Caso:** DataVision Analytics / TechCore. **Objetivo:** transformar facturación cruda en un modelo de análisis comercial consumible desde Power BI.

## Avance 1 — Preparación de datos

- Importación de `ventas.csv` en Power BI Desktop.
- Power Query: renombrado y tipado de columnas; valores nulos; eliminación de duplicados exactos; normalización de ciudades y marcas.
- Dataset de referencia: 30.307 filas iniciales; 307 duplicados exactos eliminados; **30.000 ventas**.
- Entregables: `Avance_1_Limpieza_Transformacion.pbix` y `ventasTransformed.csv` (este último conservado localmente; no se requiere publicarlo).

## Avance 2 — Modelo relacional

El notebook parte del CSV depurado y separa las ventas en siete entidades:

| Entidad | Filas | Clave principal |
|---|---:|---|
| Facturas | 30.000 | FacturaID |
| DetalleFacturas | 60.059 | DetalleID |
| Productos | 40 | ProductoID |
| Clientes | 17.453 | ClienteID |
| Sucursales | 6 | SucursalID |
| Ciudades | 4 | CiudadID |
| Vendedores | 30 | VendedorID |

**Relaciones principales:** Facturas contiene claves hacia Sucursales, Clientes y Vendedores; DetalleFacturas hacia Facturas y Productos; Sucursales hacia Ciudades. Las validaciones del notebook comprobaron **cero huérfanos**, y conciliación entre ventas netas de cabecera y detalle.

El modelo final se entregó como `modeloVentas.xlsx`, con siete hojas independientes listas para importar en Power BI.

## Avance 3 — Dashboard comercial

**Indicadores sin filtros** (validados durante el desarrollo):

- **Ventas netas:** 456.491.670.000 unidades monetarias.
- **Facturas:** 30.000.
- **Ticket promedio:** 15.216.389 unidades monetarias por factura.
- **Unidades vendidas:** 90.012.

**Visualizaciones:** KPI, ventas por marca, ventas mensuales, mapa de ventas por ciudad y top diez de productos. Filtros dinámicos por ciudad, marca, período, método de pago y edad del cliente.

**DAX:** las medidas numéricas se conservan para cálculos; se emplean medidas de visualización con `FORMAT(..., "#,##0", "es-CO")` únicamente para presentar importes enteros en tarjetas.

**Jerarquías:** tiempo (Año → Mes → Día) y ubicación (Ciudad → Sucursal). **RLS:** reglas de demostración para gerentes nacionales, regionales y de sucursal, configuradas y verificadas en Power BI Desktop según las pruebas del estudiante.

## Hallazgos y decisiones sugeridas

1. **Portafolio:** Lenovo destaca en facturación por marca; conviene vigilar inventario y disponibilidad de referencias líderes.
2. **Producto de alta rotación:** HP Spectre x360 destaca en unidades; oportunidad de venta cruzada con accesorios.
3. **Tamaño de cesta:** alrededor de tres unidades por factura; explorar paquetes y promociones para aumentar la venta complementaria.
4. **Gestión territorial:** comparar ciudades/sucursales con los filtros del panel para adaptar surtido y campañas.

**Precauciones:** no inferir causalidad, rentabilidad ni márgenes reales: faltan costos de adquisición. Los resultados pertenecen a un conjunto de datos sintético, no a una empresa operativa.

## Reproducibilidad y limitaciones

La reproducción del notebook requiere Python, `pandas`, `numpy`, `matplotlib`, `xlsxwriter` y el CSV limpiado en una ruta local (por defecto `Datos/Avance_2/ventasTransformed.csv`). Los PBIX almacenan una copia del modelo, pero la actualización de fuentes depende de la ruta local y de las opciones del Power BI Desktop del equipo.

Este repositorio documenta un **entregable académico**, no un sistema de facturación en producción.