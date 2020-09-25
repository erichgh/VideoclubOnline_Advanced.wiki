# Instrucciones de despliegue de la aplicación

### Creación base de datos

En primer lugar, debemos crear la base de datos con las pelicúlas. Para ello, ejecutamos los siguientes comandos:
 - createdb -U <nombre_usuario> <nombre_bd>
 - psql -U <nombre_usuario> <nombre_bd> < dump_v1_3.sql

Ajustes necesarios para configurar el usuario de la base de datos, el nombre de la base de datos y la conexión con la misma:
 - Modificamos el fichero database.py, en particular la sentencia create_engine.
 - Modificar el fichero actualiza.sql, modificando la sentencia de GRANT ALL PRIVILEGES
	
### Ficheros SQL
	
Dentro del directorio SQL, nos encontramos los siguientes ficheros, que debemos ejecutar en la base de datos previamente creada:

 - Script actualiza.sql: Revisión de la base de datos proporcionada en dump_v1_3.sql, e implementación de restricciones pendientes. El código se encuentra comentado con el motivo de los cambios.

 - Consulta SetPrice.sql: Actualiza los precios de las películas, sabiendo que estos se han incrementado un 2% anualmente

 - Procedimiento almacenado setOrderAmount.sql: Completa las columnas 'netamount' (suma de los precios de las películas del pedido) y 'totalamount' ('netamount' más impuestos) de la tabla 'orders' cuando éstas no contengan ningún valor. 

 - Función postgreSQL getTopVentas.sql: Función que recibe como argumento un año y devuelve para ese año y los siguientes la película que más se ha vendido

 - Función postgreSQL getTopMonths.sql: Función que recibe unos umbrales de número de productos y de importe ('totalamount') acumulados, y devuelve los meses (en realidad la pareja año-mes) en los que se ha superado alguno de los dos umbrales, junto con su importe y productos.

 - Trigger updOrders.sql: Trigger que actualiza la información de la tabla 'orders' cuando se añade, actualiza o elimina un artículo al carrito

 - Trigger updInventory: Trigger que actualiza la información de las tabla 'inventory' y 'orders' cuando se finaliza la compra. El trigger también crea una alerta en la nueva tabla llamada 'alertas' si la cantidad en stock llega a cero (introducida con el script actualiza.sql).


Podemos encontrar el diagrama entidad relación de la base de datos en el fichero ER_diagram.pdf.


### Despliegue de la aplicación

Para desplegar la aplicación, tenemos que ejecutar los siguientes comandos en la carpeta raiz del proyecto:

#### Primera vez que ejecutamos:

 - virtualenv -p python3 si1pyenv
 - source si1pyenv/bin/activate
 - pip3 install Flask SQLAlchemy Flask-SQLAlchemy SQLAlchemy-Utils
 - pip3 install psycopg2 itsdangerous Flask-Session
 - python3 -m app
 - deactivate

#### Sucesivas ejecuciones:

 - source si1pyenv/bin/activate
 - python3 -m app
