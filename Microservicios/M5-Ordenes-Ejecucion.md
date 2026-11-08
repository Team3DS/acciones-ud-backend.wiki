# M5 - Ordenes y Ejecucion

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8085 | **BD**: `ordenes_db`

---

## Responsabilidad

Ciclo de vida completo de ordenes: creacion, validacion, envio a Alpaca Paper Trading, seguimiento de ejecucion (fills parciales, totales), conciliacion, coordinacion saga con M2 (fondos) y M6 (portafolio). Corazon del sistema de trading.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m5ordenesejecucion.domain"]
        ORDEN["Orden (Entity)\n@Table(orden)\n- id, userId, symbol, side, type, qty, price, stopPrice, timeInForce, estado, alpacaId, idempotencyKey"]
        EJECUCION["Ejecucion (Entity)\n@Table(ejecucion)\n- id, ordenId, alpacaExecutionId, symbol, side, qty, price, timestamp, liquidez"]
        FILL["Fill (Value Object)\n- executionId, price, qty, timestamp, venue"]
        ESTADO_ORD["EstadoOrden (Enum)\nPENDING, RESERVED, SENT_TO_BROKER, PARTIALLY_FILLED, FILLED, CANCELLED, REJECTED, EXPIRED"]
        LADO["LadoOrden (Enum)\nBUY, SELL"]
        TIPO_ORD["TipoOrden (Enum)\nMARKET, LIMIT, STOP, STOP_LIMIT, TRAILING_STOP"]
        TIF["TimeInForce (Enum)\nDAY, GTC, OPG, IOC, FOK"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m5ordenesejecucion.application"]
        USE_CASE_CREAR["CrearOrdenUseCase"]
        USE_CASE_CANCEL["CancelarOrdenUseCase"]
        USE_CASE_EJECUTAR["ProcesarEjecucionUseCase"]
        USE_CASE_CONCILIAR["ConciliarOrdenesUseCase"]
        USE_CASE_SAGA["OrdenSagaOrchestrator\nCoordina M2 + M6 + Alpaca"]
        PORT_OUT_ORDEN["OrdenRepositoryPort"]
        PORT_OUT_EJEC["EjecucionRepositoryPort"]
        PORT_OUT_ALPACA["AlpacaOrderPort"]
        PORT_OUT_M2["FondosClientPort"]
        PORT_OUT_M6["PortafolioClientPort"]
        PORT_OUT_EVT["OutboxPort"]
        PORT_OUT_M3["CatalogoClientPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m5ordenesejecucion.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            ORDEN_CTRL["OrdenController\n@RestController\n/api/v1/orders/**"]
            ALPACA_WH["AlpacaWebhookController\n@RestController\n/api/v1/webhooks/alpaca"]
            MSG_CONS["OrdenMessageConsumer\n@RabbitListener"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_ORDEN["OrdenJpaRepository"]
            JPA_EJEC["EjecucionJpaRepository"]
            JPA_ADAP_ORDEN["JpaOrdenRepositoryAdapter"]
            JPA_ADAP_EJEC["JpaEjecucionRepositoryAdapter"]
            ALPACA_ADAP["AlpacaOrderAdapter\nWebClient + firma HMAC"]
            M2_CLIENT["FondosRestClient\nWebClient"]
            M6_CLIENT["PortafolioRestClient\nWebClient"]
            M3_CLIENT["CatalogoRestClient\nWebClient"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
            IDEMP_CFG["IdempotencyConfig"]
        end
    end

    ORDEN_CTRL --> USE_CASE_CREAR
    ORDEN_CTRL --> USE_CASE_CANCEL
    ALPACA_WH --> USE_CASE_EJECUTAR
    MSG_CONS --> USE_CASE_SAGA

    USE_CASE_CREAR --> PORT_OUT_ORDEN
    USE_CASE_CREAR --> PORT_OUT_M2
    USE_CASE_CREAR --> PORT_OUT_M6
    USE_CASE_CREAR --> PORT_OUT_M3
    USE_CASE_CREAR --> PORT_OUT_ALPACA
    USE_CASE_CREAR --> PORT_OUT_EVT
    USE_CASE_SAGA --> PORT_OUT_M2
    USE_CASE_SAGA --> PORT_OUT_M6
    USE_CASE_SAGA --> PORT_OUT_ALPACA
    USE_CASE_SAGA --> PORT_OUT_EVT

    JPA_ADAP_ORDEN -.->|implements| PORT_OUT_ORDEN
    JPA_ADAP_EJEC -.->|implements| PORT_OUT_EJEC
    ALPACA_ADAP -.->|implements| PORT_OUT_ALPACA
    M2_CLIENT -.->|implements| PORT_OUT_M2
    M6_CLIENT -.->|implements| PORT_OUT_M6
    M3_CLIENT -.->|implements| PORT_OUT_M3
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class ORDEN,EJECUCION,FILL,ESTADO_ORD,LADO,TIPO_ORD,TIF dom;
    class USE_CASE_CREAR,USE_CASE_CANCEL,USE_CASE_EJECUTAR,USE_CASE_CONCILIAR,USE_CASE_SAGA,PORT_OUT_ORDEN,PORT_OUT_EJEC,PORT_OUT_ALPACA,PORT_OUT_M2,PORT_OUT_M6,PORT_OUT_EVT,PORT_OUT_M3 app;
    class ORDEN_CTRL,ALPACA_WH,MSG_CONS,JPA_ORDEN,JPA_EJEC,JPA_ADAP_ORDEN,JPA_ADAP_EJEC,ALPACA_ADAP,M2_CLIENT,M6_CLIENT,M3_CLIENT,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG,IDEMP_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Orden {
        +Long id
        +Long userId
        +String symbol
        +LadoOrden side
        +TipoOrden type
        +BigDecimal qty
        +BigDecimal price
        +BigDecimal stopPrice
        +TimeInForce timeInForce
        +EstadoOrden estado
        +String alpacaId
        +String idempotencyKey UK
        +BigDecimal filledQty
        +BigDecimal avgFillPrice
        +Instant creadoEn
        +Instant actualizadoEn
        +boolean estaActiva()
        +void marcarEnviadaABroker(String alpacaId)
        +void actualizarFill(Fill)
        +void cancelar(String motivo)
        +void rechazar(String motivo)
    }

    class Ejecucion {
        +Long id
        +Long ordenId
        +String alpacaExecutionId
        +String symbol
        +LadoOrden side
        +BigDecimal qty
        +BigDecimal price
        +Instant timestamp
        +String liquidez
    }

    class Fill {
        +String executionId
        +BigDecimal price
        +BigDecimal qty
        +Instant timestamp
        +String venue
    }

    class OrdenRepositoryPort {
        <<interface>>
        +Optional~Orden~ findById(Long)
        +Optional~Orden~ findByIdempotencyKey(String)
        +Optional~Orden~ findByAlpacaId(String)
        +Page~Orden~ findByUserId(Long, Pageable)
        +List~Orden~ findActivasPorSymbol(String)
        +Orden save(Orden)
    }

    class AlpacaOrderPort {
        <<interface>>
        +String enviarOrden(OrdenRequest)
        +OrdenResponse obtenerOrden(String alpacaId)
        +void cancelarOrden(String alpacaId)
        +List~Fill~ obtenerFills(String alpacaId)
    }

    class FondosClientPort {
        <<interface>>
        +ReservaResponse reservar(ReservaRequest)
        +void confirmar(String reservationId, ConfirmRequest)
        +void liberar(String reservationId, ReleaseRequest)
    }

    class PortafolioClientPort {
        <<interface>>
        +ReservaPosicionResponse reservar(ReservaPosicionRequest)
        +void confirmar(String reservationId, Ejecucion)
        +void liberar(String reservationId, ReleaseRequest)
    }

    OrdenRepositoryPort <|.. JpaOrdenRepositoryAdapter : implements
    AlpacaOrderAdapter <|.. AlpacaOrderPort : implements
    FondosRestClient <|.. FondosClientPort : implements
    PortafolioRestClient <|.. PortafolioClientPort : implements
```

---

## Flujo Critico: Compra/Venta (Saga Core)

```mermaid
sequenceDiagram
    actor U as Usuario
    participant GW as Gateway
    participant M5 as M5 Ordenes
    participant M2 as M2 Fondos
    participant M6 as M6 Portafolio
    participant ALPACA as Alpaca Paper
    participant RMQ as RabbitMQ
    participant M8 as M8 Notificaciones

    U->>GW: POST /api/v1/orders {symbol, side, type, qty, price?, idempotencyKey}
    GW->>M5: Forward
    M5->>M5: Validar simbolo en M3 (cache local)
    M5->>M2: POST /funds/reservations {orderId, userId, estimatedAmount}
    M2-->>M5: 201 {reservationId}
    M5->>M6: POST /positions/reservations {orderId, userId, symbol, qty}
    M6-->>M5: 201 {reservationId}
    M5->>M5: Crear Order (estado RESERVED)
    M5->>ALPACA: POST /v2/orders {symbol, side, qty, type, time_in_force}
    ALPACA-->>M5: OrderResponse {alpaca_id, status}
    M5->>M5: Actualizar Order (estado SENT_TO_BROKER)
    
    par Webhook / Polling ejecucion
        ALPACA-->>M5: Webhook execution_report (fill/partial_fill/rejected)
        M5->>M5: Procesar ejecucion
    end
    
    alt Ejecucion exitosa (FILL)
        M5->>M2: POST /funds/reservations/{id}/confirm {executionId, amount}
        M5->>M6: POST /positions/updates {execution}
        M5->>M5: Order -> EXECUTED
        M5->>RMQ: Publicar OrdenEjecutada
    else Rechazada / Cancelada
        M5->>M2: POST /funds/reservations/{id}/release {reason}
        M5->>M6: POST /positions/reservations/{id}/release {reason}
        M5->>M5: Order -> REJECTED/CANCELLED
        M5->>RMQ: Publicar OrdenRechazada/OrdenCancelada
    end

    RMQ-->>M8: Consumir eventos orden
    M8->>RESEND: Enviar confirmacion email
    M8->>M8: Crear notificacion in-app

    M5-->>GW: 201 {orderId, status}
    GW-->>U: Response
```

---

## Esquema de Base de Datos (`ordenes_db`)

```mermaid
erDiagram
    ORDEN ||--o{ EJECUCION : genera

    ORDEN {
        bigint id PK
        bigint user_id
        varchar(20) symbol
        varchar(10) side
        varchar(20) type
        numeric(19,8) qty
        numeric(19,4) price
        numeric(19,4) stop_price
        varchar(20) time_in_force
        varchar(30) estado
        varchar(100) alpaca_id
        varchar(100) idempotency_key UK
        numeric(19,8) filled_qty
        numeric(19,4) avg_fill_price
        timestamp creado_en
        timestamp actualizado_en
    }

    EJECUCION {
        bigint id PK
        bigint orden_id FK
        varchar(100) alpaca_execution_id
        varchar(20) symbol
        varchar(10) side
        numeric(19,8) qty
        numeric(19,4) price
        timestamp timestamp
        varchar(50) liquidez
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/orders` | Crear orden (idempotencyKey obligatorio) |
| `GET` | `/orders/{orderId}` | Detalle orden + ejecuciones |
| `GET` | `/orders` | Listar ordenes usuario (filtros: status, symbol, date) |
| `POST` | `/orders/{orderId}/cancel` | Cancelar orden pendiente |
| `GET` | `/executions/{executionId}` | Detalle ejecucion |
| `GET` | `/orders/{orderId}/fills` | Fills (ejecuciones parciales) |
| `POST` | `/webhooks/alpaca` | Webhook Alpaca (firma HMAC verificada) |

---

## Eventos

### Publicados

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `OrdenCreada` | `m5.orden.creada` | `{orderId, userId, symbol, side, qty, type}` | M8 |
| `OrdenEjecutada` | `m5.orden.ejecutada` | `{orderId, executionId, fills[], totalAmount}` | M2, M6, M8, M10 |
| `OrdenCancelada` | `m5.orden.cancelada` | `{orderId, reason}` | M2, M6, M8 |
| `OrdenRechazada` | `m5.orden.rechazada` | `{orderId, reason, brokerError}` | M2, M6, M8 |

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `FondosConfirmados` | M2 | Continuar saga |
| `PosicionesActualizadas` | M6 | Confirmar saga |
| `SuscripcionActivada` | M10 | Habilitar trading premium |

---

## Estado Actual

- [ ] Entidades JPA (Orden, Ejecucion)
- [ ] Value Objects (Fill, OrdenRequest, OrdenResponse)
- [ ] AlpacaOrderAdapter con WebClient + HMAC signature
- [ ] OrdenSagaOrchestrator (state machine para saga)
- [ ] FondosRestClient / PortafolioRestClient con reintentos
- [ ] Webhook endpoint Alpaca con verificacion firma
- [ ] Consumidor RabbitMQ para eventos M2/M6
- [ ] Publicador Outbox para eventos propios
- [ ] Idempotencia en creacion de ordenes
- [ ] Scheduler conciliacion ordenes abiertas
- [ ] Tests unitarios (Mockito + MockWebServer)
- [ ] Tests integracion (Testcontainers + WireMock Alpaca)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Configuracion Clave

```yaml
spring:
  application:
    name: m5-ordenes-ejecucion
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:ordenes_db}

app:
  alpaca:
    api-key: ${ALPACA_API_KEY}
    api-secret: ${ALPACA_API_SECRET}
    base-url: ${ALPACA_BASE_URL:https://paper-api.alpaca.markets}
    webhook-secret: ${ALPACA_WEBHOOK_SECRET}
  saga:
    timeout-minutes: 5
    retry-attempts: 3
  idempotency:
    ttl-hours: 24
```

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M2 Cuentas y Fondos](M2-Cuentas-y-Fondos)
- [M6 Portafolio](M6-Portafolio)
- [M3 Catalogo de Mercados](M3-Catalogo-Mercados)
- [M4 Datos de Mercado](M4-Datos-Mercado)