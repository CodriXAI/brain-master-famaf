Se tiene la siguiente descripción de un sistema académico por medio
de tablas:

alumnos(id_alumno, nombre, DNI, fecha_nacimiento)

cursos(id_curso, nombre_curso, créditos)

inscripciones(id_inscripción, id_alumno, id_curso, fecha_inscripción)

*Indicar las claves foráneas.*

**RTA:** 
Foreign Key id_alumno for inscripciones references alumnos
Foreign Key id_curso for inscripciones references cursos

*Indicar qué problemas podrían surgir si no se definen esas claves foráneas.*

**RTA:**
Si no se definen las claves foráneas, podríamos inscribir a un alumno o curso que NO existe.
Además como no tendríamos referencias a los alumnos o cursos, podría borrar alumnos y/o cursos y mantener una inscripción a un alumno/curso ya borrado.
