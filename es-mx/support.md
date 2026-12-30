# Soporte

[Dictofon · HTML](https://artemleonich.github.io/dictofon-support/es-mx/support.html)

Activa el teclado de voz en tu iPhone, importa un mensaje de audio y revisa la memoria que necesitas para generar resúmenes. Contacta a soporte.

[Cómo encontrar una palabra en una reunión grabada](https://artemleonich.github.io/dictofon-support/es-mx/support.html#find)

[Exportar subtítulos en SRT o VTT](https://artemleonich.github.io/dictofon-support/es-mx/support.html#captions) · [¿Qué se sincroniza con iCloud?](https://artemleonich.github.io/dictofon-support/es-mx/privacy.html#icloud)

## Teclado de voz

En Configuración → General → Teclado → Teclados agrega Dictofon y permite el acceso total. Inicia la sesión de voz en Dictofon, vuelve al chat y elige el teclado con el globo. Si no aparece, prueba en una nota normal. Algunos campos y apps bloquean teclados externos. Pulsa Detener al terminar.

Vista previa · 3.3.0 (35) En Dictofon 3.3.0, permite el uso del micrófono y las actividades en vivo. Con el bloqueo de la app desactivado, agrega Dictate Anywhere al Centro de control. Selecciona el teclado Dictofon en el chat, activa el control y cierra el Centro de control. Espera a que empiece a escuchar. Haz una pausa entre frases y toca Stop al terminar.

## Requisitos

iOS o iPadOS 26 o posterior. Interfaz en inglés, ruso y chino simplificado. 25 idiomas europeos sin conexión. Se necesitan varios GB de espacio. Paquete opcional de unos 630 MB. Los resúmenes de IA y el chat locales requieren 8 GB de RAM como mínimo y la app abierta.

En Dictofon para Apple Watch, toca el botón de grabación para empezar y vuelve a tocarlo para terminar. Cuando la grabación llegue al iPhone enlazado, abre allí la nota y revisa el texto.

Para transcribir una grabación en chino en el iPhone, selecciona chino como idioma de transcripción y descarga Whisper si se solicita. También puedes usar Apple Speech si tu dispositivo lo ofrece para chino.

## Cómo encontrar una palabra en una reunión grabada

1. Pide permiso antes de grabar. Añade un marcador cuando se mencione la fecha de entrega. Detén la grabación y espera la transcripción. Para el ruso, elige GigaAM 4 y prueba una frase sin conexión.

2. Abre la nota, toca la lupa y escribe parte del nombre. Usa las flechas para cambiar de coincidencia. Toca la frase para escuchar quién aceptó la tarea y para cuándo. Si el nombre está mal escrito, busca una palabra cercana.

3. Corrige el texto antes de compartirlo como PDF o Markdown. Para usar el resumen o el chat, deja Dictofon abierto en un dispositivo con al menos 8 GB de RAM. Comprueba las fechas antes de enviar tareas a Recordatorios.

Revisa también las posibles tareas y toca «To Reminders» debajo de la lista. Si se solicita, permite el acceso y comprueba las fechas en la lista predeterminada de Recordatorios.

El idioma de la interfaz y el del reconocimiento son independientes.

![Dos resultados para «макеты» (bocetos). El primero lleva al segundo 0:04 del ejemplo.](https://artemleonich.github.io/dictofon-support/assets/search-ru.png)

Ejemplo en ruso · Vista previa · Simulador de iPad · 3.3.0 (34) · RU · Dos resultados para «макеты» (bocetos). El primero lleva al segundo 0:04 del ejemplo.

03:06 · GigaAM 4 · RU · Mac 1.2 (5)

## ¿La visita era a las 10:15 o a las 10:50?

Escribimos una charla ficticia de museo y generamos 3 min 6 s de voz en ruso. Probamos en Mac el código de transcripción, búsqueda y subtítulos de la versión preliminar. La prueba no incluye el micrófono del iPhone.

La hora correcta, 10:15, se repite en 2:12. A las 10:50 se refiere el ejemplo de error en 2:04. Busca «Орлов» para encontrar al responsable en 0:36 y 2:21. De doce planos para diez personas sobran dos.

> 01:35 · ~~на основание~~ → **на основании** одного наблюдения

En 1:35 el sistema falló en la terminación de una palabra rusa. La corregimos tras revisar el guion. Este SRT reparte el tiempo por igual entre las frases, así que las marcas son aproximadas.

[Guion · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/reference-ru.txt)

[Transcripción inicial · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/transcript-raw.txt)

[Una corrección · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/corrected-once.txt)

[Subtítulos de ejemplo · SRT](https://artemleonich.github.io/dictofon-support/assets/lesson/lecture.srt)

## Exportar subtítulos en SRT o VTT

Espera a que termine la transcripción. Abre la nota, pulsa «…» y elige la opción de exportar. Selecciona SRT o VTT, confirma y guarda el archivo en Archivos.

Compara el primer subtítulo y el último con el audio. Si no hay marcas de tiempo por intervención, Dictofon estima los tiempos por frase. Corrige cualquier desfase en un editor de subtítulos.

[¿La visita era a las 10:15 o a las 10:50?](https://artemleonich.github.io/dictofon-support/es-mx/support.html#lecture)

macOS 26+

## Reuniones y participantes

En el Mac, abre las reuniones y busca la grabación en la lista. Comprueba quién habló y qué dijo. Para procesar en el dispositivo, mantén desactivados los servicios externos.

En la nota del iPhone, toca Compartir y comprueba que se incluya el archivo de audio antes de enviarlo al Mac. En Dictofon para Mac, elige «Transcribe File…» y selecciona el audio.

![Reuniones y participantes · Dictofon](https://artemleonich.github.io/dictofon-support/assets/meetings-en.png)

Reuniones y participantes · Vista previa · macOS · 1.2 (5) · EN

Vista previa · iOS 3.3.0 (35)

## ¿Qué pasa con el micrófono al pausar?

Toca el icono del teclado arriba a la derecha en la pantalla de grabación. Si hace falta, se abrirá la configuración. Para hacer una pausa, toca el centro del teclado mientras dictas. Tras 45 segundos de silencio, el dictado se pausa solo.

Durante esta pausa, el micrófono puede seguir encendido hasta 10 minutos. Lo que digas entonces no se guarda ni se transcribe. La última frase puede terminar de procesarse.

Toca el triángulo del teclado para continuar. Toca Stop para apagar el micrófono de inmediato. Al pausar desde el centro de control también se apaga.

[Pausa con el micrófono encendido. Botón para continuar en el centro y Stop arriba a la derecha.](https://artemleonich.github.io/dictofon-support/es-mx/guides/offline-voice-keyboard-iphone.html#microphone)

## Preguntas

### ¿Cómo activo el dictado?

En Configuración → General → Teclado → Teclados agrega Dictofon y permite el acceso total. Inicia la sesión de voz en Dictofon, vuelve al chat y elige el teclado con el globo. Si no aparece, prueba en una nota normal. Algunos campos y apps bloquean teclados externos. Pulsa Detener al terminar. En Dictofon 3.3.0, permite el uso del micrófono y las actividades en vivo. Con el bloqueo de la app desactivado, agrega Dictate Anywhere al Centro de control. Selecciona el teclado Dictofon en el chat, activa el control y cierra el Centro de control. Espera a que empiece a escuchar. Haz una pausa entre frases y toca Stop al terminar.

### ¿Qué archivos puedo abrir?

Abre audio, vídeo y mensajes Ogg/Opus guardados desde Telegram o WhatsApp. Exporta audio, TXT, PDF, Markdown y subtítulos SRT o VTT.

### ¿Cómo verifico un resumen?

Pregunta qué se decidió y pasa del resumen a la frase original para verificarlo. Envía tareas a Recordatorios de Apple.

### ¿Qué datos necesita el equipo de soporte?

Indica el dispositivo, las versiones del sistema y la app, los pasos y el resultado. No envíes grabaciones privadas, transcripciones, contraseñas ni códigos.

## Contactar a soporte

Indica el dispositivo, las versiones del sistema y la app, los pasos y el resultado. No envíes grabaciones privadas, transcripciones, contraseñas ni códigos.

[hoodoos-runaway5l@icloud.com ↗](mailto:hoodoos-runaway5l@icloud.com)

Desarrollador · Artem Leonov · iOS 26+ · iPadOS 26+ · watchOS 26+ · macOS 26+ · App Store · iOS 3.2.1 · 2026-12-29 · Vista previa · iOS 3.3.0 (35) · Mac 1.2 (5)

[Ver en el App Store](https://apps.apple.com/mx/app/id6755906319)
