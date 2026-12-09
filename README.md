<p align="center">
  <img src="fox_logo.png" alt="Logo de EasyIPTV" width="180" />
</p>

# EasyIPTV

Aplicación Android nativa para televisión IPTV en directo, centrada en Google TV Streamer 4K y compatible con móviles Android 8 o posteriores. Disponible en español, catalán e inglés.

La interfaz sigue el idioma de Android; desde Android 13 también declara estos tres idiomas en los ajustes de idioma por aplicación. El formulario web elige el idioma del navegador, independientemente del idioma de la TV, incluidos los mensajes del servidor. El inglés es el idioma de respaldo. Los nombres proporcionados por el proveedor se conservan.

## Uso

1. Instala el APK y abre EasyIPTV. Si no hay una cuenta completa (URL, usuario y contraseña), se abre directamente la configuración por QR. **Configurar manualmente** permite introducirla en el propio dispositivo.
2. Introduce el servidor, con protocolo y puerto si procede, el usuario y la contraseña. Si el proveedor solo ofrece HTTP, confírmalo en el formulario.
3. La aplicación valida la cuenta, descarga grupos y canales, y guarda una copia cifrada para abrir la biblioteca sin volver a descargarla.
4. Selecciona un canal. En TV, usa el mando: OK para reproducir, mantener OK para marcar o quitar favoritos y CH +/− para cambiar de canal. También hay botones de cambio dentro del reproductor y una estrella para favoritos.
5. En **Reproducción**, ajusta la reserva entre 30 y 120 segundos, el modo de estabilidad, HLS/TS y el diagnóstico. Los cambios de HLS/TS requieren actualizar la lista.

Durante la reproducción, la pantalla permanece encendida también mientras carga el búfer o recupera la conexión. Al pausar o salir vuelve al comportamiento normal de Android.

En móvil y tableta, el menú **☰** junto al logo abre **Cuenta y ajustes**, con las opciones de cuenta, reproducción, configuración remota, recuperación y actualización de canales. En **Reproducción**, la primera opción es **Aceleración por hardware**, activada por defecto. Pulsa **Guardar** para aplicarla a la siguiente reproducción. En TV se accede desde **Reproducción** en la barra lateral.

- **Móvil:** desliza hacia arriba/abajo sobre el vídeo para subir/bajar el volumen multimedia. Desliza hacia derecha/izquierda para avanzar/retroceder una pista de audio; al llegar al extremo vuelve a la otra punta. Un toque sigue mostrando los controles.
- **Google TV:** con los controles ocultos, derecha/izquierda recorre las pistas de audio. OK muestra los controles, donde las flechas navegan normalmente. El volumen se controla con los botones de volumen del mando.
- Solo se recorren pistas de audio compatibles. Una indicación breve muestra el volumen o la pista elegida; si solo hay una pista, se informa sin interrumpir la reproducción.

No incluye cuentas ni canales. Esta versión trabaja con una cuenta Xtream y televisión en directo; no incluye todavía EPG, VOD, series, grabación, listas M3U independientes ni reproducción en segundo plano.

## Grupos, favoritos y recientes

El logo abre **Acerca de EasyIPTV**: en TV, sube desde «Todos los canales» y pulsa OK; en móvil, toca el logo. Muestra la foto centrada de Victor Bautista, el enlace a https://bauber.xyz, la versión y la fecha y hora de compilación del APK (zona Europe/Madrid, con CET/CEST). La marca temporal se genera durante la compilación y permanece fija en ese APK. «Volver» o Atrás regresa a la biblioteca.

La app abre en **Recientes**, que muestra los últimos 50 canales que han comenzado a reproducirse, del más reciente al más antiguo y sin duplicados. Incluye los cambios de canal del reproductor; seleccionar un canal que no llega a reproducirse no lo añade. El historial persiste entre aperturas y se migra si «Recuperar acceso» cambia el servidor y encuentra los mismos canales. Mantener OK sobre una fila la quita de Recientes inmediatamente, sin confirmación y sin cambiar su estado de favorito; vuelve a aparecer si se reproduce otra vez. En **Favoritos**, mantener OK desmarca el canal y lo quita de esa sección. En los demás listados, mantener OK alterna el favorito; la estrella permite hacerlo también en Recientes.

En **Grupos**, la estrella de cada fila permite marcar un **grupo favorito**. Cada grupo recién marcado se coloca primero; los demás favoritos lo siguen en orden de marcado, y después aparecen los grupos no favoritos alfabéticamente. El orden se conserva al cerrar la app; los favoritos de versiones anteriores se mantienen. OK sobre la fila abre el grupo; la estrella y mantener OK permiten marcarlo o desmarcarlo sin confirmación. Los favoritos de grupos son independientes de los favoritos de canales. En TV, el selector de grupos muestra dos columnas navegables con el mando; en móvil y tableta conserva una columna.

En TV, **Favoritos**, **Recientes** y los canales de un **grupo** se muestran en dos columnas navegables con el mando. **Todos los canales** conserva una columna; en móvil y tableta se mantiene una columna para facilitar el uso táctil.

