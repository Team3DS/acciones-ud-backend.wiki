# Contratos REST y Eventos - Acciones UD Backend

> **Version**: 1.0 | **Actualizado**: 2026-11-07 | **Base Path**: `/api/v1/**` via Gateway (8080)

---

## Resumen de Endpoints por Servicio

| Servicio | Prefijo | Puerto Interno | Descripcion |
|----------|---------|----------------|-------------|
| **M1 Identidad** | `/auth/**`, `/users/**` | 8081 | Registro, login, MFA, tokens, roles |
| **M2 Cuentas/Fondos** | `/funds/**`, `/accounts/**` | 8082 | Saldos, reservas, movimientos |
| **M3 Catalogo** | `/catalog/**`, `/instruments/**` | 8083 | Mercados, instrumentos, simbolos |
| **M4 Datos Mercado** | `/market/**`, `/quotes/**` | 8084 | Cotizaciones, feed, cache, horarios |
| **M5 Ordenes** | `/orders/**`, `/executions/**` | 8085 | Ciclo vida ordenes, ejecucion Alpaca |
| **M6 Portafolio** | `/portfolio/**`, `/positions/**` | 8086 | Posiciones, valoracion, reservas acciones |
| **M8 Notificaciones** | `/alerts/**`, `/notifications/**` | 8088 | Correos, in-app, alertas precio |
| **M10 Suscripciones** | `/billing/**`, `/subscriptions/**` | 8090 | Planes, Stripe, webhooks, premium |

---

## M1 - Identidad y Accesos (`/api/v1/auth/**`, `/api/v1/users/**`)

### Autenticacion y Registro

```mermaid
sequenceDiagram
    actor U as Usuario
    participant GW as Gateway (8080)
    participant M1 as M1 Identidad (8081)
    participant REDIS as Redis
    participant RMQ as RabbitMQ
    participant M8 as M8 Notificaciones

    U->>GW: POST /api/v1/auth/register {correo, password, nombres, apellidos, tipoDocumento, numeroDocumento, telefono}
    GW->>M1: Forward request
    M1->>M1: Validar + BCrypt hash password
    M1->>M1: Crear User (estado PENDIENTE_VERIFICACION)
    M1->>REDIS: generateAndStore MFA code (TTL 5min)
    M1->>RMQ: Publicar UsuarioRegistrado {userId, email, tipo}
    RMQ-->>M8: Consumir evento
    M8->>RESEND: Enviar correo bienvenida + codigo MFA
    M1-->>GW: 201 {id, correo}
    GW-->>U: 201 Created

    U->>GW: POST /api/v1/auth/login {correo, password}
    GW->>M1: Forward
    M1->>M1: Validar credenciales + BCrypt
    M1->>REDIS: generateAndStore MFA code (TTL 5min)
    M1->>RMQ: Publicar UsuarioRegistrado (para correo MFA)
    M1-->>GW: 200 {requiresMfa: true, userId}
    GW-->>U: 200 OK

    U->>GW: POST /api/v1/auth/mfa/verify {userId, code}
    GW->>M1: Forward
    M1->>REDIS: verify + getAndDelete(code)
    alt Codigo valido
        M1->>M1: Generar accessToken (15min) + refreshToken (7d)
        M1->>REDIS: store refreshToken (TTL 7d)
        M1-->>GW: 200 {accessToken, refreshToken, user}
    else Codigo invalido/expirado
        M1-->>GW: 401 {verified: false}
    end
    GW-->>U: Response
```

| Metodo | Endpoint | Descripcion | Request | Response |
|--------|----------|-------------|---------|----------|
| `POST` | `/auth/register` | Registro usuario | `RegisterUserRequest` | `201 {id, correo}` |
| `POST` | `/auth/login` | Inicio sesion (inicia MFA) | `LoginRequest` | `200 {requiresMfa, userId}` |
| `POST` | `/auth/mfa/verify` | Verificar codigo MFA | `MfaVerifyRequest` | `200 {accessToken, refreshToken, user}` |
| `POST` | `/auth/refresh` | Renovar access token | `RefreshRequest` | `200 {accessToken}` |
| `POST` | `/auth/logout` | Cerrar sesion (revoca refresh) | `RefreshRequest` | `200 {message}` |

### Gestion de Usuarios (Autenticado - JWT requerido)

