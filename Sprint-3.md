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



# Manual de usuarios

## Guía 

https://github.com/user-attachments/assets/6634c4e3-f37e-4649-9dd0-a8981560a41a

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

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/fb1c8a4f-7905-4fe1-a683-a5f87b60bfa2" />
<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/d44efd62-2041-487b-8410-4416c74eb0b6" />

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