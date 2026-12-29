## ¿Qué es el modelo COCOMO? ¿Para qué sirve?

COCOMO (*COnstructive COst MOdel*) Es un modelo que sirve para estimar el esfuerzo del proyecto de trabajo durante la etapa de Planeamiento, tiene un enfoque top-down , implica primero estimar el esfuerzo total para que en base a ello se estime cada parte.

El procedimiento que tiene COCOMO para estimar es el siguiente:
### Obtener el estimador inicial
Usando el tamaño relativo al proyecto en KLOC, para ello utilizaremos la siguiente fórmula:
**E = a * tamaño^b**
Donde:
* *a* y *b* son constantes que dependen del tipo del proyecto, existe una tabla que dependiendo si el proyecto es:
	* Orgánico: Relativamente simple, realizable por equipos pequeños
	* Semirígido ó Rígido: Más ambiciosos y novedosos, con restricciones impuestas por el entorno + altos requerimientos en aspectos como interfaz o confiabilidad
	 asigna valores fijos para a y b.

### Obtener el conjunto de los 15 factores multiplicativos
Algunos de ellos son:
* **RELY:** Confiabilidad
* **DATA:**  Tamaño de la base de datos
* **TURN:** Tiempos de respuestas frente a acciones del programador

Cada uno de ellos será determinado con un factor multiplicativo según su escala de calificaciones mediante una tabla que los clasifica entre:
* Muy bajo
* Bajo
* Normal
* Alto
* Muy Alto
* Extra Alto
### Ajustar el estimador de esfuerzo
Una vez que cada atributo tiene su factor multiplicativo, podemos ajustar la estimacion inicial.

Estimación del esfuerzo final = E * Productoria(i=1 a 15) Fi, siendo esto último el factor de ajuste.
### Calcular la estimación del esfuerzo para cada fase
Según el tamaño en KLOC del proyecto, el estimador de esfuerzo de cada fase será un porcentaje del esfuerzo final.


