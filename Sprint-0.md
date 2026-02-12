# Definición del Producto

## Sección 1. Generalidades del proyecto

### Descripción del problema y solución de Software

Las personas ciegas o con discapacidad visual severa enfrentan dificultades significativas para desplazarse de manera autónoma e independiente dentro de espacios  amplios y dinámicos, como el campus de la Universidad EAFIT. La orientación para estas personas en este tipo de entornos, depende en gran medida de la construcción de mapas mentales a partir de referencias espaciales y estímulos sensoriales, los cuales no siempre son suficientes o consistentes, especialmente cuando se trata de espacios cerrados, rutas nuevas o cambios frecuentes en la infraestructura y el flujo de personas.

Como respuesta a esta problemática, se propone el desarrollo de una aplicación móvil orientada a facilitar la ubicación y el desplazamiento autónomo de personas ciegas o con discapacidad visual dentro de la Universidad EAFIT. La solución se centra en el uso de retroalimentación auditiva y háptica para comunicar información espacial clara, progresiva y contextualizada, permitiendo al usuario comprender el entorno y construir de manera más efectiva su mapa mental del campus, para facilitar su independencia y autonomía en la exploración del campus.

### Personas y roles del proyecto

| Nombre                   | Correo institucional      | Foto | Rol |
|--------------------------|---------------------------|------|---------------------------|
| Kadiha Nahir Muhamad Orta | knmuhamado@eafit.edu.co    | <img src="https://github.com/user-attachments/assets/9e939042-4a82-4629-adb6-54047f3beb37" width="120"> | Analista / Scrum Master |
| Johan Samuel Rico Nivia | jsricon@eafit.edu.co | <img src="https://github.com/user-attachments/assets/f68e8f1a-5f82-48cb-b8d3-b9a55225175f" width="120"> | Backend/Frontend Developer |
| Laura Restrepo Berrio |  lrestrepb1@eafit.edu.co |<img width="120" src= "https://github.com/user-attachments/assets/09d79e6f-758a-49e5-ac9d-a9b7c3d8ef41"/> | Backend Developer/Tester  |
| Moises Arturo Vergara Garces | mavergara2@eafit.edu.co | <img width="120" height="160" alt="FOTOGRAFÍA" src="https://github.com/user-attachments/assets/6023f1fc-777b-4861-8080-b876a7358fd4" /> | Frontend Developer/Tester |
| Ginna Alejandra Valencia Macuacé | gavalencim@eafit.edu.co |      | Backend Developer/Analista UX |

### Público objetivo y contexto

El público objetivo del proyecto son las personas ciegas o con discapacidad visual severa que transitan por la universidad, ya sea de manera habitual o esporádica. La movilidad autónoma, en general, representa un reto para estas personas, principalmente en entornos desconocidos a los que se acude por primera vez. Aunque muchos espacios cuentan con elementos de accesibilidad como baldosas podotáctiles, y la asequibilidad creciente de aplicaciones de mapas, en la práctica, persisten dificultades como declives, pendientes, caminos estrechos, alta afluencia de personas, y otros obstáculos impredecibles que limitan la movilidad e independencia de estas personas.

Adicionalmente, las actuales soluciones tecnológicas se quedan cortas a la hora de presentar detalles precisos en entornos cerrados, lo que reduce su efectividad como herramientas de orientación. Si bien, Las personas ciegas o con discapacidad visual, suelen apoyarse en su memoria espacial, creando mapas mentales, o con referencias sensoriales no sistematizadas, estos métodos requieren de cierto proceso de aprendizaje que no garantiza la plena autonomía de las mismas dentro del campus universitario.

Como consecuencia, surge la necesidad de desarrollar una aplicación móvil accesible que facilite la orientación y el desplazamiento autónomo de las personas ciegas dentro de la universidad, haciendo uso de estímulos auditivos y sensoriales para proporcionar información espacial clara y precisa que no solo sea una guía espacial sino también un elemento para fortalecer y acelerar el proceso de aprendizaje espacial y el uso de la memoria espacial.

### Descripción del proceso de interacción