Los nombres de canal que no caben se desplazan lateralmente. En TV solo se anima la fila enfocada, también si el foco está en su estrella. En móvil se animan las filas visibles; al salir de pantalla se detienen. El título del reproductor también puede desplazarse.

El catálogo mantiene índices por grupo e identificador, preparados en segundo plano al cargar o actualizar. Cambiar de grupo reutiliza la lista del índice y actualiza las filas visibles sin calcular diferencias entre miles de canales eliminados. La búsqueda trabaja sobre la sección elegida y descarta las peticiones pendientes que ya han sido sustituidas.

La prueba Android `LibraryNavigationTest` reproduce el cambio desde 18.800 canales a un grupo de 100. El cálculo anterior con `ListAdapter`/`DiffUtil` tardaba 872–1.213 ms en el emulador de desarrollo; al sustituirlo por un cambio directo de lista tardó 34–37 ms, y con el índice 15–21 ms. Son mediciones del emulador hasta aplicar el listado, no una garantía de latencia en todos los dispositivos. La prueba mantiene un límite amplio de 1 segundo para detectar una regresión. Eliminar o cambiar de cuenta borra su historial y sus favoritos.

## Configurar desde un móvil u ordenador

En TV selecciona **Configurar desde móvil** con el mando. En móvil/tableta está en **Cuenta y ajustes → Configurar desde otro dispositivo**. La ventana muestra un **QR de acceso directo**, la IP local actual, el puerto (8090 o uno libre si está ocupado) y un código de seis cifras como alternativa.

La misma ventana se abre automáticamente al iniciar sin una cuenta completa, y al eliminarla. Con una cuenta configurada se entra en Recientes. Si se sale de la app durante la configuración, se cierra el servidor y al volver se genera otro QR. También se puede cerrar la ventana y configurar manualmente desde Cuenta.

1. Conecta el teléfono u ordenador a la misma red Wi-Fi/Ethernet.
2. Escanea el QR con la cámara del teléfono: abre la dirección correcta y entra automáticamente, sin escribir el código.
3. Sigue el asistente: **usuario → contraseña → servidor y puerto opcional, con casilla HTTP → URL de recuperación**. Esta última viene precargada con `https://gtspro.net/domain_release_gts2oct.php` y se puede editar. «Atrás» conserva lo escrito; cada paso valida sus campos antes de avanzar.
4. Pulsa **Finalizar y guardar**. Solo entonces se envían los datos: EasyIPTV valida la cuenta, descarga los canales y guarda la cuenta y la recuperación juntas. Cierra la ventana de configuración en la TV cuando termine.

Como alternativa al QR, abre la dirección mostrada, por ejemplo `http://192.168.1.197:8090`, e introduce el código de seis cifras. El asistente está pensado para móvil: un paso visible cada vez, botones grandes, progreso y avance desde el teclado.

La web y sus estilos están incluidos en la APK: JavaScript vanilla, Tailwind, Basecoat y cuatro iconos Lucide. No usa un CDN. El servidor solo funciona durante esa sesión visible de hasta 10 minutos, enlazado a la IP privada IPv4 de Wi-Fi/Ethernet. Se cierra al salir, caducar o cambiar la red. No abre puertos del router ni publica la IP en Internet. El formulario utiliza HTTP local, un PIN temporal, limitación de intentos y comprobaciones de origen/Host. Nunca devuelve las credenciales guardadas. Si falla la nueva cuenta, conserva la anterior.

El QR se genera localmente, sin servicios externos ni permiso de cámara en la TV. Incluye una clave aleatoria de 192 bits en el fragmento del enlace: el navegador la elimina de la dirección y del historial antes de autenticar la sesión, y solo la mantiene en memoria. No contiene las credenciales IPTV, no se devuelve en las respuestas del servidor y no funciona en otra sesión. Al cerrar la ventana, cambiar de red o cumplirse los 10 minutos, el QR deja de ser válido; el código manual sigue disponible si no se puede escanear.

La dirección se elige únicamente entre redes físicas no VPN: Android puede marcar un túnel VPN también como Wi-Fi o Ethernet. La selección excluye explícitamente esos túneles y no cambia la red que utiliza la reproducción IPTV. Si una VPN bloquea por política el acceso a la LAN, su configuración de acceso local sigue siendo aplicable.

### Recuperar acceso

Si el proveedor cambia de servidor, pulsa **Recuperar acceso** en el menú lateral de TV, en **Cuenta y ajustes** del móvil o en la página web local. Usa el usuario y la contraseña de la cuenta que ya está guardada en la app; no hay otro formulario de credenciales.

En la web puedes editar y guardar la **URL de recuperación**. Se guarda en el último paso del asistente; para modificarla después o recuperar una cuenta existente, despliega **Gestionar el acceso ya guardado**. La app envía exclusivamente `username` y `password` mediante POST a esa URL HTTPS. El botón usa la URL guardada y se desactiva mientras haya cambios de URL pendientes de guardar. La consulta se hace al pulsarlo, sin consultas automáticas al servicio.

