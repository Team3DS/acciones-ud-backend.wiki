# Arquitectura General - Acciones UD Backend

> **Version**: 1.0 | **Actualizado**: 2026-11-07 | **Estado**: Piloto en desarrollo

---

## Vision General

Backend de **Acciones UD**, plataforma de Day Trading para el mercado colombiano. Arquitectura de **8 microservicios Spring Boot** independientes, cada uno dueno de su base de datos, comunicados por **REST sincrono (via Gateway)** y **eventos asincronos (RabbitMQ)**. Organizacion interna **hexagonal (puertos y adaptadores)** en cada servicio.

```mermaid
flowchart TB
    subgraph EXTERNAL["Proveedores Externos"]
        ALPACA["Alpaca Paper Trading\nDatos IEX + Ejecucion ordenes"]
        STRIPE["Stripe Test Mode\nSuscripciones"]
        RESEND["Resend\nCorreo transaccional"]
    end

    subgraph FRONTEND["Frontend"]
        UI["React + TypeScript + Vite\nPuerto 5173"]
    end

    subgraph GATEWAY["API Gateway (8080)"]
        GW["Spring Cloud Gateway\nEnrutamiento /api/v1/**\nRate limiting · CORS · Auth proxy"]
    end

    subgraph SERVICES["Microservicios - Spring Boot 3.3 + Java 21"]
        direction LR
        
        M1["M1 Identidad (8081)\nidentidad_db\nUsuarios, Roles, MFA, JWT, Sesiones"]
        M2["M2 Cuentas/Fondos (8082)\nfondos_db\nSaldos, Reservas, Movimientos"]
        M3["M3 Catalogo (8083)\ncatalogo_db\nInstrumentos, Mercados, Simbolos"]
        M4["M4 Datos Mercado (8084)\nmercado_db + Redis\nCotizaciones Alpaca IEX, Cache"]
        M5["M5 Ordenes (8085)\nordenes_db\nCiclo vida, Coordinacion M2/M6, Alpaca"]
        M6["M6 Portafolio (8086)\nportafolio_db\nPosiciones, Reservas acciones, Valoracion"]
        M8["M8 Notificaciones (8088)\navisos_db\nCorreo Resend, In-app, Alertas"]
        M10["M10 Suscripciones (8090)\npagos_db\nPremium, Stripe, Webhooks, Watchlist"]
    end

    subgraph DATA["Persistencia - PostgreSQL 16 (Una instancia, 8 BD logicas)"]
        direction LR
        DB1[("identidad_db")]
        DB2[("fondos_db")]
        DB3[("catalogo_db")]
        DB4[("mercado_db")]
        DB5[("ordenes_db")]
        DB6[("portafolio_db")]
        DB8[("avisos_db")]
        DB10[("pagos_db")]
    end

    subgraph INFRA["Infraestructura Compartida"]
        MQ["RabbitMQ\nEventos dominio · Reintentos · DLQ"]
        REDIS[("Redis\nCache cotizaciones · Sesiones M1")]
    end

    %% Conexiones
    UI -->|HTTPS / REST| GW
    GW --> M1
    GW --> M2
    GW --> M3
    GW --> M4
    GW --> M5
    GW --> M6
    GW --> M8
    GW --> M10

    M1 --> DB1
    M2 --> DB2
    M3 --> DB3
    M4 --> DB4
    M5 --> DB5
    M6 --> DB6
    M8 --> DB8
    M10 --> DB10

    M4 --> REDIS
    M1 --> REDIS

    M1 -.->|Eventos: UsuarioRegistrado| MQ
    M5 -.->|Eventos: OrdenCreada/Ejecutada/Cancelada| MQ
    M10 -.->|Eventos: SuscripcionActivada/Cancelada/Vencida, PagoFallido| MQ

    MQ -.->|Aplicar movimientos| M2
    MQ -.->|Actualizar posiciones| M6
    M2 -.->|Confirmar procesamiento| MQ
    M6 -.->|Confirmar procesamiento| MQ
    MQ -.->|Actualizar coordinacion| M5
    MQ -.->|Procesar avisos| M8

    M4 -->|Feed IEX| ALPACA
    M5 -->|Enviar/Consultar ordenes| ALPACA
    M10 -->|Crear suscripciones| STRIPE
    STRIPE -->|Webhook verificado| GW
    M8 -->|Enviar correo| RESEND

    M5 -->|Validar instrumento| M3
    M5 -->|Reservar/liberar efectivo| M2
    M5 -->|Validar/reservar acciones| M6
    M4 -->|Consultar instrumentos| M3
    M6 -->|Consultar precios| M4

    classDef svc fill:#e8f1ff,stroke:#365f91,color:#172b4d;
    classDef db fill:#fff3d6,stroke:#b58b27,color:#47370f;
    classDef infra fill:#eee8ff,stroke:#7960a8,color:#35244f;
    classDef ext fill:#f2f2f2,stroke:#777,color:#333;
    classDef gw fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef fe fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class M1,M2,M3,M4,M5,M6,M8,M10 svc;
    class DB1,DB2,DB3,DB4,DB5,DB6,DB8,DB10,REDIS db;
    class GW gw;
    class MQ,REDIS infra;
    class ALPACA,STRIPE,RESEND ext;
    class UI fe;
```

