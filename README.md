# Agenda Florece a tu ritmo · 2027

Agenda web adaptable a móvil, tableta y ordenador. No requiere cuentas ni servidor de datos.

## Abrirla

Para verla en tu ordenador, abre `index.html` en un navegador moderno. Las funciones principales están incluidas en ese archivo; para instalarla como PWA, usar avisos del navegador y probarla como sitio real, publícala por HTTPS.

## Publicarla gratis en GitHub Pages

1. Crea una cuenta gratuita en GitHub si todavía no tienes una.
2. Crea un repositorio público, por ejemplo `agenda-florece-2027`.
3. Sube el contenido de esta carpeta al nivel principal del repositorio: `index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `assets`.
4. En GitHub, abre **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
6. Espera a que Pages publique el sitio y comparte el enlace que muestra esa sección.

El repositorio público permite que otras personas vean el código. No subas notas personales, contraseñas ni información privada. Esta agenda no contiene datos de usuarios: las anotaciones se guardan en el almacenamiento local del navegador de cada persona.

## Privacidad y datos

- Cada navegador tiene su propio almacenamiento; actividades y notas se guardan en el navegador, y los archivos adjuntos en su almacén local de archivos. Nada se envía a Ruth ni a GitHub.
- En el mismo navegador y perfil, la agenda continúa donde quedó. Si varias personas usan ese mismo perfil, deben usar perfiles distintos o pulsar **Más opciones → Borrar mis datos** para borrar las anotaciones de ese navegador.
- La información no se sincroniza entre móvil y ordenador. Para pasar eventos a otro dispositivo, usa **Añadir a mi calendario** y comparte el archivo `.ics`; las notas y hábitos permanecen locales.
- En **Más opciones → Copias y restauración** puedes descargar o restaurar una copia completa. Incluye notas, actividades y archivos adjuntos en un JSON. Guárdalo de forma privada: contiene tus planes y documentos.
- No se recopilan nombres, teléfonos, correos ni contraseñas.

## Audio y recordatorios

- Las frases y promesas usan una voz española de lectura más lenta y cálida. En **Más opciones** puedes escoger entre las voces españolas que ofrezca el dispositivo; la voz automática prefiere nombres femeninos conocidos cuando el navegador los informa. Las voces disponibles varían según equipo y navegador.
- El sonido corto al abrir un día y la lectura de frases se controlan con **Sonidos de agenda: sí/no**. Este botón no silencia los recordatorios: estos conservan su melodía marcada de tres repeticiones. El volumen final también depende del dispositivo.
- Los avisos web funcionan solo con permiso del navegador y mientras la agenda está abierta. Para que el calendario del dispositivo avise cuando la agenda está cerrada, añade cada evento desde su botón `.ics`; el sonido de esa alerta lo controla el calendario del propio dispositivo.
- **Prueba en 2 min** programa un aviso temporal para hoy, aproximadamente dos minutos después, incluso si los sonidos de agenda están silenciados. Deja la agenda abierta; para la notificación emergente, pulsa antes **Notificaciones** y permite el permiso del navegador. La prueba se elimina automáticamente cuando suena. Si cambias de pestaña, el navegador puede retrasar el aviso; al volver, la agenda lo comprueba.

## Probar una actividad guardada

En cualquier actividad con **Avisarme** activado, pulsa **Probar ahora** junto a ella. Sonará inmediatamente el tono marcado de recordatorio y aparecerá un mensaje de prueba; la fecha y hora guardadas no se modifican. Para ver también la notificación del sistema, concede permiso al navegador y usa la versión publicada por HTTPS.

## Adjuntar fotos y documentos

- Usa **Adjuntar** dentro de **Archivos de este día** para asociar fotos o documentos al día seleccionado.
- Cada archivo puede tener hasta 10 MB. Se guarda localmente en el navegador y no se sincroniza con otros dispositivos.
- La copia de seguridad incluye el contenido de los adjuntos. Los archivos grandes hacen que el JSON de copia también sea grande.
- El navegador puede limitar el espacio disponible. Si borras los datos del sitio o usas **Borrar mis datos**, también se eliminan los adjuntos locales.

## Dictado por voz

- Al lado de los campos de texto aparece **Dictar**. Pulsa el botón, concede acceso al micrófono y habla; la transcripción se inserta en el cursor y se guarda como texto al terminar.
- El dictado depende del navegador y no está disponible en todos. La API puede enviar audio a un servicio de reconocimiento del navegador y puede requerir conexión; la agenda no guarda grabaciones, solo el texto transcrito. Revisa el resultado antes de cerrar.
- Si no aparece dictado compatible, prueba Chrome o Edge actualizado, o el micrófono del teclado del móvil.

## Calendario y puntos

Cada punto de color representa una actividad del día; el color corresponde a su categoría. Cuando hay más de tres actividades, el calendario muestra tres puntos y `+N` para las restantes.

Al seleccionar un estado de ánimo en **Pequeños cuidados**, aparece una burbuja con un mensaje breve de ánimo para acompañar ese sentimiento.

## Espacio para escribir

Las notas diarias, metas mensuales y detalles de actividades no tienen un límite fijo de caracteres por campo. El título de una actividad sí tiene un máximo de 100 caracteres. El espacio total lo limita el navegador: MDN indica que `localStorage` suele estar limitado a 5 MiB por sitio, aunque el comportamiento puede variar según el navegador y el dispositivo. Para diarios muy extensos, descarga copias desde **Copias y restauración** con regularidad y guárdalas en un lugar privado.

## Publicación y seguridad

GitHub Pages sirve la página estática por HTTPS. El proyecto no tiene backend, cuentas ni sincronización en la nube. El enlace es público para cualquiera que lo reciba. Puedes cambiar textos y estilos editando `index.html`; los recursos visuales están en `assets`.
