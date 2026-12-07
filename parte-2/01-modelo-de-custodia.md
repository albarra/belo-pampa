# Modelo de custodia de fondos crypto

Siglas: MPC (computación multiparte), multisig (multifirma), HSM (módulo de seguridad de hardware), KMS (servicio de gestión de claves), CFO (director financiero), COO (director de operaciones), CEO (director ejecutivo), API (interfaz de programación de aplicaciones), 2FA (segundo factor de autenticación).

La hot baja a un día de retiros más un margen, sumamos una warm, y las dos usan una herramienta MPC comprada. La cold pasa a multisig, y el firmante solo firma lo que el ledger tiene `aprobado`.

En esta parte usamos los nombres nuevos de los equipos: Digital Assets (hoy Crypto), Core (hoy Backend) y Platform (hoy Infra). El playbook del incidente usa a propósito los de hoy.

Hoy hay una sola clave por hot wallet, en un KMS cloud con acceso de dos ingenieros, y el 85% de los fondos crypto está en hot. La cold la mueve solo el CFO con una hardware wallet. Quien se lleve esa clave se lleva casi todo.

## Qué elegimos

### Distribución

La hot baja a lo que se retira en un día, más un margen. En paralelo armamos una warm, con otra clave, otro acceso y otro firmante. Hasta que la warm exista, el excedente no sale de la hot, así que el 85% no baja de golpe. Tampoco va a la cold mientras la mueva una sola persona. Un reparto de 10% en hot, 20% en warm y 70% en cold es aspiracional; si choca con un día de retiros más un margen, manda esta regla.

### Tecnología

Compramos una sola herramienta de gestión de claves y firmas para la hot y la warm, con claves, credenciales y políticas distintas para cada una. Elegimos MPC: cubre las redes del caso, no hay hardware que operar y encaja con seguridad cubierta a medio tiempo por un ingeniero de Platform. No nombramos proveedor (ver [Build vs buy](../parte-1/07-build-vs-buy.md)).

La cold pasa a multisig. El CFO deja de ser el único que la mueve: se suman personas de gobierno corporativo, por ejemplo COO y CEO, no de ingeniería.

### Política de firma

El firmante es otro scope del mismo monolito y solo firma. No tiene la clave: le pide la firma a la herramienta solo si el ledger tiene el asiento `aprobado`, con el mismo monto y destino (ver [Controles](02-controles-sobre-movimientos-de-fondos.md)). El monolito original pierde la credencial para pedir firmas; solo la tiene el firmante. Sin eso, comprar la herramienta no cambia quién puede mover fondos.

Custodia y firmante son de Digital Assets y se quedan ahí aunque cambie la organización, sin crear un equipo nuevo. Su dueño no es el responsable del ledger, ni aprueba retiros, ni administra la base del ledger.

### Rebalanceo

Mover fondos entre cold, warm y hot es un tercer tipo de asiento, de tesorería, distinto del retiro de un usuario. El firmante mira primero el tipo de asiento y después si está `aprobado`. No crea ni aprueba tesorería, y el firmante de la warm no firma salidas de la hot. El rebalanceo lo aprueba alguien fuera de ingeniería (suponemos que el CFO), y quien lo crea no lo aprueba. Se dispara cuando la hot pasa su tope de un día de retiros más un margen, o queda corta. La conciliación cruza por tipo de asiento, para que un pase de hot a warm no se vea igual que una salida sin asiento (ver [Conciliación automática](../parte-1/05-conciliacion-automatica.md)).

### Casos públicos detrás de estas decisiones

| Caso | Qué tomamos |
|---|---|
| Un exchange grande, 2019 | Una hot chica acota la pérdida, no la previene. El retiro pasó los controles con claves de API y códigos 2FA robados a usuarios |
| Un exchange grande, 29/10/2026 | Se firmó fuera del flujo normal de retiros. Por eso el firmante solo firma lo que el ledger tiene `aprobado` |
| Otro exchange grande, 21/2/2025 | Una cold multisig no alcanza si los firmantes ven una transacción y firman otra. Cómo verifican lo que firman las personas de la cold queda abierto |

## Qué resignamos y por qué

| Alternativa | Por qué no |
|---|---|
| Construir la gestión de claves | Nos daría control total, pero pide un know-how que no tenemos y el riesgo de equivocarnos es inmenso |
| Mover ya el 85% a la cold | Bajaría la exposición rápido, pero hoy la cold depende de una sola persona. Cambiaríamos un riesgo por otro |
| Un microservicio de firma | Es otra pieza para deployar y operar. Un scope del monolito que solo firma, sin la clave, ya nos da la separación |
| HSM | Hay que operarlo, y eso pide gente de seguridad que hoy no tenemos |
| Custodio tercero | Cada retiro depende de su API y sus tiempos, y sumamos riesgo de contraparte |
