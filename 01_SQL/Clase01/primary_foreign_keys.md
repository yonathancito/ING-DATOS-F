#¿Qué es una Primary Key?
Es un clave unica que tiene una entidad para poder guardar sus registros
#¿Qué es una Foreign Key?
Es la manera de relacionar dos entidades
#Explica Integridad Referencial.
Es la forma de hacer que los datos sean integros, y asi hacer que la BD sea incorompible
#Modelo.
Clientes 1 M Detalle_Pedidos M 1 Pedidos 1 M Productos

Clientes IDClientes PK
Detalle_Pedidos IDdetallePedido PK, IDClientes FK, IDPedidos FK
Pedidos IDPedidos PK
Productos IDProductos PK IDPedidos FK


#Politica
RESTRICT -> No permite eliminar si hay relacion
CASCADE -> Elimina en cascada padres e hijos
SET NULL -> Coloca en NUll el Id del padre pero deja a los hijos


