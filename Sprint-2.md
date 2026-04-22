# Segunda versión del caso de negocio

## Finanzas

### Presupuesto Pre-Operación

#### Tabla de presupuesto

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|--------|--------|----------------------|----------|----------------|
| PERSONAL (equipo desarrollo) | Mes | 1000000 | 4 personas x 2 meses | 8000000 |
| EQUIPOS (uso y adecuación) | Unidad | 1350000 | 2 | 2700000 |
| LICENCIAS / ACTIVOS DIGITALES | Licencia | 120000 | 4 | 480000 |
| TRANSPORTE | Mes | 60000 | 4 personas x 2 meses | 480000 |
| REGISTRO PROPIEDAD INTELECTUAL (proyección) | Unidad | 500000 | 1 | 500000 |
| PUBLICIDAD (validación piloto) | Campaña | 300000 | 1 | 300000 |

**TOTAL: 12460000 COP**

### Presupuesto de la Operación

#### Costos Fijos (mensuales)

| Rubro | Valor mensual (COP) |
|------|--------------------|
| Servicios en la nube (Firebase / hosting / APIs) | 255000 |
| Mantenimiento técnico (soporte parcial) | 850000 |
| Actualización de datos y mapas | 170000 |

**Total costos fijos: 1275000 COP / mes**

#### Costos Variables

| Rubro | Valor por usuario (COP) |
|------|------------------------|
| Consumo de APIs (mapas, voz, ubicación) | 350 |
| Uso de almacenamiento | 200 |
| Procesamiento de datos | 200 |

**Costo variable estimado: 750 COP por usuario/mes**

## Riesgos

### Inventario de riesgos

| ID | Riesgo | Descripción |
|----|--------|-------------|
| R1 | Baja precisión del GPS | La ubicación puede presentar errores significativos |
| R2 | Fallo en cálculo de rutas | Rutas incorrectas o no óptimas |
| R3 | Información desactualizada | Cambios físicos no reflejados en el sistema |
| R4 | Fallo en TTS/accesibilidad | Usuario no recibe instrucciones auditivas |
| R5 | Consumo alto de batería | Uso continuo de GPS y procesamiento |
| R6 | Problemas de rendimiento | Lags o bloqueos en la aplicación |
| R7 | Dependencia de APIs externas | Fallo en servicios como OSRM |
| R8 | Riesgo de seguridad física | Usuario guiado a zonas peligrosas |
| R9 | Mala experiencia de usuario | Interfaz no intuitiva o poco accesible |
| R10 | Problemas de conectividad | Falta de internet afecta funcionalidades |

### Matriz de probabilidad e impacto 

**Escala:**
- Probabilidad: Baja (1), Media (2), Alta (3)
- Impacto: Bajo (1), Medio (2), Alto (3)

| Riesgo | Probabilidad | Impacto | Nivel |
|--------|-------------|---------|--------|
| R1 GPS | 3 | 3 | 🔴 Alto |
| R2 Rutas | 2 | 3 | 🔴 Alto |
| R3 Datos | 2 | 2 | 🟡 Medio |
| R4 TTS | 2 | 3 | 🔴 Alto |
| R5 Batería | 3 | 2 | 🟡 Medio |
| R6 Performance | 2 | 2 | 🟡 Medio |
| R7 APIs | 2 | 3 | 🔴 Alto |
| R8 Seguridad | 1 | 3 | 🔴 Crítico |
| R9 UX | 2 | 2 | 🟡 Medio |
| R10 Internet | 3 | 2 | 🟡 Medio |

**Interpretación:**
- 🔴 Alto / Crítico → Requiere mitigación inmediata  
- 🟡 Medio → Monitoreo constante  
- 🟢 Bajo → Riesgo controlado  

### Matriz RACI

**Roles:**
- **SM** → Scrum Master  
- **DB** → Desarrollador Backend
- **DF** → Desarrollador Frontend
- **UX** → Diseñador de experiencia  
- **QA** → Tester  

