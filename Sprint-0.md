# Definición del Producto

## Sección 1. Generalidades del proyecto

### Descripción del problema y solución de Software

### Personas y roles del proyecto

| Nombre                   | Correo institucional      | Foto | Rol |
|--------------------------|---------------------------|------|---------------------------|
| Kadiha Nahir Muhamad Orta | knmuhamado@eafit.edu.co    | <img src="https://github.com/user-attachments/assets/9e939042-4a82-4629-adb6-54047f3beb37" width="120"> | Analista / Scrum Master |
| Johan Samuel Rico Nivia | jsricon@eafit.edu.co | <img src="https://github.com/user-attachments/assets/f68e8f1a-5f82-48cb-b8d3-b9a55225175f" width="120"> | Backend/Frontend Developer |
|                          |                           |      |                           |
|                          |                           |      |                           |
|                          |                           |      |                           |

### Público objetivo y contexto

### Descripción del proceso de interacción

### Glosario de términos

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

### Análisis de la competencia

## Sección 3. User Story Mapping y Backlog del producto

### Story Mapping

### Backlog

### Sprint 1 Planning

# Diseño de la Arquitectura

## Alcance

## Dimensiones del sistema y Requisiton no funcionales

## Modelado del dominio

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

## Prueba de prototipo