1. Inicio de la aplicación: La app se inicia y con un estímulo (audio o vibración) confirma que está activa.
2. Exploración del entorno: La app detecta la ubicación inicial y anuncia uno o varios puntos de referencia cercanos en un radio determinado con su respectiva descripción.
3. Selección de destino: La app da la opción al usuario de elegir un destino por medio de voz o gestos, además, la app debe pedir la confirmación del mismo para crear la ruta.
4. Generación y seguimiento de la ruta: La app genera una ruta óptima considerando accesibilidad y obstáculos estáticos. La app indica la ruta al usuario verificando siempre la ubicación en tiempo real para actualizar las indicaciones según el destino.
5. Retroalimentación de la ruta: La app indica por medio de voz o retroalimentación háptica la existencia de obstáculos dinámicos. Además, en caso de que el usuario se desvíe del camino trazado, la app deberá indicarlo y ayudar al usuario a volver al camino o generar otra ruta para el destino.
6. Finalización de la ruta: La app anuncia el fin del recorrido con retroalimentación háptica o voz.

### Glosario de términos

Mapa mental: Representación cognitiva que una persona ciega construye del espacio a partir de experiencias sensoriales, sonidos, referencias y recorridos previos.

Punto de referencia: Elemento físico reconocible (bloque, fuente, escalera, entrada) que sirve para ubicarse o confirmar posición.

Retroalimentación háptica: Comunicación mediante vibraciones del dispositivo para indicar eventos importantes (inicio, fin, alertas).

Radio de exploración: Distancia configurable alrededor del usuario para consultar lugares cercanos.

Obstáculo dinámico: Elemento cambiante en el entorno, como personas u objetos móviles.

Obstáculo estático: Elemento fijo del entorno, como muros, columnas, escaleras o mobiliario.

Accesibilidad: Principios y características que permiten que un sistema sea usable por personas con discapacidades.

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

-RF-01. El sistema deberá notificar al usuario mediante una vibración cuando este llegue al destino seleccionado, con el fin de evitar que se pase del punto de llegada.

-RF-02. El sistema deberá identificar y calcular los tres lugares más cercanos a la ubicación actual del usuario, para proporcionar información contextual del entorno en tiempo real.

-RF-03. El sistema deberá mostrar una descripción breve (de dos o tres palabras) de los destinos disponibles, permitiendo al usuario contar con la información mínima necesaria para decidir su próxima ruta.

-RF-04. El sistema deberá ofrecer la opción de ampliar la información de un lugar seleccionado; en caso de no seleccionarse dicha opción, no se generarán cambios en la interfaz, y en caso afirmativo, se mostrará una descripción corta del edificio o ubicación y su utilidad.

-RF-05. El sistema deberá permitir al usuario seleccionar un destino dentro del campus universitario mediante comandos de voz o gestos accesibles, con el fin de facilitar la interacción sin necesidad de apoyo visual.

-RF-06. El sistema deberá proporcionar indicaciones paso a paso por medio de mensajes de voz durante el recorrido, para guiar al usuario de forma segura hasta su destino.

-RF-07. El sistema deberá alertar al usuario mediante audio cuando se detecte un obstáculo cercano en su trayectoria, con el objetivo de reducir riesgos durante el desplazamiento.

-RF-08. El sistema deberá notificar al usuario cuando se desvíe de la ruta sugerida y generar nuevas indicaciones para retomar el camino correcto o recalcular la ruta.

-RF-09. El sistema deberá obtener y actualizar la ubicación del usuario en tiempo real mediante el uso del GPS del dispositivo móvil.

-RF-10. El sistema deberá detectar la pérdida de conexión a internet y notificar al usuario mediante un mensaje de voz.

-RF-11. El sistema deberá permitir el uso de información de navegación básica almacenada localmente cuando no haya conexión a internet.

-RF-12. El sistema deberá integrarse con el lector de pantalla del dispositivo para permitir la navegación completa de la aplicación sin apoyo visual.

La definición de los requisitos funcionales se realizó a través de un proceso estructurado, desarrollado en varias etapas y utilizando diferentes técnicas. 

La primera fase se llevó a cabo el martes 3 de febrero, durante el horario de clase, con la participación de todos los miembros del equipo. En esta sesión se utilizó como técnica principal la lluvia de ideas, con el objetivo de identificar las necesidades iniciales del sistema, definir las funcionalidades más relevantes y plantear dudas clave relacionadas con el comportamiento del usuario, como el tipo de indicaciones preferidas por el público objetivo y las formas de interacción más accesibles. 

