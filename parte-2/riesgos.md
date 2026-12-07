# Riesgos de la parte 2

Siglas: AML (prevención de lavado de activos), SEV1 (incidente de severidad máxima), KMS (servicio de gestión de claves), VP (vicepresidente de Ingeniería), CTO (director de tecnología), CFO (director financiero), Q (trimestre), Squad (equipo por dominio).

| Riesgo | Cómo lo contenemos | Dónde |
|---|---|---|
| Hasta que exista la warm, la hot sigue grande | Los límites y la aprobación manual de alto monto de Q1, y el firmante atado a `aprobado` desde el corte | [Modelo de custodia](01-modelo-de-custodia.md) |
| Firmar algo distinto de lo que se ve, como en el caso de 2025 | El firmante compara monto y destino contra el ledger. Cómo verifican lo que firman las personas de la cold queda abierto | [Modelo de custodia](01-modelo-de-custodia.md) |
| Un rebalanceo usado para sacar fondos | Es un asiento de tesorería aprobado, y la conciliación lo distingue de una salida sin asiento | [Modelo de custodia](01-modelo-de-custodia.md) |
| Un atacante que actúa como el usuario | La revisión de ráfagas de direcciones nuevas, el tope de la hot y la conciliación casi en tiempo real | [Controles](02-controles-sobre-movimientos-de-fondos.md) |
| Alguien con acceso al monolito intenta firmar | El monolito no tiene la credencial, y el firmante solo firma lo que el ledger tiene `aprobado` | [Controles](02-controles-sobre-movimientos-de-fondos.md) |
| Se concentran los permisos cuando se va el VP | Es el punto abierto más sensible. El segundo administrador tiene el acceso antes de que se vaya | [Controles](02-controles-sobre-movimientos-de-fondos.md), [Organización](../parte-3/01-organizacion-de-ingenieria.md) |
| El servicio de AML no se sostiene, con Core rotando un 25% por año | Lo construye el POD (célula de trabajo adentro de un Squad) de Compliance, que se instala ahora. Va al [roadmap](../parte-3/02-roadmap-de-12-meses.md) y al plan de contratación | [Fraude y AML](03-fraude-y-aml.md) |
| Falsos positivos que traban a usuarios legítimos | En pre van solo chequeos rápidos y de reglas; los patrones van en post | [Fraude y AML](03-fraude-y-aml.md) |
| Se cae AML y frena las salidas | Lo tratamos como core de dinero: guardia, observabilidad y monitoreo de disponibilidad desde el día uno | [Fraude y AML](03-fraude-y-aml.md) |
| Alertas que nadie mira a tiempo y reportes fuera de las 24 hs | El servicio arma el borrador del reporte para acortar el tiempo del área de Compliance | [Fraude y AML](03-fraude-y-aml.md) |
| En el incidente, la clave ya está filtrada y el atacante mueve antes | Mover a la cold va primero, antes de investigar | [Incidente SEV1](04-incidente-sev1.md) |
| En el incidente, el origen es uno de los dos ingenieros con acceso al KMS | Firman juntos, con el CTO presente, y el ingeniero de Infra revisa el registro | [Incidente SEV1](04-incidente-sev1.md) |
| En el incidente, se manda a una dirección equivocada | El CFO confirma la dirección de la cold antes de firmar, desde su hardware wallet. Si no está, se espera | [Incidente SEV1](04-incidente-sev1.md) |
| Reabrir y que vuelva a pasar | Clave nueva antes de reabrir y reapertura por etapas con revisión manual | [Incidente SEV1](04-incidente-sev1.md) |
