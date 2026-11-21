# Contratos REST y Eventos - Acciones UD Backend

> **Version**: 1.1 | **Actualizado**: 2026-11-16 | **Base Path**: `/api/v1/**` via Gateway (8080) | **Base**: SAD v0.2 (23/10/2026) + Diccionario v1.1 (30/10/2026)

---

## Resumen de Endpoints por Servicio

| Servicio | Prefijo | Puerto Interno | BD Propietaria | Descripcion |
|----------|---------|----------------|----------------|-------------|
| **M1 Identidad** | `/auth/**`, `/users/**` | 8081 | `identidad_db` | Registro, login, MFA, tokens, roles, estados de usuario |
| **M2 Cuentas/Fondos** | `/funds/**`, `/accounts/**` | 8082 | `fondos_db` | Saldos, reservas, movimientos, cuentas corretaje Alpaca |
| **M3 Catalogo** | `/catalog/**`, `/instruments/**` | 8083 | `catalogo_db` | Mercados, sectores, acciones, validacion simbolos |
| **M4 Datos Mercado** | `/market/**`, `/quotes/**` | 8084 | `mercado_db` + Redis | Cotizaciones, horarios, feriados, WebSocket tiempo real |
| **M5 Ordenes** | `/orders/**`, `/executions/**` | 8085 | `ordenes_db` | Ciclo vida ordenes, ejecucion Alpaca, comisiones |
| **M6 Portafolio** | `/portfolio/**`, `/positions/**` | 8086 | `portafolio_db` | Posiciones, valoracion, reservas acciones |
| **M8 Notificaciones** | `/alerts/**`, `/notifications/**` | 8088 | `avisos_db` | Correos, in-app, alertas precio, reportes mensuales |
| **M10 Suscripciones y Pagos** | `/payments/**`, `/subscriptions/**`, `/watchlist/**` | 8090 | `pagos_db` | Plan Premium, Stripe Checkout, webhooks, recibos, entitlement premium, watchlist |

---

## M1 - Identidad y Accesos (`/api/v1/auth/**`, `/api/v1/users/**`)

### Autenticacion y Registro

| Metodo | Endpoint | Descripcion | Request | Response |
|--------|----------|-------------|---------|----------|
| `POST` | `/auth/register` | Registro usuario (estado PENDIENTE_VERIFICACION) | `RegisterUserRequest` | `201 {id, correo}` |
| `POST` | `/auth/login` | Inicio sesion (inicia MFA) | `LoginRequest` | `200 {requiresMfa, userId}` |
| `POST` | `/auth/mfa/verify` | Verificar codigo MFA (6 digitos, TTL 5 min) | `MfaVerifyRequest` | `200 {accessToken, refreshToken, user}` |
| `POST` | `/auth/refresh` | Renovar access token | `RefreshRequest` | `200 {accessToken}` |
| `POST` | `/auth/logout` | Cerrar sesion (revoca refresh) | `RefreshRequest` | `200 {message}` |

### Gestion de Usuarios (Autenticado - JWT requerido)

| Metodo | Endpoint | Descripcion | Roles |
|--------|----------|-------------|-------|
| `GET` | `/users/me` | Perfil usuario actual | ANY_AUTHENTICATED |
| `GET` | `/users/{id}` | Detalle usuario | ADMINISTRADOR |
| `GET` | `/users` | Listar usuarios (paginado) | ADMINISTRADOR |
| `PATCH` | `/users/{id}/roles` | Asignar roles (INVERSIONISTA, ADMINISTRADOR, DIRECTIVO, COMISIONISTA, CUMPLIMIENTO) | ADMINISTRADOR |
| `PATCH` | `/users/{id}/estado` | Cambiar estado (ACTIVO / OPERACIONES_RESTRINGIDAS / BLOQUEADO) | ADMINISTRADOR |

Estados de usuario (SAD RF-81): `PENDIENTE_VERIFICACION`, `ACTIVO`, `OPERACIONES_RESTRINGIDAS`, `BLOQUEADO`. No hay borrado físico; la baja se hace con estado `BLOQUEADO`.

