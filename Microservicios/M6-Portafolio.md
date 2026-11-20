# M6 - Portafolio

> **Version**: 0.2 | **Actualizado**: 2026-11-19 | **Estado**: Alineado al SAD v0.2 | **Puerto**: 8086 | **BD**: `portafolio_db`

---

## Responsabilidad

Gestión de posiciones, reservas de acciones para venta, costo promedio y valoración del portafolio. Propiedad exclusiva de `portafolio_db`. Reserva de acciones antes del envío de orden de venta, aplicación idempotente de fills, costo promedio ponderado por compra, valoración con cotizaciones de M4. Coordina con M5 vía contratos REST y eventos RabbitMQ.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m6portafolio.domain"]
        POSICION["Posicion (Entity)\n@Table(posicion)\n- id, userId, symbol, cantidad, costoPromedio, valorActual, pnlNoRealizado, pnlRealizado"]
        RESERVA_POS["ReservaPosicion (Entity)\n@Table(reserva_posicion)\n- id, posicionId, orderId, cantidad, estado, creadoEn, confirmadoEn, liberadoEn"]
        MOV_POS["MovimientoPosicion (Entity)\n@Table(movimiento_posicion)\n- id, posicionId, tipo, cantidad, precio, executionId, timestamp"]
        TIPO_MOV_POS["TipoMovimientoPosicion (Enum)\nCOMPRA, VENTA, RESERVA, LIBERACION, AJUSTE"]
        ESTADO_RES_POS["EstadoReservaPosicion (Enum)\nPENDING, CONFIRMED, RELEASED"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m6portafolio.application"]
        USE_CASE_RES["ReservarPosicionUseCase"]
        USE_CASE_CONF["ConfirmarPosicionUseCase"]
        USE_CASE_LIB["LiberarPosicionUseCase"]
        USE_CASE_ACT["ActualizarPosicionUseCase"]
        USE_CASE_VAL["ValorarPortafolioUseCase"]
        USE_CASE_PERF["CalcularRendimientoUseCase"]
        PORT_OUT_POS["PosicionRepositoryPort"]
        PORT_OUT_RES["ReservaPosicionRepositoryPort"]
        PORT_OUT_MOV["MovimientoPosicionRepositoryPort"]
        PORT_OUT_M4["DatosMercadoClientPort"]
        PORT_OUT_EVT["OutboxPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m6portafolio.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            PORT_CTRL["PortafolioController\n@RestController\n/api/v1/portfolio/**"]
            POS_CTRL["PosicionController\n@RestController\n/api/v1/positions/**"]
            MSG_CONS["PortafolioMessageConsumer\n@RabbitListener"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_POS["PosicionJpaRepository"]
            JPA_RES["ReservaPosicionJpaRepository"]
            JPA_MOV["MovimientoPosicionJpaRepository"]
            JPA_ADAP_POS["JpaPosicionRepositoryAdapter"]
            JPA_ADAP_RES["JpaReservaPosicionRepositoryAdapter"]
            JPA_ADAP_MOV["JpaMovimientoPosicionRepositoryAdapter"]
            M4_CLIENT["DatosMercadoRestClient\nWebClient"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
        end
    end

    PORT_CTRL --> USE_CASE_VAL
    PORT_CTRL --> USE_CASE_PERF
    POS_CTRL --> USE_CASE_RES
    POS_CTRL --> USE_CASE_CONF
    POS_CTRL --> USE_CASE_LIB
    MSG_CONS --> USE_CASE_CONF
    MSG_CONS --> USE_CASE_LIB

    USE_CASE_RES --> PORT_OUT_POS
    USE_CASE_RES --> PORT_OUT_RES
    USE_CASE_RES --> PORT_OUT_EVT
    USE_CASE_CONF --> PORT_OUT_POS
    USE_CASE_CONF --> PORT_OUT_RES
    USE_CASE_CONF --> PORT_OUT_MOV
    USE_CASE_CONF --> PORT_OUT_EVT
    USE_CASE_LIB --> PORT_OUT_RES
    USE_CASE_LIB --> PORT_OUT_EVT
    USE_CASE_ACT --> PORT_OUT_POS
    USE_CASE_ACT --> PORT_OUT_MOV
    USE_CASE_ACT --> PORT_OUT_M4
    USE_CASE_VAL --> PORT_OUT_POS
    USE_CASE_VAL --> PORT_OUT_M4
    USE_CASE_PERF --> PORT_OUT_POS
    USE_CASE_PERF --> PORT_OUT_MOV

    JPA_ADAP_POS -.->|implements| PORT_OUT_POS
    JPA_ADAP_RES -.->|implements| PORT_OUT_RES
    JPA_ADAP_MOV -.->|implements| PORT_OUT_MOV
    M4_CLIENT -.->|implements| PORT_OUT_M4
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class POSICION,RESERVA_POS,MOV_POS,TIPO_MOV_POS,ESTADO_RES_POS dom;
    class USE_CASE_RES,USE_CASE_CONF,USE_CASE_LIB,USE_CASE_ACT,USE_CASE_VAL,USE_CASE_PERF,PORT_OUT_POS,PORT_OUT_RES,PORT_OUT_MOV,PORT_OUT_M4,PORT_OUT_EVT app;
    class PORT_CTRL,POS_CTRL,MSG_CONS,JPA_POS,JPA_RES,JPA_MOV,JPA_ADAP_POS,JPA_ADAP_RES,JPA_ADAP_MOV,M4_CLIENT,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Posicion {
        +Long id
        +Long userId
        +String symbol
        +BigDecimal cantidad
        +BigDecimal costoPromedio
        +BigDecimal valorActual
        +BigDecimal pnlNoRealizado
        +BigDecimal pnlRealizado
        +Instant actualizadoEn
        +void comprar(BigDecimal qty, BigDecimal price)
        +void vender(BigDecimal qty, BigDecimal price)
        +void actualizarValor(BigDecimal precioActual)
        +BigDecimal calcularPnLNoRealizado()
    }

    class ReservaPosicion {
        +Long id
        +Long posicionId
        +String orderId
        +BigDecimal cantidad
        +EstadoReservaPosicion estado
        +Instant creadoEn
        +Instant confirmadoEn
        +Instant liberadoEn
        +void confirmar()
        +void liberar(String motivo)
    }

    class MovimientoPosicion {
        +Long id
        +Long posicionId
        +TipoMovimientoPosicion tipo
        +BigDecimal cantidad
        +BigDecimal precio
        +String executionId
        +Instant timestamp
    }

    class PosicionRepositoryPort {
        <<interface>>
        +Optional~Posicion~ findByUserIdAndSymbol(Long, String)
        +List~Posicion~ findByUserId(Long)
        +Optional~Posicion~ findById(Long)
        +Posicion save(Posicion)
    }

    class ReservaPosicionRepositoryPort {
        <<interface>>
        +Optional~ReservaPosicion~ findById(Long)
        +Optional~ReservaPosicion~ findByOrderId(String)
        +ReservaPosicion save(ReservaPosicion)
    }

    class DatosMercadoClientPort {
        <<interface>>
        +Cotizacion obtenerCotizacion(String symbol)
        +List~Cotizacion~ obtenerCotizaciones(List~String~ symbols)
    }

    Posicion "1" --> "0..*" ReservaPosicion : reservas
    Posicion "1" --> "0..*" MovimientoPosicion : movimientos
    PosicionRepositoryPort <|.. JpaPosicionRepositoryAdapter : implements
    ReservaPosicionRepositoryPort <|.. JpaReservaPosicionRepositoryAdapter : implements
    DatosMercadoRestClient <|.. DatosMercadoClientPort : implements
```

---

## Esquema de Base de Datos (`portafolio_db`)

```mermaid
erDiagram
    POSICION ||--o{ RESERVA_POSICION : reservas
    POSICION ||--o{ EJECUCION_APLICADA : ejecuciones

    POSICION {
        bigint id PK
        bigint usuario_id
        bigint accion_id
        varchar(10) ticker
        integer cantidad
        integer cantidad_comprometida
        numeric(18,4) precio_promedio_compra
        timestamptz abierta_en
        timestamptz actualizada_en
        bigint version
    }

    RESERVA_POSICION {
        bigint id PK
        bigint posicion_id FK
        bigint orden_id UK
        varchar(30) estado_reserva
        integer cantidad_reservada
        integer cantidad_consumida
        integer cantidad_liberada
        uuid clave_idempotencia UK
        timestamptz creada_en
        timestamptz liberada_en
        varchar(255) motivo_liberacion
    }

    EJECUCION_APLICADA {
        bigint id PK
        bigint posicion_id FK
        bigint ejecucion_orden_id UK
        bigint orden_id
        varchar(30) lado_orden
        integer cantidad
        numeric(18,4) precio_ejecucion
        numeric(18,4) precio_promedio_costo
        uuid clave_idempotencia UK
        timestamptz ejecutada_en
        timestamptz aplicada_en
    }

    OUTBOX_EVENTO {
        uuid id PK
        varchar(50) tipo_agregado
        varchar(64) agregado_id
        varchar(100) tipo_evento
        jsonb carga
        timestamptz creado_en
        timestamptz publicado_en
        integer intentos
    }

    INBOX_EVENTO {
        uuid evento_id PK
        varchar(30) servicio_origen
        varchar(100) tipo_evento
        timestamptz recibido_en
        timestamptz procesado_en
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/portfolio/{userId}` | Portafolio completo (posiciones + valoracion total) |
| `GET` | `/positions/{userId}` | Lista posiciones (solo simbolos con qty > 0) |
| `GET` | `/positions/{userId}/{symbol}` | Detalle posicion (qty, avgCost, currentPrice, P&L) |
| `POST` | `/positions/reservations` | Reservar acciones para venta (M5) |
| `POST` | `/positions/reservations/{id}/release` | Liberar reserva (M5) |
| `POST` | `/positions/updates` | Actualizar tras ejecucion (M5) |
| `GET` | `/portfolio/{userId}/performance` | Rendimiento historico (TWR, MWR) |

---

## Eventos

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Actualizar posiciones (BUY: +qty, SELL: -qty) |
| `PosicionesReservadas` | M5 (cmd) | Bloquear qty para venta |

---

## Valoracion (Mark-to-Market)

```mermaid
flowchart LR
    SCHED["Scheduler\n@Scheduled(fixedRate=30s)"]
    POS_REPO["PosicionRepository\nfindAllWithQtyGT0()"]
    M4_CLIENT["M4 DatosMercadoClient\nobtenerCotizaciones(symbols)"]
    POS_SVC["PosicionService\nactualizarValor(cotizacion)"]
    OUTBOX["OutboxPublisher\nPosicionValorada"]

    SCHED --> POS_REPO
    POS_REPO --> M4_CLIENT
    M4_CLIENT --> POS_SVC
    POS_SVC --> OUTBOX

    classDef sched fill:#fef3c7,stroke:#f59e0b;
    classDef repo fill:#e8f1ff,stroke:#365f91;
    classDef cli fill:#ecfdf5,stroke:#10b981;
    classDef svc fill:#fff3d6,stroke:#b58b27;
    classDef evt fill:#fecaca,stroke:#ef4444;

    class SCHED sched;
    class POS_REPO repo;
    class M4_CLIENT cli;
    class POS_SVC svc;
    class OUTBOX evt;
```

---

## Estado Actual

- [ ] Entidades JPA (Posicion, ReservaPosicion, MovimientoPosicion)
- [ ] Repositories Spring Data
- [ ] Puertos (Interfaces) en application
- [ ] Casos de uso (Reservar, Confirmar, Liberar, Actualizar, Valorar, Rendimiento)
- [ ] DatosMercadoRestClient con WebClient + cache local
- [ ] Scheduler valoracion periodica (cada 30s en mercado abierto)
- [ ] Consumidor RabbitMQ para eventos M5
- [ ] Publicador Outbox para eventos propios
- [ ] Calculo P&L (TWR, MWR)
- [ ] Tests unitarios (Mockito)
- [ ] Tests integracion (Testcontainers)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Configuracion Clave

```yaml
spring:
  application:
    name: m6-portafolio
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:portafolio_db}

app:
  valoracion:
    scheduler-enabled: true
    interval-seconds: 30
    solo-mercado-abierto: true
  m4-client:
    base-url: http://m4-datos-mercado:8084
    timeout-seconds: 5
```

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)
- [M4 Datos de Mercado](M4-Datos-Mercado)