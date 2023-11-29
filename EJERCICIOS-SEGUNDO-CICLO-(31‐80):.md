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
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```
```sql
SELECT * FROM AlquilerPLSQL;
```