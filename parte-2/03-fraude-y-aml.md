# Fraude y AML

Siglas: AML (prevención de lavado de activos), KYC (conocer a tu cliente), P2P (transferencia entre usuarios), PEP (personas expuestas políticamente), SQL (lenguaje de consultas de la base de datos), Squad (equipo por dominio), POD (célula de trabajo adentro de un Squad).

Lo que no se puede deshacer se chequea antes del `aprobado`. Lo que entra se mira después, casi en tiempo real, y se retiene si salta algo. AML sale del monolito a un microservicio que lee el ledger y reemplaza al batch diario.

Hoy AML son reglas en SQL que corren una vez por día. Así no llegamos a lo que pide el regulador: trazabilidad completa y reportes de operaciones sospechosas en 24 hs.

## Qué elegimos

### Cuándo: pre o post

El criterio es si la operación se puede deshacer. Pre frena la plata antes de que se mueva, pero suma demora y un falso positivo traba a un usuario legítimo. Post no frena, pero ve patrones que una sola operación no muestra.

| Momento | Qué entra | Qué pasa |
|---|---|---|
| Pre, antes de `aprobado` | Lo que no se puede deshacer: retiro on-chain, pago fiat que sale y swap | Chequeos rápidos de reglas: límites, listas de sanciones y PEP, riesgo de la dirección de destino, dispositivo, monto y dirección nueva. Si no pasa, no se firma ni se paga |
| Post, casi en tiempo real | Lo que llega sin pedir permiso y se puede retener: depósito on-chain o transferencia fiat entrante | Si salta algo, la plata queda retenida en el ledger antes de que se pueda usar o retirar |
| Pre y post | P2P | Pre: se valida a las dos partes, por ejemplo si alguna está marcada por fraude o es PEP. Post: lo que aparece después, por ejemplo si la otra parte denuncia que no le llegaron los fondos |
| Siempre post | Patrones que necesitan historia, aunque la operación haya pasado el pre | Montos partidos, plata que entra y sale enseguida, 200 operaciones en poco tiempo |

No ponemos todo en pre: castiga al usuario legítimo y la detección de patrones igual necesita el post. Cómo entra el pre en el retiro está en [Ciclo de vida de depósitos y retiros](../parte-1/03-ciclo-de-vida-de-depositos-y-retiros.md) y [Controles sobre movimientos de fondos](02-controles-sobre-movimientos-de-fondos.md).

### Qué monitoreamos

- Que la persona sea quien dice ser y que lo que mueve tenga sentido con lo que declaró.
- El dispositivo (fingerprinting), desde dónde opera y la biometría que tengamos de KYC.
- Las listas de sanciones y PEP, y los límites que pone la ley de cada país.
- De dónde viene un depósito crypto y a dónde va un retiro: direcciones sancionadas, mixers, ligadas a hackeos o nuevas.
- Ráfagas de operaciones, montos partidos para quedar abajo de un límite y plata que entra y sale sin uso.
- Swaps para convertir y ocultar: entra crypto, se convierte y sale fiat enseguida, o al revés (ver [Swaps](../parte-1/04-swaps.md)).
- Redes en P2P: cuentas que reciben de muchos y le mandan todo a una.
- Cuenta tomada: dispositivo nuevo, cambio de credenciales y retiro a una dirección nueva en poco tiempo. Es el patrón del incidente de las 14 direcciones.

### Cómo encaja con la parte 1

El microservicio se alimenta de los asientos del ledger, la actividad del usuario, la chain y la red. Genera alertas casi en tiempo real y arma el borrador de los reportes: el de operaciones sospechosas en 24 hs y los que pida el regulador de Argentina, Brasil y México.

La fuente es el ledger append-only, no una copia. El servicio solo lee: no escribe ni puede pasar un retiro a `aprobado`. Si hay que retener plata, la retención la pide el área de Compliance y queda como asiento con quién la pidió. Así cada alerta y cada reporte tienen la trazabilidad que pide el regulador: quién inició, quién aprobó y la historia completa (ver [Modelo de ledger](../parte-1/01-modelo-de-ledger.md)).

El pre de AML (sanciones, PEP y riesgo de la dirección de destino) vive en el microservicio; si no responde, no hay `aprobado`. Límites y fraude (dispositivo, monto, dirección nueva) se quedan en el monolito. AML sale por temas legales y regulatorios: junta lo que se audita, con sus propias credenciales y registro de accesos, aislado si el monolito queda comprometido (ver [Diagramas](../parte-1/08-diagramas.md)).

### Build vs buy

Construimos el motor: reglas, alertas, casos y reportes. Compramos la data que no se puede armar adentro: el riesgo de direcciones on-chain y las listas de sanciones y PEP. En KYC compramos la parte de cara al usuario y el cruce con nuestros datos lo hacemos nosotros (ver [Build vs buy](../parte-1/07-build-vs-buy.md)).

### Quién lo construye y quién lo opera

Lo construye y lo mantiene el POD de Compliance, adentro de Core, con gente propia. Suma una contratación al plan de [Organización de ingeniería](../parte-3/01-organizacion-de-ingenieria.md). Lo opera el área de Compliance, que no es tecnología: revisa las alertas, decide si una operación es sospechosa y la reporta. El sistema propone y la persona decide.

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Fricción en las salidas | Retiros, pagos y swaps pasan por chequeos antes de `aprobado` y algunos van a revisión. Lo aceptamos porque esa plata no vuelve |
| Disponibilidad inmediata de lo que entra | Un depósito con alerta queda retenido hasta que el área de Compliance lo revise |
| Un componente más, en el camino de las salidas | Suma operación y mantenimiento, y si se cae frena retiros, pagos y swaps. Lo aceptamos por el peso legal y regulatorio de AML |
| Comprar el motor | Construirlo es más trabajo, pero es regulatorio de fondo y no queremos depender de un tercero para las reglas |
