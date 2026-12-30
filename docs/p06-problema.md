# P06 - Definición del problema (semana 1)

> **Estado: v4** (alineado con el contrato 1.0). Dominio elegido: pedidos de una tienda. Quedan pendientes dos preguntas abiertas (sección 9) y un matiz marcado "por confirmar". Este documento no menciona tecnología concreta (ni Ray, ni gRPC, ni Go) a propósito: tiene que seguir siendo válido cuando cambie el runtime en la semana 3.

## 1. Contexto y alcance

Hay agentes autónomos que necesitan **identidad**, **describir lo que saben hacer**, **encontrarse por función** y **pedirse trabajo** sin depender de la dirección física de nadie, y que pueden desaparecer o ser sustituidos mientras los flujos siguen. La plataforma de P06 da eso: identidad, registro de capacidades, descubrimiento por capacidad, solicitudes con resultado o rechazo explícito, reemplazo de instancias, ciclo de vida de tareas y tolerancia a fallos de los servicios de registro y descubrimiento. Los agentes del núcleo son **deterministas**; las extensiones de abajo añaden agentes con modelo de lenguaje.

- **Entra (núcleo):** identidad, registro y publicación de capacidades (con versionado), descubrimiento, comunicación solicitud/respuesta, reemplazo de instancias, ciclo de vida de tareas, fallo y recuperación del registro, todo con agentes deterministas.
- **Extensiones (incluidas en el proyecto):**

| Extensión | En el dominio de pedidos | Cuándo entra | Qué cambia en el diseño |
|---|---|---|---|
| Agente con modelo de lenguaje | `notificaciones.redactar(orden)` escribe el texto del aviso antes de `notificaciones.enviar` | Con el núcleo ya funcionando | Capacidad no determinista y lenta (`determinista: no`): necesita plazos mayores. La tabla de duplicados durable evita que un reintento genere otro texto distinto. Queda fuera de la suite determinista: se prueba con un sustituto falso |
| Interfaz de usuario | Panel de pedidos: muestra agentes, capacidades y el estado de cada orden, y permite lanzar una compra | Cuando el contrato de la API esté congelado (semana 3) | Es un cliente más: no se salta el registro ni conoce direcciones |
| Máquinas reales distintas | Agentes y réplicas del registro repartidos en varios equipos | Antes de la campaña de fallos (semanas 10 y 11) | Aparece red real: latencia y pérdida reales, relojes distintos, particiones físicas. Las direcciones no pueden estar en el código. Si no hay acceso a dos o más equipos, se usan contenedores o máquinas virtuales |

- **Regla:** las extensiones no bloquean el núcleo. Si falta tiempo, se recortan primero la interfaz y el agente con modelo de lenguaje.
- **Fuera de alcance (por ahora):** que la plataforma razone o planifique por los agentes (lo que hace un modelo de lenguaje dentro de un agente no es problema de la plataforma) y nodos maliciosos (hasta la semana 12).

## 2. Dominio: pedidos de una tienda

El curso no trae agentes deterministas hechos: los define el proyecto. El dominio ejercita cambios de estado, reintentos con consecuencias, durabilidad y tiempo, sin llegar a ser extremo.

| Agente | Capacidades | Estado | Idempotente | Qué ejercita |
|---|---|---|---|---|
| `catalogo` (dos agentes: `catalogo-1` y `catalogo-2`) | `catalogo.precio(sku)` | Sin estado | Sí (pura) | Sustitución sin estado |
| `inventario` | `inventario.reservar(sku, cant, orden_id)`, `inventario.confirmar(orden_id)`, `inventario.liberar(orden_id)` | Durable | `reservar`: no; `confirmar` y `liberar`: sí por `orden_id` | Estado y duplicados. Una reserva no confirmada caduca tras un TTL (el tiempo) |
| `pagos` | `pagos.cobrar(orden_id, monto)`, `pagos.reembolsar(orden_id)` | Durable | `cobrar`: no; `reembolsar`: sí por `orden_id` | El caso clásico: cobrar dos veces |
| `envios` | `envios.crear-guia(orden_id, destino)` | Durable | Sí por `orden_id` | Efecto con identificador natural |
| `notificaciones` | `notificaciones.enviar(orden_id, texto)` | Registro de envíos | No | Efecto cuya repetición se ve |

