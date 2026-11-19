# M4 - Datos de Mercado

> **Version**: 1.2 | **Actualizado**: 2026-11-18 | **Estado**: Implementado (SAD RF-16, RF-17, RF-20, RF-21 completo) | **Puerto**: 8084 | **BD**: `mercado_db` + Redis

---

## Responsabilidad

Feed de cotizaciones en tiempo real desde Alpaca IEX, cache en Redis, historico de precios, horarios de mercado, WebSocket para tiempo real. Consume catalogo de M3 para validar simbolos. M4 es propietario de `mercado_db` con tablas: `HORARIO_MERCADO`, `FERIADO_MERCADO`, `OUTBOX_EVENTO`. Los datos de cotizacion viven en caché Redis (no series en PostgreSQL v1.1). M4 implementa `MarketDataProvider` con Alpaca Market Data; proveedor complementario intercambiable por configuracion. Ningún otro servicio consume directamente la base o caché privado de M4; obtienen datos mediante su contrato.

---

## Arquitectura Hexagonal (Implementada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m4datosmercado.domain"]
        COTIZACION["Cotizacion (Value Object)\n- symbol, price, change, changePct, volume, timestamp, bid, ask, spread, high, low, open, prevClose, marketCap"]
        HORARIO["HorarioMercado (Entity)\n@Table(horario_mercado)\n- id, mercadoMic, diaSemana, apertura, cierre, preMarket, afterHours"]
        FERIADO["FeriadoMercado (Entity)\n@Table(feriado_mercado)\n- id, mercadoMic, fecha, descripcion"]
        INTERVALO["Intervalo (Enum)\n1m, 5m, 15m, 1h, 1d, 1W, 1M, 3M, 1Y"]
        ESTADO["EstadoMercado (Enum)\nCERRADO, PRE_MARKET, ABIERTO, AFTER_HOURS"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m4datosmercado.application"]
        USE_CASE_QUOTE["ObtenerCotizacionUseCase"]
        USE_CASE_HIST["ObtenerHistoricoUseCase"]
        USE_CASE_WS["WebSocketCotizacionesUseCase"]
        USE_CASE_HORARIO["ConsultarHorariosUseCase"]
        USE_CASE_SCHED["CotizacionSchedulerService\n@Service\n@Scheduled 15s"]
        PORT_OUT_MDP["MarketDataProvider\n(Interface genérica)"]
        PORT_OUT_ALPACA["AlpacaMarketDataPort\n(Interface, implementa MarketDataProvider)"]
        PORT_OUT_CACHE["CacheCotizacionesPort\n(Interface)"]
        PORT_OUT_HIST["HistoricoRepositoryPort\n(Interface)"]
        PORT_OUT_M3["CatalogoClientPort\n(Interface)"]
        PORT_OUT_WS["WebSocketPort\n(Interface)"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m4datosmercado.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            QUOTE_CTRL["CotizacionController\n@RestController\n/api/v1/quotes/**"]
            MARKET_CTRL["MercadoDatosController\n@RestController\n/api/v1/market/**"]
            WS_HANDLER["CotizacionWebSocketHandler\n@Controller\n/app/quotes/**"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            ALPACA_ADAP["AlpacaMarketDataAdapter\nWebClient + Resilience4j\n(retry, circuit breaker, timeout)"]
            REDIS_CACHE["RedisCacheAdapter\nStringRedisTemplate + TTL (quote-ttl-seconds, snapshot-ttl-seconds)"]
            JPA_ADAP_HIST["JpaHistoricoRepositoryAdapter"]
            M3_CLIENT["CatalogoRestClient\nWebClient a M3 para validar simbolos"]
            WS_ADAPTER["WebSocketAdapter\nSTOMP over WS"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig\nJWT Filter"]
            OA_CFG["OpenApiConfig"]
            WS_CFG["WebSocketConfig\nendpoint /market/ws/quotes, heartbeat 30s"]
            RES_CFG["Resilience4jConfig"]
        end
    end

    QUOTE_CTRL --> USE_CASE_QUOTE
    MARKET_CTRL --> USE_CASE_HORARIO
    WS_HANDLER --> USE_CASE_WS

    USE_CASE_QUOTE --> PORT_OUT_MDP
    USE_CASE_QUOTE --> PORT_OUT_CACHE
    USE_CASE_QUOTE --> PORT_OUT_M3
    USE_CASE_HIST --> PORT_OUT_HIST
    USE_CASE_HIST --> PORT_OUT_ALPACA
    USE_CASE_HIST --> PORT_OUT_M3
    USE_CASE_WS --> PORT_OUT_WS
    USE_CASE_WS --> PORT_OUT_ALPACA
    USE_CASE_HORARIO --> PORT_OUT_M3
    USE_CASE_SCHED --> PORT_OUT_ALPACA
    USE_CASE_SCHED --> PORT_OUT_WS

    ALPACA_ADAP -.->|implements| PORT_OUT_ALPACA
    REDIS_CACHE -.->|implements| PORT_OUT_CACHE
    JPA_ADAP_HIST -.->|implements| PORT_OUT_HIST
    M3_CLIENT -.->|implements| PORT_OUT_M3
    WS_ADAPTER -.->|implements| PORT_OUT_WS

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class COTIZACION,HORARIO,FERIADO,INTERVALO,ESTADO dom;
    class USE_CASE_QUOTE,USE_CASE_HIST,USE_CASE_WS,USE_CASE_HORARIO,USE_CASE_SCHED,PORT_OUT_MDP,PORT_OUT_ALPACA,PORT_OUT_CACHE,PORT_OUT_HIST,PORT_OUT_M3,PORT_OUT_WS app;
    class QUOTE_CTRL,MARKET_CTRL,WS_HANDLER,ALPACA_ADAP,REDIS_CACHE,JPA_ADAP_HIST,M3_CLIENT,WS_ADAPTER,SEC_CFG,OA_CFG,WS_CFG,RES_CFG infra;
```

---

## Endpoints REST

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/api/v1/quotes/latest?symbols=AAPL,TSLA` | Ultima cotizacion (cache Redis, TTL 30s) |
| `GET` | `/api/v1/quotes/{symbol}` | Cotizacion detallada (price, bid, ask, spread, change, changePct, volume, timestamp, marketCap) |
| `GET` | `/api/v1/quotes/{symbol}/history` | Historico (parametros: from, to, interval: 1m, 5m, 15m, 1h, 1d, 1W, 1M, 3M, 1Y) |
| `GET` | `/api/v1/market/hours?market=NYSE` | Horarios de mercado (abierto/cerrado/pre/post) |
| `GET` | `/api/v1/market/status` | Estado global de mercados (sin parametro) o estado de mercado especifico |
| `WS` | `/market/ws/quotes` | WebSocket tiempo real (STOMP over WS, endpoint /app/quotes/**, broadcast cada 15s via scheduler) |

WebSocket STOMP:
- Suscribir: `/app/quotes/subscribe/{symbols}` (symbols separados por coma)
- Desuscribir: `/app/quotes/unsubscribe`
- Broadcast: `/topic/quotes`

---

## Esquema de Base de Datos (`mercado_db`)

Tablas (SAD Anexo A): `HORARIO_MERCADO`, `FERIADO_MERCADO`, `OUTBOX_EVENTO`.

Restricciones físicas:
- `HORARIO_MERCADO`: `id` PK, `mercado_mic`, `dia_semana` (1-7), `apertura` (time), `cierre` (time), `pre_market` (time), `after_hours` (time). UNIQUE (mercado_mic, dia_semana).
- `FERIADO_MERCADO`: `id` PK, `mercado_mic`, `fecha` (date), `descripcion`. UNIQUE (mercado_mic, fecha).
- Ventana ordinaria: 9:30 a 16:00 hora local del mercado (America/New_York).

---

## Integracion Alpaca (Interno)

M4 obtiene cotizaciones de Alpaca IEX feed via WebClient con Resilience4j (retry, circuit breaker, timeout) a través de la interfaz genérica `MarketDataProvider` (implementada por `AlpacaMarketDataPort`). Cache Redis con clave `quote:{symbol}` y TTL configurable (quote-ttl-seconds: 30, snapshot-ttl-seconds: 300). `CotizacionSchedulerService` ejecuta polling cada 15s sobre símbolos por defecto y transmite vía WebSocket `/topic/quotes`. M4 comparte la consulta y el caché; no hay una llamada al proveedor por usuario.

---

## Eventos que Publica M4

| Evento | Routing Key | Payload | Consumidores |
|--------|-------------|---------|--------------|
| `MercadoAbierto` | `m4.mercado.abierto` | `{market, instant}` | M5, M8 |
| `MercadoCerrado` | `m4.mercado.cerrado` | `{market, instant}` | M5, M8 |
| `MercadoHorarioCambiado` | `m4.mercado.horario.cambiado` | `{market, cambios}` | M5, M8 |

---

## Eventos que Consume M4

| Evento | Origen | Accion |
|--------|--------|--------|
| `InstrumentoCreado` | M3 | Sincronizar catalogo local para validacion de simbolos |
| `InstrumentoActualizado` | M3 | Actualizar metadatos cacheados |

---

## Contratos Internos (M4 -> M5/M8)

| Operacion | Endpoint | Descripcion |
|-----------|----------|-------------|
| Cotizacion | `GET /api/v1/quotes/{symbol}` -> `200 {symbol, price, change, changePct, volume, timestamp, bid, ask, spread, high, low, open, prevClose, marketCap}` |
| Historico | `GET /api/v1/quotes/{symbol}/history?from=&to=&interval=` -> `200 [{open, high, low, close, volume, timestamp}]` (interval: 1m, 5m, 15m, 1h, 1d, 1W, 1M, 3M, 1Y) |
| Horarios | `GET /api/v1/market/hours?market=NYSE` -> `200 [{diaSemana, apertura, cierre, preMarket, afterHours}]` |
| Estado | `GET /api/v1/market/status?market=NYSE` -> `200 {estado, instante}` |

---

## Tests y Calidad

| Metrica | Valor |
|---------|-------|
| Tests Unitarios | 40 (Mockito + JUnit 5) |
| Tests Integracion | 1 (Testcontainers: PG, Redis, WireMock Alpaca - requiere Docker) |
| Cobertura JaCoCo | Checks pasados |
| Java | 21 y 25 (SubclassByteBuddyMockMaker para Mockito en Java 25) |

### Tests Destacados

- `CotizacionTest`, `EstadoMercadoTest`, `IntervaloTest`: Domain value objects
- `ObtenerCotizacionUseCaseImplTest`: Cache hit/miss, simbolo invalido, múltiples cotizaciones
- `ObtenerHistoricoUseCaseImplTest`: Historico con filtros
- `WebSocketCotizacionesUseCaseImplTest`: Suscripcion/desuscripcion de sesiones
- `CatalogoRestClientTest`: Validar simbolo contra M3 (WireMock)
- `RedisCacheAdapterTest`: Get/put/evict con serializacion Jackson + JavaTimeModule
- `CorrelationIdFilterTest`: Generacion y limpieza de MDC
- `GlobalExceptionHandlerTest`: Manejo de excepciones (SimboloInvalido, ResponseStatus, Validacion, Generico)
- `CachePropertiesTest`: Configuracion de TTL
- `JwtPropertiesTest`, `JwtTokenValidatorTest`: JWT

---

## Enlaces Relacionados

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M3 Catalogo de Mercados](M3-Catalogo-Mercados)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)