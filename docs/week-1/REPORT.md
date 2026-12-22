# REPORT - Semana 1 (m01-distributed-systems: Thinking in Distributed Systems)

Estudiante: Ramón Cherta González (C-411) · Fecha: 2026-12-21 · Commit del laboratorio: 489d88f

## 1. Entorno y herramientas disponibles

- Intérprete: Python 3.12.3 en Ubuntu.
- Código usado: `client.py`, `service.py` y `model.py` del starter, sin envoltorios propios.
- Herramientas del sistema: `time` (duración del cliente), `pgrep`, `ss`, `kill`, `grep`, `tee` y la función `stamp` (antepone la hora a cada línea del servidor). No se usó captura de paquetes.
- El PID y el tiempo del cliente se miden desde el shell: `time bash -c 'echo "client_pid=$$"; exec python3 client.py ...'` (el `exec` sustituye el shell por el cliente, así que `$$` es el PID del cliente). El tiempo es el de pared del proceso entero e incluye el arranque de Python.
- Los 6 tests públicos pasan antes de empezar: línea base de que el starter funciona.

```text
git status --short
 M ../../chapter-1-notes.md
?? ../
?? ../../../../ML/transfermovil.zip

python3 --version
Python 3.12.3

ls starter/src starter/tests/official starter/tests/student 2>/dev/null
starter/src:
client.py  model.py  __pycache__  service.py  stamp.sh

starter/tests/official:
__pycache__  README.md  test_local_remote.py

starter/tests/student:
README.md
```

```text
...
```
```text
Ran 6 tests in 1.557s

OK
```

## 2. Topología lógica y dominio de fallo físico

| Componente | Qué es | Dominio de fallo |
|---|---|---|
| Cliente | `client.py`, un proceso por solicitud | Propio: puede terminar sin afectar al servidor |
| Servidor | `service.py`, un proceso con un hilo por solicitud, escuchando en `127.0.0.1:8201` | Propio: se puede detener con `kill` mientras el cliente sigue |
| Estado durable | `effects.log` (solo lo escribe la operación `effect`) | El del disco de esta máquina |
| Red | Loopback | La misma máquina |

Cliente y servidor son procesos independientes (su caída es independiente), pero comparten máquina, kernel y disco: una caída de la máquina se llevaría a todos. Además, el loopback casi no pierde ni retrasa paquetes, así que el fallo parcial de este lab se produce a nivel de proceso (matar el servidor) y con los modos del starter (retraso, respuesta descartada), no con fallos de red reales.

## 3. Línea base: predicción y evidencia

**Costo fijo del cliente (`c`).** Como el tiempo del cliente es el de pared del proceso, incluye arrancar el intérprete, los imports y la conexión. El Experimento E (conexión rechazada, sin trabajo del servidor) mide ese mínimo; en los demás se lee `tiempo_real = c + espera`. En mi máquina, `c` = 0,528 s (E). Con un `c` tan grande y una sola muestra por experimento, diferencias de decenas de milisegundos entre experimentos no son interpretables; sí lo son las esperas de cientos de milisegundos (200, 300 y 700 ms).

### A. Local

- **Predicción:** cada llamada tarda decenas de ns a unos 100 ns; todo ocurre en un solo PID y no se cruza serialización ni red.
- **Evidencia:**

```bash
pid=29781 calls=1000000 total_ms=437.8 per_call_ns=438
```

- **Resultado frente a predicción:** 438 ns por llamada, por encima de lo previsto (decenas de ns a ~100 ns); en una corrida anterior había salido 126 ns, así que el valor exacto varía entre corridas de la misma máquina. El orden de magnitud (cientos de ns) se mantiene. Un solo PID (29781).
- **Explicación:** no se cruza ninguna frontera (sin serialización, red, otro proceso ni otro reloj). Llamador y función comparten PID y dominio de fallo.
- **Qué no prueba:** que una llamada local sea "más fiable" en general; solo que aquí nada puede fallar de forma independiente entre llamador y operación.

### B. Remoto

