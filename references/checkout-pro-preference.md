---
name: checkout-pro-preference
description: Crear la preferencia de Checkout Pro desde un Procedure GeneXus (HttpClient + JSON + parseo)
---

# Crear preferencia de pago (Checkout Pro)

`POST https://api.mercadopago.com/checkout/preferences`

## Headers
- `Authorization: Bearer <AccessToken>` (token `APP_USR`)
- `X-Idempotency-Key: <id entidad>` (evita duplicar)
- `Content-Type: application/json`

## Cuerpo JSON (campos usados y recomendados)
```json
{
  "items": [{
    "id": "<idEntidad>",
    "title": "Cuota Club Atlético Atenas <periodo>",
    "quantity": 1,
    "currency_id": "UYU",
    "unit_price": 500.00
  }],
  "external_reference": "<idEntidad>",
  "notification_url": "<BaseUrl>/awebhookmercadopago.aspx",
  "back_urls": {
    "success": "<BaseUrl>/confirmacionpago?MPEstado=approved&SocioId=..&CuotaId=..",
    "pending": "<BaseUrl>/confirmacionpago?MPEstado=pending&SocioId=..&CuotaId=..",
    "failure": "<BaseUrl>/confirmacionpago?MPEstado=rejected&SocioId=..&CuotaId=.."
  },
  "auto_return": "approved",
  "payer": { "email": "<payerEmail>" },
  "statement_descriptor": "Club Atenas",
  "expires": true,
  "date_of_expiration": "2025-08-10T23:59:59.000-03:00"
}
```
Notas:
- `currency_id`: `UYU` para Uruguay.
- `external_reference`: clave para reconciliar en el webhook (id de la entidad cobrable).
- `notification_url`: endpoint del webhook (en GeneXus .NET el receptor REST se sirve como `.aspx`/ruta REST; ajustar al nombre real del objeto).
- `back_urls`: rutas de retorno visual; pueden apuntar a un front separado (React/Angular). Llevar `external_reference`/ids en la querystring para rehidratar la pantalla.
- `auto_return: "approved"`: vuelve solo al aprobar.
- `statement_descriptor`: texto en el resumen de la tarjeta.
- `date_of_expiration`: ISO 8601 `AAAA-MM-DDT23:59:59.000-03:00`; incluir `expires:true` solo si la fecha es futura. Padding de mes/día a 2 dígitos.
- Para limitar cuotas de tarjeta agregar `"payment_methods": { "installments": 1 }`.

## Procedure GeneXus (patrón)
```genexus
&HttpClient = new()
&HttpClient.BaseUrl = !"https://api.mercadopago.com"
&HttpClient.AddHeader(!"Authorization", Format(!"Bearer %1", &Token))
&HttpClient.AddHeader(!"X-Idempotency-Key", &IdempotencyKey)
&HttpClient.AddHeader(!"Content-Type", !"application/json")

&Q = Chr(34)   // comilla doble para armar el JSON
// ... construir &JsonBody concatenando con &Q (ver JSON de arriba) ...

&HttpClient.AddString(&JsonBody)
&HttpClient.Execute(HttpMethod.POST, !"/checkout/preferences")

If &HttpClient.ErrCode <> 0
    &MPEstado = !"http_client_error"
    Return
EndIf

&ResponseBody = &HttpClient.ToString()
If &HttpClient.StatusCode = 201 OR &HttpClient.StatusCode = 200
    // GeneXus no mapea init_point (guion bajo) → renombrar antes de FromJson
    &ResponseBody = StrReplace(&ResponseBody, !"sandbox_init_point", !"SandboxInitPoint")
    &ResponseBody = StrReplace(&ResponseBody, !"init_point", !"InitPoint")
    &PreferenceResponse.FromJson(&ResponseBody)
    &MPPaymentId = &PreferenceResponse.Id
    If NOT &PreferenceResponse.InitPoint.IsEmpty()
        &ExternalUrl = &PreferenceResponse.InitPoint      // usar SIEMPRE init_point
    Else
        &ExternalUrl = &PreferenceResponse.SandboxInitPoint
    EndIf
    &MPEstado = !"checkout_created"
Else
    &MPEstado = !"http_" + Trim(Str(&HttpClient.StatusCode, 6, 0))
EndIf
// Guardar &MPPaymentId, &ExternalUrl, &MPEstado en la entidad vía BC + Commit
```

## SDT de respuesta (mínimo)
`MercadoPagoPreferenceResponse`: `Id [Character(64)]`, `InitPoint [Character(500)]`, `SandboxInitPoint [Character(500)]`.

## Redirección
En un Web Panel: `Link(&ExternalUrl)`. En una API para front separado: devolver `InitPoint` y que el cliente haga `window.location.href = init_point`.
