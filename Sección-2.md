Mostrar los clientes que se llaman "Juan".

```sql
SELECT * FROM ClientePLSQL 
Where NOMBRE LIKE 'Juan%';
```
<img width="789" alt="Captura de pantalla 2023-11-28 a la(s) 4 50 12 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/5bc87cf9-373b-4418-bfeb-a02814b6b0f2">

Esta consulta retorna cuantos clientes se llaman Juan, para la base de datos utilizada se registran 3 clientes con este nombre.

Mostrar los autos de marca "Toyota".

```sql
SELECT * FROM AutoPLSQL
WHERE MARCA = 'Toyota'; 
```

<img width="350" alt="Captura de pantalla 2023-11-28 a la(s) 4 52 31 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/785b945c-d7cd-4114-ae17-89eaa798f737">


Retorna la cantidad de Autos que son de marca Toyota, para la base de datos no se regitra ningun registro, 
esto significa que no hay ningún auto de la marca Toyota.

Mostrar los alquileres que ocurrieron después de una fecha específica.

```sql
SELECT * FROM AlquilerPLSQL
WHERE FECHA_INICIO > '01-09-2023'; 
```
<img width="643" alt="Captura de pantalla 2023-11-28 a la(s) 4 54 10 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/c6cfabd7-009d-4b59-aff5-cb9da5972bcc">


Esta consulta retorna todos los alquieres realizados despues de la fecha establecida. Para la base de datos se utilizo 
la fecha 01-09-2023 en la que se encontraron 78 registros. 

Mostrar las sucursales ubicadas en "Madrid".

```sql
SELECT * FROM SucursalPLSQL
WHERE CIUDAD = 'Madrid'; 
```
<img width="313" alt="Captura de pantalla 2023-11-28 a la(s) 4 55 21 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/aeb6eb0d-2a58-40ee-a559-d7b706b82d4e">


Esta consulta retorna cuantas sucursales estan ubicadas en la ciudad que pida el usuario. Para la base se registran 0 registros, es decir
que no hay ninguna sucursal en Madrid. 

Mostrar las reservas realizadas por un cliente específico.

```sql
SELECT * FROM ReservaPLSQL
WHERE ID_CLIENTE = 700; 
```

<img width="398" alt="Captura de pantalla 2023-11-28 a la(s) 4 56 39 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/5960bd3a-62c7-44f9-9650-bade581b9806">


Esta consulta retorna el total de resevas hechas por un cliente especifico. Para la base se registran 4 reservas para el cliente con el 
id 700. 