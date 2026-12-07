# Caso Pampa: propuesta

Siglas: TPS (transacciones por segundo), ARS (pesos argentinos), PSP (proveedor de servicios de pago), AML (prevención de lavado de activos), VP (vicepresidente de Ingeniería), SOC 2 (estándar de auditoría de controles de seguridad), KYC (conocer a tu cliente), MPC (computación multiparte), CFO (director financiero), EM (Engineering Manager, gerente de ingeniería), Squad (equipo por dominio), SEV1 (incidente de severidad máxima), API (interfaz de programación de aplicaciones), BTC (bitcoin), OTC (mesa de operaciones fuera de bolsa), Q (trimestre).

## Resumen ejecutivo

Pampa es una app fiat y crypto para usuarios minoristas en Argentina, Brasil y México: 1,5 millones de usuarios registrados, 400 mil activos por mes, 150 TPS en picos y 30 ingenieros en 4 equipos. Los saldos son una columna `balance` con `UPDATE` directo, sin ledger de partida doble. El trimestre pasado 340 usuarios cobraron un retiro dos veces. La conciliación es manual, con 3 días de atraso, y hay un 0,4% del saldo en ARS sin explicar. El 85% de los fondos crypto está en hot, con una sola clave por wallet, y los depósitos on-chain se acreditan con 1 confirmación. Deploys semanales con freeze los viernes, 30% de cobertura de tests y sin guardia formal. AML corre una vez por día y el VP se va en 2 meses. En 12 meses el board quiere triplicar el volumen, lanzar en Colombia y Chile, pasar una auditoría tipo SOC 2 y una revisión de AML, y crecer hasta 60 ingenieros.

La apuesta, por parte:

- Parte 1, el core de dinero. Un ledger propio, de partida doble y append-only, como servicio aparte. Del monolito salen el ledger, donde está el riesgo de plata, y el servicio de AML, por temas legales y regulatorios. Migramos en paralelo y cortamos cuando coincide con `balance`, sin downtime. Construimos lo que es core o regulatorio; compramos la custodia, el KYC de cara al usuario y la data de riesgo.
- Parte 2, seguridad y riesgo. La hot baja a un día de retiros más un margen, armamos una warm con una herramienta de claves comprada (MPC) y la cold pasa a multifirma. Nada se firma ni se paga si el ledger no lo tiene `aprobado`. El SEV1 se trabaja con la Pampa de hoy: frenar, entender, arreglar y después volver a operar.
- Parte 3, liderazgo y organización. La primera contratación es una persona senior de seguridad, no un reemplazo del VP. Cuatro equipos por dominio: Mobile (hoy App), Core (hoy Backend), Digital Assets (hoy Crypto) y Platform (hoy Infra). Crecemos de 30 a alrededor de 50, con 60 de techo. Un plan de 90 días, un roadmap a 12 meses y métricas para un board que no es técnico.

El roadmap, Q por Q:

- Q1. Contener y poner la base: idempotency key, límites, tests de los caminos de plata, observabilidad y guardia, y las prácticas para cambiar el monolito sin romperlo.
- Q2. Ledger en paralelo, AML antes de aprobar, la hot baja a un día y se apagan las planillas. Arrancan los cuellos de botella del monolito.
- Q3. Corte del ledger, el firmante bloquea lo que no está `aprobado` y revisión de AML. Siguen los cuellos de botella.
- Q4. Auditoría tipo SOC 2, lanzamiento en Colombia y Chile, y volumen x3 con la capacidad validada.

Resignamos velocidad (los depósitos esperan las confirmaciones de su chain, el corte va en Q3 y el firmante no bloquea desde el día uno), disponibilidad (si AML no responde, no hay salidas) e independencia de vendors en custodia, KYC y data on-chain. No reemplazamos al VP de entrada. Seguridad crece de a poco hasta 4 personas, con un líder. No llegamos a 60: con alrededor de 50 cubrimos el año, y el resto queda de buffer. Producto no frena, pero en Q1 y Q2 postergamos frentes nuevos: Colombia, Chile y el x3 van en Q4.

