*Ejemplo con ambiguedad:*

Se desea diseñar el software necesario para el manejo de una red bancaria compuesta de un conjunto de cajeros automáticos, que serán compartidos por un consorcio de bancos. Cada banco dispone de su propio servidor provisto de software propio, que lleva la información sobre sus cuentas y procesa las transacciones que actúan sobre dichas cuentas. A este servidor están conectadas las estaciones de cajero, que son propiedad del banco y en las que operan cajeros humanos, que pueden crear cuentas e introducir transacciones sobre ellos. Los cajeros automáticos aceptan tarjetas de crédito, interactúan con el usuario, se comunican con un servidor central para llevar a cabo las transacciones, entregan dinero en efectivo al usuario e imprimen recibos. El sistema debería llevar correctamente el registro de las transacciones efectuadas, cumplir características aceptables de seguridad y manejar correctamente accesos concurrentes a la misma cuenta.

## Caso de uso #1: Sacar plata de una cuenta en estación de cajero

*Warning:* El enunciado está ambiguo, pues se dice que los cajeros automaticos (sin empleados humanos entre medio) son los que permiten entregar dinero en efectivo al usuario e imprimir el recibo. Mientras que en el titulo del caso de uso se quiere hacer el caso de Sacar plata pero en una cuenta en estación de cajero (ventanilla) donde atiende una persona, los cuáles pueden crear cuentas e introducir transacciones entre ellos. 

Para que tenga sentido, se plantea que *el cajero humano va a interactuar con el sistema en nombre del usuario para especificar el caso de uso*, si fuese directamente al cajero automático, sería el usuario mismo el que interactúa con el sistema.

*Actor Primario:* El Usuario.
* El operador será el Cajero Humano.

*Actor Secundario:* El Servidor Central.

*Precondición:* El Cajero Humano está autenticado en la estacion de trabajo.

*Escenario Exitoso Principal:*
1. El Cajero Humano ingresa en el sistema con los datos del usuario.
2. El Sistema envía los datos del usuario al servidor central.
3. El Servidor Central valida los datos recibidos  y le envía la respuesta al sistema.
4. El sistema muestra los datos del titular en pantalla junto con las operaciones disponibles.
5. El Cajero Humano selecciona la operación sacar plata.
6. El Sistema le solicita al Cajero Humano el monto exacto a sacar.
7. El Cajero humano especifica el monto a sacar y decide confirmar la transacción.
8. El sistema envía la transacción al Servidor Central.
9. El Servidor Central verifica la disponibilidad del saldo, efectúa el débito de la cuenta, registra la transacción y envía los datos de la transacción al sistema.
10. El sistema imprime el comprobante y confirma que la operación fue exitosa.

*Escenario Excepcional:*
3.a) Cuenta Inválida:
* El servidor central detecta que los datos recibidos no pertenecen a ninguna cuenta y le envía la respuesta al sistema
* El Sistema cancela el acceso, notifica al Cajero Humano que los datos ingresados no son válidos y que reintente con otros datos.
9.a) Saldo insuficiente:
* El Servidor Central detecta que el monto solicitado supera el saldo actual de la cuenta, no efectúa el débito en la cuenta y envía la información al Sistema.
* El Sistema notifica al Cajero Humano que el saldo es insuficiente para realizar la transacción y que reintente nuevamente con otro monto.
3.b, 9.b) Fallo de conexión con el Servidor Central:
* El sistema detecta una pérdida de conexión con el Servidor Central, notifica el error en pantalla y le ofrece al Cajero Humano la opción de Cancelar / Reintentar la operación.

### Version más comprimida (mejor visualmente, pero en esencia la misma)

- **Actor Primario:** Cliente / Usuario (interesado).
    - **Operador:** Cajero Humano (ejecuta en su representación).
- **Actor Secundario:** Servidor Central.
- **Precondición:** El cajero humano está autenticado en la estación de trabajo.

**Escenario Exitoso Principal:**

1. El cajero humano ingresa en el sistema el número de cuenta o DNI del usuario.
2. El sistema valida los datos de la cuenta consultando al servidor central y muestra en pantalla la información del titular junto a las operaciones disponibles.
3. El cajero humano selecciona la operación de extracción de dinero.
4. El sistema le solicita al cajero humano ingresar el monto a retirar.
5. El cajero humano especifica el monto a retirar y confirma la transacción.
6. El sistema envía la transacción al servidor central, verifica saldo disponible, debita la cuenta, registra la operación e imprime el comprobante de extracción.
7. El sistema confirma la operación en pantalla y finaliza la transacción.

**Escenarios Excepcionales:**

- **2. a) Cuenta inválida / inexistente**: El sistema notifica al cajero humano que los datos ingresados no corresponden a una cuenta válida y le solicita reingresar los datos.
- **6. a) Saldo insuficiente**: El sistema notifica al cajero humano que la cuenta no posee fondos suficientes para la extracción y le ofrece ingresar un monto menor o cancelar.
- **2. b / 6. b) Fallo de comunicación con el Servidor Central**: El sistema notifica el error de conexión, anula la transacción sin debitar fondos y le permite al cajero humano reintentar o cancelar.