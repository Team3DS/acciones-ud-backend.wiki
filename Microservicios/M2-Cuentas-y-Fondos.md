# M2 - Cuentas y Fondos

> **Version**: 1.0 | **Actualizado**: 2026-11-11 | **Estado**: Implementado (PR #16) | **Puerto**: 8082 | **BD**: `fondos_db`

---

## Responsabilidad

M2 es el libro de dinero de la plataforma. Mantiene una cuenta por usuario con tres saldos coherentes en todo momento:

```
saldo_contable = saldo_disponible + saldo_reservado
```

Responsabilidades principales:

- Registrar depositos y retiros con idempotencia estricta.
- Reservar efectivo para las ordenes de M5 y confirmar la ejecucion de forma total o parcial.
- Liberar reservas por cancelacion, rechazo o expiracion automatica.
- Exponer el historial de movimientos con filtros y paginacion.
- Publicar eventos de dominio mediante un outbox transaccional.
- Consumir eventos de M5 y M10 con deduplicacion por `eventId`, reintentos y cola de mensajes muertos.

La invariante de saldos tambien esta protegida en la base de datos con el chequeo `ck_cuenta_saldos_coherentes`.

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m2cuentasfondos.domain"]
        CUENTA["Cuenta\n@Table(cuenta)\n- id, userId, saldoContable\n- saldoDisponible, saldoReservado, estado"]
        MOVIMIENTO["Movimiento\n@Table(movimiento)\n- id, cuentaId, tipo, monto\n- saldoPosterior, referencia, idempotencyKey"]
        RESERVA["Reserva\n@Table(reserva)\n- id, cuentaId, orderId, monto, estado\n- executionId, motivoLiberacion"]
        OUTBOX["OutboxEvento\n@Table(outbox_evento)\n- id, eventType, payload, publicado\n- reintentos, ultimoError"]
        PROCESADO["EventoProcesado\n@Table(evento_procesado)\n- eventId, eventType, procesadoEn"]
        ENUMS["EstadoCuenta / EstadoReserva\nTipoMovimiento"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m2cuentasfondos.application"]
        UC_DINERO["RegistrarDepositoUseCase\nSolicitarRetiroUseCase\nReservarFondosUseCase\nConfirmarReservaUseCase\nLiberarReservaUseCase\nAcreditarVentaUseCase"]
        UC_CONSULTA["ConsultarSaldoUseCase\nListarMovimientosUseCase\nConsultarReservaUseCase"]
        UC_MANTENIMIENTO["ExpirarReservasUseCase"]
        SERVICIOS["LibroMovimientos\nProcesarEventoEntranteService"]
        PORTS["CuentaRepositoryPort\nMovimientoRepositoryPort\nReservaRepositoryPort\nOutboxPort\nOutboxEventoRepositoryPort\nEventoProcesadoPort"]
    end

    subgraph INFRA_IN["INFRASTRUCTURE - Adaptadores de entrada"]
        CTRL_CUENTAS["CuentasController\n/api/v1/accounts/**"]
        CTRL_FONDOS["FondosController\n/api/v1/funds/**"]
        CTRL_RESERVAS["ReservasController\n/api/v1/funds/reservations/**"]
        CONSUMER["FondosMessageConsumer\n@RabbitListener"]
        RELAY["OutboxRelay\n@Scheduled"]
        EXPIRADOR["ExpiracionReservasScheduler\n@Scheduled"]
    end

    subgraph INFRA_OUT["INFRASTRUCTURE - Adaptadores de salida"]
        JPA["JpaCuentaRepositoryAdapter\nJpaMovimientoRepositoryAdapter\nJpaReservaRepositoryAdapter\nJpaOutboxEventoRepositoryAdapter\nJpaEventoProcesadoRepositoryAdapter"]
        PUBLISHER["OutboxPublisher"]
    end

    subgraph CONFIG["Configuracion y seguridad"]
        SEC["SecurityConfig / JwtAuthenticationFilter\nJwtTokenValidator / ProblemDetailsFactory"]
        RABBIT["RabbitConfig / DeclaracionExchangeRabbit"]
        OPENAPI["OpenApiConfig"]
        FILTROS["CorrelationIdFilter\nClockConfig / WebConfig"]
    end

    CTRL_CUENTAS --> UC_CONSULTA
    CTRL_FONDOS --> UC_DINERO
    CTRL_RESERVAS --> UC_DINERO
    CTRL_RESERVAS --> UC_CONSULTA
    CONSUMER --> SERVICIOS
    SERVICIOS --> UC_DINERO
    RELAY --> PUBLISHER
    EXPIRADOR --> UC_MANTENIMIENTO
    UC_MANTENIMIENTO --> PORTS

    UC_DINERO --> PORTS
    UC_CONSULTA --> PORTS
    SERVICIOS --> PORTS
    PUBLISHER --> PORTS

    PORTS -.->|implementadas por| JPA
    PORTS -.->|implementadas por| PUBLISHER
    SEC -.->|protege| INFRA_IN
    RABBIT -.->|configura| CONSUMER
    OPENAPI -.->|documenta| INFRA_IN
    FILTROS -.->|rodea| INFRA_IN

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;
    classDef cfg fill:#f3e8ff,stroke:#8b5cf6,color:#4c1d95;

    class CUENTA,MOVIMIENTO,RESERVA,OUTBOX,PROCESADO,ENUMS dom;
    class UC_DINERO,UC_CONSULTA,UC_MANTENIMIENTO,SERVICIOS,PORTS app;
    class CTRL_CUENTAS,CTRL_FONDOS,CTRL_RESERVAS,CONSUMER,RELAY,EXPIRADOR,JPA,PUBLISHER infra;
    class SEC,RABBIT,OPENAPI,FILTROS cfg;
```

---

## Diagrama de Clases Completo

```mermaid
classDiagram
    class Cuenta {
        +Long id
        +Long userId
        +BigDecimal saldoContable
        +BigDecimal saldoDisponible
        +BigDecimal saldoReservado
        +EstadoCuenta estado
        +Instant creadoEn
        +Instant actualizadoEn
        +void abonar(BigDecimal, Instant)
        +void cargar(BigDecimal, Instant)
        +void reservar(BigDecimal, Instant)
        +void confirmarReserva(BigDecimal, BigDecimal, Instant)
        +void liberarReserva(BigDecimal, Instant)
        +void verificarOperable()
    }

    class Movimiento {
        +Long id
        +Long cuentaId
        +TipoMovimiento tipo
        +BigDecimal monto
        +BigDecimal saldoPosterior
        +String referencia
        +String idempotencyKey
        +String descripcion
        +Instant creadoEn
    }

    class Reserva {
        +Long id
        +Long cuentaId
        +String orderId
        +BigDecimal monto
        +EstadoReserva estado
        +String idempotencyKey
        +String executionId
        +String motivoLiberacion
        +Instant creadoEn
        +Instant confirmadoEn
        +Instant liberadoEn
        +void confirmar(String, Instant)
        +void liberar(String, Instant)
        +void expirar(Instant)
        +boolean estaVencida(Instant)
    }

    class OutboxEvento {
        +UUID id
        +String aggregateType
        +String aggregateId
        +String eventType
        +String payload
        +String correlationId
        +Instant creadoEn
        +Instant procesadoEn
        +boolean publicado
        +int reintentos
        +String ultimoError
        +void marcarPublicado(Instant)
        +void registrarFallo(String)
    }

    class EventoProcesado {
        +String eventId
        +String eventType
        +Instant procesadoEn
    }

    class EstadoCuenta {
        <<enumeration>>
        ACTIVA
        BLOQUEADA
        CERRADA
    }

    class EstadoReserva {
        <<enumeration>>
        PENDING
        CONFIRMED
        RELEASED
        EXPIRED
    }

    class TipoMovimiento {
        <<enumeration>>
        DEPOSITO
        RETIRO
        DEBITO_COMPRA
        CREDITO_VENTA
        RESERVA
        LIBERACION
        AJUSTE
    }

    class CuentaRepositoryPort {
        <<interface>>
        +Optional<Cuenta> findByUserId(Long)
        +Optional<Cuenta> findByUserIdForUpdate(Long)
        +Optional<Cuenta> findById(Long)
        +Optional<Cuenta> findByIdForUpdate(Long)
        +void crearSiNoExiste(Long, Instant)
        +Cuenta save(Cuenta)
    }

    class MovimientoRepositoryPort {
        <<interface>>
        +Optional<Movimiento> findByIdempotencyKey(String)
        +Movimiento save(Movimiento)
        +Page<Movimiento> buscar(Long, FiltroMovimientos, Pageable)
    }

    class ReservaRepositoryPort {
        <<interface>>
        +Optional<Reserva> findById(Long)
        +Optional<Reserva> findByIdForUpdate(Long)
        +Optional<Reserva> findByOrderId(String)
        +Optional<Reserva> findByIdempotencyKey(String)
        +List<Reserva> findVencidas(Instant, int)
        +Reserva save(Reserva)
    }

    class OutboxPort {
        <<interface>>
        +void registrar(String, String, String, Object)
    }

    class OutboxEventoRepositoryPort {
        <<interface>>
        +List<OutboxEvento> buscarPendientes(int)
        +OutboxEvento save(OutboxEvento)
    }

    class EventoProcesadoPort {
        <<interface>>
        +boolean registrarSiNuevo(String, String, Instant)
    }

    Cuenta "1" --> "0..*" Movimiento : genera
    Cuenta "1" --> "0..*" Reserva : reserva
    CuentaRepositoryPort <|.. JpaCuentaRepositoryAdapter : implements
    MovimientoRepositoryPort <|.. JpaMovimientoRepositoryAdapter : implements
    ReservaRepositoryPort <|.. JpaReservaRepositoryAdapter : implements
    OutboxEventoRepositoryPort <|.. JpaOutboxEventoRepositoryAdapter : implements
    EventoProcesadoPort <|.. JpaEventoProcesadoRepositoryAdapter : implements
```

---

## Esquema de Base de Datos (`fondos_db`)

Migraciones Flyway: `V1__cuenta_movimiento.sql`, `V2__outbox.sql`, `V3__reserva.sql`, `V4__evento_procesado.sql`.

```mermaid
erDiagram
    CUENTA ||--o{ MOVIMIENTO : genera
    CUENTA ||--o{ RESERVA : reserva

    CUENTA {
        bigint id PK
        bigint user_id UK
        numeric saldo_contable
        numeric saldo_disponible
        numeric saldo_reservado
        varchar estado
        timestamptz creado_en
        timestamptz actualizado_en
    }

    MOVIMIENTO {
        bigint id PK
        bigint cuenta_id FK
        varchar tipo
        numeric monto
        numeric saldo_posterior
        varchar referencia
        varchar idempotency_key UK
        text descripcion
        timestamptz creado_en
    }

    RESERVA {
        bigint id PK
        bigint cuenta_id FK
        varchar order_id UK
        numeric monto
        varchar estado
        varchar idempotency_key UK
        varchar execution_id
        varchar motivo_liberacion
        timestamptz creado_en
        timestamptz confirmado_en
        timestamptz liberado_en
    }

    OUTBOX_EVENTO {
        uuid id PK
        varchar aggregate_type
        varchar aggregate_id
        varchar event_type
        text payload
        varchar correlation_id
        timestamptz creado_en
        timestamptz procesado_en
        boolean publicado
        int reintentos
        text ultimo_error
    }

    EVENTO_PROCESADO {
        varchar event_id PK
        varchar event_type
        timestamptz procesado_en
    }
```

Restricciones destacadas:

| Restriccion | Tabla | Proposito |
|-------------|-------|-----------|
| `ck_cuenta_saldos_no_negativos` | `cuenta` | `saldo_disponible` y `saldo_reservado` nunca negativos |
| `ck_cuenta_saldos_coherentes` | `cuenta` | `saldo_contable = saldo_disponible + saldo_reservado` |
| `uk_movimiento_idempotency_key` | `movimiento` | Evita dobles depositos o retiros |
| `uk_reserva_order_id` | `reserva` | Una sola reserva por orden |
| `uk_reserva_idempotency_key` | `reserva` | Repeticion segura de comandos |
| `ck_movimiento_monto_positivo` | `movimiento` | Todo movimiento tiene monto mayor que cero |
| `idx_outbox_pendientes` | `outbox_evento` | Indice parcial para publicar pendientes |

---

## Endpoints REST

Todos los endpoints exigen `Authorization: Bearer <JWT>`, salvo `/actuator/**`, `/v3/api-docs/**`, `/swagger-ui/**`, `/swagger-ui.html` y `/error`.

El claim `roles` es una lista de strings. Se acepta `ADMINISTRADOR` con o sin el prefijo `ROLE_`.

| Metodo | Endpoint | Quien | Codigos | Descripcion |
|--------|----------|-------|---------|-------------|
| `POST` | `/api/v1/funds/deposits` | `ADMINISTRADOR` | 201, 400, 403, 404, 409 | Acredita fondos. Requiere `Idempotency-Key` |
| `POST` | `/api/v1/funds/withdrawals` | Dueno de la cuenta | 201, 400, 403, 404, 409, 422 | Debita saldo disponible. Requiere `Idempotency-Key` |
| `POST` | `/api/v1/funds/reservations` | Dueno de la cuenta | 201, 400, 403, 404, 409, 422 | Reserva efectivo para una orden |
| `GET` | `/api/v1/funds/reservations/{id}` | Dueno o `ADMINISTRADOR` | 200, 403, 404 | Estado y saldos de la reserva |
| `POST` | `/api/v1/funds/reservations/{id}/confirm` | Dueno de la cuenta | 200, 400, 403, 404, 409, 422 | Confirma la ejecucion total o parcial |
| `POST` | `/api/v1/funds/reservations/{id}/release` | Dueno de la cuenta | 200, 400, 403, 404, 409 | Libera los fondos reservados |
| `GET` | `/api/v1/accounts/{userId}/balance` | Dueno o `ADMINISTRADOR` | 200, 403, 404 | Consulta saldos |
| `GET` | `/api/v1/accounts/{userId}/movements` | Dueno o `ADMINISTRADOR` | 200, 400, 403, 404 | Historial paginado con filtros |

### Reglas de idempotencia

| Operacion | Clave enviada | Clave interna | Repeticion |
|-----------|---------------|---------------|------------|
| Deposito | `Idempotency-Key` | `DEP:<clave>` | Mismos datos devuelven el movimiento original; datos distintos responden 409 |
| Retiro | `Idempotency-Key` | `RET:<clave>` | Mismos datos devuelven el movimiento original; datos distintos responden 409 |
| Reserva | Cabecera y/o campo `idempotencyKey` | `RES:<clave>` | Misma orden y monto devuelven la reserva original; si no coincide responde 409 |
| Confirmacion | `executionId` | `CNF:<reservaId>` | Confirmada con el mismo `executionId` devuelve 200; con otro responde 409 |
| Sobrante de confirmacion parcial | - | `CNF-LIB:<reservaId>` | Se registra una sola vez; si la reserva ya esta `CONFIRMED` no se repite |
| Liberacion explicita | `reason` | `LIB:<reservaId>` | Solo una reserva `PENDING` puede liberarse; repetir responde 409 |
| Venta acreditada | `orderId` | `VTA:<orderId>` | Un solo `CREDITO_VENTA` por orden |

Para reservas, la cabecera `Idempotency-Key` y el campo del cuerpo son alternativos. Si vienen ambos y no coinciden, responde 400.

### Consulta de movimientos

```
GET /api/v1/accounts/{userId}/movements?filter[tipo]=DEPOSITO
    &filter[desde]=2026-11-01T00:00:00Z
    &filter[hasta]=2026-11-30T23:59:59Z
    &page=0&size=20&sort=createdAt,desc
```

- Pagina por defecto: 20; maximo: 100.
- Orden valido: `createdAt` y `amount`. Cualquier otro campo o direccion responde 400.
- La respuesta es un `Page` serializado con `VIA_DTO`: `content` y un objeto `page` con `size`, `number`, `totalElements` y `totalPages`.

### Errores

Todos los errores usan `application/problem+json` con `ProblemDetail`:

```json
{
  "timestamp": "2026-11-11T20:15:30.123Z",
  "status": 422,
  "error": "Unprocessable Entity",
  "message": "Fondos insuficientes para reservar: disponible 50.00, solicitado 80.00",
  "path": "/api/v1/funds/reservations",
  "traceId": "9f2c1e7a-4b1d-4c6e-9f0a-3e5d7c9b1a2f"
}
```

`traceId` es el `X-Correlation-ID` recibido (si es valido) o uno generado por M2, y se devuelve en la cabecera de la respuesta. Ademas de los campos mostrados, `ProblemDetail` incluye los estandar `type`, `title`, `detail` e `instance`.

| Codigo | Causa |
|--------|-------|
| 400 | Validacion, filtro u orden invalido, clave de idempotencia ausente o contradictoria |
| 403 | El `sub` del token no es el dueno y el usuario no es administrador |
| 404 | Cuenta o reserva inexistente |
| 409 | Conflicto de idempotencia, orden ya reservada, reserva no pendiente |
| 422 | Fondos insuficientes |
| 500 | Error no controlado, sin filtrar detalles internos |

---

## Flujos Clave (Sequence Diagrams)

### Deposito administrativo

```mermaid
sequenceDiagram
    participant ADM as Administrador
    participant GW as Gateway
    participant M2 as M2 Fondos
    participant DB as fondos_db
    participant RMQ as RabbitMQ

    ADM->>GW: POST /api/v1/funds/deposits
    GW->>M2: Authorization + Idempotency-Key + body
    M2->>M2: Validar JWT y rol ADMINISTRADOR
    M2->>DB: INSERT cuenta ON CONFLICT DO NOTHING
    M2->>DB: SELECT cuenta FOR UPDATE
    M2->>DB: UPDATE saldos + INSERT movimiento DEPOSITO
    M2-->>ADM: 201 {movementId, available, reserved, total}
    M2->>DB: INSERT outbox MovimientoCreado
    Note over M2,RMQ: OutboxRelay publica en el siguiente ciclo
```

### Reserva, ejecucion parcial y liberacion

```mermaid
sequenceDiagram
    participant M5 as M5 Ordenes
    participant M2 as M2 Fondos
    participant DB as fondos_db

    M5->>M2: POST /api/v1/funds/reservations
    M2->>DB: Bloquear cuenta y validar disponible
    M2->>DB: disponible -= monto, reservado += monto
    M2->>DB: INSERT reserva PENDING + movimiento RESERVA + outbox
    M2-->>M5: 201 {reservationId, status=PENDING}

    M5->>M2: POST /api/v1/funds/reservations/{id}/confirm
    Note over M5,M2: amount ejecutado menor que lo reservado
    M2->>DB: reservado -= reservado, disponible += sobrante
    M2->>DB: contable -= ejecutado
    M2->>DB: INSERT DEBITO_COMPRA + LIBERACION + outbox FondosConfirmados
    M2-->>M5: 200 {status=CONFIRMED}

    alt Cancelacion o rechazo
        M5->>M2: POST /api/v1/funds/reservations/{id}/release
        M2->>DB: reservado -= monto, disponible += monto
        M2->>DB: INSERT LIBERACION + outbox FondosLiberados
        M2-->>M5: 200 {status=RELEASED}
    end
```

Si el monto ejecutado supera lo reservado, la diferencia se toma del saldo disponible. Si no alcanza, responde 422 y la transaccion se revierte.

### Expiracion automatica

```mermaid
sequenceDiagram
    participant SCH as ExpiracionReservasScheduler
    participant UC as ExpirarReservasUseCase
    participant DB as fondos_db

    loop Cada 60 segundos
        SCH->>UC: ejecutar()
        UC->>DB: Buscar PENDING con creado_en < ahora - 24h (lote 100)
        loop Cada reserva vencida
            UC->>DB: Bloquear cuenta y reserva
            UC->>DB: reservado -= monto, disponible += monto
            UC->>DB: Reserva EXPIRED + movimiento LIBERACION
            UC->>DB: outbox FondosLiberados con motivo EXPIRADA
        end
    end
```

Una reserva vencida que se confirma o libera antes de que el scheduler la tome conserva su estado; la expiracion se valida nuevamente dentro de la transaccion.

### Consumo de eventos de M5 y M10

```mermaid
sequenceDiagram
    participant RMQ as RabbitMQ
    participant C as FondosMessageConsumer
    participant S as ProcesarEventoEntranteService
    participant DB as fondos_db

    RMQ->>C: Evento en m2.movimientos
    C->>C: Parsear sobre y resolver correlationId
    C->>S: procesar(evento)
    S->>DB: INSERT evento_procesado ON CONFLICT DO NOTHING
    alt Evento nuevo
        S->>S: Despachar por eventType
        alt OrdenEjecutada con side=SELL y userId
            S->>DB: Acreditar CREDITO_VENTA una vez por orderId
        else OrdenEjecutada de compra
            S->>DB: Confirmar reserva con executionId y totalAmount
        else OrdenCancelada u OrdenRechazada
            S->>DB: Liberar reserva con el motivo del evento
        else SuscripcionActivada
            S->>S: Registrar en log sin mover dinero
        end
    else Evento duplicado
        S->>S: Ignorar
    end
```

Manejo de fallos:

- `NegocioException`: se registra el evento como procesado y no se reintenta, porque la regla de negocio ya lo descarto.
- `EventoInvalidoException` o error tecnico: se revierte la transaccion; Spring AMQP reintenta hasta 3 veces y luego envia a `m2.movimientos.dlq`.
- JSON invalido o sobre sin `eventId`/`eventType`: `AmqpRejectAndDontRequeueException`, va directo a la DLQ.
- `default-requeue-rejected=false` evita ciclos infinitos.

---

## Eventos de Dominio

### Sobre de eventos

Todos los eventos publicados usan el exchange `acciones.ud` y la routing key igual al `eventType`.

```json
{
  "eventId": "3f6c9d1e-8a2b-4c5d-9e0f-1a2b3c4d5e6f",
  "eventType": "m2.fondos.confirmados",
  "occurredAt": "2026-11-11T20:15:30Z",
  "aggregateId": "42",
  "correlationId": "9f2c1e7a-4b1d-4c6e-9f0a-3e5d7c9b1a2f",
  "payload": {}
}
```

Se envia `messageId` igual al `id` del outbox y la cabecera `X-Correlation-ID` cuando existe.

### Publicados

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `FondosReservados` | `m2.fondos.reservados` | `{reservationId, orderId, userId, amount}` | M5 |
| `FondosConfirmados` | `m2.fondos.confirmados` | `{reservationId, executionId, amount}` | M5 |
| `FondosLiberados` | `m2.fondos.liberados` | `{reservationId, reason}` | M5 |
| `MovimientoCreado` | `m2.movimiento.creado` | `{movementId, userId, type, amount, balance}` | M6, M8 |

`reason` en `FondosLiberados` es el motivo del evento (`OrdenCancelada` o `OrdenRechazada` por defecto) o `EXPIRADA` cuando lo origina el scheduler.

### Consumidos

| Evento | Routing Key | Accion en M2 |
|--------|-------------|--------------|
| `OrdenEjecutada` | `m5.orden.ejecutada` | Si `side=SELL` y trae `userId`, acredita la venta. Si no, confirma la reserva de `orderId` |
| `OrdenCancelada` | `m5.orden.cancelada` | Libera la reserva con el motivo del evento |
| `OrdenRechazada` | `m5.orden.rechazada` | Libera la reserva con el motivo del evento |
| `SuscripcionActivada` | `m10.suscripcion.activada` | Marca el evento como procesado y registra en log; no mueve dinero |

Campos opcionales de `OrdenEjecutada`:

| Campo | Uso |
|-------|-----|
| `orderId` | Obligatorio para ubicar la reserva |
| `executionId` | Obligatorio para confirmar; se guarda en `reserva.execution_id` |
| `totalAmount` | Obligatorio para confirmar; monto realmente ejecutado |
| `side` | Si es `SELL`, activa el camino de acreditacion de venta |
| `userId` | Junto con `side=SELL`, indica la cuenta que recibe el credito |
| `fills` | Se acepta y se ignora; se conserva por compatibilidad |

Colas:

| Recurso | Nombre |
|---------|--------|
| Exchange | `acciones.ud` |
| Cola | `m2.movimientos` |
| Dead letter exchange | `acciones.ud.dlx` |
| Dead letter queue | `m2.movimientos.dlq` |

---

## Decisiones de Diseno (R1-R6)

| ID | Decision | Implementacion |
|----|----------|----------------|
| R1 | JWT obligatorio y `userId` igual al `sub` | `SecurityConfig` + `JwtAuthenticationFilter`; JJWT 0.12.6 con el mismo `JWT_SECRET` de M1. El `sub` se convierte en `Actor.userId` y cada caso de uso valida la propiedad antes de operar |
| R2 | Depositos solo para administradores | `POST /funds/deposits` exige `hasRole("ADMINISTRADOR")` y el caso de uso valida el `Actor` |
| R3 | La cuenta nace con el primer deposito | `crearSiNoExiste` usa `INSERT ... ON CONFLICT DO NOTHING`; sin cuenta, reservar o retirar responde 422 |
| R4 | Venta acreditada una sola vez | `OrdenEjecutada` con `side=SELL` y `userId` crea `CREDITO_VENTA` con clave `VTA:<orderId>` |
| R5 | Suscripcion sin movimiento de dinero | `m10.suscripcion.activada` se deduplica y se registra en log; no toca saldos |
| R6 | Expiracion automatica de reservas | TTL configurable (`PT24H`), scheduler cada 60 s, lote de 100, motivo `EXPIRADA` y evento `FondosLiberados` |

Decisiones tecnicas adicionales:

- Outbox transaccional: el evento se guarda en la misma transaccion que el movimiento y lo publica `OutboxRelay`.
- Deduplicacion de entrada: `evento_procesado` con `eventId` como llave primaria.
- Bloqueo pesimista: las cuentas y reservas se leen con `findByIdForUpdate` / `findByUserIdForUpdate` antes de modificar saldos.
- Errores de negocio no se reintentan; errores tecnicos si, con DLQ como destino final.
- Dinero con `BigDecimal` y escala 2; moneda fija `USD`.
- Reloj inyectable (`Clock`) para pruebas deterministas de expiracion.

---

## Configuracion Clave (`application.yml`)

```yaml
spring:
  application:
    name: m2-cuentas-fondos
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:fondos_db}
    username: ${DB_USER:acciones_ud}
    password: ${DB_PASSWORD:acciones_ud}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
  flyway:
    enabled: true
    locations: classpath:db/migration
  data:
    web:
      pageable:
        default-page-size: 20
        max-page-size: 100
  rabbitmq:
    host: ${RABBITMQ_HOST:localhost}
    port: ${RABBITMQ_PORT:5672}
    username: ${RABBITMQ_USER:acciones_ud}
    password: ${RABBITMQ_PASSWORD:acciones_ud}
    listener:
      simple:
        default-requeue-rejected: false
        retry:
          enabled: true
          max-attempts: 3
          initial-interval: 1s
          multiplier: 2

app:
  jwt:
    secret: ${JWT_SECRET}
  reservas:
    ttl: PT24H
    expiracion:
      habilitada: true
      intervalo-ms: 60000
      lote: 100
  outbox:
    intervalo-ms: 1000
    lote: 50
```

| Propiedad | Valor | Efecto |
|-----------|-------|--------|
| `app.reservas.ttl` | `PT24H` | Antiguedad maxima de una reserva `PENDING` |
| `app.reservas.expiracion.intervalo-ms` | `60000` | Frecuencia del scheduler de expiracion |
| `app.reservas.expiracion.lote` | `100` | Maximo de reservas vencidas por ciclo |
| `app.outbox.intervalo-ms` | `1000` | Frecuencia de publicacion del outbox |
| `app.outbox.lote` | `50` | Maximo de eventos pendientes por ciclo |
| `spring.rabbitmq.listener.simple.retry.max-attempts` | `3` | Reintentos antes de la DLQ |
| `spring.jpa.hibernate.ddl-auto` | `validate` | El esquema solo lo crea Flyway |

Variables de entorno relevantes: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `JWT_SECRET`, `EUREKA_URL`, `SERVER_PORT`.

---

## Tests y Calidad

| Metrica | Valor |
|---------|-------|
| Pruebas totales | 264 (220 unitarias + 44 de integracion) |
| Pruebas fallidas | 0 |
| Cobertura de instrucciones | 95.66 % |
| Cobertura de ramas | 83.27 % |
| Cobertura de lineas | 96.60 % |
| Sonar new_coverage | 93.7 % |
| Sonar duplicacion | 0.0 % |
| Quality Gate | OK (reliability A, security A, maintainability A) |
| CI | `Test & SonarCloud` y `Docker Build` en verde |

La cobertura se mide sin el paquete `domain`, igual que en M1, para no premiar codigo de entidades sin logica propia.

### Pruebas destacadas

- `FlujoCompletoIntegrationTest`: deposito, reserva, `OrdenEjecutada` parcial, retiro y segunda reserva liberada; despues de cada paso valida `total = available + reserved`.
- `OpenApiIntegrationTest`: `/v3/api-docs` expone las 8 rutas, los tags `Cuentas`, `Fondos` y `Reservas`, y el esquema `bearerAuth`.
- `EventosEntrantesIntegrationTest`: deduplicacion, venta, cancelacion, suscripcion, JSON invalido y evento sin `orderId` terminan en la DLQ.
- `ConfirmarLiberarReservaIntegrationTest`: confirmacion total y parcial, liberacion y conflictos de estado.
- `ExpiracionReservasIntegrationTest` y `ExpirarReservasUseCaseTest`: expiracion, devolucion de saldo y evento con motivo `EXPIRADA`.
- `ReservasIntegrationTest` y `CuentasIntegrationTest`: contrato REST, seguridad y errores `application/problem+json`.
- `CuentaTest` y `ReservaTest`: invariantes de saldo, transiciones de estado y montos invalidos.
- `GlobalExceptionHandlerTest` y `ProblemDetailsHandlersTest`: mapeo de excepciones a `ProblemDetail`.

Comandos de verificacion:

```bash
mvn -B verify
docker build -f m2-cuentas-fondos/Dockerfile .
```

---

## Seguridad

| Aspecto | Implementacion |
|---------|----------------|
| Autenticacion | JWT Bearer validado con JJWT 0.12.6 y `JWT_SECRET` compartido con M1 |
| Algoritmo | HMAC-SHA derivado del secreto; con 64+ caracteres resulta HS512 |
| Autorizacion | Claim `roles`; `ADMINISTRADOR` para depositos; dueno para operar su cuenta |
| Sesiones | Stateless; sin HTTP Basic, formularios ni logout |
| CSRF | Deshabilitado solo en `SecurityConfig` (API stateless) |
| Errores de seguridad | 401 y 403 en `application/problem+json` con `traceId` |
| Rutas publicas | `/actuator/**`, `/v3/api-docs/**`, `/swagger-ui/**`, `/swagger-ui.html`, `/error` |
| Validacion | Bean Validation en cuerpos, cabeceras y parametros |

Notas:

- El `userId` del cuerpo debe ser igual al `sub` del token, salvo que el actor sea administrador en operaciones de consulta.
- Las operaciones de dinero (`withdrawals`, `reservations`, `confirm`, `release`) solo las puede ejecutar el dueno; ni siquiera un administrador puede mover dinero de otro usuario.
- `JWT_SECRET` debe tener al menos 32 bytes; la aplicacion falla al arrancar si no cumple.

---

## Observabilidad

| Endpoint | Descripcion |
|----------|-------------|
| `GET /actuator/health` | Health con PostgreSQL y RabbitMQ |
| `GET /actuator/health/liveness` | Liveness probe |
| `GET /actuator/health/readiness` | Readiness probe |
| `GET /actuator/metrics` | Metricas JVM y HTTP |
| `GET /actuator/prometheus` | Formato Prometheus |
| `GET /v3/api-docs` | OpenAPI 3 |
| `GET /swagger-ui.html` | Swagger UI con candado JWT |

- Logs estructurados JSON con `correlationId` en MDC.
- `CorrelationIdFilter` acepta `X-Correlation-ID` con formato `[A-Za-z0-9_-]{1,64}`; si no es valido, genera uno nuevo y lo devuelve en la respuesta.
- El consumidor de RabbitMQ propaga el `correlationId` del sobre o de la cabecera a los logs.
- El outbox guarda `reintentos` y `ultimo_error` para diagnosticar publicaciones fallidas.

---

## Estado de Implementacion

- [x] Entidades JPA: `Cuenta`, `Movimiento`, `Reserva`, `OutboxEvento`, `EventoProcesado`
- [x] Repositorios Spring Data y adaptadores JPA
- [x] Puertos de salida en `application.port.out`
- [x] Casos de uso: deposito, retiro, reserva, confirmacion, liberacion, venta, saldo, movimientos, expiracion
- [x] Controladores REST con OpenAPI y `ProblemDetail`
- [x] Consumidor RabbitMQ para M5 y M10 con deduplicacion y DLQ
- [x] Outbox transaccional y `OutboxRelay`
- [x] Expiracion automatica de reservas
- [x] Pruebas unitarias con JUnit 5 y Mockito
- [x] Pruebas de integracion con Testcontainers (PostgreSQL y RabbitMQ)
- [x] Documentacion OpenAPI de las 8 rutas
- [x] Dockerfile multi-stage sin usuario root
- [x] PR #16 con CI y quality gate en verde

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [Despliegue e Infraestructura](../Despliegue-Infraestructura)
- [M1 Identidad y Accesos](M1-Identidad-y-Accesos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)
- [M6 Portafolio](M6-Portafolio)
