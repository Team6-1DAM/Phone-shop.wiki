# Phone-Shop - Aplicacion Web -

Phone-Shop es la primera versión de una pagina funcional de compra - venta de teléfonos móviles, aceptando artículos de todas las épocas. En la version 1.0 está implementado el control de usuarios, la lista de productos a la venta, proveedores de los productos y realización de pedidos. La aplicación cambia de aspecto según el tipo de usuario. El administrador de la página puede tener acceso al CRUD completo de tres tablas implementadas ( USERS, SUPPLIERS, PRODUCTS), de la tabla Orders no se ha habilitado nada mas que la generación de registros cuando se realiza una compra, queda pendiente la visualización de los pedidos realizados por el usuario.
El administrador tiene una vista ampliada de los datos de un producto conociendo sus unidades disponibles y los datos del proveedor que lo suministra. Un usuario anónimo solo puede ver los productos, un usuario registrado podrá comprar el producto y modificar sus datos de usuario. También esta previsto que cuando pueda comprar tendrá acceso a su historial de pedidos realizado. Para ello se ha construido la base de datos con SQLite. Y se ha dejado la BD inicial alojada en el mismo espacio físico del BACKEND(en la segunda versión, que coincidirá con la segunda evaluación se desplegará en otra ubicación mucho mas lógica).

**Pantalla Inicial para administradores**

![image](https://github.com/user-attachments/assets/a13b8c89-04a4-4ac4-ac96-362540bef791)

