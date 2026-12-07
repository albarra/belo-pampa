# Roadmap técnico de 12 meses

Siglas: AML (prevención de lavado de activos), MPC (computación multiparte), ARS (pesos argentinos), CTO (director de tecnología), VP (vicepresidente de Ingeniería), SEV1 (incidente de severidad máxima), Squad (equipo por dominio), POD (célula de trabajo adentro de un Squad), SOC 2 (estándar de auditoría de controles de seguridad), KYC (conocer a tu cliente), P2P (transferencia entre usuarios), PSP (proveedor de servicios de pago), Q (trimestre).

Q1 contiene y pone la base, Q2 lleva el ledger en paralelo y AML antes de aprobar, Q3 corta, y Q4 audita, lanza Colombia y Chile y llega al volumen x3. El orden es fijo; si algo tarda, se corren los Q.

## Qué elegimos

Priorizamos contra los objetivos a 12 meses del enunciado, y separamos el tercero en dos. Así, cada iniciativa sirve a uno de cuatro objetivos: volumen (triplicar el volumen transaccionado), expansión (lanzar en Colombia y Chile), auditoría (pasar una auditoría externa de controles tipo SOC 2) o AML (pasar una revisión regulatoria de AML). Debajo de todo el año está el crecimiento del equipo, que contamos en [Organización de ingeniería](01-organizacion-de-ingenieria.md).

Los Q se cuentan desde que entramos: Q1 son los meses 1 a 3.

```mermaid
flowchart LR
    Q1["Q1<br/>Contener y poner la base"] --> Q2["Q2<br/>Ledger en paralelo<br/>AML antes de aprobar<br/>Hot a un día"]
    Q2 --> Q3["Q3<br/>Corte<br/>Firmante bloquea<br/>Revisión de AML"]
    Q3 --> Q4["Q4<br/>Auditoría SOC 2<br/>Colombia y Chile<br/>Volumen x3"]
    Base["Crecimiento del equipo"]
    Base -.- Q1
    Base -.- Q2
    Base -.- Q3
    Base -.- Q4
```

En el core de dinero, primero va la idempotency key, después observabilidad, guardia y tests, recién ahí la escritura en paralelo y al final el corte. En seguridad, la custodia, los controles de fondos y AML tienen que estar andando antes de los hitos de auditoría y de AML. En las tablas, los hitos empiezan con "Hito:".

Hoy el monolito es Node.js sobre una única base Postgres, con 30% de cobertura de tests y deploys semanales con freeze los viernes. Para cambiarlo sin romperlo usamos las prácticas del [plan de migración](../parte-1/06-plan-de-migracion.md), sin inventar una cobertura objetivo ni una cadencia. Si andan, se ve en las métricas de Delivery que ya están en [Métricas y reporte al board](04-metricas-y-reporte-al-board.md).

Los cuellos de botella de lo que se queda en el monolito (revisión de código y perfiles de los caminos lentos, tuneo de la base y de los backing services, e infra para autoscaling) arrancan en Q2 y siguen en Q3, para llegar listos al volumen x3 de Q4. Se acotan a los caminos que más aprietan, porque hasta Q4 la capacity de Core sigue en el core de dinero y en seguridad. Platform crece de a poco desde Q2, justo para este trabajo.

### Q1 (meses 1 a 3). Contener y poner la base

En el mes 2 se va el VP y los cuatro líderes pasan a reportarle al CTO. En las primeras 2 a 4 semanas no hacemos cambios organizacionales bruscos.

| Iniciativa | Objetivo | Dueño |
|---|---|---|
| Idempotency key en los reintentos | Volumen y auditoría | Core |
| Canal oficial de incidentes, guardia por capas y observabilidad | Auditoría y volumen | Platform, con todos los equipos |
| Cambiar el monolito sin romperlo: deploys más chicos y frecuentes, feature flags y rollback rápido. Sigue en Q2 | Volumen | Platform, con Core |
| Tests de los caminos de plata antes de tocarlos | Volumen | Core |
| Límites y retiros de alto monto, en el monolito | Auditoría | Core |
| Compra de la herramienta MPC para hot y warm, y armado de la warm | Auditoría | Digital Assets |
| Números de confirmaciones por chain | Volumen | Digital Assets |
| Worker de conciliación en paralelo con las planillas, contra bancos, PSPs, exchanges y blockchain. La hot, contra el monolito; el cruce contra el ledger entra en Q2 | Auditoría | Core |
| Investigación del 0,4% en ARS, como puerta aparte del corte | Auditoría | Core |
| Contratar a la persona senior de seguridad, idealmente en menos de 30 días | Auditoría y AML | CTO |
| Arrancar la búsqueda del POD de Compliance | AML | CTO |

### Q2 (meses 4 a 6). El ledger en paralelo y AML antes de aprobar

