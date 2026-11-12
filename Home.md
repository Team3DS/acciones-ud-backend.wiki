# Acciones UD Backend - Wiki

> **Version**: 1.1 | **Actualizado**: 2026-11-11 | **Equipo**: Team3DS

---

Bienvenido a la documentacion tecnica del backend de **Acciones UD**, la plataforma de Day Trading para el mercado colombiano desarrollada por el equipo [Team3DS](https://github.com/Team3DS) en el Proyecto Final de Diseño Arquitectural de Software y Patrones (Universidad Distrital Francisco Jose de Caldas).

## Indice Principal

### Arquitectura y Diseño
- [Arquitectura General](Arquitectura-General)
- [Despliegue e Infraestructura](Despliegue-Infraestructura)
- [Contratos REST y Eventos](Contratos-REST-y-Eventos)
- [Modelo de Datos Global](Modelo-Datos-Global)
- [Flujo Compra-Venta](Flujo-Compra-Venta)

### Microservicios
- [M1 Identidad y Accesos](Microservicios/M1-Identidad-y-Accesos)
- [M2 Cuentas y Fondos](Microservicios/M2-Cuentas-y-Fondos)
- [M3 Catalogo de Mercados](Microservicios/M3-Catalogo-Mercados)
- [M4 Datos de Mercado](Microservicios/M4-Datos-Mercado)
- [M5 Ordenes y Ejecucion](Microservicios/M5-Ordenes-Ejecucion)
- [M6 Portafolio](Microservicios/M6-Portafolio)
- [M8 Notificaciones y Alertas](Microservicios/M8-Notificaciones-Alertas)
- [M10 Suscripciones y Pagos](Microservicios/M10-Suscripciones-Pagos)

### Guias y Referencia
- [Variables de Entorno y Configuracion](Guias/Variables-de-Entorno-y-Config)
- [Guia de Desarrollo](Guias/Guia-Desarrollo)
- [Decisiones ADR](Guias/Decisiones-ADR)
- [Convenciones de Codigo](Guias/Convenciones-de-Codigo)

---

## Resumen Rapido

| Servicio | Puerto | Base de Datos | Estado |
|----------|--------|---------------|--------|
| **M1 Identidad** | 8081 | `identidad_db` | Implementado (PR #15) |
| **M2 Cuentas/Fondos** | 8082 | `fondos_db` | Implementado (PR #16) |
| **M3 Catalogo** | 8083 | `catalogo_db` | Esqueleto |
| **M4 Datos Mercado** | 8084 | `mercado_db` + Redis | Esqueleto |
| **M5 Ordenes** | 8085 | `ordenes_db` | Esqueleto |
| **M6 Portafolio** | 8086 | `portafolio_db` | Esqueleto |
| **M8 Notificaciones** | 8088 | `avisos_db` | Esqueleto |
| **M10 Suscripciones** | 8090 | `pagos_db` | Esqueleto |

**Gateway**: Puerto 8080 (Spring Cloud Gateway)

**Infraestructura Compartida**: PostgreSQL 16, Redis 8, RabbitMQ 4

---

## Enlaces Utiles

- **Repositorio Principal**: https://github.com/Team3DS/acciones-ud-backend
- **Frontend**: https://github.com/Team3DS/acciones-ud-frontend
- **SonarCloud**: https://sonarcloud.io/dashboard?id=Team3DS_acciones-ud-backend
- **Jira Board**: [Kanban Acciones UD](https://github.com/orgs/Team3DS/projects)