---
name: testing-sandbox
description: Probar la integración Mercado Pago en sandbox — tarjetas de prueba, escenarios y checklist
---

# Pruebas en sandbox (Uruguay / UYU)

## Preparación
1. En el panel de MP (Tus integraciones → tu app) tomar el **Access Token de credenciales de PRUEBA** (`APP_USR-...`). NO usar `TEST-`.
2. Cargar el token en la configuración de la app.
3. Levantar un **túnel HTTPS** a la app local (ngrok/cloudflared) y usar esa URL como `BaseUrl` (para `back_urls` y `notification_url`). Sin URL pública, MP no puede llamar al webhook.
4. Crear una **cuenta compradora de prueba** en MP y pagar logueado con ella (no mezclar con cuenta real).

## Tarjetas de prueba (sandbox)
| Resultado | Tarjeta | Titular | Extra |
|-----------|---------|---------|-------|
| Aprobado (APRO) | Mastercard `5031 7557 3453 0604` | `APRO` | Venc `11/30`, CVV `123`, Doc `12345678` |
| Rechazado por fondos (FUND) | VISA `4009 1753 3280 6176` | `FUND` | Para llegar a `rejected` hacer click en **"Volver al sitio"**, no en "Finalizar pago" |
| Otros | — | `OTHE` (otro error), `SECU` (seguridad), `EXPI` (vencida), `CONT` (pendiente) | |

Offline (Redpagos/Abitab): genera cupón y el pago queda `pending` hasta que se paga en el local (correcto).

## Escenarios a verificar
1. **Approved con dinero en cuenta** → back_url `MPEstado=approved` + webhook marca la entidad `G` (pagada) + mail.
2. **Approved con tarjeta APRO** → igual que 1 (usar `init_point`, no `sandbox_init_point`).
3. **Rejected con FUND** (Volver al sitio) → back_url `MPEstado=rejected`, entidad sigue pendiente.
4. **Pending offline** (Redpagos) → back_url `MPEstado=pending`; al pagar en el local, el webhook confirma después.

## Diagnóstico cuando "el pago no aparece"
- Verificar que se abrió `init_point` (no `sandbox_init_point`).
- Verificar token `APP_USR` de prueba (no `TEST-`).
- Loguear el JSON de la preferencia creada y el `preference_id`.
- Confirmar que el túnel esté vivo y `notification_url` sea alcanzable (probar POST manual al webhook).
- Revisar logs del verificador (`GET /v1/payments/{id}`): status code y body.

## Checklist de integración (Checkout Pro)
- [ ] Etapa 1 — Ambiente de desarrollo (token de prueba + túnel).
- [ ] Etapa 2 — Integración (preferencia + webhook).
- [ ] Etapa 3 — Pruebas (approved/rejected/pending verificados).
- [ ] Etapa 4 — Producción: credenciales productivas, dominio real HTTPS, **firma HMAC del webhook**, decisión de `installments`, montos reales.

## Simulador de webhook (test automatizado)
POST directo al receptor para no depender de MP:
```
POST <BaseUrl>/<webhook>
Content-Type: application/json
{ "type": "payment", "data": { "id": "<paymentIdDePrueba>" } }
```
Verificar que la entidad quede en estado pagado (requiere que `GET /v1/payments/{id}` devuelva un pago real de prueba con ese id y su `external_reference`).