| Riesgo | R (Responsable) | A (Aprueba) | C (Consulta) | I (Informa) |
|--------|----------------|------------|--------------|-------------|
| R1 GPS | DB | SM | UX | QA |
| R2 Rutas | DB | SM | QA | UX |
| R3 Datos | DB | SM | DEV | QA |
| R4 TTS | DF | SM | UX | QA |
| R5 Batería | DB | SM | QA | UX |
| R6 Performance | DB | SM | QA | QA|
| R7 APIs | DB | SM | DEV | QA |
| R8 Seguridad | DB | SM | UX | Todos |
| R9 UX | UX | SM | DF | QA |
| R10 Internet | DB | SM | DB | QA |

### Estrategias de mitigación

#### 🔴 R1 — Baja precisión del GPS
- Implementación de tolerancias (10–15 metros)
- Recalculo dinámico de rutas
- Ajuste basado en nodos del grafo

---

#### 🔴 R2 — Fallo en rutas
- Validación con múltiples escenarios
- Uso de rutas alternativas
- Registro de errores (logs)

---

#### 🔴 R4 — Fallo en TTS
- Uso de accesibilidad nativa (`SemanticsService`)
- Mensajes claros y concisos
- Validación con herramientas como TalkBack

---

#### 🔴 R7 — Dependencia de APIs externas
- Implementación de caché de rutas
- Modo offline básico
- Alternativas locales (grafo en JSON)

---

#### 🔴 R8 — Seguridad del usuario (CRÍTICO)
- Evitar rutas por zonas no seguras
- Inclusión de alertas auditivas
- Validación de accesibilidad física

---

#### 🟡 R5 — Consumo de batería
- Optimización en frecuencia de actualización
- Evitar cálculos innecesarios

---

#### 🟡 R6 — Rendimiento
- Uso de cargas diferidas (lazy loading)
- Optimización de renderizado
- Procesamiento eficiente

---

#### 🟡 R10 — Conectividad
- Almacenamiento local de datos críticos
- Mensajes informativos en modo offline

---

La gestión de riesgos en esta aplicación es crítica debido a su impacto directo en la seguridad y autonomía del usuario. 

Se priorizan riesgos relacionados con:
- Precisión de navegación
- Accesibilidad
- Seguridad física

Las estrategias implementadas buscan garantizar una experiencia confiable, accesible y segura para personas con discapacidad visual.

# Protocolo Pruebas de Usabilidad

Link del protocolo ejecutado: https://drive.google.com/file/d/19b6sc9s9vXg2vFcWMgU3EuEngvWa0pQi/view?usp=sharing

Link con evidencias del encuentro: https://drive.google.com/drive/folders/1cTZeZEluuABJPByR76CQTEmeS4BqeGXq

## Tareas 

### ¿Las tareas están redactadas de forma comprensible?

Sí. Las tareas son claras y comprensibles para el público objetivo. Cada una cuenta con título, escenario e instrucción, lo que facilitó su ejecución durante la sesión. La estructura permitió que los participantes entendieran qué se esperaba de ellos sin necesidad de aclaraciones adicionales por parte del equipo.

### ¿Las tareas representan objetivos reales del usuario?

Sí. Las tareas fueron diseñadas considerando las necesidades reales de una persona ciega que necesita orientarse dentro del campus universitario. Se incluyeron aspectos que desde la perspectiva del equipo podrían pasar desapercibidos, como la exploración inicial de la aplicación, la posición cómoda del celular durante el recorrido, la velocidad preferida del TalkBack y la navegación tanto en espacios abiertos como en zonas de alto flujo de personas. Esto permitió obtener información valiosa desde la perspectiva del usuario objetivo.

## Hipótesis y preguntas 

### ¿Las hipótesis están formuladas con base en el diseño o supuestos previos?

Sí. Las hipótesis se fundamentaron en dos fuentes principales: la experiencia previa compartida por Mauricio, persona con discapacidad visual que participó en una sesión anterior, y las inquietudes surgidas durante el proceso de desarrollo de la aplicación. Ambas fuentes permitieron formular supuestos informados sobre el comportamiento esperado de la aplicación y sus usuarios.

### ¿Las preguntas de investigación están alineadas con las tareas?

Sí. Las preguntas son concretas y están directamente relacionadas con cada tarea. Su propósito es confirmar o refutar la información aportada por los usuarios durante la ejecución, permitiendo así contrastar los supuestos con la experiencia real.

### ¿Los criterios de evaluación son medibles?

