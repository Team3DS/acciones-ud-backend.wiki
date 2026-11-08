# M4 - Datos de Mercado

> **Version**: 0.1 | **Actualizado**: 2026-11-07 | **Estado**: Esqueleto base | **Puerto**: 8084 | **BD**: `mercado_db` + Redis

---

## Responsabilidad

Feed de cotizaciones en tiempo real desde Alpaca IEX, cache en Redis, historico de precios, horarios de mercado, WebSocket para tiempo real. Consume catalogo de M3 para validar simbolos.

---

## Arquitectura Hexagonal (Planificada)

```mermaid
flowchart TB
    subgraph DOMAIN["DOMAIN - co.edu.udistrital.acciones.m4datosmercado.domain"]
        COTIZACION["Cotizacion (Value Object)\n- symbol, price, change, changePct, volume, timestamp"]
        HISTORICO["HistoricoCotizacion (Entity)\n@Table(historico_cotizacion)\n- id, symbol, open, high, low, close, volume, timestamp, intervalo"]
        HORARIO["HorarioMercado (Entity)\n@Table(horario_mercado)\n- id, mercadoMic, diaSemana, apertura, cierre, preMarket, afterHours"]
        INTERVALO["Intervalo (Enum)\n1m, 5m, 15m, 1h, 1d"]
    end

    subgraph APPLICATION["APPLICATION - co.edu.udistrital.acciones.m4datosmercado.application"]
        USE_CASE_QUOTE["ObtenerCotizacionUseCase"]
        USE_CASE_HIST["ObtenerHistoricoUseCase"]
        USE_CASE_WS["WebSocketCotizacionesUseCase"]
        USE_CASE_HORARIO["ConsultarHorariosUseCase"]
        PORT_OUT_ALPACA["AlpacaMarketDataPort"]
        PORT_OUT_CACHE["CacheCotizacionesPort"]
        PORT_OUT_HIST["HistoricoRepositoryPort"]
        PORT_OUT_M3["CatalogoClientPort"]
        PORT_OUT_WS["WebSocketPort"]
    end

    subgraph INFRASTRUCTURE["INFRASTRUCTURE - co.edu.udistrital.acciones.m4datosmercado.infrastructure"]
        subgraph ADAPTER_IN["Adaptadores Entrada"]
            QUOTE_CTRL["CotizacionController\n@RestController\n/api/v1/quotes/**"]
            MARKET_CTRL["MercadoDatosController\n@RestController\n/api/v1/market/**"]
            WS_HANDLER["CotizacionWebSocketHandler\n@WebSocketHandler"]
        end
        subgraph ADAPTER_OUT["Adaptadores Salida"]
            ALPACA_ADAP["AlpacaMarketDataAdapter\nWebClient + Resilience4j"]
            REDIS_CACHE["RedisCacheAdapter\nStringRedisTemplate + TTL"]
            JPA_HIST["HistoricoJpaRepository"]
            JPA_ADAP_HIST["JpaHistoricoRepositoryAdapter"]
            M3_CLIENT["CatalogoRestClient\nWebClient"]
            WS_ADAPTER["WebSocketAdapter\nSTOMP over WS"]
        end
        subgraph CONFIG["Configuracion"]
            SEC_CFG["SecurityConfig"]
            OA_CFG["OpenApiConfig"]
            WS_CFG["WebSocketConfig"]
            RES_CFG["Resilience4jConfig"]
        end
    end

    QUOTE_CTRL --> USE_CASE_QUOTE
    MARKET_CTRL --> USE_CASE_HORARIO
    WS_HANDLER --> USE_CASE_WS

    USE_CASE_QUOTE --> PORT_OUT_ALPACA
    USE_CASE_QUOTE --> PORT_OUT_CACHE
    USE_CASE_QUOTE --> PORT_OUT_M3
    USE_CASE_HIST --> PORT_OUT_HIST
    USE_CASE_HIST --> PORT_OUT_ALPACA
    USE_CASE_WS --> PORT_OUT_WS
    USE_CASE_WS --> PORT_OUT_ALPACA
    USE_CASE_HORARIO --> PORT_OUT_M3

    ALPACA_ADAP -.->|implements| PORT_OUT_ALPACA
    REDIS_CACHE -.->|implements| PORT_OUT_CACHE
    JPA_ADAP_HIST -.->|implements| PORT_OUT_HIST
    M3_CLIENT -.->|implements| PORT_OUT_M3
    WS_ADAPTER -.->|implements| PORT_OUT_WS

    classDef dom fill:#fef3c7,stroke:#f59e0b,color:#92400e;
    classDef app fill:#e8f1ff,stroke:#365f91,color:#172b4f;
    classDef infra fill:#ecfdf5,stroke:#10b981,color:#065f46;

    class COTIZACION,HISTORICO,HORARIO,INTERVALO dom;
    class USE_CASE_QUOTE,USE_CASE_HIST,USE_CASE_WS,USE_CASE_HORARIO,PORT_OUT_ALPACA,PORT_OUT_CACHE,PORT_OUT_HIST,PORT_OUT_M3,PORT_OUT_WS app;
    class QUOTE_CTRL,MARKET_CTRL,WS_HANDLER,ALPACA_ADAP,REDIS_CACHE,JPA_HIST,JPA_ADAP_HIST,M3_CLIENT,WS_ADAPTER,SEC_CFG,OA_CFG,WS_CFG,RES_CFG infra;
```