De manera complementaria, se realizó un proceso de análisis de aplicaciones similares, en el cual se estudiaron herramientas existentes como Lazarillo y BlindSquare, con el fin de comprender su funcionamiento, identificar buenas prácticas y detectar limitaciones. Este análisis permitió tomar dichas aplicaciones como referencia, no para replicarlas, sino para proponer mejoras basadas en las dificultades observadas en su uso real. 

Posteriormente, el viernes, se llevó a cabo un encuentro directo con el usuario, mediante una entrevista estructurada, donde se obtuvo retroalimentación directa a las preguntas planteadas por el equipo. Esta interacción permitió validar, ajustar y descartar funcionalidades, así como tomar decisiones clave de diseño, como la no integración de un lector de pantalla propio y la dependencia del lector nativo del sistema operativo. 

Finalmente, para la organización, priorización y valoración de las historias de usuario, se utilizó la técnica de Planning Poker, desarrollada en una videollamada con todos los integrantes del equipo. Esta técnica permitió estimar el valor y el esfuerzo de las historias, identificar las más relevantes y definir las tareas prioritarias para el siguiente sprint. 

Como evidencias de este proceso, se cuenta con una carpeta de Google Drive adjunta en esta wiki, que contiene: 

-El documento borrador con la actividad desarrollada en clase. 

-El video tomado de la persona ciega mostrando el uso de su dispositivo. 

-Un acta con las recomendaciones y comentarios de la persona ciega para la aplicación a desarrollar.  

-El registro fotográfico de la reunión de Planning Poker. 

Link carpeta de Google Drive: https://drive.google.com/drive/folders/1Fo4IS1w_QvT6oor_RHIQ0SdQdbNACJEU?usp=sharing

### Análisis de la competencia

1. Lazarillo

Empresa: Lazarillo App SpA

Costo: Gratuita, con funcionalidades avanzadas limitadas según región.

Descripción: Lazarillo es una aplicación de orientación para personas ciegas o con discapacidad visual que proporciona información por voz sobre calles, comercios y puntos de interés cercanos, utilizando GPS.

Diferenciador de la propuesta: La solución propuesta se enfoca específicamente en entornos cerrados y semiestructurados como el campus universitario, ofreciendo mayor precisión espacial, referencias internas y rutas optimizadas para accesibilidad, algo que Lazarillo no cubre en profundidad.

2. BlindSquare

Empresa: MIPsoft Oy

Costo: Aplicación paga (pago único).

Descripción: BlindSquare utiliza datos de OpenStreetMap y FourSquare para brindar información detallada del entorno urbano, puntos de interés y navegación asistida por voz.

Diferenciador de la propuesta: A diferencia de BlindSquare, la aplicación propuesta integra referencias específicas del campus, información contextual académica y apoyo a la construcción de mapas mentales, además de contemplar obstáculos dinámicos propios del entorno universitario.

3. Google Maps

Empresa: Google LLC

Costo: Gratuita.

Descripción: Google Maps ofrece navegación GPS con indicaciones por voz y soporte básico de accesibilidad mediante lectores de pantalla.

Diferenciador de la propuesta: Aunque Google Maps es una herramienta generalista, no está diseñada para personas ciegas ni para navegación detallada en espacios cerrados. La propuesta se centra en accesibilidad desde el diseño, navegación interna, retroalimentación háptica y orientación detallada basada en puntos de referencia relevantes para personas con discapacidad visual.

## Sección 3. User Story Mapping y Backlog del producto

### Story Mapping

Link en Miro: 

https://miro.com/welcomeonboard/RWFZOExERUxHbm1jVCsxQ0V2YXJ1RUJ0emlPeUVteElkUGVMQnlVdnZ1Z2Z1ZG5zQVZHaTVlZXFRTWJVNHFUbjBKRFZ0RzVPQnBtUTBtR29pdU9iaWoxcVAvSmZIYTdpdEUwckdtWWxpVHFjY01oVnVFSnpFWEtHUGhFaXJQRkp0R2lncW1vRmFBVnlLcVJzTmdFdlNRPT0hdjE=?share_link_id=730438131401

### Backlog

-HU-01.Como usuario, quiero recibir una vibración en el celular cuando llegue al final de mi destino, para no pasarme del lugar al que me dirijo. 