Sí. Los criterios se definen en términos de tasa de éxito por número de usuarios, lo que permite una evaluación objetiva. Sin embargo, para próximas iteraciones se propone complementar con métricas de tiempo: realizar primero el recorrido de referencia con miembros del equipo para establecer un tiempo base y luego compararlo con el tiempo de los usuarios durante la prueba, considerando que estos pueden tardar más debido a las características del contexto.

## Errores a corregir para la próxima prueba

### Selección de lugares y horario: 
Es necesario evitar lugares con alto flujo de personas, como la cafetería central al mediodía. Para la próxima prueba se recomienda, según indicaciones de la profesora Liliana en la clase de pruebas de usabilidad, elegir destinos menos transitados o ajustar el horario de realización.

### Material impreso para el equipo: 
Se debe imprimir el protocolo de guía para cada integrante, de forma que no sea necesario manejarlo desde el celular durante la sesión. Dividir el documento por secciones claramente diferenciadas facilita el seguimiento durante la prueba.

### Registro de respuestas: 
Se recomienda grabar en audio las respuestas de los usuarios para capturar con mayor fidelidad cómo se expresan, permitiendo que sus comentarios sean abiertos y no estén limitados a lo que el anotador alcanza a registrar por escrito. Esto también permite que la información pueda ser compartida entre los integrantes de manera fidedigna y que cada uno identifique elementos a corregir desde su perspectiva.

## Ideas para el próximo protocolo de usabilidad

Una vez mejorada la generación de rutas e incorporadas nuevas funcionalidades como descripciones ampliadas de lugares, lista de favoritos, selección de destinos desde la pantalla de Cerca de ti y patrones de vibración, se propone explorar destinos más alejados y variados dentro del campus, incluyendo aquellos para los que en esta prueba no se logró generar una ruta. Esto permitirá validar las mejoras realizadas y detectar nuevas oportunidades de ajuste antes de la entrega final.

Asimismo, se propone implementar pruebas basadas en cronómetro y criterios más exactos. Al final de cada sesión se sugiere aplicar las siguientes preguntas de experiencia general, adicionales a las de las hipótesis:

1. ¿Cómo describirías tu experiencia general con la aplicación?
2. ¿Qué fue lo más fácil de usar? 
3. ¿Qué fue lo más difícil durante el recorrido? 
4. ¿En algún momento te sentiste frustrado? ¿Por qué? 
5. ¿Te sentiste seguro usando la aplicación? 
6. ¿Te resultó fácil aprender a usarla? 
7. ¿Hubo algo que no supieras cómo hacer? 
8. ¿Las instrucciones se entendieron fácilmente? 
9. ¿Hubo momentos en que el audio no fue claro? 
10. ¿Qué mejorarías de la aplicación? 
11. ¿Qué funcionalidad te gustaría que tuviera? ¿Agregarías algo nuevo? 
12. ¿Eliminarías algo?

## Cosas para seguir haciendo

1. Hacer una introducción con contextualización del usuario antes de iniciar la prueba.
 
2. Tomar videos como evidencia de la funcionalidad por parte de uno de los integrantes o acompañantes. 

3. Validar primero cómo usa el usuario la aplicación y cómo se desplaza por ella, y a partir de ahí continuar con las partes de navegación y desplazamiento físico. 

4. Preparar una versión resumida del protocolo que permita a los integrantes guiarse durante la sesión sin necesidad de consultar el documento completo.

### Guion corto para la prueba de usabilidad: 

Duración total: 1:30 a 3:00 p.m. Preparación: 1:30 a 2:00 p.m. Pruebas con usuarios: 2:00 a 3:00 p.m.

1. Preparación del equipo (1:30 a 2:00 p.m.): 

Verificar que la aplicación Ori esté instalada en los celulares, que TalkBack esté activado, que el cronómetro esté listo y que haya papel y lápiz disponibles para anotaciones.

2. Asignación de roles:

El guía explica la prueba, hace las preguntas iniciales y hace las preguntas finales. Los anotadores, que son todos los integrantes del equipo presentes, registran cada uno el tiempo de recorrido, los errores, la ubicación reportada por la aplicación, las dudas del usuario y los comentarios del usuario.

3. Contextualización del usuario: 

