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

- **Alertas**: batería baja, intentos de salir (ajustes, desinstalar, modo avión…) y celulares sin conexión.

- **Mensajes** del administrador a uno, varios o todos, con confirmación de lectura.

- **Sirena** y **contacto de emergencia**.

- **Protegida**: no se puede desinstalar ni desactivar sin la clave (Device Owner).

- **👑 Roles y claves**: creador, administrador y usuario; clave principal, secundaria y del creador (ver abajo).

- **🔄 Aviso de actualización y actualización obligatoria**: la app abre la página de GitHub y se instala a mano (ver abajo).



👑 Roles y claves


| Rol | Qué puede |

|---|---|

| **Creador** | Todo. Ve la información de todos y decide qué ve el administrador y qué puede hacerle a su celular. Por defecto su celular solo obedece órdenes y mensajes firmados con su clave. Entra con clave, huella o rostro. |

| **Administrador** | Bloquea, desbloquea, pone límites, envía mensajes y ve lo que el creador permita. **Al creador solo le puede hacer lo que el creador permita (por defecto, nada).** |

| **Usuario** | Su propio perfil, su tiempo en pantalla y los ajustes rápidos. |



**Claves** (Panel → *Claves*):



- **Principal**: no se puede borrar. Para cambiarla se pide la **clave del creador**.

- **Secundaria**: opcional. El administrador la pone, la cambia o la quita. Vale igual que la principal.

- **Del creador (terciaria, secreta)**: entra como creador, cambia la principal y marca el celular como «del creador».



Cualquiera de las tres abre el panel. Los cambios viajan **firmados digitalmente** a todos los celulares (no se pueden falsificar con el APK). Un celular apagado más de 12 h puede perder el cambio: usa *Reenviar claves a todos*.



**Primeros pasos después de instalar**



1. Panel → Claves → *Cambiar clave del creador*: cambia la clave de fábrica por la tuya.

2. Panel → Claves → *Cambiar clave principal* (pide la del creador): escribe tu clave de siempre para activar su firma.

3. En el celular del creador: *Marcar este celular como del creador*.

4. Panel → Claves → *Permisos del administrador*: elige qué ve y qué puede hacerte.



**Huella o rostro del creador** (Panel → Claves → *Entrar con huella o rostro*): se activa una vez tecleando la clave del creador y desde entonces sirve en la pantalla de clave y en cada cuadro que la pide. La clave secreta queda cifrada con una llave del Android Keystore que solo se abre con huella o rostro de clase fuerte. Si agregas otra huella o rostro al celular, Android la invalida y hay que activarla de nuevo. Quien tenga una huella ya guardada en ese celular puede entrar como creador: guarda solo la tuya. El rostro funciona solo si tu celular lo clasifica como fuerte; si no, solo la huella.



**Si olvidas la clave del creador** (Panel → Claves → *Recuperar la clave del creador*, configurarlo antes de olvidarla). La app no tiene servidor, así que no envía correos:

- **Código por correo**: la app genera un código largo al azar y tu app de correo te lo manda a ti mismo; es lo más seguro.

- **Pregunta secreta**: tú eliges pregunta y respuesta (mínimo 8 letras). Úsala solo con una respuesta que nadie pueda adivinar.



Ambas guardan la clave cifrada solo en ese celular. Para recuperarla: pantalla de clave → *¿Olvidaste la clave del creador?*. Tras 3 intentos fallidos se bloquea (15 min, y luego más tiempo). Al recuperar, la app te hace elegir una clave nueva, y hay que volver a activar la huella y la recuperación. Sin configurar ninguna de las dos no hay recuperación: hay que generar una clave nueva con `tools/generar_clave.py --creador` y reinstalar.



🔔 Alertas


Las recibe y guarda el celular marcado como **«Mi celular»** (administrador) y el **celular del creador**.



| Alerta | Cuándo |

|---|---|

| Batería baja | Al 20 % y al 10 %, sin estar cargando. Se vuelve a armar al pasar del 25 %. |

| Intento de salir | En el momento en que se registra. |

| Sin conexión | Sin mensajes durante más de 3, 6 o 12 h (se elige). |



Se ven como notificación, en *Panel → Alertas* y en un aviso rojo arriba del panel. El celular del creador no manda alertas, salvo que él lo permita.



✉ Mensajes


*Panel → Mensajes*: escribe (hasta 300 caracteres), elige **Todos** o hasta 20 personas y mira quién lo leyó. También hay un botón en el detalle de cada persona.



Quien lo recibe ve una notificación, la bandeja, el botón *Mensajes* del inicio y «✉ N mensajes» en la pantalla de bloqueo.



El administrador no puede escribirle al creador ni recibe su «leído», salvo que el creador lo permita.



👁 Permisos del administrador


Los decide el creador en *Panel → Claves → Permisos del administrador*. Se guardan con la clave del creador y se envían firmados a todos.



**Lo que ve de la familia:** tiempo en pantalla, historial, número y modelo, batería, cada tipo de alerta y la sección Mensajes.



**Lo que puede hacerle al celular del creador** (todo apagado por defecto): bloquearlo, desbloquearlo y aprobar sus pedidos, límites por app, sirena, contacto de emergencia, mensajes, ver su tiempo en pantalla, ver su historial y recibir sus alertas. Lo que no se permite, el celular del creador lo ignora aunque la orden llegue.