-HU-02.Como usuario, quiero conocer en todo momento las ubicaciones cercanas a mí, para ubicarme en el entorno y comprender el espacio que me rodea. 

-HU-03.Como usuario, quiero acceder a la información principal de los lugares disponibles, para poder decidir de forma autónoma cuál será el destino al que quiero ir. 

-HU-04.Como usuario, quiero poder ampliar la información de cada destino, para conocerlo mejor antes de ir por curiosidad o por duda. 

-HU-05.Como usuario, quiero recibir indicaciones por voz paso a paso durante el recorrido, para desplazarme de forma segura sin necesidad de usar la pantalla del celular.

-HU-06.Como usuario, quiero recibir confirmaciones por voz cuando vaya por el camino correcto, para sentirme seguro de que sigo la ruta adecuada.

-HU-07.Como usuario, quiero seleccionar un destino dentro de la universidad, para que el sistema me guíe hasta ese lugar.

-HU-08.Como usuario, quiero conocer la distancia aproximada que falta para llegar al destino, para tener una idea del progreso del recorrido.

-HU-09.Como usuario, quiero que el sistema genere rutas dentro de la universidad, para poder desplazarme de un lugar a otro de forma guiada.

-HU-10.Como usuario, quiero recibir alertas por voz sobre obstáculos cercanos, para desplazarme de forma más segura.

-HU-11.Como usuario, quiero que la aplicación funcione correctamente con el lector de pantalla, para poder interactuar con ella sin apoyo visual.

-HU-12.Como usuario, quiero ser notificado cuando pierda la conexión a internet, para saber las limitaciones de la información que recibiré.

-HU-13.Como usuario, quiero que la aplicación almacene información de navegación, para seguir recibiendo orientación aun sin conexión estable.

-HU-14.Como usuario, quiero recibir una notificación por voz cuando me desvíe de la ruta sugerida y las indicaciones pertinentes para poder corregir mi trayectoria y retomar el camino adecuado.

-HU-15.Como usuario, quiero que la aplicación me permita guardar destinos frecuentes, para acceder rápidamente a rutas que utilizo de manera recurrente.

-HU-16.Como usuario, quiero recibir indicaciones especiales al acercarme a entradas o salidas de edificios, para identificar correctamente los accesos disponibles.

-HU-17.Como usuario, quiero recibir información sonora sobre puntos de referencia importantes durante el recorrido, para fortalecer mi comprensión del entorno y construir un mejor mapa mental.

-HU-18.Como usuario, quiero recibir alertas hápticas cuando me acerque a obstáculos importantes, para reaccionar a tiempo y desplazarme de forma segura.

-HU-19. Como usuario, quiero que la aplicación se conecte con el mapa oficial de la universidad, para ubicar correctamente los bloques y las rutas principales dentro del campus.

-HU-20. Como usuario, quiero que la aplicación permita integrar mapas de otras universidades y espacios educativos mediante OpenStreetMap, para que el sistema pueda funcionar en diferentes instituciones y no solo en EAFIT.

-HU-21. Como usuario, quiero que la aplicación funcione correctamente en un conjunto definido de dispositivos compatibles, para garantizar estabilidad, precisión y funcionamiento seguro.

-HU-22. Como usuario, quiero que la aplicación valide la compatibilidad del dispositivo, para garantizar que las funciones críticas funcionen correctamente según los sensores y capacidades del celular.

-HU-23. Como usuario, quiero que la aplicación detecte personas en el entorno mediante la cámara, para desplazarme de forma más segura.

-HU-24. Como usuario, quiero que la aplicación solicite permiso para usar la cámara del celular,para poder utilizar las funciones de identificación de espacios, personas y entornos.

-HU-25. Como usuario, quiero que la aplicación solicite permiso para usar el audio del celular, para poder recibir indicaciones por voz y alertas sonoras durante la navegación.

-HU-26. Como usuario, quiero que el sistema valide los sensores disponibles del dispositivo, para adaptar las funcionalidades según las capacidades reales del celular.


### Sprint 1 Planning

Para el Sprint 1 se definió la ejecución de un conjunto de historias priorizadas, teniendo como enfoque principal el desarrollo de funcionalidades relacionadas con la generación de rutas y la gestión de permisos iniciales del sistema, los cuales constituyen la base operativa de la aplicación. 

