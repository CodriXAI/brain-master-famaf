Ejercicio C: Dada la base de datos universitaria donde ya se han subrayado las
claves primarias:

aula(*edificio*, *aulaNro*, capacidad)

facultad(*nombreFacultad*, edificio, presupuesto)

curso(*idCurso*, título, nombreFacultad, créditos)

profe(*ID*, nombre, nombreFacultad, salario)

actividad(*idCurso*, *idAct*, *semestre*, *año*, edificio, aulaNro, idDurClase)

*a) ¿Qué información contiene la relación aula? ¿Es posible que haya aulas
con el mismo número en edificios diferentes? ¿Es posible que tengan
capacidad para diferente cantidad de alumnos?*

**RTA:** 
* Contiene la información de cada aula de la universidad, entre ella: En qué edificio se encuentra, qué número de aula corresponde y la capacidad de alumnos de la misma.
* Es posible que haya mismo número de aula en edificios distintos porque la clave primaria es compuesta entre edificio y aulanro para identificar.
* Si es posible que haya capacidad para diferentes cantidades de alumnos, ya que no forma parte de la clave primaria, entonces este atributo puede variar.

*b) ¿Qué información contiene la relación facultad? ¿Cuántos edificios puede
tener una facultad?*
* Contiene la información de cada facultad de la universidad, entre ella: Cuál es el nombre de la facultad, en qué edificio se encuentra y el presupuesto que esta dispone.
* Dado que la clave primaria está dada por nombre de facultad nomás, y edificio no forma parte de la misma, entonces puede tener un solo edificio, si tuviera varios, entonces en dos filas distintas se repetiría el mismo nombre de la facultad, pero como este atributo es PK, habría ambiguedad.

*c) ¿Puede una misma facultad tener varios cursos con el mismo título?
¿Puede un mismo profesor trabajar en varias facultades? ¿Puede una
misma actividad dictarse varias veces al año? ¿Y en un mismo semestre?
¿Puede una misma actividad ser parte de varios cursos?*

* Como la PK de Curso es unicamente su ID, podrían haber 2 o más cursos con mismo titulo pero diferente ID, así como en la misma facultad.
* Un profesor si puede trabajar en varias facultades, por tener como clave primaria el ID, entonces pueden variar combinaciones entre nombre y nombrefacultad, y entre ellos dejar fijo nombre y variar nombrefacultad.
* En la relacion actividad, tenemos una PK compuesta de 4 atributos, lo que provoca que NO se puedan repetir exactamente los 4 a la vez, es decir: Mismo curso, misma actividad, mismo semestre y mismo año, por lo tanto: 
	* Se pueden todas las combinaciones posibles dichas:
		* Misma actividad varias veces al año (distintos semestres)
		* Misma actividad en el mismo semestre (puede ser distinto año o curso)
		* Misma actividad en varios cursos (varia el curso, y etapa de realización)

*d) ¿Puede una misma actividad que se dicta como parte de un curso dado
durante un año y un semestre dado dictarse los martes en un aula y los
viernes en otra?*

* Tenemos misma actividad, un curso dado durante un año y un semestre
* Esto implicaría, misma actividad, mismo curso, mismo año y mismo semestre en aulas distintas, eso implicaría que habrían dos filas con los mismos 4 atributos de la PK, NO se puede.