El celular del creador ve todo, incluidos los mensajes que envía el administrador.



> El límite lo aplica la app en pantalla y en las notificaciones. Los datos viajan a todos los celulares **sin cifrar** (van firmados), así que alguien con conocimientos técnicos podría leerlos.



📶 Consumo de mensajes (ntfy.sh)


La versión gratis permite unos 250 mensajes por día por conexión a internet, compartidos entre todos los celulares de la casa. La app manda un latido cada 1 h y el tiempo en pantalla cada 3 h; el historial, al cambiar o cuando se pide. Un celular apagado más de 12 h puede perder mensajes y órdenes.



📲 Instalar en cada celular (la primera vez)


1. Quita temporalmente las cuentas (Google, Samsung, etc.). Activa la depuración USB y conecta a la PC.

2. Descarga el APK desde [**Releases**](../../releases/latest) y déjalo como `Candado_Familiar.apk` en la carpeta del proyecto (o compílalo, ver más abajo).

3. Ejecuta `tools/instalar_celular.bat` (Windows) o `tools/instalar_celular.sh` (Linux/Mac). Instala el APK y da los permisos especiales por adb (Device Owner, ajustes seguros, uso de apps, superposición, batería).

4. Abre la app: términos → nombre, número, foto y colores → permisos → teclado de clave.

5. Vuelve a poner las cuentas y, si quieres, desactiva la depuración USB.



Esto se hace **una sola vez por celular**. Las versiones siguientes se instalan solas.



🔄 Actualizaciones (a mano desde GitHub)


La app consulta cada ~1 hora (y al abrirse) la **última Release** de este repositorio. Si su etiqueta (`v5.6`) es mayor que la versión instalada:



- Llega una notificación «Actualización disponible» y el botón *Buscar actualizaciones* (Ajustes y panel) muestra las novedades.

- **La app no descarga ni instala nada por su cuenta.** El botón **Abrir GitHub** abre la página `releases/latest` en el navegador.

- **Actualización obligatoria**: mientras no se instale la versión nueva no se puede usar el panel, las claves ni los mensajes. El bloqueo, el desbloqueo con clave, las llamadas de emergencia y la sirena siguen funcionando. Si la actualización no se puede instalar, el creador puede omitirla 1 hora con su clave.

- Con el celular bloqueado no se puede abrir el navegador: se actualiza cuando termina el bloqueo.



**Qué hacer en la página de GitHub** (la app lo explica también en pantalla):



1. Baja hasta **Assets** y toca **Candado_Familiar.apk** para descargarlo.

2. Cuando termine, ábrelo desde la notificación de descarga (o desde Descargas) y toca **Instalar**. Si Android lo pide, permite instalar apps desde ese navegador.

3. Abre Candado Familiar otra vez.



Si el repositorio es privado, GitHub pide iniciar sesión en esa página.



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

git tag v5.6

git push origin v5.6

```



(o desde GitHub: *Releases → Draft a new release → crear tag `v5.6` → Publish*).



El texto de la release sale de `NOTAS_RELEASE_5_6.md` (el archivo de la etiqueta, con puntos cambiados por guiones bajos) y es lo que los celulares muestran al actualizar. Si no existe, GitHub genera las notas con los cambios.



GitHub compila, firma con tu clave y publica la release con el APK adjunto (pestaña *Actions* para ver el progreso, ~5 min). Los celulares la detectan en menos de una hora o al abrir la app.

`versionName` sale de la etiqueta y `versionCode` sube solo; no tienes que editar nada.



> Publica siempre desde GitHub Actions. Un APK compilado en tu PC tiene `versionCode 11` y no podría reemplazar a uno publicado por Actions.



**Manual (sin Actions):** sube `versionCode` y `versionName` en `app/build.gradle.kts`, ejecuta `gradle assembleDebug` y adjunta el APK a una release a mano.



⚠️ Reglas para que la actualización funcione


- **Misma firma**: Android solo instala la actualización si el APK nuevo está firmado con la **misma clave** que el instalado. Usa siempre la misma clave (el secret de Actions o la de tu PC) y haz copia de seguridad de `~/.android/debug.keystore` (Windows: `C:\Users\TU_USUARIO\.android\debug.keystore`). Si la pierdes, habría que desinstalar y reinstalar cada celular.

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



Alertas y mensajes (5.4)
- **Alertas** (solo en el celular marcado como «Mi celular»): batería al 20% y 10%, intentos de salir y celulares sin conexión hace más de 3, 6 o 12 h. El celular del creador no envía ni genera alertas.

- **Mensajes**: Panel → Mensajes, a todos o a personas, con «Leído por / Sin leer». Un celular apagado más de 12 h no recibe el mensaje.

- **Menos tráfico en ntfy.sh**: latido cada 1 h, tiempo en pantalla cada 3 h, historial al cambiar o al pedirlo.

- Los celulares que ya aceptaron los términos no los vuelven a ver: avisa a la familia de las alertas nuevas.



Qué ve el administrador (lo decide el creador)
- Panel → Claves → «Qué ve el administrador» (o en el panel, entrando como creador). Se guarda con la clave del creador y se envía firmado a todos.

- El celular marcado como del creador ve todo: recibe las alertas y los pedidos de tiempo, y anota los mensajes que envía el administrador.

- El límite lo aplica la app en pantalla y en las notificaciones; los datos viajan igual a todos los celulares, sin cifrar.

