# Domain service — Coni Cream Al-Paso (Grupo BR)

Servicio principal de negocio y dominio de la heladería: **catálogo de productos, control de inventario en unidades físicas, comanda abierta de pedidos (con recargas en ruta), liquidación de jornada con retorno automático de sobrantes al stock (sincronización de inventario) y exportación oficial de reportes en Excel y PDF**.

Se apoya en **AuthCore** para la validación descentralizada de identidad (JWT con clave simétrica compartida) y sigue estrictamente los principios de **Arquitectura Hexagonal (Ports & Adapters)** y **Domain-Driven Design (DDD)**.

**Stack Tecnológico:** Java 25 · Spring Boot 3.5.6 · PostgreSQL 17 (Docker efímero) · Gradle · Apache POI (Excel) · OpenPDF (PDF) · ArchUnit.

---

## 1. Estado del Sistema y Pruebas

| Capa / Módulo | Estado |
|---|---|
| Dominio + Aplicación (HU-04 a HU-15) | Implementados al 100%. **104 pruebas unitarias, de contrato y de arquitectura (ArchUnit)** pasan en verde (`BUILD SUCCESSFUL`). |
| Infraestructura (REST JPA, Excel POI, PDF OpenPDF, Seguridad JWT) | Implementada, contenedores de base de datos validados y pruebas de integración REST (`ConiCreamRestTest`) operativas. |

---

## 2. Diagramas de Arquitectura (Mermaid)

### Diagrama 1: Arquitectura Hexagonal y Desacoplamiento de Capas
```mermaid
graph TD
    subgraph Driving_Adapters ["Adaptadores de Entrada (REST Inbound)"]
        Client["Cliente Web / App Flet"]
        ProdCtrl["ProductoController<br/>(/api/v1/productos)"]
        PedCtrl["PedidoController<br/>(/api/v1/pedidos)"]
        RepCtrl["ReporteController<br/>(/api/v1/reportes)"]
        Client -->|HTTP + Bearer JWT| ProdCtrl & PedCtrl & RepCtrl
    end

    subgraph Application_Hexagon ["Núcleo de Aplicación (Use Cases & Ports)"]
        subgraph Input_Ports ["Puertos de Entrada (in)"]
            ProdUC["ProductoUseCase"]
            InvUC["InventarioUseCase"]
            PedUC["PedidoUseCase"]
            LiqUC["LiquidacionUseCase"]
            RepUC["ReporteUseCase"]
        end

        ProdServ["ProductoService"]
        InvServ["InventarioService"]
        PedServ["PedidoService"]
        LiqServ["LiquidacionService"]
        RepServ["ReporteService"]

        ProdCtrl -.-> ProdUC & InvUC
        PedCtrl -.-> PedUC & LiqUC
        RepCtrl -.-> RepUC

        ProdUC --- ProdServ
        InvUC --- InvServ
        PedUC --- PedServ
        LiqUC --- LiqServ
        RepUC --- RepServ

        subgraph Output_Ports ["Puertos de Salida (out)"]
            ProdRepo["ProductoRepositoryPort"]
            StockRepo["StockRepositoryPort"]
            PedRepo["PedidoRepositoryPort"]
            LiqRepo["LiquidacionRepositoryPort"]
            ExcelPort["ReporteExportPort"]
            PdfPort["ComprobantePdfPort"]
            TxPort["TransaccionPort"]
        end

        ProdServ --> ProdRepo & StockRepo & TxPort
        InvServ --> ProdRepo & StockRepo
        PedServ --> ProdRepo & StockRepo & PedRepo & TxPort
        LiqServ --> ProdRepo & LiqRepo & StockRepo & TxPort
        RepServ --> ProdRepo & LiqRepo & ExcelPort
    end

    subgraph Pure_Domain ["Núcleo de Dominio Puro (Java 25)"]
        Product["Producto (retirar, reactivar, editar)"]
        Stock["StockProducto (reintegrar, descontar, reponer)"]
        Order["Pedido (confirmar, recargar, marcarLiquidado)"]
        Liquidation["Liquidacion (cálculo de ventas netas)"]
    end

    ProdServ --> Product
    InvServ --> Stock
    PedServ --> Order
    LiqServ --> Liquidation

    subgraph Driven_Adapters ["Adaptadores de Salida (Infraestructura Outbound)"]
        ProdAdapter["ProductoRepositoryAdapter"]
        StockAdapter["StockRepositoryAdapter"]
        PedAdapter["PedidoRepositoryAdapter"]
        LiqAdapter["LiquidacionRepositoryAdapter"]
        ExcelAdapter["ReporteExcelAdapter (Apache POI)"]
        PdfAdapter["ComprobantePdfAdapter (OpenPDF)"]

        ProdAdapter -.-> ProdRepo
        StockAdapter -.-> StockRepo
        PedAdapter -.-> PedRepo
        LiqAdapter -.-> LiqRepo
        ExcelAdapter -.-> ExcelPort
        PdfAdapter -.-> PdfPort

        Postgres[(PostgreSQL 17<br/>core_db)]
        ProdAdapter & StockAdapter & PedAdapter & LiqAdapter --> Postgres
    end
```

