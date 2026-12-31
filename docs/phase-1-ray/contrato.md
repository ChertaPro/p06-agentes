# P06 — Contrato de comportamiento (versión 1.1)

Es la promesa del sistema: qué puede pedir un cliente o un agente, qué puede recibir y qué se garantiza. No menciona tecnología, así que debe seguir siendo válido cuando cambie la implementación. Parte de `p06-problema.md` (v3).

> **Congelado.** Cualquier cambio posterior se anota como una versión nueva, con su motivo.

## 1. Identidad

**Para qué sirve:** poder sustituir un proceso sin que los demás se enteren. Por eso se separa *quién es* un agente de *qué proceso* lo atiende ahora.

| Identificador | Qué es | Al reemplazar |
|---|---|---|
| `agent_id` | el agente lógico, el «puesto»; lo asigna la plataforma | se conserva |
| `instance_id` | el proceso que ocupa el puesto | cambia |
| `incarnation` | cuántas veces se ha ocupado el puesto | aumenta |
| `orden_id` | una compra; lo elige el cliente | se conserva |
| `request_id` | una tarea, con forma `<orden_id>:<paso>` | se conserva en los reintentos |

**Ejemplo:** `pagos` (agente P) cae y arranca otro proceso. Sigue siendo el agente P, con `incarnation` 2. Lo que envíe o registre la 1 se rechaza.

- Un agente lógico tiene como máximo una instancia activa.
- Varios agentes pueden ofrecer lo mismo (`catalogo-1`, `catalogo-2`).
- El código de los agentes no maneja direcciones: la plataforma las resuelve consultando el registro antes de enviar. Una solicitud que llegue a una instancia anterior se rechaza.

## 2. Operaciones

**Para qué sirve:** es la lista de todo lo que se puede pedir.

**Lo que pide el cliente**

| Operación | Qué hace | Respuesta |
|---|---|---|
| `crear_orden(orden_id, sku, cant, destino)` | inicia una compra | `pendiente`, `confirmada` o `rechazada(razón)` |
| `consultar_orden(orden_id)` | pregunta cómo va | estado actual o `no_existe` |

Repetir `crear_orden` con los mismos datos no crea otra compra.

**Lo que un agente pide a la plataforma**

| Operación | Qué hace |
|---|---|
| `registrar(capacidades, agent_id opcional)` | publica lo que sabe hacer; con un `agent_id` existente, lo reemplaza |
| `renovar(agent_id, incarnation)` | avisa de que sigue vivo |
| `dar_de_baja(agent_id, incarnation)` | se retira |
| `buscar(nombre, versión)` | devuelve los agentes que ofrecen esa capacidad |

**Lo que un agente pide a otro**

`solicitar(agent_id, request_id, nombre@versión, datos)`

Devuelve `RESULTADO` o `RECHAZO(razón)`. Si no llega nada, quien llama concluye `DESCONOCIDO`.

## 3. Versiones

**Para qué sirve:** mejorar un agente sin romper a quienes ya lo usan.

Una versión es `MAJOR.MINOR`:
- **MINOR** (1.2 → 1.3): cambio compatible.
- **MAJOR** (1.x → 2.0): cambio incompatible, como pasar un precio de centavos a pesos.

**Ejemplo:** `catalogo-1` publica 1.2 y `catalogo-2` publica 1.3.

| Se pide | Respuesta |
|---|---|
| `catalogo.precio@1` | sirven las dos; se usa 1.3 |
| `catalogo.precio@1.2` | solo `catalogo-1` |
| `catalogo.precio@2` | `VERSION_NO_SOPORTADA` |
| `catalogo.peso@1` | `CAPACIDAD_DESCONOCIDA` |

La respuesta indica qué versión se ejecutó.

## 4. Desenlaces y reintentos

**Para qué sirve:** saber qué hacer después de pedir algo.

```text
¿Llegó respuesta a tiempo?
├── No ─────────────────────> DESCONOCIDO
└── Sí ── ¿Se hizo?
          ├── Sí ───────────> RESULTADO
          └── No ───────────> RECHAZO(razón)
```

