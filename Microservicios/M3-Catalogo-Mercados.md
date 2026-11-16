# M3 - Catalogo de Mercados

> **Version**: 1.1 | **Actualizado**: 2026-11-16 | **Estado**: Implementado (PR #18) | **Puerto**: 8083 | **BD**: `catalogo_db` | **SAD**: RF-11, RF-12

---

## Responsabilidad

Catalogo maestro de mercados e instrumentos financieros. Fuente de verdad para M4 (datos de mercado) y M5 (validacion de instrumentos en ordenes). Gestiona mercados (NYSE, NASDAQ), sectores y acciones (JNJ, JPM, XOM en NYSE; AAPL, MSFT, GOOGL, AMZN, META, TSLA, NVDA en NASDAQ). M3 es propietario de `catalogo_db` con tablas: `MERCADO`, `SECTOR`, `ACCION`, `OUTBOX_EVENTO`. Los horarios y feriados pertenecen a M4; M4 obtiene la zona horaria de M3 por contrato. Los precios y capitalizacion NO son atributos maestros persistidos en M3 (pertenecen a M4).

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m3catalogomercados.domain"]
        MERCADO["Mercado (Entity)\n@Table(mercado)\n- id, codigo, nombre, codigoMic, zonaHoraria, moneda, pais, habilitado"]
        SECTOR["Sector (Entity)\n@Table(sector)\n- id, codigo, nombre, descripcion"]
        ACCION["Accion (Entity)\n@Table(accion)\n- id, ticker, nombreEmpresa, habilitada, tipo, mercadoId, sectorId, lotSize, tickSize, estado, creadoEn, actualizadoEn"]
        FILTRO["FiltroInstrumentos\n- query, market, sector, enabled, page, size, sort, descending"]
        PAGINA["Pagina<T>\n- content, page, size, total, totalPages"]
        ESTADO_INST["EstadoInstrumento (Enum)\nACTIVO, SUSPENDIDO, RETIRADO"]
        TIPO_INST["TipoInstrumento (Enum)\nACCION, ETF, OPCION, FUTURO, BONO, CRYPTO"]
        ORDEN["OrdenCatalogo (Enum)\nSYMBOL, COMPANY_NAME, MARKET, SECTOR"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m3catalogomercados.application"]
        SVC_ADMIN["CatalogoAdminService\n@Service\nCrear/Actualizar instrumento y mercado"]
        SVC_CAT["CatalogoService\n@Service\nValidar simbolos, buscar con filtros, detalle"]
        PORT_ADMIN["CatalogoAdminPort\n(Interface)"]
        PORT_REPO["CatalogoRepositoryPort\n(Interface)"]
        PORT_PUB["PublicadorCatalogoPort\n(Interface)"]
        CMD["Comandos\nCrearInstrumentoCommand, ActualizarInstrumentoCommand, CrearMercadoCommand, ActualizarMercadoCommand"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m3catalogomercados.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            CAT_CTRL["CatalogoController\n@RestController\n/api/v1/instruments/**"]
            ADMIN_CTRL["CatalogoAdminController\n@RestController\n/api/v1/catalog/**"]
            EXC_HAND["CatalogoExceptionHandler\n@ControllerAdvice"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            JPA_REPO["JpaCatalogoRepository\nimplements CatalogoRepositoryPort"]
            JPA_ADMIN_REPO["JdbcCatalogoAdminRepository"]
            OUTBOX["OutboxPublisher\nRabbitTemplate"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig\nJWT Filter"]
            OA_CFG["OpenApiConfig"]
            RAB_CFG["RabbitConfig"]
            FLY_CFG["Flyway\nV1__crear_catalogo.sql, V2__cargar_catalogo_inicial.sql, V3__ampliar_instrumentos_y_administracion.sql"]
        end
    end

    CAT_CTRL --> SVC_CAT
    ADMIN_CTRL --> SVC_ADMIN
    SVC_CAT --> PORT_REPO
    SVC_ADMIN --> PORT_ADMIN
    PORT_ADMIN --> OUTBOX
    PORT_REPO --> JPA_REPO

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class MERCADO,SECTOR,ACCION,FILTRO,PAGINA,ESTADO_INST,TIPO_INST,ORDEN,CMD dom;
    class SVC_ADMIN,SVC_CAT,PORT_ADMIN,PORT_REPO,PORT_PUB app;
    class CAT_CTRL,ADMIN_CTRL,EXC_HAND,JPA_REPO,JPA_ADMIN_REPO,OUTBOX,SEC_CFG,OA_CFG,RAB_CFG,FLY_CFG infra;
```

---

## Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/api/v1/catalog/markets` | Listar mercados (NYSE, NASDAQ) |
| `GET` | `/api/v1/catalog/markets/{mic}` | Detalle mercado (timezone, moneda, pais, habilitado) |
| `GET` | `/api/v1/instruments` | Buscar acciones con filtros (symbol, market, sector, enabled, page, size, sort, descending) |
| `GET` | `/api/v1/instruments/{symbol}` | Detalle instrumento (metadatos, lotSize, tickSize, estado) |
| `GET` | `/api/v1/instruments/{symbol}/tradable` | Verificar si operable hoy (accion habilitada + mercado habilitado + estado ACTIVO) |
| `POST` | `/api/v1/catalog/markets` | Crear mercado (ADMIN) |
| `POST` | `/api/v1/instruments` | Crear instrumento (ADMIN) |
| `PATCH` | `/api/v1/instruments/{symbol}` | Actualizar metadatos (ADMIN) |

---

## Esquema de Base de Datos (`catalogo_db`)

Tablas (SAD Anexo A): `MERCADO`, `SECTOR`, `ACCION`, `OUTBOX_EVENTO`.

Restricciones físicas:
- `MERCADO`: `codigo` PK, `codigo_mic`, `zona_horaria` (America/New_York), `moneda` (USD), `pais`, `habilitado`
- `SECTOR`: `codigo` PK, `nombre`, `descripcion`
- `ACCION`: `ticker` PK, `nombre_empresa`, `habilitada`, `tipo`, `lot_size`, `tick_size`, `estado`, `mercado_id` FK -> MERCADO.id, `sector_id` FK -> SECTOR.id

---

## Eventos que Publica M3

| Evento | Routing Key | Payload |
|--------|-------------|---------|
| `InstrumentoCreado` | `m3.instrumento.creado` | `{symbol, name, market, currency, lotSize, sector}` |
| `InstrumentoActualizado` | `m3.instrumento.actualizado` | `{symbol, changes}` |
| `MercadoCreado` | `m3.mercado.creado` | `{mic, name, timezone, tradingHours}` |
| `MercadoActualizado` | `m3.mercado.actualizado` | `{mic, changes}` |

---

## Contratos Internos (M3 -> M4/M5)

| Operacion | Endpoint | Descripcion |
|-----------|----------|-------------|
| Validar simbolo | `GET /api/v1/instruments/{symbol}/tradable` -> `200 {tradable: boolean}` |
| Detalle instrumento | `GET /api/v1/instruments/{symbol}` -> `200 {symbol, nombreEmpresa, mercado, estado, habilitada}` |
| Listar mercados | `GET /api/v1/catalog/markets` -> `200 [{codigo, nombre, zonaHoraria, moneda, habilitado}]` |

M4 consume M3 vía `CatalogoRestClient` (WebClient) para validar simbolos antes de consultar cotizaciones.

---

## Tests y Calidad

| Metrica | Valor |
|---------|-------|
| Tests Unitarios | 36 (Mockito + JUnit 5) |
| Tests Integracion | 3 (Testcontainers: PG, RMQ, WireMock) |
| Cobertura JaCoCo | Checks pasados (All coverage checks have been met) |
| Sonar Quality Gate | Pending (requiere Coverage on New Code >= 80%) |

### Tests Destacados

- `CatalogoAdminServiceTest`: 7 tests (crear/actualizar instrumento y mercado, validaciones)
- `CatalogoServiceTest`: 19 tests (validar simbolos, buscar con filtros, detalle, mercados, sectores)
- `JwtTokenValidatorTest`: 7 tests (validar token JWT)
- `RabbitCatalogoPublisherTest`: 3 tests (publicar eventos con deduplicacion)
- `CatalogoAdminIT`: Integracion completa con PG y RMQ
- `CatalogoApiIT`: Integracion REST con Testcontainers
- `CatalogoBrokerIT`: Integracion eventos RabbitMQ

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M4 Datos de Mercado](M4-Datos-Mercado)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)