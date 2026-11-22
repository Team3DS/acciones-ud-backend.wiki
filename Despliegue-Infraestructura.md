# Despliegue e Infraestructura - Acciones UD Backend

> **Version**: 1.0 | **Actualizado**: 2026-11-07 | **Entornos**: Local (Docker Compose) -> Staging (Railway) -> Prod (Railway/AWS)

---

## Diagrama de Despliegue - Docker Compose (Desarrollo Local)

```mermaid
flowchart TB
    subgraph HOST["Host Local (Windows/Linux/macOS)"]
        subgraph COMPOSE["Docker Compose Network: acciones-ud-network"]
            direction TB
            
            subgraph INFRA["Infraestructura"]
                PG[("PostgreSQL 16\nPuerto 5432\nVolumen: postgres-data")]
                RD[("Redis 8\nPuerto 6379\nVolumen: redis-data")]
                RMQ["RabbitMQ 4\nPuerto 5672 / 15672\nVolumen: rabbitmq-data"]
            end
            
            subgraph GW["Gateway"]
                GW_SVC["Gateway Service\nPuerto 8080\nDockerfile: gateway/Dockerfile"]
            end
            
            subgraph SVCS["Microservicios"]
                direction LR
                M1["M1 Identidad\n8081\nDB: identidad_db"]
                M2["M2 Cuentas/Fondos\n8082\nDB: fondos_db"]
                M3["M3 Catalogo\n8083\nDB: catalogo_db"]
                M4["M4 Datos Mercado\n8084\nDB: mercado_db + Redis"]
                M5["M5 Ordenes\n8085\nDB: ordenes_db"]
                M6["M6 Portafolio\n8086\nDB: portafolio_db"]
                M8["M8 Notificaciones\n8088\nDB: avisos_db"]
                M10["M10 Suscripciones\n8090\nDB: pagos_db"]
            end
        end
    end

    %% Dependencias
    GW_SVC --> PG
    GW_SVC --> RD
    
    M1 --> PG
    M1 --> RD
    M1 --> RMQ
    
    M2 --> PG
    M2 --> RD
    M2 --> RMQ
    
    M3 --> PG
    M3 --> RD
    M3 --> RMQ
    
    M4 --> PG
    M4 --> RD
    M4 --> RMQ
    
    M5 --> PG
    M5 --> RD
    M5 --> RMQ
    
    M6 --> PG
    M6 --> RD
    M6 --> RMQ
    
    M8 --> PG
    M8 --> RD
    M8 --> RMQ
    
    M10 --> PG
    M10 --> RMQ

    %% Health checks
    PG -.->|pg_isready| HC1["Health Check"]
    RD -.->|redis-cli ping| HC2["Health Check"]
    RMQ -.->|rabbitmq-diagnostics| HC3["Health Check"]
    M1 -.->|/actuator/health| HC4["Health Check"]
    M2 -.->|/actuator/health| HC5["Health Check"]
    M3 -.->|/actuator/health| HC6["Health Check"]
    M4 -.->|/actuator/health| HC7["Health Check"]
    M5 -.->|/actuator/health| HC8["Health Check"]
    M6 -.->|/actuator/health| HC9["Health Check"]
    M8 -.->|/actuator/health| HC10["Health Check"]
    M10 -.->|/actuator/health| HC11["Health Check"]
    GW_SVC -.->|/actuator/health| HC12["Health Check"]

    classDef infra fill:#eee8ff,stroke:#7960a8,color:#35244f;
    classDef gw fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef svc fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef db fill:#fff3d6,stroke:#b58b27,color:#47370f;
    classDef hc fill:#fecaca,stroke:#ef4444,color:#7f1d1d;

    class PG,RD,RMQ infra;
    class GW_SVC gw;
    class M1,M2,M3,M4,M5,M6,M8,M10 svc;
    class HC1,HC2,HC3,HC4,HC5,HC6,HC7,HC8,HC9,HC10,HC11,HC12 hc;
```

---

## Docker Compose - Servicios Definidos

