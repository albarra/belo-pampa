# Reintentos en integraciones

Siglas: PSP (proveedor de servicios de pago).

Un reintento repite la misma operación, con la misma idempotency key y los mismos datos. Si no sabemos qué pasó, no probamos por otro lado: conciliamos.

## Qué elegimos

La regla es la misma para bancos, PSPs, exchanges y chains:

1. Misma idempotency key y mismos datos. Un reintento nunca arma una operación nueva.
2. Un timeout es un resultado desconocido. No quiere decir que no pasó.
3. Mientras no sepamos qué pasó con el primer envío, no mandamos por otro proveedor.
4. Si el reintento no lo resuelve, dejamos de reintentar y va a [conciliación](05-conciliacion-automatica.md).

Lo primero es meter la idempotency key en los reintentos del monolito, antes de tener el ledger. Después el asiento reusa esa misma key (ver [Plan de migración](06-plan-de-migracion.md)). Es lo que ataca los 340 retiros cobrados dos veces.

| Integración | Cómo se reintenta |
|---|---|
| Bancos y PSPs | Ante un timeout, el retiro fiat queda enviado y se reintenta con la misma key y los mismos datos. No va al otro PSP ni al banco sponsor hasta saber qué pasó con el primero (ver [Ciclo de vida de depósitos y retiros](03-ciclo-de-vida-de-depositos-y-retiros.md)) |
| Chains | Se vuelve a publicar la misma transacción ya firmada. No se firma una nueva, porque podrían salir las dos. El firmante firma una sola vez por retiro aprobado (ver [Modelo de custodia](../parte-2/01-modelo-de-custodia.md)) |
| Exchanges | Si una orden ya salió y no sabemos qué pasó, no se reintenta con otra key ni con otro precio. Se concilia (ver [Swaps](04-swaps.md)) |

## Qué resignamos y por qué

Reintentar rápido por otro proveedor. Es más rápido para el usuario, pero es justo lo que puede pagar dos veces. Preferimos que un retiro tarde a que salga duplicado.