El guía dice: "Hola, muchas gracias por participar en esta prueba. Estamos evaluando una aplicación llamada Ori, que busca ayudar a personas ciegas a orientarse dentro del campus universitario. Durante la prueba te pediremos usar la aplicación para llegar a un lugar dentro de la universidad. Nosotros te acompañaremos durante el recorrido únicamente por seguridad, pero no podremos darte indicaciones para llegar al destino. No estamos evaluando tu desempeño, sino la aplicación. Si algo no funciona o es difícil de usar, eso nos ayuda mucho a mejorarla."

4. Preguntas previas: 

-Hipótesis TalkBack: ¿Utilizas el TalkBack por defecto de Android o algún otro lector de pantalla? ¿A qué velocidad utilizas normalmente el TalkBack?

-Hipótesis descripción de lugares: ¿Qué lugares consideras más importantes cuando intentas ubicarte en una universidad? ¿Preferirías buscar lugares por categorías o por voz?

-Hipótesis navegación: ¿Te resulta más fácil orientarte en espacios abiertos o en lugares cerrados como pasillos o bloques?

-Hipótesis ubicación del celular: ¿Dónde sueles llevar el celular cuando caminas? ¿Te resulta cómodo sostener el celular en la mano mientras caminas?

-Hipótesis retraso de instrucciones: ¿Has utilizado aplicaciones de navegación antes? ¿Alguna vez has tenido problemas con retrasos en instrucciones de navegación?

5. Inicio de la tarea: 

El guía dice: "Ahora te pediremos que utilices la aplicación para buscar un destino dentro del campus y seguir las instrucciones para llegar a él."
Destino asignado: Usuario 1 → Cafetería. Usuario 2 → Bloque 33.

6. Durante el recorrido:

El anotador registra el tiempo total, los errores o desvíos, si el usuario duda, si entiende las instrucciones y si la ubicación de la aplicación coincide con la real. En algunos momentos se pregunta: "Según la aplicación, ¿en qué bloque o lugar crees que estás?", y se registra si coincide con la realidad. Solo se interviene si hay riesgo de seguridad.

7. Preguntas posteriores: 

-Hipótesis TalkBack: ¿Pudiste identificar los botones de la aplicación usando TalkBack? ¿Pudiste saber cuáles eran los lugares cercanos?

-Hipótesis descripciones: ¿La descripción del lugar te ayudó a entender qué tipo de espacio era? ¿Preferirías tener una descripción más detallada opcional?

-Hipótesis navegación: ¿Las instrucciones fueron claras durante el recorrido? ¿Hubo momentos en los que no supieras hacia dónde dirigirte?

-Hipótesis ubicación del celular: ¿Dónde llevaste el celular durante el recorrido? ¿Te resultó cómodo recibir las instrucciones en esa posición?

-Hipótesis retraso: ¿Sentiste que las instrucciones llegaban a tiempo? ¿Hubo momentos en que la aplicación tardó en dar indicaciones?

8. Cierre:

El guía dice: "Muchas gracias por participar en esta prueba. Tus comentarios nos ayudan mucho a mejorar la aplicación."


## Resultados

Aclaración sobre la muestra: 

De los dos participantes convocados, Hugo y William, solo William pudo completar el recorrido de navegación. Hugo participó en las preguntas previas pero no realizó el desplazamiento físico. Por esta razón, las hipótesis relacionadas con la navegación se validan únicamente con base en la experiencia de William, lo que debe tenerse en cuenta al interpretar los resultados.

Hallazgos técnicos identificados durante la prueba: 

Durante la sesión se detectaron cuatro problemas técnicos que deben corregirse antes de la próxima iteración.

El primero es que la interfaz gráfica no se adapta correctamente cuando el usuario tiene configurado un tamaño de fuente mayor al predeterminado del sistema, lo que provoca que algunos botones queden ocultos fuera de la pantalla.

El segundo es que los íconos de la interfaz no están correctamente etiquetados para TalkBack, por lo que no se leen de forma adecuada. Adicionalmente, hay elementos como títulos decorativos que deberían eliminarse o reformularse para no generar ruido auditivo innecesario.

El tercero, y más crítico, es que la aplicación no emite ninguna notificación cuando el usuario llega al destino. Esto generó confusión directa en William, quien no supo en ningún momento si había llegado al lugar indicado o si debía seguir avanzando.

El cuarto es que la ubicación reportada por la aplicación al final del recorrido no coincidía con la ubicación real del usuario, lo que agravó la incertidumbre causada por la ausencia de notificación de llegada.

