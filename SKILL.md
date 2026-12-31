---
name: automatizaciones-b2b
description: Diseña servicios B2B de automatización con IA para negocios, especialmente WhatsApp, CRM, recepción, ventas asistidas, cotizaciones y seguimiento; separa demos comerciales de proyectos de clientes cerrados y guía desde el descubrimiento hasta la implementación validada.
---

# automatizaciones B2B

Usá esta skill cuando haya que convertir una necesidad operativa de un negocio en un servicio vendible y en una solución implementable con n8n, WhatsApp, CRM, agenda, ERP, tienda online o planillas.

## Primera pregunta obligatoria

Antes de diseñar, preguntá:

> ¿Esto es una demo para presentar a un lead o es un cliente cerrado con el que estamos por empezar a trabajar?

No mezcles los modos.

- **Demo para lead:** usá datos ficticios, alcance acotado, arquitectura conceptual, conversación demostrable, propuesta preliminar y supuestos visibles. No ejecutes integraciones reales, no envíes mensajes, no publiques y no alteres sistemas.
- **Cliente cerrado:** avanzá por descubrimiento, alcance, arquitectura, maquetación, implementación, pruebas, muestra funcional, handoff, soporte y métricas. Pedí aprobación antes de implementar, activar, publicar o realizar una acción con costo o efecto externo.

## Definí primero el servicio que se vende

No presentes solo “un workflow”. Nombrá la solución comercial en lenguaje de negocio, por ejemplo:

- Ventas por WhatsApp con IA.
- Vendedor IA conectado al catálogo.
- Recepción administrativa por WhatsApp.
- Asistente de turnos integrado a agenda.
- CRM conversacional para recuperar presupuestos.
- Seguimiento automático de oportunidades.

Para cada solución describí: problema, comprador, usuario final, canal, fuente de verdad, tareas automatizadas, límites del agente, intervención humana y resultado esperado.

## Flujo de trabajo

1. Levantá el contexto comercial y operativo.
2. Definí el alcance mínimo del piloto y lo que queda fuera.
3. Elegí el patrón de servicio y los sistemas fuente.
4. Diseñá el flujo n8n, los estados, los errores, los duplicados y la derivación humana.
5. Para cliente cerrado, diseñá la experiencia o maquetación antes de implementar.
6. Definí accesos, datos, permisos, métricas y pruebas de aceptación.
7. Presentá supuestos y pendientes de validación.
8. Detenete y pedí aprobación antes de implementar o activar.
9. Entregá muestra, documentación, soporte y próximos pasos según el modo.

## Reglas no negociables

- Limitá la IA a tareas administrativas o comerciales aprobadas; derivá consultas clínicas, excepcionales, sensibles o inciertas.
- No confirmes un turno, compra, stock o cotización hasta verificar la respuesta de la fuente de verdad y, cuando corresponda, la escritura registrada.
- Si falla una integración, dejá el caso pendiente de revisión humana y explicá qué falta resolver.
- Diseñá idempotencia para webhooks, reenvíos de WhatsApp y reintentos de n8n.
- No inventes precios, stock, leads, credenciales, resultados ni integraciones.
- Conservá control humano sobre publicaciones, mensajes salientes, activaciones, costos y cambios de producción.
- Nunca guardes secretos en documentos, referencias, demos o el vault.

## Referencias

Leé solo las que correspondan:

- [intake-comercial.md](references/intake-comercial.md): preguntas y datos para descubrir el servicio.
- [modo-demo.md](references/modo-demo.md): demos ficticias y propuesta para leads.
- [modo-cliente-cerrado.md](references/modo-cliente-cerrado.md): fases, aprobaciones y entregables de implementación.
- [servicios-whatsapp.md](references/servicios-whatsapp.md): recepción administrativa y venta asistida.
- [arquitectura-n8n.md](references/arquitectura-n8n.md): nodos, integraciones, estados y pruebas.
- [seguridad-y-errores.md](references/seguridad-y-errores.md): límites, privacidad, errores, duplicados y escalamiento.
- [propuesta-comercial.md](references/propuesta-comercial.md): oferta de una página y métricas.
- [checklist-entrega.md](references/checklist-entrega.md): revisión antes de mostrar o entregar.

