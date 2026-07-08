# GeneXus + Mercado Pago — Integration Skill

Paquete de conocimiento reusable para integrar **cobros con Mercado Pago (Checkout Pro)** en una Knowledge Base **GeneXus / GeneXus Next** (.NET o Java).

Cubre el ciclo completo de cobro online:
1. **Crear la preferencia** de pago vía HTTP (`/checkout/preferences`).
2. **Redirigir** al `init_point` (checkout hospedado por Mercado Pago).
3. **Recibir el webhook** y **verificar** el pago real server-to-server (`GET /v1/payments/{id}`).
4. **Confirmar** el estado en la base y disparar side-effects (mail, etc.).

Está escrito en formato *skill* (frontmatter + referencias) para poder cargarlo como skill de un agente, pero también se lee perfecto como documentación.

## Contenido

| Archivo | Qué cubre |
|---|---|
| [`SKILL.md`](SKILL.md) | Modelo mental de Checkout Pro, modelo de datos mínimo, flujo de trabajo y trampas conocidas |
| [`references/checkout-pro-preference.md`](references/checkout-pro-preference.md) | Crear la preferencia: JSON completo, headers, parseo y código GeneXus (`HttpClient`) |
| [`references/webhook-notifications.md`](references/webhook-notifications.md) | Receptor del webhook, verificación del pago, actualización de estado y validación de firma HMAC-SHA256 |
| [`references/testing-sandbox.md`](references/testing-sandbox.md) | Tarjetas de prueba, escenarios approved/pending/rejected y checklist de integración |

## Lecciones clave (de una integración real en producción)

- Para Checkout Pro de prueba: usar token **`APP_USR`** de credenciales de prueba (no `TEST-`) y abrir **`init_point`** (no `sandbox_init_point`).
- GeneXus no mapea campos snake_case (`init_point`) a miembros SDT: renombrarlos antes de `FromJson`.
- El estado de la venta se decide en el **webhook** (server-to-server), nunca en la `back_url` del navegador.
- El webhook debe responder **HTTP 200 siempre** (Mercado Pago reintenta).
- En producción: validar la **firma HMAC-SHA256** del webhook.

## Alcance

Enfocado en **Checkout Pro** (preferencia + redirect + webhook). No cubre Point/QR presencial ni suscripciones (preapproval).

## Licencia

MIT — ver [`LICENSE`](LICENSE).

---

> Basado en la experiencia de integración del sistema de socios del Club Atlético Atenas (San Carlos, Uruguay). Sin credenciales ni datos sensibles.