La respuesta HTML se analiza como datos con jsoup; nunca se muestra ni se ejecutan sus scripts. Se extraen el nuevo servidor, usuario y contraseña del bloque de resultado (o de su enlace M3U). Si falta únicamente la contraseña, se conserva la actual. Se valida la cuenta Xtream y se descargan sus canales antes de guardar el cambio de forma atómica; un fallo conserva la cuenta anterior. Se trasladan favoritos y último canal cuando hay una correspondencia de ID o nombre/grupo inequívoca.

La recuperación no sigue redirecciones con credenciales, limita el HTML a 512 KiB y evita consultas simultáneas o clics repetidos durante cinco segundos. Un servidor devuelto por HTTP requiere permitirlo en la configuración web; se mantiene permitido por defecto si la cuenta actual ya usa HTTP. La URL y este ajuste se guardan cifrados junto a la cuenta. Las pruebas utilizan respuestas ficticias y nunca envían credenciales reales al servicio de recuperación.

## Reproducción y rendimiento

- Kotlin y vistas Android con RecyclerView, índices del catálogo y búsqueda en segundo plano. Sin WebView, Compose, publicidad, analítica, descarga de logos por canal ni reproductores simultáneos.
- Media3 1.11.1 con ExoPlayer, HLS, DASH y MPEG-TS, decodificadores de la plataforma, SurfaceView y MediaSession. La resolución y los formatos reproducibles dependen del dispositivo y del canal.
- **Aceleración por hardware**, activada por defecto: da prioridad a los decodificadores de vídeo acelerados disponibles, conservando las alternativas de Media3 si falla la inicialización. Desactivada utiliza el orden de Android. No añade códecs externos; el diagnóstico muestra el nombre del decodificador que realmente se inició y si es hardware o software. Audio, requisitos de vídeo seguro y tunneling conservan la selección de Media3.
- Búfer objetivo de 30–120 s, por defecto 60 s. En TV, el perfil inicial prioriza estabilidad: arranque con 5 s y recuperación con 10 s, solicitando mayor distancia al directo en streams adaptativos. En móvil se conserva el arranque rápido con 1 s y recuperación con 3 s. Los ajustes guardados por el usuario se respetan.
- El objetivo de tiempo **no garantiza** una reserva de ese tamaño: la ventana del servidor y el presupuesto de memoria pueden limitarla. El presupuesto de muestras comprimidas es una cuarta parte del memory class de Android, entre 16 y 96 MiB. No representa un límite duro de la memoria total de la aplicación. Por ejemplo, 120 s a 15 Mbit/s necesitan aproximadamente 225 MB de vídeo comprimido.
- Sin búfer de retroceso. Al salir del reproductor se liberan sesión, decodificadores, conexión y callbacks.
- Reintentos internos de Media3 y reconexión externa con espera progresiva de 1–30 s y pequeño jitter. Una sola reconexión pendiente, reinicio de la espera tras 30 s de reproducción estable y cancelación al pausar, cambiar de canal o salir.
- No se descarta un búfer sano por perder la red. Recuperación al volver la conexión, al salir de la ventana del directo o si una emisión no avanza durante 25 s.
- El monitor distingue las suspensiones de reproducción de Android de los bloqueos: no reconecta por perder temporalmente el foco de audio. Antes de ejecutar un reintento por bloqueo vuelve a comprobar el progreso, evitando reiniciar una emisión recuperada. La descarga de datos solo pospone la detección mientras el reproductor está cargando, no cuando debería estar reproduciendo.
- Mientras el vídeo avanza a pantalla completa con los controles ocultos, el monitor sigue activo pero no formatea ni actualiza los textos de estado. Se evita releer todos los ajustes cada segundo; el diagnóstico sigue disponible cuando se activa.
- Errores HTTP 401/403/404/410 y formatos incompatibles requieren intervención; no se reintentan indefinidamente. El botón Reconectar permite volver a probar.
- Tunneling opcional, desactivado por defecto: requiere pruebas específicas de dispositivo, códec y proveedor.

La reserva y el modo estable ayudan ante interrupciones de red, pero no reparan bloques ya codificados en la señal ni aumentan su calidad original. Se mantiene la adaptación de calidad de Media3; forzar la máxima calidad podría agotar el búfer. La mejora de pixelación debe comprobarse con el canal y el dispositivo afectados.

## Datos locales

Credenciales y URLs de reproducción se guardan en una única instantánea AES-256-GCM, con clave en Android Keystore y escritura atómica. Las actualizaciones fallidas conservan el catálogo anterior. La instantánea vive en `noBackupFilesDir`; se excluyen también las preferencias de las copias y transferencias. Favoritos y ajustes no contienen las URLs ni las credenciales.

HTTP está disponible por compatibilidad con proveedores antiguos y requiere confirmación en el formulario. No ofrece confidencialidad de transporte. La descarga de la API no sigue redirecciones a otro origen. El cliente procesa JSON secuencialmente y limita las respuestas a 24 MB y el catálogo a 25.000 canales.

