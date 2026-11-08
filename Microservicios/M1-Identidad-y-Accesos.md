# M1 - Identidad y Accesos

> **Version**: 1.0 | **Actualizado**: 2026-11-07 | **Estado**: Implementado (PR #15) | **Puerto**: 8081 | **BD**: `identidad_db`

---

## Responsabilidad

Gestion completa de identidad: registro de usuarios, autenticacion JWT + MFA (TOTP 6 digitos), gestion de roles y permisos, sesiones con refresh tokens en Redis, publicacion de eventos de dominio via outbox/RabbitMQ.

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m1identidad.domain"]
        USER["User (Entity)\n@Table(usuario)"]
        ROL["Rol (Entity)\n@Table(rol)"]
        USER_ROL["UsuarioRol (Entity)\n@Table(usuario_rol)\n@IdClass(UsuarioRolId)"]
        USER_MKT["UsuarioMercadoInteres\n@Table(usuario_mercado_interes)"]
        USER_SEC["UsuarioSectorInteres\n@Table(usuario_sector_interes)"]
        HIST["HistorialEstadoUsuario\n@Table(historial_estado_usuario)"]
        OUTBOX["OutboxEvento (Entity)\n@Table(outbox_evento)"]
        DOMAIN_EVT["Domain Events\nRecords inmutables"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m1identidad.application"]
        USE_CASE["RegisterUserUseCase\n@Service @Transactional"]
        APP_SVC["UserApplicationService\n@Service @Transactional\nLogin, MFA, Refresh, Logout, Roles"]
        PORT_OUT_REPO["UserRepositoryPort\n(Interface)"]
        PORT_OUT_MFA["MfaPort\n(Interface)"]
        PORT_OUT_REFRESH["RefreshTokenPort\n(Interface)"]
        PORT_OUT_OUTBOX["OutboxPort\n(Interface)"]
        DTO_IN["RegisterUserRequest\nLoginRequest\nMfaVerifyRequest\nRefreshRequest"]
        DTO_OUT["UserInfo\nAuthResponse\nTokenPair"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m1identidad.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            AUTH_CTRL["AuthController\n@RestController\n/api/v1/auth/**"]
            USER_CTRL["UserController\n@RestController\n/api/v1/users/**"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_REPO["UserJpaRepository\nextends JpaRepository<User, Long>"]
            JPA_ADAPTER["JpaUserRepository\nimplements UserRepositoryPort"]
            MFA_SVC["MfaService\nimplements MfaPort\nStringRedisTemplate + SecureRandom"]
            REFRESH_SVC["RefreshTokenService\nimplements RefreshTokenPort\nStringRedisTemplate"]
            OUTBOX_PUB["OutboxPublisher\nimplements OutboxPort\nRabbitTemplate"]
            JWT_SVC["JwtService\nJJWT HS256 + CifradoService"]
            CIFRADO["CifradoService\nAES-256-GCM + HMAC-SHA256"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig\nJWT Filter, CORS, CSRF off"]
            OA_CFG["OpenApiConfig\nSwagger UI + JWT auth"]
            PWD_CFG["PasswordEncoderConfig\nBCrypt(12)"]
            RAB_CFG["RabbitConfig\nTopic Exchange + DLQ"]
            EXC_HAND["GlobalExceptionHandler\n@ControllerAdvice"]
        end
    end

    %% Dependencias (hacia adentro)
    AUTH_CTRL --> USE_CASE
    AUTH_CTRL --> APP_SVC
    USER_CTRL --> APP_SVC
    USE_CASE --> PORT_OUT_REPO
    USE_CASE --> PORT_OUT_MFA
    USE_CASE --> PORT_OUT_OUTBOX
    APP_SVC --> PORT_OUT_REPO
    APP_SVC --> PORT_OUT_MFA
    APP_SVC --> PORT_OUT_REFRESH
    APP_SVC --> PORT_OUT_OUTBOX
    APP_SVC --> JWT_SVC
    APP_SVC --> CIFRADO

    JPA_ADAPTER -.->|implements| PORT_OUT_REPO
    MFA_SVC -.->|implements| PORT_OUT_MFA
    REFRESH_SVC -.->|implements| PORT_OUT_REFRESH
    OUTBOX_PUB -.->|implements| PORT_OUT_OUTBOX

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class USER,ROL,USER_ROL,USER_MKT,USER_SEC,HIST,OUTBOX,DOMAIN_EVT dom;
    class USE_CASE,APP_SVC,PORT_OUT_REPO,PORT_OUT_MFA,PORT_OUT_REFRESH,PORT_OUT_OUTBOX,DTO_IN,DTO_OUT app;
    class AUTH_CTRL,USER_CTRL,JPA_REPO,JPA_ADAPTER,MFA_SVC,REFRESH_SVC,OUTBOX_PUB,JWT_SVC,CIFRADO,SEC_CFG,OA_CFG,PWD_CFG,RAB_CFG,EXC_HAND infra;
```

---

## Diagrama de Clases Completo

```mermaid
classDiagram
    %% DOMAIN
    class User {
        +Long id
        +String correo
        +String passwordHash
        +String nombres
        +String apellidos
        +String tipoDocumento
        +String numeroDocumento
        +String telefono
        +EstadoUsuario estado
        +Instant creadoEn
        +Instant actualizadoEn
        +Set~UsuarioRol~ roles
        +Set~UsuarioMercadoInteres~ mercadosInteres
        +Set~UsuarioSectorInteres~ sectoresInteres
        +List~HistorialEstadoUsuario~ historialEstados
        +boolean isActive()
        +void addRol(Rol)
        +void removeRol(Rol)
    }

    class Rol {
        +Long id
        +String nombre
        +String descripcion
        +Set~UsuarioRol~ usuarios
    }

    class UsuarioRol {
        +UsuarioRolId id
        +User usuario
        +Rol rol
        +Instant asignadoEn
    }

    class UsuarioRolId {
        +Long usuario
        +Long rol
    }

    class UsuarioMercadoInteres {
        +UsuarioMercadoInteresId id
        +User usuario
        +String mercadoMic
        +Instant creadoEn
    }

    class UsuarioSectorInteres {
        +UsuarioSectorInteresId id
        +User usuario
        +String sectorCodigo
        +Instant creadoEn
    }

    class HistorialEstadoUsuario {
        +Long id
        +User usuario
        +EstadoUsuario estadoAnterior
        +EstadoUsuario estadoNuevo
        +String motivo
        +Instant cambiadoEn
        +String cambiadoPor
    }

    class OutboxEvento {
        +Long id
        +String aggregateType
        +String aggregateId
        +String eventType
        +String payload
        +Instant creadoEn
        +Instant procesadoEn
        +Boolean publicado
        +Int reintentos
    }

    enum EstadoUsuario {
        PENDIENTE_VERIFICACION
        ACTIVO
        INACTIVO
        BLOQUEADO
        ELIMINADO
    }

    %% APPLICATION PORTS
    class UserRepositoryPort {
        <<interface>>
        +Optional~User~ findByCorreo(String)
        +Optional~User~ findById(Long)
        +User save(User)
        +boolean existsByCorreo(String)
        +boolean existsByNumeroDocumento(String)
        +Page~User~ findAll(Pageable)
    }

    class MfaPort {
        <<interface>>
        +String generateAndStore(Long userId)
        +boolean verify(Long userId, String code)
    }

    class RefreshTokenPort {
        <<interface>>
        +void store(Long userId, String token, Duration ttl)
        +Optional~String~ get(Long userId)
        +void revoke(Long userId)
    }

    class OutboxPort {
        <<interface>>
        +void publish(String aggregateType, String aggregateId, String eventType, String payload)
    }

    %% APPLICATION SERVICES
    class RegisterUserUseCase {
        -UserRepositoryPort userRepo
        -PasswordEncoder encoder
        -OutboxPort outbox
        +User execute(RegisterUserRequest)
    }

    class UserApplicationService {
        -UserRepositoryPort userRepo
        -MfaPort mfaPort
        -RefreshTokenPort refreshPort
        -OutboxPort outbox
        -JwtService jwtService
        -CifradoService cifrado
        -PasswordEncoder encoder
        +TokenPair login(LoginRequest)
        +boolean verifyMfa(Long, String)
        +TokenPair refresh(RefreshRequest)
        +void logout(Long)
        +UserInfo getProfile(Long)
        +void assignRoles(Long, Set~String~)
        +void changeStatus(Long, EstadoUsuario, String)
    }

    %% DTOs
    class RegisterUserRequest {
        +String correo
        +String password
        +String nombres
        +String apellidos
        +String tipoDocumento
        +String numeroDocumento
        +String telefono
    }

    class LoginRequest {
        +String correo
        +String password
    }

    class MfaVerifyRequest {
        +Long userId
        +String code
    }

    class RefreshRequest {
        +Long userId
        +String refreshToken
    }

    class AuthResponse {
        +String accessToken
        +String refreshToken
        +UserInfo user
        +boolean requiresMfa
    }

    class UserInfo {
        +Long id
        +String correo
        +String nombres
        +String apellidos
        +Set~String~ roles
    }

    %% INFRASTRUCTURE ADAPTERS
    class UserJpaRepository {
        <<Spring Data JPA>>
        +Optional~User~ findByCorreo(String)
        +Optional~User~ findByNumeroDocumento(String)
        +boolean existsByCorreo(String)
        +Page~User~ findAll(Pageable)
    }

    class JpaUserRepository {
        -UserJpaRepository jpaRepo
        +Optional~User~ findByCorreo(String)
        +Optional~User~ findById(Long)
        +User save(User)
        +boolean existsByCorreo(String)
        +boolean existsByNumeroDocumento(String)
        +Page~User~ findAll(Pageable)
    }

    class MfaService {
        -StringRedisTemplate redis
        -SecureRandom random
        +String generateAndStore(Long userId)
        +boolean verify(Long userId, String code)
    }

    class RefreshTokenService {
        -StringRedisTemplate redis
        +void store(Long userId, String token, Duration ttl)
        +Optional~String~ get(Long userId)
        +void revoke(Long userId)
    }

    class OutboxPublisher {
        -RabbitTemplate rabbit
        +void publish(String aggregateType, String aggregateId, String eventType, String payload)
    }

    class JwtService {
        -JwtProperties props
        -CifradoService cifrado
        +String generateAccessToken(Long userId, Set~String~ roles)
        +String generateRefreshToken(Long userId)
        +Claims parseToken(String token)
        +boolean validateToken(String token)
    }

    class CifradoService {
        -SecretKey key
        +byte[] encrypt(String plaintext)
        +String decrypt(byte[] ciphertext)
        +String hmac(String data)
    }

    %% CONFIG
    class SecurityConfig {
        +SecurityFilterChain filterChain(HttpSecurity)
        +JwtAuthenticationFilter jwtFilter()
        +PasswordEncoder passwordEncoder()
    }

    class JwtAuthenticationFilter {
        -JwtService jwtService
        -UserRepositoryPort userRepo
        +doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain)
    }

    %% RELATIONSHIPS
    User "1" --> "0..*" UsuarioRol : roles
    UsuarioRol "*" --> "1" Rol : rol
    User "1" --> "0..*" UsuarioMercadoInteres : mercadosInteres
    User "1" --> "0..*" UsuarioSectorInteres : sectoresInteres
    User "1" --> "0..*" HistorialEstadoUsuario : historialEstados
    OutboxEvento --> String : payload (JSON)

    JpaUserRepository <|.. JpaUserRepository : implements
    MfaService <|.. MfaPort : implements
    RefreshTokenService <|.. RefreshTokenPort : implements
    OutboxPublisher <|.. OutboxPort : implements

    RegisterUserUseCase --> UserRepositoryPort
    RegisterUserUseCase --> OutboxPort
    UserApplicationService --> UserRepositoryPort
    UserApplicationService --> MfaPort
    UserApplicationService --> RefreshTokenPort
    UserApplicationService --> OutboxPort
    UserApplicationService --> JwtService
    UserApplicationService --> CifradoService

    AuthController --> RegisterUserUseCase
    AuthController --> UserApplicationService
    UserController --> UserApplicationService
```

---

## Esquema de Base de Datos (`identidad_db`)

```mermaid
erDiagram
    USUARIO ||--o{ USUARIO_ROL : tiene
    USUARIO ||--o{ USUARIO_MERCADO_INTERES : intereses
    USUARIO ||--o{ USUARIO_SECTOR_INTERES : sectores
    USUARIO ||--o{ HISTORIAL_ESTADO_USUARIO : historial
    ROL ||--o{ USUARIO_ROL : asignado
    USUARIO ||--o{ OUTBOX_EVENTO : genera

    USUARIO {
        bigint id PK
        varchar(255) correo UK
        varchar(255) password_hash
        varchar(150) nombres
        varchar(150) apellidos
        varchar(50) tipo_documento
        varchar(50) numero_documento UK
        varchar(30) telefono
        varchar(30) estado
        timestamp creado_en
        timestamp actualizado_en
    }

    ROL {
        bigint id PK
        varchar(50) nombre UK
        varchar(255) descripcion
    }

    USUARIO_ROL {
        bigint usuario_id PK,FK
        bigint rol_id PK,FK
        timestamp asignado_en
    }

    USUARIO_MERCADO_INTERES {
        bigint usuario_id PK,FK
        varchar(20) mercado_mic PK
        timestamp creado_en
    }

    USUARIO_SECTOR_INTERES {
        bigint usuario_id PK,FK
        varchar(20) sector_codigo PK
        timestamp creado_en
    }

    HISTORIAL_ESTADO_USUARIO {
        bigint id PK
        bigint usuario_id FK
        varchar(30) estado_anterior
        varchar(30) estado_nuevo
        text motivo
        timestamp cambiado_en
        varchar(100) cambiado_por
    }

    OUTBOX_EVENTO {
        bigint id PK
        varchar(100) aggregate_type
        varchar(100) aggregate_id
        varchar(100) event_type
        text payload
        timestamp creado_en
        timestamp procesado_en
        boolean publicado
        int reintentos
    }
```

---

## Flujos Clave (Sequence Diagrams)

### Registro de Usuario

```mermaid
sequenceDiagram
    actor Client
    participant AuthCtrl as AuthController
    participant UseCase as RegisterUserUseCase
    participant Repo as JpaUserRepository
    participant Outbox as OutboxPublisher
    participant RMQ as RabbitMQ
    participant M8 as M8 Notificaciones

    Client->>AuthCtrl: POST /auth/register {correo, password, ...}
    AuthCtrl->>UseCase: execute(request)
    UseCase->>Repo: existsByCorreo(correo)
    Repo-->>UseCase: false
    UseCase->>UseCase: passwordHash = BCrypt.encode(password)
    UseCase->>UseCase: user = User.create(request, passwordHash)
    UseCase->>UseCase: user.addRol(Rol.INVERSIONISTA)
    UseCase->>Repo: save(user)
    Repo-->>UseCase: savedUser
    UseCase->>Outbox: publish("User", userId, "UsuarioRegistrado", payload)
    Outbox->>RMQ: convertAndSend("acciones.ud", "m1.usuario.registrado", payload)
    RMQ-->>M8: deliver to queue m8.avisos
    UseCase-->>AuthCtrl: User
    AuthCtrl-->>Client: 201 {id, correo}
```

### Login + MFA

```mermaid
sequenceDiagram
    actor Client
    participant AuthCtrl as AuthController
    participant AppSvc as UserApplicationService
    participant Repo as JpaUserRepository
    participant MFA as MfaService
    participant Redis as Redis
    participant JWT as JwtService
    participant Refresh as RefreshTokenService

    Note over Client, Refresh: Paso 1: Login (credenciales)
    Client->>AuthCtrl: POST /auth/login {correo, password}
    AuthCtrl->>AppSvc: login(request)
    AppSvc->>Repo: findByCorreo(correo)
    Repo-->>AppSvc: User
    AppSvc->>AppSvc: BCrypt.matches(password, hash)
    AppSvc->>MFA: generateAndStore(userId)
    MFA->>Redis: SET mfa:{userId} "123456" EX 300
    MFA-->>AppSvc: "123456"
    AppSvc-->>AuthCtrl: {requiresMfa: true, userId}
    AuthCtrl-->>Client: 200 {requiresMfa: true, userId}

    Note over Client, Refresh: Paso 2: Verificar MFA
    Client->>AuthCtrl: POST /auth/mfa/verify {userId, code: "123456"}
    AuthCtrl->>AppSvc: verifyMfa(userId, code)
    AppSvc->>MFA: verify(userId, code)
    MFA->>Redis: GETDEL mfa:{userId}
    Redis-->>MFA: "123456"
    MFA-->>AppSvc: true
    AppSvc->>JWT: generateAccessToken(userId, roles)
    AppSvc->>JWT: generateRefreshToken(userId)
    AppSvc->>Refresh: store(userId, refreshToken, 7d)
    Refresh->>Redis: SET refresh:{userId} "eyJ..." EX 604800
    AppSvc-->>AuthCtrl: {accessToken, refreshToken, user, requiresMfa: false}
    AuthCtrl-->>Client: 200 Tokens
```

### Refresh Token

```mermaid
sequenceDiagram
    actor Client
    participant AuthCtrl
    participant AppSvc
    participant Refresh as RefreshTokenService
    participant Redis as Redis
    participant JWT as JwtService

    Client->>AuthCtrl: POST /auth/refresh {userId, refreshToken}
    AuthCtrl->>AppSvc: refresh(request)
    AppSvc->>Refresh: get(userId)
    Refresh->>Redis: GET refresh:{userId}
    Redis-->>Refresh: "storedToken"
    Refresh-->>AppSvc: Optional.of("storedToken")
    AppSvc->>AppSvc: validate storedToken == request.refreshToken
    AppSvc->>JWT: generateAccessToken(userId, roles)
    JWT-->>AppSvc: newAccessToken
    AppSvc-->>AuthCtrl: {accessToken: newAccessToken}
    AuthCtrl-->>Client: 200 {accessToken}
```

---

## Eventos de Dominio (Publicados)

| Evento | Aggregate | Routing Key | Payload | Descripcion |
|--------|-----------|-------------|---------|-------------|
| `UsuarioRegistrado` | User | `m1.usuario.registrado` | `{userId, email, tipo}` | Nuevo usuario registrado |
| `UsuarioActivado` | User | `m1.usuario.activado` | `{userId}` | Usuario verificado MFA |
| `RolAsignado` | User | `m1.rol.asignado` | `{userId, rolNombre}` | Rol asignado por admin |
| `EstadoCambiado` | User | `m1.estado.cambiado` | `{userId, estadoAnterior, estadoNuevo, motivo}` | Cambio de estado |

---

## Eventos Consumidos

| Evento | Origen | Accion en M1 |
|--------|--------|--------------|
| `SuscripcionActivada` | M10 | Actualizar usuario a rol PREMIUM |
| `SuscripcionCancelada` | M10 | Remover rol PREMIUM |
| `PagoFallido` | M10 | Notificar usuario, posible bloqueo |

---

## Configuracion Clave (`application.yml`)

```yaml
spring:
  application:
    name: m1-identidad
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:identidad_db}
    username: ${DB_USER:acciones_ud}
    password: ${DB_PASSWORD:acciones_ud}
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
    properties:
      hibernate:
        format_sql: true
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
  rabbitmq:
    host: ${RABBITMQ_HOST:localhost}
    port: ${RABBITMQ_PORT:5672}
    username: ${RABBITMQ_USER:acciones_ud}
    password: ${RABBITMQ_PASSWORD:acciones_ud}

server:
  port: ${SERVER_PORT:8081}

app:
  jwt:
    secret: ${JWT_SECRET}
    access-ttl-seconds: 900        # 15 min
    refresh-ttl-seconds: 604800    # 7 dias
  mfa:
    code-length: 6
    ttl-minutes: 5
  cifrado:
    key: ${CIFRADO_KEY}            # Base64 32 bytes AES-256

eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_URL:http://localhost:8761/eureka}
```

---

## Tests y Calidad

| Metrica | Valor |
|---------|-------|
| Tests Unitarios | 37 (Mockito + JUnit 5) |
| Tests Integracion | 1 (Testcontainers: PG, Redis, RMQ) |
| Cobertura JaCoCo | 97% (lineas nuevas) |
| Sonar Quality Gate | Passed (A/A/A, 0 issues) |
| Mutation Testing | PIT configurado |

### Tests Destacados

- `AuthControllerTest`: 8 tests (register, login, mfa, refresh 200/401, logout)
- `MfaServiceTest`: 4 tests (generate, verify true/false, expiry)
- `RefreshTokenServiceTest`: 4 tests (store, get, revoke, TTL)
- `CifradoServiceTest`: 4 tests (roundtrip, IV aleatorio, HMAC, corrupto)
- `GlobalExceptionHandlerTest`: 4 tests (Validation, NotFound, Business, Generic)
- `OutboxPublisherTest`: 1 test (publish payload correcto)
- `M1IdentidadIntegrationTest`: Flujo completo registro->login->MFA->refresh con contenedores reales

---

## Seguridad

| Aspecto | Implementacion |
|---------|----------------|
| Password Hash | BCrypt cost 12 |
| JWT Algorithm | HS256 (JJWT 0.12.6) |
| Access Token TTL | 15 minutos |
| Refresh Token TTL | 7 dias (Redis + rotacion) |
| MFA | TOTP 6 digitos, TTL 5 min, one-time use (GETDEL) |
| CORS | Configurado en SecurityConfig (origenes permitidos) |
| CSRF | Deshabilitado (API stateless JWT) |
| Rate Limiting | Gateway level (Spring Cloud Gateway) |
| Headers Seguros | X-Content-Type-Options, X-Frame-Options, Referrer-Policy |

---

## Observabilidad

| Endpoint | Descripcion |
|----------|-------------|
| `GET /actuator/health` | Health + DB + Redis + RMQ |
| `GET /actuator/health/liveness` | Liveness probe |
| `GET /actuator/health/readiness` | Readiness probe |
| `GET /actuator/metrics` | Metricas JVM, HTTP, DB, Redis |
| `GET /actuator/prometheus` | Formato Prometheus |
| `GET /v3/api-docs` | OpenAPI 3 |
| `GET /swagger-ui.html` | Swagger UI |

Logs estructurados JSON con `correlationId` (MDC) propagado por `JwtAuthenticationFilter`.

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [Despliegue e Infraestructura](../Despliegue-Infraestructura)
- [M2 Cuentas y Fondos](M2-Cuentas-y-Fondos)