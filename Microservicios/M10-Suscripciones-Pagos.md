# M10 - Suscripciones y Pagos

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8090 | **BD**: `pagos_db`

---

## Responsabilidad

Gestion de planes de suscripcion, facturacion recurrente via Stripe Test Mode, webhooks, estado premium de usuarios. Planes: FREE, PRO, PREMIUM con diferentes limites y funcionalidades.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m10suscripcionespagos.domain"]
        PLAN["Plan (Entity)\n@Table(plan)\n- id, codigo, nombre, descripcion, precioMensual, precioAnual, moneda, caracteristicas, activo"]
        SUSCRIPCION["Suscripcion (Entity)\n@Table(suscripcion)\n- id, userId, planId, stripeSubscriptionId, stripeCustomerId, estado, periodoInicio, periodoFin, canceladaEn"]
        FACTURA["Factura (Entity)\n@Table(factura)\n- id, suscripcionId, stripeInvoiceId, monto, moneda, estado, fechaEmision, fechaVencimiento, pdfUrl"]
        PAGO["Pago (Entity)\n@Table(pago)\n- id, facturaId, stripePaymentIntentId, monto, moneda, estado, metodo, fecha"]
        ESTADO_SUSC["EstadoSuscripcion (Enum)\nACTIVA, TRIAL, PAST_DUE, CANCELADA, EXPIRADA, PAUSADA"]
        ESTADO_FACT["EstadoFactura (Enum)\nBORRADOR, ABIERTA, PAGADA, VENCIDA, ANULADA"]
        ESTADO_PAGO["EstadoPago (Enum)\nPENDIENTE, EXITOSO, FALLIDO, REEMBOLSADO"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m10suscripcionespagos.application"]
        USE_CASE_PLAN["GestionarPlanUseCase"]
        USE_CASE_SUSC["GestionarSuscripcionUseCase\nCrear, Cancelar, CambiarPlan, Renovar"]
        USE_CASE_WEBHOOK["ProcesarWebhookStripeUseCase"]
        USE_CASE_FACT["GenerarFacturaUseCase"]
        USE_CASE_PORTAL["CrearPortalClienteUseCase"]
        PORT_OUT_PLAN["PlanRepositoryPort"]
        PORT_OUT_SUSC["SuscripcionRepositoryPort"]
        PORT_OUT_FACT["FacturaRepositoryPort"]
        PORT_OUT_PAGO["PagoRepositoryPort"]
        PORT_OUT_STRIPE["StripeClientPort"]
        PORT_OUT_M1["IdentidadClientPort"]
        PORT_OUT_EVT["OutboxPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m10suscripcionespagos.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            BILL_CTRL["BillingController\n@RestController\n/api/v1/payments/**"]
            SUB_CTRL["SuscripcionController\n@RestController\n/api/v1/subscriptions/**"]
            STRIPE_WH["StripeWebhookController\n@RestController\n/api/v1/payments/webhook/stripe"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_PLAN["PlanJpaRepository"]
            JPA_SUSC["SuscripcionJpaRepository"]
            JPA_FACT["FacturaJpaRepository"]
            JPA_PAGO["PagoJpaRepository"]
            JPA_ADAP_PLAN["JpaPlanRepositoryAdapter"]
            JPA_ADAP_SUSC["JpaSuscripcionRepositoryAdapter"]
            JPA_ADAP_FACT["JpaFacturaRepositoryAdapter"]
            JPA_ADAP_PAGO["JpaPagoRepositoryAdapter"]
            STRIPE_ADAP["StripeClientAdapter\nStripe Java SDK + Webhook verification"]
            M1_CLIENT["IdentidadRestClient\nWebClient"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            STRIPE_CFG["StripeConfig"]
        end
    end

    BILL_CTRL --> USE_CASE_PLAN
    BILL_CTRL --> USE_CASE_FACT
    SUB_CTRL --> USE_CASE_SUSC
    SUB_CTRL --> USE_CASE_PORTAL
    STRIPE_WH --> USE_CASE_WEBHOOK

    USE_CASE_PLAN --> PORT_OUT_PLAN
    USE_CASE_SUSC --> PORT_OUT_SUSC
    USE_CASE_SUSC --> PORT_OUT_STRIPE
    USE_CASE_SUSC --> PORT_OUT_M1
    USE_CASE_SUSC --> PORT_OUT_EVT
    USE_CASE_WEBHOOK --> PORT_OUT_STRIPE
    USE_CASE_WEBHOOK --> PORT_OUT_SUSC
    USE_CASE_WEBHOOK --> PORT_OUT_FACT
    USE_CASE_WEBHOOK --> PORT_OUT_PAGO
    USE_CASE_WEBHOOK --> PORT_OUT_M1
    USE_CASE_WEBHOOK --> PORT_OUT_EVT
    USE_CASE_FACT --> PORT_OUT_FACT
    USE_CASE_FACT --> PORT_OUT_STRIPE

    JPA_ADAP_PLAN -.->|implements| PORT_OUT_PLAN
    JPA_ADAP_SUSC -.->|implements| PORT_OUT_SUSC
    JPA_ADAP_FACT -.->|implements| PORT_OUT_FACT
    JPA_ADAP_PAGO -.->|implements| PORT_OUT_PAGO
    STRIPE_ADAP -.->|implements| PORT_OUT_STRIPE
    M1_CLIENT -.->|implements| PORT_OUT_M1
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class PLAN,SUSCRIPCION,FACTURA,PAGO,ESTADO_SUSC,ESTADO_FACT,ESTADO_PAGO dom;
    class USE_CASE_PLAN,USE_CASE_SUSC,USE_CASE_WEBHOOK,USE_CASE_FACT,USE_CASE_PORTAL,PORT_OUT_PLAN,PORT_OUT_SUSC,PORT_OUT_FACT,PORT_OUT_PAGO,PORT_OUT_STRIPE,PORT_OUT_M1,PORT_OUT_EVT app;
    class BILL_CTRL,SUB_CTRL,STRIPE_WH,JPA_PLAN,JPA_SUSC,JPA_FACT,JPA_PAGO,JPA_ADAP_PLAN,JPA_ADAP_SUSC,JPA_ADAP_FACT,JPA_ADAP_PAGO,STRIPE_ADAP,M1_CLIENT,OUTBOX_PUB,SEC_CFG,OA_CFG,STRIPE_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Plan {
        +Long id
        +String codigo
        +String nombre
        +String descripcion
        +BigDecimal precioMensual
        +BigDecimal precioAnual
        +String moneda
        +Map~String, Object~ caracteristicas
        +boolean activo
    }

    class Suscripcion {
        +Long id
        +Long userId
        +Long planId
        +String stripeSubscriptionId
        +String stripeCustomerId
        +EstadoSuscripcion estado
        +Instant periodoInicio
        +Instant periodoFin
        +Instant canceladaEn
        +boolean estaActiva()
        +void cancelar()
        +void cambiarPlan(Long nuevoPlanId)
    }

    class Factura {
        +Long id
        +Long suscripcionId
        +String stripeInvoiceId
        +BigDecimal monto
        +String moneda
        +EstadoFactura estado
        +Instant fechaEmision
        +Instant fechaVencimiento
        +String pdfUrl
    }

    class Pago {
        +Long id
        +Long facturaId
        +String stripePaymentIntentId
        +BigDecimal monto
        +String moneda
        +EstadoPago estado
        +String metodo
        +Instant fecha
    }

    class PlanRepositoryPort {
        <<interface>>
        +List~Plan~ findAllActivos()
        +Optional~Plan~ findByCodigo(String)
        +Plan save(Plan)
    }

    class SuscripcionRepositoryPort {
        <<interface>>
        +Optional~Suscripcion~ findByUserId(Long)
        +Optional~Suscripcion~ findByStripeSubscriptionId(String)
        +Suscripcion save(Suscripcion)
        +List~Suscripcion~ findByEstado(EstadoSuscripcion)
    }

    class StripeClientPort {
        <<interface>>
        +CheckoutSession crearCheckoutSession(Long userId, Long planId, String successUrl, String cancelUrl)
        +PortalSession crearPortalSesion(Long userId, String returnUrl)
        +SuscripcionStripe obtenerSuscripcion(String subscriptionId)
        +void cancelarSuscripcion(String subscriptionId)
        +void verificarFirmaWebhook(String payload, String signature)
    }

    PlanRepositoryPort <|.. JpaPlanRepositoryAdapter : implements
    SuscripcionRepositoryPort <|.. JpaSuscripcionRepositoryAdapter : implements
    StripeClientAdapter <|.. StripeClientPort : implements
```

---

## Esquema de Base de Datos (`pagos_db`)

```mermaid
erDiagram
    PLAN ||--o{ SUSCRIPCION : tiene
    SUSCRIPCION ||--o{ FACTURA : genera
    FACTURA ||--o{ PAGO : paga

    PLAN {
        bigint id PK
        varchar(30) codigo UK
        varchar(100) nombre
        text descripcion
        numeric(19,2) precio_mensual
        numeric(19,2) precio_anual
        varchar(10) moneda
        jsonb caracteristicas
        boolean activo
    }

    SUSCRIPCION {
        bigint id PK
        bigint user_id
        bigint plan_id FK
        varchar(100) stripe_subscription_id UK
        varchar(100) stripe_customer_id
        varchar(30) estado
        timestamp periodo_inicio
        timestamp periodo_fin
        timestamp cancelada_en
    }

    FACTURA {
        bigint id PK
        bigint suscripcion_id FK
        varchar(100) stripe_invoice_id UK
        numeric(19,2) monto
        varchar(10) moneda
        varchar(30) estado
        timestamp fecha_emision
        timestamp fecha_vencimiento
        varchar(500) pdf_url
    }

    PAGO {
        bigint id PK
        bigint factura_id FK
        varchar(100) stripe_payment_intent_id
        numeric(19,2) monto
        varchar(10) moneda
        varchar(30) estado
        varchar(50) metodo
        timestamp fecha
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/payments/plans` | Listar planes (FREE, PRO, PREMIUM) |
| `POST` | `/subscriptions` | Crear suscripcion (Stripe Checkout Session) |
| `GET` | `/subscriptions/me` | Suscripcion actual usuario |
| `POST` | `/subscriptions/{id}/cancel` | Cancelar suscripcion |
| `POST` | `/subscriptions/{id}/change-plan` | Cambiar plan |
| `POST` | `/payments/webhook/stripe` | **Webhook Stripe** (firma verificada) |
| `GET` | `/payments/invoices` | Facturas usuario |
| `GET` | `/payments/invoices/{id}/pdf` | Descargar PDF factura |
| `POST` | `/payments/portal` | Crear portal cliente Stripe |

---

## Eventos

### Publicados

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `SuscripcionActivada` | `m10.suscripcion.activada` | `{userId, planId, stripeSubscriptionId}` |
| `SuscripcionCancelada` | `m10.suscripcion.cancelada` | `{userId, planId, canceledAt}` |
| `PagoFallido` | `m10.pago.fallido` | `{userId, invoiceId, attempt, nextRetry}` |

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `UsuarioRegistrado` | M1 | Crear Stripe Customer si no existe |

---

## Flujo Webhook Stripe

```mermaid
sequenceDiagram
    participant STRIPE as Stripe
    participant WH as StripeWebhookController
    participant UC as ProcesarWebhookUseCase
    participant SC as StripeClientAdapter
    participant SUSC_REPO as SuscripcionRepository
    participant OUTBOX as OutboxPublisher
    participant RMQ as RabbitMQ
    participant M1 as M1 Identidad
    participant M8 as M8 Notificaciones

    STRIPE->>WH: POST /payments/webhook/stripe {event, data}
    WH->>UC: procesar(payload, signature)
    UC->>SC: verificarFirma(payload, signature)
    SC-->>UC: valido/invalido
    alt Firma invalida
        UC-->>WH: 400 Bad Request
    else Firma valida
        UC->>UC: Switch event.type
        alt invoice.payment_succeeded
            UC->>SUSC_REPO: findByStripeSubscriptionId
            UC->>SUSC_REPO: actualizar estado -> ACTIVA
            UC->>OUTBOX: SuscripcionActivada
        else invoice.payment_failed
            UC->>SUSC_REPO: actualizar estado -> PAST_DUE
            UC->>OUTBOX: PagoFallido
        else customer.subscription.deleted
            UC->>SUSC_REPO: actualizar estado -> CANCELADA
            UC->>OUTBOX: SuscripcionCancelada
        end
        OUTBOX->>RMQ: Publicar eventos
        RMQ-->>M1: Actualizar rol PREMIUM
        RMQ-->>M8: Enviar notificaciones
        UC-->>WH: 200 OK
    end
```

---

## Planes Predefinidos

| Plan | Codigo | Precio Mensual | Precio Anual | Caracteristicas Clave |
|------|--------|----------------|--------------|----------------------|
| FREE | `FREE` | $0 | $0 | Cotizaciones delayed, 5 alertas, portafolio basico |
| PRO | `PRO` | $29.99 | $299.99 | Cotizaciones tiempo real, alertas ilimitadas, analisis tecnico, API access |
| PREMIUM | `PREMIUM` | $79.99 | $799.99 | Todo PRO + datos Level 2, backtesting, prioridad soporte, trading avanzado |

---

## Estado Actual

- [ ] Entidades JPA (Plan, Suscripcion, Factura, Pago)
- [ ] Repositories Spring Data
- [ ] Puertos (Interfaces) en application
- [ ] StripeClientAdapter con Stripe Java SDK
- [ ] Webhook endpoint con verificacion firma (Stripe-Signature header)
- [ ] Stripe Checkout Session para suscripciones
- [ ] Stripe Customer Portal para autogestion
- [ ] Sincronizacion estado suscripcion via webhooks
- [ ] Publicador Outbox para eventos propios
- [ ] Consumidor evento UsuarioRegistrado (M1) -> crear Customer
- [ ] Controladores REST
- [ ] Tests unitarios (Mockito + Stripe Mock)
- [ ] Tests integracion (Testcontainers + Stripe CLI)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Configuracion Clave

```yaml
spring:
  application:
    name: m10-suscripciones-pagos
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:pagos_db}

app:
  stripe:
    api-key: ${STRIPE_API_KEY}
    webhook-secret: ${STRIPE_WEBHOOK_SECRET}
    success-url: ${FRONTEND_URL}/billing/success
    cancel-url: ${FRONTEND_URL}/billing/cancel
  planes:
    free-codigo: FREE
    pro-codigo: PRO
    premium-codigo: PREMIUM
```

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M1 Identidad y Accesos](M1-Identidad-y-Accesos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)
- [M8 Notificaciones y Alertas](M8-Notificaciones-Alertas)