| Desenlace | Qué sabes | Qué haces |
|---|---|---|
| `RESULTADO` | se hizo | continuar |
| `RECHAZO` | este intento no cambió nada | según la razón |
| `DESCONOCIDO` | nada: pudo hacerse o no | reintentar con el mismo `request_id` |

**Dos clases de rechazo**
- **Transitorio** (`SIN_INSTANCIA`, `SOBRECARGADO`): «ahora no». Se puede volver a intentar.
- **Definitivo** (como `SIN_STOCK` o `FONDOS_INSUFICIENTES`): insistir no sirve.

Rechazos que puede dar la plataforma: `CAPACIDAD_DESCONOCIDA`, `VERSION_NO_SOPORTADA`, `SIN_INSTANCIA`, `ENTRADA_INVALIDA`, `SOBRECARGADO` y `PLAZO_VENCIDO`.

**Reglas**

1. **Los rechazos transitorios no se guardan** en la tabla de duplicados. Si se guardaran, el reintento recibiría `SOBRECARGADO` para siempre.
2. **Un rechazo de plataforma no borra una duda anterior.** Si el intento 1 quedó `DESCONOCIDO` y el 2 recibe `SIN_INSTANCIA`, la tarea sigue desconocida: el 1 pudo cobrar.
3. **Un `request_id` ya resuelto devuelve la misma respuesta**, marcada como duplicado, sin repetir el efecto.
4. **El mismo ID con otros datos se rechaza** con `REQUEST_ID_REUTILIZADO`. Cobrar 50 y luego 80 con el mismo ID es un error de quien llama.
5. **Tras una duda se reintenta con el mismo agente**, porque él tiene la tabla de duplicados. Cambiar de agente solo es seguro si la capacidad es idempotente, o si no hubo ninguna duda y el último intento fue un rechazo.

## 5. Capacidades (versión 1.0)

**Para qué sirve:** dice qué sabe hacer cada agente. **Idempotente** significa que repetirlo deja el mismo estado que hacerlo una vez.

| Capacidad | Qué hace | ¿Idempotente? | Rechazos |
|---|---|---|---|
| `catalogo.precio(sku)` | da el precio | Sí | `ENTRADA_INVALIDA` |
| `inventario.reservar(sku, cant, orden_id)` | aparta stock | No | `SIN_STOCK`, `ENTRADA_INVALIDA`, `ORDEN_ANULADA` |
| `inventario.confirmar(orden_id)` | hace firme la reserva | Sí, por orden | `RESERVA_EXPIRADA` |
| `inventario.liberar(orden_id)` | devuelve el stock, aunque esté confirmado | Sí, por orden | ninguno |
| `pagos.cobrar(orden_id, monto)` | cobra | No | `FONDOS_INSUFICIENTES`, `ENTRADA_INVALIDA`, `ORDEN_ANULADA` |
| `pagos.reembolsar(orden_id)` | devuelve el dinero | Sí, por orden | ninguno |
| `envios.crear-guia(orden_id, destino)` | crea el envío | Sí, por orden | `ENTRADA_INVALIDA` |
| `notificaciones.enviar(orden_id, texto)` | avisa al cliente | No | `ENTRADA_INVALIDA` |

**Marca de orden anulada**

Un `cobrar` puede retrasarse y llegar **después** del `reembolsar`:

```text
cobrar ──(se retrasa)─────────────────┐
reembolsar ──> nada que devolver      │
               anota «ord-17 anulada» │
                                      └──> ORDEN_ANULADA: no cobra
```

Por eso `reembolsar` y `liberar` tienen éxito aunque no haya nada que deshacer, y marcan la orden. Un `cobrar` o `reservar` posterior de esa orden se rechaza.

## 6. Ciclo de vida

**Para qué sirve:** dice en qué punto está cada cosa. Una **tarea** es una sola llamada; una **orden** es la cadena de tareas de una compra.

### Una tarea

