# Primera versión del caso de negocio

## Sección 1. Descripción del negocio

### Descripción del negocio

Ori es una aplicación móvil diseñada para facilitar el desplazamiento en universidades de la población con discapacidad visual. Permite conocer el entorno circundante mediante una breve descripción; seleccionar destinos y generar rutas para llegar al lugar deseado con explicaciones claras y sencillas.

Cuenta con total compatibilidad con TalkBack, lo que garantiza una experiencia satisfactoria de movilidad autónoma y segura.

Ori toma en consideración los problemas más frecuentes de movilidad de las personas ciegas y orienta de manera oportuna dentro del espacio universitario, poniendo como foco la satisfacción del usuario.

### Misión y visión

**Misión:**

Desarrollar soluciones tecnológicas accesibles que permitan a las personas con discapacidad visual desplazarse de manera autónoma, segura y confiable dentro de entornos específicos, comenzando por el campus universitario. La aplicación busca promover la inclusión, la independencia y la igualdad de oportunidades mediante el uso de herramientas digitales centradas en la accesibilidad.

**Visión:**

Convertirse en una plataforma líder en navegación accesible, expandiendo su alcance a múltiples universidades, espacios públicos y ciudades, e incorporando tecnologías avanzadas como la detección de obstáculos y el reconocimiento de texto. A largo plazo, se proyecta como una solución integral que contribuya significativamente a la movilidad y la calidad de vida de las personas con discapacidad visual a nivel nacional e internacional.

## Sección 2. Análisis del mercado
### Investigación de mercado

El mercado de tecnologías asistivas para personas con discapacidad visual ha presentado un crecimiento constante en los últimos años debido al aumento de la población con discapacidad visual, el envejecimiento de la población y el avance de la tecnología móvil. Actualmente, existen múltiples aplicaciones orientadas a la accesibilidad, navegación y asistencia mediante voz, inteligencia artificial y sensores, lo que demuestra que existe una necesidad real y creciente en este sector.

A nivel global, el mercado de tecnologías asistivas alcanza valores multimillonarios y se espera que continúe creciendo durante la próxima década debido a la demanda de soluciones que permitan mejorar la calidad de vida y la independencia de las personas con discapacidad.

En el contexto específico de la movilidad, las personas con discapacidad visual enfrentan dificultades para desplazarse de manera autónoma en espacios grandes como universidades, centros comerciales o espacios públicos. Aunque existen aplicaciones como GPS tradicionales, estas no están diseñadas específicamente para personas con discapacidad visual, lo que genera una oportunidad para desarrollar soluciones especializadas en accesibilidad.

Además, existe una tendencia global hacia la inclusión y la accesibilidad en entornos educativos y urbanos, lo que favorece la implementación de soluciones tecnológicas que permitan la movilidad autónoma. Esto convierte a las aplicaciones de navegación accesible en una oportunidad de innovación con impacto social y potencial de crecimiento.

### Segmentación del mercado

La segmentación del mercado para la aplicación se puede dividir en los siguientes grupos:

Segmentación demográfica:
Personas con discapacidad visual total o baja visión, principalmente entre los 18 y 65 años, que cuenten con acceso a un teléfono inteligente y que necesiten desplazarse de manera autónoma dentro de espacios específicos.

Segmentación geográfica:
Inicialmente, el proyecto se enfoca en entornos universitarios, pero tiene potencial de expansión a otras universidades, instituciones educativas, espacios públicos, centros comerciales y zonas urbanas en ciudades principales.

Segmentación psicográfica:
Usuarios que valoran la independencia, la seguridad y la autonomía en su vida diaria, y que buscan soluciones tecnológicas accesibles, fáciles de usar y confiables para su movilidad.

Segmentación conductual:
Usuarios que necesitan guía paso a paso, instrucciones por voz, identificación de puntos importantes y rutas accesibles sin depender de acompañantes o asistencia humana.

Esta segmentación permite enfocar el desarrollo del producto en un grupo específico de usuarios con necesidades claras, lo que aumenta la probabilidad de adopción de la aplicación.

### Clientes Objetivo

