# Seguridad, errores y límites

- Pedí solo datos necesarios para la tarea.
- No proceses información clínica ni tomes decisiones médicas.
- Validá entradas antes de usarlas en búsquedas, plantillas, PDFs o APIs.
- Separá identificadores de conversación, evento y negocio.
- Usá una clave estable para deduplicar webhooks y reintentos.
- Registrá estado, timestamp, fuente consultada, resultado y próxima acción sin guardar secretos.
- Aplicá timeouts, reintentos limitados y backoff donde corresponda.
- Evitá reintentos automáticos cuando puedan duplicar reservas, cotizaciones, mensajes o costos.
- Si no se puede demostrar el resultado en la fuente, usá estado pendiente.
- Ante incertidumbre o excepción, pausá el bot y derivá con resumen operativo.

Incluí en cada diseño qué puede fallar, cómo se informa al usuario, quién interviene y cómo se reanuda.

