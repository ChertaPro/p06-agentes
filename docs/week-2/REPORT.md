# M02 Laboratory Report

Ramón Cherta González, grupo C-411

## Environment

- Python version: 3.12.3 (Ubuntu)
- Ray version: 2.58.0, modo local
- CPU/resources visible to Ray: CPU lógicas declaradas por cada script (2 o 4); en F, además, `db=1`.
- Git revision / dirty state: 1e9e22d / None

Cambio en el starter: modifiqué solo `completion_order` (`src/ray_lab.py`) para que, antes de medir, espere a que respondan tantos PID distintos como workers usará. El test de orden de finalización pasaba aislado (3/3) y fallaba en la suite (3/3); con el cambio, la suite oficial pasó 6 de 6. No modifiqué los tests.

## Sequential vs Ray tasks

| Mode | Jobs | Nominal work/job | Elapsed time | Worker PIDs | Notes |
|---|---:|---:|---:|---|---|
| Sequential | 4 | 1 s | 4,00 s | 31791 (el propio script) | Sin Ray |
| Submit-all tasks | 4 | 1 s | 1,02 s | 26496, 26497, 26498, 26499 | Envío en 0,003 s; tras calentamiento |
| Immediate `ray.get` loop | 4 | 1 s | 4,10 s | 30324 | Terminan a 1,02, 2,06, 3,08 y 4,10 s |

Explain the dependency structure that produced the timing difference.

Al enviar todo primero, las cuatro tasks no dependen entre sí y se solapan. Con `ray.get` dentro del bucle, el driver no envía la siguiente hasta recibir la anterior (`A → get → B → get → C → get → D`), así que solo hay una en vuelo. Los tiempos de B y C no incluyen el arranque de Ray ni de los workers.

## Incremental completion

- Submission order: 1, 2, 3, 4 (duraciones 2, 0,5, 1,5 y 1 s)
- Completion order: 2, 4, 3, 1 (recibidos a 0,52, 1,02, 1,52 y 2,02 s; PID 34266 a 34269, uno por job)
- What `ObjectRef` allowed the driver to do: identificar resultados aún no disponibles, esperar por varios con `ray.wait` y procesar primero el que terminara.

## Actor experiment

- Actor PID: 38165 (driver: 37842)
- State stored by actor: el contador `_count`, que avanzó de 1 a 4
- What survives actor death: sin reinicio, nada en memoria. Con reinicio, el handle sigue sirviendo.
- What does not survive actor death: el contador
- Why an actor is useful here: conserva estado entre llamadas en un solo proceso y ejecuta por defecto un método a la vez.

## Resource-aware scheduling

- Declared logical resources: 4 CPU y `db=1`
- Observed placement/concurrency: sin pedir `db`, 4 tasks a la vez (1,02 s, PID 19239 a 19242). Pidiendo `db=1`, de una en una (1,01, 2,03, 3,04 y 4,05 s, PID 19240).
- Why this is not equivalent to OS-enforced isolation: `db` es un contador del planificador. No limita CPU ni memoria, ni impide que otra task acceda a una base de datos.

## Task failure and retry

### Prediction

Con `max_retries=0`, error y 1 pago anotado. Con `max_retries=1`, `ok` desde otro PID y 2 pagos.

### Configuration

La task `cobrar` anota un pago en un archivo y mata su worker solo en el primer intento. Se ejecutó con `max_retries=0` y `max_retries=1`.

### Evidence

```text
--- max_retries=0
error: WorkerCrashedError
pago pedido=42 pid=22658
pagos anotados: 1
--- max_retries=1
(raylet) Task cobrar failed. There are 1 retries remaining, so the task will be retried.
resultado: ok
pago pedido=42 pid=22657
pago pedido=42 pid=22799
pagos anotados: 2
```

### Is repeated execution safe here? Why?

No. El pago se anota antes de la caída y el reintento lo repite, aunque el driver recibe `ok`. Haría falta un ID de operación estable y guardar el efecto y el ID de forma atómica. Elevar un número al cuadrado, en cambio, sí es seguro de repetir.

## Actor failure

### Configured restart/retry policy

`max_restarts` 0 y 1, con `max_task_retries=0`.

### Observation

