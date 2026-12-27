[English](DESIGN.md) | **Español**

# 01 · Diseño de la aplicación

**24 de abril · Dos perspectivas.** El alumno necesita saber qué pasa con su próxima clase. La profesora necesita el itinerario y el progreso del alumno. Ambos deberían ver los cambios de una misma reserva.

**26 de junio · La tercera perspectiva.** La oficina necesita saber quién pagó, a quién se asignó la clase y si se descontó un crédito. La especificación funcional de 21 páginas incorporó otro recorrido para quienes compran cursos grabados sin agendar una visita.

## Mapa de pantallas

| Área | Inicio | Acciones y detalle |
| --- | --- | --- |
| Alumno | Próxima clase, profesora y estado | Agendar o reprogramar, comprar paquetes, subir comprobantes, consultar saldo y vigencia, revisar comentarios, historial y videos |
| Profesora | Agenda del día y de la semana | Revisar asignaciones, aceptar o rechazar, marcar desplazamiento, llegada, inicio y fin, compartir material y reportar novedades |
| Administración | Agenda global y panel de control | Gestionar usuarios, asignar profesoras, aprobar pagos, definir precios y vigencias, resolver excepciones, publicar cursos, revisar informes y auditar cambios |

El alumno ve la retroalimentación sobre su aprendizaje. Las notas operativas privadas quedan en administración. La primera versión mostraría el estado del desplazamiento. Un mapa en vivo requeriría definir consentimiento y visibilidad.

## Recorrido de una clase particular

1. El alumno elige un paquete y sube el comprobante. Administración lo revisa antes de activar los créditos.
2. El alumno solicita un horario. El sistema comprueba el saldo y la vigencia. Administración asigna una profesora disponible y confirma la reserva.
3. La profesora marca **En camino → Llegué → Iniciada → Finalizada**. El sistema registra el consumo del crédito y cierra la clase.
4. La profesora deja comentarios. El alumno recibe el resumen y puede calificar la clase.

**Cambios de planes.** La política propuesta permite reprogramar con al menos tres horas de anticipación. Una cancelación tardía descuenta un crédito salvo excepción registrada. Conviene probar el límite exacto de tres horas porque un flujo del documento también habla de «más de tres horas».

**Cursos grabados.** Al aprobar el pago se habilita un programa con módulos y lecciones. El alumno ve videos, marca lecciones completas y retoma el curso más tarde. El avance del curso se registra aparte del saldo de clases particulares.

## 2 de julio · Dirección visual

La propuesta elegida conservó el logo original, con «Dance Academy» atravesando las iniciales EM. En la bienvenida, una pareja de baile sustituyó a la bailarina de ballet. La paleta elegida es negro y dorado. Estas referencias originales corresponden a la marca.

[Logo negro](em-black.jpeg) · [Logo dorado](em-gold.jpeg)

## Qué construir primero

El 30 de junio se propuso empezar con una web adaptable a móviles, vistas por rol, panel básico, aprobación manual de pagos, agenda, créditos y acceso a cursos. La pasarela de pagos, el mapa en vivo y el chat quedaron para después. En Python empezamos por dos preguntas concretas. ¿Cuándo se puede autorizar una clase? ¿Qué significa el saldo disponible?

---

[Inicio](README.es.md) · [Diseño](DESIGN.es.md) · [Cronología](HISTORY.es.md) · [Python](PYTHON.es.md) · [Pruebas](TESTS.es.md)
