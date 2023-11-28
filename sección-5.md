Mostrar los clientes que han realizado al menos una reserva.

```sql
SELECT c.id_cliente,c.nombre, direccion, telefono
FROM clienteplsql c
LEFT JOIN reservaplsql r ON c.id_cliente = r.id_cliente
WHERE r.id_cliente IS NOT NULL;
```
<img width="846" alt="Captura de pantalla 2023-11-28 a la(s) 5 38 59 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/4dad077b-d3e1-4145-adb9-5545abea1c82">

Esta consulta selecciona los identificadores, nombres, direcciones y teléfonos de los clientes que tienen al menos una reserva asociada en la base de datos, utilizando las tablas `clienteplsql` y `reservaplsql`. La cláusula `LEFT JOIN` se usa para incluir todos los clientes, pero el filtro `WHERE r.id_cliente IS NOT NULL` restringe los resultados solo a aquellos clientes que efectivamente han realizado reservas.


Mostrar los autos que no han sido alquilados aún.

```sql
SELECT * FROM autoplsql
WHERE id_auto NOT IN (SELECT id_auto FROM alquilerplsql);
```
<img width="335" alt="Captura de pantalla 2023-11-28 a la(s) 5 40 42 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/52fc02f9-2218-4e6b-b35d-0b41f3fcc84f">


Esta consulta selecciona todos los registros de la tabla `autoplsql` que no tienen una entrada correspondiente en la tabla `alquilerplsql`. En otras palabras, devuelve los autos que nunca han sido alquilados, según los registros en la base de datos.


Encontrar los clientes que han alquilado el mismo auto más de una vez.


```sql
SELECT c.NOMBRE FROM clienteplsql c
INNER JOIN alquilerplsql a ON c.ID_CLIENTE = a.ID_CLIENTE
GROUP BY c.NOMBRE
HAVING COUNT(a.ID_AUTO) > 1;
```
<img width="196" alt="Captura de pantalla 2023-11-28 a la(s) 5 41 52 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/465e48db-f605-4957-b1d2-3aa9848c3413">

Esta consulta selecciona los nombres de los clientes de la tabla `clienteplsql` que han alquilado más de un auto, según los registros en la tabla `alquilerplsql`. La consulta agrupa los resultados por el nombre del cliente y utiliza la cláusula `HAVING` para filtrar solo aquellos clientes que tienen más de un alquiler registrado.

Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.

```sql
SELECT DISTINCT * FROM clienteplsql c
INNER JOIN alquilerplsql al ON c.id_cliente = al.id_cliente
INNER JOIN reservaplsql r ON r.id_reserva = al.id_reserva
INNER JOIN sucursalplsql su ON su.id_sucursal = r.id_sucursal
WHERE ciudad = 'Bogotá';
```
<img width="1177" alt="Captura de pantalla 2023-11-28 a la(s) 5 43 15 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/f2fb8ee0-d7f2-4caf-9706-3077d8617d13">

Esta consulta selecciona registros únicos de la tabla `clienteplsql` que tienen relaciones correspondientes en las tablas `alquilerplsql`, `reservaplsql`, y `sucursalplsql`, con la condición específica de que la ciudad de la sucursal sea 'Bogotá'. La consulta utiliza múltiples `INNER JOIN` para conectar las tablas basándose en las relaciones entre los identificadores de cliente, reserva, alquiler y sucursal.

Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva.

```sql
SELECT DISTINCT au.*, su.* FROM autoplsql au
INNER JOIN alquilerplsql al ON (au.id_auto = al.id_auto)
INNER JOIN reservaplsql r ON (r.id_reserva = al.id_reserva AND al.id_cliente =
r.id_cliente)
INNER JOIN sucursalplsql su ON (su.id_sucursal = r.id_sucursal)
WHERE su.id_sucursal = 210;
```

<img width="730" alt="Captura de pantalla 2023-11-28 a la(s) 5 44 17 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/355ec4f5-f208-4278-9512-c5b75223461e">

Esta consulta retorna todos los campos de las tablas autoplsql y sucursalplsql para los autos que están relacionados con alquileres y reservas en la sucursal con id_sucursal igual a 210.
