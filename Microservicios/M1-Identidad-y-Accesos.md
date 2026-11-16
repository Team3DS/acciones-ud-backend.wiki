# M1 - Identidad y Accesos

> **Version**: 1.1 | **Actualizado**: 2026-11-16 | **Estado**: Implementado (auth completo, usuarios parcial) | **Puerto**: 8081 | **BD**: `identidad_db` | **SAD**: RF-01, RF-02, RF-04, RF-05, RF-57, RF-81

---

## Responsabilidad

Gestion completa de identidad: registro de usuarios, autenticacion JWT + MFA (OTP 6 digitos por correo), gestion de roles y permisos (RBAC), sesiones con refresh tokens en Redis, estados de usuario, historial de cambios, publicacion de eventos de dominio via outbox/RabbitMQ. M1 es fuente de verdad de identidad; los demás servicios referencia por `usuario_id` sin FK entre bases.

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m1identidad.domain"]
        USER["User (Entity)\n@Table(usuario)\n- id, correo, passwordHash, nombres, apellidos, tipoDocumento, numeroDocumento, telefono, nivelInversionista, solicitaReporteMensual, estadoUsuario, creadoEn, actualizadoEn"]
        ROL["Rol (Entity)\n@Table(rol)\n- id, nombre, descripcion"]
        USER_ROL["UsuarioRol (Entity)\n@Table(usuario_rol)\n@IdClass(UsuarioRolId)\n- usuarioId, rolId, asignadoEn"]
        USER_MKT["UsuarioMercadoInteres\n@Table(usuario_mercado_interes)\n- usuarioId, mercadoCodigo, creadoEn"]
        USER_SEC["UsuarioSectorInteres\n@Table(usuario_sector_interes)\n- usuarioId, sectorId, creadoEn"]
        HIST["HistorialEstadoUsuario\n@Table(historial_estado_usuario)\n- id, usuarioId, estadoAnterior, estadoNuevo, motivo, cambiadoEn, cambiadoPor"]
        OUTBOX["OutboxEvento (Entity)\n@Table(outbox_evento)\n- id, aggregateType, aggregateId, eventType, carga(JSONB), creadoEn, procesadoEn, publicado, reintentos"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m1identidad.application"]
        USE_CASE["RegisterUserUseCase\n@Service @Transactional"]
        APP_SVC["UserApplicationService\n@Service @Transactional\nLogin, MFA, Refresh, Logout, Perfil, Roles, Estado"]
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

    class USER,ROL,USER_ROL,USER_MKT,USER_SEC,HIST,OUTBOX dom;
    class USE_CASE,APP_SVC,PORT_OUT_REPO,PORT_OUT_MFA,PORT_OUT_REFRESH,PORT_OUT_OUTBOX,DTO_IN,DTO_OUT app;
    class AUTH_CTRL,USER_CTRL,JPA_REPO,JPA_ADAPTER,MFA_SVC,REFRESH_SVC,OUTBOX_PUB,JWT_SVC,CIFRADO,SEC_CFG,OA_CFG,PWD_CFG,RAB_CFG,EXC_HAND infra;
```

---

## Endpoints REST

### Autenticacion y Registro

| Metodo | Endpoint | Descripcion | Request | Response |
|--------|----------|-------------|---------|----------|
| `POST` | `/auth/register` | Registro usuario (estado PENDIENTE_VERIFICACION) | `RegisterUserRequest` | `201 {id, correo}` |
| `POST` | `/auth/login` | Inicio sesion (inicia MFA) | `LoginRequest` | `200 {requiresMfa, userId}` |
| `POST` | `/auth/mfa/verify` | Verificar codigo MFA | `MfaVerifyRequest` | `200 {accessToken, refreshToken, user}` |
| `POST` | `/auth/refresh` | Renovar access token | `RefreshRequest` | `200 {accessToken}` |
| `POST` | `/auth/logout` | Cerrar sesion (revoca refresh) | `RefreshRequest` | `200 {message}` |

### Gestion de Usuarios (JWT requerido)

| Metodo | Endpoint | Descripcion | Roles | Estado Implementacion |
|--------|----------|-------------|-------|----------------------|
| `GET` | `/users/me` | Perfil usuario actual | ANY_AUTHENTICATED | Implementado |
| `GET` | `/users/{id}` | Detalle usuario por id | ADMINISTRADOR | Implementado |
| `GET` | `/users` | Listar usuarios (paginado) | ADMINISTRADOR | 501 Not Implemented |
| `PATCH` | `/users/{id}/roles` | Asignar roles | ADMINISTRADOR | 501 Not Implemented |
| `PATCH` | `/users/{id}/estado` | Cambiar estado (ACTIVO / OPERACIONES_RESTRINGIDAS / BLOQUEADO) | ADMINISTRADOR | 501 Not Implemented |

Estados de usuario (SAD RF-81): `PENDIENTE_VERIFICACION`, `ACTIVO`, `OPERACIONES_RESTRINGIDAS`, `BLOQUEADO`. Estado inicial de registro: `PENDIENTE_VERIFICACION`. No hay borrado físico desde la aplicación.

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

// AuthResponse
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

## Esquema de Base de Datos (`identidad_db`)

Tablas (SAD Anexo A): `USUARIO`, `USUARIO_ROL`, `HISTORIAL_ESTADO_USUARIO`, `USUARIO_MERCADO_INTERES`, `USUARIO_SECTOR_INTERES`, `OUTBOX_EVENTO`.

Restricciones clave:
- `estado_usuario IN ('PENDIENTE_VERIFICACION', 'ACTIVO', 'OPERACIONES_RESTRINGIDAS', 'BLOQUEADO')`
- `tipo_documento IN ('CC', 'CE', 'PASAPORTE', 'PPT')`
- `nivel_inversionista IN ('PRINCIPIANTE', 'EXPERIMENTADO')`
- `acepto_politica_datos = TRUE`
- `usuario_id` es el `userId` de los contratos y del JWT; los demás servicios lo guardan como `usuario_id` sin FK.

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
| MFA | OTP 6 digitos por correo, TTL 5 min, one-time use |
| CORS | Configurado en SecurityConfig |
| CSRF | Deshabilitado (API stateless JWT) |
| Rate Limiting | Gateway level (Spring Cloud Gateway) |
| Headers Seguros | X-Content-Type-Options, X-Frame-Options, Referrer-Policy |

---

## Observabilidad

| Endpoint | Descripcion |
|----------|-------------|
| `GET /actuator/health` | Health + DB + Redis + RMQ |
| `GET /v3/api-docs` | OpenAPI 3 |
| `GET /swagger-ui.html` | Swagger UI |

Logs estructurados JSON con `correlationId` (MDC) propagado por `JwtAuthenticationFilter`.

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [Despliegue e Infraestructura](../Despliegue-Infraestructura)
- [M2 Cuentas y Fondos](M2-Cuentas-y-Fondos)