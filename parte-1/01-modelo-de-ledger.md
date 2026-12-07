# Modelo de ledger

Siglas: AML (prevención de lavado de activos), SQL (lenguaje de consultas de la base de datos).

Construimos un ledger propio, de partida doble y append-only, sobre PostgreSQL, como servicio separado del monolito. Reemplaza la columna `balance` que hoy se pisa con un `UPDATE` directo.

## Qué elegimos

Cada movimiento es un débito en una cuenta y un crédito en otra, por el mismo monto. La suma de los asientos da cero; si no, hay un error o falta algo. Las escrituras de un asiento van en una misma transacción de PostgreSQL.

Los asientos no se editan ni se borran. Un error se corrige con un asiento nuevo que lo revierte. El saldo sale de los asientos, y queda la historia para auditoría y para la trazabilidad que pide AML.

El rol de la aplicación en la base solo puede insertar en las tablas del ledger: no puede actualizar ni borrar.

Lo hacemos en PostgreSQL y Node.js, que es lo que el equipo ya opera. Con una rotación del 25% anual en Core, no sumamos otra curva de aprendizaje.

El ledger sale del monolito, con su propia base. También sale el servicio de AML, por temas legales y regulatorios (ver [Fraude y AML](../parte-2/03-fraude-y-aml.md)). El firmante de la hot wallet queda como otro scope del mismo monolito, y solo firma. La conciliación corre como un worker aparte (ver [Arquitectura objetivo](08-diagramas.md)). El ledger sale por auditoría, seguridad e independencia de deploys: quien es responsable puede deployarlo, versionarlo y frenarlo sin esperar el release del monolito, y al revés.

Tres resguardos, cada uno cubre una falla distinta:

| Resguardo | Qué cubre | Dónde |
|---|---|---|
| Idempotency key en cada asiento | Una operación repetida no se registra dos veces. Es lo que evita casos como los 340 usuarios que cobraron un retiro dos veces | [Reintentos](02-reintentos.md) |
| Reserva antes de mover | El saldo se reserva antes de enviar la plata, para no gastar dos veces el mismo y dejar un estado claro si algo falla a mitad de camino | [Ciclo de vida de depósitos y retiros](03-ciclo-de-vida-de-depositos-y-retiros.md) |
| Conciliación, en un worker aparte | Detecta lo que se escapó a los dos anteriores, sin afectar la performance del ledger. Cruza cada movimiento por la idempotency key | [Conciliación automática](05-conciliacion-automatica.md) |

Nada se firma ni se paga si el ledger no lo tiene `aprobado`, con el mismo monto y destino. El firmante consulta el ledger directo; no confía en lo que le manda quien pide la firma. Ver [Controles sobre movimientos de fondos](../parte-2/02-controles-sobre-movimientos-de-fondos.md).

Todo Core puede cambiar el código del ledger, con code review de otra persona. El rol administrador de la base en producción lo tienen dos personas de la capa de liderazgo, no desarrolladores, que se aprueban entre sí. Platform queda como respaldo de emergencia, con registro.

## Qué resignamos y por qué

| Alternativa | Por qué no |
|---|---|
| Comprar un ledger | Evaluamos motores open source de ledgers contables, proveedores de ledger como servicio y proveedores regionales. Construimos. Las fintechs y los exchanges que publican su arquitectura llevan ledgers propios de partida doble. Ver [Build vs buy](07-build-vs-buy.md) |
| Una base distinta, por ejemplo una de documentos de un proveedor de nube | Cobra el doble de capacidad por cada ítem escrito en una transacción, y un asiento escribe al menos dos. La conciliación es más directa con SQL, y sumaría otro motor que controlar |
| Event sourcing | Append-only alcanza para tener historia inmutable, y no depende de una experiencia que no sabemos si el equipo tiene |
| Partir el monolito entero | Salen solo el ledger y el servicio de AML, cada uno con un motivo concreto |
