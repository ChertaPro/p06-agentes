# REPORT - Warm-up (m00-tooling)

Estudiante: Ramón Cherta González (C-411) · Fecha: 2026-12-10 · Commit del laboratorio: `0c9c6dd`

---

## 1. Entorno y herramientas disponibles

| Elemento | Detalle |
|---|---|
| Sistema | Linux (Ubuntu) |
| Python | 3.12 (visible en el traceback del paso 7: `/usr/lib/python3.12/...`) |
| Herramientas usadas | `git`, `python3`, `pgrep`, `ss`, `curl`, `tcpdump`, `scripts/run_tests.py` |
| Herramientas no usadas | `tc netem` (paso 8 opcional, no realizado) |
| Privilegios | solo `sudo` para `tcpdump`; el resto del laboratorio sin root |
| Estado de Git al empezar | `git status --short` sin salida (árbol limpio); `git rev-parse --short HEAD` = `0c9c6dd` |


## 2. Topología lógica y dominio de fallo físico

Tres nodos lógicos, cada uno un proceso Python independiente, y un cliente (`client.py` o `curl`) que les habla por HTTP sobre TCP en loopback:

```text
client.py / curl
   │   HTTP/1.0 sobre TCP, 127.0.0.1
   ├──> :8101   nodo "a"   PID 7547
   ├──> :8102   nodo "b"   PID 7761
   └──> :8103   nodo "c"   PID 8057   
```

| ID lógico (`--node-id`) | PID | Endpoint |
|---|---|---|
| a | 7547 | 127.0.0.1:8101 |
| b | 7761 | 127.0.0.1:8102 |
| c | 8057 | 127.0.0.1:8103 |

**Dominio de fallo físico compartido.** Los tres procesos comparten la misma laptop: kernel, disco, energía, reloj y la interfaz de loopback. Un apagón o un fallo del kernel los mataría a los tres a la vez; lo que sí puedo estudiar aquí son los fallos independientes de proceso.

## 3. Baseline: predicción y evidencia

**Predicción.** Con tres nodos arrancados, `pgrep` debe mostrar tres procesos y `ss` tres sockets en escucha (8101, 8102, 8103). Una request a B con valor 21 debe devolver 42, y una request equivalente con `curl` debe devolver el doble del valor.

**Evidencia (procesos y sockets):**

```text
pgrep -af 'src/node.py'
7547 python3 src/node.py --node-id a --port 8101
7761 python3 src/node.py --node-id b --port 8102
8057 python3 src/node.py --node-id c --port 8103

ss -lntp | grep -E '8101|8102|8103'
LISTEN 0      5          127.0.0.1:8103       0.0.0.0:*    users:(("python3",pid=8057,fd=3))
LISTEN 0      5          127.0.0.1:8102       0.0.0.0:*    users:(("python3",pid=7761,fd=3))
LISTEN 0      5          127.0.0.1:8101       0.0.0.0:*    users:(("python3",pid=7547,fd=3))
```

**Evidencia (requests):**

```text
python3 src/client.py --port 8102 --value 21 --request-id m00-r1
{"node_id": "b", "request_id": "m00-r1", "result": 42, "value": 21}

curl -s 'http://127.0.0.1:8102/work?value=7' -H 'X-Request-ID: m00-curl-1'
{"node_id": "b", "request_id": "m00-curl-1", "result": 14, "value": 7}
```

**Explicación.** Los PIDs de `pgrep` coinciden con los de `ss` (7547, 7761, 8057): cada proceso posee exactamente un socket en escucha y no hay procesos viejos ocupando esos puertos. Que `ss` muestre un socket en escucha prueba que cada proceso hizo `bind` a su endpoint; que las requests devuelvan el resultado correcto prueba además que el handler responde. Son dos evidencias de capas distintas.

**curl como segunda sonda.** `curl` crea la request sin usar mi cliente. Como el resultado es el mismo en ambos casos, la respuesta correcta no depende de la lógica de `client.py`, y el `X-Request-ID` que mando en el header es el que el nodo devuelve en el cuerpo (`m00-curl-1`).

Latencia de referencia: en la captura del paso 7 de este reporte, la respuesta empieza a llegar unos 3,3 ms después de enviarse la request, con el nodo sin delay.

## 4. Una request correlacionada

Request trazada: `m00-r1` (cliente `client.py`, `--value 21`).