## Visión

Cómo nos encuentra el mes 12:

- La plata cierra siempre. Todo movimiento pasa por nuestro ledger, nada sale sin `aprobado`, la conciliación es automática y cada diferencia tiene explicación. Cero retiros cobrados dos veces y el 0,4% resuelto.
- Los fondos están protegidos. La hot queda en un día de retiros más un margen, con warm y cold, y el monolito original ya no tiene la credencial para firmar. AML controla antes de que salga la plata, los controles tipo SOC 2 tienen evidencia y la auditoría está pasada.
- Aguantamos el x3 con margen. Deploys chicos y frecuentes, sin el freeze de los viernes, y tests en los caminos de plata.
- Lanzamos Colombia y Chile.
- El equipo creció ordenado. Alrededor de 50 personas en Squads por dominio (Core, Digital Assets, Platform, Mobile), con 60 como techo y buffer, y producto nunca frenó.
- El board entiende cómo estamos. Un reporte de una página por mes, con números en plata y usuarios.

## Supuestos generales

Todos los supuestos del entregable están acá, para no repetirlos en cada ítem.

Del arranque:

- Los Q son relativos, porque el enunciado no da fecha de inicio, y en qué Q cae cada iniciativa es un supuesto sin estimaciones.
- Entramos como CTO (director de tecnología) nuevos, con 2 meses de solapamiento con el VP.
- No sabemos cuánto tarda una búsqueda. La persona de seguridad entra, idealmente, en menos de 30 días.
- Casi ninguna métrica tiene una línea de base hoy; la armamos en el primer mes. El board prefiere una página antes que un tablero.

Del core de dinero:

- No hay una tabla de movimientos además de `balance`. El ledger arranca de un snapshot, y los 340 cobros dobles y el 0,4% en ARS no entran como asientos viejos: los sigue la conciliación externa.
- Se puede comparar de forma continua el saldo de los asientos contra `balance`, por cuenta y moneda.
- El equipo ya opera PostgreSQL, que es su base hoy.
- Bancos, PSPs y exchanges respetan una idempotency key o nos dejan consultar el estado de una operación, y nos dan extractos o APIs para conciliar. De eso depende la frecuencia con bancos y PSPs, y no ponemos un número.
- Cada usuario tiene su propia dirección de depósito, y el servicio de depósitos de hoy se queda y le habla al ledger a través del monolito.
- La cotización en tiempo real se cubre con un refresh configurable. Pampa puede operar contra inventario propio, con un límite de exposición que define un área de finanzas, y de un fill podemos distinguir "no sabemos qué pasó" de "se ejecutó" o "no se ejecutó".
- Existen proveedores de KYC para los usuarios en los países en los que operamos.

De seguridad y riesgo:

- Se puede calcular un día de retiros más un margen, aunque el enunciado no da el volumen de retiros ni el saldo crypto.
- Hay una herramienta comprable que cubre Bitcoin, Ethereum, Tron, Polygon y Arbitrum, y BTC, ETH (ether), USDT (tether) y USDC (USD coin).
- Además del CFO, hay personas de gobierno corporativo que pueden firmar la cold.
- Digital Assets puede ser dueño del firmante sin ser responsable del ledger, aprobador de retiros ni administrador de la base.
- El CFO aprueba los ajustes de conciliación y el rebalanceo, y tiene un suplente designado que no junta aprobar y ejecutar. Las diferencias que el worker no explica las resuelve alguien de operaciones o finanzas.
- Con la estructura actual se pueden armar dos administradores de liderazgo para la base del ledger.
- Fuera de ingeniería hay un área de Compliance, que aprueba retiros y monitorea AML y fraude.
- Fingerprinting, ubicación y biometría se usan dentro de lo que permite la ley de cada país.
- El enunciado no dice qué regulador pidió los reportes en 24 hs; los tomamos como requisito en Argentina, Brasil y México.
- En el incidente, alguien ve la alerta en el grupo de chat y le avisa al CTO. Los dos ingenieros con acceso al KMS (servicio de gestión de claves) están disponibles de madrugada, y pausar, mover a la cold y cortar el acceso a la clave se hace en minutos. El área de Compliance y legales hablan con el regulador; soporte, con los usuarios, que también reciben el update cada 2 hs. El board recibe un primer aviso en horas, un informe a las 24 hs y updates cada 2 hs.