El cliente ideal es una persona con discapacidad visual, de cualquier edad, que cuenta con un dispositivo móvil y necesita desplazarse con autonomía y seguridad dentro de espacios específicos, como universidades, campus o zonas públicas delimitadas. Este usuario valora herramientas intuitivas, accesibles y efectivas para la navegación asistida, que ofrezcan indicaciones claras, interfaz accesible, guía por voz e identificación de espacios relevantes.

En una etapa inicial, el enfoque principal está en estudiantes universitarios con discapacidad visual, aunque también puede incluir docentes, personal administrativo y visitantes con esta condición. Este segmento se caracteriza por buscar independencia en su movilidad diaria y reducir la dependencia de terceros. Además, universidades, organizaciones de discapacidad y entidades que promueven la inclusión pueden actuar como aliados estratégicos y potenciales usuarios institucionales de la solución.

## Sección 3. Producto o Servicio 

### Descripción del Producto/Servicio 

La solución consiste en una aplicación móvil de navegación accesible diseñada específicamente para personas con discapacidad visual. Su propósito es permitir que los usuarios se desplacen de manera autónoma, segura y guiada dentro de espacios delimitados, comenzando por el campus universitario.
La aplicación utiliza tecnología GPS y rutas previamente estructuradas para ofrecer indicaciones paso a paso mediante guía por voz, permitiendo al usuario conocer su ubicación, recibir instrucciones de dirección y ubicar puntos de interés dentro del campus.

Funcionalidades esenciales del MVP:

- Navegación GPS dentro del campus universitario.
- Guía por voz paso a paso.
- Identificación de puntos clave (edificios, oficinas, entradas).
- Interfaz accesible.

### Propuesta de Valor

La propuesta de valor principal es ofrecer movilidad autónoma, segura y adaptada específicamente a personas con discapacidad visual dentro de espacios universitarios, reduciendo la dependencia de acompañantes o terceros.
Actualmente, muchas personas con discapacidad visual dependen de:

- Acompañantes.
- Aplicaciones generales de mapas no optimizadas.
- Orientación previa memorizada.

La aplicación ofrece como beneficio medible:

- Reducción del tiempo de desplazamiento.
- Disminución de la dependencia externa.
- Mayor seguridad en rutas conocidas.
- Experiencia de uso diseñada exclusivamente para accesibilidad.

El diferenciador principal es la especialización en entornos específicos (como universidades) y el diseño centrado desde el inicio en accesibilidad, no como función añadida.

## Diseño de casos de Pruebas Funcionales

Se diseñaron casos de prueba funcionales a partir de las historias de usuario del Sprint 1.

Cada caso de prueba se basa en criterios de aceptación y utiliza el formato:

Dado que `condición inicial`  
Cuando `acción`  
Entonces `resultado esperado`

Esto permite validar el cumplimiento funcional del sistema.

### Casos de pruebas 

### CP-01-01
Dado que el usuario navega con lector de pantalla  
Cuando se desplaza por la interfaz  
Entonces debe poder identificar cada botón sin dificultad


### CP-02-01
Dado que el usuario abre la app por primera vez  
Cuando el sistema solicita permisos  
Entonces debe solicitar GPS, micrófono y audio

<img width="200" alt="image" alt="image" src="https://github.com/user-attachments/assets/473762c5-3344-4515-b27c-7d3e587f8fe8" />


### CP-02-02
Dado que el usuario rechaza un permiso  
Cuando intenta usar una funcionalidad dependiente  
Entonces el sistema debe mostrar un mensaje accesible

<img width="200" alt="image" alt="image" src="https://github.com/user-attachments/assets/962e7abc-0301-4c75-8074-d6eef20b1aa4" />
<img width="200" alt="image" alt="image" src="https://github.com/user-attachments/assets/044d97ee-555f-4dd0-82b5-bd178f75d9a0" />


### CP-03-01
Dado que el GPS está activo  
Cuando el usuario inicia la app  
Entonces la ubicación debe actualizarse en tiempo real

<img width="200" alt="image" src="https://github.com/user-attachments/assets/d6796c94-e54c-4923-b753-ade3810afd10" />

