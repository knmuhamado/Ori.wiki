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

### Matriz de probabilidad e impacto 

### Matriz RACI

### Estrategias de mitigación

# Protocolo Pruebas de Usabilidad

## Tareas 

## Hipótesis y preguntas 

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


