# M10 - Suscripciones y Pagos

> **Version**: 0.2 | **Actualizado**: 2026-11-21 | **Estado**: Esqueleto, diseño alineado al documento de requerimientos v0.2 | **Puerto**: 8090 | **BD**: `pagos_db` | **Requerimientos**: RF-59, RF-60, RF-61, RF-62

---

## Responsabilidad

M10 gestiona la suscripción premium de Acciones UD y las funciones que dependen de ella. Cobra con Stripe en modo de prueba (Checkout y webhooks), lleva el estado de la suscripción de cada usuario, sus recibos y su watchlist, e informa a los demás servicios si un usuario es premium. Es propietario exclusivo de `pagos_db`.

Hay un solo plan pago, **Premium**, que se cobra USD 12 al mes o USD 120 al año. Un usuario sin suscripción vigente usa el plan gratuito, que no necesita ningún registro en M10.

---

## Alcance

Solo se incluyen requerimientos Must y Should del documento de requerimientos v0.2.

| ID | Requerimiento | Prioridad | Cómo lo cubre M10 |
|----|---------------|-----------|-------------------|
| RF-59 | Suscripción premium con Stripe | Should | Stripe Checkout en modo de prueba, con intervalo mensual o anual. Los webhooks de Stripe activan, renuevan y vencen la suscripción. |
| RF-60 | Habilitación de funcionalidades premium | Should | `GET /subscriptions/me` le dice al frontend si el usuario es premium, y el frontend muestra la invitación a suscribirse cuando no lo es. M8 consulta el contrato interno de entitlement antes de crear o evaluar alertas. La watchlist exige premium. |
| RF-61 | Listas de observación (watchlist) | Should | Agregar y quitar acciones del catálogo de M3 y verlas con el último precio de M4. Las alertas por activo se crean en M8 (`POST /api/v1/alerts/price`). |
| RF-62 | Gestión de la suscripción | Should | Consultar el estado y los recibos, cancelar y cambiar entre mensual y anual. |

**Requerimientos de otros módulos que dependen de M10:**
- **RF-01 (M1, Must):** el registro ofrece la opción premium. Como el Checkout necesita el JWT del usuario, el frontend inicia el Checkout después del primer inicio de sesión si el usuario marcó la opción. M1 no cambia.
- **RF-54 (M8, Should):** las alertas de precio son solo para usuarios premium. M8 lo verifica con el entitlement de M10.

**No funcionales que aplican:** RNF-06 (tolerancia a fallos de Stripe, M3 y M4), RNF-10 (validación de entradas y errores sin información interna), RNF-11 (claves de Stripe en variables de entorno), RNF-13 (transacciones e idempotencia), RNF-14 (montos `NUMERIC(19,2)` en USD con HALF_UP), RNF-15 (instantes en UTC) y RNF-16 (sin borrado físico de suscripciones ni recibos).