- **Predicción:** `result: 42` y código de salida 0, dos PID distintos y, en el log del servidor, un `received` y un `finished` con el mismo `request_id` separados por pocos milisegundos; `tiempo_real` poco por encima de `c`.
- **Evidencia:**

```bash
pgrep -af "service.py --port 8201"

30736 python3 service.py --port 8201 --effect-file effects.log

ss -ltnp
LISTEN 0      5          127.0.0.1:8201       0.0.0.0:*    users:(("python3",pid=30736,fd=3))

time bash -c 'echo "client_pid=$$"; exec python3 client.py --port 8201 --request-id b-1 --timeout-ms 1500'
client_pid=31323
{"request_id": "b-1", "result": 42, "value": 21}
tiempo_real=0,598s
exit=0

# server-B.log
00:53:23.832 {"event": "listening", "port": 8201}
00:54:33.991 {"event": "received", "operation": "work", "request_id": "b-1"}
00:54:34.002 {"event": "finished", "operation": "work", "request_id": "b-1", "result": 42}
```

- **Resultado frente a predicción:** se cumplió: `result: 42`, exit 0, PID de cliente 31323 y de servidor 30736, `received` y `finished` de `b-1` con 11 ms de diferencia y `tiempo_real` 0,598 s, 70 ms por encima de `c`.
- **Explicación:** frente a la llamada local aparecen dos procesos, un endpoint, un protocolo con serialización, un identificador de solicitud, un timeout y un servidor con ciclo de vida propio. Entre `received` y `finished` pasan 11 ms, pero `tiempo_real` es 0,598 s: casi todo es el costo fijo `c` del cliente, no del handler. Esos 11 ms son en buena parte el costo de `stamp`, que lanza un proceso `date` por línea (en el traceback de D las líneas salen separadas unos 10 ms), así que el handler real es mucho menor. Los 70 ms de B sobre `c` no se pueden atribuir a la red, al handler ni al ruido del arranque con una sola muestra.
- **Qué no prueba:** que el servidor esté "sano" en general; solo que respondió bien a esta solicitud en ese instante. `ss` prueba el `bind` y el `listen`, no que el handler funcione.

## 4. Una request correlacionada (B, `b-1`)

| Capa | Evidencia |
|---|---|
| Cliente | `client_pid=31323`; `request_id` `b-1`; timeout 1500 ms; exit 0; `tiempo_real=0,598s` |
| Endpoint | `127.0.0.1:8201` (de `ss`: `LISTEN 0 5 127.0.0.1:8201`, PID 30736) |
| Servidor, recepción | `received` `b-1` (`work`) a las 00:54:33.991 |
| Servidor, fin | `finished` `b-1`, `result: 42`, a las 00:54:34.002 |
| Respuesta | `{"request_id": "b-1", "result": 42, "value": 21}` |

El identificador `b-1` aparece en el cliente, en el servidor y en la respuesta, y es lo que permite casar las tres capas.

## 5. C: servidor lento, timeout suficiente

- **Predicción:** con 700 ms de retraso y timeout de 1500 ms la solicitud completa con `42`; `finished` ocurre unos 700 ms después de `received`, y `tiempo_real` ≈ `c + 700 ms`, claramente por debajo de `c + 1500 ms`.
- **Evidencia:**

```bash
python3 client.py --port 8201 --request-id c-1 --timeout-ms 1500
{"request_id": "c-1", "result": 42, "value": 21}
tiempo_real=1,241s
exit=0

# server-C.log
00:58:27.291 {"event": "listening", "port": 8201}
00:58:39.248 {"event": "received", "operation": "work", "request_id": "c-1"}
00:58:39.948 {"event": "finished", "operation": "work", "request_id": "c-1", "result": 42}
```

- **Resultado frente a predicción:** se cumplió: `result: 42`, exit 0, `finished` 700 ms después de `received` (00:58:39.248 → 00:58:39.948) y `tiempo_real` 1,241 s = `c` + 0,713 s.
- **Explicación:** `finished − received` fue de 700 ms (el retraso configurado) y `tiempo_real(C) − tiempo_real(E)` de 0,713 s; el resto es `c`. El servidor respondió bien; solo cambió el tiempo. Un cliente con un timeout de 500 ms habría tomado la misma ejecución como un fallo.
- **Qué no prueba:** que el servidor responda siempre en ese tiempo; es una sola muestra.