---

## Principios Arquitecturales

| Principio | Descripcion |
|-----------|-------------|
| **Database per Service** | Cada microservicio dueno exclusivo de su BD. Nada de FK entre servicios. |
| **Hexagonal por Servicio** | Domain (reglas puras) -> Application (casos de uso) -> Infrastructure (adaptadores). |
| **Comunicacion Hibrida** | REST sincrono para consultas/comandos directos (via Gateway). Eventos async para consistencia eventual. |
| **Saga / Outbox** | Transacciones locales + tabla outbox + RabbitMQ para consistencia distribuida. |
| **Idempotencia** | Claves `idempotencyKey` en todos los comandos mutantes. |
| **Observabilidad** | `/actuator/health` obligatorio, logs JSON + correlation-id, metricas Prometheus. |

---

## Stack Tecnologico

| Capa | Tecnologia |
|------|------------|
| Lenguaje | Java 21 |
| Framework | Spring Boot 3.3.x / Spring Cloud 2023.x |
| Build | Maven multi-modulo (parent + 10 submódulos) |
| Base de datos | PostgreSQL 16 (una instancia, 8 BD logicas) |
| Mensajeria | RabbitMQ 4 (management plugin) |
| Cache | Redis 8 (TTL, pub/sub) |
| API Docs | SpringDoc OpenAPI 3 (`/v3/api-docs`, `/swagger-ui.html`) |
| Seguridad | JWT manual (JJWT), BCrypt, MFA TOTP 6 digitos |
| Trading | Alpaca Paper Trading API (IEX data) |
| Pagos | Stripe Test Mode |
| Email | Resend API |
| Contenedores | Docker Compose (dev), Dockerfile multi-stage por servicio |
| CI/CD | GitHub Actions + SonarCloud + Docker Hub/GHCR |
| Calidad | JaCoCo >= 70% cobertura, Sonar Quality Gate, SpotBugs, Checkstyle |

---

## Comunicacion Entre Servicios

### REST Sincrono (via Gateway)
```
Gateway (8080) -> /api/v1/auth/**      -> M1 (8081)
Gateway (8080) -> /api/v1/funds/**     -> M2 (8082)
Gateway (8080) -> /api/v1/catalog/**   -> M3 (8083)
Gateway (8080) -> /api/v1/market/**    -> M4 (8084)
Gateway (8080) -> /api/v1/orders/**    -> M5 (8085)
Gateway (8080) -> /api/v1/portfolio/** -> M6 (8086)
Gateway (8080) -> /api/v1/alerts/**    -> M8 (8088)
Gateway (8080) -> /api/v1/subscriptions/**, /api/v1/payments/**, /api/v1/watchlist/** -> M10 (8090)
```

### Eventos Asincronos (RabbitMQ)

```mermaid
flowchart LR
    subgraph Publishers["Publicadores"]
        M1_EVT["M1: UsuarioRegistrado"]
        M5_EVT["M5: OrdenCreada\nOrdenEjecutada\nOrdenCancelada\nOrdenRechazada"]
        M10_EVT["M10: SuscripcionActivada\nSuscripcionCancelada\nSuscripcionVencida\nPagoFallido"]
    end

    subgraph Exchange["Exchange: acciones.ud (topic)"]
        EX["acciones.ud"]
    end

    subgraph Consumers["Consumidores"]
        M2_CONS["M2: AplicarMovimientos"]
        M6_CONS["M6: ActualizarPosiciones"]
        M5_CONS["M5: CoordinarOrden"]
        M8_CONS["M8: EnviarAvisos"]
        M1_CONS["M1: NotificarUsuario"]
    end

    M1_EVT -->|routing: m1.usuario.registrado| EX
    M5_EVT -->|routing: m5.orden.*| EX
    M10_EVT -->|routing: m10.suscripcion.*, m10.pago.fallido| EX

    EX -->|queue: m2.movimientos| M2_CONS
    EX -->|queue: m6.posiciones| M6_CONS
    EX -->|queue: m5.coordinacion| M5_CONS
    EX -->|queue: m8.avisos| M8_CONS
    EX -->|queue: m1.notificaciones| M1_CONS

    classDef pub fill:#e8f1ff,stroke:#365f91;
    classDef exc fill:#fef3c7,stroke:#f59e0b;
    classDef con fill:#ecfdf5,stroke:#10b981;

    class M1_EVT,M5_EVT,M10_EVT pub;
    class EX exc;
    class M2_CONS,M6_CONS,M5_CONS,M8_CONS,M1_CONS con;
```

---

## Estructura del Proyecto

