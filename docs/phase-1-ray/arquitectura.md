# P06 — Arquitectura de la Fase 1 (prototipo con Ray)

Implementa el contrato 1.0 en una sola máquina.

## 1. Vista general

```mermaid
flowchart TB
    CLI["Cliente<br/>(driver: demo.py)"]
    subgraph MIO["Lo que pongo yo"]
        ORD["ordenes<br/>(actor)"]
        PLAT["plataforma.solicitar<br/>(función)"]
        REG["Registro<br/>(actor)"]
        AG["Agentes (un actor cada uno)<br/>catalogo-1, catalogo-2, inventario,<br/>pagos, envios, notificaciones"]
    end
    subgraph DUR["Estado durable (SQLite)"]
        DBR[("registro.db")]
        DBO[("ordenes.db<br/>órdenes y tareas")]
        DBA[("un archivo por agente con estado<br/>efectos y request_id")]
    end
    subgraph RAY["Lo que pone Ray"]
        RT["procesos, planificador,<br/>envío de llamadas, serialización,<br/>object store, detección de caídas"]
    end

    CLI -->|"crear_orden, consultar_orden"| ORD
    ORD --> PLAT
    PLAT -->|"buscar"| REG
    PLAT -->|"solicitar"| AG
    AG -->|"registrar, renovar"| REG
    REG --- DBR
    ORD --- DBO
    AG --- DBA
    MIO -.->|"se ejecuta sobre"| RAY
```

## 2. Pieza por pieza

| Pieza | Qué hace | Qué guarda | Si muere |
|---|---|---|---|
| Cliente (driver) | arranca todo y hace pedidos | nada | en este prototipo, los actores mueren con él |
| `ordenes` | ejecuta el flujo, reintenta y compensa | órdenes y tareas | se reinicia y lee `ordenes.db`; retomar un flujo a medias queda abierto |
| `plataforma.solicitar` | busca la instancia actual y le envía la solicitud; traduce un timeout o caída a `DESCONOCIDO` | nada | vive dentro de quien llama |
| Registro | identidades, capacidades, versiones y leases | `registro.db` | se reinicia y recarga; es un punto único de fallo |
| Agentes | ejecutan sus capacidades | efectos y `request_id` | se crea un reemplazo con el mismo `agent_id` |

## 3. Una solicitud con respuesta perdida

```mermaid
sequenceDiagram
    participant O as ordenes
    participant R as Registro
    participant P1 as pagos (incarnation 1)
    participant D as pagos.db
    participant P2 as pagos (incarnation 2)

    O->>R: buscar pagos.cobrar@1
    R-->>O: agente P, incarnation 1
    O->>P1: cobrar (ord-17:cobrar)
    P1->>D: cobro + request_id (una transacción)
    Note over P1: muere antes de responder
    Note over O: DESCONOCIDO
    P2->>R: registrar (agent_id P)
    O->>R: buscar pagos.cobrar@1
    R-->>O: agente P, incarnation 2
    O->>P2: cobrar (ord-17:cobrar)
    P2->>D: ¿existe ord-17:cobrar?
    D-->>P2: sí
    P2-->>O: RESULTADO (duplicado)
```

## 4. Decisiones de diseño

| Decisión | Elección | Motivo |
|---|---|---|
| Cómo llega una solicitud | `plataforma.solicitar` resuelve `agent_id` a la instancia actual | los agentes no manejan direcciones y el registro no transporta los datos |
| Dónde vive el estado | SQLite por agente lógico, no por instancia | el reemplazo lo hereda |
| Instancias anteriores | la transacción comprueba la `incarnation` vigente | una instancia vieja no puede escribir |
| Reinicio de agentes | `max_restarts=0`; el reemplazo se crea explícitamente | cada instancia nueva se registra con su `incarnation` |
| Reintentos | `max_task_retries=0`; reintenta `ordenes` | así controlo el `request_id` y las dudas |

## 5. Límites conocidos

- Una sola máquina: no prueba red, particiones ni pérdida de un nodo.
- El registro es un punto único de fallo.
- `ordenes` atiende una orden a la vez mientras espera respuestas.
- No cumple todavía la tolerancia a dos fallos simultáneos; eso es de la versión sin Ray.