## 6. D: servidor lento, timeout pequeño

- **Predicción:** el cliente falla por `timed out` y exit 2; `tiempo_real` ≈ `c + 200 ms`. El servidor recibe la solicitud y la ejecuta hasta el final (~700 ms después); aparece un `BrokenPipeError` al intentar escribir la respuesta.
- **Evidencia:**

```bash
python3 client.py --port 8201 --request-id d-1 --timeout-ms 200
{"error": "remote observation: timed out", "ok": false}
tiempo_real=0,754s
exit=2
01:02:00.499 {"event": "listening", "port": 8201}
01:02:14.898 {"event": "received", "operation": "work", "request_id": "d-1"}
01:02:15.615 {"event": "finished", "operation": "work", "request_id": "d-1", "result": 42}
01:02:15.628

# server-D.log
----------------------------------------
01:02:15.642 Exception occurred during processing of request from ('127.0.0.1', 57656)
01:02:15.666 Traceback (most recent call last):
01:02:15.691   File "/usr/lib/python3.12/socketserver.py", line 692, in process_request_thread
01:02:15.701     self.finish_request(request, client_address)
01:02:15.712   File "/usr/lib/python3.12/socketserver.py", line 362, in finish_request
01:02:15.721     self.RequestHandlerClass(request, client_address, self)
01:02:15.731   File "/usr/lib/python3.12/socketserver.py", line 761, in __init__
01:02:15.741     self.handle()
01:02:15.749   File "/usr/lib/python3.12/http/server.py", line 436, in handle
01:02:15.757     self.handle_one_request()
01:02:15.767   File "/usr/lib/python3.12/http/server.py", line 424, in handle_one_request
01:02:15.778     method()
01:02:15.789   File "/home/chertapro/2nd-Brain/4th-Year/Distributed-Systems/Chapter-1/starter/src/service.py", line 81, in do_GET
01:02:15.797     self._json(
01:02:15.808   File "/home/chertapro/2nd-Brain/4th-Year/Distributed-Systems/Chapter-1/starter/src/service.py", line 50, in _json
01:02:15.819     self.wfile.write(body)
01:02:15.833   File "/usr/lib/python3.12/socketserver.py", line 840, in write
01:02:15.843     self._sock.sendall(b)
01:02:15.854 BrokenPipeError: [Errno 32] Broken pipe
01:02:15.865 ----------------------------------------
```

- **Resultado frente a predicción:** se cumplió: `timed out`, exit 2, `tiempo_real` 0,754 s = `c` + 0,226 s (timeout de 200 ms). El servidor recibió (01:02:14.898) y terminó (01:02:15.615, 717 ms después), y apareció `BrokenPipeError`.

| Pregunta | Respuesta | Evidencia |
|---|---|---|
| ¿El cliente recibió el resultado? | No | `remote observation: timed out`, `exit=2` |
| ¿El servidor recibió la solicitud? | Sí | `received` `d-1` a las 01:02:14.898 |
| ¿Empezó la ejecución? | Sí (inferencia) | El log no tiene un evento de inicio; `finished` implica que el handler siguió |
| ¿La terminó? | Sí | `finished` a las 01:02:15.615 (717 ms después), `result: 42` |
| ¿Qué probó el timeout por sí solo? | Que el cliente dejó de esperar | Nada sobre el servidor |

- **Explicación:** `finished` se registra antes de escribir la respuesta; el log dice "terminó", no "entregó". El `BrokenPipeError` muestra, en la capa de comunicación, que la respuesta existió y no tuvo a quién entregarse. Estado del servidor (ejecutó) y vista del cliente (falló) divergen: es un fallo parcial. `tiempo_real(D) − tiempo_real(E)` = 0,226 s, cerca de los 200 ms del timeout: el cliente esperó eso y no los ~700 ms del servidor. El `BrokenPipeError` sale en `self.wfile.write(body)` dentro de `_json` (`service.py`, línea 50): el servidor intentó escribir la respuesta cuando el cliente ya no estaba.
- **Qué no prueba:** que un servidor siempre termine el trabajo de un cliente que se fue; depende de cómo esté escrito el handler.

