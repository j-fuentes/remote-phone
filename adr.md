# Architecture Decision Records (ADR)

Registro de decisiones arquitectónicas del fork RemotePhone. Los ADR aceptados son inmutables: si una decisión cambia, crear un ADR nuevo que indique cuál reemplaza y por qué. Los requisitos de producto con los que se relacionan están en [`docs/requirements.md`](docs/requirements.md).

## Índice

| ID | Decisión | Estado |
|---|---|---|
| ADR-001 | Cliente web estático con APIs nativas del navegador | Aceptada |
| ADR-002 | Reutilizar WebSocket TLS y autorización existente; añadir tipos de trama para audio | Aceptada |
| ADR-003 | Captura de audio web solo mediante consentimiento explícito del navegador | Aceptada |
| ADR-004 | Captura y reproducción Android independientes y con selección de entrada | Aceptada |
| ADR-005 | Monitor web del micrófono con ganancia local y estado compartido | Aceptada |
| ADR-006 | Versionar la caché de la PWA al cambiar recursos | Aceptada |
| ADR-007 | Distribuir release APK firmada como activo directo de pre-release del fork | Aceptada |
| ADR-008 | Mantener cambios específicos del fork al integrar upstream | Aceptada |

## ADR-001 — Cliente web estático con APIs nativas del navegador

- **Fecha:** 2026-11-24 (confirmado durante la creación del cliente web)
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-001, REQ-002

### Contexto

Se pidió una alternativa web al cliente de escritorio Python, manteniendo el despliegue simple y sin instalar software en el ordenador.

### Decisión

El cliente web se entrega como archivos estáticos y ejecuta la lógica en el navegador. Para funciones compatibles se usan APIs del navegador (por ejemplo WebCodecs y Web Audio); no se añade un servidor propio de cliente ni WebAssembly como requisito.

### Consecuencias

- La web puede publicarse como estáticos y servirse también desde el teléfono.
- Las capacidades dependen de las APIs, permisos y restricciones de cada navegador.
- Captura global de audio, drivers del sistema, escaneo de red y acceso a dispositivos no se pueden asumir iguales a los del cliente nativo.

## ADR-002 — Reutilizar WebSocket TLS y autorización; añadir tipos de trama de audio

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-002, REQ-009, REQ-013

### Contexto

El teléfono y los clientes ya usan WebSocket sobre TLS, un flujo de autorización aprobado en el teléfono y tramas binarias para vídeo/audio. Se necesitaba transportar audio en sentido PC→teléfono y teléfono→cliente sin crear un canal de control paralelo.

### Decisión

Se conserva el mismo WebSocket y el mismo flujo de autorización. Se reservan los tipos binarios `0x12` (`FRAME_PC_AUDIO_DATA`, PC/navegador→teléfono) y `0x13` (`FRAME_PHONE_MIC_DATA`, teléfono→clientes). Las peticiones de iniciar/detener captura se expresan como comandos JSON autorizados; el teléfono difunde el estado de micrófono para mantener clientes y app alineados. La trama binaria conserva la cabecera de 9 bytes existente.

### Consecuencias

- No se crea una segunda identidad o canal de audio sin autenticar.
- Clientes y servidor deben acordar frecuencia, canales, codificación PCM y semántica de cada tipo de trama.
- Al extender el protocolo, documentar campos y compatibilidad en `PROTOCOL.md`; el número de protocolo/versionado existente debe revisarse antes de introducir una incompatibilidad.
- Los estados remotos deben ser autoritativos: el cliente puede actualizar la interfaz de forma optimista, pero debe reconciliarla con el mensaje de estado del teléfono.

## ADR-003 — Captura web únicamente con consentimiento del navegador

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-004, REQ-005

### Contexto

Un navegador no permite capturar silenciosamente y de forma portable todo el audio del ordenador. Sí puede permitir al usuario elegir una pestaña, ventana o pantalla y compartir su audio según navegador y sistema.

### Decisión

El control web inicia la captura únicamente como resultado de una acción directa del usuario, usando el selector de pantalla del navegador (por ejemplo `getDisplayMedia`) y enviando las muestras de audio disponibles por `FRAME_PC_AUDIO_DATA`. Al parar desde la página o desde el indicador del navegador se detiene la pista y se liberan los recursos de audio.

### Consecuencias

- La fuente y disponibilidad de audio las determina el navegador; Chrome suele ofrecer el caso de pestaña con audio, mientras que compartir audio de escritorio puede requerir soporte/loopback del sistema.
- Se debe comunicar claramente el límite al usuario y mostrar el estado de captura.
- No se debe ofrecer el permiso web de captura como captura universal o silenciosa.

