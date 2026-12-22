---
title: Repliglot
lang: es
---

# Política de privacidad

[中文](./) · [English](en)

Vigente desde: 2026-12-22

Esta página aplica a las versiones 0.2.x. Para la versión 0.3.0 y posteriores, consulta la [nueva política de privacidad](https://repliglot.sorpresita.com.mx/privacy?lang=es).

## Qué lee Repliglot

Repliglot funciona solo después de que aceptas el aviso en la configuración. En web.whatsapp.com (y en Teams en la web, si lo activas) lee:

- El texto de los mensajes del chat que tienes abierto, los nombres de quienes escriben, la hora y el nombre del chat.
- Al preparar respuestas, lo que ya escribiste en el cuadro de mensaje y tu conversación con la IA en el panel.

No lee tu lista de chats, tus contactos ni el contenido de imágenes, notas de voz o archivos. Si usas otra extensión que transcribe notas de voz, el texto que agrega a la página se lee como un mensaje.

## A dónde se envía

| Lo que eliges | Destino |
|---|---|
| Traductor integrado de Chrome | No sale de tu computadora |
| Claude | Se envía con tu propia clave, directamente de tu navegador a la API de Anthropic (api.anthropic.com) |

Para saber cómo trata Anthropic este contenido, consulta sus [términos comerciales](https://www.anthropic.com/legal/commercial-terms) y su [política de privacidad](https://www.anthropic.com/legal/privacy).

El desarrollador no tiene servidor y nunca recibe tus mensajes, tu clave ni tus datos de uso. Repliglot no tiene código de estadísticas, no vende datos y no se usa para publicidad.

### Qué se envía si eliges Claude

- Traducción: el mensaje, hasta 10 mensajes anteriores y 2 posteriores, el nombre del chat y los nombres de quienes escriben.
- Borradores: hasta 40 mensajes recientes, la hora, el nombre del chat, los nombres de quienes escriben, lo que ya escribiste en el cuadro de mensaje, tu conversación con la IA y tu texto “Quién soy y cómo responder”.
- Los borradores anticipados vienen activados: al abrir un chat se envían mensajes automáticamente, sin presionar ninguna tecla. Puedes desactivarlos o limitar cuántos se hacen al día en la configuración.

## Dónde se guarda

Esto se guarda en el almacenamiento local de tu navegador, sin cifrar: la configuración, la clave de Claude, las traducciones guardadas (unas 5,000; las más antiguas se borran solas) y el número de usos del día. Los borradores y las conversaciones con la IA se guardan en el almacenamiento de sesión y se borran al cerrar el navegador. Quien pueda usar tu cuenta de la computadora podría leerlos. No pongas tu clave en una computadora compartida.

## Cómo desactivarlo y borrar los datos

- Desmarca “Entiendo y acepto activarlo” en la configuración: deja de leer y enviar, se cancelan las solicitudes en curso y se borran los borradores. Las traducciones guardadas y la clave se quedan en tu computadora hasta que quites Repliglot.
- Quita Repliglot del navegador: se borran todos los datos locales.
- Elimina la clave en la consola de Claude: la clave deja de funcionar.

## Mensajes de otras personas

Los chats contienen lo que escribieron otras personas. Antes de enviarlos a una IA, asegúrate de que puedes hacerlo. En chats de trabajo, revisa primero las reglas de tu empresa.

## Uso de los datos

El uso que Repliglot hace de los datos de los usuarios cumple con la Política de Datos del Usuario de Chrome Web Store, incluidos los requisitos de uso limitado (Limited Use).

## Contacto

Si tienes preguntas, escribe a [support@sorpresita.com.mx](mailto:support@sorpresita.com.mx?subject=Repliglot). No incluyas tu clave en el correo.