Respuestas a las preguntas previas:

-Hipótesis TalkBack:

1.¿Utilizas el TalkBack por defecto de Android o algún otro lector de pantalla? Hugo respondió que utiliza Android pero que prefiere Eloquence como lector de pantalla principal.

2. ¿A qué velocidad utilizas normalmente el TalkBack? Hugo respondió que a velocidad 30.

-Hipótesis descripción de lugares:

1. ¿Qué lugares consideras más importantes cuando intentas ubicarte en una universidad? Hugo respondió que la guía táctil.

2. ¿Preferirías buscar lugares por categorías o por voz? Hugo respondió que por categorías.

-Hipótesis navegación: 

1. ¿Te resulta más fácil orientarte en espacios abiertos o en lugares cerrados como pasillos o bloques? Hugo respondió que en espacios abiertos.

-Hipótesis ubicación del celular:

1.¿Dónde sueles llevar el celular cuando caminas? Hugo respondió que en el bolsillo.

2.¿Te resulta cómodo sostener el celular en la mano mientras caminas? Hugo respondió que no.

-Hipótesis retraso de instrucciones: 

1. ¿Has utilizado aplicaciones de navegación antes? Hugo respondió que sí.

2. ¿Alguna vez has tenido problemas con retrasos en instrucciones de navegación? Hugo respondió que no.

Respuestas a las preguntas posteriores:

-Hipótesis TalkBack:

1. ¿Pudiste identificar los botones de la aplicación usando TalkBack? Hugo: sí. William: sí.

2. ¿Pudiste saber cuáles eran los lugares cercanos? Hugo: sí. William: sí.

-Hipótesis descripciones: 

1. ¿La descripción del lugar te ayudó a entender qué tipo de espacio era? Hugo: sí. William: sí.

2. ¿Preferirías tener una descripción más detallada opcional? Hugo respondió que como está se entiende lo suficiente. William respondió que la descripción actual es suficiente.

-Hipótesis navegación (solo William, único usuario que completó el recorrido):

1. ¿Las instrucciones fueron claras durante el recorrido? William respondió que sí, pero que son pocas instrucciones para guiarse con confianza a lo largo del trayecto.

2. ¿Hubo momentos en los que no supieras hacia dónde dirigirte? William respondió que sí, en dos momentos concretos: al inicio del recorrido, porque no tenía suficiente orientación para arrancar, y al final, porque la aplicación no emitió ninguna notificación de llegada. Esta combinación de ausencia de notificación y ubicación en el momento generó desorientación al cierre del recorrido y es el hallazgo más crítico de la prueba.

-Hipótesis ubicación del celular (solo William): 

1. ¿Dónde llevaste el celular durante el recorrido? William respondió que en la mano.

2. ¿Te resultó cómodo recibir las instrucciones en esa posición? William respondió que sí.

-Hipótesis retraso (solo William): 

1. ¿Sentiste que las instrucciones llegaban a tiempo? William respondió que sí, pero que falta la notificación de llegada.

2. ¿Hubo momentos en que la aplicación tardó en dar indicaciones? William señaló que el problema no fue un retraso en las instrucciones durante el recorrido, sino que la aplicación nunca notificó que había llegado al destino.

## Conclusión por hipótesis
La hipótesis sobre compatibilidad con TalkBack se confirmó parcialmente: los botones y lugares cercanos fueron reconocidos por ambos usuarios, pero persisten problemas de etiquetado en íconos y elementos redundantes que deben corregirse.

La hipótesis sobre descripciones de lugares se confirmó: ambos usuarios consideraron la descripción actual suficiente para comprender el tipo de espacio.

La hipótesis sobre navegación en distintos ambientes se confirmó parcialmente: William logró completar el recorrido, pero la falta de instrucciones al inicio, la ausencia de notificación de llegada y la ubicación incorrecta al final comprometieron la experiencia de navegación de forma significativa.

La hipótesis sobre la posición del celular se confirmó: William prefirió llevar el celular en la mano y lo encontró cómodo para recibir instrucciones durante el desplazamiento.

La hipótesis sobre retraso de instrucciones se confirmó con una observación crítica: no se registraron retrasos durante el recorrido, pero el flujo de instrucciones está incompleto porque la notificación de llegada nunca se emitió, lo que afecta directamente la confianza del usuario al finalizar el trayecto.