| Eslabón | Evidencia | Estado |
|---|---|---|
| Cliente | `python3 src/client.py --port 8102 --value 21 --request-id m00-r1` | listo |
| Endpoint de red | `127.0.0.1:8102`, el único socket en escucha en ese puerto | listo (`ss`) |
| Proceso / nodo | PID 7761, `--node-id b` | listo (`pgrep` y `ss`) |
| Evento en el servidor | {"event": "request_started", "node_id": "b", "request_id": "m00-r1", "value": 21}   {"event": "request_finished", "node_id": "b", "request_id": "m00-r1", "result": 42, "value": 21} | listo |
| Respuesta | `{"node_id": "b", "request_id": "m00-r1", "result": 42, "value": 21}` | listo |

Los eventos no llevan timestamp, así que el orden se explica por el `request_id` compartido y no por la hora.

## 5. Matar un nodo: predicción, evidencia y explicación

**Predicción.** Tras terminar el proceso de B, `pgrep` mostrará 2 procesos y `ss` solo los puertos 8101 y 8103. Una request a 8102 fallará de inmediato con `Connection refused` (no con un timeout), porque ya no hay listener, y el cliente saldrá con código 2. A y el nodo de 8103 seguirán funcionando.

**Procedimiento.** Terminé el proceso de B (PID 7761).



**Evidencia:**

```text
kill 7761

pgrep -af 'src/node.py'
7547 python3 src/node.py --node-id a --port 8101
8057 python3 src/node.py --node-id b --port 8103

ss -lntp | grep -E '8101|8102|8103'
LISTEN 0      5          127.0.0.1:8103       0.0.0.0:*    users:(("python3",pid=8057,fd=3))
LISTEN 0      5          127.0.0.1:8101       0.0.0.0:*    users:(("python3",pid=7547,fd=3))

python3 src/client.py --port 8102 --value 5 --request-id m00-dead
{"error": "request failed: <urlopen error [Errno 111] Connection refused>", "ok": false}

echo $?
2
```

**Explicación.**

- **Por qué la caída de B no implica la de A ni la del nodo de 8103.** Son procesos separados, con PID, memoria y sockets propios, y este servicio no tiene dependencias entre nodos. La evidencia es directa: después de la caída, `pgrep` y `ss` siguen mostrando 7547 (:8101) y 8057 (:8103) vivos y en escucha, y el PID 7761 ya no aparece en ninguna de las dos salidas.
- **Qué muestra el error.** `Connection refused` (errno 111) significa que el sistema destino rechazó la conexión porque no hay ningún proceso escuchando en 8102 en ese instante. Es un resultado distinto de un timeout: aquí algo respondió de forma explícita en vez de haber silencio.
- **Qué no prueba por sí solo.** Un `Connection refused` no dice por qué no hay listener (que el proceso muriera, que nunca arrancara o que otro cierre el puerto). Lo que cierra la explicación es la combinación con `pgrep` y `ss` antes y después: B existía con PID 7761 y escuchaba en 8102, y luego dejó de existir.
- **Dominio de fallo compartido.** Los tres procesos viven en la misma laptop. Que B pudiera caer sin afectar a los demás vale para fallos a nivel de proceso; un fallo de la máquina los habría matado a todos a la vez.

## 6. Nodo lento y timeout: predicción, evidencia y explicación

**Predicción.** Con B reiniciado con `--delay-ms 700`, la request con timeout de 1500 ms devuelve 16 tras unos 700 ms. La de 200 ms falla localmente con un timeout (código 2), pero B igualmente registra `request_started` y `request_finished` para ella. Además es posible un `BrokenPipeError` en la terminal de B, porque intenta escribir la respuesta a un cliente que ya cerró la conexión.

**Evidencia (clientes):**

```text
python3 src/client.py --port 8102 --value 8 --request-id m00-slow --timeout-ms 1500
{"node_id": "b", "request_id": "m00-slow", "result": 16, "value": 8}

python3 src/client.py --port 8102 --value 8 --request-id m00-timeout --timeout-ms 200
{"error": "request failed: timed out", "ok": false}
```

**Evidencia (terminal de B):**

