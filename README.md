🔒 Candado Familiar


Bloquea los celulares de tu familia por un tiempo; solo se desbloquean con tu clave.

Sin Firebase, sin cuentas, sin vincular nada. Funciona por internet (cualquier país).

**Android 5+** (huella: Android 9+).



> Uso exclusivo para los celulares de tu propia familia, con el consentimiento de cada persona (la app muestra los términos y hay que aceptarlos).



✨ Qué hace


- **Bloqueo remoto** de uno, varios o todos los celulares (15 min a 4 h u otro tiempo, con motivo). Sobrevive a reinicios.

- **Bloqueo fijo**: tapa cualquier app o pantalla mientras dura; solo se abren las apps permitidas, el teléfono y las llamadas.

- **Modo estudio**: solo calculadora, reloj y apps educativas.

- **Límite diario por app** y **tiempo en pantalla** de toda la familia.

- **Pedir más tiempo**: el celular bloqueado pide 15 min y el administrador aprueba o rechaza (con clave o huella).

- **Aviso de intentos de salir** (ajustes, desinstalar, modo avión…), **sirena**, **contacto de emergencia**.

- **Protegida**: no se puede desinstalar ni desactivar sin la clave (Device Owner).

- **👑 Roles y claves**: creador, administrador y usuario; clave principal, secundaria y del creador (ver abajo).

- **🔄 Actualizaciones automáticas** desde GitHub Releases (ver abajo).



👑 Roles y claves


| Rol | Qué puede |

|---|---|

| **Creador** | Todo. Su celular queda protegido: solo obedece órdenes firmadas con su clave. |

| **Administrador** | Bloquea, desbloquea, pone límites, ve el tiempo en pantalla y el historial de la familia. **No puede hacerle nada al creador.** |

| **Usuario** | Su propio perfil, su tiempo en pantalla y los ajustes rápidos. |



**Claves** (Panel → *Claves*):



- **Principal**: no se puede borrar. Para cambiarla se pide la **clave del creador**.

- **Secundaria**: opcional. El administrador la pone, la cambia o la quita. Vale igual que la principal.

- **Del creador (terciaria, secreta)**: entra como creador, cambia la principal y marca el celular como «del creador».



Cualquiera de las tres abre el panel. Los cambios viajan **firmados digitalmente** a todos los celulares (no se pueden falsificar con el APK). Un celular apagado más de 12 h puede perder el cambio: usa *Reenviar claves a todos*.



**Primeros pasos después de instalar la 5.4**



1. Panel → Claves → *Cambiar clave del creador*: cambia la clave de fábrica por la tuya.

2. Panel → Claves → *Cambiar clave principal* (pide la del creador): escribe tu clave de siempre para activar su firma.

3. En el celular del creador: *Marcar este celular como del creador*.



Si pierdes la clave del creador no hay recuperación: hay que generar una nueva con `tools/generar_clave.py --creador` y reinstalar.



📲 Instalar en cada celular (la primera vez)


1. Quita temporalmente las cuentas (Google, Samsung, etc.). Activa la depuración USB y conecta a la PC.

2. Descarga el APK desde [**Releases**](../../releases/latest) y déjalo como `Candado_Familiar.apk` en la carpeta del proyecto (o compílalo, ver más abajo).

3. Ejecuta `tools/instalar_celular.bat` (Windows) o `tools/instalar_celular.sh` (Linux/Mac). Instala el APK y da los permisos especiales por adb (Device Owner, ajustes seguros, uso de apps, superposición, batería).

4. Abre la app: términos → nombre, número, foto y colores → permisos → teclado de clave.

5. Vuelve a poner las cuentas y, si quieres, desactiva la depuración USB.



Esto se hace **una sola vez por celular**. Las versiones siguientes se instalan solas.



🔄 Actualizaciones automáticas


La app consulta cada ~3 horas la **última Release** de este repositorio. Si su etiqueta (`v5.4`) es mayor que la versión instalada, descarga el `.apk` adjunto y lo instala:



- En celulares con **Device Owner** (instalados con `tools/instalar_celular`): **silencioso**, sin tocar nada. No actualiza mientras el celular está bloqueado; lo hace cuando termina el bloqueo. Al reiniciarse, la app repone el bloqueo que faltara.

- Sin Device Owner: llega una notificación «Actualización disponible» y Android pide confirmar con un toque.

- **Botón manual**: *Ajustes → Buscar actualizaciones* (también en el panel de administrador).



Cómo publicar una versión nueva (automático, con GitHub Actions)


**Configuración, una sola vez:**



1. Convierte tu clave de firma a texto. En Windows (PowerShell):

```powershell

[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.android\debug.keystore")) | Set-Clipboard

```

2. En GitHub: *Settings → Secrets and variables → Actions → New repository secret*.

Nombre: `DEBUG_KEYSTORE_B64` · Valor: pega lo copiado.



**Cada versión nueva:**



```bash

git tag v5.4

git push origin v5.4

```



(o desde GitHub: *Releases → Draft a new release → crear tag `v5.4` → Publish*).



GitHub compila, firma con tu clave y publica la release con el APK adjunto (pestaña *Actions* para ver el progreso, ~5 min). Los celulares la detectan en unas horas o al tocar *Buscar actualizaciones*.

`versionName` sale de la etiqueta y `versionCode` sube solo; no tienes que editar nada.



> Publica siempre desde GitHub Actions. Un APK compilado en tu PC tiene `versionCode 8` y no podría reemplazar a uno publicado por Actions.



**Manual (sin Actions):** sube `versionCode` y `versionName` en `app/build.gradle.kts`, ejecuta `gradle assembleDebug` y adjunta el APK a una release a mano.



⚠️ Reglas para que la actualización funcione


- **Misma firma**: Android solo actualiza si el APK nuevo está firmado con la **misma clave** que el instalado. Usa siempre la misma clave (el secret de Actions o la de tu PC) y haz copia de seguridad de `~/.android/debug.keystore` (Windows: `C:\Users\TU_USUARIO\.android\debug.keystore`). Si la pierdes, habría que desinstalar y reinstalar cada celular.

- **versionCode siempre mayor** que el anterior (con Actions es automático).

- **Un solo `.apk`** por release.

- El `SECRET` (`Cfg` en `Store.kt`) debe ser el mismo en todas las versiones; las claves se cambian desde la app.



🔐 Seguridad del repositorio (importante)


El APK y `Store.kt` contienen la huella de tu clave y el `SECRET` que firma las órdenes. **Quien los consiga puede mandar órdenes de bloqueo/desbloqueo a tus celulares.** Por eso:



- Lo más seguro: **repositorio PRIVADO** + un token de solo lectura dentro del APK:

1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate*.

2. *Repository access*: solo este repositorio. *Permissions*: **Contents → Read-only**. Ponle la caducidad más larga posible.

3. Pega el token en `Cfg.GH_TOKEN` (en `Store.kt`) y recompila. (Cuando venza, hay que generar otro y publicar una versión con el token nuevo; reinstala por adb si ya no se puede actualizar sola.)

- Si el repositorio es **público**, deja `GH_TOKEN = ""`, pero cambia la clave por una larga que no uses en otro lado y no subas tu `Store.kt` real (usa una copia con valores de ejemplo).

- No compartas el APK con nadie fuera de la familia.



🛠 Compilar


Necesitas **JDK 17** (o 21), **Gradle 8.7** y el **Android SDK** (plataforma 34).



```bash

gradle assembleDebug

```



El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.



🔑 Cambiar la clave


```bash

python3 tools/generar_clave.py NUEVA_CLAVE # principal

python3 tools/generar_clave.py --creador OTRA_CLAVE # creador

```



(También se cambian desde la app, sin recompilar.) Pega las líneas en `Store.kt` (`object Cfg`) y recompila. Todos los celulares deben llevar el mismo APK.



📚 Más información


Funciones, permisos y notas de cada versión en [`LEEME.md`](LEEME.md).