```mermaid
stateDiagram-v2
    [*] --> CREADA
    CREADA --> ENVIADA
    ENVIADA --> COMPLETADA: RESULTADO
    ENVIADA --> RECHAZADA: rechazo definitivo
    ENVIADA --> CREADA: rechazo transitorio sin dudas previas
    ENVIADA --> DESCONOCIDA: sin respuesta o duda sin resolver
    DESCONOCIDA --> ENVIADA: reintento
    DESCONOCIDA --> EXPIRADA: plazo agotado
    CREADA --> EXPIRADA: plazo agotado
    COMPLETADA --> [*]
    RECHAZADA --> [*]
    EXPIRADA --> [*]
```

`EXPIRADA` significa que se dejó de insistir, **no** que no se hizo.

### Una orden

`precio` → `reservar` → `cobrar` → `confirmar` → `crear-guia` → `enviar`

Si un paso falla, se deshace lo anterior con **compensaciones** (`liberar` y `reembolsar`), que son tareas nuevas.

| Qué pasa | Qué hace `ordenes` | La orden queda |
|---|---|---|
| sku desconocido o sin stock | nada que deshacer | `rechazada` |
| `cobrar` rechaza | `liberar` | `rechazada` |
| `confirmar` da `RESERVA_EXPIRADA` | `reembolsar` | `rechazada` |
| `crear-guia` rechaza | `reembolsar` y `liberar` | `rechazada` |
| se agota el plazo antes de pedir la guía | `reembolsar` y `liberar` | `rechazada` |
| `crear-guia` no responde | reintenta hasta saber: una guía no se puede anular | `pendiente` |
| `crear-guia` tiene éxito | envía el aviso | `confirmada` |
| el aviso falla | lo reintenta aparte | `confirmada` |

Una orden pasa a `rechazada` solo cuando sus compensaciones terminaron; hasta entonces está `pendiente`. No hay cancelación.

## 7. Garantías

**Para qué sirve:** son las afirmaciones que tus pruebas deben demostrar. Las **S** (seguridad) dicen que algo malo nunca ocurre; las **L** (vivacidad), que algo bueno acaba ocurriendo.

| # | Garantía | Cómo se prueba |
|---|---|---|
| S1 | Un rechazo implica que ese intento no hizo nada | provocar cada rechazo |
| S2 | Dos agentes lógicos no comparten `agent_id` | registros a la vez |
| S3 | Un `request_id` produce como máximo un efecto | enviar dos veces |
| S4 | Una orden no se cobra dos veces | perder la respuesta de `cobrar` |
| S5 | Una reserva confirmada no caduca | confirmar y esperar |
| S6 | Una orden `rechazada` no deja cobro ni reserva activos | cada compensación y un `cobrar` atrasado |
| L1 | Con un agente vivo y red estable, una solicitud con plazo suficiente termina | flujo normal |
| L2 | Una instancia caída deja de ofrecerse en un tiempo acotado | matar y reemplazar |
| L3 | El registro atiende mientras viva la mayoría de sus réplicas | caída de réplicas, ya sin Ray |
| L4 | Una reserva sin confirmar se libera al vencer su tiempo de vida | plazo corto |

## 8. Lo que no se garantiza

**Para qué sirve:** evita prometer más de lo que se puede defender.

- Que cada mensaje llegue exactamente una vez: se reintenta y se deduplica.
- Un orden entre compras distintas.
- Que `buscar` esté siempre al día: puede devolver un agente que acaba de caer.
- Que una compra termine mientras falte un agente necesario.
- Qué ocurre si `ordenes` cae a mitad de una compra (pregunta abierta).
- Autenticación ni autorización.

## 9. Pendiente para la versión sin Ray

La defensa exige seguir funcionando con **dos fallos a la vez**. Eso pide:
- 5 réplicas del registro, porque con 3 no queda mayoría;
- el estado de cada agente y las tareas de `ordenes` replicados;
- que el estado rechace escrituras de una `incarnation` anterior.

## Cambios

- **1.1:** «solo el registro conoce las direcciones» pasa a «los agentes no manejan direcciones; las resuelve la plataforma». Motivo: la solicitud va directa al agente y no pasa por el registro, que así no se vuelve un cuello de botella.