# Pruebas automáticas de software

## Estrategia de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---------------|----------------|---------------|
| HU-01 Interfaz inicial accesible y amigable | Golden + Escenarios | Permite validar que la interfaz accesible se mantenga consistente |
| HU-02 Gestión accesible de permisos del sistema | Escenarios + E2E | Permite validar aceptación y rechazo de permisos |
| HU-03 Ubicación GPS en tiempo real | Unitarias + Integración | Permite validar obtención y actualización de ubicación |
| HU-04 Selección accesible de destino | Escenarios + E2E | Permite validar selección de destinos |
| HU-05 Generación de rutas accesibles | Unitarias + Propiedades | Permite validar generación correcta de rutas |
| HU-06 Navegación guiada con instrucciones por voz | Integración + E2E | Permite validar navegación completa |
| HU-07 Confirmación háptica al llegar al destino | Unitarias + Integración | Permite validar vibración |
| HU-08 Compatibilidad con TalkBack | Integración + Escenarios | Permite validar accesibilidad |
| HU-09 Integración del mapa del campus | Integración + E2E | Permite validar carga del mapa |
| HU-10 Corrección automática de desviación | Escenarios + E2E | Permite validar recalculo de ruta |
| HU-11 Cálculo dinámico de distancia restante | Unitarias + Integración | Permite validar cálculo dinámico |
| HU-12 Confirmaciones periódicas | Integración + Performance | Permite validar frecuencia |
| HU-13 Exploración de puntos cercanos | Escenarios + Integración | Permite validar detección |
| HU-14 Consulta de información básica | Unitarias + Escenarios | Permite validar información |
| HU-15 Información ampliada de lugares | Escenarios + Golden | Permite validar visualización |
| HU-16 Información sonora de puntos de referencia | Integración + E2E | Permite validar audio |

<img width="566" height="553" alt="image" src="https://github.com/user-attachments/assets/218d40f3-128e-44b6-a365-86e98c75602b" />

## Cobertura — Sprint 2

### HU-10 — Detección y corrección automática de desviación de ruta

**Happy Path**
- Usuario inicia navegación
- Usuario sigue la ruta correctamente
- La aplicación mantiene la ruta

**Flujo Alternativo**
- Usuario se desvía
- La aplicación detecta desviación
- La aplicación recalcula la ruta


### HU-11 — Cálculo dinámico de distancia restante

**Happy Path**
- Usuario inicia navegación
- La distancia se actualiza en tiempo real

**Flujo Alternativo**
- Cambio de ubicación abrupto
- La aplicación recalcula distancia


### HU-12 — Confirmaciones periódicas de progreso

**Happy Path**
- Usuario avanza
- La aplicación da confirmaciones periódicas

**Flujo Alternativo**
- Usuario no avanza
- La aplicación genera advertencia


### HU-13 — Exploración de puntos de interés

**Happy Path**
- Usuario activa exploración
- Se detectan lugares cercanos

**Flujo Alternativo**
- No hay lugares cercanos
- La aplicación informa ausencia


### HU-14 — Consulta de información básica

**Happy Path**
- Usuario consulta destino
- Se muestra información básica

**Flujo Alternativo**
- No hay información disponible
- Se muestra mensaje accesible


### HU-15 — Información ampliada de lugares

**Happy Path**
- Usuario abre información ampliada
- Se muestra detalle

**Flujo Alternativo**
- Información no disponible
- Se muestra mensaje


### HU-16 — Información sonora de puntos de referencia

**Happy Path**
- Usuario pasa cerca de punto de referencia
- Se reproduce audio

**Flujo Alternativo**
- No hay punto de referencia
- No se reproduce audio

## Manejo de Bugs

Durante la ejecución de pruebas se identifican errores que son registrados y corregidos. 

Cuando se detecta un bug:

- Se documenta el error
- Se corrige la funcionalidad
- Se agrega una prueba automática de regresión

## Casos de Prueba — Sprint 2

