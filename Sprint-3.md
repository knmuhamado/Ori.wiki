# Tercera versión (final) del Caso de Negocio

## Sección 6. Viabilidad del Proyecto 

### Análisis 

### Conclusión 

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

## Despliegue 

## Accesabilidad 

## Documentación

# Desarrollo de código

# Informe extra

# Evidencias ceremonias

Link: https://drive.google.com/drive/folders/1PzDrFxb7Uyqv5RHvpc8tjG-xwLtt82nu?usp=drive_link