De la organización:

- El escenario de headcount, de 30 a alrededor de 50, es un supuesto; el reparto real sale del assessment de los 90 días. 60 es un techo, no un objetivo: el resto queda de buffer. Cada Squad tiene un EM, incluido en su número, y en qué Q entra cada Expert también es supuesto.
- Fraude no suma gente en estos 12 meses.
- Colombia y Chile caen sobre todo en Mobile y Core. Para lanzar hacen falta cuentas fiat en moneda local, un riel de pagos local, y KYC y AML de esos mercados; el enunciado no dice cuáles.
- Un auditor de controles quiere verlos andando un tiempo, no recién encendidos.
- El know-how para el motor AML lo sostiene el POD (célula de trabajo adentro de un Squad) de Compliance.

## Índice

### Parte 1. Arquitectura del core de dinero
- [Arquitectura objetivo y riesgos de la parte 1](parte-1/README.md)
- [Modelo de ledger](parte-1/01-modelo-de-ledger.md)
- [Reintentos en integraciones](parte-1/02-reintentos.md)
- [Ciclo de vida de depósitos y retiros](parte-1/03-ciclo-de-vida-de-depositos-y-retiros.md)
- [Swaps fiat/crypto](parte-1/04-swaps.md)
- [Conciliación automática](parte-1/05-conciliacion-automatica.md)
- [Plan de migración](parte-1/06-plan-de-migracion.md)
- [Build vs buy](parte-1/07-build-vs-buy.md)
- [Diagramas](parte-1/08-diagramas.md)

### Parte 2. Seguridad y riesgo
- [Modelo de custodia](parte-2/01-modelo-de-custodia.md)
- [Controles sobre movimientos de fondos](parte-2/02-controles-sobre-movimientos-de-fondos.md)
- [Fraude y AML](parte-2/03-fraude-y-aml.md)
- [Incidente SEV1](parte-2/04-incidente-sev1.md)
- [Riesgos de la parte 2](parte-2/riesgos.md)

### Parte 3. Liderazgo y organización
- [Organización de ingeniería](parte-3/01-organizacion-de-ingenieria.md)
- [Roadmap técnico de 12 meses](parte-3/02-roadmap-de-12-meses.md)
- [Primeros 90 días](parte-3/03-primeros-90-dias.md)
- [Métricas y reporte al board](parte-3/04-metricas-y-reporte-al-board.md)
- [Riesgos de la parte 3](parte-3/riesgos.md)

## Qué dejamos afuera y por qué

| Qué | Por qué |
|---|---|
| Depósitos fiat en profundidad | El riesgo grande está en on-chain. En la parte 1 quedan en una línea; el detalle va en Q2, en el roadmap |
| La investigación del 0,4% en ARS | No la hacemos en este documento. Decimos dónde aparece, quién se hace cargo (Core) y la fecha, en el roadmap |
| Los números de confirmaciones por chain | El enunciado no los da y no los inventamos. Va el criterio, cualitativo |
| Avisar a exchanges y emisores para congelar fondos, en un incidente | No forma parte de este entregable |
| Detalle de segundo nivel | El sweep de las direcciones de depósito, qué hacer con un depósito de una dirección sancionada, cómo verifican lo que firman las personas de la cold, el OTC en el precio y pisar la cotización a mano |