| Caso de Prueba | HU | Descripción | Resultado | Bug |
|----------------|----|-------------|-----------|-----|
| CP-10-01 | HU-10 | Detectar desviación de ruta y recalcular automáticamente | ✅ | - | 
| CP-10-02 | HU-10 | Notificar por voz cuando se recalcula la ruta | ✅ | - |
| CP-10-04 | HU-10 | Detectar orientación al inicio de la ruta | ❌ | BUG-05 |
| CP-11-01 | HU-11 | Actualizar distancia restante en tiempo real | ❌ | BUG-06 |
| CP-11-02 | HU-11 | Recalcular distancia cuando cambia la ubicación | ✅ | - | 
| CP-12-01 | HU-12 | Confirmaciones periódicas durante navegación | ✅ | - | 
| CP-13-01 | HU-13 | Detectar puntos de interés cercanos | ✅ | - |
| CP-14-01 | HU-14 | Mostrar información básica del destino | ✅ | - |
| CP-15-01 | HU-15 | Mostrar información ampliada del lugar | ❌ | BUG-07 | 
| CP-15-02 | HU-15 | Regresar correctamente a navegación | ✅ | - |
| CP-16-01 | HU-16 | Reproducir información sonora en puntos de referencia | ❌ | BUG-08|

## Bugs — Sprint 2

| Bug | Historia de Usuario | Descripción | Estado |
|-----|---------------------|-------------|--------|
| BUG-03 | HU-06 | Retraso en las instrucciones por voz | ✅ Corregido |
| BUG-04 | HU-07 | No se activa vibración al llegar al destino | ✅ Corregido |
| BUG-05 | HU-10 | No detecta correctamente la orientación del usuario al inicio de la ruta | ✅ Corregido |
| BUG-06 | HU-11 | La distancia restante no se actualiza en tiempo real | ❌ Pendiente |
| BUG-07 | HU-15 | La información ampliada del lugar no se muestra de manera acccesible | ❌ Pendiente |
| BUG-08 | HU-16 | No se reproduce la información sonora en puntos de referencia | ❌ Pendiente |


# Desarrollo de código
## Cumplimiento funcional

Durante el Sprint 2, el equipo logró avanzar en la consolidación del MVP mediante la implementación de nuevas funcionalidades orientadas a mejorar la precisión de la navegación y la experiencia del usuario.

Las funcionalidades desarrolladas se enfocaron en:

- Corrección automática de desviación de ruta (HU-10)
- Cálculo dinámico de la distancia restante (HU-11)
- Confirmaciones periódicas de progreso (HU-12)
- Exploración de puntos de interés cercanos (HU-13)
- Consulta de información básica y ampliada (HU-14 y HU-15)
- Información sonora de puntos de referencia (HU-16)
- Vibración  activada al momento de llegada (HU-07)

El cumplimiento funcional se validó mediante casos de prueba diseñados para cada historia de usuario, incluyendo escenarios de uso normal y flujos alternativos.

### Resultados
Se implementaron correctamente funcionalidades clave como:
- Detección de desviación de ruta
- Confirmaciones periódicas durante la navegación
- Exploración de puntos cercanos

Se identificaron fallas en:
- Actualización de distancia en tiempo real (HU-11)
- Visualización de información ampliada (HU-15)
- Reproducción de información sonora (HU-16)

Estas fallas fueron detectadas mediante pruebas automáticas, lo que evidencia un proceso de desarrollo estructurado.

### Gestión de calidad
Se corrigieron errores detectados en el Sprint 1, como problemas de vibración y retrasos en audio.

Se implementaron pruebas:
- Unitarias
- Integración
- End-to-End

Esto permitió validar tanto funcionalidades individuales como el flujo completo del sistema.

## Gestión técnica del desarrollo

### ¿Se usaron adecuadamente las herramientas de desarrollo como Git?
Sí, se utilizaron adecuadamente herramientas de control de versiones como Git, siguiendo el flujo de trabajo basado en Gitflow. Esto permitió una organización clara del desarrollo, manejo de ramas para nuevas funcionalidades y control de versiones eficiente durante todo el proyecto.

### ¿El repositorio contiene todo el código correspondiente al MVP?

Sí, el repositorio contiene todo el código correspondiente al MVP. Sin embargo, algunas funcionalidades aún presentan comportamientos no completamente estables, especialmente en el sistema de navegación. También existen aspectos en proceso de mejora, como la visualización de mapas en modo offline y ajustes generales de optimización y limpieza del código.
