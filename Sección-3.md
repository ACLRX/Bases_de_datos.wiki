Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.

```sql
SELECT A.id_alquiler, C.nombre AS Nombre_Cliente, AU.marca AS Marca_Auto, A.fecha_inicio, A.fecha_fin
FROM AlquilerPLSQL A
JOIN ClientePLSQL C ON A.id_cliente = C.id_cliente
JOIN AutoPLSQL AU ON A.id_auto = AU.id_auto;
```
<img width="625" alt="Captura de pantalla 2023-11-28 a la(s) 5 01 32 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/ed5b6b2e-968c-4c68-a889-17f2f679c930">


Esta consulta retorna una tabla que muestra el nombres del cliente y la marca del auto alquilado.

Mostrar los clientes que han realizado reservas en una sucursal específica.

```sql
SELECT c.id_cliente, c.nombre, direccion, telefono, r.id_sucursal, su.nombre AS nombre_sucursal
FROM clienteplsql c
INNER JOIN reservaplsql r ON c.id_cliente = r.id_cliente 
INNER JOIN sucursalplsql su ON su.id_sucursal = r.id_sucursal
WHERE r.id_sucursal = '35';
```

<img width="1119" alt="Captura de pantalla 2023-11-28 a la(s) 5 02 44 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/594a849f-dba4-47ce-adfa-a76fcc743d16">

Retorna todos los clientes que han reservado en cierta sucursal, para la base de datos se utilizo un id de sucursal = 65 de donde 
registran 62 registros. 

Mostrar los autos que han sido alquilados junto con los nombres de los clientes.

```sql
SELECT c.NOMBRE AS NOMBRE, a.MARCA AS MARCA, a.MODELO AS MODELO,
a.ANO AS ANO
FROM alquilerplsql al
JOIN clienteplsql c ON al.ID_CLIENTE = c.ID_CLIENTE
JOIN autoplsql a ON al.ID_AUTO = a.ID_AUTO;
```
<img width="395" alt="Captura de pantalla 2023-11-28 a la(s) 5 05 10 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/38490dc6-226d-4829-b413-63c58b86aded">

Esta consulta devuelve los nombres de clientes y las marcas, modelos y años de los autos alquilados en una base de datos de alquileres.

Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.

```sql
SELECT r.*, c.NOMBRE, s.CIUDAD
FROM reservaplsql r
JOIN clienteplsql c ON r.ID_CLIENTE = c.ID_CLIENTE
JOIN sucursalplsql s ON r.ID_SUCURSAL = s.ID_SUCURSAL;
```

<img width="880" alt="Captura de pantalla 2023-11-28 a la(s) 5 08 50 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/68a54fd9-3279-4b4d-989e-9354538a9552">

Esta consulta selecciona todos los datos de reservas, junto con los nombres de los clientes y las ciudades de las sucursales correspondientes, de una base de datos de reservas.

Mostrar los clientes que no han realizado ninguna reserva.

```sql
SELECT c.* FROM clienteplsql c
LEFT JOIN reservaplsql r ON r.id_cliente = c.id_cliente WHERE r.id_reserva is null;
```
<img width="788" alt="Captura de pantalla 2023-11-28 a la(s) 5 11 35 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/1c2b6418-c891-4db1-99e9-f02391328ec5">

Esta consulta selecciona todos los datos de los clientes que no tienen ninguna reserva asociada en una base de datos de clientes y reservas.