- **Agente delegante:** `ordenes` ejecuta los flujos y es dueño de los registros de tareas (sección 6). No ofrece capacidades.
- **Flujos:**
  - **F1 (compra):** `catalogo.precio` → `inventario.reservar` → `pagos.cobrar` → `inventario.confirmar` → `envios.crear-guia` → `notificaciones.enviar`. Con la extensión de modelo de lenguaje, `notificaciones.redactar` va antes de `enviar`.
  - **F2 (pago rechazado):** `pagos.cobrar` da RECHAZO(`FONDOS_INSUFICIENTES`) → `inventario.liberar`.
  - **F3 (respuesta perdida):** `pagos.cobrar` da DESCONOCIDO → se reintenta con la misma `request_id` → llega el resultado original y hay un solo cobro.
  - **F4 (reserva caducada):** el flujo tarda más que el TTL → `inventario.confirmar` da RECHAZO(`RESERVA_EXPIRADA`) → `pagos.reembolsar`.
  - **F5 (guía rechazada):** `envios.crear-guia` da RECHAZO después de cobrar y confirmar → `pagos.reembolsar` e `inventario.liberar`.
  - **F6 (plazo agotado antes de pedir la guía):** → `pagos.reembolsar` e `inventario.liberar`.
  - **Guía sin respuesta:** se reintenta `envios.crear-guia` hasta saber el resultado, porque una guía no se puede anular. La orden sigue pendiente.
  - **Notificación fallida:** la orden sigue confirmada y el aviso se reintenta aparte.
- **Compensaciones:** `liberar` también libera reservas confirmadas. `liberar` y `reembolsar` tienen éxito aunque no haya nada que deshacer y marcan la orden como anulada; un `reservar` o `cobrar` atrasado da RECHAZO(`ORDEN_ANULADA`).
- **Operaciones del cliente:** `crear_orden(orden_id, sku, cant, destino)` y `consultar_orden(orden_id)`. El cliente elige el `orden_id`.
- **Identificadores de los pasos:** la `request_id` de cada paso es `<orden_id>:<paso>` (por ejemplo `ord-17:cobrar`), estable entre reintentos. El flujo nombra **capacidades**, nunca agentes ni direcciones.
- **Sustitución:** los dos agentes de catálogo permiten probar el reemplazo sin estado; `inventario` y `pagos` permiten probarlo con estado durable.

## 3. Capacidades

Una capacidad se describe con:

| Campo | Significado | Ejemplo |
|---|---|---|
| Nombre | `dominio.operación`; es lo que se busca | `pagos.cobrar` |
| Versión | `MAJOR.MINOR`; el mismo MAJOR es compatible | `1.2` |
| Entrada y salida | Tipos de los datos | entrada: `orden_id` y monto en centavos; salida: identificador del cobro |
| Rechazos posibles | Razones por las que puede negarse a ejecutar | `FONDOS_INSUFICIENTES` |
| Pura | Si no cambia ningún estado | `precio`: sí; `cobrar`: no |
| Idempotente | Si repetirla deja el mismo estado final | `reembolsar`: sí por `orden_id`; `cobrar`: **no** |
| Determinista | Si la misma entrada produce siempre la misma salida | `cobrar`: sí; `notificaciones.redactar`: **no** |

Capacidades del dominio:

| Capacidad | Pura | Idempotente | Determinista | Rechazos de dominio |
|---|---|---|---|---|
| `catalogo.precio` | Sí | Sí | Sí | `ENTRADA_INVALIDA` (sku desconocido) |
| `inventario.reservar` | No | No | Sí | `SIN_STOCK`, `ENTRADA_INVALIDA`, `ORDEN_ANULADA` |
| `inventario.confirmar` | No | Sí por `orden_id` | Sí | `RESERVA_EXPIRADA` |
| `inventario.liberar` | No | Sí por `orden_id` | Sí | Ninguno |
| `pagos.cobrar` | No | No | Sí | `FONDOS_INSUFICIENTES`, `ENTRADA_INVALIDA`, `ORDEN_ANULADA` |
| `pagos.reembolsar` | No | Sí por `orden_id` | Sí | Ninguno |
| `envios.crear-guia` | No | Sí por `orden_id` | Sí | `ENTRADA_INVALIDA` |
| `notificaciones.enviar` | No | No | Sí | `ENTRADA_INVALIDA` |
| `notificaciones.redactar` (extensión) | Sí | Sí | **No** | Ninguno |

