# P06 - Transparencias y falacias aplicadas (semana 1)

> **Estado: v2 (dominio de pedidos).** Revísalo y ajusta con tus palabras lo que no coincida. Va junto a `p06-problema.md`.

## 1. Transparencias: qué oculta y qué expone P06

La lección las trata como objetivos de diseño, no como propiedades gratuitas. Migración y reubicación van juntas, como en tus notas.

| Transparencia | ¿P06 la oculta? | Por qué |
|---|---|---|
| Acceso | Sí | Las capacidades tienen un contrato uniforme (nombre, versión, entrada, salida); `ordenes` no necesita saber cómo está implementado `pagos` |
| Ubicación | Sí | El flujo nombra una capacidad (`pagos.cobrar@1`), nunca `host:puerto`; solo el registro conoce la dirección. Es el corazón del requisito de no depender de direcciones fijas |
| Migración / reubicación | Sí | Una instancia de `pagos` puede cambiar de dirección o ser reemplazada (nueva `incarnation`) sin que cambie el flujo; el estado durable pertenece al agente lógico |
| Replicación | En parte | `catalogo-1` y `catalogo-2` ofrecen lo mismo y el cliente no elige cuál. Se expone para capacidades con estado: `pagos.cobrar` pertenece a un agente concreto y su tabla de duplicados con él, por eso el reintento va al mismo agente lógico |
| Fallos | **No del todo** | Se enmascaran algunos (reemplazo de instancia, reintento con la misma `request_id`), pero se expone el DESCONOCIDO y los rechazos son explícitos. Ocultar un timeout de `pagos.cobrar` como si fuera un rechazo violaría S1 y podría cobrar dos veces (S4) |
| Concurrencia | En parte | Para `catalogo.precio` el orden no importa. Para `inventario.reservar` dos órdenes sobre el mismo stock exigen serializar o definir el orden, y esa semántica se expone (`SIN_STOCK`) |

**Extensiones:**
- **Agente con modelo de lenguaje:** `notificaciones.redactar` no es determinista; la transparencia de replicación no se sostiene, porque dos agentes que ofrezcan `redactar` pueden devolver textos distintos. Por eso el resultado queda fijado por la `request_id` en la tabla durable.
- **Máquinas reales distintas:** la transparencia de ubicación pasa de ser un requisito de diseño a algo que se puede comprobar de verdad.

**Resumen:** P06 oculta dónde está el agente y quién lo sirve, y expone que una solicitud puede terminar sin que el cliente sepa qué pasó.

## 2. Tres falacias convertidas en experimentos

| Suposición falsa | Síntoma en P06 | Experimento que la falsifica |
|---|---|---|
| **"La red es fiable"** | La solicitud o su respuesta se pierden: `ordenes` ve DESCONOCIDO en `pagos.cobrar` aunque el cobro se hizo. Un reintento ciego cobra dos veces (viola S4) | Como la finalización ambigua del lab: un `pagos` que aplica el cobro y descarta la respuesta; enviar dos veces la misma `request_id` (`ord-17:cobrar`) y contar cuántos cobros hay |
| **"La topología no cambia"** | Un cliente con una dirección guardada manda la solicitud a una instancia ya reemplazada y falla o habla con la incarnation equivocada | Ejecutar F1, reemplazar `catalogo-1` por otra instancia con otra dirección y repetir F1: debe seguir funcionando sin tocar a `ordenes` |
| **"La latencia es despreciable"** | Un `pagos` vivo pero lento pierde su lease y el registro lo da por caído: pueden quedar dos instancias activas de la misma identidad (viola I2). También, un flujo lento deja caducar la reserva de `inventario` (F4) | Retrasar las respuestas de una instancia por encima del TTL del lease y comprobar qué ve el registro y quién atiende; retrasar `cobrar` por encima del TTL de la reserva y comprobar que se activa F4 (como el lab: lento no es fallido) |