| Metodo | Endpoint | Descripcion | Roles |
|--------|----------|-------------|-------|
| `GET` | `/users/me` | Perfil usuario actual | ANY_AUTHENTICATED |
| `GET` | `/users/{id}` | Detalle usuario | ADMINISTRADOR |
| `GET` | `/users` | Listar usuarios (paginado) | ADMINISTRADOR |
| `PATCH` | `/users/{id}/roles` | Asignar roles | ADMINISTRADOR |
| `PATCH` | `/users/{id}/estado` | Cambiar estado (ACTIVO/INACTIVO/BLOQUEADO) | ADMINISTRADOR |

### DTOs Principales

```java
// RegisterUserRequest
record RegisterUserRequest(
    String correo,
    String password,
    String nombres,
    String apellidos,
    String tipoDocumento,
    String numeroDocumento,
    String telefono
)

// LoginRequest
record LoginRequest(String correo, String password)

// MfaVerifyRequest
record MfaVerifyRequest(Long userId, String code)

// RefreshRequest
record RefreshRequest(Long userId, String refreshToken)

// AuthResponse (login exitoso + MFA)
record AuthResponse(
    String accessToken,
    String refreshToken,
    UserInfo user,
    boolean requiresMfa
)
```

---

## M2 - Cuentas y Fondos (`/api/v1/funds/**`, `/api/v1/accounts/**`)

Todos los endpoints exigen JWT, salvo `/actuator/**`, `/v3/api-docs/**` y `/swagger-ui/**`. El claim `roles` es una lista de strings y acepta `ADMINISTRADOR` con o sin el prefijo `ROLE_`.

### Contratos Criticos para M5 (Saga de Ordenes)

```mermaid
sequenceDiagram
    participant M5 as M5 Ordenes
    participant M2 as M2 Fondos
    participant RMQ as RabbitMQ

    Note over M5,M2: Reserva de efectivo (Comando sincrono REST)
    M5->>M2: POST /api/v1/funds/reservations {orderId, userId, amount, idempotencyKey}
    M2->>M2: Validar saldo disponible >= amount
    M2->>M2: Crear Reservation (PENDING) + mover amount a RESERVED
    M2-->>M5: 201 {reservationId, status=PENDING}

    Note over M5,M2: Confirmar reserva (tras ejecucion exitosa, total o parcial)
    M5->>M2: POST /api/v1/funds/reservations/{id}/confirm {executionId, amount}
    M2->>M2: Marcar Reservation CONFIRMED y guardar execution_id
    M2->>M2: Descontar RESERVED y devolver el sobrante a AVAILABLE
    M2->>M2: Crear Movement (DEBITO_COMPRA) y LIBERACION del sobrante
    M2-->>M5: 200 {status=CONFIRMED}

    Note over M5,M2: Liberar reserva (cancelacion/rechazo)
    M5->>M2: POST /api/v1/funds/reservations/{id}/release {reason}
    M2->>M2: Marcar Reservation RELEASED, mover RESERVED->AVAILABLE
    M2-->>M5: 200 {status=RELEASED}

    Note over M5,M2: Consulta saldo o detalle de reserva
    M5->>M2: GET /api/v1/accounts/{userId}/balance
    M2-->>M5: 200 {available, reserved, total}
    M5->>M2: GET /api/v1/funds/reservations/{id}
    M2-->>M5: 200 {reservationId, status, amount, available, reserved, total}
```

| Metodo | Endpoint | Quien | Codigos | Descripcion |
|--------|----------|-------|---------|-------------|
| `POST` | `/funds/deposits` | `ADMINISTRADOR` | 201, 400, 403, 404, 409 | Acredita fondos; requiere `Idempotency-Key` |
| `POST` | `/funds/withdrawals` | Dueno | 201, 400, 403, 404, 409, 422 | Debita saldo disponible; requiere `Idempotency-Key` |
| `POST` | `/funds/reservations` | Dueno | 201, 400, 403, 404, 409, 422 | Crea la reserva de efectivo |
| `GET` | `/funds/reservations/{id}` | Dueno o `ADMINISTRADOR` | 200, 403, 404 | Detalle y estado de la reserva |
| `POST` | `/funds/reservations/{id}/confirm` | Dueno | 200, 400, 403, 404, 409, 422 | Confirma la ejecucion total o parcial |
| `POST` | `/funds/reservations/{id}/release` | Dueno | 200, 400, 403, 404, 409 | Libera los fondos reservados |
| `GET` | `/accounts/{userId}/balance` | Dueno o `ADMINISTRADOR` | 200, 403, 404 | Consulta saldos |
| `GET` | `/accounts/{userId}/movements` | Dueno o `ADMINISTRADOR` | 200, 400, 403, 404 | Historial paginado con filtros |

