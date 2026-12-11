# SXE14 — Manual de procedimientos SQL en Odoo

## 1. COPIA Y RESTAURACIÓN

### 1.1. Realizar una copia de seguridad

Se accede al gestor de bases de datos de Odoo mediante la dirección `/web/database/manager`.

En el listado de bases de datos se localiza `demo` y se selecciona la opción **Backup** para realizar una copia de seguridad.

A continuación, se introduce la master password y se selecciona el formato de copia correspondiente. Se confirma la operación y se descarga el archivo generado, que se utilizará posteriormente para restaurar la base de datos.

![cap1](caps2/Captura%20desde%202026-12-11%2009-31-49.png)

![cap2](caps2/Captura%20desde%202026-12-11%2009-32-52.png)

### 1.2. Restaurar la base de datos

Se vuelve al gestor de bases de datos `/web/database/manager` y se selecciona la opción **Restore Database**.

En el formulario de restauración se introduce el archivo de copia de seguridad descargado anteriormente y se asigna `demo_rest` como nombre de la nueva base de datos.

Se introduce la contraseña maestra y se activa la opción **This database is a copy**, para indicar que se trata de una copia de la base original y no de una base de datos independiente.

Finalmente, se confirma la restauración y se espera a que Odoo termine el proceso. Una vez finalizado, aparece `demo_rest` en el listado de bases de datos disponibles.

![cap3](caps2/Captura%20desde%202026-12-11%2009-33-29.png)

![cap4](caps2/Captura%20desde%202026-12-11%2009-36-20.png)

![cap5](caps2/Captura%20desde%202026-12-11%2009-36-56.png)

### 1.3. Comprobar la restauración

Se accede a pgAdmin y se establece conexión con el servidor PostgreSQL.

Primero se selecciona la base de datos `demo` y se abre **Query Tool** para ejecutar una consulta que contabiliza los contactos, las facturas y los adjuntos.

Se repite el mismo procedimiento seleccionando `demo_rest` y ejecutando exactamente la misma consulta.

A continuación, se comparan los resultados de ambas bases de datos para comprobar que contienen los mismos registros.

Los resultados coinciden en ambas bases de datos, por lo que se comprueba que la restauración se ha realizado correctamente.

![cap6](caps2/Captura%20desde%202026-12-11%2014-03-19.png)

![cap7](caps2/Captura%20desde%202026-12-11%2014-03-29.png)

---

## 2. CONSULTAS SQL

### 2.1. CONSULTA 1 — Contactos, empresas y países

Para obtener esta información se utiliza la tabla `res_partner`, relacionándola consigo misma mediante el campo `parent_id`. De esta manera se puede identificar la empresa asociada a cada contacto.

También se relaciona con `res_country` mediante el campo `country_id` para recuperar el país correspondiente.

Se ejecuta la consulta y se comprueba que aparecen los contactos junto con su empresa y país.


![cap8](caps2/Captura%20desde%202026-12-11%2010-13-06.png)

![cap9](caps2/Captura%20desde%202026-12-11%2010-13-17.png)

### 2.2. CONSULTA 2 — Clientes con más de dos facturas

La consulta relaciona la tabla `account_move`, donde se almacenan las facturas, con `res_partner`, que contiene los clientes.

Se filtran las facturas de venta que están contabilizadas y que pertenecen a la compañía seleccionada. De esta manera se evita incluir otros tipos de movimientos o facturas de otra compañía.

Se utilizan las funciones `COUNT()` para contar las facturas de cada cliente, `SUM()` para calcular los importes acumulados y `MAX()` para obtener la fecha de la última factura.

A continuación, mediante `GROUP BY`, se agrupan los registros por cliente y con `HAVING` se muestran únicamente aquellos que tienen más de dos facturas.

![cap10](caps2/Captura%20desde%202026-12-11%2011-48-55.png)

#### PRUEBA EN ODOO

![cap11](caps2/Captura%20desde%202026-12-11%2011-42-07.png)

#### CREACIÓN Y SELECT VIEW

Se ejecuta el código y se comprueba que PostgreSQL confirma la creación de la vista.

Una vez creada, se ejecuta la siguiente consulta para acceder a sus resultados y mostrar únicamente los clientes que tienen 4 o más facturas.

![cap12](caps2/Captura%20desde%202026-12-11%2011-51-18.png)

![cap13](caps2/Captura%20desde%202026-12-11%2011-52-21.png)

#### CLAVES FORÁNEAS

Se accede al navegador de objetos de pgAdmin y se selecciona la base de datos `demo`.

