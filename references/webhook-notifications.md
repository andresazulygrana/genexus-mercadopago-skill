---
name: webhook-notifications
description: Recibir la notificación de Mercado Pago, verificar el pago real y actualizar el estado (patrón GeneXus)
---

# Webhook / notificación de pago

Dos objetos: (1) el **receptor** HTTP que MP invoca, y (2) el **verificador** que consulta el pago real y actualiza la base. Separarlos mantiene el receptor liviano (responde 200 rápido).

## 1. Receptor (Procedure HTTP)
`notification_url` de la preferencia apunta acá. Debe responder **HTTP 200 siempre**.

```genexus
Procedure WebhookMercadoPago
{
    &Notification.FromJson(&RequestBody)
    If &Notification.Type = !"payment"
        If NOT &Notification.Data.Id.IsEmpty()
            &PaymentId = Trim(&Notification.Data.Id)
            ProcesarPagoMercadoPago(&PaymentId)   // verificación server-to-server
        EndIf
    EndIf
    &RestCode = 200   // MP reintenta si no recibe 200

    #Rules
        parm(in: &RequestBody);
    #End
    #Properties
        Name = "WebhookMercadoPago"
        MainProgram = "True"
        CallProtocol = "HTTP"
    #End
}
```
SDT `MercadoPagoWebhookNotification`: `Type [Character(30)]`, `Data [MercadoPagoWebhookData]` con `Id [Character(64)]`.

## 2. Verificador (Procedure)
Nunca confiar en el body del webhook para el monto/estado: consultar el pago real a MP.

```genexus
Procedure ProcesarPagoMercadoPago  // parm(in: &PaymentId)
{
    // token desde configuración
    For Each ConfiguracionPago Where ConfiguracionPagoId = 1 Where ConfiguracionPagoActivo = true
        &Token = ConfiguracionPagoAccessToken
        Exit
    EndFor
    If &Token.IsEmpty()  Return  EndIf

    &HttpClient = new()
    &HttpClient.BaseUrl = !"https://api.mercadopago.com"
    &HttpClient.AddHeader(!"Authorization", Format(!"Bearer %1", &Token))
    &HttpClient.Execute(HttpMethod.GET, Format(!"/v1/payments/%1", &PaymentId))
    If &HttpClient.ErrCode <> 0 OR &HttpClient.StatusCode <> 200  Return  EndIf

    &ResponseBody = &HttpClient.ToString()
    // renombrar campos snake_case antes de FromJson
    &ResponseBody = StrReplace(&ResponseBody, !"status_detail", !"StatusDetail")
    &ResponseBody = StrReplace(&ResponseBody, !"external_reference", !"ExternalReference")
    &ResponseBody = StrReplace(&ResponseBody, !"status", !"Status")
    &PaymentResponse.FromJson(&ResponseBody)
    &MPEstado = &PaymentResponse.Status
    &ExternalReference = &PaymentResponse.ExternalReference   // = id de la entidad cobrable

    // reconciliar por external_reference y actualizar vía BC
    &CuotaIdActual = Val(&ExternalReference)
    If &CuotaIdActual > 0
        &CuotaBC = new()
        &CuotaBC.Load(&CuotaIdActual)
        &CuotaBC.CuotaMPPaymentId = &PaymentId
        &CuotaBC.CuotaMPEstado = &MPEstado
        If &MPEstado = !"approved"
            &CuotaBC.CuotaEstado = !"G"
            &CuotaBC.CuotaFechaPago = Now()
        EndIf
        &CuotaBC.Save()
        Commit
        If &MPEstado = !"approved"
            NotificarPagoSocio(&CuotaIdActual)   // mail / side-effects
        EndIf
    EndIf
    #Rules
        parm(in: &PaymentId);
    #End
}
```
SDT `MercadoPagoPaymentResponse`: `Status [Character(30)]`, `StatusDetail [Character(60)]`, `ExternalReference [Character(64)]`.

Estados MP relevantes: `approved`, `pending` (offline: Abitab/Redpagos), `rejected`, `cancelled`, `refunded`.

## Idempotencia y reintentos
- MP puede notificar el mismo pago varias veces. `Load` + `Save` del BC es idempotente si solo aplicás la transición una vez (chequear que `CuotaFechaPago` esté vacía antes de setearla si querés evitar reprocesos/mails duplicados).

## Firma HMAC-SHA256 (OBLIGATORIO en producción)
Sin validar, cualquiera puede llamar el webhook con un `payment_id` falso. MP envía header `x-signature` con `ts` y `v1`:
1. Extraer `ts` y `v1` de `x-signature` (formato `ts=...,v1=...`).
2. Construir el template: `id:<data.id>;request-id:<x-request-id>;ts:<ts>;`.
3. Calcular HMAC-SHA256 del template con el **secret** (panel MP → Webhooks → Configurar notificaciones).
4. Comparar con `v1`; si no coincide, responder 401/403 y NO procesar.
- Recibir los headers en el receptor con anotaciones `[Header('x-signature', &Sig)]` / `[Header('x-request-id', &ReqId)]` (objeto `API`) y el `data.id` del querystring.
