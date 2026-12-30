![ejercicio_filmina_2](ejercicio_filmina_2.png)

## Lo que ya está hecho

**Generalización ya hecha:**

Y necesito tabla para alojamiento por Tarifa y por relación con reserva

alojamiento(<u>numero</u>, <u>edificio</u>)
tarifa(<u>monto</u>, <u>periodo</u>, <u>numero</u>, <u>edificio</u>)
departamento(<u>numbre</u>, <u>edificio</u>, cantidad dorminotrios, cantidad personas)
habitacion(<u>nombre</u>, <u>edificio</u>, cantidad camas)

## Lo que falta

### CE Fuertes restantes

reserva(<u>n° reserva</u>, periodo)
cliente(<u>DNI</u>, nombre, email)

### Relaciones uno varios

**Relación alojamiento con reserva**
* Es relación varios a uno (exactamente uno).
* Una reserva puede tener exactamente un alojamiento y un alojamiento puede tener varias reservas.
* Notación de Flechas:
	*reserva ------ reservado_por ===> alojamiento*
* Podemos expresarlo como con el ejemplo de student e instructor de las filminas.

reserva(<u>n° reserva</u>, periodo, numero, edificio)
*For* reserva *Foreign Key* numero, edificio *references* alojamiento

Aclaración: Como es participación total por parte de reserva, entonces numero y edificio no pueden ser nulos en una fila de reserva. (Toda reserva debe tener un alojamiento)

**Relación reserva con cliente**
* Es relación varios a uno (exactamente uno).
* Una reserva puede tener exactamente un cliente, y un cliente puede tener varias reservas.
* Notación de Flechas:
	*reserva ------ cliende_de ===> cliente*
* Podemos expresarlo como con el ejemplo de student e instructor de las filminas.

reserva(<u>n° reserva</u>, periodo, DNI)
*For* reserva *Foreign Key* DNI *references* cliente

Aclaración: Como es participación total por parte de reserva, entonces DNI no puede ser nulo en una fila de reserva. (Toda reserva debe tener un cliente)

Se pueden fusionar ambas y queda directamente la relación:

reserva(<u>n° reserva</u>, periodo, numero, edificio, DNI)
*For* reserva *Foreign Key* numero, edificio *references* alojamiento
*For* reserva *Foreign Key* DNI *references* cliente
### Claves Foráneas

**Agregaciones de FK en subconjuntos de Entidades**

tarifa(<u>monto</u>, <u>periodo</u>, <u>numero</u>, <u>edificio</u>)
*For* tarifa *Foreign Key* numero, edificio *references* alojamiento

departamento(<u>numbre</u>, <u>edificio</u>, cantidad dorminotrios, cantidad personas)
*For* departamento *Foreign Key* numero, edificio *references* alojamiento

habitacion(<u>nombre</u>, <u>edificio</u>, cantidad camas)
*For* habitacion *Foreign Key* numero, edificio *references* alojamiento

## Esquema Final

```sql
-- Generalizacion
```
alojamiento(<u>numero</u>, <u>edificio</u>)

```sql
-- Atributo multivalorado
```
tarifa(<u>monto</u>, <u>periodo</u>, <u>numero</u>, <u>edificio</u>)
*For* tarifa *Foreign Key* numero, edificio *references* alojamiento

```sql
-- Subconjunto de Entidades: Especificaciones
```
departamento(<u>numero</u>, <u>edificio</u>, cantidad dormitorios, cantidad personas)
*For* departamento *Foreign Key* numero, edificio *references* alojamiento

habitacion(<u>numero</u>, <u>edificio</u>, cantidad camas)
*For* habitacion *Foreign Key* numero, edificio *references* alojamiento

```sql
-- Entidad fuerte cliente
```
cliente(<u>DNI</u>, nombre, email)

```sql
-- Entidad fuerte reserva
-- Relaciones varios a uno (exactamente uno): 
-- reserva ------ reservado_por ===> alojamiento
-- reserva ------ cliente_de ===> cliente
-- Los atributos numero, edificio, DNI NO pueden ser NULL, pues no puede haber una reserva sin alojamiento ni clientes, su participación es TOTAL.
```
reserva(<u>n° reserva</u>, periodo, numero, edificio, DNI)
*For* reserva *Foreign Key* numero, edificio *references* alojamiento
*For* reserva *Foreign Key* DNI *references* cliente