### CP-04-01
Dado que el usuario usa la lista  
Cuando selecciona un destino  
Entonces el sistema debe confirmarlo por voz

### CP-05-01
Dado un origen y destino definidos  
Cuando se solicita la ruta  
Entonces el sistema debe generar una ruta accesible

<img width="200" alt="image" src="https://github.com/user-attachments/assets/bc7431a5-1120-4069-b192-868e3fa72636" />

### CP-06-01
Dado que la ruta está activa  
Cuando el usuario avanza  
Entonces debe recibir instrucciones por voz

### CP-06-02
Dado un cambio de dirección  
Cuando el usuario llega a un punto clave  
Entonces debe recibir indicaciones claras

### CP-07-01
Dado que el usuario llega al destino  
Cuando se encuentra dentro del rango  
Entonces el dispositivo debe vibrar

### CP-08-01
Dado que TalkBack está activo  
Cuando el usuario navega la app  
Entonces todos los elementos deben ser accesibles

### CP-08-02
Dado un botón interactivo  
Cuando el usuario lo selecciona  
Entonces debe ser leído correctamente


### CP-09-01
Dado que la app inicia  
Cuando se carga el sistema  
Entonces los datos de navegación deben estar disponibles para generar rutas

<img width="200" alt="image" src="https://github.com/user-attachments/assets/cc72e652-f917-4b27-b21f-9c48dc0bb1da" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/b9ba0988-cda2-4156-bce2-060c51e0cbba" />

### Video Pruebas:


https://github.com/user-attachments/assets/8e5e80d4-b00c-48f8-a83c-849fab69fd53


### Ejecución de Pruebas y Reporte de Errores

**Ejecución de pruebas**

Se ejecutaron los casos de prueba definidos para validar el funcionamiento del sistema.

| Caso de Prueba | HU    | Resultado | Evidencia | Bug    |
|----------------|-------|----------|----------|--------|
| CP-01-01       | HU-01 | ✅       | Video    | -      |
| CP-02-01       | HU-02 | ✅       | Captura  | -      |
| CP-02-02       | HU-02 | ✅       | Captura    | BUG-01 |
| CP-03-01       | HU-03 | ✅       | Captura  | -      |
| CP-04-01       | HU-04 | ✅       | Video    | BUG-02 |
| CP-05-01       | HU-05 | ✅       | Captura  | -      |
| CP-06-01       | HU-06 | ❌       | Video    | BUG-03 |
| CP-06-02       | HU-06 | ✅       | Video    | -      |
| CP-07-01       | HU-07 | ❌       | Video    | BUG-04 |
| CP-08-01       | HU-08 | ✅       | Video  | -      |
| CP-08-02       | HU-08 | ✅       | Video  | -      |
| CP-09-01       | HU-09 | ✅       | Captura  | -      |

**Registro de Errores**

| ID     | Descripción | HU Asociada | Estado |
|--------|------------|------------|--------|
| BUG-01 | No se muestra mensaje accesible cuando se rechaza un permiso | HU-02 | Corregido |
| BUG-02 | La confirmación por voz del destino no se reproduce correctamente | HU-04 | Corregido |
| BUG-03 | Las instrucciones por voz presentan retraso durante la navegación | HU-06 | Pendiente |
| BUG-04 | La vibración no se activa al llegar al destino | HU-07 | Pendiente |

### Conexión HU-CP-Errores

| HU    | Caso de Prueba | Resultado | Bug    |
|-------|---------------|----------|--------|
| HU-02 | CP-02-02 | ❌ | BUG-01 |
| HU-04 | CP-04-01 | ❌ | BUG-02 |
| HU-06 | CP-06-01 | ❌ | BUG-03 |
| HU-07 | CP-07-01 | ❌ | BUG-04 |

# Calidad del Software

### Estándares de nombramiento

Se adopta el estándar oficial de Dart (Effective Dart):
- Clases, enums y typedefs en `UpperCamelCase`.
- Variables, funciones y parámetros en `lowerCamelCase`.
- Archivos en `snake_case.dart`.
- Constantes en `lowerCamelCase` (evitando estilo C con mayúsculas sostenidas).

