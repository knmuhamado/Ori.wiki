# Tercera versión (final) del Caso de Negocio

## Sección 6. Viabilidad del Proyecto 

### Análisis 

El análisis de viabilidad de el proyecto considera dos dimensiones: técnica y operativa, evaluadas con la información acumulada a lo largo del proyecto.

**Viabilidad técnica.** El proyecto fue construido sobre un stack tecnológico maduro y gratuito (Flutter con `geolocator`, `flutter_map`, `flutter_tts`, `flutter_compass` e integración nativa con TalkBack), apoyado en datos cartográficos propios del campus EAFIT empaquetados como assets (`campus_eafit.geojson`, `campus_eafit.mbtiles` y un grafo de rutas en JSON). Durante el Sprint 1 se validó el MVP completo con pruebas funcionales, en el Sprint 2 se ampliaron funcionalidades y se incorporó una estrategia de pruebas multinivel (unitarias, integración y E2E), y en el Sprint 3 las pruebas de usabilidad con integrantes de la Fundación Waima confirmaron que las funcionalidades críticas operan correctamente con usuarios reales dentro del campus. Los hallazgos detectados —adaptación a tamaños de fuente accesibles, etiquetado para TalkBack, notificación háptica y sonora al llegar al destino, y mejoras de orientación— fueron corregidos y revalidados. Adicionalmente, los riesgos altos identificados en el Sprint 2 (GPS, APIs externas, TTS, seguridad) cuentan con mitigaciones efectivas implementadas, y el despliegue mediante APK firmado es suficiente para el alcance académico del proyecto.

**Viabilidad operativa.** El equipo está conformado por cinco integrantes con roles definidos, trabajando bajo Scrum con ceremonias documentadas, Git Flow y análisis estático con `flutter_lints`. En el plano financiero, el presupuesto pre-operación de 12.460.000 COP y el costo operativo de 1.275.000 COP/mes en costos fijos más 750 COP por usuario/mes son sostenibles bajo un modelo de patrocinio institucional. El proyecto ya cuenta con la Fundación Waima como aliado activo para validación continua, y las universidades y organizaciones de inclusión se identifican como patrocinadores potenciales. Las limitaciones actuales —alcance circunscrito a EAFIT, distribución por APK en lugar de Google Play— son consecuencias deliberadas del alcance académico y no obstáculos estructurales.

El análisis demuestra que el proyecto es viable tanto técnica como operativamente: el producto existe, funciona, fue validado con el público objetivo, y dispone de un equipo, un modelo de costos y aliados que permiten sostenerlo.

### Conclusión 

**El proyecto es viable.** La conclusión es coherente con el análisis de viabilidad y costo-beneficio: con una inversión inicial, el producto entrega un beneficio social directo —movilidad autónoma, segura y digna para personas con discapacidad visual dentro del campus universitario— que no es cubierto por alternativas generalistas (Google Maps) ni por soluciones especializadas internacionales (Lazarillo, BlindSquare).

Para hacerlo real más allá del alcance académico, se requiere: Implementar las mejoras propuestas para un futuro, publicar la aplicación en Google Play Console, formalizar convenios de patrocinio con la Universidad EAFIT, 4U y la Fundación Waima, concretar el registro de propiedad intelectual previsto, y ampliar la validación con una muestra mayor de usuarios y un piloto en una segunda universidad. Cumpliendo con estas acciones, el proyecto puede transitar de manera ordenada desde un MVP académico validado hacia un producto sostenible y escalable.

# Resultados Pruebas de Usabilidad

## Ejecución de pruebas de usabilidad 

Link del protocolo ejecutado: https://drive.google.com/file/d/19b6sc9s9vXg2vFcWMgU3EuEngvWa0pQi/view?usp=sharing

Link con evidencias del encuentro: https://drive.google.com/drive/folders/1cTZeZEluuABJPByR76CQTEmeS4BqeGXq

Link con análisis Sprint 2:https://github.com/knmuhamado/Ori/wiki/Sprint-2#protocolo-pruebas-de-usabilidad

### Correcciones realizadas a partir de las pruebas de usabilidad

En primer lugar, es importante aclarar que el protocolo de pruebas de usabilidad, los hallazgos iniciales y las hipótesis evaluadas fueron documentados previamente durante el Sprint 2 en la Wiki del proyecto.

En dicha iteración se realizaron pruebas con usuarios pertenecientes al público objetivo de la aplicación, permitiendo identificar problemas críticos relacionados con accesibilidad, navegación y retroalimentación durante el recorrido dentro del campus universitario.

Por esta razón, durante el Sprint 3 el enfoque principal estuvo orientado a corregir los problemas detectados durante la ejecución de las tareas asociadas a cada hipótesis planteada en el protocolo de usabilidad. Asimismo, se realizaron nuevas validaciones dentro del campus para comprobar que las soluciones implementadas respondieran correctamente a las necesidades identificadas durante las pruebas anteriores.

El primer problema identificado fue que la interfaz gráfica no se adaptaba correctamente cuando el usuario tenía configurado un tamaño de fuente superior al predeterminado del sistema. Esto ocasionaba que algunos botones y elementos importantes quedaran ocultos fuera de la pantalla, afectando directamente la accesibilidad de la aplicación.

Para solucionar este inconveniente, se implementó un componente responsive que permite adaptar dinámicamente el tamaño de textos e íconos según las dimensiones y configuraciones de accesibilidad del dispositivo. Además, considerando que los participantes utilizaban diferentes modelos de celulares Android, se realizaron pruebas mediante emuladores en Android Studio utilizando distintos tamaños y resoluciones de pantalla. La historia asociada a esta corrección es: [BUG][HU-01] No se adapta el texto a la pantalla.

El segundo problema encontrado correspondía a que varios íconos de la interfaz no estaban correctamente etiquetados para TalkBack, por lo que el lector de pantalla no interpretaba adecuadamente algunos botones y elementos visuales. En ciertos casos, TalkBack reproducía mensajes poco útiles o innecesarios, como “punto, punto, punto”, generando ruido auditivo y dificultando la navegación para los usuarios.

Como solución, se ajustaron las etiquetas accesibles de los componentes principales de la interfaz para que TalkBack identificara correctamente cada opción disponible. De esta forma, los botones ahora son leídos mediante nombres claros y descriptivos, como “Parqueaderos”, “Opciones” o “Categorías”, eliminando elementos decorativos innecesarios dentro de la lectura por voz. La historia asociada a esta solución es: [BUG][HU-01] Íconos no etiquetados para TalkBack no se leen correctamente.

El tercer problema, considerado el más crítico durante las pruebas, fue que la aplicación no emitía ninguna notificación cuando el usuario llegaba al destino final. Esto generó una situación de desorientación importante, ya que el participante William no logró identificar si efectivamente había llegado al lugar indicado o si debía continuar avanzando. Este hallazgo fue especialmente relevante debido a que afecta directamente la confianza del usuario durante la navegación y la percepción de seguridad dentro del recorrido.

