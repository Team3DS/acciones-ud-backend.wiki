# M2 - Cuentas y Fondos

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8082 | **BD**: `fondos_db`

---

## Responsabilidad

Gestion de cuentas de efectivo: saldo contable, disponible, reservas para ordenes, movimientos monetarios (depositos, retiros, debitos, creditos). Coordina con M5 via saga para reserva/confirmacion/liberacion de fondos.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m2cuentasfondos.domain"]
        CUENTA["Cuenta (Entity)\n@Table(cuenta)\n- id, userId, saldoContable, saldoDisponible, saldoReservado, estado"]
        MOVIMIENTO["Movimiento (Entity)\n@Table(movimiento)\n- id, cuentaId, tipo, monto, saldoPosterior, referencia, idempotencyKey, creadoEn"]
        RESERVA["Reserva (Entity)\n@Table(reserva)\n- id, cuentaId, orderId, monto, estado, idempotencyKey, creadoEn, confirmadoEn, liberadoEn"]
        ESTADO_CUENTA["EstadoCuenta (Enum)\nACTIVA, BLOQUEADA, CERRADA"]
        TIPO_MOV["TipoMovimiento (Enum)\nDEPOSITO, RETIRO, DEBITO_COMPRA, CREDITO_VENTA, RESERVA, LIBERACION, AJUSTE"]
        ESTADO_RES["EstadoReserva (Enum)\nPENDING, CONFIRMED, RELEASED, EXPIRED"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m2cuentasfondos.application"]
        USE_CASE_RES["ReservarFondosUseCase"]
        USE_CASE_CONF["ConfirmarReservaUseCase"]
        USE_CASE_LIB["LiberarReservaUseCase"]
        USE_CASE_DEP["RegistrarDepositoUseCase"]
        USE_CASE_RET["SolicitarRetiroUseCase"]
        USE_CASE_SALDO["ConsultarSaldoUseCase"]
        USE_CASE_MOV["ListarMovimientosUseCase"]
        PORT_OUT_REPO["CuentaRepositoryPort"]
        PORT_OUT_MOV["MovimientoRepositoryPort"]
        PORT_OUT_RES["ReservaRepositoryPort"]
        PORT_OUT_EVT["OutboxPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m2cuentasfondos.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            FONDS_CTRL["FondosController\n@RestController\n/api/v1/funds/**"]
            ACCT_CTRL["CuentasController\n@RestController\n/api/v1/accounts/**"]
            MSG_CONS["FondosMessageConsumer\n@RabbitListener"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_CUENTA["CuentaJpaRepository"]
            JPA_MOV["MovimientoJpaRepository"]
            JPA_RES["ReservaJpaRepository"]
            JPA_ADAP_CUENTA["JpaCuentaRepositoryAdapter"]
            JPA_ADAP_MOV["JpaMovimientoRepositoryAdapter"]
            JPA_ADAP_RES["JpaReservaRepositoryAdapter"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
        end
    end

    FONDS_CTRL --> USE_CASE_RES
    FONDS_CTRL --> USE_CASE_CONF
    FONDS_CTRL --> USE_CASE_LIB
    ACCT_CTRL --> USE_CASE_SALDO
    ACCT_CTRL --> USE_CASE_MOV
    MSG_CONS --> USE_CASE_CONF
    MSG_CONS --> USE_CASE_LIB

    USE_CASE_RES --> PORT_OUT_REPO
    USE_CASE_RES --> PORT_OUT_RES
    USE_CASE_RES --> PORT_OUT_EVT
    USE_CASE_CONF --> PORT_OUT_RES
    USE_CASE_CONF --> PORT_OUT_MOV
    USE_CASE_CONF --> PORT_OUT_EVT
    USE_CASE_LIB --> PORT_OUT_RES
    USE_CASE_LIB --> PORT_OUT_MOV
    USE_CASE_LIB --> PORT_OUT_EVT

    JPA_ADAP_CUENTA -.->|implements| PORT_OUT_REPO
    JPA_ADAP_MOV -.->|implements| PORT_OUT_MOV
    JPA_ADAP_RES -.->|implements| PORT_OUT_RES
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class CUENTA,MOVIMIENTO,RESERVA,ESTADO_CUENTA,TIPO_MOV,ESTADO_RES dom;
    class USE_CASE_RES,USE_CASE_CONF,USE_CASE_LIB,USE_CASE_DEP,USE_CASE_RET,USE_CASE_SALDO,USE_CASE_MOV,PORT_OUT_REPO,PORT_OUT_MOV,PORT_OUT_RES,PORT_OUT_EVT app;
    class FONDS_CTRL,ACCT_CTRL,MSG_CONS,JPA_CUENTA,JPA_MOV,JPA_RES,JPA_ADAP_CUENTA,JPA_ADAP_MOV,JPA_ADAP_RES,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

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
        +boolean tieneSaldoDisponible(BigDecimal)
        +void reservar(BigDecimal, String idempotencyKey)
        +void confirmarReserva(String reservationId, BigDecimal)
        +void liberarReserva(String reservationId)
        +void abonar(BigDecimal, String referencia)
        +void cargar(BigDecimal, String referencia)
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
        +Instant creadoEn
        +Instant confirmadoEn
        +Instant liberadoEn
        +void confirmar()
        +void liberar(String motivo)
        +boolean estaVencida()
    }

    class CuentaRepositoryPort {
        <<interface>>
        +Optional~Cuenta~ findByUserId(Long)
        +Optional~Cuenta~ findById(Long)
        +Cuenta save(Cuenta)
        +boolean existsByUserId(Long)
    }

    class ReservaRepositoryPort {
        <<interface>>
        +Optional~Reserva~ findById(Long)
        +Optional~Reserva~ findByOrderId(String)
        +Reserva save(Reserva)
        +List~Reserva~ findVencidas(Instant)
    }

    Cuenta "1" --> "0..*" Movimiento : movimientos
    Cuenta "1" --> "0..*" Reserva : reservas
    CuentaRepositoryPort <|.. JpaCuentaRepositoryAdapter : implements
    ReservaRepositoryPort <|.. JpaReservaRepositoryAdapter : implements
```

---

## Esquema de Base de Datos (`fondos_db`)

```mermaid
erDiagram
    CUENTA ||--o{ MOVIMIENTO : genera
    CUENTA ||--o{ RESERVA : reservas

    CUENTA {
        bigint id PK
        bigint user_id UK
        numeric(19,2) saldo_contable
        numeric(19,2) saldo_disponible
        numeric(19,2) saldo_reservado
        varchar(20) estado
        timestamp creado_en
        timestamp actualizado_en
    }

    MOVIMIENTO {
        bigint id PK
        bigint cuenta_id FK
        varchar(30) tipo
        numeric(19,2) monto
        numeric(19,2) saldo_posterior
        varchar(100) referencia
        varchar(100) idempotency_key UK
        text descripcion
        timestamp creado_en
    }

    RESERVA {
        bigint id PK
        bigint cuenta_id FK
        varchar(100) order_id
        numeric(19,2) monto
        varchar(20) estado
        varchar(100) idempotency_key
        timestamp creado_en
        timestamp confirmado_en
        timestamp liberado_en
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/funds/reservations` | Crear reserva (M5) |
| `POST` | `/funds/reservations/{id}/confirm` | Confirmar reserva (M5) |
| `POST` | `/funds/reservations/{id}/release` | Liberar reserva (M5) |
| `GET` | `/accounts/{userId}/balance` | Consultar saldos |
| `GET` | `/accounts/{userId}/movements` | Historial movimientos |
| `POST` | `/funds/deposits` | Registrar deposito (admin) |
| `POST` | `/funds/withdrawals` | Solicitar retiro |
| `GET` | `/funds/reservations/{id}` | Detalle reserva |

---

## Eventos

### Publicados

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `FondosReservados` | `m2.fondos.reservados` | `{reservationId, orderId, userId, amount}` |
| `FondosConfirmados` | `m2.fondos.confirmados` | `{reservationId, executionId, amount}` |
| `FondosLiberados` | `m2.fondos.liberados` | `{reservationId, reason}` |
| `MovimientoCreado` | `m2.movimiento.creado` | `{movementId, userId, type, amount, balance}` |

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Confirmar reserva automatica |
| `OrdenCancelada` | M5 | Liberar reserva |
| `OrdenRechazada` | M5 | Liberar reserva |
| `SuscripcionActivada` | M10 | Programar cargo recurrente |

---

## Estado Actual

- [ ] Entidades JPA (Cuenta, Movimiento, Reserva)
- [ ] Repositories Spring Data
- [ ] Puertos (Interfaces) en application
- [ ] Casos de uso (Reservar, Confirmar, Liberar, Deposito, Retiro, Saldo)
- [ ] Controladores REST
- [ ] Consumidor RabbitMQ para eventos M5
- [ ] Publicador Outbox para eventos propios
- [ ] Tests unitarios (Mockito)
- [ ] Tests integracion (Testcontainers)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)