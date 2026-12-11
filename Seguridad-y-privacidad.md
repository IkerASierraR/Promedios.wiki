## Tus datos

- Se guardan solo en tu celular. No hay cuentas, anuncios ni analítica de la app.
- La app no tiene permiso de internet.
- Las copias de seguridad de Android están desactivadas. Si desinstalas la app o cambias de celular, las notas no se pueden recuperar.
- Las fotos se leen en el celular. La copia temporal de la cámara se borra al terminar.

## Qué se comprueba

Estas pruebas corren con `./gradlew check` sobre la configuración de release:

- El manifest final no pide internet y solo tiene los permisos conocidos.
- Las reglas de copia de seguridad excluyen todo.
- Desde fuera solo se puede abrir `MainActivity`.
- El `FileProvider` solo expone la foto temporal.
- R8 está activo y el código no escribe en el registro del sistema.
- Los textos con comillas, SQL o Unicode se guardan tal cual.

## Permisos que verás en el APK

`WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED` y `FOREGROUND_SERVICE` vienen de WorkManager, que actualiza los widgets.

## Reportar un problema de seguridad

Abre un [issue](https://github.com/IkerASierraR/Promedios/issues) sin incluir datos personales ni detalles que permitan aprovechar el fallo.