```yaml
# docker-compose.yml (extracto clave)
services:
  # Infraestructura
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER:-acciones_ud}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-acciones_ud}
      POSTGRES_MULTIPLE_DATABASES: identidad_db,fondos_db,catalogo_db,mercado_db,ordenes_db,portafolio_db,avisos_db,pagos_db
    ports: ["5432:5432"]
    volumes: [postgres-data:/var/lib/postgresql/data, ./init-multi-db.sh:/docker-entrypoint-initdb.d/init-multi-db.sh]
    healthcheck: {test: ["CMD-SHELL", "pg_isready -U acciones_ud"], interval: 10s, timeout: 5s, retries: 5}

  redis:
    image: redis:8-alpine
    ports: ["6379:6379"]
    volumes: [redis-data:/data]
    healthcheck: {test: ["CMD", "redis-cli", "ping"], interval: 10s, timeout: 3s, retries: 5}

  rabbitmq:
    image: rabbitmq:4-management-alpine
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER:-acciones_ud}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:-acciones_ud}
    ports: ["5672:5672", "15672:15672"]
    volumes: [rabbitmq-data:/var/lib/rabbitmq]
    healthcheck: {test: ["CMD", "rabbitmq-diagnostics", "check_running"], interval: 10s, timeout: 5s, retries: 5}

  # Gateway
  gateway:
    build: {context: ., dockerfile: gateway/Dockerfile}
    ports: ["8080:8080"]
    environment: [REDIS_HOST=redis, REDIS_PORT=6379, EUREKA_URL=http://eureka:8761/eureka]
    depends_on: {redis: {condition: service_healthy}}

  # Microservicios (patron identico)
  m1-identidad:
    build: {context: ., dockerfile: m1-identidad/Dockerfile}
    ports: ["8081:8081"]
    environment:
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_NAME=identidad_db
      - DB_USER=${DB_USER:-acciones_ud}
      - DB_PASSWORD=${DB_PASSWORD:-acciones_ud}
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - RABBITMQ_HOST=rabbitmq
      - RABBITMQ_PORT=5672
      - RABBITMQ_USER=${RABBITMQ_USER:-acciones_ud}
      - RABBITMQ_PASSWORD=${RABBITMQ_PASSWORD:-acciones_ud}
    depends_on:
      postgres: {condition: service_healthy}
      redis: {condition: service_healthy}
      rabbitmq: {condition: service_healthy}
  # ... m2, m3, m4, m5, m6, m8, m10 igual cambiando DB_NAME y puerto

volumes:
  postgres-data:
  redis-data:
  rabbitmq-data:
```

---

## Variables de Entorno Requeridas

### Archivo `.env` (copiar desde `.env.example`)

```bash
# Base de datos
DB_HOST=localhost
DB_PORT=5432
DB_USER=acciones_ud
DB_PASSWORD=acciones_ud

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# RabbitMQ
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USER=acciones_ud
RABBITMQ_PASSWORD=acciones_ud

# Alpaca Paper Trading (REQUERIDO para M4, M5)
ALPACA_API_KEY=your_paper_api_key
ALPACA_API_SECRET=your_paper_api_secret
ALPACA_BASE_URL=https://paper-api.alpaca.markets

# Resend Email (REQUERIDO para M8)
RESEND_API_KEY=re_xxxxxxxxxxxxx

# Stripe en modo de prueba (M10; sin ellas M10 arranca, pero el pago responde 503)
STRIPE_API_KEY=rk_test_xxxxxxxxxxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxx

# Frontend al que vuelve el usuario desde Stripe Checkout (sin / final)
FRONTEND_URL=http://127.0.0.1:5173

# Token compartido M8 -> M10 (/internal/**); el compose lo pasa a M10 como M10_INTERNAL_TOKEN
M8_SERVICE_TOKEN=generar_64_caracteres_hex

# JWT (generar secreto seguro 64+ chars)
JWT_SECRET=your_super_secret_jwt_key_min_64_chars_base64_encoded

# Cifrado M1 (clave AES-256 Base64 32 bytes)
CIFRADO_KEY=MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=

# Service Discovery (opcional)
EUREKA_URL=http://localhost:8761/eureka
```

### Variables por Servicio (inyeccion en Docker Compose)

| Variable | M1 | M2 | M3 | M4 | M5 | M6 | M8 | M10 |
|----------|----|----|----|----|----|----|----|-----|
| `DB_NAME` | identidad_db | fondos_db | catalogo_db | mercado_db | ordenes_db | portafolio_db | avisos_db | pagos_db |
| `SERVER_PORT` | 8081 | 8082 | 8083 | 8084 | 8085 | 8086 | 8088 | 8090 |
| `ALPACA_*` | - | - | - | Requerido | Requerido | - | - | - |
| `RESEND_API_KEY` | - | - | - | - | - | - | Requerido | - |
| `STRIPE_*` | - | - | - | - | - | - | - | Requerido para cobrar |
| `FRONTEND_URL` | - | - | - | - | - | - | - | Requerido |
| `M8_SERVICE_TOKEN` / `M10_INTERNAL_TOKEN` | - | - | - | - | - | - | `M8_SERVICE_TOKEN` | `M10_INTERNAL_TOKEN` (mismo valor) |