| Iniciativa | Objetivo | Dueño |
|---|---|---|
| Sigue cambiar el monolito sin romperlo: más frecuencia de deploy, menos freeze, y flags y rollback andando antes del corte | Volumen | Platform, con Core |
| Ledger nuevo y escritura en paralelo contra `balance`, con conciliación entre la chain y el ledger | Volumen y auditoría | Core |
| Firmante deployado aparte, con su pipeline. Mientras dura el paralelo avisa si algo no está `aprobado`, pero firma | Auditoría | Digital Assets |
| Microservicio AML que, si falla, no deja aprobar, consultado antes del `aprobado`, con alertas casi en tiempo real | AML | POD de Compliance |
| Warm andando, hot a un día de retiros más un margen, cold en multifirma | Auditoría | Digital Assets |
| Roles que aprueban retiros y ajustes | Auditoría | Core y seguridad |
| Depósitos fiat en profundidad | Volumen | Core |
| Arrancan los cuellos de botella del monolito, acotados a los caminos que más aprietan | Volumen | Platform, con Core |
| Hito: apagamos las planillas, cuando el worker da lo mismo | Auditoría | Core |

### Q3 (meses 7 a 9). Corte y trazabilidad

| Iniciativa | Objetivo | Dueño |
|---|---|---|
| Corte del ledger cuando coincide con `balance`. Nunca un viernes ni durante el freeze | Volumen | Core |
| Hito: el firmante bloquea todo lo que no esté `aprobado` | Auditoría | Digital Assets |
| Trazabilidad completa y reportes de operaciones sospechosas en 24 hs | AML | POD de Compliance |
| Siguen los cuellos de botella del monolito, para llegar a Q4 preparados | Volumen | Platform, con Core |
| Hito: revisión regulatoria de AML | AML | CTO y seguridad |

### Q4 (meses 10 a 12). Escalar y auditar

| Iniciativa | Objetivo | Dueño |
|---|---|---|
| Dejar de depender de `balance` | Volumen | Core |
| Hito: auditoría externa de controles tipo SOC 2, con los controles andando desde Q1 y Q2 | Auditoría | CTO y seguridad |
| Hito: lanzamiento en Colombia y Chile, con cuentas fiat y riel de pagos local, y KYC y AML de esos mercados | Expansión | Mobile, con Core |
| Hito: volumen x3 al cierre del año. Llegar al triple y validar la capacidad del monolito, del ledger y de las integraciones, midiendo el margen | Volumen | Platform |

### Las acciones del postmortem del SEV1

Cada acción del [incidente](../parte-2/04-incidente-sev1.md) tiene su Q:

| Acción | Q |
|---|---|
| Canal oficial de incidentes y guardia por capas | Q1 |
| Persona senior de seguridad | Q1 |
| Custodia hot, warm y cold, con una firma que no depende de una sola persona | Q1 y Q2 |
| Ledger con aprobación antes de firmar y firmante aparte | Q2 el deploy, Q3 el bloqueo |
| Conciliación casi en tiempo real | Q1 contra el monolito, Q2 contra el ledger |
| AML casi en tiempo real | Q2 |

## Qué dejamos de hacer y por qué

- No partimos el monolito. Salen el ledger, donde está el riesgo de plata, y el servicio de AML, por temas legales y regulatorios.
- No sumamos event sourcing. Append-only alcanza para tener historia inmutable.
- No reemplazamos al VP como primera contratación ni creamos un Head of Engineering de entrada. Una capa intermedia puede aparecer hacia Q3, empezando por Core.
- No armamos el equipo de seguridad de entrada: arranca con una persona senior, que queda como líder, y crece de a uno por Q hasta 4.
- No crecemos Mobile: la app es la misma para todos los países, salvo particularidades chicas, y Colombia y Chile se lanzan con el equipo de hoy.
- No frenamos producto, pero en Q1 y Q2 postergamos frentes nuevos. Mobile sostiene lo que ya está en producción (cuentas, swaps, P2P y tarjeta), no suma iniciativas que pidan gente extra y no se parte en iOS y Android ni por país. El lanzamiento en Colombia y Chile y la llegada al volumen x3 van en Q4; los cuellos de botella arrancan antes, en Q2, para llegar preparados. La capacity extra de Core en Q1 y Q2 va al core de dinero y a seguridad. Cada Q lo alineamos con producto.

Los recortes de la parte 1 tienen dueño y Q: la investigación del 0,4% en ARS (Core, Q1), los números de confirmaciones por chain (Digital Assets, Q1) y los depósitos fiat en profundidad (Core, Q2).

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Velocidad en el corte del ledger | Va en Q3, después de observabilidad, tests y escritura en paralelo. Es más lento, pero no arriesgamos saldos |
| El bloqueo del firmante desde el primer día | Hasta el corte solo avisa. Bloquear antes de que el ledger sea la fuente de verdad frenaría retiros legítimos |
| Capacity de producto en Q1 y Q2 | Va al core y a seguridad, y lo acordamos con producto en lugar de imponerlo |
