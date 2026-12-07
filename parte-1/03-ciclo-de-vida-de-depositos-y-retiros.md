# Ciclo de vida de depósitos y retiros

Siglas: AML (prevención de lavado de activos), PSP (proveedor de servicios de pago), P2P (transferencia entre usuarios).

Un depósito on-chain se acredita con las confirmaciones de su chain, no con una. Un retiro, on-chain o fiat, sale solo si el ledger lo tiene `aprobado`, y ante la duda va a conciliación en lugar de reintentarse por otro lado.

## Qué elegimos

### Depósitos on-chain

Hoy se acredita con 1 confirmación en todas las redes. Así, un reorg puede crear plata que no existe y el usuario la puede sacar.

Mostramos el depósito con la primera confirmación y lo acreditamos con las confirmaciones de su chain. El número depende de la finalidad de cada red y del monto. Lo armamos con Digital Assets y no lo inventamos.


Descartamos dejar la plata disponible para operar adentro con pocas confirmaciones y para sacar con todas. Si un swap o un P2P usa plata que después se cae, la exposición queda en la tesorería o en otro usuario.

```mermaid
stateDiagram-v2
    [*] --> Detectado: en el mempool
    Detectado --> Confirmando: primera confirmación
    Confirmando --> Acreditado: confirmaciones y AML ok
    Confirmando --> Retenido: alerta de AML
    Confirmando --> Revertido: reorg
    Retenido --> Acreditado: Compliance libera
    Detectado --> [*]: sale del mempool
    Acreditado --> [*]
    Revertido --> [*]
```

| Estado | Qué pasa |
|---|---|
| Detectado | La transacción está en el mempool. No hay asiento. Si sale del mempool sin confirmarse, termina ahí |
| Confirmando | Primera confirmación. Va un asiento a una cuenta de depósitos en tránsito, que el usuario ve y no puede usar. Corre AML sobre la dirección de origen; si AML no responde, el depósito se queda acá |
| Acreditado | Tiene las confirmaciones de su chain y AML no levantó nada. Va un asiento nuevo de tránsito a disponible |
| Retenido | AML levantó una alerta y el área de Compliance pide la retención. Queda registrado quién la pidió y quién la libera. Al liberarla pasa a acreditado, con un asiento nuevo |
| Revertido | Un reorg sacó la transacción antes de acreditarla. Va un asiento inverso al de tránsito. El usuario nunca tuvo esa plata disponible |

Los estados los mueve lo que vemos en la chain, reflejado en el ledger.

Si el reorg llega después de acreditar, va un asiento nuevo que le debita el depósito al usuario, sin borrar nada. Si ya gastó esa plata, el faltante va a una cuenta aparte y a revisión.

Si el servicio o el nodo se cae, al volver relee desde el último bloque procesado. La idempotency key es la chain, el hash de la transacción y el output, así que nada se acredita dos veces. Un token que no soportamos, o uno mandado por la red equivocada, no se acredita y va a revisión.

### Depósitos fiat

Se acreditan cuando el banco o el PSP confirma, con idempotency key por referencia. Después pasa el chequeo de AML; si salta una alerta, la plata queda retenida antes de poder usarse.

### Retiros

Un solo diagrama para on-chain y fiat, con los mismos estados: pendiente, `aprobado`, `firmado y enviado`, confirmado y anulado. Nada se firma ni se paga si el ledger no lo tiene `aprobado`, con el mismo monto y el mismo destino (ver [Controles sobre movimientos de fondos](../parte-2/02-controles-sobre-movimientos-de-fondos.md)).

```mermaid
stateDiagram-v2
  [*] --> pendiente
  pendiente --> aprobado: pasa los controles
  pendiente --> anulado: nunca se firmó ni se envió
  aprobado --> anulado: nunca se firmó ni se envió
  aprobado --> firmado_y_enviado: ledger aprobado, mismo monto y destino
  firmado_y_enviado --> firmado_y_enviado: timeout, reorg o resultado incierto
  firmado_y_enviado --> confirmado: llegó a destino
  confirmado --> firmado_y_enviado: se cayó de la chain o lo devolvieron
  firmado_y_enviado --> anulado: prueba de que no salió
  anulado --> [*]
```


| Paso | On-chain | Fiat |
|---|---|---|
| Antes de `aprobado` | Límites, fraude, AML, dirección nueva, alto monto | Límites, fraude, AML y alto monto |
| De `aprobado` a `firmado y enviado` | Firma el firmante de la capa de donde sale: la hot, o la warm o la cold con su política si es alto monto. Firma solo si el asiento es del tipo que le toca, está `aprobado` y tiene el mismo monto y destino | Quien ordena el pago lee el ledger y envía solo si está `aprobado`, con el mismo monto y destino. Pasa a `firmado y enviado` en cuanto se intenta, aunque no haya respuesta |
| Timeout o reorg | Se vuelve a publicar la misma transacción firmada. No se firma de nuevo ni se reemplaza con más fee | Mismo retiro, misma idempotency key y mismos datos. No va por otro PSP ni por el banco sponsor. Es lo que apunta a los 340 cobros dobles |
| Confirmado | Con las confirmaciones de esa chain | Cuando el PSP o el banco confirma que llegó a destino, no cuando responde el envío |
| Vuelve de confirmado | La transacción sale de la chain. Se vuelve a publicar la misma ya firmada; no se anula, no se libera y no se firma de nuevo | Lo marcan fallido o devuelto. No se anula, no se libera y no se envía de nuevo |
| Resultado incierto | Otra transacción final consumió el nonce o los inputs y no le pagó. Queda hasta la revisión, con otro asiento, sin devolver el saldo | No se sabe qué pasó. Se deja de reintentar y va a conciliación; no se anula, no se libera y no se envía de nuevo |
| Anulado | Desde pendiente o `aprobado`, si nunca se firmó. Desde `firmado y enviado`, si los fondos siguen en la capa de donde sale y hay prueba de que no le pueden llegar al usuario | Desde pendiente o `aprobado`, si nunca se intentó el envío. Desde `firmado y enviado`, si confirman que no pagó y el saldo de Pampa en ese PSP o banco lo muestra; el mensaje de fallo no alcanza |

Si AML no responde, el retiro no avanza. Ni el firmante ni quien ordena el pago mueven estados: a lo sumo registran `firmado y enviado`.

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Velocidad en los depósitos on-chain | Hoy se acreditan con 1 confirmación. Ahora esperan las de su chain |
| Velocidad en los retiros fiat que se traban | Mientras no sepamos qué pasó, no van por otro PSP ni por el banco sponsor |
| Disponibilidad | Si AML no responde, no se acredita ningún depósito ni se aprueba ningún retiro |
| Detalle | El número de confirmaciones por chain, el sweep de las direcciones de depósito y qué hacer con un depósito de una dirección sancionada quedan para un segundo nivel |