---

## Diagrama de Clases (Principales)

```mermaid
classDiagram
    class Cotizacion {
        +String symbol
        +BigDecimal price
        +BigDecimal change
        +BigDecimal changePct
        +Long volume
        +Instant timestamp
        +BigDecimal bid
        +BigDecimal ask
        +BigDecimal high
        +BigDecimal low
        +BigDecimal open
        +BigDecimal prevClose
    }

    class HistoricoCotizacion {
        +Long id
        +String symbol
        +BigDecimal open
        +BigDecimal high
        +BigDecimal low
        +BigDecimal close
        +Long volume
        +Instant timestamp
        +Intervalo intervalo
    }

    class HorarioMercado {
        +Long id
        +String mercadoMic
        +DayOfWeek diaSemana
        +LocalTime apertura
        +LocalTime cierre
        +LocalTime preMarket
        +LocalTime afterHours
        +boolean esDiaLaborable(Instant)
        +EstadoMercado obtenerEstado(Instant)
    }

    class EstadoMercado {
        <<enumeration>>
        CERRADO
        PRE_MARKET
        ABIERTO
        AFTER_HOURS
    }

    class Intervalo {
        <<enumeration>>
        M1
        M5
        M15
        H1
        D1
    }

    class AlpacaMarketDataPort {
        <<interface>>
        +Cotizacion obtenerCotizacion(String symbol)
        +List<Cotizacion> obtenerCotizaciones(List<String> symbols)
        +List<HistoricoCotizacion> obtenerHistorico(String, Instant, Instant, Intervalo)
    }

    class CacheCotizacionesPort {
        <<interface>>
        +Optional<Cotizacion> get(String symbol)
        +void put(String symbol, Cotizacion, Duration ttl)
        +void evict(String symbol)
    }

    class WebSocketPort {
        <<interface>>
        +void broadcastCotizacion(Cotizacion)
        +void suscribir(String sessionId, List<String> symbols)
        +void desuscribir(String sessionId)
    }

    AlpacaMarketDataAdapter <|.. AlpacaMarketDataPort : implements
    RedisCacheAdapter <|.. CacheCotizacionesPort : implements
    WebSocketAdapter <|.. WebSocketPort : implements
```

---

## Esquema de Base de Datos (`mercado_db`)

