# Organización de ingeniería

Siglas: CTO (director de tecnología), VP (vicepresidente de Ingeniería), EM (Engineering Manager, gerente de ingeniería), TL (Tech Lead, referente técnico), Squad (equipo por dominio), POD (célula de trabajo adentro de un Squad), SRE (ingeniería de confiabilidad del sitio), CI/CD (integración y entrega continuas), AML (prevención de lavado de activos), KYC (conocer a tu cliente), CFO (director financiero), ARS (pesos argentinos), Q (trimestre).

Lo primero que contratamos es una persona senior de seguridad, no un reemplazo del VP. Cuando el VP se va, los cuatro equipos le reportan al CTO con nombres por dominio, y crecemos hasta alrededor de 50 para sostener el [roadmap](02-roadmap-de-12-meses.md); 60 queda como techo, y la diferencia como buffer.

## Qué elegimos

### Qué contratamos primero y qué no

Una persona senior de seguridad, dedicada y hands-on, idealmente en menos de 30 días. Reporta al CTO desde que entra y, a medida que el equipo crece, queda como su líder. Audita quién puede firmar, los logs y la configuración, pero no firma sola ni cambia sola quién firma. Hasta que entra, el ingeniero de Platform (hoy Infra) sigue cubriendo seguridad a medio tiempo.

No reemplazamos al VP como primera contratación y no creamos un Head of Engineering. Una capa intermedia de liderazgo puede aparecer hacia Q3, empezando por Core. Las primeras semanas son para conocer al equipo, ver cómo rinde y cuidar el clima.

### La estructura

Hasta que se va el VP, en el mes 2, los cuatro equipos le siguen reportando. En las primeras 2 a 4 semanas no hacemos cambios organizacionales bruscos. Cuando se va, pasan a reportarle al CTO con nombres nuevos.

```mermaid
flowchart TB
    CTO["CTO"]
    SEC["Seguridad"]
    EXP["Experts (hasta 2)"]
    MOB["Mobile"]
    CORE["Core"]
    DA["Digital Assets"]
    PLAT["Platform"]
    CTO --> SEC
    CTO -.-> EXP
    CTO --> MOB
    CTO --> CORE
    CTO --> DA
    CTO --> PLAT
    CORE --- L["POD de ledger"]
    CORE --- C["POD de Compliance"]
    CORE --- W["Conciliación"]
```

| Squad | Hoy | De qué es dueño |
|---|---|---|
| Mobile | App | La app, sin partir iOS y Android y sin equipos por país |
| Core | Backend | El ledger y el worker de conciliación. Crece con PODs, no con un quinto Squad |
| Digital Assets | Crypto | La custodia y el firmante |
| Platform | Infra | DevOps, CI/CD y herramientas, con SRE adentro y no como equipo aparte |

Cada Squad lo lidera un EM, y el TL es el referente técnico adentro. El CTO queda con cuatro EM, el líder de seguridad y hasta dos Experts: siete, un span que se puede manejar. Los Experts son dos al cierre del año, uno generalista y uno de finanzas o activos digitales. Trabajan a demanda con más de un Squad.

Los PODs son células adentro de Core y se pueden armar en paralelo dentro de un mismo Q:

| POD | Qué hace |
|---|---|
| Ledger | Es el primero, con un responsable |
| POD de Compliance | AML y KYC. Construye; el monitoreo lo hace un área que no es tecnología |
| Fraude | Una dirección adentro de Core, sin gente nueva por ahora |
| Conciliación | El worker corre aparte del ledger. Si algún día es POD, su responsable no es el del ledger: quien asienta no concilia |

### Quién aprueba

- Los retiros que pasan a revisión los aprueba un área operativa fuera de ingeniería, y quien pide nunca aprueba. Los montos muy grandes suman al CFO como segunda aprobación.
- Los ajustes de conciliación y el rebalanceo los aprueba el CFO.
- La base del ledger la administran dos personas de liderazgo senior que se aprueban entre sí. El reemplazo del VP como administrador queda resuelto antes de que se vaya.
- Ni el CFO ni la persona de seguridad administran la base. Si el CFO pudiera tocarla, aprobaría y ejecutaría la misma persona. La persona de seguridad audita ese control.

### Cómo crecemos, Q por Q

No fijamos cantidades por Squad como dato: el enunciado no da cómo se reparten los 30 de hoy, y el reparto real sale del assessment de los primeros 90 días. Este escenario es un supuesto, para ver cómo se cubre el roadmap con alrededor de 50 personas y cómo queda el span de cada EM. 60 es el techo que aprobó el board, no un objetivo; el resto queda de buffer.

| Momento | Foco | Mobile | Core | Digital Assets | Platform | Seguridad | Experts | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Hoy | | 8 | 12 | 5 | 5 | — | — | 30 |
| Cierre Q1 | Entra la primera persona de seguridad, que queda como líder del equipo. Crece Core por el POD de ledger (idempotency y tests), el worker de conciliación y el 0,4% en ARS. Arranca la búsqueda del POD de Compliance | 8 | 15 | 5 | 5 | 1 | — | 34 |
| Cierre Q2 | Core llega a 20, con el POD de Compliance. Entra la segunda persona de seguridad. Platform empieza a crecer, porque arrancan los cuellos de botella. Digital Assets suma solo si la warm y el firmante no entran con lo que hay; acá no hace falta | 8 | 20 | 5 | 6 | 2 | — | 41 |
| Cierre Q3 | Durante el corte no crece Core; solo repone. Siguen creciendo seguridad y Platform. Entra el primer Expert | 8 | 20 | 5 | 7 | 3 | 1 | 44 |
| Cierre Q4 | Lanzamos Colombia y Chile con el Mobile de hoy: la app es la misma para todos los países, salvo particularidades chicas. Platform llega a 8, para el volumen x3. Seguridad llega a 4, con su líder. Entra el segundo Expert | 8 | 20 | 5 | 8 | 4 | 2 | 47 |

Los EM van incluidos en el número de su Squad. Al cierre, el span es de 8 personas en Mobile, 20 en Core, 5 en Digital Assets, 8 en Platform y 4 en Seguridad. Hacia Q3 puede aparecer una capa intermedia de liderazgo, empezando por Core, que llega a 20 con un solo EM. Todo el año, los reemplazos por la rotación del 25% en Core van aparte del crecimiento, y a Mobile no se le saca gente.

Los equipos son estructuras vivas. Más allá del plan, la realidad de cada Q nos va a decir si hay que repensar alguna estructura.

### Cómo contratamos

- Cada EM es dueño de las búsquedas de su Squad.
- El proceso es el mismo para todos, con una entrevista de alguien de otro Squad.
- Los perfiles senior los aprueba el CTO.
- Cada persona que entra tiene un buddy.
- La causa de la rotación en Core la buscamos en el assessment de los 90 días. Reponer sin entender por qué se van no alcanza.

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Un reemplazo rápido del VP | Preferimos conocer al equipo antes de sumar una capa que quizás no hace falta |
| Llegar a 60 | Con alrededor de 50 cubrimos los 12 meses. El resto queda de buffer, por si aparece algo que no contemplamos |
| Crecer Mobile para Colombia y Chile | La app es la misma para todos los países, salvo particularidades chicas. Lanzamos con el equipo de hoy |
| Crecer en Core durante el corte | En Q3 solo reponemos. Sumar gente justo en el corte agrega riesgo |
