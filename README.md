# MADescargas

Un navegador que detecta el vídeo que estás viendo y lo descarga, en el PC y en el móvil. También baja solo el audio, listas de reproducción, archivos y torrents, con una cola que se pausa y sigue por donde iba.

**Aplicación gratuita para Windows y Android desarrollada por [Masoft.es](https://masoft.es)**

- **Windows 0.8.4:** [instalador](https://github.com/MaSoft/MADescargas/releases/download/escritorio-v0.8.4/MADescargas_Setup_v0.8.4.exe) · [ejecutable único](https://github.com/MaSoft/MADescargas/releases/download/escritorio-v0.8.4/MADescargas_v0.8.4.exe)
- **Android 0.9.4:** [APK](https://github.com/MaSoft/MADescargas/releases/download/android-v0.9.4/MADescargas-0.9.4.apk)

Más información y los manuales también en [masoft.es](https://masoft.es/descargas.html#madescargas).

![MADescargas en el ordenador y en el móvil](capturas/01-portada-portada.webp)

Descarga solo lo que tengas derecho a descargar: las condiciones de muchas páginas lo limitan o lo prohíben. MADescargas no quita protecciones anticopia (DRM). El móvil y el PC se sincronizan por la Wi-Fi, emparejados con un código QR y cifrado; sin cuentas ni servidores de Masoft. Usa ffmpeg (GPL v3 en el PC, LGPL 2.1 en el móvil): sus licencias y dónde conseguir su código fuente están en el manual, en el aviso legal.

## Windows 0.8.4

**Windows 10 / 11 · 64 bits** · [Página de la versión](https://github.com/MaSoft/MADescargas/releases/tag/escritorio-v0.8.4)

- **Instalador:** [`MADescargas_Setup_v0.8.4.exe`](https://github.com/MaSoft/MADescargas/releases/download/escritorio-v0.8.4/MADescargas_Setup_v0.8.4.exe) · 85,8 MB · SHA-256 `5aa0b5129358f6f4d7b1d97a45c74da98f1025328def6c10d7f747f7404986f6`
- **Ejecutable único:** [`MADescargas_v0.8.4.exe`](https://github.com/MaSoft/MADescargas/releases/download/escritorio-v0.8.4/MADescargas_v0.8.4.exe) · 122,8 MB · SHA-256 `adbab975b47fea44ee05f193ce140d8d12f524bd0b3b2fe4bb9dccecad9a8934`

### Qué hace

- Navegador propio con pestañas, favoritos e historial, basado en el motor de Microsoft Edge.
- Detecta el vídeo al reproducirlo: archivos, emisiones por trozos (HLS y DASH) y vídeos dentro de marcos de otra web.
- Calidad a elegir entre las que ofrece cada vídeo, o solo el audio en MP3, M4A, OPUS, FLAC o WAV.
- Descargar un enlace: se pega, dice qué hay y se eligen nombre, carpeta y calidad.
- Listas de reproducción enteras a la cola, en su propia subcarpeta.
- Archivos normales y torrents (enlaces magnet y archivos .torrent) en la misma cola.
- Varias descargas a la vez, con pausa y reanudación, también después de cerrar el programa.
- Bloqueo de publicidad, de ventanas que se abren solas y de saltos a otras webs.
- Filtros que limpian los nombres y una carpeta propia para cada página.
- Contraseñas guardadas en una caja fuerte cifrada por Windows con tu cuenta.
- Sincronización con el móvil por la Wi-Fi: favoritos, contraseñas y ajustes, emparejada por QR y cifrada.

### Requisitos

| | |
|---|---|
| Sistema | Windows 10 u 11 de 64 bits |
| Navegador | Microsoft Edge WebView2, que viene con Windows 10 y 11 |
| Instalación | Instalador para tu usuario, sin permisos de administrador, o ejecutable único que se copia y se abre; no hace falta instalar nada más. |
| Espacio | El de los vídeos; mientras se descarga en alta calidad, cerca del doble de lo que ocupa el vídeo. |
| Con el móvil | PC y móvil en la misma Wi-Fi; permitir MADescargas en el cortafuegos de Windows (redes privadas). |

### Capturas

| | |
|---|---|
| ![Navegador](capturas/02-pc-pc_navegador.webp)<br>**Navegador.** El vídeo detectado sale en la franja de abajo, con su calidad y el botón Descargar. | ![Descargas](capturas/03-pc-pc_descargas.webp)<br>**Descargas.** La cola con el estado, el avance, la velocidad y lo que falta de cada descarga. |
| ![Descargar un enlace](capturas/04-pc-pc_enlace.webp)<br>**Descargar un enlace.** Una lista de reproducción y un torrent, ya analizados. | ![Filtros de nombre](capturas/05-pc-pc_nombres.webp)<br>**Filtros de nombre.** Lo que se quita solo del nombre de cada descarga y cómo empieza. |
| ![Carpeta según la página](capturas/06-pc-pc_carpetas.webp)<br>**Carpeta según la página.** Lo que se descarga desde cada web va a su propia carpeta. |    |

## Android 0.9.4

**Android 13 o superior** · [Página de la versión](https://github.com/MaSoft/MADescargas/releases/tag/android-v0.9.4)

- **APK:** [`MADescargas-0.9.4.apk`](https://github.com/MaSoft/MADescargas/releases/download/android-v0.9.4/MADescargas-0.9.4.apk) · 75,5 MB · SHA-256 `7330faf9642f11b19d13380b7039203d7661599f64a0e295d26ed741d3ab2bff`

### Qué hace

- Navegador con pestañas que detecta el vídeo al reproducirlo y pregunta la calidad o el formato de audio.
- Bloqueo de anuncios y de ventanas que se abren solas, con un botón en la barra.
- «Descargar con MADescargas» desde Compartir de cualquier app; los enlaces magnet se abren directamente.
- Listas de reproducción, archivos normales y torrents en la misma cola.
- Las descargas siguen con la app cerrada, con un aviso que enseña la velocidad y las pausa.
- Audio en MP3, M4A, OPUS, FLAC o WAV.
- Carpeta a elegir en todo el móvil y una propia para cada página.
- Enviar a PC: al descargar se elige si se baja en el móvil o en el PC, que usa sus carpetas y sus nombres.
- Contraseñas cifradas; para verlas o copiarlas se pide el bloqueo de pantalla.
- Sincronización con uno o varios PC por la Wi-Fi: favoritos, contraseñas y ajustes, emparejada por QR y cifrada.

### Requisitos

| | |
|---|---|
| Sistema | Android 13 o superior, de 64 bits (arm64) |
| Espacio | Unos 80 MB para la app, más lo que se descargue. |
| Permisos | Notificaciones, para el aviso de las descargas, y acceso a los archivos, para guardar en la carpeta que elijas. |
| Con el PC (opcional) | MADescargas abierta en el PC y los dos en la misma Wi-Fi. |
| Instalación | Se descarga el APK en el móvil y se abre; Android pide permiso para instalar aplicaciones de esa fuente. |
| Actualizar | La versión nueva se instala encima de la anterior sin perder nada. |

### Capturas

| | |
|---|---|
| ![Navegador](capturas/07-movil-navegador.webp)<br>**Navegador.** La página de inicio con los favoritos y la lista de calidades al descargar un vídeo. | ![Descargas](capturas/08-movil-descargas.webp)<br>**Descargas.** La cola y lo que se puede hacer con cada descarga. |
| ![Enlaces y favoritos](capturas/09-movil-enlace.webp)<br>**Enlaces y favoritos.** Una lista de reproducción analizada y las páginas favoritas. | ![Ajustes y sincronización](capturas/10-movil-sincronizar.webp)<br>**Ajustes y sincronización.** Las secciones de Ajustes y los PC emparejados. |

## Aviso

Gratuita y sin garantía de ningún tipo: lee el aviso legal del manual antes de usarla. Descarga solo lo que tengas derecho a descargar; el uso que se haga de la aplicación y de lo descargado es responsabilidad de quien la usa.
