# Métricas y reporte al board

Siglas: DORA (DevOps Research and Assessment, las cuatro métricas de entrega de software), Apdex (Application Performance Index, índice de satisfacción con el tiempo de respuesta), eNPS (employee Net Promoter Score, índice de recomendación de los empleados), SOC 2 (estándar de auditoría de controles de seguridad), AML (prevención de lavado de activos), ARS (pesos argentinos), SEV1 (incidente de severidad máxima), Q (trimestre).

Miramos la ingeniería en cuatro bloques de métricas más las iniciativas clave del roadmap, siempre por equipo y nunca por persona. Al board le llega una página por mes, con cada bloque traducido a una pregunta de negocio.

## Qué elegimos

### Servicio

Sobre los flujos de plata (depósito, retiro y swap), no sobre toda la app, porque es lo que siente el usuario y lo que mueve el negocio.

- Uptime.
- Error rate.
- Response time o Apdex.
- Margen de capacidad para el volumen x3: cuánto aguantamos antes de tener que escalar.

### Delivery

Las cuatro métricas DORA, más dos:

- Frecuencia de deploy.
- Lead time.
- Change failure rate, con los rollbacks.
- Tiempo de recuperación.
- Incidentes por severidad.
- Porcentaje del tiempo en cosas nuevas contra mantenimiento, que nos dice si estamos frenando producto.

### Money Integrity

Es el corazón del caso: que la plata esté donde dice el ledger, que no salga sin aprobación y que no se pague dos veces.

- Diferencias de conciliación abiertas y cuánto llevan abiertas. Incluye lo que salió on-chain sin un retiro `aprobado` en el ledger, el patrón del SEV1. El 0,4% en ARS va aparte hasta que se explique.
- Retiros cobrados dos veces, con meta cero.
- Porcentaje de fondos crypto en la hot.
- Controles tipo SOC 2 andando con evidencia, contra el total que pide la auditoría.
- Reportes de operación sospechosa entregados en 24 hs, contra el total.
- Alertas de fraude y AML pendientes y cuánto llevan sin revisar. Si la cola crece, el monitoreo no da abasto.

### Talent

- Rotación por Squad, con foco en Core.
- eNPS, trimestral porque es una encuesta.
- Búsquedas abiertas contra el plan Q por Q.

### Iniciativas clave

Un semáforo por iniciativa, con dueño, fecha y qué cambió desde el mes pasado: ledger en paralelo y corte, conciliación automática y el 0,4%, bajar la hot, AML antes del `aprobado` y auditoría tipo SOC 2.

### Cómo reportamos al board

El reporte es mensual desde el primer mes, con el mismo formato todos los meses para que el board aprenda a leerlo y vea la tendencia solo.

```mermaid
flowchart LR
    P1["Página 1<br/>Semáforos<br/>Tres riesgos<br/>Qué decide el board"] --> A["Anexo<br/>Métricas con valor,<br/>tendencia y color"]
```

La página 1 arranca con una oración que resume el mes, por ejemplo: "Estamos en verde salvo Money Integrity, en amarillo porque el 0,4% todavía no está explicado". Si el board lee solo eso, ya sabe dónde mirar. Después va un semáforo por bloque, con una línea que explica el color, y el semáforo de las iniciativas. Siguen los tres riesgos principales, cada uno con dueño y fecha, y cierra con lo que tiene que decidir el board: dos o tres decisiones como máximo, o decimos que no hay ninguna.

En el anexo va cada métrica con su valor, su tendencia y su color. Las metas que no da el caso salen de la línea de base del primer reporte, y cada color tiene un umbral escrito.

El board no es técnico, así que cada bloque responde una pregunta y el vocabulario técnico queda en el anexo:

| Bloque | Pregunta para el board |
|---|---|
| Servicio | ¿Los usuarios pueden mover su plata? |
| Delivery | ¿Entregamos rápido sin romper? |
| Money Integrity | ¿La plata está segura y cuadra? |
| Talent | ¿Tenemos el equipo para crecer? |
| Iniciativas | ¿Llegamos al volumen x3, a Colombia y Chile y a la auditoría? |

Hablamos en números de plata y de usuarios: "340 usuarios cobraron un retiro dos veces" se entiende solo, y DORA, Apdex y lead time van al anexo. Los riesgos van como impacto, con qué hacemos y quién es el dueño. Por ejemplo: "Si alguien se lleva la clave de la hot, hoy puede salir el 85% de los fondos crypto. En Q2 la bajamos a un día de retiros, y el dueño es Digital Assets". Ningún color va sin su porqué: un amarillo sin explicación genera más preguntas que un rojo bien contado.

Un incidente SEV1 no espera al reporte mensual: va por su propio carril, como contamos en el [incidente](../parte-2/04-incidente-sev1.md).

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Velocity | No la llevamos al board. Son story points, que no se comparan entre equipos y se inflan cuando se miden. El porcentaje del tiempo en cosas nuevas cuenta mejor si entregamos valor |
| Un tablero en vivo para el board | Preferimos una página que se lee en la sesión. El tablero queda para los equipos |
| Medir todo desde el primer mes | Arrancamos con lo que podemos medir y sumamos el resto cuando llegan la observabilidad y la conciliación automática |
