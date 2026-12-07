# Incidente SEV1

Siglas: SEV1 (incidente de severidad máxima), USD (dólares estadounidenses), ETH (ether), KMS (servicio de gestión de claves en la nube), CTO (director de tecnología), CEO (director ejecutivo), CFO (director financiero), AML (prevención de lavado de activos).

Primero frenamos la salida de fondos, después entendemos y arreglamos, y recién ahí volvemos a operar. En la primera hora pausamos todos los retiros on-chain y movemos a la cold lo que queda en la hot de ETH.

Sábado 03:00. En 20 minutos salieron USD 1,2 millones de la hot wallet de ETH hacia 14 direcciones nuevas, y en la base los retiros parecen legítimos.

El incidente pasa con la Pampa de hoy, sin nada de lo que proponemos: una clave por hot wallet en un KMS con acceso de dos ingenieros, 85% de los fondos crypto en hot, la cold en la hardware wallet del CFO, los incidentes en un grupo de chat y AML una vez por día. Por eso este playbook usa a propósito los nombres de hoy de los equipos: App, Backend, Crypto e Infra.

## Qué elegimos

### Primera hora

Frenar:

1. El CTO toma el incidente cuando le avisan desde el grupo de chat y decide la pausa.
2. Crypto pausa todos los retiros on-chain en el monolito, no solo los de ETH. Hasta saber por dónde salió la plata, no sabemos qué más está expuesto.
3. Se mueve a la cold lo que queda en la hot de ETH. Firman juntos los dos ingenieros con acceso al KMS, con el CTO presente, y todo queda registrado en el KMS. El CFO confirma la dirección de la cold antes de firmar, y por eso está en la primera hora. El ingeniero de Infra que cubre seguridad revisa el registro.
4. Recién después se le corta a la app el acceso a la clave de la hot de ETH en el KMS y se rota la clave.

Movemos a la cold porque pausar la app no frena a quien tenga la clave. La de la cold está en la hardware wallet del CFO, fuera de ese alcance. Depender solo del CFO es un riesgo que va al postmortem, pero en esta hora es lo más seguro que tenemos. Si el CFO no está, su suplente toma las decisiones que no dependen de la hardware wallet; mover a la cold espera al CFO, que confirma la dirección desde su hardware wallet.

Entender. La chain es la fuente de verdad. Backend cruza cada salida contra los retiros de la base, por monto y destino. Una salida sin retiro en la base quiere decir que alguien firmó por fuera con la clave. Si todas tienen su retiro, el problema está antes: cuentas tomadas o alguien con acceso a producción. Crypto sigue las 14 direcciones en la chain.

Evidencia. Snapshot de la base. El ingeniero de Infra que cubre seguridad junta los logs de la app, del KMS y de accesos, y no firma nada.

Avisar. El CTO le avisa al CEO y al CFO.

### Primeras 24 hs

| Frente | Qué hacemos |
|---|---|
| Técnico | Causa probable y qué otras hot wallets están en riesgo. Clave nueva antes de reabrir. Reapertura por etapas, con revisión manual de direcciones nuevas y montos altos |
| Usuarios | Soporte avisa que los retiros están pausados por seguridad, sin especular. Si hubo cuentas tomadas, se las contacta y se bloquean sus sesiones. Update cada 2 hs, aunque no haya novedades |
| Regulador | Lo encaran el área de Compliance y legales. El reporte de operación sospechosa sale dentro de las 24 hs, armado desde la chain, la base y los logs |
| Board | El CTO manda un primer aviso en las primeras horas y un informe a las 24 hs: qué pasó, cuánto salió, qué está contenido, qué falta y qué tiene que decidir el board. En el medio, update cada 2 hs al CEO, al CFO y al board, aunque sea para decir que no hay novedades. Qué se hace con la pérdida lo decide el board; nuestra propuesta es que Pampa la asuma |

### Postmortem

Blameless, con la línea de tiempo armada desde la chain. La pregunta central es por qué salió plata durante 20 minutos sin que nada la frenara.

Las acciones correctivas son lo que proponemos en el resto del documento. Entran después del incidente, cada una con dueño y fecha en el [roadmap](../parte-3/02-roadmap-de-12-meses.md#las-acciones-del-postmortem-del-sev1):

- Un canal oficial de incidentes, de la capa de liderazgo de ingeniería, donde se declaran y se siguen. Participan todos los equipos, tal vez con roles distintos. Reemplaza al grupo de chat.
- Guardia por capas. Primero entra el liderazgo y después se suma el equipo de desarrollo, en lugar de arrancar con una guardia formal de todos, las 24 hs, los 7 días. Así manejamos que la rechacen o que cueste pagarla. Mientras se arma, en el cortísimo plazo siguen valiendo los canales informales.
- Una persona senior de seguridad.
- Custodia hot, warm y cold, con políticas de firma que no dependan de una sola persona (ver [Modelo de custodia](01-modelo-de-custodia.md)).
- Ledger con aprobación antes de firmar y firmante aparte (ver [Controles sobre movimientos de fondos](02-controles-sobre-movimientos-de-fondos.md)).
- Conciliación casi en tiempo real.
- AML casi en tiempo real (ver [Fraude y AML](03-fraude-y-aml.md)).

Mientras el firmante solo avisa y no bloquea, de Q1 a Q3, el patrón de este incidente lo contiene un control puente: los límites y la aprobación manual de retiros de alto monto, que entran en [Q1](../parte-3/02-roadmap-de-12-meses.md#q1-meses-1-a-3-contener-y-poner-la-base) en el monolito, y la conciliación de la hot, en Q1 contra el monolito y en Q2 contra el ledger. El bloqueo del firmante se prende con el corte, en [Q3](../parte-3/02-roadmap-de-12-meses.md#q3-meses-7-a-9-corte-y-trazabilidad).

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Pausar todos los retiros on-chain, no solo ETH | Usuarios legítimos se quedan sin retirar unas horas. Preferimos eso a que salga más plata por una puerta que todavía no vimos |
| Mover a la cold con una clave que puede estar comprometida | Es la única forma de sacar lo que queda en la hot antes de que lo saque otro. Lo contenemos con dos firmantes, el CTO presente, el CFO confirmando la dirección y todo registrado |
| Arreglar el proceso durante el incidente | Guardia, custodia y ledger van al postmortem. En el incidente solo frenamos, entendemos y arreglamos lo necesario para volver a operar |