## 7. E: caída del servidor antes de la solicitud

- **Predicción:** error inmediato `Connection refused` (`Errno 111`), no un timeout, porque no hay listener. Este `tiempo_real` es el costo fijo `c`.
- **Evidencia:**

```bash
ss -ltnp | grep 8201 || echo "sin listener en 8201"
sin listener en 8201

time python3 client.py --port 8201 --request-id e-1 --timeout-ms 1000; echo "exit=$?"

{"error": "remote observation: <urlopen error [Errno 111] Connection refused>", "ok": false}
tiempo_real=0,528s
exit=2
```

- **Resultado frente a predicción:** se cumplió: `Connection refused` (`[Errno 111]`), exit 2, `tiempo_real` 0,528 s, que es `c`.
- **Explicación:** en D el cliente esperó en silencio hasta su límite; en E el sistema operativo responde enseguida que nadie escucha. Con eso el cliente sabe que esta solicitud no llegó a ningún servidor. A nivel de aplicación, "caído" y "nunca arrancó" dan el mismo error; a nivel de transporte, "rechazada" y "silencio" sí se distinguen. Como no hay trabajo del servidor, `tiempo_real(E)` es el costo fijo `c`.
- **Qué no prueba:** si el servidor ejecutó algo antes de caer, ni que un puerto cerrado siempre se rechace de inmediato (con un cortafuegos que descartara paquetes se vería como un timeout). Esto es loopback.

Detuve el servidor con `kill -9 34349`, el PID del servidor del experimento anterior. En E no pegué la salida de `pgrep` que mostró ese PID.

## 8. F: finalización ambigua

- **Predicción:** el cliente falla rápido (`tiempo_real` ≈ `c`) con `Remote end closed connection without response` (no es un timeout); `effects.log` contiene `f-1` una vez; al repetir con el mismo id aparece dos veces.
- **Evidencia:**

```bash
time python3 client.py --port 8201 --operation effect --request-id f-1 --timeout-ms 1000

{"error": "remote observation: Remote end closed connection without response", "ok": false}
tiempo_real=0,594s
exit=2
1

time python3 client.py --port 8201 --operation effect --request-id f-1 --timeout-ms 1000
{"error": "remote observation: Remote end closed connection without response", "ok": false}
tiempo_real=0,571s
exit=2
2

cat effects.log
f-1
f-1
```

- **Resultado frente a predicción:** se cumplió: `Remote end closed connection without response` las dos veces, exit 2, `tiempo_real` 0,594 s y 0,571 s (entre 43 y 66 ms sobre `c`), conteo 1 y luego 2, y `effects.log` con `f-1` dos veces.
- **Explicación:** el archivo de efectos muestra que el servidor ejecutó las dos solicitudes y el cliente creyó que fallaron las dos. Con este servidor reintentar duplica el efecto. El servidor ya recibe `X-Request-ID` y aun así duplica, porque no lo consulta: el identificador es necesario pero no suficiente.
- **Qué lo haría seguro:** operaciones idempotentes, id estable con detección de duplicados en el servidor, un endpoint que consulte si `f-1` ya se aplicó, o registrar efecto y marca de aplicado en una sola operación durable.
- **Qué no prueba:** que con detección de duplicados desaparezca la ambigüedad de la primera solicitud; solo que reintentar ya no haría daño.

## 9. G: clientes concurrentes

- **Predicción:** tres clientes con 300 ms de retraso tardan cada uno algo más de `c + 300 ms` y claramente menos que `c + 900 ms`; los `received` aparecen casi juntos; como `double` es pura, el orden no cambia los resultados.
- **Evidencia:**

