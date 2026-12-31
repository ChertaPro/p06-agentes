# P06 — Mapa de dependencias de middleware (Fase 1)

**Middleware dependency map:** para cada cosa que tu sistema distribuido necesita, quién la resuelve hoy y qué tendrás que responder cuando quites Ray. Corresponde al contrato 1.1.

- **Requisito:** lo que necesita tu aplicación, dicho sin nombrar Ray.
- **Supone:** lo que debe ser cierto para que funcione.
- **Si falla:** qué pasa cuando la suposición deja de cumplirse.

## 1. Resumen

| # | Requisito | Quién lo resuelve | Pregunta para la versión sin Ray |
|---|---|---|---|
| 1 | Un proceso por agente | Ray | ¿Quién arranca y vigila cada proceso? |
| 2 | Decidir dónde corre cada uno | Ray | ¿Colocación fija o dinámica? |
| 3 | Encontrar el proceso de una instancia | Ray y yo | ¿Qué direcciones guardo? |
| 4 | Llevar solicitudes y respuestas | Ray | ¿Qué protocolo y qué mensajes? |
| 5 | Esperar con un plazo | Ray y yo | ¿Cómo aplico deadlines? |
| 6 | Atender de a una solicitud | Ray | ¿Qué locks o transacciones necesito? |
| 7 | Rechazar por sobrecarga | Ray y yo | ¿Cuánta cola admito? |
| 8 | Identidad estable | yo | ¿Cómo asigno IDs únicos entre réplicas? |
| 9 | Buscar por capacidad y versión | yo | ¿Cómo propago los cambios? |
| 10 | Saber quién está vivo | yo | ¿Heartbeats, gossip o ambos? |
| 11 | Enterarme de una caída | Ray y yo | ¿Cómo la detecto sin estar llamando? |
| 12 | Recuperar el registro | Ray y yo | ¿Cómo lo replico? |
| 13 | Sustituir un agente | yo | ¿Quién decide y ejecuta el reemplazo? |
| 14 | Reintentar | yo | ¿Cuántas veces y con qué espera? |
| 15 | Deshacer una compra a medias | yo | ¿Quién retoma si cae `ordenes`? |
| 16 | Caducar reservas | yo | ¿Con qué reloj? |
| 17 | No repetir efectos | yo | ¿Cómo replico la tabla de duplicados? |
| 18 | Conservar el estado | yo | ¿Y si se pierde el nodo? |
| 19 | Bloquear instancias viejas | yo | ¿Cómo lo garantizo entre réplicas? |
| 20 | Distinguir rechazo de fallo | yo | ¿Cómo lo codifico en los mensajes? |
| 21 | Observar lo que pasó | Ray y yo | ¿Qué logs, métricas e IDs emito? |

## 2. Procesos y comunicación

**1. Un proceso por agente.** Cada agente es un actor.
Supone: una máquina y el driver vivo. Si falla: al morir el driver, los actores mueren con él.

**2. Dónde corre.** El planificador de Ray coloca cada actor según los recursos declarados.
Supone: hay capacidad. Si falla: el actor queda esperando y no atiende.

**3. Encontrar el proceso.** Ray permite actores con nombre (`pagos#2`); tu registro dice cuál es la instancia vigente.
Supone: el registro está al día. Si falla: llamas a una instancia vieja o muerta.

**4. Solicitudes y respuestas.** Llamar a un método envía los datos; Ray serializa y transporta.
Supone: datos pequeños y serializables. Si falla: error al enviar, o llamadas lentas.

**5. Esperar con plazo.** Ray da un `ObjectRef`; tú usas `ray.get(ref, timeout=...)`.
Supone: el plazo es razonable. Si falla: das por `DESCONOCIDO` algo que solo iba lento.
**El timeout no cancela la llamada:** el efecto puede ocurrir después.

**6. De a una solicitud.** Un actor normal ejecuta un método a la vez. El registro se apoya en esto para no repetir IDs.
Supone: un solo actor y sin concurrencia activada. Si falla: dos registros simultáneos podrían pisarse.