Para abordar este problema, se incorporaron diferentes mecanismos de retroalimentación orientados a mejorar la experiencia de navegación. En primer lugar, se añadieron patrones de vibración asociados a las instrucciones y eventos importantes del recorrido. Adicionalmente, cuando TalkBack se encuentra activado, la aplicación reproduce mensajes de voz claros indicando que el usuario ha llegado a su destino y que la navegación ha finalizado correctamente. También se agregó la opción de repetir la última instrucción emitida por la aplicación para reforzar la orientación durante el trayecto. La historia asociada a esta mejora es: [BUG][HU-07] No se activa vibración al llegar al destino.

El cuarto problema identificado fue que, en determinados momentos, la ubicación reportada por la aplicación no coincidía con la posición real del usuario dentro del campus. Esta situación aumentó la incertidumbre del participante al finalizar el recorrido y afectó la confianza en las instrucciones de navegación.

Como respuesta a este hallazgo, se realizaron mejoras en el sistema de orientación y recalculación de rutas. Ahora la aplicación intenta detectar cuando el usuario se desvía del recorrido esperado y recalcula automáticamente la ruta para corregir la navegación. Asimismo, se ajustó la lógica de orientación inicial para mejorar la precisión de las instrucciones desde el comienzo del trayecto. La historia asociada a esta corrección es: [BUG][HU-10] No detecta correctamente la orientación al inicio de la ruta.

Adicionalmente, las pruebas permitieron identificar nuevas oportunidades de mejora relacionadas con tutoriales accesibles, soporte multi-campus, mejoras en navegación y ampliación de funcionalidades administrativas. Debido a su complejidad y alcance, estas funcionalidades fueron planteadas como historias de usuario para futuras iteraciones del proyecto y un posible Sprint 4 hipotético.


### Protocolo 

-¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas? 

Sí. Las tareas fueron ejecutadas de acuerdo con lo definido en el protocolo de pruebas de usabilidad y con los usuarios previamente seleccionados para la actividad. Además, durante las pruebas se respetó el enfoque planteado inicialmente: acompañar al usuario únicamente por motivos de seguridad y evitar intervenir directamente en las decisiones de navegación para no alterar los resultados obtenidos.

-¿Se reclutaron y utilizaron participantes que representen al público objetivo definido? 

Sí. La actividad se realizó con integrantes de la Fundación Waima y su representante, quienes corresponden al público objetivo definido para la aplicación: personas con discapacidad visual usuarias de dispositivos Android y sin conocimiento previo del campus universitario donde se realizaron las pruebas.

Esto permitió validar la aplicación en un contexto más cercano al uso real esperado y obtener observaciones relacionadas directamente con accesibilidad, orientación espacial y navegación autónoma.

-¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo? 

Sí. Las preguntas permitieron obtener información relevante sobre la experiencia de cada participante, identificar los principales problemas encontrados durante el recorrido y comprender mejor las necesidades de accesibilidad y orientación dentro de la aplicación.
Asimismo, las respuestas obtenidas ayudaron a validar parcialmente algunas hipótesis y a detectar nuevas oportunidades de mejora relacionadas con la cantidad de instrucciones de navegación, la claridad de la retroalimentación sonora y la interacción con TalkBack.


### Resultado

-¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)? 

Durante las pruebas se recopilaron principalmente observaciones, errores detectados, comentarios sobre satisfacción y percepciones generales de uso. Asimismo, se registraron dudas, momentos de desorientación, problemas relacionados con accesibilidad y observaciones sobre el comportamiento de la navegación dentro del campus.

Sin embargo, se identificó como oportunidad de mejora la falta de métricas más precisas relacionadas con el tiempo de recorrido. Para futuras iteraciones, se propone realizar comparaciones entre el tiempo estimado por integrantes del equipo y el tiempo empleado por los usuarios durante la navegación. Aunque ambos contextos de uso son diferentes, esta métrica permitiría obtener información adicional sobre la efectividad y claridad de las rutas generadas por la aplicación.

También se propone incorporar mediciones más exactas mediante cronómetros y métricas de éxito por tarea, de forma que las próximas pruebas permitan realizar comparaciones cuantitativas adicionales sobre accesibilidad y desempeño de la aplicación.


-¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes? 

Sí. Los resultados fueron documentados en la Wiki del proyecto y los problemas identificados fueron registrados dentro del backlog como bugs prioritarios para corregir durante este Sprint. Posteriormente, se realizaron pruebas adicionales dentro del campus universitario con el fin de validar que las soluciones implementadas funcionaran correctamente tanto con TalkBack activado como sin él.

Las conclusiones obtenidas fueron coherentes con la información recopilada durante las pruebas y permitieron priorizar los problemas que más afectaban la experiencia de navegación y accesibilidad de los usuarios. En particular, se identificó que la ausencia de retroalimentación al llegar al destino y los errores de orientación eran los hallazgos más críticos, debido a que afectan directamente la confianza del usuario durante el recorrido.

### Relación entre resultados y backlog

Los hallazgos identificados durante las pruebas de usabilidad fueron registrados dentro del backlog del proyecto como bugs e historias de usuario orientadas a mejorar la accesibilidad y la experiencia de navegación de la aplicación.

Los problemas considerados críticos para la interacción de usuarios con discapacidad visual fueron priorizados y corregidos durante el Sprint 3. Entre ellos se encuentran la adaptación de la interfaz a tamaños de texto accesibles, el etiquetado correcto de componentes para TalkBack, la incorporación de retroalimentación háptica y sonora al finalizar una ruta, y las mejoras en la orientación y recalculación de navegación.



# Manual de usuario

Este manual está dirigido a las personas con discapacidad visual que usan **Ori** (también identificada en el código como CampusGuía EAFIT) para desplazarse de forma autónoma dentro del campus de la Universidad EAFIT, así como a sus acompañantes, familiares o personal universitario que deseen apoyar su uso.

Ori es una aplicación móvil para Android, gratuita, compatible con **TalkBack**, que combina **GPS, instrucciones por voz, vibración y un mapa cartográfico del campus** para guiar al usuario paso a paso desde su ubicación actual hasta cualquier destino dentro de EAFIT.

Lectura recomendada: este manual está pensado para leerse con un lector de pantalla. Los títulos están organizados jerárquicamente para que puedas navegar por encabezados.

## 1. Antes de empezar

### Requisitos del dispositivo
- Celular Android con sistema operativo Android 8 o superior.
- GPS activado.
- Motor de **texto a voz (TTS)** instalado y configurado en español (Google Text-to-Speech viene preinstalado en la mayoría de dispositivos Android; si falta, puede descargarse gratis desde Play Store).
- Vibración disponible (recomendado, no obligatorio).
- Conexión a internet (recomendado al primer uso para descargar la dirección por voz; los mapas del campus vienen incluidos en la aplicación y funcionan sin conexión).
- TalkBack activado si eres usuario de lector de pantalla. Ori también funciona sin TalkBack: en ese caso, las instrucciones se entregan por voz a través del altavoz del teléfono y por vibración.

> Nota: Ori funciona **solo en orientación vertical** (retrato). Aunque rotes el teléfono, la pantalla se mantiene en vertical para garantizar una experiencia consistente.

### Instalación
Ori se distribuye actualmente mediante un **APK firmado**. Para instalarla:

1. Descarga el APK desde el enlace proporcionado por el equipo del proyecto.
2. Acepta la instalación de aplicaciones desde fuentes desconocidas si el sistema lo solicita (Ajustes → Seguridad → Instalar apps desconocidas).
3. Toca el archivo descargado e instala normalmente.
4. Abre la aplicación buscando el ícono **CampusGuía** o **Ori** en tu menú de aplicaciones.

