![ejercicio_2_practico_2](ejercicio_2_practico_2.png)

## Razonamiento

Entidades Fuertes:
* Persona
* Socio
* Bibliotecario
* Libro
* Biblioteca

Entidades Debiles:
* Libro de biblioteca

**Para la generalización:**
* Si bien Persona no está relacionada con otras entidades, Como es no disjunta y total, entonces necesitaremos crear una tabla. Pues al ser solapada (no disjunta) y total, está obligada a ser o de una especialización o ambas.

### Las entidades fuertes

persona(<u>DNI</u>, nombre)

socio(<u>DNI</u>,posicion)
*For* socio *foreign key* DNI *references* persona

bibliotecario(<u>DNI</u>, antiguedad)
*For* bibliotecario *foreign key* DNI *references* persona

biblioteca(<u>nombre</u>, numero, calle)

libro(<u>ISBN</u>, titulo, editorial, edicion)

Su atributo multivalorado *autores*:

autores_libro(<u>ISBN</u>, <u>autor</u>)
*For* autores_libro *foreign key* ISBN *references* libro

### Las entidades debiles

libro_de_biblioteca(<u>nombreBiblioteca</u>, <u>n° inventario</u>)
*For* libro_de_biblioteca *foreign key* nombreBiblioteca *references* biblioteca

### Relaciones restantes

**Relacion "prestado_a"**
* Es relacion varios a uno (parcial)
* Un libro de biblioteca puede ser prestado a a lo sumo un Socio, y un Socio puede tener cero uno o más libros de bibliotecas prestados. Por ende puede haber atributos NULL.
* Caso:
	*libro_biblioteca ------ prestado_a -----> Socio*

libro_de_biblioteca(<u>nombreBiblioteca</u>, <u>n° inventario</u>, DNI)
*For* libro_de_biblioteca *foreign key* nombreBiblioteca *references* biblioteca
*For* libro_de_biblioteca *foreign key* DNI *references* socio

**Relacion "copia_de"**
* Es relacion varios a uno (parcial)
* Todo libro de biblioteca debe ser copia de un libro donde, es copia de a lo sumo un libro, como es participación total, es exactamente un libro, y un libro puede tener cero, una o varias copias (por ser participación parcial)
* Caso:
	*libro_biblioteca ==== copia_de -----> Libro*

libro_de_biblioteca(<u>nombreBiblioteca</u>, <u>n° inventario</u>, DNI, ISBN)
*For* libro_de_biblioteca *foreign key* nombreBiblioteca *references* biblioteca
*For* libro_de_biblioteca *foreign key* DNI *references* socio
*For* libro_de_biblioteca *foreign key* ISBN *references* libro

Aclaraciones: Como DNI es parcial, es decir puede haber un libro_biblioteca sin Socio, el atributo DNI puede ser NULL. En cambio, como no puede haber un libro_biblioteca sin ser copia de algún Libro, entonces el atributo ISBN NO puede ser NULL.

**Relacion "inscripto_en"**

* Es relacion varios-varios, parcial.
* Un socio puede estar inscripto en cero una o mas bibliotecas y viceversa, una biblioteca puede tener inscriptos cero, uno o más socios.
* Caso:
	*socio ------ inscripto_en ----- biblioteca*
	
inscripto_en(<u>DNI</u>, <u>nombreBiblioteca</u>)
*For* inscripto_en *foreign key* DNI *references* socio
*For* inscripto_en *foreign key* nombreBiblioteca *references* biblioteca

## Esquema Relacional Completo

```sql
Generalización, ponemos tabla al ser una generalización solapada y total (entonces podemos tener una o ambas especializaciones) para evitar rebundancia
```
persona(<u>DNI</u>, nombre)

```sql
Especializaciones de Persona: Socio y Bibliotecario
```
socio(<u>DNI</u>,posicion)
*For* socio *foreign key* DNI *references* persona

bibliotecario(<u>DNI</u>, antiguedad)
*For* bibliotecario *foreign key* DNI *references* persona

```sql
Entidades Fuertes: Biblioteca y Libro
```
biblioteca(<u>nombre</u>, numero, calle)
libro(<u>ISBN</u>, titulo, editorial, edicion)

```sql
Atributo Multivalorado: Autores
```
autores_libro(<u>ISBN</u>, <u>autor</u>)
*For* autores_libro *foreign key* ISBN *references* libro

```sql
Entidad Debil: Libro de Biblioteca
Identificador: Biblioteca
Relación identificadora: Está en

Junto con las relaciones: prestado_a, copia_de
```
libro_de_biblioteca(<u>nombreBiblioteca</u>, <u>n° inventario</u>, DNI, ISBN)
*For* libro_de_biblioteca *foreign key* nombreBiblioteca *references* biblioteca
*For* libro_de_biblioteca *foreign key* DNI *references* socio
*For* libro_de_biblioteca *foreign key* ISBN *references* libro

```sql
Relación varios a varios inscripto_en
```
inscripto_en(<u>DNI</u>, <u>nombreBiblioteca</u>)
*For* inscripto_en *foreign key* DNI *references* socio
*For* inscripto_en *foreign key* nombreBiblioteca *references* biblioteca