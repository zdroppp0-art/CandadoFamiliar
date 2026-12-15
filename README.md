# 🔒 Candado Familiar

Bloquea los celulares de tu familia por un tiempo; solo se desbloquean con tu clave.
Sin Firebase, sin cuentas, sin vincular nada. Funciona por internet (cualquier país).
**Android 5+** (huella: Android 9+).

> Uso exclusivo para los celulares de tu propia familia, con el consentimiento de cada persona (la app muestra los términos y hay que aceptarlos).

## ✨ Qué hace

- **Bloqueo remoto** de uno, varios o todos los celulares (15 min a 4 h u otro tiempo, con motivo). Sobrevive a reinicios.
- **Bloqueo fijo**: tapa cualquier app o pantalla mientras dura; solo se abren las apps permitidas, el teléfono y las llamadas.
- **Modo estudio**: solo calculadora, reloj y apps educativas.
- **Límite diario por app** y **tiempo en pantalla** de toda la familia.
- **Pedir más tiempo**: el celular bloqueado pide 15 min y el administrador aprueba o rechaza (con clave o huella).
- **Aviso de intentos de salir** (ajustes, desinstalar, modo avión…), **sirena**, **contacto de emergencia**.
- **Protegida**: no se puede desinstalar ni desactivar sin la clave (Device Owner).
- **🔄 Actualizaciones automáticas** desde GitHub Releases (ver abajo).

## 📲 Instalar en cada celular (la primera vez)

1. Quita temporalmente las cuentas (Google, Samsung, etc.). Activa la depuración USB y conecta a la PC.
2. Descarga el APK desde [**Releases**](../../releases/latest) y déjalo como `Candado_Familiar.apk` en la carpeta del proyecto (o compílalo, ver más abajo).
3. Ejecuta `tools/instalar_celular.bat` (Windows) o `tools/instalar_celular.sh` (Linux/Mac). Instala el APK y da los permisos especiales por adb (Device Owner, ajustes seguros, uso de apps, superposición, batería).
4. Abre la app: términos → nombre, número, foto y colores → permisos → teclado de clave.
5. Vuelve a poner las cuentas y, si quieres, desactiva la depuración USB.

Esto se hace **una sola vez por celular**. Las versiones siguientes se instalan solas.

## 🔄 Actualizaciones automáticas

La app consulta cada ~3 horas la **última Release** de este repositorio. Si su etiqueta (`v5.4`) es mayor que la versión instalada, descarga el `.apk` adjunto y lo instala:

- En celulares con **Device Owner** (instalados con `tools/instalar_celular`): **silencioso**, sin tocar nada. No actualiza mientras el celular está bloqueado; lo hace cuando termina el bloqueo. Al reiniciarse, la app repone el bloqueo que faltara.
- Sin Device Owner: llega una notificación «Actualización disponible» y Android pide confirmar con un toque.
- **Botón manual**: *Ajustes → Buscar actualizaciones* (también en el panel de administrador).

### Cómo publicar una versión nueva

1. En `app/build.gradle.kts` sube **las dos** líneas:
   ```kotlin
   versionCode = 9        // siempre un número MAYOR que el anterior
   versionName = "5.4"    // debe coincidir con la etiqueta de la release (sin la v)
   ```
2. Compila: `gradle assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.
3. En GitHub: **Releases → Draft a new release**.
   - *Tag*: `v5.4` (crear tag nuevo) · *Title*: `Candado Familiar 5.4`
   - En la descripción escribe las novedades (se muestran en el cuadro de actualización).
   - Arrastra el `.apk` en **Attach binaries** (cualquier nombre, por ejemplo `Candado_Familiar.apk`).
   - **Publish release** (no marques *pre-release*, ni lo dejes en borrador).
4. Listo: en unas horas todos los celulares se actualizan (o toca *Buscar actualizaciones*).

### ⚠️ Reglas para que la actualización funcione

- **Misma firma**: Android solo actualiza si el APK nuevo está firmado con la **misma clave** que el instalado. Compila siempre en la **misma PC** y haz copia de seguridad de `~/.android/debug.keystore` (Windows: `C:\Users\TU_USUARIO\.android\debug.keystore`). Si la pierdes, habría que desinstalar y reinstalar cada celular.
- **versionCode siempre mayor** que el anterior, y `versionName` igual a la etiqueta.
- **Un solo `.apk`** por release.
- La clave de la familia (`Cfg` en `Store.kt`) debe ser la misma en todas las versiones.

## 🔐 Seguridad del repositorio (importante)

El APK y `Store.kt` contienen la huella de tu clave y el `SECRET` que firma las órdenes. **Quien los consiga puede mandar órdenes de bloqueo/desbloqueo a tus celulares.** Por eso:

- Lo más seguro: **repositorio PRIVADO** + un token de solo lectura dentro del APK:
  1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate*.
  2. *Repository access*: solo este repositorio. *Permissions*: **Contents → Read-only**. Ponle la caducidad más larga posible.
  3. Pega el token en `Cfg.GH_TOKEN` (en `Store.kt`) y recompila. (Cuando venza, hay que generar otro y publicar una versión con el token nuevo; reinstala por adb si ya no se puede actualizar sola.)
- Si el repositorio es **público**, deja `GH_TOKEN = ""`, pero cambia la clave por una larga que no uses en otro lado y no subas tu `Store.kt` real (usa una copia con valores de ejemplo).
- No compartas el APK con nadie fuera de la familia.

## 🛠 Compilar

Necesitas **JDK 17** (o 21), **Gradle 8.7** y el **Android SDK** (plataforma 34).

```bash
gradle assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

## 🔑 Cambiar la clave

```bash
python3 tools/generar_clave.py NUEVA_CLAVE
```

Pega las 3 líneas en `Store.kt` (`object Cfg`) y recompila. Todos los celulares deben llevar el mismo APK.

## 📚 Más información

Funciones, permisos y notas de cada versión en [`LEEME.md`](LEEME.md).

# Creada por:

zDropp y mucho claude