```text
python3 src/node.py --node-id b --port 8102 --delay-ms 700
{"delay_ms": 700, "event": "listening", "node_id": "b", "port": 8102}
{"event": "request_started", "node_id": "b", "request_id": "m00-slow", "value": 8}
{"event": "request_finished", "node_id": "b", "request_id": "m00-slow", "result": 16, "value": 8}
{"event": "request_started", "node_id": "b", "request_id": "m00-timeout", "value": 8}
{"event": "request_finished", "node_id": "b", "request_id": "m00-timeout", "result": 16, "value": 8}
----------------------------------------
Exception occurred during processing of request from ('127.0.0.1', 55858)
Traceback (most recent call last):
  ...
  File ".../src/node.py", line 86, in do_GET
    self._json(
  File ".../src/node.py", line 51, in _json
    self.wfile.write(body)
  File "/usr/lib/python3.12/socketserver.py", line 840, in write
    self._sock.sendall(b)
BrokenPipeError: [Errno 32] Broken pipe
----------------------------------------
```

(Se omiten con `...` los marcos intermedios del traceback del módulo estándar.)

> **TODO:** añadir la duración de cada cliente medida con `time python3 src/client.py ...` (esperable: del orden de 0,7 s para `m00-slow` y de 0,2 s para `m00-timeout`). Los eventos no llevan timestamp, así que sin `time` no tengo evidencia numérica de esos tiempos y no los afirmo.

**Explicación.**

- **Lo que ocurrió.** Con `--timeout-ms 200` el cliente se rindió a los 200 ms y devolvió `timed out`. B, en cambio, nunca dejó de funcionar: recibió la request (`request_started`), la completó tras su pausa de 700 ms con el resultado 16 (`request_finished`) y solo falló al escribir la respuesta, con `BrokenPipeError`, porque el cliente ya había cerrado su lado de la conexión.
- **Qué prueba el timeout.** Prueba que el cliente esperó 200 ms sin recibir respuesta y decidió abandonar. Es una decisión local, no un diagnóstico del servidor.
- **Qué no prueba.** No prueba que B estuviera caído (estaba vivo y en escucha), ni que no recibiera la request (la registró) ni que la operación no se ejecutara (se ejecutó). El efecto ocurrió aunque el cliente informó un fallo.
- **Lento vs caído.** Es la diferencia observable entre este paso y el 5: aquí hay proceso, socket en escucha, eventos de la request y un error de escritura al cerrarse la conexión; allí había `Connection refused` y ningún proceso. Un timeout por sí solo no distingue ambos casos.
- **Consecuencia para sistemas reales.** Si el cliente reintentara tras el timeout, la operación se ejecutaría dos veces en B. En este servicio de juguete `/work` es una función pura y no pasa nada, pero con una operación con efectos habría que diseñar para duplicados.

## 7. Evidencia de paquetes o de red

Captura en `lo` con `sudo tcpdump -i lo -nn tcp port 8102` durante una sola request. Capturé en loopback porque el cliente y el servidor están en la misma máquina; en la interfaz física no habría visto nada.

Resumen de los 13 paquetes capturados (cliente `127.0.0.1:35748`, servidor `127.0.0.1:8102`):

| # | Hora (11:31:54) | Dirección | Flags | Datos (bytes) | Qué es |
|---|---|---|---|---|---|
| 1 | .021371 | cliente → servidor | `S` | 0 | pide abrir la conexión |
| 2 | .021443 | servidor → cliente | `S.` | 0 | el servidor acepta |
| 3 | .021524 | cliente → servidor | `.` | 0 | el cliente confirma |
| 4 | .021747 | cliente → servidor | `P.` | 115 | la request HTTP |
| 5 | .021777 | servidor → cliente | `.` | 0 | ACK de la request |
| 6 | .025043 | servidor → cliente | `P.` | 144 | cabeceras de la respuesta |
| 7 | .025226 | cliente → servidor | `.` | 0 | ACK |
| 8 | .025385 | servidor → cliente | `P.` | 70 | cuerpo JSON de la respuesta |
| 9 | .025431 | cliente → servidor | `.` | 0 | ACK |
| 10 | .025778 | servidor → cliente | `F.` | 0 | el servidor cierra primero |
| 11 | .025788 | cliente → servidor | `F.` | 0 | el cliente cierra |
| 12 | .025851 | servidor → cliente | `.` | 0 | ACK del cierre |
| 13 | .025899 | cliente → servidor | `.` | 0 | ACK final |


Qué muestra la captura:

- Un handshake completo (paquetes 1 a 3), una request y una respuesta, y un cierre ordenado, entre el puerto efímero 35748 del cliente y el 8102 del servidor.
- La respuesta llega en dos segmentos (144 y 70 bytes): primero las cabeceras y luego el cuerpo. Es coherente con el código del nodo, que envía las cabeceras con `end_headers()` y después escribe el cuerpo en una llamada aparte.
- El servidor cierra primero (paquete 10), como corresponde a HTTP/1.0: una conexión por request.
- Entre el envío de la request (paquete 4) y el primer byte de la respuesta (paquete 6) pasan unos 3,3 ms con el nodo sin delay.

