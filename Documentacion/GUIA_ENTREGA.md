# Guía corta de entrega y revisión

## Archivos requeridos

- `Avance_1/Avance_1_Limpieza_Transformacion.pbix`: Power Query y limpieza.
- `Avance_2/Avance_2_Modelo_Relacional.ipynb`: generación del modelo con Python.
- `Avance_2/modeloVentas.xlsx`: siete hojas que alimentan el dashboard.
- `Avance_2/Diagrama_ER_TechCore.png`: PK, FK y cardinalidades.
- `Avance_3/Avance_3_Dashboard_Interactivo.pbix`: panel final.

No se necesita `Avance_1_2.pbix`: es una copia intermedia del modelo y duplicaría archivos.

## Comprobaciones

1. Verificar que el Excel contiene Facturas, DetalleFacturas, Productos, Clientes, Sucursales, Ciudades y Vendedores.
2. Abrir el PBIX del Avance 3 y comprobar los KPI sin filtros: 30.000 facturas, 90.012 unidades, 456.491.670.000 en ventas netas.
3. Probar segmentadores por ciudad, marca, período, método de pago y edad.
4. Revisar las jerarquías y, para el extra credit, usar **Modelado → Ver como** para probar los roles RLS definidos.
5. Verificar que las visualizaciones, el mapa y los textos explicativos se ven correctamente antes de presentar.

## Notas

- Los archivos PBIX no deben abrirse ni modificarse en el editor de texto de GitHub: se descargan y abren con **Power BI Desktop**.
- Si al intentar actualizar un PBIX falta un origen, actualizar su ruta en **Transformar datos → Configuración de origen de datos**.
- La moneda y el margen contable no están definidos por el dataset. No se afirma beneficio neto real.
- No publicar contraseñas, tokens ni archivos `.env`.

**Publicación:** los archivos binarios se agregan a través de **Add file → Upload files** de GitHub, arrastrando las carpetas del paquete de entrega y confirmando el commit.