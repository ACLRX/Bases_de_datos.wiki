Contar cuántos autos hay de cada marca en la tabla "Auto".
```sql
SELECT marca,count(marca) AS total
FROM autoplsql GROUP BY marca;
```
<img width="195" alt="Captura de pantalla 2023-11-28 a la(s) 5 20 02 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/ac6428c5-5dc7-499a-8612-4adb2ccab68a">

Esta consulta SQL devuelve la cantidad total de autos por cada marca en la tabla `autoplsql`, agrupando los resultados por la marca del auto.

Calcular la duración promedio de los alquileres.
```sql
SELECT round(avg(fecha_fin-fecha_inicio),1) AS tiempoPromedio
FROM alquilerplsql;
```

Esta consulta calcula el tiempo promedio de alquiler (diferencia entre `fecha_fin` y `fecha_inicio`) en la tabla `alquilerplsql`, redondeando el resultado a un decimal.

Mostrar el número total de reservas realizadas en cada sucursal.

Calcular la duración promedio de los alquileres.

```sql
SELECT nombre, count(id_reserva) as total
FROM sucursalplsql su
INNER JOIN reservaplsql r ON r.id_sucursal = su.id_sucursal GROUP BY nombre;
```
<img width="313" alt="Captura de pantalla 2023-11-28 a la(s) 5 32 16 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/4ceab585-3642-4a2c-b0ca-dbb27d5948b5">

Esta consulta calcula el número total de reservas para cada sucursal, agrupando los resultados por el nombre de la sucursal en la base de datos que incluye las tablas `sucursalplsql` y `reservaplsql`. 

Encontrar el cliente que ha realizado la mayor cantidad de alquileres.

```sql
WITH ClienteAlquileres AS (
SELECT
c.id_cliente,
c.nombre,
c.direccion,
c.telefono,
COUNT(al.id_alquiler) AS cantidad_alquileres,
RANK() OVER (ORDER BY COUNT(al.id_alquiler) DESC) AS ranking
FROM clienteplsql c
INNER JOIN alquilerplsql al ON al.id_cliente = c.id_cliente
GROUP BY
c.id_cliente, c.nombre, c.direccion, c.telefono)
SELECT
id_cliente,nombre,direccion,telefono,cantidad_alquileres
FROM ClienteAlquileres
WHERE ranking = 1;
```

<img width="972" alt="Captura de pantalla 2023-11-28 a la(s) 5 34 20 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/a20bf2de-2681-460b-86a1-8a0253c71960">

Lista de clientes que son los principales usuarios del servicio de alquiler, basado en el número total de alquileres que han realizado.

Calcular el promedio de años de los autos en la tabla "Auto".

```sql
SELECT round(avg(ano)) AS promedio FROM autoplsql;
```
<img width="141" alt="Captura de pantalla 2023-11-28 a la(s) 5 37 09 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/e918edb0-0dff-4a30-a2d9-6f5d00e62f82">

Esta consulta calcula el promedio del año (presumiblemente el año de fabricación o modelo) de los autos en la tabla `autoplsql`, redondeando el resultado al número entero más cercano.