- Dos agentes distintos pueden ofrecer la misma capacidad (eso es lo que permite sustituirlos).
- El campo "idempotente" importa para decidir si un reintento es seguro (sección 5).

**Versionado (función de la plataforma):**
- Una capacidad se identifica por nombre y versión. Cada agente publica las versiones que ofrece, y pueden coexistir varias versiones de la misma capacidad.
- Quien solicita indica el nombre y un rango, por ejemplo `pagos.cobrar@1` (cualquier `1.x`) o `pagos.cobrar@1.2` (exacta). La respuesta indica qué versión ejecutó.
- Compatibilidad por defecto: el mismo MAJOR es compatible, el MAJOR cambia cuando cambia el contrato y, si hay varias versiones compatibles, se elige la mayor.
- Si ningún agente ofrece una versión compatible, el rechazo es `VERSION_NO_SOPORTADA`, distinto de `CAPACIDAD_DESCONOCIDA` (ningún agente ofrece ese nombre).
- Sirve para el reemplazo en caliente: una instancia nueva puede publicar `catalogo.precio@1.3` mientras otras siguen en `1.2`, sin romper a los clientes que piden `@1`.

## 4. Identidad

- **Agente lógico:** tiene un `agent_id` estable, único y **asignado por la plataforma** (el agente no lo elige). No contiene ni implica una dirección.
- **Instancia:** el proceso concreto que sirve a un agente lógico en un momento dado. Tiene `instance_id`, una `incarnation` (número que crece con cada reinicio o reemplazo) y una dirección. **Solo el registro conoce la dirección.**
- **Reemplazo:** una instancia nueva reclama el mismo `agent_id` con una `incarnation` mayor. Las solicitudes dirigidas a una incarnation anterior se rechazan.
- **Invariantes:**
  - I1. Un `agent_id` nunca se entrega a dos agentes lógicos distintos, ni siquiera con varias réplicas del registro o durante una partición.
  - I2. Para un `agent_id` hay a lo sumo una incarnation activa.
- **Modelo:** un agente lógico = una identidad = una instancia activa. "Varias instancias de la misma función" se modela con varios agentes lógicos (distintos `agent_id`) que ofrecen la misma capacidad, como `catalogo-1` y `catalogo-2`.

El requisito es que la asignación sea **distribuida** (única aun con varias réplicas del registro). El mecanismo se decide en las semanas 7 y 8.

## 5. Resultado, rechazo y desconocido

| Desenlace | Quién lo produce | Qué garantiza | Ejemplo |
|---|---|---|---|
| **RESULTADO** | El agente ejecutor | La capacidad se ejecutó y esta es su salida | `catalogo.precio("sku-1")` → `1250` |
| **RECHAZO(razón)** | El receptor o la plataforma | **Este intento no ejecutó ni cambió nada** | De plataforma: `CAPACIDAD_DESCONOCIDA`, `VERSION_NO_SOPORTADA`, `SIN_INSTANCIA`, `ENTRADA_INVALIDA`, `SOBRECARGADO`, `PLAZO_VENCIDO` (más adelante `NO_AUTORIZADO`). De dominio: `SIN_STOCK`, `FONDOS_INSUFICIENTES`, `RESERVA_EXPIRADA` |
| **DESCONOCIDO** | Lo concluye el cliente; nadie lo envía | Ninguna: no llegó respuesta a tiempo | `pagos.cobrar` sin respuesta (F3), como D y F del lab |