---

### Diagrama 2: Ciclo de Pedido, Recarga y Liquidación con Retorno de Stock (`HU-10` / `HU-11`)
```mermaid
sequenceDiagram
    autonumber
    actor Vendedor as Comerciante (En Ruta)
    actor Admin as Administrador
    participant Rest as PedidoController
    participant App as PedidoService / LiquidacionService
    participant Stock as StockRepositoryPort
    participant DB as PostgreSQL 17 (core_db)

    Vendedor->>Rest: POST /api/v1/pedidos (Crear pedido matutino - BORRADOR)
    Rest->>App: pedidoService.crear(...)
    App->>DB: Guarda pedido en BORRADOR

    Admin->>Rest: POST /api/v1/pedidos/{id}/confirmacion (Salida a calle)
    Rest->>App: pedidoService.confirmar(...)
    App->>Stock: stock.descontar(cantidad) [Descuento de stock en bodega]

    Note over Vendedor, Rest: A mitad de jornada, el heladero pide más helados
    Vendedor->>Rest: POST /api/v1/pedidos/{id}/recargas { lineas adicionales }
    Rest->>App: pedidoService.recargar(...)
    App->>Stock: stock.descontar(recarga) [Descuento adicional]
    App->>App: pedido.recargar(nuevasLineas) [Fusiona en comanda abierta]

    Admin->>Rest: POST /api/v1/pedidos/{id}/liquidacion { sobrantes }
    Rest->>App: liquidacionService.liquidar(...)
    App->>App: ReglaLiquidacion.calcular(pedido, sobrantes)

    loop Para cada producto con sobrantes > 0
        App->>Stock: stock.reintegrar(sobrantes)
        Stock->>DB: UPDATE stock_producto SET unidades = unidades + sobrantes
    end

    App->>DB: Marca LIQUIDADO y guarda Liquidacion (1 a 1 con Pedido)
    Rest-->>Admin: HTTP 201 Created (Liquidación Exitosa)
```

---

## 3. Historias de Usuario e Interfaz REST

| HU | Módulo | Casos de Uso / Servicios | Endpoints HTTP REST (v1 y legacy) |
|---|---|---|---|
| **HU-04/05** | Catálogo y Temporadas | `ProductoUseCase` / `ProductoService` | `POST/GET /api/v1/productos`, `GET/PUT/DELETE /api/v1/productos/{id}`, `PATCH .../reactivar` |
| **HU-06/07** | Inventario y Kardex | `InventarioUseCase` / `InventarioService` | `GET /api/v1/productos/{id}/stock`, `POST .../stock/reposiciones`, `PUT .../stock` |
| **HU-08/09** | Pedidos y Despachos | `PedidoUseCase` / `PedidoService` | `POST /api/v1/pedidos`, `GET /api/v1/pedidos/{id}`, `POST .../confirmacion` |
| **HU-10** | Recargas en Ruta | `PedidoUseCase` / `PedidoService` | `POST /api/v1/pedidos/{id}/recargas` |
| **HU-11/12** | Liquidación y Caja | `LiquidacionUseCase` / `LiquidacionService` | `POST/GET /api/v1/pedidos/{id}/liquidacion`, `GET .../comprobante-pdf` |
| **HU-15** | Reportes Excel & PDF | `ReporteUseCase` / `ReporteService` | `GET /api/v1/reportes/diario`, `GET /api/v1/pedidos/{id}/comprobante-pdf` |

**Control de Acceso y Roles:**
* El sistema reconoce los roles **`ADMINISTRADOR`** y **`COMERCIANTE`** emitidos por AuthCore mediante JWT.
* Cualquier usuario autenticado puede consultar el catálogo y gestionar sus propios pedidos y cuentas abiertas.
* Las operaciones críticas (crear productos, reponer stock, liquidar cajas y descargar reportes globales) están blindadas exclusivamente para el rol `ADMINISTRADOR`.

---

## 4. Estructura de Directorios (Árbol Real del Proyecto)