```text
[1]   Hecho                   ( time python3 client.py --port 8201 --request-id g-$i --timeout-ms 1500; echo "exit=$?" ) > g-$i.out 2>&1
[2]-  Hecho                   ( time python3 client.py --port 8201 --request-id g-$i --timeout-ms 1500; echo "exit=$?" ) > g-$i.out 2>&1
[3]+  Hecho                   ( time python3 client.py --port 8201 --request-id g-$i --timeout-ms 1500; echo "exit=$?" ) > g-$i.out 2>&1
{"request_id": "g-1", "result": 42, "value": 21}
tiempo_real=0,849s
exit=0
{"request_id": "g-2", "result": 42, "value": 21}
tiempo_real=0,831s
exit=0
{"request_id": "g-3", "result": 42, "value": 21}
tiempo_real=0,863s
exit=0

# server-G.log
01:11:48.533 {"event": "listening", "port": 8201}
01:12:01.254 {"event": "received", "operation": "work", "request_id": "g-2"}
01:12:01.268 {"event": "received", "operation": "work", "request_id": "g-1"}
01:12:01.287 {"event": "received", "operation": "work", "request_id": "g-3"}
01:12:01.555 {"event": "finished", "operation": "work", "request_id": "g-2", "result": 42}
01:12:01.571 {"event": "finished", "operation": "work", "request_id": "g-1", "result": 42}
01:12:01.588 {"event": "finished", "operation": "work", "request_id": "g-3", "result": 42}
```

- **Resultado frente a predicción:** se cumplió: `tiempo_real` de 0,849, 0,831 y 0,863 s (entre 3 y 35 ms sobre `c + 300 ms` = 0,828 s), muy por debajo de `c + 900 ms` = 1,428 s; los tres `received` (01:12:01.254 a .287) antes del primer `finished` (.555); respuesta `42` en los tres.
- **Explicación:** el servidor atiende cada solicitud en su propio hilo: los tres `received` aparecen antes del primer `finished` y cada solicitud tarda 301, 303 y 301 ms entre `received` y `finished`. El orden de llegada fue g-2, g-1, g-3 (no el de lanzamiento) y los `finished` salieron en ese orden; no está garantizado. Tres arranques de Python a la vez compiten por la CPU y ese exceso no es del servidor. Cada respuesta devuelve `42` con su propio `request_id`. Si la operación modificara un contador compartido, el orden importaría y, sin protección, se perderían incrementos; un mutex local no coordinaría varios servidores.
- **Qué no prueba:** que el orden de `finished` sea siempre el de llegada ni que el servidor aguante más de tres clientes.

## 10. Tabla resumen

| Experimento | Observación del cliente | Verdad del servidor / evidencia | Qué se puede concluir |
|---|---|---|---|
| Local (A) | `pid=98263 calls=1000000 total_ms=125.9 per_call_ns=126` | No hay servidor: un solo proceso | La llamada local no cruza ninguna frontera |
| Remoto base (B) | `result: 42`, exit 0, `tiempo_real` 0,598 s | `received` 00:54:33.991 y `finished` 00:54:34.002; `ss`: PID 30736 en escucha | Mismo resultado, pero con procesos, endpoint, protocolo y un costo que la llamada local no tiene |
| Lento, timeout suficiente (C) | `result: 42`, `tiempo_real` 1,241 s | `finished` 700 ms después de `received` | Lento no es fallido |
| Lento, timeout del cliente (D) | `timed out`, exit 2, `tiempo_real` 0,754 s | `received` 01:02:14.898, `finished` 717 ms después, `BrokenPipeError` | El timeout prueba que el cliente dejó de esperar, no que el servidor fallara; el servidor ejecutó |
| Servidor ausente (E) | `Connection refused`, exit 2, `tiempo_real` 0,528 s (= `c`) | Sin listener en 8201 (tras `kill -9 34349`) | Señal explícita de transporte: esta solicitud no llegó; no distingue caído de nunca arrancó |
| Finalización ambigua (F) | `Remote end closed connection without response`, exit 2, `tiempo_real` 0,594 y 0,571 s | `grep -c` 1 y luego 2; `effects.log` con `f-1` dos veces | El cliente vio dos fallos y el servidor aplicó dos efectos; reintentar duplica |
| Clientes concurrentes (G) | Tres respuestas `42`, `tiempo_real` 0,849, 0,831 y 0,863 s | Tres `received` antes del primer `finished`; ~300 ms cada una | Atención concurrente; con operación pura el orden no importa |

