![ejercicio_filminas_1](ejercicio_filmina_1.png)

Aclaración: Es el ejercicio 4 del practico 2. Asi que ya está hecho.
## Lo que ya esta hecho

**Generalización Disjunta y Parcial:**

programa(*titulo*, *fecha lanzamiento*)
pelicula(*titulo*, *fecha lanzamiento*, premiada?, duración)
serie(*titulo*, *fecha lanzamiento*)

## Lo que hay que completar

Aclaración: En los esquemas relacionales, las claves primarias están marcadas *de esta forma* pues no sé cómo subrayar en obsidian xD.

*Solución para la próxima* Se debe colocar así:

<u>Subrayado</u>
### CE Fuertes

* Estudio:
estudio(*nombre*, direccion)
* Participante:
participante(*DNI*, nombre, nacionalidad)
* Canal de TV:
canal_de_tv(*nombre canal tv*)

### Relaciones varios a varios

* Es relación varios a varios de al menos un programa con al menos un participante.
* La FK es compuesta por titulo y fecha lanzamiento.

trabaja_en(*DNI*, *titulo*, *fecha lanzamiento*)
*For* trabaja_en *foreign key* DNI *references* participante
*For* trabaja_en *foreign key* titulo, fecha lanzamiento *references* programa

### Relaciones varios a uno

**Relación "creado por":**

* Es relación varios a uno (a lo sumo uno)
* Según filminas: Un programa puede ser creado por a lo sumo un estudio, y un estudio puede crear cero, uno o más programas.
* Notación de flecha:
	*Programa ---- Creado por -----> Estudio*
* Podemos expresarlo como con el ejemplo de student e instructor de las filminas

programa(*titulo*, *fecha lanzamiento*, nombre)
*For* programa *foreign key* nombre *references* estudio

**Relación "producido por":**

* Es relación varios a uno (a lo sumo uno)
* Según filminas: Un programa puede ser producido por a lo sumo un canal de tv, y un canal de tv puede producir cero, uno o más programas. Además la PK de Canal de TV es *nombre canal tv*
* Notación de flecha:
	*Programa ---- Producido por -----> Canal de TV*
* Podemos expresarlo como con el ejemplo de student e instructor de las filminas

programa(*titulo*, *fecha lanzamiento*, nombre canal tv)
*For* programa *foreign key* nombre canal tv *references* canal_de_tv

### Relacion con CE Debil

**Relación "CED episodio":**

* Una relación identificadora varios-uno como toda relacion identificadora de CE fuerte con CE debil.
* La FK es compuesta por titulo y fecha lanzamiento.

episodio(*titulo*, *fecha lanzamiento*, *fecha*, n°, temporada)
*For* episodio *foreign key* titulo, fecha lanzamiento *references* serie

## Toda la traducción completa:

```sql
-- Se unificó programa definiendo las relaciones con estudio y canal TV
-- Como es participación parcial, entonces nombreEstudio y nombreCanalTV pueden llegar a ser NULL.

-- Programa ----  creado_por   ---> Estudio
-- Programa ---- producido_por ---> Canal de TV
```
programa(*titulo*, *fecha lanzamiento*, nombreEstudio, nombreCanalTV)
*For* programa *foreign key* nombreEstudio *references* estudio
*For* programa *foreign key* nombreCanalTV *references* canal_de_tv

```sql
-- Se agregaron las FK referenciando a programa por la generalización a pelicula y serie
```
pelicula(*titulo*, *fecha lanzamiento*, premiada?, duración)
*For* pelicula *foreign key* titulo, fecha lanzamiento *references* programa

serie(*titulo*, *fecha lanzamiento*)
*For* serie *foreign key* titulo, fecha lanzamiento *references* programa

```sql
-- Conjunto de Entidades Fuertes: Estudio, Participante, Canal de TV
```
estudio(*nombre*, direccion)
participante(*DNI*, nombre, nacionalidad)
canal_de_tv(*nombre canal tv*)

```sql
-- Conjunto de Entidades Débiles: Episodio
```
episodio(*titulo*, *fecha lanzamiento*, *fecha*, n°, temporada)
*For* episodio *foreign key* titulo, fecha lanzamiento *references* serie

```sql
-- Relación varios a varios: participante con programa
```
trabaja_en(*DNI*, *titulo*, *fecha lanzamiento*)
*For* trabaja_en *foreign key* DNI *references* participante
*For* trabaja_en *foreign key* titulo, fecha lanzamiento *references* programa

## Toda la traducción completa (Sin Comentarios)

programa(*titulo*, *fecha lanzamiento*, nombreEstudio, nombreCanalTV)
*For* programa *foreign key* nombreEstudio *references* estudio
*For* programa *foreign key* nombreCanalTV *references* canal_de_tv

pelicula(*titulo*, *fecha lanzamiento*, premiada?, duración)
*For* pelicula *foreign key* titulo, fecha lanzamiento *references* programa

serie(*titulo*, *fecha lanzamiento*)
*For* serie *foreign key* titulo, fecha lanzamiento *references* programa

estudio(*nombre*, direccion)
participante(*DNI*, nombre, nacionalidad)
canal_de_tv(*nombre canal tv*)

episodio(*titulo*, *fecha lanzamiento*, *fecha*, n°, temporada)
*For* episodio *foreign key* titulo, fecha lanzamiento *references* serie

trabaja_en(*DNI*, *titulo*, *fecha lanzamiento*)
*For* trabaja_en *foreign key* DNI *references* participante
*For* trabaja_en *foreign key* titulo, fecha lanzamiento *references* programa
