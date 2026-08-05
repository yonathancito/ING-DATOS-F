#Empresa
Retail
#Entidades
Cliente
Producto
Categoria
Inventario
Proveedor
Venta/Pedido
VentaDetalle
MetodoPago
#Atributos
Cliente
- id_cliente
- nombre
- correo_electronico
- telefono
- fecha_registro
Producto
- id_producto
- codigo_barras
- nombre
- precio_venta
- id_categoria
Categoria
- id_categoria
- nombre
- descripcion
- estado
- id_categoria_padre
Inventario
- id_inventario
- id_producto
- cantidad_disponible
- stock_minimo
- ubicacion_almacen
Proveedor
- id_proveedor
- razon_social
- dni
- nombre_contacto
- telefono_contacto
Venta/Pedido
- id_venta
- fecha_hora:
- id_cliente
- monto_total
- id_metodo_pago
DetalleVenta
- id_detalle
- id_venta
- id_producto
- cantidad
- precio_unitario_historico
MetodoPago
- id_metodo_pago
- nombre
- comision_porcentaje
- moneda
- requiere_verificacion

# Relaciones
Categoria -- 1 a M -- Producto
Proveedor -- 1 a M -- Producto
Producto -- 1 a M -- Inventario
Producto -- M a M -- Venta (crea tabla VentaDetalle)
MetodoPago -- 1 a M -- Venta
Cliente -- 1 a M -- Venta