Se despliega el apartado **Schemas**, se accede a `public` y se localizan las tablas que se quieren consultar.

Dentro de cada tabla se despliega el apartado **Constraints** y, posteriormente, **Foreign Keys**, donde se pueden revisar las relaciones existentes con otras tablas.

Se identifican las siguientes relaciones:

| Tabla origen | Campo | Tabla destino |
|---|---|---|
| account_move | partner_id | res_partner |
| account_move | journal_id | account_journal |
| account_move | company_id | res_company |
| res_partner | parent_id | res_partner |

Se comprueba que `account_move` utiliza claves foráneas para relacionar las facturas con los contactos, los diarios y las compañías. También se observa que `res_partner` utiliza `parent_id` para relacionar los contactos con sus empresas.

![cap14](caps2/Captura%20desde%202026-12-11%2012-00-32.png)

![cap15](caps2/Captura%20desde%202026-12-11%2012-02-03.png)

#### CONSULTA 3 — Empresas sin facturas

La consulta utiliza `NOT EXISTS` para comprobar qué empresas no tienen facturas de cliente ni de proveedor asociadas a la compañía contable seleccionada.

Se ejecuta la consulta y se revisan los registros devueltos. 

![cap16](caps2/Captura%20desde%202026-12-11%2012-15-46.png)

#### CONSULTA 4 — Productos y precios

La consulta accede a la tabla `product_template` para obtener la referencia, el nombre y el precio de venta de los productos.

Como el nombre del producto está almacenado en formato JSONB, se utiliza el operador `->>` para extraer el nombre en español. También se utiliza `COALESCE()` para obtener el nombre en inglés cuando no está disponible el español.

Finalmente, se ejecuta la consulta y se comprueba que los productos aparecen ordenados de mayor a menor precio mediante `ORDER BY`.

![cap17](caps2/Captura%20desde%202026-12-11%2012-17-24.png)

![cap18](caps2/Captura%20desde%202026-12-11%2012-17-41.png)

---

## 3. MODIFICACIÓN DE DATOS

Todas las modificaciones de este apartado se realizan exclusivamente sobre `demo_rest`, manteniendo intacta la base de datos original.

### 3.1. CREACIÓN TABLA

Se introduce la sentencia `CREATE TABLE` para crear una tabla denominada `visitas_comerciales`, destinada a almacenar las visitas realizadas a los clientes.

La tabla se define con los siguientes campos:

- `id`: identificador autoincremental que actúa como clave primaria.
- `cliente_id`: identificador del cliente y clave foránea hacia `res_partner`.
- `fecha_visita`: fecha en la que se realiza la visita.
- `resumen`: descripción de los asuntos tratados.
- `pedido_conseguido`: campo booleano que indica si se ha conseguido un pedido.

Se ejecuta la sentencia y se comprueba que PostgreSQL confirma la creación de la tabla.

![cap19](caps2/Captura%20desde%202026-12-11%2012-33-51.png)

### 3.2. INSERT Y UPDATE

Se prepara una sentencia `INSERT INTO` para introducir tres visitas comerciales en la tabla `visitas_comerciales`.

Se indican los campos `cliente_id`, `fecha_visita` y `resumen`, asociando cada visita a un cliente existente en `res_partner`.

Se ejecuta la consulta y se utiliza `RETURNING` para mostrar los registros insertados y comprobar los identificadores generados automáticamente.

A continuación, se realiza una modificación mediante `UPDATE`. Se selecciona la visita con identificador `1` y se cambia el campo `pedido_conseguido` a `TRUE`.

Se ejecuta la actualización y se comprueba el resultado mediante `RETURNING`, verificando que la visita aparece modificada correctamente.

![cap20](caps2/Captura%20desde%202026-12-11%2012-37-14.png)

![cap21](caps2/Captura%20desde%202026-12-11%2012-38-01.png)

### 3.3. DELETE E ID INEXISTENTE

Se ejecuta una sentencia `DELETE` para eliminar la visita con identificador `2`.

Se utiliza `RETURNING` para comprobar el registro que se ha eliminado. Después, se realiza una consulta `SELECT` sobre `visitas_comerciales` para verificar que únicamente permanecen las visitas que no se han eliminado.

A continuación, se comprueba el funcionamiento de la clave foránea intentando insertar una visita con un `cliente_id` inexistente, en este caso `10000`.

Se ejecuta la sentencia y PostgreSQL devuelve un error porque no existe ningún cliente con ese identificador en `res_partner`.

Se comprueba así que la clave foránea impide insertar visitas asociadas a clientes inexistentes.