### Reglas de idempotencia

| Operacion | Clave | Comportamiento |
|-----------|-------|----------------|
| Deposito | `Idempotency-Key` (`DEP:`) | Mismos datos devuelven el movimiento original; datos distintos responden 409 |
| Retiro | `Idempotency-Key` (`RET:`) | Mismos datos devuelven el movimiento original; datos distintos responden 409 |
| Reserva | Cabecera y/o `idempotencyKey` del cuerpo (`RES:`) | Si vienen ambas y no coinciden, 400; repetir la misma orden y monto devuelve la reserva original |
| Confirmacion | `executionId` (`CNF:`) | Repetir con el mismo `executionId` devuelve 200; con otro responde 409 |
| Venta | `orderId` (`VTA:`) | Un solo `CREDITO_VENTA` por orden |

Los errores usan `application/problem+json` con `{timestamp, status, error, message, path, traceId}`, donde `traceId` es el `X-Correlation-ID`.

### Eventos que Publica M2

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `FondosReservados` | `m2.fondos.reservados` | `{reservationId, orderId, userId, amount}` | M5 |
| `FondosConfirmados` | `m2.fondos.confirmados` | `{reservationId, executionId, amount}` | M5 |
| `FondosLiberados` | `m2.fondos.liberados` | `{reservationId, reason}` | M5 |
| `MovimientoCreado` | `m2.movimiento.creado` | `{movementId, userId, type, amount, balance}` | M6, M8 |

`reason` es el motivo del evento (`OrdenCancelada` o `OrdenRechazada` por defecto) o `EXPIRADA`. El exchange es `acciones.ud` y la routing key es igual al `eventType`.

### Eventos que Consume M2

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Si `side=SELL` y trae `userId`, acredita la venta; si no, confirma la reserva de `orderId` |
| `OrdenCancelada` | M5 | Libera la reserva con el motivo del evento |
| `OrdenRechazada` | M5 | Libera la reserva con el motivo del evento |
| `SuscripcionActivada` | M10 | Marca el evento como procesado y lo registra en log; no mueve dinero |

Campos opcionales de `OrdenEjecutada`:

| Campo | Uso |
|-------|-----|
| `orderId` | Obligatorio para ubicar la reserva |
| `executionId` | Obligatorio para confirmar; se guarda en `reserva.execution_id` |
| `totalAmount` | Obligatorio para confirmar; monto realmente ejecutado |
| `side` | `SELL` activa la acreditacion de venta |
| `userId` | Cuenta que recibe el credito cuando `side=SELL` |
| `fills` | Se acepta y se ignora |

La cola `m2.movimientos` se enlaza al exchange `acciones.ud` con las cuatro routing keys. Los fallos tecnicos se reintentan 3 veces y terminan en `m2.movimientos.dlq` (DLX `acciones.ud.dlx`). Los eventos duplicados se descartan con la tabla `evento_procesado`.

---

## M3 - Catalogo de Mercados (`/api/v1/catalog/**`, `/api/v1/instruments/**`)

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

### Eventos que Publica M3

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `InstrumentoCreado` | `m3.instrumento.creado` | `{symbol, name, market, currency, lotSize}` |
| `InstrumentoActualizado` | `m3.instrumento.actualizado` | `{symbol, changes}` |
| `MercadoCreado` | `m3.mercado.creado` | `{mic, name, timezone, tradingHours}` |

---