### Configuración recomendada de TalkBack
Antes de usar Ori se recomienda:
- Tener TalkBack activado (Ajustes → Accesibilidad → TalkBack).
- Ajustar la velocidad de habla a tu preferencia personal.
- Verificar que el motor de voz del sistema esté en español.

## 2. Video tutorial

Como complemento a este manual, el equipo preparó el video tutorial.

Con talkback

https://github.com/user-attachments/assets/ac44a216-713f-4e06-9c6a-5c05c4be867b

Sin talkback

https://github.com/user-attachments/assets/86e562ed-36ba-4044-a374-7c1f2f673802

## 3. Primer uso: tutorial, validación, bienvenida y permisos

La primera vez que abras Ori, la aplicación te llevará por cuatro pantallas en este orden:

1. **Tutorial inicial** — te explica cómo funciona la app.
2. **Validación de compatibilidad** — comprueba que tu dispositivo cumple con los requisitos.
3. **Pantalla de bienvenida** — confirma que estás listo para empezar.
4. **Pantalla de permisos** — pide acceso a la ubicación y al micrófono.

A partir de la segunda vez que abras la aplicación, Ori se saltará automáticamente las pantallas que ya hayas completado y te llevará directo a la pantalla principal.

### 3.1 Tutorial inicial

El tutorial se adapta automáticamente según si tienes **TalkBack** (o VoiceOver) activado o no.

**Modo accesible (TalkBack/VoiceOver encendido):**

- Verás una sola pantalla con todo el contenido del tutorial en un bloque continuo. TalkBack lo lee a su propio ritmo, sin interferencias.
- En la esquina superior derecha encontrarás el botón **"Saltar"** (toca dos veces para cerrar el tutorial e ir a la app).
- Al final de la pantalla está el botón verde **"Cerrar tutorial"**.

**Modo animado (sin TalkBack):**

- El tutorial avanza solo, paso por paso, con voz propia.
- Cada paso muestra una barra de progreso *"Paso X de 6"* en la parte superior.
- En la esquina superior derecha tienes el botón **"Saltar"** disponible en cualquier momento.
- Al terminar los 6 pasos aparecen dos botones:
  - **"Repetir tutorial"** — vuelve a empezar desde el primer paso.
  - **"Terminar tutorial"** — cierra el tutorial y continúa con la app.

**Contenido de los 6 pasos del tutorial:**

1. **Bienvenida** — qué es CampusGuía y cuánto dura el tutorial.
2. **Compatibilidad con tu lector de pantalla** — confirma que funciona con TalkBack y VoiceOver, y recuerda el gesto de "tocar dos veces para activar".
3. **Cómo empezar** — explica que verás los tres lugares más cercanos al llegar a la pantalla principal.
4. **Explorar más destinos** — cómo buscar por categorías (bloques, baños, cafeterías, etc.).
5. **Guía por voz durante el recorrido** — qué instrucciones recibirás y cuándo vibrará el teléfono.
6. **Listo para empezar** — qué pasa si te alejas del camino o pierdes GPS.

> ¿Quieres ver el tutorial de nuevo más adelante? En la pantalla de bienvenida (sección 3.3) toca el botón **"Ayuda"** y elige **"Repetir tutorial"**.

### 3.2 Validación de compatibilidad

Después del tutorial, Ori revisa que tu celular tenga todo lo necesario para funcionar correctamente. La pantalla se llama **"Validando..."** y comprueba cuatro componentes:

| Componente | ¿Es crítico? | Qué pasa si no está disponible |
|------------|--------------|--------------------------------|
| **GPS** | Sí | Bloquea la app y muestra el botón **"Reintentar"** después de pedirte activar el GPS. |
| **Voz (TTS)** | Sí | Bloquea la app y te pide instalar Google Text-to-Speech desde Play Store en español. |
| **Vibración** | No | Advertencia: continuarás sin retroalimentación háptica. |
| **TalkBack** | No | Advertencia: la app sigue funcionando, pero la experiencia es menos accesible. |

TalkBack irá anunciando el resultado de cada chequeo: *"GPS correcto. Voz correcta. Vibración correcta. TalkBack activado."*

Tres escenarios posibles:

- **Todo en orden:** Ori anuncia *"Tu dispositivo es completamente compatible con CampusGuía. Continuando automáticamente."* y avanza solo en 2 segundos.
- **Solo advertencias** (vibración o TalkBack faltantes): aparece el botón **"Continuar a permisos"**. Toca dos veces para seguir.
- **Falla crítica** (GPS o TTS): se abre un cuadro de diálogo *"Componentes necesarios no disponibles"* con un botón **"Reintentar"** que vuelve a ejecutar la validación cuando hayas corregido el problema.

> Esta pantalla **solo aparece la primera vez**. Si la pasaste correctamente, las siguientes veces Ori la omite.

### 3.3 Pantalla de bienvenida

Cuando termines la validación, llegas a la pantalla de bienvenida. TalkBack anunciará automáticamente:

> *"Bienvenido a CampusGuía. Aplicación de navegación para el campus universitario EAFIT. El botón Iniciar navegación se encuentra al centro de la pantalla."*

La pantalla contiene tres elementos principales, en este orden de lectura:

1. **Título de la aplicación** — *"CampusGuía"*.
2. **Botón "Iniciar navegación"** — al centro de la pantalla. Toca dos veces para comenzar.
3. **Botón "Ayuda"** — debajo. Toca dos veces para abrir un diálogo con instrucciones breves y la opción **"Repetir tutorial"**.

Pista para acompañantes: el fondo es azul oscuro con buen contraste; el botón principal es azul medio con un ícono de "play".

### 3.4 Pantalla de permisos

Después de tocar "Iniciar navegación", Ori abre la pantalla de **Permisos necesarios** y solicita en orden:

1. **Ubicación** — necesaria para conocer dónde estás dentro del campus y para guiarte por los caminos y edificios con instrucciones precisas de a dónde girar.
2. **Micrófono** — necesario si deseas decir tu destino con tu voz en lugar de seleccionarlo de la lista.

Pasos:

1. Toca dos veces el botón **"Conceder permisos"**.
2. Cuando Android muestre el cuadro de diálogo de **Ubicación**, elige **"Permitir solo mientras se usa la aplicación"**.
3. Cuando aparezca el cuadro de **Micrófono**, elige **"Permitir"** si quieres usar comandos de voz, o **"Denegar"** si no piensas usarlos (la app seguirá funcionando).
4. Cuando ambos permisos hayan sido procesados, el botón cambia a **"Iniciar navegación"** (verde, si concediste todo) o **"Continuar (limitado)"** (naranja, si denegaste alguno). Tócalo dos veces para continuar.

Notas importantes:
- Si bloqueas un permiso por accidente, puedes activarlo después desde **Ajustes del teléfono → Aplicaciones → CampusGuía → Permisos**.
- Una vez aceptados los permisos, Ori **no volverá a mostrarte esta pantalla**: la próxima vez que abras la aplicación irá directo a la pantalla principal.

## 4. Pantalla principal

Una vez que los permisos están listos, accedes a la pantalla principal. TalkBack anunciará:

> *"Pantalla principal de CampusGuía. Siete categorías disponibles."*

