# Pendientes

Dudas que no se resuelven solo con este repo. Mientras sigan abiertas, el código usa la propuesta de `AGENTS.md` detrás de una interfaz o configuración. Marca `[x]` cuando quede resuelta y anota la respuesta al lado.

## Equipo ESP32

### Contrato HTTP

- [ ] Confirmar los endpoints de `AGENTS.md` §8 (lecturas, sonido, heartbeat) y el servidor `POST /command` en cada nodo, con la respuesta `simulated` cuando falta el actuador.
- [ ] Nombres de los nodos: el edge acepta `node-1`, `node-2` y `node-3` (más los de `devices.yaml`). Confirmar los nombres reales.
- [ ] **¿El servidor HTTP de cada ESP32 atiende `POST /command` mientras su cliente HTTP espera la respuesta de una lectura, un disparo de sonido o un heartbeat?** Por si no, el edge nunca envía la orden dentro de esa petición: la registra y un hilo trabajador la envía en cuanto la petición se libera. Confirmar el comportamiento real del firmware.
- [ ] Intervalo de heartbeat. La reconciliación de actuadores depende de él (una orden fallida se recupera en el siguiente heartbeat). Nodo 2: 10 s (`firmware/node2_humedad`).
- [ ] Formato de `actuators` en el heartbeat (propuesta del edge): `on`/`off` para siren, humidifier y buzzer; `locked`/`unlocked` para lock; `open`/`closed` para valve; duty numérico u `on`/`off` para fan.
- [ ] ¿Las ESP32 tienen hora (NTP)? Si no, el edge pone la marca de tiempo de llegada. Nodo 2: sin NTP, no envía `measuredAt`.

### Sensores

- [x] Modelo del sensor de temperatura y su intervalo mínimo: DHT22 en GPIO 4 del Nodo 3, mínimo 2 s (`sensor_min_interval_seconds: 2`). CRITICAL pide 1 s y se aplica 2 s.
- [x] Error del DHT22: `POST /api/v1/readings` con `{ "node", "deviceKey": "humidity", "metricType": "humidity", "error": "dht22" }`, sin `value` ni `unit`. Así lo envía `firmware/node2_humedad`.
- [ ] SA92: un `POST /api/v1/security/sound` por disparo, con el debounce hecho en la ESP32. El edge usa la hora de llegada, no `triggeredAt`.
- [ ] Stream de la ESP32-CAM en `http://<ip>:81/stream`.

### Actuadores

- [ ] Cerradura: confirmar la lógica real del relé. El edge manda `unlock` con `params.pulseSeconds` solo si `LOCK_ENERGIZE_TO_UNLOCK=true`; con `false` el edge no cambia nada y la polaridad queda en manos de la ESP32. Definir quién la aplica.
- [x] Confirmar `node-2` / `deviceKey: humidity` y que el humidificador responde a `humidifier` on/off. Probado con la maqueta: DHT22 en GPIO 4, relé en GPIO 25.
- [ ] **Válvula (Nodo 3): falta la fuente de 12 V.** El relé K1 (IN1 en GPIO 25, módulo de 2 canales con optoacoplador y `JD-VCC` a 5 V) ya responde a `open`/`close`. Pendiente para quien armó el nodo: fuente de 12 V ≥ 1 A en los cables pelados, válvula en `COM`/`NO` (no `NC`) y diodo 1N4007 en paralelo con la válvula. La FPD-270A necesita 0,02–0,8 MPa: con un depósito sin presión puede no abrir ni cerrar del todo.
- [ ] **Buzzer (Nodo 3): no hay.** El firmware lo simula con el LED azul (GPIO 2) y responde `simulated: true`. Si se agrega, `HAS_BUZZER true` y `PIN_BUZZER` en `config.h`.
- [x] Ventilador (Nodo 3): transistor NPN con resistencia en GPIO 26 y diodo de protección, en lugar del IRLZ44N. PWM 0/50/100 % probado.
- [ ] **Relé del humidificador (Nodo 2): no se suelta del todo con `off`.** El módulo es de 5 V (VCC en VIN) y la ESP32 solo lleva `IN` a ~3,3–3,9 V, así que el relé queda retenido hasta que se mueve el cable. Con VCC en 3V3 no cierra. Solución: transistor NPN (2N2222/BC547) con 1 kΩ entre D25 e `IN` y `RELAY_ACTIVE_LOW false` en `config.h`. Coordinar con quien armó el nodo.

## Equipo IoT Monitoring