## M4 - Datos de Mercado (`/api/v1/market/**`, `/api/v1/quotes/**`)

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/quotes/latest?symbols=AAPL,TSLA` | Ultima cotizacion (cache Redis) |
| `GET` | `/quotes/{symbol}` | Cotizacion detallada + cambio % |
| `GET` | `/quotes/{symbol}/history` | Historico (parametros: from, to, interval) |
| `GET` | `/market/hours?market=NYSE` | Horarios de mercado (abierto/cerrado/pre/post) |
| `GET` | `/market/status` | Estado global de mercados |
| `WS` | `/market/ws/quotes` | WebSocket tiempo real (STOMP over WS) |

### Integracion Alpaca (Interno)

```mermaid
flowchart LR
    ALPACA["Alpaca IEX Feed\n(WebSocket / REST)"]
    ADAPTER["AlpacaMarketDataAdapter\n(WebClient + Resilience4j)"]
    CACHE[("Redis Cache\nTTL: 1s - 1min\nKey: quote:{symbol}")]
    M4_API["M4 REST API\n/quotes/**"]
    WS["WebSocket\n/market/ws/quotes"]

    ALPACA --> ADAPTER
    ADAPTER --> CACHE
    CACHE --> M4_API
    ADAPTER --> WS

    classDef ext fill:#f2f2f2,stroke:#777;
    classDef ada fill:#e8f1ff,stroke:#365f91;
    classDef ch fill:#fff3d6,stroke:#b58b27;
    classDef api fill:#ecfdf5,stroke:#10b981;

    class ALPACA ext;
    class ADAPTER ada;
    class CACHE ch;
    class M4_API,WS api;
