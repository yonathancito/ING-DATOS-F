#Explicación de OLTP.
Online Transaction Procedure, se encarga de las transacciones que se
realiza en cualquier DB, y sobre todo si se requiere rapidez es basicamente Update en la BD
#Explicación de OLAP.
Online Analytics Procedure, contesta las preguntas en base a la DB, basicamente son Select complejos
#Diferencias.
En una solo se hace transacciones que requieren 0 falencias para que
la informacion sea veridica y confiable
En el otro se usa esos datos para poder responder preguntas de indole empresarial para la toma de decisiones
#El diagrama del flujo de datos.
Negocio/Empresa -> OLTP -> ETL -> OLAP -> Dashboard -> Decisiones
