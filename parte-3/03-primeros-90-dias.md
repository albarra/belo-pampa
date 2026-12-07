# Primeros 90 días

Siglas: CTO (director de tecnología), VP (vicepresidente de Ingeniería), CEO (director ejecutivo), CFO (director financiero), EM (Engineering Manager, gerente de ingeniería), Squad (equipo por dominio), POD (célula de trabajo adentro de un Squad), MPC (computación multiparte), ARS (pesos argentinos), AML (prevención de lavado de activos), Q (trimestre).

Entramos como CTO nuevos con el VP adentro por 2 meses más, así que armamos tres tramos de 30 días que calzan con su salida. La contención técnica arranca el primer día; la organización cambia recién con datos.

## Qué elegimos

En cada tramo miramos gente, técnica y board. Entre las primeras 2 y 4 semanas no hacemos cambios organizacionales bruscos, y la estructura se diagrama con datos reales, después de conocer al equipo. Esto aplica a la organización, no a lo técnico.

```mermaid
flowchart LR
    A["Días 1 a 30<br/>Escuchar y contener"] --> B["Días 31 a 60<br/>Transición"]
    B --> C["Días 61 a 90<br/>Ordenar y mirar Q2"]
```

### Días 1 a 30. Escuchar y contener

| Frente | Qué hacemos |
|---|---|
| Gente | Uno a uno con las 30 personas, aunque sean de 15 o 20 minutos: todavía es un equipo manejable y después la agenda no da. Uno a uno con el VP, los cuatro líderes, el CEO, el CFO y producto. En Backend (hoy Core) buscamos entender por qué se van, por la rotación del 25%. Evaluamos al equipo. Transición con el VP: qué sabe solo él, sus accesos y quién lo reemplaza como administrador de la base antes de que se vaya. Arranca la búsqueda de la persona senior de seguridad, para que entre idealmente en este tramo |
| Técnica | Idempotency key en los reintentos, límites y retiros de alto monto. Canal oficial de incidentes y guardia por capas. Arranca el POD de ledger y, aparte, el worker de conciliación y la investigación del 0,4% en ARS, sin esperar a que se vaya el VP. Números de confirmaciones por chain |
| Board | Primer reporte: estado técnico, riesgos y la línea de base de las métricas. El 0,4% va como riesgo abierto, porque es plata sin explicar |

### Días 31 a 60. Transición

| Frente | Qué hacemos |
|---|---|
| Gente | Se va el VP. Los cuatro líderes pasan a reportarle al CTO y arrancan los nombres nuevos: Mobile, Core, Digital Assets y Platform. Diagramamos la estructura con los datos de la evaluación. Si la persona de seguridad no entró, siguen la cobertura a medio tiempo y la búsqueda. Se arma el POD de Compliance si la contratación da |
| Técnica | Elegimos la herramienta MPC y arrancamos la warm, sin mover fondos todavía. La hot baja en Q2 |
| Board | Segundo reporte, contra la línea de base |

### Días 61 a 90. Ordenar y mirar Q2

| Frente | Qué hacemos |
|---|---|
| Gente | Los Squads andan con su EM. Revisamos que la estructura no copie al monolito. Plan de contratación de Q2, con los reemplazos de Core aparte del crecimiento |
| Técnica | Acordamos con producto la capacity de Q2. Dejamos listo el arranque de Q2: el ledger en paralelo, AML antes del `aprobado` y los cuellos de botella del monolito, a cargo de Platform |
| Board | Tercer reporte, ya con tendencia y no solo foto |

El reporte al board es mensual desde el primer mes, y lo vamos mejorando sesión a sesión.

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Reorganizar rápido | Esperamos a tener datos y a que se vaya el VP. No rompemos lo que funciona sin entenderlo |
| Agenda del primer mes | La ponemos en los uno a uno con todos. Después no hay espacio |
| Un reporte al board perfecto desde el día uno | Preferimos reportar desde el primer mes e ir mejorándolo |
