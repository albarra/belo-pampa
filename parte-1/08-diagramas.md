# Diagramas

Siglas: AML (prevención de lavado de activos), MPC (computación multiparte), multisig (multifirma), PSP (proveedor de servicios de pago), OTC (mesa de operaciones fuera de bolsa).

No partimos el monolito: salen el ledger, con su propia base, y el servicio de AML. El ciclo de vida de un retiro está en [Ciclo de vida de depósitos y retiros](03-ciclo-de-vida-de-depositos-y-retiros.md#retiros).

## Arquitectura objetivo

```mermaid
flowchart LR
  App[App mobile] --> Mono

  subgraph pampa [Pampa]
    Mono[Monolito]
    AML[Servicio AML]
    Led[Ledger]
    LedDB[(Base del ledger)]
    Firm[Firmantes hot y warm]
    Dep[Servicio de depósitos]
    Conc[Conciliación]
    Cola[Cola de diferencias]
  end

  Mono -->|chequeo| AML
  AML -.->|lee| Led
  Mono -->|asientos| Led
  Led --> LedDB
  Firm -.->|lee aprobado| Led
  Firm --> MPC[MPC: hot y warm]
  Cold[Cold: multisig]
  Dep --> Mono

  Mono <--> Fiat[Bancos y PSPs]
  Mono <--> Ex[Exchanges y OTC]
  MPC --> Chains[Chains]
  Chains --> Dep

  Conc -.->|lee| Led
  Fiat --> Conc
  Ex --> Conc
  Chains --> Conc
  Conc --> Cola
  Cola -->|ajuste aprobado| Led
```

Las líneas punteadas son de solo lectura.

| Pieza | Qué hace | Detalle |
|---|---|---|
| Ledger | Fuera del monolito, con su propia base. Partida doble y append-only, sobre PostgreSQL | [Modelo de ledger](01-modelo-de-ledger.md) |
| AML | Microservicio que solo lee el ledger. El monolito lo consulta antes de dar un movimiento por `aprobado`; si no responde, no hay `aprobado` | [Fraude y AML](../parte-2/03-fraude-y-aml.md) |
| Firmantes | Scope del monolito, de Digital Assets. Leen el ledger y piden la firma solo si el movimiento está `aprobado`, con el mismo monto y destino. No tienen la clave. Hot y warm tienen cada una el suyo; van juntos para no recargar el diagrama | [Controles sobre movimientos de fondos](../parte-2/02-controles-sobre-movimientos-de-fondos.md) |
| Custodia | Hot y warm con MPC comprado. Cold con multisig, que firman personas de gobierno, no de ingeniería | [Modelo de custodia](../parte-2/01-modelo-de-custodia.md) |
| Conciliación | Worker de Core, aparte del ledger. Lee y no asienta. El ajuste lo registra el ledger cuando lo aprueba alguien fuera de ingeniería | [Conciliación automática](05-conciliacion-automatica.md) |

## Ciclo de vida de un retiro

Está en [Ciclo de vida de depósitos y retiros](03-ciclo-de-vida-de-depositos-y-retiros.md#retiros). Es uno solo para on-chain y fiat, con los estados pendiente, `aprobado`, `firmado y enviado`, confirmado y anulado.