**Fuera de alcance:**
- RF-63 (Won't Have): cobros reales y facturación fiscal. Los recibos son los de Stripe en modo de prueba y no tienen valor fiscal.
- Periodos de prueba gratuitos, cupones y más de un plan pago. El documento de requerimientos no los pide.
- Portal de clientes de Stripe. RF-62 se cubre con endpoints propios.
- Rol `PREMIUM` en M1 y creación del cliente de Stripe al registrarse. M1 no publica `UsuarioRegistrado` ni tiene ese rol. El estado premium vive solo en M10, y el cliente de Stripe se crea en el primer Checkout.

---

## Plan Premium

| Plan | Intervalo | Precio | Moneda | `lookup_key` del precio en Stripe |
|------|-----------|--------|--------|-----------------------------------|
| `PREMIUM` | `MENSUAL` | 12.00 | USD | `acciones_ud_premium_mensual` |
| `PREMIUM` | `ANUAL` | 120.00 | USD | `acciones_ud_premium_anual` |

- **Funciones premium:** watchlist (RF-61) y alertas de precio (RF-54).
- **Plan gratuito:** todo lo demás. No se guarda en M10.
- Los dos precios se crean una sola vez en Stripe con esos `lookup_key`. M10 guarda en su catálogo el monto y el `lookup_key`, y obtiene el `price_id` de Stripe por `lookup_key`, así que no hace falta una variable de entorno por precio.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m10suscripcionespagos.domain"]
        PLAN["Plan<br/>id, codigo, nombre, descripcion, activo"]
        PRECIO["PrecioPlan<br/>id, planId, intervalo, monto, moneda, stripeLookupKey, activo"]
        CLIENTE["ClienteStripe<br/>userId, stripeCustomerId"]
        SESION["SesionCheckout<br/>id, userId, precioPlanId, stripeSessionId, url, estado, expiraEn"]
        SUSC["Suscripcion<br/>id, userId, precioPlanId, stripeSubscriptionId, estado,<br/>periodoInicio, periodoFin, cancelarAlFinal, canceladaEn, finalizadaEn"]
        RECIBO["Recibo<br/>id, suscripcionId, stripeInvoiceId, monto, moneda, estado,<br/>intento, proximoIntento, urlRecibo, urlPdf"]
        WATCH["WatchlistItem<br/>id, userId, symbol, agregadoEn"]
        EVT_STRIPE["EventoStripe<br/>id evt_, tipo, objetoId, payload, procesadoEn, intentos"]
        OUTBOX["OutboxEvento"]
        ENUMS["EstadoSuscripcion, IntervaloPlan,<br/>EstadoRecibo, EstadoSesionCheckout"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m10suscripcionespagos.application"]
        UC_PLAN["ListarPlanesUseCase"]
        UC_INI["IniciarSuscripcionUseCase"]
        UC_ME["ConsultarMiSuscripcionUseCase"]
        UC_CAN["CancelarSuscripcionUseCase"]
        UC_CAM["CambiarIntervaloUseCase"]
        UC_REC["ListarRecibosUseCase"]
        UC_ENT["ConsultarEntitlementUseCase"]
        UC_WH["RegistrarEventoStripeUseCase"]
        UC_SYNC["ProcesarEventoStripeUseCase<br/>SincronizarSuscripcion"]
        UC_WL["ConsultarWatchlistUseCase<br/>AgregarAWatchlistUseCase<br/>QuitarDeWatchlistUseCase"]
        PORTS["Puertos de salida<br/>PlanRepositoryPort, SuscripcionRepositoryPort,<br/>ReciboRepositoryPort, ClienteStripeRepositoryPort,<br/>SesionCheckoutRepositoryPort, EventoStripeRepositoryPort,<br/>WatchlistRepositoryPort, OutboxPort"]
        PAY_PORT["PaymentProviderPort"]
        CAT_PORT["CatalogoClientPort"]
        MKT_PORT["DatosMercadoClientPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m10suscripcionespagos.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            PLAN_CTRL["PlanController<br/>/api/v1/payments/plans"]
            SUB_CTRL["SuscripcionController<br/>/api/v1/subscriptions/**"]
            REC_CTRL["ReciboController<br/>/api/v1/payments/invoices"]
            WH_CTRL["StripeWebhookController<br/>/api/v1/payments/webhook/stripe"]
            ENT_CTRL["EntitlementController<br/>/internal/subscriptions/**"]
            WL_CTRL["WatchlistController<br/>/api/v1/watchlist/**"]
            SCH["ProcesadorEventosStripe @Scheduled"]
            RELAY["OutboxRelay @Scheduled"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA["Adaptadores JPA"]
            STRIPE_ADAP["StripePaymentProviderAdapter<br/>stripe-java"]
            M3_CLIENT["CatalogoRestClient<br/>RestClient"]
            M4_CLIENT["DatosMercadoRestClient<br/>RestClient + cache"]
            TOKEN["TokenServicioProvider<br/>JWT rol SISTEMA"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            STRIPE_CFG["StripeConfig"]
            RAB_CFG["RabbitConfig"]
            OA_CFG["OpenApiConfig"]
        end
    end

    PLAN_CTRL --> UC_PLAN
    SUB_CTRL --> UC_INI
    SUB_CTRL --> UC_ME
    SUB_CTRL --> UC_CAN
    SUB_CTRL --> UC_CAM
    REC_CTRL --> UC_REC
    ENT_CTRL --> UC_ENT
    WH_CTRL --> UC_WH
    SCH --> UC_SYNC
    WL_CTRL --> UC_WL

    UC_INI --> PAY_PORT
    UC_CAN --> PAY_PORT
    UC_CAM --> PAY_PORT
    UC_WH --> PAY_PORT
    UC_SYNC --> PAY_PORT
    UC_WL --> CAT_PORT
    UC_WL --> MKT_PORT
    UC_PLAN --> PORTS
    UC_ME --> PORTS
    UC_REC --> PORTS
    UC_ENT --> PORTS
    UC_SYNC --> PORTS
    UC_WL --> PORTS

    JPA -.->|implements| PORTS
    OUTBOX_PUB -.->|implements| PORTS
    STRIPE_ADAP -.->|implements| PAY_PORT
    M3_CLIENT -.->|implements| CAT_PORT
    M4_CLIENT -.->|implements| MKT_PORT
    M3_CLIENT --> TOKEN
    M4_CLIENT --> TOKEN

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class PLAN,PRECIO,CLIENTE,SESION,SUSC,RECIBO,WATCH,EVT_STRIPE,OUTBOX,ENUMS dom;
    class UC_PLAN,UC_INI,UC_ME,UC_CAN,UC_CAM,UC_REC,UC_ENT,UC_WH,UC_SYNC,UC_WL,PORTS,PAY_PORT,CAT_PORT,MKT_PORT app;
    class PLAN_CTRL,SUB_CTRL,REC_CTRL,WH_CTRL,ENT_CTRL,WL_CTRL,SCH,RELAY,JPA,STRIPE_ADAP,M3_CLIENT,M4_CLIENT,TOKEN,OUTBOX_PUB,SEC_CFG,STRIPE_CFG,RAB_CFG,OA_CFG infra;
```

`PaymentProviderPort` corresponde a la interfaz `PaymentProvider` del documento de requerimientos (sección 4.3). La implementación de esta versión usa Stripe en modo de prueba, y el plan B de DEP-02 (simulador de pagos) se conectaría detrás del mismo puerto.

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Suscripcion {
        +Long id
        +Long userId
        +Long precioPlanId
        +String stripeSubscriptionId
        +EstadoSuscripcion estado
        +Instant periodoInicio
        +Instant periodoFin
        +boolean cancelarAlFinal
        +Instant canceladaEn
        +Instant finalizadaEn
        +boolean otorgaPremium(Instant ahora)
        +void sincronizar(EstadoSuscripcion estado, Instant inicio, Instant fin, boolean cancelarAlFinal)
    }

    class Recibo {
        +Long id
        +Long suscripcionId
        +String stripeInvoiceId
        +BigDecimal monto
        +String moneda
        +EstadoRecibo estado
        +Integer intento
        +Instant proximoIntento
        +String urlRecibo
        +String urlPdf
    }

    class WatchlistItem {
        +Long id
        +Long userId
        +String symbol
        +Instant agregadoEn
    }

    class EstadoSuscripcion {
        <<enumeration>>
        INCOMPLETA
        ACTIVA
        EN_MORA
        CANCELADA
        VENCIDA
    }

    class IntervaloPlan {
        <<enumeration>>
        MENSUAL
        ANUAL
    }

    class EstadoRecibo {
        <<enumeration>>
        ABIERTO
        PAGADO
        FALLIDO
        ANULADO
        INCOBRABLE
    }

    class PaymentProviderPort {
        <<interface>>
        +SesionCheckoutCreada crearSesionCheckout(Long userId, String customerId, String lookupKey, String claveIdempotencia)
        +SuscripcionProveedor obtenerSuscripcion(String subscriptionId)
        +SuscripcionProveedor programarCancelacion(String subscriptionId)
        +SuscripcionProveedor cambiarPrecio(String subscriptionId, String lookupKey)
        +EventoProveedor verificarEvento(String payload, String firma)
    }

    class SuscripcionRepositoryPort {
        <<interface>>
        +Optional~Suscripcion~ findVigenteByUserId(Long userId)
        +Optional~Suscripcion~ findByStripeSubscriptionIdForUpdate(String id)
        +Suscripcion save(Suscripcion suscripcion)
    }

    Suscripcion --> EstadoSuscripcion
    Recibo --> EstadoRecibo
    Suscripcion "1" --> "0..*" Recibo
    SuscripcionRepositoryPort <|.. JpaSuscripcionRepositoryAdapter : implements
    PaymentProviderPort <|.. StripePaymentProviderAdapter : implements
```

---

## Estados de la Suscripción

```mermaid
stateDiagram-v2
    [*] --> ACTIVA: checkout completado y primer pago aprobado
    [*] --> INCOMPLETA: checkout completado con pago pendiente
    INCOMPLETA --> ACTIVA: invoice.paid
    INCOMPLETA --> VENCIDA: Stripe la expira a las 23 h sin pago
    ACTIVA --> ACTIVA: renovacion o cambio de intervalo
    ACTIVA --> EN_MORA: falla el cobro de la renovacion
    EN_MORA --> ACTIVA: invoice.paid
    EN_MORA --> VENCIDA: Stripe agota los reintentos de cobro
    ACTIVA --> CANCELADA: termina el periodo con cancelacion programada
    EN_MORA --> CANCELADA: termina el periodo con cancelacion programada
    CANCELADA --> [*]
    VENCIDA --> [*]
```

**Correspondencia con los estados de Stripe:**

| Estado en Stripe | Estado en M10 | ¿Otorga premium? |
|------------------|---------------|------------------|
| `active`, `trialing` | `ACTIVA` | Sí, hasta `periodoFin` |
| `past_due` | `EN_MORA` | Sí, como periodo de gracia mientras Stripe reintenta el cobro |
| `incomplete` | `INCOMPLETA` | No |
| `incomplete_expired` | `VENCIDA` | No |
| `unpaid` | `VENCIDA` | No |
| `canceled` por falta de pago o disputa | `VENCIDA` | No |
| `canceled` por decisión del usuario | `CANCELADA` | No |

**Reglas:**
- Un usuario es premium si tiene una suscripción en `ACTIVA` o `EN_MORA` y `periodoFin` todavía no ha pasado.
- Un usuario tiene como máximo una suscripción en `INCOMPLETA`, `ACTIVA` o `EN_MORA`. Las suscripciones anteriores se conservan como historial (RNF-16).
- **Cancelar** no corta el acceso de inmediato. Programa la cancelación al final del periodo pagado (`cancel_at_period_end`), y la suscripción pasa a `CANCELADA` cuando Stripe la termina.
- **Cambiar de intervalo** reemplaza el precio en la misma suscripción de Stripe con `proration_behavior=always_invoice`. Stripe abona el tiempo no usado del intervalo anterior y cobra el nuevo de inmediato. Si el abono supera el cobro, queda como saldo a favor para los siguientes recibos. El nuevo periodo lo calcula Stripe, y M10 lo toma al sincronizar. No se permite si la cancelación ya está programada.
- Los eventos se publican solo cuando cambia el estado: al entrar en `ACTIVA`, al pasar a `CANCELADA` o `VENCIDA` desde un estado que otorgaba premium, y en cada cobro fallido.

---

## Esquema de Base de Datos (`pagos_db`)

```mermaid
erDiagram
    PLAN ||--|{ PRECIO_PLAN : tiene
    PRECIO_PLAN ||--o{ SESION_CHECKOUT : usa
    PRECIO_PLAN ||--o{ SUSCRIPCION : usa
    SUSCRIPCION ||--o{ RECIBO : genera

    PLAN {
        bigint id PK
        varchar codigo UK
        varchar nombre
    }
    PRECIO_PLAN {
        bigint id PK
        bigint plan_id FK
        varchar intervalo
        numeric monto
        varchar stripe_lookup_key UK
    }
    CLIENTE_STRIPE {
        bigint user_id PK
        varchar stripe_customer_id UK
    }
    SESION_CHECKOUT {
        bigint id PK
        bigint user_id
        bigint precio_plan_id FK
        varchar stripe_session_id UK
        varchar estado
    }
    SUSCRIPCION {
        bigint id PK
        bigint user_id
        bigint precio_plan_id FK
        varchar stripe_subscription_id UK
        varchar estado
        timestamptz periodo_fin
    }
    RECIBO {
        bigint id PK
        bigint suscripcion_id FK
        varchar stripe_invoice_id UK
        numeric monto
        varchar estado
    }
    WATCHLIST_ITEM {
        bigint id PK
        bigint user_id
        varchar symbol
    }
    EVENTO_STRIPE {
        varchar id PK
        varchar tipo
        timestamptz procesado_en
    }
    OUTBOX_EVENTO {
        uuid id PK
        varchar event_type
        boolean publicado
    }
```

`user_id` no tiene FK porque el usuario pertenece a M1. Todos los instantes son `TIMESTAMPTZ` en UTC.

### PLAN

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| codigo | VARCHAR(30) | UK. Valor inicial `PREMIUM` |
| nombre | VARCHAR(100) | NOT NULL |
| descripcion | VARCHAR(500) | Opcional |
| activo | BOOLEAN | NOT NULL |

### PRECIO_PLAN

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| plan_id | BIGINT | FK -> PLAN.id |
| intervalo | VARCHAR(10) | CHECK IN ('MENSUAL','ANUAL') |
| monto | NUMERIC(19,2) | CHECK > 0. Valores iniciales 12.00 y 120.00 |
| moneda | CHAR(3) | CHECK = 'USD' |
| stripe_lookup_key | VARCHAR(100) | UK |
| activo | BOOLEAN | NOT NULL |

UK compuesta: (plan_id, intervalo).

### CLIENTE_STRIPE

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| user_id | BIGINT | PK, sin FK (contrato con M1) |
| stripe_customer_id | VARCHAR(100) | UK |
| creado_en | TIMESTAMPTZ | NOT NULL |

### SESION_CHECKOUT

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| user_id | BIGINT | NOT NULL |
| precio_plan_id | BIGINT | FK -> PRECIO_PLAN.id |
| stripe_session_id | VARCHAR(100) | UK |
| url | TEXT | NOT NULL |
| estado | VARCHAR(20) | CHECK IN ('ABIERTA','COMPLETADA','EXPIRADA') |
| idempotency_key | VARCHAR(64) | NOT NULL |
| creado_en | TIMESTAMPTZ | NOT NULL |
| expira_en | TIMESTAMPTZ | NOT NULL |
| completado_en | TIMESTAMPTZ | Opcional |

UK compuesta: (user_id, idempotency_key).

### SUSCRIPCION

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| user_id | BIGINT | NOT NULL, sin FK (contrato con M1) |
| precio_plan_id | BIGINT | FK -> PRECIO_PLAN.id. Cambia con el cambio de intervalo |
| stripe_subscription_id | VARCHAR(100) | UK |
| estado | VARCHAR(20) | CHECK IN ('INCOMPLETA','ACTIVA','EN_MORA','CANCELADA','VENCIDA') |
| periodo_inicio | TIMESTAMPTZ | NOT NULL |
| periodo_fin | TIMESTAMPTZ | NOT NULL, CHECK > periodo_inicio |
| cancelar_al_final | BOOLEAN | NOT NULL |
| cancelada_en | TIMESTAMPTZ | Opcional. Cuando el usuario pidió cancelar |
| finalizada_en | TIMESTAMPTZ | Opcional. Cuando terminó el acceso |
| creado_en | TIMESTAMPTZ | NOT NULL |
| actualizado_en | TIMESTAMPTZ | NOT NULL |
| version | BIGINT | @Version |

Índice único parcial: (user_id) WHERE estado IN ('INCOMPLETA','ACTIVA','EN_MORA').

### RECIBO

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| suscripcion_id | BIGINT | FK -> SUSCRIPCION.id |
| stripe_invoice_id | VARCHAR(100) | UK |
| numero | VARCHAR(50) | Opcional |
| monto | NUMERIC(19,2) | CHECK >= 0. Lo cobrado, convertido de centavos |
| moneda | CHAR(3) | CHECK = 'USD' |
| estado | VARCHAR(20) | CHECK IN ('ABIERTO','PAGADO','FALLIDO','ANULADO','INCOBRABLE') |
| intento | INTEGER | CHECK >= 0 |
| proximo_intento | TIMESTAMPTZ | Opcional |
| periodo_inicio | TIMESTAMPTZ | Opcional |
| periodo_fin | TIMESTAMPTZ | Opcional |
| url_recibo | TEXT | Opcional. Página del recibo en Stripe |
| url_pdf | TEXT | Opcional. PDF del recibo en Stripe |
| emitido_en | TIMESTAMPTZ | NOT NULL |
| pagado_en | TIMESTAMPTZ | Opcional |
| actualizado_en | TIMESTAMPTZ | NOT NULL |

### WATCHLIST_ITEM

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | BIGINT | PK |
| user_id | BIGINT | NOT NULL, sin FK (contrato con M1) |
| symbol | VARCHAR(20) | NOT NULL, validado contra M3 |
| agregado_en | TIMESTAMPTZ | NOT NULL |

UK compuesta: (user_id, symbol). Quitar un símbolo borra la fila. Si el usuario pierde el premium, sus filas se conservan y vuelven a estar disponibles cuando se suscribe de nuevo.

### EVENTO_STRIPE (inbox de webhooks)

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | VARCHAR(100) | PK. Id del evento de Stripe (`evt_...`) |
| tipo | VARCHAR(100) | NOT NULL |
| objeto_id | VARCHAR(100) | NOT NULL. Id del objeto del evento |
| payload | TEXT | NOT NULL |
| recibido_en | TIMESTAMPTZ | NOT NULL |
| procesado_en | TIMESTAMPTZ | Opcional |
| intentos | INTEGER | CHECK >= 0 |
| ultimo_error | TEXT | Opcional |

Índice parcial: (recibido_en) WHERE procesado_en IS NULL.

### OUTBOX_EVENTO

Igual que en M2 y M6: `id UUID PK`, `aggregate_type`, `aggregate_id`, `event_type`, `payload`, `correlation_id`, `creado_en`, `procesado_en`, `publicado`, `reintentos` y `ultimo_error`, con índice parcial (creado_en) WHERE publicado = FALSE.

---

## Endpoints REST

Todas las rutas públicas pasan por el gateway con su prefijo completo `/api/v1/...`. El gateway ya enruta `/api/v1/subscriptions/**` y `/api/v1/payments/**` a M10, y la implementación de M10 le agrega la ruta `/api/v1/watchlist/**`. Los errores usan `application/problem+json` con `traceId`, igual que M2 y M6.

| Metodo | Endpoint | Quién | Entrada | Respuestas |
|--------|----------|-------|---------|------------|
| `GET` | `/api/v1/payments/plans` | Público | — | 200 `[PlanResponse]` |
| `POST` | `/api/v1/subscriptions` | Usuario autenticado | Header `Idempotency-Key`; `{interval: "MENSUAL" \| "ANUAL"}` | 201 `CheckoutResponse`; 400; 401; 409 si ya tiene una suscripción vigente; 503 si Stripe no responde |
| `GET` | `/api/v1/subscriptions/me` | Usuario autenticado | — | 200 `MiSuscripcionResponse`; 401 |
| `POST` | `/api/v1/subscriptions/{id}/cancel` | Dueño | — | 200 `SuscripcionResponse` (repetir no cambia nada); 401; 403; 404; 409 si no está `ACTIVA` ni `EN_MORA`; 503 |
| `POST` | `/api/v1/subscriptions/{id}/change-plan` | Dueño | `{interval}` | 200 `SuscripcionResponse` (mismo intervalo: sin cambios); 400; 401; 403; 404; 409 si no está `ACTIVA` o tiene la cancelación programada; 503 |
| `GET` | `/api/v1/payments/invoices` | Usuario autenticado | `page`, `size` (20 por defecto, máximo 100) | 200 página de `ReciboResponse`, del más reciente al más antiguo |
| `POST` | `/api/v1/payments/webhook/stripe` | Stripe | Cuerpo crudo y header `Stripe-Signature` | 200 si el evento quedó registrado o ya existía; 400 si la firma no es válida |
| `GET` | `/internal/subscriptions/{userId}/entitlement` | M8 con token de servicio | — | 200 `{active, validUntil}`; 401 |
| `GET` | `/api/v1/watchlist` | Usuario premium | — | 200 `[WatchlistItemResponse]`; 401; 403 si no es premium |
| `POST` | `/api/v1/watchlist/items` | Usuario premium | `{symbol}` | 201 si se agregó; 200 si ya estaba; 400; 401; 403; 422 si el símbolo no está en el catálogo de M3; 503 si M3 no responde |
| `DELETE` | `/api/v1/watchlist/items/{symbol}` | Usuario premium | — | 204, también si no estaba; 401; 403 |

`/internal/**` no pasa por el gateway. M8 lo llama directamente en `http://m10-suscripciones-pagos:8090`.

### Modelos de respuesta

- **`PlanResponse`:** `{code, name, description, prices: [{interval, amount, currency}]}`.
- **`CheckoutResponse`:** `{sessionId, checkoutUrl, expiresAt}`. El frontend redirige al usuario a `checkoutUrl`.
- **`MiSuscripcionResponse`:** `{userId, premium, validUntil, subscription}`. `subscription` es `null` si el usuario nunca se suscribió y, si no, es un `SuscripcionResponse`.
- **`SuscripcionResponse`:** `{id, plan, interval, amount, currency, status, currentPeriodStart, currentPeriodEnd, cancelAtPeriodEnd, canceledAt, endedAt}`.
- **`ReciboResponse`:** `{id, number, amount, currency, status, periodStart, periodEnd, issuedAt, paidAt, attempt, receiptUrl, pdfUrl}`.
- **`WatchlistItemResponse`:** `{symbol, addedAt, price, change, changePct, priceTimestamp, stale}`. Si M4 no responde, los precios salen en `null` y `stale=true`.
- **Entitlement:** `{active, validUntil}`. `active` es booleano. `validUntil` es el `periodoFin` en ISO-8601 UTC, o `null` si el usuario no tiene suscripción. Es el contrato que M8 ya implementa y prueba.

### Reglas de los endpoints

- **`POST /subscriptions`:**
  - Responde 409 si el usuario ya tiene una suscripción en `INCOMPLETA`, `ACTIVA` o `EN_MORA`.
  - Si el usuario tiene una sesión `ABIERTA` y vigente para el mismo intervalo, la devuelve en lugar de crear otra. Así se evita que pague dos veces.
  - La misma `Idempotency-Key` devuelve la misma sesión. M10 también la usa como clave de idempotencia en la llamada a Stripe.
  - La sesión lleva `client_reference_id` y `metadata.userId`, y la suscripción lleva `metadata.userId`, para asociarlas al usuario cuando llegue el webhook.
  - Si el usuario ya tiene `stripe_customer_id`, se reutiliza. Si no, Checkout crea el cliente y M10 lo guarda al completarse.
- **Montos:** Stripe trabaja en centavos. M10 los convierte a `NUMERIC(19,2)` con HALF_UP (RNF-14).
- **Consultas:** `/subscriptions/me`, `/payments/invoices`, el entitlement y la watchlist leen solo `pagos_db`. No dependen de que Stripe responda.
- **Cobro fallido:** si un recibo queda `FALLIDO` o `ABIERTO`, el usuario lo paga desde su `receiptUrl`, la página del recibo en Stripe, donde puede usar otra tarjeta. No se usa el portal de clientes de Stripe.

---

## Integración con Stripe

### Flujo de suscripción

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant GW as Gateway
    participant M10 as M10
    participant ST as Stripe
    participant DB as pagos_db

    FE->>GW: POST /api/v1/subscriptions {interval} + JWT
    GW->>M10: misma ruta
    M10->>DB: sin suscripcion vigente y sin sesion abierta reutilizable
    M10->>ST: crear Checkout Session en modo subscription
    ST-->>M10: id, url, expires_at
    M10->>DB: SESION_CHECKOUT ABIERTA
    M10-->>FE: 201 {sessionId, checkoutUrl, expiresAt}
    FE->>ST: redirige a checkoutUrl
    Note over FE,ST: el usuario paga con una tarjeta de prueba
    ST-->>FE: redirige a FRONTEND_URL/?billing=success
    ST->>M10: webhook checkout.session.completed
    ST->>M10: webhook invoice.paid
    FE->>GW: GET /api/v1/subscriptions/me
    GW->>M10: misma ruta
    M10-->>FE: 200 {premium: true, validUntil}
```

### Procesamiento de webhooks

```mermaid
sequenceDiagram
    participant ST as Stripe
    participant WH as StripeWebhookController
    participant DB as pagos_db
    participant PROC as ProcesadorEventosStripe
    participant REL as OutboxRelay
    participant MQ as RabbitMQ
    participant M8 as M8 Notificaciones
    participant M2 as M2 Cuentas

    ST->>WH: POST /api/v1/payments/webhook/stripe + Stripe-Signature
    WH->>WH: verificar firma con STRIPE_WEBHOOK_SECRET
    alt firma invalida
        WH-->>ST: 400
    else firma valida
        WH->>DB: INSERT EVENTO_STRIPE ON CONFLICT DO NOTHING
        WH-->>ST: 200
    end
    PROC->>DB: eventos pendientes FOR UPDATE SKIP LOCKED
    PROC->>ST: obtener el estado actual de la suscripcion
    PROC->>DB: sincronizar SUSCRIPCION y RECIBO, outbox si cambia el estado
    REL->>MQ: m10.suscripcion.activada, cancelada, vencida o m10.pago.fallido
    MQ-->>M8: notificacion y desactivacion de alertas
    MQ-->>M2: registro informativo de SuscripcionActivada
```

- El webhook solo verifica la firma, guarda el evento y responde 200. Un evento repetido (mismo `evt_...`) también responde 200 sin hacer nada más.
- Un procesador programado toma los eventos pendientes y, antes de actuar, consulta en Stripe el estado actual de la suscripción. Así el resultado no depende del orden en que lleguen los eventos.
- Si el procesamiento falla, el evento queda pendiente con `intentos` y `ultimo_error`, y se reintenta en la siguiente corrida. No depende de que Stripe lo reenvíe, que en modo de prueba solo reintenta tres veces en unas horas.
- **Nota de versión de API:** desde `2025-03-31.basil`, las fechas del periodo están en los ítems de la suscripción (`items.data[].current_period_start` y `current_period_end`), y la suscripción de un recibo está en `parent.subscription_details.subscription`.

### Eventos de Stripe que se procesan

| Evento de Stripe | Acción en M10 |
|------------------|---------------|
| `checkout.session.completed` | Asocia la sesión al usuario, guarda el cliente de Stripe, marca la sesión `COMPLETADA` y sincroniza la suscripción. |
| `checkout.session.expired` | Marca la sesión `EXPIRADA`. |
| `invoice.paid` | Guarda el recibo `PAGADO` y sincroniza la suscripción. Cubre la activación y cada renovación. |
| `invoice.payment_failed` | Guarda el recibo `FALLIDO` con el intento y el próximo reintento, sincroniza la suscripción (`EN_MORA`) y publica `PagoFallido`. |
| `customer.subscription.updated` | Sincroniza el estado, el intervalo, el periodo y la cancelación programada. |
| `customer.subscription.deleted` | Pasa la suscripción a `CANCELADA` o `VENCIDA` según el motivo de la cancelación. |

Los demás tipos de evento se guardan y se marcan como procesados sin hacer nada más.

### Tolerancia a fallos (RNF-06)

- Las llamadas a Stripe tienen tiempos máximos de conexión y lectura y usan los reintentos de red del SDK con clave de idempotencia. Si Stripe no responde, el endpoint devuelve 503 y no cambia nada en `pagos_db`.
- Las consultas no llaman a Stripe, así que siguen respondiendo aunque Stripe esté caído.
- M3 y M4 se llaman con `RestClient`, timeout y un token de servicio con rol `SISTEMA` firmado con `JWT_SECRET`, igual que en M6. Si M4 falla, la watchlist responde con `stale=true`. Si M3 falla, agregar un símbolo responde 503.

---

## Eventos

### Publicados

Exchange topic `acciones.ud`. El sobre es `{eventId, eventType, occurredAt, source, aggregateId, correlationId, payload}`, con `eventId` UUID y `source: "M10"`, que es el valor que valida M8. `eventType` es igual a la routing key.

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `SuscripcionActivada` | `m10.suscripcion.activada` | `{userId, planId, interval, stripeSubscriptionId, validUntil}` | M2 (registro informativo), M8 (notificación) |
| `SuscripcionCancelada` | `m10.suscripcion.cancelada` | `{userId, planId, canceledAt}` | M8 (notificación y desactivación de alertas) |
| `SuscripcionVencida` | `m10.suscripcion.vencida` | `{userId, planId, expiredAt, reason}` | M8 (notificación y desactivación de alertas) |
| `PagoFallido` | `m10.pago.fallido` | `{userId, invoiceId, attempt, nextRetry}` | M8 (notificación) |

`planId` es el código del plan (`PREMIUM`). La renovación y el cambio de intervalo no publican eventos, porque el usuario sigue siendo premium y M8 consulta el entitlement.

### Consumidos

M10 no consume eventos en esta versión.

---

## Seguridad

- JWT de M1 validado con `JWT_SECRET`: `sub` numérico positivo y `exp` obligatorios. `roles` es opcional, porque M1 todavía no lo emite.
- Rutas públicas: `/api/v1/payments/plans`, `/api/v1/payments/webhook/stripe` (protegida por la firma de Stripe), `/actuator/**`, `/v3/api-docs/**` y `/swagger-ui/**`.
- `/internal/**` exige `Authorization: Bearer <token>` con un token compartido. M10 lo compara en tiempo constante con `M10_INTERNAL_TOKEN`, que debe tener el mismo valor que `M8_SERVICE_TOKEN` en M8. Esa ruta no acepta el JWT de un usuario, y si `M10_INTERNAL_TOKEN` está vacío, M10 rechaza todas las llamadas internas con 401.
- Las rutas de suscripción, recibos y watchlist exigen el JWT del usuario, y el usuario solo ve y modifica lo suyo.
- Las claves de Stripe solo se leen de variables de entorno (RNF-11) y nunca se registran en los logs.

---

## Configuración Clave

```yaml
spring:
  application:
    name: m10-suscripciones-pagos
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:pagos_db}
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true

app:
  jwt:
    secret: ${JWT_SECRET}
  internal:
    token: ${M10_INTERNAL_TOKEN:}
  stripe:
    api-key: ${STRIPE_API_KEY}
    webhook-secret: ${STRIPE_WEBHOOK_SECRET}
    success-url: ${FRONTEND_URL:http://127.0.0.1:5173}/?billing=success&session_id={CHECKOUT_SESSION_ID}
    cancel-url: ${FRONTEND_URL:http://127.0.0.1:5173}/?billing=cancel
  m3-client:
    base-url: ${M3_BASE_URL:http://m3-catalogo-mercados:8083}
  m4-client:
    base-url: ${M4_BASE_URL:http://m4-datos-mercado:8084}
```

| Variable | Uso |
|----------|-----|
| `STRIPE_API_KEY` | Clave secreta o restringida de Stripe en modo de prueba (`sk_test_...` o `rk_test_...`). |
| `STRIPE_WEBHOOK_SECRET` | Secreto de firma del endpoint de webhooks (`whsec_...`). |
| `FRONTEND_URL` | URL base del frontend, sin `/` final, a la que vuelve el usuario desde Checkout. Por defecto `http://127.0.0.1:5173`, el servidor de desarrollo de Vite. En el despliegue público es la URL del sitio estático. |

El frontend no tiene router y se compila como sitio estático con `base: './'`, así que Stripe devuelve al usuario a la raíz con un parámetro: `?billing=success&session_id=...` si pagó, o `?billing=cancel` si canceló. Al cargar con `billing=success`, el frontend consulta `GET /api/v1/subscriptions/me` y limpia el parámetro de la URL. El premium se activa cuando llega el webhook, no por el regreso desde Checkout.
| `JWT_SECRET` | Mismo secreto de M1, para validar el JWT del usuario y firmar el token de servicio hacia M3 y M4. |
| `M10_INTERNAL_TOKEN` | Token compartido para `/internal/**`. Debe ser igual a `M8_SERVICE_TOKEN`. |
| `M3_BASE_URL`, `M4_BASE_URL` | URLs internas de M3 y M4. |

M10 no usa Redis.

---

## Estado Actual

- [ ] Migraciones Flyway con el catálogo inicial del plan Premium
- [ ] Seguridad JWT, token de servicio para `/internal/**` y errores RFC 9457
- [ ] Planes y consulta de la suscripción propia
- [ ] Checkout con Stripe en modo de prueba
- [ ] Webhook con verificación de firma e inbox de eventos
- [ ] Sincronización de suscripciones y recibos desde Stripe
- [ ] Cancelación y cambio de intervalo
- [ ] Recibos del usuario
- [ ] Entitlement para M8
- [ ] Outbox y publicación de los eventos `m10.*`
- [ ] Watchlist con validación en M3 y precios de M4
- [ ] Pruebas unitarias y de integración (Testcontainers y WireMock)
- [ ] OpenAPI
- [ ] Dockerfile con usuario no root y paso en CI

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M1 Identidad y Accesos](M1-Identidad-y-Accesos)
- [M2 Cuentas y Fondos](M2-Cuentas-y-Fondos)
- [M3 Catalogo de Mercados](M3-Catalogo-Mercados)
- [M4 Datos de Mercado](M4-Datos-Mercado)
- [M8 Notificaciones y Alertas](M8-Notificaciones-Alertas)