Este estándar se aplicará en todo el código fuente del proyecto para mantener uniformidad entre pantallas, modelos, servicios y utilidades. Además, seguir una convención oficial facilita la lectura del código, acelera la incorporación de nuevos integrantes al equipo y reduce errores causados por nombres inconsistentes.

Se eligió porque es el estándar oficial de Dart y Flutter, ampliamente aceptado por la comunidad, bien documentado y compatible con herramientas automáticas de análisis estático.
Se adopta el estándar oficial de Dart (Effective Dart):
- Clases, enums y typedefs en `UpperCamelCase`.
- Variables, funciones y parámetros en `lowerCamelCase`.
- Archivos en `snake_case.dart`.
- Constantes en `lowerCamelCase` (evitando estilo C con mayúsculas sostenidas).

### Análisis estático de código 

Herramienta: analizador oficial de Dart con reglas de `flutter_lints` (configurado en `analysis_options.yaml`).

Configuración aplicada en este proyecto:
- Base recomendada por la comunidad: `include: package:flutter_lints/flutter.yaml`.
- Modo estricto de tipos: `strict-casts`, `strict-inference`, `strict-raw-types`.
- Enforzamiento de nombramiento por lints: `file_names`, `camel_case_types`, `non_constant_identifier_names`, `library_prefixes`, etc.

Comandos clave:
- `flutter analyze` para validación estática.
- `dart format .` para corrección automática de estilo/formato.

En este proyecto, la herramienta no solo detecta errores potenciales antes de ejecutar la aplicación, sino que también ayuda a hacer cumplir las convenciones de nombramiento definidas. Esto aporta puntos adicionales de calidad, ya que el estándar no queda solo documentado, sino también verificado automáticamente. El uso de `dart format` complementa este proceso al corregir aspectos estéticos y mantener el código visualmente consistente.

Se eligió porque es la herramienta oficial del ecosistema Dart, tiene integración nativa con Flutter, es fácil de ejecutar en desarrollo y CI, y permite combinar reglas recomendadas de la comunidad con configuraciones más estrictas del equipo.

### Estrategia de branching

Se usará Git Flow:
- `main`: versiones estables en producción.
- `develop`: integración continua de funcionalidades.
- `feature/*`: desarrollo de nuevas funcionalidades.
- `release/*`: preparación de versiones.
- `hotfix/*`: correcciones urgentes en producción.

Esta estrategia permite organizar mejor el trabajo del equipo durante el desarrollo del proyecto. Las nuevas funcionalidades pueden desarrollarse sin afectar la rama principal, mientras que las correcciones urgentes pueden gestionarse de forma controlada mediante ramas `hotfix/*`. Además, las ramas de `release/*` ayudan a validar versiones antes de publicarlas.

Git Flow fue seleccionado porque ofrece una estructura clara para proyectos académicos o colaborativos donde varias personas trabajan en paralelo y se necesita separar desarrollo, estabilización y mantenimiento.

## Herramientas de análisis de seguridad y vulnerabilidades

Se implementaron herramientas orientadas a identificar posibles vulnerabilidades y mejorar la seguridad del software desde etapas tempranas del desarrollo.

### Herramientas utilizadas

- `dart analyze`: permite detectar errores potenciales en el código, malas prácticas y problemas que pueden afectar la estabilidad del sistema.
- `flutter_lints`: conjunto de reglas que promueven buenas prácticas de desarrollo, reduciendo riesgos asociados a código inseguro o mal estructurado.
- `Dependabot (GitHub)`: herramienta que monitorea las dependencias del proyecto e identifica vulnerabilidades conocidas, sugiriendo actualizaciones seguras.

### Justificación

El uso de estas herramientas permite prevenir fallos antes de la ejecución del sistema, mejorar la calidad del código y reducir riesgos de seguridad asociados a dependencias externas.

En particular, Dependabot aporta un enfoque directo en seguridad al alertar sobre vulnerabilidades conocidas en librerías utilizadas, lo cual es fundamental en aplicaciones modernas.