La request capturada fue la de `curl` del paso 4 (`m00-curl-1`): el cuerpo de 70 bytes coincide con el JSON de esa respuesta (el de `m00-r1` mediría 67) y los 115 bytes de la request son los de una petición `curl`.

**Limitaciones.** La captura prueba que ese tráfico cruzó `lo` entre esos puertos y con esa secuencia TCP. No prueba que el resultado de aplicación sea correcto (eso lo prueban la respuesta de `curl` y los eventos), y el resumen de `tcpdump` no muestra el payload, así que no confirma por sí misma qué `X-Request-ID` viajó. `tcpdump` también reportó `26 packets received by filter` frente a 13 capturados; no uso ese contador como evidencia.

## 8. Test propio (`tests/student/`)

Tests oficiales (`python3 scripts/run_tests.py`):

```text
Running 7 transparent local test(s).
test_health_shape ... ok
test_malformed_request_returns_400 ... ok
test_work_result_and_request_id_propagation ... ok
test_configuration_validation ... ok
test_request_id_is_required_and_normalized ... ok
test_structured_event_fields ... ok
test_work_value_parsing ... ok
Ran 7 tests in 1.682s
OK
```

(Los IDs completos incluyen el módulo `assignment_test_test_workbench_service_<hash>`; los acorto aquí.) Con `--case malformed` el runner ejecutó solo `test_malformed_request_returns_400` y pasó.

**Test propio:**

> **TODO (requisito de entrega):** escribir al menos un caso en `tests/student/test_student_cases.py`, ejecutarlo con `python3 scripts/run_tests.py` y pegar aquí su nombre, qué comportamiento comprueba y la salida. La evidencia actual solo muestra los 7 tests oficiales (`Running 7 ...`); con el mío tendría que decir `Running 8 ...`.

## 9. Uso de IA

Usé Claude (Anthropic) como asistente durante el laboratorio. Qué hizo y qué no:

- Me explicó la lección, la práctica guiada y el código base (`protocol.py`, `node.py`, `client.py` y el runner de tests).
- Preparó la estructura de este reporte a partir de la evidencia que le pasé. Claude no ejecutó ningún comando: todas las salidas citadas (`pgrep`, `ss`, clientes, `curl`, `tcpdump`, tests, eventos y traceback) salen de mi máquina.

## 10. Qué puedo demostrar antes de decir "el sistema distribuido está roto"

Con las herramientas de este laboratorio puedo separar, con evidencia independiente de cada capa:

- **Si el proceso existe:** `pgrep` y `ss` (el PID 7761 existía y luego desapareció).
- **Si hay un endpoint en escucha:** `ss -lntp` (un socket en escucha solo prueba el `bind`, no que el handler responda).
- **Si la aplicación responde:** el cliente propio y `curl`, dos sondas independientes (el mismo resultado desde ambas).
- **Por dónde pasó una request:** el `request_id` en los eventos del servidor (sin depender de relojes) y la captura en `lo` para la capa de red.
- **Lento vs caído:** `Connection refused` con proceso ausente frente a `timed out` con proceso vivo, request registrada y operación completada.

Y lo que no puedo afirmar con esto: la verdad remota a partir de un solo síntoma. Un timeout es una decisión local del cliente; no dice si el servidor cayó, si la request llegó ni si la operación se ejecutó. Antes de decir que algo está roto, tengo que mostrar al menos dos evidencias independientes de capas distintas y descartar las explicaciones alternativas.

## 11. Revisión de mi predicción inicial

Al principio predije que el proceso "falló solo, no recibió la respuesta o el SO lo mató" y que, sin energía, "todos los procesos se terminan". Ahora lo explico distinto:

- "No recibió la respuesta" es lo que **observa un par** (un timeout o un error), no la causa de un fallo. El paso 6 lo muestra: el cliente vio `timed out` aunque el servidor estaba sano y terminó la operación.
- Lo que falla de forma independiente es el **nodo lógico**: al matar B, A y el nodo de 8103 siguieron vivos (paso 5). El apagón es un fallo de causa común del dominio físico compartido.
- Lo que cambió mi explicación fue la jerarquía de evidencia: cada observación (`pgrep`, `ss`, `curl`, eventos, `tcpdump`) responde una pregunta distinta y ninguna basta sola.