Las historias seleccionadas para este sprint están orientadas a construir el núcleo funcional del producto, permitiendo establecer la arquitectura inicial de navegación, accesibilidad y orientación dentro del campus universitario. Algunas de estas historias, como la integración del mapa institucional, se consideran sujetas a validación técnica, ya que es necesario verificar la disponibilidad de acceso al mapa oficial o, en su defecto, definir alternativas viables. De igual forma, se realizará una revisión de la coherencia y consistencia del mapa actualmente disponible. 

Las historias incluidas en este sprint cuentan con tareas y criterios de aceptación claramente definidos, alineados con su descripción funcional, lo que permite una planificación, desarrollo y evaluación estructurada del avance del sistema. 

HU-01 -Notificación de llegada al destino 

HU-02 -Lugares cercanos en tiempo real 

HU-03 -Información principal de los lugares 

HU-07 -Seleccionar destino 

HU-09 -Rutas en la universidad 

HU-11 -Integración con lector de pantalla 

HU-19- Mapa oficial del campus 

HU-24 -Permisos de cámara  

HU-25 -Permisos de audio 

Link del Backlog: 
https://github.com/users/knmuhamado/projects/2/views/1 

# Diseño de la Arquitectura

## Alcance

El sistema propuesto corresponde a una aplicación móvil orientada a apoyar la orientación y movilidad de personas ciegas dentro del campus universitario, facilitando la construcción de un mapa mental del entorno mediante estímulos auditivos y sensoriales. El alcance del MVP se centra en proveer funcionalidades esenciales que permitan al usuario ubicarse, desplazarse y tomar decisiones informadas dentro de espacios conocidos de la universidad.
La aplicación permitirá identificar puntos de referencia relevantes del campus y comunicarlos al usuario a través de indicaciones por voz. Asimismo, ofrecerá la generación de rutas guiadas entre ubicaciones seleccionadas, brindando instrucciones paso a paso basadas en bloques o tramos, acompañadas de retroalimentación auditiva y vibratoria durante el recorrido, incluyendo señales de inicio y finalización de ruta.
El sistema incorporará el uso de la cámara del dispositivo y servicios de reconocimiento disponibles para apoyar la detección de obstáculos presentes en el entorno inmediato, con el fin de alertar al usuario sobre posibles riesgos durante el desplazamiento. Estas capacidades podrán apoyarse en tecnologías existentes de reconocimiento y visión por computador, priorizando soluciones que faciliten la implementación y mejoren la experiencia del usuario.
La aplicación realizará consultas geoespaciales del campus universitario mediante servicios de mapas digitales, permitiendo identificar ubicaciones cercanas, opciones de destino dentro de un radio determinado y rutas accesibles. Adicionalmente, se gestionarán preferencias básicas del usuario relacionadas con accesibilidad, tales como volumen de audio y patrones de vibración, las cuales podrán almacenarse de forma local para personalizar la experiencia.

El alcance del MVP se limita a escenarios de uso dentro del campus universitario y a un conjunto controlado de funcionalidades orientadas a la orientación y movilidad. El sistema se concibe como una base evolutiva que podrá ser extendida en futuras versiones para incorporar nuevas capacidades, integraciones y mejoras en reconocimiento, navegación y experiencia de usuario, sin comprometer la simplicidad y enfoque inicial del producto mínimo viable.


## Dimensiones del sistema y Requisitos no funcionales


### Dimensiones del sistema

El sistema corresponde a una aplicación móvil de orientación y navegación accesible para personas con discapacidad visual dentro del campus universitario EAFIT, diseñada para funcionar en escenarios interiores y exteriores, con énfasis en confiabilidad, simplicidad y funcionamiento offline.

#### Usuarios
- El sistema está dirigido exclusivamente a personas con discapacidad visual.
- Se estima un uso de entre **10 y 40 usuarios activos diarios**.
- Se espera un máximo de **3 a 10 usuarios simultáneos** en momentos puntuales.
- El uso del sistema es **individual, autónomo y no colaborativo**.

#### Peticiones y carga del sistema
- Cada usuario puede generar entre **1 y 3 peticiones por segundo**, relacionadas con:
  - Actualización de ubicación.
  - Consulta de lugares cercanos.
  - Generación y seguimiento de rutas.
- En escenarios normales, el sistema manejará menos de **30 peticiones por segundo** en total.