```mermaid
erDiagram
    HISTORICO_COTIZACION {
        bigint id PK
        varchar(20) symbol
        numeric(19,4) open
        numeric(19,4) high
        numeric(19,4) low
        numeric(19,4) close
        bigint volume
        timestamp timestamp
        varchar(10) intervalo
    }

    HORARIO_MERCADO {
        bigint id PK
        varchar(20) mercado_mic
        int dia_semana
        time apertura
        time cierre
        time pre_market
        time after_hours
    }
```

---

## Integracion Alpaca (Interno)

```mermaid
flowchart LR
    ALPACA["Alpaca IEX Feed\n(WebSocket / REST)"]
    ADAPTER["AlpacaMarketDataAdapter\n(WebClient + Resilience4j)"]
    CACHE[("Redis Cache\nTTL: 1s - 1min\nKey: quote:{symbol}")]
    M4_API["M4 REST API\n/quotes/**"]
    WS["WebSocket\n/market/ws/quotes"]

    ALPACA --> ADAPTER
    ADAPTER --> CACHE
    CACHE --> M4_API
    ADAPTER --> WS

    classDef ext fill:#f2f2f2,stroke:#777;
    classDef ada fill:#e8f1ff,stroke:#365f91;
    classDef ch fill:#fff3d6,stroke:#b58b27;
    classDef api fill:#ecfdf5,stroke:#10b981;

    class ALPACA ext;
    class ADAPTER ada;
    class CACHE ch;
    class M4_API,WS api;
```

---

## Endpoints REST Planificados

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| `GET` | `/quotes/latest?symbols=AAPL,TSLA` | Ultima cotizacion (cache Redis) |
| `GET` | `/quotes/{symbol}` | Cotizacion detallada + cambio % |
| `GET` | `/quotes/{symbol}/history` | Historico (parametros: from, to, interval) |
| `GET` | `/market/hours?market=NYSE` | Horarios de mercado (abierto/cerrado/pre/post) |
| `GET` | `/market/status` | Estado global de mercados |
| `WS` | `/market/ws/quotes` | WebSocket tiempo real (STOMP over WS) |

---

## Eventos

### Consumidos

| Evento | Origen | Accion |
|--------|--------|--------|
| `InstrumentoCreado` | M3 | Agregar a cache/suscripcion |
| `InstrumentoActualizado` | M3 | Actualizar metadatos cacheados |

---

## Estado Actual

- [ ] Value Object Cotizacion
- [ ] Entidades JPA (HistoricoCotizacion, HorarioMercado)
- [ ] AlpacaMarketDataAdapter con WebClient + Resilience4j (retry, circuit breaker)
- [ ] RedisCacheAdapter con TTL configurable por tipo de dato
- [ ] WebSocket STOMP endpoint para tiempo real
- [ ] Scheduler para actualizacion periodica de cache
- [ ] Consumidor eventos M3 para sincronizar catalogo
- [ ] Controladores REST + WebSocket handler
- [ ] Tests unitarios (Mockito + MockWebServer)
- [ ] Tests integracion (Testcontainers + WireMock Alpaca)
- [ ] OpenAPI docs
- [ ] Dockerfile

---

## Configuracion Clave

```yaml
spring:
  application:
    name: m4-datos-mercado
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:mercado_db}
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}

app:
  alpaca:
    api-key: ${ALPACA_API_KEY}
    api-secret: ${ALPACA_API_SECRET}
    base-url: ${ALPACA_BASE_URL:https://paper-api.alpaca.markets}
    data-feed: iex
  cache:
    quote-ttl-seconds: 1
    snapshot-ttl-seconds: 60
  websocket:
    endpoint: /market/ws/quotes
    heartbeat-interval: 30000
```

---

## Enlaces

- [Arquitectura General](../Arquitectura-General)
- [Contratos REST y Eventos](../Contratos-REST-y-Eventos)
- [M3 Catalogo de Mercados](M3-Catalogo-Mercados)
- [M5 Ordenes y Ejecucion](M5-Ordenes-Ejecucion)