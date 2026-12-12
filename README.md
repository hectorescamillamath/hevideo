<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Video"></p>

<h1 align="center">HE Video — Manual de uso</h1>

<p align="center">Editor de video y audio de escritorio para Windows · versión 0.4.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/hevideo/raw/main/descargas/HE-Video-0.4.1.zip"><b>⬇ Descargar HE Video 0.4.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Video es un editor de video y audio propio. Se organiza como los editores profesionales (Premiere, DaVinci, CapCut): **biblioteca de medios**, **vista previa**, **panel de propiedades** y **línea de tiempo con varias pistas**. Exporta video **MP4** o audio **MP3, WAV o M4A**.

![Interfaz de HE Video](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [La pantalla de trabajo](#2-la-pantalla-de-trabajo)
3. [Importar y añadir medios](#3-importar-y-añadir-medios)
4. [Pistas](#4-pistas)
5. [Editar clips](#5-editar-clips) · [Transiciones y fundido cruzado](#transiciones-y-fundido-cruzado)
6. [Audio](#6-audio)
7. [Transformar: posición, escala y opacidad](#7-transformar-posición-escala-y-opacidad)
8. [Máscaras](#8-máscaras)
9. [Lienzo del proyecto](#9-lienzo-del-proyecto)
10. [Exportar](#10-exportar)
11. [Guardar y abrir proyectos](#11-guardar-y-abrir-proyectos)
12. [Atajos de teclado](#12-atajos-de-teclado)
13. [Solución de problemas](#13-solución-de-problemas)
14. [Historial de versiones](#14-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Video en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- **FFmpeg** (lo instala `instalar.bat` automáticamente; también sirve si ya existe en `C:\ffmpeg`).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Video-0.4.1.zip](https://github.com/hectorescamillamath/hevideo/raw/main/descargas/HE-Video-0.4.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*. Así Windows no bloqueará los archivos del programa.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` o `Documentos` (no lo dejes dentro del .zip). Queda la carpeta **`EditorVideo`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Este archivo instala las librerías que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Video** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Actualizar a una versión nueva:** descarga el .zip nuevo y descomprímelo **encima** de la carpeta anterior, reemplazando los archivos. Tus proyectos no se pierden, porque están guardados donde tú los dejaste. Luego vuelve a ejecutar `instalar.bat`.

> Si en algún momento borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.

## 2. La pantalla de trabajo

| Zona | Para qué sirve |
|---|---|
| **Biblioteca de medios** (izquierda) | Archivos importados al proyecto y elección de la pista destino. |
| **Vista previa** (centro) | Muestra el resultado combinando todas las pistas. Debajo están los controles de reproducción, el formato del lienzo y el tiempo. |
| **Propiedades del clip** (derecha) | Cuatro pestañas, **Clip**, **Audio**, **Transformar** y **Máscara**, para el clip seleccionado. |
| **Línea de tiempo** (abajo) | Pistas de video y de audio con sus clips, la regla de tiempo y el cabezal (línea roja). |

**Ajustar el espacio:**
- **Agrandar la línea de tiempo:** arrastra hacia arriba la **barra gris** que la separa de la vista previa, o pulsa **⬍ Ampliar** (`Ctrl+L`) para darle casi toda la ventana; vuelve a pulsarlo para restaurar.
- **Pistas más altas o más bajas:** control **Alto de pistas**, `Alt` + rueda del ratón sobre la línea de tiempo, o `Ctrl+Shift+↑ / ↓`.
- Los bordes entre la biblioteca, la vista previa y las propiedades también se arrastran.
- HE Video **recuerda** la distribución y el alto de las pistas la próxima vez que lo abras. *Ver → Restablecer la distribución* vuelve a la original.

## 3. Importar y añadir medios

- **Importar:** botón *➕ Importar archivos…* (Ctrl+I) o arrastra archivos desde el Explorador a la ventana.
  Formatos de video: MP4, MOV, MKV, AVI, WEBM, M4V, WMV, MTS. Formatos de audio: MP3, WAV, M4A, AAC, OGG, FLAC, WMA, OPUS.
- **Elegir la pista destino:** usa la lista *Pista destino* que está debajo de la biblioteca.
- **Añadir:**
  - *Añadir al final de la pista* (o doble clic sobre el archivo): coloca el clip después del último clip de esa pista.
  - *Añadir en el cabezal*: coloca el clip donde está la línea roja. Es lo indicado para música, narración y superposiciones.
- Un archivo que solo tiene audio no se puede poner en una pista de video; el programa lo envía a una pista de audio.
- Si pones un video en una pista de audio, se usa solo su sonido.

## 4. Pistas

- **Añadir pistas:** botones *+ Pista de video* y *+ Pista de audio* encima de la línea de tiempo, o el menú **Pistas**.
- **Capas de video:** las pistas de video se apilan. **«Video 2» se ve encima de «Video 1»**, «Video 3» encima de las dos, y así sucesivamente. En la línea de tiempo la capa más alta aparece arriba.
- **Botones de cada pista** (en el encabezado):
  - 👁 / 🚫: muestra u oculta la imagen de una pista de video (no se exporta mientras esté oculta).
  - 🔊 / 🔇: activa o silencia el sonido de la pista.
- **Clic derecho sobre el nombre de una pista** abre más opciones: subir o bajar la capa (cambia qué se ve encima), añadir otra pista y eliminar la pista.
- Todas las pistas de audio se mezclan al exportar.

## 5. Editar clips

| Acción | Cómo |
|---|---|
| Seleccionar | Clic sobre el clip (queda con borde amarillo). |
| Mover en el tiempo | Arrastra el clip. Se pega (imán) al cabezal y a los bordes de otros clips. |
| Pasar a otra pista | Arrastra el clip hacia arriba o hacia abajo hasta una pista del mismo tipo. |
| Recortar | Arrastra el borde izquierdo o derecho del clip (el cursor cambia a ↔), o usa *Entrada / Salida* en la pestaña **Clip**. |
| Recortar en el cabezal | Ubica la línea roja y pulsa *Entrada = cabezal* o *Salida = cabezal*. |
| Dividir | Ubica el cabezal y pulsa **S** (o *✂ Dividir*). |
| Eliminar | **Supr**. Deja el espacio vacío. |
| Eliminar y cerrar hueco | **Shift+Supr**. Corre hacia la izquierda los clips siguientes de esa pista. |
| Duplicar | **Ctrl+D**. La copia se coloca al final de la misma pista. |
| Deshacer / rehacer | **Ctrl+Z / Ctrl+Y** (hasta 100 pasos). |

En la pestaña **Clip** también puedes escribir la *Posición en la línea* exacta, en segundos.

### Transiciones y fundido cruzado

Cada clip tiene una transición de **entrada** y una de **salida**, en la pestaña **Clip** → *Transiciones*:

- **Duración** (segundos): cuánto tarda el clip en aparecer o desaparecer. El sonido siempre sube o baja durante ese tiempo.
- **Efecto** (solo clips de video): cómo se ve la imagen mientras tanto.
- **Curva del sonido:** *Suave · igual potencia* (recomendada, el volumen se percibe parejo) o *Lineal*.

| Efecto | Entrada | Salida |
|---|---|---|
| **Fundido** | Aparece poco a poco (desde negro o desde lo que haya debajo). | Se desvanece. |
| **Solo sonido** | La imagen aparece de golpe; solo sube el volumen. | La imagen se corta; solo baja el volumen. |
| **Deslizar** (izquierda, derecha, arriba, abajo) | Entra deslizándose desde ese lado. | Sale por ese lado. |
| **Barrido** (4 direcciones) | Se descubre con un borde que avanza. | Se tapa con un borde que avanza. |
| **Círculo** | Un círculo que se abre desde el centro. | Un círculo que se cierra. |

En la línea de tiempo las transiciones se ven como diagonales sobre el clip; la marca ✦ indica un efecto distinto del fundido.

**⇄ Fundido cruzado** (`Ctrl+T`, botón de la barra o menú *Transiciones*): un clip se apaga mientras el siguiente aparece, en imagen y sonido.

1. Selecciona el **primer** clip (el que se va a apagar).
2. Pulsa **⇄ Fundido cruzado** y elige la duración, el efecto de imagen (disolver, deslizar, barrido o círculo) y la curva del sonido.
3. HE Video adelanta el segundo clip para que se superpongan, lo pasa a la pista de encima (o crea una), cierra el hueco que deja en su pista y ajusta los dos fundidos.

Funciona igual con dos clips de **audio** (por ejemplo, para cruzar dos músicas). Todo se puede deshacer con `Ctrl+Z` y ajustar después en la pestaña **Clip**.

**Atajos del menú Transiciones:** *Aparecer desde negro (1 s)*, *Desvanecer a negro (1 s)*, *Subir el sonido al inicio (1 s)*, *Bajar el sonido al final (2 s)* y *Quitar las transiciones del clip*.

## 6. Audio

- Cada clip muestra su **forma de onda**.
- **Volumen** de 0 a 200 % por clip (pestaña **Clip**). La vista previa llega hasta 100 %; el refuerzo por encima de 100 % se aplica al exportar.
- *🔇 Silenciar* apaga el sonido de un clip; el botón 🔇 de la pista silencia la pista completa.
- Para quitar el sonido original de un video y dejar solo música, silencia ese clip y pon la música en una pista de audio.

### Efectos de audio (pestaña Audio)

Funcionan en cualquier clip con sonido, tanto en las pistas de audio como en el sonido de los videos. En la línea de tiempo, el símbolo **♫fx** indica que el clip tiene efectos.

| Efecto | Qué hace | Cuándo usarlo |
|---|---|---|
| **Reducción de ruido** (0–100 %) | Mide automáticamente el ruido de fondo del clip y lo baja, sobre todo en las pausas entre frases. | Ventilador, nevera, zumbido eléctrico, soplido del micrófono. Empieza en 40–60 %. |
| **Filtro de voz** | Corta los graves profundos (golpes, retumbe) y el siseo muy agudo. | Grabaciones de voz y clases. |
| **Suavizar eses silbantes** | Baja las «s» y «ch» demasiado fuertes. | Micrófonos de solapa o voces muy brillantes. |
| **Compresor** | Acerca el volumen de las partes fuertes y las suaves. | Cuando a veces hablas cerca del micrófono y a veces lejos. |
| **Ecualizador** (graves, medios, agudos; ±12 dB) | Da más cuerpo (graves), más claridad a la voz (medios) o más brillo (agudos). | Ajustes finos; con ±3 dB suele bastar. |

- La reproducción normal suena **sin** efectos. Para oír el resultado, ubica el cabezal y pulsa **🎧 Escuchar 10 s con efectos**.
- *Quitar todos los efectos* deja el clip como estaba.
- Los efectos se aplican al exportar.
- Con una reducción de ruido muy alta, el final de algunas palabras puede sonar cortado. Si pasa, bájala.
- **Orden sugerido para una clase grabada:** filtro de voz → reducción de ruido 50 % → compresor → al exportar, *Normalizar el volumen final*.

## 7. Transformar: posición, escala y opacidad

En la pestaña **Transformar** de un clip de video:

- **Escala:** 100 % llena el lienzo; 50 % ocupa la mitad.
- **Posición horizontal / vertical:** desplazamiento del centro, en % del lienzo (0 = centrado).
- **Opacidad:** 100 % es opaco; los valores menores dejan ver las capas de abajo.
- Botones rápidos: *Restablecer*, *↖ PiP* y *PiP ↘* (recuadro pequeño en una esquina, tipo «imagen en imagen»).
- **Arrastra el clip directamente en la vista previa** para moverlo. El clip seleccionado se marca con un recuadro punteado.

En la línea de tiempo, el símbolo **⤢** indica que el clip está transformado.

## 8. Máscaras

Una máscara decide **qué parte del clip se ve**. Se configura en la pestaña **Máscara**; el símbolo **◐** en la línea de tiempo indica que el clip tiene una máscara.

### Máscara de forma

- **Forma:** *Rectángulo* o *Elipse / círculo*.
- **Centro horizontal / vertical, ancho y alto:** en % del clip (50 % y 50 % es el centro).
- **Borde suave:** difumina el contorno.
- **Invertir:** oculta el interior de la forma en lugar del exterior.

### Máscara de color (croma / pantalla verde)

- Activa *Quitar color de fondo* y elige el **color a quitar** (verde por defecto).
- **Tolerancia:** cuánto se parece un color al elegido para que se vuelva transparente. Súbela si quedan restos del fondo.
- **Suavidad del borde:** transición entre lo que se quita y lo que queda.

### Ejemplos

- **Tu cámara en un círculo sobre la clase:** pon la grabación de la clase en *Video 1* y tu cámara en *Video 2*. En *Video 2* usa *Máscara → Elipse* (ancho y alto parecidos) y luego *Transformar → PiP ↘*.
- **Avatar o presentador con fondo verde:** pon el clip en *Video 2* y activa el croma. Si el fondo verde no llena el cuadro, combínalo con una máscara de rectángulo para recortar los bordes.
- **Resaltar una zona (efecto reflector):** duplica el clip y pon la copia en *Video 2*, exactamente en la misma posición de la línea de tiempo. A la copia ponle una máscara de elipse sobre la zona que quieres destacar, con borde suave. Al clip de *Video 1* bájale la *Opacidad* a un 40 %. El resto de la imagen se oscurece y la zona queda iluminada.
- **Tapar una zona en negro:** pon una máscara de rectángulo sobre la zona y marca *Invertir*; esa parte del clip desaparece y queda el negro de fondo.

## 9. Lienzo del proyecto

La lista **Lienzo** (debajo de la vista previa) define la forma del video:

- 16:9 horizontal (1920×1080): YouTube y clases.
- 9:16 vertical (1080×1920): Shorts, Reels y TikTok.
- 1:1 cuadrado (1080×1080).
- 4:3 (1440×1080).

Los videos que no tienen la misma forma del lienzo se ajustan sin deformarse y el espacio sobrante queda en negro (o deja ver las capas de abajo).

## 10. Exportar

Menú **Archivo → Exportar…** (Ctrl+E):

- **Formato:** *Video MP4* (H.264 + AAC), *Audio MP3*, *Audio WAV* (sin pérdida) o *Audio M4A*.
- **Resolución:** igual que el lienzo, 1080p, 720p, 480p, vertical o cuadrado.
- **Cuadros por segundo:** 24, 25, 30 o 60.
- **Calidad:** Alta, Media o Liviana (archivo pequeño).
- **Normalizar el volumen final:** deja toda la mezcla en −16 LUFS, el volumen estándar para internet. Así tus videos suenan igual de fuertes entre sí, sin que tengas que subir o bajar el volumen a mano.

Una barra muestra el avance y puedes cancelar la exportación en cualquier momento. Al terminar, el botón *Abrir carpeta* lleva al archivo.

## 11. Guardar y abrir proyectos

- **Ctrl+S** guarda el proyecto como archivo `.vproj`. Este archivo guarda la edición, **no copia los videos**: guarda la ruta de cada archivo.
- Si mueves o renombras los videos originales, el programa avisará al abrir el proyecto.
- Puedes abrir un proyecto arrastrando el archivo `.vproj` a la ventana.
- Los proyectos de la versión 0.1 se abren sin problema: se convierten a una pista *Video 1* y una pista *Audio 1*.

## 12. Atajos de teclado

| Tecla | Acción |
|---|---|
| Barra espaciadora | Reproducir / pausar |
| ← / → | Retroceder / avanzar un cuadro |
| Inicio / Fin | Ir al inicio / al final |
| S | Dividir en el cabezal |
| Supr | Eliminar clip |
| Shift+Supr | Eliminar y cerrar hueco |
| Ctrl+D | Duplicar clip |
| Ctrl+T | Fundido cruzado con el clip siguiente |
| Ctrl+Z / Ctrl+Y | Deshacer / rehacer |
| Ctrl+I | Importar |
| Ctrl+S / Ctrl+Shift+S | Guardar / guardar como |
| Ctrl+O | Abrir proyecto |
| Ctrl+E | Exportar |
| Ctrl + rueda del ratón | Zoom en la línea de tiempo |
| Ctrl+L | Ampliar / restaurar la línea de tiempo |
| Ctrl+Shift+↑ / ↓ | Pistas más altas / más bajas |
| Alt + rueda del ratón | Alto de las pistas |
| F1 | Abrir este manual |

## 13. Solución de problemas

| Problema | Solución |
|---|---|
| *«Falta FFmpeg»* | Verifica que exista `C:\ffmpeg\bin\ffmpeg.exe`, o ejecuta `instalar.bat`. |
| `instalar.bat` dice que falló PySide6 | Abre una ventana de comandos y escribe `py -m pip install PySide6 numpy`. |
| El ícono del escritorio no abre nada | Ejecuta `iniciar.bat` para ver el mensaje de error y vuelve a crear el acceso directo con `crear_acceso_directo.bat`. |
| La vista previa va lenta con muchas capas | Es normal con 3 o más videos a la vez; la exportación no se ve afectada. Oculta temporalmente (👁) las pistas que no estés revisando. |
| La voz suena «cortada» al final de las frases | Baja la *Reducción de ruido* o desactiva el compresor. |
| El fundido cruzado deja un hueco o un tramo con los dos a todo volumen | La superposición y los fundidos deben durar lo mismo; vuelve a aplicar **⇄ Fundido cruzado**, que los ajusta solos. |
| El croma deja bordes verdes | Sube la *Tolerancia* poco a poco y luego la *Suavidad del borde*. |

## 14. Historial de versiones

### 0.4.1 — 12 de diciembre de 2026
- La línea de tiempo se puede agrandar: barra divisoria visible, botón **⬍ Ampliar** (`Ctrl+L`) y menú **Ver**.
- **Alto de pistas** ajustable (control, `Alt` + rueda o `Ctrl+Shift+↑/↓`).
- El programa recuerda la distribución de la ventana y el alto de las pistas.

### 0.4 — 12 de diciembre de 2026
- **⇄ Fundido cruzado** explícito (`Ctrl+T`): superpone el clip siguiente, lo pasa a la pista de encima y ajusta los fundidos de imagen y sonido automáticamente.
- **Efectos de transición** de entrada y de salida: fundido, solo sonido, deslizar (4 direcciones), barrido (4 direcciones) y círculo, iguales en la vista previa y al exportar.
- **Curva del sonido** suave (igual potencia) o lineal.
- La vista previa ahora también sube y baja el volumen en los fundidos.
- Menú **Transiciones** con atajos para aparecer desde negro, desvanecer a negro y subir o bajar el sonido.

### 0.3 — 10 de diciembre de 2026
- Paquete descargable para instalarlo en cualquier equipo con Windows.
- Nueva pestaña **Audio**: reducción de ruido adaptativa, filtro de voz, suavizado de eses, compresor y ecualizador de tres bandas.
- Botón **Escuchar 10 s con efectos**.
- Opción **Normalizar el volumen final** (−16 LUFS) al exportar.
- Marca ♫fx en la línea de tiempo para los clips con efectos.

### 0.2 — 10 de diciembre de 2026
- Ícono propio y acceso directo en el escritorio y el menú Inicio.
- **Pistas ilimitadas** de video (en capas) y de audio; ocultar, silenciar, reordenar y eliminar pistas.
- Clips con posición libre: se arrastran en el tiempo y entre pistas, con imán.
- Recorte arrastrando los bordes del clip.
- **Transformar:** escala, posición, opacidad y recuadro tipo PiP; arrastre en la vista previa.
- **Máscaras:** rectángulo y elipse con borde suave e inversión; croma (pantalla verde).
- Vista previa que combina todas las capas, con fundidos y máscaras.
- Formatos de lienzo: 16:9, 9:16, 1:1 y 4:3.
- *Eliminar y cerrar hueco* (Shift+Supr).

### 0.1 — 10 de diciembre de 2026
- Primera versión: una pista de video y una de audio; dividir, recortar, volumen y fundidos; exportación a MP4, MP3, WAV y M4A; deshacer y rehacer; proyectos `.vproj`.
