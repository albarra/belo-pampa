# Parte 1. Arquitectura del core de dinero

Siglas: AML (prevención de lavado de activos), PSP (proveedor de servicios de pago), ARS (pesos argentinos), KYC (conocer a tu cliente), MPC (computación multiparte).

Un ledger propio pasa a ser la verdad de la plata, y nada se firma ni se paga si no lo tiene `aprobado`. Del monolito salen solo el ledger y el servicio de AML; el resto se queda.

En esta parte usamos los nombres nuevos de los equipos: Mobile (hoy App), Core (hoy Backend), Digital Assets (hoy Crypto) y Platform (hoy Infra). El cambio arranca en el mes 2, cuando se va el vicepresidente de Ingeniería (ver [Organización de ingeniería](../parte-3/01-organizacion-de-ingenieria.md)).

## Qué elegimos

| Tema | Qué elegimos | Detalle |
|---|---|---|
| Ledger | Propio, de partida doble y append-only, sobre PostgreSQL, como servicio con su propia base | [Modelo de ledger](01-modelo-de-ledger.md) |
| Reintentos | Misma idempotency key y mismos datos. Un timeout es un resultado desconocido, y no cambiamos de proveedor a ciegas | [Reintentos](02-reintentos.md) |
| Depósitos y retiros | Un depósito on-chain se acredita con las confirmaciones de su chain. Retiros on-chain y fiat comparten los mismos estados | [Ciclo de vida de depósitos y retiros](03-ciclo-de-vida-de-depositos-y-retiros.md) |
| Swaps | Quote con spread fijo y vencimiento, AML antes de ejecutar, y exposición de la tesorería hasta un límite que define finanzas | [Swaps](04-swaps.md) |
| Conciliación | Un worker de Core, casi en tiempo real para la hot. Ninguna diferencia se tapa sola | [Conciliación automática](05-conciliacion-automatica.md) |
| Migración | Primero la idempotency key en el monolito. Después escritura en paralelo y corte cuando el ledger coincide con `balance`, sin downtime | [Plan de migración](06-plan-de-migracion.md) |
| Build vs buy | Construimos el ledger y el motor AML. Compramos la custodia con MPC, el KYC de cara al usuario y la data de riesgo | [Build vs buy](07-build-vs-buy.md) |
| Diagramas | Arquitectura objetivo y ciclo de vida de un retiro | [Diagramas](08-diagramas.md) |

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Velocidad | Los depósitos on-chain esperan las confirmaciones de su chain, y un retiro fiat trabado no va por otro PSP hasta saber qué pasó. Preferimos que tarde a que salga dos veces |
| Disponibilidad | Si AML no responde, no sale nada. Es el costo de que el chequeo no se pueda saltear |
| Independencia de vendors | En custodia, KYC y data on-chain dependemos de terceros, porque equivocarnos ahí cuesta mucho más |
| Gente | Lo que construimos lo sostiene Core, que rota un 25% por año. Por eso construimos poco |

Lo que recortamos en esta parte (depósitos fiat en profundidad, la investigación del 0,4% en ARS y el número de confirmaciones por chain) está en [Qué dejamos afuera](../README.md#qué-dejamos-afuera-y-por-qué), con dueño y trimestre en el [roadmap](../parte-3/02-roadmap-de-12-meses.md#qué-dejamos-de-hacer-y-por-qué). No recortamos el reorg después de acreditar ni el diagrama del ciclo de vida del retiro. El momento de cada iniciativa, por trimestre, está en ese mismo [roadmap](../parte-3/02-roadmap-de-12-meses.md).

## Riesgos de la parte 1

| Riesgo | Cómo lo contenemos | Dónde |
|---|---|---|
| Core rota un 25% por año y el conocimiento del ledger se concentra | Todo Core es dueño del ledger, con una persona responsable con nombre propio, y se documenta bien. La gente está dimensionada en la parte 3 | [Modelo de ledger](01-modelo-de-ledger.md), [Organización](../parte-3/01-organizacion-de-ingenieria.md) |
| Construimos mal la pieza más crítica | Los tres resguardos y el rol que solo inserta acotan el daño de un bug: no se pisan asientos y lo que se escapa lo ve la conciliación. Si la implementación falla, la contingencia es el open source | [Modelo de ledger](01-modelo-de-ledger.md), [Build vs buy](07-build-vs-buy.md) |
| El ledger copia un error de `balance` | Coincidir con `balance` no prueba que esté bien. Eso lo dice la conciliación externa | [Plan de migración](06-plan-de-migracion.md) |
| El 0,4% en ARS no se explica | No frena el corte. Queda abierto, de Core, con fecha en el [roadmap](../parte-3/02-roadmap-de-12-meses.md#q1-meses-1-a-3-contener-y-poner-la-base) | [Conciliación automática](05-conciliacion-automatica.md) |
| Divergencias en la escritura en paralelo | Alertan al canal de incidentes y se reparan con un asiento nuevo | [Plan de migración](06-plan-de-migracion.md) |
| El corte sale mal | Con `balance` proyectado y sin divergencia, se vuelve a tomarlo como fuente de verdad | [Plan de migración](06-plan-de-migracion.md) |
| Operaciones inciertas por mucho tiempo | Conciliación, e incidente si se acumulan | [Reintentos](02-reintentos.md) |
| Un proveedor no respeta la idempotency key | La conciliación detecta el duplicado | [Reintentos](02-reintentos.md) |
| Reorg después de acreditar, con la plata ya gastada | El faltante va a una cuenta aparte y a revisión, sin cobrarse solo | [Ciclo de vida](03-ciclo-de-vida-de-depositos-y-retiros.md) |
| Retiros que quedan en `firmado y enviado` sin resolver | Los resuelve la conciliación | [Ciclo de vida](03-ciclo-de-vida-de-depositos-y-retiros.md) |
| Cotización vieja en un swap | La edad máxima corta la oferta del par, con incidente | [Swaps](04-swaps.md) |
| Ejecutar un swap a un precio vencido | El buffer hace que la quote del usuario venza antes que la interna | [Swaps](04-swaps.md) |
| Doble ejecución de un swap | Idempotency key, y un fill incierto va a conciliación | [Swaps](04-swaps.md) |
| Pérdida por movimiento de mercado | Acotada por el límite de exposición que define finanzas | [Swaps](04-swaps.md) |
| Una contraparte sin extractos ni APIs (interfaces de programación de aplicaciones) | Esa conciliación es más lenta. La hot se lee de la chain | [Conciliación automática](05-conciliacion-automatica.md) |
| La cola de diferencias crece y nadie la cierra | Se mira como métrica | [Métricas](../parte-3/04-metricas-y-reporte-al-board.md) |
| Un vendor falla o cambia condiciones | La regla de no firmar ni pagar sin `aprobado` sigue siendo nuestra | [Build vs buy](07-build-vs-buy.md) |

La caída de AML, que frena las salidas, está con su contención en los [riesgos de la parte 2](../parte-2/riesgos.md).
