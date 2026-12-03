# ORVEX V1.7.8 — persistencia y diagnóstico de llamadas

Base: ORVEX V1.7.7 adjuntado por el usuario. Se conserva el resto del proyecto.

## Cambios

- Se aumenta `versionName` a `1.7.8` y `versionCode` a `33`.
- La orden crítica de llamada confirmada se guarda con `SharedPreferences.commit()` antes de anunciar la confirmación. Si Android no confirma la escritura, ORVEX cancela la automatización y avisa al usuario.
- La fecha de vencimiento de la acción `CONTINUAR` también se persiste antes de publicar la notificación. Si falla, no se publica una acción que luego no podría validarse.
- Se elimina la vigencia anterior de notificación al crear una orden nueva, evitando reutilizar accidentalmente un vencimiento viejo.
- La validación de `WakeAndLaunchActivity` ahora registra qué condición falló (orden armada, identificador coincidente, marca de tiempo, vencimiento y tiempo restante). No registra el UUID, el teléfono ni el nombre del contacto.

## Límites y pruebas

- Se mantiene la protección de Android: WhatsApp no se abre mientras el teléfono siga bloqueado; el usuario debe desbloquear y pulsar CONTINUAR.
- El registro de `PendingIntent.send()` no se interpreta como prueba de que Android haya mostrado la actividad.
- Estas modificaciones mejoran la persistencia y permiten identificar la causa concreta de un rechazo. No se puede declarar resuelto el comportamiento en segundo plano hasta probar la APK en el dispositivo real (Redmi 12C / Android 14 / HyperOS).
