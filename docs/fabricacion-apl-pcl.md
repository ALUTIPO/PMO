# Fabricación · APL / PCL (V3.49.0)
Menú: Taller → «Fabricación: APL / PCL». Datos en `/fabricacion` (productos, ordenes, retazos, cfg).
- Parámetros: barra 6000 mm, sierra 5 mm, retazo mínimo sugerido 300 mm (supuesto, editable).
- Producto tipo: perfiles (SKU, largo, piezas) y accesorios por unidad; se pega desde Excel.
- Orden: proyecto + producto + cantidad → PCL (plan de corte por barra) y APL. Numeración PCL/APL{proyecto}-{sistema}-{rev}.
- Retazos: R-0001… enumerados al confirmar la orden; cada uno Guardar/Descartar; los guardados se usan primero en órdenes siguientes.
- Sin precios ni proveedores. Reglas: `docs/reglas-fabricacion.json` (pegar la clave `fabricacion` dentro de `rules`).
