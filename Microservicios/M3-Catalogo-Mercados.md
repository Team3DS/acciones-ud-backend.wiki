# M3 - Catalogo de Mercados

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8083 | **BD**: `catalogo_db`

---

## Responsabilidad

Catalogo maestro de mercados e instrumentos financieros. Fuente de verdad para M4 (datos de mercado) y M5 (validacion de instrumentos en ordenes). Gestiona mercados (NYSE, NASDAQ, BVC, etc.), instrumentos (acciones, ETFs, opciones), simbolos, metadatos (lot size, tick size, moneda, horarios).

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m3catalogomercados.domain"]
        MERCADO["Mercado (Entity)\n@Table(mercado)\n- id, mic, nombre, timezone, horarioApertura, horarioCierre, moneda, pais"]
        INSTRUMENTO["Instrumento (Entity)\n@Table(instrumento)\n- id, symbol, nombre, tipo, mercadoMic, currency, lotSize, tickSize, estado"]
        TIPO_INST["TipoInstrumento (Enum)\nACCION, ETF, OPCION, FUTURO, BONO, CRYPTO"]
        ESTADO_INST["EstadoInstrumento (Enum)\nACTIVO, SUSPENDIDO, RETIRADO"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m3catalogomercados.application"]
        USE_CASE_MKT["GestionarMercadoUseCase"]
        USE_CASE_INST["GestionarInstrumentoUseCase"]
        USE_CASE_BUSCAR["BuscarInstrumentosUseCase"]
        USE_CASE_VALIDAR["ValidarInstrumentoUseCase"]
        PORT_OUT_MKT["MercadoRepositoryPort"]
        PORT_OUT_INST["InstrumentoRepositoryPort"]
        PORT_OUT_EVT["OutboxPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m3catalogomercados.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            MKT_CTRL["MercadoController\n@RestController\n/api/v1/catalog/**"]
            INST_CTRL["InstrumentoController\n@RestController\n/api/v1/instruments/**"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_MKT["MercadoJpaRepository"]
            JPA_INST["InstrumentoJpaRepository"]
            JPA_ADAP_MKT["JpaMercadoRepositoryAdapter"]
            JPA_ADAP_INST["JpaInstrumentoRepositoryAdapter"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
        end
    end

    MKT_CTRL --> USE_CASE_MKT
    INST_CTRL --> USE_CASE_INST
    INST_CTRL --> USE_CASE_BUSCAR
    INST_CTRL --> USE_CASE_VALIDAR

    USE_CASE_MKT --> PORT_OUT_MKT
    USE_CASE_MKT --> PORT_OUT_EVT
    USE_CASE_INST --> PORT_OUT_INST
    USE_CASE_INST --> PORT_OUT_MKT
    USE_CASE_INST --> PORT_OUT_EVT
    USE_CASE_BUSCAR --> PORT_OUT_INST
    USE_CASE_VALIDAR --> PORT_OUT_INST

    JPA_ADAP_MKT -.->|implements| PORT_OUT_MKT
    JPA_ADAP_INST -.->|implements| PORT_OUT_INST
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class MERCADO,INSTRUMENTO,TIPO_INST,ESTADO_INST dom;
    class USE_CASE_MKT,USE_CASE_INST,USE_CASE_BUSCAR,USE_CASE_VALIDAR,PORT_OUT_MKT,PORT_OUT_INST,PORT_OUT_EVT app;
    class MKT_CTRL,INST_CTRL,JPA_MKT,JPA_INST,JPA_ADAP_MKT,JPA_ADAP_INST,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Mercado {
        +String mic PK
        +String nombre
        +String timezone
        +LocalTime horarioApertura
        +LocalTime horarioCierre
        +String moneda
        +String pais
        +boolean estaAbierto(Instant)
        +Duration tiempoHastaApertura(Instant)
    }

    class Instrumento {
        +String symbol PK
        +String nombre
        +TipoInstrumento tipo
        +String mercadoMic FK
        +String currency
        +BigDecimal lotSize
        +BigDecimal tickSize
        +EstadoInstrumento estado
        +Instant creadoEn
        +Instant actualizadoEn
        +boolean esOperableHoy()
        +BigDecimal redondearPrecio(BigDecimal)
        +BigDecimal redondearCantidad(BigDecimal)
    }

    class MercadoRepositoryPort {
        <<interface>>
        +Optional~Mercado~ findByMic(String)
        +List~Mercado~ findAll()
        +Mercado save(Mercado)
    }

    class InstrumentoRepositoryPort {
        <<interface>>
        +Optional~Instrumento~ findBySymbol(String)
        +List~Instrumento~ findByMercado(String)
        +List~Instrumento~ findByTipo(TipoInstrumento)
        +Page~Instrumento~ findAll(Pageable, String filtro)
        +Instrumento save(Instrumento)
        +boolean existsBySymbol(String)
    }

    Mercado "1" --> "0..*" Instrumento : instrumentos
    MercadoRepositoryPort <|.. JpaMercadoRepositoryAdapter : implements
    InstrumentoRepositoryPort <|.. JpaInstrumentoRepositoryAdapter : implements
```

---

## Esquema de Base de Datos (`catalogo_db`)

```mermaid
erDiagram
    MERCADO ||--o{ INSTRUMENTO : contiene

    MERCADO {
        varchar(20) mic PK
        varchar(100) nombre
        varchar(50) timezone
        time horario_apertura
        time horario_cierre
        varchar(10) moneda
        varchar(50) pais
    }

    INSTRUMENTO {
        varchar(20) symbol PK
        varchar(150) nombre
        varchar(30) tipo
        varchar(20) mercado_mic FK
        varchar(10) currency
        numeric(19,8) lot_size
        numeric(19,8) tick_size
        varchar(20) estado
        timestamp creado_en
        timestamp actualizado_en
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/catalog/markets` | Listar mercados (NYSE, NASDAQ, BVC, etc.) |
| `GET` | `/catalog/markets/{mic}` | Detalle mercado (horarios, timezone, moneda) |
| `GET` | `/instruments` | Buscar instrumentos (filtros: symbol, market, type) |
| `GET` | `/instruments/{symbol}` | Detalle instrumento (metadatos, lot size, tick size) |
| `GET` | `/instruments/{symbol}/tradable` | Verificar si operable hoy |
| `POST` | `/catalog/markets` | Crear mercado (ADMIN) |
| `POST` | `/instruments` | Crear instrumento (ADMIN) |
| `PATCH` | `/instruments/{symbol}` | Actualizar metadatos (ADMIN) |

---

## Eventos

### Publicados

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `InstrumentoCreado` | `m3.instrumento.creado` | `{symbol, name, market, currency, lotSize}` |
| `InstrumentoActualizado` | `m3.instrumento.actualizado` | `{symbol, changes}` |
| `MercadoCreado` | `m3.mercado.creado` | `{mic, name, timezone, tradingHours}` |

---

## Estado Actual

- [ ] Entidades JPA (Mercado, Instrumento)
- [ ] Repositories Spring Data
- [ ] Puertos (Interfaces) en application
- [ ] Casos de uso (GestionarMercado, GestionarInstrumento, Buscar, Validar)
- [ ] Controladores REST
- [ ] Publicador Outbox para eventos propios
- [ ] Tests unitarios (Mockito)
- [ ] Tests integracion (Testcontainers)
- [ ] OpenAPI docs
- [ ] Dockerfile
- [ ] Seed data inicial (mercados principales, simbolos base)

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M4 Datos de Mercado](M4-Datos-Mercado)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)