## Compilar

Necesitas Android Studio, con su JDK, y Android SDK 37.

```bash
git clone https://github.com/IkerASierraR/Promedios.git
cd Promedios
./gradlew assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/`.

## Probar

```bash
./gradlew check                            # unitarias, seguridad y lint
./gradlew :data:connectedDebugAndroidTest  # base de datos en un celular o emulador
```

En Windows, `check` omite las pruebas de `:data` y lo avisa, porque el sistema puede bloquear el SQLite de Robolectric. En Linux, macOS y CI sí se incluyen.

## Firmar en tu PC

Crea `keystore.properties` en la raíz. Git lo ignora.

```properties
storeFile=C:/ruta/a/tu/clave.jks
storePassword=...
keyAlias=...
keyPassword=...
```

```bash
./gradlew assembleRelease bundleRelease
```

> [!IMPORTANT]
> Todas las versiones deben firmarse con la misma clave. Con otra, Android no permite instalar encima. Nunca subas el `.jks` al repositorio.

## GitHub Actions

| Flujo | Cuándo corre | Qué hace |
|---|---|---|
| `ci.yml` | Cada push y pull request | Compila y ejecuta `check` |
| `release.yml` | Al subir un tag `v*` | Valida la versión, prueba y firma el APK y el AAB |

`release.yml` necesita cuatro secretos: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` y `KEY_PASSWORD`. Sin ellos se detiene antes de firmar.

## Publicar una versión

1. Sube `versionCode` y `versionName` en `app/build.gradle.kts`.
2. Actualiza `CHANGELOG.md`.
3. Crea el tag con el mismo nombre de la versión, por ejemplo `v2.1`.
4. Adjunta el APK firmado en [Releases](https://github.com/IkerASierraR/Promedios/releases).
