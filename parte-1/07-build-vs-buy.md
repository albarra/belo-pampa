# Build vs buy

Siglas: KYC (conocer a tu cliente), AML (prevención de lavado de activos), PEP (personas expuestas políticamente), Squad (equipo por dominio), POD (célula de trabajo adentro de un Squad).

Construimos lo que es core de dinero o regulatorio y podemos sostener con gente propia. Compramos lo que pide un know-how que no tenemos y donde equivocarse cuesta muchísimo.

## Qué elegimos

| Pieza | Build o buy | Por qué |
|---|---|---|
| Ledger | Build, in-house sobre PostgreSQL | Es el core de dinero. Las soluciones open source de ledgers contables quedan como contingencia si falla la implementación propia |
| Custodia | Buy: la herramienta de gestión de claves y firmas | El detalle está en el [Modelo de custodia](../parte-2/01-modelo-de-custodia.md) |
| KYC | Híbrido. Compramos la parte de cara al usuario: prueba de vida, documento y matching de identidad. El cruce con nuestros datos internos lo hacemos nosotros | La parte de cara al usuario pide un know-how que no tenemos. El cruce interno es nuestro |
| Monitoreo AML | Build del motor: reglas, alertas, casos y reportes. Compramos la data de riesgo de direcciones on-chain y las listas de sanciones y PEP | Es crítico pero no de alta complejidad, y el know-how lo sostiene el POD de Compliance. Así no dependemos de un tercero para algo regulatorio. La data no se puede armar adentro |
| Worker de conciliación | Build. Es de Core | Ver [Conciliación automática](05-conciliacion-automatica.md) |
| Fraude y límites | Build, en el monolito | Siguen donde está hoy la lógica de negocio |
| Herramienta de incidentes y guardias | Buy, según la observabilidad que use Pampa | No es core |

## Qué resignamos y por qué

| Qué | Por qué |
|---|---|
| Independencia de vendors | En custodia, KYC y data on-chain dependemos de terceros. Lo aceptamos porque equivocarnos ahí cuesta mucho más |
| Gente para lo que construimos | El ledger y el motor AML se sostienen con personas, y Core rota un 25% por año. Cada cosa de más que construimos queda en manos de un equipo que pierde gente, y por eso construimos poco. El perfil y la cantidad de gente están en la [organización](../parte-3/01-organizacion-de-ingenieria.md) y el [roadmap](../parte-3/02-roadmap-de-12-meses.md) |
