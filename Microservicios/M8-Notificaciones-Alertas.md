# M8 - Notificaciones y Alertas

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8088 | **BD**: `avisos_db`

---

## Responsabilidad

Gestion de notificaciones transaccionales y alertas: envio de correos via Resend (MFA, bienvenida, confirmacion ordenes, ejecuciones, alertas precio), notificaciones in-app, gestion de preferencias de notificacion, alertas de precio configurables por usuario.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m8notificaciones.domain"]
        NOTIFICACION["Notificacion (Entity)\n@Table(notificacion)\n- id, userId, tipo, titulo, mensaje, leida, datosAdicionales, creadoEn"]
        ALERTA_PRECIO["AlertaPrecio (Entity)\n@Table(alerta_precio)\n- id, userId, symbol, precioObjetivo, condicion, activa, creadaEn, disparadaEn"]
        PREF_NOTIF["PreferenciaNotificacion (Entity)\n@Table(preferencia_notificacion)\n- userId, emailHabilitado, pushHabilitado, tiposHabilitados"]
        TIPO_NOTIF["TipoNotificacion (Enum)\nMFA, BIENVENIDA, ORDEN_CREADA, ORDEN_EJECUTADA, ORDEN_CANCELADA, ORDEN_RECHAZADA, SUSCRIPCION, ALERTA_PRECIO, SISTEMA"]
        COND_ALERTA["CondicionAlerta (Enum)\nMAYOR_QUE, MENOR_QUE, CRUZA_ARRIBA, CRUZA_ABAJO"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m8notificaciones.application"]
        USE_CASE_EMAIL["EnviarEmailUseCase"]
        USE_CASE_INAPP["CrearNotificacionInAppUseCase"]
        USE_CASE_ALERTA_CREAR["CrearAlertaPrecioUseCase"]
        USE_CASE_ALERTA_EVAL["EvaluarAlertasPrecioUseCase"]
        USE_CASE_PREF["GestionarPreferenciasUseCase"]
        USE_CASE_LISTAR["ListarNotificacionesUseCase"]
        PORT_OUT_RESEND["ResendEmailPort"]
        PORT_OUT_NOTIF["NotificacionRepositoryPort"]
        PORT_OUT_ALERTA["AlertaPrecioRepositoryPort"]
        PORT_OUT_PREF["PreferenciaRepositoryPort"]
        PORT_OUT_M4["DatosMercadoClientPort"]
        PORT_OUT_EVT["OutboxPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m8notificaciones.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            NOTIF_CTRL["NotificacionController\n@RestController\n/api/v1/notifications/**"]
            ALERTA_CTRL["AlertaController\n@RestController\n/api/v1/alerts/**"]
            MSG_CONS["NotificacionMessageConsumer\n@RabbitListener"]
            SCHED["AlertaScheduler\n@Scheduled"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            RESEND_ADAP["ResendEmailAdapter\nWebClient + templates"]
            JPA_NOTIF["NotificacionJpaRepository"]
            JPA_ALERTA["AlertaPrecioJpaRepository"]
            JPA_PREF["PreferenciaNotificacionJpaRepository"]
            JPA_ADAP_NOTIF["JpaNotificacionRepositoryAdapter"]
            JPA_ADAP_ALERTA["JpaAlertaPrecioRepositoryAdapter"]
            JPA_ADAP_PREF["JpaPreferenciaRepositoryAdapter"]
            M4_CLIENT["DatosMercadoRestClient\nWebClient"]
            OUTBOX_PUB["OutboxPublisher"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
            RESEND_CFG["ResendConfig"]
        end
    end

    NOTIF_CTRL --> USE_CASE_LISTAR
    ALERTA_CTRL --> USE_CASE_ALERTA_CREAR
    ALERTA_CTRL --> USE_CASE_PREF
    MSG_CONS --> USE_CASE_EMAIL
    MSG_CONS --> USE_CASE_INAPP
    SCHED --> USE_CASE_ALERTA_EVAL

    USE_CASE_EMAIL --> PORT_OUT_RESEND
    USE_CASE_EMAIL --> PORT_OUT_NOTIF
    USE_CASE_INAPP --> PORT_OUT_NOTIF
    USE_CASE_ALERTA_CREAR --> PORT_OUT_ALERTA
    USE_CASE_ALERTA_EVAL --> PORT_OUT_ALERTA
    USE_CASE_ALERTA_EVAL --> PORT_OUT_M4
    USE_CASE_ALERTA_EVAL --> PORT_OUT_EMAIL
    USE_CASE_PREF --> PORT_OUT_PREF
    USE_CASE_LISTAR --> PORT_OUT_NOTIF

    RESEND_ADAP -.->|implements| PORT_OUT_RESEND
    JPA_ADAP_NOTIF -.->|implements| PORT_OUT_NOTIF
    JPA_ADAP_ALERTA -.->|implements| PORT_OUT_ALERTA
    JPA_ADAP_PREF -.->|implements| PORT_OUT_PREF
    M4_CLIENT -.->|implements| PORT_OUT_M4
    OUTBOX_PUB -.->|implements| PORT_OUT_EVT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class NOTIFICACION,ALERTA_PRECIO,PREF_NOTIF,TIPO_NOTIF,COND_ALERTA dom;
    class USE_CASE_EMAIL,USE_CASE_INAPP,USE_CASE_ALERTA_CREAR,USE_CASE_ALERTA_EVAL,USE_CASE_PREF,USE_CASE_LISTAR,PORT_OUT_RESEND,PORT_OUT_NOTIF,PORT_OUT_ALERTA,PORT_OUT_PREF,PORT_OUT_M4,PORT_OUT_EVT app;
    class NOTIF_CTRL,ALERTA_CTRL,MSG_CONS,SCHED,RESEND_ADAP,JPA_NOTIF,JPA_ALERTA,JPA_PREF,JPA_ADAP_NOTIF,JPA_ADAP_ALERTA,JPA_ADAP_PREF,M4_CLIENT,OUTBOX_PUB,SEC_CFG,OA_CFG,RAB_CFG,RESEND_CFG infra;
```

---

## Diagrama de Clases (Entidades Principales)

```mermaid
classDiagram
    class Notificacion {
        +Long id
        +Long userId
        +TipoNotificacion tipo
        +String titulo
        +String mensaje
        +boolean leida
        +Map~String, Object~ datosAdicionales
        +Instant creadoEn
        +void marcarLeida()
    }

    class AlertaPrecio {
        +Long id
        +Long userId
        +String symbol
        +BigDecimal precioObjetivo
        +CondicionAlerta condicion
        +boolean activa
        +Instant creadaEn
        +Instant disparadaEn
        +boolean evaluar(BigDecimal precioActual)
        +void disparar()
    }

    class PreferenciaNotificacion {
        +Long userId PK
        +boolean emailHabilitado
        +boolean pushHabilitado
        +Set~TipoNotificacion~ tiposHabilitados
        +boolean debeEnviar(TipoNotificacion, String canal)
    }

    class NotificacionRepositoryPort {
        <<interface>>
        +Page~Notificacion~ findByUserId(Long, Pageable)
        +List~Notificacion~ findNoLeidasByUserId(Long)
        +Notificacion save(Notificacion)
        +long countNoLeidasByUserId(Long)
    }

    class AlertaPrecioRepositoryPort {
        <<interface>>
        +List~AlertaPrecio~ findActivasBySymbol(String)
        +List~AlertaPrecio~ findByUserId(Long)
        +Optional~AlertaPrecio~ findById(Long)
        +AlertaPrecio save(AlertaPrecio)
    }

    class ResendEmailPort {
        <<interface>>
        +void enviar(EmailRequest)
    }

    class DatosMercadoClientPort {
        <<interface>>
        +Cotizacion obtenerCotizacion(String symbol)
    }

    NotificacionRepositoryPort <|.. JpaNotificacionRepositoryAdapter : implements
    AlertaPrecioRepositoryPort <|.. JpaAlertaPrecioRepositoryAdapter : implements
    ResendEmailAdapter <|.. ResendEmailPort : implements
```

---

## Esquema de Base de Datos (`avisos_db`)

```mermaid
erDiagram
    NOTIFICACION {
        bigint id PK
        bigint user_id
        varchar(30) tipo
        varchar(200) titulo
        text mensaje
        boolean leida
        jsonb datos_adicionales
        timestamp creado_en
    }

    ALERTA_PRECIO {
        bigint id PK
        bigint user_id
        varchar(20) symbol
        numeric(19,4) precio_objetivo
        varchar(20) condicion
        boolean activa
        timestamp creada_en
        timestamp disparada_en
    }

    PREFERENCIA_NOTIFICACION {
        bigint user_id PK
        boolean email_habilitado
        boolean push_habilitado
        jsonb tipos_habilitados
    }
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/notifications` | Listar notificaciones usuario (paginado, filtros) |
| `PATCH` | `/notifications/{id}/read` | Marcar como leida |
| `POST` | `/alerts/price` | Crear alerta de precio (symbol, targetPrice, condition) |
| `GET` | `/alerts/price` | Listar alertas usuario |
| `DELETE` | `/alerts/price/{id}` | Eliminar alerta |
| `PATCH` | `/preferences` | Actualizar preferencias notificacion |
| `GET` | `/preferences` | Obtener preferencias |
| `POST` | `/notifications/test-email` | Enviar email de prueba (dev) |

---

## Eventos Consumidos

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

---

## Evaluacion de Alertas de Precio

```mermaid
flowchart TB
    SCHED["Scheduler\n@Scheduled(fixedRate=60s)"]
    ALERTAS["AlertaPrecioRepository\nfindAllActivas()"]
    GROUP["Agrupar por symbol"]
    M4_CLIENT["M4 DatosMercadoClient\nobtenerCotizaciones(symbols)"]
    EVAL["EvaluarAlertaService\nalerta.evaluar(precioActual)"]
    DISPARAR["Si true -> alerta.disparar()\nEnviar email + in-app\nOutbox: AlertaPrecioDisparada"]

    SCHED --> ALERTAS
    ALERTAS --> GROUP
    GROUP --> M4_CLIENT
    M4_CLIENT --> EVAL
    EVAL --> DISPARAR

    classDef sched fill:#fef3c7,stroke:#f59e0b;
    classDef repo fill:#e8f1ff,stroke:#365f91;
    classDef cli fill:#ecfdf5,stroke:#10b981;
    classDef eval fill:#fff3d6,stroke:#b58b27;
    classDef disp fill:#fecaca,stroke:#ef4444;

    class SCHED sched;
    class ALERTAS repo;
    class M4_CLIENT cli;
    class EVAL eval;
    class DISPARAR disp;
```

---

## Templates de Email (Resend)

- `mfa-code.html` - Codigo MFA 6 digitos
- `welcome.html` - Bienvenida plataforma
- `order-created.html` - Confirmacion orden
- `order-executed.html` - Ejecucion con fills
- `order-cancelled.html` - Cancelacion
- `order-rejected.html` - Rechazo con motivo
- `subscription-welcome.html` - Bienvenida Premium
- `subscription-cancelled.html` - Fin suscripcion
- `payment-failed.html` - Reintento pago
- `price-alert.html` - Alerta precio disparada

---

## Estado Actual

- [ ] Entidades JPA (Notificacion, AlertaPrecio, PreferenciaNotificacion)
- [ ] Repositories Spring Data
- [ ] Puertos (Interfaces) en application
- [ ] ResendEmailAdapter con WebClient + templates Thymeleaf
- [ ] Consumidor RabbitMQ para eventos M1, M5, M10
- [ ] Scheduler evaluacion alertas precio (cada 60s)
- [ ] Publicador Outbox para eventos propios
- [ ] Controladores REST
- [ ] Tests unitarios (Mockito)
- [ ] Tests integracion (Testcontainers + WireMock Resend)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Configuracion Clave

```yaml
spring:
  application:
    name: m8-notificaciones
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:avisos_db}

app:
  resend:
    api-key: ${RESEND_API_KEY}
    from-email: "Acciones UD <noreply@accionesud.com>"
  alertas:
    scheduler-enabled: true
    interval-seconds: 60
  m4-client:
    base-url: http://m4-datos-mercado:8084
```

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M1 Identidad y Accesos](M1-Identidad-y-Accesos)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)
- [M10 Suscripciones y Pagos](M10-Suscripciones-Pagos)
- [M4 Datos de Mercado](M4-Datos-Mercado)