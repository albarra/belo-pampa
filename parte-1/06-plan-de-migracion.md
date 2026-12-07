# Plan de migración

Siglas: PSP (proveedor de servicios de pago).

Primero metemos la idempotency key en el monolito, que corta los cobros dobles sin esperar al ledger. Después llenamos el ledger en paralelo con `balance` y cortamos cuando coinciden; no hay downtime porque `balance` nunca se frena.

## Qué elegimos

1. Idempotency key en los reintentos del monolito hacia bancos, PSPs, exchanges y chains, antes de tener el ledger en producción (ver [Reintentos](02-reintentos.md)).
2. Observabilidad, guardia y tests antes de escribir plata. Una alerta de divergencia entre `balance` y el saldo de los asientos va al canal oficial de incidentes, y el ledger entra en la guardia. Los caminos de plata (depósito, retiro y swap) tienen tests antes de tocarlos para la escritura en paralelo. Hoy la cobertura es de 30% y no ponemos un número objetivo. Para cambiar el monolito sin romperlo, los deploys se hacen más chicos y más frecuentes, el freeze se baja de a poco, y usamos feature flags para apagar sin deploy y un rollback rápido (ver [Roadmap técnico de 12 meses](../parte-3/02-roadmap-de-12-meses.md)).
3. Ledger nuevo, vacío, con un asiento de apertura que sale de un snapshot de `balance` por cuenta y moneda. Es un servicio en Node.js con su propia base PostgreSQL y un rol de la aplicación que solo inserta (ver [Modelo de ledger](01-modelo-de-ledger.md)). Los retiros duplicados y el 0,4% no entran como asientos viejos.
4. Escritura en paralelo, con `balance` como fuente de verdad. Cada movimiento sigue actualizando `balance` y además escribe el asiento, con la misma idempotency key; son dos escrituras en dos bases distintas. Si falla el insert del asiento, el movimiento en `balance` sigue: la divergencia alerta al canal de incidentes y se repara con un asiento nuevo, nunca con un update. Si falla el update de `balance`, la operación no se da por hecha, y si el asiento ya había entrado se revierte con otro asiento. La reserva antes de mover mira en esta etapa el disponible de `balance`, así no hay saldos negativos. En esta misma etapa se prende la conciliación casi en tiempo real entre la chain y el ledger.
5. Corte cuando coinciden. Cuando el saldo de los asientos coincide con `balance`, por cuenta y moneda, el ledger pasa a ser la fuente de verdad. `balance` se sigue escribiendo como proyección, con el update calculado desde el saldo de los asientos, para no romper reportes ni código viejo y poder volver atrás si hace falta. Desde el corte, la reserva antes de mover mira el saldo de los asientos. No cortamos en viernes ni durante el freeze.
6. Después del corte, en un paso aparte, dejamos de depender de `balance`.

El corte del ledger no espera a la custodia nueva. Cómo encaja el firmante con la migración está en [Controles sobre movimientos de fondos](../parte-2/02-controles-sobre-movimientos-de-fondos.md).

### Cómo sabemos que es correcto antes del cambio

| Chequeo | Qué prueba |
|---|---|
| Que coincida con `balance` | Habilita el corte. Solo prueba que copiamos bien lo de hoy, errores incluidos |
| Que esté bien contra afuera | Lo dice la [conciliación externa](05-conciliacion-automatica.md) contra bancos, PSPs, exchanges y chains. Ahí aparece el 0,4%, que no se cierra con el corte ni queda escondido en el snapshot |

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Big bang | Es más rápido, pero un error en el corte nos deja sin saldos confiables y sin una forma simple de volver |
| Migrar cuenta por cuenta | Tendríamos dos fuentes de verdad, según la cuenta, durante toda la migración |
| Velocidad | Tardamos más en cortar, a cambio de no arriesgar saldos |