## ADR-004 — Flujos Android independientes: AudioTrack y AudioRecord

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-006, REQ-007, REQ-012, REQ-013

### Contexto

El audio del PC debe salir por la ruta de medios del teléfono (incluyendo auriculares Bluetooth), y el micrófono elegido puede ser distinto de la ruta de salida. Los micrófonos Bluetooth pueden activar perfiles de voz con menor calidad.

### Decisión

- El audio PC→teléfono se reproduce con `AudioTrack` como audio multimedia y el enrutamiento de salida lo gestiona Android.
- El teléfono captura su micrófono con `AudioRecord` solo tras permiso `RECORD_AUDIO` y activación explícita. El dispositivo de entrada preferido se configura aparte mediante el selector de la app.
- La ruta de salida Bluetooth no fuerza el uso del micrófono Bluetooth: se puede mantener salida Bluetooth y entrada del micrófono integrado.

### Consecuencias

- Los dispositivos y perfiles presentes varían por teléfono, versión Android y accesorios conectados.
- Cambios del selector de entrada deben reiniciar la captura si estaba activa y dejar el estado de UI sincronizado.
- Captura y reproducción requieren manejo explícito de parada, errores, desconexiones y liberación de recursos.

## ADR-005 — Monitor web del micrófono: reproducción local, ganancia y control compartido

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-008, REQ-009, REQ-010, REQ-011, REQ-013

### Contexto

Se quería usar el micrófono del teléfono desde la web, pero primero solo para escuchar/monitorizarlo. Un navegador no registra por sí mismo un dispositivo de entrada global para otras apps.

### Decisión

El cliente web recibe `FRAME_PHONE_MIC_DATA` y reproduce el PCM mono mediante Web Audio. El botón inicia/detiene la captura remota del teléfono y se sincroniza con el interruptor Android mediante el evento de estado `microphone`. El slider aplica ganancia local entre 0 % y 200 % al monitor web; no cambia el nivel de captura del teléfono.

### Consecuencias

- El navegador puede requerir una interacción para inicializar/desbloquear `AudioContext`.
- El estado remoto al conectar es necesario para inicializar correctamente el botón.
- Esta decisión no convierte la página en micrófono de sistema para otra pestaña o aplicación; esa capacidad requiere un puente/dispositivo de audio virtual separado y queda fuera de alcance actual.

## ADR-006 — Invalidar caché PWA en cambios de recursos web

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-003, REQ-014

### Contexto

Una instalación PWA puede seguir usando activos cacheados después de publicar una interfaz corregida.

### Decisión

Cuando se cambien archivos incluidos en la caché offline, actualizar el identificador de caché/estrategia del service worker en el mismo cambio y verificar que el servidor/aplicación entrega los nuevos activos.

### Consecuencias

- Versionar el service worker es parte de una actualización web, no una tarea posterior opcional.
- Revisar la lista de recursos cacheados para evitar que una actualización omita un archivo nuevo o mantenga una copia vieja.

## ADR-007 — APK de producción firmada como activo directo de pre-release

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-015

### Contexto

Se pidió una APK de producción descargable directamente, en lugar de una build debug dentro de un ZIP. Los artefactos estándar de Actions se empaquetan como ZIP y la firma original del fork era inválida.

### Decisión

El workflow del fork compila `assembleRelease`, firma con la identidad persistente del fork y publica el archivo `.apk` directamente como activo de una pre-release de build, sin reemplazar releases oficiales etiquetadas.

### Consecuencias

- Mantener protegida y respaldada la identidad de firma; las futuras actualizaciones instalables dependen de ella.
- La APK de pre-release del fork no debe confundirse con una release oficial de upstream.
- Verificar que el activo corresponde al commit de la ejecución que lo publicó.

## ADR-008 — Integrar upstream sin perder funcionalidades propias del fork

- **Fecha:** 2026-11-25
- **Estado:** Aceptada
- **Requisitos relacionados:** REQ-016

### Contexto

Una rebase dejó regresiones en la web y se pidió comprobar si otras funciones propias también se habían quedado atrás.

### Decisión

Antes de reemplazar la rama principal con una integración upstream, identificar las funciones locales del fork y comparar el árbol antes/después. Resolver conflictos conservando tanto la corrección upstream como las funciones propias requeridas; incluir una comprobación explícita de estas funciones en la revisión.

### Consecuencias

- No aceptar una rebase solo porque compile: una build verde no detecta toda regresión funcional.
- Mantener una lista de funciones propias y revisar pruebas/activos/UI de cada una tras resolver conflictos.
- Si una función local se abandona deliberadamente, cambiar REQ-016 o registrar la retirada con el usuario; no eliminarla implícitamente durante un conflicto.
