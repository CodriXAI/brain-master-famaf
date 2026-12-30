![ejercicio_1_practico_2](ejercicio_1_practico_2.png)

## Razonamientos

* Conjuntos de Entidades:
	* Paciente
	* Medico
	* Habitacion
	* Consulta
* Relaciones:
	* Paciente ---- ocupada_por ===> Habitacion
	* Medico <=== encargado_de === Consulta
	* Paciente <=== tiene === Consulta

### Las entidades

paciente(<u>ID</u>, nombre, fecha de nacimiento)
medico(<u>legajo</u>, nombre, especialidad)
habitacion(<u>numero</u>, tipo)
consulta(<u>ID consulta</u>, fecha, diagnostico)

### Las relaciones

**Relacion Paciente con Habitación:**

paciente(<u>ID</u>, nombre, fecha de nacimiento, numeroHabitacion)
*For* paciente *foreign key* numeroHabitacion *references* habitacion

**Relacion Medico con Consulta:**
consulta(<u>ID consulta</u>, fecha, diagnostico, legajoMedico)
*For* consulta *foreign key* legajoMedico *references* medico

**Relacion Paciente con Consulta:**
consulta(<u>ID consulta</u>, fecha, diagnostico, ID_paciente)
*For* consulta *foreign key* ID_paciente *references* paciente

Fusionando estas dos ultimas nos quedan representadas las relaciones:

consulta(<u>ID consulta</u>, fecha, diagnostico, legajoMedico, ID_paciente)
*For* consulta *foreign key* legajoMedico *references* medico
*For* consulta *foreign key* ID_paciente *references* paciente

Aclaración, legajoMedico y ID_paciente NO pueden ser NULL, pues hay participación TOTAL, no puede haber una consulta sin un médico ni un paciente.

Y se renombraron los atributos de legajo e ID para que quede mas claro (es posible por teórico).

## Esquema relacional final

```sql
-- Entidades Fuertes: medico, habitacion
```
medico(<u>legajo</u>, nombre, especialidad)
habitacion(<u>numero</u>, tipo)

```sql
-- Entidades Fuertes: paciente
-- Relacion Paciente con Habitacion (varios a uno)
```
paciente(<u>ID</u>, nombre, fecha de nacimiento, numeroHabitacion)
*For* paciente *foreign key* numeroHabitacion *references* habitacion

```sql
-- Entidades Fuertes: consulta
-- Relaciones: 
-- Consulta con Paciente (varios a uno)
-- Consulta con Medico (varios a uno)
-- legajoMedico e ID_paciente NO pueden ser NULL porque hay participación TOTAL
```
consulta(<u>ID consulta</u>, fecha, diagnostico, legajoMedico, ID_paciente)
*For* consulta *foreign key* legajoMedico *references* medico
*For* consulta *foreign key* ID_paciente *references* paciente