### DTOs Principales

```java
// RegisterUserRequest
record RegisterUserRequest(
    String correo,
    String password,
    String nombres,
    String apellidos,
    String tipoDocumento,      // CC, CE, PASAPORTE, PPT
    String numeroDocumento,
    String telefono,
    String nivelInversionista, // PRINCIPIANTE, EXPERIMENTADO
    boolean solicitaReporteMensual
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

// UserInfo
record UserInfo(
    Long id,
    String correo,
    String nombres,
    String apellidos,
    Set<String> roles,
    String estadoUsuario,
    boolean solicitaReporteMensual
)
```

---

## M2 - Cuentas y Fondos (`/api/v1/funds/**`, `/api/v1/accounts/**`)

### Contratos Criticos para M5 (Saga de Ordenes)

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/funds/reservations` | Crear reserva efectivo (M5 -> M2, idempotente) |
| `POST` | `/funds/reservations/{id}/confirm` | Confirmar reserva (tras ejecucion exitosa) |
| `POST` | `/funds/reservations/{id}/release` | Liberar reserva (cancelacion/rechazo) |
| `GET` | `/accounts/{userId}/balance` | Consultar saldos (disponible, reservado, total) |
| `GET` | `/accounts/{userId}/movements` | Historial movimientos (paginado, filtros) |
| `POST` | `/funds/deposits` | Registrar deposito (admin) |
| `POST` | `/funds/withdrawals` | Solicitar retiro (usuario) |
| `GET` | `/funds/reservations/{id}` | Detalle reserva |

### Eventos que Publica M2

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `FondosReservados` | `m2.fondos.reservados` | `{reservationId, orderId, userId, amount}` | M5 |
| `FondosConfirmados` | `m2.fondos.confirmados` | `{reservationId, executionId, amount}` | M5 |
| `FondosLiberados` | `m2.fondos.liberados` | `{reservationId, reason}` | M5 |
| `MovimientoCreado` | `m2.movimiento.creado` | `{movementId, userId, type, amount, balance}` | M8, M6 |

### Eventos que Consume M2

| Evento | Origen | Accion |
|--------|--------|--------|
| `OrdenEjecutada` | M5 | Confirmar reserva automatica |
| `OrdenCancelada` | M5 | Liberar reserva |
| `OrdenRechazada` | M5 | Liberar reserva |
| `SuscripcionActivada` | M10 | Gestion informativa (cobro recurrente gestionado por Stripe en M10) |

---

## M3 - Catalogo de Mercados (`/api/v1/catalog/**`, `/api/v1/instruments/**`)

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/catalog/markets` | Listar mercados (NYSE, NASDAQ) |
| `GET` | `/catalog/markets/{mic}` | Detalle mercado (timezone, moneda, pais) |
| `GET` | `/instruments` | Buscar acciones (filtros: symbol, market, sector, enabled) |
| `GET` | `/instruments/{symbol}` | Detalle instrumento (metadatos, lotSize, tickSize) |
| `GET` | `/instruments/{symbol}/tradable` | Verificar si operable hoy (habilitado + mercado habilitado) |
| `POST` | `/catalog/markets` | Crear mercado (ADMIN) |
| `POST` | `/instruments` | Crear instrumento (ADMIN) |
| `PATCH` | `/instruments/{symbol}` | Actualizar metadatos (ADMIN) |

M3 es propietario de `catalogo_db` con tablas: `MERCADO`, `SECTOR`, `ACCION`. Los horarios y feriados pertenecen a M4; M4 obtiene la zona horaria de M3 por contrato.

### Eventos que Publica M3

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `InstrumentoCreado` | `m3.instrumento.creado` | `{symbol, name, market, currency, lotSize, sector}` |
| `InstrumentoActualizado` | `m3.instrumento.actualizado` | `{symbol, changes}` |
| `MercadoCreado` | `m3.mercado.creado` | `{mic, name, timezone, tradingHours}` |
| `MercadoActualizado` | `m3.mercado.actualizado` | `{mic, changes}` |

---

## M4 - Datos de Mercado (`/api/v1/market/**`, `/api/v1/quotes/**`)

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/quotes/latest?symbols=AAPL,TSLA` | Ultima cotizacion (cache Redis) |
| `GET` | `/quotes/{symbol}` | Cotizacion detallada (price, bid, ask, change, changePct, volume, timestamp) |
| `GET` | `/quotes/{symbol}/history` | Historico (parametros: from, to, interval) |
| `GET` | `/market/hours?market=NYSE` | Horarios de mercado (abierto/cerrado/pre/post) |
| `GET` | `/market/status` | Estado global de mercados (sin parametro) o estado de mercado especifico |
| `WS` | `/api/v1/market/ws/quotes` o `/market/ws/quotes` | WebSocket tiempo real (STOMP over WS/SockJS, endpoint `/app/quotes/**`, topic `/topic/quotes`) |

#### Especificación WebSocket STOMP (M4)
- **Protocolo de Transporte**: WebSocket con soporte fallback SockJS.
- **Ruta de handshake**: `/api/v1/market/ws/quotes` (enrutada transparentemente por el API Gateway a M4).
- **Destino de suscripción de cotizaciones**: `/topic/quotes` (broadcast periódico cada 15 segundos y bajo actualización).
- **Comandos de aplicación**:
  - `/app/quotes/subscribe/{symbols}`: Suscribe la sesión a cotizaciones de símbolos específicos separados por coma (e.g. `AAPL,MSFT,NVDA`).
  - `/app/quotes/unsubscribe`: Cancela la suscripción de la sesión.
- **Formato del payload de cotización**:
  ```json
  {
    "symbol": "AAPL",
    "price": 224.23,
    "bid": 224.20,
    "ask": 224.25,
    "change": 1.50,
    "changePct": 0.67,
    "volume": 45120300,
    "timestamp": "2026-11-20T14:00:00Z"
  }
  ```
- **Intervalos admitidos en histórico (`/quotes/{symbol}/history`)**: `1m`, `5m`, `15m`, `1h`, `1d`. Límites: máximo 1000 registros por consulta; paginación y ventanas temporales validadas contra zona `America/New_York`.

M4 es propietario de `mercado_db` con tablas: `HORARIO_MERCADO`, `FERIADO_MERCADO`. Los datos de cotizacion viven en caché Redis (no series en PostgreSQL v1.1). M4 valida simbolos contra M3 vía REST (`CatalogoRestClient`).

### Integracion Alpaca (Interno)

M4 implementa `MarketDataProvider` con Alpaca Market Data (IEX feed). Proveedor complementario intercambiable por configuración. Ningún otro servicio consume directamente la base o caché privado de M4; obtienen datos mediante su contrato.

### Eventos que Publica M4

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `MercadoAbierto` | `m4.mercado.abierto` | `{market, instant}` | M5, M8 |
| `MercadoCerrado` | `m4.mercado.cerrado` | `{market, instant}` | M5, M8 |
| `MercadoHorarioCambiado` | `m4.mercado.horario.cambiado` | `{market, cambios}` | M5, M8 |

### Eventos que Consume M4

| Evento | Origen | Accion |
|--------|--------|--------|
| `InstrumentoCreado` | M3 | Sincronizar catalogo local para validacion de simbolos |
| `InstrumentoActualizado` | M3 | Actualizar metadatos cacheados |

---

## M5 - Ordenes y Ejecucion (`/api/v1/orders/**`, `/api/v1/executions/**`)

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `POST` | `/orders` | Crear orden (Idempotency-Key obligatorio) |
| `GET` | `/orders/{orderId}` | Detalle orden + ejecuciones |
| `GET` | `/orders` | Listar ordenes usuario (filtros: status, symbol, date) |
| `POST` | `/orders/{orderId}/cancel` | Cancelar orden pendiente |
| `GET` | `/executions/{executionId}` | Detalle ejecucion |
| `GET` | `/orders/{orderId}/fills` | Fills (ejecuciones parciales) |
| `GET` | `/executions/summary` | Resumen G/P bruta, comisiones compra, comisiones venta (RF-65, RF-66) |

### Eventos que Publica M5

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `OrdenCreada` | `m5.orden.creada` | `{orderId, userId, symbol, side, qty, type}` | M8 |
| `OrdenEjecutada` | `m5.orden.ejecutada` | `{orderId, executionId, fills[], totalAmount}` | M2, M6, M8 |
| `OrdenCancelada` | `m5.orden.cancelada` | `{orderId, reason}` | M2, M6, M8 |
| `OrdenRechazada` | `m5.orden.rechazada` | `{orderId, reason, brokerError}` | M2, M6, M8 |

---

## M6 - Portafolio (`/api/v1/portfolio/**`, `/api/v1/positions/**`)

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/portfolio/{userId}` | Portafolio completo (posiciones + valoracion total) |
| `GET` | `/positions/{userId}` | Lista posiciones (qty > 0) |
| `GET` | `/positions/{userId}/{symbol}` | Detalle posicion (qty, avgCost, currentPrice, P&L) |
| `POST` | `/positions/reservations` | Reservar acciones para venta (M5) |
| `POST` | `/positions/reservations/{id}/release` | Liberar reserva (M5) |
| `POST` | `/positions/updates` | Actualizar tras ejecucion (M5, idempotente) |

---

## M8 - Notificaciones y Alertas (`/api/v1/alerts/**`, `/api/v1/notifications/**`)

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/notifications?page=&size=&unreadOnly=` | Listar notificaciones usuario (paginado) |
| `GET` | `/notifications/unread-count` | Contar no leidas |
| `PATCH` | `/notifications/{id}/read` | Marcar como leida (idempotente) |
| `GET` | `/notifications/preferences` | Consultar preferencias |
| `PATCH` | `/notifications/preferences` | Modificar una preferencia |
| `GET` | `/notifications/markets` | Mercados suscritos |
| `POST` | `/notifications/markets/{market}` | Suscribirse a avisos de mercado |
| `DELETE` | `/notifications/markets/{market}` | Desuscribirse |
| `GET` | `/alerts/price` | Listar alertas de precio |
| `POST` | `/alerts/price` | Crear alerta (Idempotency-Key obligatorio) |
| `DELETE` | `/alerts/price/{id}` | Desactivar alerta propia |

### Eventos que Consume M8

| Evento | Origen | Accion |
|--------|--------|--------|
| `UsuarioRegistrado` | M1 | Correo bienvenida + MFA (fuera del centro de notificaciones) |
| `MFA Solicitado` | M1 | Correo codigo MFA |
| `Verificacion Solicitada` | M1 | Correo verificacion |
| `Recuperacion Solicitada` | M1 | Correo recuperacion |
| `OrdenCreada` | M5 | Notificacion in-app |
| `OrdenEjecutada` | M5 | Notificacion in-app + email |
| `OrdenCancelada` | M5 | Notificacion in-app |
| `OrdenRechazada` | M5 | Notificacion in-app |
| `MercadoAbierto` | M4 | Aviso a suscritos |
| `MercadoCerrado` | M4 | Aviso a suscritos |
| `SuscripcionActivada` | M10 | Notificacion de suscripcion (el premium se verifica con el entitlement de M10) |
| `SuscripcionCancelada` | M10 | Notificacion y desactivacion de alertas premium |
| `SuscripcionVencida` | M10 | Notificacion y desactivacion de alertas premium |
| `PagoFallido` | M10 | Notificacion de suscripcion |

---

## M10 - Suscripciones y Pagos (`/api/v1/payments/**`, `/api/v1/subscriptions/**`, `/api/v1/watchlist/**`)

Requerimientos: RF-59, RF-60, RF-61 y RF-62 (Should). Un solo plan pago, `PREMIUM`, de USD 12 al mes o USD 120 al año, cobrado con Stripe en modo de prueba. El detalle esta en [M10 Suscripciones y Pagos](Microservicios/M10-Suscripciones-Pagos).

### Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/payments/plans` | Plan Premium con sus precios mensual y anual (publico) |
| `POST` | `/subscriptions` | Iniciar suscripcion: crea la Stripe Checkout Session (`Idempotency-Key` obligatorio) |
| `GET` | `/subscriptions/me` | Estado premium y suscripcion actual del usuario |
| `POST` | `/subscriptions/{id}/cancel` | Programar la cancelacion al final del periodo pagado |
| `POST` | `/subscriptions/{id}/change-plan` | Cambiar entre intervalo mensual y anual |
| `GET` | `/payments/invoices` | Recibos del usuario (paginado) |
| `POST` | `/payments/webhook/stripe` | Webhook de Stripe (firma verificada, publico) |
| `GET` | `/watchlist` | Watchlist del usuario premium con el ultimo precio de M4 |
| `POST` | `/watchlist/items` | Agregar un simbolo del catalogo de M3 |
| `DELETE` | `/watchlist/items/{symbol}` | Quitar un simbolo |
| `GET` | `/internal/subscriptions/{userId}/entitlement` | `{active, validUntil}` para M8, con el token compartido `M10_INTERNAL_TOKEN` = `M8_SERVICE_TOKEN` (no pasa por el gateway) |

### Eventos que Publica M10

Sobre con `source: "M10"`.

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `SuscripcionActivada` | `m10.suscripcion.activada` | `{userId, planId, interval, stripeSubscriptionId, validUntil}` | M2, M8 |
| `SuscripcionCancelada` | `m10.suscripcion.cancelada` | `{userId, planId, canceledAt}` | M8 |
| `SuscripcionVencida` | `m10.suscripcion.vencida` | `{userId, planId, expiredAt, reason}` | M8 |
| `PagoFallido` | `m10.pago.fallido` | `{userId, invoiceId, attempt, nextRetry}` | M8 |

M10 no consume eventos en esta version.

---

## Esquema de Eventos Comun

```java
// Sobre del evento (JSON en mensaje AMQP)
record DomainEventEnvelope(
    String eventId,           // UUID estable
    String eventType,         // m5.orden.ejecutada
    Instant occurredAt,       // ISO-8601 UTC
    String source,            // m1, m2, m3, m4, m5, m8, m10
    Map<String, Object> payload // Datos del contrato
)

// Ejemplo: m2.movimiento.creado
{ "eventId": "uuid", "eventType": "m2.movimiento.creado", "occurredAt": "2026-11-16T16:00:00Z", "source": "m2", "payload": { "movementId": 10, "userId": 42, "type": "DEBITO_COMPRA", "amount": 1500.00, "balance": 3500.00 } }
```

---

## Convenciones de Contratos

| Convencion | Regla |
|------------|-------|
| **Versionado** | `/api/v1/` en path. Cambios breaking -> `/api/v2/` |
| **Idempotencia** | Header `Idempotency-Key` obligatorio en POST/PATCH mutantes (prefijos `DEP:`, `RET:`, `RES:`, `CNF:`, 409 si cambia el contenido) |
| **Paginacion** | `page` (0-based), `size` (default 20, max 100) |
| **Errores** | RFC 9457 Problem Details for HTTP APIs (supera RFC 7807): `{type, title, status, detail, instance, traceId}` |
| **Trazabilidad** | Header `X-Correlation-ID` propagado en toda la cadena |
| **Seguridad** | JWT Bearer token en `Authorization` (excepto `/auth/**`, `/actuator/health`) |
| **Eventos** | Exchange topic durable `acciones.ud`. Formato `DomainEventEnvelope<T>` con `schemaVersion` y sin deserializacion Java insegura. |

---

## Documentacion OpenAPI

Cada servicio expone:
- `GET /v3/api-docs` -> JSON OpenAPI 3.1
- `GET /swagger-ui.html` -> UI interactiva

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