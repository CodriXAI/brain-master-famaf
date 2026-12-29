Se agrega a la base de datos universitaria del ejercicio anterior las
siguientes relaciones.

enseña(*ID*, *idCurso*, *idAct*, *semestre*, *año*)

estudiante(*ID*, nombre, nombreFacultad, total de créditos)

toma(*ID*, *idCurso*, *idAct*, *semestre*, *año*, nota)

supervisor(*IDe*, *IDp*)

horarios(*idDurClase*, *día*, *horaInicio*, horaFin)

correlativa(*idCurso*, *idPre-requisito*)

*a) ¿Qué información contiene cada una de las relaciones enseña, toma,
horarios y correlativa?*

**RTA:** 
* enseña contiene información de qué profesor enseña por cada  uno de todos los cursos y actividades que se realizan por semestre y por año.
* estudiante contiene la información de todos los estudiantes de la universidad, teniendo su ID, nombre del estudiante, a que facultad cursa, y los créditos que tiene.
* toma contiene la información de todas las notas de cursos y actividades durante el semestre y año, indicando: el identificador del estudiante junto con la del curso y actividad, el semestre y año que ocurrió y la nota correspondiente.
* supervisor contiene informacion sobre todos los profesores que supervisan a alumnos, con sus respectivos identificadores.
* horarios contiene información sobre todos los horarios de dictado de clases, con el id de la clase, el día de dictado, en conjunto con el horario de inicio y fin de cursada.
* correlativa contiene información de todas las correlativas entre los cursos, con el identificador del curso y el de la materia sobre la cuál depende.

*b) ¿En cuántas facultades puede estar inscripto un estudiante? ¿Puede tener
varios supervisores?*

* Dado que un estudiante tiene la PK por ID, entonces es una fila por estudiante, por lo tanto puede estar en una sola facultad.
* Sin embargo, como la PK compuesta de supervisa consta de ambos IDe, IDp. Entonces podemos variar ambas y tener un estudiante con varios supervisores.


## Para cerrar

Las que permiten alternar valores son las PK compuestas, porque son distintas.
Si una PK es simple, al no poder repetirse la PK, limita mucho los valores que puedan tomar los demás atributos al no poder repetir la PK.