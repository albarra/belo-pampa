# Conciliación automática

Siglas: PSP (proveedor de servicios de pago), ARS (pesos argentinos), SEV1 (incidente de severidad máxima), CFO (director financiero).

Un solo worker de Core, aparte del ledger, concilia contra bancos, PSPs, exchanges y blockchain, y la hot casi en tiempo real. Lee y no mueve plata: cada diferencia va a una cola y el ajuste lo aprueba alguien fuera de ingeniería.

## Qué elegimos

Hoy la conciliación es manual, en planillas y con 3 días de atraso. Así, una salida rara de la hot se ve cuando ya pasó.

El worker tiene un conector por contraparte:

| Qué | Cómo |
|---|---|
| Contra qué | Bancos, PSPs, exchanges (los fills de los swaps) y blockchain: hot, warm, cold y direcciones de depósito |
| Qué cruza | Cada movimiento contra su asiento, por referencia o idempotency key, y saldo contra saldo |
| Tipo de asiento | Distingue el retiro de un usuario, el pase de tesorería entre hot, warm y cold, y la salida sin asiento. Si no, un rebalanceo aprobado se ve igual que una fuga |
| Cada cuánto | La hot, casi en tiempo real, porque es una de las cosas que contienen un SEV1 como el de la [parte 2](../parte-2/04-incidente-sev1.md). Bancos y PSPs, con cada extracto |
| Qué más le llega | Lo que no sabemos qué pasó: un retiro fiat trabado en `firmado y enviado` o un fill de un swap sin respuesta |

Ante una diferencia, el worker no asienta: la abre en una cola de revisión. Cuando alguien fuera de ingeniería la aprueba (suponemos que el CFO), el ledger registra el ajuste en una cuenta aparte. Nunca se tapa con un asiento automático.

Durante la migración se concilia el monolito contra el ledger, movimiento por movimiento, por idempotency key. Que coincidan es la condición para el corte.

El 0,4% en ARS aparece al conciliar la cuenta de activos de migración contra bancos y PSPs. Es una puerta aparte del corte: la investiga Core, con fecha en el [roadmap](../parte-3/02-roadmap-de-12-meses.md#q1-meses-1-a-3-contener-y-poner-la-base).

El worker corre en paralelo con las planillas hasta que den lo mismo. Ahí las apagamos.

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Dos workers, uno por ritmo | Hot y bancos tienen ritmos muy distintos, pero preferimos un solo lugar que conozca todos los tipos de asiento. Lo resolvemos con dos frecuencias |
| Cerrar diferencias rápido | Ninguna se cierra sola. Cada ajuste espera la aprobación de alguien fuera de ingeniería |
| Evitar el doble trabajo | Mientras corren en paralelo, mantenemos las planillas y el worker |
