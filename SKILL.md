---
name: genexus-mercadopago
description: Integrar cobros con Mercado Pago (Checkout Pro) en GeneXus/GeneXus Next — crear preferencia, redirigir, recibir webhook, confirmar pago y probar en sandbox
---

Skill para integrar **Mercado Pago Checkout Pro** en una Knowledge Base GeneXus (.NET/Java), cubriendo el ciclo completo: crear la preferencia de pago vía HTTP, redirigir al `init_point`, recibir la notificación (webhook) y confirmar el estado real de la cuota/orden. Complementa la skill [nexa]; usarla junto con `object-procedure.md` y `object-api.md` cuando haya que crear objetos.

Probado en producción real en el sistema de socios del Club Atlético Atenas (UYU, SQL Server, .NET). Ver la KB `Caatenas1928Socios` como implementación de referencia.

---

## CUÁNDO USAR
- Cobrar en línea desde una app GeneXus (cuotas, pedidos, reservas) con tarjeta, dinero en cuenta, Abitab/Redpagos.
- Recibir confirmación asíncrona de pago (webhook/IPN) y actualizar el estado en la base.
- Diagnosticar por qué un pago sandbox no aparece o no se confirma.

NO usar para: pasarelas distintas de Mercado Pago; cobros presenciales con Point/QR (otro flujo); suscripciones/preapproval (API distinta).

---

## MODELO MENTAL (Checkout Pro)
1. **Crear preferencia** — el backend hace `POST https://api.mercadopago.com/checkout/preferences` con los ítems, `external_reference`, `back_urls` y `notification_url`. MP devuelve `id` + `init_point`.
2. **Redirigir** — el front/back envía al usuario a `init_point` (NO `sandbox_init_point`; ver TRAMPAS). MP hospeda el checkout.
3. **Retorno visual** — al terminar, MP redirige a la `back_url` (`success`/`pending`/`failure`) con querystring. Esto es solo UI: NO confiar en ella para dar por pagado.
4. **Confirmación real (webhook)** — MP hace `POST` a `notification_url` con el `payment.id`. El backend consulta `GET /v1/payments/{id}`, verifica `status=approved` y recién ahí marca la orden como pagada. Debe responder **HTTP 200 siempre**.

Regla de oro: **el estado de la venta se decide en el webhook (server-to-server), nunca en la back_url del navegador.**

---

## MODELO DE DATOS MÍNIMO
La entidad cobrable (Cuota, Orden, Factura…) debe tener:
- `<E>Importe` — Numérico, monto a cobrar.
- `<E>Estado` — estado de negocio (p.ej. P=Pendiente, G=Pagada, V=Vencida).
- `<E>MPPaymentId` — Carácter(100), id de preferencia/pago devuelto por MP.
- `<E>MPExternalUrl` — Carácter(500), `init_point` / URL de cupón offline.
- `<E>MPEstado` — Carácter(30), estado crudo devuelto por MP.
- `<E>FechaPago` — FechaHora, se completa al confirmar.

Configuración (tabla `ConfiguracionPago` o variables de entorno):
- `AccessToken` — `APP_USR-...` (credencial de prueba en sandbox, productiva en prod).
- `BaseUrl` — URL pública HTTPS de la app (para `back_urls` y `notification_url`). En dev, túnel ngrok/cloudflared.
- `WebhookSecret` — clave para validar la firma HMAC (prod).

---

## FLUJO DE TRABAJO
1. Confirmar que existe el modelo mínimo (atributos `MP*`) en la entidad cobrable; si falta, plantear su creación (ver [nexa] object-transaction).
2. Crear/editar el `Procedure` que arma la preferencia → ver `references/checkout-pro-preference.md`.
3. Crear el receptor del webhook (`Procedure` REST o `API` object) → ver `references/webhook-notifications.md`.
4. Cargar `AccessToken` + `BaseUrl` en configuración. En dev, levantar túnel y usar esa URL.
5. Probar en sandbox con tarjetas de prueba → ver `references/testing-sandbox.md`.
6. Antes de producción: validar firma HMAC del webhook, credenciales productivas, dominio real HTTPS, decidir `installments`.

Seguir el workflow de [nexa] para crear objetos: plan → aprobación → validate → import → build desde IDE.

---

## TRAMPAS CONOCIDAS (aprendidas en campo)
- **`init_point` vs `sandbox_init_point`:** para Checkout Pro de prueba con token `APP_USR` de credenciales de prueba, abrir **`init_point`**. Usar `sandbox_init_point` corta el flujo con tarjeta antes de crear el `Payment`. Priorizar `InitPoint`, dejar `SandboxInitPoint` solo como fallback.
- **Token correcto:** usar `APP_USR-...` de la sección *Credenciales de prueba*, NO claves `TEST-`.
- **Parseo JSON:** GeneXus no mapea `init_point`/`sandbox_init_point` (guion bajo) directo a miembros SDT camelCase. Renombrar en el string antes de `FromJson`: `init_point`→`InitPoint`, `sandbox_init_point`→`SandboxInitPoint`.
- **Idempotencia:** enviar header `X-Idempotency-Key` (p.ej. el id de la entidad) para no duplicar preferencias.
- **Webhook 200:** responder 200 siempre, aun ante error interno; si no, MP reintenta la notificación.
- **No confiar en la back_url:** el navegador puede cerrarse; la fuente de verdad es el webhook.
- **Cuenta compradora de prueba:** pagar logueado con cuenta *comprador* de prueba, no mezclar con cuenta real.

---

## REFERENCIAS
- `references/checkout-pro-preference.md` — crear la preferencia (JSON completo, headers, parseo, código GeneXus).
- `references/webhook-notifications.md` — recibir la notificación, verificar el pago, actualizar estado, firma HMAC.
- `references/testing-sandbox.md` — tarjetas de prueba, escenarios approved/pending/rejected, checklist de integración.

## DOCUMENTACIÓN OFICIAL
- Crear preferencia: https://www.mercadopago.com.uy/developers/es/docs/checkout-pro/create-payment-preference
- Webhooks: https://www.mercadopago.com.uy/developers/es/docs/checkout-pro/payment-notifications
- Pruebas: https://www.mercadopago.com.uy/developers/es/docs/checkout-pro/integration-test/test-purchases
