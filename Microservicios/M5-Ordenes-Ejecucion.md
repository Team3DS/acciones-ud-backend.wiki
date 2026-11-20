# M5 - Ordenes y Ejecucion

> **Version**: 0.2 | **Actualizado**: 2026-11-19 | **Estado**: Alineado al SAD v0.2 | **Puerto**: 8085 | **BD**: `ordenes_db` | **SAD**: RF-13, RF-25, RF-26, RF-27, RF-29, RF-30, RF-32, RF-33, RF-34, RF-35, RF-36, RF-82

---

## Responsabilidad

Ciclo de vida completo de ordenes: creacion, validacion, envio a Alpaca Paper Trading, seguimiento de ejecucion (fills parciales, totales), conciliacion, coordinacion saga con M2 (fondos) y M6 (portafolio). Gestiona la configuracion de comisiones por mercado con vigencia y trazabilidad. M5 es propietario exclusivo de `ordenes_db` con tablas: `CONFIGURACION_COMISION`, `ORDEN`, `HISTORIAL_ESTADO_ORDEN`, `EJECUCION_ORDEN`, `CONFIRMACION_EJECUCION`, `OUTBOX_EVENTO`. Trazabilidad: M5 · RF-13, RF-25, RF-26, RF-27, RF-29, RF-30, RF-32, RF-33, RF-34, RF-35, RF-36, RF-39, RF-64, RF-65, RF-66, RF-68, RF-82, RNF-13, RNF-16.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m5ordenesejecucion.domain"]
        ORDEN["Orden (Entity)\n@Table(orden)\n- id, usuarioId, accionId, ticker, tipoOrden, ladoOrden, vigenciaOrden, estadoOrden, configuracionComisionId, cantidad, precioLimite, precioActivacion, precioEstimado, requiereEncolamiento, confirmadoEncolamientoEn, clientOrderId, brokerOrderId, reservaFondosId, reservaPosicionId, expiraEn, version, creadaEn, actualizadaEn"]
        EJECUCION["EjecucionOrden (Entity)\n@Table(ejecucion_orden)\n- id, ordenId, brokerExecutionId, cantidad, precioEjecucion, comision, ejecutadaEn, registradaEn"]
        HISTORIAL["HistorialEstadoOrden (Entity)\n@Table(historial_estado_orden)\n- id, ordenId, estadoOrden, tipoActor, actorUsuarioId, causa, ocurridoEn"]
        CONFIRMACION["ConfirmacionEjecucion (Entity)\n@Table(confirmacion_ejecucion)\n- ejecucionOrdenId, servicioParticipante, precioPromedioCosto, confirmadaEn"]
        ESTADO_ORD["EstadoOrden (Enum)\nPENDIENTE, ENVIADA, FIRMADA_COMISIONISTA, EN_EJECUCION, PARCIALMENTE_EJECUTADA, EJECUTADA, CANCELADA, RECHAZADA, EXPIRADA, EN_REVISION, FALLIDA, DETENIDA"]
        LADO["LadoOrden (Enum)\nCOMPRA, VENTA"]
        TIPO_ORD["TipoOrden (Enum)\nMARKET, LIMIT, STOP_LOSS, TAKE_PROFIT"]
        VIGENCIA["VigenciaOrden (Enum)\nDIA, HASTA_CANCELACION"]
        TIPO_ACTOR["TipoActor (Enum)\nUSUARIO, ADMINISTRADOR, SISTEMA, BROKER"]
        SERV_PART["ServicioParticipante (Enum)\nFONDOS, PORTAFOLIO"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m5ordenesejecucion.application"]
        USE_CASE_CREAR["CrearOrdenUseCase"]
        USE_CASE_CANCEL["CancelarOrdenUseCase"]
        USE_CASE_EJECUTAR["ProcesarEjecucionUseCase"]
        USE_CASE_CONCILIAR["ConciliarOrdenesUseCase"]
        USE_CASE_SAGA["OrdenSagaOrchestrator\nCoordina M2 + M6 + Alpaca"]
        USE_CASE_COMISION["ConfigurarComisionUseCase"]
        PORT_OUT_ORDEN["OrdenRepositoryPort"]
        PORT_OUT_EJEC["EjecucionRepositoryPort"]
        PORT_OUT_HIST["HistorialRepositoryPort"]
        PORT_OUT_CONF["ConfirmacionRepositoryPort"]
        PORT_OUT_ALPACA["AlpacaOrderPort"]
        PORT_OUT_M2["FondosClientPort"]
        PORT_OUT_M6["PortafolioClientPort"]
        PORT_OUT_EVT["OutboxPort"]
        PORT_OUT_M3["CatalogoClientPort"]
        PORT_OUT_M4["HorarioClientPort"]
        PORT_OUT_M1["IdentidadClientPort"]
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
            JPA_HIST["HistorialJpaRepository"]
            JPA_CONF["ConfirmacionJpaRepository"]
            JPA_ADAP_ORDEN["JpaOrdenRepositoryAdapter"]
            JPA_ADAP_EJEC["JpaEjecucionRepositoryAdapter"]
            JPA_ADAP_HIST["JpaHistorialRepositoryAdapter"]
            JPA_ADAP_CONF["JpaConfirmacionRepositoryAdapter"]
            ALPACA_ADAP["AlpacaOrderAdapter\nWebClient + firma HMAC"]
            M2_CLIENT["FondosRestClient\nWebClient"]
            M6_CLIENT["PortafolioRestClient\nWebClient"]
            M3_CLIENT["CatalogoRestClient\nWebClient"]
            M4_CLIENT["HorarioRestClient\nWebClient"]
            M1_CLIENT["IdentidadRestClient\nWebClient"]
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
    USE_CASE_CREAR --> PORT_OUT_M4
    USE_CASE_CREAR --> PORT_OUT_M1
    USE_CASE_CREAR --> PORT_OUT_ALPACA
    USE_CASE_CREAR --> PORT_OUT_EVT
    USE_CASE_SAGA --> PORT_OUT_M2
    USE_CASE_SAGA --> PORT_OUT_M6
    USE_CASE_SAGA --> PORT_OUT_ALPACA
    USE_CASE_SAGA --> PORT_OUT_EVT
    USE_CASE_COMISION --> PORT_OUT_CONF

    JPA_ADAP_ORDEN -.->|implements| PORT_OUT_ORDEN
    JPA_ADAP_EJEC -.->|implements| PORT_OUT_EJEC
    JPA_ADAP_HIST -.->|implements| PORT_OUT_HIST
    JPA_ADAP_CONF -.->|implements| PORT_OUT_CONF
    ALPACA_ADAP -.->|implements| PORT_OUT_ALPACA
    M2_CLIENT -.->|implements| PORT_OUT_M2
    M6_CLIENT -.->|implements| PORT_OUT_M6
    M3_CLIENT -.->|implements| PORT_OUT_M3
    M4_CLIENT -.->|implements| PORT_OUT_M4
    M1_CLIENT -.->|implements| PORT_OUT_M1
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class ORDEN,EJECUCION,HISTORIAL,CONFIRMACION,ESTADO_ORD,LADO,TIPO_ORD,VIGENCIA,TIPO_ACTOR,SERV_PART dom;
    class USE_CASE_CREAR,USE_CASE_CANCEL,USE_CASE_EJECUTAR,USE_CASE_CONCILIAR,USE_CASE_SAGA,USE_CASE_COMISION,PORT_OUT_ORDEN,PORT_OUT_EJEC,PORT_OUT_HIST,PORT_OUT_CONF,PORT_OUT_ALPACA,PORT_OUT_M2,PORT_OUT_M6,PORT_OUT_EVT,PORT_OUT_M3,PORT_OUT_M4,PORT_OUT_M1 app;
    class ORDEN_CTRL,ALPACA_WH,MSG_CONS,JPA_ORDEN,JPA_EJEC,JPA_HIST,JPA_CONF,JPA_ADAP_ORDEN,JPA_ADAP_EJEC,JPA_ADAP_HIST,JPA_ADAP_CONF,ALPACA_ADAP,M2_CLIENT,M6_CLIENT,M3_CLIENT,M4_CLIENT,M1_CLIENT,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG,IDEMP_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Orden {
        +Long id
        +Long usuarioId
        +Long accionId
        +String ticker
        +TipoOrden tipoOrden
        +LadoOrden ladoOrden
        +VigenciaOrden vigenciaOrden
        +EstadoOrden estadoOrden
        +Long configuracionComisionId
        +Integer cantidad
        +BigDecimal precioLimite
        +BigDecimal precioActivacion
        +BigDecimal precioEstimado
        +Boolean requiereEncolamiento
        +Instant confirmadoEncolamientoEn
        +UUID clientOrderId
        +String brokerOrderId
        +Long reservaFondosId
        +Long reservaPosicionId
        +Instant expiraEn
        +Long version
        +Instant creadaEn
        +Instant actualizadaEn
        +void registrarEstado(EstadoOrden, String)
        +Integer cantidadEjecutada(List~EjecucionOrden~)
    }

    class EjecucionOrden {
        +Long id
        +Long ordenId
        +String brokerExecutionId
        +Integer cantidad
        +BigDecimal precioEjecucion
        +BigDecimal comision
        +Instant ejecutadaEn
        +Instant registradaEn
        +BigDecimal importe()
        +BigDecimal neto(LadoOrden)
    }

    class HistorialEstadoOrden {
        +Long id
        +Long ordenId
        +EstadoOrden estadoOrden
        +TipoActor tipoActor
        +Long actorUsuarioId
        +String causa
        +Instant ocurridoEn
    }

    class ConfirmacionEjecucion {
        +Long ejecucionOrdenId
        +ServicioParticipante servicioParticipante
        +BigDecimal precioPromedioCosto
        +Instant confirmadaEn
    }

    class OrdenRepositoryPort {
        <<interface>>
        +Optional~Orden~ findById(Long)
        +Optional~Orden~ findByClientOrderId(UUID)
        +Optional~Orden~ findByBrokerOrderId(String)
        +Page~Orden~ findByUsuarioId(Long, Pageable)
        +List~Orden~ findActivasPorTicker(String)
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

    U->>GW: POST /api/v1/orders {ticker, ladoOrden, tipoOrden, cantidad, precioLimite?, precioActivacion?, vigenciaOrden, idempotencyKey}
    GW->>M5: Forward
    M5->>M5: Validar simbolo en M3 (cache local)
    M5->>M4: Consultar si mercado abierto
    alt Mercado abierto
        M5->>M2: POST /funds/reservations {orderId, userId, estimatedAmount} (COMPRA)
        M5->>M6: POST /positions/reservations {orderId, userId, symbol, qty} (VENTA)
        M2-->>M5: 201 {reservationId}
        M6-->>M5: 201 {reservationId}
        M5->>M5: Crear Order (estado PENDIENTE -> ENVIADA)
        M5->>ALPACA: POST /v2/orders {symbol, side, qty, type, time_in_force, client_order_id}
        ALPACA-->>M5: OrderResponse {alpaca_id, status}
        M5->>M5: Actualizar Order (estado ENVIADA, brokerOrderId)
    else Mercado cerrado
        M5->>M5: Guardar requiereEncolamiento=true
        M5->>U: Solicitar confirmacion explicita encolamiento
        U->>M5: Confirmar encolamiento
        M5->>M5: Guardar confirmadoEncolamientoEn
        M5->>RMQ: Programar envio en siguiente apertura
    end

    par Webhook / Polling ejecucion
        ALPACA-->>M5: Webhook execution_report (fill/partial_fill/rejected)
        M5->>M5: Procesar ejecucion
    end

    alt Ejecucion exitosa (FILL)
        M5->>M5: Insertar EJECUCION_ORDEN + OUTBOX_EVENTO (OrdenEjecutada) en misma transaccion
        M5->>M2: POST /funds/reservations/{id}/confirm {executionId, amount}
        M5->>M6: POST /positions/updates {execution}
        M5->>M5: Order -> EJECUTADA / PARCIALMENTE_EJECUTADA
        M5->>RMQ: Publicar OrdenEjecutada
    else Rechazada / Cancelada
        M5->>M2: POST /funds/reservations/{id}/release {reason}
        M5->>M6: POST /positions/reservations/{id}/release {reason}
        M5->>M5: Order -> RECHAZADA / CANCELADA
        M5->>RMQ: Publicar OrdenRechazada / OrdenCancelada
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
    CONFIGURACION_COMISION ||--o{ ORDEN : aplica
    ORDEN ||--o{ HISTORIAL_ESTADO_ORDEN : genera
    ORDEN ||--o{ EJECUCION_ORDEN : genera
    EJECUCION_ORDEN ||--o{ CONFIRMACION_EJECUCION : confirma
```

### CONFIGURACION_COMISION

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| mercado_codigo | VARCHAR(30) | NOT NULL, sin FK (contrato con M3) |
| porcentaje | NUMERIC(7,4) | CHECK >= 0 AND <= 100, inmutable |
| vigente_desde | TIMESTAMPTZ | NOT NULL, inmutable |
| vigente_hasta | TIMESTAMPTZ | Opcional, solo actualizable para cerrar vigencia |
| motivo | VARCHAR(500) | NOT NULL |
| creado_por_usuario_id | BIGINT | Opcional, sin FK (contrato con M1) |
| creado_en | TIMESTAMPTZ | NOT NULL |

Exclusión: `EXCLUDE USING gist (mercado_codigo WITH =, tstzrange(vigente_desde, vigente_hasta) WITH &&)` — sin solapamientos por mercado.

### ORDEN

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| usuario_id | BIGINT | NOT NULL, sin FK (contrato con M1) |
| accion_id | BIGINT | NOT NULL, sin FK (contrato con M3) |
| ticker | VARCHAR(10) | NOT NULL |
| tipo_orden | VARCHAR(30) | CHECK IN ('MARKET','LIMIT','STOP_LOSS','TAKE_PROFIT') |
| lado_orden | VARCHAR(30) | CHECK IN ('COMPRA','VENTA') |
| vigencia_orden | VARCHAR(30) | CHECK IN ('DIA','HASTA_CANCELACION') |
| estado_orden | VARCHAR(30) | CHECK IN ('PENDIENTE','ENVIADA','FIRMADA_COMISIONISTA','EN_EJECUCION','PARCIALMENTE_EJECUTADA','EJECUTADA','CANCELADA','RECHAZADA','EXPIRADA','EN_REVISION','FALLIDA','DETENIDA') |
| configuracion_comision_id | BIGINT | FK -> CONFIGURACION_COMISION.id |
| cantidad | INTEGER | CHECK >= 1 |
| precio_limite | NUMERIC(18,4) | Opcional, CHECK > 0 |
| precio_activacion | NUMERIC(18,4) | Opcional, CHECK > 0 |
| precio_estimado | NUMERIC(18,4) | NOT NULL, CHECK > 0 |
| requiere_encolamiento | BOOLEAN | NOT NULL |
| confirmado_encolamiento_en | TIMESTAMPTZ | Opcional |
| client_order_id | UUID | UK |
| broker_order_id | VARCHAR(64) | UK, opcional |
| reserva_fondos_id | BIGINT | UK, opcional, sin FK (contrato con M2) |
| reserva_posicion_id | BIGINT | UK, opcional, sin FK (contrato con M6) |
| expira_en | TIMESTAMPTZ | Opcional (solo si vigencia=DIA) |
| version | BIGINT | @Version |
| creada_en | TIMESTAMPTZ | NOT NULL |
| actualizada_en | TIMESTAMPTZ | NOT NULL |

Checks compuestos: precios segun tipo_orden; reserva segun lado_orden; reserva obligatoria para envio (broker_order_id not null -> reserva correspondiente not null).

### HISTORIAL_ESTADO_ORDEN

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| orden_id | BIGINT | FK -> ORDEN.id |
| estado_orden | VARCHAR(30) | CHECK mismos valores que ORDEN.estado_orden |
| tipo_actor | VARCHAR(30) | CHECK IN ('USUARIO','ADMINISTRADOR','SISTEMA','BROKER') |
| actor_usuario_id | BIGINT | Opcional, sin FK (contrato con M1) |
| causa | VARCHAR(500) | NOT NULL |
| ocurrido_en | TIMESTAMPTZ | NOT NULL |

### EJECUCION_ORDEN

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| orden_id | BIGINT | FK -> ORDEN.id |
| broker_execution_id | VARCHAR(64) | UK |
| cantidad | INTEGER | CHECK > 0 |
| precio_ejecucion | NUMERIC(18,4) | CHECK > 0 |
| comision | NUMERIC(18,2) | CHECK >= 0 |
| ejecutada_en | TIMESTAMPTZ | NOT NULL |
| registrada_en | TIMESTAMPTZ | NOT NULL |

### CONFIRMACION_EJECUCION

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| ejecucion_orden_id | BIGINT | PK, FK -> EJECUCION_ORDEN.id |
| servicio_participante | VARCHAR(30) | PK, CHECK IN ('FONDOS','PORTAFOLIO') |
| precio_promedio_costo | NUMERIC(18,4) | Opcional, obligatorio y > 0 si PORTAFOLIO, nulo si FONDOS |
| confirmada_en | TIMESTAMPTZ | NOT NULL |

### OUTBOX_EVENTO

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | UUID | PK |
| tipo_agregado | VARCHAR(50) | NOT NULL |
| agregado_id | VARCHAR(64) | NOT NULL |
| tipo_evento | VARCHAR(100) | NOT NULL |
| carga | JSONB | NOT NULL |
| creado_en | TIMESTAMPTZ | NOT NULL |
| publicado_en | TIMESTAMPTZ | Opcional |
| intentos | INTEGER | >= 0 |
| ultimo_error | VARCHAR(500) | Opcional |

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/orders` | Crear orden (idempotencyKey obligatorio) |
| `GET` | `/orders/{orderId}` | Detalle orden + ejecuciones |
| `GET` | `/orders` | Listar ordenes usuario (filtros: status, symbol, date) |
| `POST` | `/orders/{orderId}/cancel` | Cancelar orden pendiente (estado PENDIENTE local) |
| `GET` | `/executions/{executionId}` | Detalle ejecucion |
| `GET` | `/orders/{orderId}/fills` | Fills (ejecuciones parciales) |
| `POST` | `/webhooks/alpaca` | Webhook Alpaca (firma HMAC verificada) |
| `GET` | `/executions/summary` | Resumen ejecuciones por usuario/periodo (para M8 reportes) |
| `POST` | `/commissions` | Configurar comision por mercado (admin) |
| `GET` | `/commissions` | Listar configuraciones vigentes |

---

## Eventos

### Publicados

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `OrdenCreada` | `m5.orden.creada` | `{eventId, orderId, userId, symbol, side, qty, type}` | M8 |
| `OrdenEjecutada` | `m5.orden.ejecutada` | `{eventId, executionId, orderId, userId, symbol, side, quantity, price, commission, executedAt}` | M2, M6, M8, M10 |
| `OrdenCancelada` | `m5.orden.cancelada` | `{eventId, orderId, reason}` | M2, M6, M8 |
| `OrdenRechazada` | `m5.orden.rechazada` | `{eventId, orderId, reason, brokerError}` | M2, M6, M8 |

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `EjecucionAplicada` | M2 | Confirmar procesamiento fondos (servicio FONDOS) |
| `EjecucionAplicada` | M6 | Confirmar procesamiento portafolio (servicio PORTAFOLIO) |
| `SuscripcionActivada` | M10 | Habilitar trading premium |

---

## Estado Actual

- [ ] Entidades JPA (Orden, EjecucionOrden, HistorialEstadoOrden, ConfirmacionEjecucion, ConfiguracionComision)
- [ ] Value Objects (Fill, OrdenRequest, OrdenResponse, ReservaRequest, ConfirmRequest, ReleaseRequest)
- [ ] AlpacaOrderAdapter con WebClient + HMAC signature
- [ ] OrdenSagaOrchestrator (state machine para saga)
- [ ] FondosRestClient / PortafolioRestClient / CatalogoRestClient / HorarioRestClient / IdentidadRestClient con reintentos
- [ ] Webhook endpoint Alpaca con verificacion firma
- [ ] Consumidor RabbitMQ para eventos M2/M6/M10
- [ ] Publicador Outbox para eventos propios
- [ ] Idempotencia en creacion de ordenes (client_order_id, idempotencyKey)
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
- [M1 Identidad y Accesos](M1-Identidad-y-Accesos)
- [M10 Suscripciones y Pagos](M10-Suscripciones-y-Pagos)