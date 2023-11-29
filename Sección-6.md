Actualizar la dirección de un cliente específico.

```sql
UPDATE ClientePLSQL SET direccion = '443 de Greenwich Street' WHERE id_cliente = '635';
```

<img width="317" alt="Captura de pantalla 2023-11-28 a la(s) 10 06 10 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/a673c747-d4e3-4f95-bfad-7885704084a0">

Eliminar un auto de la tabla "Auto".

```sql
DELETE FROM AutoPLSQL WHERE id_auto = '89';
```

<img width="102" alt="Captura de pantalla 2023-11-28 a la(s) 10 10 47 p  m" src="https://github.com/ACLRX/Bases_de_datos/assets/98273962/2471d3ba-dda0-400d-ba33-ef77ee13c0ab">


Marcar una reserva como completada actualizando la fecha de fin.

```sql
UPDATE ALQUILERPLSQL
SET FECHA_FIN = '05/11/2023'
WHERE ID_RESERVA = 521;
```


Eliminar todas las reservas realizadas por un cliente específico.

```sql
DELETE FROM ReservaPLSQL WHERE id_cliente = '82';
```

Actualizar el año de un auto en la tabla "Auto".

```sql
UPDATE AutoPLSQL SET ano = '2024' WHERE id_auto = '7';
```