```text
domain-service-conicream/
├── BITACORA_CAMBIOS.md
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── build.gradle
├── settings.gradle
├── requests.http
├── init-db/
│   ├── 01_schema.sql                          # DDL relacional en 3NF estricta para PostgreSQL 17
│   └── 02_seed.sql                            # Catálogo inicial de Crem Helado y stock de prueba
└── src/
    ├── main/java/com/conicream/alpaso/
    │   ├── DomainServiceApplication.java
    │   ├── domain/                            # CAPA 1: NÚCLEO DE DOMINIO (Java 25 Puro)
    │   │   ├── model/                         # Entidades ricas y Agregados (Producto, StockProducto, Pedido, Liquidacion)
    │   │   ├── exception/                     # Excepciones de negocio (StockInsuficienteException, PedidoEstadoInvalidoException)
    │   │   ├── service/                       # Reglas de dominio puras (ReglaLiquidacion, LiquidacionPorVendidas, ValidadorStock)
    │   │   └── vo/                            # Value Object monetario inmutable (Money)
    │   ├── application/                       # CAPA 2: CASOS DE USO Y ORQUESTACIÓN
    │   │   ├── port/                          # Contratos Hexagonales
    │   │   │   ├── in/                        # Puertos de Entrada (Commands inmutables y UseCases)
    │   │   │   └── out/                       # Puertos de Salida (Repositorios JPA, ReporteExportPort, ComprobantePdfPort, TransaccionPort)
    │   │   └── service/                       # Implementaciones de Casos de Uso (Producto, Inventario, Pedido, Liquidacion, Reporte)
    │   └── infrastructure/                    # CAPA 3: TECNOLOGÍA Y ADAPTADORES EXTERNOS
    │       ├── adapters/
    │       │   ├── in/rest/                   # Driving Adapters (Controladores REST, DTOs con @JsonAlias y RestExceptionHandler)
    │       │   └── out/                       # Driven Adapters
    │       │       ├── persistence/           # JPA Entities (Embeddables, Mappers, Spring Data Repositories, Repositorios en BD)
    │       │       └── report/                # Adaptadores de Reportes (ReporteExcelAdapter con Apache POI y ComprobantePdfAdapter con OpenPDF)
    │       ├── config/                        # Raíz de composición (BeanConfig)
    │       └── security/                      # Filtro JWT, Validador local desacoplado y SecurityConfig
    └── test/                                  # SUITE DE PRUEBAS COMPLETA (104 Tests Verificados)
        ├── java/com/conicream/alpaso/
        │   ├── application/                   # Tests de servicios y Escenario de pruebas en memoria
        │   ├── architecture/                  # Pruebas de ArchUnit (Validación de Arquitectura Hexagonal)
        │   ├── contract/                      # Pruebas de contrato de repositorios
        │   ├── domain/                        # Pruebas unitarias puras del Dominio (Stock, Producto, Pedido, Money)
        │   ├── infrastructure/                # Pruebas de integración HTTP MockMvc (ConiCreamRestTest)
        │   └── testsupport/                   # Dobles en memoria y datos de prueba (Datos, Repositorios Falsos)
        └── resources/
            └── application.yml                # Configuración de H2 en memoria para pruebas herméticas
```

---

## 5. Decisiones de Diseño y Arquitectura

* **Hexagonal + DIP (Inversión de Dependencias):** Los servicios de aplicación reciben puertos por constructor; `BeanConfig` es la única frontera que los conecta con Spring.
* **Cero Lombok:** Todo el dominio y DTOs utilizan `record` inmutables de Java 25 y constructores/getters explícitos, garantizando transparencia y control total sobre el código.
* **Unidades Puras (Cero Cajas):** El inventario, las entradas y los pedidos se procesan exclusivamente en unidades físicas directas, eliminando confusiones de embalaje.
* **Sobrantes que Regresan al Stock (Sincronización Contable):** Al liquidar la jornada, los helados físicos que no se vendieron en la calle se reintegran de forma automática al congelador central (`stock_producto`), evitando la fuga de inventario.
* **Reactivación de Temporadas:** `Producto.retirar()` efectúa un borrado lógico (`activo = false`) que protege el histórico de ventas pasadas, permitiendo que el método `reactivar()` despierte el producto cuando inicie un nuevo ciclo comercial.
* **Comanda Abierta (Recargas en Ruta):** El método `recargar()` permite anexar lotes adicionales de helados a un pedido ya confirmado en ruta sin necesidad de alterar facturas anteriores ni abrir cuentas duplicadas.
* **Relación 1 a 1 Estricta con Liquidación:** La tabla `liquidacion` posee una restricción `UNIQUE (pedido_id)` que garantiza contablemente que un pedido solo puede liquidarse una sola vez.
* **Tercera Forma Normal (3NF) estricta:** El `total_factura` no se almacena de forma redundante en las tablas; se calcula en tiempo real en el dominio (`Money total()`) y mediante una vista SQL en la base de datos (`v_liquidacion_resumen`).
* **Seguridad Descentralizada (JWT):** El microservicio valida localmente los tokens firmados por AuthCore mediante `JwtTokenValidator`, extrayendo los claims `uid` y `roles` sin llamadas de red síncronas.

---

## 6. Despliegue Local con Docker (PostgreSQL 17 Efímero y Seed)

Requisitos: Docker y Docker Compose instalados. El proyecto levanta un contenedor independiente para la base de datos `core_db` en el puerto **`5434`** (evitando choques con AuthCore) sin persistencia en disco duro, garantizando estados limpios y automáticos en cada ejecución.

```bash
# Levantar la base de datos de negocio y el microservicio compilado en Java 25
docker compose up -d --build

# Ver logs en tiempo real del servicio de dominio
docker compose logs -f domain-service

# Apagar y destruir los contenedores limpiando los datos efímeros
docker compose down
```
