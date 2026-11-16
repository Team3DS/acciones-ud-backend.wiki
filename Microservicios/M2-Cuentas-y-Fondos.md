# M2 - Cuentas y Fondos

> **Version**: 1.1 | **Actualizado**: 2026-11-16 | **Estado**: Implementado (contrato completo) | **Puerto**: 8082 | **BD**: `fondos_db` | **SAD**: RF-06, RF-07, RF-08, RF-09

---

## Responsabilidad

Gestion de cuentas de efectivo: saldo contable, disponible, reservas para ordenes, movimientos monetarios (depositos, retiros, debitos, creditos). Coordina con M5 via saga para reserva/confirmacion/liberacion de fondos. M2 es propietario de `fondos_db` con tablas: `CUENTA_CORRETAJE`, `MOVIMIENTO_SALDO`, `RESERVA_FONDOS`, `OUTBOX_EVENTO`.

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m2cuentasfondos.domain"]
        CUENTA["CuentaCorretaje (Entity)\n@Table(cuenta_corretaje)\n- id, usuarioId, saldoContable, saldoDisponible, saldoReservado, estado"]
        MOVIMIENTO["MovimientoSaldo (Entity)\n@Table(movimiento_saldo)\n- id, cuentaCorretajeId, tipo, monto, saldoPosterior, referencia, idempotencyKey, creadoEn"]
        RESERVA["ReservaFondos (Entity)\n@Table(reserva_fondos)\n- id, cuentaCorretajeId, ordenId, monto, estado, idempotencyKey, creadoEn, confirmadoEn, liberadoEn"]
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
    FONDS_CTRL --> USE_CASE_DEP
    FONDS_CTRL --> USE_CASE_RET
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

## Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/funds/reservations` | Crear reserva efectivo (M5 -> M2, idempotente con Idempotency-Key) |
| `POST` | `/funds/reservations/{id}/confirm` | Confirmar reserva (tras ejecucion exitosa, M5) |
| `POST` | `/funds/reservations/{id}/release` | Liberar reserva (cancelacion/rechazo, M5) |
| `GET` | `/accounts/{userId}/balance` | Consultar saldos (disponible, reservado, total en USD) |
| `GET` | `/accounts/{userId}/movements` | Historial movimientos (paginado, filtros: tipo, desde, hasta) |
| `POST` | `/funds/deposits` | Registrar deposito (admin) |
| `POST` | `/funds/withdrawals` | Solicitar retiro (usuario) |
| `GET` | `/funds/reservations/{id}` | Detalle reserva |

Fondos disponibles = saldo total - saldo reservado. Cada reserva se identifica por orden y clave idempotente. Un reintento no repite la reserva, el consumo ni la liberación.

---

## Esquema de Base de Datos (`fondos_db`)

Tablas (SAD Anexo A): `CUENTA_CORRETAJE`, `MOVIMIENTO_SALDO`, `RESERVA_FONDOS`, `OUTBOX_EVENTO`.

Restricciones físicas:
- `CUENTA_CORRETAJE`: `usuario_id` UK (una cuenta por usuario), `estado IN ('ACTIVA', 'BLOQUEADA', 'CERRADA')`
- `MOVIMIENTO_SALDO`: `idempotency_key` UK, `tipo IN ('DEPOSITO', 'RETIRO', 'DEBITO_COMPRA', 'CREDITO_VENTA', 'RESERVA', 'LIBERACION', 'AJUSTE')`
- `RESERVA_FONDOS`: `orden_id` UK (una reserva por orden), `estado IN ('PENDING', 'CONFIRMED', 'RELEASED', 'EXPIRED')`, `idempotency_key`

---

## Eventos que Publica M2

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `FondosReservados` | `m2.fondos.reservados` | `{reservationId, orderId, userId, amount}` | M5 (coordinacion saga) |
| `FondosConfirmados` | `m2.fondos.confirmados` | `{reservationId, executionId, amount}` | M5 |
| `FondosLiberados` | `m2.fondos.liberados` | `{reservationId, reason}` | M5 |
| `MovimientoCreado` | `m2.movimiento.creado` | `{movementId, userId, type, amount, balance}` | M8 (notificacion), M6 (valoracion) |

---

## Eventos que Consume M2

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Confirmar reserva automatica (consumo del evento OrdenEjecutada de M5) |
| `OrdenCancelada` | M5 | Liberar reserva |
| `OrdenRechazada` | M5 | Liberar reserva |
| `SuscripcionActivada` | M10 | Programar cargo recurrente |

---

## Contratos Internos (M5 -> M2)

| Operacion | Endpoint | Descripcion |
|-----------|----------|-------------|
| Crear reserva | `POST /api/v1/funds/reservations` | `{orderId, userId, amount, idempotencyKey}` -> `201 {reservationId}` |
| Confirmar reserva | `POST /api/v1/funds/reservations/{id}/confirm` | `{executionId, amount}` -> `200 OK` |
| Liberar reserva | `POST /api/v1/funds/reservations/{id}/release` | `{reason}` -> `200 OK` |
| Consultar saldo | `GET /api/v1/accounts/{userId}/balance` -> `200 {available, reserved, total}` |

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)