- **Invariante:** un rechazo solo se emite antes de aplicar cualquier cambio. Un rechazo significa "este intento no hizo nada". Si un intento anterior quedó DESCONOCIDO, un rechazo de plataforma posterior no resuelve la tarea: sigue desconocida.
- **Duplicados:** una solicitud con una `request_id` ya vista devuelve la respuesta original marcada como duplicado. No es un cuarto desenlace ni un rechazo.
- **Rechazos transitorios** (`SOBRECARGADO`, `SIN_INSTANCIA`): no se guardan en la tabla de duplicados, para que un reintento pueda ejecutarse.
- **Misma `request_id` con datos distintos:** RECHAZO(`REQUEST_ID_REUTILIZADO`).
- **DESCONOCIDO no se convierte en rechazo.** Se resuelve reintentando con la misma `request_id` o consultando su estado.
- **Fallo a mitad de la ejecución:** si un agente falla mientras ejecuta y no puede responder, el cliente lo ve como DESCONOCIDO, nunca como rechazo.
- **Reintento tras DESCONOCIDO:**
  - contra el mismo agente lógico, aunque ahora lo sirva otra instancia: seguro, porque la tabla de duplicados es durable y sobrevive al reemplazo (sección 9);
  - contra otro agente lógico que ofrezca la misma capacidad: solo es seguro si la capacidad es idempotente, porque esa tabla pertenece al agente original.
  - **Consecuencia:** tras un DESCONOCIDO el reintento va al mismo agente lógico, y solo se cambia de agente con capacidades idempotentes, o tras un RECHAZO sin ningún intento desconocido antes.

## 6. Ciclo de vida de una tarea

Una **tarea** es una invocación de una capacidad con su `request_id`. Un **flujo** (una orden, por ejemplo) es una secuencia de tareas. Las compensaciones (`liberar`, `reembolsar`) son tareas nuevas con su propia `request_id`, no cancelaciones.

```mermaid
stateDiagram-v2
    [*] --> CREADA
    CREADA --> ENVIADA: elegir agente y enviar (intento n)
    ENVIADA --> COMPLETADA: RESULTADO
    ENVIADA --> RECHAZADA: RECHAZO definitivo
    ENVIADA --> CREADA: rechazo transitorio sin dudas previas
    ENVIADA --> DESCONOCIDA: sin respuesta o duda sin resolver
    DESCONOCIDA --> ENVIADA: reintento con la misma request_id
    DESCONOCIDA --> EXPIRADA: plazo global agotado
    CREADA --> EXPIRADA: plazo global agotado
    COMPLETADA --> [*]
    RECHAZADA --> [*]
    EXPIRADA --> [*]
```

- **Estados finales:** `COMPLETADA`, `RECHAZADA` (solo por un rechazo definitivo) y `EXPIRADA`. `EXPIRADA` significa que se dejó de insistir, no que no se hizo.
- **Estados de una orden:** `pendiente`, `confirmada` y `rechazada`. Pasa a `rechazada` solo cuando sus compensaciones terminaron.
- **Quién es dueño de qué (el estado debe tener dueño explícito):**
  - El **delegante** (`ordenes`) es dueño del registro de la tarea (su estado visible) y de la política de reintentos.
  - El **ejecutor** es dueño del resultado y de la tabla de duplicados por `request_id`.
  - El delegante nunca marca `COMPLETADA` sin un RESULTADO explícito.
- **Rechazos:** `SOBRECARGADO` y `SIN_INSTANCIA` son transitorios y la tarea no termina por ellos. Los de dominio, como `SIN_STOCK`, `FONDOS_INSUFICIENTES` o `RESERVA_EXPIRADA`, son definitivos y activan las compensaciones que correspondan.
- No existe cancelación de tareas.

## 7. Modelo de fallos y de tiempo

- **Fallos asumidos:**
  - crash-recovery de agentes y de réplicas del registro (pierden la memoria, conservan lo durable);
  - mensajes perdidos, retrasados o duplicados;
  - lentitud (fallo de tiempo);
  - particiones de red (semanas 9 a 11).
