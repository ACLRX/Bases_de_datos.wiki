```sql
SELECT * FROM ClientePLSQL;
```

<img width="811" alt="Captura de pantalla 2023-11-28 a la(s) 10 28 07 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/5613c769-572f-4c99-9077-efb286d37213">



```sql
SELECT * FROM AutoPLSQL; 
```

<img width="289" alt="Captura de pantalla 2023-11-28 a la(s) 10 28 25 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/bb95d0ff-db59-4186-96e5-f58f5f8c04b3">



```sql
SELECT * FROM AlquilerPLSQL;
```

<img width="598" alt="Captura de pantalla 2023-11-28 a la(s) 10 28 36 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/68bffa69-8ba3-408d-9dad-811f35e4fd9b">

```sql
SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 
```

<img width="372" alt="Captura de pantalla 2023-11-28 a la(s) 10 33 43 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/2a7445f9-78b7-44cb-9c8e-e340f6e3fc04">


```sql
SELECT cli.nombre AS NombreCliente,
aut.marca AS MarcaAuto,
aut.modelo AS ModeloAuto
FROM ClientePLSQL cli
INNER JOIN AlquilerPLSQL alq ON cli.id_cliente = alq.id_cliente
INNER JOIN AutoPLSQL aut ON alq.id_auto = aut.id_auto;
```

<img width="370" alt="Captura de pantalla 2023-11-28 a la(s) 10 34 57 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/14f89192-b571-4b9c-93c3-5b77eea5ef1c">


```sql
SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON
a.id_auto = al.id_auto;
```
<img width="216" alt="Captura de pantalla 2023-11-28 a la(s) 10 36 00 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/09a65b46-e131-4a65-a73c-713349d5dbfc">


```sql
SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1;
```
<img width="468" alt="Captura de pantalla 2023-11-28 a la(s) 10 36 42 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/5dc69fc6-b6d2-42ec-acd3-291b023ed6aa">


```sql
SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;
```
<img width="473" alt="Captura de pantalla 2023-11-28 a la(s) 10 37 24 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/3ef28bd9-2db7-48e2-97cf-3033b745ea88">


```sql
SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;
```
<img width="372" alt="Captura de pantalla 2023-11-28 a la(s) 10 38 02 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/1196507d-194b-41a7-a405-5672c146e908">

Corrección 
SELECT DISTINCT alquilerplsql.* FROM alquilerplsql JOIN reservaplsql ON
alquilerplsql.id_reserva = reservaplsql.id_reserva WHERE id_sucursal = 1;
```

<img width="614" alt="Captura de pantalla 2023-11-28 a la(s) 10 38 49 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/c602ab45-ed23-40ec-b57b-6a7526cefb84">

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27';
```
<img width="525" alt="Captura de pantalla 2023-11-28 a la(s) 10 39 41 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/6f96220b-cb71-419e-8619-23c04e7a5944">

Corrección

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '27/09/2023';
```

<img width="601" alt="Captura de pantalla 2023-11-28 a la(s) 10 41 25 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/68d90c9c-5f59-4c27-847e-f757370a4635">


```sql
SELECT COUNT(*) FROM AlquilerPLSQL;
```
<img width="133" alt="Captura de pantalla 2023-11-28 a la(s) 10 46 27 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/debb48e5-8af7-44e5-a1b4-a5432971c9fe">


```sql
SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente =
a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE
s.nombre = 'Sucursal Central';
```

<img width="421" alt="Captura de pantalla 2023-11-28 a la(s) 10 47 06 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/e4fe9325-2b77-4a88-90f1-35da9fcecc1c">


Corrección
```sql
SELECT DISTINCT c.*
FROM ClientePLSQL c
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente
JOIN ReservaPLSQL r ON a.id_reserva = r.id_reserva AND a.id_cliente = r.id_cliente
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal
WHERE s.nombre = 'Sucursal Central';
```
<img width="308" alt="Captura de pantalla 2023-11-28 a la(s) 10 47 50 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/9b084e2d-7345-49f7-98c6-4c61d0aeb519">


```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a
```

<img width="170" alt="Captura de pantalla 2023-11-28 a la(s) 10 48 44 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/b491f361-cd2f-48e2-9f6c-17f9e6cd0cf7">

```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON
a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';
```
<img width="181" alt="Captura de pantalla 2023-11-28 a la(s) 10 49 20 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/470d78dd-3d63-4b17-8cb6-bfd02e8f8a02">

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;
```

<img width="607" alt="Captura de pantalla 2023-11-28 a la(s) 10 50 11 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/745a0055-aba2-4f8a-8102-077cc9064e62">

```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN
AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY
numero_alquileres DESC LIMIT 1;
```

<img width="423" alt="Captura de pantalla 2023-11-28 a la(s) 10 51 04 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/c3aa064d-d62f-4518-ae72-2a673b80da45">

```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo
ORDER BY numero_alquileres DESC LIMIT 1;
```

<img width="402" alt="Captura de pantalla 2023-11-28 a la(s) 10 51 41 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/83e913ee-d8ce-43dc-8f5c-8384f1daa54c">

```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN
AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

<img width="416" alt="Captura de pantalla 2023-11-28 a la(s) 10 53 50 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/3de7f1c5-a1de-4c23-9a9f-ac76f0cd7cdf">


```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS
numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM
fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```
<img width="409" alt="Captura de pantalla 2023-11-28 a la(s) 10 55 00 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/2f4b22d7-587a-4e3e-96c9-e3b08416c25e">

Corrección

```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS
numero_alquileres
FROM AlquilerPLSQL
GROUP BY EXTRACT(MONTH FROM fecha_inicio)
ORDER BY COUNT(*) DESC
FETCH FIRST 1 ROWS ONLY;
```

<img width="235" alt="Captura de pantalla 2023-11-28 a la(s) 10 55 43 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/31164e49-ee65-4b9b-84ec-49a18e25a89c">


```sql
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS
numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM
fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;
```

<img width="329" alt="Captura de pantalla 2023-11-28 a la(s) 10 56 19 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/39484539-e343-4022-a6d7-2de762897eaa">


Corrección

```sql
SELECT dia_semana AS DIA, numero_alquileres AS Alquileres
FROM (
SELECT TRIM(TO_CHAR(fecha_inicio, 'Day')) AS dia_semana, COUNT(*) AS numero_alquileres
FROM AlquilerPLSQL
GROUP BY TRIM(TO_CHAR(fecha_inicio, 'Day'))
ORDER BY COUNT(*) DESC)
WHERE ROWNUM <= 1
```

<img width="159" alt="Captura de pantalla 2023-11-28 a la(s) 10 57 07 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/865ef870-7c7d-4bc3-ac27-e00c5c521d93">


```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;
```
<img width="365" alt="Captura de pantalla 2023-11-28 a la(s) 10 58 07 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/fda3af53-8ae8-45de-a151-9b32cdd475f4">


```sql
 SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;
```


<img width="364" alt="Captura de pantalla 2023-11-28 a la(s) 10 58 18 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/f095007f-82b8-4c1e-a957-0e4d1b218ab2">