### Registro de dispositivos y `deviceId`

- [ ] **Cómo se obtienen los `deviceId` de `edge/config/devices.yaml`.** Las ESP32 no hablan con la nube; el edge publica en su nombre, pero IoT Monitoring rechaza lecturas de un `deviceId` que no tenga registrado y activo. Opciones:
  1. **Registro manual:** alguien da de alta los dispositivos en IoT Monitoring (app, API Gateway o base) y copia los ids generados en `devices.yaml`.
  2. **Ids acordados de antemano (recomendado para la demo):** el backend acepta ids fijos definidos juntos (por ejemplo `space1-temperature`) y los crea o activa una vez. Mismos valores en `devices.yaml` y en la nube, sin copiar nada.
  3. **Autoregistro del edge:** al arrancar, el edge llama a un endpoint de IoT Monitoring que crea los dispositivos y devuelve los ids. Requiere que ese endpoint exista y cambia la regla de `AGENTS.md` de que el edge no llama al backend por HTTP.
- [ ] Dispositivos a registrar, con los umbrales del perfil activo: `temperature`, `humidity`, `intrusion` y `escalation` (los dos últimos con umbral máximo 0).

### Contrato MQTT

- [ ] Agregar los `metricType` `humidity`, `intrusion`, `escalation` y `device_error` (hoy asume `temperature`, `voltage`, `sound`).
- [ ] `device_error` se publica con el `deviceId` del dispositivo `humidity` y `metricType: device_error`. Confirmar que lo aceptan así o si prefieren un dispositivo propio.
- [ ] Confirmar que umbral máximo 0 genera alerta con valor 1 ("lecturas evento", ADR 0001).
- [x] Aceptan los campos extra (`readingId`, `measuredAt`, `reason`, `eventId`, `evidenceRef`) sin rechazar la lectura (pruebas simuladas del 2026-11-28).
- [x] `localState` **ya no es un campo extra**: IoT Monitoring considera anómala una lectura fuera del umbral **o** con `localState` WARNING/CRITICAL. No renombrar el campo ni sus valores sin avisar. La humedad publicaba `state` en vez de `localState`; corregido.
- [x] IoT Monitoring solo entiende `localState` NORMAL/WARNING/CRITICAL; LOW/HIGH de humedad se ignoran. Decisión: no cambiar nada. HIGH ya alerta por el umbral numérico (`maxValue` 95 = `high_above`); LOW no alerta a propósito (el edge lo corrige con el humidificador y en el perfil demo LOW está casi en la humedad de la sala).
- [x] Validación desde la nube probada de punta a punta el 2026-11-28 (intrusión simulada, sin maqueta): `POST /api/v1/alerts/{alertId}/validation` de IoT Monitoring publica `{"decision", "eventId"}` en `sentrya/1/security/validation`. `confirm` → el edge escala (`reason: confirmed`) y la alerta queda `acknowledged`; `reject` → el edge apaga la sirena sin escalar y la alerta queda `closed`. La alerta aparece en la nube ~2 s después de la intrusión.
- [x] Alertas: una por dispositivo y métrica mientras haya otra abierta de severidad igual o mayor (intrusión y escalamiento: una por evento). Solo *close* libera el bloqueo; *acknowledge* no. Ver README, "Reiniciar entre corridas".
- [ ] `evidenceRef` es una ruta local (`evidence/<eventId>.png`); la nube no puede descargar la foto. ¿Hace falta subirla o basta la referencia para la demo?
- [x] Autenticación de dispositivos en el broker. IoT Monitoring desplegó el `docker-compose.deploy.yml` de este repo (Mosquitto con usuario y contraseña, sin TLS) en una VM de Azure, `tcp://20.115.8.2:1883`; el edge usa el usuario `sentrya-edge`. Conexión del edge comprobada el 2026-11-28.
- [x] Dispositivos `1-temperature`, `1-humidity`, `1-intrusion` y `1-escalation` registrados en IoT Monitoring. Lectura de temperatura simulada verificada de punta a punta (edge → broker → IoT Monitoring) el 2026-11-28.
- [x] `1-intrusion`, `1-escalation` y `device_error` (en `1-humidity`) no necesitan umbral propio: IoT Monitoring aplica por defecto un máximo de 0. Alertas de las pruebas simuladas del 2026-11-28 confirmadas por IoT Monitoring (campos extra guardados sin rechazos).
- [x] Temperatura: la nube alerta por `localState` WARNING o CRITICAL, sin importar el `maxValue` numérico.
- [ ] La API de IoT Monitoring no permite editar los umbrales de un dispositivo ni borrarlo (registrar un id existente devuelve `ErrDeviceExists`). Hoy solo importa en humedad alta (`maxValue` 95 = `high_above`). Si hace falta cambiarlo, agregar un endpoint para editar umbrales (requiere redesplegar una vez).
- [ ] Sin autorización por espacio en IoT Monitoring (`TODO` en `internal/application/edge.go`): cualquier usuario del IAM puede mandar órdenes a cualquier espacio, incluido desbloquear la cerradura. Mencionarlo en el informe como limitación conocida.

