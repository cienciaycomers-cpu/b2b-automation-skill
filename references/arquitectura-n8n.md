# Arquitectura n8n

## Mapa base

1. Webhook o proveedor de WhatsApp.
2. Normalización de evento y clave idempotente.
3. Detección de texto, audio o imagen.
4. Transcripción/OCR si aplica.
5. Confirmación de texto cuando la confianza sea baja.
6. Clasificación de intención.
7. Recuperación de contexto conversacional.
8. Consulta a la fuente de verdad.
9. Validación de resultado y decisión de confirmar, dejar pendiente o derivar.
10. Registro de solicitud, presupuesto, turno o intervención.
11. Respuesta por WhatsApp.
12. Aviso a recepción o vendedor.
13. Seguimiento programado con cancelación por respuesta, rechazo o compra.

Elegí nodos concretos según las credenciales y APIs disponibles. No inventes nombres de operaciones ni confirmes compatibilidad sin validarla.

## Pruebas mínimas

- mensaje duplicado;
- reintento después de timeout;
- audio dudoso;
- foto sin coincidencia;
- varias coincidencias;
- fuente caída;
- escritura no confirmada;
- intervención humana y devolución del control;
- cancelación de seguimiento;
- datos incompletos o fuera de alcance.