- `max_restarts=0`: el actor (PID 9502, `count=2`) murió; la llamada en curso y la siguiente recibieron `ActorDiedError`.
- `max_restarts=1`: el actor (PID 9503, `count=2`) murió; la llamada en curso recibió `ActorUnavailableError` y la siguiente respondió `count=1` desde el PID 9657.

### State consequences

El reinicio recuperó el servicio, no el estado. A diferencia de la task, que se reintentó y repitió un efecto, el actor perdió lo que tenía en memoria.

## Middleware dependency map

| Requirement | What Ray provides | Assumption/configuration | Native question |
|---|---|---|---|
| remote execution | Envía la función a un worker y devuelve un `ObjectRef` | Función y argumentos serializables | ¿Qué protocolo y mensaje envían el trabajo? |
| worker selection | El planificador asigna un worker con recursos libres | El programa no depende del PID | ¿Cola central, reparto fijo o robo de trabajo? |
| pending result | `ObjectRef`, `ray.get`, `ray.wait` | El driver dueño de las referencias sigue vivo | ¿Qué ID de trabajo uso y dónde guardo el resultado? |
| stateful worker | Actor en un proceso dedicado | El proceso sigue vivo; estado en memoria | ¿Qué estado se persiste y cómo se recupera? |
| data movement | Serialización y objetos compartidos con `ray.put` | Datos serializables que caben en memoria | ¿Envío bytes, ruta o ID? ¿Quién libera el dato? |
| resource scheduling | Admisión por recursos lógicos | La declaración refleja el uso real; no aísla | ¿Semáforo, cola con límite o aislamiento del SO? |
| failure reporting/retry | Errores al llamador, reintentos y reinicios configurables | Repetir el efecto es seguro | ¿Qué timeout, cuántos intentos y cómo deduplico? |
| observability | Mensajes del runtime y tipos de error | Sin dashboard; PID y tiempos los registra mi código | ¿Qué IDs, logs y métricas emito? |

## Mini Ray-removal design

Aplicación: `cobrar` con reintento.

```text
coordinador ── lanza ──> proceso worker ──> registro de pagos
     ▲                        │
     └── resultado o muerte ──┘     (si muere y quedan intentos, lanza otro)
```

Basta un coordinador que lance un proceso por intento, envíe los datos con un `job_id`, detecte la muerte por el código de salida y cuente los intentos. No hacen falta planificador general, object store ni membresía. Para no cobrar dos veces, el pago y un `request_id` estable se guardan en una sola transacción; un proveedor externo tendría que aceptar esa clave. Con varias máquinas harían falta direcciones o registro, gRPC con deadline y persistencia del estado del coordinador, que aquí es un punto único de fallo.

## Student-authored transparent test

Describe the case and why it matters.

`tests/student/test_student.py`: una task que anota un efecto y muere en su primer intento, con `max_retries=1`. Comprueba que el resultado es `ok` y que hay **2** anotaciones. Importa porque muestra que el éxito de la llamada no garantiza un solo efecto. El test documenta el riesgo; no implementa la solución. Lo redactó Claude (ver la declaración de IA). Resultado en mi máquina: pasa (suite completa: 7 de 7, `OK` en 30,8 s); el aviso `(raylet)` de worker muerto es el fallo que provoca.

## AI-use disclosure

```yaml
ai_use:
  used: true
  tools: ["Claude"]
  activities:
    - resumen de las notas y corrección de las respuestas de la práctica y el Quick Check
    - diagnóstico y cambio de completion_order en src/ray_lab.py
  verification:
    - ejecuté los experimentos A a I en mi máquina y comparé las salidas
    - la suite oficial pasó 6 de 6 en mi máquina tras el cambio
    - con el test propio, la suite completa pasó 7 de 7
```

## Final answer

In your own words: **How much distributed-systems machinery was hidden behind the Ray program you wrote?**

Mucha más de lo que sugiere el código. Con un decorador y `.remote()`, Ray creó procesos, eligió dónde ejecutar, serializó y movió datos, siguió resultados pendientes, detectó caídas y reintentó. Pero no decidió por mí lo que depende de la aplicación: un reintento duplicó un pago y un reinicio dejó el contador en cero, y en ambos casos las llamadas respondieron con éxito. Al quitar Ray tendré que construir solo los mecanismos que necesite y declarar qué garantías doy sobre efectos y estado.