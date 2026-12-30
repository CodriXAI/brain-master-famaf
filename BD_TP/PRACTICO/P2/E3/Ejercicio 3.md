![ejercicio_3_practico_2](ejercicio_3_practico_2.png)

*Lpm....tremendo diagramita :p*
## Razonamiento

### Generalizaciones

* ***Item**
	* Es disjunta y total, osea que todos los items o son de una subclase, u otra.
	* Se relaciona con otras entidades la superclase asi que habrá tabla especifica.
*  **item fisico**
	* Es una superclase, que es subclase de la superclase *item*.
	* Es disjunta y total, osea que todos los items fisicos son de una subclase, u otra.
	* Se relaciona con otras entidades la superclase asi que habrá tabla específica.


item(<u>id</u>, titulo, precio, año)

*Es subclase de item*
item_fisico(<u>id</u>, cantidad)
*For* item_fisico *foreign key* id *references* item

### Entidades Fuertes
*Es subclase de item*
video_descargable(<u>id</u>, URL)

*Es subclase de item_fisico*
disco(<u>id</u>,tipo, codigoBarra)
*For* disco *foreign key* id *references* item_fisico

*Es subclase de item_fisico*
libro(<u>id</u>, ISBN)
*For* libro *foreign key* id *references* item_fisico

autor(<u>nombre</u>, <u>domicilio</u>, URL)

distribuidor(<u>nombre</u>, <u>domicilio</u>, URL, telefono)

carrito(<u>carritoId</u>)

cliente(<u>mail</u>, nombre, direccion, telefono)

deposito(<u>codigo</u>, direccion, telefono)

### Relaciones

**Relación "producido_por"**
* Entre item y autor
* Es varios-varios (parcial y total)
* Un item puede ser producido por uno o mas autores (osea todo item tiene al menos un autor) y un autor puede producir cero uno o más items
* Caso:
	*item ==== producido_por ------- autor*
	
producido_por(<u>itemID</u>, <u>nombreAutor</u>, <u>domicilioAutor</u>)
*For* producido_por *foreign key* itemID *references* item
*For* producido_por *foreign key* nombreAutor, domicilioAutor *references* autor

**Relación "distribuido_por"**
* Entre item y distribuidor
* Es varios-varios (parcial y total)
* Un item puede ser distribuido por uno o mas distribuidores (osea todo item tiene al menos un distribuidor) y un distribuidor puede producir cero uno o más items
* Caso:
	*item ==== distribuido_por ------- distribuidor*
	
distribuido_por(<u>itemID</u>, <u>nombreDistribuidor</u>, <u>domicilioDistribuidor</u>)
*For* distribuido_por *foreign key* itemID *references* item
*For* distribuido_por *foreign key* nombreDistribuidor, domicilioDistribuidor *references* distribuidor

**Relación "contiene"**
* Entre item y carrito
* Es varios-varios (parcial)
* Un item puede ser contenido por cero, uno o más carritos y un carrito puede contener cero uno o varios items.
* La relacion tiene un atributo cantidad a tener en cuenta
* Caso:
	*item ------- contiene ------- carrito*
	
contiene(<u>itemID</u>, <u>carritoID</u>, cantidad)
*For* contiene *foreign key* itemID *references* item
*For* contiene *foreign key* carritoID *references* carrito

**Relación "canasta_de"**
* Entre carrito y cliente
* Es uno-uno (total)
* Un cliente tiene exactamente un carrito y un carrito tiene exactamente un cliente
* Caso:
	*carrito <==== canasta_de ====> cliente*
	
cliente(<u>mail</u>, nombre, direccion, telefono, carritoID)
*For* cliente *foreign key* carritoID *references* carrito

Aclaracion: La notacion del teorico NO impide que un mismo carrito pueda estar en distintos clientes, entonces conviene aclarar que carritoID es clave candidata y NO puede ser NULL.

**Relación "almacena"**
* Entre item_fisico y deposito
* Es uno-varios (total por parte de uno)
* Todo item fisico se almacena en exactamente un depósito y un depósito puede almacenar cero, uno o varios items fisicos
* Caso:
	*item fisico ==== almacena ------> deposito*
	
item_fisico(<u>id</u>, cantidad, codigo)
*For* item_fisico *foreign key* id *references* item
*For* item_fisico *foreign key* codigo *references* deposito

## Esquema relacional final

```sql
-- Generalización disjunta y total: item
-- Tiene tabla por tener relacion con otras entidades
```
item(<u>id</u>, titulo, precio, año)

```sql
-- Generalización disjunta y total: item_fisico
-- Tiene tabla por tener relacion con otras entidades
-- Subconjunto de item: item_fisico
```
item_fisico(<u>id</u>, cantidad, codigo)
*For* item_fisico *foreign key* id *references* item
*For* item_fisico *foreign key* codigo *references* deposito

```sql
-- Subconjunto de item: video_descargable
```
video_descargable(<u>id</u>, URL)
*For* disco *foreign key* id *references* item

```sql
-- Subconjunto de item_fisico: disco
```
disco(<u>id</u>,tipo, codigoBarra)
*For* disco *foreign key* id *references* item_fisico

```sql
-- Subconjunto de item_fisico: libro
```
libro(<u>id</u>, ISBN)
*For* libro *foreign key* id *references* item_fisico

```sql
-- Entidades Fuertes: Autor, Distribuidor, Carrito, Deposito
```
autor(<u>nombre</u>, <u>domicilio</u>, URL)
distribuidor(<u>nombre</u>, <u>domicilio</u>, URL, telefono)
carrito(<u>carritoId</u>)
deposito(<u>codigo</u>, direccion, telefono)

```sql
-- Entidad Fuerte: Cliente
-- Relacion uno-uno canasta_de
-- carritoID es clave candidata y NO puede ser NULL
```
cliente(<u>mail</u>, nombre, direccion, telefono, carritoID)
*For* cliente *foreign key* carritoID *references* carrito

```sql
-- Relacion varios-varios: producido_por
```
producido_por(<u>itemID</u>, <u>nombreAutor</u>, <u>domicilioAutor</u>)
*For* producido_por *foreign key* itemID *references* item
*For* producido_por *foreign key* nombreAutor, domicilioAutor *references* autor

```sql
-- Relacion varios-varios: distribuido_por
```
distribuido_por(<u>itemID</u>, <u>nombreDistribuidor</u>, <u>domicilioDistribuidor</u>)
*For* distribuido_por *foreign key* itemID *references* item
*For* distribuido_por *foreign key* nombreDistribuidor, domicilioDistribuidor *references* distribuidor

```sql
-- Relacion varios-varios: contiene
```
contiene(<u>itemID</u>, <u>carritoID</u>, cantidad)
*For* contiene *foreign key* itemID *references* item
*For* contiene *foreign key* carritoID *references* carrito