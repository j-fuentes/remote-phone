# Requisitos del fork RemotePhone

Registro de requisitos acordados con Jose. Los identificadores son estables: no se reutilizan aunque un requisito se retire. Cada requisito indica su origen y su estado para distinguir una petición explícita de una decisión de implementación o de algo pendiente.

## Cómo usar este registro

- Antes de implementar una petición nueva, comprobar si contradice un requisito `Aprobado` o `Vigente`.
- Si parece contradictorio, señalar el identificador afectado y preguntar si la petición nueva lo sustituye. No cambiar el requisito en silencio.
- Para modificar un requisito, conservar su ID y registrar la nueva versión, fecha y motivo en el historial de cambios de este documento. Si cambia de manera incompatible, marcar el anterior como `Reemplazado por REQ-...`.
- Las decisiones técnicas están en [`../adr.md`](../adr.md). Un ADR explica el cómo y sus consecuencias; no sustituye al requisito que lo motivó.

## Requisitos vigentes

| ID | Requisito | Origen | Estado |
|---|---|---|---|
| REQ-001 | El cliente web será una página estática que funciona en el navegador; no necesita un backend propio ni WebAssembly para las funciones del cliente. | Petición explícita: “Web should be static, everything happens on the web browser”. | Aprobado |
| REQ-002 | El cliente web debe poder conectarse directamente al teléfono y compartir con él el protocolo de RemotePhone, respetando la autorización del teléfono antes de acceder al contenido o enviar controles. | Peticiones del cliente web y modelo de autorización existente; concretado durante su implementación. | Vigente |
| REQ-003 | El cliente web debe conservar el diseño Material/responsive acordado, incluida una barra superior coherente con el resto de la interfaz. | Peticiones explícitas de restaurar la web moderna y rediseñar la barra superior. | Aprobado |
| REQ-004 | El navegador puede enviar audio del PC al teléfono solo después de una acción explícita del usuario y del selector/consentimiento del navegador. La interfaz debe permitir detener el envío. | Petición explícita de añadir envío de audio al cliente web. | Aprobado |
| REQ-005 | La web no debe presentar la captura como audio global silencioso garantizado: solo puede enviar las fuentes que el navegador y el sistema permitan compartir. | Límite aceptado al diseñar la captura web con consentimiento. | Vigente |
| REQ-006 | La app Android debe permitir activar y detener explícitamente la captura/envío del micrófono del teléfono; la primera activación requiere el permiso del sistema. | Petición explícita “Haz que se pueda activar/desactivar lo de capturar micrófono”. | Aprobado |
| REQ-007 | En Android se puede elegir la entrada de micrófono (automática, teléfono, cableado, Bluetooth o USB cuando el dispositivo la ofrezca), sin obligar a que la salida de audio use el mismo dispositivo. | Petición explícita de selector y combinación de micrófono del teléfono con salida Bluetooth. | Aprobado |
| REQ-008 | El cliente web debe permitir escuchar el audio del micrófono que envía el teléfono, silenciar/activar ese envío desde su control y ajustar la ganancia local entre 0 % y 200 %. | Petición explícita de monitor web, toggle de mute y slider de ganancia. | Aprobado |
| REQ-009 | El estado de captura del micrófono debe mantenerse sincronizado entre el control web y el control Android en ambos sentidos, y un cliente que se conecta tarde debe recibir el estado vigente. | Petición explícita tras observar que los controles no se sincronizaban. | Aprobado |
| REQ-010 | La ganancia del control web afecta a la escucha local; no debe confundirse con un control de ganancia de captura o de micrófono del sistema operativo. | Semántica acordada para el slider del monitor web. | Vigente |
| REQ-011 | La escucha del micrófono en la web es monitorización dentro de RemotePhone; por sí sola no crea un micrófono del sistema para Meet, Discord u otras aplicaciones. | Alcance acordado con “Por ahora simplemente haz que se pueda reproducir el audio por la web”. | Vigente; la integración global queda fuera de alcance |
| REQ-012 | La salida de audio del PC debe poder reproducirse en el teléfono y en sus auriculares conectados; cuando se solicite audio del sistema en el cliente de escritorio, se usa una entrada o dispositivo loopback que el sistema operativo exponga. | Petición explícita de audio sink en el teléfono y primera fase acordada. | Aprobado |
| REQ-013 | Las funciones de audio no deben eludir la autorización de clientes ni permisos del sistema operativo; los flujos de audio solo se habilitan para clientes autorizados. | Restricción de seguridad del protocolo, confirmada al diseñar los nuevos flujos. | Vigente |
| REQ-014 | Las actualizaciones del cliente web empaquetado deben invalidar la caché PWA cuando cambian activos cacheados, para que instalaciones existentes puedan recibir la nueva interfaz y funciones. | Regresiones observadas y peticiones repetidas de actualizar la web; mecanismo aceptado al desplegar versiones. | Vigente |
| REQ-015 | El pipeline del fork debe publicar una APK `release` de producción, firmada con la identidad persistente del fork, como archivo APK descargable directamente (no como build debug ni ZIP de entrega). | Petición explícita de cambiar el artefacto del pipeline y aprobación de generar una clave nueva. | Aprobado |
| REQ-016 | Al incorporar cambios upstream se deben preservar y auditar las funciones propias del fork (entre ellas DeX/Shizuku, tile de Ajustes rápidos, portapapeles, binding de red y adaptaciones de interfaz) y verificar explícitamente cualquier función que se pierda. | Petición explícita de restaurar la web y comprobar si algún otro cambio quedó atrás tras la rebase. | Vigente |

## Fuera de alcance actual / pendiente de una petición específica

- Crear un dispositivo de entrada de audio virtual global para que Meet/Discord y otras aplicaciones del ordenador usen el teléfono como micrófono (BlackHole/PipeWire/VB-Cable o un driver propio). La monitorización dentro del cliente web no satisface esto.
- Prometer captura universal del audio de escritorio desde cualquier navegador o sistema operativo.

## Historial

- 2026-12-05: primer registro consolidado a partir de las peticiones y decisiones confirmadas en las sesiones del proyecto RemotePhone. No se han cambiado requisitos de producto al crear este documento.