#### Tiempos de respuesta esperados
- El sistema debe responder a eventos críticos de orientación en un tiempo máximo de **1 a 2 segundos**.
- En condiciones de conectividad limitada, el tiempo de respuesta no debe superar los **5 segundos**.
- No se permiten retrasos prolongados, ya que estos representan un riesgo directo para la movilidad y seguridad del usuario.

#### Escenario de uso
- El sistema está diseñado para funcionar en espacios **interiores y exteriores del campus universitario**.
- No está orientado a navegación vehicular ni a escenarios urbanos de gran escala en esta etapa.

### Requisitos no funcionales

#### Accesibilidad
- La aplicación debe ser **totalmente compatible con los lectores de pantalla nativos** del sistema operativo (Android / iOS).
- No se implementará un lector de pantalla propio.
- La interfaz debe ser semántica, clara y correctamente estructurada para tecnologías de asistencia.
- La interacción debe estar centrada en **voz, vibración y audio**, sin dependencia de la interfaz visual.

#### Usabilidad
- La aplicación debe ser **simple, predecible y centrada en funciones esenciales**.
- Las funcionalidades principales deben estar disponibles por defecto, sin navegación por menús complejos.
- La información contextual básica del entorno debe presentarse automáticamente.
- La ampliación de información debe ser opcional y secundaria.

#### Rendimiento
- Las indicaciones de orientación deben mantenerse **actualizadas en tiempo real**.
- La información de lugares y rutas debe ser estable y consistente para evitar desorientación.
- El sistema debe priorizar la fluidez y continuidad de la guía sobre la precisión extrema.

#### Funcionamiento offline
- El sistema debe permitir el uso de información previamente almacenada.
- Debe minimizar la dependencia de conexión constante a internet.
- En modo offline, la aplicación debe seguir proporcionando:
  - Información básica del entorno.
  - Detección de llegada a destinos conocidos.
  - Orientación general dentro del campus.

#### Seguridad
- Los datos de ubicación del usuario deben manejarse de forma segura.
- No se compartirá información sensible del usuario con terceros.
- El acceso a los datos debe limitarse estrictamente al funcionamiento del sistema.

#### Confiabilidad
- El sistema debe comportarse de manera **estable y consistente**.
- Los mensajes de orientación no deben cambiar de forma abrupta o contradictoria.
- Se debe evitar la notificación de lugares irrelevantes que puedan generar confusión.


## Modelado del dominio

<img width="1082" height="1027" alt="image" src="https://github.com/user-attachments/assets/ee4219e8-ef32-44d6-8a42-dfaa4d58a695" />

## Descripción de los componentes

**Núcleo de Aplicación**  
Coordina la lógica principal de la aplicación y la comunicación entre los distintos componentes.  
Tecnología: Flutter (Dart).

**Motor de Navegación**  
Gestiona la ubicación del usuario mediante GPS y el cálculo de rutas y referencias espaciales.  
Tecnología: APIs de geolocalización de Android e iOS.

**OpenStreetMap**  
Provee datos cartográficos y geográficos utilizados para la navegación y orientación.  
Tecnología: OpenStreetMap.

**Módulo de Visión**  
Gestiona el uso de la cámara del dispositivo y coordina el procesamiento visual del entorno.  
Tecnología: APIs de cámara de Android e iOS.

**Motor OCR**  
Reconoce texto del entorno como señalización o números de salones para apoyar la orientación.  
Tecnología: Google ML Kit.

**Motor de Reconocimiento de Objetos**  
Detecta objetos y obstáculos en el entorno para mejorar la seguridad durante la navegación.  
Tecnología: TensorFlow Lite o modelos YOLO optimizados para dispositivos móviles.

**Salida de Audio**  
Comunica la información de la aplicación al usuario mediante mensajes de voz.  
Tecnología: Text-to-Speech nativo de Android e iOS.

**Almacenamiento Interno**  
Permite guardar información local como ubicaciones y datos necesarios para el uso sin conexión.  
Tecnología: Almacenamiento interno del dispositivo.

## Diagrama de componentes del sistema

<img src="https://github.com/user-attachments/assets/53f61dcd-62d0-4388-a732-d1d0ee7fece6" width="1000">

# Diseño de Interfaces

## Prototipo