```

---

## M5 - Ordenes y Ejecucion (`/api/v1/orders/**`, `/api/v1/executions/**`)

### Flujo Critico: Compra/Venta (Saga Core)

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

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/orders` | Crear orden (idempotencyKey obligatorio) |
| `GET` | `/orders/{orderId}` | Detalle orden + ejecuciones |
| `GET` | `/orders` | Listar ordenes usuario (filtros: status, symbol, date) |
| `POST` | `/orders/{orderId}/cancel` | Cancelar orden pendiente |
| `GET` | `/executions/{executionId}` | Detalle ejecucion |
| `GET` | `/orders/{orderId}/fills` | Fills (ejecuciones parciales) |

### Eventos que Publica M5

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `OrdenCreada` | `m5.orden.creada` | `{orderId, userId, symbol, side, qty, type}` | M8 |
| `OrdenEjecutada` | `m5.orden.ejecutada` | `{orderId, executionId, fills[], totalAmount}` | M2, M6, M8, M10 |
| `OrdenCancelada` | `m5.orden.cancelada` | `{orderId, reason}` | M2, M6, M8 |
| `OrdenRechazada` | `m5.orden.rechazada` | `{orderId, reason, brokerError}` | M2, M6, M8 |

### Eventos que Consume M5

| Evento | Origen | Accion |
|--------|--------|--------|
| `FondosConfirmados` | M2 | Continuar saga |
| `PosicionesActualizadas` | M6 | Confirmar saga |
| `SuscripcionActivada` | M10 | Habilitar trading premium |

---

## M6 - Portafolio (`/api/v1/portfolio/**`, `/api/v1/positions/**`)

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/portfolio/{userId}` | Portafolio completo (posiciones + valoracion total) |
| `GET` | `/positions/{userId}` | Lista posiciones (solo simbolos con qty > 0) |
| `GET` | `/positions/{userId}/{symbol}` | Detalle posicion (qty, avgCost, currentPrice, P&L) |
| `POST` | `/positions/reservations` | Reservar acciones para venta (M5) |
| `POST` | `/positions/reservations/{id}/release` | Liberar reserva (M5) |
| `POST` | `/positions/updates` | Actualizar tras ejecucion (M5) |
| `GET` | `/portfolio/{userId}/performance` | Rendimiento historico (TWR, MWR) |

### Eventos que Consume M6

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Actualizar posiciones (BUY: +qty, SELL: -qty) |
| `PosicionesReservadas` | M5 (cmd) | Bloquear qty para venta |

---

## M8 - Notificaciones y Alertas (`/api/v1/alerts/**`, `/api/v1/notifications/**`)

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/notifications` | Listar notificaciones usuario (paginado, filtros) |
| `PATCH` | `/notifications/{id}/read` | Marcar como leida |
| `POST` | `/alerts/price` | Crear alerta de precio (symbol, targetPrice, condition) |
| `GET` | `/alerts/price` | Listar alertas usuario |
| `DELETE` | `/alerts/price/{id}` | Eliminar alerta |
| `POST` | `/notifications/test-email` | Enviar email de prueba (dev) |

### Eventos que Consume M8

| Evento | Origen | Template Email | Notificacion In-App |
|--------|--------|----------------|---------------------|
| `UsuarioRegistrado` | M1 | Bienvenida + MFA | Si |
| `OrdenCreada` | M5 | Confirmacion orden | Si |
| `OrdenEjecutada` | M5 | Ejecucion + detalles | Si |
| `OrdenCancelada` | M5 | Cancelacion | Si |
| `OrdenRechazada` | M5 | Rechazo + motivo | Si |
| `SuscripcionActivada` | M10 | Bienvenida Premium | Si |
| `SuscripcionCancelada` | M10 | Fin suscripcion | Si |
| `PagoFallido` | M10 | Reintento pago | Si |
| `AlertaPrecioDisparada` | M8 (interno) | Alerta precio | Si |

---

## M10 - Suscripciones y Pagos (`/api/v1/billing/**`, `/api/v1/subscriptions/**`)

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/billing/plans` | Listar planes (FREE, PRO, PREMIUM) |
| `POST` | `/subscriptions` | Crear suscripcion (Stripe Checkout Session) |
| `GET` | `/subscriptions/me` | Suscripcion actual usuario |
| `POST` | `/subscriptions/{id}/cancel` | Cancelar suscripcion |
| `POST` | `/billing/webhook/stripe` | **Webhook Stripe** (firma verificada) |
| `GET` | `/billing/invoices` | Facturas usuario |

### Eventos que Publica M10

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `SuscripcionActivada` | `m10.suscripcion.activada` | `{userId, planId, stripeSubscriptionId}` |
| `SuscripcionCancelada` | `m10.suscripcion.cancelada` | `{userId, planId, canceledAt}` |
| `PagoFallido` | `m10.pago.fallido` | `{userId, invoiceId, attempt, nextRetry}` |

---

## Esquema de Eventos Comun (acciones-common)

```java
// Evento base
record DomainEvent(
    String eventId,           // UUID
    String eventType,         // Nombre completo: m5.orden.ejecutada
    Instant occurredAt,       // ISO-8601 UTC
    String aggregateId,       // ID de la entidad raiz (orderId, userId)
    String correlationId,     // Para trazar saga completa
    Map<String, Object> payload // Payload tipado por evento
)

// Ejemplos payloads tipados
record OrdenEjecutadaPayload(
    Long orderId,
    String executionId,
    List<Fill> fills,         // {price, qty, timestamp}
    BigDecimal totalAmount,
    String currency
) implements DomainEventPayload

record UsuarioRegistradoPayload(
    Long userId,
    String email,
    String tipoUsuario        // INVERSIONISTA, COMISIONISTA, etc.
) implements DomainEventPayload
```

---

## Convenciones de Contratos

| Convencion | Regla |
|------------|-------|
| **Versionado** | `/api/v1/` en path. Cambios breaking -> `/api/v2/` |
| **Idempotencia** | Header `Idempotency-Key` obligatorio en POST/PATCH mutantes |
| **Paginacion** | `page` (0-based), `size` (default 20, max 100), response: `Page<T>` |
| **Filtros** | Query params: `filter[field]=value`, `sort=field,asc` |
| **Errores** | RFC 7807 ProblemDetail: `{timestamp, status, error, message, path, traceId}` |
| **Trazabilidad** | Header `X-Correlation-ID` propagado en toda la cadena |
| **Seguridad** | JWT Bearer token en `Authorization` (excepto `/auth/**`, `/actuator/**`) |

---

## Documentacion OpenAPI

Cada servicio expone:
- `GET /v3/api-docs` -> JSON OpenAPI 3.1
- `GET /swagger-ui.html` -> UI interactiva

Generar cliente TypeScript:
```bash
npx @openapitools/openapi-generator-cli generate \
  -i http://localhost:8081/v3/api-docs \
  -g typescript-axios \
  -o ./frontend/src/api/m1
```

---

## Enlaces Relacionados

- [Arquitectura General](Arquitectura-General)
- [Despliegue e Infraestructura](Despliegue-Infraestructura)
- [M1 Identidad y Accesos](Microservicios/M1-Identidad-y-Accesos)
- [M2 Cuentas y Fondos](Microservicios/M2-Cuentas-y-Fondos)
- [M3 Catalogo de Mercados](Microservicios/M3-Catalogo-Mercados)
- [M4 Datos de Mercado](Microservicios/M4-Datos-Mercado)
- [M5 Ordenes y Ejecucion](Microservicios/M5-Ordenes-Ejecucion)
- [M6 Portafolio](Microservicios/M6-Portafolio)
- [M8 Notificaciones y Alertas](Microservicios/M8-Notificaciones-Alertas)
- [M10 Suscripciones y Pagos](Microservicios/M10-Suscripciones-Pagos)