La pantalla está organizada de arriba abajo en cuatro zonas:

### 4.1 Encabezado de ubicación

Un encabezado azul con tu **ubicación actual**. Ori detecta automáticamente si estás dentro o fuera del campus:

- **Dentro del campus:** muestra el nombre del lugar donde te encuentras (ejemplo: *"Bloque 33"*) y la etiqueta *"Universidad EAFIT, Medellín"*.
- **Fuera del campus:** muestra *"Fuera del campus"* junto con la dirección obtenida mediante el servicio Nominatim (calle, barrio, ciudad).
- **Sin GPS o sin permisos:** muestra mensajes como *"Buscando ubicación..."*, *"GPS desactivado"* o *"Permiso denegado"*, junto con la acción sugerida.

### 4.2 Tarjeta "Guía por voz activa" (solo durante navegación)

Cuando tienes una ruta activa aparece una tarjeta verde con:

- La instrucción actual (por ejemplo *"Camina recto 25 metros"*).
- El número de **pasos restantes**.
- Un botón **"Detener voz"** para silenciar la guía sin abandonar el mapa.

Esta tarjeta solo es visible mientras estás navegando.

### 4.3 Sección "Cerca de ti"

Si Ori ya detectó tu ubicación, verás una sección con los **tres lugares más cercanos** ordenados por distancia. Cada elemento muestra:

- Nombre del lugar.
- Distancia en metros (o kilómetros si está lejos).
- TalkBack lo lee como: *"Bloque 33, a 45 metros. Toca dos veces para navegar."*

Al final hay un botón **"Ver más opciones cercanas"** que abre una lista completa de los 10 lugares más cercanos.

### 4.4 Botón "Modo Exploración"

Justo antes de la cuadrícula de categorías encontrarás el botón **"Exploración: activada / desactivada"**. Este modo permite que Ori **te anuncie automáticamente los lugares cercanos mientras caminas**, sin necesidad de iniciar una navegación hacia un destino. Es útil cuando quieres conocer el entorno o moverte sin rumbo fijo.

- Toca dos veces para activarlo. TalkBack confirmará: *"Modo exploración activado. Escucharás anuncios de lugares al caminar."*
- Toca dos veces de nuevo para desactivarlo.
- Cuando inicias una navegación hacia un destino, el modo exploración se pausa automáticamente y se reactiva al terminar la ruta.
- Tu preferencia queda guardada: si lo activas hoy, seguirá activado la próxima vez que abras la app.

### 4.5 Categorías

Debajo aparece el encabezado *"¿A dónde quieres ir?"* y una cuadrícula con las siete categorías de lugares del campus:

| Ícono | Categoría | Qué incluye |
|-------|-----------|-------------|
| 🍽️ | **Cafeterías** | Cafeterías y zonas de alimentación del campus. |
| 🏢 | **Bloques** | Edificios académicos y administrativos. |
| 🚻 | **Baños** | Servicios sanitarios disponibles en el campus. |
| 🚪 | **Porterías** | Entradas principales y secundarias. |
| 🚗 | **Parqueaderos** | Zonas de estacionamiento. |
| 🌳 | **Jardines** | Zonas verdes y espacios al aire libre. |
| ⚽ | **Deportes** | Canchas y zonas deportivas. |

Para abrir una categoría, toca dos veces sobre ella. TalkBack confirmará: *"Abriendo Cafeterías"*.

> La cuadrícula se adapta al tamaño de tu pantalla: muestra **2, 3 o 4 columnas** dependiendo del ancho disponible, de modo que las categorías sean siempre cómodas de tocar.

## 5. Cómo elegir un destino

### 5.1 Desde una categoría

Al abrir una categoría llegas a la pantalla **"Lista de [categoría]"**. TalkBack anunciará:

> *"Lista de Cafeterías. Desliza para explorar los lugares. Toca dos veces para seleccionar."*

Y enseguida leerá automáticamente, por grupos de seis lugares, los nombres disponibles. Si la categoría tiene más de seis lugares, puedes pedir el siguiente grupo con el botón **"Escuchar opciones de nuevo"**.

Cada lugar de la lista muestra:
- Nombre.
- Descripción corta.
- Distancia desde tu ubicación.

Para seleccionar un destino:

1. Recorre la lista deslizando con un dedo o saltando entre elementos con TalkBack.
2. Toca dos veces sobre el lugar deseado. Sentirás una vibración suave de selección y TalkBack confirmará: *"Seleccionado: [nombre]. Toca Confirmar al final para continuar."*
3. Al final de la pantalla aparecen ahora cuatro botones:
   - **"Escuchar opciones de nuevo"** — repite el grupo siguiente de la lista.
   - **"Escuchar información"** — lee por voz el tipo de lugar, descripción corta y horario.
   - **"Ver información detallada"** — abre una pantalla con secciones ampliadas (servicios, accesibilidad, descripción extendida) que puedes recorrer con los botones **"Anterior"** y **"Siguiente"**.
   - **"Confirmar"** — botón verde grande. Toca dos veces para iniciar la navegación. Sentirás una vibración fuerte que confirma el inicio.

Si la fuente del sistema está configurada en tamaño grande, Ori reorganiza los botones para que ninguno quede oculto fuera de pantalla.

### 5.2 Desde "Cerca de ti"

Si quieres ir a uno de los lugares más cercanos, no necesitas pasar por categorías:

1. Toca dos veces directamente sobre el lugar en la sección "Cerca de ti" de la pantalla principal, **o**
2. Toca **"Ver más opciones cercanas"** para ver una lista de los 10 lugares más próximos, ordenados por distancia, y selecciona desde allí siguiendo el mismo flujo de la sección 5.1.

### 5.3 Validaciones automáticas al iniciar la ruta

Antes de generar la ruta, Ori valida tres condiciones. Si alguna no se cumple, escucharás un mensaje claro:

- **GPS no disponible:** *"No se pudo generar la ruta. Ubicación actual no disponible."* Solución: activa el GPS y espera unos segundos.
- **Estás fuera del campus:** *"No puedes iniciar navegación fuera del área del campus."* Solución: acércate al campus EAFIT antes de iniciar.
- **El destino no está dentro del campus:** *"El destino seleccionado no está dentro del área del campus."*
- **Ya estás en el destino:** *"Ya estás dentro de [lugar]."* No se genera ruta porque no hay desplazamiento necesario.

## 6. Durante la navegación

Una vez confirmado el destino, Ori abre la pantalla del **mapa de navegación**. Aunque la pantalla muestra el mapa del campus, **no necesitas verla**: toda la información se entrega por voz y vibración.

### 6.1 Qué escuchas
- **Inicio de navegación:** *"Navegación iniciada hacia [destino]."* Acompañado de un **pulso de vibración largo**.
- **Instrucciones de giro:** *"En 15 metros, gira a la derecha."* Acompañadas de un **patrón corto + largo** de vibración.
- **Referencias del entorno:** *"Estás pasando junto a Bloque 19."* Para reforzar tu mapa mental.
- **Confirmaciones periódicas de progreso** (cada cierto tiempo): *"Vas correctamente por la ruta. Próxima indicación en 30 metros. Faltan 120 metros para llegar a [destino]."* Esta función puede activarse o desactivarse desde el botón de configuración del mapa.
- **Recalculación automática** si te desvías: *"Te has alejado de la ruta. Recalculando."* Seguida de la nueva instrucción, con **dos pulsos medios** de vibración.
- **Llegada al destino:** *"Has llegado a [destino]. Navegación finalizada."* Acompañada de **tres pulsos** de vibración como celebración de llegada.

