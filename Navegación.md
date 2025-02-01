En su primera versión la aplicación esta limitada, solo se puede comprar un producto al mismo tiempo,
puesto que nos haría falta una tabla mas en la BD, detalle_pedidos, y no se ha implementado por falta de tiempo la funcionalidad,
es simplemente una prueba/test de lo que se puede hacer con nodejs/espress a nivel básico.

 
Tiene **tres formatos** de presentación **en función** del tipo de usuario que acceda a la aplicación.
Si es un usuario anónimo, que no se ha registrado, solo tiene acceso a ver la lista de productos y el detalle de los mismos sin datos
de proveedores ni de unidades en stock.


![image](https://github.com/user-attachments/assets/0a9c610f-15bc-4e94-a6ce-baf816b1baf8)











**Sin embargo, si es un usuario registrado,** dicho usuario podrá acceder a la lista de producto, a su detalle y tendrá la opción de realizar una compra. También tiene acceso a sus datos como usuario y a la posibilidad de cambiarlos. En una versión futura, se le implementara su lista de pedidos realizados.



![image](https://github.com/user-attachments/assets/534b97d3-6bd0-48c6-bbfe-2152c75fd8a8)






Por ultimo el **Administrador**, puede hacer de todo. Puede dar de alta, baja, modificar y eliminar usuarios, proveedores y productos, sin ningún tipo
de restricción. Además se han incorporado restricciones en la creación de usuarios administradores, solo un admin puede crear a otro admin. 
Su vista de detalle del producto también esta ampliada, puesto que puede ver el numero de unidades en stock y datos del proveedor que le suministra
el producto.
************



![image](https://github.com/user-attachments/assets/2da45f20-76a6-4db8-844d-57a0fbb8e763)