Link: https://www.figma.com/proto/fHob1yOHarDgBTVkYf4pYz/App-proyecto-2?node-id=47-36&t=9SivJBPPbT1qKNOZ-1


Pantalla de inicio: 

<img width="440" height="956" alt="iPhone 16   17 Pro Max - 1" src="https://github.com/user-attachments/assets/d1dbe02a-8488-4ddb-83d4-cee4cba60b4a" />



Busqueda ruta:

<img width="440" height="956" alt="iPhone 16   17 Pro Max - 2" src="https://github.com/user-attachments/assets/8883f7f9-69b2-444a-bc78-f715e16c0238" />



Selección opción cámara: 

<img width="440" height="956" alt="iPhone 16   17 Pro Max - 4" src="https://github.com/user-attachments/assets/b9affd5c-5c70-4707-90d0-97a901125496" />


Llegada destino: 

<img width="440" height="956" alt="iPhone 16   17 Pro Max - 3" src="https://github.com/user-attachments/assets/63160992-22e2-4a37-9b69-a266cc031749" />


## Prueba de prototipo

Link tabla Excel para mejor visualización: 
https://eafit-my.sharepoint.com/:x:/g/personal/knmuhamado_eafit_edu_co/IQCPW7FVyQJbQql0EJZ6_akfAQjGjSVVIuLOFHs9iUVjWvA?e=mRLrsU


<img width="452" height="492" alt="Prueba de prototipo" src="https://github.com/user-attachments/assets/46551b5d-ea0c-490b-b385-1554f3c7562e" />


<img width="451" height="530" alt="Segunda parte prueba de prototipo" src="https://github.com/user-attachments/assets/ecfddd7b-44c5-4ddf-9b7b-f466d23a1e3e" />

<img width="727" height="531" alt="Tercera parte" src="https://github.com/user-attachments/assets/87bb4b61-05d1-435b-8e5c-6e0aefd468cc" />


# Acuerdos realizados con el Product Owner

Teniendo en cuenta la importancia de establecer acuerdos formales con el Product Owner para la correcta realización del proyecto, todos los integrantes del equipo firmaron el documento de Autorización para el uso de imagen y uso de datos personales, el cual permite el uso responsable de la información, registros audiovisuales y datos recolectados durante el desarrollo de la investigación y el diseño de la aplicación.

Los documentos firmados se encuentran organizados y disponibles para su consulta en la siguiente carpeta de Google Drive:
https://drive.google.com/drive/folders/1-c4y1GUtZvALs1xmz1GVlvghAqbci_k5?usp=sharing

# Evidencias de las ceremonias y actividades del proceso

Como parte del proceso de definición de requisitos y construcción de las historias de usuario, se desarrollaron varias reuniones y actividades que fueron debidamente documentadas:

## -3 de febrero:

Se realizó una primera coordinación organizativa con Juan, Product Owner del proyecto, en la cual se definieron posibles horarios de encuentro (como los días miércoles) y se recibió una contextualización inicial del proyecto, junto con los integrantes del equipo de pensamiento sistémico. En esta reunión se presentó la idea general del proyecto, sus objetivos y el enfoque social y tecnológico que se buscaba desarrollar.

## - 4 de febrero:

Se llevó a cabo una sesión de trabajo con todos los integrantes del equipo para adaptar las historias de usuario construidas en clase, identificar aspectos a validar con el usuario y estructurar las preguntas clave para la entrevista. Durante esta sesión también se realizó la distribución de tareas del Sprint 0, asignando a cada integrante la responsabilidad de construir historias de usuario, requisitos funcionales y el story mapping, con el objetivo de garantizar una participación equitativa del equipo y evitar la centralización del trabajo en una sola persona.

## -6 de febrero:

Se realizó el encuentro directo con el usuario, en el cual se llevó a cabo el proceso de levantamiento de información mediante toma de notas, grabación de videos y registro de audios. Debido a la cantidad de audios, estos no fueron incluidos en la carpeta; sin embargo, la información relevante fue organizada en un documento estructurado que recopila los comentarios más importantes del usuario, sus respuestas a las preguntas del equipo y sus principales sugerencias para el diseño de la aplicación. 

Las evidencias correspondientes a estas actividades se encuentran disponibles en la siguiente carpeta:
https://drive.google.com/drive/folders/1Fo4IS1w_QvT6oor_RHIQ0SdQdbNACJEU?usp=sharing


