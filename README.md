# Monitoreo de Alfresco Content Services con Prometheus y Grafana

Stack de monitoreo para **Alfresco Content Services (ACS)** basado en Prometheus y Grafana, desplegado mediante Docker Compose. Recolecta métricas de la plataforma Alfresco, el sistema operativo anfitrión y los servicios de transformación, y las visualiza en dashboards precargados.

---

## Arquitectura

```
Alfresco (8080)  ──┐
Node Exporter (9100) ──┤──► Prometheus (9090) ──► Grafana (3000)
Transform Router (8095) ──┤
Transform Core AIO (8090) ──┘
```

| Componente | Rol |
|---|---|
| **Prometheus** | Motor de recolección y almacenamiento de métricas (TSDB). Realiza scraping cada 15 s sobre los targets configurados. |
| **Grafana** | Visualización. Se conecta a Prometheus como datasource y carga dashboards automáticamente via provisioning. |
| **Alfresco Content Services** | Expone métricas JVM, REST API, Base de datos y Servlets en `/alfresco/s/prometheus`. |
| **Node Exporter** | Expone métricas del sistema operativo anfitrión (CPU, memoria, disco, red) en el puerto 9100. |
| **Transform Router** | Microservicio de ACS que enruta solicitudes de transformación; expone métricas en `/actuator/prometheus`. |
| **Transform Core AIO** | Microservicio all-in-one de transformaciones de contenido; expone métricas en `/actuator/prometheus`. |

---

## Pre-requisitos

- Docker y Docker Compose instalados
- Acceso de red al host de Alfresco (`192.168.1.120` por defecto)
- Los servicios de Alfresco deben estar levantados y exponiendo métricas vía HTTPS

---

## Configuración

### Targets de Prometheus

El archivo [prometheus/prometheus.yml](prometheus/prometheus.yml) define los jobs de scraping:

| Job | Target | Puerto | Path |
|---|---|---|---|
| `alfresco` | 192.168.1.120 | 8080 | `/alfresco/s/prometheus` |
| `node` | 192.168.1.120 | 9100 | `/metrics` |
| `transform-router` | 192.168.1.120 | 8095 | `/actuator/prometheus` |
| `transform-core-aio` | 192.168.1.120 | 8090 | `/actuator/prometheus` |

Para apuntar a un host diferente, edita los campos `targets` en ese archivo antes de levantar el stack.

El job `alfresco` incluye reglas de `metric_relabel_configs` que extraen desde la etiqueta `servicePath` tres etiquetas adicionales: `alfresco_rest_api_version`, `alfresco_rest_api_model` y `alfresco_rest_api_endpoint`, útiles para filtrar métricas por endpoint REST.

### Retención de datos

Prometheus está configurado con una retención de **1 año** (`--storage.tsdb.retention.time=1y`). Ajusta este valor en [docker-compose.yml](docker-compose.yml) según la capacidad de disco disponible.

### Datasources de Grafana

Definidos en [grafana/provisioning/datasources/datasource.yml](grafana/provisioning/datasources/datasource.yml). Todos apuntan al contenedor Prometheus interno (`http://prometheus:9090`):

- `Prometheus-Alfresco` (default)
- `Prometheus-NodeExp`
- `Prometheus-transform-router`
- `Prometheus-transform-core-aio`

### Dashboards precargados

Los dashboards se cargan automáticamente desde [grafana/provisioning/dashboards/](grafana/provisioning/dashboards/):

| Archivo | Contenido |
|---|---|
| `1860_rev36.json` | Node Exporter Full — métricas del SO anfitrión |
| `Alfresco_Enterprise_Database_Dashboard-*.json` | Métricas de base de datos de Alfresco |
| `Alfresco_Enterprise_JVM_Dashboard-*.json` | Métricas JVM (heap, GC, threads) |
| `Alfresco_Enterprise_REST_API_Dashboard-*.json` | Métricas de la API REST de Alfresco |
| `Alfresco_Enterprise_Servlet_Dashboard-*.json` | Métricas de Servlets |
| `alfresco_transform_router.json` | Métricas del Transform Router |

---

## Instalación y arranque

```bash
# Clonar el repositorio
git clone <url-del-repo>
cd acs-monitoring-prometheus-grafana

# Levantar el stack
docker-compose up -d
```

Los servicios quedan disponibles en:

| Servicio | URL | Credenciales |
|---|---|---|
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | — |

> Se recomienda cambiar la contraseña de Grafana después del primer acceso, o modificar `GF_SECURITY_ADMIN_PASSWORD` en [docker-compose.yml](docker-compose.yml) antes de levantar el stack.

```bash
# Detener el stack
docker-compose down

# Detener y eliminar volúmenes (borra datos históricos)
docker-compose down -v
```

---

## Puertos expuestos

| Puerto | Servicio |
|---|---|
| 3000 | Grafana |
| 9090 | Prometheus |

---

## Estructura del proyecto

```
.
├── docker-compose.yml                  # Definición de servicios
├── prometheus/
│   └── prometheus.yml                  # Configuración de scraping
└── grafana/
    ├── settings.ini                    # Configuración de organizaciones de Grafana
    └── provisioning/
        ├── datasources/
        │   └── datasource.yml          # Datasources pre-configurados
        └── dashboards/
            ├── dashboard.yml           # Provider de dashboards
            └── *.json                  # Dashboards importados
```
