## INSTALACION DE LA APLICACION

Se realiza un git Clone [al repositorio de retrobytenodejs](https://github.com/Team6-1DAM/Phone-shop)). Se accede a la carpeta donde se ha realizado el gitclone y se accede a su carpeta: cd Phone-shop

Para poder arrancar hay que tener en cuenta que la aplicación necesita tener creada la Base de Datos. En esta primera versión la base de datos hay que alojarla físicamente en el Backend de la carpeta del proyecto Phone, se tiene que llamar:

retrocomputers.db

Recomendamos el uso de DB Browser for SQLite para crear y manipular la base de datos. Las tablas de la aplicación tienen que tener esta estructura en SQLite, una vez copiadas se va a la pestaña EjecutarSQL y se ejecuta para generar las tablas.

**## CREACION DE LAS TABLAS **

CREATE TABLE "users" (
	"id_user"	INTEGER,
	"name"	TEXT,
	"username"	TEXT NOT NULL UNIQUE,
	"password"	TEXT NOT NULL,
	"role"	TEXT DEFAULT 'user',
	"tel"	TEXT,
	"address"	TEXT,
	"zip_code"	TEXT,
	"city"	TEXT,
	"country"	TEXT,
	PRIMARY KEY("id_user" AUTOINCREMENT)
)

CREATE TABLE "suppliers" (
	"id_supplier"	INTEGER,
	"name"	TEXT NOT NULL UNIQUE,
	"tel"	TEXT,
	"address"	TEXT,
	"zip_code"	TEXT,
	"city"	TEXT,
	"country"	TEXT,
	"website"	TEXT,
	"email"	TEXT,
	PRIMARY KEY("id_supplier" AUTOINCREMENT)
)

CREATE TABLE "products" (
	"id_product"	INTEGER,
	"product_name"	TEXT,
	"description"	TEXT,
	"sale_price"	REAL,
	"stock_units"	INTEGER,
	"image"	TEXT,
	"release_date"	INTEGER,
	"product_status"	TEXT,
	"id_supplier"	INTEGER,
	PRIMARY KEY("id_product" AUTOINCREMENT),
	FOREIGN KEY("id_supplier") REFERENCES "suppliers"("id_supplier")
)

CREATE TABLE "orders" (
	"id_order"	INTEGER,
	"id_user"	INTEGER,
	"id_product"	INTEGER,
	"order_date"	INTEGER,
	"total_price"	NUMERIC,
	PRIMARY KEY("id_order" AUTOINCREMENT),
	FOREIGN KEY("id_product") REFERENCES "products"("id_product"),
	FOREIGN KEY("id_user") REFERENCES "users"("id_user")
)

Recordar que lo primero que se tiene quedar de alta es la tabla USERS, después SUPPLIERS despues PRODUCTS y por último ORDERS. El orden es OBLIGATORIO y fundamental, tal como esta especificado, para que no haya errores en su definición.

## REGISTROS INICIALES PARA QUE PUEDA FUNCIONAR LA APLICACION

Inserts de la tabla USERS:

INSERT INTO USERS(name,username,password,role,tel,address,zip_code,city,country) VALUES('Miguel Angel','m18',miguel,'admin','+34667818818','Calle Mur,1','50004','Zaragoza','España');

INSERT INTO USERS(name,username,password,role,tel,address,zip_code,city,country) VALUES('Alessia','a18',juan,'admin','+34605788521','Calle Nor,2','50012','Zaragoza','España');

INSERT INTO USERS(name,username,password,role,tel,address,zip_code,city,country) VALUES('Alvaro','a18',david,'admin','+34605736125','Calle Sur,23','50011','Zaragoza','España');

INSERT INTO USERS(name,username,password,role,tel,address,zip_code,city,country) VALUES('roberto','roberto',r,'user','+34604642564','Calle Jesus,18','50001','Zaragoza','España');

Inserts tabla SUPPLIERS

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('RetroMovil','+34607658712','Calle Tar,4','50500','Tarazona','España','retropc.es','retropc@gmail.com');

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('Pantallas Christian','+34605787214','Calle Sev,5','41012','Sevilla','España','segundavidaPc.es','mhidalgo@gmail.com');

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('Locutorio Avda Madrid 112','+34976521697','Calle Cadiz,12','50004','Zaragoza','España','game.es','gameZcadiz@game.com');

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('Star Games','+34978881697','Centro Independencia,21','50004','Zaragoza','España','stargames.es','stargames@star.com');

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('Retro Games','+34976882296','poligono Centrovia,21','50250','La Muela','España','retrogames.es','retrogames@games.com');

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('CEX','+34976111699','Calle Dr Val-Carreres,1','50004','Zaragoza','España','cex.com','cexzar@cex.com');	

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('Alex moviles','+34979221688','Calle Bilbao,9','50004','Zaragoza','España','oldschool.com','oldschoolzgz@retropc.com');	

INSERT INTO SUPPLIERS(name,tel,address,zip_code,city,country,website,email) VALUES('RetroIphone','+3497674767','Calle San Juan Bosco,8','50010','Zaragoza','España','retromac.com','retromaczgz@retromac.com');

Inserts de la tabla PRODUCTS

INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('Nokia 3310','Micrordenador de 8 bits de los 80, el micrordenado mas vendido en el mundo',180.50,1,'no_image.jpg', '1982-01-02','Bueno con roces en la entrada de cartuchos',1); INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('Motorola RAZR','Micrordenador de 8 bits de los 80, con mucho exito en Europa, Britanico',120.80,1,'no_image.jpg', '1982-01-03','Decente, las letras de las teclas no se ven bien',1); INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('Sony Ericsson W810','Micrordenador de 8 bits de los 80, con mucho exito en España, muy buen Basic',150,1,'no_image.jpg', '1985-01-05','Buena, El cassete integrado falla a veces al leer',2); INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('Iphone11','Micrordenador de 8 bits de los 80, con mucho exito en Japon',198.80,1,'no_image.jpg', '1984-01-04','Bueno, no se aprecian defectos',2); INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('Huawei p20','Micrordenador de 16 bits de los 80, ordenador con sistema de ventanas',201,1,'no_image.jpg', '1985-06-01','Buena, la disquetera muestra algun error de lectura',2); INSERT INTO PRODUCTS(product_name,description,sale_price,stock_units,image,release_date,product_status,id_supplier) VALUES('HTC ThunderBolt','Pc de 16 bits de finales de los 80, con 20MB de disco duro',129.99,1,'no_image.jpg', '1988-05-15','Decente, el monitor de fosforo verde tarda encender',3);