```
backend/
├── pom.xml                          # Parent POM (10 modulos)
├── acciones-common/                 # Shared kernel: DTOs, eventos, excepciones, utilidades
├── gateway/                         # Spring Cloud Gateway
├── m1-identidad/                    # Implementado (PR #15)
├── m2-cuentas-fondos/               # Esqueleto
├── m3-catalogo-mercados/            # Esqueleto
├── m4-datos-mercado/                # Esqueleto
├── m5-ordenes-ejecucion/            # Esqueleto
├── m6-portafolio/                   # Esqueleto
├── m8-notificaciones/               # Esqueleto
├── m10-suscripciones-pagos/         # Esqueleto
├── docker-compose.yml               # 8 servicios + gateway + PG + Redis + RMQ
├── init-multi-db.sh                 # Crea 8 BDs en Postgres
├── CONTRIBUTING.md                  # Guia de contribucion, flujo, contratos, DoD
└── README.md                        # Documentacion principal
```

### Modulo `acciones-common` (Shared Kernel)
- DTOs de eventos compartidos
- Excepciones base (`BusinessException`, `NotFoundException`)
- Utilidades monetarias (`MonetaryUtil` - BigDecimal scale 2 HALF_UP)
- Constantes de routing keys RabbitMQ

---

## Hexagonal por Microservicio (Patron Comun)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN (Nucleo - Sin deps externas)"]
        ENTITIES["Entidades JPA\n@Entity, @Table"]
        VALUE_OBJ["Value Objects\nEmbeddables, Records"]
        DOMAIN_EVT["Eventos de Dominio\nRecords inmutables"]
        REPOS_PORT["Puertos Salida\nInterfaces Repository"]
        EXT_PORT["Puertos Salida\nClientes HTTP, Mensajeria"]
    end

    subgraph APPLICATION["APPLICATION (Casos de uso)"]
        USE_CASES["Casos de uso / Services\n@Service, @Transactional"]
        DTO_IN["DTOs Entrada\nRequests, Commands"]
        DTO_OUT["DTOs Salida\nResponses, Projections"]
        IN_PORTS["Puertos Entrada\nInterfaces Use Case"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE (Adaptadores)"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            REST_CTRL["REST Controllers\n@RestController"]
            MSG_CONS["Message Consumers\n@RabbitListener"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_REPO["JPA Repositories\nimplementan RepositoryPort"]
            REDIS_ADAP["Redis Adapters\nStringRedisTemplate"]
            RABBIT_PUB["RabbitMQ Publishers\nRabbitTemplate"]
            HTTP_CLIENT["HTTP Clients\nWebClient / RestClient"]
        end
        subgraph CONFIG["Configuracion"]
            SECURITY["SecurityConfig\nJWT, CORS, CSRF"]
            OPENAPI["OpenApiConfig\nSwagger UI"]
            BEANS["@Configuration beans"]
        end
    end

    %% Dependencias (solo hacia adentro)
    ADAPTER_IN --> IN_PORTS
    IN_PORTS --> USE_CASES
    USE_CASES --> REPOS_PORT
    USE_CASES --> EXT_PORT
    USE_CASES --> DOMAIN_EVT
    USE_CASES --> ENTITIES
    USE_CASES --> VALUE_OBJ

    JPA_REPO -.->|implements| REPOS_PORT
    REDIS_ADAP -.->|implements| EXT_PORT
    RABBIT_PUB -.->|implements| EXT_PORT
    HTTP_CLIENT -.->|implements| EXT_PORT

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4d;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class ENTITIES,VALUE_OBJ,DOMAIN_EVT,REPOS_PORT,EXT_PORT dom;
    class USE_CASES,DTO_IN,DTO_OUT,IN_PORTS app;
    class REST_CTRL,MSG_CONS,JPA_REPO,REDIS_ADAP,RABBIT_PUB,HTTP_CLIENT,SECURITY,OPENAPI,BEANS infra;
```

---

## Metricas y Salud

| Endpoint | Descripcion |
|----------|-------------|
| `GET /actuator/health` | Health check completo (DB, Redis, RMQ, disk) |
| `GET /actuator/health/liveness` | Kubernetes liveness probe |
| `GET /actuator/health/readiness` | Kubernetes readiness probe |
| `GET /actuator/metrics` | Metricas Prometheus |
| `GET /actuator/prometheus` | Formato Prometheus scrape |
| `GET /v3/api-docs` | OpenAPI 3 JSON |
| `GET /swagger-ui.html` | Swagger UI interactivo |

---

## Enlaces Relacionados

- [Despliegue e Infraestructura](Despliegue-Infraestructura)
- [Contratos REST y Eventos](Contratos-REST-y-Eventos)
- [M1 Identidad y Accesos](Microservicios/M1-Identidad-y-Accesos)
- [M2 Cuentas y Fondos](Microservicios/M2-Cuentas-y-Fondos)
- [M3 Catalogo de Mercados](Microservicios/M3-Catalogo-Mercados)
- [M4 Datos de Mercado](Microservicios/M4-Datos-Mercado)
- [M5 Ordenes y Ejecucion](Microservicios/M5-Ordenes-Ejecucion)
- [M6 Portafolio](Microservicios/M6-Portafolio)
- [M8 Notificaciones y Alertas](Microservicios/M8-Notificaciones-Alertas)
- [M10 Suscripciones y Pagos](Microservicios/M10-Suscripciones-Pagos)
- [Guia de Desarrollo](Guias/Guia-Desarrollo)
- [Decisiones ADR](Guias/Decisiones-ADR)