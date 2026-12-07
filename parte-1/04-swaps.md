# Swaps fiat/crypto

Siglas: AML (prevención de lavado de activos), OTC (mesa de operaciones fuera de bolsa).

El swap se queda en el monolito, con una quote que fija precio y spread y que vence, y pasa por AML antes de ejecutarse. Pampa puede quedar descubierta con inventario propio hasta un límite que define finanzas.

## Qué elegimos

Usa los mismos resguardos del [ledger](01-modelo-de-ledger.md): idempotency key, reserva antes de mover y conciliación. Como no se puede deshacer, pasa por el chequeo de AML antes de ejecutarse, igual que un retiro (ver [Fraude y AML](../parte-2/03-fraude-y-aml.md)).

### Cotización

Sale de los dos exchanges y se refresca cada un intervalo configurable por activo, no en cada pedido del usuario. Para nosotros, tiempo real es eso: la cotización nunca tiene más antigüedad que el intervalo.

Si el refresh falla, queda la última cotización y se dispara un incidente al canal oficial y a la guardia por capas. Si la cotización pasa una edad máxima configurable, no se ofrece el swap de ese par. El OTC no entra al precio que ve el usuario; lo usamos solo para cubrir.

### Spread

Configurable por activo y se aplica siempre, aunque sea 0. Queda fijo en la quote cuando se arma y no se recalcula al ejecutar. Aplica solo a los swaps.

### Expiración de quotes

La quote vale un tiempo configurable. Si vence, se re-cotiza y se le muestra de nuevo al usuario. Si confirma tarde, falla, no se mueve plata y le pedimos que reintente con una quote nueva.

Por la latencia hasta el exchange, la quote del usuario vence un poco antes que la interna. Nunca se ejecuta una quote que para el usuario ya venció. La quote se guarda con su precio, spread, fuente, vencimiento, buffer e idempotency key. Si un fill ya salió y no sabemos qué pasó, no se reintenta con otra key ni con otro precio: se concilia.

### Exposición de la tesorería

Pampa puede operar contra inventario propio, sin cubrir cada swap en el momento, hasta un límite que define finanzas. El límite se chequea antes de dar el swap por hecho; si se pasa, el swap no se ejecuta. Si el mercado se movió contra la quote, la diferencia la absorbe Pampa, y eso es la exposición.

La exposición no autoriza mover fondos entre hot, warm y cold, ni usar el OTC como canal de retiro (ver [Modelo de custodia](../parte-2/01-modelo-de-custodia.md)).

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Cotizar en cada pedido del usuario | Con un refresh por intervalo, la carga sobre los exchanges no depende del tráfico de la app. Perdemos algo de frescura, acotada por el intervalo y la edad máxima |
| Cubrir cada swap en el momento | Operar contra inventario es más rápido para el usuario, que no espera al exchange. Pampa asume el riesgo de precio dentro del límite |
| Que el OTC entre al precio | Pide otro análisis que el enunciado no pide. Queda para una segunda etapa |
| Pisar la cotización a mano con un valor fijo | No entra en esta etapa |