![cap22](caps2/Captura%20desde%202026-12-11%2012-43-07.png)

![cap23](caps2/Captura%20desde%202026-12-11%2012-43-38.png)

![cap24](caps2/Captura%20desde%202026-12-11%2012-45-24.png)

### 3.4. CAMBIO DOMINIO CORREO

Se comprueban los contactos asociados a Acme mediante el campo `parent_id`.

Se ejecuta una sentencia `UPDATE` para modificar los correos electrónicos de la empresa y de sus contactos, sustituyendo el dominio anterior por `@acme.example.com`.

Para realizar la sustitución se utiliza `replace()`, conservando la parte del correo anterior a la arroba y cambiando únicamente el dominio.

Se utiliza `RETURNING` para mostrar los registros modificados y comprobar que las nuevas direcciones se han guardado correctamente.

Finalmente, se accede a Odoo y se revisan los contactos para verificar que los cambios también aparecen en la aplicación.

![cap25](caps2/Captura%20desde%202026-12-11%2012-50-19.png)

---

## 4. RENDIMIENTO Y OPTIMIZACIÓN

### 4.1. COMPROBACIÓN DOCKER STATS

Se abre una terminal del sistema y se ejecuta el comando `docker stats` para visualizar el consumo de recursos de los contenedores que forman parte del entorno.

Se deja la terminal abierta y se observa la información correspondiente a los contenedores de Odoo, pgAdmin y PostgreSQL.

Mientras se muestran las estadísticas, se ejecuta desde pgAdmin la creación de una tabla de pruebas con cinco millones de registros.

Durante la operación se observan los porcentajes de CPU, la memoria utilizada, el tráfico de red y la actividad de disco.

Se comprueba que PostgreSQL presenta el mayor consumo de memoria en el momento de la captura. Los porcentajes de CPU corresponden a una medición puntual y pueden variar durante la ejecución.

![cap26](caps2/Captura%20desde%202026-12-11%2012-58-47.png)

### 4.2. EXPLAIN ANALYZE SIN ÍNDICE

Se comprueba que existe la tabla `prueba_ventas`, que contiene cinco millones de registros generados para realizar las pruebas de rendimiento.

A continuación, se ejecuta la siguiente consulta utilizando `EXPLAIN ANALYZE`.

La consulta busca las ventas del cliente `1234` realizadas durante los últimos 90 días.

Se identifica el tipo de escaneo utilizado. Al no existir todavía un índice sobre los campos de búsqueda, PostgreSQL utiliza `Parallel Seq Scan`.

Se anota el tiempo de ejecución para poder compararlo posteriormente con el resultado obtenido después de crear el índice.

![cap27](caps2/Captura%20desde%202026-12-11%2013-00-36.png)

![cap28](caps2/Captura%20desde%202026-12-11%2013-06-54.png)

### 4.3. CREACIÓN E IMPLEMENTACIÓN ÍNDICE

Se ejecuta la sentencia `CREATE INDEX` para crear un índice compuesto sobre los campos `cliente` y `fecha`.

Se ejecuta la consulta y se espera a que PostgreSQL termine de crear el índice.

Este índice permite localizar de forma más eficiente los registros de un cliente y filtrar las ventas por fecha, evitando tener que recorrer toda la tabla para cada consulta.

![cap29](caps2/Captura%20desde%202026-12-11%2013-09-21.png)

![cap30](caps2/Captura%20desde%202026-12-11%2013-09-53.png)

### 4.4. COMPROBACIÓN DEL ÍNDICE

Una vez creado el índice, se vuelve a ejecutar exactamente la misma consulta del apartado anterior mediante `EXPLAIN ANALYZE`.

Se revisa el nuevo plan de ejecución y se comprueba que PostgreSQL utiliza el índice creado mediante las operaciones `Bitmap Index Scan` y `Bitmap Heap Scan`.

Se compara el resultado con la ejecución anterior y se verifica que se siguen obteniendo las mismas 305 filas, pero en un tiempo menor.

Se comprueba que el tiempo de ejecución pasa de 76,916 ms a 1,530 ms.

![cap31](caps2/Captura%20desde%202026-12-11%2013-10-36.png)

## 6. INCIDENCIAS

Durante la comprobación en Odoo de la consulta2 tuve problemas porque en Odoo me salían datos diferentes. Lo arreglé filtrando bien las búsquedas ya que, la consulta estaba bien hecha.

## 7. DECLARACIÓN USO DE IA

Usé ChatGPT para que me corrigiera y ayudara con las consultas y para redactar este Readme de forma tećnica.