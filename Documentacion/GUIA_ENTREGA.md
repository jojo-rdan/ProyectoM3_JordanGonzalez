# Guía de revisión de la entrega — TechCore M3

La **carpeta oficial en Google Drive** es:

[ProyectoM3_JordanGonzalez](https://drive.google.com/drive/folders/1yGRaKQVSzCc27aWMtEXH5Pr3ASsNjCd6)

Dentro se ubica `ProyectoVentas_JordanGonzalez/Avances/` y `ProyectoVentas_JordanGonzalez/Documentacion/`.

## Archivos requeridos

- `Avances/Avance_1/Avance_1_Limpieza_Transformacion.pbix`
- `Avances/Avance_1/ventas.csv`
- `Avances/Avance_1/ventasTransformed.csv`
- `Avances/Avance_2/Avance_2_Modelo_Relacional.ipynb`
- `Avances/Avance_2/modeloVentas.xlsx`
- `Avances/Avance_3/Avance_3_Dashboard_PowerBI.pbix`
- `Documentacion/README.pdf`
- `Documentacion/Conclusiones_Recomendaciones.pdf`

El diagrama ER está añadido como evidencia complementaria, no como sustituto de ninguno de los archivos anteriores.

## Revisión funcional

1. Confirmar siete hojas en `modeloVentas.xlsx` y vínculos entre Facturas, DetalleFacturas y dimensiones.
2. Abrir el PBIX de dashboard en Power BI Desktop y ver 30.000 facturas, 90.012 unidades, 456.491.670.000 de ventas netas sin filtros.
3. Probar segmentadores, jerarquías y roles de seguridad con `Modelado → Ver como`.
4. Leer las decisiones e insights en los dos PDF de la carpeta Documentacion.

**No usar** `Avance_1_2.pbix`: es una versión intermedia omitida deliberadamente. El nombre solicitado para el dashboard final es `Avance_3_Dashboard_PowerBI.pbix`.

Los datos son académicos y sintéticos; no se declara rentabilidad real sin costos de adquisición.