---

## Despliegue en Staging / Produccion (Railway / Cloud)

### Arquitectura Objetivo (Staging -> Prod)

```mermaid
flowchart TB
    subgraph DNS["DNS / CDN"]
        CF["Cloudflare / AWS CloudFront\nSSL/TLS · WAF · Rate Limit"]
    end

    subgraph GATEWAY_PROD["Gateway (Managed)"]
        GW_K8S["Spring Cloud Gateway\nReplicas: 3+\nHPA: CPU>70%\nConfig: Spring Cloud Config"]
    end

    subgraph SERVICES_PROD["Microservicios (Containerizados)"]
        direction LR
        M1_K["M1 Identidad\nReplicas: 2-5"]
        M2_K["M2 Cuentas/Fondos\nReplicas: 2-5"]
        M3_K["M3 Catalogo\nReplicas: 2-3"]
        M4_K["M4 Datos Mercado\nReplicas: 3-10 (cache heavy)"]
        M5_K["M5 Ordenes\nReplicas: 3-10 (critical path)"]
        M6_K["M6 Portafolio\nReplicas: 2-5"]
        M8_K["M8 Notificaciones\nReplicas: 2-5"]
        M10_K["M10 Suscripciones\nReplicas: 2-3"]
    end

    subgraph DATA_PROD["Datos (Managed Services)"]
        direction LR
        PG_M["PostgreSQL Managed\n(Railway / AWS RDS / Cloud SQL)\n1 instancia por servicio o esquemas separados\nBackups automaticos · PITR · Read Replicas"]
        REDIS_M["Redis Managed\n(Railway / AWS ElastiCache / Cloud Memorystore)\nCluster mode · Multi-AZ"]
        RMQ_M["RabbitMQ Managed\n(CloudAMQP / RabbitMQ on K8s / AWS MQ)\nHA queues · Quorum queues"]
    end

    subgraph EXT_PROD["Externos (Produccion Real)"]
        ALPACA_P["Alpaca Live/Paper\nAPI Keys rotadas"]
        STRIPE_P["Stripe Live\nWebhooks HTTPS verificados"]
        RESEND_P["Resend\nDominio verificado"]
    end

    CF --> GW_K8S
    GW_K8S --> M1_K
    GW_K8S --> M2_K
    GW_K8S --> M3_K
    GW_K8S --> M4_K
    GW_K8S --> M5_K
    GW_K8S --> M6_K
    GW_K8S --> M8_K
    GW_K8S --> M10_K

    M1_K --> PG_M
    M2_K --> PG_M
    M3_K --> PG_M
    M4_K --> PG_M
    M4_K --> REDIS_M
    M5_K --> PG_M
    M6_K --> PG_M
    M8_K --> PG_M
    M10_K --> PG_M

    M1_K -.-> RMQ_M
    M5_K -.-> RMQ_M
    M10_K -.-> RMQ_M
    RMQ_M -.-> M2_K
    RMQ_M -.-> M6_K
    RMQ_M -.-> M5_K
    RMQ_M -.-> M8_K

    M4_K --> ALPACA_P
    M5_K --> ALPACA_P
    M10_K --> STRIPE_P
    STRIPE_P -.-> GW_K8S
    M8_K --> RESEND_P

    classDef cf fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef gw fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef svc fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef data fill:#fff3d6,stroke:#b58b27,color:#47370f;
    classDef ext fill:#f2f2f2,stroke:#777,color:#333;

    class CF cf;
    class GW_K8S gw;
    class M1_K,M2_K,M3_K,M4_K,M5_K,M6_K,M8_K,M10_K svc;
    class PG_M,REDIS_M,RMQ_M data;
    class ALPACA_P,STRIPE_P,RESEND_P ext;
```

### Decision: Base de Datos - Una Instancia vs Separadas

