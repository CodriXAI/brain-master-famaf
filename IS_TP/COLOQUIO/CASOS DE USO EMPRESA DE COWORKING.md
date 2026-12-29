Una empresa de coworking ha solicitado un sistema para gestionar las reservas de salas de reuniones y espacios de trabajo. Los usuarios deben poder reservar espacios a través de una plataforma en línea, y el sistema debe garantizar que no haya conflictos de horarios. Además, debe permitir realizar cancelaciones, notificar a los usuarios sobre sus próximas reservas y generar reportes mensuales de uso para los administradores del coworking.

Los usuarios podrán ver la disponibilidad de las salas de reuniones y espacios de trabajo, y hacer reservas indicando la fecha, la hora de inicio y la duración. Los usuarios podrán cancelar sus reservas con un aviso previo de al menos 24hs. El sistema debe enviar correos electrónicos a los usuarios confirmando sus reservas, recordatorios 1 hora antes del uso y notificaciones en caso de cancelaciones. El sistema no debe permitir la superposición de reservas para la misma sala o espacio. El administrador del coworking debe poder generar reportes mensuales que muestren las horas de uso de cada sala y las tasas de ocupación, como archivo PDF o Excel.
## Caso de Uso #1: Generar Reporte mensual de uso

*Actor Primario:* El administrador del Coworking
*Precondición:* El administrador del Coworking está autenticado en la plataforma
*Escenario Principal:*
1. El administrador del coworking solicita al sistema generar un reporte mensual de uso.
2. El sistema solicita al administrador del coworking seleccionar un período y el formato del reporte (PDF o Excel).
3. El administrador del coworking especifica un período y el formato del reporte (PDF o Excel).
4. El sistema valida los datos y calcula por sala las horas de uso y tasa de ocupación del período especificado
5. El sistema entrega el reporte mensual de uso al administrador del coworking en el formato del reporte (PDF o Excel) para ser visualizado o descargado
*Escenario Excepcional:*
  4.a. El período seleccionado no tiene datos registrados
  * El sistema detecta que en el período solicitado no existen datos registrados de salas, cancela la generación del reporte y le informa al administrador del coworking que no existen datos de uso para el período solicitado, permitiéndole reingresar otro período.
  4.b. Falló la generación del reporte mensual de uso
  * El sistema cancela la generación del reporte, le informa al administrador del coworking que ocurrió un error durante la generación del reporte mensual de uso y le permite reintentar la operación o elegir otro formato (PDF o Excel).