# Controles sobre movimientos de fondos

Siglas: AML (prevención de lavado de activos), USD (dólares estadounidenses), CFO (director financiero).

Nada se firma ni se paga si el ledger no lo tiene `aprobado`. Todos los controles pasan antes de ese `aprobado`, o protegen que nadie lo saltee.

## Qué elegimos

### Límites

Antes de quedar `aprobado`, todo retiro pasa por límites, fraude y AML, en crypto y en fiat (ver [Ciclo de vida de depósitos y retiros](../parte-1/03-ciclo-de-vida-de-depositos-y-retiros.md)). La hot tiene su propio tope: un día de retiros más un margen (ver [Modelo de custodia](01-modelo-de-custodia.md)). No fijamos umbrales, porque el enunciado no da volúmenes y no vamos a inventar números.

### Aprobaciones

El firmante en crypto, y quien ordena el pago en fiat, consultan el ledger directo y actúan solo si el retiro está `aprobado`, con el mismo monto y el mismo destino. No confían en lo que les manda quien pide la firma o el pago. 

Si el usuario nunca le retiró a esa dirección, la confirma en un paso aparte (dirección, red y monto). Ese retiro no queda `aprobado` en automático, y varias direcciones nuevas en poco tiempo pasan a revisión. La confirmación del usuario sola no alcanza: si quien cargó el retiro podía actuar como el usuario, también podría confirmarla.


### Segregación de funciones

Pedir, aprobar, firmar y administrar lo hacen personas distintas:

| Rol | Qué hace | Qué no hace |
|---|---|---|
| Core | Es dueño del ledger: el código, el servicio y la conciliación. Cualquiera de Core cambia el código, con code review de otra persona | El responsable del ledger no administra la base ni aprueba retiros |
| Digital Assets | Es dueño del firmante, que a lo sumo registra `firmado y enviado` | El firmante no crea ni aprueba retiros, no mueve estados y no crea ni aprueba tesorería |
| Quien ordena el pago fiat | A lo sumo registra `firmado y enviado` | No mueve estados |
| Quien aprueba retiros | Es un rol aparte de los anteriores | |
| Conciliación | Abre las diferencias en una cola | No ajusta. El ajuste lo aprueba alguien fuera de ingeniería (suponemos que el CFO), nunca quien lo crea |
| Administradores de la base del ledger | Dos personas de la capa de liderazgo, no desarrolladores, que se aprueban entre sí | |
| Seguridad (hasta 4 personas, lidera la primera contratación) | Audita quién puede firmar, los logs y la configuración | No firma sola ni cambia sola quién firma |

Como está repartido entre equipos, saltear un control pide que se pongan de acuerdo varias personas.

### Acceso a producción

A la base del ledger entran solo los dos administradores, cada uso aprobado por el otro, con Platform como respaldo de emergencia y todo registrado. Quien sale de vacaciones o licencia deja un reemplazo aprobado. La aplicación solo inserta, y el monolito original no tiene la credencial para pedir una firma.

Todo deploy a producción lleva aprobación. El del firmante va por un pipeline aparte, con code review, y lo aprueba alguien de la capa de liderazgo distinto de quien lo dispara. Quien puede deployar o configurar el monolito no puede tocar el firmante.

### Retiros de alto monto

En crypto piden una aprobación extra y no salen solos de la hot. Si hace falta, salen de la warm o de la cold, con la política de esa capa. Un monto muy grande no sale por el retiro automático de la hot: es un retiro de usuario revisado y aprobado. En fiat, el control de alto monto entra antes del `aprobado`. No ponemos umbral en USD porque el enunciado no da uno.

### Durante la migración

Mientras dure la escritura en paralelo, el firmante avisa si un retiro no está `aprobado` en el ledger, pero firma. Desde el corte, lo bloquea (ver [Plan de migración](../parte-1/06-plan-de-migracion.md)).

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Velocidad en retiros a direcciones nuevas y de alto monto | Tardan más porque pasan por confirmación o revisión. Es justo el patrón del incidente de las 14 direcciones |
| Autonomía de los desarrolladores en producción | Saben todo del ledger pero no lo administran |
| Fijar umbrales hoy | Sin datos de volumen serían inventados. Los fijamos con datos reales |