| Enfoque | Ventajas | Desventajas | Recomendacion |
|---------|----------|-------------|---------------|
| **Una instancia PG, 8 BD logicas** (actual) | Simple, barato, facil backup unico, migracion facil | Punto unico de falla, "noisy neighbor", escalado acoplado | **Piloto / Dev / Staging inicial** |
| **Una instancia PG por servicio** | Aislamiento total, escalado independiente, seguridad, compliance | Mas caro, operaciones complejas, backups multiples | **Produccion (Railway permite 1 DB por servicio barato)** |
| **Esquemas separados en 1 instancia** | Compromiso: aislamiento logico, 1 backup | Aun shared resources, permisos complejos | Solo si presupuesto muy ajustado |

**Decision del equipo (ADR-001)**: Para el piloto mantener **una instancia multi-DB**. Para staging/produccion migrar a **PostgreSQL managed por servicio en Railway** (un addon DB por microservicio). Railway permite aprovisionar PostgreSQL independiente por servicio con costo marginal bajo.

---

## Dockerfile Multi-Stage (Patron Comun)

```dockerfile
# m1-identidad/Dockerfile (ejemplo)
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY m1-identidad/pom.xml m1-identidad/pom.xml
COPY acciones-common/pom.xml acciones-common/pom.xml  # si existe
RUN mvn -B dependency:go-offline -pl m1-identidad -am

COPY . .
RUN mvn -B package -pl m1-identidad -am -DskipTests

FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -u 1001 -S appuser -G appgroup
COPY --from=builder /app/m1-identidad/target/m1-identidad-*.jar app.jar
USER appuser
EXPOSE 8081
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75 -Djava.security.egd=file:/dev/./urandom"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

---

## Health Checks y Observabilidad en Produccion

```yaml
# Kubernetes deployment snippet (futuro)
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8081
  initialDelaySeconds: 60
  periodSeconds: 30
  timeoutSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8081
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3

resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
```

---

## Comandos Operativos

```bash
# Levantar todo en local
cd backend
cp .env.example .env  # editar con claves reales
docker compose up -d

# Ver logs
docker compose logs -f m1-identidad
docker compose logs -f m5-ordenes-ejecucion

# Health checks
curl http://localhost:8080/actuator/health  # Gateway
curl http://localhost:8081/actuator/health  # M1
# ... 8082-8090 para cada servicio

# Acceder a UIs admin
# RabbitMQ Management: http://localhost:15672 (acciones_ud / acciones_ud)
# PG: psql -h localhost -U acciones_ud -d identidad_db

# Rebuild un servicio
docker compose build m1-identidad && docker compose up -d m1-identidad

# Limpiar todo
docker compose down -v  # -v elimina volumenes (¡pierde datos!)
```

---

## CI/CD Pipeline (GitHub Actions)

```mermaid
flowchart LR
    subgraph CI["Continuous Integration"]
        PUSH["Push a feature/*"]
        LINT["Lint + Checkstyle\n+ SpotBugs"]
        TEST_UNIT["Test Unitarias\nJUnit 5 + Mockito"]
        TEST_INT["Test Integracion\nTestcontainers (PG, RMQ, Redis)"]
        SONAR["SonarCloud\nQuality Gate + Coverage >=70%"]
        BUILD["Docker Build\nMulti-stage + Scan"]
    end

    subgraph CD["Continuous Deployment"]
        DEV["Deploy to dev\n(Railway preview env)"]
        SMOKE["Smoke Tests\nHealth + Contratos"]
        MAIN["Merge a main\n(Merge commit)"]
        PROD["Deploy to prod\n(Railway production)"]
        MON["Monitoreo\nAlertas + Logs"]
    end

    PUSH --> LINT --> TEST_UNIT --> TEST_INT --> SONAR --> BUILD
    BUILD --> DEV --> SMOKE
    SMOKE -->|PR approved + CI green| MAIN
    MAIN --> PROD --> MON

    classDef ci fill:#e8f1ff,stroke:#365f91;
    classDef cd fill:#ecfdf5,stroke:#10b981;

    class PUSH,LINT,TEST_UNIT,TEST_INT,SONAR,BUILD ci;
    class DEV,SMOKE,MAIN,PROD,MON cd;
```

---

## Enlaces Relacionados

- [Arquitectura General](Arquitectura-General)
- [Variables de Entorno y Config](Guias/Variables-de-Entorno-y-Config)
- [Guia de Desarrollo](Guias/Guia-Desarrollo)
- [M1 Identidad y Accesos](Microservicios/M1-Identidad-y-Accesos)