**7. Sobrecarga.** Con `max_pending_calls`, Ray lanza `PendingCallsLimitExceeded` y tu código lo traduce a `SOBRECARGADO`.
Supone: el límite se cuenta por handle, o sea por quien llama. Si falla: varios llamantes pueden acumular más cola de la prevista.

## 3. Identidad y descubrimiento

**8. Identidad estable.** El registro asigna `agent_id` y aumenta la `incarnation`.
Supone: un solo registro. Si falla: dos registros podrían dar el mismo ID.

**9. Capacidad y versión.** `registrar` y `buscar` son código tuyo.
Supone: las entradas son recientes. Si falla: ofreces un agente que ya no está.

**10. Quién está vivo.** Cada agente renueva un lease; si vence, deja de ofrecerse.
Supone: el plazo supera las pausas normales. Si falla: das por muerto a un agente lento.

## 4. Fallos y reintentos

**11. Caídas.** Ray detecta que el proceso murió; quien llama recibe `ActorDiedError` o `ActorUnavailableError`, y tu plataforma lo convierte en `DESCONOCIDO`.
Supone: haces la llamada. Si falla: sin llamadas, solo el lease revela la caída.

**12. Recuperar el registro.** Ray lo reinicia (`max_restarts`); tu código recarga `registro.db`.
Supone: el archivo existe y está completo. Si falla: se pierden identidades.

**13. Sustituir un agente.** Tu código crea el actor nuevo y lo registra con el mismo `agent_id`. Ray solo crea el proceso.
Supone: alguien nota la caída. Si falla: la capacidad queda sin instancia.

**14. Reintentar.** `ordenes` repite con el mismo `request_id`, con `max_task_retries=0` para que Ray no lo haga solo.
Supone: el receptor deduplica. Si falla: efecto duplicado.

**15. Compensar.** `liberar`, `reembolsar` y la marca `ORDEN_ANULADA`.
Supone: `ordenes` conserva sus tareas. Si falla: quedan cobros o reservas sueltos.

**16. Caducar reservas.** `inventario` compara la hora de la reserva con su plazo.
Supone: el reloj de la máquina avanza bien. Si falla: caduca antes o después de tiempo.

## 5. Estado y efectos

**17. No repetir efectos.** El efecto y el `request_id` se guardan en una transacción SQLite.
Supone: el efecto vive en esa misma base. Si falla: con un pago externo, la transacción no basta.

**18. Conservar el estado.** Un archivo por agente lógico.
Supone: el disco sobrevive. Si falla: se pierden cobros, stock y duplicados.

**19. Instancias viejas.** La instancia nueva anota su `incarnation` en la base; cada transacción la comprueba.
Supone: todas escriben en la misma base. Si falla: una instancia vieja podría escribir.

## 6. Resultados y observación

**20. Rechazo frente a fallo.** Un rechazo se devuelve como **valor** (`RECHAZO` y razón). Una excepción o un timeout es `DESCONOCIDO`.
Supone: el agente rechaza antes de cambiar nada. Si falla: un «rechazo» con efecto rompe S1.

**21. Observar.** Ray da logs, State API y dashboard. Tu código anota `request_id`, `agent_id`, `incarnation` y resultado.
Supone: ambos se pueden relacionar. Si falla: no puedes demostrar qué instancia hizo qué.

## 7. Dependencias de Ray que no se ven en tu código

- **Nodo principal:** Ray guarda ahí los metadatos del clúster; es un punto único de fallo.
- **Orden de llamadas:** un actor normal suele atender en orden las llamadas de un mismo emisor. **No te apoyes en eso:** un reintento o un reemplazo lo rompe.
- **De Ray no usas:** tasks, reconstrucción por linaje, `ray.put`, recursos propios ni cancelación.

## 8. Lo más delicado al quitar Ray

1. **Comunicación:** protocolo, mensajes, direcciones y deadlines (4 y 5).
2. **Procesos:** arrancar, detectar y sustituir (1, 11 y 13).
3. **Dos fallos a la vez:** replicar el registro y el estado (8, 12, 17 y 18).