- **No asumidos:** comportamiento bizantino hasta la semana 12 (autenticación, autorización y repetición de mensajes autenticados).
- **Tiempo:** parcialmente síncrono. Un timeout es una **sospecha local**, no un hecho sobre el otro nodo. Los relojes locales no son comparables entre nodos: el TTL de una reserva lo mide el agente `inventario` con su propio reloj.
- **Durabilidad:** sobreviven a un reinicio la identidad asignada, el registro (replicado) y la tabla de resultados por `request_id`, que es durable, y la tabla de tareas de `ordenes`. En el dominio, son durables el stock y las reservas, los cobros, las guías y el registro de notificaciones. No sobrevive, y se recalcula, la dirección de cada instancia (se renueva con leases).

| Propiedad | Enunciado |
|---|---|
| S1 (seguridad) | Un rechazo implica que ese intento no ejecutó nada |
| S2 (seguridad) | Un `agent_id` no se asigna a dos agentes lógicos distintos |
| S3 (seguridad) | El efecto de una `request_id` se aplica como máximo una vez |
| S4 (seguridad) | Una orden no se cobra más de una vez (S3 aplicada a `pagos.cobrar`) |
| S5 (seguridad) | Una reserva confirmada no caduca |
| S6 (seguridad) | Una orden rechazada no deja cobro ni reserva activos |
| L1 (vivacidad) | Si hay un agente vivo con la capacidad y la comunicación se estabiliza, una solicitud con plazo suficiente termina en resultado o rechazo |
| L2 (vivacidad) | Tras caer una instancia, el registro deja de ofrecerla en un tiempo acotado y una sustituta se vuelve descubrible |
| L3 (vivacidad) | El registro sigue atendiendo mientras haya una mayoría de réplicas vivas (semana 7) |
| L4 (vivacidad) | Una reserva no confirmada se libera tras su TTL |

El registro puede devolver entradas obsoletas durante un tiempo acotado (el TTL del lease). Los clientes deben tolerar que el agente devuelto ya no responda; la garantía de frescura exacta se decide en la semana 9.

## 8. Requisitos y cómo se verifican

**Núcleo**

| # | Funcionalidad de P06 | Comportamiento observable | Verificación (test determinista) |
|---|---|---|---|
| 1 | Identidad distribuida | Dos registros concurrentes no obtienen el mismo `agent_id` | Registrar muchos agentes en paralelo y comprobar unicidad |
| 2 | Registro y publicación de capacidades | Un agente publica sus capacidades y quedan consultables | Publicar y consultar |
| 3 | Búsqueda por capacidad | Se obtienen solo agentes que ofrecen esa capacidad en una versión compatible | Consultar con y sin coincidencias, y con versiones incompatibles |
| 4 | Resultados o rechazos explícitos | Cada solicitud termina en RESULTADO o RECHAZO(razón), o se reporta DESCONOCIDO | Un test por cada razón de rechazo (`SIN_STOCK`, `FONDOS_INSUFICIENTES`, `RESERVA_EXPIRADA`, etc.) |
| 5 | Reemplazo sin romper flujos | Matar una instancia y poner otra no cambia el flujo lógico | Ejecutar F1 antes y después de reemplazar `catalogo-1`, y de reemplazar `pagos` con su estado durable |
| 6 | Ciclo de vida de tareas | Cada tarea recorre solo transiciones válidas | F3: reintento con la misma `request_id` y un solo cobro; F2, F4, F5 y F6: compensaciones, y un `cobrar` atrasado tras `reembolsar` |
| 7 | Tolerancia a fallos del registro | Con una réplica caída, el descubrimiento sigue funcionando | Matar una réplica durante F1 |
| 8 | Pruebas con agentes deterministas | Los resultados son reproducibles | Ejecutar la suite con los agentes del dominio |

**Extensiones**

| Extensión | Comportamiento observable | Verificación |
|---|---|---|
| Agente con modelo de lenguaje | `notificaciones.redactar` se descubre e invoca como cualquier capacidad; un reintento devuelve el mismo texto | Con un sustituto falso del modelo, comprobar que el reintento devuelve el resultado original |
| Interfaz de usuario | Muestra agentes, capacidades y órdenes sin conocer direcciones | Comprobar que solo habla con el registro y con la API |
| Máquinas reales distintas | F1, F3 y F4 funcionan con agentes y réplicas en equipos distintos | Repetir los flujos con la red real y comparar con la ejecución local |

