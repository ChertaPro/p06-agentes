# P06 — Plan de la Fase 1 (prototipo con Ray)

## Fechas oficiales (metodología del proyecto)

| Entrega | Fecha límite (UTC−04:00) | Situación al 29-12-2026 |
|---|---|---|
| Implementación con Ray | 1-12-2026, 23:59 | **Vencida** |
| Informe de arquitectura sin Ray | 1-1-2027, 23:59 (22:59 en La Habana) | **Faltan 3 días** |
| Defensa oral | Según calendario de exámenes | Pendiente |

## Qué pide la Fase 1 (15 %)

| Entregable | Peso |
|---|---|
| Prototipo funcional con Ray | 7 % |
| Diagrama, contrato y mapa de dependencias | 5 % |
| Experimento inicial controlado | 3 % |

**Terminada cuando** puedes responder:
1. ¿Qué problema resuelve mi aplicación?
2. ¿Qué comportamiento visible debe sobrevivir al rediseño?
3. ¿Qué comportamiento pone mi código?
4. ¿Qué comportamiento pone Ray?
5. ¿Qué semántica de fallo observé, en vez de suponer?

## Dominio ya decidido

Pedidos de una tienda: `ordenes` delega en `catalogo`, `inventario`, `pagos`, `envios` y `notificaciones`. Capacidades versionadas, tabla de duplicados por `request_id` que sobrevive al reemplazo y sin cancelación de tareas.

El agente con modelo de lenguaje, la interfaz y las máquinas reales quedan **fuera de la Fase 1**: no compensan un requisito obligatorio que falte.

## Estructura del repositorio

```text
p06-agentes/
├── docs/fase-1/     contrato.md, arquitectura.md, mapa-dependencias.md, experimento-01.md
└── fase1-ray/       registro.py, agentes.py, estado.py, ordenes.py, demo.py, tests/
```

## Bloques de trabajo

### 1. Contrato de comportamiento (1,5 h) — primero

Sin conceptos de Ray (nada de actors ni `ObjectRef`). Propuesta de partida:

| Operación | Respuesta |
|---|---|
| `crear_pedido(pedido_id, productos)` | confirmado, rechazado (motivo) o pendiente |
| `consultar_pedido(pedido_id)` | estado del pedido |
| `registrar(capacidades, agent_id opcional)` | `agent_id` e `instance_id` |
| `buscar(capacidad, versión)` | agentes disponibles |
| `dar_de_baja(agent_id)` | confirmación |
| `solicitar(request_id, capacidad, versión, datos)` | resultado, rechazo o desconocido |

- **Rechazo:** el agente decidió que no (`sin_stock`, `pago_denegado`, `version_incompatible`, `datos_invalidos`).
- **Desconocido:** no hubo respuesta (timeout o agente caído). Se reintenta con el **mismo** `request_id`.
- **Ciclo de una tarea:** recibida → en curso → completada o rechazada.
- **Identidad:** `agent_id` es lógico y se conserva al reemplazar; `instance_id` cambia con cada instancia.

Invariantes que defender:
- [ ] Un `request_id` produce como máximo un efecto.
- [ ] Ningún pedido se cobra sin stock reservado.
- [ ] Si el pago se rechaza, la reserva se libera.
- [ ] Reemplazar un agente no obliga a cambiar el flujo.

### 2. Diagrama y mapa de dependencias (2 h)

- [ ] Diagrama (Mermaid) con tus componentes y los de Ray de los que dependen: driver, actors, planificador y almacén de objetos.
- [ ] Mapa: ejecución remota, estado, planificación, resultado pendiente, membresía, reintentos, recursos y observabilidad. Cada fila con su pregunta nativa.

### 3. Identidad y registro (2 h)

- [ ] Actor `Registro`: registrar, buscar por capacidad y versión, dar de baja.
- [ ] Guardar el registro en SQLite para recuperarlo si el actor se reinicia.
- [ ] Anotar que sigue siendo un punto único de fallo.

### 4. Agentes y flujo del pedido (3 h)

- [ ] `inventario` y `catalogo`; luego `ordenes` descubriéndolos por capacidad.
- [ ] `pagos`, `envios` y `notificaciones`, todos deterministas.
- [ ] Un pedido confirmado y otro rechazado por falta de stock.

### 5. Duplicados y reemplazo (3 h)

- [ ] Efecto y `request_id` en **la misma transacción** SQLite, fuera de la memoria del actor.
- [ ] Matar un agente, registrar el reemplazo con el mismo `agent_id` y completar el flujo.

### 6. Pruebas (2 h)

- [ ] Pedido normal, rechazo, solicitud duplicada, capacidad inexistente y reemplazo.

### 7. Experimento inicial (1,5 h)

| Campo | Contenido |
|---|---|
| Escenario | F8: respuesta perdida tras un efecto exitoso (con caída de `pagos`) |
| Carga | un pedido |
| Afirmación | queda exactamente un cobro |
| Fallo provocado | `pagos` muere después de guardar el cobro y antes de responder |
| Evidencia | filas en SQLite y logs con `request_id` e `instance_id` |

Completa además predicción (antes de ejecutar), configuración, resultado, conclusión y duda restante.

### 8. Entrega (1 h)

- [ ] Responder las 5 preguntas de salida y congelar el contrato.
- [ ] `README` con cómo ejecutar, y declaración de uso de IA.
- [ ] Issue en GitHub con tema, nombres y grupo, y enlace a la solución.

**Total estimado:** unas 16 horas.

## Calendario propuesto

Primero el informe, porque su plazo aún no vence. Cambia el orden si el profesor indica otra cosa.

| Día | Trabajo |
|---|---|
| Mar 29 | Escribir al profesor; bloque 1 |
| Mié 30 | Bloque 2; informe: servicio y garantías, arquitectura sin Ray, recorrido de una solicitud |
| Jue 31 | Informe: perfil de cada componente y dos fallos simultáneos |
| Vie 1 | Revisar y entregar el informe antes de las 22:59 |
| Sáb 2 a lun 4 | Bloques 3 a 8 |

## Lo que el informe debe resolver

La defensa exige seguir funcionando con **dos componentes caídos a la vez** (procesos o nodos). Como punto de partida para el diseño:
- un registro por mayoría necesita 5 réplicas, en nodos distintos;
- cada capacidad necesita al menos 3 instancias, en nodos distintos;
- el estado durable (stock, cobros, duplicados) debe estar replicado: un solo archivo SQLite no basta;
- ninguna librería o servicio puede hacer por ti una operación distribuida; ante la duda, se pregunta antes.