### 6.2 Patrones de vibración

| Evento | Patrón de vibración |
|--------|---------------------|
| Inicio de navegación | Un pulso largo |
| Instrucción de giro | Corto + largo |
| Ruta recalculada | Dos pulsos medios |
| Llegada al destino | Tres pulsos |
| Error o sin ruta | Dos pulsos rápidos |
| Selección de un elemento | Un pulso suave |

### 6.3 Controles disponibles en la pantalla de navegación

Durante la navegación, en la parte superior verás la indicación actual y la distancia restante al destino. El mapa de abajo es solo visual (no responde a gestos), pero **puedes tocar cualquier parte de la pantalla por debajo del encabezado** para que la aplicación **repita la indicación actual**. Esto es útil si no escuchaste bien o quieres confirmar la próxima maniobra.

Los controles disponibles son:

- **Tocar la pantalla** (área debajo del encabezado): repite la última indicación por voz. TalkBack también anunciará la indicación cuando enfoques esta zona.
- **Pausar / Reanudar navegación**: la voz se detiene cuando pausas, y al reanudar Ori repite la instrucción actual *"Navegación reanudada. [instrucción]"*. La pausa también desactiva el seguimiento de tu ubicación, así que la app no anunciará nada mientras esté en pausa.
- **Configuración de guía** (dentro de la pantalla de navegación): permite **activar o desactivar las confirmaciones periódicas** de progreso. Por defecto están activadas.
- **Finalizar navegación** (botón con flecha hacia atrás en la esquina superior izquierda del encabezado): detiene la navegación actual y regresa a la pantalla principal. TalkBack lo lee como *"Finalizar navegación. Detiene la navegación y regresa."*
- **Detener voz** (en la tarjeta verde de la pantalla principal, mientras navegas): silencia los anuncios de voz sin detener el seguimiento de la ruta.

> Al llegar al destino, Ori muestra un diálogo de celebración con un ícono animado, acompañado por **tres pulsos de vibración** y la voz: *"Has llegado a [destino]. Navegación finalizada."* El diálogo se cierra solo después de aproximadamente un segundo y regresas a la pantalla principal.

### 6.4 Recomendaciones de uso durante el recorrido
- Lleva el celular en la mano si te resulta cómodo, para sentir mejor las vibraciones y poder tocar la pantalla para repetir la indicación cuando lo necesites. Las pruebas con usuarios reales mostraron que esta posición resulta natural y permite recibir las instrucciones con claridad.
- Si los anuncios de TalkBack y los de Ori se superponen, puedes desactivar momentáneamente las confirmaciones periódicas desde el menú de configuración de guía.
- Si percibes que la ruta no corresponde a lo que esperabas, simplemente sigue caminando: el recalculo automático ajustará la ruta cuando detecte que te has alejado más de 22 metros del trayecto sugerido.
- Si necesitas pausar el recorrido (por ejemplo, para hablar con alguien o atender otra cosa), usa la pausa en lugar de cerrar la app: así no perderás el progreso.

## 7. Cómo se ve la app (referencia visual para acompañantes y personal de apoyo)

Esta sección está pensada como guía visual para personas con visión total que apoyan al usuario. Los usuarios con discapacidad visual pueden saltarla.

### 7.1 Pantalla de bienvenida

<img width="339" height="741" alt="Screenshot 2026-05-27 164644" src="https://github.com/user-attachments/assets/fc8a37fd-7837-43c8-95e9-00e329237f5d" />

Fondo azul oscuro, ícono de navegación, botón azul medio *"Iniciar navegación"* al centro y botón secundario *"Ayuda"* debajo.

### 7.2 Búsqueda y selección de ruta

<img width="335" height="738" alt="Screenshot 2026-05-27 164718" src="https://github.com/user-attachments/assets/92a7ce76-c53f-48bd-b0b3-593aee826e78" />

Encabezado con la ubicación actual, sección "Cerca de ti" con tarjetas tocables y cuadrícula de categorías.

### 7.3 Llegada al destino

<img width="335" height="740" alt="Screenshot 2026-05-27 165013" src="https://github.com/user-attachments/assets/e1cfcfaa-010b-4249-8b26-9e855efcf69d" />

Vista que se muestra al finalizar la navegación. Acompañada por la voz *"Has llegado a [destino]"* y tres pulsos de vibración.

### 7.4 Diagrama del flujo principal

Primer uso (todos los pasos), siguientes usos (solo desde "Pantalla principal"):

```
Tutorial inicial ──► Validación de compatibilidad ──► Bienvenida ──► Permisos
       (HU-27)              (HU-21)
                                                                       │
                                                                       ▼
                                                              Pantalla principal
                                                          (encabezado de ubicación,
                                                           Cerca de ti, Exploración,
                                                              7 categorías)
                                                                       │
                                  ┌────────────────────────────────────┼────────────────────────────┐
                                  ▼                                    ▼                            ▼
                          Cerca de ti                              Categorías                  Más cercanos
                                  │                                    │                            │
                                  └────────────────────────────────────┼────────────────────────────┘
                                                                       ▼
                                                              Lista de lugares
                                                                       │
                                                                       ▼
                                                             Información del lugar
                                                              (básica / detallada)
                                                                       │
                                                                       ▼
                                                                  Confirmar
                                                                       │
                                                                       ▼
                                                  Pantalla de navegación con guía
                                                  (voz + vibración + recálculo
                                                  + pausar/reanudar
                                                  + tocar para repetir indicación)
                                                                       │
                                                                       ▼
                                                            Llegada al destino
                                                            (3 pulsos + anuncio
                                                            + diálogo de celebración)
```

## 8. Solución a problemas frecuentes

| Situación | Qué escucharás | Qué hacer |
|-----------|----------------|-----------|
| Validación de compatibilidad falla por GPS | *"GPS no disponible."* y diálogo *"Componentes necesarios no disponibles"* | Activa el GPS desde la barra de notificaciones de Android y toca **"Reintentar"**. |
| Validación de compatibilidad falla por TTS | *"Voz no disponible."* y diálogo *"Componentes necesarios no disponibles"* | Instala **Google Text-to-Speech** desde Play Store y asegúrate de que esté configurado en español. Luego toca **"Reintentar"**. |
| Vibración no disponible | *"Vibración no disponible. No habrá feedback háptico."* | Es solo una advertencia. Verifica que la vibración esté activada en Ajustes → Sonido y vibración. |
| TalkBack desactivado | *"TalkBack desactivado. La app sigue funcionando."* | Advertencia. Si quieres usar lector de pantalla, actívalo en Ajustes → Accesibilidad → TalkBack. |
| GPS desactivado en uso normal | *"GPS desactivado. Activa el GPS para navegar."* | Activa el GPS desde la barra de notificaciones de Android. |
| Permiso de ubicación bloqueado | *"Permiso denegado. Activa la ubicación en ajustes."* | Ve a Ajustes → Apps → CampusGuía → Permisos → Ubicación. |
| Estás fuera del campus | *"No puedes iniciar navegación fuera del área del campus."* | Acércate a la Universidad EAFIT antes de seleccionar destino. |
| No se generó ruta | *"No se pudo generar una ruta conectada."* | Selecciona un destino diferente o muévete a un punto más céntrico. |
| TalkBack lee dos veces los mismos textos | — | Verifica que solo tengas un motor de voz activo en Android (Ajustes → Accesibilidad → Texto a voz). |
| La interfaz se ve cortada con fuente grande | — | Ori adapta el tamaño automáticamente. Si persiste, reduce ligeramente el tamaño de fuente del sistema. |
| El celular no vibra al llegar | — | Verifica que la vibración esté activada en Ajustes → Sonido y vibración. |
| Quieres volver a ver el tutorial | — | En la pantalla de bienvenida (cuando aún no has tocado "Iniciar navegación") toca **"Ayuda"** y selecciona **"Repetir tutorial"**. |
| Necesitas pausar el recorrido | — | Usa el control de **Pausar / Reanudar navegación** dentro de la pantalla de navegación. |