## 9. Preguntas abiertas (para las semanas 2 a 9)

- ¿La tabla de duplicados sobrevive al reemplazo de una instancia, o solo se reintenta contra capacidades idempotentes? **R/** Sí sobrevive al reemplazo: la tabla es durable y pertenece al agente lógico.
- ¿La membresía del registro se difunde por gossip o queda centralizada? (semana 5) **R/** Un enfoque híbrido.
  - *Matiz (por confirmar):* la unicidad de identidad (I1) es una propiedad de seguridad y no la da el gossip, que solo converge con el tiempo; la da la parte coordinada (líder o consenso, semana 7). El gossip aporta detección de caídas y disponibilidad. Durante una partición, el lado sin mayoría no podrá asignar identidades nuevas. Conviene poder explicarlo en la defensa.
- ¿Qué garantiza una lectura del registro tras una partición? (semana 9) **R/** Pendiente: se decide en la semana 9.
- ¿Qué ocurre si `ordenes` cae a mitad de un flujo, por ejemplo tras cobrar y antes de confirmar? **R/** Pendiente: se decide con transacciones y estado distribuido (semana 11).
- ¿Existe cancelación de tareas? **R/** No.
- ¿Qué trae ya hecho el curso para P06 (agentes deterministas, contrato de API)? **R/** Nada: los agentes deterministas, el contrato de la API y las pruebas los define el proyecto.

## 10. Diagrama: agentes lógicos frente a instancias físicas

```mermaid
flowchart LR
    C["Agente delegante<br/>ordenes"]
    subgraph REG["Registro (réplicas)"]
        R1["R1 (líder)"]
        R2["R2"]
        R3["R3"]
    end
    subgraph LOG["Agentes lógicos: identidad estable"]
        P["pagos<br/>agent_id P"]
    end
    subgraph FIS["Instancias físicas: cambian"]
        P1["instancia P#1<br/>incarnation 1"]
        P2["instancia P#2<br/>incarnation 2"]
    end
    D[("Estado durable de pagos<br/>cobros y tabla de duplicados")]
    C -->|"1. ¿quién ofrece pagos.cobrar@1?"| REG
    REG -->|"2. agente P"| C
    C -->|"3. solicitud(request_id, capacidad)"| P
    P -.->|"4. resuelve el registro (solo él conoce la dirección)"| P1
    P2 -.->|"reemplaza a P#1 tras su caída"| P
    P1 --- D
    P2 --- D
    R1 --- R2
    R1 --- R3
```

Las líneas punteadas son lo que nadie fuera del registro debe conocer: qué instancia física sirve a cada agente lógico. El estado durable pertenece al agente lógico, no a la instancia, y por eso sobrevive al reemplazo.

## 11. Plantilla del Cap. 1 aplicada a P06

| Pregunta | Respuesta |
|---|---|
| Participantes | `ordenes` (delegante), agentes ejecutores (`catalogo`, `inventario`, `pagos`, `envios`, `notificaciones`), réplicas del registro; en las extensiones, la interfaz de usuario |
| Estado local | Registro (agentes, capacidades, leases), tabla de tareas de `ordenes`, tabla de resultados por `request_id` y estado de dominio de cada ejecutor |
| Mensajes | Registro, renovación de lease, búsqueda, solicitud, respuesta, replicación entre réplicas |
| Safety | S1 a S6 |
| Liveness | L1 a L4 |
| Modelo de fallos | Crash-recovery, mensajes perdidos, retrasados o duplicados, particiones; sin bizantinos todavía |
| Modelo de tiempo | Parcialmente síncrono; timeouts como sospecha; TTL de reservas medido por el agente |
| Durabilidad | Identidad, registro replicado, resultados por `request_id`, stock, cobros y guías |
| Reintentos | Misma `request_id`, al mismo agente lógico; seguros por detección de duplicados o por idempotencia de la capacidad |
| Evidencia | Tests deterministas de la sección 8, logs con `request_id`, estado almacenado |