## 11. Preguntas finales del lab

**1. ¿Por qué una llamada remota es semánticamente distinta de una local?** Una llamada local devuelve, lanza una excepción, entra en un bucle o el proceso muere, y llamador y callee fallan juntos. En una remota intervienen otro proceso, otro planificador, otro reloj y una red, y el llamador solo observa su propio lado: una respuesta, un error o un timeout. Ninguna de esas observaciones determina qué ocurrió en el servidor (D y F: el cliente vio un fallo y el servidor sí ejecutó).

**2. ¿Qué experimento demostró fallo parcial?** F: el servidor y el archivo de efectos funcionaron (el efecto quedó aplicado dos veces) mientras la comunicación de la respuesta falló, y el cliente informó un fallo. D es también un fallo parcial: servidor vivo y correcto, conexión rota por el cliente.

**3. ¿Qué experimento demostró conocimiento incompleto?** D y F. En ambos el cliente ve un fallo y no puede saber, por sí solo, si el servidor ejecutó; hizo falta el log del servidor y `effects.log`. E, por contraste, da más conocimiento: el rechazo inmediato indica que la solicitud no llegó.

**4. ¿Qué operaciones serían seguras de reintentar y por qué?** `work` (`double`) es pura: repetirla solo repite un cálculo y no cambia ningún estado, así que reintentar `d-1` es seguro aunque la primera sí se ejecutara. Tras E (conexión rechazada) reintentar también es seguro, porque la solicitud no llegó. `effect` no es seguro sin más: en F cada reintento añadió otra línea (`count` 2). Lo sería con una operación idempotente o con detección de duplicados en el servidor.

**5. ¿Qué suposición tendría que cambiar para que el cliente supiera con certeza que una operación no se ejecutó?** Tras un timeout o una conexión cerrada, el cliente solo puede estar seguro si dispone de evidencia emitida por el servidor o si se asumen cotas de tiempo fuertes. Por ejemplo: que el servidor mantenga un registro durable consultable por id de solicitud (se pregunta "¿ya aplicaste `f-1`?" y la respuesta es fiable), o un modelo con retrasos acotados, detector de fallos perfecto y un servidor que rechace solicitudes cuyo plazo ya venció, de modo que una solicitud tardía nunca se ejecute. Con timeouts sobre una red de retraso no acotado, la certeza no existe.

## 12. Evidencia de paquetes o de red

No realizada (el lab la marca como opcional). La evidencia de red de este reporte es indirecta: el `ss` de B y E, los errores de transporte del cliente y el `BrokenPipeError` de D.

## 13. Test propio (tests/student/)

Archivo `starter/tests/student/test_blank_request_id.py` (3 tests): el cliente rechaza un id en blanco con `ValueError` antes de tocar la red; el servidor responde 400 `X-Request-ID is required` para cabecera vacía, solo espacios o ausente; y un rechazo en `/effect` no crea el archivo de efectos. Importa porque es un rechazo explícito y porque el id es a lo que se ata un reintento seguro.

Salida de la suite completa en mi máquina (ejecutada desde `starter/`): pasan los 9 tests, los 6 públicos y los 3 propios (`test_blank_request_id.py`).

