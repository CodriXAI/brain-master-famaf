Considerar la siguiente base de datos relacional:

empleado(nombre-empleado, calle, ciudad)

trabaja(nombre-empleado, nombre-empresa, sueldo)

empresa(nombre-empresa, ciudad)

*a) El atributo nombre-empleado, ¿incluirá también el apellido?*

**RTA:** Recomendable que lo incluya, ya que usualmente es la mejor forma de cargar el dato nombre del empleado, además de poder ofrecer una búsqueda más precisa y evitar ambiguedades.

*b) La persona que diseñó esta base de datos, ¿previó la posibilidad de que haya
dos empleados de igual nombre en una misma ciudad? ¿Y en distintas
ciudades? ¿Y en una misma empresa? ¿Y que una misma persona sea
empleada de varias empresas?*

**RTA:**  Dado que trabaja es una relación entre empleado y empresa, se puede deducir por la BD relacional dada, que se identifica al empleado por nombre-empleado y a empresa por nombre-empresa. Esto nos da lugar a pensar que si nombre-empleado es solo el nombre y es lo que se utiliza para identificar al empleado, entonces:

* No podría haber dos empleados en la misma ciudad, porque no habría información suficiente para diferenciarlos.
* Tampoco podría identificarse dos empleados con mismo nombre pero distinta ciudad, por la misma razón que arriba.
* Dado que: 
	* nombre-empleado identifica a empleado, y nombre-empresa identifica a empresa
	* así como trabaja relaciona nombre-empleado con nombre-empresa
	* si permitimos que la relación sea que un empleado trabajase en más de una empresa (por lógica) entonces nombre-empleado y nombre-empresa forman una clave primaria
	* Lo que implica que un mismo empleado puede aparecer en varias filas con distintas empresas, entonces: 
	* NO podría existir la posibilidad de que dos empleados de igual nombre estén en la misma empresa.
	* SI podría existir la posibilidad de que una misma persona esté en varias empresas.

*c) ¿Cuáles serían las claves primarias apropiadas?*

**RTA:** Si dejamos como están los esquemas, las claves primarias serían:

PK(empleado) = nombre-empleado
PK(trabaja) = nombre-empleado, nombre-empresa
PK(empresa) = nombre-empresa
 
*d) ¿Cuáles son las falencias de este diseño? ¿Cómo subsanarlas?*

**RTA:** Los problemas que tendríamos con el esquema actual serían:

* Si nombre-empleado identifica al empleado diferenciandolo de los demás, y al ser atómico, debería tener información suficiente como por ejemplo el CUIL, el problema es que no podemos solo sacar la información del CUIL de un atributo atómico.
* Además con solo el atributo calle afecta a la completitud del esquema, por lo que añadir además: numero y num-dpto, además de barrio por si existen dos calles en una misma ciudad.
* Si nombre-empresa identifica a la empresa diferenciandola de las demás, y al ser atómico, entonces debería tener información suficiente como por ejemplo cod-postal pues varias sucursales de misma empresa podrían estar en la misma ciudad y no podríamos diferenciarlas.

Las soluciones serían:
* Agregar un atributo CUIL al esquema de empleado junto con numero, num-dpto y Barrio.
* Agregar atributos cod-postal al esquema de empresa.
* Reemplazar en trabaja: nombre-empleado por CUIL, y añadir cod-postal.

Finalmente, las claves primarias serian:
* PK(empleado) = CUIL
* PK(trabaja) = CUIL, nombre-empresa, cod-postal
* PK(empresa) = nombre-empresa, cod-postal

Y los esquemas quedarian:
* empleado(*CUIL*, nombre-empleado, calle, numero, num-dpto, ciudad)
* trabaja(*CUIL*, *nombre-empresa*, *cod-postal*, sueldo)
* empresa(*nombre-empresa*, *cod-postal*, barrio)