## 9. Glosario rápido

- **Categoría:** agrupación de lugares por tipo (cafeterías, bloques, baños, porterías, parqueaderos, jardines, deportes).
- **Destino:** lugar al que quieres llegar.
- **Ruta:** secuencia de instrucciones que Ori genera para ir desde tu ubicación actual hasta el destino.
- **Recalcular:** cuando te has alejado del trayecto, Ori genera una nueva ruta automáticamente.
- **TalkBack:** lector de pantalla nativo de Android. Ori es totalmente compatible con él.
- **TTS (texto a voz):** motor de Android que convierte texto en voz. Ori necesita uno en español; Google Text-to-Speech es el más común.
- **Patrón de vibración:** secuencia de pulsos cortos o largos que comunican un evento específico.
- **Cerca de ti:** sección de la pantalla principal con los tres lugares más próximos a tu ubicación.
- **Modo Exploración:** modo opcional que anuncia los lugares por los que pasas mientras caminas, sin necesidad de iniciar una navegación.
- **Tutorial:** introducción de 6 pasos que aparece la primera vez que abres la app, accesible desde "Ayuda → Repetir tutorial".
- **Validación de compatibilidad:** pantalla que aparece la primera vez para confirmar que tu dispositivo tiene GPS, voz, vibración y TalkBack.
- **Pausar / Reanudar:** controles para detener temporalmente y luego continuar una navegación sin perderla.

## 10. Soporte

Si encuentras un problema o tienes una sugerencia para mejorar Ori, contacta al equipo del proyecto a través del repositorio del proyecto en GitHub: <https://github.com/knmuhamado/Ori> o a través de los integrantes del equipo listados en el Sprint 0.

# Despliegue de la aplicación 

## Introducción

Ori es una aplicación móvil Android enfocada en accesibilidad y navegación asistida dentro del campus universitario. Debido a la naturaleza de la aplicación, el sistema depende directamente de funcionalidades nativas del dispositivo, como:

* GPS en tiempo real
* Vibración háptica
* Audio e instrucciones TTS
* Servicios de accesibilidad mediante TalkBack
* Sensores y orientación del dispositivo

Por esta razón, el despliegue del proyecto presenta diferencias importantes frente al despliegue tradicional de aplicaciones web.

---

# Investigación de Opciones de Despliegue

Durante el Sprint 2 se realizó una investigación de distintas alternativas de despliegue y distribución para aplicaciones móviles Android, evaluando principalmente:

* costo,
* facilidad de mantenimiento,
* accesibilidad para pruebas,
* compatibilidad con Android,
* y posibilidad de automatización.

Las opciones evaluadas fueron las siguientes:

## 1. Google Play Console

Google Play Console es la plataforma oficial para publicar aplicaciones Android en Google Play.

### Ventajas

* Distribución pública y profesional
* Actualizaciones automáticas
* Soporte para despliegue continuo
* Gestión de versiones y testers
* Alta escalabilidad

### Desventajas

* Requiere una cuenta de desarrollador de pago
* Tiene un costo único obligatorio
* Requiere procesos adicionales de publicación y revisión
* Exige políticas de privacidad y configuración avanzada

### Resultado

Aunque era la opción más completa y escalable, no fue seleccionada debido a las limitaciones económicas y al alcance académico del proyecto.

## 2. Firebase App Distribution

Firebase App Distribution permite compartir versiones APK con testers de forma privada.

### Ventajas

* Integración sencilla con Android Studio
* Compatible con CI/CD
* Distribución rápida de versiones
* Permite pruebas internas

### Desventajas

* Requiere configuración adicional con Firebase
* Algunas funcionalidades avanzadas dependen de servicios externos
* No proporciona publicación pública real
* La administración de testers puede volverse limitada

### Resultado

Se consideró una buena opción para pruebas internas, pero no se implementó debido a restricciones de tiempo y porque el alcance del proyecto priorizaba la validación funcional local.

## 3. AWS Device Farm

AWS Device Farm permite ejecutar pruebas automáticas en dispositivos reales en la nube.

### Ventajas

* Pruebas reales en múltiples dispositivos
* Automatización avanzada
* Integración con pipelines de testing

### Desventajas

* Costos asociados al uso continuo
* Configuración más compleja
* Enfocado principalmente en testing y no distribución final

### Resultado

No fue seleccionado debido a su complejidad y costo para un proyecto académico.

## 4. Microsoft App Center

Microsoft App Center ofrece compilación, testing y distribución de aplicaciones móviles.

### Ventajas

* Integración con despliegue continuo
* Distribución de APKs
* Soporte para automatización

### Desventajas

* Dependencia de servicios externos
* Requiere configuración adicional
* Algunas funcionalidades fueron descontinuadas o limitadas

### Resultado

Se descartó debido a limitaciones de mantenimiento y compatibilidad futura.

---

## Decisión de Despliegue

Después de evaluar las alternativas disponibles, se decidió realizar un despliegue manual mediante APK firmado.

Esta decisión se tomó considerando:

* el alcance académico del proyecto,
* la necesidad de ejecutar la aplicación en dispositivos físicos reales,
* las limitaciones de costo de las plataformas oficiales,
* y la prioridad de validar funcionalidades de accesibilidad y navegación.

El despliegue mediante APK permitió:

* instalar la aplicación directamente en dispositivos Android,
* ejecutar pruebas funcionales reales,
* validar integración con GPS y TalkBack,
* y distribuir versiones de manera sencilla entre los integrantes del equipo y usuarios de prueba.

## Proceso de Despliegue

### Generación del APK

El APK fue generado desde Android Studio utilizando el proceso de compilación del proyecto Android.

### Pasos realizados

1. Abrir el proyecto en Android Studio
2. Ejecutar el proceso de compilación
3. Generar el APK firmado
4. Verificar la compilación sin errores
5. Transferir el APK al dispositivo Android
6. Instalar manualmente la aplicación
7. Validar funcionamiento en dispositivo físico

## Validación del Despliegue

Una vez instalada la aplicación, se realizaron pruebas para verificar:

* funcionamiento correcto de la navegación,
* acceso al GPS,
* reproducción de instrucciones por voz,
* funcionamiento de vibración,
* compatibilidad con TalkBack,
* y ejecución estable de la aplicación.