```text
python3 scripts/run_tests.py
Running 9 transparent local test(s).
test_local_operation_is_deterministic (assignment_test_test_local_remote_6163878373669223712.LocalModelTests.test_local_operation_is_deterministic) ... ok
test_request_and_timeout_validation (assignment_test_test_local_remote_6163878373669223712.LocalModelTests.test_request_and_timeout_validation) ... ok
test_side_effect_representation_is_observable (assignment_test_test_local_remote_6163878373669223712.LocalModelTests.test_side_effect_representation_is_observable) ... ok
test_acknowledged_effect_is_recorded (assignment_test_test_local_remote_6163878373669223712.RemoteExperimentTests.test_acknowledged_effect_is_recorded) ... {"event": "received", "operation": "effect", "request_id": "effect-1"}
{"count": 1, "event": "effect_recorded", "operation": "effect", "request_id": "effect-1"}
ok
test_missing_response_does_not_mean_missing_effect (assignment_test_test_local_remote_6163878373669223712.RemoteExperimentTests.test_missing_response_does_not_mean_missing_effect) ... {"event": "received", "operation": "effect", "request_id": "ambiguous-1"}
{"count": 1, "event": "effect_recorded", "operation": "effect", "request_id": "ambiguous-1"}
ok
test_remote_result_matches_local_result (assignment_test_test_local_remote_6163878373669223712.RemoteExperimentTests.test_remote_result_matches_local_result) ... {"event": "received", "operation": "work", "request_id": "remote-1"}
{"event": "finished", "operation": "work", "request_id": "remote-1", "result": 42}
ok
test_client_refuses_blank_request_id_before_touching_the_network (assignment_test_test_blank_request_id_2830209744738967924.BlankRequestIdTests.test_client_refuses_blank_request_id_before_touching_the_network) ... ok
test_rejected_request_leaves_no_effect (assignment_test_test_blank_request_id_2830209744738967924.BlankRequestIdTests.test_rejected_request_leaves_no_effect) ... ok
test_server_rejects_blank_or_missing_request_id_on_work (assignment_test_test_blank_request_id_2830209744738967924.BlankRequestIdTests.test_server_rejects_blank_or_missing_request_id_on_work) ... ok

----------------------------------------------------------------------
Ran 9 tests in 2.722s

OK
```

La salida del filtro `--case blank` no la pegué; los tres tests propios aparecen en la suite completa.

## 14. Uso de IA

- **Qué hizo la IA (Claude):** desglosó la semana, explicó la lección, ayuda en la redacción del REPORT.md

## 15. Qué puedo demostrar antes de decir "el sistema distribuido está roto"

1. **Que hay un proceso y un listener:** `pgrep` y `ss` (B, E). Prueban el `bind` y el `listen`, no que el handler responda.
2. **Qué vio exactamente el cliente y en qué capa:** timeout (D), conexión rechazada (E) y conexión cerrada sin respuesta (F) son observaciones distintas con causas distintas.
3. **Qué dice el log del servidor,** teniendo en cuenta que `finished` se escribe antes de entregar la respuesta, y que el propio log puede estar roto.
4. **Qué dice el estado durable:** `effects.log` y su conteo (F).
5. **Dos evidencias independientes antes de afirmar.** Un timeout es una sospecha local, no un hecho sobre el servidor.
6. **Reproducir con un id nuevo y un solo cambio por vez,** para poder casar cada observación con su causa.

## 16. Revisión de mi predicción inicial

**Qué predije (antes de la lección):**

> EL servidor no hace nada si no se llega a enviar la actualizacion porque el timeout fue de carga de la actualizacion, no la envia a la direcion o puerto correcto.
> El servidor cambia el estado si le llega la actualizacion pero el timeout del cliente es menor que el teimpo que le tomo ejecutar la actualizacion, no respondio a la direcion o puerto correcto.

**Qué explico distinto ahora:**
- Antes buscaba una causa en la configuración del cliente. Ahora enumero historias del lado remoto que son compatibles con la misma observación del cliente.
- "Puerto incorrecto" no produce un timeout en loopback: E mostró un rechazo inmediato. Y en mi segunda respuesta era contradictorio: si el servidor cambió su estado, la solicitud sí llegó.
- Mi segunda respuesta (timeout menor que el tiempo de ejecución) sí era una ejecución válida: es D.
- Me faltaban los casos en que el servidor no está lento sino que falla o pierde la respuesta: F, donde el cliente ve un error rápido y el estado cambió dos veces.

**Qué evidencia cambió mi explicación:** D (el servidor terminó aunque el cliente ya se había ido, con un `BrokenPipeError` como rastro), E (rechazo inmediato frente al silencio de D) y F (efecto aplicado dos veces con el cliente viendo dos fallos).

**Qué incertidumbre queda:** cómo distinguir esas historias desde fuera (id de solicitud con detección de duplicados, estado consultable de la operación; capítulos 4 y 10).