### Nube → edge

- [x] IoT Monitoring ya los implementa (OpenAPI v0.2.0 en `/docs`): `POST /api/v1/alerts/{alertId}/validation`, `POST /api/v1/spaces/{spaceId}/commands/{target}` y `PUT /api/v1/spaces/{spaceId}/edge-config`. Los tres probados de punta a punta el 2026-11-28: `commands/valve` (`open`/`close`) llega al edge como orden explícita, y `edge-config` (`{"temperature":{"t1_warning":31.5}}`) se publica sin retain y el edge lo aplica hasta el próximo reinicio.
- [ ] `commands`: el segmento `{deviceId}` se resuelve con `devices.yaml`; si no coincide, se toma como nombre del actuador (`valve`, `lock`, `humidifier`). El `deviceId` de `humidity` se interpreta como el humidificador. Confirmar cómo identificarán los actuadores.
- [ ] `config`: el payload es el árbol de umbrales (como el YAML, parcial) o `{"thresholds": {...}}`. El edge **ignora los mensajes con flag retain**, porque el YAML manda en cada arranque (§6); solo aplica la config publicada mientras está conectado. Confirmar que les sirve.

## Calibración y verificación en la maqueta

- [ ] Umbrales de humedad del perfil `demo` según la humedad de la sala (`on_below`, `high_above`).
- [ ] Qué relés, MOSFET y fuentes estarán disponibles el día de la demo (lo que falte responde `simulated: true`).
- [ ] Visión real: seguir los 11 pasos de verificación de `docs/vision.md` y calibrar `person_confidence` y `face_match_confidence` con la luz de la sala. El puntaje de rostro escala el coseno de SFace para que 0.80 equivalga al corte 0.363 de OpenCV.
- [ ] Probar la prueba completa del `README.md` en la laptop con Ubuntu (hasta ahora solo se corrió en Windows).

## Decisiones del edge para validar con el equipo

Ya están implementadas; revisar que al equipo le sirvan así.

- [ ] **Duración de la sirena:** se cuenta desde que se encendió (al abrir la intrusión) y solo se apaga después de confirmar o vencer la ventana. Con el perfil `demo` (sirena 15 s, ventana 30 s), al vencer la ventana se escala y la sirena se apaga en el mismo momento. Alternativa: contar desde la confirmación o el vencimiento.
- [ ] **Reinicio con alarma activa:** la sirena se apaga directamente; no vuelve a sonar.
- [ ] **`/demo/reset`** también apaga el humidificador (además de sirena, buzzer y ventilador), devuelve el muestreo a 30 s, conserva el modo AUTO/MANUAL y no toca la cerradura. Responde las órdenes como `PENDING` porque el envío es asíncrono.
- [ ] **Detector de personas:** se usa YOLOX (ONNX) en lugar de MobileNet-SSD.

## Límites conocidos (deuda técnica)

No bloquean la demo; quedan para después.

- [ ] Las órdenes que llegan desde la nube se envían de forma síncrona dentro del tick: si un nodo no responde, el tick puede tardar hasta ~8 s (sin retener el lock).
- [ ] Una orden `PENDING` que se pierde en un reinicio pasa a `FAILED` y no se reenvía sola; la regla la vuelve a emitir en su siguiente transición, o la reconcilia el heartbeat.
- [ ] El cliente MQTT real (`PahoPublisher`) solo se probó contra Mosquitto local; la reconexión se probó con un cliente falso.
- [ ] Code smells del code review final que no se corrigieron (no afectan el comportamiento): `SecurityService` concentra varias responsabilidades; la secuencia accionar → sesión → encolar → flush se repite en varios lugares; agregar un actuador obliga a tocar varios mapas del catálogo; se usa `hasattr` para distinguir implementaciones.
- [ ] Revisar de nuevo con `/code-review` las correcciones del code review final (desde el commit `5083566`), si se quiere una segunda pasada.