Estas prácticas contribuyen a mantener un software seguro, confiable y alineado con estándares de calidad desde las primeras fases del desarrollo.

### Referencias
- Effective Dart: Style Guide: https://dart.dev/effective-dart/style
- Dart Linter Rules: https://dart.dev/lints
- Dart Analyze: https://dart.dev/tools/dart-analyze
- Git Flow: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

# Desarrollo de código

### Cumplimiento funcional

Durante el Sprint 1 se implementaron las funcionalidades principales definidas en las historias de usuario, con el objetivo de desarrollar un Producto Mínimo Viable (MVP) funcional de la aplicación Ori. El cumplimiento funcional se verificó mediante la ejecución de casos de prueba funcionales asociados a cada historia de usuario, lo que permitió validar que el sistema cumple con los requisitos definidos para este sprint.

Las funcionalidades desarrolladas en el Sprint 1 incluyen:

- Accesibilidad de la interfaz mediante lector de pantalla (TalkBack).
- Solicitud y gestión de permisos necesarios (GPS, micrófono y audio).
- Obtención y actualización de la ubicación del usuario mediante GPS.
- Selección de destinos dentro del campus universitario.
- Generación de rutas accesibles entre un origen y un destino.
- Navegación guiada mediante instrucciones por voz.
- Indicaciones auditivas en puntos clave de la ruta.
- Notificación al llegar al destino mediante vibración.
- Carga del mapa del campus al iniciar la aplicación.

Para validar el cumplimiento funcional, se diseñaron y ejecutaron casos de prueba funcionales basados en los criterios de aceptación de cada historia de usuario. Como resultado de las pruebas ejecutadas, la mayoría de las funcionalidades fueron aprobadas correctamente; sin embargo, se identificaron algunos errores que fueron registrados como bugs en la herramienta de gestión del proyecto, específicamente relacionados con la visualización de mensajes accesibles cuando se rechazan permisos y la confirmación por voz del destino seleccionado. Estos errores se encuentran pendientes de corrección para el siguiente sprint.

En general, el equipo logró cumplir con el desarrollo de las funcionalidades planificadas para el Sprint 1, logrando un MVP funcional que permite a un usuario seleccionar un destino dentro del campus universitario y recibir instrucciones de navegación por voz para llegar a su destino de manera autónoma. Esto demuestra que se alcanzó el objetivo principal del sprint y que el sistema cumple con los requisitos funcionales definidos inicialmente.

### Gestión técnica del desarrollo

La gestión técnica del desarrollo del proyecto se basa en el uso de herramientas de control de versiones, buenas prácticas de desarrollo y una estrategia de branching que permite el trabajo colaborativo del equipo.

Para la gestión del código fuente se utiliza Git junto con la estrategia GitFlow, la cual permite organizar el desarrollo en diferentes ramas según el tipo de trabajo que se esté realizando. La estructura de ramas utilizada es la siguiente:

main: contiene las versiones estables del producto.
develop: contiene la integración de todas las funcionalidades en desarrollo.
feature/*: se utilizan para el desarrollo de nuevas funcionalidades.
release/*: se utilizan para la preparación de nuevas versiones antes de pasar a producción.
hotfix/*: se utilizan para corregir errores críticos en producción.

Esta estrategia permite que varias personas trabajen en paralelo sin afectar la estabilidad del proyecto, facilita el control de versiones y mejora la organización del desarrollo.

El flujo de trabajo utilizado es el siguiente:

Las nuevas funcionalidades se crean desde la rama develop mediante una rama feature.
Cuando la funcionalidad está terminada, se hace merge a develop.
Cuando se va a preparar una versión, se crea una rama release.
Si aparece un error en producción, se crea una rama hotfix desde main.
Finalmente, las versiones estables se almacenan en main.

Además, el repositorio contiene todo el código fuente del MVP desarrollado en el Sprint 1, lo que permite llevar control de cambios, trabajo colaborativo y respaldo del proyecto.

# Evidencia ceremonias: 

Link carpeta de Google Drive con las fotos: https://drive.google.com/drive/folders/1NIeIh_qRS7HZoPiMELal3P7ZUi7lW34y?usp=sharing