Además, el APK fue utilizado durante:

* pruebas funcionales,
* pruebas automáticas,
* pruebas de accesibilidad,
* y pruebas de usabilidad con usuarios.

## Accesibilidad de la Aplicación

Aunque la aplicación no fue desplegada públicamente en una tienda oficial, el APK puede ser instalado en cualquier dispositivo Android compatible.

Esto permitió:

* compartir la aplicación fácilmente,
* ejecutar pruebas en múltiples dispositivos,
* validar accesibilidad real,
* y realizar demostraciones funcionales del sistema.

Todas las funcionalidades accesibles fueron probadas utilizando TalkBack y configuraciones de accesibilidad de Android.

## Seguridad y Resiliencia del Proceso

El despliegue manual mediante APK se realizó siguiendo un proceso controlado para reducir errores de instalación y asegurar estabilidad.

Se verificó:

* compatibilidad mínima de Android,
* permisos requeridos,
* funcionamiento del GPS,
* y acceso correcto a funcionalidades nativas.

Además, cada nueva versión del APK fue validada antes de ser distribuida.

## APK de la Aplicación

La aplicación se distribuye actualmente mediante APK debido a las limitaciones de despliegue gratuito para aplicaciones móviles Android.

### Descarga

[APK](https://drive.google.com/file/d/1Gk-PAOrzjAgPbGZ6IByvYBJpmCcHC1mo/view?usp=sharing)

# Desarrollo de código

## Cumplimiento funcional

Durante el Sprint 3, el equipo continuó fortaleciendo el MVP mediante la implementación de funcionalidades enfocadas en escalabilidad, administración del sistema y mejora de la experiencia de navegación accesible.

Las funcionalidades desarrolladas fueron:

* Validación de compatibilidad básica del dispositivo (HU-21)
* Soporte multi-campus (HU-23)
* Carga administrativa de mapas (HU-24)
* Gestión administrativa de POIs y metadatos (HU-25)
* Tutorial accesible inicial (HU-27)
* Pausar, reanudar o finalizar navegación (HU-28)
* Repetición de la última instrucción por comando (HU-29)

Estas funcionalidades permitieron ampliar el alcance del sistema, incorporando herramientas administrativas y mejoras orientadas a la accesibilidad y control de navegación.

El cumplimiento funcional fue validado mediante pruebas funcionales, pruebas automáticas y validaciones manuales realizadas sobre los nuevos flujos implementados.

### Resultados

Durante este sprint se logró implementar correctamente funcionalidades clave como:

* Gestión y carga dinámica de mapas
* Soporte para múltiples campus
* Tutorial inicial accesible para nuevos usuarios
* Controles de navegación para pausar, reanudar y finalizar recorridos
* Repetición de instrucciones mediante comandos accesibles

Además, se mejoró la capacidad administrativa del sistema mediante la gestión de puntos de interés y metadatos asociados a los mapas.

Las pruebas realizadas permitieron validar la integración de estas funcionalidades dentro del MVP y asegurar compatibilidad con las funcionalidades implementadas en sprints anteriores.

## Gestión de calidad

Para garantizar estabilidad y calidad del sistema, se continuó utilizando una estrategia de pruebas automáticas y validaciones funcionales sobre las nuevas funcionalidades desarrolladas.

Se ejecutaron pruebas:

* Unitarias
* Integración
* End-to-End
* Escenarios de accesibilidad

Esto permitió validar tanto la lógica individual de los componentes como la experiencia completa del usuario dentro del sistema de navegación.

También se realizaron pruebas específicas relacionadas con:

* compatibilidad del dispositivo,
* carga de mapas,
* comandos accesibles,
* y control de navegación en tiempo real.

## Gestión técnica del desarrollo

### ¿Se usaron adecuadamente las herramientas de desarrollo como Git?

Sí, se continuó utilizando Git como sistema de control de versiones siguiendo un flujo de trabajo organizado basado en ramas y control de cambios por funcionalidades.

Esto permitió:

* separación adecuada de funcionalidades,
* integración controlada de cambios,
* seguimiento del desarrollo,
* y trabajo colaborativo entre los integrantes del equipo.

Además, las pruebas automáticas fueron ejecutadas durante el desarrollo para validar estabilidad antes de integrar nuevas funcionalidades al MVP.


### ¿El repositorio contiene todo el código correspondiente al MVP?

Sí, el repositorio contiene el código correspondiente a las funcionalidades implementadas durante el Sprint 3 y a los componentes desarrollados en sprints anteriores.

Actualmente, el MVP incluye funcionalidades relacionadas con:

* navegación accesible,
* generación de rutas,
* soporte multi-campus,
* administración de mapas y puntos de interés,
* accesibilidad mediante TalkBack,
* y control interactivo de navegación.

El repositorio también incluye:

* documentación técnica,
* pruebas automáticas,
* casos de prueba,
* manejo de bugs,
* y configuración necesaria para la ejecución del proyecto.

# Informe extra

# Informe de Cierre del Proyecto — Ori

# Introducción

Ori es una aplicación móvil accesible orientada a apoyar la navegación de personas con discapacidad visual dentro de entornos universitarios. El proyecto fue desarrollado como un MVP funcional enfocado en accesibilidad, navegación guiada y orientación dentro del campus mediante tecnologías móviles.

Durante el desarrollo se implementaron funcionalidades relacionadas con generación de rutas, navegación accesible, integración con GPS, puntos de interés, información sonora y herramientas administrativas para gestión de mapas.

El presente informe resume el estado final del proyecto, las funcionalidades implementadas, resultados de pruebas, estado de riesgos y recomendaciones derivadas del proceso de desarrollo.

# 1. Resumen Ejecutivo de Funcionalidades Finales Implementadas

El desarrollo del proyecto Ori se realizó a lo largo de tres sprints, consolidando progresivamente un MVP funcional enfocado en navegación accesible dentro del campus universitario para personas con discapacidad visual.

Las funcionalidades implementadas fueron las siguientes:

---

## Sprint 1 — Funcionalidades base de navegación accesible

Durante el Sprint 1 se desarrollaron las funcionalidades fundamentales del sistema de navegación:

* HU-01 — Interfaz inicial accesible y amigable
* HU-02 — Gestión accesible de permisos del sistema
* HU-03 — Ubicación GPS en tiempo real
* HU-04 — Selección accesible de destino
* HU-05 — Generación de rutas accesibles
* HU-06 — Navegación guiada con instrucciones por voz (TTS)
* HU-07 — Confirmación háptica al llegar al destino
* HU-08 — Compatibilidad total con lector de pantalla (TalkBack)
* HU-09 — Integración del mapa oficial del campus

Estas funcionalidades permitieron establecer la base del sistema de orientación accesible, integrando navegación guiada, accesibilidad mediante TalkBack y generación de rutas dentro del campus.

---

## Sprint 2 — Mejoras de navegación y experiencia contextual

Durante el Sprint 2 se fortaleció la experiencia de navegación mediante funcionalidades orientadas a precisión, orientación contextual y asistencia durante el recorrido:

* HU-10 — Detección y corrección automática de desviación de ruta
* HU-11 — Cálculo dinámico de distancia restante
* HU-12 — Confirmaciones periódicas de progreso en la ruta
* HU-13 — Exploración de puntos de interés cercanos (POIs)
* HU-14 — Consulta de información básica de destinos
* HU-15 — Visualización de información ampliada de lugares
* HU-16 — Información sonora de puntos de referencia durante el recorrido

Estas funcionalidades mejoraron la capacidad del sistema para adaptarse al recorrido del usuario y proporcionar información contextual accesible durante la navegación.

---

## Sprint 3 — Escalabilidad, administración y control de navegación

Durante el Sprint 3 se implementaron funcionalidades enfocadas en escalabilidad del sistema, administración de información y mejoras en accesibilidad y control de navegación:

* HU-21 — Validación de compatibilidad básica del dispositivo
* HU-23 — Soporte multi-campus
* HU-24 — Carga administrativa de mapas
* HU-25 — Gestión administrativa de POIs y metadatos
* HU-26 — Sistema accesible de manejo de errores
* HU-27 — Tutorial accesible inicial
* HU-28 — Pausar, reanudar o finalizar navegación
* HU-29 — Repetición de la última instrucción por comando

Estas funcionalidades permitieron ampliar el alcance del sistema, mejorar la administración de contenido y fortalecer la accesibilidad y control durante la experiencia de navegación.

En conjunto, los tres sprints permitieron consolidar un MVP funcional enfocado en orientación accesible, navegación asistida y experiencia inclusiva dentro de entornos universitarios.

---

# 2. Evidencias de Pruebas y Calidad

## Evidencias de pruebas y calidad

Durante el desarrollo del proyecto se realizaron principalmente pruebas de usabilidad y validaciones funcionales del MVP en dispositivos Android reales.

Las pruebas estuvieron enfocadas en evaluar:

* accesibilidad de la interfaz,
* funcionamiento de la navegación,
* claridad de instrucciones por voz,
* interacción mediante TalkBack,
* comprensión de puntos de referencia,
* y experiencia general del usuario durante los recorridos.

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/fb1c8a4f-7905-4fe1-a683-a5f87b60bfa2" />


<img width="550" height="700" alt="image" src="https://github.com/user-attachments/assets/6c1ffc2c-3e51-4498-82fd-8607182038a9" />


## Pruebas de usabilidad

Se diseñó y ejecutó un protocolo de pruebas de usabilidad con usuarios, simulando recorridos reales dentro del campus universitario.

Durante las pruebas se evaluaron aspectos como:

* facilidad de orientación,
* identificación de botones y destinos,
* claridad de instrucciones,
* tiempos de respuesta,
* uso de TalkBack,
* y comprensión de información contextual.

Los usuarios realizaron recorridos guiados utilizando la aplicación mientras el equipo registraba:

* errores,
* dudas,
* tiempo de recorrido,
* comportamiento de la navegación,
* y comentarios generales sobre la experiencia.


## Resultados obtenidos

Los resultados mostraron que:

* la navegación guiada fue funcional en recorridos controlados,
* los usuarios lograron identificar botones y destinos mediante TalkBack,
* las instrucciones por voz fueron comprensibles,
* y la interacción general con la aplicación fue positiva.

También se identificaron oportunidades de mejora relacionadas con:

* precisión del GPS,
* orientación inicial en algunos recorridos,
* retrasos ocasionales en instrucciones,
* y estabilidad de ciertas funciones contextuales.

Estos hallazgos permitieron corregir errores y mejorar progresivamente el MVP durante los distintos sprints.


# 3. Informe Final de Riesgos

## Riesgos mitigados parcialmente

### Baja precisión del GPS

El sistema presentó limitaciones relacionadas con la precisión de ubicación en determinados puntos del campus.

Mitigación aplicada:

* recalculo dinámico de rutas,
* confirmaciones periódicas,
* y validaciones de ubicación.

Riesgo residual tolerado:

* posibles variaciones en precisión debido a limitaciones externas del GPS.


### Fallos en rutas

Durante el desarrollo se identificaron escenarios donde la navegación podía presentar desviaciones o inconsistencias.

Mitigación aplicada:

* corrección automática de desviaciones,
* pruebas E2E,
* y validaciones funcionales.

Riesgo residual tolerado:

* posibles inconsistencias en rutas complejas o zonas con baja señal.


### Fallos en instrucciones TTS

Se detectaron retrasos en algunas instrucciones por voz.

Mitigación aplicada:

* optimización de llamadas de audio,
* pruebas de integración,
* y repetición manual de instrucciones.

Riesgo residual tolerado:

* retrasos dependiendo del rendimiento del dispositivo.


### Dependencia de APIs externas

La aplicación depende de servicios externos para ubicación y mapas.

Mitigación aplicada:

* validaciones de conectividad,
* control de errores,
* y manejo básico de fallos.

Riesgo residual tolerado:

* interrupciones temporales relacionadas con conectividad o servicios externos.


### Rendimiento y batería

El uso continuo de GPS y audio puede aumentar el consumo de batería.

Mitigación aplicada:

* optimización de frecuencia de actualización,
* y validación de rendimiento.

Riesgo residual tolerado:

* consumo elevado en recorridos largos.


# 4. Métricas del Proyecto

## Métricas de desarrollo

* 3 sprints de desarrollo completados
* 16+ historias de usuario implementadas
* 33 pruebas automáticas ejecutadas
* múltiples casos de prueba funcionales ejecutados
* integración de pruebas de accesibilidad y usabilidad

## Métricas de calidad

* cobertura de funcionalidades principales del MVP
* validación de happy paths y flujos alternativos
* integración de pruebas de regresión
* reducción de errores detectados entre sprints



## Métricas de accesibilidad

* compatibilidad con TalkBack validada
* navegación accesible implementada
* instrucciones por voz funcionales
* tutorial accesible disponible



# 5. Recomendaciones

Como resultado del desarrollo y pruebas realizadas, se identifican las siguientes recomendaciones para futuras versiones del proyecto:

## Mejoras técnicas

* mejorar precisión del sistema de ubicación,
* optimizar tiempos de respuesta del TTS,
* implementar mapas offline,
* fortalecer manejo de errores de conectividad,
* y mejorar rendimiento en dispositivos de gama baja.

## Mejoras de despliegue

* implementar despliegue automatizado,
* integrar CI/CD,
* publicar la aplicación en una tienda oficial,
* y automatizar pruebas continuas.

## Mejoras de accesibilidad

* ampliar comandos por voz,
* agregar personalización de instrucciones,
* mejorar orientación inicial,
* y continuar realizando pruebas con usuarios reales.

# Conclusión

Ori logró consolidarse como un MVP funcional enfocado en accesibilidad y navegación asistida dentro de entornos universitarios.

El proyecto permitió implementar funcionalidades clave relacionadas con orientación accesible, integración con GPS, navegación guiada y soporte para usuarios con discapacidad visual.

Además, el desarrollo incorporó procesos de calidad mediante pruebas automáticas, pruebas funcionales y pruebas de usabilidad, permitiendo detectar y corregir errores durante el proceso.

Aunque existen riesgos residuales y oportunidades de mejora, el proyecto alcanzó los objetivos planteados para el MVP y estableció una base sólida para futuras iteraciones y expansión del sistema.


# Evidencias ceremonias

Link: https://drive.google.com/drive/folders/1PzDrFxb7Uyqv5RHvpc8tjG-xwLtt82nu?usp=drive_link