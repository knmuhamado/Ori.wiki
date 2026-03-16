# Primera versión del caso de negocio

## Sección 1. Descripción del negocio

### Descripción del negocio

### Misión y visión

## Sección 2. Análisis de mercado

### Investigación del mercado

### Segmentación del mercado

### Clientes Objetivo

## Sección 3. Producto o Servicio 

### Descripción del Producto/Servicio 

### Propuesta de Valor

# Diseño de casos de Pruebas Funcionales

### Casos de pruebas 

### Ejecución de Pruebas y Reporte de Errores

### Conexión HU-CP-Errores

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

### Referencias
- Effective Dart: Style Guide: https://dart.dev/effective-dart/style
- Dart Linter Rules: https://dart.dev/lints
- Dart Analyze: https://dart.dev/tools/dart-analyze
- Git Flow: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

# Desarrollo de código

### Cumplimiento funcional 

### Gestión Técnica del Desarrollo

